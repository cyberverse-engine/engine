# Engine Loop 设计

> 状态：目标设计，尚未实现。
>
> 本文定义 engine 层的 engine loop：它拥有具体的 logic_runtime 和 RenderRuntime，
> 通过 runtime 提供的通用 `frame_coordinator` 协调两者的串行/并行执行。
> logic_runtime 的内部设计见 `runtime/docs/frame-design.md`；RenderRuntime 见
> `render-core/docs/frame-design.md`；scene/ECS 内容见
> `scene/docs/scene-design.md`。
>
> engine loop 属于 engine 组合层，不属于 runtime 库。runtime 不依赖 render-core；
> render-core 依赖 runtime；engine loop 位于两者之上。本文不保留旧 runtime layer、
> 逐层录制和 Host 代提交模型的兼容性。

## 1. 定位与结论

1. **engine loop 是 engine 层的组合根。**  
   它拥有一个 logic_runtime、一个可选的 RenderRuntime、一个 frame_coordinator、
   bridge 绑定和运行配置。它负责把两个独立执行域组装成可启动、可停止的引擎。

2. **engine loop 不拥有内容，也不调度内容。**  
   它不决定 scene/game 层逻辑回调的顺序、view 的 graph program/variant、render
   graph 的依赖或具体 renderer/fragment 的内部行为。scene/ECS 内容属于 scene 层；
   logic_runtime/logic_module 的调度、view 和 render graph 分别属于
   logic_runtime 和 render-core。

3. **执行策略由 runtime 的 frame_coordinator 实现。**  
   engine loop 选择并配置 `serial` 或 `parallel`；frame_coordinator 使用两个 frame
   runner 的执行契约完成线程部署、启动/停止和串并行的执行机制。engine loop 不自己
   实现线程调度细节。

4. **engine loop 不是 runtime 的一部分。**  
   runtime 的 `frame_coordinator` 不知道 `render_core::render_runtime` 的具体类型，
   只接受可执行一帧的 runner 契约；具体 runtime 由 engine loop 拥有和提供。

5. **策略固定在 coordinator/runtime 生命周期内。**  
   串行/并行会改变设备上下文、surface presenter 和 GPU 资源的线程归属，不能在
   RenderRuntime 已初始化后原地切换。切换必须先停止并排空 engine loop，再销毁
   coordinator 和 runtimes，以另一策略重新创建。

6. **场景切换是 engine loop 拥有的事务，不是 logic_runtime 的内部事务。**  
   场景切换会同时改变 ECS world、scene 内容、逻辑模块调度和渲染状态，必须由
   engine loop 在两侧安全点协调提交。`logic_module` 的创建、销毁或激活是该事务
   的参与项；回调或异步加载线程只能发起切换请求，不能立即修改当前调度。

## 2. 所有权与依赖

```text
engine 层
└─ EngineLoop
   ├─ logic_runtime（runtime；内部管理多个 logic_module）
   ├─ RenderRuntime（render-core；可无，headless）
   ├─ frame_coordinator（runtime，通用）
   │    ├─ logic runner → logic_runtime
   │    └─ render runner → RenderRuntime
   ├─ render bridge 绑定 / 同步策略
   └─ 配置、错误状态和宿主服务

runtime 层
└─ logic_runtime / frame_coordinator / time / bridge transport

render-core 层
└─ RenderRuntime / render world / static render graph / submit / present

scene 层
└─ ECS world / scene_system / render_scene（通过 logic_runtime 调度）
```

依赖方向：

```text
engine-loop ──▶ runtime
engine-loop ──▶ render-core
render-core ──▶ runtime
runtime ──▶ （不依赖 render-core，也不依赖 scene）
```

### EngineLoop 拥有

- 一个 logic_runtime 实例；
- 一个 RenderRuntime 实例，或无渲染时的空实例；
- 一个 frame_coordinator；
- 逻辑到渲染的 bridge 绑定及其同步/背压配置；
- engine loop 配置、运行状态、错误和宿主服务；
- 切换事务的状态、请求队列、准备/提交/退役阶段和过渡策略。

### EngineLoop 不拥有

- logic_module 的业务状态、阶段回调内部数据和模块所有者自己的 ECS/scene 内容；
- scene/game 层的 ECS world、scene instance、Root Entity、scene system 和
  render_scene；
- render world、view、目标、render graph、scene renderer、GPU 资源；
- 可选 DiligentFX 特效兼容层的对象、内部目标和历史；
- surface presenter 和设备内部对象。

logic_module 由场景/应用通过 logic_runtime 创建、激活和销毁；EngineLoop
不直接选择模块或调度其中的回调。

EngineLoop 拥有切换事务的协调过程，但不拥有 scene 内容：新场景、ECS world、
scene_instance 和渲染投影由 scene 层准备；logic_runtime 提供模块调度能力，
由 EngineLoop 在 quiescent 提交窗口直接调用模块控制接口；RenderRuntime 负责
渲染态切换和 GPU 资源回收。加载画面（loading
overlay）的内容属于持久 UI/application 逻辑，不属于任一待切换场景，EngineLoop
只负责其进入/退出状态和协调。

frame_coordinator 拥有执行层线程、信号和同步资源，但不拥有具体的 logic_runtime /
RenderRuntime 对象。engine loop 必须保证两个 runner 在 coordinator 使用期间存活，
并且在销毁 coordinator 之后再销毁 runtime。

## 3. frame_coordinator 的边界

frame_coordinator 是 runtime 提供的通用类型（见
`runtime/docs/frame-design.md`）。它：

- 接受 logic runner 和 render runner 两个执行入口；
- 选择并执行串行或并行策略；
- 管理调度线程的创建/启动/停止/join 和相应同步资源；
- 负责启动就绪、停止、排空和致命错误传播的机制；
- 能在不依赖 render-core 的条件下编译，并可用 fake runner 测试。

它不：

- 解释 logic_module 的阶段回调内容、scene system 或 render graph；
- 定义 bridge 的 payload schema；
- 拥有具体的 runtime 对象；
- 决定 surface、view、render target 或 GPU 资源归属；
- 读取 scene/ECS 状态。

engine loop 负责构造并配置 coordinator，把具体 runtime 的执行入口交给它，并在
coordinator 报告错误时按策略停止整个 engine loop。

## 4. 串行执行

```text
engine loop 调用线程 / frame_coordinator:
  logic_runtime::run_frame()   // logic frame、active modules、发布批次
  RenderRuntime::run_frame()  // 应用批次、view prepare、graph、提交、present
```

串行模式不创建渲染线程。coordinator 在同一调用线程上依次调用 logic runner 和
render runner；RenderRuntime 的设备、immediate context、surface 和 presenter 在
该线程上初始化和使用。

语义：

- 每个迭代先完成一个 logic frame，再执行一个 render frame；
- 桥使用立即应用模式：logic 发布的完整批次在紧随其后的 render frame 开始应用，
  领先量为零；
- logic 与 render 之间无跨线程队列；批次原子性和完整应用规则仍成立；
- 每个逻辑帧通常对应一个 render frame；render frame 通常应用当前逻辑帧的最新状态；
- 若 RenderRuntime 跳过呈现或没有活动 surface，可跳过 GPU 工作；
- present 阻塞发生在调用线程，会推迟下一次逻辑帧。这是串行模式的明确选择。

串行循环只能有一个 pacing 负责人。通常由 engine loop / render pacing 控制每轮
的 sleep 与 display 节拍，logic frame 跟随该循环；此时不要再让 logic runner
额外使用 logic_pacer 等待，否则会重复限速。没有 render pacing 的 headless 串行
循环可以由 `frame::logic_pacer` 控制节拍，并用 `time_source` 的实际经过时间作为
`logic_runtime::run_frame(delta)` 的参数。pacer 只决定何时启动下一帧，不生成
delta，也不改变模块的固定步频率。

限制：

- logic 无法在 render frame 执行期间继续推进；
- present 和 GPU 等待可能阻塞调用线程；
- 不适合逻辑与显示频率不同的流水线；
- CPU/GPU 工作无法重叠。

## 5. 并行执行

```text
engine loop 调用线程（logic）          渲染线程（frame_coordinator 拥有）
  logic_runtime::run_frame()              RenderRuntime::run_frame()
    → 发布完整批次 ─── bridge ───▶       等待/同步 → 应用批次
    → sync/backpressure                  视图 → scene renderer → graph
                                          submit / present
```

- logic runner 运行在 engine loop 的调用线程上；该线程通常也承担平台输入和窗口
  事件。
- render runner 运行在 frame_coordinator 拥有的专用渲染线程上。
- RenderRuntime 的设备、immediate context、surface、presenter、scene renderer
  必须全部在该渲染线程上创建、使用和销毁。
- 两边各有自己的帧计数、时钟和 frame loop；engine loop 不建立每帧全局 barrier。
- logic runner 与 render runner 各自 pacing：logic 侧使用 `frame::logic_pacer`，
  渲染侧使用 `frame::render_pacer`。两者共享物理 `time_source` 能力但分别维护
  目标帧率和 deadline；logic_pacer 只控制外层 run_frame 调用节奏，不推进 time
  domain，也不改变每个 logic_module 的 fixed_step_scheduler 目标。
- 桥使用有界队列：logic 发布完整批次，渲染线程在渲染帧边界消费完整批次；逻辑
  可领先渲染有限批次，队列满时逻辑线程背压等待。
- 所有 view 使用同一个已应用 render world 版本；渲染线程可以重复已有批次，或在
  配置允许时应用多个批次，但不能读取半帧状态。
- 渲染线程的 present 只阻塞渲染线程；逻辑线程只在显式背压或生命周期同步时等待。
- 低延迟策略减少允许的领先量，不引入逐帧全局锁。

限制：

- 需要线程与生命周期管理、错误传播和队列同步；
- 逻辑可以落后/领先于渲染，需要调优输入和显示延迟；
- GPU 资源销毁仍受 fence/帧边界约束；
- 不按每个回调或 view 创建线程。

## 6. 两种模式共用的约束

- logic_runtime/logic_module 的逻辑帧、激活/阶段语义、time domain、回调
  语义和 bridge 批次语义相同；
- RenderRuntime 的 render world、view、scene renderer、静态 render graph program/
  compiled plan、特效 fragment 和目标模型相同；
- bridge 的批次完整性和资源所有权规则相同；串行只是用立即应用替代排队；
- logic 与 rendering 的数据边界相同：logic 不访问 GPU，render 不读取 scene/ECS
  状态；
- 串行桥领先量为零；并行桥有可配置 lead 和背压；
- 串行通常每个 logic frame 对应一个 render frame；并行不保证一一对应；
- 串行没有独立渲染线程；并行有且只有一个专用渲染线程（首版不增加 RHI 线程）。
- frame_coordinator 不做 pacing。pacer 是 runner 侧策略，是否启用以及串行时由哪
  一侧负责等待，由 engine loop 配置决定；
- logic_pacer 与 render_pacer 不能共享对象、目标帧率或 deadline；两者的
  `should_throttle()` / `sleep_until_next_frame()` 分别由各自 runner 使用。

## 7. 模式切换

模式在创建 frame_coordinator 时确定。GPU 资源、设备上下文和 surface 具有线程亲和
性，不能在运行中把同一份 RenderRuntime 从串行迁移到并行，或反向迁移。

切换必须：

1. 停止向 logic_runtime 提交新帧，等待当前 logic frame 收尾；
2. 停止发布新批次并排空 bridge；
3. 等待 render runner 完成并停止；
4. 销毁 frame_coordinator 和 runtimes；
5. 以另一策略重新创建 engine loop、coordinator 和 runtimes。

## 8. 生命周期

### 8.1 启动

- engine loop 构造 logic_runtime、RenderRuntime（可无）和 frame_coordinator，
  并为两个 runner 提供 `initialize` / `shutdown` 回调；runtime 对象本身始终由
  engine loop 拥有；
- 调用 `coordinator.start()`。并行模式先创建专用 render 线程并在其上执行
  render.initialize，再在调用线程执行 logic.initialize；serial 模式在同一线程
  按同样顺序执行。两侧成功后才进入 ready；
- ready 时 render 线程已经存在并停住，但还没有执行任何帧。engine loop 此时才
  启用 bridge、绑定 transition 相关资源，然后调用 `coordinator.run()`；
- initialize 失败由失败方自己清理部分状态；已经初始化的 runner 按
  logic shutdown → render shutdown 被清理，线程被 join，coordinator 进入
  terminal 并传播异常。start() 期间收到 stop 时 `start()` 返回 stopped，
  engine loop 不再调用 run()；
- 启动失败不能留下半初始化的设备、线程或桥；engine loop 只在 stopped 之后
  销毁 runtime、bridge 和宿主服务。

### 8.2 关闭

- 普通退出可以调用 `coordinator.request_stop()`；它立即进入终态，不自动等待
  bridge 消费剩余批次；
- 若关闭前必须消费剩余批次，engine loop 先 `request_quiescence()`，等
  `run()` 返回 quiescent 后再 `request_stop()`。quiescent 只表示 bridge 已追平
  逻辑侧最后批次，GPU 工作是否完成由 render 侧 shutdown/retire 负责；
- coordinator 停止两侧帧循环后，按 logic shutdown → render shutdown 的顺序在
  各自 runner 线程调用 shutdown 回调，再 join render 线程，返回 stopped；
  shutdown 只释放线程亲和资源，不销毁 engine loop 拥有的 runtime 对象；
- coordinator 返回 stopped 后，engine loop 按依赖顺序销毁 bridge、runtimes 和
  宿主服务。析构处于 ready 或 quiescent 的 coordinator 也会先执行同一停止/
  shutdown/join 流程；不能与 start/run/resume 并发析构；
- `run()` 返回 quiescent 时不是关闭，不调用 shutdown：engine loop 提交
  transition 后调用 `resume()`。

并行模式必须避免两边互相等待对方持有的锁；退出/错误信号必须能唤醒当前阻塞在
背压或等待中的线程。

### 8.3 Headless / 无 surface

- engine loop 可以没有 RenderRuntime；frame_coordinator 只运行 logic runner；
- 有 RenderRuntime 但暂无活动 surface 时，render frame 可以跳过提交/present，但仍
  处理必要桥批次、资源回收和帧边界；
- 窗口是否可见是宿主/渲染侧状态，不等于 engine loop 自动暂停所有逻辑回调。

## 9. 场景切换事务与过渡状态

场景切换不是单个 `logic_module` 的修改，也不是 `logic_runtime` 内部能够单独完成
的事务。它是 engine loop 拥有的事务：需要同时切换 ECS world、scene 内容、
logic_module 调度和渲染状态。

这里的 transaction 指“激活状态切换的事务性可见性”，不是回调对模拟状态的回滚。
回调已经产生的逻辑结果不会因为事务而撤销。

### 9.1 所有权分工

EngineLoop 拥有切换事务的协调者和状态机，但不拥有 scene 内容。

- scene manager / scene 层准备新 scene_asset、scene_instance、ECS world 和
  render_scene 投影；
- `logic_runtime` 提供模块创建、销毁、激活、回调和顺序控制；它不理解 scene。
  这些结构控制只能由 EngineLoop 在取得 quiescent 后、没有逻辑帧执行的窗口直接
  调用，不需要额外的 runtime 级模块变更集 API；
- RenderRuntime 负责渲染态的切换和旧 GPU 资源的延迟回收；
- loading overlay 的内容属于持久的 application/UI 逻辑，由独立模组/view 提供，
  不属于旧场景或新场景；
- EngineLoop 只决定加载界面的进入/退出时机、事务何时提交以及错误时的策略。

一个单独的 `logic_module` 创建、销毁或激活只是该事务的一个参与项。即使一次修改
只涉及一个模块，也只能在 EngineLoop 的 quiescent 提交窗口执行，不能由 callback
绕开事务单独修改。

### 9.2 切换包含的状态

一个完整的场景激活事务至少包括：

- 新 scene_asset 的加载与实例化；
- 新 ECS world / scene_instance 的装配；
- 新场景所属 `logic_module` 的创建（自动获得 private time_domain）、回调注册
  和激活；
- 旧场景所属模块及回调的停用/销毁；
- 旧、新 ECS world 和 scene 状态的活动切换；
- 输入路由或场景相关控制状态的切换；
- render_scene / render world 的切换、view 的重新绑定、必要的 view 历史重置；
- 对应的 bridge 切换批次和控制命令。

菜单、输入路由、全局 UI、调试控制台等持久模块不属于场景事务，不能在切换时被
销毁或替换。

普通场景切换不应重建 `frame_coordinator`、设备、surface 或 RenderRuntime；
这些属于执行模式切换或设备重建，必须按第 7 节完整停止并重建。

### 9.3 生命周期

EngineLoop 中的切换状态机建议为：

```text
idle
  → preparing
  → ready_to_commit
  → committing
  → retiring
  → idle

preparing 可以取消/失败，回到旧状态；
committing 之后不能回滚，只能完成清理或进入关闭流程。
```

#### preparing

- 异步加载新 scene_asset、准备 CPU/GPU 资源；
- 在 staging 状态创建新 ECS world / scene_instance；
- 准备新模块的回调目标和待创建描述；此时不修改 logic_runtime 的模块表；
- 准备新的 render_scene 投影；
- 旧场景可以继续运行，也可以按应用策略暂停；loading overlay 可以在此期间显示。

#### ready_to_commit

- 新场景数据、待创建模块的描述、回调和资源都准备好；
- EngineLoop 请求 quiescent，等待逻辑侧完成当前帧并停止、bridge 排空、渲染侧
  停在帧边界；
- 目标未准备好时保持准备状态，旧场景继续或暂停，不执行部分切换。

#### committing

- 当前逻辑帧完整结束，下一帧尚未开始；
- EngineLoop 在 quiescent 窗口直接调用 `logic_runtime` 的模块控制接口：创建
  新模块（自动获得 private time_domain）、注册或移除回调、切换 active、销毁
  旧模块；此时没有逻辑帧在执行，不存在新旧模块混合执行的中间帧；
- scene 层切换活动 ECS world / scene_instance；
- 发布 render_scene 切换及控制批次，渲染侧按 bridge 顺序应用；
- 新场景只从下一逻辑帧开始执行；
- 事务提交期间不调用旧模块或新模块的回调。

#### retiring

- 旧模块不再出现在逻辑调度中；
- 旧 ECS world/scene 数据在确认没有回调或待处理命令引用后释放；
- 旧 render_scene、view 引用和历史进入延迟回收；
- GPU 资源在相关 command list / fence 完成后销毁；
- retiring 可以与下一帧新场景并行进行，不要求整个 engine loop 停住。

### 9.4 安全点与线程要求

加载和 preparing 阶段 loading overlay 正常显示；最终提交所需的 quiescent 会
短暂停住包括 loading overlay 在内的整个 engine loop，提交完成后 resume。

逻辑侧安全点是：`logic_runtime::run_frame()` 已返回，没有 logic callback 在
执行，且还没有开始下一逻辑帧。模块创建、销毁、激活、回调变更和顺序的最终控制
只能发生在该边界。

渲染侧安全点是：当前 render frame 已结束，旧的 render_scene 更新批次已按序应用，
没有待录制的命令仍引用将被替换的状态；view 重新绑定和历史重置必须与切换批次
一致地进入 render runtime。

串行模式可以利用单线程循环的 frame boundary 作为两侧安全点。并行模式下两侧各有
线程和独立的帧边界，EngineLoop 通过 `frame_coordinator` 的 quiescent API 请求
安全边界：`run()` 返回 quiescent 后两侧都不再启动新帧，EngineLoop 提交事务，再
调用 `resume()`。该协议已实现（包含 bridge drain barrier），不引入每帧全局
barrier。

请求与提交必须分线程处理：

- logic callback 中只能调用 `scene_manager.request_scene_transition(...)` 之类的
  请求入口，不能直接调用 `create_module`、`destroy_module` 或 `set_active`；
- 异步加载代码在 worker 线程完成时，把结果放入线程安全队列，由 engine loop 在
  逻辑帧边界取出；
- 同一时间最多存在一个 committing transition；重复请求要明确拒绝、合并或替换
  策略；
- engine loop 必须能在 loading 期间继续处理退出请求、致命错误和取消未提交事务。

### 9.5 失败与等待

- preview/load 阶段失败时，丢弃 staging 资源、保持当前场景继续运行；
- 创建 staging module、回调注册或校验失败时，销毁 staging 部分，不影响已激活
  场景；
- commit 阶段必须只执行已经验证、不会失败或只需 noexcept 的切换操作；不要在帧
  中间才开始做可能失败的资源分配；
- commit 之后不能回退到旧场景。资源回收失败只记录错误，不逆转已提交的状态；
- 不通过“固定等待 N 帧”判断 GPU 安全：应使用 fence token / fence timeline /
  retire queue 等待相关 GPU 工作完成；只有临时实现无法追踪时才退化为 device
  idle；
- 提交本身不必等待所有旧 GPU 资源回收完成，retiring 可以延迟到后续帧。

### 9.6 Loading overlay

- 加载画面是持久的 application/UI 逻辑：使用独立的 `logic_module`、时域和
  view/overlay，生命周期不属于旧场景或新场景；
- 它可以与旧场景逻辑并行运行，也可以在旧场景暂停后继续渲染；
- EngineLoop 负责 transition 状态、安全点和退出条件，不负责加载画面的内容、
  布局或美术资源；
- 在 commit 完成并且至少一个新场景帧准备好后，才退出 loading 状态；具体显示
  到哪一帧切换由 engine loop 的渲染过渡策略决定。

## 10. 失败和错误

- 串行模式下 runner 返回错误或抛异常时，coordinator/engine loop 停止后续执行；
- 并行模式下任一侧报告致命错误，coordinator 必须设置共享停止状态并唤醒另一侧，
  engine loop 进入关闭流程；
- 渲染错误、surface 错误和单个 view 失败应尽量隔离在渲染域；是否停止整个 engine
  loop 由策略决定；
- 逻辑帧发布失败时，该帧不能部分进入 render world；桥保持“整批应用或不应用”；
- runner 不能在另一执行域隐式创建线程或直接访问其对象。

## 11. 不变量

1. EngineLoop 属于 engine 层，拥有具体 logic_runtime、RenderRuntime 和
   frame_coordinator；runtime 核心不拥有 engine loop。
2. runtime 的 frame_coordinator 不依赖 render-core，不拥有具体 runtime，只协调两个
   runner 的执行与生命周期。
3. engine loop 不调度 scene/game 层工作内容、view、pass 或 render graph。
4. 串行模式没有渲染线程，logic/render 在同一调用线程上顺序执行。
5. 并行模式有且只有一个专用渲染线程；所有 GPU 设备操作发生在该线程。
6. 模式确定后不可原地切换；迁移需要完整排空并重建。
7. 两种模式使用相同的 bridge 批次、scene 层投影、view 和 renderer 语义。
8. 逻辑域不执行 GPU 命令；渲染域不读取 scene/ECS 状态。
9. present 由 RenderRuntime 执行；串行在调用线程，并行在渲染线程。
10. scene renderer、graph program/variant、render world 和渲染场景 schema 属于
    render-core；scene 投影和 scene system 属于 scene 层；engine loop 只做组合、
    生命周期和同步配置。
11. 场景激活事务由 EngineLoop 协调；`logic_module` 的创建、销毁、激活和回调
    注册是事务的调度参与项，不是独立顶层事务，也不能在 callback 中即时提交。
12. 场景切换只能在各相关执行域的安全点提交；持久 loading overlay 不随旧场景
    停止，整个 EngineLoop 不需要为普通场景切换关闭。
13. 旧 GPU 资源通过 fence/retire 机制释放，不以固定等待帧数作为安全条件；
    commit 与 resource retirement 可以有不同时间点。

## 12. 与其他文档的关系

- `runtime/docs/frame-design.md`：逻辑帧、logic_runtime、logic_module、
  time domain、通用 bridge transport，以及不依赖 render-core 的 frame_coordinator；
- `scene/docs/scene-design.md`：ECS world、scene instance、scene system、scene
  manager 和 render_scene 投影；
- `render-core/docs/frame-design.md`：RenderRuntime、render world、view、scene
  renderer、静态 render graph program/compiled plan、提交和 present；
- `render-core/docs/diligentfx-effects-design.md`：可选 DiligentFX 特效兼容层；
- `render-core/docs/draw-pass-design.md`：默认渲染器的低层绘制模型。

## 13. 尚未决定的设计点

1. 并行模式默认领先帧数、低延迟配置、背压唤醒和取消策略。
2. logic 和 render 不同频率时的插值、重复渲染或跳帧策略。
3. 输入事件、platform window 和 surface 生命周期在两种模式下的正式所有权。
4. 是否增加独立 logic worker 线程，或始终由调用线程承担逻辑。
5. 渲染线程/设备丢失后的重建、热重载与错误恢复。
6. RHI 线程、异步 compute 队列和多设备支持。
7. 模式切换是否提供公开重建 API。
8. 窗口隐藏、无 surface、调试暂停时的同步和暂停语义。
9. EngineLoop transition coordinator 的正式状态机/API；frame_coordinator 的
   启动/就绪、shutdown 和 quiescent/resume 协议已实现。
10. quiescent 提交窗口内模块控制、scene/ECS 与 render 切换的顺序、预校验及
    部分失败清理语义；不再新增 runtime 级 module change set API。
11. loading overlay 的持久 module/view 归属与退出时机。
12. 场景事务中 module-owned time_domain 及其用户子域的生命周期/外部持有规则。

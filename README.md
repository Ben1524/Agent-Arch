
> **当垂直专用 Agent 在真实工程场景中接连失守，软件架构真正的长期护城河究竟在向何处迁移？**

> 本文只用了免费的豆姐润色，没有使用公司Agent Plan，请公司放心。
***



最近一直在看过去一年的各类 AI Native 工程实践复盘，目前来看的共识是：**团队投入数月研发的垂直领域专用 Agent，正被 Claude Code、Codex 这类通用 Coding Agent 迅速超越。**

实话说，这些专用系统在工程实现上并无明显过失，过去几年沉淀的 Agent 开发经验也并非没有价值。它们的失效并非源于代码质量/设计架构低劣，在我看来，这更像是新旧两个时代软件设计思路的底层改变。

举一个典型的自研视频剪辑 Agent例子，按当前 Agent 开发规范，其通常由三层紧耦合结构组成：面向剪辑动作封装的三四十个**静态 Tool**（`cut_clip`、`insert_subtitle`、`adjust_bgm` 等）、基于有限状态机或 DAG 编写的**多角色编排流**、以及**围绕中间状态编写的大量异常兜底代码**。

而通用 Coding Agent 切入同一任务时，并不依赖任何领域专属编排。它只持有最基础的通用运行时原语——**文件系统、Shell 与可调用的底层生态（`ffmpeg`、`ffprobe`、`whisper`、Python 库）**，通过**类ReAct的闭环（探查—编码—执行—校验—修正）** 直接求解问题：

```mermaid
flowchart LR
    subgraph S1["专用 Agent：封闭式静态动作图"]
        direction TB
        U1["复杂业务需求<br/>去静音 + 双语字幕 + 竖屏重排"] --> R1["预设路由 / 硬编码 DAG"]
        R1 --> T1["枚举调用静态 Tool #1..#N<br/>受限于预定义 JSON Schema"]
        T1 --> E1{"超出预设边界？<br/>如非标封装格式 / 特殊排版约束"}
        E1 -- "是" --> F1["执行阻断或低质量降级<br/>依赖人工迭代新增 Tool"]
        E1 -- "否" --> O1["产出结果"]
    end

    subgraph S2["通用 Coding Agent：控制面与数据面分离闭环"]
        direction TB
        U2["同一业务需求"] --> P2["环境与资产探查<br/>ffprobe / 目录扫描"]
        P2 --> C2["控制面（LLM）：动态合成组合脚本<br/>Python + ffmpeg + whisper"]
        C2 --> X2["数据面（Runtime）：沙箱执行<br/>捕获 stderr / 帧采样 / 元数据断言"]
        X2 --> V2{"确定性校验通过？"}
        V2 -- "否：依据诊断信息重写代码" --> C2
        V2 -- "是" --> O2["验证后交付"]
    end

    style S1 fill:#fff5f5,stroke:#c53030,color:#1a202c
    style S2 fill:#f0fff4,stroke:#2f855a,color:#1a202c
    style F1 fill:#fed7d7,stroke:#9b2c2c,color:#742a2a
    style O2 fill:#c6f6d5,stroke:#276749,color:#22543d
```

通用 Coding Agent 的迭代周期已压缩至月度甚至周度级别，绝大多数自研专用编排层往往难以挺过一次基础模型的升级。

**与其在通用 Agent 赛道与基础模型厂商正面竞争，更理性的工程策略，是将成熟的通用 Coding Agent 视作新一代软件栈的默认基础设施。**

***

## 01｜“专用”会成为Agent能力上限

> **“专用”这一概念，本质上是人类生理带宽受限的产物，充斥着人类色彩的悲哀。**

个体的时间、精力与记忆容量有限，注定只能在极窄的领域内建立深度优势，人类社会借由高度分工构筑了现代文明。然而，基础大模型已在参数空间内压缩了跨学科的海量知识，其认知迁移边际成本极低。**对人类而言，专业分工是提升效率的好方法；对 Agent 而言，人为划定的专业边界却往往演变为结构性枷锁——在限定领域的同时，也锁死了其求解空间的上限。**

*在这里引用一下目前对这一现象的两个主流观点：*

### 1. 脚手架半衰期与抽象反转（Abstraction Inversion）

这是 Rich Sutton 在 *The Bitter Lesson* 中揭示的规律在 Agent 架构中的延续。为弥补上一代模型在长程规划、指令遵循与容错上的不足，研发团队往往会构建厚重的领域工作流：拆解固定子步骤、限定思维链模板、硬编码重试策略。

当新一代基础模型具备更强的端到端规划能力后，这些工程投入会发生典型的**抽象反转**——曾经用于托底的护栏，反过来成为制约 SOTA 模型自由探索的硬性天花板。脚手架越贴合旧模型的能力边界，其技术折旧速度就越快。

### 2. 代码即通用动作空间：控制面与数据面的分离

> **Code-as-Action**

为什么在众多通用形态中，最终胜出的是 **Coding Agent** 而非传统对话式或纯 Function Calling Agent？根本原因在于：**图灵完备的代码与 POSIX 运行时，实现了“控制面（Control Plane）”与“数据面（Data Plane）”的彻底解耦。**

在传统的静态 Tool Calling 模式下，LLM 不仅负责决策，还被迫承担**数据总线（LLM-as-Data-Bus）的职责：工具 A 输出的数十 KB 原始 JSON 必须完整注入上下文窗口，经由模型推理后再作为参数传给工具 B。与此同时，随着业务复杂度上升，系统挂载 50 至 100 个工具（单个含详尽描述与嵌套结构的 Schema 约占 200–500 Tokens），尚未开始推理便需预支 1.5 万至 4 万 Tokens 的**工具定义税（Context Tax），并显著抬高**工具选择熵（Tool Selection Entropy）**，导致路由准确率劣化。

而在 Code-as-Action 模式下，LLM 退守控制面，仅负责编排逻辑与异常归因；海量中间数据停留在本地内存、管道与临时文件构成的数据面内高速流转。两者的工程特性对比如下：

| 评估维度         | 静态 Function Calling（专用系统常见）            | Code-as-Action（通用 Coding Agent）       |
| ------------ | -------------------------------------- | ------------------------------------- |
| **动作空间表达力**  | 离散枚举（$O(N)$），缺乏原生的循环、分支、并发与状态复用        | 图灵完备：借助控制流、管道与第三方库自由组合高阶操作            |
| **数据流架构**    | **上下文即总线**：中间载荷往返 Token 窗口，带宽低、成本高、易截断 | **控制面/数据面分离**：大载荷留存本地运行时，仅向模型回传摘要与断言  |
| **上下文前置开销**  | 随工具数量线性膨胀，易引发注意力稀释与路由误判                | 仅需极简原语（FS / Shell / Edit），按需查阅文档与接口定义 |
| **异常收敛机制**   | 依赖研发预设错误码与静态 `retry` 分支，遇未知异常即中止       | 直接消费 `stderr`、堆栈与退出码，在单次任务内动态改写执行逻辑   |
| **与模型演进的耦合** | **负向耦合**：模型能力越强，静态工作流的束缚效应越明显          | **正向复利**：基础模型代码生成与推理能力提升，系统上限自动外扩     |

因此，Coding Agent 所统一的不只是软件研发，而是所有可通过程序化接口触达的数字作业流程。

***

## 02｜代码与状态的非对称性

从系统视角看，任何软件均可抽象为两个核心要素：**静态可执行代码（Code）** 与 **动态运行时状态（State）**。

当前通用 Agent 在修改静态代码方面表现卓越，面对业务系统的运行时状态却屡屡受阻，核心在于 Agent 分析静态代码时拥有完整的**全局视野**，而面对运行时状态却如同身处黑盒：只能依赖日志、监控探针等有限信息间接推演，无法实时掌握完整的系统状态与上下文:

- **代码仓库天然面向自动化 Agent 友好**：纯文本序列化、Git 版本图谱、精确的行级 `diff`、独立的编译期类型检查与确定性单元测试。每一次变更都能在毫秒至秒级内获得高信息密度的反馈。
- **传统业务系统的运行时状态高度不透明**：状态分散于多张关系型数据表、进程内存、缓存与前端视图层；大量关键业务约束隐式散落在 GUI 事件回调或控制器胶水代码中；缺乏全局快照（Snapshot）、试运行（Dry-Run）与原子回滚机制。

为使 Agent 触达运行时状态，当前最普遍的工程折中方案是采用传统软件工程设计方法的**桥接模式**：人类用户继续经由原有 GUI 触发内部服务，同时由独立团队抽取部分高频 REST API 封装为 MCP Server 或专用工具集供 Agent 调用。

这种**外挂桥接模式（Bridge Anti-Pattern）** 在长期演进中必然面临三类系统性问题：

1. **能力代差（Parity Gap）**：主干业务持续迭代，而外围工具层滞后维护，导致 Agent 长期只有**残缺能力集**；
2. **契约漂移（Schema Drift）**：底层隐藏校验或字段语义变更后，前端同步适配而 Agent 侧工具定义落后；
3. **权限与审计割裂**：人类会话上下文与 Agent 调用身份分离，导致细粒度鉴权与操作溯源难以统一。

行业由此提出 **Agent Native** 架构原则：**同一业务操作仅在领域核心定义一次，多端共享同一套执行语义与状态契约**——即“单一动作定义，多端交互接口（**Action Parity by Construction**）”。
凡人类通过界面可达成的状态变更，Agent 必须能够通过同源接口无损完成。

```text
  [旧范式] 外挂桥接：双轨并行，契约持续漂移
  --------------------------------------------------------------
   人类用户 ──▶ GUI ───────▶ 隐式业务逻辑层 ──┐
                                           ▼
   Agent   ──▶ 外挂 MCP/Tools ──▶ 残缺 API ──▶ 分散的运行时状态
               (能力滞后 / 鉴权割裂 / 无原子回滚)


  [新范式] Agent Native：单一事实源与多端投影
  --------------------------------------------------------------
   人类用户 ──▶ GUI（交互投影）       ──┐
   脚本系统 ──▶ CLI / SDK（程序投影） ──┼──▶ Headless 领域内核
   Agent   ──▶ 沙箱运行时（动态执行） ──┘     (统一命令、鉴权与事务)
                                                    │
                                                    ▼
                                        显式、可 Diff、支持分支快照的
                                            统一状态存储 (State Store)
```

只有将业务逻辑彻底从视觉交互层剥离，并使运行时状态具备类似代码仓库的**显式结构、可比对性与可回滚性**，Agent 才能真正具备操作业务系统的工程基础。

***

## 03｜突破工具上限

即便完成了人机接口同源，静态工具架构依然无法回避以下两个困境：

- **工具完备性困境**：长程业务场景无穷无尽，预置工具集永远存在盲区。一旦缺失对应工具，专用 Agent 只能中断任务，等待人工介入开发与发版；
- **工具粒度困境（Granularity Dilemma）**：工具封装粒度过粗（如高度抽象的端到端指令），则丧失细粒度控制力，难以响应组合约束；封装粒度过细（如原子级属性修改），则会引发多轮 LLM 交互开销与状态同步复杂度激增。

通用 Coding Agent 打破这一死锁的方式极为直接：**工具缺失时现场创建，工具不适用时现场重写。**

以一项典型的长程复合任务为例——“移除录屏中超过 1.5 秒的静音片段，但保留幻灯片切换前 0.3 秒的过渡停顿，并以无损音轨重封装导出”。静态工具链与运行时动态工具合成的执行轨迹截然不同：

```mermaid
sequenceDiagram
    autonumber
    participant U as 发起方
    participant SA as 专用 Agent（静态工具集）
    participant CA as 通用 Agent（JIT 运行时合成）
    participant ENV as 受控执行环境（FS + Runtime）

    U->>SA: 提交含复合约束的长程任务
    SA->>SA: 匹配静态工具清单：仅存在 trim_silence(threshold)
    SA-->>U: 任务失败：缺失“视觉帧差检测翻页”能力，需人工扩展工具

    U->>CA: 提交同一任务
    CA->>ENV: 调用 ffprobe 获取容器格式、采样率与帧率元数据
    ENV-->>CA: 返回结构化探针结果（检出非标音频采样率）
    CA->>ENV: 运行时生成组合脚本（静音区间检测 + 画面帧差识别 + 合并时间轴）
    ENV-->>CA: 返回非零退出码与精确 stderr（某关键帧时间戳对齐异常）
    CA->>ENV: 解析诊断信息，修正脚本边界逻辑后重新执行
    ENV-->>CA: 执行成功，输出目标文件及关键指标断言报告
    CA-->>U: 校验通过并交付（可选：将已验证脚本归档为复用资产）
```

这一变化触及了软件工程的底层假设。传统软件架构建立在 **“构建期静态代码 + 运行期动态数据”** 的二元划分之上：系统的全部行为边界在编译发布那一刻即已封闭。

当 Agent 能够在受控环境中按需生成、执行并迭代代码时，软件的构成演进为三元结构——**代码不再仅是预先编写的静态资产，它在运行期同样具备动态生长的能力：**

```text
  传统软件范式：  静态预置代码（封闭行为空间） + 动态业务状态
  下一代软件范式：静态内核与不变量（硬约束）   + 动态业务状态 + 运行时 JIT 生长代码（开放行为空间）
```

***

## 04｜State over Action：下一代软件的核心架构范式

工具的静态局限只是表象，更深层的制约在于：**开发者预先定义的每一个 Action，实质上都在替模型划定求解路径的边界。** 只要系统强制要求一切状态迁移必须经由预设动作完成，模型即便具备更优解法，也会被接口层硬性截断。

由此引出下一代 Agent 友好型软件的核心设计原则——**State over Action（状态优先于动作）**：

> **软件开发的核心职责不再是穷举操作动作，而是严格定义状态模型、合法性不变量与物理安全边界，将状态迁移的路径规划交由通用 Agent 在运行期自主完成。**


### 1. 面向 Agent 的事务型状态协议

在生产环境中落地 State over Action，核心不在于取消约束，而在于将约束从“动作枚举”前移至“状态校验与提交门禁”。更重要的是，校验器必须输出**高信息密度的机器可读诊断（Machine-Readable Diagnostics）**——正如编译器报错提供行号与类型签名，校验反馈的精确度直接决定 Agent 的收敛效率。

```yaml
# ❌ Action-First：能力受限于动作枚举，长程需求持续推高维护成本
actions:
  - trim_clip(clip_id, start_ms, end_ms)
  - align_subtitle_to_beat(clip_id, sensitivity)
  - batch_fade_out_except_intro(...) # 需求每增加一类，接口层同步膨胀
```

```yaml
# ✅ State-over-Action：开放路径求解，收紧状态契约、诊断反馈与提交门禁
state_contract:
  representation: "timeline.v2.json"          # 显式结构化状态，原生支持快照与 Diff
  storage_semantics: "branchable_snapshot"    # 类 Git / SQLite 分支隔离，变更可无损回滚

deterministic_verifiers:                      # 确定性校验层：返回机器可读的精确诊断
  - rule_id: "TRACK_NO_OVERLAP"
    diagnostics: "returns {track_id, clip_a, clip_b, overlap_ms}"
  - rule_id: "MEDIA_INTEGRITY"
    diagnostics: "returns {missing_asset_ids, codec_errors}"
  - rule_id: "AUDIO_LOUDNESS_BOUND"
    constraint: "integrated_lufs in [-16.0, -12.0] && true_peak_db <= -1.0"

commit_gate:                                  # 物理安全边界：不可逆副作用的统一仲裁点
  precondition: "all(deterministic_verifiers) == PASS"
  dry_run_artifact: "state_diff + lowres_preview_url"
  human_approval_required: ["publish_to_cdn", "delete_origin_asset"]
```

### 2. 性能与成本的闭环：从 JIT 探索到 AOT 固化

一个现实的工程顾虑随之而来：如果所有操作均在运行期动态生成并执行脚本，生产系统如何应对延迟、Token 成本与执行稳定性的挑战？

答案在于重新定位 Action 的角色——**Action 并不会消亡，而是退居为高频路径经过验证后的“编译缓存”。** 借鉴编译器的演进逻辑，业务操作可在系统内部形成清晰的**冷热分层与沉淀闭环**：

```mermaid
flowchart TB
    REQ["业务请求流入"] --> ROUTE{"路径分层路由"}

    ROUTE -- "冷路径：长程 / 未知组合" --> COLD["JIT 动态探索<br/>通用 Agent 读取状态并现场合成脚本"]
    COLD --> VERIFY["确定性校验层<br/>Schema + Invariants + 机器可读诊断"]
    VERIFY -- "校验失败：返回结构化错误码与差异" --> COLD

    ROUTE -- "温路径：已验证复用模式" --> WARM["Skill / 参数化脚本<br/>低推理开销 · 行为可预期"]
    WARM --> VERIFY

    ROUTE -- "热路径：超高频 / 低延迟核心" --> HOT["AOT 固化 Native Action<br/>毫秒级执行 · 零 LLM Token 消耗"]
    HOT --> VERIFY

    VERIFY -- "校验通过" --> GATE["事务提交门禁 Commit Gate<br/>分支 Diff 预览 · 原子生效 · 一键回滚 · 高危人工审批"]
    GATE --> STORE[("统一状态存储 State Store<br/>严格约束于安全边界之内")]

    STORE -. "高频成功脚本提炼沉淀" .-> WARM
    WARM -. "稳定热路径编译下沉" .-> HOT

    style COLD fill:#ebf8ff,stroke:#2b6cb0,color:#1a202c
    style WARM fill:#fefcbf,stroke:#b7791f,color:#1a202c
    style HOT fill:#f0fff4,stroke:#276749,color:#1a202c
    style GATE fill:#fff5f5,stroke:#9b2c2c,color:#1a202c
    style STORE fill:#edf2f7,stroke:#4a5568,color:#1a202c
```

- **冷路径（JIT Synthesis）**：面向长程与创新场景，依托通用 Agent 的代码合成能力打破功能上限，解决“可解性”问题；
- **温路径（Skill Crystallization）**：将反复验证成功的执行脚本沉淀为标准化 Skill 或可复用模块，降低重复推理开销；
- **热路径（AOT Hardening）**：对延迟、吞吐和成本极度敏感的高频路径，最终下沉编译为原生静态 Action，实现毫秒级确定性执行。

同时，系统的安全性必须建立在**物理与基础设施层**，而非脆弱的 Prompt 约束之上：

- **隔离执行**：借助 MicroVM（如 Firecracker）、gVisor 或受限容器提供独立工作区，将动态代码的爆炸半径严格锁死在沙箱内部；
- **最小权限授权**：使用短生命周期、按作用域签发的 Capability Token 替代宽泛的静态凭据；
- **分支与门禁提交**：参照代码工程的 `branch → CI → diff review → merge` 流程，所有涉及外部不可逆副作用的操作必须经由显式 Commit Gate 仲裁，并保留完整审计日志与回滚快照。

***

## 05｜给 Agent 以环境，而不是给环境以 Agent

顺着这一架构逻辑推演，未来软件系统的拓扑形态已逐渐清晰：

一侧是边界明确、契约严谨的状态内核与验证体系；另一侧是可观测、可回滚、具备物理隔离能力的运行环境，由通用 Agent 驻留其中，按需生成并演化执行工具。工具不再完全依赖上线前的静态枚举，而是在需求抵达现场时动态涌现，并在高频复用中自然沉淀。

《三体》中有一句经典表述：**给岁月以文明，而不是给文明以岁月。**

将其映射到下一代软件架构：

> **给 Agent 以环境，而不是给环境以 Agent。**

**给环境以 Agent**，是维持既有软件架构不变，向其中嵌入受限的专用智能体与外挂接口；**给 Agent 以环境**，是将系统的状态契约、观测信号与安全边界整理完备后交付给通用 Agent，使其在受控空间内自主生长工具。前者代表当下的过渡实践，后者则指向更具生命力的演进方向。

| 核心维度       | 给环境以 Agent（过渡范式）     | 给 Agent 以环境（目标范式）         |
| ---------- | -------------------- | ------------------------- |
| **系统设计中心** | 领域工作流编排与专用 Agent 调度  | 显式状态建模、确定性校验与受控沙箱         |
| **能力暴露方式** | 外挂封装的静态 API / 工具清单   | Headless 单一事实源，人机同源投影     |
| **工具生命周期** | 构建期穷举写死，依赖研发排期迭代     | 运行期 JIT 动态生成，按冷热路径自动沉淀    |
| **异常处理模式** | 依赖预置分支，遇未知边界即中断      | 依托机器可读诊断信息自主修改代码收敛        |
| **安全保障机制** | 偏重 Prompt 规则与粗粒度接口限制 | 沙箱隔离 + 不变量校验 + 事务级提交与回滚门禁 |
| **模型演进红利** | 易发生抽象反转，需频繁重构编排层     | 与基础模型能力正交解耦，持续吸收升级红利      |
| **长期工程壁垒** | 易被抹平的提示词与流程胶水代码      | 领域状态抽象、高信噪比反馈回路与可信执行环境    |

### 工程实践的理性边界

强调通用 Agent 的基础设施地位，并不意味着静态确定性软件行将退场。在三类典型场景中，硬编码静态架构依然具备不可替代的工程优势：

1. **极低延迟的确定性热路径**（如高频交易撮合、网络转发、实时音视频帧级处理），无法承受模型推理延迟与概率波动；
2. **强合规与高完整性内核**（如金融清结算账本、密码学签名、核心权限仲裁），要求形式化验证与绝对可复现性；
3. **高带宽直觉交互界面**（如专业图形精修、实时空间操控），人类视觉与手眼协同的交互密度仍显著高于语言指令。

这些边界进一步说明：通用 Agent 并非在终结软件工程，而是在**重塑软件工程师的价值重心**。过去耗费大量人力的业务胶水层、静态表单流与重复性流程编排正在迅速贬值；真正沉淀为长期壁垒的，是**领域状态抽象能力、确定性校验与反馈体系建设，以及高可信度的沙箱与安全边界治理**。

***

至此，软件系统自身的定位反而变得更为纯粹：**对接通用的 Agent，顺势承接基础模型的演进。**

**智能的进化交给模型厂商，软件只需要守好自己的状态和安全边界。**


## 参考资料与延伸阅读

#### 1. 通用方法论与范式起源
1. **Rich Sutton** — *The Bitter Lesson*（2019-03-13）  
   http://www.incompleteideas.net/IncIdeas/BitterLesson.html  
   > 提出 AI 领域 70 年最核心的教训：手工注入的领域知识与专用结构在短期有效，长期必然被随算力扩展的通用方法超越。

2. **UP 主「数字黑魔法」** — 《我们自研了半年的 Agent，被 Claude Code 一拳打趴了》  
   https://www.bilibili.com/opus/1280536983166255126  
   > 开篇视频剪辑 Agent 复盘案例及 **State over Action** 提法的直接来源：剖析固定 Action 封装为何形成能力上限，提出由开发者守住状态规则与安全边界、由 Agent 编写状态转换函数的架构转向。

#### 2. 代码即动作空间（Code-as-Action）与上下文税量化
3. **Xingyao Wang 等（ICML 2024）** — *Executable Code Actions Elicit Better LLM Agents (CodeAct)*（2024-02）  
   https://arxiv.org/abs/2402.01030  
   > 提出以可执行 Python 代码统一 Agent 动作空间（CodeAct），替代静态 JSON/文本调用；在 17 个 LLM 评测中最高提升 **20%** 任务成功率，验证了代码组合与自调试闭环的优势。

4. **Anthropic Engineering（Adam Jones & Conor Kelly）** — *Code execution with MCP: Building more efficient agents*（2025-11-04）  
   https://www.anthropic.com/engineering/code-execution-with-mcp  
   > 系统剖析 MCP 工具定义过载与中间结果回流上下文两大瓶颈，提出将 MCP 暴露为代码 API；在 Google Drive→Salesforce 示例中将 Token 消耗从 **150,000 降至 2,000（降幅 98.7%）**，并讨论了中间数据隐私隔离、沙箱安全与脚本持久化为 Skill。

5. **Anthropic Engineering（Bin Wu 等）** — *Introducing advanced tool use on the Claude Developer Platform*（2025-11-24）  
   https://www.anthropic.com/engineering/advanced-tool-use  
   > 给出真实“工具定义税”基线数据（5 个常用 MCP Server 共 58 个工具开局即占用约 **55K Tokens**，内部极端场景达 134K Tokens），并正式发布 **Programmatic Tool Calling（PTC）** 与 **Tool Search Tool**：200KB 原始报销明细在沙箱内聚合后仅向模型返回 1KB 结论，同时大幅缓解大工具库下的选择精度劣化（Opus 4: 49% → 74%，Opus 4.5: 79.5% → 88.1%）。

6. **Cloudflare Blog（Matt Carey）** — *Code Mode: give agents an entire API in 1,000 tokens*（2026-02-20）  
   https://blog.cloudflare.com/code-mode-mcp/  
   > 将覆盖 2,500+ 端点的完整 Cloudflare API（原生 MCP 需消耗约 **117 万 Tokens**）收敛为 `search()` 与 `execute()` 两个代码执行接口，固定上下文占用约 **1,000 Tokens（降幅 99.9%）**，并以 V8 Dynamic Worker 沙箱 + OAuth 2.1 最小权限机制构建物理安全边界。

#### 3. Agent 架构边界、Skill 沉淀与确定性评估
7. **Anthropic Engineering（Erik S. & Barry Zhang）** — *Building effective agents*（2024-12-19）  
   https://www.anthropic.com/engineering/building-effective-agents  
   > 明确界定 **Workflows**（预定义代码路径编排）与 **Agents**（模型自主决策控制流）的适用边界，强调简洁原语优于重型编排框架，以及环境 Ground Truth 反馈与 ACI（Agent-Computer Interface）设计原则。

8. **Anthropic Engineering（Barry Zhang, Keith Lazuka, Mahesh Murag）** — *Equipping agents for the real world with Agent Skills*（2025-10-16）  
   https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills  
   > 阐述以文件系统与渐进式披露（Progressive Disclosure）组织 **Agent Skills**，将高频过程知识与确定性脚本沉淀为可复用资产，在无需重写专用 Agent 的前提下完成领域特化。

9. **Anthropic Engineering** — *Demystifying evals for AI agents*  
   https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents  
   > 详解隔离执行环境、确定性校验器（Grader）以及非确定性系统的 `pass@k` / `pass^k` 可靠性度量体系。

10. **Anthropic Labs（Prithvi Rajasekaran）** — *Harness design for long-running apps*  
    https://www.anthropic.com/research/harness-design-long-running-apps  
    > 探讨长程编码 Agent 的脚手架（Harness）上限问题，以及通过将生成（Generator）与可评分校验（Evaluator）分离建立反馈收敛闭环的工程实践。

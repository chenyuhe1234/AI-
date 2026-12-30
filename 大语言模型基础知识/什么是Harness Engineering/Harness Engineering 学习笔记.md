# Harness Engineering：概念、做什么、真实项目怎么用

> **先给结论**：Harness Engineering（「挽具工程 / 套具工程」）**不是一个框架或技术栈，而是一种工程范式**——把 AI Agent（尤其是大模型 / 编码 Agent）当成一匹「有力的马」，用工程化的方式给它套上「挽具」（Harness）：限制行动范围、给它可执行的工具、给它验证的闭环、给它可观测的痕迹，让它从「能跑但不听话」变成「能稳定干活、可控、可验收」。
>
> **一句话**：模型是马力，Harness 是缰绳和车——让 AI 真正能用在生产里的是 Harness，而不是模型本身。**模型给能力，Harness 给秩序。**

## 目录

1. [一、它解决什么问题，代价是什么](#一它解决什么问题代价是什么)
2. [二、什么是 Harness：挽具比喻与核心五件套](#二什么是-harness挽具比喻与核心五件套)
3. [三、完整工作流：一次任务如何被「驾驭」](#三完整工作流一次任务如何被驾驭)
4. [四、真实项目怎么用：三层落地](#四真实项目怎么用三层落地)
5. [五、与 FAPM 项目的直接串联](#五与-fapm-项目的直接串联)
6. [六、业界真实案例参照](#六业界真实案例参照)
7. [七、落地路线图与投入判断](#七落地路线图与投入判断)
8. [八、速记表 · 面试话术 · 延伸追问](#八速记表--面试话术--延伸追问)
9. [参考资料](#参考资料)

---

## 一、它解决什么问题，代价是什么

### 1.1 解决的五个问题

| 痛点 | Harness 的对策 |
| --- | --- |
| **概率性输出**：会说错、会瞎编、会中途放弃 | 用**校验、测试、重试、回滚**兜住它，把「概率性输出」变成「确定性交付」 |
| **结果不可验收**：只是「看起来对」 | 必须**能跑测试、能过 lint、能通过 schema 校验** |
| **权限与风险失控**：可能误改文件、误落库、绕过校验 | 限制能改哪些文件、能调哪些工具、能做哪些操作；**AI 不能直接落库、不能绕过校验** |
| **过程不可复现、不可观测** | 每一步做了什么、改了什么、为什么失败，都有日志和痕迹 |
| **人在环里负担重**：逐行检查累垮人 | 人从「逐行检查」变成「看结果和异常」 |

### 1.2 必须讲清的代价

- **前期投入大**：要设计工具、写验证脚本、搭反馈闭环，短期不如「直接问模型」快；
- **模型能力仍在变**：模型越强，Harness 越能简化；模型越弱，Harness 越要兜底——**两者需要匹配**；
- **过度约束会扼杀灵活性**：约束太死，AI 就做不了创造性的事；
- **维护成本**：工具、规则、验证器本身需要持续维护；
- **不是银弹**：Harness 只能降低失败概率、提高可验收性，**不能让模型「变得永远正确」**。

### 1.3 为什么这个范式在此时出现

**图 1｜三代工程重心的转移**

```mermaid
flowchart LR
    P["2022–2024 · Prompt Engineering<br/>优化对象：一次对话 / 一次调用<br/>核心问题：如何把意图说清楚"]
    C["2024–2025 · Context Engineering<br/>优化对象：一个上下文窗口<br/>核心问题：喂什么信息、以什么形式"]
    H["2026– · Harness Engineering<br/>优化对象：整个任务生命周期<br/>核心问题：如何持续、安全、可验证地干完"]
    P -->|"Agent 开始多轮调工具，单条提示词不够用"| C
    C -->|"上下文能告诉它知道什么，却拦不住它做不该做的事"| H
    style H fill:#eef2ff,stroke:#4f6ef7,stroke-width:2px
```

三者是**叠加而非替代**。根本矛盾在于概率 × 长链条：单步 90% 正确率尚可接受，但 20 步任务若每步独立成功率 90%，端到端成功率仅 `0.9²⁰ ≈ 12%`，且一步走偏会污染后续上下文。换更强的模型只能抬高单步概率，**替代不了检查点、硬边界与反馈闭环**。

> **行业准则**：Mitchell Hashimoto——「每当 Agent 犯了一次错，就花时间工程化一个方案，让它永远不再犯同样的错」；OpenAI——「人类掌舵，智能体执行（Humans steer. Agents execute.）」。

---

## 二、什么是 Harness：挽具比喻与核心五件套

> **Harness 原意是「马具 / 挽具」**：给马套上挽具，马的力量才能被引导去拉车、耕地，而不是乱跑。映射到工程上：`Agent = Model + Harness`。**模型 = CPU，上下文窗口 = 内存，Harness = 操作系统。**

**图 2｜从「马力」到「稳定交付」的挽具结构**

```mermaid
flowchart TB
    M["AI 模型（马 / 马力）<br/>能力强大，但概率性、不确定、会犯错"]
    subgraph H["Harness（挽具 / 缰绳和车）：模型之外的全部工程代码与机制"]
        direction LR
        T["Tooling 工具<br/>给它「手」"]
        K["Constraints 约束<br/>给它「缰绳」"]
        F["Feedback 反馈<br/>给它「眼睛」"]
        V["Verification 验证<br/>给它「验收员」"]
        O["Observability 观测<br/>给它「黑匣子」"]
    end
    D["稳定交付：可控 · 可验 · 可追溯"]
    M -->|"套具"| H
    H --> D
```

### 2.1 核心五件套（面试可背）

| 组件 | 类比 | 作用 | 例子 |
| --- | --- | --- | --- |
| **Tooling 工具** | 马的手脚 | 给 AI 可调用的工具 / 接口 | 读写文件、跑测试、查数据库、调 API |
| **Constraints 约束** | 缰绳 / 围栏 | 限制 AI 能做什么、能碰什么 | 只能改 `src/`、不能动配置、必须走校验链 |
| **Feedback 反馈** | 马的眼睛 | 把执行结果反馈给 AI，让它自我纠正 | 编译报错、测试失败、lint 警告回传模型 |
| **Verification 验证** | 验收员 | **独立于 AI** 判断是否真的做对 | 单元测试、schema 校验、人工抽检 |
| **Observability 观测** | 黑匣子 | 记录 AI 做了什么，便于排查和审计 | 操作日志、diff、trace、失败记录 |

> **一句话**：模型给能力，Harness 给秩序。

### 2.2 五件套背后的设计原则：前馈 / 反馈 × 计算型 / 推断型

业界通用的细化框架（Thoughtworks / martinfowler.com）把 Harness 拆成行动前的 **Guides（前馈控制）** 与行动后的 **Sensors（反馈控制）**，并区分「确定性程序」与「模型判断」：

|  | **计算型 Computational**（确定性程序，优先使用） | **推断型 Inferential**（需模型语义判断，成本高） |
| --- | --- | --- |
| **Guides 前馈**（行动前，提高一次做对的概率） | LSP、脚手架、命令脚本、确定性上下文注入 | `AGENTS.md`、Skill、需求规格、角色与边界 |
| **Sensors 反馈**（行动后，让 Agent 自纠） | 编译、单测、类型检查、结构测试、schema 校验 | AI 代码评审 Agent、LLM-as-Judge、人工抽检 |

> **选型铁律**：**能用确定性程序发出信号的问题，绝不交给模型判断**；且反馈信号应为 LLM 可读——例如自定义 Linter 报错里直接附带修复指令。只有 Guides 会「规则写了却不知生效没有」，只有 Sensors 会「同一个错误反复犯」。

**图 3｜五件套 × 前馈/反馈的角色归位**

```mermaid
quadrantChart
    title Harness 组件的四象限定位
    x-axis "计算型 Computational（确定性程序）" --> "推断型 Inferential（模型判断）"
    y-axis "行动后 Sensors（反馈控制）" --> "行动前 Guides（前馈控制）"
    quadrant-1 "推断型引导：规则 / Skill / 规格"
    quadrant-2 "计算型引导：脚手架 / 脚本 / 校验前置"
    quadrant-3 "计算型反馈：测试 / Lint / Schema 校验"
    quadrant-4 "推断型反馈：AI 评审 / LLM-as-Judge"
    "AGENTS.md / Skill": [0.76, 0.80]
    "脚手架 / 命令脚本": [0.24, 0.78]
    "测试 / Lint / Schema": [0.22, 0.24]
    "AI 评审 Agent": [0.80, 0.22]
```

### 2.3 作用域对齐：不要混淆三层 Harness

| 作用域 | 谁构建 | 包含什么 |
| --- | --- | --- |
| **产品内置 Harness** | Agent 厂商 | 系统提示、代码检索、内置工具与编排（如 Claude Code、Codex CLI） |
| **用户侧 Outer Harness** | 使用 Agent 的团队 | 针对本仓库 / 本业务追加的规则、脚本、门禁、沙箱、评测——**大多数团队真正该做的是这一层** |
| **组织级 Enterprise Harness** | 平台 / 效能团队 | 统一 MCP 工具、权限策略、Trace 与治理体系 |

---

## 三、完整工作流：一次任务如何被「驾驭」

**图 4｜单次任务的控制回路（①–⑥ 对应标准执行链）**

```mermaid
flowchart TD
    A["① 任务输入<br/>人类给出目标 + 约束<br/>例：给 FAPMTest 授权接口加维度成员校验"]
    B["② Agent 规划<br/>拆步骤 · 选工具 · 读上下文"]
    C["③ 受控执行<br/>调工具：读文件 / 改代码 / 跑测试<br/>（经权限与沙箱网关）"]
    D["④ Verification 验证<br/>测试 / lint / schema / 人工抽检"]
    A --> B --> C --> D
    D -->|"通过"| E["⑤ 交付 + 留痕<br/>diff / 日志 / 结果 / Trace"]
    D -->|"失败"| F["⑥ Feedback 回灌模型<br/>结构化报错 → 自我纠正"]
    F -->|"重试 N 次"| B
    F -->|"超限"| G["转人工 / 死信告警<br/>停机并报告，绝不猜「可能成功了」"]
```

**和「死信队列」的类比（可靠性链路是同一套思路）**：

| Harness 机制 | 消息队列类比 |
| --- | --- |
| **Feedback + 重试** | 消费失败重试 |
| **Verification 超限转人工** | 死信队列 + 告警 |
| **Constraints 限制范围** | 权限 / 白名单 |
| **Observability 留痕** | 审计日志 |

> **一句话**：Harness Engineering 就是**给 AI Agent 建一套「重试 → 验证 → 死信 → 人工」的可靠性链路**。

### 3.1 进阶闭环：Steering Loop（让 Harness 越用越稳）

单次自纠只是半个闭环；真正的「工程化」是**跨任务把 badcase 永久写进环境**——人掌舵，改的是规则 / 工具 / 校验器，而不只是改一次代码。

**图 5｜一次重复错误如何沉淀为永久修复**

```mermaid
sequenceDiagram
    participant Dev as 工程师（掌舵）
    participant Ag as Coding Agent
    participant H as Harness（Guides + 工具）
    participant S as Sensors（校验器）
    participant T as Trace / Eval 系统
    Dev->>Ag: 任务：修复订单服务超时 Bug
    Ag->>H: 执行 pytest --all（项目禁用命令）
    S-->>Ag: 报错：请使用 make test-unit
    Ag->>H: 再次尝试同类命令 → 再次失败
    T-->>Dev: 告警：同一失败模式本周第 2 次
    Note over Dev,H: 触发 Steering Loop：改环境，不是再试一次
    Dev->>H: ① AGENTS.md 增补一行口径 ② 提供快检脚本 ③ 报错附带修复指引
    Dev->>Ag: 用改进后的 Harness 重跑同一任务
    Ag->>H: 直接调用 make test-unit
    S-->>Ag: 通过（结构化结果 + 覆盖率）
    Ag->>Dev: 提交 PR，附带验证证据与 Trace
    T-->>Dev: 固化该 badcase 为 Eval 回归用例
```

> **关键做法**：`Trace → 失败模式聚类 → 每次只改一处 Harness → 重跑 Eval → 固化 badcase`（LangChain 刻意把旋钮收窄到 System Prompt、Tools、Middleware 三个，旋钮越多越难归因）。

---

## 四、真实项目怎么用：三层落地

### 第 1 层：编码 Agent 的 Harness（最典型）

**图 6｜编码闭环**

```mermaid
flowchart LR
    A["输入<br/>需求描述 + 可改文件范围"] --> B["读代码 → 改代码"]
    B --> C["编译 / 测试 / Lint"]
    C -->|"失败：日志回传模型"| B
    C -->|"通过"| D["输出 git diff → 人工 review → 可回滚"]
```

**约束（Constraints）举例**：
- 只允许修改 `src/main/java/**`，禁止改 `pom.xml` 和配置；
- 禁止执行 `rm`、`DROP TABLE` 等破坏性命令；
- 必须走 `git diff` 输出变更，人工可回滚。

**让 Agent 一次做对的三个工程动作**（`AGENTS.md` 每一行都对应一次真实错误，而非通用最佳实践）：

```markdown
# AGENTS.md（节选示意）
## 唯一命令口径
- 单测：`make test-unit`（禁止 `pytest --all`，耗时 >10min）；快检：`./.agents/scripts/quick_check.sh <dir>`
## 架构红线
- 依赖方向只允许 API → Service → Repository，禁止在 repo 层调用 HTTP 客户端
## 交付要求
- 每个 PR 附：改动说明、验证命令及结果、风险与回滚方式
- 详细约定见 docs/architecture.md、docs/SECURITY.md（按需读取，不要一次全读）
```

```python
# tests/architecture_test.py（教学示意）：确定性结构围栏，报错自带修复指引
import ast, pathlib

def test_layer_dependency():
    violations = []
    for path in pathlib.Path("src/api").rglob("*.py"):
        for node in ast.walk(ast.parse(path.read_text(encoding="utf-8"))):
            if isinstance(node, ast.ImportFrom) and (node.module or "").startswith("src.repo"):
                violations.append(f"{path}:{node.lineno} 违规导入 {node.module}；"
                                  "请经 Service 层调用，参考 docs/architecture.md")
    assert not violations, "\n".join(violations)
```

> 另外要**让 Agent 看得见运行时**：接入浏览器 DevTools（DOM 快照 / 截图）、日志与指标，让它自己复现 Bug、验证修复，而不是靠人肉贴报错。

### 第 2 层：生产系统的 AI 调用 Harness（如 Spring AI 接大模型）

**图 7｜包在 ChatClient 之外的工程层**

```mermaid
flowchart LR
    U["用户请求"] --> GATE7
    subgraph GATE7["Harness（你写的工程代码）"]
        direction TB
        A["① 输入校验<br/>prompt 注入防护 · 敏感词过滤"]
        B["② 限流<br/>Semaphore / 令牌桶<br/>（如 ConcurrentLimiter）"]
        C["③ 超时 + 重试<br/>临时故障重试，超限转降级"]
        D["④ 结构化输出校验<br/>JSON Schema 校验"]
        E["⑤ 结果兜底<br/>失败 → 重试 / 安全默认值"]
        F["⑥ 留痕<br/>审计日志 · token 统计 · 失败告警"]
        A --> B --> C --> D --> E --> F
    end
    GATE7 --> M["真正调模型<br/>Spring AI ChatClient"]
```

```java
// 教学示意：Harness 是包在模型外的那层工程代码，模型换了它不用大改
public GrantReq invokeWithHarness(String userPrompt, String operator) {
    inputGuard.check(userPrompt);                              // ① 输入校验
    if (!concurrentLimiter.tryAcquire(operator))               // ② 限流护栏
        return safeFallback("系统繁忙，请稍后重试");
    GrantReq req = null;
    try {
        String json = chatClient.prompt().user(userPrompt)     // ③ 超时 + 结构化输出
                                .call().content();
        req = schemaValidator.parseOrThrow(json, GrantReq.class);  // ④ Schema 校验
        return guardChain.execute(req, operator);              // ⑤ 兜底：走原有校验链
    } finally {
        auditLog.record(operator, userPrompt, req, cost, status);  // ⑥ 留痕
    }
}
```

> **关键**：**Harness 是「包在模型外面的那层工程代码」，不是模型本身。** 模型换了，Harness 不用大改；Harness 让「换模型」变得安全。

### 第 3 层：Agent 执行任务 Harness（强制「校验前置」）

当 AI 要**真正操作东西**（改数据库、发消息、提交表单）时，Harness 必须强制所有写操作走既有校验链。

**图 8｜写操作的强制闸门**

```mermaid
flowchart TD
    A["AI 生成操作意图<br/>例：给张三加管理员角色"] --> B["① 解析成结构化请求<br/>GrantReq"]
    B --> C["② 强制走原有校验链<br/>角色 / SOD / 账号 / 维度"]
    C -->|"校验不通过"| X["短路拒绝 + 错误回灌 / 告警"]
    C -->|"通过"| D["③ 强制限流（ConcurrentLimiter）"]
    D --> E["④ 权限检查：AI 是否有权执行"]
    E --> F["⑤ 落库前审计日志"]
    F --> G["执行：AI 只做「翻译」，不做「决策」"]
```

**按风险分级的人工介入点**（「人类掌舵」的具体落地）：

| 动作级别 | 例子 | 策略 |
| --- | --- | --- |
| 只读 | 查文档、查日志、查指标 | 自动放行（只读凭据、限目录） |
| 低风险写入 | 生成草稿、建分支 | 自动执行 + 事后留痕抽检 |
| 中风险 | 改配置、发对外消息、提交 PR | 人工审批后执行 |
| 高风险 | 删数据、动生产、密钥与鉴权 | **硬阻断，必须人工接管** |

> **安全铁律**：**「AI 只做翻译不做决策」——AI 生成的任何写操作，都必须走原有校验链，绝不能被模型绕过。**

---

## 五、与 FAPM 项目的直接串联

你的 FAPM 是权限管控平台，**Harness 思想其实已经体现在现有设计里**：

| Harness 要素 | FAPM 里的对应 | 说明 |
| --- | --- | --- |
| **Constraints 约束** | `HandlerChain`（角色 → SOD → 账号 → 维度成员） | 强制校验，失败短路 |
| **限流 / 护栏** | `ConcurrentLimiter`（Semaphore + 超时） | 防止请求过载 |
| **Feedback 反馈** | 校验失败抛异常 → 调用方收到错误 | 让上游 / 用户知道哪里错 |
| **Verification 验证** | 事务边界（NESTED 部分成功）、幂等 `biz_id` | 保证结果正确 |
| **Observability 观测** | 审计日志、`local_message` 状态机 | 留痕、可追溯 |
| **超限转人工** | `retry_count > MAX` → 告警 | 类似死信队列 |

**如果把 AI 接进 FAPM，Harness 这样设计**：

**图 9｜自然语言授权请求的 Harness 闸门**

```mermaid
flowchart TD
    A["用户自然语言<br/>「给研发部所有人加只读权限」"] --> B["Spring AI<br/>结构化输出 → GrantReq 列表"]
    B --> GATE9
    subgraph GATE9["Harness 闸门（复用现有能力）"]
        direction TB
        C1["① 参数标准化（trim / 大小写）"]
        C2["② HandlerChain 校验（角色 / SOD / 账号 / 维度）"]
        C3["③ ConcurrentLimiter 限流"]
        C4["④ 落库 + local_message 幂等（biz_id 唯一索引）"]
        C5["⑤ 审计日志 + 失败告警（retry_count 超限）"]
        C1 --> C2 --> C3 --> C4 --> C5
    end
    GATE9 -->|"AI 只做翻译不做决策"| D["授权落库 → 同步公服平台"]
```

---

## 六、业界真实案例参照

> 以下多为厂商复盘或第三方整理，按「实践参照」而非独立评测看待；各家统计口径不同，不宜直接横向排名。

| 团队 / 项目 | 关键 Harness 设计 | 公开结果 |
| --- | --- | --- |
| **OpenAI Codex 内部产品** | `AGENTS.md` 收敛为约 100 行目录 + 渐进式披露；结构测试围栏；接 Chrome DevTools 让 Agent 自验 UI；Agent-to-Agent 评审循环 | 5 个月约 **100 万行代码、约 1,500 PR、0 行人工手写代码**，估算耗时约 1/10 |
| **LangChain deepagents-cli** | **模型固定 `gpt-5.2-codex`，只改 Harness**：Plan-Build-Verify-Fix 闭环、环境上下文注入、死循环检测、PreCompletionChecklist 中间件、Trace 驱动迭代 | Terminal Bench 2.0（89 题）**52.8% → 66.5%（+13.7 分）**，Top 30 外进 Top 5 |
| **Stripe Minions** | 预热 devbox（约 10 秒就绪、与生产隔离）；Agent 循环与确定性例程交错编排；Toolshed 中央 MCP 服务（400+ 工具）；Blueprints 用代码定义工作流 | 早期约 **1,300+ PR/周**（全部 Agent 写代码、人审）；2026-08 披露约 7,000 PR/周、占全公司约 30% |
| **Anthropic 长跑 Agent** | 双 Agent 架构（初始化 + 编码）；`claude-progress.txt` 进度文件 + JSON 特性清单 | 解决跨上下文窗口的「失忆」与「声称已完成」 |

**四个共同点**：环境先于提示（把项目改造成 Agent 可读）、确定性优先于模型判断、状态外置保障长跑、人只掌舵目标与关键审批。

> **成本边界提醒**：独立对照实验显示，对已很强的模型，加 Harness 可能带来约 10.5 倍 token、3 倍耗时、7 倍成本而成功率不变；但对成本优化型小模型，却能把 3/10 提升到 10/10 且单次成本更低。**是否值得取决于模型档位与任务性质，不是通用乘数。**

---

## 七、落地路线图与投入判断

**图 10｜分阶段演进（不要一上来就造平台）**

```mermaid
flowchart LR
    S0["Stage 0 · 定验收<br/>选 1 个高频、有明确通过/失败标准的任务"]
    S1["Stage 1 · 真相源<br/>AGENTS.md 最小版：命令口径 + 红线 + 文档索引"]
    S2["Stage 2 · 最小闭环<br/>沙箱 + 快检脚本 + 测试/Lint 反馈"]
    S3["Stage 3 · 可观测<br/>全量 Trace + 失败模式记录与成本统计"]
    S4["Stage 4 · 硬围栏<br/>结构测试 / 权限策略 / 审批闸门"]
    S5["Stage 5 · 数据飞轮<br/>Eval 集 + Trace 聚类 + 持续改 Harness"]
    S0 --> S1 --> S2 --> S3 --> S4 --> S5
    style S0 fill:#ecfdf3,stroke:#16a34a
    style S5 fill:#eef2ff,stroke:#4f6ef7
```

**该不该投入重 Harness？**

| 判断条件 | 建议 |
| --- | --- |
| 没有可自动判定的验收标准 | **先补验收标准**，别急着上 Agent；需求没说清，任何传感器都兜不住 |
| 单步、低风险任务 | 轻量即可：一条清晰 Prompt + 一个工具，上重 Harness 反而亏 |
| 多步 / 长周期 / 跨会话 | 至少做到 Stage 2，让 Agent 能自纠一次 |
| 失败代价高（生产写操作、合规、资损） | 完整 Harness：硬边界 + 审批 + 审计 + 沙箱 + 回滚 + 全量 Trace |

---

## 八、速记表 · 面试话术 · 延伸追问

### 8.1 速记表

| 考点 | 一句话 |
| --- | --- |
| **是什么** | 给 AI Agent 套「挽具」的工程范式，让它可控、可验、可追溯；`Agent = Model + Harness` |
| **为什么需要** | 模型是概率性的，需要工程手段把「能跑」变成「稳定交付」 |
| **五大组件** | **Tooling 给手、Constraints 给缰绳、Feedback 给眼睛、Verification 给验收员、Observability 给黑匣子** |
| **设计铁律** | 确定性程序优先于模型判断；**能用代码校验，就不靠提示词祈祷** |
| **一句话本质** | **模型给能力，Harness 给秩序** |
| **和 MQ 类比** | Feedback 重试 ≈ 消费重试；超限转人工 ≈ 死信队列 |
| **安全铁律** | **AI 只做翻译不做决策，写操作必须走原有校验链** |
| **工作准则** | 每犯一次错就工程化一个方案，让它永不再犯（改环境，不是只改一次代码） |
| **代价** | 前期投入大、过度约束扼杀灵活性、需持续维护、不是银弹 |
| **FAPM 落地** | `HandlerChain`=约束、`ConcurrentLimiter`=护栏、审计 / `local_message`=观测 |

### 8.2 面试话术（直接背）

> "Harness Engineering 不是框架，是一种工程范式。**模型像一匹有力的马，能跑但不确定；Harness 就是挽具，用工程化方式给它套上工具、约束、反馈、验证和观测，让它能稳定干活。**
>
> 具体五件套：**Tooling 给它手**（可调用的工具）、**Constraints 给它缰绳**（限制能做什么）、**Feedback 给它眼睛**（把报错回传模型自我纠正）、**Verification 给它验收员**（独立判断是否真做对）、**Observability 给它黑匣子**（记录做了什么）。设计上优先用确定性程序做校验，能用代码拦住的就不交给模型判断。
>
> 它解决的是**模型输出概率性、不能直接用在生产里**的问题。Harness 用「重试 → 验证 → 死信 → 人工」的可靠性链路兜住它——思路和消息队列的可靠性保障完全一样。
>
> 我们 FAPM 里其实已经在用 Harness 思想：`HandlerChain` 是约束、`ConcurrentLimiter` 是限流护栏、审计日志和 `local_message` 是观测留痕。如果接 Spring AI 做自然语言转授权，**核心安全点是 AI 只做翻译不做决策，生成的写操作必须强制走原有校验链和限流**，绝不能绕过。"

### 8.3 延伸追问（下一步可深挖）

1. AI Agent 的 Harness 具体实现（工具注册、约束拦截、反馈闭环的代码结构）；
2. Verification 层怎么设计（单元测试、schema 校验、LLM-as-Judge 的利弊）；
3. Constraints 的安全边界（提示注入防护、工具权限白名单、沙箱）；
4. Harness 与 MCP / Tool Calling 的关系（工具调用是 Harness 的一部分）；
5. Harness 的可观测性（trace、token 成本、失败率监控）；
6. 不同模型强度下的 Harness 设计差异（弱模型多兜底，强模型可简化）。

### 8.4 与本工作区其他笔记的关系

`RAG` 管「知道什么」，`MCP` 管「怎么连」，`Skill` 管「怎么做」，**Harness 管「怎么在真实世界里被约束着、可验证地一直做对」**——把前三者连同测试、权限、观测编排成一套可持续运行的控制系统。

---

## 参考资料

1. Mitchell Hashimoto — *My AI Adoption Journey*（Step 5: Engineer the Harness）：https://mitchellh.com/writing/my-ai-adoption-journey
2. OpenAI — *Harness engineering: leveraging Codex in an agent-first world*：https://www.openai.com/index/harness-engineering
3. Birgitta Böckeler（Thoughtworks / martinfowler.com）— *Harness engineering for coding agent users*：https://martinfowler.com/articles/harness-engineering.html
4. LangChain — *Improving Deep Agents with harness engineering*：https://blog.langchain.com/improving-deep-agents-with-harness-engineering/
5. Stripe — *Minions: Stripe's one-shot, end-to-end coding agents*：https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents
6. Anthropic — *Effective harnesses for long-running agents*（2025-11）
7. 基准素材：`D:\code\AI-\大语言模型基础知识\什么是Harness Engineering.md`

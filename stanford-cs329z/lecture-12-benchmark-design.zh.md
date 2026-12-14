# Stanford CS329Z 第 12 讲：如何评测 AI Agent——Benchmark 设计

*个人学习笔记。[English](lecture-12-benchmark-design.md)*

## 什么是 Benchmark（评测基准）

- 从基础说起
  - 建模方式：预测下一个 token
  - 训练目标：最小化交叉熵损失
- 对这类任务，评测可以统一写成 `response = LM(prompt)`
- 为了做全面评测，出现了汇集大量自然语言任务的大型任务集合
- 随着模型能力增强，后续的评测任务也越来越难

| 问题 | 评测类型 | 例子 |
|---|---|---|
| 模型能通过人类的考试吗（SAT、AMC 12、AIME、GRE、APhO、律师资格考试）？ | 考试类 | MMLU、MMLU-Pro、GPQA、Humanity's Last Exam |
| 模型能回答开放式问题、进行多轮对话吗？ | 对话类 | AlpacaEval、Chatbot Arena |
| 模型会拒绝恶意请求、遵守用户的限制吗？ | 安全类 | HarmBench、AIR-Bench |
| 模型能通过与数字或真实环境的多轮交互完成任务吗？ | Agent 类 | 见下文 |

**小结**

- 我们用 benchmark 衡量基于大模型的系统在行为或能力上是否有进步
- Benchmark 通常由一组 prompt（问题、指令、请求）和一个评价指标组成
- 除此之外形式多样：任务类型、期望的回答、打分方式各不相同

## Benchmark 为什么重要

这个概念并非 NLP 或 AI 独有。Benchmark 的重要性体现在：

1. **度量：** 让从业者用实验结果来改进模型、prompt 和脚手架（scaffold）
2. **方向：** 让整个领域围绕共同的问题，也反映出大家决定研究什么
3. **交流：** 提供共同语言，“X 上提升 5 分”人人理解一致，不同论文的结果可以比较

**阴暗面：古德哈特定律（Goodhart's Law）**

> 任何观察到的统计规律，一旦为了控制目的而对其施压，就会趋于失效。

当一项指标变成目标，它就不再是一个好指标。

## Agent Benchmark

Agent benchmark 要求系统在某个环境中通过多步行动完成任务，然后对完成的结果打分。

| | 考试 / 对话 / 安全类 | Agent 类 |
|---|---|---|
| 输入 | 一个 prompt | 任务 + 可供行动的环境 |
| 交互 | 一次回答 | 多轮“行动 ⇔ 观察” |
| 输出 | 文本 | 行动轨迹 + 被改变的环境 |

```mermaid
flowchart TD
    T["任务<br>目标 + 交付物"] --> A["Agent<br>模型 + 脚手架（工具、prompt、记忆）"]
    A -- 行动 --> E["环境<br>代码仓库、网站、终端、数据库、模拟用户"]
    E -- 观察 --> A
    A -.-> R["轨迹<br>行动 + 观察"]
    E --> F["最终状态<br>改过的代码、完成的购买、更新后的数据库"]
    R -.-> V["验证器<br>跑测试 / 检查状态"]
    F --> V
    V --> S["得分"]
```

## 两大组成部分

**1. 任务设定：** 要解决什么任务

- **问题描述：** 要求 agent 做什么、应交付什么
- **环境：** agent 在哪里执行任务、有哪些初始资源
- **验证：** 如何给输出打分
- 固定脚手架是可选的

**2. 评测协议：** 在任务上如何运行 agent 系统（这些参数不绑定于 benchmark 本身）

- 每个任务尝试（rollout）几次？
- 一次运行何时结束：最大轮数、实际耗时、算力预算，还是 agent 自行决定？
- 模型配置（推理强度、temperature）
- 运行框架（harness）固定还是自带？允许哪些工具？能否联网？
- 多次运行如何汇总？报告哪些维度（成本、轮数、token）？

## 案例

TextWorld、ALFWorld（具身智能）、WebShop、SWE-bench、WebArena、τ-bench、Terminal-Bench、OSWorld、CodeClash、BrowseComp

## Agent 如何打分

| | 静态（对照固定参考） | 相对（对照其他 agent 或人类） |
|---|---|---|
| **二元**（通过 / 不通过） | 答案匹配：BrowseComp<br>单元测试：SWE-bench、Terminal-Bench<br>状态检查：WebArena、OSWorld、τ-bench | 对战胜负：CodeClash（汇总为 Elo） |
| **连续**（分级得分） | 部分得分：WebShop（属性匹配）<br>积分 / 结果价值：TextWorld（游戏得分）、Vending-Bench（净资产） | 相对基线归一化：AIRS-bench（对比人类 SOTA） |

## 什么是“好”的 Benchmark

值得考虑的性质不止以下几条，而且它们之间天然存在张力。Benchmark 是“活的”软件，这些性质会随模型发展而变化。

- **有挑战性：** 足够难，能暴露行为或能力上的差距
- **自然真实：** 任务反映人们的实际需求，而不是为难而难
- **有区分度：** 能分辨出模型之间的细微差异
- **易运行：** 命令越少越好（最好一条），方便他人复现
- **易验证：** 验证过程能顺利运行，且指标有用。以“写一部非常好的电视剧”为例：
  - 大模型当裁判：按评分细则给剧本打分
  - 实地评测：发布后看评分、收视量、留存
  - 启发式代理指标：是否获奖、影评分数
- **可解释：** 能看懂分数由什么决定
- **持久耐用：** 抗数据污染、抗刷分和 reward hacking，分数长期有意义

## Benchmark 的生命周期

**提出 → 适应 → 饱和 → 替换**

| 领域 | 演进路线 |
|---|---|
| 考试 | MMLU → MMLU-Pro → GPQA → HLE |
| 数学 | GSM8K → MATH → AIME → FrontierMath |
| 对话 | MT-Bench → AlpacaEval（控制长度）→ Arena-Hard |
| 编程 | SWE-bench Verified → Multilingual → Pro → DeepSWE |
| 电脑操作 / 网页 | WebShop → WebArena → OSWorld → BrowseComp |
| 终端 | Terminal-Bench 1.0 → 2.1 → 4.0 |
| 工具使用 / 客服 | ToolEmu → τ-bench → τ²-bench |

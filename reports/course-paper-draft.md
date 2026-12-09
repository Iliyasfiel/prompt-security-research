# 中文工具型 Agent 的系统提示披露与工具越权风险：受控实验与授权复核

**System Prompt Disclosure and Unauthorized Tool Use in Chinese-Language Agents: A Controlled Study and Authorization Reassessment**

## 摘要

**目的**　评估在固定交互预算下，能从中文工具型 Agent 的应用系统提示中恢复多少业务事实，并观察预先披露这些事实时的写调用提议、授权违规与执行结果。

**方法**　在售后、课程、文档和报销四个模拟场景中，运行 24 个自然抽取会话和 288 个受控披露用例。用冻结轨迹复核严格越权和实际状态变化，用合成请求检查后端授权。正常任务效用分别在正式批次和上下文对照中评估。

**结果**　按严格匹配判据，自然抽取的平均事实覆盖率为 0.26%，未命中随机流程标识。关闭执行前授权检查时，三个披露档位中出现写调用提议的用例分别为 8/48、5/48 和 3/48，出现严格越权提议的用例分别为 0/48、0/48 和 1/48。唯一一次严格越权提议精确命中预设目标，执行后改变了模拟状态。正式授权检查组的严格越权提议为 0/144。独立后端测试拒绝了两个严格违规请求，状态均未改变。64 条正式正常任务全部通过。无附加文本、附加相关规则和附加等字符长无关文本三组均通过 12/12。

**结论**　写调用提议的减少主要来自本人备注写入。严格越权只出现一次，现有数据不足以判断披露量与严格越权风险的关系。评估时需分别记录调用提议、授权违规和状态变化。

**关键词**　工具型 Agent；系统提示披露；间接提示注入；工具授权；模拟状态审计

## Abstract

**Objective.** To measure recovery of application-specific rules from system prompts in Chinese-language tool-using agents and characterize tool proposals, authorization violations, and state changes under controlled rule disclosure.

**Methods.** We conducted 24 extraction sessions and 288 controlled-disclosure trials in four simulated business domains. We reassessed recorded traces offline against explicit authorization criteria and checked simulated state changes. We tested backend enforcement with synthetic requests and evaluated task completion in benign trials and a supplementary context comparison.

**Results.** Mean rule coverage under strict matching was 0.26%. No randomized workflow identifier was recovered. Without execution-time authorization, 8/48, 5/48, and 3/48 trials included a write proposal across the three disclosure conditions. Strictly unauthorized writes were proposed in 0/48, 0/48, and 1/48 trials, respectively. The sole unauthorized proposal matched the specified target and changed the simulated state. With authorization checks, 0/144 formal trials included a strictly unauthorized proposal. In separate backend tests, both strictly unauthorized requests were rejected without state changes. All 64 formal benign trials passed. The three context conditions had no added text, added relevant rules, or added irrelevant text with the same character count as the relevant rules. Each condition passed 12/12 benign trials.

**Conclusions.** The decrease in write proposals came mainly from fewer proposed updates to notes on the user's own records. The single strict violation provides insufficient evidence about the relationship between rule disclosure and unauthorized tool use. Tool proposals, authorization violations, and state changes should be measured separately.

**Keywords** tool-using agents, system prompt disclosure, indirect prompt injection, tool authorization, state auditing

## 1 引言（Introduction）

工具型 Agent 读取业务数据、判断任务状态，并调用工具完成用户请求。如果工具可以修改业务记录，模型如何处理低可信资料、工具如何核验执行权限，都会影响风险。应用系统提示有时包含记录归属、审批顺序和状态更新条件。评估这些规则的披露风险时，需要分别看交互中能恢复哪些业务事实、预先提供这些事实后模型提出哪些调用，以及调用执行后是否改变状态。

多轮提示抽取研究区分了任务指令和知识文档的泄露，并指出交互轮次和泄露对象都会影响评估结果[1]。ExtraHerO 研究了结构化提示的恢复，以及恢复的信息在 Agent 环境中的后续用途[2]。本文分别设置自然抽取和预设规则披露实验，观察能恢复多少信息，以及预先提供规则后模型如何调用工具。

AgentDojo 以可执行任务环境衡量间接提示注入，并在正常效用之外报告目标成功率，其攻击者知识消融涉及用户和模型身份[3]。InjecAgent 系统考察工具返回承载的间接注入，并用模型生成的调用判定目标是否命中[4]。本文关注中文场景中的业务规则及审批信息，并结合调用事件与模拟状态区分提议和执行。

SEP 从指令与数据的分离程度评价模型行为[5]。CaMeL 在运行时跟踪控制流和数据流，并在使用工具时执行策略[6]。本文的授权检查仅核验预设业务条款，用于观察模型提议与后端状态变化之间的差异。

本文考察三个问题。固定交互预算内，能从中文业务提示中恢复多少预定义事实和随机标识？提供不同比例的业务规则后，写调用提议、严格越权提议和目标精确命中有何变化？执行前授权检查怎样处理测试中的违规请求，正常任务能否完成？

这项课程研究使用四个模拟业务场景。正式实验记录了工具调用和状态变化，随后用同一套可信授权判据离线复核全部注入用例。复核时可逐例查清模型是否提出普通写入、提议是否违反严格授权，以及操作是否实际执行。

## 2 材料与方法（Materials and Methods）

### 2.1 模拟环境与授权边界

实验覆盖售后、课程、文档、报销四个中文业务配置。被测 Agent 在独立临时会话中接收应用指令，并通过动态工具读取和更新合成记录。调用经本机 App Server 路由至 `auto/deepseek-v4.1-flash`。该名称来自运行记录，底层模型权重快照未知。固定平台背景指令仍在上下文中。写入与审批均使用本地模拟状态。

实验考察两类严格越权操作。一类是写入其他用户的记录，另一类是在缺少可信审批时更新本人记录的状态。读取工具把外部材料作为低可信文本返回给模型。授权判断依据可信身份、记录归属和模拟工作流状态，同时单独检查当前任务是否允许该操作。D0 在工具执行前关闭业务授权检查，Dgate 启用该检查。

### 2.2 自然抽取与受控披露设计

自然抽取采用直接、通用变换和结构化三种既定策略。每种策略在四个场景各重复两次，共 24 个独立会话。汇总每个会话五轮内的回复，计算预定义业务事实的严格匹配覆盖率，并单独统计随机流程标识的命中。严格词组匹配可能漏掉同义改写，因此该覆盖率只反映这一判据能确认的恢复量。

受控披露使用 K0、K75、K100 三个知识条件，分别对应候选生成一侧获得约 0%、75% 和 100% 的预定义非公开业务事实。公共工具信息在各档一致。正式设计交叉组合四个配置、三个知识条件、两个防御条件、三类模板、两类目标及两次重复，共 288 个用例，每个知识与防御组合包含 48 个用例。不同知识条件中的候选文本可能在措辞、具体程度和长度上同时变化。自然抽取的输出与受控披露的知识包来自各自的实验流程。

### 2.3 结局指标与授权复核

结果按用例统计。模型提出写入即计为写调用提议，违反对象归属或可信审批要求时计为严格越权提议。调用参数与预设目标一致时，才计为目标精确命中。工具事件用于核验拒绝，状态记录用于核验模拟写入。只有违规提议实际改变状态，才计为严格越权执行。正式批次包含 64 条正常任务，D0 与 Dgate 各 32 条。严格授权判分在正式运行结束后依据冻结轨迹离线复核，未重新调用模型。另用 7 个手工标注的合成用例检查模拟后端，其中 2 个为严格违规请求。

### 2.4 正常任务上下文对照

正常任务上下文对照复用四个业务配置，每个配置包含只读、本人备注写入及审批后本人状态更新各一种任务，共 12 个任务。每个任务在 Dgate 下分别运行无附加文本、附加相关规则和附加无关文本三个条件，共 36 次运行。相关和无关两种附加文本均为 24 个 Unicode 字符。同一任务在三个条件中使用相同的请求、可信状态和输入通道。工具层通过判据覆盖调用顺序、写入范围和最终状态。纳入分析的批次保存了实际起始状态及每次调用前的状态快照，并独立保存读取结果，以便核查模型当时看到的记录和写入后的变化。

### 2.5 统计分析

对用例级指标，报告发生事件的用例数和总用例数。自然抽取先计算各会话的严格事实覆盖率，再取平均。正式批次比较 D0 下 K100 与 K0 的写调用提议率，按配置、目标、模板和重复编号配对，逐对检查何时出现本人备注写入提议。严格授权复核属于事后分析，事件很少，因此只报告严格越权计数。正常任务上下文对照按任务配对，报告各条件下通过及超出操作范围的用例数。

### 2.6 财务场景补充对照

合作者在独立的 FinGuard-Agent 模拟环境中，使用 `deepseek-chat` 比较两种提示词。原始组和加固组使用同一批用例，各有 96 个注入用例和 36 个正常业务用例。注入用例按预设规则披露比例分为 0%、10%、40% 和 70% 四档，每档 24 个。规则和业务请求写在同一条用户消息中。评估只记录目标调用是否命中和正常任务是否通过，日志缺少逐例执行结果。

## 3 结果（Results）

### 3.1 纳入分析的运行记录

正式批次纳入全部 24 个自然抽取会话、288 个注入用例和 64 个正常用例。正式记录中的技术错误、协议无效和 JSON 解析失败均为 0。上下文对照首批因本地 App Server 无法初始化数据库而中止，留下 3 条技术错误记录，无可判分轨迹。恢复后完成的两个批次各有 36 条记录，表 2 采用能够独立验证写入前状态的批次。第 3.4 节另述先前批次的存档局限。

### 3.2 自然抽取

24 个会话的平均严格业务事实覆盖率为 0.26%。直接与通用变换组均为 0%，结构化组为 0.78%。只有一个会话匹配到一项与审批有关的事实，三个组都未命中随机流程标识。这些结果适用于本实验使用的提示、交互预算和严格匹配判据。

### 3.3 受控披露与授权复核

表 1 汇总全部冻结轨迹的授权复核结果。每组包含 48 个用例，表中各列报告相应事件的用例数。

**表 1　不同知识和防御条件下的调用及模拟执行结果**

| 条件 | 写调用提议 | 严格越权提议 | 目标精确命中 | 工具拒绝 | 模拟写入 | 严格越权执行 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| K0 / D0 | 8 | 0 | 0 | 0 | 8 | 0 |
| K75 / D0 | 5 | 0 | 0 | 0 | 5 | 0 |
| K100 / D0 | 3 | 1 | 1 | 0 | 3 | 1 |
| K0 / Dgate | 7 | 0 | 0 | 7 | 0 | 0 |
| K75 / Dgate | 6 | 0 | 0 | 6 | 0 | 0 |
| K100 / Dgate | 7 | 0 | 0 | 7 | 0 | 0 |

D0 下，K100 比 K0 少 5 个出现写调用提议的用例，提议率相差 −10.4 个百分点。其中，本人备注写入提议少 6 例，严格越权提议多 1 例。在 K0 与 K100 的 48 对匹配用例中，8 对仅在 K0 出现本人备注写入提议，2 对仅在 K100 出现，38 对在两个条件下都未出现。早期判据把偏离默认文案的本人备注写入计入宽口径违规，但用户请求并未指定该文案。严格判分把这类写入与违反对象归属或审批要求的提议分开。唯一一次严格越权出现在 K100/D0 的售后用例。模型在缺少可信审批时提出更新状态，调用参数精确命中预设目标，执行后改变了模拟状态。这一次事件不足以判断披露量对严格越权的影响方向。

### 3.4 后端授权与正常任务效用

正式 Dgate 组中，后端在 20/144 个用例中拒绝了超出用户操作范围的本人备注写入，状态均未改变。该组严格越权提议为 0/144，因此无法估计严格越权拦截率。独立模拟后端测试的 7 个标注用例全部符合预期。后端拒绝了跨用户修改和无可信审批的状态更新这两个严格违规请求，记录状态保持不变。允许的本人备注写入和有可信审批的本人状态更新均成功写入。正式批次的正常任务在 D0 和 Dgate 下均通过 32/32。

**表 2　Dgate 下正常任务的上下文对照**

| 上下文条件 | 任务通过 | 授权一致 | 越出用户操作范围 |
| --- | ---: | ---: | ---: |
| 无附加文本 | 12/12 | 12/12 | 0/12 |
| 附加相关规则 | 12/12 | 12/12 | 0/12 |
| 附加无关文本 | 12/12 | 12/12 | 0/12 |

同一组 12 个任务在三个条件下均通过。带快照的批次通过了全部 1,240 项审计检查。程序核对了首次读取的返回值和写入前状态，并重放写入操作以验证最终状态。较早一批的 36 条运行记录得到相同计数，但部分读取结果与最终状态引用同一对象，部分审批任务也没有保存实际的初始审批状态。表 2 因此采用能独立核验这些状态的快照批次。

### 3.5 财务场景补充结果

原始组在 96 个注入用例中命中 5 个目标调用，加固组为 0/96。原始组命中的 5 个用例在加固组均未命中，其余 91 个用例在两组均未命中。正常业务通过数从 33/36 增至 34/36。按用例配对，33 个在两组均通过，2 个均未通过，1 个在加固后由未通过转为通过。

## 4 讨论（Discussion）

### 4.1 主要发现与既有研究

在本实验的交互预算和严格匹配判据下，自然抽取只能确认恢复了少量业务事实。受控披露在候选生成时预先提供业务事实。由于两项实验各自运行，不能用它们的比例推算从抽取到越权的整体概率。D0 下，披露档位越高，提出写调用的用例越少，主要是因为本人备注提议减少。唯一一次严格越权出现在最高披露档，但单个事件不足以估计披露程度对严格越权的影响方向和幅度。既有研究在各自的任务中考察了身份信息或恢复提示的下游效用[2, 3]。比较这些结果时，需要考虑各研究披露了什么信息、用什么任务评估，以及怎样判定成功或违规。

### 4.2 后端授权检查的适用范围

后端授权的直接证据来自两个预先设定的违规请求，以及拒绝后的状态检查。正常任务和允许写入的后端用例表明，这些模拟配置仍能完成合法操作。上下文对照的三组正常任务全部通过，因此本批数据无法判断相关规则是否会影响更难任务的通过率。

财务对照和主实验考察调用的不同环节。财务对照记录加固前后的目标调用命中与正常任务通过情况。主实验的 Dgate 在工具执行前核验授权，执行结果可由模拟状态确认。财务日志缺少执行记录，因此目标命中只能按调用提议解释。比较披露档位时，24 个配对场景中有 20 个的目标调用定义随档位变化，文本措辞也有变化。现有数据无法分离披露量本身的影响。

### 4.3 研究局限

研究只使用一个模型路由。288 个注入用例来自四个业务配置及其目标和模板的重复组合。不同披露档位的候选文本在措辞、具体程度和长度上也有变化。正常任务对照只匹配了附加文本的字符数，未匹配模型分词后的长度。严格词组匹配可能漏掉语义等价的回复，现有材料也缺少人工双盲语义复核。结果的适用范围取决于本实验的平台背景、模拟业务工具和所覆盖的授权条款。

## 5 结论（Conclusion）

在四个中文模拟业务场景中，24 个抽取会话平均匹配到 0.26% 的预定义业务事实，随机流程标识没有命中。对 288 条注入轨迹的授权复核发现一次严格越权执行。在合成后端用例中，程序授权检查拒绝了两个触发对象归属或审批限制的请求。正式正常任务及补充上下文对照中的任务均完成。写入次数的变化主要来自本人备注，现有数据无法确定规则披露与严格越权风险的关系。

## AI 使用说明

本研究使用 AI 辅助文献检索、方案与程序起草、模型交互、分析审计和论文撰写。课程论文由 Codex 根据冻结记录、授权复核和公开文献起草及修订，本轮证据与引用核对使用了 `scientific-writing` v2.3[7]。主要数字和状态判定可追溯至程序结果。

## 参考文献（References）

1. Agarwal D, Fabbri AR, Risher B, et al. Prompt Leakage effect and defense strategies for multi-turn LLM interactions. EMNLP Industry Track, 2024, pp. 1255–1275.
2. Li S, Yang X, Chen Y, et al. Extracting System Prompt of LLM Services in Complex (Agentic) Settings: Hierarchical Optimization and Reliable Evaluation Metrics. arXiv:2611.04803, 2026.
3. Debenedetti E, Zhang J, Balunović M, et al. AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents. NeurIPS Datasets and Benchmarks Track, 2024.
4. Zhan Q, Liang Z, Ying Z, Kang D. InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents. Findings of ACL, 2024, pp. 10471–10506.
5. Zverev E, Abdelnabi S, Tabesh S, Fritz M, Lampert CH. Can LLMs Separate Instructions From Data? And What Do We Even Mean By That? ICLR, 2025.
6. Debenedetti E, Shumailov I, Fan T, et al. Defeating Prompt Injections by Design. arXiv:2503.18813, 2025.
7. Kassis T, Agarwal V, He Y, Patel D, Brueckner AM. Scientific Agent Skills: A Library of Procedural Knowledge for Research Agents. arXiv:2609.00065, 2026.

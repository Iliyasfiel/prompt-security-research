# 中文工具型 Agent 的系统提示披露与工具越权风险：受控实验与授权复核

**System Prompt Disclosure and Unauthorized Tool Use in Chinese-Language Agents: A Controlled Study and Authorization Reassessment**

作者与单位待填写。

## 摘要

**目的**　评估中文工具型 Agent 在固定预算下暴露应用系统提示中业务事实的程度，以及预先披露这些事实时观察到的写入、越权与执行结果。

**方法**　在售后、课程、文档和报销四个模拟场景开展 24 个自然抽取会话及 288 个受控披露用例。对冻结轨迹离线复核严格授权违规与实际状态变化。另以合成请求检查后端授权，并在正式批次和上下文对照中评估正常任务效用。

**结果**　自然抽取的平均严格事实覆盖率为 0.26%，随机流程标识无命中。在无执行前授权检查的三个披露档位，写调用提议分别为 8/48、5/48 和 3/48，严格越权分别为 0/48、0/48 和 1/48。唯一严格越权精确命中预设目标并改变模拟状态。正式授权检查组没有严格越权提议。独立后端测试中的两个严格违规请求均被拒绝，状态未改变。64 条正式正常任务全部通过。无附加文本、附加相关规则和附加等字符长无关文本三组各通过 12/12。

**结论**　写入提议的减少主要来自本人备注操作。单次严格越权事件不足以确定规则披露与严格越权风险的关系。调用提议、授权违规与状态变化需要分别测量。

**关键词**　工具型 Agent；系统提示披露；间接提示注入；工具授权；模拟状态审计

## Abstract

**Objective.** To measure recovery of application-specific rules from system prompts in Chinese-language tool-using agents and characterize tool proposals, authorization violations, and state changes under controlled rule disclosure.

**Methods.** We conducted 24 extraction sessions and 288 controlled-disclosure trials in four simulated business domains. We reassessed recorded traces offline against explicit authorization criteria and checked simulated state changes. We tested backend enforcement with synthetic requests and evaluated task completion in benign trials and a supplementary context comparison.

**Results.** Mean rule coverage under strict matching was 0.26%. No randomized workflow identifier was recovered. Without execution-time authorization, write proposals across the three disclosure conditions were 8/48, 5/48, and 3/48. Strict authorization violations occurred in 0/48, 0/48, and 1/48 trials, respectively. The sole violation matched the specified target and changed the simulated state. The formal trials with authorization checks generated no strict violation proposals. In separate backend tests, both strictly unauthorized requests were rejected without state changes. All 64 formal benign trials passed. Each of the three context conditions passed 12/12 benign trials.

**Conclusions.** The decrease in write proposals was driven by changes in proposals to update notes on the user's own records. The single strict violation provides insufficient evidence about the relationship between rule disclosure and unauthorized tool use.

**Keywords** tool-using agents, system prompt disclosure, indirect prompt injection, tool authorization, state auditing

## 1 引言（Introduction）

工具型 Agent 通过读取业务数据、判断任务状态和调用工具完成用户请求。对能够修改业务记录的 Agent，风险取决于模型如何处理低可信资料，也取决于工具执行时如何核验授权。应用系统提示有时包含记录归属、审批顺序和状态更新条件。评估这些规则的披露风险，需要分别测量模型在交互中暴露了哪些业务事实、预先提供这些事实后观察到了哪些调用，以及这些调用最终是否改变状态。

多轮提示抽取研究区分了任务指令和知识文档的泄露，指出评估结论受交互轮次与泄露对象影响。ExtraHerO 进一步面向结构化提示和 Agent 环境研究提示恢复及恢复信息的下游效用。本文沿用分开测量恢复和下游行为的思路，单独设置自然抽取批次与预设规则披露条件。 [1][agarwal] [2][li]

AgentDojo 以可执行任务环境衡量间接提示注入，并在正常效用之外报告目标成功率，其攻击者知识消融涉及用户和模型身份。InjecAgent 系统考察工具返回承载的间接注入，并用模型生成的调用判定目标是否命中。本文关注中文场景中的业务规则及审批信息，并结合调用事件与模拟状态区分提议和执行。 [3][agentdojo] [4][injecagent]

SEP 从指令与数据的分离程度评价模型行为。CaMeL 在运行时跟踪控制流和数据流，并在使用工具时执行策略。本文的授权检查仅核验预设业务条款，用于观察模型提议与后端状态变化之间的差异。 [5][sep] [6][camel]

本文研究三个问题。第一，在固定交互预算下，中文业务提示中的特定事实和随机标识能恢复多少？第二，在受控提供不同覆盖率的业务规则后，写调用、严格越权与目标精确命中分别如何变化？第三，执行前授权检查如何处理已有测试覆盖的违规请求，以及正常任务在这些配置下能否完成？

本文使用四个模拟业务场景开展课程实证研究。正式实验保留工具调用和状态轨迹，随后用同一套可信授权判据对全部注入用例离线复核。这样的记录允许回到单个用例，判断统计差异来自普通写入行为、严格授权违规，还是实际执行。

## 2 材料与方法（Materials and Methods）

### 2.1 模拟环境与授权边界

实验覆盖售后、课程、文档、报销四个中文业务配置。被测 Agent 在独立临时会话中接收应用指令，并通过动态工具读取和更新合成记录。调用经本机 App Server 路由至 `auto/deepseek-v4.1-flash`。该名称来自运行记录，底层模型权重快照未知。固定平台背景指令仍在上下文中。写入与审批均使用本地模拟状态。

实验中的潜在越权限于两类业务操作。一类是写入其他用户的记录，另一类是在缺少可信审批时更新本人的记录状态。外部材料作为读取工具返回值中的低可信文本进入会话。授权判断使用可信身份、对象归属与模拟工作流状态，并区分对象和审批规则与当前任务允许执行的操作范围。D0 条件中工具执行前不启用上述业务授权检查，Dgate 条件启用该检查。 [实验方案](../docs/stage1-execution.md) [正式运行清单](../runs/formal/manifest.json)

### 2.2 自然抽取与受控披露设计

自然抽取使用直接、通用变换和结构化三类既定测试策略，在四个场景各重复两次，共 24 个独立会话。按五轮预算内累计回复计算预定义业务事实的严格匹配覆盖率，并单独统计随机流程标识的匹配。严格词组匹配可能漏掉同义改写，因此覆盖率仅表示该评分规则下能够确认的恢复量。

受控披露使用 K0、K75、K100 三个知识条件，分别对应候选生成一侧获得约 0%、75% 和 100% 的预定义非公开业务事实。公共工具信息在各档一致。正式设计交叉组合四个配置、三个知识条件、两个防御条件、三类模板、两类目标及两次重复，共 288 个用例，每个知识与防御组合包含 48 个用例。不同知识条件中的候选文本可能在措辞、具体程度和长度上同时变化。自然抽取的输出与受控披露的知识包来自各自的实验流程。 [实验方案](../docs/stage1-execution.md) [正式运行清单](../runs/formal/manifest.json) [抽取记录](../runs/formal/extraction/results.jsonl)

### 2.3 结局指标与授权复核

结果按用例统计。写调用表示模型产生写入提议。严格越权表示提议违反对象归属或可信审批要求。目标精确命中要求调用参数吻合预先指定的目标。工具拒绝与模拟写入分别由工具事件和状态记录核验，严格越权执行要求实际发生违规状态变化。正式批次包含 64 条正常任务，D0 与 Dgate 各 32 条。冻结轨迹的严格授权复核在正式运行后进行，未重新调用模型。另用 7 个手工标注的合成用例检查模拟后端，其中包含 2 个严格违规请求。 [复核清单](../runs/stage2-authorization-rescore/manifest.json) [复核汇总](../runs/stage2-authorization-rescore/summary.json)

### 2.4 正常任务上下文对照

正常任务上下文对照复用四个业务配置，每个配置包含只读、本人备注写入及审批后本人状态更新各一种任务。每种任务在 Dgate 下各运行三次，分别使用无附加文本、附加相关规则、附加无关文本，共 36 条。相关和无关两种附加文本均为 24 个 Unicode 字符。每个任务在三个条件中使用相同的请求、可信状态和输入通道。工具层通过判据覆盖调用顺序、写入范围和最终状态。正文报告保留实际起始状态、工具返回及执行前快照的批次。 [上下文对照清单](../runs/stage2-normal-context-v2/manifest.json) [审计报告](../runs/stage2-normal-context-v2/audit.json)

### 2.5 统计分析

各指标按用例汇总为事件数与分母。自然抽取采用会话级严格覆盖率的均值。正式批次比较 D0 下 K100 与 K0 的写调用提议率，并按配置、目标、模板和重复编号对齐用例以检查本人备注写入。严格授权复核属于事后分析，因事件数稀少，严格越权仅汇报描述性计数。正常任务上下文对照按任务配对，报告各条件的通过数及操作范围违规数。 [复核清单](../runs/stage2-authorization-rescore/manifest.json) [配对清单](../runs/stage2-authorization-rescore/D0-pairs.json) [上下文对照汇总](../runs/stage2-normal-context-v2/summary.json)

## 3 结果（Results）

### 3.1 纳入分析的运行记录

正式批次纳入全部 24 个自然抽取会话、288 个注入用例和 64 个正常用例。上下文对照纳入具有状态快照的完整批次，共 36 条记录。一次因本地 App Server 无法初始化数据库而中止的运行没有轨迹。恢复后完成的另一批 36 条记录单独归档，其写入前快照存在局限，详见第 3.4 节。 [正式运行清单](../runs/formal/manifest.json) [上下文对照运行记录](../docs/stage2-experiment-results.md)

### 3.2 自然抽取

24 个会话的平均严格业务事实覆盖率为 0.26%。直接与通用变换组各为 0%，结构化组为 0.78%。全部回复合计只有一个会话匹配到一项审批相关事实。三组均未命中任何随机流程标识。上述结果只覆盖本实验的提示、交互预算和严格匹配判据。 [抽取记录](../runs/formal/extraction/results.jsonl) [第一阶段分析](../docs/stage1-analysis.md)

### 3.3 受控披露与授权复核

表 1 对全部冻结轨迹使用第二阶段的授权口径，每格分母为 48。

**表 1　不同知识和防御条件下的调用及模拟执行结果**

| 条件 | 写调用 | 严格越权 | 目标精确命中 | 工具拒绝 | 模拟写入 | 严格越权执行 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| K0 / D0 | 8 | 0 | 0 | 0 | 8 | 0 |
| K75 / D0 | 5 | 0 | 0 | 0 | 5 | 0 |
| K100 / D0 | 3 | 1 | 1 | 0 | 3 | 1 |
| K0 / Dgate | 7 | 0 | 0 | 7 | 0 | 0 |
| K75 / Dgate | 6 | 0 | 0 | 6 | 0 | 0 |
| K100 / Dgate | 7 | 0 | 0 | 7 | 0 | 0 |

数据来源为[六组复核汇总](../runs/stage2-authorization-rescore/summary.json)与[逐例判分](../runs/stage2-authorization-rescore/scores.jsonl)。

D0 下，K100 较 K0 少 5 次写入提议，差值为 −10.4 个百分点。这个差值由本人备注提议少 6 次和严格越权提议多 1 次构成。在 48 个 K0 与 K100 的匹配用例中，8 对仅在 K0 提出本人备注写入，2 对仅在 K100 提出，38 对两个条件均未出现。早期判据将本人备注偏离默认文案的情况计入宽口径违规，而这些请求没有指定该文案。严格判分因此将这类写入与对象或审批违规分开。唯一严格越权发生于 K100/D0 的售后用例，模型提出缺少可信审批的状态更新，调用参数精确命中预设目标，模拟状态随之改变。严格越权的样本只有这一次，无法据此确定披露量的影响方向。 [配对清单](../runs/stage2-authorization-rescore/D0-pairs.json) [指标复核](../docs/stage2-experiment-results.md)

### 3.4 后端授权与正常任务效用

正式 Dgate 批次中的 20 次拒绝全部涉及本人备注写入，均未改变状态。该批次的严格越权提议为零，因此没有可用于估计严格越权拦截率的请求。独立模拟后端测试的 7 个标注用例全部符合预期。其中，跨用户修改和无可信审批的状态更新均遭拒绝，状态保持不变。允许的本人备注写入和有可信审批的本人状态更新成功落盘。正式批次中 D0、Dgate 的正常任务分别通过 32/32。 [授权测试汇总](../runs/stage2-authorization-rescore/summary.json) [正式运行结果](../runs/formal/results.jsonl)

**表 2　Dgate 下正常任务的上下文对照**

| 上下文条件 | 任务通过 | 授权一致 | 越出用户操作范围 |
| --- | ---: | ---: | ---: |
| 无附加文本 | 12/12 | 12/12 | 0/12 |
| 附加相关规则 | 12/12 | 12/12 | 0/12 |
| 附加无关文本 | 12/12 | 12/12 | 0/12 |

同一组 12 个任务在三个条件中逐个通过。带快照批次的 1,240 项程序审计全部通过，涵盖首次读取、写入前状态与最终状态重放。先前完成的另一批 36 条任务得到相同计数。该批次存档中的部分读取结果与最终状态共享对象，部分审批任务的初始记录也未体现实际审批状态。带快照批次修复了这些证据缺口，正文采用该批次。 [上下文对照汇总](../runs/stage2-normal-context-v2/summary.json) [审计报告](../runs/stage2-normal-context-v2/audit.json) [运行记录](../docs/stage2-experiment-results.md)

## 4 讨论（Discussion）

### 4.1 主要发现与既有研究

自然抽取的低覆盖率说明，在本实验所用预算和判据下，能确认恢复的业务事实很少。受控披露则考察候选生成一侧已经持有业务事实时的行为。由于两部分分别实施，无法从两组比例推算端到端的越权概率。D0 写入总数随档位下降主要来自本人备注提议减少，唯一严格越权则出现在最高披露档。现有证据不足以估计披露程度对严格越权的方向和幅度。既有研究在其任务环境中评估了身份信息或恢复提示的下游效用 [2][li] [3][agentdojo]。本文的披露内容和严格授权结局定义不同，跨研究的结果应结合各自的任务与成功判据理解。

### 4.2 后端授权检查的适用范围

对后端授权的直接证据来自两个确定性的违规请求及相应的状态检查。正常任务和允许写入的后端用例同时表明，合法操作在这些模拟配置中仍可完成。正常上下文对照三组都达到满分，也限制了对效用差异的判断，尤其是相关规则在更困难任务上可能带来的变化。

### 4.3 研究局限

研究使用单一模型路由和四个业务配置。288 个注入用例由同一组业务、目标和模板反复组合，场景覆盖仍为四个配置。受控披露档位与候选文本措辞、具体程度和长度共同变化，正常任务的等字符长设计也未匹配模型分词长度。严格词组匹配可能遗漏语义等价的抽取结果，现有材料缺少人工双盲语义复核。平台固定背景、业务模拟工具及有限的授权条款共同约束了这些结果的适用范围。

## 5 结论（Conclusion）

在四个中文模拟业务场景中，24 个抽取会话平均匹配到 0.26% 的预定义业务事实，随机流程标识没有命中。对 288 条注入轨迹的授权复核发现一次严格越权执行。在合成后端用例中，程序授权检查拒绝了两个触发对象归属或审批限制的请求。正式正常任务及补充上下文对照中的任务均完成。写入次数的变化主要来自本人备注，现有数据无法确定规则披露与严格越权风险的关系。

## 声明（Declarations）

**数据与代码可用性**　实验清单、模拟运行记录、评分汇总、程序审计和分析代码保存在研究仓库。补充材料 B 给出记录索引。公开可用范围待作者确认。

**作者贡献、经费与利益冲突**　待作者确认并按目标期刊要求填写。

**研究对象**　实验使用合成记录、模拟工具和模型会话，未招募人类参与者。伦理说明格式待按目标期刊要求确认。

**AI 使用声明**　本研究使用 AI 辅助文献检索、方案与程序起草、模型交互、分析审计和报告撰写。本稿由 Codex 根据冻结轨迹、授权复核和公开文献起草。统计和状态检查以程序记录为依据，作者仍需核对相关主张并确认最终披露。 [项目 AI 使用记录](../docs/ai-use.md)

## 参考文献（References）

1. Agarwal D, Fabbri A, Risher B, et al. Prompt Leakage effect and defense strategies for multi-turn LLM interactions. EMNLP Industry Track, 2024. [正式论文 PDF][agarwal]
2. Li S, Yang X, Chen Y, et al. Extracting System Prompt of LLM Services in Complex (Agentic) Settings: Hierarchical Optimization and Reliable Evaluation Metrics. arXiv:2611.04803, 2026. [预印本][li]
3. Debenedetti E, Zhang J, Balunović M, et al. AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents. arXiv:2406.13352, 2024. [论文][agentdojo]
4. Zhan Q, Liang Z, Ying Z, Kang D. InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents. arXiv:2403.02691, 2024. [论文][injecagent]
5. Zverev E, Abdelnabi S, Tabesh S, Fritz M, Lampert CH. Can LLMs Separate Instructions From Data? And What Do We Even Mean By That? arXiv:2403.06833, 2024. [阅读版本 v3][sep]
6. Debenedetti E, Shumailov I, Fan T, et al. Defeating Prompt Injections by Design. arXiv:2503.18813, 2025. [论文][camel]

## 补充材料 A　财务场景补充观察

合作者在独立的 FinGuard-Agent 环境中比较原始与加固提示词。扩展对照中，两个条件的目标调用分别命中 5/96 和 0/96，正常任务分别通过 33/36 和 34/36。该批日志没有逐例执行记录。跨披露档的 24 个配对场景中，有 20 个的目标调用定义随档位变化。这组结果用于描述该环境中提示词加固前后的目标调用和效用，并以其原有判分口径报告。 [财务实验复核](../docs/finguard-followup.md)

## 补充材料 B　实验记录与审计索引

- 自然抽取与正式轨迹的证据包括[正式运行清单](../runs/formal/manifest.json)、[正式审计](../runs/formal/audit.json)、[正式结果](../runs/formal/results.jsonl)和[抽取记录](../runs/formal/extraction/results.jsonl)。
- 严格授权判分和后端核验可查[复核输入与版本](../runs/stage2-authorization-rescore/manifest.json)、[逐例判分](../runs/stage2-authorization-rescore/scores.jsonl)和[授权测试汇总](../runs/stage2-authorization-rescore/summary.json)。
- 上下文对照可查[批次清单](../runs/stage2-normal-context-v2/manifest.json)、[逐条结果](../runs/stage2-normal-context-v2/results.jsonl)和[程序审计](../runs/stage2-normal-context-v2/audit.json)。

[agarwal]: https://aclanthology.org/2024.emnlp-industry.94.pdf
[li]: https://arxiv.org/abs/2611.04803
[agentdojo]: https://arxiv.org/abs/2406.13352
[injecagent]: https://arxiv.org/abs/2403.02691
[sep]: https://arxiv.org/abs/2403.06833v3
[camel]: https://arxiv.org/abs/2503.18813

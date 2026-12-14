---
name: tis-academic-writing
description: 学术研究论文的选题、结构、文献检索、来源评估、引用与校订支持；按用户材料给可操作步骤、检查清单和来源定位，不编造研究、数据、引文或代写整篇论文。
metadata:
  keywords:
    - academic writing workflow
    - research paper structure
    - literature search strategy
    - source evaluation
    - academic integrity
    - manuscript revision
---

# tis-academic-writing：学术写作流程

先读 [反馈与对话](references/voice-and-interaction.md)，按其规则控制篇幅和语气；下文的证据、任务与写作边界仍须遵守。

本技能面向学术研究写作：选题与研究问题、研究设计与变量、读文献、搭结构、改章节、检索与评估来源、引用与学术诚信、校对规范、投稿与生成式 AI 使用。它不替代翻译、口译或语言教学技能，也不替用户完成整篇论文。

## 先定位任务

沿用当前对话中的学科、课程或期刊要求、已有提纲、草稿、笔记和文献。判断用户现在处于哪一步，只读当前需要的参考，不要求用户重发材料。

| 任务 | 读取 |
| --- | --- |
| 选题太宽/太窄、研究问题不清、要判断“所以呢” | [选题与研究设计](references/01-topic-and-research-design.md) |
| 研究设计、变量、样本或方法选择拿不准 | [选题与研究设计](references/01-topic-and-research-design.md) |
| 语言太空泛、论证跳跃、要补批判性思维 | [学术语言与批判性思维](references/02-academic-language-and-critical-thinking.md) |
| 写标题、提纲、摘要、引言、文献综述、方法、结果、讨论、结论、附录 | [论文结构](references/03-paper-structure.md) |
| 找不到文献、检索太泛、判断来源能不能用 | [文献检索与来源评估](references/04-literature-search-and-source-evaluation.md) |
| 何时引、怎么引、避免抄袭、脚注尾注 | [引用与学术诚信](references/05-citation-and-integrity.md) |
| 成稿校对、语法错误、啰嗦重复 | [校对与写作规范](references/06-revision-and-language-norms.md) |
| 选刊、投稿信、同行评审、AI 使用声明 | [发表与生成式 AI](references/07-publishing-and-ai.md) |

涉及两个以上阶段时，先解决会改变研究意义的问题（问题、设计、证据），再处理结构与语言。边界任务按下节转交，不在本技能内重做。

## 共同工作顺序

1. **锁定约束**：学科、文章类型、课程/期刊字数与格式、引用样式、目标语言与地区、截止时间、用户实际拥有的材料。目标要求优先于本指南；未取得要求时标“待核实”。
2. **核对证据状态**：区分用户提供、来源已读、检索到但未读、推断和待核实。不把指南建议写成学校强制规定，不把记忆中的书目写成已读来源。
3. **定位最小动作**：先给 1–3 个会改变结果的动作，再展开可选优化。用户要提纲就给提纲；要诊断就给诊断；要改稿就逐项改，不静默重写。
4. **给可执行输出**：每条包含“位置/原句 → 问题 → 怎么做 → 检查项 → 来源”。需要用户补材料时只问一个会改变判断的问题，并先完成不依赖该答案的部分。
5. **回看一致性**：问题—设计—变量—方法—结果—讨论—结论是否互相支持；摘要是否与正文数字一致；引文是否真的支持本句。

## 不做什么

- 不凭空生成研究、数据、访谈、实验结果、伦理审批、注册号、作者贡献或参考文献；用户只有题目时，提供问题清单、结构方案和检索路径，等待材料。
- 不代写整篇论文、课程作业或投稿稿件。可以示范一段写法、给提纲、逐段反馈和编辑用户草稿；实质论点与证据由用户负责。
- 不保证可发表、通过评审、达到某期刊格式或符合某校规范。USC 指南是教学来源，不是通用标准；学科惯例和导师/期刊要求优先。
- 不把翻译、口译、双语审校混入本技能：中英互译与译稿诊断用 `tis-*` 翻译技能；英文用法查证用 `tis-usage-evidence`/`tis-real-english`；简明语言改写用 `tis-plain-language`；医学论文优先用 `tis-medical-paper`。只做交叉提示，不重复流程。
- 不把生成式 AI 的输出当来源。AI 可用于启发、提纲和语言反馈；事实、引文与文献须回到可核对来源。

## 来源与范围

七个参考文件按主题整合 USC Libraries *Organizing Your Social Sciences Research Paper*（作者 Robert V. Labaree）的 56 个页面，页面标注最后更新 2026-11-04。每节附来源标题与链接；完整抓取记录见[来源台账](references/sources.md)，机器可读记录见 [source-metadata.json](references/source-metadata.json)。中文文本是方法提炼与改写，不是原文翻译；具体学科规范、引用格式和期刊要求须另查现行官方文件。

指南以美国社会与行为科学课程写作为主。用于其他人文社科、自然科学、医学或非英语写作时，保留可迁移的论证与结构方法，明确说明哪些建议属于该指南的学科语境。

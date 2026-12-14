# 学术写作技能：来源抓取、验收与限制

## 抓取与阅读范围

- 来源：USC Libraries *Organizing Your Social Sciences Research Paper*（作者 Robert V. Labaree），基础地址 <https://libguides.usc.edu/writingguide/>。
- 抓取日期：2026-12-14。下载的 HTML 与提取文本保存在仓库外的临时目录；仓库只保留中文改写、页面标题、URL 和抓取元数据。
- 结果：**56/56** 条链接返回 HTTP 200，均成功提取正文（每条提取文本均超过 1,000 字符）。没有抓取失败、超时、403/404 或未覆盖链接。
- 任务文字写“55 篇”，但实际列出 56 条链接；本次按 56 条处理。逐条记录见[来源台账](../skills/tis-academic-writing/references/sources.md)与 [source-metadata.json](../skills/tis-academic-writing/references/source-metadata.json)。
- 页面标注最后更新日期均为 2026-11-04。抓取的是该日期的网页快照，之后 USC 可能更新内容。
- 阅读方式为文本提取后逐页阅读与改写；没有做逐页视觉/版式核对，也没有声称完成原网页的图片、交互元素或链接目标的独立验证。提取成功不等于对每个学科情境都适用。

## 主题覆盖

| 组 | 页面数 | 覆盖内容 |
| --- | ---: | --- |
| 选题、研究问题与研究设计 | 11 | 指南宗旨、研究问题类型与判断、宽窄与时效、研究设计、设计缺陷、变量、写作前准备、术语表 |
| 学术语言与批判性思维 | 2 | 学术语体、证据驱动论证、标点与体例、晦涩与空泛、批判性阅读 |
| 论文结构与章节 | 20 | 标题、提纲、段落、摘要、执行摘要、引言与 CARS、背景、理论框架、文献综述、方法、定性/定量、内部性、结果、非文本材料、讨论、局限、结论、附录 |
| 文献检索与来源评估 | 11 | 检索类型与检索式、阅读研究、引文追踪、内容提醒、一手/二手/三手来源、学术/通俗/行业来源、来源评估、教程资源 |
| 引用与学术诚信 | 6 | 引用理由与时机、文内引用与参考文献、抄袭、脚注/尾注、进一步阅读、致谢与写作书目 |
| 校对与写作规范 | 3 | 校对流程、常见语法错误、简洁写作 |
| 发表与生成式 AI | 3 | 选刊与投稿、同行评审与回应、AI 使用边界与披露、写作作为长期学习 |

每个参考文件的实质性小节均附 `来源：USC Libraries Writing Guide — <标题>（<URL>）`；组内跨页面合并时列出多个来源。`sources.md` 记录全部 56 条 URL、标题、HTTP 状态、提取状态、更新日期、分组和备注。

## 本地检查

在仓库 worktree 内运行，未提交、未推送、未发布：

| 命令 | 结果 |
| --- | --- |
| `python3 tools/validate.py` | `tiskill v0.15.0: metadata, structure and source boundaries valid` |
| `python3 tools/validate_eu_reading.py` | `EU records valid: 5 documents, 536 unique pages; ...` |
| `python3 tools/test_update.py` | `update notices, modified-copy guard and 7 rename migration scenarios passed` |
| `python3 -m unittest tools.test_medical_paper` | `Ran 3 tests ... OK` |
| `python3 tools/test_diagnosis_save.py` | `diagnosis reports, zero-error case and duplicate protection passed` |
| `python3 -m unittest discover -s cat -p 'test_*.py'` | `Ran 45 tests ... OK` |
| `python3 -m unittest tools.test_library tools.test_bilingual` | `Ran 10 tests ... OK` |
| `python3 tools/test_business.py` | `Ran 16 tests ... OK` |
| `python3 -m unittest tools.test_reading` | `Ran 5 tests ... OK`（依赖 pypdf、PyMuPDF、openpyxl 已安装） |

新增的校验覆盖：第 14 个技能注册、插件/市场/版本一致性、README 计数、来源台账 56 条记录、七个参考组文件、来源标题/URL/状态/授权行、相对链接可解析、公开文件不含私有路径标记。

## 证据与能力边界

- 中文正文是方法提炼与改写，不是原文翻译；没有整段复制原文。公开包不含抓取的 HTML/正文原文、PDF 或图片。
- USC 指南是教学来源，不是 USC 的强制规范、通用引用手册或目标期刊的作者指南；USC 与指南作者不为本技能作背书。
- 引用样式只给通用原则与检查项，不替代 APA/MLA/Chicago/AMA 等最新版手册；具体格式、字数、章节要求须按课程/导师/期刊核对。
- 指南以美国社会与行为科学课程写作为主；用于其他人文社科、自然科学、医学或非英语写作时，需要学科适配。
- 自动检查验证结构、来源台账与链接，不验证论证质量、学科正确性、学习效果、投稿接收或任何机构的认证。
- 技能不代写整篇论文，不生成研究、数据、结果、伦理审批、作者声明或参考文献；用户材料不足时只给问题、结构与检索路径。

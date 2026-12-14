# 0150：学术写作技能

状态：完成（本地实现与自查；未提交、未推送、未发布）

实现 `docs/spec-academic-writing.md`：抓取并通读 USC Libraries Writing Guide 全部 56 页，按七个主题组改写为中文可操作流程；新增 `tis-academic-writing`，配套来源台账与来源元数据；保持与 `tis-*` 翻译/口译技能边界；完成 0.15.0 注册、版本、README、路由与校验更新。

验收：56/56 条链接返回 HTTP 200 且提取成功，无失败或未覆盖；七个参考文件覆盖选题、语言与批判性思维、论文结构、文献与来源、引用与诚信、校对规范、发表与 AI；每节带来源标题与链接；`tools/validate.py` 与 CI 命令本地全部通过（CAT 45 项、业务 16 项、双语/图书馆 10 项、阅读 5 项、医学 3 项）；仅本地修改，未提交、推送或发布。详见 `docs/academic-writing-acceptance.md`。

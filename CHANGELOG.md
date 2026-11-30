# 版本记录

## v0.1.1 — 2026-11-30

- 许可改为 Apache License 2.0，新增 `LICENSE`。
- README 许可章节与文件导航同步更新。

## v0.1.0 — 2026-11-30

首个公开版本。

**包含**
- 技能入口 `SKILL.md`：五类证据标签（记录／陈述／假设／未知／演练）、六步分析流程、交付前否决检查。
- 三份参考：取证方法、伙伴与市场进入、资源与组织门槛。
- 空白工具：研究委托、证据账、决策卡、购买与配置状态、三方价值、资源决议、行动表、会上反问。
- 一个纯虚构练习：文件校验工具是否值得产品化。
- 隐私与发布边界说明。

**安装方式**
- OpenClaw：`openclaw skills install ./industry-case-learning`
- Claude Code：`~/.claude/skills/industry-case-learning/` 或 `.claude/skills/...`
- Codex：`~/.codex/skills/industry-case-learning/` 或 `.codex/skills/...`

**不含**
- 任何真实企业、客户、伙伴、项目、金额、技术配置或内部制度。
- 上传、联网、采集、执行脚本。

**已知限制**
- 各工具的安装路径与加载机制可能变化，安装说明以对应工具当前官方文档为准。
- 只提供中文版本。英文 `description` 计划在 v0.3 补充。

## 后续计划

见 [README](README.md#六迭代计划)：v0.2 增加第二个虚构练习与共享资源冲突表；v0.3 增加访谈提纲、口径冲突示例与英文描述；v0.4 跟随各 Agent 技能机制更新。

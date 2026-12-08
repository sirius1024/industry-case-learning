# industry-case-learning

[English](README.md) · 简体中文

用于企业业务案例学习的 Agent Skill。还原关键决策，判断经验在不同条件下能否迁移，形成有证据的建议与可执行的验证计划。

Apache-2.0 · 通过 skills 命令行工具安装到 Claude Code、OpenClaw、Codex 等受支持的工具。

## 安装

一条命令：

```bash
npx skills add sirius1024/industry-case-learning
```

需要 Node.js 22.20 或以上。默认安装到当前项目，加 `-g` 安装到全局：

```bash
npx skills add sirius1024/industry-case-learning -g
```

指定 agent：

```bash
npx skills add sirius1024/industry-case-learning -a claude-code
npx skills add sirius1024/industry-case-learning -a openclaw
```

查看已装技能，并只升级本技能：

```bash
npx skills list
npx skills update industry-case-learning
```

全局安装时加 `-g`。不带技能名执行 `npx skills update` 会更新所选范围内的全部技能。

安装器列出的是可安装的目标 agent，表示文件可放到哪里，不代表本仓库已在每个宿主中完成原生运行验证。

## 手动安装

不想装 Node，或希望自己管理文件时，技能就是一个以 `SKILL.md` 为入口的文件夹。获取方式不限：`git clone`、仓库页的 Download ZIP，或从已有副本的机器上拷贝。项目内安装只对当前仓库生效，全局安装对本机所有项目生效。

| Agent | 项目内 | 全局 |
|---|---|---|
| Claude Code | `.claude/skills/industry-case-learning/` | `~/.claude/skills/industry-case-learning/` |
| OpenClaw | `skills/industry-case-learning/` | `~/.openclaw/skills/industry-case-learning/` |
| Codex、Cline、Warp、Zed 等 | `.agents/skills/industry-case-learning/` | `~/.agents/skills/industry-case-learning/` |

以全局安装到 Claude Code 为例：

```bash
git clone https://github.com/sirius1024/industry-case-learning
mkdir -p ~/.claude/skills
cp -R industry-case-learning ~/.claude/skills/
ls ~/.claude/skills/industry-case-learning/SKILL.md
```

OpenClaw 也可以用它自带的命令安装：

```bash
openclaw skills install git:sirius1024/industry-case-learning
```

只放置 `SKILL.md` 会缺失 `references/` 下的方法文件，技能仍会加载，但上面描述的分析流程不完整。

## 工作方式

分析从历史选择推进到可用经验。根据问题选择案例复盘、机会评估、产品化或组织投入的范围与参考方法。

1. **明确研究问题**：确定要解释的历史结果，或当前要做的资源选择，不要求使用者先填满模板。
2. **固定观察单位**：一笔预算、一个工作包，还是一个组织。项目总投资不计作供应方收入。
3. **建立证据账**：每条主张标注为记录、陈述、假设、未知或演练，并附来源、时点与披露权限。
4. **冻结决策时点**：只看当时可得材料，还原备选方案、放弃项与后续观察。
5. **从下一次购买倒推**：谁下单、谁改配置、谁定义验收，按同一工作包分别计算客户、伙伴、本方三本账。
6. **判断可迁移性**：明确可复用资产、必要条件和需要调整的部分。验证计划写清基线、验收证据、批准人、资源上限和停止条件。

输出包括建议、决定性依据、迁移条件和行动计划，详细证据保留底稿。涉及传播、机会投入、产品化或组织时，分别判断，不强填与任务无关的项。

技能在同一次任务中完成初判与复核，检查证据、备选、计算和执行边界。维持与改判同样有效。最终交付包括建议、成立条件，以及已获准或待批准的下一步。

## 使用

### 安装后验证

使用仓库内的虚构示例确认加载成功，全程不涉及实际资料：

```text
用 industry-case-learning，只使用 examples/synthetic-case.md 里的虚构材料。
不要联网，不要读取技能目录以外的文件，不要联系任何人。

先说明你实际读到了哪些文件，再回答：
1. 现有证据支持到什么程度，哪些还只是陈述或未知；
2. 最大的竞争性解释是什么；
3. 下一步最小验证动作是什么，谁批准，什么条件停止。

所有结论都标为演练，不得写成真实项目承诺。
```

先确认工具实际读取了入口及相关参考。输出应引用给定证据、区分假设与观察，并给出有边界的建议。未达到这些要求属于输出质量问题，不能仅凭答案风格断言加载失败。

### 案例复盘

```text
用 industry-case-learning 做一次案例复盘。

要回答的问题：【某个结果是如何形成的，或哪套做法可能迁移】
研究对象：【对手在哪个客户、哪一年做的选择】
本方位置：【总包方／分包方／设备方／软件方】
观察单位：【某客户的一笔预算、一个工作包】
允许使用的材料：【仅公开可查资料，或我提供的经授权材料】

要求：
1. 把关键决策还原成卡片：当时知道什么、谁拍板、几个备选、放弃什么；
2. 分清记录、陈述、假设、未知；分析者重构的备选要标明，不写成当初真实讨论过；
3. 提炼可复用资产和它依赖的条件：接口、测试、交付步骤、伙伴分工、成果复用权；
4. 结论分三类：可学、需换实现方式、不应照搬，每条注明前提条件；
5. 给出验证计划：基线、验收证据、负责人角色、批准人、资源上限、停止条件。
```

### 机会评估

```text
用 industry-case-learning 评估一个机会是否值得投入售前资源。

机会：【客户、预算、工作包】
伙伴情况：【谁有配置选择权，是否同时服务其他供应商】
本方位置：【供应方、实施伙伴，或尚未验证的进入路径】
已知差异：【价格、兼容、交付能力，分别差多少，口径是什么】

要求：
1. 只计算该工作包的三本账：客户、伙伴、本方，统一服务范围与期间；
2. 未知数字保持未知，只有输入足够时才列计算式或决策阈值；
3. 比较合理的竞争性解释，并说明哪些证据能够区分；
4. 给出投入或不投入的判断，不投入时说明资源转往何处；
5. 给出可逆的下一步、资源上限，以及结果不确定时如何记录。
```

更多模板见 `assets/review-kit.md`，含组织投入评估与复盘会用法。

## 仓库内容

```text
industry-case-learning/
├── SKILL.md                          技能入口：范围、证据、分析、复核与行动
├── references/
│   ├── deal-mechanics.md             采购路径与法定条件、购买中心、控标边界、MEDDPICC
│   ├── deal-plays.md                 九个判断动作：拆陈述、定约束来源、找解耦入口等
│   ├── reasoning-playbook.md         切题与议题树、假设来源、量化、红队、停止条件
│   ├── writing-the-answer.md         一页纸结构、金字塔、so-what 检验、反模式
│   ├── research-protocol.md          取证、决策卡、因果检验、可复用资产
│   ├── validation-design.md          同口径基线、验收判据、资源上限与决策更新
│   ├── partner-and-entry.md          选择权、三方价值、方案边界、机会状态
│   └── investment-gates.md           分档投入、组织增量、授权与退出
├── examples/
│   ├── synthetic-case.md             简短虚构示例，用于安装验证
│   └── full-walkthrough.md           完整链路示范：从切题到一页纸结论
├── assets/
│   └── review-kit.md                 委托、证据账、行动表、会上检验问题
├── PRIVACY.md                        输入权限、去标识、发布前自查
├── CHANGELOG.md
└── LICENSE
```

## 常见问题

| 现象 | 可能原因 | 处理 |
|---|---|---|
| 技能未触发 | 文件发现、设置或描述匹配问题 | 检查安装列表与权限，再指定名称调用 |
| 触发后读不到参考文件 | 文件不完整或访问受限 | 检查完整目录及 `references/`、`assets/`、`examples/` 的访问权限 |
| 输出泛化，接近行业报告 | 研究问题或材料过宽 | 明确要解释的结果、工作包或决定，要求关键证据与迁移条件 |
| 出现无依据的数字或日期 | 输出中存在无依据推断 | 要求来源或算式；纠正或标为未知后再使用 |
| 团队内版本不一致 | 各自手工复制 | 提交 `skills-lock.json`，用 `npx skills install` 还原 |

## 许可

[Apache License 2.0](LICENSE)。允许商用、修改与再分发，须保留版权与许可声明，并遵守许可证中的专利与商标条款。

## 声明

本技能提供分析方法，不构成执行授权或法律意见。示例为虚构材料。实际决策需核验证据、适用规则、资源与相应批准。不使用编造的排他指标或竞标保密信息影响采购。资料授权与发布边界见[隐私与发布边界](PRIVACY.md)。

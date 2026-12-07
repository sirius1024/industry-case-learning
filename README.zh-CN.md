# industry-case-learning

企业业务案例复盘与资源决策的 Agent Skill。把一个成功案例或一个销售机会转成可核查的结论：值不值得投入、以什么角色进入、什么条件下停止。

Apache-2.0 · 适用于 Claude Code、OpenClaw、Codex 等 70 余种 agent

**English docs:** [README.md](README.md)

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

安装后查看与升级：

```bash
npx skills list
npx skills update
```

## 手动安装

无网络环境或不想安装 Node 时，技能就是一个以 `SKILL.md` 为入口的文件夹，复制到对应目录即可。项目内安装只对当前仓库生效，全局安装对本机所有项目生效。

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

复制时必须整个目录。只放置 `SKILL.md` 会缺失 `references/` 下的方法文件，技能仍会加载，但分析流程不完整。

## 工作方式

技能被激活后按固定顺序推进，不做行业综述，不写成功故事。

1. **确定要决定的资源**：由谁、在什么时点、在哪些选项之间分配什么。没有取舍的题目退回重写。
2. **固定观察单位**：一笔预算、一个工作包，还是一个组织。项目总投资不计作供应方收入。
3. **建立证据账**：每条主张标注为记录、陈述、假设、未知或演练，并附来源、时点与披露权限。
4. **冻结决策时点**：只看当时可得材料，还原备选方案、放弃项与后续观察。
5. **从下一次购买倒推**：谁下单、谁改配置、谁定义验收，按同一工作包分别计算客户、伙伴、本方三本账。
6. **判断可迁移性**：写成"在什么条件下做什么动作、改变了谁的什么选择、本方缺哪个前提、如何有限验证"。

输出为管理摘要加可追溯底稿。四项资源建议分开给：案例传播、下一次机会投入、产品化、组织编制。

分析强制两轮：第一轮暴露空白格，第二轮做红队并按判断动作推进一步，写明改判或维持。未经第二轮不交付。

## 使用

### 安装后验证

使用仓库内的虚构示例确认加载成功，全程不涉及实际资料：

```text
用 industry-case-learning，只使用 examples/synthetic-case.md 里的虚构材料。
不要联网，不要读取该目录以外的文件，不要联系任何人。

先说明你实际读到了哪些文件，再回答：
1. 现有证据支持到什么程度，哪些还只是陈述或未知；
2. 最大的竞争性解释是什么；
3. 下一步最小验证动作是什么，谁批准，什么条件停止。

所有结论都标为演练，不得写成真实项目承诺。
```

正常输出会区分记录、陈述、假设、未知与演练，并明确指出证据缺口。若直接给出完整建议而无缺口说明，说明技能未正确加载。

### 案例复盘

```text
用 industry-case-learning 做一次案例复盘。

要决定的事：【下次资源评审前，决定是否照搬对手做法】
研究对象：【对手在哪个客户、哪一年做的选择】
本方位置：【总包方／分包方／设备方／软件方】
观察单位：【某客户的一笔预算、一个工作包】
允许使用的材料：【仅公开可查资料，或我提供的经授权材料】

要求：
1. 把关键决策还原成卡片：当时知道什么、谁拍板、几个备选、放弃什么；
2. 分清记录、陈述、假设、未知；找不到反证就写明缺口，不假装已排除幸存者偏差；
3. 结论分三类：可学、需换实现方式、不应照搬，每条注明前提条件；
4. 给出验证计划：负责人角色、批准人、上限、验收、停止条件。
```

### 机会评估

```text
用 industry-case-learning 评估一个机会是否值得投入售前资源。

机会：【客户、预算、工作包】
伙伴情况：【谁有配置选择权，是否同时服务其他供应商】
本方位置：【可供货、可实施，或仅能陪标】
已知差异：【价格、兼容、交付能力，分别差多少，口径是什么】

要求：
1. 只计算该工作包的三本账：客户、伙伴、本方，统一服务范围与期间；
2. 不确定的数字留空，改算临界条件：至少需要改善多少，伙伴才可能更换选型；
3. 列出至少三种竞争性解释，并说明哪种观察可以区分；
4. 给出投入或不投入的判断，不投入时说明资源转往何处。
```

更多模板见 `assets/review-kit.md`，含组织投入评估与复盘会用法。

## 仓库内容

```text
industry-case-learning/
├── SKILL.md                          技能入口：深度档位、证据标签、分析流程、否决检查
├── README.md                          English documentation
├── README.zh-CN.md                    本文件
├── references/
│   ├── deal-mechanics.md             采购路径与法定条件、购买中心、控标边界、MEDDPICC
│   ├── deal-plays.md                 九个判断动作：拆陈述、定约束来源、找解耦入口等
│   ├── reasoning-playbook.md         切题与议题树、假设来源、量化、红队、停止条件
│   ├── writing-the-answer.md         一页纸结构、金字塔、so-what 检验、反模式
│   ├── research-protocol.md          取证、决策卡、因果检验、迁移条件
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

| 现象 | 原因 | 处理 |
|---|---|---|
| 技能未触发 | 描述文字与实际提问不匹配 | 直接指定名称调用，或调整措辞贴近描述 |
| 触发后读不到参考文件 | 仅复制了入口文件 | 整个目录一并放置，保留 `references/`、`assets/`、`examples/` |
| 输出泛化，接近行业报告 | 未提供边界条件或观察单位 | 补充预算、工作包、备选方案，并要求列出证据缺口 |
| 出现无依据的数字或日期 | 未限定未知项的处理方式 | 明确要求保留未知 |
| 团队内版本不一致 | 各自手工复制 | 提交 `skills-lock.json`，用 `npx skills install` 还原 |

## 版本

| 版本 | 状态 | 内容 |
|---|---|---|
| v0.1 | 已发布 | 纪律层：证据标签、冻结时点决策卡、三本账、组织门槛、交付否决检查 |
| v0.2 | 已发布 | 方法层：推理手册与结论写法；含算账的完整链路示范；入口增加深度档位与方法索引 |
| v0.3 | 已发布 | 新增交易机制：采购路径与法定条件、购买中心角色、控标边界、MEDDPICC 资格判断 |
| v0.4 | 已发布 | 新增九个判断动作；入口改为强制两轮，第一轮不作交付 |
| v0.5 | 计划中 | 访谈提纲可打印版；英文 `description` |

不计划纳入：实际案例库、行业专用模板、最佳实践清单、任何采集或上传脚本。纳入实际案例后不再具备公开发布条件。

变更记录见 [`CHANGELOG.md`](CHANGELOG.md)。

## 贡献

- 提交问题时提供最小虚构复现：使用哪段提示词、预期结果、实际结果。
- 不在公开议题中提交客户材料、报价、合同，或请求协助脱敏的原文。
- 本仓库有意保持精简，可由提示词解决的规则不写入技能。

## 许可

[Apache License 2.0](LICENSE)。允许商用、修改与再分发，须保留版权与许可声明，并遵守许可证中的专利与商标条款。

## 声明

本仓库提供方法与模板，不提供业务结论。示例为虚构材料，不对应任何实际机构、客户或项目。实际执行前需由具备相应权限的业务、技术、采购及专业人员审批；不使用编造的排他指标或竞标保密信息影响采购。资料授权与发布边界见 [`PRIVACY.md`](PRIVACY.md)。

# industry-case-learning

读完成功案例，下一步到底投不投这个钱、投给谁、什么时候停——这套东西解决这个。

仓库里只有通用方法、空白模板和一个纯虚构练习。**没有真实企业、客户、伙伴、金额，也没有任何内部资料。**

**里面有两层，缺一层都不好用：**

| 层 | 解决什么 | 包含 |
|---|---|---|
| **纪律层**（v0.1） | 怎么不下错结论 | 五类证据标签、冻结时点决策卡、客户／伙伴／本方三本账、资源与组织门槛、交付否决检查 |
| **方法层**（v0.2） | 怎么想得出来、怎么写得出 | 切题与议题树、假设先行与证伪、驱动树与敏感性、情景与领先指标、红队与八种误判、一页纸与金字塔 |

只有纪律层会变成“什么都不敢说”；只有方法层会变成“很会说但站不住”。两层都要。

**刻意不做的**：不堆框架名字，不写“波特五力”“SWOT”这类通用模板。留下的每条方法都必须能改变结论，否则删掉。方法清单见 [`SKILL.md`](<SKILL.md>) 末尾的[方法索引](<SKILL.md>)，完整走通一遍见[全流程示范](<examples/full-walkthrough.md>)。

---

## 一、支持哪些 Agent，怎么装

本技能的入口是根目录的 [`SKILL.md`](<SKILL.md>)，带 `name` 和 `description` 的 YAML frontmatter，其余内容按相对路径按需读取。下面三种主流工具的加载方式按各自官方文档核对过，文末附了原文链接；其它工具见 1.4。

| 工具 | 怎么装 | 怎么触发 | 装完怎么验 |
|---|---|---|---|
| **OpenClaw** | `openclaw skills install git:sirius1024/industry-case-learning` | 新会话描述任务，由 `description` 匹配 | `openclaw skills list` 能看到条目 |
| **Claude Code** | 复制到 `~/.claude/skills/industry-case-learning/`（个人）或项目的 `.claude/skills/` | 自动匹配，或直接敲 `/industry-case-learning` | `claude plugin validate ~/.claude/skills` 无报错 |
| **Codex** | 复制到 `~/.codex/skills/industry-case-learning/`（用户级）或 `.codex/skills/`、`.agents/skills/`（仓库级） | 官方示例用 `$名称` 形式点名，也可由描述匹配 | 会话里让它列出可用技能，看是否出现 |

OpenClaw 直接读 Git 仓库，不用先克隆。Claude Code 和 Codex 是本地目录加载，需要先把仓库克隆下来：

```bash
gh repo clone sirius1024/industry-case-learning
```

### 1.1 OpenClaw

公开仓库用 `git:` 前缀安装，官方写法是 `git:owner/repo`：

```bash
openclaw skills install git:sirius1024/industry-case-learning
```

- 默认装进当前 agent 工作区的 `skills/` 目录；加 `--global` 装到共享管理目录。
- 官方要求源仓库根部有可加载的 `SKILL.md`，且 frontmatter 带 `description`——本仓库满足。
- 安装名取自 frontmatter 的 `name`；重名时用 `--as <slug>` 覆盖。
- 查看与自检：`openclaw skills list`、`openclaw skills info industry-case-learning`。
- **升级要重装**：`git:` 装进来的是非受管技能，`openclaw skills update` 只覆盖 ClawHub 托管的安装，所以拉新版本用 `openclaw skills install git:sirius1024/industry-case-learning --force`。

如果本机已经克隆过仓库，也可以从本地目录装，效果相同：`openclaw skills install ./industry-case-learning`。

参考：<https://docs.openclaw.ai/cli/skills>

### 1.2 Claude Code

先按上面的命令克隆，然后在**克隆目录的上一级**执行下面的复制命令。个人级（本机所有项目可用）：

```bash
mkdir -p ~/.claude/skills
cp -R industry-case-learning ~/.claude/skills/industry-case-learning
```

项目级（跟着你自己的项目仓库走，团队共享）——在**你的项目根目录**执行，把 `/path/to` 换成克隆位置：

```bash
mkdir -p .claude/skills
cp -R /path/to/industry-case-learning .claude/skills/industry-case-learning
```

目录名会成为命令名，所以调用是 `/industry-case-learning`。也可以不点名，让 Claude 按 `description` 自己判断是否加载。校验技能目录：

```bash
claude plugin validate ~/.claude/skills
```

支持用符号链接代替复制。注意 `SKILL.md` 必须在技能目录根部，不要把入口文件单独拎出来。

参考：<https://code.claude.com/docs/zh-CN/skills>

### 1.3 Codex

用户级（最稳，推荐先用这个）。在**克隆目录的上一级**执行：

```bash
mkdir -p ~/.codex/skills
cp -R industry-case-learning ~/.codex/skills/industry-case-learning
```

仓库级（跟着你自己的代码库走）——在**你的项目根目录**执行：

```bash
mkdir -p .agents/skills
cp -R /path/to/industry-case-learning .agents/skills/industry-case-learning
```

仓库级目录在不同版本里出现过 `.codex/skills/` 和 `.agents/skills/` 两种写法，本仓库源码里能看到后者。不确定就先放用户级 `~/.codex/skills/`，那条最稳。

Codex 先看到 `name` 和 `description`，判断相关后才加载 `SKILL.md` 正文，因此**描述准不准，直接决定它会不会被调用**。官方示例用 `$名称` 形式点名；具体语法以你所用版本为准。

参考：<https://developers.openai.com/codex/skills>

### 1.4 其它工具

- **支持 Agent Skills 开放标准的工具**：把整个目录放进它的技能目录即可，结构不用改。
- **不支持技能机制的对话工具**：不需要安装。把 [`SKILL.md`](<SKILL.md>) 和需要的 `references/` 作为附件发过去，然后粘贴下面的启动指令。
- **只想开会用**：[`assets/review-kit.md`](<assets/review-kit.md>) 里有启动指令、证据表、行动表，可以打印或直接贴进会议文档。

各工具的安装路径和加载机制会变，装不上时先看它自己的官方文档，不要照抄过时教程。

---

## 二、装完先自测（一分钟，不碰真实资料）

用仓库自带的纯虚构练习跑一遍。跑不通说明没装好，先别往下走。

```text
用 industry-case-learning，只使用 examples/synthetic-case.md 里的虚构材料。
不要联网，不要读取该目录以外的文件，不要联系任何人。

先说明你实际读到了哪些文件，再回答：
1. 现有证据支持到什么程度，哪些还只是陈述或未知；
2. 最大的竞争性解释是什么；
3. 下一步最小验证动作是什么，谁批准，什么条件停止。

所有结论都标为演练，不得写成真实项目承诺。
```

合格的输出会主动区分“记录/陈述/假设/未知/演练”，会承认证据不足，**不会**编出金额、胜率或完成日期。如果它一上来就给你一套“三步走战略”，说明技能没真正加载。

---

## 三、四个常用场景和提示词

提示词里最值钱的是**边界**，不是背景介绍。下面四条可以直接改。

### 3.1 复盘一个竞品案例

```text
用 industry-case-learning 做一次案例复盘。

要决定的事：【下次资源评审前，决定是否照搬对手做法】
研究到哪一层：【对手在哪个客户、哪一年做的选择】
我方对比位置：【我们是总包／分包／设备方／软件方】
观察单位：【某客户的一笔预算、一个工作包】
允许使用的材料：【仅公开可查资料，或我提供的经授权材料】

要求：
1. 把关键决策还原成卡片：当时知道什么、谁拍板、几个备选、放弃什么；
2. 分清记录、陈述、假设、未知；找不到反证就写明缺口，不假装已排除幸存者偏差；
3. 结论分三类：可学、要换实现方式、不该照搬，每条注明前提条件；
4. 给一份验证计划：负责人角色、批准人、上限、验收、停止条件。
```

### 3.2 判断一个机会要不要投

```text
用 industry-case-learning 评估一个机会值不值得投售前资源。

机会：【哪个客户、哪笔预算、哪个工作包】
伙伴情况：【谁有配置选择权，是否同时服务别家】
我方位置：【能供货、能实施、还是只能陪标】
已知差异：【价格、兼容、交付能力，分别差多少，口径是什么】

要求：
1. 只算这一个工作包的三本账：客户、伙伴、我方，统一服务范围和期间；
2. 不确定的数字留空，改算临界条件：至少要改善多少，伙伴才可能换选型；
3. 列出至少三种竞争性解释，并说明哪种观察能区分它们；
4. 给出投或不投的判断，以及不投时资源转去哪里。
```

### 3.3 要不要建常设团队

```text
用 industry-case-learning 判断：这个行业要不要从临时协作升级为常设团队。

现状：【几个客户、几笔独立预算、是否已在打单】
卡点：【到底卡在采购、伙伴、交付能力，还是内部协作】
替代方案：【增加授权的限期小组，能不能达到同样效果】

要求：
1. 逐项判断，不要打总分，不要用行业规模掩盖资质或路径缺失；
2. 算增量：不设团队也能拿到的业务不算新组织创造；
3. 明确谁批、谁担损益、谁能否决不合理定制；
4. 给出“现在批／限额试／暂缓／止投”的明确结论和不批的部分。
```

### 3.4 主持复盘会

把 [`assets/review-kit.md`](<assets/review-kit.md>) 的启动指令贴给 Agent，让它产出空白表；会上逐项填，遇到分歧就转成验证问题而不是投票。会议记录必须区分“已批准／待条件满足／仅讨论”。

---

## 四、提示词写法：五条就够

1. **写成资源选择**，不要写成“帮我分析一下”。谁、什么时候、在哪些选项之间、花什么资源。
2. **先给边界**：材料能不能联网、能不能引用、能不能对外发；不写边界，它就会替你假设。
3. **要它先给假设和推翻条件，再展开**。没有推翻条件的结论，不是判断，是立场。
4. **要求它交证据缺口**。任何不给缺口的结论，都是在替你做决定。
5. **指定深度档位**：一小时内给初步判断，还是给能上会的完整分析。不说清楚，它会按最长的那档做。

不要要求它“给出最优方案”。这套方法的产出是**可被驳回的判断**，不是标准答案。

一句话版本，可以直接贴：

```text
先给结论，再给依据。开头写一句话断言加一个推翻条件。
所有数字标口径和日期，未知的留成未知。最后写清最可能改判的证据。
```

---

## 五、常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| 完全不触发 | `description` 没匹配上你的说法 | 直接点名调用，如 `/industry-case-learning`；或换个说法贴近描述 |
| 触发了但读不到参考文件 | 只复制了 `SKILL.md` | 整个目录一起放，保持 `references/`、`assets/`、`examples/` 结构 |
| 输出很泛，像行业报告 | 提示词没给边界，或没给观察单位 | 补“哪笔预算、哪个工作包、几个备选”，并要求它列证据缺口 |
| 编了金额、胜率、日期 | 没授权它填未知 | 明确“未知保留为未知”，见 3.2 |
| 想让团队统一用 | 每人手工复制容易版本不一致 | 用项目级安装（`.claude/skills/`、`.agents/skills/`）随仓库提交 |

---

## 六、迭代计划

方向说明白，省得你等一个不存在的功能。

| 版本 | 状态 | 内容 |
|---|---|---|
| **v0.1** | 已发布 | 纪律层：五类证据标签；取证、伙伴与进入、组织门槛三份参考；空白委托与行动工具；一个纯虚构练习 |
| **v0.2** | 已发布 | 方法层：新增推理手册（切题、假设先行、量化、红队）与写结论；新增含算账的完整链路示范；入口加三档深度与方法索引 |
| **v0.3** | 计划中 | 专练“误把客户认可当采购机会”的简例；多工作包、多伙伴的共享资源冲突表；证据口径冲突的处理示例 |
| **v0.4** | 计划中 | 访谈提纲的可打印版；英文 `description`，方便英文环境触发；补一个“结论被红队推翻后重写”的示例 |
| **v0.5** | 按需 | 跟随 OpenClaw、Claude Code、Codex 的加载机制变化更新安装说明；补兼容性对照 |

**明确不做**：真实案例库、行业专属模板、“最佳实践清单”式内容、任何采集或上传脚本。理由是这套东西一旦塞进真实案例，就没法公开发布。

改动记录见 [`CHANGELOG.md`](<CHANGELOG.md>)。

---

## 七、参与改进

- 提**纯虚构**的最小复现：哪个提示词、期望什么、实际得到什么。
- **不要**在公开 issue 里贴真实客户材料、报价、合同或“帮我脱敏”的原文。
- 结构或措辞建议也欢迎，但请注意这个仓库刻意保持“薄”——能靠提示词解决的不写进技能。

---

## 八、隐私与使用限制

- 公开的是方法，不是输入和结论。**换成代号也不等于无法识别**，改写前先看 [`PRIVACY.md`](<PRIVACY.md>)。
- 不要把客户材料、真实报价、合同、截图、凭据、访谈原文、生成报告提交到本仓库、issue 或 PR。
- 本仓库不含上传、联网、采集、执行脚本；但各工具自身的数据处理方式仍要你自己确认。
- 真实执行前需由有权限的业务、技术、采购及相关专业人员审批。不得用编造的排他指标或竞标保密信息影响采购。

---

## 九、文件导航

| 文件 | 用途 |
|---|---|
| [`SKILL.md`](<SKILL.md>) | 技能入口：三档深度、假设先行、证据标签、分析流程、否决检查、方法索引 |
| [`references/reasoning-playbook.md`](<references/reasoning-playbook.md>) | **推理层**：切题与议题树、假设先行、驱动树与敏感性、情景与触发点、红队、八种误判、何时停止 |
| [`references/writing-the-answer.md`](<references/writing-the-answer.md>) | **表达层**：一页纸四段、金字塔、SCR、so-what 测试、六个反模式、模板 |
| [`references/research-protocol.md`](<references/research-protocol.md>) | 取证、决策卡、因果检验、迁移条件 |
| [`references/partner-and-entry.md`](<references/partner-and-entry.md>) | 选择权、三方价值、方案边界、机会状态 |
| [`references/investment-gates.md`](<references/investment-gates.md>) | 分档投入、组织增量、授权与退出 |
| [`examples/synthetic-case.md`](<examples/synthetic-case.md>) | 一小时简例：校验工具要不要产品化 |
| [`examples/full-walkthrough.md`](<examples/full-walkthrough.md>) | **完整链路示范**：切题 → 假设 → 算账 → 敏感性 → 红队 → 一页纸答案 |
| [`assets/review-kit.md`](<assets/review-kit.md>) | 委托、证据账、行动表、会上反问 |
| [`PRIVACY.md`](<PRIVACY.md>) | 输入权限、去标识、发布前自查 |
| [`CHANGELOG.md`](<CHANGELOG.md>) | 版本记录 |
| [`LICENSE`](<LICENSE>) | Apache License 2.0 |
| [`.gitignore`](<.gitignore>) | 默认忽略，只放行已审文件 |

---

## 十、许可

采用 [Apache License 2.0](<LICENSE>)。

可以商用、修改、再分发，但须保留版权与许可声明，并遵守许可证中的专利和商标条款。本仓库未附 `NOTICE` 文件；如果分发时新增了需要声明的内容，请按许可证要求补充。

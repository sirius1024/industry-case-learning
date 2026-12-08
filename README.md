# industry-case-learning

English · [简体中文](README.zh-CN.md)

An Agent Skill for learning from enterprise business cases. It reconstructs key decisions, evaluates which practices transfer to a different context, and produces evidence-backed recommendations and actionable validation plans.

Apache-2.0 · Install for Claude Code, OpenClaw, Codex, and other supported agents with the skills CLI.

> Skill instructions and reference notes are written in Chinese. You can request the final report in English or Chinese.

## Install

One command:

```bash
npx skills add sirius1024/industry-case-learning
```

Requires Node.js 22.20 or later. Installs into the current project by default. Add `-g` for a user-level install:

```bash
npx skills add sirius1024/industry-case-learning -g
```

Target a specific agent:

```bash
npx skills add sirius1024/industry-case-learning -a claude-code
npx skills add sirius1024/industry-case-learning -a openclaw
```

Check what is installed, and update only this skill:

```bash
npx skills list
npx skills update industry-case-learning
```

Add `-g` if you installed globally. Running `npx skills update` without a skill name updates all skills in the selected scope.

The installer lists the agents it supports. That list describes where files can be placed, not a verified native run in every host.

## Manual install

Without Node, or when you would rather place the files yourself, a skill is just a folder with `SKILL.md` at its root. Get a copy by any means: `git clone`, the repository's Download ZIP, or copying from a machine that already has one. Project-level installs apply to one repository; global installs apply to every project on the machine.

| Agent | Project | Global |
|---|---|---|
| Claude Code | `.claude/skills/industry-case-learning/` | `~/.claude/skills/industry-case-learning/` |
| OpenClaw | `skills/industry-case-learning/` | `~/.openclaw/skills/industry-case-learning/` |
| Codex, Cline, Warp, Zed and others | `.agents/skills/industry-case-learning/` | `~/.agents/skills/industry-case-learning/` |

Global install for Claude Code:

```bash
git clone https://github.com/sirius1024/industry-case-learning
mkdir -p ~/.claude/skills
cp -R industry-case-learning ~/.claude/skills/
ls ~/.claude/skills/industry-case-learning/SKILL.md
```

OpenClaw users can also install with its own CLI:

```bash
openclaw skills install git:sirius1024/industry-case-learning
```

Placing only `SKILL.md` drops everything under `references/`: the skill still loads, but the procedure described above is incomplete.

## How it works

The analysis connects historical decisions to practical lessons. The scope and references depend on the question: case review, opportunity assessment, productization, or organizational investment.

1. **Clarify the question.** Identify the historical outcome to explain or the current resource choice to make, without requiring the user to complete a template first.
2. **Fix the unit of observation.** One budget line, one work package, or one organization. Total project value is never counted as supplier revenue.
3. **Build an evidence ledger.** Every claim is tagged as record, statement, assumption, unknown or exercise, with source, date and disclosure scope.
4. **Freeze the decision point.** Use only what was available then; reconstruct alternatives, what was given up, and what was observed afterwards.
5. **Work back from the next purchase.** Who orders, who changes the configuration, who defines acceptance; then run three separate accounts for customer, partner and own side on the same work package.
6. **Judge transferability.** Identify reusable assets, required conditions, and what needs to change. A validation plan specifies its baseline, acceptance evidence, approver, resource limit, and stop conditions.

Output includes a recommendation, decisive evidence, transfer conditions, and an action plan, with traceable supporting detail. Marketing, opportunity, productization, and staffing decisions are assessed separately when relevant.

The skill develops an initial assessment and then checks its evidence, alternatives, calculations, and execution boundaries within the same task. Keeping a conclusion is as valid as changing it. The deliverable includes a recommendation, the conditions under which it holds, and the next approved or proposed action.

## Usage

### Verify the install

Use the bundled fictional example. No real material is involved:

```text
Use industry-case-learning with only the fictional material in examples/synthetic-case.md.
Do not browse the web, do not read files outside the skill folder, do not contact anyone.

State which files you actually read, then answer:
1. How far does the evidence go, and which parts are still statements or unknown;
2. What is the strongest competing explanation;
3. What is the smallest next verification step, who approves it, and what condition stops it.

Label every conclusion as an exercise. Do not turn it into a real commitment.
```

Check that the agent actually read the entry point and relevant references. Its answer should cite the supplied evidence, separate assumptions from observations, and give a bounded recommendation. Missing these behaviors is an output-quality problem; it does not by itself prove a loading failure.

### Case review

```text
Run a case review with industry-case-learning.

Question to answer: [which outcome formed how, or which practice might transfer]
Subject: [which customer, which year, which choice]
Our position: [prime contractor / subcontractor / equipment vendor / software vendor]
Unit of observation: [one budget line at one customer, one work package]
Allowed material: [public sources only, or material I provide with authorization]

Requirements:
1. Reconstruct key decisions as cards: what was known, who decided, which alternatives, what was given up;
2. Separate record, statement, assumption and unknown; label reconstructed options as analysis rather than history;
3. Identify the reusable assets and the conditions they depend on: interfaces, tests, delivery steps, partner roles, reuse rights;
4. Classify conclusions as transferable, needs a different implementation, or not transferable, each with its preconditions;
5. Provide a validation plan: baseline, evidence of acceptance, role owner, approver, resource ceiling, stop condition.
```

### Opportunity assessment

```text
Use industry-case-learning to judge whether an opportunity deserves presales resource.

Opportunity: [customer, budget, work package]
Partner situation: [who controls configuration, whether they also work with others]
Our position: [supplier, implementation partner, or an entry route not yet qualified]
Known differences: [price, compatibility, delivery capability, each with definitions]

Requirements:
1. Run three accounts on this one work package only: customer, partner, own side, over the same scope and period;
2. Keep unknown figures explicit. Use a formula or decision threshold only when the available inputs support it;
3. Compare plausible explanations and identify evidence that would distinguish them;
4. State invest or do not invest, and if not, where the resource goes instead;
5. Give the smallest next step that is reversible, its resource ceiling, and how an inconclusive result will be recorded.
```

More templates, including standing-organization assessment and review-meeting formats, are in [the review kit](assets/review-kit.md).

## Repository contents

```text
industry-case-learning/
├── SKILL.md                          entry point: scope, evidence, analysis, review, and actions
├── references/
│   ├── deal-mechanics.md             procurement routes and legal conditions, buying center, bid-spec boundaries, MEDDPICC
│   ├── deal-plays.md                 nine reasoning moves: unpack a quote, classify a constraint, find a decoupled entry, and others
│   ├── reasoning-playbook.md         issue trees, hypothesis sources, quantification, red team, stopping rules
│   ├── writing-the-answer.md         one-page structure, pyramid, so-what test, anti-patterns
│   ├── research-protocol.md          evidence, decision cards, causal tests, reusable assets
│   ├── validation-design.md          baselines, acceptance criteria, resource limits, and decision updates
│   ├── partner-and-entry.md          decision rights, three-party value, scope, opportunity status
│   └── investment-gates.md           tiered investment, organizational increment, authorization, exit
├── examples/
│   ├── synthetic-case.md             short fictional example, used for install verification
│   └── full-walkthrough.md           end-to-end walkthrough with arithmetic
├── assets/
│   └── review-kit.md                 commission, evidence ledger, action table, review questions
├── PRIVACY.md                        input permissions, de-identification, pre-publication checks
├── CHANGELOG.md
└── LICENSE
```

## FAQ

| Symptom | Possible cause | Fix |
|---|---|---|
| Skill does not trigger | Discovery, settings, or description matching | Check the installed skill list and permissions, then invoke it by name |
| Triggers but cannot read references | Files were omitted or access is restricted | Check the full directory and access to `references/`, `assets/`, and `examples/` |
| Output is generic, reads like an industry report | The research question or evidence is too broad | Specify the outcome, work package, or decision; ask for decisive evidence and transfer conditions |
| Figures or dates appear without basis | Unsupported inference in the output | Require a source or calculation; correct the claim or mark it unknown before using it |
| Team members run different versions | Each copied by hand | Commit `skills-lock.json` and restore with `npx skills install` |

## License

[Apache License 2.0](LICENSE). Commercial use, modification and redistribution are permitted, provided copyright and license notices are retained and the patent and trademark clauses are observed.

## Disclaimer

The skill provides analytical guidance, not execution authority or legal advice. Examples are fictional. Real decisions require verification of evidence, applicable rules, resource availability, and approval by the responsible people. Do not use fabricated exclusionary criteria or confidential bid information to influence procurement. See [privacy and publication boundaries](PRIVACY.md).

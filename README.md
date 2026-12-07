# industry-case-learning

An Agent Skill for reviewing enterprise business cases and deciding where to put resources. It turns a success story or a sales opportunity into a checkable conclusion: whether to invest, in what role to enter, and under what conditions to stop.

Apache-2.0 · Works with Claude Code, OpenClaw, Codex and 70+ other agents

**中文文档:** [README.zh-CN.md](README.zh-CN.md)

> The skill's instructions and reference files are written in Chinese. The prompts below are translated for convenience; the skill reads Chinese prompts best.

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

List and update:

```bash
npx skills list
npx skills update
```

## Manual install

Without network access or Node, a skill is just a folder with `SKILL.md` at its root. Copy the whole directory. Project-level installs apply to one repository; global installs apply to every project on the machine.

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

Copy the entire directory. Placing only `SKILL.md` drops everything under `references/`: the skill still loads, but the analysis procedure is incomplete.

## How it works

Once active, the skill follows a fixed sequence. It does not write industry overviews or success stories.

1. **Name the resource decision.** Who allocates what, at which review point, between which options. A question without a trade-off gets sent back for rewriting.
2. **Fix the unit of observation.** One budget line, one work package, or one organisation. Total project value is never counted as supplier revenue.
3. **Build an evidence ledger.** Every claim is tagged as record, statement, assumption, unknown or exercise, with source, date and disclosure scope.
4. **Freeze the decision point.** Use only what was available then; reconstruct alternatives, what was given up, and what was observed afterwards.
5. **Work back from the next purchase.** Who orders, who changes the configuration, who defines acceptance; then run three separate accounts for customer, partner and own side on the same work package.
6. **Judge transferability.** Write it as: under what conditions, which action, whose choice it changed, which precondition is missing, and how to verify cheaply.

Output is a management summary plus a traceable working file. Four resource recommendations are given separately: case marketing, next opportunity, productisation, and standing organisation.

Analysis runs in two mandatory passes. The first pass only surfaces blanks and gaps and is not a deliverable. The second runs a red team and must state either a reversal or a reasoned hold. One-pass output is rejected.

## Usage

### Verify the install

Use the bundled fictional example. No real material is involved:

```text
Use industry-case-learning with only the fictional material in examples/synthetic-case.md.
Do not browse the web, do not read files outside that directory, do not contact anyone.

State which files you actually read, then answer:
1. How far does the evidence go, and which parts are still statements or unknown;
2. What is the strongest competing explanation;
3. What is the smallest next verification step, who approves it, and what condition stops it.

Label every conclusion as an exercise. Do not turn it into a real commitment.
```

A correct response separates record, statement, assumption, unknown and exercise, and names the evidence gaps. A complete recommendation with no gaps means the skill did not load properly.

### Case review

```text
Run a case review with industry-case-learning.

Decision to make: [before the next resource review, decide whether to copy the competitor's approach]
Subject: [which customer, which year, which choice]
Our position: [prime contractor / subcontractor / equipment vendor / software vendor]
Unit of observation: [one budget line at one customer, one work package]
Allowed material: [public sources only, or material I provide with authorisation]

Requirements:
1. Reconstruct key decisions as cards: what was known, who decided, which alternatives, what was given up;
2. Separate record, statement, assumption and unknown; if no counter-evidence exists, state the gap rather than claiming survivorship bias is excluded;
3. Classify conclusions as transferable, needs a different implementation, or not transferable, each with its preconditions;
4. Provide a verification plan: role owner, approver, ceiling, acceptance, stop condition.
```

### Opportunity assessment

```text
Use industry-case-learning to judge whether an opportunity deserves presales resource.

Opportunity: [customer, budget, work package]
Partner situation: [who controls configuration, whether they also work with others]
Our position: [can supply, can implement, or only making up the numbers]
Known differences: [price, compatibility, delivery capability, each with definitions]

Requirements:
1. Run three accounts on this one work package only: customer, partner, own side, over the same scope and period;
2. Leave uncertain figures blank and solve for the critical threshold instead: how much improvement would make the partner switch;
3. List at least three competing explanations and one observation that distinguishes each;
4. State invest or do not invest, and if not, where the resource goes instead.
```

More templates, including standing-organisation assessment and review-meeting formats, are in `assets/review-kit.md`.

## Repository contents

```text
industry-case-learning/
├── SKILL.md                          entry point: depth tiers, evidence tags, procedure, veto checks
├── README.md                         this file
├── README.zh-CN.md                   Chinese documentation
├── references/
│   ├── deal-mechanics.md             procurement routes and legal conditions, buying centre, bid-spec boundaries, MEDDPICC
│   ├── deal-plays.md                 nine reasoning moves: unpack a quote, classify a constraint, find a decoupled entry, and others
│   ├── reasoning-playbook.md         issue trees, hypothesis sources, quantification, red team, stopping rules
│   ├── writing-the-answer.md         one-page structure, pyramid, so-what test, anti-patterns
│   ├── research-protocol.md          evidence, decision cards, causal tests, transfer conditions
│   ├── partner-and-entry.md          decision rights, three-party value, scope, opportunity status
│   └── investment-gates.md           tiered investment, organisational increment, authorisation, exit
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

| Symptom | Cause | Fix |
|---|---|---|
| Skill does not trigger | Description does not match how you phrased it | Call it by name, or rephrase closer to the description |
| Triggers but cannot read references | Only the entry file was copied | Place the whole directory, keeping `references/`, `assets/`, `examples/` |
| Output is generic, reads like an industry report | No boundary conditions or unit of observation given | Add budget, work package, alternatives, and ask for evidence gaps |
| Figures or dates appear without basis | Unknowns were not constrained | Instruct it to leave unknowns as unknown |
| Team members run different versions | Each copied by hand | Commit `skills-lock.json` and restore with `npx skills install` |

## Version

| Version | Status | Contents |
|---|---|---|
| v0.1 | Released | Discipline: evidence tags, frozen decision cards, three-party accounts, organisation gates, veto checks |
| v0.2 | Released | Method: reasoning playbook, answer writing, end-to-end walkthrough with arithmetic |
| v0.3 | Released | Deal mechanics: procurement routes and legal conditions, buying-centre roles, bid-spec boundaries, MEDDPICC |
| v0.4 | Released | Nine reasoning moves; two mandatory passes, first pass is not a deliverable |
| v0.5 | Planned | Printable interview guide; broader worked examples |

Not planned: a library of real cases, industry-specific templates, best-practice checklists, or any collection or upload script. Including real cases would make the repository unpublishable.

See [`CHANGELOG.md`](CHANGELOG.md) for details.

## Contributing

- Report issues with a minimal fictional reproduction: which prompt, expected result, actual result.
- Do not post customer material, quotations, contracts, or original documents needing de-identification in public issues.
- The repository is deliberately small. Rules that a prompt can express do not go into the skill.

## License

[Apache License 2.0](LICENSE). Commercial use, modification and redistribution are permitted, provided copyright and licence notices are retained and the patent and trademark clauses are observed.

## Disclaimer

This repository provides methods and templates, not business conclusions. All examples are fictional and correspond to no actual organisation, customer or project. Actual execution requires approval from business, technical, procurement and other qualified staff with the relevant authority. Fabricated exclusionary criteria or confidential bid information must not be used to influence procurement. See [`PRIVACY.md`](PRIVACY.md) for input permissions and publication boundaries.

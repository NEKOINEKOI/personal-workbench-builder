# Personal Workbench Builder Skill

<!-- TOMOAI:LANG:BEGIN -->
[中文](README.md) · **English**
<!-- TOMOAI:LANG:END -->

A skill for thinking the requirements through before writing code.

Most AI coding failures are not bad code — they are **starting to build before the requirements are clear**. The result is not what you wanted, and three rounds of rework cost more than starting over.

This skill handles requirements judgment, minimal necessary interview, scope control, workbench blueprint, development handoff and acceptance before coding, turning a vague "I want a tool" into a complete plan an agent can execute directly.

## What it prevents

When you tell an AI "build me an XX tool", common failures:

- The AI does not know what type you want (dashboard? tracker? action workspace?), so it heads in the wrong direction
- Features without a data source get hardcoded and filled with fake data
- The first version packs in 20 features and none of them works end to end
- Buttons do nothing and you cannot tell what the system is doing
- No critical task loop; the finished result is a pile of scattered features

This skill blocks these problems before coding starts.

## Four workbench types

The skill first determines which type you are building:

| Type | Trait | Typical features |
|---|---|---|
| **Dashboard** (`dashboard`) | Open to see the state; little interaction inside | Today's overview, project status, schedule summary, stats |
| **Tracker** (`tracker`) | Long-term data maintenance, CRUD | To-dos, habits, accounts, notes, subscriptions, customer records |
| **Action workspace** (`action_workspace`) | Complete tasks inside, calling AI / APIs / automation | Weekly reports, file analysis, batch processing, model calls, sending results |
| **Hybrid** (`hybrid`) | A mix of the above three | |

Get the type wrong and everything after it is wasted.

## 17 stages (0–16)

| Stage | What it does |
|---|---|
| 0 Requirements completeness check | Score six items (0–12) to choose fast or deep mode |
| 1 Product type check | Dashboard / tracker / action / hybrid |
| 2 Mode selection | Fast mode (≤5 features, 6 interview rounds) or deep mode |
| 3 Minimal necessary interview | Ask only questions that affect the plan; stop after two rounds with no new information |
| 4 Candidate feature generation | Turn natural language into feature cards (data source, trigger, failure handling) |
| 5 Feature selection | Rank by value score; keep only 3–5 modules for v1 |
| 6 Critical task loop | Define at least one complete task path; a feature pile is not acceptable |
| 7 Default architecture | Technical defaults for single-user local / multi-device sync / AI-required |
| 8 Workbench blueprint | Output the full plan for user confirmation |
| 9 Low-fidelity prototype | Confirm page structure and navigation, no real API |
| 10 Environment check | Check what the current environment can and cannot do |
| 11 Development handoff files | Generate REQUIREMENTS / BLUEPRINT / FEATURES / USER_FLOWS etc. for the coding agent |
| 12 Development | Implement only the current version; no scope creep |
| 13 Acceptance | Check features / data / errors / third parties / AI / mobile / task loop |
| 14 Success metrics | Define days opened per week and completions of the key task |
| 15 Delivery | State clearly what was done and what was not |
| 16 Iteration | Fix, simplify and delete first; add features last |

## Core principles

1. **Never re-ask what the user already said**
2. **Produce the plan as soon as information is sufficient; chase only key gaps**
3. **Do not write full code before the user confirms the blueprint**
4. **Every feature must pass the "four real-function questions"**: where does data come from? How does the user trigger it? What does the system execute? What happens on failure? — any unanswered question keeps it out of the current version
5. **Never pass fake data off as live data**
6. **Never leave buttons with no action**
7. **Do not rebuild what a mature tool already solves; keep or embed it**
8. **When iterating, fix, simplify and delete first; add features last**

## Installation

Works with Claude Code, Codex, WorkBuddy, Cursor and any agent compatible with the open skill standard:

```bash
git clone https://github.com/NEKOINEKOI/personal-workbench-builder ~/.workbuddy/skills/personal-workbench-builder
```

If your agent does not support Skills, paste `SKILL.md` into the conversation.

## File structure

```text
.
├── SKILL.md                              # Main flow and control rules (17-stage router)
├── manifest.json                         # V3 file list
├── references/
│   ├── requirement-interview.md          # Deep-mode interview template
│   ├── feature-card-template.md          # Feature card template
│   ├── core-workflow-template.md         # Critical task loop template
│   ├── workbench-blueprint-template.md   # Workbench blueprint template
│   ├── environment-check.md              # Environment capability check
│   ├── handoff-artifacts.md              # Development handoff templates
│   ├── development-rules.md              # Development rules
│   ├── acceptance-checklist.md           # Acceptance checklist
│   └── success-metrics.md                # Success metrics template
└── tests/
    └── scenario-tests.md                 # Seven stress-test scenarios
```

<!-- TOMOAI:FOOTER:BEGIN -->
---

## About the Author & License

I'm Zhijing (TOMOAI), an AI content creator behind the WeChat Official Account and WeChat Channels account "智井AI", covering hands-on AI tool reviews and practical workflows.

This project and all other TOMOAI open projects are **for personal learning and self-use only. No commercial use** (including but not limited to selling, renting, integrating into paid products, offering paid services, or using in a commercial environment). Third-party dependencies, tools and assets keep their own licenses. See [LICENSE](LICENSE) for details.

<div align="center">

| WeChat Official Account · 智井AI | WeChat Channels · 智井AI |
| :---: | :---: |
| <img src="assets/brand/wechat-public-account.png" alt="智井AI WeChat Official Account" width="220" /> | <img src="assets/brand/video-channel.png" alt="智井AI WeChat Channels" width="220" /> |

Scan to follow for AI tool reviews and practical updates. Star the repo if it helps.

[@NEKOINEKOI](https://github.com/NEKOINEKOI) · 智井AI · TOMOAI

</div>
<!-- TOMOAI:FOOTER:END -->

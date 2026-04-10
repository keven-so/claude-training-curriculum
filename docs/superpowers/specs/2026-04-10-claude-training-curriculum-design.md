# Claude Training Curriculum — Design Spec

**Date:** 2026-04-10
**Status:** Approved
**Author:** Keven (via brainstorming session)

---

## Overview

A structured training curriculum that takes beginners from zero AI knowledge through advanced Claude Code, Skills, Cowork, and an Obsidian-based second brain system using Karpathy autoresearch and LLM.md for continuous skill improvement.

**Primary audience:** Business partners and personal contacts — split into two learner tracks:
- **Non-Tech** — comfortable with computers and apps, no coding background, AI is brand new
- **Light Technical** — understands files/folders/basic tools, may have used AI before, new to Claude specifically

---

## Architecture

### Hub & Spoke with Track-Specific Onramps

```
claude-training/
├── tracks/
│   ├── non-tech/
│   │   ├── README.md                   ← "Start here" learning path card
│   │   └── phase-1/                    ← Track-specific onramp (longer, conceptual)
│   └── light-technical/
│       ├── README.md                   ← Fast-ramp learning path card
│       └── phase-1/                    ← Track-specific onramp (fast ramp)
├── shared/
│   ├── README.md                       ← Phases 2–4 index, both tracks merge here
│   ├── phase-2-claude-code/
│   ├── phase-3-skills-cowork/
│   └── phase-4-obsidian-autoresearch/
└── docs/
    └── superpowers/specs/              ← This file lives here
```

### Format Variants (per module)

Every module ships in **four format files**:

| Format | Filename suffix | Contents |
|---|---|---|
| Self-paced guide | `--self-paced.md` | Full written walkthrough, screenshots, annotated examples, "try this" exercises, FAQ |
| Workshop script | `--workshop.md` | Facilitator talking points, timing, discussion questions, live demo cues, slide outline |
| Hybrid | `--hybrid.md` | 1-page session prep card + milestone checklist + reference doc |
| Video outline | `--video-outline.md` | Scene-by-scene screencast script, on-screen actions, voiceover notes, exercise file list |

**Example:**
```
shared/phase-2-claude-code/
├── 2.1-terminal-basics--self-paced.md
├── 2.1-terminal-basics--workshop.md
├── 2.1-terminal-basics--hybrid.md
└── 2.1-terminal-basics--video-outline.md
```

### Audience Notes in Shared Phases

Shared files (Phases 2–4) use callout blocks to serve both audiences without duplicating files:

```markdown
> 🟡 **Non-Tech Note:** If the terminal feels intimidating,
> start with the Terminal Basics video before this section.

> 🔵 **Light-Tech Note:** You can skim 2.1 — jump straight
> to the CLAUDE.md module if you're comfortable in a terminal.
```

---

## Curriculum Phases

### Graduation Structure

Four progressive phases, each with a completion checklist and practical capstone:

| Phase | Name | Graduate can… | Est. Duration |
|---|---|---|---|
| 1 | AI Foundations | Use Claude conversationally for real daily tasks | Non-tech: 3–4 days / Light-tech: 1 day |
| 2 | Claude Code | Install, navigate terminal basics, run Claude Code | 3–4 days (shared) |
| 3 | Skills & Cowork | Trigger skills, collaborate via cowork, build a custom skill | 3–4 days (shared) |
| 4 | Second Brain | Run Obsidian + autoresearch + LLM.md loop independently | 4–5 days (shared) |

**Total:** ~1–2 weeks structured, or self-paced open-ended per module.

---

### Phase 1-A: Non-Tech Onramp
*Track-specific. ~3–4 days / 2 live sessions.*

| Module | Key Topics | Capstone |
|---|---|---|
| 1.1 — What is AI? | How LLMs work (no jargon), what Claude is vs. ChatGPT, mental model: "brilliant collaborator, not a search engine" | Write 3 prompts that solve a real problem you have today |
| 1.2 — Talking to Claude | Prompt structure, context, iteration, tone; claude.ai walkthrough | Build a 10-minute daily workflow using Claude only |
| 1.3 — Claude for Your Work | Use cases: writing, research, summarizing, brainstorming, planning | Build a personal "prompt library" of 5 reusable prompts |
| **Phase Graduation** | Checklist + capstone: "Solve a real work problem using only Claude in under 15 minutes" | ✅ |

---

### Phase 1-B: Light Technical Onramp
*Track-specific. ~1 day / 1 live session.*

| Module | Key Topics | Capstone |
|---|---|---|
| 1.1 — Claude vs. The Rest | Mental model, API vs. chat, what makes Claude different, strengths/limits | Compare outputs: Claude vs. competitor on your actual use case |
| 1.2 — Power Prompting | System prompts, context windows, chaining, output formatting | Build a reusable prompt template for a workflow you own |
| **Phase Graduation** | Fast-track checklist + capstone: "Build a prompt chain that automates a 3-step task" | ✅ |

---

### Phase 2: Claude Code *(Shared)*
*~3–4 days / 2 sessions.*

| Module | Key Topics | Audience Notes | Capstone |
|---|---|---|---|
| 2.1 — Terminal Basics | What a terminal is, navigation, running commands | 🟡 Non-tech gets extra scaffolding callout | Open terminal, navigate to folder, run `claude` |
| 2.2 — Installing Claude Code | Node/npm, `claude` CLI install, API key setup, first run | — | Working Claude Code session |
| 2.3 — Claude Code in Practice | Slash commands, file reading, asking Claude to edit code/docs | — | Ask Claude to improve a real document or script |
| 2.4 — CLAUDE.md | What it is, why it matters, writing your own | 🔵 Light-tech: extend their existing system prompt knowledge | Draft your personal CLAUDE.md |
| **Phase Graduation** | "Use Claude Code to complete a task you couldn't do in the chat UI" | — | ✅ |

---

### Phase 3: Skills & Cowork *(Shared)*
*~3–4 days / 2 sessions.*

| Module | Key Topics | Capstone |
|---|---|---|
| 3.1 — What are Skills? | Architecture overview, SKILL.md + scripts, how auto-activation works | Trigger 3 built-in skills on real tasks |
| 3.2 — Using Skills | Running autoresearch, gmail-inbox, scrape-leads, etc.; reading SKILL.md files | Complete an end-to-end workflow using 2+ skills |
| 3.3 — Cowork | What cowork is, shared sessions, collaboration patterns, use cases | Run a cowork session with a partner on a shared task |
| 3.4 — Building a Simple Skill | Anatomy of a skill, writing a SKILL.md, adding a script, self-annealing loop | Write and test your first custom skill |
| **Phase Graduation** | "Automate a real recurring task using a skill + cowork session" | ✅ |

---

### Phase 4: Obsidian + Second Brain *(Shared)*
*~4–5 days / 2–3 sessions.*

| Module | Key Topics | Capstone |
|---|---|---|
| 4.1 — Obsidian Setup | Install, vault structure, folders, templates, daily notes | Working vault with `Intelligence/Conversations/` folder structure |
| 4.2 — Claude + Obsidian | Saving conversations, linking notes, memory across sessions via episodic memory | 5 saved conversation summaries in vault |
| 4.3 — Karpathy Autoresearch | The Modify→Verify→Keep/Discard→Repeat loop, `/autoresearch` skill commands | Run autoresearch on a topic you want to improve at |
| 4.4 — LLM.md for Skill Growth | What LLM.md is, how to write it, using it to shape Claude's outputs over time | Write your first LLM.md and run a skill that uses it |
| 4.5 — The Compound Loop | Tying it all together: daily workflow, how the system compounds over time | Full demo: Claude Code + skill + autoresearch + vault note in one session |
| **Phase Graduation** | "Run your second brain for 3 days and show what it learned" | ✅ |

---

## File Naming Convention

```
{phase-number}.{module-number}-{module-slug}--{format}.md
```

Examples:
- `1.1-what-is-ai--self-paced.md`
- `2.3-claude-code-in-practice--workshop.md`
- `4.3-karpathy-autoresearch--video-outline.md`

---

## Navigation / Index Layer

| File | Purpose |
|---|---|
| `tracks/non-tech/README.md` | "Start here" card for non-tech learners — full learning path |
| `tracks/light-technical/README.md` | Fast-ramp card for light-tech learners |
| `shared/README.md` | Phases 2–4 index, used by both tracks after Phase 1 graduation |
| `claude-training/README.md` | Master index — links to both tracks and shared phases |

---

## Pacing Summary

| Mode | Non-Tech Total | Light-Tech Total |
|---|---|---|
| Short course (structured) | ~2 weeks, 1–3 hrs/day | ~1.5 weeks, 1–3 hrs/day |
| Self-paced | Open-ended, module by module | Open-ended, module by module |

---

## Out of Scope

- Writing the actual content of each module (that is the implementation phase)
- Video production / recording (outlines only are in scope)
- Building a web-based learning portal
- Hosting or LMS integration

---

## Success Criteria

1. A learner can pick up any module file and complete it without outside help
2. A facilitator can run any workshop session from the workshop script alone
3. Both tracks feel native to their audience — non-tech never feels talked down to, light-tech never feels slowed down
4. The curriculum is maintainable: fixing one shared module fixes it for both tracks
5. Every phase has a clear graduation capstone with a pass/fail checklist

# Claude Training Curriculum Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build 76 Markdown curriculum files (4 index/README + 72 module files across 2 learner tracks and 4 delivery formats) that teach complete beginners how to use Claude, Claude Code, Skills, Cowork, and an Obsidian second brain.

**Architecture:** Hub & Spoke — two track-specific Phase 1 onramps (non-tech + light-technical) merge into shared Phases 2–4 (Claude Code, Skills/Cowork, Obsidian). Every module ships in 4 format variants: self-paced guide, workshop script, hybrid session card, and video outline.

**Tech Stack:** Markdown only. No build system. Git for version control. Files live in `claude-training/` directory.

---

## Content Quality Checklist (used as "test" for every file)

Before committing any module file, verify:
- [ ] No placeholder text ("TBD", "TODO", "lorem ipsum", "add content here")
- [ ] Audience is correct (non-tech: no jargon / light-tech: assumes basic tech literacy)
- [ ] Capstone exercise is specific and achievable
- [ ] Format contract is met (see per-format rules below)
- [ ] Shared-phase files include both `🟡 Non-Tech Note` and `🔵 Light-Tech Note` callouts where relevant
- [ ] File naming matches convention: `{N.M}-{slug}--{format}.md`

### Per-Format Contracts

**`--self-paced.md`** must include:
- Overview paragraph
- Step-by-step walkthrough with numbered steps
- At least one "Try This" exercise block
- FAQ section (min 3 Q&As)
- Capstone exercise with pass criteria

**`--workshop.md`** must include:
- Session overview (time estimate, materials needed)
- Facilitator talking points per section (with timing)
- At least 2 discussion questions
- Live demo cues (what to show on screen)
- Slide outline (section titles + bullet points)

**`--hybrid.md`** must include:
- 1-page session prep card (what learner does BEFORE the session)
- Milestone checklist (what to complete DURING)
- Reference card (1-page cheat sheet to KEEP AFTER)

**`--video-outline.md`** must include:
- Scene list with timestamps
- On-screen action notes per scene
- Voiceover script (full sentences, not bullet points)
- Exercise file list (what the viewer downloads/creates)

---

## File Map

```
claude-training/
├── README.md
├── tracks/
│   ├── non-tech/
│   │   ├── README.md
│   │   └── phase-1/
│   │       ├── 1.1-what-is-ai--self-paced.md
│   │       ├── 1.1-what-is-ai--workshop.md
│   │       ├── 1.1-what-is-ai--hybrid.md
│   │       ├── 1.1-what-is-ai--video-outline.md
│   │       ├── 1.2-talking-to-claude--self-paced.md
│   │       ├── 1.2-talking-to-claude--workshop.md
│   │       ├── 1.2-talking-to-claude--hybrid.md
│   │       ├── 1.2-talking-to-claude--video-outline.md
│   │       ├── 1.3-claude-for-your-work--self-paced.md
│   │       ├── 1.3-claude-for-your-work--workshop.md
│   │       ├── 1.3-claude-for-your-work--hybrid.md
│   │       ├── 1.3-claude-for-your-work--video-outline.md
│   │       └── phase-1-graduation.md
│   └── light-technical/
│       ├── README.md
│       └── phase-1/
│           ├── 1.1-claude-vs-the-rest--self-paced.md
│           ├── 1.1-claude-vs-the-rest--workshop.md
│           ├── 1.1-claude-vs-the-rest--hybrid.md
│           ├── 1.1-claude-vs-the-rest--video-outline.md
│           ├── 1.2-power-prompting--self-paced.md
│           ├── 1.2-power-prompting--workshop.md
│           ├── 1.2-power-prompting--hybrid.md
│           ├── 1.2-power-prompting--video-outline.md
│           └── phase-1-graduation.md
└── shared/
    ├── README.md
    ├── phase-2-claude-code/
    │   ├── 2.1-terminal-basics--self-paced.md
    │   ├── 2.1-terminal-basics--workshop.md
    │   ├── 2.1-terminal-basics--hybrid.md
    │   ├── 2.1-terminal-basics--video-outline.md
    │   ├── 2.2-installing-claude-code--self-paced.md
    │   ├── 2.2-installing-claude-code--workshop.md
    │   ├── 2.2-installing-claude-code--hybrid.md
    │   ├── 2.2-installing-claude-code--video-outline.md
    │   ├── 2.3-claude-code-in-practice--self-paced.md
    │   ├── 2.3-claude-code-in-practice--workshop.md
    │   ├── 2.3-claude-code-in-practice--hybrid.md
    │   ├── 2.3-claude-code-in-practice--video-outline.md
    │   ├── 2.4-claude-md--self-paced.md
    │   ├── 2.4-claude-md--workshop.md
    │   ├── 2.4-claude-md--hybrid.md
    │   ├── 2.4-claude-md--video-outline.md
    │   └── phase-2-graduation.md
    ├── phase-3-skills-cowork/
    │   ├── 3.1-what-are-skills--self-paced.md
    │   ├── 3.1-what-are-skills--workshop.md
    │   ├── 3.1-what-are-skills--hybrid.md
    │   ├── 3.1-what-are-skills--video-outline.md
    │   ├── 3.2-using-skills--self-paced.md
    │   ├── 3.2-using-skills--workshop.md
    │   ├── 3.2-using-skills--hybrid.md
    │   ├── 3.2-using-skills--video-outline.md
    │   ├── 3.3-cowork--self-paced.md
    │   ├── 3.3-cowork--workshop.md
    │   ├── 3.3-cowork--hybrid.md
    │   ├── 3.3-cowork--video-outline.md
    │   ├── 3.4-building-a-simple-skill--self-paced.md
    │   ├── 3.4-building-a-simple-skill--workshop.md
    │   ├── 3.4-building-a-simple-skill--hybrid.md
    │   ├── 3.4-building-a-simple-skill--video-outline.md
    │   └── phase-3-graduation.md
    └── phase-4-obsidian-autoresearch/
        ├── 4.1-obsidian-setup--self-paced.md
        ├── 4.1-obsidian-setup--workshop.md
        ├── 4.1-obsidian-setup--hybrid.md
        ├── 4.1-obsidian-setup--video-outline.md
        ├── 4.2-claude-and-obsidian--self-paced.md
        ├── 4.2-claude-and-obsidian--workshop.md
        ├── 4.2-claude-and-obsidian--hybrid.md
        ├── 4.2-claude-and-obsidian--video-outline.md
        ├── 4.3-karpathy-autoresearch--self-paced.md
        ├── 4.3-karpathy-autoresearch--workshop.md
        ├── 4.3-karpathy-autoresearch--hybrid.md
        ├── 4.3-karpathy-autoresearch--video-outline.md
        ├── 4.4-llm-md-for-skill-growth--self-paced.md
        ├── 4.4-llm-md-for-skill-growth--workshop.md
        ├── 4.4-llm-md-for-skill-growth--hybrid.md
        ├── 4.4-llm-md-for-skill-growth--video-outline.md
        ├── 4.5-the-compound-loop--self-paced.md
        ├── 4.5-the-compound-loop--workshop.md
        ├── 4.5-the-compound-loop--hybrid.md
        ├── 4.5-the-compound-loop--video-outline.md
        └── phase-4-graduation.md
```

---

## Chunk 1: Navigation & Index Layer

*Dependencies: none — build this first so all other files have somewhere to link to.*

### Task 1: Master README + Directory Scaffold

**Files:**
- Create: `claude-training/README.md`
- Create: `tracks/non-tech/README.md`
- Create: `tracks/light-technical/README.md`
- Create: `shared/README.md`

- [ ] **Step 1: Create directory structure**

```bash
cd "/Users/kevenso/Keven's Folder/Claude Training"
mkdir -p tracks/non-tech/phase-1
mkdir -p tracks/light-technical/phase-1
mkdir -p shared/phase-2-claude-code
mkdir -p shared/phase-3-skills-cowork
mkdir -p shared/phase-4-obsidian-autoresearch
```

Expected: No errors. Run `ls tracks/ shared/` to verify.

- [ ] **Step 2: Write `claude-training/README.md` — master index**

Content must include:
- What this curriculum is and who it's for
- "Which track are you?" decision tree (2 questions → routes to non-tech or light-tech)
- Quick-start table with links to both track READMEs
- Phase overview table (phases 1–4, what each unlocks)
- How to use the 4 format variants (when to use self-paced vs workshop vs hybrid vs video)

- [ ] **Step 3: Write `tracks/non-tech/README.md` — non-tech learning path card**

Content must include:
- "You belong here if…" section (3 bullet criteria)
- Full learning path table: Module → Format recommendation → Est. time → Link
- Phase 1 modules listed with direct file links
- Arrow pointing to `shared/README.md` after Phase 1 graduation
- Encouragement framing: "No code required. Ever."

- [ ] **Step 4: Write `tracks/light-technical/README.md` — light-tech fast-ramp card**

Content must include:
- "You belong here if…" section (3 bullet criteria)
- Condensed learning path (Phase 1 is 1 day, not 3–4)
- Phase 1 modules listed with direct file links
- Arrow pointing to `shared/README.md` after Phase 1 graduation
- Note: "If you finish Phase 1 in an afternoon, that's expected."

- [ ] **Step 5: Write `shared/README.md` — shared phases index**

Content must include:
- "You're here because you completed Phase 1 — welcome to the shared track"
- Phase 2, 3, 4 overview with module lists and file links
- Graduation checklist links for each phase
- Note explaining audience callout blocks (🟡 🔵)

- [ ] **Step 6: Validate all 4 README files**

Check each against:
- [ ] All linked files exist (or are clearly marked "coming soon")
- [ ] No placeholder text
- [ ] Audience is clearly distinguished
- [ ] Navigation flows logically (non-tech → phase-1 → shared, light-tech → phase-1 → shared)

- [ ] **Step 7: Commit**

```bash
cd "/Users/kevenso/Keven's Folder/Claude Training"
git add README.md tracks/non-tech/README.md tracks/light-technical/README.md shared/README.md
git commit -m "feat: add navigation index layer (4 README files)"
```

---

## Chunk 2: Phase 1-A — Non-Tech Onramp

*Dependencies: Chunk 1 complete (directory structure exists).*
*13 files: 3 modules × 4 formats + 1 graduation checklist.*

### Task 2: Module 1.1 — What is AI? (Non-Tech)

**Files:**
- Create: `tracks/non-tech/phase-1/1.1-what-is-ai--self-paced.md`
- Create: `tracks/non-tech/phase-1/1.1-what-is-ai--workshop.md`
- Create: `tracks/non-tech/phase-1/1.1-what-is-ai--hybrid.md`
- Create: `tracks/non-tech/phase-1/1.1-what-is-ai--video-outline.md`

**Topic coverage required across all 4 files:**
- How LLMs work: autocomplete at massive scale (no math, no jargon)
- Claude vs. ChatGPT vs. Google: what makes Claude different
- The "brilliant collaborator" mental model vs. search engine mental model
- What Claude can and cannot do (honest limits, not hype)
- Capstone: Write 3 prompts that solve a real problem you have today

- [ ] **Step 1: Write `1.1-what-is-ai--self-paced.md`**

Structure:
```markdown
# Module 1.1 — What is AI?
## Overview
## How AI Actually Works (No Jargon)
## Claude vs. Everything Else
## The Right Mental Model
## What Claude Can (and Can't) Do
## Try This: Your First 3 Prompts
## FAQ
## Capstone Exercise
```
Validate against self-paced format contract before moving on.

- [ ] **Step 2: Write `1.1-what-is-ai--workshop.md`**

Structure:
```markdown
# Workshop Script — Module 1.1: What is AI?
## Session Overview (60 min | No materials needed)
## Part 1: Opening Hook (10 min)
## Part 2: How AI Works (15 min)
## Part 3: Live Demo — Claude vs. Google (15 min)
## Part 4: The Mental Model (10 min)
## Part 5: Try It Together (10 min)
## Slide Outline
```
Validate against workshop format contract before moving on.

- [ ] **Step 3: Write `1.1-what-is-ai--hybrid.md`**

Structure:
```markdown
# Hybrid Session Card — Module 1.1: What is AI?
## Pre-Session Prep (do before meeting)
## Session Milestones (do together)
## Reference Card (keep this)
```
Validate against hybrid format contract before moving on.

- [ ] **Step 4: Write `1.1-what-is-ai--video-outline.md`**

Structure:
```markdown
# Video Outline — Module 1.1: What is AI?
## Scene List
| # | Title | Duration | On-Screen Action | Voiceover |
## Exercise Files
```
Validate against video outline format contract before moving on.

- [ ] **Step 5: Validate all 4 files against Content Quality Checklist**

- [ ] **Step 6: Commit**

```bash
git add tracks/non-tech/phase-1/1.1-*
git commit -m "feat: add Module 1.1 What is AI (non-tech, all 4 formats)"
```

---

### Task 3: Module 1.2 — Talking to Claude (Non-Tech)

**Files:**
- Create: `tracks/non-tech/phase-1/1.2-talking-to-claude--self-paced.md`
- Create: `tracks/non-tech/phase-1/1.2-talking-to-claude--workshop.md`
- Create: `tracks/non-tech/phase-1/1.2-talking-to-claude--hybrid.md`
- Create: `tracks/non-tech/phase-1/1.2-talking-to-claude--video-outline.md`

**Topic coverage required:**
- Prompt structure: role + context + task + format
- Context: why giving Claude more info gets better results
- Iteration: how to refine, push back, redirect
- Tone and style: how to ask Claude to change its voice
- claude.ai walkthrough: where to type, how to start a new conversation, Projects feature
- Capstone: Build a 10-minute daily workflow using Claude only

- [ ] **Step 1: Write `1.2-talking-to-claude--self-paced.md`**

Must include a "Prompt Anatomy" diagram (ASCII or table) showing role/context/task/format. Must include 5 real before/after prompt examples showing improvement.

- [ ] **Step 2: Write `1.2-talking-to-claude--workshop.md`**

Must include a live demo cue: "Open claude.ai and type this together." Must include a pair exercise where learners critique each other's prompts.

- [ ] **Step 3: Write `1.2-talking-to-claude--hybrid.md`**

Reference card must include the prompt anatomy template as a copy-paste starter.

- [ ] **Step 4: Write `1.2-talking-to-claude--video-outline.md`**

Must include a scene showing a bad prompt, then showing how to improve it step-by-step on screen.

- [ ] **Step 5: Validate all 4 files against Content Quality Checklist**

- [ ] **Step 6: Commit**

```bash
git add tracks/non-tech/phase-1/1.2-*
git commit -m "feat: add Module 1.2 Talking to Claude (non-tech, all 4 formats)"
```

---

### Task 4: Module 1.3 — Claude for Your Work (Non-Tech)

**Files:**
- Create: `tracks/non-tech/phase-1/1.3-claude-for-your-work--self-paced.md`
- Create: `tracks/non-tech/phase-1/1.3-claude-for-your-work--workshop.md`
- Create: `tracks/non-tech/phase-1/1.3-claude-for-your-work--hybrid.md`
- Create: `tracks/non-tech/phase-1/1.3-claude-for-your-work--video-outline.md`

**Topic coverage required:**
- Writing: emails, reports, proposals, social posts
- Research: summarizing long docs, comparing options, finding pros/cons
- Brainstorming: ideation, naming, planning
- Summarizing: paste a long article/meeting notes and get key points
- Planning: project plans, agendas, checklists
- Capstone: Build a personal "prompt library" of 5 reusable prompts

- [ ] **Step 1: Write `1.3-claude-for-your-work--self-paced.md`**

Must include a "Use Case Library" section with 10 real example prompts across all 5 categories. Prompts must be copy-paste ready.

- [ ] **Step 2: Write `1.3-claude-for-your-work--workshop.md`**

Must include a "use case bingo" activity where learners identify which category their daily tasks fall into.

- [ ] **Step 3: Write `1.3-claude-for-your-work--hybrid.md`**

Reference card must be a one-page "Claude Cheat Sheet" — the 5 use case categories with a starter prompt for each.

- [ ] **Step 4: Write `1.3-claude-for-your-work--video-outline.md`**

Must show 3 real workplace scenarios end-to-end (e.g., "Summarize this 20-page report into 5 bullet points").

- [ ] **Step 5: Validate all 4 files against Content Quality Checklist**

- [ ] **Step 6: Commit**

```bash
git add tracks/non-tech/phase-1/1.3-*
git commit -m "feat: add Module 1.3 Claude for Your Work (non-tech, all 4 formats)"
```

---

### Task 5: Phase 1-A Graduation Checklist

**Files:**
- Create: `tracks/non-tech/phase-1/phase-1-graduation.md`

- [ ] **Step 1: Write graduation checklist**

Must include:
- "You're ready to graduate if…" — 10-item pass/fail checklist
- Capstone task: "Solve a real work problem using only Claude in under 15 minutes"
- Capstone grading rubric (what counts as a pass)
- "What's next" section → links to `shared/README.md` Phase 2

- [ ] **Step 2: Validate and commit**

```bash
git add tracks/non-tech/phase-1/phase-1-graduation.md
git commit -m "feat: add Phase 1-A graduation checklist (non-tech)"
```

---

## Chunk 3: Phase 1-B — Light Technical Onramp

*Dependencies: Chunk 1 complete.*
*9 files: 2 modules × 4 formats + 1 graduation checklist.*

### Task 6: Module 1.1 — Claude vs. The Rest (Light Technical)

**Files:**
- Create: `tracks/light-technical/phase-1/1.1-claude-vs-the-rest--self-paced.md`
- Create: `tracks/light-technical/phase-1/1.1-claude-vs-the-rest--workshop.md`
- Create: `tracks/light-technical/phase-1/1.1-claude-vs-the-rest--hybrid.md`
- Create: `tracks/light-technical/phase-1/1.1-claude-vs-the-rest--video-outline.md`

**Topic coverage required:**
- Mental model: how Claude differs from GPT-4, Gemini, Copilot
- API vs. chat: what the API unlocks vs. claude.ai
- Claude's constitutional AI approach and why it matters practically
- Strengths: long context, instruction following, reasoning
- Limits: knowledge cutoff, hallucination, no real-time data
- Capstone: Compare outputs — Claude vs. competitor on your actual use case

Audience note: **assume technical literacy**. No need to explain what a model is. Focus on differentiation and practical implications.

- [ ] **Step 1: Write `1.1-claude-vs-the-rest--self-paced.md`**

Must include a comparison table: Claude vs. GPT-4o vs. Gemini (5 dimensions). Must include a "When to use which" decision guide.

- [ ] **Step 2: Write `1.1-claude-vs-the-rest--workshop.md`**

Must include a live benchmark exercise: same prompt, 3 models, compare outputs in real time.

- [ ] **Step 3: Write `1.1-claude-vs-the-rest--hybrid.md`**

Reference card must include: the comparison table (Claude vs. GPT-4o vs. Gemini, 5 dimensions) as a one-page cheat sheet, and a "when to use which" quick-decision guide. Pre-session prep card: "Try the same prompt in Claude and one competitor before the session."

- [ ] **Step 4: Write `1.1-claude-vs-the-rest--video-outline.md`**

Must include: Scene 1 — side-by-side live benchmark (same prompt, 3 models on screen). Scene 2 — walking through the comparison table dimensions. Scene 3 — "When to pick Claude" decision walkthrough. Exercise file: a benchmark prompt template viewers run themselves.

- [ ] **Step 5: Validate all 4 files against Content Quality Checklist**

- [ ] **Step 6: Commit**

```bash
git add tracks/light-technical/phase-1/1.1-*
git commit -m "feat: add Module 1.1 Claude vs The Rest (light-tech, all 4 formats)"
```

---

### Task 7: Module 1.2 — Power Prompting (Light Technical)

**Files:**
- Create: `tracks/light-technical/phase-1/1.2-power-prompting--self-paced.md`
- Create: `tracks/light-technical/phase-1/1.2-power-prompting--workshop.md`
- Create: `tracks/light-technical/phase-1/1.2-power-prompting--hybrid.md`
- Create: `tracks/light-technical/phase-1/1.2-power-prompting--video-outline.md`

**Topic coverage required:**
- System prompts: what they are, how to write them, when to use them
- Context windows: tokens, how they're consumed, practical implications
- Prompt chaining: output of one prompt → input of next
- Output formatting: JSON, markdown, tables, structured responses
- Capstone: Build a reusable prompt template for a workflow you own

- [ ] **Step 1: Write `1.2-power-prompting--self-paced.md`**

Must include 3 real prompt chain examples with full prompt text shown. Must include a system prompt template learners can fork.

- [ ] **Step 2: Write `1.2-power-prompting--workshop.md`**

Must include a "build a chain together" live exercise with a shared starting prompt.

- [ ] **Step 3: Write `1.2-power-prompting--hybrid.md`**

Reference card must include the system prompt template + chain starter pattern.

- [ ] **Step 4: Write `1.2-power-prompting--video-outline.md`**

Must show a full prompt chain being built from scratch on screen.

- [ ] **Step 5: Validate all 4 files against Content Quality Checklist**

- [ ] **Step 6: Commit**

```bash
git add tracks/light-technical/phase-1/1.2-*
git commit -m "feat: add Module 1.2 Power Prompting (light-tech, all 4 formats)"
```

---

### Task 8: Phase 1-B Graduation Checklist

**Files:**
- Create: `tracks/light-technical/phase-1/phase-1-graduation.md`

- [ ] **Step 1: Write graduation checklist**

Must include:
- "You're ready to graduate if…" — 8-item pass/fail checklist (faster than non-tech)
- Capstone task: "Build a prompt chain that automates a 3-step task"
- "What's next" section → links to `shared/README.md` Phase 2
- Note: "If you're flying through this, that's expected — Phase 2 is where it gets interesting."

- [ ] **Step 2: Validate and commit**

```bash
git add tracks/light-technical/phase-1/phase-1-graduation.md
git commit -m "feat: add Phase 1-B graduation checklist (light-tech)"
```

---

## Chunk 4: Phase 2 — Claude Code (Shared)

*Dependencies: Chunks 1–3 complete (learners arrive here after Phase 1 graduation).*
*17 files: 4 modules × 4 formats + 1 graduation checklist.*

**Important:** All files in this phase include both `🟡 Non-Tech Note` and `🔵 Light-Tech Note` callout blocks where audience experience diverges.

### Task 9: Module 2.1 — Terminal Basics

**Files:**
- Create: `shared/phase-2-claude-code/2.1-terminal-basics--self-paced.md`
- Create: `shared/phase-2-claude-code/2.1-terminal-basics--workshop.md`
- Create: `shared/phase-2-claude-code/2.1-terminal-basics--hybrid.md`
- Create: `shared/phase-2-claude-code/2.1-terminal-basics--video-outline.md`

**Topic coverage required:**
- What a terminal/shell is and why we need it
- Opening Terminal on Mac / Command Prompt or WSL on Windows
- Essential commands: `pwd`, `ls`, `cd`, `mkdir`, `clear`
- Understanding file paths (absolute vs relative)
- Running a command: anatomy of `command --flag argument`
- Capstone: Open terminal, navigate to a folder, successfully run `claude --version`

🟡 Non-Tech Note required: "The terminal looks scary. Here's why it's actually simpler than a GUI."
🔵 Light-Tech Note required: "You can skim the command basics — jump to the 'Running claude' section."

- [ ] **Step 1: Write `2.1-terminal-basics--self-paced.md`**

Must include a command reference table (command | what it does | example). Must include a "Common Errors and Fixes" section (min 5 errors: permission denied, command not found, wrong directory, etc.).

- [ ] **Step 2: Write `2.1-terminal-basics--workshop.md`**

Must include facilitator note: "Walk slowly here. Non-tech learners may need 30+ min on this module alone."

- [ ] **Step 3: Write `2.1-terminal-basics--hybrid.md`**

Reference card must be a single-page terminal cheat sheet (the 8 most-used commands with examples).

- [ ] **Step 4: Write `2.1-terminal-basics--video-outline.md`**

Must include a scene showing each common error and how to recover from it.

- [ ] **Step 5: Validate all 4 files — check both audience callout blocks are present**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-2-claude-code/2.1-*
git commit -m "feat: add Module 2.1 Terminal Basics (shared, all 4 formats)"
```

---

### Task 10: Module 2.2 — Installing Claude Code

**Files:**
- Create: `shared/phase-2-claude-code/2.2-installing-claude-code--self-paced.md`
- Create: `shared/phase-2-claude-code/2.2-installing-claude-code--workshop.md`
- Create: `shared/phase-2-claude-code/2.2-installing-claude-code--hybrid.md`
- Create: `shared/phase-2-claude-code/2.2-installing-claude-code--video-outline.md`

**Topic coverage required:**
- Prerequisites: Node.js 18+, npm — how to check, how to install
- Installing Claude Code: `npm install -g @anthropic-ai/claude-code`
- Getting an API key from console.anthropic.com
- Setting the API key: `ANTHROPIC_API_KEY` environment variable
- Running `claude` for the first time
- Capstone: Working Claude Code session — ask Claude a question from the terminal

🟡 Non-Tech Note: Step-by-step Node install with screenshots described.
🔵 Light-Tech Note: "If you have nvm, use Node 20 LTS."

- [ ] **Step 1: Write `2.2-installing-claude-code--self-paced.md`**

Must include OS-specific install steps for Mac, Windows (WSL), and Linux. Must include a troubleshooting section: API key errors, npm permission errors, PATH issues.

- [ ] **Step 2: Write `2.2-installing-claude-code--workshop.md`**

Must include a facilitator "pre-flight check" section — what to verify on everyone's machine before the session starts.

- [ ] **Step 3: Write `2.2-installing-claude-code--hybrid.md`**

Pre-session prep card must say: "Install Node and Claude Code BEFORE the session using the self-paced guide."

- [ ] **Step 4: Write `2.2-installing-claude-code--video-outline.md`**

Must show the full install flow on a clean Mac, then on Windows/WSL.

- [ ] **Step 5: Validate all 4 files**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-2-claude-code/2.2-*
git commit -m "feat: add Module 2.2 Installing Claude Code (shared, all 4 formats)"
```

---

### Task 11: Module 2.3 — Claude Code in Practice

**Files:**
- Create: `shared/phase-2-claude-code/2.3-claude-code-in-practice--self-paced.md`
- Create: `shared/phase-2-claude-code/2.3-claude-code-in-practice--workshop.md`
- Create: `shared/phase-2-claude-code/2.3-claude-code-in-practice--hybrid.md`
- Create: `shared/phase-2-claude-code/2.3-claude-code-in-practice--video-outline.md`

**Topic coverage required:**
- The Claude Code interface: chat mode vs. command mode
- Slash commands: `/help`, `/clear`, `/compact`, `/cost`
- Reading files: how Claude reads your codebase/documents in context
- Asking Claude to edit files: the approval flow
- Plan mode vs. auto mode
- Capstone: Ask Claude to improve a real document or script you own

- [ ] **Step 1: Write `2.3-claude-code-in-practice--self-paced.md`**

Must include a "Slash Command Reference" table (all major commands with descriptions). Must include 3 real examples: editing a document, refactoring a script, summarizing a folder.

- [ ] **Step 2: Write `2.3-claude-code-in-practice--workshop.md`**

Must include a "follow along" session where the group improves the same sample document together.

- [ ] **Step 3: Write `2.3-claude-code-in-practice--hybrid.md`**

Pre-session prep card: "Open Claude Code and run `/help` before the session." Session milestones: (1) use a slash command, (2) have Claude read a file, (3) have Claude propose an edit and approve/reject it. Reference card: one-page slash command cheat sheet + approval flow diagram.

- [ ] **Step 4: Write `2.3-claude-code-in-practice--video-outline.md`**

Must show the approval flow (Claude proposes edit → user reviews → accepts/rejects).

- [ ] **Step 5: Validate all 4 files**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-2-claude-code/2.3-*
git commit -m "feat: add Module 2.3 Claude Code in Practice (shared, all 4 formats)"
```

---

### Task 12: Module 2.4 — CLAUDE.md

**Files:**
- Create: `shared/phase-2-claude-code/2.4-claude-md--self-paced.md`
- Create: `shared/phase-2-claude-code/2.4-claude-md--workshop.md`
- Create: `shared/phase-2-claude-code/2.4-claude-md--hybrid.md`
- Create: `shared/phase-2-claude-code/2.4-claude-md--video-outline.md`

**Topic coverage required:**
- What CLAUDE.md is: the persistent instruction file Claude reads at session start
- Why it matters: stops you repeating yourself, trains Claude on your preferences
- What to put in it: writing style, constraints, project context, tools available
- Where it lives: project-level vs. global (`~/.claude/CLAUDE.md`)
- How to iterate and improve it over time
- Capstone: Draft your personal CLAUDE.md

🔵 Light-Tech Note: "Think of CLAUDE.md as a system prompt that persists across every session."

- [ ] **Step 1: Write `2.4-claude-md--self-paced.md`**

Must include a CLAUDE.md template with sections: About Me / My Writing Style / My Constraints / Project Context / Tools I Use. Must include 3 real examples (a writer's CLAUDE.md, a developer's, a business person's).

- [ ] **Step 2: Write `2.4-claude-md--workshop.md`**

Must include a "write your CLAUDE.md live" exercise — 15 minutes, everyone writes their own, shares one section.

- [ ] **Step 3: Write `2.4-claude-md--hybrid.md`**

Reference card must include the CLAUDE.md template as a fill-in-the-blank starter.

- [ ] **Step 4: Write `2.4-claude-md--video-outline.md`**

Must show before/after: same request to Claude without CLAUDE.md, then with a good CLAUDE.md.

- [ ] **Step 5: Validate all 4 files**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-2-claude-code/2.4-*
git commit -m "feat: add Module 2.4 CLAUDE.md (shared, all 4 formats)"
```

---

### Task 13: Phase 2 Graduation Checklist

**Files:**
- Create: `shared/phase-2-claude-code/phase-2-graduation.md`

- [ ] **Step 1: Write graduation checklist**

Must include:
- 10-item pass/fail checklist covering all Phase 2 modules
- Capstone: "Use Claude Code to complete a task you couldn't do in the chat UI" — with 5 example task ideas
- Grading rubric
- "What's next" → link to Phase 3

- [ ] **Step 2: Validate and commit**

```bash
git add shared/phase-2-claude-code/phase-2-graduation.md
git commit -m "feat: add Phase 2 graduation checklist (Claude Code)"
```

---

## Chunk 5: Phase 3 — Skills & Cowork (Shared)

*Dependencies: Chunk 4 complete.*
*17 files: 4 modules × 4 formats + 1 graduation checklist.*

### Task 14: Module 3.1 — What are Skills?

**Files:**
- Create: `shared/phase-3-skills-cowork/3.1-what-are-skills--self-paced.md`
- Create: `shared/phase-3-skills-cowork/3.1-what-are-skills--workshop.md`
- Create: `shared/phase-3-skills-cowork/3.1-what-are-skills--hybrid.md`
- Create: `shared/phase-3-skills-cowork/3.1-what-are-skills--video-outline.md`

**Topic coverage required:**
- The Skills architecture: SKILL.md (instructions) + scripts/ folder (execution)
- Why skills exist: separates probabilistic AI from deterministic code
- Auto-activation: how Claude picks the right skill from your request
- Browsing available skills: `ls ~/.claude/skills/`
- Reading a SKILL.md to understand what a skill does
- Capstone: Trigger 3 built-in skills on real tasks

- [ ] **Step 1: Write `3.1-what-are-skills--self-paced.md`**

Must include a "Skill Anatomy" diagram showing SKILL.md → Claude reads → activates → runs scripts. Must list the top 10 most useful starter skills with one-line descriptions.

- [ ] **Step 2: Write `3.1-what-are-skills--workshop.md`**

Must include a "skill scavenger hunt" — learners find a skill that could help with their own workflow.

- [ ] **Step 3: Write `3.1-what-are-skills--hybrid.md`**

Pre-session prep card: "Run `ls ~/.claude/skills/` and pick one skill that sounds interesting — be ready to explain what you think it does." Session milestones: (1) browse 5 SKILL.md files, (2) trigger one skill. Reference card: skill anatomy diagram + the `ls ~/.claude/skills/` command + how to read a SKILL.md.

- [ ] **Step 4: Write `3.1-what-are-skills--video-outline.md`**

Must show Claude auto-activating a skill from a natural language request.

- [ ] **Step 5: Validate all 4 files**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-3-skills-cowork/3.1-*
git commit -m "feat: add Module 3.1 What are Skills (shared, all 4 formats)"
```

---

### Task 15: Module 3.2 — Using Skills

**Files:**
- Create: `shared/phase-3-skills-cowork/3.2-using-skills--self-paced.md`
- Create: `shared/phase-3-skills-cowork/3.2-using-skills--workshop.md`
- Create: `shared/phase-3-skills-cowork/3.2-using-skills--hybrid.md`
- Create: `shared/phase-3-skills-cowork/3.2-using-skills--video-outline.md`

**Topic coverage required:**
- Running the `autoresearch` skill
- Running the `gmail-inbox` skill
- Running the `classify-leads` skill (as an example of a pipeline skill)
- Reading skill output and understanding what happened
- The self-annealing loop: when a skill breaks, how Claude fixes and improves it
- Capstone: Complete an end-to-end workflow using 2+ skills chained together

- [ ] **Step 1: Write `3.2-using-skills--self-paced.md`**

Must include 3 end-to-end walkthroughs with exact commands and expected output. Must show what a skill's output looks like and how to interpret it.

- [ ] **Step 2: Write `3.2-using-skills--workshop.md`**

Must include a "pipeline challenge" — given a real-world goal, which 2+ skills would you chain?

- [ ] **Step 3: Write `3.2-using-skills--hybrid.md`**

Pre-session prep card: "Pick a real task you do repeatedly at work — bring it to the session." Session milestones: (1) run autoresearch on a topic, (2) run gmail-inbox, (3) chain 2 skills on your own task. Reference card: the 3 skills covered + how to chain them + what self-annealing means in practice.

- [ ] **Step 4: Write `3.2-using-skills--video-outline.md`**

Must show the self-annealing loop: a skill encounters an error, Claude fixes it, updates the SKILL.md.

- [ ] **Step 5: Validate all 4 files**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-3-skills-cowork/3.2-*
git commit -m "feat: add Module 3.2 Using Skills (shared, all 4 formats)"
```

---

### Task 16: Module 3.3 — Cowork

**Files:**
- Create: `shared/phase-3-skills-cowork/3.3-cowork--self-paced.md`
- Create: `shared/phase-3-skills-cowork/3.3-cowork--workshop.md`
- Create: `shared/phase-3-skills-cowork/3.3-cowork--hybrid.md`
- Create: `shared/phase-3-skills-cowork/3.3-cowork--video-outline.md`

**Topic coverage required:**
- What Cowork is: shared Claude Code sessions between two people
- Setting up a cowork session: the `setup-cowork` skill
- Collaboration patterns: who drives, how to hand off, staying in sync
- Use cases: pair programming, document review, shared research, onboarding
- What Cowork is NOT (not real-time like Google Docs — context is shared, not simultaneous typing)
- Capstone: Run a cowork session with a partner on a shared task

- [ ] **Step 1: Write `3.3-cowork--self-paced.md`**

Must include a step-by-step "Start your first Cowork session" guide. Must include a "Cowork etiquette" section (communication patterns that work well).

- [ ] **Step 2: Write `3.3-cowork--workshop.md`**

Must be structured as a paired exercise — the session IS the capstone. Facilitator pairs learners up and walks through a real shared task.

- [ ] **Step 3: Write `3.3-cowork--hybrid.md`**

Pre-session prep card: "Identify a task you'd benefit from doing with a partner — bring a partner to the session." Session milestones: (1) run setup-cowork skill, (2) complete one task together with a handoff. Reference card: cowork setup steps + etiquette guide (who drives, how to hand off, how to stay in sync).

- [ ] **Step 4: Write `3.3-cowork--video-outline.md`**

Must show two people's screens split — one driving Claude Code, one reviewing output.

- [ ] **Step 5: Validate all 4 files**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-3-skills-cowork/3.3-*
git commit -m "feat: add Module 3.3 Cowork (shared, all 4 formats)"
```

---

### Task 17: Module 3.4 — Building a Simple Skill

**Files:**
- Create: `shared/phase-3-skills-cowork/3.4-building-a-simple-skill--self-paced.md`
- Create: `shared/phase-3-skills-cowork/3.4-building-a-simple-skill--workshop.md`
- Create: `shared/phase-3-skills-cowork/3.4-building-a-simple-skill--hybrid.md`
- Create: `shared/phase-3-skills-cowork/3.4-building-a-simple-skill--video-outline.md`

**Topic coverage required:**
- Anatomy of a skill: the required SKILL.md frontmatter (name, description, version)
- Writing a SKILL.md: when to activate, what to do, what scripts to call
- Adding a script to `scripts/`: naming, permissions, how Claude calls it
- Testing your skill: invoke it, observe output, fix SKILL.md, repeat
- The self-annealing principle: update SKILL.md with what you learn
- Capstone: Write and test your first custom skill

- [ ] **Step 1: Write `3.4-building-a-simple-skill--self-paced.md`**

Must include a complete worked example: building a `daily-summary` skill from scratch (SKILL.md + one Python script). Full file content shown, not summarized.

- [ ] **Step 2: Write `3.4-building-a-simple-skill--workshop.md`**

Must include a "build your skill" live exercise with the facilitator building one on screen while learners build their own.

- [ ] **Step 3: Write `3.4-building-a-simple-skill--hybrid.md`**

Reference card must include the SKILL.md template with all required fields filled in.

- [ ] **Step 4: Write `3.4-building-a-simple-skill--video-outline.md`**

Must show the full build-test-fix loop at least twice.

- [ ] **Step 5: Validate all 4 files**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-3-skills-cowork/3.4-*
git commit -m "feat: add Module 3.4 Building a Simple Skill (shared, all 4 formats)"
```

---

### Task 18: Phase 3 Graduation Checklist

**Files:**
- Create: `shared/phase-3-skills-cowork/phase-3-graduation.md`

- [ ] **Step 1: Write graduation checklist**

Must include:
- 10-item pass/fail checklist covering all Phase 3 modules (2–3 items per module)
- Capstone: "Automate a real recurring task using a skill + cowork session" — with 4 example task ideas
- Grading rubric: what counts as "automated" (skill runs end-to-end without manual steps)
- "What's next" → link to Phase 4 (`shared/phase-4-obsidian-autoresearch/`)

- [ ] **Step 2: Validate and commit**

```bash
git add shared/phase-3-skills-cowork/phase-3-graduation.md
git commit -m "feat: add Phase 3 graduation checklist (Skills & Cowork)"
```

---

## Chunk 6: Phase 4 — Obsidian + Second Brain (Shared)

*Dependencies: Chunk 5 complete.*
*21 files: 5 modules × 4 formats + 1 graduation checklist.*

### Task 19: Module 4.1 — Obsidian Setup

**Files:**
- Create: `shared/phase-4-obsidian-autoresearch/4.1-obsidian-setup--self-paced.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.1-obsidian-setup--workshop.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.1-obsidian-setup--hybrid.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.1-obsidian-setup--video-outline.md`

**Topic coverage required:**
- Installing Obsidian (free, local, cross-platform)
- Vault structure: what a vault is, how to name/locate it
- Folder structure: `Intelligence/Conversations/`, `Intelligence/Notes/`, `Projects/`, `Inbox/`
- Core plugins: Daily Notes, Templates, Backlinks
- Creating your first template: conversation summary template
- Capstone: Working vault with correct folder structure and one template created

- [ ] **Step 1: Write `4.1-obsidian-setup--self-paced.md`**

Must include the exact folder structure to create (mirrors Keven's vault structure). Must include the conversation summary template with YAML frontmatter fields.

- [ ] **Step 2: Write `4.1-obsidian-setup--workshop.md`**

Must include a facilitator "vault walk" — everyone creates the folder structure live together. Must include a "what goes where" discussion: which folder does a meeting note go in? A code snippet? A research finding?

- [ ] **Step 3: Write `4.1-obsidian-setup--hybrid.md`**

Pre-session prep card: "Install Obsidian and create a vault before the session. Name it 'Second Brain'." Session milestones: (1) create folder structure, (2) enable Daily Notes plugin, (3) create first template. Reference card: the folder structure diagram + template YAML frontmatter fields.

- [ ] **Step 4: Write `4.1-obsidian-setup--video-outline.md`**

Must show: Scene 1 — downloading and installing Obsidian. Scene 2 — creating the vault and folder structure from scratch. Scene 3 — enabling plugins. Scene 4 — creating the conversation summary template. Exercise file: a starter template YAML file viewers can import.

- [ ] **Step 5: Validate all 4 files**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-4-obsidian-autoresearch/4.1-*
git commit -m "feat: add Module 4.1 Obsidian Setup (shared, all 4 formats)"
```

---

### Task 20: Module 4.2 — Claude + Obsidian

**Files:**
- Create: `shared/phase-4-obsidian-autoresearch/4.2-claude-and-obsidian--self-paced.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.2-claude-and-obsidian--workshop.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.2-claude-and-obsidian--hybrid.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.2-claude-and-obsidian--video-outline.md`

**Topic coverage required:**
- The CLAUDE.md global setting for auto-saving conversations to vault
- The conversation summary format (date, workspace, tags, summary, decisions, changes, follow-ups, insights)
- How to link vault notes back to Claude sessions
- Episodic memory: the `episodic-memory` skill and how it searches past conversations
- Building a personal knowledge base over time
- Capstone: 5 saved conversation summaries in vault with correct frontmatter

- [ ] **Step 1: Write `4.2-claude-and-obsidian--self-paced.md`**

Must include the exact CLAUDE.md snippet that enables auto-save. Must show an example filled-out conversation summary note.

- [ ] **Step 2: Write `4.2-claude-and-obsidian--workshop.md`**

Must include a live demo: facilitator opens Claude Code, completes a task, then saves the summary to the vault in real time. Learners replicate immediately after.

- [ ] **Step 3: Write `4.2-claude-and-obsidian--hybrid.md`**

Pre-session prep card: "Complete one Claude session before the meeting and take rough notes." Session milestones: (1) add auto-save snippet to CLAUDE.md, (2) save one conversation summary manually, (3) verify it appears in vault. Reference card: the CLAUDE.md auto-save snippet + conversation summary template fields.

- [ ] **Step 4: Write `4.2-claude-and-obsidian--video-outline.md`**

Must show: Scene 1 — adding the auto-save snippet to CLAUDE.md. Scene 2 — a Claude session ending and the summary being saved to the vault. Scene 3 — navigating the vault to find and link the saved note. Exercise file: the CLAUDE.md snippet as a copy-paste file.

- [ ] **Step 5: Validate all 4 files**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-4-obsidian-autoresearch/4.2-*
git commit -m "feat: add Module 4.2 Claude + Obsidian (shared, all 4 formats)"
```

---

### Task 21: Module 4.3 — Karpathy Autoresearch

**Files:**
- Create: `shared/phase-4-obsidian-autoresearch/4.3-karpathy-autoresearch--self-paced.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.3-karpathy-autoresearch--workshop.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.3-karpathy-autoresearch--hybrid.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.3-karpathy-autoresearch--video-outline.md`

**Topic coverage required:**
- The Karpathy autoresearch concept: autonomous goal-directed iteration
- The core loop: Modify → Verify → Keep/Discard → Repeat
- The `autoresearch` skill: commands, subcommands, interactive setup gate
- When to use autoresearch: brainstorming, debugging, improving outputs, research
- How to set a goal, scope, metric, and direction for an autoresearch run
- Capstone: Run autoresearch on a topic you want to improve at (real example)

- [ ] **Step 1: Write `4.3-karpathy-autoresearch--self-paced.md`**

Must include the loop diagram (Modify → Verify → Keep/Discard → Repeat) as ASCII art or table. Must include a full example autoresearch run from goal-setting to output with real prompts shown.

- [ ] **Step 2: Write `4.3-karpathy-autoresearch--workshop.md`**

Must include a live autoresearch run the group watches together, then a guided individual run where each learner picks their own goal. Facilitator circulates to help with goal/metric definition.

- [ ] **Step 3: Write `4.3-karpathy-autoresearch--hybrid.md`**

Pre-session prep card: "Pick one skill or topic you want to get better at — write it in one sentence." Session milestones: (1) define your goal + metric, (2) launch an autoresearch run, (3) review the output and decide keep/discard. Reference card: the Modify→Verify→Keep/Discard→Repeat loop diagram + autoresearch subcommand quick reference.

- [ ] **Step 4: Write `4.3-karpathy-autoresearch--video-outline.md`**

Must show: Scene 1 — the loop concept explained with the diagram. Scene 2 — interactive setup gate walkthrough (answering the 7 setup questions). Scene 3 — autoresearch running for 3 iterations, one keep and one discard shown. Exercise file: a goal/metric definition worksheet.

- [ ] **Step 5: Validate all 4 files**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-4-obsidian-autoresearch/4.3-*
git commit -m "feat: add Module 4.3 Karpathy Autoresearch (shared, all 4 formats)"
```

---

### Task 22: Module 4.4 — LLM.md for Skill Growth

**Files:**
- Create: `shared/phase-4-obsidian-autoresearch/4.4-llm-md-for-skill-growth--self-paced.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.4-llm-md-for-skill-growth--workshop.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.4-llm-md-for-skill-growth--hybrid.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.4-llm-md-for-skill-growth--video-outline.md`

**Topic coverage required:**
- What LLM.md is: a living document that improves Claude's outputs over time in a domain
- Difference from CLAUDE.md: CLAUDE.md = general preferences, LLM.md = domain expertise
- Structure of an LLM.md: domain context, your expertise level, constraints, preferred patterns, anti-patterns
- Connecting LLM.md to skills: referencing it in SKILL.md
- Iterating LLM.md: how to update it when Claude gives bad outputs
- Capstone: Write your first LLM.md for a domain you care about and run a skill that uses it

- [ ] **Step 1: Write `4.4-llm-md-for-skill-growth--self-paced.md`**

Must include LLM.md template with sections. Must include 2 real examples: a writer's LLM.md for email tone, a business person's for sales copy.

- [ ] **Step 2: Write `4.4-llm-md-for-skill-growth--workshop.md`**

Must include a "write your LLM.md" live exercise — 20 minutes, each learner writes their domain LLM.md, then pairs share and give feedback on whether the constraints are clear enough for Claude to follow.

- [ ] **Step 3: Write `4.4-llm-md-for-skill-growth--hybrid.md`**

Pre-session prep card: "Identify the one domain where Claude's outputs frustrate you most — bring 2 examples of bad outputs." Session milestones: (1) diagnose why the outputs were bad, (2) write an LLM.md section that prevents those mistakes, (3) test it with a real prompt. Reference card: LLM.md template + the SKILL.md reference pattern for importing it.

- [ ] **Step 4: Write `4.4-llm-md-for-skill-growth--video-outline.md`**

Must show: Scene 1 — a bad Claude output explained (why it happened). Scene 2 — writing an LLM.md section that addresses it. Scene 3 — running the same prompt with LLM.md active and comparing outputs. Exercise file: the LLM.md template as a starter file.

- [ ] **Step 5: Validate all 4 files**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-4-obsidian-autoresearch/4.4-*
git commit -m "feat: add Module 4.4 LLM.md for Skill Growth (shared, all 4 formats)"
```

---

### Task 23: Module 4.5 — The Compound Loop

**Files:**
- Create: `shared/phase-4-obsidian-autoresearch/4.5-the-compound-loop--self-paced.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.5-the-compound-loop--workshop.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.5-the-compound-loop--hybrid.md`
- Create: `shared/phase-4-obsidian-autoresearch/4.5-the-compound-loop--video-outline.md`

**Topic coverage required:**
- The full daily workflow: Claude Code → skills → autoresearch → Obsidian note saved
- How the system compounds: each session makes the next one better (CLAUDE.md, LLM.md, vault)
- The "flywheel" concept: Claude learns your preferences, you get faster, outputs improve
- Anti-patterns: what breaks the compound loop (not saving notes, not updating LLM.md)
- Maintenance: weekly vault review, CLAUDE.md updates, skill improvements
- Capstone: Run the full system for 3 days and show what it learned about you

- [ ] **Step 1: Write `4.5-the-compound-loop--self-paced.md`**

Must include a full-session walkthrough: real task → Claude Code → skill triggered → autoresearch loop → vault note saved. End-to-end, every step shown.

- [ ] **Step 2: Write `4.5-the-compound-loop--workshop.md`**

This IS the Phase 4 capstone session. Structure it as a live demo + learner replication.

- [ ] **Step 3: Write `4.5-the-compound-loop--hybrid.md`**

- [ ] **Step 4: Write `4.5-the-compound-loop--video-outline.md`**

Must be the "hero video" — the most polished, complete end-to-end demo in the curriculum.

- [ ] **Step 5: Validate all 4 files**

- [ ] **Step 6: Commit**

```bash
git add shared/phase-4-obsidian-autoresearch/4.5-*
git commit -m "feat: add Module 4.5 The Compound Loop (shared, all 4 formats)"
```

---

### Task 24: Phase 4 Graduation Checklist

**Files:**
- Create: `shared/phase-4-obsidian-autoresearch/phase-4-graduation.md`

- [ ] **Step 1: Write graduation checklist**

Must include:
- 12-item pass/fail checklist
- Capstone: "Run your second brain for 3 days and show what it learned" — with evaluation criteria
- "You've completed the full curriculum" celebration section
- "Where to go from here" — advanced skills, community resources, next steps

- [ ] **Step 2: Validate and commit**

```bash
git add shared/phase-4-obsidian-autoresearch/phase-4-graduation.md
git commit -m "feat: add Phase 4 graduation checklist (Second Brain) — curriculum complete"
```

---

## Final Verification

After all chunks are complete:

- [ ] **Run full file count check**

```bash
cd "/Users/kevenso/Keven's Folder/Claude Training"
find . -name "*.md" | grep -v ".git" | grep -v "docs/" | wc -l
```
Expected: 76 files (72 module files + 4 README/index files)

- [ ] **Verify all internal links resolve**

```bash
grep -r "\[.*\](.*\.md)" . --include="*.md" | grep -v ".git"
```
Manually check that every linked file path exists.

- [ ] **Final commit**

```bash
git add .
git commit -m "chore: final curriculum verification — 76 files complete"
```

---

## Build Order Summary

| Order | Chunk | Files | Dependency |
|---|---|---|---|
| 1 | Navigation & Index | 4 | None |
| 2 | Phase 1-A Non-Tech | 13 | Chunk 1 |
| 3 | Phase 1-B Light-Tech | 9 | Chunk 1 |
| 4 | Phase 2 Claude Code | 17 | Chunks 2 & 3 |
| 5 | Phase 3 Skills & Cowork | 17 | Chunk 4 |
| 6 | Phase 4 Second Brain | 21 | Chunk 5 |

Chunks 2 and 3 can be built in **parallel** (no dependency between them).
Chunks 4, 5, 6 must be sequential (each builds on the previous).

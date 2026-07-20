# Agentic AI Hands-On Session — 6-Hour Presentation Plan

**Date:** 2026-07-20 (Monday)
**Duration:** 6 hours
**Audience:** 3-5 automotive engineers
**Format:** Walkthrough + hackathon (hands-on agent building)
**GitHub Repos:**
- `rajeshkmuraleedharan/AutomotiveAgent-SYS3` (public) — Copilot/Claude Code agent for SYS.3 requirements
- `rajeshkmuraleedharan/AutomotiveAgent` (private) — Full automotive agent suite (reference architecture)

---

## Session Overview

| Block | Time | Duration | Type |
|-------|------|----------|------|
| 1 | 09:00–10:00 | 60 min | Theory: From Transformers to Agentic AI |
| 2 | 10:00–10:45 | 45 min | Model Orchestration & Agent Architecture |
| — | 10:45–11:00 | 15 min | Break |
| 3 | 11:00–12:00 | 60 min | Live Walkthrough: AutomotiveAgent-SYS3 Repo |
| 4 | 12:00–12:30 | 30 min | GitHub Copilot Agent Mode Deep Dive |
| — | 12:30–13:30 | 60 min | Lunch |
| 5 | 13:30–14:30 | 60 min | Guided Exercise: SYS.3 Requirements with Copilot |
| 6 | 14:30–15:30 | 60 min | Hackathon: Build Your Own Agent |
| 7 | 15:30–16:00 | 30 min | Demos, Retrospective, Q&A |

---

## Block 1 — From Transformers to Agentic AI (60 min)

### Evolution Timeline (slides)

```
2017: Transformers (Attention Is All You Need)
  ↓
2018-2020: BERT, GPT-2/3 — LLMs emerge
  ↓
2022: ChatGPT — conversational interface
  ↓
2023: RAG, function calling, tool use — LLMs call APIs
  ↓
2024: Agent frameworks (AutoGPT, LangGraph, CrewAI)
  ↓
2024-2025: Multi-agent orchestration (Claude Code, Copilot Agents, Cursor)
  ↓
2025-2026: Domain-specialized agents (AutomotiveAgent-SYS3, coding agents)
```

### Key Concepts to Explain

1. **Transformer → LLM → Agent — what changes at each step**
   - Transformer: architecture (attention mechanism)
   - LLM: trained model (next-token prediction)
   - Agent: LLM + tools + memory + loop (autonomous goal pursuit)

2. **What makes something "agentic"?**
   - **Autonomy**: acts without step-by-step human instruction
   - **Tool use**: calls external functions (search, code execution, file I/O)
   - **Memory**: persists context across interactions
   - **Planning**: breaks goals into sub-tasks
   - **Loop**: observes result → adapts → continues

3. **Agent vs Chatbot vs Copilot vs Workflow**
   - Chatbot: turn-based Q&A, no persistence
   - Copilot: LLM in editor, suggests code, context-aware
   - Workflow: fixed sequence of steps (no adaptation)
   - Agent: goal-directed, adapts based on results, uses tools autonomously

4. **Why agentic AI matters for automotive**
   - Requirements engineering = repetitive, pattern-driven, standard-heavy
   - ISO 26262, ASPICE, MISRA — all rule-based, perfect for LLM augmentation
   - Codebeamer/JIRA workflows = structured but tedious
   - Safety analysis = knowledge-intensive, cross-referencing standards

### Discussion Prompt
- "Where in your daily work do you spend time on pattern-matching against standards?"
- Map their answers to agent use cases

---

## Block 2 — Model Orchestration & Agent Architecture (45 min)

### The Core Question: Which Model for Which Task?

```
┌─────────────────────────────────────────────────────────┐
│                   Agent Architecture                      │
│                                                          │
│  ┌─────────┐    ┌──────────┐    ┌──────────────────┐     │
│  │  Router  │───▶│  Skill   │───▶│  Model Selection │     │
│  │ (intent) │    │  Match   │    │  (cost/quality)  │     │
│  └─────────┘    └──────────┘    └────────┬─────────┘     │
│                                          │               │
│                    ┌─────────────────────┼───────────┐   │
│                    ▼                     ▼           ▼   │
│              ┌──────────┐         ┌──────────┐ ┌──────┐  │
│              │ Fast/cheap│         │ Capable  │ │Vision│  │
│              │ (routing, │         │ (drafting│ │(docs,│  │
│              │  parsing) │         │ review)  │ │PDFs) │  │
│              └──────────┘         └──────────┘ └──────┘  │
└─────────────────────────────────────────────────────────┘
```

### Model Selection Heuristic (from AutomotiveAgent-SYS3)

| Task | Model Profile | Why |
|------|--------------|-----|
| Intent routing | Small/fast (Haiku-class) | Simple classification |
| Requirements drafting | Mid-tier (Sonnet/GPT-4o) | Domain knowledge + structured output |
| Architecture design | High-reasoning (Opus/o1) | Complex synthesis |
| Safety analysis | High-reasoning + verification pass | Can't afford hallucination |
| Review/validation | Different model than drafter | Avoid self-confirmation bias |
| Code generation | Code-specialized | Syntax accuracy |
| Document parsing | Vision-capable | Read diagrams/PDFs |

### Multi-Agent Patterns

**Pattern 1: Maker/Checker (used in AutomotiveAgent-SYS3)**
```
@sys3-requirements-engineer (drafts) → @requirements-reviewer (reviews)
```
- Different agents, different prompts, same or different model
- Catches hallucinations, schema violations, missing safety mechanisms

**Pattern 2: Pipeline (SYS.2 → SYS.3 → ARC)**
```
@sys3-requirements-engineer → @system-architect → @safety-analyst
```
- Each agent has specialized knowledge + rules
- Handoff = structured output (YAML blocks, ARC elements)

**Pattern 3: Router (OpenClaw /automotive dispatcher)**
```
User query → Router agent → picks from 17 automotive skills → executes
```
- Single entry point, many specialists behind it

### Key Architecture Decisions to Explain

1. **Why separate agents per role?** — Context window limits; each agent loads only relevant rules/knowledge
2. **Why YAML output blocks?** — Machine-readable, diffable, importable to Codebeamer
3. **Why offline tool integration?** — Corporate networks, no API access, security constraints
4. **Why project memory?** — Agent improves over sessions, accumulates learnings/ADRs
5. **Why rules/ separate from skills/?** — Rules are constraints (must follow), skills are capabilities (can use)

### Slides Needed
- Model orchestration diagram (mermaid)
- Maker/checker flow (mermaid sequence)
- Pipeline pattern (mermaid)
- Model selection matrix (table)

---

## Block 3 — Live Walkthrough: AutomotiveAgent-SYS3 Repo (60 min)

### Folder Structure Walkthrough

```
AutomotiveAgent-SYS3/
│
├── .github/                    ← GitHub Copilot configuration
│   ├── agents/                 ← 4 Copilot custom agents (YAML+frontmatter)
│   │   ├── sys3-requirements-engineer.md
│   │   ├── system-architect.md
│   │   ├── requirements-reviewer.md
│   │   └── safety-analyst.md
│   ├── instructions/           ← Auto-loaded domain context (12 files)
│   │   ├── sys3-requirements-schema.instructions.md  ← THE locked schema
│   │   ├── codebeamer-format.instructions.md
│   │   ├── iso26262-safety.instructions.md
│   │   └── ... (gPTP, HTP, TSC, architecture, etc.)
│   ├── prompts/                ← 15 slash commands (.prompt.md)
│   └── copilot-instructions.md ← Top-level Copilot config
│
├── AGENTS.md                   ← Claude Code auto-loaded context
├── CLAUDE.md                   ← Claude Code daily-use guide
│
├── skills/                     ← Skill definitions (what each agent CAN do)
│   ├── sys3-authoring/SKILL.md
│   ├── arch-design/SKILL.md
│   ├── concept-development/SKILL.md
│   ├── safety via codebeamer/SKILL.md
│   ├── sa8620p-platform/SKILL.md
│   ├── project-memory/SKILL.md
│   └── tool-exports/SKILL.md
│
├── rules/                      ← Rules (what agents MUST follow)
│   ├── requirements-rules.md
│   ├── architecture-rules.md
│   ├── safety-rules.md
│   ├── aspice-rules.md
│   ├── codebeamer-rules.md
│   ├── concept-rules.md
│   ├── import-rules.md
│   └── wiki-rules.md
│
├── knowledge-base/              ← Domain knowledge (reference)
│   ├── standards/              ← ASPICE SYS.2/SYS.3, ISO 26262
│   ├── features/               ← gPTP, HTP, TSC deep dives + req banks
│   ├── architecture/            ← Platform decomposition, ara::com, allocation
│   └── tools/                  ← Codebeamer, JIRA, Confluence reference
│
├── project-context/            ← Project memory (accumulates over time)
│   ├── conventions.md
│   ├── LEARNINGS.md             ← Append-only log of corrections/decisions
│   └── decisions/               ← Architecture Decision Records (ADRs)
│
├── imports/                     ← Offline tool exchange
│   ├── inbox/                   ← Drop raw exports here
│   ├── normalized/              ← Agent-readable format (YAML/MD)
│   ├── samples/                 ← Example exports for testing
│   └── archive/
│
├── scripts/                    ← Python automation
│   ├── validate-requirements.py
│   ├── validate-architecture.py
│   ├── generate-req-id.py
│   ├── cb-formatter.py
│   └── importers/               ← Codebeamer/JIRA/Confluence parsers
│
├── commands/                    ← Shell automation (CLI entry points)
│   ├── sys3/                    ← validate-schema.sh, generate-req-id.sh, cb-export.sh
│   ├── arch/                    ← validate-arch.sh
│   ├── import/                  ← normalize-exports.sh
│   ├── review/                  ← aspice-check.sh
│   └── wiki/                    ← lint-wiki.sh
│
├── wiki/                        ← Compiled subsystem state (LLM Wiki pattern)
│   ├── index.md
│   ├── log.md
│   └── topics/                  ← gPTP, HTP, TSC current-state pages
│
├── raw/                         ← Public web sources (articles, papers)
└── docs/                        ← Writing guide, workflow, import guide
```

### Walkthrough Script (for presenter)

**Step 1: The Entry Point (5 min)**
- Open `README.md` — show the platform table, agent table, prompt table
- Explain: "This README is the contract — what agents exist, what they do, how to trigger them"

**Step 2: Agent Definitions (10 min)**
- Open `.github/agents/sys3-requirements-engineer.md`
- Walk through the YAML frontmatter: `name`, `description`, `model`, `tools`
- Show the prompt body: Role → Scope → Behavior → Output Template → Context Files
- Key point: "The agent definition IS the system prompt — everything the LLM needs to act as this expert"
- Contrast with `.github/agents/requirements-reviewer.md` — same structure, different role

**Step 3: Instructions / Auto-Loaded Context (10 min)**
- Open `.github/instructions/sys3-requirements-schema.instructions.md`
- This is the LOCKED schema — the YAML attribute block format
- Show the Required Fields by ASIL table
- Show the Anti-Patterns section
- Key point: "Instructions are auto-loaded into Copilot context — they're not prompts, they're persistent rules"

**Step 4: Skills vs Rules vs Knowledge-Base (10 min)**
- Open `skills/sys3-authoring/SKILL.md` — what the agent CAN do (capability)
- Open `rules/requirements-rules.md` — what the agent MUST do (constraints)
- Open `knowledge-base/features/gptp-timesync/1-overview.md` — domain knowledge (reference)
- Key distinction: Skills = how, Rules = must, KB = what we know

**Step 5: Project Memory (5 min)**
- Open `project-context/LEARNINGS.md` — append-only log
- Open `project-context/decisions/ADR-001-llm-wiki-pattern.md`
- Key point: "The agent gets BETTER over time — it remembers corrections, records decisions"

**Step 6: Offline Tool Integration (10 min)**
- Show `imports/inbox/` → `imports/normalized/` flow
- Open `imports/normalized/codebeamer/2026-07-04-codebeamer-codebeamer-requirements.md`
- Open `scripts/importers/codebeamer.py` — show how raw CSV becomes YAML
- Key point: "No API access needed — just drop exports, the agent parses them"

**Step 7: Validation Loop (10 min)**
- Run `python3 scripts/validate-requirements.py` on a sample file
- Show the schema validator catching a missing `safety_mechanism` on an ASIL-B req
- Run `commands/arch/validate-arch.sh` on a sample ARC block
- Key point: "The agent doesn't just generate — it self-validates before presenting"

---

## Block 4 — GitHub Copilot Agent Mode Deep Dive (30 min)

### How Copilot Agents Work

1. **Agent definition file** (`.github/agents/*.md`)
   - YAML frontmatter: `name`, `description`, `model`, `tools`
   - Markdown body: system prompt (role, scope, behavior, output format)
   
2. **Instructions** (`.github/instructions/*.instructions.md`)
   - Auto-loaded into Copilot's context for relevant file patterns
   - `applyTo` field controls when they activate
   - This is how domain knowledge enters the LLM context

3. **Prompts / Slash commands** (`.github/prompts/*.prompt.md`)
   - User-triggered workflows (`/sys3-gptp`, `/arch-view`, etc.)
   - Pre-defined task templates that invoke specific agents

4. **Model selection in agent frontmatter**
   - `model: gpt-4o` for complex reasoning tasks
   - Can override per-task in the prompt file

### Demo: Triggering an Agent in VS Code

1. Open the repo in VS Code with Copilot
2. Type `@sys3-requirements-engineer Draft 3 SYS.3 requirements for gPTP grandmaster selection`
3. Show how Copilot:
   - Loads the agent definition
   - Auto-loads relevant instructions (schema, codebeamer format, gPTP knowledge)
   - Produces YAML attribute blocks + SHALL statements
   - Includes verification_criteria, safety_mechanism, references

### Demo: Slash Command

1. Type `/sys3-gptp` in Copilot chat
2. Shows the pre-defined prompt template executing
3. Output: 6-12 SYS.3 requirements with full attribute blocks

### Key Teaching Points
- The agent doesn't "know" automotive — the files GIVE it the knowledge
- The schema is enforced by the instructions + validation scripts
- The output is structured (YAML), not free-form text
- The maker/checker pattern means a different agent reviews

---

## Block 5 — Guided Exercise: SYS.3 Requirements with Copilot (60 min)

### Setup (10 min)
- Engineers clone `AutomotiveAgent-SYS3` repo
- Open in VS Code with GitHub Copilot
- Verify Copilot recognizes the agents (type `@` in chat, see agent list)

### Exercise 1: Draft Requirements (20 min)

**Task:** Use `@sys3-requirements-engineer` to draft 3 SYS.3 requirements for **HTP Orchestration** — specifically for HTP DLC (Dynamic Loadable Component) lifecycle management.

**Steps for participants:**
1. Type: `@sys3-requirements-engineer Draft 3 SYS.3 requirements for HTP DLC lifecycle: load, activate, deactivate, unload`
2. Observe the output — YAML blocks with IDs `SYS-HTP-001` through `SYS-HTP-003`
3. Check: Does each have `verification_criteria` with units? `safety_mechanism`? `allocates_to`?

### Exercise 2: Review Requirements (15 min)

**Task:** Use `@requirements-reviewer` to review the requirements you just drafted.

**Steps:**
1. Copy the 3 YAML blocks from Exercise 1
2. Type: `@requirements-reviewer Review these SYS.3 requirements for ASPICE compliance:` + paste
3. Observe the scorecard — which pass, which fail?
4. Fix failing items based on reviewer feedback

### Exercise 3: Architecture Allocation (15 min)

**Task:** Use `@system-architect` to decompose the HTP subsystem and allocate the requirements.

**Steps:**
1. Type: `@system-architect Decompose the HTP Orchestration subsystem and allocate SYS-HTP-001 through SYS-HTP-003 to SA8620P targets`
2. Observe ARC element blocks with `realizes:` references to SYS-HTP IDs
3. Check: ASIL ceiling compliance (HTP = QM, supervisor = ASIL-B)

---

## Block 6 — Hackathon: Build Your Own Agent (60 min)

### Challenge

Each engineer (or pair) builds a simple agent for a day-to-day automotive work task.

### Agent Template (provide to participants)

```markdown
---
name: <agent-name>
description: <one-line description>
model: gpt-4o
tools:
  - code
  - githubRepo
---

# Role

You are a <role description>. Your output is always <format>.

## Scope

- <what the agent handles>
- <what the agent does NOT handle>

## Behavior

1. <step 1 — what to do first>
2. <step 2 — what to do next>
3. <step 3 — output format>

## Output Template

<show the exact output format the agent must produce>

## Context Files

- <list of instruction/knowledge files the agent should reference>
```

### Suggested Agent Ideas (pick from these or invent)

1. **MISRA Violation Explainer** — Paste MISRA rule violation → get explanation + fix suggestion
2. **Code Review Assistant** — Paste C++ code → get automotive-specific review (safety, MISRA, AUTOSAR)
3. **Test Case Generator** — Given a requirement ID → generate unit test cases
4. **Safety Goal Checker** — Given a safety goal → check ASIL assignment, decomposition validity
5. **Meeting Notes to Actions** — Paste meeting notes → extract decisions, action items, ADR candidates
6. **FMEA Starter** — Given a function name → produce initial FMEA table with failure modes
7. **Glossary Keeper** — Given a document → extract all acronyms/terms → produce glossary table

### Hackathon Steps

1. **Define the agent** (15 min) — Write the `.github/agents/<name>.md` file
2. **Write 1-2 instructions** (15 min) — Domain context files in `.github/instructions/`
3. **Test it** (20 min) — Open Copilot, invoke the agent, check the output
4. **Iterate** (10 min) — Fix prompt issues, improve output format

### Judging Criteria (for fun)
- ✅ Does it produce structured output (not free-form text)?
- ✅ Does it follow the rules/constraints in the instructions?
- ✅ Is the output immediately usable in day-to-day work?
- ✅ Does it have a maker/checker pattern (or could one be added)?

---

## Block 7 — Demos, Retrospective, Q&A (30 min)

### Demos (20 min)
- Each team/pair shows their agent (2-3 min each)
- What worked, what didn't, what they'd improve

### Retrospective (5 min)
- What surprised you about agentic AI?
- Where in your daily work could you deploy an agent next week?
- What's the biggest barrier to adoption?

### Q&A (5 min)

---

## Slide Preparation Checklist

### Slides to Create
- [ ] Evolution timeline (Block 1)
- [ ] Agent vs Chatbot vs Copilot vs Workflow comparison (Block 1)
- [ ] Model orchestration architecture diagram (Block 2)
- [ ] Model selection matrix (Block 2)
- [ ] Maker/Checker sequence diagram (Block 2)
- [ ] Pipeline pattern diagram (Block 2)
- [ ] AutomotiveAgent-SYS3 folder structure (Block 3)
- [ ] Agent definition anatomy (Block 3)
- [ ] Skills vs Rules vs KB diagram (Block 3)
- [ ] Offline tool integration flow (Block 3)
- [ ] Validation loop diagram (Block 3)
- [ ] Copilot agent mode architecture (Block 4)
- [ ] Exercise instructions (Blocks 5-6)
- [ ] Agent template (Block 6)

### Demo Prep
- [ ] AutomotiveAgent-SYS3 cloned and working in VS Code with Copilot
- [ ] Sample requirements pre-loaded for demo
- [ ] Validation scripts tested and working
- [ ] Backup screenshots in case live demo fails
- [ ] Agent template file ready to distribute

### Materials to Prepare
- [ ] Participant handout: agent template + instructions structure
- [ ] Cheat sheet: slash commands + agent list
- [ ] GitHub repo access confirmed for all participants

---

## Key Messages to Reinforce Throughout

1. **The agent IS the prompt** — the system prompt defines everything: role, scope, rules, output format
2. **Knowledge is in the files, not the model** — the LLM is generic; the files make it an expert
3. **Structure > prose** — YAML blocks, ARC elements, mermaid diagrams — machine-readable outputs
4. **Maker/Checker** — never let the same agent both draft and review
5. **Project memory compounds** — LEARNINGS.md, ADRs, wiki topics make the agent better over time
6. **Offline-first** — no API access needed, works in corporate networks
7. **Start small** — one agent, one task, one output format. Iterate.
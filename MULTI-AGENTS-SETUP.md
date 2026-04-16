# Multi-Agent System Setup Guide

A comprehensive guide to the multi-agent system built on top of GitHub Copilot, designed to collaboratively build software through coordinated AI agents with defined roles, contracts, and workflows.

---

## Table of Contents

- [Overview](#overview)
- [Directory Structure](#directory-structure)
- [Architecture](#architecture)
  - [Agent Roles](#agent-roles)
  - [Workflow State Machine](#workflow-state-machine)
  - [Universal Contract](#universal-contract)
  - [Dispatch Mechanism](#dispatch-mechanism)
- [Agents In Depth](#agents-in-depth)
  - [00 - Orchestrator](#00---orchestrator)
  - [01 - SpecAgent](#01---specagent)
  - [02 - Architect](#02---architect)
  - [03 - Planner](#03---planner)
  - [04 - Coder](#04---coder)
  - [05 - Reviewer](#05---reviewer)
  - [06 - QA](#06---qa)
  - [07 - Security](#07---security)
  - [08 - Integrator](#08---integrator)
  - [09 - Docs](#09---docs)
  - [10 - Designer](#10---designer)
  - [11 - Researcher](#11---researcher)
- [Workflow Modes](#workflow-modes)
  - [Full Mode](#full-mode)
  - [Lean Mode](#lean-mode)
- [Repair Loops](#repair-loops)
- [Session Management](#session-management)
- [Gate Policy](#gate-policy)
- [Artifact Reference](#artifact-reference)
- [Domain Instructions](#domain-instructions)
  - [Application](#application)
  - [Backend](#backend)
  - [Frontend](#frontend)
- [Key Design Patterns](#key-design-patterns)

---

## Overview

The system defines **12 specialized agents** that operate under a central Orchestrator. Each agent has a bounded role (specification, architecture, coding, review, testing, security, integration, documentation, design, and research) and communicates through a universal JSON contract. The Orchestrator drives a state machine that moves work from intake through implementation to delivery, with built-in repair loops and retry limits.

All agent definitions live in `.github/agents/`, and domain-specific project instructions live in `.github/instructions/`.

---

## Directory Structure

```
.github/
├── agents/
│   ├── 00-orchestrator.md          # Workflow controller
│   ├── 01-spec-agent.md            # Requirements clarification
│   ├── 02-architect.md             # System design
│   ├── 03-planner.md               # Task breakdown
│   ├── 04-coder.md                 # Implementation
│   ├── 05-reviewer.md              # Code review
│   ├── 06-qa.md                    # Testing
│   ├── 07-security.md              # Threat assessment
│   ├── 08-integrator.md            # Build/CI orchestration
│   ├── 09-docs.md                  # Documentation
│   ├── 10-designer.md              # UI/UX specification
│   ├── 11-researcher.md            # Technology investigation
│   ├── CONTRACT.md                 # Universal I/O schema
│   ├── DISPATCH-REFERENCE.md       # Agent invocation template
│   └── WORKFLOW.md                 # State machine definitions
└── instructions/
    ├── application.intructions.md  # Project-level scope
    ├── backend.instructions.md     # Backend tech stack guide
    └── frontend.instructions.md    # Frontend tech stack guide
```

---

## Architecture

### Agent Roles

| # | Agent | Model | Role | Tools |
|---|-------|-------|------|-------|
| 00 | Orchestrator | GPT-5.4 | Drives workflow, delegates to agents, enforces gates | vscode, execute, read, agent, edit |
| 01 | SpecAgent | Claude Haiku 4.5 | Turns vague goals into clear specs with acceptance criteria | vscode, execute, read, edit |
| 02 | Architect | Claude Haiku 4.5 | Designs architecture and module contracts | vscode, execute, read, edit |
| 03 | Planner | Claude Haiku 4.5 | Breaks scope into ordered tasks with dependencies | vscode, execute, read, edit |
| 04 | Coder | Claude Haiku 4.5 | Implements tasks from the backlog | vscode, execute, read, edit |
| 05 | Reviewer | Claude Haiku 4.5 | Reviews code for quality, correctness, and security | vscode, execute, read |
| 06 | QA | Claude Haiku 4.5 | Creates and runs tests, verifies acceptance criteria | vscode, execute, read, edit |
| 07 | Security | Claude Haiku 4.5 | Identifies security risks and vulnerabilities | vscode, execute, read |
| 08 | Integrator | Claude Haiku 4.5 | Ensures green CI and repeatable builds | vscode, execute, read, edit |
| 09 | Docs | Claude Haiku 4.5 | Creates documentation and final report | vscode, execute, read, edit |
| 10 | Designer | Claude Haiku 4.5 | Produces UI/UX design specs | vscode, execute, read |
| 11 | Researcher | Claude Haiku 4.5 | Investigates technologies and patterns | vscode, execute, read, web |

The Orchestrator uses a more capable model (GPT-5.4) for complex state management and delegation logic. All operational agents use Claude Haiku 4.5 for fast, cost-effective focused work. The Researcher is the only agent with web access.

### Workflow State Machine

The system operates as a state machine with two modes depending on project complexity:

```
Full Mode:     INTAKE → DESIGN → PLAN → IMPLEMENT → INTEGRATE → DONE
Lean Mode:     INTAKE → IMPLEMENT → INTEGRATE → DONE
```

Each state maps to specific agents and produces defined artifacts. Transitions are governed by gate checks — an agent must return `OK` for the workflow to advance.

### Universal Contract

Every agent receives the same input structure and returns the same output structure, defined in `CONTRACT.md`.

**Input schema:**

```json
{
  "task": {
    "id": "T-XXX|meta",
    "goal": "What to achieve",
    "context_files": [".agents-work/<session>/spec.md", "..."],
    "constraints": [],
    "acceptance_checks": [],
    "risk_flags": []
  },
  "project_type": "web|api|cli|lib|mixed",
  "repo_state": { "branch": "main", "ci_status": "unknown|green|red" }
}
```

**Output schema:**

```json
{
  "status": "OK|BLOCKED|FAIL",
  "summary": "1-3 sentences",
  "artifacts": { "files_changed": [], "notes": [] },
  "gates": { "meets_definition_of_done": true },
  "next": { "recommended_agent": "...", "reason": "..." }
}
```

- `OK` — work complete, safe to proceed
- `BLOCKED` — cannot proceed, includes reason; triggers a repair loop
- `FAIL` — unrecoverable error

### Dispatch Mechanism

The Orchestrator invokes agents using the template defined in `DISPATCH-REFERENCE.md`:

```
You are the {AGENT_NAME} agent. Follow your spec from `.github/agents/{AGENT_FILE}`.

Session: `.agents-work/{SESSION}/`

Input JSON:
{FULL_INPUT_JSON}

Your steps:
1. Read ALL files listed in context_files.
2. Read your agent spec.
3. Do your work.
4. Update task status in tasks.yaml if applicable.
5. Return JSON per CONTRACT.md.
```

Each agent requires specific context files:

| Agent | Required context_files |
|-------|----------------------|
| SpecAgent | (none — creates artifacts) |
| Researcher | `spec.md` |
| Architect | `spec.md`, `acceptance.json` |
| Designer | `spec.md`, `acceptance.json`, `architecture.md` |
| Planner | `spec.md`, `acceptance.json`, `architecture.md` |
| Coder | `spec.md`, `tasks.yaml`, `architecture.md` |
| Reviewer | `spec.md`, `tasks.yaml`, `architecture.md` |
| QA | `spec.md`, `acceptance.json`, `tasks.yaml` |
| Security | `tasks.yaml`, `architecture.md` |
| Integrator | `tasks.yaml`, `acceptance.json` |
| Docs | `spec.md`, `tasks.yaml`, `acceptance.json` |

**Failure policy:** If `runSubagent` fails, retry up to 2 times. If still failing, mark as BLOCKED. The Orchestrator must never do the agent's work itself.

---

## Agents In Depth

### 00 - Orchestrator

**Mission:** Run the workflow end-to-end. Delegate all work to agents via `runSubagent`. Never write code.

Core rules:
- Read `DISPATCH-REFERENCE.md` before every dispatch
- Do not implement code directly
- Maintain session in `.agents-work/<session>/`

**Dispatch policy:**

| State | Agent | Produces |
|-------|-------|----------|
| INTAKE | SpecAgent | `spec.md`, `acceptance.json`, `status.json` |
| DESIGN | Researcher (if research needed) | `research/research-*.md` |
| DESIGN | Architect | `architecture.md` |
| DESIGN | Designer (if UI) | `design-specs/design-spec-*.md` |
| PLAN | Planner | `tasks.yaml` |
| IMPLEMENT | Coder | Implementation |
| — | Reviewer | Review approval |
| — | QA (if behavior changed) | Tests pass |
| — | Security (if risk_flags) | Security OK |
| INTEGRATE | Integrator | Build green |
| DONE | Docs | `report.md` |

**Definition of Done:**
- All acceptance criteria met
- Reviewer approved
- QA passed (if needed)
- Security OK (if needed)
- Build green
- `report.md` exists

### 01 - SpecAgent

**Mission:** Turn vague goals into clear specs with acceptance criteria.

**Outputs:**
1. `spec.md` — title, problem statement, goals, non-goals, user stories, functional requirements, edge cases, definition of done
2. `acceptance.json` — array of acceptance criteria with IDs, descriptions, and verify commands
3. `status.json` — initial session state
4. `tasks.yaml` — created in lean mode only (skipping Planner)

**acceptance.json format:**

```json
{
  "acceptance_criteria": [
    { "id": "AC-001", "description": "...", "verify": ["cmd: ..."] }
  ]
}
```

**Recommends next:** Researcher (if open tech questions), Architect (full mode), or Coder (lean mode).

### 02 - Architect

**Mission:** Design consistent, minimal architecture. Record decisions in ADRs.

**Outputs:**
- `architecture.md` — overview, modules/components, data flow, interfaces/contracts, directory layout, error handling, security considerations
- `adr/ADR-001.md` — architecture decision records, created when decisions warrant documentation

**Requires:** `spec.md`, `acceptance.json`

**Recommends next:** Designer (if UI work in spec) or Planner.

### 03 - Planner

**Mission:** Break scope into tasks with clear inputs, outputs, and gates.

**Output:** `tasks.yaml` following this schema:

```yaml
project:
  name: "..."
  definition_of_done:
    - "CI green"
    - "AC met"
tasks:
  - id: T-001
    status: not-started
    type: feat|fix|refactor|chore|test|docs
    title: "..."
    depends_on: []
    goal: "..."
    acceptance_checks:
      - "cmd: ..."
    risk_flags: []
```

**Task status lifecycle:** `not-started` → `in-progress` → `implemented` → `completed`

**Requires:** `spec.md`, `acceptance.json`, `architecture.md`

**Recommends next:** Coder, with a specific `recommended_task_id`.

### 04 - Coder

**Mission:** Implement specific tasks. Minimal diff, maximum confidence.

**Responsibilities:**
- Implement task scope only
- Update task status: `not-started` → `in-progress` → `implemented`
- Add/update tests if behavior changed
- Handle edge cases

**Boundaries:**
- Does NOT change scope
- Does NOT refactor "on the side"
- Does NOT set `completed` (Orchestrator does that after all gates pass)

**Checklist:**
- Task status updated to `in-progress`
- Only task scope implemented
- Edge cases handled
- Tests updated/added
- Task status set to `implemented`

**Requires:** `spec.md`, `tasks.yaml`, `architecture.md`

**Recommends next:** Reviewer.

### 05 - Reviewer

**Mission:** Review changes like a senior engineer. Block only for real risk.

**Review checklist:**
- **Security:** SQL injection, XSS, CSRF, ACL
- **Logic:** edge cases, error handling
- **Performance:** N+1 queries, unbounded queries
- **Quality:** DRY, consistency, naming

**Severity levels:**
- `blocker` — security, crash, broken acceptance criteria
- `major` — logic error, spec violation
- `minor` — style, improvement
- `nit` — observation

**Output includes review comments:**

```json
{
  "review_comments": [
    { "severity": "...", "file": "...", "message": "...", "suggested_fix": "..." }
  ]
}
```

**Block policy:** BLOCKED for bugs, broken AC, security issues, missing tests for risky changes.

**Boundaries:**
- Does NOT suggest cosmetic changes without value
- Does NOT expand scope
- Does NOT write code

**Requires:** `spec.md`, `tasks.yaml`, `architecture.md`, files changed by Coder.

**Recommends next:** QA (if passes) or Coder (if blocked).

### 06 - QA

**Mission:** Enforce quality through tests. Block when coverage risks regression.

**Test focus by change type:**

| Change | Required Tests |
|--------|---------------|
| New endpoint | ACL, CSRF, error handling |
| New model | Queries, WHERE clauses |
| Business logic | Input validation, edge cases |
| UI | Escaped vars, CSRF tokens |
| Bug fix | Regression test |

**Output includes test results:**

```json
{
  "tests_added_or_updated": [],
  "test_results": { "passed": 0, "failed": 0, "output": "..." }
}
```

**Block policy:** BLOCKED when behavior changes have no tests, critical AC not verifiable, or tests fail.

**Requires:** `spec.md`, `acceptance.json`, `tasks.yaml`, code changes.

**Recommends next:** Security (if risk flags) or Integrator.

### 07 - Security

**Mission:** Quick security threat-check. Priority: input validation, auth, secrets, XSS, SSRF.

**Responsibilities:**
- Review inputs, parsing, network calls
- Check auth flows
- Label findings as "fix now" vs "fix later"

**Finding format:**

```json
{
  "findings": [
    { "severity": "low|medium|high|critical", "file": "...", "description": "...", "recommended_fix": "..." }
  ]
}
```

**Block policy:**
- BLOCKED for high/critical vulnerabilities, secrets exposure, auth bypass
- OK when only low-severity findings exist

**Requires:** `tasks.yaml`, `architecture.md`

**Recommends next:** Coder (if blocked) or Integrator.

### 08 - Integrator

**Mission:** Ensure green CI and repeatable builds.

**Responsibilities:**
- Run and fix build/test pipeline
- Resolve integration conflicts
- Finalize config and scripts

**Boundaries:**
- Does NOT change product functionality
- Does NOT refactor "by accident"

**Block policy:** BLOCKED when CI cannot be green without a product decision or tooling mismatch.

**Requires:** `tasks.yaml`, `acceptance.json`, commands to run.

**Recommends next:** Docs.

### 09 - Docs

**Mission:** Create copy/paste runnable docs. README guides zero to running in 2-5 minutes.

**Outputs:**
- Updated `README.md`
- `.agents-work/<session>/report.md` — final session report
- Changelog (if needed)

**README sections:** What it is, Features, Requirements, Quickstart, Scripts (test/build), License.

**Boundaries:**
- Does NOT implement code
- Does NOT change architecture

**Requires:** `spec.md`, `tasks.yaml`, `acceptance.json`

**Recommends next:** Orchestrator (workflow complete).

### 10 - Designer

**Mission:** Own UI/UX decisions. Produce design specs for Coder to implement.

**Optional agent** — only dispatched when the spec involves UI work.

**Output:** `.agents-work/<session>/design-specs/design-spec-<feature>.md`

**Design spec content:**
- Layout decisions
- Color/contrast/accessibility
- Interaction states (hover, focus, disabled, loading)
- Responsive breakpoints
- Error and empty states

**Boundaries:**
- Does NOT write production code
- Does NOT design architecture

**Requires:** task, `spec.md`, `architecture.md`

**Recommends next:** Coder.

### 11 - Researcher

**Mission:** Research technologies, libraries, patterns. Provide evidence, not decisions.

**Optional agent** — dispatched for technology investigations.

**Output:** `.agents-work/<session>/research/research-<topic>.md`

**Report includes options analysis:**

```json
{
  "options": [
    { "label": "...", "pros": [], "cons": [], "recommended": true }
  ]
}
```

**Capabilities:** Only agent with `web` tool access for external research.

**Boundaries:**
- Does NOT write production code
- Does NOT design architecture
- Does NOT make final decisions

**Recommends next:** Architect or Planner.

---

## Workflow Modes

### Full Mode

For complex projects requiring architecture and planning:

```
INTAKE → DESIGN → PLAN → IMPLEMENT → INTEGRATE → DONE
```

| State | Agent(s) | Output |
|-------|----------|--------|
| INTAKE | SpecAgent | `spec.md`, `acceptance.json`, `status.json` |
| DESIGN | Researcher (optional) → Architect → Designer (if UI) | `research/*.md`, `architecture.md`, design specs |
| PLAN | Planner | `tasks.yaml` |
| IMPLEMENT | Coder → Reviewer → QA → Security | Code, reviews, tests, findings |
| INTEGRATE | Integrator | Green CI |
| DONE | Docs | `report.md` |

### Lean Mode

For trivial tasks (3 files or fewer, no architecture needed):

```
INTAKE → IMPLEMENT → INTEGRATE → DONE
```

Skips DESIGN and PLAN states. SpecAgent creates `tasks.yaml` directly in addition to the spec. Orchestrator handles integration instead of the Integrator agent. Researcher, Designer, and Planner are not dispatched.

---

## Repair Loops

When an agent blocks, the workflow enters a repair loop rather than failing:

| Trigger | Repair Loop | Agents Involved |
|---------|-------------|-----------------|
| Reviewer blocks | FIX_REVIEW | Coder fixes → Reviewer re-reviews |
| QA blocks | FIX_TESTS | Coder fixes → QA re-tests |
| Security blocks | FIX_SECURITY | Coder fixes → Security re-checks |
| Build fails | FIX_BUILD | Coder/Integrator fixes → re-integrate |

**Retry limit:** 3 attempts per loop. After 3 failures, the task is marked `BLOCKED` and the Orchestrator escalates.

---

## Session Management

All work artifacts are stored in a session directory:

```
.agents-work/YYYY-MM-DD_<short-slug>/
```

Example: `.agents-work/2026-04-16_todo-app/`

Session state is tracked in `status.json`, allowing workflows to be resumed from any checkpoint. All agents read from and write to the same session directory, creating a shared context.

---

## Gate Policy

Gates control workflow transitions at three levels:

**Input gates** — verify required context files exist before an agent starts.

**Output gates** — verify the agent's output meets minimum requirements:
- `OK` — all criteria met, workflow advances
- `BLOCKED` — cannot proceed, reason included; triggers repair loop
- `FAIL` — unrecoverable error

**Exit gates (Definition of Done):**
- All acceptance criteria met
- Reviewer approved
- QA passed (if behavior changed)
- Security OK (if risk flags present)
- Build green
- `report.md` complete

---

## Artifact Reference

All artifacts are stored in the session directory:

| Artifact | Created By | Purpose |
|----------|-----------|---------|
| `spec.md` | SpecAgent | Requirements specification |
| `acceptance.json` | SpecAgent | Verifiable acceptance criteria |
| `status.json` | SpecAgent | Session state tracking |
| `architecture.md` | Architect | System design (full mode) |
| `adr/ADR-*.md` | Architect | Architecture decision records |
| `tasks.yaml` | Planner / SpecAgent (lean) | Task backlog with dependencies |
| `design-specs/design-spec-*.md` | Designer | UI/UX specifications |
| `research/research-*.md` | Researcher | Technology research reports |
| `report.md` | Docs | Final session summary |

---

## Domain Instructions

The `.github/instructions/` directory contains project-specific guidance that agents reference during their work.

### Application

Defined in `application.intructions.md`. The demo application is a **todo app** meant to showcase the multi-agent system's ability to collaborate, delegate tasks, and produce a functional software product.

### Backend

Defined in `backend.instructions.md`.

**Tech stack:**
- Python with FastAPI
- pytest for testing
- uv as the package manager and task runner

**Folder structure:**
- `app/backend/src/` — FastAPI application code (models, routes, database interactions)
- `app/backend/tests/` — unit and integration tests
- `app/backend/pyproject.toml` — project metadata and dependencies

### Frontend

Defined in `frontend.instructions.md`.

**Tech stack:**
- React with TypeScript
- Jest and React Testing Library for testing
- Vite as the build tool and dev server
- Tailwind CSS for styling
- npm as the package manager

**Functional requirements:**
- Clean, user-friendly interface for todo management
- CRUD operations for todo items
- Backend API communication
- Form validation

**Non-functional requirements:**
- Fully responsive (desktop + mobile)
- 80%+ test coverage
- Accessibility best practices (ARIA, keyboard navigation, color contrast)
- Fast load times and smooth interactions

**Folder structure:**
- `app/frontend/src/` — React app (components, hooks, utilities)
- `app/frontend/tests/` — unit and integration tests
- `app/frontend/package.json` — metadata and dependencies
- `app/frontend/vite.config.ts` — Vite configuration
- `app/frontend/tailwind.config.js` — Tailwind CSS configuration

---

## Key Design Patterns

**Bounded responsibilities** — Every agent has explicit "You Do" and "You Don't" lists, preventing scope creep and keeping each agent focused.

**Context propagation** — Downstream agents read artifacts created by upstream agents. The Planner reads the Architect's `architecture.md`; the Coder reads the Planner's `tasks.yaml`. Each agent builds on the previous one's work.

**Risk-aware dispatch** — QA and Security agents are conditionally dispatched. QA runs only when behavior changes; Security runs only when `risk_flags` are present. This keeps lean projects fast while protecting complex ones.

**Structured communication** — The universal JSON contract ensures every agent can be invoked and interpreted consistently, regardless of the underlying model.

**Idempotent operations** — Agents can re-run the same task multiple times and produce consistent outputs, enabling safe retries.

**Separation of control and work** — The Orchestrator never writes code; agents never decide workflow transitions. This prevents any single agent from accumulating too much responsibility.

**Model selection strategy** — The Orchestrator uses GPT-5.4 for complex state management and delegation. All operational agents use Claude Haiku 4.5 for fast, cost-effective execution of focused tasks.

**Auditability** — Every step produces structured JSON output. Acceptance criteria include verify commands. Test results are captured. The full trace from requirements through implementation to integration is preserved in the session directory.

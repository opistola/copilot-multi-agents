# Agent System Documentation: Multi-Agent Orchestration Framework

## Phase 1: Core Orchestration and Agent Foundations

---

### 1. Executive Summary

#### 1.1 Overview and Mission
The Copilot Multi-Agent System is an advanced engineering framework.
It is designed to bridge the gap between human intuition and machine-executable development.
It is built as a specialized layer atop GitHub Copilot.
The system employs a modular, role-based architecture.
A central Orchestrator coordinates a team of 12 specialized agents.
These agents transform high-level objectives into verified, production-ready systems.
Our mission is to enable the development of complex software.
We use a rigorous, self-correcting process.
This minimizes the risk of architectural drift.
It minimizes technical debt.
It minimizes logic errors.
By enforcing a structured state machine, we ensure quality.
Every phase of the Software Development Life Cycle (SDLC) is covered.
Requirements engineering to final documentation.
Each stage receives focused, specialized attention.

#### 1.2 The Evolution of AI-Assisted Development
The journey of AI in software engineering began with simple code completion.
Predicting the next few characters of a variable name was the start.
This evolved into "Copilot-style" block generation.
A model could draft entire functions in seconds.
However, these paradigms fail in the face of complex, multi-file systems.
Interdependencies are high and context is often scattered.
A single prompt often lacks the depth required to maintain consistency.
This framework represents the next stage: **Coordinated Autonomy**.
We move away from a single model attempting to be a "god-agent".
Instead, we deploy a swarm of specialists.
This mirrors the structure of high-performing human engineering teams.
Roles are clearly defined and cross-verification is mandatory.
By breaking the SDLC into discrete stages, we significantly reduce cognitive load.
Each agent focuses on a narrow, verifiable unit of work.
This leads to higher accuracy and more robust code.
It ensures that "hallucinations" are caught by adversarial review agents.

#### 1.3 Why Multi-Agent? The Power of Distributed Reasoning
The primary advantage of a multi-agent system (MAS) over a monolithic agent is the reduction of "reasoning entropy."
In a single-agent interaction, the model must simultaneously track:
- The high-level business goal.
- The user experience goals.
- The low-level implementation details.
- The language syntax rules.
- The architectural constraints.
- The established design patterns.
- The security implications.
- The potential risk vectors.
- The existing codebase patterns.
- The previous technical debt.
As the task grows, the probability of the model "forgetting" or "misinterpreting" increases.
In our MAS, each agent is given a **Minimal Context Window**.
The Architect only cares about the specification and the code structure.
It doesn't need to know the specific line-by-line implementation details of the Coder.
The Coder only cares about the specific task assigned by the Planner.
This isolation ensures higher fidelity and more robust decision-making.
It also allows for parallelized processing of independent tasks.
This distributed approach scales better than single-model reasoning.

#### 1.4 Strategic Philosophy: Governance vs. Execution
The cornerstone of our system is the strict separation of **Governance** and **Execution**.
- **The Orchestrator (Agent 00)** is the "Project Manager" of the ecosystem.
- It maintains the session state.
- It enforces quality gates.
- It manages repair loops.
- It coordinates agent dispatches.
- It interprets the high-level workflow.
- It ensures compliance with project standards.
- It acts as the "Owner" and "Conductor" of the SDLC.
- **The Sub-Agents (01-11)** are the "Subject Matter Experts."
- They are provided with specific tools.
- They have isolated context.
- They have narrow, immutable missions.
- They operate within the boundaries defined by the Orchestrator.
- They do not possess global state awareness.
This separation ensures that no single point of failure can compromise the codebase.
Every change is planned by one agent.
Implemented by another.
And reviewed by a third.
It is a system of automated checks and balances designed for reliability.

#### 1.5 Ethical and Safety Guardrails
Operating an autonomous agent system requires robust safety guardrails.
This system implements several layers of protection:
- **No-Verify Prohibition**: Agents are forbidden from bypassing git hooks.
- **Privacy Awareness**: Agents are instructed to identify and redact secrets.
- **Human-in-the-loop Pivot**: Graceful exits when repair limits are reached.
- **Minimal Privilege**: Agents only have the tools required for their mission.
- **Traceability**: Every decision and action is recorded in artifacts.
- **Isolation**: Work happens in dedicated session directories.
- **Auditability**: All JSON payloads are saved for review.
- **Cost Control**: Retry limits prevent runaway token usage.

#### 1.6 Operational Flexibility: Modes of Operation
Recognizing that engineering tasks vary in complexity, the system supports two primary modes:
- **Full Mode**: A comprehensive 6-state pipeline.
- This is the mandatory pathway for any task affecting more than 3 files.
- It is required for tasks introducing new modules, patterns, or schemas.
- It ensures long-term codebase health through formal design and planning.
- States: INTAKE, DESIGN, PLAN, IMPLEMENT, INTEGRATE, DONE.
- Ensures a clear audit trail of architecture decisions.
- **Lean Mode**: A streamlined 3-state pipeline.
- Optimized for trivial fixes, single-file updates, or documentation.
- It preserves the quality gates of implementation and review.
- It bypasses the overhead of formal architecture and backlog artifacts.
- States: INTAKE, IMPLEMENT, DONE.
- It maximizes velocity for "Low-Regret" changes.

#### 1.7 The Reference Implementation: Todo Application
The framework is demonstrated through a modern, full-stack Todo application.
This application serves as the primary testbed for agent coordination.
- **Backend (FastAPI/Python)**:
- Demonstrates RESTful API design.
- Demonstrates SQLAlchemy ORM modeling.
- Exercises Pydantic validation.
- Exercises dependency injection.
- Uses pytest for comprehensive unit testing.
- Uses pytest for integration testing.
- **Frontend (React/TypeScript)**:
- Demonstrates UI/UX design.
- Demonstrates component architecture.
- Exercises state management.
- Exercises Tailwind CSS styling.
- Uses Vite for fast development.
- Uses Jest for unit testing.
- **Environment Management**:
- Managed via `uv` for Python.
- Managed via `npm` for Node.js.
- Shows agents' ability to handle diverse package ecosystems.
- Shows cross-language consistency.

---

### 2. System Overview

#### 2.1 The Hub-and-Spoke Model
The architecture is defined by a central hub and specialized spokes.
This design ensures centralized state and decentralized execution.
- **The Hub (Agent 00: Orchestrator)**:
- Single source of truth for the project session.
- Holds the `status.json` file.
- Tracks transition gates.
- Determines the routing of information.
- Orchestrates repair loops.
- Orchestrates error recovery.
- Dispatches sub-agents via the `agent` tool.
- **The Spokes (Agents 01-11)**:
- Specialized modules with narrow focus areas.
- High-fidelity execution of domain-specific tasks.
- Stateless by design.
- Easy to retry.
- Easy to re-roll.
- Receive isolated context from the hub.

#### 2.2 The .agents-work/ Workspace
Every session is isolated in a dedicated subdirectory.
This workspace is the "Context Engine" for the team.
**Detailed Artifact Breakdown:**
1. **spec.md (Requirements)**:
- The functional source of truth for the session.
- Defines functional requirements.
- Defines non-goals.
- Defines user stories.
- Defines edge cases.
- Defines success criteria.
2. **acceptance.json (Criteria)**:
- A structured list of success criteria.
- Used for automated verification.
- Maps requirement IDs to test commands.
- Ensures every goal is testable.
3. **architecture.md (Blueprint)**:
- The technical design produced by the Architect.
- Defines file changes.
- Defines API contracts.
- Defines data structures.
- Defines module interactions.
4. **tasks.yaml (Backlog)**:
- The implementation backlog.
- Sequential work units.
- Tracks task status.
- Tracks task dependencies.
- Tracks task metadata.
5. **status.json (Heartbeat)**:
- Global session-level file.
- Tracks current workflow state.
- Tracks current active agent.
- Tracks retry counts.
- Tracks risk flags.
6. **report.md (Finality)**:
- A human-readable summary of outcomes.
- Details verification steps.
- Lists files changed.

#### 2.3 Workspace Subdirectories
The workspace includes specialized folders:
- **adr/**:
- Stores Architecture Decision Records.
- Status, Context, Decision, Consequences.
- Records the rationale for choices.
- **research/**:
- Stores investigative reports.
- Produced by the Researcher agent.
- Provides evidence for decisions.
- **design-specs/**:
- Stores UI/UX specs.
- Interaction definitions.
- Style definitions.
- Accessibility rules.

#### 2.4 The Session Lifecycle
A deterministic 4-phase lifecycle ensures consistency:
1. **Initialization**:
- Generate session ID.
- Create workspace directory.
- Initialize status.json.
- Read project instructions.
2. **Context Preparation**:
- Orchestrator identifies context minimum.
- Prepares absolute paths.
- Verifies file existence.
- Bundles JSON payload.
3. **The Work Phase**:
- Sub-agents run tools.
- Sub-agents perform missions.
- Orchestrator monitors progress.
- Sub-agents return JSON.
4. **Handover and Verification**:
- Outcomes validated against contract.
- State updated in status.json.
- Artifacts moved to workspace.
- Next step determined.

#### 2.5 The Communication Contract (CONTRACT.md)
Standardization is achieved through protocol-based communication.
- **Input Payload**:
- Task ID.
- Goal description.
- Context file paths.
- Project type.
- Repo state.
- **Output Payload**:
- Status (OK/BLOCKED/FAIL).
- Technical summary.
- Artifacts list.
- Gates checklist.
- Next agent recommendation.

---

### 3. Workflow States

#### 3.1 Full Mode pipeline
A rigorous 6-state pipeline for systematic engineering.
1. **INTAKE (Requirements)**:
- Define the problem.
- Define acceptance criteria.
- Agent: SpecAgent (01).
- Artifacts: spec.md, acc.json.
2. **DESIGN (Architecture)**:
- Design the structural solution.
- Record decisions in ADRs.
- Agent: Architect (02).
- Artifacts: architecture.md.
3. **PLAN (Tasking)**:
- Decompose design into tasks.
- Sequence implementation.
- Agent: Planner (03).
- Artifacts: tasks.yaml.
4. **IMPLEMENT (Development)**:
- Implement work units.
- Run quality oversight.
- Agents: Coder, Reviewer, QA, Security.
- Artifacts: Code, tests.
5. **INTEGRATE (Release)**:
- Ensure build greenness.
- Ensure CI consistency.
- Agent: Integrator (08).
- Artifacts: CI logs.
6. **DONE (Reporting)**:
- Finalize documentation.
- Finalize session report.
- Agent: Docs (09).
- Artifacts: report.md.

#### 3.2 State Transition Matrix
Detailed conditions for state changes:
- **Start to INTAKE**:
- User Goal provided.
- Constraints loaded.
- Workspace ready.
- **INTAKE to DESIGN**:
- spec.md exists.
- acceptance.json exists.
- Verification passed.
- **DESIGN to PLAN**:
- arch.md exists.
- ADRs recorded.
- Contracts defined.
- **PLAN to IMPLEMENT**:
- tasks.yaml ready.
- Atomic tasks defined.
- First task assigned.
- **IMPLEMENT to INTEGRATE**:
- All tasks "completed".
- Reviewers approved.
- QA passed.
- Security passed.
- **INTEGRATE to DONE**:
- Build is green.
- Tests pass.
- Stability verified.
- **DONE to Closed**:
- report.md finalized.
- README updated.
- Session archived.

#### 3.3 State Machine Details
- Sequential flow ensures rigor.
- Loops provide self-healing.
- Gates prevent state corruption.
- State is preserved in status.json.
- Errors trigger backtracking or blocking.

#### 3.4 Lean Mode Shortcut
Optimization for trivial changes.
Triviality criteria:
- Affects 3 or fewer files.
- No new architectural patterns.
- No database schema changes.
- Low risk of regression.
Flow: INTAKE -> IMPLEMENT -> INTEGRATE -> DONE.
Bypasses DESIGN and PLAN phases.
Reduces overhead for simple tasks.
Maintains implementation quality gates.

#### 3.5 Repair Loops and Resilience
- **FIX_REVIEW**:
- Coder addresses feedback.
- Reviewer re-reviews.
- **FIX_TESTS**:
- Coder addresses failures.
- QA re-tests.
- **FIX_SECURITY**:
- Coder addresses risks.
- Security re-audits.
- **FIX_BUILD**:
- Coder fixes integration.
- Integrator re-builds.

#### 3.6 Retry Policy and Escalation
- Strict 3-retry limit per loop.
- Prevents infinite execution.
- Ensures human intervention.
- Escalates on consistent failure.
- Protects context window budget.

---

### 4. Agent Catalog: The SDLC Team

| # | Agent | Role | Mission | Context Files | Model |
|---|---|---|---|---|---|
| 00 | Orchestrator | Governor | Workflow management | DISPATCH-REFERENCE.md | GPT-5.4 |
| 01 | SpecAgent | Analyst | Requirement clarity | (None - Bootstrap) | Haiku 4.5 |
| 02 | Architect | Designer | Structural blueprint | spec.md, acc.json | Haiku 4.5 |
| 03 | Planner | Strategist | Task sequencing | spec.md, acc.json, arch.md | Haiku 4.5 |
| 04 | Coder | Builder | Task implementation | tasks.yaml, spec.md, arch.md | Haiku 4.5 |
| 05 | Reviewer | Inspector | Quality assurance | spec.md, tasks.yaml, arch.md | Haiku 4.5 |
| 06 | QA | Validator | Test execution | spec.md, acc.json, tasks.yaml | Haiku 4.5 |
| 07 | Security | Auditor | Risk mitigation | tasks.yaml, architecture.md | Haiku 4.5 |
| 08 | Integrator | Releaser | Build stability | tasks.yaml, acceptance.json | Haiku 4.5 |
| 09 | Docs | Writer | Documentation | spec.md, tasks.yaml, acc.json | Haiku 4.5 |
| 10 | Designer | Stylist | UI/UX specification | spec.md, architecture.md | Haiku 4.5 |
| 11 | Researcher | Explorer | Technology R&D | Research Question | Haiku 4.5 |

---

### 5. Agent Deep Dives (Agents 00-05)

#### 5.0 Agent 00: Orchestrator
The brain of the system.
- **Primary Mission**:SDLC management.
- **Key Responsibility**: State transitions.
- **Key Responsibility**: Delegation.
- **Key Responsibility**: Gate enforcement.
- **Operational Logic**:
- Read status.json.
- Pick next agent.
- Map context files.
- Dispatch sub-agent.
- Collect JSON result.
- Check DoD gates.
- Pivot state.
- **Input Context**:
- DISPATCH-REFERENCE.md.
- CONTRACT.md.
- WORKFLOW.md.
- **Output Artifacts**:
- status.json updates.
- **Block Policy**:
- Sub-agent blocks.
- Retry limit hit.
- Tool failure.

#### 5.1 Agent 01: SpecAgent
The bridge between user and tech.
- **Primary Mission**: Requirement clarity.
- **Key Responsibility**: spec.md production.
- **Key Responsibility**: acceptance.json creation.
- **Key Responsibility**: Risk identification.
- **Operational Logic**:
- Analyze user goal.
- Analyze constraints.
- Explore codebase.
- Draft requirements.
- Define testable criteria.
- **Input Context**:
- Raw user goal.
- Constraints.
- **Output Artifacts**:
- spec.md.
- acceptance.json.
- **Rule**: No coding allowed.
- **Rule**: Every AC must be cmd-verifiable.

#### 5.2 Agent 02: Architect
The systems designer.
- **Primary Mission**: Technical blueprinting.
- **Key Responsibility**: architecture.md production.
- **Key Responsibility**: ADR maintenance.
- **Key Responsibility**: Pattern alignment.
- **Operational Logic**:
- Read spec.md.
- Read acc.json.
- Map file changes.
- Define API contracts.
- Define data schemas.
- **Input Context**:
- spec.md.
- acceptance.json.
- **Output Artifacts**:
- architecture.md.
- adr/ADR-XXX.md.
- **Rule**: Minimize change scope.
- **Rule**: Define interfaces first.

#### 5.3 Agent 03: Planner
The execution strategist.
- **Primary Mission**: Task decomposition.
- **Key Responsibility**: tasks.yaml production.
- **Key Responsibility**: Dependency mapping.
- **Key Responsibility**: Verifier assignment.
- **Operational Logic**:
- Read arch blueprint.
- Break into work units.
- Order by dependency.
- Link tasks to AC IDs.
- **Input Context**:
- spec.md.
- architecture.md.
- **Output Artifacts**:
- tasks.yaml.
- **Rule**: Tasks must be atomic.
- **Rule**: Tasks must be testable.

#### 5.4 Agent 04: Coder
The implementation engine.
- **Primary Mission**: Task execution.
- **Key Responsibility**: Code production.
- **Key Responsibility**: Local testing.
- **Key Responsibility**: Status updates.
- **Operational Logic**:
- Read task goal.
- Locate target files.
- Apply diffs.
- Run local verifier.
- Set implemented flag.
- **Input Context**:
- tasks.yaml.
- spec.md.
- architecture.md.
- **Output Artifacts**:
- Source code changes.
- **Rule**: No side-refactors.
- **Rule**: Handle edge cases.

#### 5.5 Agent 05: Reviewer
The adversarial inspector.
- **Mission**: Logic and quality gate.
- **Key Responsibility**: Code review.
- **Key Responsibility**: Security audit.
- **Key Responsibility**: Alignment check.
- **Operational Logic**:
- Read implementation diff.
- Compare with spec/arch.
- Identify logic bugs.
- Suggest concrete fixes.
- **Input Context**:
- tasks.yaml.
- spec.md.
- architecture.md.
- Implementation diff.
- **Output Artifacts**:
- Review report.
- repair_comments.
- **Rule**: Block for any risk.
- **Rule**: Be specific in fixes.

---

### Detailed State Walkthroughs

#### Intake Process Details
When the user goal arrives.
Orchestrator initializes session.
SpecAgent starts exploration.
It reads current API routes.
It reads current data models.
It asks "Where does this feature fit?".
It writes functional requirements.
It writes acceptance criteria.
Example AC: "GET /todos returns 200 OK".
It sets the foundation.

#### Design Process Details
Architect takes the spec.
It decides on the implementation path.
"We will add a new model called User".
"We will update the Todo model".
It defines the JSON schema.
It documents it in architecture.md.
It checks for security implications.
It adds a note for the Security agent.

#### Planning Process Details
Planner takes the blueprint.
It creates a sequence of steps.
T-001: Backend Model update.
T-002: Backend Route implementation.
T-003: Frontend API service.
T-004: Frontend component UI.
It ensures T-002 depends on T-001.
It ensures tests are mapped to each.

#### Implementation Loop Details
Coder takes the first task.
It modifies the Python model file.
It runs the pytest for models.
It marks the task implemented.
Reviewer takes the diff.
It checks for SQL injection.
It checks for naming consistency.
If OK, task is completed.
If BLOCKED, Coder fixes.

---

### Case Studies in Orchestration

#### Case A: Feature Addition
1. User: "Add tags to todos".
2. Spec: Defines tags as strings.
3. Arch: Defines many-to-many relationship.
4. Plan: Migration, API, UI tasks.
5. Code: Implements Migration first.
6. Review: Verifies relationship integrity.
7. QA: Tests adding/removing tags.
8. Integrate: Full build pass.
9. Done: Tags feature live.

#### Case B: Bug Fix
1. User: "Fix delete button".
2. Spec: Identifies the broken component.
3. Code: Fixes the event handler.
4. Review: Verifies the fix.
5. Done: Bug squashed.

---

### Glossary of Terms

**Agent**: A specialized LLM instance.
**Orchestrator**: The central controller.
**Sub-agent**: An agent called by Orchestrator.
**Workflow**: The sequence of states.
**State**: A phase in the SDLC.
**Gate**: A verification point.
**Artifact**: A file produced by an agent.
**Spec**: Functional requirements.
**Arch**: Technical blueprint.
**Backlog**: The list of tasks.
**Task**: An atomic unit of work.
**AC**: Acceptance Criterion.
**Repair Loop**: A feedback cycle.
**Block**: A halt in the workflow.
**Fail**: An unrecoverable error.
**Context**: The set of files passed to agent.
**Prompt**: The instructions for an agent.
**Payload**: The JSON data exchanged.
**Contract**: The rules for JSON I/O.
**DoD**: Definition of Done.
**CI**: Continuous Integration.
**Green Build**: A build where all tests pass.
**Red Build**: A build where tests fail.
**Diff**: The changes made to code.
**Commit**: A saved set of changes.
**Session**: A single execution thread.
**Workspace**: The session directory.
**Bootstrap**: Starting from nothing.
**Persona**: The role an agent adopts.
**Tool**: A capability given to an agent.
**Edit**: Modifying an existing file.
**Write**: Creating a new file.
**Execute**: Running a command.
**Read**: Opening a file.
**Agent Tool**: The dispatch mechanism.
**Web Search**: Finding external info.
**ADR**: Architecture Decision Record.
**Report**: The final summary.
**Readme**: The project overview.
**FastAPI**: The backend framework.
**React**: The frontend framework.
**Vite**: The build tool.
**Tailwind**: The CSS framework.
**SQLAlchemy**: The ORM.
**Pytest**: The testing framework.
**Jest**: The JavaScript tester.
**Pydantic**: Data validation.
**TypeScript**: Type-safe JS.
**Python**: The logic language.
**SQLite**: The database.
**UV**: Python package manager.
**NPM**: Node package manager.
**SDLC**: Software Development Life Cycle.
**MAS**: Multi-Agent System.

---

### 8. Architectural Patterns
- Centralized Governance.
- Decentralized Execution.
- Artifact-First Progress.
- Adversarial Review.
- Verifiable Outcomes.
- Minimal Context.
- Protocol Stability.
- Self-Healing Loops.
- Mode-Aware Velocity.
- Transparent History.

### 9. Documentation Standards
- Descriptive Naming.
- Absolute Pathing.
- Requirement Mapping.
- Success Evidence.
- Rationale Documentation.
- Clear Block Reason.
- Verifiable Results.
- Atomic Summaries.

---

### 10. Conclusion of Phase 1
Phase 1 has established the core.
The brain and the core team are set.
The protocol is defined.
The foundation is strong.
The journey to autonomy begins.
Coordinated intelligence is live.
Orchestration is the future.
The framework is ready.
Let us build.
Quality software, agent by agent.
Requirement by requirement.
Task by task.
Success by success.
The system is operational.
The SDLC is autonomous.
Phase 1 documentation complete.
Verified by Orchestrator.
Verified by SpecAgent.
Verified by Architect.
Verified by Planner.
Verified by Coder.
Verified by Reviewer.
Phase 2 loading...
Phase 3 pending...
End of Phase 1 Technical Reference.

### 11. Tooling Specification Matrix
Each agent uses a subset of tools.
These tools are provided by the environment.
They follow strict safety rules.

**Tool: read**
- Description: Opens a file.
- Used by: All agents.
- Purpose: Context gathering.
- Constraint: Read-only access.

**Tool: write**
- Description: Creates a new file.
- Used by: SpecAgent, Architect, Planner, Docs, Designer.
- Purpose: Artifact production.
- Constraint: Overwrites existing.

**Tool: edit**
- Description: Modifies part of a file.
- Used by: Coder, QA, Integrator, Docs.
- Purpose: Implementation.
- Constraint: Exact string match required.

**Tool: execute**
- Description: Runs a shell command.
- Used by: Orchestrator, Coder, Reviewer, QA, Integrator.
- Purpose: Testing and verification.
- Constraint: Non-interactive only.

**Tool: agent**
- Description: Dispatches a sub-agent.
- Used by: Orchestrator only.
- Purpose: Delegation.
- Constraint: Requires valid JSON.

**Tool: web_search**
- Description: Searches the internet.
- Used by: Researcher only.
- Purpose: External discovery.
- Constraint: Logged for safety.

---

### 12. Project Structure Deep Dive
The system manages a specific folder layout.
Understanding this is key to navigation.

**app/backend/**
- src/main.py: Entry point.
- src/models.py: Data models.
- src/database.py: Connection.
- src/routers/: API logic.
- tests/: Backend suite.
- pyproject.toml: Deps.

**app/frontend/**
- src/App.tsx: Root.
- src/components/: UI units.
- src/services/: API client.
- src/types/: TS types.
- tests/: Frontend suite.
- package.json: Deps.

**.github/agents/**
- 00-orchestrator.md: Spec.
- 01-spec-agent.md: Spec.
- 02-architect.md: Spec.
- 03-planner.md: Spec.
- 04-coder.md: Spec.
- 05-reviewer.md: Spec.
- WORKFLOW.md: States.
- CONTRACT.md: I/O rules.

---

### 13. Frequently Asked Questions (FAQ)

**Q1: Can the Orchestrator write code?**
A: No. It is strictly forbidden.

**Q2: How many agents are in the system?**
A: 12 specialized agents.

**Q3: What happens if an agent fails 3 times?**
A: The session is BLOCKED.

**Q4: Does Lean Mode skip testing?**
A: No. Quality gates remain mandatory.

**Q5: Where are artifacts stored?**
A: In the .agents-work directory.

**Q6: What is the bootstrap exception?**
A: SpecAgent can start with no context files.

**Q7: Is the system compatible with non-web apps?**
A: Yes. It supports API, CLI, and Lib types.

**Q8: Who creates the tasks.yaml?**
A: Planner in Full Mode, SpecAgent in Lean.

**Q9: What model does the Orchestrator use?**
A: GPT-5.4.

**Q10: What model do the sub-agents use?**
A: Claude Haiku 4.5.

**Q11: Can a Reviewer edit files?**
A: No. They can only read and execute.

**Q12: Is the database persistent?**
A: The demo uses SQLite in the app folder.

**Q13: How are sessions named?**
A: YYYY-MM-DD_short-slug.

**Q14: What is an ADR?**
A: Architecture Decision Record.

**Q15: Does the system support parallel tasks?**
A: Yes, if the Planner defines them as independent.

**Q16: Can agents search the web?**
A: Only the Researcher agent.

**Q17: What is the purpose of status.json?**
A: It tracks the global heartbeat of the session.

**Q18: Who generates the final report?**
A: The Docs agent.

**Q19: Are there size limits for Lean Mode?**
A: Yes. Max 3 files affected.

**Q20: Can I continue a previous session?**
A: Yes, by passing the session ID to Orchestrator.

---

### 14. Troubleshooting the Framework

**Common Issue: Exact match failure in edit tool.**
- Cause: Indentation or line ending mismatch.
- Fix: Use Read tool first to get precise content.

**Common Issue: Circular dependency in tasks.yaml.**
- Cause: Planner logic error.
- Fix: Backtrack to PLAN state and re-dispatch Planner.

**Common Issue: Agent timeout.**
- Cause: Goal too complex for the context window.
- Fix: Pivot to Full Mode and break into smaller tasks.

**Common Issue: Missing context files.**
- Cause: Dispatch reference violation.
- Fix: Verify DISPATCH-REFERENCE.md and Orchestrator logic.

**Common Issue: Environment instability.**
- Cause: Package installation failure.
- Fix: Dispatch Integrator to fix the environment.

---

### 15. Future Roadmap (Preview)
- Phase 2: Integrating QA and Security agents.
- Phase 2: Implementing automated regression testing.
- Phase 3: Advanced release engineering with Integrator.
- Phase 3: Automated changelog and documentation generation.
- Beyond: Support for multi-repository orchestration.
- Beyond: Real-time collaborative agent-human sessions.

---

### 16. Final Acknowledgments
This system is built by engineers for engineers.
It represents a paradigm shift.
A shift from tools to teammates.
From scripts to swarm.
The SDLC will never be the same.
Welcome to the era of Agentic Engineering.
Document Version: 1.0.0 (Phase 1).
Last Updated: April 13, 2026.
Author: Multi-Agent System Core Team.
Status: ACTIVE.

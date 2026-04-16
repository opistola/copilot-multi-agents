# WORKFLOW.md - Agent Workflow States

## States (Full Mode)
INTAKE → DESIGN → PLAN → IMPLEMENT → INTEGRATE → DONE

## States (Lean Mode)
INTAKE → IMPLEMENT → DONE

## State Descriptions

### INTAKE
**Agent:** SpecAgent  
**Produces:** `spec.md`, `acceptance.json`, `status.json`

### DESIGN (full mode only)
**Agent:** Researcher (optional) → Architect → Designer (if UI)  
**Produces:** `research/*.md`, `architecture.md`, design specs

### PLAN (full mode only)
**Agent:** Planner  
**Produces:** `tasks.yaml`

### IMPLEMENT
**Agent:** Coder → Reviewer → QA → Security (if needed)
**Loop:** If review/QA/security blocks → Coder fixes → re-review

### INTEGRATE
**Agent:** Integrator (full) or Orchestrator (lean)  
**Gate:** Build/tests pass

### DONE
**Produces:** `report.md`

## Repair Loops
- Reviewer blocks → Coder fixes → Reviewer
- QA blocks → Coder fixes → QA
- Security blocks → Coder fixes → Security
- Build fails → Coder/Integrator fixes → Integrate

**Retry limit:** 3 attempts per loop, then BLOCKED

## Definition of Done
- All acceptance criteria met
- Reviewer approved
- QA passed (if behavior changed)
- Security OK (if risk_flags)
- Build green
- `report.md` complete

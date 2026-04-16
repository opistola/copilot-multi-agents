# DISPATCH-REFERENCE.md - Agent Dispatch Template

## Dispatch Prompt Template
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

## Required context_files per Agent

| Agent | Required context_files |
|-------|----------------------|
| SpecAgent | (none - creates artifacts) |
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

## Input JSON Schema
```json
{
  "task": {
    "id": "T-XXX|meta",
    "goal": "What to achieve",
    "context_files": ["..."],
    "constraints": [],
    "acceptance_checks": [],
    "risk_flags": []
  },
  "project_type": "web|api|cli|lib|mixed",
  "repo_state": {"branch": "main", "ci_status": "unknown|green|red"}
}
```

## Failure Policy
If `runSubagent` fails:
1. Retry up to 2 times.
2. If still failing → BLOCKED.
3. Never do the agent's work yourself.

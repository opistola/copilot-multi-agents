# CONTRACT.md - Agent I/O and Gates

## Universal Input
```json
{
  "task": {
    "id": "T-XXX|meta",
    "goal": "What to achieve",
    "context_files": [".agents-work/<session>/spec.md", "..."]
  },
  "project_type": "web|api|cli|lib|mixed",
  "repo_state": {"branch": "main", "ci_status": "unknown|green|red"}
}
```

## Universal Output
```json
{
  "status": "OK|BLOCKED|FAIL",
  "summary": "1-3 sentences",
  "artifacts": {"files_changed": [], "notes": []},
  "gates": {"meets_definition_of_done": true},
  "next": {"recommended_agent": "...", "reason": "..."}
}
```

## Gates
- BLOCK if: missing context files, high-risk issue, unmet dependencies
- Status: `OK` = done, `BLOCKED` = cannot proceed (include reason), `FAIL` = unrecoverable

## Artifacts
Store in `.agents-work/<session>/`:
- `spec.md` - requirements
- `acceptance.json` - criteria
- `architecture.md` - design (full mode)
- `tasks.yaml` - backlog
- `status.json` - session state
- `report.md` - final summary

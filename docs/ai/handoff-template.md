# Handoff Template

This file defines the handoff workflow and template for agent-to-agent communication.

## Workflow

### End of Session (closing agent)
1. Fill the template below with current session state.
2. Append to `docs/ai/session-log.md`.

### Start of Session (incoming agent)
1. Read `docs/ai/session-log.md` — start from the most recent entry.
2. Read `docs/ai/` docs for full context.
3. Proceed with the "Next Session" priorities logged.

## Template

```markdown
## Session YYYY-MM-DD

### Current State
- Branch:
- What was accomplished:
- Files modified:

### Decisions Made
- Decision 1 (rationale):
- Decision 2 (rationale):

### Open Questions / Blockers
- Question/blocker 1:
- Question/blocker 2:

### Next Session
- Priority 1:
- Priority 2:
- Priority 3:

### Context for Next Agent
- Any known issues or gotchas:
- Links to relevant docs/tickets:
```

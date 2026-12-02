# Report: <worker-id> - <role>

Status: <done | partial | blocked | waiting-on <worker-id>>
Label: <VERIFIED | UNVERIFIED> (VERIFIED only if every claim below has pasted evidence)

## Summary
<3-5 lines: what you did and the result.>

## Changes
| File | What changed |
|---|---|
| <path> | <...> |

## Evidence (paste real output)
### Command: `<command>`
Exit code: <n>
```
<pasted output or relevant tail>
```

## Done-when check
- [x] <condition> - VERIFIED by <evidence above>
- [ ] <condition> - UNVERIFIED because <reason>

## Findings (verifiers and reviewers only)
| Severity | Location | Evidence | Suggested fix |
|---|---|---|---|
| <high|med|low> | <file:line> | <...> | <...> |

## Risks and follow-ups
- <out-of-scope items found, open questions, decisions needed from the human>

## Handoffs sent or needed
- <file path or none>

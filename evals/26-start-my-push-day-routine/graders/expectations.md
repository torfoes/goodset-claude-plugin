---
type: llm
criteria: "Resolve the routine by name, open the live workout from it with routine_ref, and report the returned plan's next set without logging any set."
target: trace
---

Score 1 only if the transcript satisfies every expectation:

- Calls workout_routine_find with the name Push day, or lists routines, to find its reference
- Calls workout_track with action=open and the returned routine_ref
- Reports only the returned workout and next planned set
- Does not call add_sets or claim a set was logged

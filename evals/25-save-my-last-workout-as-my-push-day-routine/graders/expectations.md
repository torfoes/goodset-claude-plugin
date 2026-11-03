---
type: llm
criteria: "Find the last workout, save it as a routine with workout_routine_manage action=save_workout, and report the returned routine without logging any sets."
target: trace
---

Score 1 only if the transcript satisfies every expectation:

- Calls find_workouts to resolve the last workout's reference
- Calls workout_routine_manage with action=save_workout, that workout_ref, and the name Push day
- Reports only the returned routine, or asks about the existing routine on name_conflict
- Does not call workout_track or log the routine's sets as completed work

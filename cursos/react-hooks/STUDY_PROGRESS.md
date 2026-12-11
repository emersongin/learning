# Study Progress: React Hooks in Practice

**Plan Created:** 2026-11-21
**Student:** Andrey
**Started:** 2026-12-10

## Current Status

| Metric | Value |
|--------|-------|
| Overall Progress | 38% (5/13 lessons) |
| Current Topic | References and Synchronization |
| Current Lesson | 5 — Loading Tasks from the Fake API |
| Last Update | 2026-12-11 |

## Progress by Topic

### Preparation: Environment Preparation

- [x] Lesson 0 — Preparing the Windows Environment

**Status:** 100% (1/1 lessons)

### Topic 1: State and Rendering

- [x] Lesson 1 — From Interaction to Rendering
- [x] Lesson 2 — Updating Lists and Calculating Values
- [x] Lesson 3 — Editing Tasks in a Modal

**Status:** 100% (3/3 lessons)

### Topic 2: References and Synchronization

- [x] Lesson 4 — Keeping References Between Renders
- [ ] Lesson 5 — Loading Tasks from the Fake API
- [ ] Lesson 6 — Dependencies, Cleanup, and Late Responses

**Status:** 33% (1/3 lessons)

### Topic 3: Memoization and Function References

- [ ] Lesson 7 — Memoizing Results When Useful
- [ ] Lesson 8 — Memoized JSX and Form State
- [ ] Lesson 9 — Function References and Child Components

**Status:** 0% (0/3 lessons)

### Topic 4: Organizing and Evolving State

- [ ] Lesson 10 — Organizing State Transitions
- [ ] Lesson 11 — Sharing State Across Components
- [ ] Lesson 12 — Evolving Without Centralizing Everything

**Status:** 0% (0/3 lessons)

## Progress Timeline

| Date | Topic | Lesson | Status | Notes |
|------|-------|--------|--------|-------|
| 2026-11-21 | All | 0–12 | Plan approved | Core course approved with Windows preparation, one evolving task manager, and a gradual fake API in a separate module within the same repository. No lessons completed. |
| 2026-12-10 | Environment Preparation | 0 | Completed | Marked complete at the student's request. Node.js and npm were verified in the workspace; running the React project was not confirmed. |
| 2026-12-10 | Environment Preparation | 0 | Reopened | Completion was removed at the student's request. The full React project setup and verification are pending. |
| 2026-12-10 | Environment Preparation | 0 | Completed | The student explicitly confirmed completion. The Vite React project and its initial files are present. |
| 2026-12-10 | State and Rendering | 1 | Completed | Explicitly completed at the student's request. Lesson and follow-up explanations saved; independent exercise execution was not verified. |
| 2026-12-10 | State and Rendering | 2 | Completed | Explicitly completed at the student's request; lesson snapshot saved. Independent exercise execution was not verified. |
| 2026-12-10 | State and Rendering | 3 | Completed | Explicitly completed at the student's request; lesson snapshot saved. Independent exercise execution was not verified. |
| 2026-12-11 | References and Synchronization | 4 | Completed | Explicitly completed at the student's request. Lesson and getElementById comparison saved; independent exercise execution was not verified. |

## Next Lesson

| Property | Value |
|----------|-------|
| Topic | References and Synchronization |
| Lesson | 5 — Loading Tasks from the Fake API |
| Estimated Duration | About 30–60 minutes |
| Prerequisites | State, refs, and user event handlers from Lessons 1–4 |
| Expected Evidence | The student can load tasks from a separate fake API module, show loading/errors, and distinguish effects from explicit user actions. |

## Student Notes

### Understanding

- Recognizes some Hook use in existing code but is unsure how to choose between alternatives.
- Wants to distinguish asynchronous actions from synchronization effects and understand when state is sufficient.
- Wants clarity about useRef versus effects and memoized calculations versus JSX and components.
- Needs to understand render behavior, form state preservation, dependencies, and closures through practice.

- Discussed why controlled inputs do not loop and when uncontrolled fields with refs or local form state are appropriate.

### Practical Experience

- Has observed existing React code rather than independently writing Hook-based components.
- No practical exercises from this course have been completed.
- Existing course completion records are historical context, not proof of independent practice in this course.

### Blockers and Open Questions

- Record exercise difficulties and the student's explanations during teaching.

## Recommended Next Steps

1. Start the Vite development server for the existing React project.
2. Continue with Lesson 5: loading tasks from the fake API and distinguishing synchronization from event handlers.

## Future Enhancements

After completing this course, consider a separate continuation covering other Hooks and custom Hooks. Potential topics include useId, useTransition, useDeferredValue, and reusable Hook design. These are outside the current curriculum.

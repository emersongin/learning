# Study Plan: React Hooks in Practice

**Created:** 2026-11-21  
**Student Level:** Beginner in independently writing and selecting Hooks  
**Content Depth:** Core  
**Final Goal:** Build a small React study application and independently justify Hook choices in typical development scenarios.

## Overview

Thirteen progressive lessons (Lesson 0 plus Lessons 1–12) evolve one task manager with a task list, filters, and an editing modal. The course starts from a working Windows environment and develops practical judgment about state, effects, refs, memoization, and state organization. No backend development is required.

## Final Capability and Evidence

The student should independently modify components and explain whether a need belongs in state, a ref, an event handler, an effect, a derived calculation, a memoized value, a callback, a reducer, or context.

Evidence is the student's evolving task manager, a working asynchronous fake API flow, preserved or deliberately reset form drafts, and an explanation of Hook decisions in each exercise. Final evidence includes a small independent change and a state ownership review. Recognizing existing code alone is insufficient.

## Prerequisites

- Existing web development experience and basic JavaScript familiarity.
- No prior independently written React application required.
- A Windows computer, browser, and code editor (preferably VS Code).
- Node.js LTS, npm, and Vite are installed or verified during Lesson 0; installation is not a prerequisite.
- Explain required JavaScript syntax briefly as it appears; avoid a separate JavaScript or TypeScript course.

## Topic Structure

### Preparation: Environment Preparation

**Explanation:** Establishes a working Windows environment before React concepts are introduced.

**Importance:** Essential

#### Lesson 0 — Preparing the Windows Environment

**Central Hook:** None  
**Description:** Follow a step-by-step setup from an empty directory: verify or install Node.js LTS and npm, create a React application with Vite, open it in the editor, run it, and inspect the browser and terminal.  
**Learning objective:** Run the study application independently and identify its initial files.

**Required delivery:** In the first lesson message, give the full Windows setup sequence: verify or install Node.js and npm, create the React project with Vite, install its dependencies, open the project in the editor, start the development server, and open the address shown in the terminal. Explain the purpose of the initial files and how to stop and restart the server. Verify that the student can run the application and identify its initial files before offering to mark Lesson 0 complete.

### Topic 1: State and Rendering

**Explanation:** Builds the React mental model through interactions, collections, and a modal form. Each lesson extends the same task manager before asynchronous integration is introduced.

**Importance:** Essential

#### Lesson 1 — From Interaction to Rendering

**Central Hook:** useState  
**Description:** Introduce components, JSX, props, events, Hook rules, and render snapshots while adding tasks.  
**Learning objective:** Explain how a state update produces a new render and implement a basic interaction.

#### Lesson 2 — Updating Lists and Calculating Values

**Central Hook:** useState  
**Description:** Complete, remove, and filter tasks using immutable updates, functional setters where needed, and values derived during rendering.  
**Learning objective:** Distinguish necessary state from derived values and update collections without mutation.

#### Lesson 3 — Editing Tasks in a Modal

**Central Hook:** useState  
**Description:** Build controlled fields with an editable draft, save, and cancel. Examine component position, type, and keys when reopening or switching tasks.  
**Learning objective:** Place draft state deliberately and explain when it is preserved or reset.

### Topic 2: References and Synchronization

**Explanation:** Separates interface state, persistent references, user-triggered actions, and synchronization with external resources. The fake API is introduced only as exercises need asynchronous behavior.

**Importance:** Essential

#### Lesson 4 — Keeping References Between Renders

**Central Hook:** useRef  
**Description:** Focus a form field from an appropriate interaction and experiment with persistent auxiliary values that do not update the screen.  
**Learning objective:** Choose between state and refs and explain why refs do not replace effects.

#### Lesson 5 — Loading Tasks from the Fake API

**Central Hook:** useEffect  
**Description:** Introduce asynchronous loading, error states, and the separate fake API module. Compare loading driven by component synchronization with saving or refreshing from explicit user actions.  
**Learning objective:** Choose between an event handler and an effect; use state to display asynchronous results.

#### Lesson 6 — Dependencies, Cleanup, and Late Responses

**Central Hook:** useEffect  
**Description:** Switch task lists while simulating delays and failures. Handle outdated results, cleanup, cancellation when supported, reactive dependencies, and the development Strict Mode cycle.  
**Learning objective:** Keep the displayed list consistent during rapid changes and explain setup and cleanup.

### Topic 3: Memoization and Function References

**Explanation:** Introduces optimization through observable comparisons. The sequence distinguishes result caching, JSX identity, component memoization, and function references without treating them as requirements for correctness.

**Importance:** Essential

#### Lesson 7 — Memoizing Results When Useful

**Central Hook:** useMemo  
**Description:** Compare direct and memoized task filtering and statistics using observable computation costs and unrelated updates.  
**Learning objective:** Justify whether a calculation benefits from caching and identify its dependencies.

#### Lesson 8 — Memoized JSX and Form State

**Central Hook:** useMemo  
**Description:** Compare memoizing a JSX element, extracting a component, and using React.memo around the existing modal and list.  
**Learning objective:** Distinguish skipped rendering from state preservation and avoid relying on memoization for correctness.

#### Lesson 9 — Function References and Child Components

**Central Hook:** useCallback  
**Description:** Pass actions to memoized task items and observe changes with and without stable callbacks. Examine closures and complete dependency lists.  
**Learning objective:** Explain when function identity matters and identify unnecessary or stale callback memoization.

### Topic 4: Organizing and Evolving State

**Explanation:** Revisits ownership as the task manager gains components and related actions. Reducers and context are situational choices, evaluated alongside local state, props, and composition.

**Importance:** High

#### Lesson 10 — Organizing State Transitions

**Central Hook:** useReducer  
**Description:** Express add, edit, complete, and remove transitions as actions with a pure reducer. Keep asynchronous API operations outside the reducer.  
**Learning objective:** Compare useReducer with useState and centralize related transitions when justified.

#### Lesson 11 — Sharing State Across Components

**Central Hook:** useContext  
**Description:** Share state and actions across distant components and compare context with props and composition.  
**Learning objective:** Choose a provider scope and understand which context consumers update when its value changes.

#### Lesson 12 — Evolving Without Centralizing Everything

**Central Hook:** useContext and review  
**Description:** Review state ownership across list, filters, and modal; retain local drafts, lift coordinated values, and share only what needs sharing. Inspect render scope and revisit earlier Hook decisions.  
**Learning objective:** Independently justify local, lifted, and shared state and make a small change without introducing unnecessary Hooks.

## Learning Path

| Phase | Lessons | Count | Estimated Duration |
|-------|---------|-------|--------------------|
| Windows preparation | 0 | 1 | 30–60 minutes |
| State and rendering | 1–3 | 3 | 1.5–3 hours |
| References and synchronization | 4–6 | 3 | 1.5–3 hours |
| Memoization and function references | 7–9 | 3 | 1.5–3 hours |
| State organization and evolution | 10–12 | 3 | 1.5–3 hours |
| **Total** | **0–12** | **13** | **6.5–13 hours** |

Follow global lesson numbers. Allow additional practice time without expanding the agreed scope. Each lesson introduces at most one new Hook; later lessons deepen previously introduced Hooks. Lesson 0 requires no Hook.

## Student Preferences and Teaching Delivery

- Teach in Brazilian Portuguese; keep repository planning artifacts in English.
- Use Windows-compatible instructions and fenced code blocks for every command or code example.
- Present all planned instructional content for each lesson in the first lesson message, including the full guided walkthrough, commands or examples where applicable, expected results, and a summary. Put the follow-up menu after the complete lesson, without pausing for confirmation between sections or walkthrough steps.
- Give feedback and troubleshoot one step at a time during follow-up practice. Offer to mark the lesson complete only after the student confirms or demonstrates its expected outcome and any required practice has been checked.
- Begin each lesson from the previous lesson's working result.
- Explain the need before introducing its Hook; reuse earlier Hooks naturally.
- Include a short conceptual explanation, guided construction, an independently attempted exercise, observable behavior, and a comparison of alternatives.
- Ask the student to explain both why the selected Hook fits and when it can be omitted.
- The student has observed existing Hook code but has not independently built components with it.
- Pay special attention to async event handlers versus effects, refs versus effects, JSX memoization versus computation memoization, React.memo, and form state identity.
- Core delivery uses a complete lesson structure with concise edge cases, common mistakes, and best practices.

## Practical Project and Fake API Evolution

- Keep one small educational task manager throughout the course, rather than disconnected examples or a production application.
- The learner's exercise project belongs in this same learning repository. Use a dedicated project directory under this course, such as cursos/react-hooks/practice/, when practical work begins.
- Keep the fake API in a separate module within that project, such as src/api/tasks.js. It requires no external service, credentials, database, or backend server.
- Lesson 0 prepares the React environment and minimal structure; do not front-load API implementation.
- Lessons 1–3 use local tasks. Introduce or extend fake API operations only when an exercise needs them.
- Lesson 5 introduces Promise-based operations and loading/error handling; creation and editing can use the same module as needed.
- Lesson 6 adds controllable delays, failures, list changes, and stale-response scenarios. Do not claim an operation is cancelled unless the module supports cancellation; otherwise invalidate stale results.
- Preserve the API boundary when introducing reducers and context.
- The current planning change creates only STUDY_PLAN.md and STUDY_PROGRESS.md. Project setup, source files, and lesson snapshots are created during teaching, not generated in advance.

## Notes and Scope Boundaries

- Four approved teaching topics plus environment preparation; 13 lessons total.
- Covered Hooks: useState, useRef, useEffect, useMemo, useCallback, useReducer, and useContext.
- React.memo is a related component optimization API, not a Hook.
- Memoization is an optional performance tool, not a guarantee of state persistence or application correctness.
- State updates and effects serve different responsibilities; asynchronous code does not inherently require an effect.
- Reducers must remain pure; context does not automatically make state global or optimize rendering.
- Include ordinary API failure, cleanup, outdated responses, dependencies, closures, and basic render observation.
- Exclude backend implementation, routing, authentication, external form/state libraries, exhaustive React internals, and advanced performance engineering.
- Additional Hooks and custom Hooks are a future continuation, not required lessons or exercises in this course.
- Preserve existing courses and their progress, including react-web and full-stack-symfony-react.
- STUDY_PLAN.md is the approved curriculum and changes only at the student's request. Teaching progress belongs in STUDY_PROGRESS.md.

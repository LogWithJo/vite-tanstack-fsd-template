# Page Spec: [Page Name]

Route: `/[route-path]` (under `/_authenticated/_app/[route-path]`)

## 1. Goal & Scope

- **Goal:** [1-2 sentences describing what this page does]
- **Allowed edits:** This page's route & FSD slice, `[sidebar / shared files if needed]`.
- **Out of Scope:** Do NOT modify any other pages or files outside the allowed list above.

## 2. Layout & UI Sections

- **Sidebar:** [Leave untouched / Add nav link under X and above Y]
- **Filters / Search Params:**
  - [Describe filter tabs/inputs and URL query behavior]
- **Sections:**
  1. **[Section 1 Name]**
     - Sort: [e.g., newest first / date ascending]
     - Columns/Fields: [e.g., Company, Role, Date, Actions]
     - Actions: [e.g., Button A, Button B]
     - Empty state: [e.g., "No items found"]
  2. **[Section 2 Name]**
     - Sort: []
     - Columns/Fields: []
     - Actions: []
     - Empty state: []

## 3. Classification / Filtering Rules

Only include records where: `[base condition, e.g., stage === 'interview' && outcome === 'pending']`

- **[Category 1]:** `[exact JS/TS condition]`
- **[Category 2]:** `[exact JS/TS condition]`

## 4. Actions & API Mutations

- **[Action 1]:** [e.g., redirect to `/jobs/$jobId/...` OR call `useUpdateJob` with `{ field: value }`]
- **[Action 2]:** [e.g., opens modal -> input type (`text` / `datetime-local` -> `.toISOString()` for `timestamptz`) -> confirm -> `success-msg` -> close & invalidate]
- **Shared components:** [Any button/modal that should live in `shared/` or `features/` for reuse]

## 5. Data & State

- **API / Query:** Reuse or extend `[e.g., @update-job.api.ts / @update-job.query.ts]`
- **Search Params (Zod):** Lowercase keys/values only (e.g., `z.enum(['all', ...]).default('all')`)
- **Types:** Read exact column names and types from existing `.schema.ts` / `supabase.ts` before writing code.

## 6. UI States (Fixed)

- **Loading:** Use the shared global loading component.
- **Success:** Use the shared `success-msg` component.
- **Error:** Use the shared project error component.

## 7. User Flows

- [ ] [Main flow 1]
- [ ] [Main flow 2]

## 8. Architecture & Checks (Fixed)

- **FSD:** Follow the folder structure and rules in `AGENTS.md`.
- **Shadcn/ui:** Use existing shadcn components. If a required component is missing, STOP and ask me to install it first.
- **No guessing:** If anything is ambiguous or contradicts existing schemas, ask before coding.
- **Checks:** After finishing, run lint, typecheck, and build commands and fix any errors before reporting back.

## Prompt

```txt
Read docs/specs/[file-name].md and AGENTS.md plus related .schema.ts files first, then implement strictly according to the spec. If you need any missing shadcn component or run into an unclear detail, stop and ask me before guessing. After finishing, run lint, typecheck, and build, fix any errors, and give me a summary of changed files.
```

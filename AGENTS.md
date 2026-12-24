# Project guide

Vite + React + strict TypeScript SPA using TanStack Router/Query/Form, Supabase, Tailwind, shadcn/ui, and FSD.

Folders: `app` bootstrap/providers, `pages` route-level screens, `widgets` compositions, `features` user actions, `entities` domain models, `shared` UI/lib/config/API.

Rules: keep imports toward lower FSD layers; route files stay thin. Never hand-write a UI primitive: install shadcn components with its CLI. If shadcn lacks one, compose it from shadcn components. No hardcoded colors or UI strings. Use keyboard navigation, labels, visible focus, and sufficient contrast. Never expose Supabase service-role keys; every new table requires RLS.

Commands: `pnpm dev`, `pnpm lint`, `pnpm typecheck`, `pnpm build`. Run all four checks before finishing. Use TanStack Intent skills for TanStack work, Supabase skills for auth/database, shadcn skill for UI, and Vercel UI/performance/testing skills for frontend quality.

Update `PLACEHOLDERS.md` whenever a project-specific value is added or removed.

When `graphify-out/` exists, query the Graphify knowledge graph for codebase questions before broad source searches. Graphify is optional; its refresh hook must never block Git operations.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.

Rules:

- When graphify-out/graph.json exists, use the graph before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. For a precise structural lookup, run a terse `file:line` command — `graphify def NAME`, `graphify callers NAME` / `graphify callees NAME` (add `--depth 3` for callers of callers), `graphify chain FROM TO`, `graphify importers FILE`, `graphify tests NAME`, or `graphify outline FILE`; `callers` already cross-checks with rg, so do not grep again to confirm. Use `graphify query "<question>"` for a broad question about how a feature spans files. Read raw files only for the lines these commands point to. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- Dirty graphify-out/ files are expected after hooks or incremental updates; dirty graph files are not a reason to skip graphify. Only skip graphify if the task is about stale or incorrect graph output, or the user explicitly says not to use it.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.

## UI Components

- Use shadcn/ui for all UI and interactive elements.
- Never write raw <button>, <input>, <select>, <textarea>, <table> or <dialog>.
- Before building a component:
  1. Check components/ui.
  2. If missing: pnpm dlx shadcn@latest add <name>
  3. If shadcn has no such component: compose it from existing primitives.
- Plain HTML is allowed only for layout and semantics (div, section, main, nav, header).
- RTL: use logical Tailwind classes (ms-_, me-_, ps-_, pe-_, start-_, end-_, text-start); never ml-_, mr-_, pl-_, pr-_, left-_, right-_, text-left, text-right.
- i18n: no hardcoded UI strings; use t() and add every key to both en.json and ar.json.
- src/routes belongs to the app layer; route files only compose pages.
- UI primitives live in src/shared/ui (Base UI: use `render`, not `asChild`).
- Server state goes through TanStack Query.
- Read env only from shared/config/env. Every VITE\_ variable is public.
- Normalize unknown errors through `normalizeError()` and report only safe normalized metadata with `reportError()`; never expose raw errors, tokens, or personal data.
- Handle every returned `{ error }` from Supabase database, auth, storage, edge functions, and realtime operations. Code `42501` is a permission failure; RLS may also validly return empty rows without an error.
- Rely on Supabase automatic token refresh. On `SIGNED_OUT`, clear cached user data and redirect from authenticated routes once; preserve the current path for session loss, not manual logout.
- Retry only temporary query failures. Keep background refetch errors visible without duplicating an inline error and toast.
- Validate environment, URL search parameters, form input, and external data with Zod; show form field errors beside their fields.
- Handle OAuth callback errors, route/root failures, unhandled rejections, offline state, and failed deployment chunks without reload loops. User-facing error text must use translation keys in both locales.

## Git Commit Workflow

- When the user says "commit", "smart commit", or "push to github", always follow the instructions in `.agents/skills/smart-commit/SKILL.md`.
- Never commit directly without running the naming, architecture, and bug audit first.

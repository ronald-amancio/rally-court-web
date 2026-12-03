# AGENTS.md

This repository owns the Rally Court React/Vite frontend.

- Keep browser requests under `/api/v1`; Vercel proxies `/api/*` to Render.
- Never put database, Brevo, payment-provider, or session secrets in this repository.
- Preserve strict TypeScript, responsive behavior, accessibility, and role-aware navigation.
- Run `npm run typecheck`, `npm test`, and `npm run build` before publishing.
- Update `CHANGELOG.md`, `PROJECT_STATUS.md`, and `AI_BRAIN.md` after material changes.


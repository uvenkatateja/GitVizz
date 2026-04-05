## What Changed
<!-- Briefly describe the change. Be specific — mention files, components, or layers affected. -->

## Related Issue
<!-- Link to the issue this PR addresses. Use "Closes #123" to auto-close it on merge. -->
Closes #

## Component Affected
<!-- GitVizz is a monorepo — please check all that apply. -->
- [ ] `frontend/` — Next.js 14 UI
- [ ] `backend/` — FastAPI Python server
- [ ] `gitvizz/` — Core Python library (Apache 2.0)
- [ ] `docs/` — Documentation
- [ ] `.github/` — CI / workflows / templates
- [ ] `docker-compose.yaml` — Container orchestration

## Type of Change
- [ ] `feat:` New feature
- [ ] `fix:` Bug fix
- [ ] `docs:` Documentation only
- [ ] `refactor:` No behavior change
- [ ] `test:` Tests added or updated
- [ ] `chore:` Maintenance / tooling / dependency update

## Testing Done
- [ ] Tested locally via `docker-compose up --build`
- [ ] Backend: `pytest` passes under `backend/` or `gitvizz/`
- [ ] Frontend: no TypeScript errors (`pnpm build`)
- [ ] Tested with at least one LLM provider (OpenAI / Anthropic / Gemini / Groq)
- [ ] Tested on a real GitHub repository URL

## Screenshots (UI changes only)
<!-- Attach before/after screenshots for any frontend changes. Maintainers will not merge UI PRs without visuals. -->

## Security Checklist
- [ ] No API keys, tokens, or secrets committed
- [ ] No `.env` files committed
- [ ] No new environment variables added without updating `.env.example`
- [ ] Follows the Conventional Commits format (`feat:`, `fix:`, `docs:`, etc.)

## Additional Notes
<!-- Anything else the reviewer needs to know? Edge cases? Known limitations? -->

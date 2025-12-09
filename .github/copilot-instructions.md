Purpose: Help an AI coding agent quickly become productive in this repository.

Summary
- This repo currently appears empty to the agent runtime that generated this file. I could not find any of the usual repository metadata files (README, `package.json`, or existing `.github/copilot-instructions.md`). If you do have the code locally, place it in the workspace and re-run the agent so it can extract concrete patterns.

How to start (first actions for any agent)
- Confirm repo root: `cd "c:\Users\Drayley\OneDrive\Documents\Projects - with supabase\video-editor-portfolio"`
- Quick file discovery (PowerShell):
  - `Get-ChildItem -Path . -Recurse -ErrorAction SilentlyContinue -File -Include package.json,README.md,pyproject.toml,requirements.txt,docker-compose.yml,Dockerfile`  
  - `Get-ChildItem -Path . -Recurse -Filter *.sln -ErrorAction SilentlyContinue` (for .NET)
- If `package.json` exists: inspect scripts (`Get-Content package.json | ConvertFrom-Json | Select-Object -ExpandProperty scripts`).

What to look for (priority files/dirs)
- `package.json`, `pnpm-workspace.yaml`, `yarn.lock`, `pnpm-lock.yaml` — Node/JS projects
- `pyproject.toml`, `requirements.txt` — Python backends
- `supabase/`, `supabase/functions/`, `.supabase/` — Supabase integration (storage, edge functions)
- `src/`, `app/`, `pages/`, `components/` — frontend app structure (React/Next/Vite)
- `.env`, `.env.local`, `netlify.toml`, `vercel.json` — env and deploy config

Common build / dev commands to try (only run when matching files found)
- Node: `npm install` then `npm run dev` / `npm run start` / `npm run build`
- Monorepo: check for `pnpm`/`yarn` and run the workspace install commands
- Supabase local dev: if repository contains a `supabase` folder, try `supabase start` (ensure supabase CLI installed)

Patterns & conventions to infer (how to behave when modifying code)
- Favor minimal, focused changes: each PR/patch should be a single concern (fix, feature, refactor).
- Place UI components under `src/components` and keep pure rendering logic separate from side-effect hooks under `src/hooks`.
- Store large media / assets in `public/` or point at Supabase storage; avoid committing large binaries into git.

Integration checks (search these when present)
- Environment: search for `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `DATABASE_URL` in `.env*` files.
- Serverless functions: check `supabase/functions` or `api/` folders for edge function signatures.
- External services: look for `vercel`, `netlify`, `render`, or `docker` files to understand deployment flow.

If you find an existing `.github/copilot-instructions.md` or other agent guidance
- Merge strategy: preserve the human-authored top section and append an "Agent notes" block containing the date and a short summary of any automated discoveries (e.g., "no package.json found"). Avoid overwriting human content.

When repository contents are missing
- Prompt: "I couldn't detect project files in the workspace; please confirm the project root or upload the code."
- Provide the short discovery commands above to the developer so they can run them locally and paste results if needed.

Examples (safe, repeatable discovery commands)
 - PowerShell file search: `Get-ChildItem -Path . -Recurse -File -ErrorAction SilentlyContinue | Where-Object { $_.Name -match 'package.json|README.md|pyproject.toml|requirements.txt|Dockerfile' } | Select-Object FullName`

Feedback
- If any part of this file is unclear or you'd like me to tune the instructions for a specific stack (Next.js, React + Supabase, Python backend, etc.), tell me which stack or point me to the repository files and I'll update this guidance.

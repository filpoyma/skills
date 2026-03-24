---
name: nodejs-express-render-deploy
description: Deploys a Node.js Express TypeScript backend to Render with a reliable checklist for build/start commands, root directory, environment variables, and health checks. Use when the user asks to deploy, configure Render, or ship an Express API to production.
---

# Node.js Express Deploy to Render

Use this skill for the backend in `senverGoldZen`.

## When to Apply

Apply this skill when the user asks to:
- deploy the backend to Render
- configure Render service settings
- set up environment variables for production
- troubleshoot failed Render deploys

## Project Facts (This Repo)

- Backend root directory: `senverGoldZen`
- Runtime: Node.js (`engines.node >= 20`)
- Build command in project: `npm run build`
- Start command in project: `npm run start`
- Dev command in project: `npm run dev`
- API routes are mounted under `/api/v1`
- Health route currently exists at `/api/v1/health`
- Server binds to `process.env.PORT || 5000` in `senverGoldZen/server.ts`

## Standard Deployment Workflow

1. Validate local project before deployment:
   - `cd senverGoldZen`
   - `npm install`
   - `npm run type-check`
   - `npm run build`
2. Create a Render **Web Service** from the Git repo.
3. Set service fields:
   - **Root Directory**: `senverGoldZen`
   - **Language**: `Node`
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm run start`
4. Configure environment variables in Render (never commit secrets).
5. Set Health Check Path to `/api/v1/health`.
6. Deploy and verify service logs + health endpoint.

## ENV Checklist (Mandatory)

Before first production deploy, verify:
- `NODE_ENV=production`
- `PORT` is managed by Render (app already supports `process.env.PORT`)
- `MONGODB_URI` (or equivalent DB URI) is present and valid
- Supabase secrets are present if auth path depends on them
- Any CORS allowed origins are set for production frontend domain
- No `.env` file is committed

If any required env is missing, stop and ask the user for secure values.

## Troubleshooting Rules

- If service crashes on startup, check logs for missing env or DB connection failures.
- If Render shows deploy success but service is unhealthy, verify health endpoint and route prefix.
- If the app fails to boot, confirm `Root Directory` is `senverGoldZen`.
- If port issues appear, confirm code still listens on `process.env.PORT`.

## Response Contract

When performing deployment help, always return:
- the exact Render settings used
- which env vars are required (names only, no secret values)
- post-deploy verification steps
- any blocker and next action

## Additional Reference

For detailed checklist and examples, read [reference.md](reference.md).

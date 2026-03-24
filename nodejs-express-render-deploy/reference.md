# Render Deployment Reference (senverGoldZen)

## Pre-Deploy Validation

Run from backend directory:

```bash
cd senverGoldZen
npm install
npm run type-check
npm run build
```

If `type-check` or `build` fails, fix that before deploy.

## Render Service Configuration

Use these baseline values:

- Service Type: `Web Service`
- Runtime / Language: `Node`
- Root Directory: `senverGoldZen`
- Build Command: `npm install && npm run build`
- Start Command: `npm run start`
- Health Check Path: `/api/v1/health`

## Environment Variables Template

Set in Render dashboard (values come from secure source):

```bash
NODE_ENV=production
MONGODB_URI=<your_mongodb_uri>
SUPABASE_URL=<your_supabase_url>
SUPABASE_ANON_KEY=<your_supabase_anon_or_service_key>
CORS_ORIGIN=<your_frontend_origin>
```

Notes:
- Do not commit real credentials.
- `PORT` is provided by Render automatically.
- Keep variable names aligned with the backend `env` config.

## Post-Deploy Verification

1. Open Render deploy logs and confirm server startup.
2. Verify health endpoint:
   - `GET https://<service>.onrender.com/api/v1/health`
3. Verify base endpoint:
   - `GET https://<service>.onrender.com/`
4. Confirm no repeated crash-restart loop in logs.

## Common Failure Patterns

### 1) Build fails on Render

Potential causes:
- wrong `Root Directory`
- missing lockfile/package metadata consistency
- TypeScript compile error

Checks:
- confirm build command runs locally from `senverGoldZen`
- confirm Render root points to `senverGoldZen`

### 2) Service starts but health check fails

Potential causes:
- wrong health path
- route prefix mismatch
- health controller depends on unavailable third-party auth/service

Checks:
- confirm route is `/api/v1/health`
- inspect `health.controller.ts` dependencies (Supabase/network calls)

### 3) Runtime crash after startup

Potential causes:
- missing required env variables
- database connection failures

Checks:
- inspect startup logs
- verify env var names (not only values)

## Safe Operating Rules

- Never print or log secret values in chat output.
- Share env keys by name only.
- Prefer deterministic commands from `package.json`.

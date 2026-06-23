---
name: "staging-smoke-test"
description: "staging smoke tests pass"
---

# Staging Smoke Test

**Category:** Testing  
**Slug:** `staging-smoke-test`  
**Max Iterations:** 5

## Goal

Staging smoke checklist passes — every critical endpoint and user flow on the staging environment returns a healthy response (`npm run smoke:staging` exits 0).

## Check Command

```bash
npm run smoke:staging
```

## Exit Condition

Smoke test script exits 0 with all checks reporting pass.

## Steps

### Step 1 — Verify the smoke script exists

```bash
node -e "const p=require('./package.json'); console.log(p.scripts?.['smoke:staging'] || 'MISSING')"
```

**If the script exists**, skip to Step 2.

**If the script is missing**, create a minimal one before proceeding:

1. Check if a test runner is available:
   ```bash
   npx playwright --version 2>/dev/null || npx cypress --version 2>/dev/null || echo "none"
   ```
2. If Playwright is available, scaffold `scripts/smoke-staging.ts`:

   ```typescript
   import { chromium } from 'playwright';

   const BASE_URL = process.env.STAGING_URL ?? 'https://staging.example.com';

   async function run() {
     const browser = await chromium.launch();
     const page = await browser.newPage();
     const failures: string[] = [];

     const checks: Array<{ name: string; path: string; expect: (url: string) => Promise<void> }> = [
       {
         name: 'Health endpoint',
         path: '/api/health',
         expect: async (url) => {
           const res = await page.goto(url);
           if (!res || res.status() !== 200) throw new Error(`Expected 200, got ${res?.status()}`);
         },
       },
       {
         name: 'Home page loads',
         path: '/',
         expect: async (url) => {
           await page.goto(url);
           await page.waitForLoadState('networkidle');
         },
       },
     ];

     for (const check of checks) {
       try {
         await check.expect(`${BASE_URL}${check.path}`);
         console.log(`  ✓ ${check.name}`);
       } catch (err) {
         console.error(`  ✗ ${check.name}: ${(err as Error).message}`);
         failures.push(check.name);
       }
     }

     await browser.close();
     if (failures.length > 0) {
       console.error(`\n${failures.length} smoke check(s) failed.`);
       process.exit(1);
     }
     console.log('\nAll smoke checks passed.');
   }

   run();
   ```

3. Add the script to `package.json`:
   ```json
   "smoke:staging": "STAGING_URL=https://staging.example.com npx ts-node scripts/smoke-staging.ts"
   ```
   Replace `https://staging.example.com` with the real staging URL (check `.env.staging`, CI variables, or ask the team).

4. If no browser runner is available, use a plain Node fetch-based script instead:

   ```javascript
   // scripts/smoke-staging.js
   const BASE_URL = process.env.STAGING_URL ?? 'https://staging.example.com';

   const checks = [
     { name: 'Health endpoint', path: '/api/health', expectedStatus: 200 },
     { name: 'Home page',        path: '/',           expectedStatus: 200 },
   ];

   async function run() {
     let failed = 0;
     for (const { name, path, expectedStatus } of checks) {
       try {
         const res = await fetch(`${BASE_URL}${path}`);
         if (res.status !== expectedStatus) throw new Error(`Expected ${expectedStatus}, got ${res.status}`);
         console.log(`  ✓ ${name}`);
       } catch (err) {
         console.error(`  ✗ ${name}: ${err.message}`);
         failed++;
       }
     }
     if (failed > 0) { console.error(`\n${failed} check(s) failed.`); process.exit(1); }
     console.log('\nAll smoke checks passed.');
   }

   run();
   ```

   And in `package.json`:
   ```json
   "smoke:staging": "STAGING_URL=https://staging.example.com node scripts/smoke-staging.js"
   ```

### Step 2 — Confirm staging URL and credentials

Before running, verify the staging environment is reachable:

```bash
curl -fsS "${STAGING_URL:-https://staging.example.com}/api/health" -o /dev/null -w "%{http_code}"
```

- If you get `200` → environment is up, proceed.
- If you get `000` (connection refused / DNS fail) → the environment is down or the URL is wrong. Check `STAGING_URL` in `.env.staging` or CI variables. Do **not** fix application code for an infrastructure outage — report it and stop.
- If you get `401` / `403` → set the required auth token: `export STAGING_TOKEN=<value>` (check the team's secrets manager or ask).

### Step 3 — Run the smoke suite

```bash
npm run smoke:staging 2>&1
```

Record: total checks, passing count, failing count, and the name + error of each failure.

If exit 0 → **goal met, stop**.

### Step 4 — Triage the first failing check

For each failing smoke check, determine the category:

| Failure category | Signal | Action |
|---|---|---|
| Endpoint returns wrong status | `Expected 200, got 404/500` | The route is broken in staging — check recent deploys, fix the route or the smoke URL |
| Page content missing | Element not found / text not present | A UI regression in staging — check the deploy diff, fix or escalate |
| Auth rejected | 401/403 on authenticated route | Token expired or missing — rotate or inject the staging token |
| Timeout | Request took > Ns | Staging environment is slow or the resource is unresponsive — check logs, escalate if infra issue |
| Script error (not app error) | The smoke script itself throws | Fix the script, not the app |

### Step 5 — Apply the minimal fix

- If the failure is an **application bug** visible in staging: identify the responsible file from the deploy diff (`git log --oneline -5`), fix the root cause, deploy to staging, then re-run.
- If the failure is a **smoke script bug**: fix the script in `scripts/smoke-staging.*`.
- If the failure is **infrastructure** (server down, DNS, cert expired): do not attempt a code fix — escalate with a clear description of the symptom and the curl output from Step 2.

### Step 6 — Re-run the check command

```bash
npm run smoke:staging 2>&1
```

- Exit 0 → **goal met, stop**.
- Still failing → next iteration.
- Iteration limit reached (5) → output a summary: each failing check name, the error, what was attempted, and whether it is a code issue or infrastructure issue.

## Environment Variables

| Variable | Purpose | Where to find it |
|---|---|---|
| `STAGING_URL` | Base URL of the staging environment | `.env.staging`, CI secrets, or team wiki |
| `STAGING_TOKEN` | Bearer token for authenticated endpoints | Secrets manager or CI variables |

## Guardrails

- **Never** change smoke checks to always-pass (e.g. swallowing errors) to fake a green result.
- **Never** point the smoke script at production.
- If the staging environment is confirmed down (infrastructure), stop and escalate — do not loop on infra problems.

## Recommended Agents

Claude Code, Cursor, Trae

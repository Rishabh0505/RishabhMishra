# Google Health MCP

[![Tests](https://github.com/stasnowaczyk/google-health-mcp/actions/workflows/test.yml/badge.svg)](https://github.com/stasnowaczyk/google-health-mcp/actions/workflows/test.yml)
[![Glama score](https://glama.ai/mcp/servers/stasnowaczyk/google-health-mcp/badges/score.svg)](https://glama.ai/mcp/servers/stasnowaczyk/google-health-mcp)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/stasnowaczyk/google-health-mcp)
[![npm](https://img.shields.io/npm/v/@stasnowaczyk/google-health-mcp?logo=npm&color=cb3837)](https://www.npmjs.com/package/@stasnowaczyk/google-health-mcp)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Node >= 20](https://img.shields.io/badge/node-%3E%3D20-339933?logo=node.js&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-server-6f42c1)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)

**Ask Claude about your sleep, HRV and workouts, from your phone.**

An unofficial, self-hosted [MCP](https://modelcontextprotocol.io) server that gives Claude read-only access to your **Google Health** data: Fitbit, Pixel Watch and anything else that syncs to the Google Health app. One-click deploy to Cloudflare's free tier.

- 📱 **Works everywhere Claude does.** Remote MCP with OAuth, so it runs in Claude on iOS, Android, web and desktop, not just on one computer.
- 🚀 **One-click deploy.** Your own instance on Cloudflare Workers, free tier, no server to maintain. Or install it in Claude Desktop with one click.
- 🔒 **Private by design.** Read-only scopes, no health data stored, sign-in token encrypted, only your Google account allowed in.
- 🔄 **Built on the new Google Health API.** The legacy Fitbit Web API was switched off in November 2026; this uses its successor.
- 🧠 **Answers, not raw dumps.** 20 tools covering sleep, HRV, heart rate, SpO₂, temperature, body, nutrition, ECG, GPS routes and more, returning compact summaries (sleep stages, HRV baselines, zones), so Claude stays fast and accurate.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/stasnowaczyk/google-health-mcp)

<p align="center"><img src="docs/demo.svg" alt="Animated demo: Claude answers &quot;How was my week?&quot; in plain text, using sleep, HRV, resting heart rate and steps from Google Health" width="640"></p>

> 🇵🇱 Instrukcja po polsku: [docs/SETUP.pl.md](docs/SETUP.pl.md)

Ask Claude things like:

- "How did I sleep last night? Am I recovered enough for a hard workout?"
- "Show my HRV and resting heart rate for the last 2 weeks."
- "How many Active Zone Minutes did I get in November?"
- "Plot my heart rate during yesterday's run in 5-minute windows."

**Contents:** [Architecture](#architecture) · [Tools](#tools) · [Remote vs local](#two-ways-to-run-it) · [Setup](#step-1-google-cloud-needed-for-both) · [Troubleshooting](#troubleshooting) · [Privacy](#privacy-and-security) · [Development](#development)

## Architecture

<p align="center"><img src="docs/architecture.svg" alt="Architecture: Claude calls your Cloudflare Worker over MCP; the Worker stores encrypted grants in Workers KV, signs in once with Google OAuth and reads the Google Health API, which receives data synced from your Fitbit or Pixel Watch. Optional local mode runs a Node.js server for Claude Desktop with tokens in the macOS Keychain." width="100%"></p>

Both modes share one runtime-agnostic core (`src/core`: API client, tool definitions, formatting). Only the transport and token storage differ.

<details>
<summary><b>Request flow</b>: connecting once, then every question</summary>

```mermaid
sequenceDiagram
    autonumber
    actor you as You
    participant claude as Claude
    participant worker as Worker
    participant oauth as Google OAuth
    participant api as Google Health API

    Note over you,oauth: Once, when you add the connector
    claude->>worker: Register client, open /authorize
    worker->>you: Approval page
    you->>oauth: Sign in, grant read-only scopes
    oauth->>worker: /callback with authorization code
    worker->>oauth: Exchange code for refresh token
    worker->>worker: Check ALLOWED_EMAILS, store encrypted grant in KV
    worker->>claude: MCP access token

    Note over claude,api: Every question
    claude->>worker: tools/call health_sleep (bearer token)
    worker->>oauth: Refresh token → 1 h access token (cached)
    worker->>api: GET dataTypes/sleep/dataPoints
    api->>worker: Raw JSON
    worker->>claude: Compact summary
```

</details>

| Path | Role |
|---|---|
| `src/core/` | Google Health API client (retries, error hints), 19 MCP tools, response formatting, date handling |
| `src/remote/` | Cloudflare Worker: OAuth provider, Google sign-in handler, streamable HTTP MCP endpoint |
| `src/local/` | Claude Desktop stdio server, setup wizard, macOS Keychain storage; `cli.js` is the npm/npx entry point |
| `health` | Wrapper script for the local mode from a clone (`./health setup`, `status`, `logout`) |
| `server.json` | Listing for the official [MCP Registry](https://registry.modelcontextprotocol.io) |

## Tools

| Tool | What it returns |
|---|---|
| `health_daily_overview` | One-call recovery snapshot: sleep, HRV and resting HR (with 7-day baseline), SpO2, breathing rate, steps, Active Zone Minutes |
| `health_readiness` | Training call for today (train hard, easy or rest) from HRV and resting HR against your 28-day baseline and last night's sleep, with reasons |
| `health_sleep` | Bed/wake times, time asleep, efficiency, light/deep/REM minutes and %, awakenings, optional stage timeline |
| `health_hrv` | Nightly HRV (RMSSD), deep-sleep RMSSD, non-REM heart rate |
| `health_resting_heart_rate` | Daily resting heart rate |
| `health_spo2_and_breathing` | Nightly SpO2 (avg/low/high) and breathing rate |
| `health_activity` | Steps, distance, floors, elevation gain, Active Zone Minutes, active minutes by intensity, sedentary time, active and total calories |
| `health_heart_rate_zones` | Minutes per day in fat-burn / cardio / peak zones |
| `health_heart_rate_intraday` | Heart rate through a day in fixed windows (avg/min/max) |
| `health_workouts` | Exercise sessions: type, duration, distance, avg HR, pace, HR zones, cadence |
| `health_vo2max` | Cardio fitness score (VO2 max) with fitness level, individual readings and per-run VO2 max |
| `health_workout_route` | GPS route of a workout: start/end, distance, elevation gain, map bounds and track points |
| `health_body` | Weight, body fat %, height and BMI (smart scale or logged values) |
| `health_temperature` | Nightly skin temperature variation from your baseline, core body temperature readings |
| `health_nutrition_and_hydration` | Logged food and water: daily calories, macros and water, optionally each meal |
| `health_blood_glucose` | Blood glucose readings (mg/dL and mmol/L) with meal timing |
| `health_heart_rhythm` | ECG results and irregular rhythm notifications (device-reported, not a diagnosis) |
| `health_mindfulness` | Mindfulness and meditation sessions |
| `health_raw_data` | Advanced: raw records of any of 36 Google Health data types, for anything the tools above do not cover |
| `health_connection_status` | Connection check |

**Ready-made prompts.** Pick *Daily check-in* or *Weekly review* from Claude's prompt menu (the + button, under this connector) for a morning readiness check or a 7-day review in one click.

Tools return only what your device and apps record: a Fitbit without an ECG sensor returns no ECG data, weight appears only if you use a scale or log it, and so on.

All dates are `YYYY-MM-DD`; a night of sleep belongs to the morning you woke up.

## Two ways to run it

| | **Remote** (recommended) | **Local** |
|---|---|---|
| Works in | Claude web, **mobile**, desktop, Projects | Claude Desktop on your Mac |
| Runs on | Your own free Cloudflare Worker | Your Mac |
| Tokens stored | Encrypted in your Worker's KV | macOS Keychain |
| Setup | ~20 min, no terminal needed | ~10 min, one-click extension or one terminal command |

Each person deploys **their own** instance with **their own** Google Cloud app, so your health data only ever flows Google → your server → Claude.

---

## Step 1: Google Cloud (needed for both)

The legacy Fitbit Web API was shut down in 2026; this server uses the [Google Health API](https://developers.google.com/health). Everything below is free.

1. **Phone:** make sure the Fitbit / Google Health app is signed in with your Google account.
2. **Create a project:** <https://console.cloud.google.com/projectcreate> (name it e.g. `Google Health MCP`).
3. **Enable the API:** <https://console.cloud.google.com/apis/library/health.googleapis.com> → *Enable*.
4. **Consent screen:** <https://console.cloud.google.com/auth/overview> → *Get started*. App name `Health MCP for Google Health` (Google does not allow app names that start with its product names), your email, audience **External**.
5. **Test user:** <https://console.cloud.google.com/auth/audience> → *Test users* → add your Gmail.
6. **Scopes:** <https://console.cloud.google.com/auth/scopes> → *Add or remove scopes* → filter "Google Health API" → tick
   all eight read-only scopes: `googlehealth.sleep.readonly`, `googlehealth.activity_and_fitness.readonly`, `googlehealth.health_metrics_and_measurements.readonly`, `googlehealth.nutrition.readonly`, `googlehealth.ecg.readonly`, `googlehealth.irn.readonly`, `googlehealth.mindfulness.readonly`, `googlehealth.location.readonly` → *Update* → *Save*.
7. **OAuth client:** <https://console.cloud.google.com/auth/clients/create> → type **Web application** → under *Authorized redirect URIs* add:
   - local: `http://localhost:8765/oauth/callback`
   - remote: `https://<your-worker>.workers.dev/callback` (add it after Step 2A, when you know the URL)

   Click *Create* and **download the JSON** (it contains the Client ID and Client Secret).

**Avoid re-login every 7 days.** While the app is in *Testing*, Google expires sign-ins after 7 days. To stop that, publish it: on the *Branding* page set the homepage to this repository's URL (or your fork) and the privacy policy to [`PRIVACY.md`](PRIVACY.md), then *Audience* → **Publish app**. No Google verification is needed for personal use (under 100 users); you will see a "Google hasn't verified this app" screen once, click *Advanced → Go to …*.

## Step 2A: Remote (Cloudflare Workers)

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/stasnowaczyk/google-health-mcp)

1. Click the button, sign in to (or create) a free Cloudflare account and connect GitHub. It forks this repo, creates the KV namespace and asks for two secrets: `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` (from the JSON).
2. Note your Worker URL, e.g. `https://google-health-mcp.yourname.workers.dev`. Add `https://…workers.dev/callback` as a redirect URI in your Google OAuth client (Step 1.7).
3. Recommended: in the Worker's *Settings → Variables and Secrets*, add a secret `ALLOWED_EMAILS` with your Gmail (only that account can sign in), and set the variable `TIME_ZONE` to your [IANA time zone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) (default `Europe/Warsaw`).
4. In Claude: **Settings → Connectors → Add custom connector**, name `Google Health`, URL `https://…workers.dev/mcp`. Click *Connect*, approve, sign in with Google and tick every permission.

The connector now works in Claude on the web, iOS, Android and desktop.

<details><summary>Deploy from the command line instead</summary>

```bash
git clone https://github.com/stasnowaczyk/google-health-mcp && cd google-health-mcp
npm install
npx wrangler login
npx wrangler secret put GOOGLE_CLIENT_ID
npx wrangler secret put GOOGLE_CLIENT_SECRET
npm run deploy
```
</details>

## Step 2B: Local (Claude Desktop on macOS)

**One click (easiest):** download [`google-health-mcp.mcpb`](https://github.com/stasnowaczyk/google-health-mcp/releases/latest/download/google-health-mcp.mcpb) and double-click it. Claude Desktop opens an install screen: paste the Client ID and Client Secret from the JSON (Step 1.7) and click *Install*. The first time you ask about your health data, a Google sign-in page opens in your browser: sign in, tick every permission, then ask again. No terminal or Node.js install needed.

**Or from the terminal.** Needs Node.js 20+. No clone needed:

```bash
npx -y @stasnowaczyk/google-health-mcp setup ~/Downloads/client_secret_*.json
```

A browser opens: sign in, tick every permission. The script stores tokens in the macOS Keychain and registers the server in Claude Desktop. Quit Claude Desktop (⌘Q) and reopen it.

Run the same command with `status` to check the connection, `setup` to sign in again, or `logout` to revoke access. Working from a clone instead? `./health setup | status | logout` does the same.

## Troubleshooting

| Problem | Fix |
|---|---|
| "access expired or was revoked" | Remote: disconnect and reconnect the connector. Local: run `setup` again. Happens every 7 days until you publish the Google app. |
| "not linked to Google Health" | Sign in to the Fitbit / Google Health phone app with the same Google account. |
| `redirect_uri_mismatch` | The redirect URI in Google Cloud must match exactly (Step 1.7). A newly added URI can take 5+ minutes to start working: wait and retry. |
| Deploy fails: no `workers.dev` subdomain | New Cloudflare accounts have none yet. In the dashboard, *Workers & Pages → Create → Start with Hello World → Deploy* once (this assigns one), then delete that worker and deploy again. |
| Google says "Your app requires verification" after publishing | Expected for health scopes. Do **not** submit for review and do **not** upload a logo (that forces verification). Personal use works as is. |
| Missing today's data | Sync your device in the phone app. |
| "Access denied" (remote) | Your Gmail is not in `ALLOWED_EMAILS`. |

## Privacy and security

- Read-only Google scopes; the server never writes to your account.
- Remote: your Google refresh token is stored only inside the OAuth grant, encrypted with a key derived from the token Claude holds; the Worker caches short-lived access tokens in memory only. The consent page is CSRF-protected and bound to your browser.
- Local: client secret and tokens live in the macOS Keychain.
- No analytics, no third parties. See [PRIVACY.md](PRIVACY.md).

## Development

```bash
npm install
npm test            # unit tests
npm run dev         # remote server on http://localhost:8788 (put secrets in .dev.vars)
npm start           # local stdio server
```

Code layout: `src/core` (Google Health API client, formatting, MCP tools; runtime-agnostic), `src/local` (stdio server, Keychain, setup wizard), `src/remote` (Cloudflare Worker, OAuth).

**Releasing:** fully automated with [release-please](https://github.com/googleapis/release-please). PR titles follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:` = minor, `fix:` = patch, `feat!:` = major; `docs:`, `chore:`, `ci:` do not release). After each merge to `main` a bot keeps a `chore: release X.Y.Z` PR up to date with the version bump and CHANGELOG. Merging it publishes everything: GitHub release with `google-health-mcp.mcpb`, npm (trusted publishing, with provenance), the MCP Registry and the maintainer's Cloudflare Worker (smoke test and automatic rollback). In a fork, deploy your Worker with `npm run deploy`.

## License

MIT, provided as is with no warranty (see [LICENSE](LICENSE)).

**Disclaimer.** This is an independent, unofficial project. It is not affiliated with, endorsed by or sponsored by Google, Fitbit or Anthropic. Google, Google Health, Fitbit and Pixel are trademarks of Google LLC; Claude is a trademark of Anthropic. The names are used only to describe what the software works with.

It is **not a medical device** and gives no medical advice. When you deploy it, you create your own Google Cloud app and are responsible for following the [Google Health API Developer Terms](https://developers.google.com/health/policies/health-api-developer-terms-and-conditions) and [User Data Policy](https://developers.google.com/health/policies/health-api-developer-user-data-policy). It is designed for reading your own data; do not use it to collect other people's data, for research, or in a clinical setting. `src/remote/workers-oauth-utils.ts` is adapted from [Cloudflare's MCP demos](https://github.com/cloudflare/ai) (MIT).

# Bali Tech Pass — DevFest Bali 2026 Starter Kit

Reference starter repository for the DevFest Bali 2026 session:
**"Specs in Docs, QA in Sheets, Code in Git: Bridging the Gap with Workspace MCP & Antigravity 2.0"**.

## Prerequisites

- **Node.js `22.18+`** (runs TypeScript natively via `node --test`—zero `npm install` and zero outbound network needed inside the Terminal Sandbox)
- **Google Antigravity 2.0** (Antigravity App or `agy` CLI)
- A personal Google account *(use a dedicated spare personal `@gmail.com` for workshops/demos—no Google Cloud Billing required under Google Workspace MCP's free Standard Tier)*

## Quick Start (Local Codebase)

```bash
npm test
```

Baseline `main` supports only `EARLYBIRD` (10% off) with 3 passing unit tests (`<100ms`). The live workflow implements `STUDENT_BALI` and `COMMUNITY_GROUP` from a live Google Doc PRD and verifies every case against a Google Sheets QA Matrix.

### Recreate the Demo Google Doc & Sheet (~1 min)
- **PRD Google Doc:** Create a Google Doc titled `PRD: DevFest Bali Student & Community Group Promo` and paste [`fixtures/prd-google-doc.md`](fixtures/prd-google-doc.md).
- **QA Google Sheet:** Create a Google Sheet titled `QA Matrix: Promo Engine v2` and import [`fixtures/qa-matrix.csv`](fixtures/qa-matrix.csv) (**File → Import → Upload**, replace current sheet).

### Run the Reusable Team Playbook (`/spec-to-ship`)
Open this repo in Antigravity App (with **Request Review** preset) and invoke the committed skill [`.agents/skills/spec-to-ship/SKILL.md`](.agents/skills/spec-to-ship/SKILL.md):
```text
/spec-to-ship PRD documentId=<PRD_DOCUMENT_ID> QA spreadsheetId=<QA_SPREADSHEET_ID>
```

## Connect Official Google Workspace MCP Servers (~2 min, Personal Mode)

1. Open Google Cloud's 1-page **Personal mode onboarding** signed into your sandbox Google account:
   ```text
   https://console.cloud.google.com/auth/overview/personal?apis=ws,wsmcp,tasksmcp&clientType=web&isAgent=true
   ```
2. Leave **Create a new project** selected, verify **Web application** and **"Use this client for an AI-powered agent"** are checked, and add Authorized Redirect URI:
   ```text
   https://antigravity.google/oauth-callback
   ```
3. Copy `mcp_config.example.json` to `~/.gemini/config/mcp_config.json` and fill in your `clientId` and `clientSecret` *(never commit real credentials or downloaded `client_secret_*.json` files!)*.
4. In Antigravity App (**Plugins → Installed → MCP Servers**, Software Engineering layout), authenticate both servers using **least-privilege granular consent** *(all permission checkboxes start unchecked by default)*:
   - **`gws-docs`**: check **only** `See all your Google Docs documents` (read-only).
   - **`gws-sheets`**: check `See, edit, create, and delete all your Google Sheets spreadsheets`.

## Security Guardrails Included

- **Host vs. Shell Trust Boundary (Remote Workspace MCP):** OAuth tokens stay inside Antigravity's trusted host (`HIDDEN` from shell commands inside the Terminal Sandbox), while the sandbox stays offline (`HTTP 403` on unapproved domains).
- **Least-Privilege Docs Access:** Read-only OAuth scope + `"enabledTools": ["read_doc"]` + `PreToolUse` hook denial of `gws-docs/update_doc`.
- **Dual-Layer Human-in-the-Loop (HITL):** Under Antigravity's **Request Review** preset, mutating Google Sheets triggers both Antigravity's local `Ask` prompt and Google Workspace's server-side **MCP Form Elicitation**.
- **Team-Portable Fail-Closed `PreToolUse` Hook:** `.agents/hooks.json` runs `node ./scripts/secret-guard.mjs` (relative to `.agents/`) and traps errors to exit `0` with `{"decision":"deny"}`, blocking `.env*`, `internal-partner-rates.json`, and credential files across both agent file tools and shell commands.

> **Production / Team Hardening Note:** Personal mode restricts OAuth sign-in to the single creating personal Google Account. For multi-user engineering teams, graduate to **Manual / Workspace Internal** GCP setup with strictly enabled APIs (`docs`, `docsmcp`, `sheets`, `sheetsmcp`), Google Workspace Admin policies, and Cloud Model Armor.

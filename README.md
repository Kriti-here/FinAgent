# FinAgent

**GST input tax credit reconciliation with a bounded, human-approved agent.**

FinAgent reconciles a client's Purchase Register against GSTR-2B, scores every mismatch by risk, and helps a chartered accountant chase the riskiest ones: it investigates, drafts the supplier follow-up, waits for evidence, and asks the CA to sign off. The agent proposes. Humans approve every send and every sign-off.

| | |
|---|---|
| Live demo | https://finagent-demo.onrender.com/ (free hosting: the first load can take about a minute) |
| Video | https://youtu.be/-6n_JNX068A |
| Pitch deck | https://drive.google.com/file/d/14dmGMkcpaftoVtlR9rguQnxU5eUWFf3G/view?usp=drive_link |
| Event | Homingo Hack Days, Agents track |
| Team | Abhinav Tiwary and Kriti Kumari |

## The problem

CA firms reconcile each client's Purchase Register against GSTR-2B every month, across many client GSTINs. Invoices claimed as ITC that the supplier never filed are found late or missed, supplier follow-ups are drafted by hand, and closing an exception needs proof of what changed and who approved it.

## What it does

1. **Reconcile.** Purchase Register and GSTR-2B rows are joined by recipient, vendor and invoice, then classified (clean, timing difference, missing in 2B, amount mismatch, missing in register, duplicate claim) and risk-scored (critical, high, medium, low).
2. **Investigate.** For a risky invoice, a bounded agent checks statement coverage, compares the rows, reviews vendor history and prior periods, and proposes a next step.
3. **Approve and follow up.** The CA approves the exact first email and one reminder. A supplier reply, new evidence or a withdrawal cancels the reminder.
4. **Verify and sign off.** When corrected evidence arrives, the invoice is re-matched. The CA signs the evidence version they reviewed, and a signed close pack keeps the rows, the history and the decisions.

Gemini writes the draft wording and explanations in English and Hindi. **The backend renders every amount from the record, so the model cannot invent a number.** Any figure it writes on its own is rejected and the draft falls back to a rule-based template. Each draft shows which one produced it.

## Demo scenario

The judge scenario shows why the agent keeps a human in the loop:

1. A purchase invoice (about ₹74,000 ITC) is missing from the supplier's GSTR-2B.
2. The agent investigates and proposes outreach. The CA approves the email and one reminder.
3. The supplier replies "we fixed it". The agent does **not** trust the reply: an unchanged statement still lacks the invoice, so the case stays open and the reminder is cancelled.
4. A corrected statement arrives. The invoice matches, and the CA compares the old and new evidence and signs off on that exact evidence version.
5. The signed close pack (PDF or JSON) records every row, event and decision.

## Quick start (judges)

Requires Node.js 24, Python 3.12 and SQLite 3.39 or later.

```sh
git clone https://github.com/Kriti-here/FinAgent.git
cd FinAgent
npm ci
python -m pip install -r pipeline/requirements.txt
npm run build
npm run demo:agent
```

Open the printed `http://127.0.0.1:<port>/#/close` URL. No login or token is needed: the demo runs in open mode with a synthetic workspace, a simulated mailbox, and a **Reset demo** button. Add `GEMINI_API_KEY` to `.env.local` to see live Gemini steps and drafts; without it, each step is labelled as rule-based.

## How the agent works

```
Gemini picks one read-only tool per step (max 5 steps, 30 s total, 8 s per step)
   get_case_summary, inspect_statement, compare_invoice, get_vendor_history,
   get_prior_period_status, inspect_outreach  ->  propose_next_action
```

- **Read-only and proposal-only.** The agent cannot send mail, sign off, close or edit a case. Unknown, multiple, zero or malformed tool calls fall back to a rule-based planner.
- **Every step is recorded** with its tool, arguments, summary and source (`gemini`, `scripted` or `rules`), and shown in the invoice view and the signed close pack.
- **Sign-off is bound to an evidence version.** If the evidence changes, the approval is rejected (HTTP 409) and the CA reviews the new version.
- **No duplicate sends.** If the backend restarts during a send, the delivery is held for manual review and never retried blindly.
- **Tenant isolation.** One firm cannot read or write another firm's cases, imports or packs, even for identical invoice numbers.

## What is real and what is simulated

| Area | Status |
|---|---|
| Reconciliation, risk scoring, imports, cases, close packs | Real, tested |
| Gemini tool-calling loop and grounded drafts | Verified live on synthetic data with `gemini-3.5-flash-lite`; falls back to rules and templates if the provider fails |
| BigQuery views | Verified read-only against `decisionforge-501312.gst_notices` (485 purchase rows, 453 GSTR-2B rows, 505 reconciled rows) |
| Demo planner (`npm run demo:agent`, recorded video) | **Scripted** |
| Mailbox in open mode | **Simulated.** Gmail code exists but live delivery and reply polling are **unverified** |
| Data | **Synthetic only** in the public demo. Do not upload real client records |
| MCP | Not used |
| Benchmark timings (`data/benchmark_results.csv`) | Checked-in figures, **not independently verified** |
| Hosting | The agent workflow needs a writable Node + Python server. A Vercel-style serverless deployment serves the read-only screens only |

## Evidence

- **Tests:** 82 Node and 76 Python tests, plus browser, demo and pilot suites, run in GitHub Actions (`npm run lint`, `typecheck`, `build`, `npm test`, `test:browser`, `test:demo`, `test:pilot`).
- **Scorer parity:** the BigQuery views and the Python scorer agree on all 505 reconciled rows (241 clean, 172 timing, 47 missing in 2B, 20 amount mismatch, 20 missing in register, 5 duplicate).
- **Failure cases covered:** supplier reply, silence followed by one reminder, restart mid-send, withdrawal during preflight, stale approval, wrong-period statement, cross-firm access, hostile tool calls, and ungrounded amounts in AI text.
- **Mutation checks:** removing the tool allow-list or the step cap makes the suite fail.

Details: [docs/AGENT_EVALUATION.md](docs/AGENT_EVALUATION.md) and [docs/DECISIONS.md](docs/DECISIONS.md).

## Architecture

```
React + Vite UI (landing page, /docs, close board, invoice case view)
        |
Express API  (auth, tenant scoping, case + outreach + import workers)
        |
Python scorer + SQLite (imports, cases, reviews)      Gemini API (planner, drafts)
        |
BigQuery views (reconciliation, risk ranking, vendor summary; read-only)
```

Stack: React, Vite, Tailwind, Express, Python, SQLite, BigQuery, Gemini API, Docker/Render.

## Run it your way

| Mode | How |
|---|---|
| Judge demo (open mode) | `npm run build && npm run demo:agent` |
| Development | `npm run server` and `npm run dev`, then open `http://localhost:3000` |
| Production-style | `AUTH_MODE=token` (the default) with firm tokens in `ACCESS_USERS_JSON`; see [docs/OPERATIONS.md](docs/OPERATIONS.md) |
| Hosted demo | Docker image (`Dockerfile`, `render.yaml`) with `AUTH_MODE=open` |

Key variables (full list in `.env.example` and [docs/OPERATIONS.md](docs/OPERATIONS.md)):

| Variable | Use |
|---|---|
| `AUTH_MODE` | `token` by default. `open` is for synthetic public demos only and requires `ACCESS_USERS_JSON` to be empty |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Gemini key (sent as `x-goog-api-key`) and optional model override |
| `BIGQUERY_PROJECT_ID`, `BIGQUERY_DATASET`, `BIGQUERY_CREDENTIALS` | BigQuery source. If the project is unset, every screen serves seeded local data |
| `DECISIONFORGE_*` | Data directories, tenant and intake settings. The old prefix is kept so existing setups keep working |

## Repository layout

```
src/         React app (landing, docs, workspace, pages)
server/      Express app, auth, cases, outreach, imports, close packs
pipeline/    Python scorer, ingestion, BigQuery SQL, AI service
scripts/     demo, provider check, backup/restore, offboarding, view migration
tests/       Node tests and browser tests
docs/        evaluation, decisions, operations guide, design
data/        synthetic purchase registers and GSTR-2B files (500, 5,000, 50,000 rows)
```

## Project history

FinAgent was first built as DecisionForge, a Gen AI hackathon project covering reconciliation, risk scoring, imports, BigQuery views and grounded Gemini explanations. The rename and the agent layer came later.
- **Baseline before the Homingo event:** commit `02b2b4200e7380dccb0f32bcdd88f7d6bae08665`.
- **Built during Homingo Hack Days:** the case investigation agent and its multi-step loop, approved supplier outreach with reminders, evidence versions and CA sign-off, the firm close board, signed close packs (PDF and JSON), client upload links, firm memory, import-exception review, backup/restore/offboarding tools, open demo mode, and the FinAgent landing page and Documentation Centre.
- Earlier history: https://github.com/abhinavtiwary15/Decisionforge

## Limitations and next steps

- Live Gmail delivery is unverified; the demo mailbox is simulated.
- Login is a bearer-token layer. Firebase or SSO is planned to replace it in `server/access.js`.
- GSTR-3B tie-out, amendments (B2BA, CDNR) and the 180-day reversal rule are not implemented.
- No CA pilot has been run, so time savings are unmeasured.

## License

[MIT](LICENSE). Font and icon packages keep their own licenses (SIL OFL, Apache-2.0, ISC and MIT). `gsap` ships under its own "standard no charge" license; review it before commercial redistribution.

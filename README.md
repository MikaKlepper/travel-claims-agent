# Travel Claims Agent

Travel Claims Agent is a demonstration of how an AI agent and a human claims team can share a travel insurance queue. The agent reviews claims against policy wording, records its recommendation and the evidence it used, and hands cases that need review to a claims handler. The app uses sample claims and simulated payouts.

## What you can do

- **Process claims.** Start a dispatch from the dashboard to review queued claims in parallel. Each claim receives an approval, decline, or referral, along with a reason and the policy section the agent relied on.
- **Review decisions.** Open a claim to inspect the agent's steps, the sources it consulted, and the payout calculation. Authorized handlers can sign off on payouts above the approval limit or send the decision back with a note.
- **Ask the Copilot.** Look up claims and policies, check the status of a dispatch, or start an evaluation from the dashboard sidebar. Payout sign-off requires explicit confirmation.
- **Evaluate changes.** Compare decisions and payouts against labeled examples, track model cost and run time, and review proposed configuration changes before they take effect.

## How it fits together

| Component | Role |
| --- | --- |
| [Dashboard](dashboard/) | React and TypeScript interface for the queue, claim details, evaluations, and Copilot. |
| [Backend](backend/) | FastAPI service for claim records, permissions, payout calculations, and approval rules. |
| [Agents](agent/) | LangGraph workflows for claim review and the handler Copilot, with models accessed through OpenRouter. |
| [Context](context/) | Read-only MCP service for policy wording, the claims manual, and reference data. |
| [Runtime](runtime/) | Optional AWS AgentCore entry points for the agents. |

## Run locally

Use Python 3.12 with `uv`, Node.js 26, a Supabase project for Postgres and Auth, and an OpenRouter API key.

```bash
uv sync
npm install
```

Create a local `.env` file with these settings:

| Variable | Value |
| --- | --- |
| `DATABASE_URL` | Supabase Postgres session pooler connection string. |
| `VITE_SUPABASE_URL` | Supabase project URL. |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase publishable key. |
| `OPENROUTER_API_KEY` | OpenRouter API key for model calls. |
| `UNDERCOVER_API_KEY` | Random shared key of at least 32 characters for the backend and agent. |

Create a Supabase Auth user with an email listed in [the sample handlers](data/handlers.json) and set a password for that user. Then run the following against a development database. The seed command resets the app's tables and loads the sample data.

```bash
npm run seed
npm run dev
```

Open [the local dashboard](http://localhost:5173), sign in, and start a dispatch from the queue. Open a claim to follow the agent's work and review the decision.

## Checks

Run `npm run check` for the Python, TypeScript, and browser checks.

## Credits

The starting implementation is based on [Ed Donner's UnderCover project](https://github.com/ed-donner/undercover).

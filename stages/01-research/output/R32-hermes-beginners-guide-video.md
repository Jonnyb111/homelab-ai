# R32: Video "The Ultimate Beginner's Guide to Hermes Agent" (Metics Media)
Researched: 2026-12-02 · Status: current · Provenance: second-hand (YouTube auto-captions of [XNcKUSL1CTE](https://www.youtube.com/watch?v=XNcKUSL1CTE), uploaded 2026-10-08, 1 h 43 min; presenter's setup and claims, **not verified by us**; the hosting and model-portal links in it are sponsored/affiliate)

## The presenter's setup (differs from ours)
- Hosting: a rented VPS (Hostinger, a one-click Hermes Docker template with a web login).
- Models: Nous Portal (a 200+-model gateway, credits). DeepSeek V4 Flash as the cheap default; Opus/Fable-class models for hard jobs.
- **Ours (M13):** our own box with local vLLM; Claude only through the gate. The principles below still apply.

## Claims and tips worth keeping (timestamps are approximate)
| # | Point | Where |
|---|---|---|
| 1 | The agent's machine must be **always awake**, **separate from your personal stuff** (no photos, passwords or bank logins), and **reachable** | 4–5 min |
| 2 | **Claude subscriptions:** "Anthropic's terms keep those plans to its own apps", so Hermes should use pay-per-use API access instead (presenter's reading; check Anthropic's terms) | 17 min |
| 3 | **Telegram:** set up by QR code; your Telegram ID goes on the allowlist; **bot chats are not end-to-end encrypted** (no passwords or banking details); `/sethome` picks where cron results go | 18–23 min |
| 4 | One memory, **many separate threads**; `/handoff <platform>` moves a thread; `/new` per topic **saves tokens** (each message resends the whole context) | 22–24 min |
| 5 | Troubleshooting order: **1) credits/rate limits, 2) gateway status/restart, 3) logs filtered to errors** | 24–25 min |
| 6 | **Hermes Desktop → Settings → Gateways → Remote gateway:** the dashboard URL plus username/password sign-in; skip the local provider setup, or you create a second agent | 26–29 min |
| 7 | Dangerous actions (deleting, risky commands) ask first; explicit user instructions don't. **Progressive trust**: start small, widen later | 32–34 min |
| 8 | Give the agent **its own accounts** (e.g. a separate Google account) and share only chosen folders into them. Hand over in this order: **read/organize → draft → send (last, if ever)**. The rule for scheduled jobs: "draft, never send" | 34–48 min |
| 9 | Google Workspace setup needs a Google Cloud project, the APIs enabled, an OAuth consent screen (External, you as a test user) and a desktop OAuth client JSON. It's the most tedious step; the `clarify` tool glitched in the recording | 35–44 min |
| 10 | Memory = `memory.md` (the agent's notes) + `user.md` (you), kept short because they're sent with every message. Keep an **index file** and point the memory to it | 50–57 min |
| 11 | Skills = recipes; the agent writes and updates its own (marked "learned"). `/learn` turns a PDF or page into a skill. The **Skills Hub** is third-party, so read a skill before trusting it | 57–61 min |
| 12 | `soul.md` = permanent personality; `/personality` = temporary | 61–63 min |
| 13 | **Cron jobs:** create them **paused**, read them, then resume. Use a real-world marker (e.g. an email label) so re-runs don't double-count. Simple jobs become **deterministic scripts** (no model calls) | 64–70 min |
| 14 | A job remembers its model; **an unpinned job refuses to run** after the default model changes, so pin each job's model | 75–76 min |
| 15 | **Fallback chain** (flagship → another vendor → cheap), set from chat or the model settings. `/moa` (mixture of agents) queries several models: costly, for big decisions only | 76–83 min |
| 16 | "Hermes feels **dramatically better on a flagship model**"; if underwhelmed, try a stronger model or more effort before blaming the tool | 72–73 min |
| 17 | Subagents for parallel work; **profiles** = standing teammates, each with its own memory, skills and model | 85–89 min |
| 18 | **Kanban plugin** (off by default): cards are split into steps and assigned by job description; columns Triage → To-do → Ready → Running → Blocked → Review → Done. Create cards from Telegram (`/kanban create "title" --assignee default`) to get notifications. Blocked cards need a **scheduled checker job** | 90–101 min |
| 19 | The dashboard has **backups** (create before big changes; restore from a file). **The desktop app and the backend update separately** | 101–102 min |

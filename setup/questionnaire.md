# Questionnaire (owner input)

## Answered (2026-11-27)
| # | Question | Answer | Recorded in |
|---|---|---|---|
| 1 | Model correction | Investigate **re-training MoE weights under self-review**; **local-only** training | owner-profile, M07, D-006 |
| 2 | Budget | **≤ $3,000 main purchase**, pay over time; small extras OK | owner-profile, M08, D-008 |
| 3 | Architecture | **Claude** front end for interaction; sub-model and long actions local | M06, D-007 |
| 4 | Use | Tool calling + coding; Q&A, building, second brain, custom "Jarvis" | M06 |
| 5 | Noise/placement | Not a constraint (3D-printed enclosures) | owner-profile |
| 6 | Network | Wi-Fi 7 router, spare routers (maybe Ubiquiti), can hardwire | owner-profile, M06 |
| 7 | OS | Undecided; Linux or dual-boot fine | — |
| 9 | Laptop | Legion Pro 5i Gen 8, i9-13900HX, RTX 4070 8 GB, **32 GB / 1 drive** | owner-profile |
| 10 | "INTEL #1" | Stray text copy | — |
| — | WiCi | Interested in the wireless approach to Spark-class inference | M03, R09 |

## Answered 2026-11-28 (system requirements)
Brain role, privacy/governance, agent jobs, uptime, concurrency, brain size, home stack, running budget, hardware phasing, remote access, backups/NAS: see `_config/requirements.md`.

## Open
1. **Desktop specs** (deferred: desktop is down). CPU, RAM size + type, motherboard, free M.2 slots, PSU watts, RTX 3060 12 GB or 8 GB.
2. **Credit and financing preference:** store card with 12-month 0% (deferred interest), or Affirm with a fixed APR?
3. **Which recurring tasks** should the first retrained "specialist" model learn (M07)? A list of 3–5 job types defines the eval set.
4. **Using Claude as a labeler/critic for training data:** acceptable to you, subject to Anthropic's terms (R12)? Or keep review purely local?
5. **Using Claude to edit the local model's weights (M10):** check Anthropic's usage policy/commercial terms for this use. OK to proceed once confirmed?
6. **Google Fiber plan tier** (1 Gig, 2 Gig, 5/8 Gig) and **what is plugged into the Fiber Jack today** (a Google router/Network Box, or nothing). Decides whether the BE800 replaces it or sits behind it in bridge mode (R30, D-026).
7. **Raspberry Pi model** (printed on the board: "Model B+" or "Pi 2 Model B") and whether you have a microSD card + micro-USB supply for it.
8. **Phone chat app for Hermes** (R31): Signal (end-to-end encrypted; the bot needs its own phone number), Telegram (easiest; Telegram's servers see bot chats), or Discord/Matrix?
9. **Claude billing for `ask-claude`:** an API key with a monthly cap (pay per use, counts toward REQ-10), or only Claude Code under your subscription, used by you (route B)?
10. **Desktop sudo allowlist** for the `agent` account (M13): which admin jobs should the agent be allowed to do there (restart its model service, install updates, reboot)?
11. **First 3–5 jobs for Hermes** (also seeds Q3): e.g. code projects, research digests, home control, the shorts pipeline, file/NAS chores.
12. **Even G2 app:** what should it do live (conversation prompts, transcription, translation, notes)? Does your current build get microphone audio from the glasses or the phone, and does it run through the Even app's web view? Want it on the box's local speech-to-text + model (R33)?

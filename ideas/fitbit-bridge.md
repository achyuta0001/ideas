# Fitbit Bridge — Fitbit data in Claude, so Claude plans the day

Google's own coach sees the band and nothing else. Claude can see the calendar, notes and
everything else too. The goal is a morning message from Claude, not Google: how recovered I
look from last night's sleep, resting heart rate and HRV, what to prioritise today, whether
to train hard, go easy or rest, and a target bedtime. Done means that message arrives every
morning without me asking, on free tiers only.

## Verified facts (probed 2026-12-23, not assumed)

```text
  Band       Fitbit Air, synced through the Google Health app on the phone.

  Connector  Reviewed clone of ahbanavi/google-health-mcp-worker, deployed
             as a Cloudflare Worker on the Free plan. Added to Claude as a
             custom MCP connector named "Fitbit": OAuth, client registered
             through DCR (dynamic client registration), no extra headers.
             Seven read-only tools: available_data, daily_summary, sleep,
             heart_rate, exercises, profile, query_data.

  Google     Cloud project in Personal mode. No billing account linked.
             Google Health API (health.googleapis.com) enabled.
             Five read-only scopes: activity, health metrics, sleep,
             profile, settings. Food logs and irregular-rhythm alerts
             removed from the upstream scope list.

  Checks     Type check, build and practice deploy passed.
             25 local sign-in checks passed before deploy.
             23 live checks passed after deploy: unauthenticated requests,
             fake logins and lookalike redirect addresses all refused.
             (2 failed on the first run while the new address was still
             propagating, then passed.)

  Works      Claude chat reads the connector.
             Claude Duet reads it in chat: today's steps, floors and heart
             rate came back.

  Not yet    Sleep, resting HR and HRV empty: the band is new and had not
             recorded a night yet.
             Whether a scheduled Duet routine (nobody in the chat) can call
             a custom connector. Test scheduled for the evening of
             2026-12-23.
             Review changes (scope removal, deploy script) are local on the
             Mac and not committed or pushed anywhere.
```

## Premise corrections

**1. Duet runs in Anthropic's cloud. It cannot read anything on my machines.**
The first plan was a local SQLite database on the Windows box with Claude running code over
it. That suits Claude Code on a laptop, but Duet, the thing that would actually message me
in the morning, cannot reach a file on a home machine. So the online connector comes first
and the local database becomes phase 2. No machine needs to be on for phase 1.

**2. The weekly re-login is avoidable, but only at project creation.**
A Google OAuth app in Testing mode under External user type expires refresh tokens after 7
days. **Personal** user type has no 7-day expiry and needs no verification, but only the
Google account that created the project can sign in. It cannot be switched later, so the
project has to be created through the Personal-mode client flow, and the Fitbit must sync
to that same Google account.

**3. "Google Health API" and "Cloud Healthcare API" are different products.**
The first is the consumer API behind Fitbit and the Google Health app. The second is a paid
product for hospitals. Enabling the wrong one is the easiest way to end up with a bill.

**4. Fetching live and reasoning in chat is the weaker way to analyse numbers.**
In a Google study on wearable data ([arXiv 2406.06464](https://arxiv.org/abs/2406.06464)),
models reasoning over numbers as text got 22% right, writing code got 74%, and a multi-step
code agent got 84%. Older models, but the gap is large. Fine for "how did I sleep?"; not
fine for baselines, sleep debt or HRV trends over months. That is what phase 2 is for.

**5. A small third-party worker holding a health-data token needs a real review.**
Upstream had 2 stars on the day. Before deploying: read the sign-in code, compared the OAuth
helper against Cloudflare's original, checked every package comes from the npm registry,
confirmed nothing stores health readings, trimmed the scopes. One known harmless bug: the
approval page shows again on every reconnect.

## Architecture

```text
════════════════════════════════════════════════════════════════════════════
  PHASE 1 (live)   band → Google → Cloudflare worker → Claude / Duet → me
════════════════════════════════════════════════════════════════════════════

  ┌───────────┐   Bluetooth   ┌──────────────┐   sync   ┌───────────────────┐
  │ Fitbit Air│ ────────────▶ │ phone        │ ───────▶ │ Google Health      │
  └───────────┘               │ Google Health│          │ (Google's cloud)   │
                              └──────────────┘          └─────────┬─────────┘
                                                                  │ Health API
                                                                  │ read-only scopes
                                                                  ▼
                              ┌─────────────────────────────────────────────┐
                              │ CLOUDFLARE WORKER  (free plan)               │
                              │ MCP server, 7 read-only tools                │
                              │ OAuth provider for Claude (DCR)              │
                              │ KV: sign-in records only, no health data     │
                              │ locked to the first Google account to sign in│
                              └──────────────────────┬──────────────────────┘
                                                     │ MCP over HTTPS
                          ┌──────────────────────────┼─────────────────────┐
                          ▼                          ▼                     ▼
                  ┌──────────────┐         ┌────────────────┐    ┌────────────────┐
                  │ Claude chat  │         │ Duet chat      │    │ Duet routine   │
                  │ works        │         │ works          │    │ 8:00 IST       │
                  └──────────────┘         └────────────────┘    │ UNTESTED       │
                                                                 └───────┬────────┘
                                             + calendar connector        │
                                                                         ▼
                                                              morning message:
                                                              recovery · top 3 ·
                                                              train/easy/rest ·
                                                              bedtime

════════════════════════════════════════════════════════════════════════════
  PHASE 2 (paused)   history database for real analysis
════════════════════════════════════════════════════════════════════════════

  Google Health API ──hourly──▶ Windows box: sync script → SQLite (main copy)
                                     │ snapshot after each sync
                                     ├──▶ Mac pulls snapshot over SSH / Tailscale
                                     │    Claude Code runs tested queries on it
                                     │    next to the Obsidian vault and calendar
                                     └──▶ FALLBACK: daily summary file to Google
                                          Drive, if Duet routines can't call the
                                          custom connector
```

## Cost

```text
  Cloudflare Workers + KV ..... $0 (Free plan; over a daily limit requests
                                    fail until reset, they are not billed)
  Google Cloud project ........ $0 (no billing account linked at all)
  Google Health API ........... $0 (no price listed; relying on no billing)
  Claude / Duet ............... existing plan limits; extra usage left off
  Windows box (phase 2) ....... $0 (hardware owned)
  ──────────────────────────────────────────────────────────────────
  TOTAL: $0. Hard rule: no cards, no billing accounts, no paid plans.
```

## Build order

Each step ends in something runnable. No step depends on a later one.

1. **Review and trim the worker.** Done 2026-12-23. Read-only scopes only, deploy script
   that takes the client secret without echoing it and deletes the temp file after.
2. **Deploy on Cloudflare Free, Google project in Personal mode.** Done 2026-12-23. 23 live
   security checks passed.
3. **Connect to Claude and Duet.** Done 2026-12-23. Both read the connector in chat.
4. **Scheduled-routine test.** A one-off Duet scheduled task that reads steps and heart rate
   and messages the numbers. This is the one fact the whole design hangs on.
5. **Daily 8:00 IST plan.** Duet routine: sleep, resting HR, HRV, yesterday's activity and
   today's calendar, compared against the last 14 days once there are 14 days. Says when
   data is missing, never guesses numbers, no medical claims. Tool permissions set to
   always allow so the routine does not stall waiting for an approval.
6. **Fallback, only if step 4 fails.** Daily summary written to Google Drive, which Duet can
   read through its Drive connector.
7. **Phase 2: history database.** Read-only sync into SQLite on the always-on Windows box,
   snapshots to the Mac, a Claude Code skill with tested queries for baselines, sleep debt
   and HRV trend. Same script runs on Mac or Windows.

## Key design principle

**Read-only, nothing stored in the middle, nothing that can cost money.** The worker holds
sign-in records, never health readings. Every scope is read-only. Every tier is a free tier
with no card on file, so the worst case of a limit is a failed request, never a bill. And the
morning message reports what the data says, flags what is missing, and never fills a gap
with a guess.

## Open questions

- **Can a scheduled Duet routine call a custom connector?** Anthropic's Duet docs don't say;
  one third-party guide saw custom connectors work in Duet chats but not in briefs or
  scheduled tasks. Blocks step 5 versus step 6.
- **Does Personal mode really survive past 7 days?** Google's docs say no expiry; the one
  public report against the Health API hadn't run past a week yet. Re-check on 2026-12-31.
- **Commit the review changes to a fork?** The scope trim and deploy script live only on the
  Mac. A private fork would make the deploy reproducible.
- **How accurate are the Air's HRV and sleep stages?** No solid independent test found.
  Trust trends over single nights, and give baselines 2 to 4 weeks.
- **Phase 2 on Windows or Mac?** Windows only makes sense if it stays on. Otherwise the Mac
  can catch up on each sync, since Google keeps the data.

## Related

- [pocket-agent](pocket-agent.md) — the Windows box over Tailscale as an always-on node,
  which is exactly the phase 2 role here: it collects, the Mac analyses.
- [recall](recall.md) — another local SQLite store Claude queries instead of the raw source;
  phase 2 follows the same compile-then-query shape.

# Sponsor Memo: Invest, Maintain, or Sunset

**Due:** Monday, Dec 14, 2026 at noon, New York time
**Product:** Equilibrium, formerly Lock-In Party ([live](https://equilibrium-seven-psi.vercel.app/connect) · [v1 game](https://building-with-ai-f26.github.io/sc12439-LockIn/game.html))
**Builder:** Sheshu Chandrasekar

---

## 1. Executive Call: `MAINTAIN`

Lock-In Party proved friends will start a shared goal game (5 people signed up on launch day) but not that they'll keep playing: manual check-ins stopped within 9 days. I rebuilt it as Equilibrium so people log by talking to the AI they already use rather than opening an app. The rebuild works end to end in production but has only a few days of real use. Hosting costs $0, so I recommend a 30-day pilot with clear pass/fail gates before any further investment.

---

## 2. Real Usage & Evidence

- **Users and sessions.**
  - **v1 (Lock-In Party):** 5 real profiles in 2 groups, all created on launch days (9-10 Nov). The last manual check-in by a real user was 18 Nov.
  - **Equilibrium (live 7 Dec):** 2 accounts (me plus one tester), both in one private group. Both connected through Meta's Muse app. The tester logged workouts by chatting, without opening the site. 8 workouts synced from WHOOP.
  - **Missing data:** PostHog was not readable from this machine (no personal API key), so session figures come from the database, not analytics.
- **What worked in their hands.** Joining with one invite link and one passkey tap, with no password and no app to install. Logging in plain language ("did legs, 45 minutes"). WHOOP auto-sync: the only v1 feature that kept producing data after week one.
- **Where they got stuck or what broke.**
  - v1's weekly penalties (−15 LP, devolution) and manual check-ins made a missed week feel like losing, and people stopped.
  - In Equilibrium, the website and the new habit XP don't match yet: the website runs the old system and the AI reports the new one.
  - The habit system shipped on 13 Dec, so it has no real usage yet.

---

## 3. Total Cost of Ownership (TCO) & Unit Economics

| Cost Category | Actual Spend | Notes |
| :--- | :--- | :--- |
| **Coding Agent / Build Tokens** | `$0` extra (covered by my Claude subscription) | ≈259M tokens in Claude Code, 9 Nov–13 Dec (Claude Fable 5.1 + Opus 5.5). At API prices that would have cost **≈$184** ($52 output, $77 cache writes, $54 cache reads); the subscription saved all of it |
| **Runtime Inference / API Calls** | `$0` | No model calls on our side: the user's own AI (Claude, ChatGPT, Muse) does the language work and calls our MCP tools. **$0 per user task** |
| **Hosting & Infrastructure** | `$0` | Vercel Hobby, Supabase free, GitHub Pages, WHOOP API (free sandbox, 10 members), PostHog free |
| **Builder Hours** | `[fill in] hrs` | |
| **Total Sprint Cost** | **`$0` beyond my Claude subscription (≈$184 saved) + `[fill in] hrs`** | Marginal cost per extra friend: ~$0 until free-tier limits |

---

## 4. What Broke (and How You Recovered)

- **Data and logic bugs (v1).** Manual check-ins accepted dates in the years 0006 and 3333. WHOOP connections lost step data for want of one permission scope. → v2 validates every date server-side and computes from append-only ledgers.
- **Production auth and ops issues.**
  - Passkey sign-in failed on Vercel's per-deployment URLs. → A redirect to the single canonical host, and the old deployment deleted.
  - Invite codes were minted with the development key. → Production keys now live in a separate ops file.
  - The production security policy (CSP) broke the avatar builder. → Rebuilt without inline styles, with a test that blocks them.
  - WHOOP sign-in failed because the production callback URL wasn't registered. → Registered it and verified with probes.
- **What the tests caught.** 242 automated tests, including a sweep of every endpoint, row-level-security checks and OAuth attacks (PKCE, redirect binding, token reuse). Before shipping they caught a join-flow permission error, nondeterministic ordering, and that forged or double XP awards are refused by the database itself.
- **What they missed.** Production-only CSP and hostname behaviour, and the WHOOP callback setting. All three were found by using the live site.

---

## 5. Risks & Next 30 Days

**Top risks**
- **Retention is still unproven,** the same failure that ended v1.
- **Health data privacy.** Nutrition and body metrics are private by default; there has been no independent security review yet.
- **WHOOP's terms** restrict AI use of its data. I've chosen to keep it running for this private group; that needs legal clearance before any wider use.
- **AI app support varies.** Muse works; Claude and ChatGPT have not yet been verified end to end with real users.
- **Free-tier ceilings** (WHOOP sandbox: 10 members) and a single maintainer.

**30-day plan (pilot with 4-6 friends, decide on 13 Jan)**
1. **Week 1.** Onboard the rest of the group by text. Have each person verify their own AI app (Claude, ChatGPT, Muse).
2. **Weeks 1-4.** Measure, from the database:
   - first log within 24 h (target ≥ 60%)
   - day-7 retention (≥ 40%)
   - day-30 retention (≥ 20%)
   - logging coverage among active users (≥ 80%)
3. **Weeks 2-3.** Move the website to the new XP system so it shows one score. Add daily group snapshots.
4. **Decision gate.**
   - **Invest** (proactive check-ins, in-chat avatar cards, wider beta) if day-30 retention reaches target.
   - **Sunset** if it falls below 10% the way v1 did. Archive the code, and keep the passkey + MCP + OAuth pattern as a reusable template.

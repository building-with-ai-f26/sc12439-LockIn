# Equilibrium Phase 0: repository audit and gap analysis

Date: 2026-12-06. Source of requirements: `~/Downloads/Equilibrium_PRD_v2.pdf` (PRD v2.0, December 2026). Audited repository: `building-with-ai-f26/sc12439-LockIn` at commit "Product page: neutral pronoun in the Tester B row" (2026-11-30), 43 commits, public.

Method: read-only. Every file in `docs/`, `supabase/`, `scripts/`, `tests/`, `.github/` was read; the Nov 30 database export in `backups/` was analysed; live headers and workflow runs were checked. Not inspected: `.env` values (names taken from `.env.example`), the live database (no fresh export was taken), the Supabase dashboard, PostHog.

PRD exit condition for Phase 0: a safe retention plan. It is in section 5. Decisions you need to make are in section 6 and in `planning/adr/`.

---

## 1. Inventory: what exists today

| Layer | Today | Files | Verdict |
| --- | --- | --- | --- |
| Hosting | GitHub Pages serving `docs/` from `main`. No build step. Public repo. | `docs/` | Replace. Keep Pages alive for the course product page until the course ends. |
| Frontend | Vanilla JS, 9 scripts and 6 HTML pages, about 170 KB. `game.js` is one 35 KB file with 50 functions mixing UI, data access and flow. | `docs/game.html`, `game.js`, `character.html`, `index.html`, `privacy.html`, `whoop-callback.html`, `prototype.html` | Rewrite. Use as behaviour reference only. |
| Avatar renderer | Canvas renderer that hue-shifts three reference colours in generated PNGs. Pure colour math is tested in Node. Stage auras and goal badges drawn in code. | `docs/monkey.js` (11 KB), `docs/monkey-ui.js` (builder widget), `docs/MONKEYS.md`, `scripts/monkey-prep.py` | Preserve and port (PRD 2.2). |
| Avatar art | 9 monkeys (3 stages x 3 hair styles), 512 px PNG, plus 4 goal badges. 1.2 MB total. Generation prompt documented. | `docs/images/monkeys/` | Preserve as-is. |
| Avatar options | `{ kind: "monkey", hair: spiky/shaggy/curly, fur: 8 hex, hairColor: 8 hex, outfit: 8 hex }` stored as JSONB, plus a cached PNG data URL. | `profiles.avatar_options`, `players.avatar_options` | Map to PRD enums (hairStyle, hairColor, skinPalette, outfitColor, spriteVersion). |
| Legacy avatar | 15x24 ASCII-layer sprite system and photo pixelator from Build 1. Not loaded by `game.html`. | `docs/sprite.js`, `character-ui.js`, `pixelate.js`, `prototype.html` | Drop. |
| Game rules | Pure, tested module. LP 50 start, +10 hit week, -15 miss, faint at 0, evolve at 3 and 7 streak weeks, devolve on break. Once-per-day semantics and local-date week math. | `docs/game-rules.js` (12 KB), `tests/game-rules.test.cjs` (251 lines) | Replace the rules. Carry the date and once-per-day logic into the quest engine. |
| Database | Supabase Postgres, one project used by local and production. 6 tables: challenges, players, goals, checkins, profiles, whoop_connections. RLS on every table, 2 security-definer functions, 3 triggers. Migrations 002 to 006 were run by hand in the SQL editor. No migration tool. | `supabase/schema.sql`, `002`..`006` | Replace with version-controlled migrations in a new project. |
| Data access | Browser calls Postgres directly with the anon key via supabase-js 2.118 from a CDN. RLS is the only gate. | `docs/game.js` (27 `sb.from(...)` call sites) | Replace with the backend-for-frontend (PRD 15.2). |
| Auth | Supabase anonymous sign-in, one identity per browser. No recovery, no sign-in on a second device. | `game.js` lines 56 to 60 | Replace (PRD 8). |
| Integrations | Whoop OAuth with tokens stored in plaintext in `whoop_connections`, RLS with no policies, read only by the nightly GitHub Action. PostHog with autocapture and session replay enabled since Nov 30. | `scripts/whoop-*.mjs`, `whoop-lib.cjs`, `.github/workflows/whoop-sync.yml`, `docs/analytics.js` | Whoop is P2 in the PRD. Replay must be turned off (PRD 22.1). |
| Tests | 5 `node:test` files, 624 lines, pure logic only. Live two-identity smoke test (35 checks) and an RLS attack script, both run by hand. No CI runs tests. | `tests/`, `scripts/smoke-live.mjs`, `scripts/security-test.mjs` | Keep the two-identity attack approach as the seed for `tests/security`. |
| Secrets | `.env` is git-ignored. Names: SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY, WHOOP_CLIENT_ID, WHOOP_CLIENT_SECRET, WHOOP_REDIRECT_URI, three WHOOP tuning vars. Four GitHub Actions secrets. SECURITY.md (Nov 23, re-tested Nov 30) found no secrets in `docs/` or history. | `.env.example`, repo settings | Fine. New stack needs a new secret set (PRD 18.6). |
| Operations | Nightly Whoop sync is idempotent and healthy: last 8 scheduled runs succeeded, though GitHub starts them up to 10 hours late. Manual JSON backups only. | Actions history, `backups/` | Lesson carried: never gate a job on wall-clock time. |

Data volume on 2026-11-30: 3 challenges, 6 players, 17 goals, 33 check-ins, 6 profiles, 2 Whoop connections. A handful of real players plus one test account whose check-ins carry corrupt dates (years 0006 and 3333).

## 2. Gap analysis against PRD v2

Gap size: Full means nothing reusable; Rebuild means concepts or assets carry over; Partial means working code to extend; None means already compliant.

| PRD section | Requirement | Today | Gap |
| --- | --- | --- | --- |
| 7 Information architecture | Five pages (Today, Journey, Character, Arena, Insights), route-level access rules | Two pages (game, character) with in-page screens | Full |
| 8 Authentication | SMS OTP via Twilio Verify, opaque server sessions, admission codes, logout-all, phone change | Anonymous per-device identity | Full. See ADR-0002. |
| 9 Onboarding | State machine AUTHENTICATED to COMPLETE, paths, starting quests, resumable | Avatar builder exists; group create/join and goal lock-in exist in a different shape | Rebuild. Builder is the one reusable piece. |
| 10 Behavioral engine | Quest templates, user habits, dated quest instances, state machine, correction windows | Four fixed goal types with weekly targets; check-in rows; no instances or states | Rebuild. Keep once-per-day and local-date logic. |
| 11 Progression | Append-only XP ledger, attributes, Contender at 500 XP and 10 active days, Legend at 2,500 and 40, 21-day momentum, no penalties | LP health bar with penalties, faint and devolve; stage derived from streak | Rebuild. Stage names and art carry over. |
| 12 Arena | Private groups, roles, 128-bit hashed invites, pending approval, Monday rounds scored out of 5, frozen commitments, server scoring | Challenges with 6-character plaintext invite codes, no roles, no approval, 90-day LP leaderboard | Rebuild. |
| 13 Story | Six chapters, sourced mentors, content lifecycle | Nothing | Full (new). |
| 14 UI/UX | Navy and yellow arcade tokens, Press Start 2P plus a readable sans, WCAG 2.2 AA, reduced motion | Same fonts; palette close (bg #14122b vs PRD #1D1D40); no accessibility validation | Partial. |
| 15 Architecture | Next.js BFF on Vercel, browser never touches tables | Static site, browser talks to Postgres | Full. See ADR-0001, ADR-0004. |
| 16 Database | About 35 tables, UUIDs, timezone snapshots, rule versioning | 6 tables | Full. |
| 17 API | About 60 versioned endpoints, CSRF, idempotency keys, allowlisted responses | None | Full. |
| 18 Security | Object-level authorization, CSP and security headers, encrypted phone, no replay | RLS only; GitHub Pages sends only HSTS; replay on; Whoop tokens plaintext | Full. Note SECURITY.md item 4 is stale: it says replay is off. |
| 19 Idempotency | Scoped idempotency records, compensating events | Whoop dedupe by external_id only | Full. |
| 21 Deployment | Dev, staging, prod with separate databases and secrets | One database for everything | Full. |
| 22 Analytics | Allowlisted event names, no replay, north star is weekly meaningful participants | 13 custom events with different names, replay on | Rebuild. |
| 24 QA | Unit, integration, e2e, security regressions in CI | Unit tests run by hand; no CI | Rebuild. |

## 3. Findings to act on regardless of the rewrite

1. **Session replay is on and records players' habit screens.** `docs/analytics.js` sets `disable_session_recording: false`. The privacy page discloses it, but SECURITY.md still says it is off, and PRD 22.1 forbids authenticated replay. Recommend turning it off now and fixing SECURITY.md.
2. **Whoop tokens are stored in plaintext.** Protected only by RLS with no policies. Acceptable for a friend-group v1; in v2 Whoop is P2 and tokens must be encrypted at rest if the feature returns.
3. **One Supabase project is both local and production.** The PRD requires separate environments. The v2 build must start on a new project and never point local work at the v1 database.
4. **No CI runs the tests.** The only workflow is the Whoop sync. The v2 repo needs type check, lint, tests and build on every push (PRD 21.3).
5. **Course deadline.** `journal/build-05-ship.md` says Build 5 is due Monday 2026-12-07 at noon. The revamp cannot ship by then. Decide what v1 state to present for the course and keep the Pages site stable until after that.
6. **Whoop connections made before the `read:cycles` scope was added cannot sync steps.** The sync records a scope error and skips step days, so the step goal is not auto-credited until the person reconnects.
7. **Corrupt check-in dates remain in the database.** The date validation fix is live (`game.js` line 560 calls `checkinDayError`), but the three rows dated 0006 and 3333 from the test account are still there. Deleting them is an ask-first action under AGENTS.md.
8. **The repo is public.** Anything committed here, including this folder, is public. The v2 codebase should live in a private repo at least until the security gates in PRD 24.3 pass.

## 4. What to preserve (PRD 2.2) and how

| Asset | Where it goes in v2 | Notes |
| --- | --- | --- |
| 13 PNGs in `docs/images/monkeys/` | `public/sprites/v1/` | Keep file names. Serve as generic cacheable assets (PRD 18.4 allows this). |
| `MONKEYS.md`, generation prompt, `monkey-prep.py` | `docs/sprites.md`, `tools/sprite-prep.py` | Needed to add hair styles or forms later. |
| `monkey.js` colour math (hexToRgb, rgbToHsl, hueDist, recolor, shifts) | `src/lib/sprites/recolor.ts` | Pure, already tested. Port the tests. |
| `monkey.js` draw, tintedMonkey, drawAura, badges | `src/components/avatar/AvatarCanvas.tsx` | Canvas inside a client component. Memoise tinted images per (form, options). |
| `monkey-ui.js` builder | `src/components/avatar/AvatarBuilder.tsx` | Controlled component; same pickers, add keyboard access (PRD 9.2). |
| Avatar option enums | Zod schema `AppearanceConfig` | hair to hairStyle, fur to skinPalette, outfit to outfitColor, hairColor unchanged, add spriteVersion "v1". Only the listed hex values are valid. |
| Stage names Rookie, Contender, Legend | `characters.current_form` enum | Unchanged. |
| `game-rules.js` once-per-day and local-date helpers | `src/server/behavior/dates.ts` | Becomes quest-instance uniqueness per (user, habit, local_date) and Arena round boundaries. |
| Visual language | Tailwind theme tokens | PRD 14 tokens: canvas #1D1D40, surface #101023, action #FFD449, success #9BCD8C, muted #BDB8DA. Keep Press Start 2P for headings, Inter for body. |
| Two-identity attack script idea | `tests/security/` | Grow into the PRD 24.2 matrix: two users, two Arenas, every private endpoint. |
| AGENTS.md operational rules | New `AGENTS.md` | Especially: never gate jobs on wall-clock time; back up before migrations; ask before deleting data or touching keys. |

Drop: `sprite.js`, `character-ui.js`, `pixelate.js`, `prototype.html`, `whoop-callback.html` (P2), `game.js`, `game.html`, `game-rules.js` (reference only), `supabase/*.sql` (replaced by `db/migrations`). `index.html` stays on Pages as the course product page.

## 5. Legacy data: safe retention plan

Facts that shape the plan:

- Identities are anonymous Supabase users. There is no phone, email or name that links a v1 account to a future SMS-verified account. Automatic migration is impossible.
- A small player base and about four weeks of play. Four weeks of LP history does not map onto XP, attributes or active-day counts without inventing numbers.
- PRD 2.2: if legacy progress cannot be verified, migrate it as explicitly labelled personal legacy progress and never grant retrospective Arena points.

Plan (see ADR-0003 for the decision):

1. **Final export before anything changes.** Run `node scripts/backup.mjs backups/lockin-final-<date>.json` and keep it outside the repo too. The Nov 30 export already exists.
2. **Leave v1 running untouched** until v2 reaches the first vertical slice. The nightly Whoop sync stays on. No v1 schema changes.
3. **Optional manual claim.** At v2 launch, the group owner can map each friend's new account to their old anonymous `user_id` by name and import a single `legacy_v1` record: goals locked, total check-ins per goal type, best stage reached, weeks played. Display it on the Character page as "Lock-In Party legacy", worth 0 XP and 0 Arena points. Under an hour of work at this scale; requires each person's consent.
4. **Sunset.** Thirty days after v2 launch, delete the v1 Supabase project after confirming the final export opens. Revoke the Whoop app and GitHub Actions secrets. Replace `game.html` with a notice pointing at v2.
5. **Test account cleanup.** The test account's group and its corrupt-date rows can be deleted now with your approval, or left to die with the project.

## 6. Decisions needed before Phase 1

| ID | Decision | Recommendation | Where |
| --- | --- | --- | --- |
| D1 (accepted) | Framework and hosting | Accept PRD: Next.js App Router, TypeScript, Vercel. | ADR-0001 |
| D2 (accepted) | SMS provider and sessions | Supabase Auth phone provider (Twilio Verify underneath) with server-side cookie sessions for the beta; revisit before phone-change ships. | ADR-0002 |
| D3 (accepted) | Legacy data | Fresh start with optional manual claim; no automatic migration. | ADR-0003 |
| D4 (accepted) | Database access model | New Supabase Postgres project per environment, Data API disabled, server-only driver with RLS as defense in depth. | ADR-0004 |
| D5 (accepted) | Repository | New private repo `equilibrium`. Keep `sc12439-LockIn` public and frozen for the course. Copy sprites and docs across. | This document |
| D6 (accepted) | Session replay | Turn off in v1 now. | Section 3 item 1 |

## 7. Migration plan mapped to PRD 25

| Phase | What v1 contributes | Exit condition | Rough solo effort |
| --- | --- | --- | --- |
| 0 Audit | This document and ADRs | Decisions D1 to D6 made | Done |
| 1 Identity | Nothing reusable. New repo, Next.js scaffold, migrations tool, users, sessions, admission codes, CSRF, rate limits, CI | Two phones log in and each sees only its own account | 1.5 to 2 weeks |
| 2 Onboarding | Sprites, renderer, builder, palette | New user builds avatar, picks path and 1 to 3 quests, lands on Today | 1 week |
| 3 Engine | Date and once-per-day logic, test style | Completing a quest writes a ledger row atomically, idempotently, with XP, momentum and evolution computed server-side | 2 weeks |
| 4 Arena | Group concept only; invite codes redesigned | Two users in one private Arena complete a Monday-to-Monday round with server scoring | 1.5 weeks |
| 5 Journey | Nothing | Franklin and Darwin chapters unlock from real progress | 1 week |
| 6 Hardening | Attack script approach, AGENTS.md rules | PRD 24.3 gates pass | 1.5 weeks |

About 9 weeks of focused solo work for the full P0. The first vertical slice (Phases 1 to 4 with one Arena, no story, no insights) is about 6 weeks.

## 8. Prioritised backlog for the first vertical slice

1. Create private repo, Next.js 15 App Router with TypeScript, Tailwind, Vitest, Playwright, ESLint. CI on push.
2. New Supabase project for dev; second for prod later. Drizzle migrations in `db/migrations`. Disable Data API.
3. Identity tables (PRD 16.1), encrypted phone with HMAC lookup, admission codes.
4. Phone OTP login per ADR-0002, `__Host-eq_session` cookie, logout and logout-all, session list.
5. Rate limiting on OTP endpoints (3 sends per phone per 15 minutes, 5 attempts) with Upstash or Vercel KV.
6. CSRF token, security headers, `Cache-Control: private, no-store` on everything authenticated.
7. Port sprite recolor to TypeScript with the existing tests; AvatarCanvas and AvatarBuilder components.
8. Onboarding state machine and the four onboarding endpoints.
9. Quest templates seed (the seven in PRD 10.2), user habits, quest instance generation per local date.
10. Completion transaction (PRD 19.1) with Idempotency-Key, XP ledger, attributes, Contender and Legend evaluation, undo.
11. Today page with the PRD 14.1 hierarchy and momentum 21-day ratio.
12. Arena create, 128-bit hashed invitations, redeem to pending, approve and reject, leave.
13. Rounds: Monday 00:00 Arena-timezone boundaries, frozen commitments, score events inside the completion transaction, leaderboard with the PRD 17.7 allowlist, finalisation job.
14. Security regression suite: two users, two Arenas, every private endpoint (PRD 24.2 table).
15. Deploy to Vercel with preview protection; staging project; backup and restore drill.

Then Phase 5 (story) and insights, then the remaining PRD 24.3 gates.

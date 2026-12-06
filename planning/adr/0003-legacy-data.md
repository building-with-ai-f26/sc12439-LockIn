# ADR-0003: Legacy v1 data

Status: Proposed, 2026-12-06. Decision owner: project owner.

## Context

PRD 2.2: preserve legitimate user records and verified progress; if legacy progress cannot be verified, migrate it as explicitly labelled personal legacy progress without granting retrospective Arena points.

v1 state on 2026-11-30: a handful of real players and one test account, 3 groups, 17 goals, 33 check-ins over four weeks. Identities are anonymous Supabase users with no phone, email or recovery, so no v1 account can be matched to a v2 SMS-verified account automatically. v1's score is Lock-in Power, a health bar with penalties; v2 has an append-only XP ledger, attribute XP and active-day counts. No honest arithmetic turns one into the other.


## Options

1. **Automatic migration into v2 tables.** Not possible: no identity link, and the metrics are incommensurable.
2. **Fresh start, keep a final export, offer nothing in-app.** Simplest. Loses the only visible acknowledgement of the friends who tested v1.
3. **Fresh start plus opt-in manual claim.** Final export, then at v2 launch the owner maps each consenting friend's new account to their old anonymous `user_id` and imports one labelled `legacy_v1` record: goals locked, check-ins per goal type, best stage reached, weeks played. Shown on the Character page as "Lock-In Party legacy". Worth 0 XP, 0 attribute XP, 0 active days, 0 Arena points.

## Decision

Option 3. Concretely:

1. Take a final export with `scripts/backup.mjs` before any v1 change and store a copy outside the repository.
2. Add a `legacy_records` table in v2: `user_id`, `source` = 'lockin_v1', `summary` JSONB, `imported_at`, `imported_by`. No foreign keys into XP, progression or Arena tables, so it cannot influence any computed value.
3. Import only with the person's consent, by the owner, through a one-off script that reads the export. No endpoint for it.
4. Delete the v1 Supabase project 30 days after the first v2 Arena round completes, after confirming the export opens. Revoke the Whoop developer app and the GitHub Actions secrets at the same time.
5. The test account's challenge and its corrupt-date rows may be deleted now with the owner's explicit approval, or left to die with the project.

## Consequences

- Nobody loses anything that v2 could legitimately have credited, because nothing in v1 is creditable under PRD 11.
- Zero risk of legacy data corrupting ledgers or Arena scores.
- Under an hour of owner time at this scale.
- The friends' avatars are recreated in v2's builder from the same enum values, so their characters can look identical. The `avatar_options` JSON in the export maps field for field.

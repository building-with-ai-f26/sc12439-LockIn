# ADR-0002: SMS authentication provider and session model

Status: Proposed, 2026-12-06. Decision owner: project owner.

## Context

PRD section 8 requires passwordless SMS OTP "using Twilio Verify or a reviewed managed equivalent", forbids custom OTP generation, and specifies the session model in 8.3: an opaque random token of at least 256 bits with only its hash stored, cookie `__Host-eq_session`, idle expiry 7 days, absolute expiry 30 days, rotation after login, logout-all, and server-side validation on every request.

v1 has anonymous Supabase identities with no recovery. Nothing carries over.

The builder is one person. Twilio Verify costs roughly $0.05 per verification plus the SMS; toll-fraud protection and spend caps are mandatory (PRD 18.1).

## Options

1. **Twilio Verify called directly, sessions built in-house to PRD 8.3.** Full control over cookie name, expiry, rotation and the `sessions` table in PRD 16.1. Cost: writing and testing challenge binding, atomic consumption, replay protection, rate limits and session storage from scratch. Highest fidelity to the PRD; highest effort and most new security-critical code.
2. **Supabase Auth phone provider with Twilio Verify configured as the SMS provider, sessions via `@supabase/ssr` cookies.** Supabase handles challenge lifetime, attempt limits, replay and sign-out-everywhere. The OTP is still generated and checked by Twilio Verify, so PRD 8's "never implement custom OTP" is satisfied. Deviations: the session is a JWT plus refresh token rather than an opaque hash, cookie names are Supabase's, idle and absolute expiry are configured in the dashboard rather than in a `sessions` table, and the `sessions` and `auth_challenges` tables in PRD 16.1 become Supabase's `auth` schema.
3. **Email magic link for the beta, SMS later.** Cheapest and no telecom compliance, but the PRD's product decision is SMS and the user base is phone-first. Keep as a fallback if SMS costs or fraud become a problem.

## Decision

Option 2 for the invite-only beta, with these conditions:

- Twilio Verify is the configured provider so Twilio's Fraud Guard, geographic permissions and spend cap apply. Set a monthly spend cap and restrict to launch countries before the first real login.
- Admission codes, the verified-unadmitted state and all authorization stay in application code and the application database. Supabase Auth only answers "which phone is this".
- Cookies are set server-side only, `Secure`, `HttpOnly`, `SameSite=Lax`. No Supabase client with the anon key ever runs in the browser against private tables (see ADR-0004).
- Phone numbers are not read back from `auth.users` into application tables except as the encrypted value plus HMAC lookup required by PRD 16.1.
- Record this as a deviation from PRD 8.3 in the risk register. Before the phone-change and account-deletion endpoints ship (PRD 8.4 "stronger recovery authentication"), re-evaluate moving to Option 1 or adding passkeys.

## Consequences

- Phase 1 shrinks by roughly a week. The OTP controls table in PRD 8.2 is met by configuration, not code, and must be verified by the AUTH-001 to AUTH-005 acceptance tests rather than assumed.
- Logout-all is `signOut({ scope: "global" })`, which revokes refresh tokens; access tokens remain valid until expiry. Set access token lifetime short (10 minutes) so revocation takes effect within the PRD's "immediately invalidates" expectation for practical purposes, and document the gap.
- The `GET /me/security/sessions` endpoint in PRD 17.3 has no native equivalent. Either build a thin sessions table keyed on refresh-token id, or defer the endpoint to P1 with the ADR noting it.
- Confirm in the Twilio console that Verify needs no A2P 10DLC campaign for OTP traffic in the United States; it uses Twilio's own sender pool, but this must be checked, not assumed.

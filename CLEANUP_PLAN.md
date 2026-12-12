# Codex clean up attempt

## Goal

Make CourseLight the smallest reviewable **single-account MCP** for course reference and planning, while keeping a clear path to an institution-independent service. Preserve the existing tools and their safety boundaries. A deployment must use its own user's credentials; a hosted multi-user product needs a different auth and storage layer.

## Current baseline

- `server.py` registers MCP tools and runs over **stdio**. It has no HTTP listener or remote OAuth server.
- `moodle.py` is the generic Moodle adapter. Its fixed read allowlist is the enforcement point. `coursefiles.py` only reads listed Resource/Folder files.
- The upstream `main` branch accidentally deleted `login.py`, even though `server.py` still calls it. The local Mac setup has the working Playwright browser flow for Lehigh SSO/Duo, a CourseSite mobile-app token in ignored `.env`, and separate Lehigh and Gradescope browser states outside Git. `lehigh.py`, `gradescope.py`, and `twentyfivelive.py` consume those sessions.
- `visualizations/` and `ui/` contain MCP Apps tools and bundled React views. The generated `ui/dist/` bundles are committed so a Python-only installation can serve them.
- The only academic-system writes are the three individual 25Live actions. Booking and cancellation require an explicit, exact approval before `confirm=true`.

## Implementation in this attempt

1. Start from upstream `main` at `aa86802` in an isolated checkout so feature-branch edits are not mixed in.
2. Restore the deleted `login.py` from the local Mac checkout, keep Lehigh sign-in behavior, remove the hand-written `.env` parser, and make environment-variable precedence explicit. Refuse to run the Lehigh browser flow against an arbitrary Moodle domain.
3. Create token and browser-state files with private permissions. Keep all credentials, cookies, and machine paths outside Git.
4. Add a deployment runbook with exact local commands, verification steps, and the boundary between the deployable stdio server and a future remote service.

This is intentionally a small diff. The existing provider modules and visualization contracts stay in place. No speculative provider framework or generic Moodle endpoint is added.

## Product path after this baseline

| Stage | Concrete change | Exit condition |
| --- | --- | --- |
| 1. Single user | Local stdio service, Lehigh SSO and approved Moodle token, optional Gradescope and 25Live | One user's MCP client can discover tools and read their own courses; no secret is committed |
| 2. Another university | Add an institution config and a source adapter for its permitted read APIs; keep the common Moodle read allowlist | A second school works without importing Lehigh SSO or showing Lehigh-only tools |
| 3. Hosted pilot | Remote MCP transport, client OAuth, per-user encrypted credential/session storage, account linking, logout, refresh, and revocation | Two users' sessions remain isolated across concurrent requests and server restarts |
| 4. Product | Observability without course content or credentials, retention/deletion controls, rate limits, support workflow, and an institutional permission review | Pilot users can operate reliably with documented data handling and recovery |

Stages 2–4 are **not implemented** by this branch. Lehigh's current browser-token flow is for a local trusted machine; do not make one `.env` or browser-state directory serve multiple users. A school's Moodle web-service availability and SSO policy must be confirmed before promising that integration.

## Review checklist

- Compare only the files changed in this branch against upstream `main` at `aa86802`.
- Confirm the Moodle RPC allowlist and the Gradescope read scope did not expand.
- Confirm 25Live still checks exact booking/cancellation approval and ownership.
- Check that `.env`, session snapshots, tunnel config, and user-specific paths are absent from the diff.
- Follow `DEPLOY.md` on the target machine and use the MCP client's tool listing to verify the connection.

Per project instructions, this attempt does not create or run tests, run a build or dev server, or stage changes. Those checks remain for a separately authorized validation pass.

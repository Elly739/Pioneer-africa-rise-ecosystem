# Finish security review and private messaging

## Why we're doing this
The active request is the unfinished security review plus completing the private chat screen. Earlier platform upgrades and the September–October feature-verification backlog are separate work; they are not included here.

## Confirmed status
- The latest available security report has actionable findings involving role invitations, XP/progress changes, certificates, challenge submissions and files, partner application access, search-filter injection, and AI input handling. Database policies also expose records that need to be checked against the public features that use them.
- The live policies currently allow anyone signed in to read role-invite rows; challenge-submission reads are public, and the live team access expressions compare a team ID to itself instead of the submission's team ID.
- The challenge-file bucket has an authenticated read rule without a membership check. The XP function is executable by anonymous users, and members can update their own XP/stats row.
- Partner applicant functions currently use privileged reads and updates without restricting results to opportunities owned by the signed-in partner.
- The Inbox list opens, and starting a conversation has worked, but the conversation screen previously did not render its message box. The root cause and signed-in send/read/report flow are still unverified.
- Email auto-confirm was turned off successfully on December 5, 2026. MFA settings and the app's complete JWT/session posture have not yet been verified.

## Work plan
1. Reproduce the private-chat failure with a signed-in session. Trace the conversation route, loader, and request errors; fix the page so a conversation opens, then verify sending, persistence, unread/read state, live updates, and report-gated staff review.
2. Reconcile the full current security scan with live policies and application behavior. Separate genuine exposure from data intentionally shown on public profiles, challenge pages, the leaderboard, and certificate verification; preserve those features through narrow, safe read paths.
3. Close confirmed access-control issues: protect invite tokens and role redemption; prevent direct XP/progress changes and self-issued certificates; scope partner applicant reads/status changes to that partner's own listings; correct team-scoped challenge access and protect uploaded files; and review profile, badge, stats, quiz-answer, announcement, and certificate access.
4. Validate and constrain search inputs used in MCP and AI tools; keep user messages as user content rather than system instructions; confirm public MCP tools reveal only intended public fields. Add upload type/size/path checks based on the actual submission flow.
5. Review MFA availability/configuration and JWT/session validation without changing sign-in providers or requiring MFA for everyone unless the current design supports it and the owner has approved that policy. Confirm email auto-confirm remains off.
6. Apply additive database changes through the database migration workflow, make focused code fixes, run checks, repeat the relevant signed-in browser flows, and rerun security scans. Report any finding that cannot be safely resolved or verified.

## Not part of this work
The older follow-ups for accepted answers, cohort/assignment data, and partner application status testing remain separate and may depend on suitable records. They are not security fixes and will not be expanded in this pass.

## Technical details
- Keep the one-conversation-per-member-pair rule and read access limited to participants; staff may read messages only after a conversation is reported.
- Use authenticated, owner-scoped functions and narrow projections for public information instead of broad table reads. Keep sensitive data and file storage private; do not broaden access to clear scanner warnings.
- Add/update security tests for concrete permission and validation rules, then verify database behavior and the end-to-end signed-in chat flow.

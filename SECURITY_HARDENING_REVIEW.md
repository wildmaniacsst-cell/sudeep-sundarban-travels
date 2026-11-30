# Security Hardening Review

## Scope
Isolated branch: security-hardening-review. This branch is not deployed and must not be merged without testing.

## Findings to remediate
- Backend package name is not validated against active PACKAGES rows.
- Backend date strings are only compared lexically; ISO format and calendar validity are not enforced.
- Inquiry email notification includes all submitted personal data.
- Existing phone-based cache rate limit can be bypassed by changing phone numbers; Apps Script Web App does not expose a trustworthy visitor IP for per-IP throttling.
- Frontend phone validation currently checks minimum digits only; the backend should remain authoritative.
- Public API access is expected for anonymous web inquiries, but the endpoint is exposed to direct requests.

## Proposed patch order
1. Add strict server-side validation: active package whitelist from PACKAGES sheet, date format/calendar validity, arrival/departure ordering, guest-count whitelist, input bounds.
2. Minimize email notifications: notify with inquiry ID, name, package and dates only; direct staff to the restricted Sheet for phone/email/message/budget.
3. Improve error logging to avoid unnecessary customer data and stack details in logs where practical.
4. Add client-side validation for UX only; do not treat it as security control.
5. Review spam controls and document limits. Avoid unsafe global rate limits that could block legitimate inquiries or enable easy denial of service.
6. Test normal, malformed, duplicate, invalid-package, invalid-date, formula-like, and email-failure cases before any production deployment.

## Deployment safety
- No production files changed by this audit action.
- No Apps Script deployment settings changed.
- No Sheet permissions changed.
- Backend fixes must be copied into Apps Script, tested against Stage, and manually deployed only after a successful test.
- The Apps Script backend is not stored in the GitHub repository, so its patch is handled separately from this repository branch.
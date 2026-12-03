# Roadmap

This roadmap reflects areas identified during review. It is not a promise that each item has shipped.

## Reliability and release engineering

- [ ] Rebuild from the original development repository and complete lockfile.
- [ ] Upgrade Electron and run Windows regression tests.
- [ ] Add automated tests for capture lifecycle, IPC validation, auth expiry, and exports.
- [ ] Add request cancellation, retry policy, and user-visible network error states.
- [ ] Sign release artifacts and document a reproducible release process.

## Security and privacy

- [ ] Complete a separate backend security review.
- [ ] Document server-side and AI-provider retention settings.
- [ ] Verify token expiry, revocation, and logout behaviour end to end.
- [ ] Add a documented user-facing consent and recording-status flow.
- [ ] Define a secure process for vulnerability reports.

## Product improvements

- [ ] Improve onboarding and microphone/system-audio diagnostics.
- [ ] Add clearer capture indicators and a one-action stop control.
- [ ] Improve transcript correction and export formatting.
- [ ] Add user-configurable response preferences and meeting templates.

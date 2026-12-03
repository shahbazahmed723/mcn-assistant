# Release and verification status

## Version 1.0.1 application-level hardening patch

A hardening patch was prepared from the packaged Windows application supplied for review. The changes addressed the following areas in the available desktop application code:

- Restricting Electron IPC to the trusted application frame and validating request payloads.
- Narrowing microphone and display-capture permission handling.
- Requiring explicit display-source selection for system-audio capture.
- Removing the plaintext authentication-token fallback when Electron secure storage is unavailable.
- Enforcing HTTPS portal configuration outside explicitly permitted local development.
- Adding request timeouts and limits for captured/transcribed content.
- Improving transcript handling as untrusted input for AI prompting.
- Correcting privacy documentation to reflect the actual data flow.

## Checks performed

- Six JavaScript syntax checks passed on the patched source files.
- Seven static smoke tests passed.
- The patched application archive was integrity-checked and embedded in a test distribution ZIP.

## Not yet verified

This patch should not be described as a certified or production-secure release. The following work remains:

- Rebuild from the original development repository and its complete dependency lockfile.
- Upgrade and regression-test the Electron runtime; the supplied distribution still contains Electron 45.5.0.
- Run Windows tests for login, logout, microphone capture, system-audio selection, shortcuts, export, and app updates.
- Sign the Windows executable/installer and verify the release artifact.
- Review the Mindcore backend, including authentication, authorization, password handling, token lifecycle, rate limiting, storage, logging, and retention.
- Confirm applicable meeting-consent and data-protection requirements.

## Source availability

The supplied ZIP was a packaged Windows distribution, not the complete original development repository. The patch source was extracted from that package and is not a reproducible replacement for the original build project. The backend source was not supplied.

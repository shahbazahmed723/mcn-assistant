# MCN Assistant

**A Windows desktop AI meeting copilot developed within Mindcore Network.**

MCN Assistant explores a practical question: how can a focused desktop tool make meetings easier to follow and turn conversations into useful next steps?

The application combines microphone and optional system-audio capture, speech transcription, and AI-assisted meeting workflows in one desktop interface. It was developed as an internal product initiative at Mindcore Network.

> **Project showcase:** This public repository documents the product, its architecture, design considerations, and current release status. It intentionally does not publish the proprietary application source, server-side code, credentials, user data, or compiled Windows installer.

## What it does

- Captures audio from the user's selected microphone.
- Optionally captures computer audio when the user explicitly chooses a display/audio source.
- Sends audio clips to the Mindcore portal for transcription.
- Provides AI-assisted suggested replies, explanations, summaries, action items, and follow-up questions.
- Exports transcripts and notes as Markdown or plain text.
- Supports keyboard shortcuts and optional always-on-top behaviour.

## Why we built it

The project grew from a practical product-building mindset: when an existing tool does not fit a team's workflow or budget, it can be worth investigating the underlying problem and building a focused alternative. The goal was not to reproduce another product, but to create a meeting assistant shaped around our own workflow and requirements.

## Product workflow

1. The user opens the Windows desktop application and signs in through the Mindcore portal.
2. The user selects the microphone and, when needed, opts into computer-audio capture.
3. The application captures short audio clips and sends them to the Mindcore service over HTTPS.
4. The service transcribes the audio and processes the selected meeting-assistance task with its configured AI provider.
5. The desktop app displays the resulting transcript and AI-generated assistance.

See [Architecture](docs/ARCHITECTURE.md) and [Data handling](docs/DATA_HANDLING.md) for details.

## Technology

- **Desktop runtime:** Electron
- **Application code:** JavaScript, HTML, and CSS
- **Audio capabilities:** Browser media-capture APIs available in Electron
- **Secure local credential storage:** Electron `safeStorage`
- **AI service path:** Mindcore portal API, with the configured AI provider handled server-side

The public package does not include the backend implementation, so the server's internal framework, storage configuration, and provider-side retention settings are not documented here.

## Security and privacy

MCN Assistant is **not an offline-only application**. Selected audio clips, transcripts, task instructions, and any meeting context supplied by the user are transmitted to the Mindcore portal for processing. The desktop source does not establish the portal's or upstream provider's retention and logging practices.

Before using the application for real meetings:

- Obtain any consent required by law, contract, or the meeting platform's policy.
- Inform participants when audio capture or AI assistance is being used, where required.
- Do not submit confidential, regulated, or sensitive information until the relevant data-handling arrangements have been reviewed and approved.
- Keep authentication credentials, API keys, customer data, and meeting recordings out of source control.

Read [Data handling](docs/DATA_HANDLING.md) and [Release status](docs/RELEASE_STATUS.md).

## Current status

An application-level hardening patch was prepared as version **1.0.1** from the supplied packaged Windows application. Six JavaScript syntax checks and seven static smoke tests passed on the patched files. These checks do not establish complete production readiness.

Remaining work includes rebuilding from the original development repository, updating and regression-testing the Electron runtime, Windows end-to-end testing, code signing, and a separate backend security review. See [Release status](docs/RELEASE_STATUS.md).

This repository is a product and engineering-notes showcase, not a downloadable release channel.

## Project involvement

MCN Assistant was developed as a Mindcore Network initiative. This repository presents the product and the product/security work associated with it; it does not claim that one person independently authored every component. Contributions and responsibilities should be attributed according to the actual work performed by each team member.

## Repository contents

```text
mcn-assistant/
├── README.md
├── ROADMAP.md
├── LICENSE_NOTICE.md
└── docs/
    ├── ARCHITECTURE.md
    ├── DATA_HANDLING.md
    └── RELEASE_STATUS.md
```

## Licensing

The supplied application package identifies its license as `UNLICENSED`. This repository therefore does not grant permission to copy, modify, redistribute, or commercially use the proprietary application or its source code. See [LICENSE_NOTICE.md](LICENSE_NOTICE.md).

---

**Built within Mindcore Network.**

# MCN Assistant

**A desktop AI meeting assistant that brings audio capture, transcription, and AI-powered meeting help into one workflow.**

> **Why juggle multiple expensive meeting tools when you can bring the essential workflow together in one desktop app?**

AI meeting assistants such as Cluely have made real-time meeting support more visible, but paid tools and scattered features can put useful capabilities out of reach. I wanted to explore a more accessible approach: understand the core tools behind the experience, then bring the most useful meeting workflows together in one application.

That idea became **MCN Assistant** — a Windows desktop project built to combine meeting audio capture, transcription, and AI assistance without needing to switch between several separate apps.

## What it brings together

- **Microphone capture** — capture the user's selected microphone.
- **Optional system audio** — capture computer audio when the user explicitly selects a display/audio source.
- **Speech transcription** — turn meeting audio into readable text.
- **AI meeting assistance** — request suggested replies, explanations, summaries, action items, and follow-up questions.
- **Transcript export** — save transcripts and notes as Markdown or plain text.
- **Desktop workflow** — use keyboard shortcuts and optional always-on-top behaviour.

The goal is a single, focused workspace for the parts of a meeting that usually require multiple tools.

## Why I built it

I was interested in the technology behind AI meeting assistants, not just in using another product. I wanted to understand how audio capture, speech-to-text, context, and language models could work together — and whether I could combine those capabilities into a practical desktop application of my own.

This project reflects a simple mindset: **when a useful tool is expensive or fragmented, investigate how it works and see whether you can build a more accessible alternative.**

## How it works

1. Open the Windows desktop application and sign in.
2. Select the microphone and, when needed, explicitly choose a computer-audio source.
3. The application captures short audio clips and sends them to its configured remote processing service over HTTPS.
4. That service transcribes the audio and processes the selected meeting-assistance task with its configured AI provider.
5. The desktop application displays the transcript and AI-generated assistance.

See [Architecture](docs/ARCHITECTURE.md) and [Data handling](docs/DATA_HANDLING.md) for more detail.

## Technology

- **Desktop runtime:** Electron
- **Application interface:** JavaScript, HTML, and CSS
- **Audio:** Browser media-capture APIs available in Electron
- **Local credential storage:** Electron `safeStorage`
- **Processing:** Authenticated remote API and a server-configured AI provider

The backend implementation is not included in this repository, so its internal framework, storage configuration, and AI-provider settings are not published here.

## Cost and availability

The project was motivated by the cost and fragmentation of separate meeting-assistant subscriptions. The aim is to bring the core desktop workflow together rather than require several different apps.

**Important:** This repository does not guarantee that every deployment or use will be completely free. The current application relies on a remote processing service and a configured AI provider; hosting and model usage may have costs depending on how the service is operated.

## Privacy and responsible use

MCN Assistant is **not an offline-only application**. Selected audio clips, transcripts, task instructions, and any meeting context supplied by the user are transmitted to a remote service for processing. The desktop application source does not establish the service's or upstream AI provider's retention and logging practices.

Before using the application for real meetings:

- Obtain any consent required by law, contract, or the meeting platform's policy.
- Tell participants when audio capture or AI assistance is being used, where required.
- Do not submit confidential, regulated, or sensitive information until the relevant data-handling arrangements have been reviewed and approved.
- Keep authentication credentials, API keys, customer data, and meeting recordings out of source control.

Read [Data handling](docs/DATA_HANDLING.md) and [Release status](docs/RELEASE_STATUS.md).

## Current status

An application-level hardening patch was prepared as version **1.0.1** from the supplied packaged Windows application. Six JavaScript syntax checks and seven static smoke tests passed on the patched files. These checks are useful but do **not** establish complete production readiness.

Remaining work includes rebuilding from the original development project, updating and regression-testing the Electron runtime, Windows end-to-end testing, code signing, and a separate review of the remote backend. See [Release status](docs/RELEASE_STATUS.md).

## Repository contents

This public repository is currently a **project showcase and engineering-notes repository**, not a downloadable release or a complete open-source source-code release. It documents the product concept, architecture, data handling, and release status. The proprietary application source, backend implementation, credentials, user data, and compiled Windows installer are not included.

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

The supplied application package identifies its license as `UNLICENSED`. This repository does not grant permission to copy, modify, redistribute, or commercially use the proprietary application or its source code. See [LICENSE_NOTICE.md](LICENSE_NOTICE.md).

---

*Built as an independent attempt to make practical AI meeting workflows more accessible.*
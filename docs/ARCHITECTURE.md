# Architecture overview

This document describes the application-level flow visible in the supplied desktop package. The server-side implementation is not included, so backend internals are intentionally not inferred.

## High-level components

```mermaid
flowchart TD
    U[Meeting participant / user] --> UI[Electron renderer UI]
    MIC[Selected microphone] --> CAP[Local audio capture]
    SYS[Optional computer audio] --> CAP
    UI --> CAP
    CAP -->|Audio clips over HTTPS| PORTAL[Mindcore portal API]
    PORTAL --> STT[Speech transcription service]
    STT -->|Transcript| PORTAL
    PORTAL -->|Transcript + task + supplied context| AI[Configured AI provider]
    AI -->|Generated assistance| PORTAL
    PORTAL -->|Response over HTTPS| UI
    UI --> OUT[Suggested replies, summaries, action items, follow-ups]
```

## Desktop responsibilities

- Present the meeting-assistance interface and user settings.
- Request microphone access and optional computer-audio capture.
- Encode captured audio clips locally before sending them to the portal.
- Display transcript and AI response content.
- Export user-requested notes and transcripts.
- Store the portal session token using Electron's secure-storage facility when available.

## Service responsibilities

The desktop client calls the Mindcore portal's assistant API. The supplied package does not contain the backend source. Consequently, this overview does not make claims about:

- Password hashing or account lifecycle implementation.
- API authorization and rate limiting.
- Database schema or encryption at rest.
- Server logs, retention windows, or deletion workflows.
- The upstream AI provider's data-use configuration.

Those items require a separate backend review.

## Trust boundaries

1. **Renderer to main process:** Electron IPC is a privileged boundary. IPC senders and payloads must be validated.
2. **Desktop to portal:** Audio and meeting-derived content leave the device. HTTPS and server-side authorization are required.
3. **Portal to AI provider:** The portal controls provider credentials and the processing configuration. This repository cannot verify the server's behaviour.
4. **Meeting transcript to model:** Spoken content is untrusted input and must not be treated as privileged instructions.

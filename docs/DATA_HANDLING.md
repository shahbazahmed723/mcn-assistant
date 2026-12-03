# Data handling and privacy notes

## What may leave the device

Depending on the user's settings and actions, MCN Assistant may transmit:

- Audio captured from the selected microphone.
- Computer/system audio when the user opts into that capture path.
- The resulting speech transcript.
- The selected task, such as suggested reply, summary, explanation, or follow-up questions.
- Meeting context and response-language preferences supplied by the user.

Audio clips are encoded locally and sent to the Mindcore portal over HTTPS. The transcript, selected task, and supplied context are then sent to the same portal for AI-assisted processing.

## What is not established by the desktop package

The client package alone cannot establish how the Mindcore backend or its configured AI provider handles data after receipt. In particular, this repository does not claim a specific retention period, logging policy, training-use policy, deletion guarantee, or storage-encryption configuration.

These details must be verified from the deployed portal's privacy notice, backend configuration, and applicable agreements before confidential meetings are processed.

## Responsible use checklist

- Confirm that meeting capture and transcription are permitted.
- Notify participants and obtain consent where required.
- Use headphones where practical to reduce microphone echo.
- Avoid entering passwords, payment data, confidential client details, health information, or other sensitive material unless approved data-handling terms cover that use.
- Do not commit API keys, portal tokens, meeting transcripts, recordings, or customer information to GitHub.
- Revoke and rotate any credential that is accidentally exposed.

## Security contact

Do not publish sensitive vulnerability details in a public issue. Report them through an authorized private Mindcore Network channel.

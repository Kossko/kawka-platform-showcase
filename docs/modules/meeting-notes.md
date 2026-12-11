# Discord meeting recording and AI notes

**Status — Implementation and deployment work in progress.**

The C#/.NET 9 bot records Discord voice meetings. It captures a combined recording and synchronized participant tracks. A session manifest carries timing and artifact metadata. The recorder fills gaps with silence to keep tracks aligned and can recover unfinished audio artifacts after an interruption.

Transcription and note-generation integrations use Azure Speech and Azure OpenAI. Meeting notes are structured in Markdown and rendered to PDF. The repository includes tests for recording lifecycle, storage, compression and recovery. The complete production flow from a real meeting through speaker attribution and PDF handoff still needs acceptance.

In a local test on a one-minute recording, WebM/Opus encoding reduced audio file size by about 97.5%. The result describes that recording and encoding test.

[Architecture](../architecture.md#data-flows)

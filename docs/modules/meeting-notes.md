# Discord meeting recording and AI notes

**Status — Recording and note generation implemented.**

The C#/.NET 9 bot records Discord voice meetings. It captures a combined recording and synchronized participant tracks. A session manifest carries timing and artifact metadata. The recorder fills gaps with silence to keep tracks aligned and can recover unfinished audio artifacts after an interruption.

The transcription and note-generation pipeline uses Azure Speech and Azure OpenAI to turn recordings into Markdown and PDF notes. Tests cover recording lifecycle, storage, compression and recovery. A full production run with speaker attribution and PDF delivery is pending acceptance.

In a local test on a one-minute recording, WebM/Opus encoding reduced audio file size by about 97.5%. The result describes that recording and encoding test.

[Architecture](../architecture.md#data-flows)

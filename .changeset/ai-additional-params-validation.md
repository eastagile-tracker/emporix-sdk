---
"@viu/emporix-sdk": patch
---

docs(sdk): document the per-provider validation of agent llmConfig.additionalParams

Emporix now accepts only a per-provider list of top-level keys in an agent's `llmConfig.additionalParams` and answers `400` for any other key. Agents stored before that limit can still carry such keys: they are ignored at run time, but writing them back with `client.ai.upsertAgent` answers `400`, so drop them from `additionalParams` first. The JSDoc on `upsertAgent` and `docs/ai.md` now list the accepted keys and the round-trip pitfall. No API surface changed.

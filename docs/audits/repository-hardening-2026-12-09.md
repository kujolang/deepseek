# DeepSeek repository hardening follow-up

Reviewed default branch `main` at `8b4a1573d2d5ba7c456ae22737660c168cbd0ea9`. The response fix is `66e4ee3908428d8b4fd9c352c99d1d9357c13557`. The [previous audit](repository-hardening-2026-11-26.md) covers the native and driver contracts before the SDK pin changed.

| Priority | Finding | Fix |
| --- | --- | --- |
| P1 | Native chat could classify valid JSON as malformed when the credential coincided with an unquoted JSON literal. | Redact JSON string tokens while preserving non-string values and wire formatting. Keep text redaction for non-JSON errors. |
| P2 | The README stated two minimum versions and omitted the SDK fixture setup for source checkouts. | Align the minimum with the manifest and document `KUJO_MODULE_PATH` with the pinned SDK. |

The native client uses injected or runtime HTTP, requires HTTPS, disables redirects, and buffers event data before decoding. The SDK driver preserves thinking controls, tools, and cache usage. It forwards the caller's message context. The package has no persistent state, workers, retries, MCP interfaces, local prompts, generated build output, or CI workflows. The only external dependency is AI SDK, pinned in Kennel at `f3126dded28102f40d0ddecd50a559105c66f905`. The standalone SSE parser is shared with the driver. The streaming follow-up below records the change to native transport receipts. No performance or memory benchmark was measured for this JSON correction.

On Kujo 1.10.0, with `KUJO_MODULE_PATH` set to the pinned SDK archive, `bash scripts/release_quality_gate.sh` passed 9 baseline tests. The new JSON regression failed before the fix and was included in the 10 passing final tests. The source consumer smoke passed through `kujo test-run tests/installed_consumer_smoke.kujo`. `git diff --check` passed. The prior audit records the published tag installation. Live DeepSeek, older Kujo runtimes, and publication of a new tag were outside this verification.

## Native transport result verification

Reviewed this boundary on `main` at `4a2a901a22da89500cd10952b0ab418c6f15ce86`. When a native transport returned a plain dictionary, Kujo did not enter the named fallback arm of the Result match. The public method returned no usable failure envelope and the fixture failed when it tried to read the result. The request boundary now checks for a Result before matching and uses its established failure shape.

The added test failed with an invalid index operation before the change. The offline release gate passed 11 tests afterward on Kujo 1.10.0 with the SDK source at the manifest pin. `git diff --check` passed. No live calls or performance measurements were needed for this error-path correction.

## Native stream verification

Commit `3e028b318bc9cf05bb092343a459de776d1e9b04` validates SSE framing and parses events before redacting credentials. Ordinary values are preserved in decoded events. If raw diagnostic fragments contain a credential across their original boundaries, their sanitized copy is emitted as a single fragment. The raw response remains a diagnostic. Consumers should use the decoded event collection.

The new native stream test failed before the fix. The pinned SDK offline gate passed all 12 cases after it. The source consumer smoke and `git diff --check` also passed. Live provider verification and response parsing measurements were outside this change.

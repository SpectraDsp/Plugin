# QA-10 — Input validation

**Goal** — Protect the processing boundaries in issue #206 on top of QA-09.

- [x] Exercise the public loaders in AudioProcessorTests and the existing AmpCaptureTests suite. Reject unreadable, oversized and non-finite audio even when a cabinet is parked. Check that a failed model replacement preserves the playable model and its source.
- [x] Exercise host state, scenes, presets and block programs. Reuse the APVTS ranges, distinguish normalized scene values from physical units and guard numeric conversions before applying changes.
- [x] Use FakeTransport and AppUpdateTests to cover malformed sessions, missing identifiers, invalid credits, empty downloads and untrusted installer URLs. Bound response reads and reject incomplete transfers.
- [x] Document entry points, existing checks and failure behavior in docs/input-validation.md. Register regression cases in CTest, run them and the full Release suite, then inspect the diff.

**Review focus** — Validate before allocating or publishing. Keep valid legacy documents, signed CDN URLs and unlimited accounts working. Check the no-cabinet path and replacement after a failed load.
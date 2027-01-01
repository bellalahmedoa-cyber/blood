# banything

`banything` is a small Blood port of the core `rust-anything` workflow for the `repos/rust-anything` reference tool.

It was scoped from REA evidence and real `rust-anything` behavior (inspect-artifact + strings/imports/sections + probed `analyze`, `record`, `diff`, `gate` outputs on a sample project), then reimplemented as a Blood app.

## What it does

- `analyze [--json] [DIR]` scans a project and prints a migration plan.
- `record --inputs FILE [--json] [DIR]` runs the manifest `original` command over JSONL inputs and writes `cases.jsonl` + `recorded-from.json`.
- `diff [--json] [DIR]` replays recorded cases against the manifest `port` command and writes `.banything/last-diff.json`.
- `gate [--json] [DIR]` runs `recording`, `contract`, `behavior`, `canary`, `original`, and `held-out` checks and writes `.banything/last-gate.json`.
- `cases [--json] [DIR]` summarizes the recorded case corpus.

## Manifest

`banything.json`:

```json
{
  "schema": "banything/project@1",
  "unit": "check.ts",
  "language": "ts",
  "source_files": ["check.ts"],
  "original": ["node", "original.mjs"],
  "port": ["node", "port.mjs"],
  "messages": false,
  "held_out": { "requested": 50, "seed": 1416466 }
}
```

## Subject protocol

The original/port command receives JSONL calls on stdin:

```json
{"fn":"hasAt","args":["a@b"]}
```

It must write one JSON line per call on stdout, in order:

```json
{"ok": true}
{"error":"boom","error_type":"Error"}
```

## Notes

- Comparison is exact JSON equality (object key order and number text matter); error comparison is by class unless `messages` is true.
- Exit codes: `0` success/match, `1` mismatch or failed gate, `2` usage/setup error.
- This is a focused port of the record?diff?gate core, not a full port of the 345k LOC Rust original.
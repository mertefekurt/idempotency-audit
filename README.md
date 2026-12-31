# idempotency-audit

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check idempotency-audit`. This repository is archived.

Check mutating API specs for idempotency and retry safety.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `missing-idempotency` | high | Mutating endpoint lacks idempotency | Require an idempotency key or documented dedupe behavior |
| `unsafe-retry` | medium | Retries are allowed without safety language | Define retry semantics and duplicate handling |
| `post-create` | low | Mutating POST endpoint detected | Check whether the endpoint needs idempotency guarantees |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/idempotency-audit.git
cd idempotency-audit
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
POST /charges creates payment retry allowed idempotency missing
```

```bash
idempotency-audit examples/sample.txt
```

```text
# idempotency-audit report

- risk level: **high**
- score: `9`
- records scanned: `1`

## Findings

- **high** `missing-idempotency` in `line:1`: mutating endpoint lacks idempotency
  - next: Require an idempotency key or documented dedupe behavior.
- **medium** `unsafe-retry` in `line:1`: retries are allowed without safety language
  - next: Define retry semantics and duplicate handling.
- **low** `post-create` in `line:1`: mutating POST endpoint detected
  - next: Check whether the endpoint needs idempotency guarantees.
```

A record that passes every check looks like this:

```text
POST /charges idempotency-key required retry-safe duplicate returns previous result
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/idempotency_audit/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)

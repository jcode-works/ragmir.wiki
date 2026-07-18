# Troubleshooting

Start with the smallest diagnostic:

```bash
rgr doctor
rgr doctor --deep
rgr audit --unsupported
rgr security-audit
```

The first command reads the last successful manifest health snapshot. Use `--deep` only when a
live O(corpus) inventory and executable security probes are needed. `rgr audit` is also O(corpus).

## Project not initialized

Run `rgr setup`. It creates `.ragmir/config.json`, local ignore rules, and optional agent helpers.

## Empty or stale index

Check `rgr sources list`, run `rgr ingest`, then use `rgr audit` to compare files with the index. Use
`rgr upgrade` after a package update or when an incompatible indexing policy requires a safe rebuild.

## Ingestion was interrupted

Run `rgr status --json`, then start `rgr ingest` again. A compatible run resumes from its last
committed file batch. Files in `parsed` or `embedded` state without a committed index write are
retried; files already in `indexed` state are not parsed or embedded again. A different source
inventory or indexing policy starts a new safe run.

An interrupted `rgr ingest --rebuild` leaves the previous complete index active. Run the rebuild
again to continue its isolated generation. If one document keeps failing, the status output names
the file and preserves progress for the healthy files.

If durable ingestion state is invalid or inconsistent with the current configuration, Ragmir
ignores it and starts a new safe run. It does not resume from untrusted table names or staged
manifest paths.

## Scanned document has no text

`rgr ingest --json` reports `emptyTextFiles`. For scanned PDFs:

```bash
rgr ocr doctor
rgr ocr setup
rgr ingest
```

OCR is local and opt-in. Images and legacy `.doc` files require explicitly configured local extractors.

## Weak search results

Confirm coverage with `rgr audit`. Try a more specific query, `--context-radius 1`, a higher `--top-k`, or `--explain`. For semantic retrieval, run `rgr models pull --enable` and then rebuild.

## Team members get different results

Export `rgr team snapshot --label alice --output .ragmir/team/alice.json` on one workstation, then
run `rgr team compare .ragmir/team/alice.json --local-label christophe` on the other. The report names
version and configuration drift plus local-only, peer-only, and changed files. Confirm the declared
Git commit, Drive revision, or shared folder before choosing a side, then synchronize, ingest, and
compare fresh snapshots. Do not share an actively written `.ragmir/storage/` directory.

If the comparison reports `status=synchronized` together with security advisories, the indexed
bytes and operational configuration match. Review each side with `rgr security-audit`; do not run a
repair or rebuild only because an extractor or permission advisory remains. Ragmir also interprets
2.19.0 through 2.19.2 snapshots from their stored health fields, so an older snapshot that marked an
advisory as `ready=false` can still be compared after upgrading.

## Search stops after updating Ragmir

Run `rgr upgrade --check`, then `rgr upgrade`. The new runtime refuses an incompatible index instead
of reading an untrusted layout. A required replacement is built in an isolated generation and only
activates after validation; the previous valid index is never deleted first. Rerun the command after
an interruption to resume. For a long-running host, keep the already loaded runtime serving, then
restart or cut over after the upgrade reports `status=current` and `ready=true`.

`privacyCompliant=false` and `advisory=...` can accompany `status=current`. Retrieval is compatible,
but a separate local control needs review. Run `rgr security-audit` instead of deleting a healthy
index.

## Strict audit fails

Run `rgr security-audit --strict`. It reports the exact local control that conflicts with strict mode, including ignored state, redaction, MCP bounds, and external extractors.

## Chat or audio is not ready

Run `rgr chat doctor` or `rgr audio --doctor`. Normal offline use requires the optional public models to be present already.

Canonical source: [docs/troubleshooting.md](https://github.com/jcode-works/jcode-ragmir/blob/main/docs/troubleshooting.md).

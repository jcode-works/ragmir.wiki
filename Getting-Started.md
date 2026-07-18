# Getting started

This guide takes a repository from no Ragmir state to verified cited context for a coding agent or
script. Ragmir requires Node.js 22 or later, indexes selected files locally, and keeps generated
state under the ignored `.ragmir/` directory. The default `local-hash` path performs ingestion and
retrieval offline.

## 1. Install Core in the repository

With pnpm:

```bash
pnpm add -D @jcode.labs/ragmir
```

With npm:

```bash
npm install --save-dev @jcode.labs/ragmir
```

At a pnpm workspace root, use `pnpm add -Dw`; otherwise install Ragmir in the package that owns the
source files. The examples below use `pnpm exec rgr`. Replace it with `npx rgr` in an npm project.
Core does not install the optional Chat or TTS packages. Add either package separately only when the
workflow needs local answer generation or audio rendering.

## 2. Initialize local state

```bash
pnpm exec rgr setup --agents codex
```

Setup creates `.ragmir/config.json`, adds the local state directory to Git ignore rules, prepares the project runner, and installs the selected project-scoped agent helper. Replace `codex` with a comma-separated list such as `claude,codex,kimi,opencode,cline`. Omitting `--agents` installs helpers for every supported agent; use `rgr init` instead when a script only needs basic CLI or TypeScript configuration. Core uses the offline `local-hash` retrieval provider unless semantic retrieval is selected explicitly.

## 3. Select the evidence

Add only the paths the knowledge base should search. Entries may be files, directories, globs, or `!` exclusions.

```bash
pnpm exec rgr sources add "docs/**/*.md" "src" "!docs/archive/**"
pnpm exec rgr sources list
```

Use separate Ragmir bases when parts of a monorepo have different trust boundaries or unrelated knowledge. `rgr bases` shows which base is active from the current directory.

## 4. Preview before indexing

Preview applies the active extraction, redaction, and chunking rules without writing an index.

```bash
pnpm exec rgr preview --path docs --max-files 5 --max-chunks 3
```

Review the source paths, redacted text, structural context, citations, and chunk-size summary. Adjust the source list or configuration before continuing if the preview includes material that should not be retrievable.

## 5. Ingest and search

```bash
pnpm exec rgr ingest
pnpm exec rgr search "Which decision changed the rollout?" --top-k 5
```

Ingestion is incremental. Each result identifies the source file and indexed chunk, with line ranges and PDF pages when available. Use `--compact` for a smaller machine-readable handoff or `--json` in automation.

## 6. Verify the knowledge base

```bash
pnpm exec rgr doctor
pnpm exec rgr audit --unsupported
pnpm exec rgr security-audit
```

- `doctor` checks setup, index freshness, and local integrations.
- `audit --unsupported` compares configured sources with the index and reports skipped files.
- `security-audit` checks ignored state, redaction, retrieval bounds, and other local controls.

After updating the package, check compatibility before retrieval with the new runtime:

```bash
pnpm exec rgr upgrade --check
pnpm exec rgr upgrade
```

The second command only rebuilds when required. It writes an incompatible replacement to a separate
generation, validates it, and activates it atomically without deleting the current valid index
first. Ordinary source edits only need incremental `ingest`. A `current` result can still include a
non-blocking privacy advisory; inspect it with `rgr security-audit` without deleting the index.

## Supported content

Ragmir handles common project and knowledge-base material:

- Markdown, plain text, source code, configuration, logs, CSV, JSON, JSONL, and YAML;
- PDFs with page-aware citations and optional local OCR for blank pages;
- DOCX, PPTX, XLSX, OpenDocument files, EPUB, HTML, RTF, email, and notebooks;
- additional text extensions explicitly configured by the project.

Images and legacy `.doc` files need an explicitly configured local extractor. Ragmir does not claim universal binary support, so use `audit --unsupported` to see exactly what was skipped and why.

## Choose the next interface

| Goal | Continue with |
| --- | --- |
| Operate the index from a terminal or script | [[CLI Reference]] |
| Adapt a complete project workflow | [[Use Cases]] |
| Give a coding agent or script bounded cited passages | [[Agent Integration]] |
| Embed retrieval in a script or stateful Node.js worker | [[TypeScript API]] |
| Tighten local privacy controls | [[Security Hardening]] |
| Generate answers with an optional local model | [[Offline Chat]] |
| Render a local audio brief | [[Offline TTS]] |

The repository [README](https://github.com/jcode-works/jcode-ragmir#readme) is the canonical source for installation, supported content, and current workflows.

# CLAUDE.md

Guidance for Claude Code (claude.ai/code) when working in this repository.

## What this is

**codebase-memory-mcp** is a code-intelligence engine for AI coding agents, written in
**pure C11** (rewritten from Go in v0.5.0) and shipped as a single static binary for
macOS/Linux/Windows. It indexes repositories into a SQLite-backed knowledge graph
(functions, classes, call chains, HTTP routes, K8s resources) via 158 vendored
tree-sitter grammars plus a "Hybrid LSP" type-resolution layer
(Python/TS/JS/PHP/C#/Go/C/C++/Java/Kotlin/Rust), and exposes the graph through
**14 MCP tools** over **stdio JSON-RPC 2.0**. No LLM and no runtime library
dependencies — everything (sqlite3, yyjson, mimalloc, xxhash, tre, zstd, lz4, nomic
embedding vectors, grammars) is vendored and compiled in. Indexing and queries run
fully locally, but the binary is not network-silent: `initialize` launches a
background `curl` check against the GitHub releases API, the installer/updater
downloads via `curl`, and the optional graph UI serves HTTP on localhost:9749.

## Layout

```
src/main.c            Entry point: MCP stdio server + subcommands (cli, install, uninstall, update, config, hook-augment)
src/mcp/              MCP server — TOOLS[] array in mcp.c defines all 14 tools
src/store/            SQLite graph storage (WAL, FTS5 w/ cbm_camel_split tokenizer, Louvain)
src/pipeline/         Multi-pass indexing (pass_*.c: definitions, calls, usages, k8s, githistory, …)
src/cypher/           Read-only openCypher subset: lexer → parser → planner → executor
src/discover/         File discovery (.gitignore, .cbmignore, symlink skipping)
src/watcher/          Background auto-sync (git polling)
src/cli/              Agent install/config for 11 coding agents + hooks
src/ui/               Embedded HTTP server for 3D graph UI (localhost:9749)
src/foundation/       Arena/slab allocators, hash table, logging, platform compat
src/{semantic,simhash,git,graph_buffer,traces}/  Embeddings/scoring, near-clone LSH, git context, batch buffer, runtime traces
internal/cbm/         Tree-sitter AST extraction engine + grammar_*.c (158 grammars) + vendored ts_runtime/lz4/zstd
vendored/             sqlite3, yyjson, mimalloc, xxhash, tre, nomic vector blob
graph-ui/             React 19 + Three.js (react-three-fiber) frontend, Vite + Vitest, npm (package-lock.json)
tests/                All C tests (test_*.c) + tests/repro/ (RED-by-design bug-repro board)
scripts/              build/test/lint/security scripts — the single source of truth used by CI
pkg/                  Distribution packaging (npm, pypi, homebrew, scoop, winget, chocolatey, aur, go, glama)
Makefile.cbm          The build system (invoked as `make -f Makefile.cbm …`)
```

## Commands

Prerequisites: gcc/clang + g++, make, zlib, git (`apt install build-essential zlib1g-dev git`)
— git history parsing and the auto-sync watcher shell out to `git`.
Optional: libgit2 (auto-detected via pkg-config; falls back to `popen("git log …")`),
Node.js 22+ for graph-ui.

```bash
scripts/build.sh                 # production binary → build/c/codebase-memory-mcp
scripts/build.sh --with-ui       # builds graph-ui, embeds assets, links UI variant
scripts/test.sh                  # clean + build + run ALL tests with ASan+UBSan
scripts/lint.sh                  # clang-tidy + cppcheck + clang-format + no-skips check
scripts/lint.sh --ci             # skip clang-tidy (what PR CI runs)
make -f Makefile.cbm security    # 8-layer security audit (allowlist, strings, fuzz, …)
scripts/clean.sh                 # remove build artifacts
```

- The full test build compiles all 158 grammar files + vendored deps into one
  `build/c/test-runner` — it takes many minutes cold. CONTRIBUTING cites ~2040 test
  cases; the README badge says 5604.
- **Gotcha (verified):** `make -f Makefile.cbm test-foundation` (the "fast" target)
  currently fails to link — `tests/test_main.c` unconditionally registers every suite
  and foundation code references mimalloc/tree-sitter symbols not in that link line.
  Use `scripts/test.sh`.
- CLI smoke check without an agent: `build/c/codebase-memory-mcp cli list_projects`
  or `echo '{}' | build/c/codebase-memory-mcp` (should emit JSON).
- graph-ui: `cd graph-ui && npm run dev|build|test` (Vitest).

## Architecture

- **Transport:** stdio JSON-RPC 2.0. `stdout` is reserved for MCP responses; all
  logging goes to `stderr` (level via `CBM_LOG_LEVEL`). Never print to stdout in
  server code paths.
- **Tools** (the `TOOLS[]` array in `src/mcp/mcp.c`): `index_repository`,
  `search_graph`, `query_graph` (Cypher subset), `trace_path`, `get_code_snippet`,
  `get_graph_schema`, `get_architecture`, `search_code`, `list_projects`,
  `delete_project`, `index_status`, `detect_changes`, `manage_adr`, `ingest_traces`.
  Every tool is also callable as `codebase-memory-mcp cli <tool> '<json>'`.
- **Indexing:** RAM-first pipeline (LZ4-compressed reads, in-memory SQLite, single
  dump at end). Tree-sitter pass runs for all languages; Hybrid LSP pass
  (`src/pipeline/pass_lsp_cross.c`, `internal/cbm/lsp_all.c`) refines call edges for
  Python/TS/JS/PHP/C#/Go/C/C++/Java/Kotlin/Rust.
- **Persistence:** SQLite DBs in `~/.cache/codebase-memory-mcp/` (override:
  `CBM_CACHE_DIR`). Optional team artifact `.codebase-memory/graph.db.zst` committed
  to indexed repos.
- **Env vars:** `CBM_CACHE_DIR`, `CBM_LOG_LEVEL` (debug/info/warn/error/none),
  `CBM_WORKERS` (1–256), `CBM_DIAGNOSTICS=1` (NDJSON memory trajectory to $TMPDIR),
  `CBM_DUMP_VERIFY_MIN_RATIO`, `CBM_DOWNLOAD_URL`; `CBM_SKIP_PERF=1` skips
  timing-sensitive test phases (CI sets this on PRs).

## Conventions & gotchas

- **C11, `-Wall -Wextra -Werror`.** Exception: vendored grammar/ts_runtime code is
  compiled with `-w`. C++14 only for `internal/cbm/preprocessor.cpp`.
- **Format:** `.clang-format` — LLVM base, K&R braces, 4-space indent, 100 columns,
  right-aligned pointers (`const char *name`). **clang-tidy runs with ALL checks and
  `WarningsAsErrors: '*'`** (specific checks disabled with written rationale in
  `.clang-tidy`); `scripts/check-nolint-whitelist.sh` gates any new `NOLINT`.
- **No-skips test policy:** tests must PASS or FAIL. A plain `SKIP()` fails
  `scripts/check-no-test-skips.sh` (run by lint); only `SKIP_PLATFORM()` / `#ifdef`
  gating is allowed for genuinely platform-specific tests.
- **Security allowlist:** any new `system()`, `popen()`, `fork()`, or network call
  must be justified and added to `scripts/security-allowlist.txt`, or the security
  audit fails.
- **Allocators differ by build:** production links mimalloc (`MI_OVERRIDE=1`) and
  binds tree-sitter to it (`CBM_BIND_TS_ALLOCATOR=1`); the test build is plain
  CRT + ASan/UBSan. Don't mix assumptions. TRE regex is Windows-only (POSIX uses
  system `<regex.h>`).
- **DCO required on every commit:** `git commit -s` — CI (`dco.yml`,
  `scripts/check-dco.sh`) rejects unsigned commits. Conventional commit format:
  `type(scope): description` (e.g. `fix(store): set busy_timeout before WAL`).
- **PR policy (CONTRIBUTING.md):** issue-first for anything non-trivial; one issue
  per PR, <500 lines preferred; C code only (no Go); MCP tool surface, pipeline
  passes, build system, and CI changes need prior maintainer approval.
- **Pre-commit hooks:** activate with `git config core.hooksPath scripts/hooks`
  (runs lint + security audit + full test build — heavy).
- Custom file-extension mapping is data-driven: `.codebase-memory.json` (per-repo) /
  `~/.config/codebase-memory-mcp/config.json`, key `extra_extensions`.
- Infra languages (Dockerfile/K8s/Kustomize) follow the *infra-pass* pattern
  (detect in `pass_infrascan.c`, extract in `internal/cbm/extract_k8s.c`) — do not
  add tree-sitter grammars for them.

## CI (.github/workflows/)

- `pr.yml` — on PRs to main: security audit + lint (`scripts/lint.sh --ci`, i.e. no
  clang-tidy) + full test matrix with `skip_perf`. Branch protection requires the
  `dco` and `ci-ok` contexts.
- `_build/_lint/_security/_smoke/_soak/_test.yml` — reusable `workflow_call` pieces.
  Test matrix: ubuntu x64/arm64, macos-14/15-intel, Windows via msys2 CLANG64;
  ASan+UBSan everywhere except native ARM64 Windows (`SANITIZE=`).
- `dry-run.yml` — manual full pipeline (lint → test → build → smoke/soak) before
  releases; `release.yml` — manual, builds all platforms with SLSA provenance,
  cosign signatures, VirusTotal scans.
- `codeql.yml` (push/PR to main), `scorecard.yml` (weekly), `dco.yml` (every push/PR),
  `pages.yml` (docs), `stale.yml` (daily).
- `smoke.yml`/`fast-repro.yml`/`bug-repro.yml` run on `qa/**` branch pushes or
  manually; `nightly-soak.yml` is actually weekly (Sunday 02:00 UTC).
  `tests/repro/` is a non-gating, RED-by-design bug board (`make test-repro` exits
  non-zero while any known bug still reproduces — that is expected).

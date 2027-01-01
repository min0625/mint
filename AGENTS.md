# Agent Guidelines

Mint is a minimalist LLM-powered translation CLI written in Go.
See [README.md](./README.md) for full project overview.

## Installation

End-user install methods (Homebrew, pipx, npm, one-liner scripts, manual download) are documented
in [README.md](./README.md). The install scripts live at [script/install.sh](./script/install.sh)
(macOS/Linux) and [script/install.ps1](./script/install.ps1) (Windows PowerShell).

For local development, build from source with `make build` (see below) or:

```bash
go install github.com/min0625/mint/cmd/mint@latest   # Go 1.27.5+; binary → $GOPATH/bin
```

## Build & Test Commands

```bash
make build        # compile → bin/mint (CGO_ENABLED=0, trimpath, ldflags injected)
make test         # go test -race -failfast ./... (use this to watch output; prek buffers it)
make lint         # golangci-lint (only new violations since HEAD)
make fix          # go mod tidy, golangci-lint --fix, tidy again, then re-runs lint
make check        # every prek hook over all tracked files (CI gate); may rewrite
                  #   files -- the formatting fixer hooks run here too
make check-tidy   # verify go.mod/go.sum are tidy
make release-snapshot  # goreleaser release --snapshot --clean (test release locally)
```

Tool versions are pinned in [mise.toml](./mise.toml) (Go, golangci-lint, gitleaks, goreleaser and prek).
Run `mise install` to set up the exact toolchain. [.pre-commit-config.yaml](./.pre-commit-config.yaml)
is the single source of truth for what gets checked: `prek` runs it on `git commit` (staged files),
and `make check` runs the same hooks over **all** tracked files, which is what CI runs. `check-tidy`,
`lint` and `test` are hooks in there too — `make check` must never be used as a hook entry, since it
runs prek and would recurse. The hygiene checks come from `repo: builtin` — prek's own Rust
implementations, versioned with prek itself rather than a `rev:` pin, and unreadable by upstream
`pre-commit`. The `gitleaks` hook scans only *staged* changes, so it always passes in CI; the
`gitleaks-history` hook scans the commits already made, which is what CI can see. GitHub secret
scanning push protection is the server-side net.

`mise.lock` holds the checksums. To upgrade a tool, change its version in `mise.toml`, run
`mise lock`, and commit both files; CI installs with `--locked` and fails if they disagree. For Go,
change the `go` directive in `go.mod` too: Mint is a tool, so it supports only the Go version that
builds the releases. Dependabot does not cover mise, so these upgrades are manual.

`min_version` in `mise.toml` is the oldest mise release that reads the format of `mise.lock`;
older releases install tools without checking the checksums. Raise it when
`mise lock --upgrade` moves the file to a newer format.

Install the tools that hooks need with mise, so that CI caches them. CI does not cache remote
hook repositories.

Do not edit files until a commit finishes: prek takes unstaged edits out of the working tree while
the hooks run, and an edit saved in that time can be lost for good. If a commit was killed and
unstaged edits are missing, restore them with `git apply ~/.cache/prek/patches/<file>.patch`.

## CI

- `.github/workflows/check.yml`: `make check` on pull requests and `main` (the `main` run fills the
  Go cache that pull requests read)
- `.github/workflows/coverage.yml`: `make cover` and Codecov upload on pull requests, `main` and
  `v*` tags (needs the `CODECOV_TOKEN` secret)
- `.github/workflows/codeql.yml`: CodeQL analysis for Go and the workflow files
- `.github/workflows/verify-lockfile.yml`: `actions.lock` verification on pull requests and `main`
- `release.yml`, `publish-pypi.yml` and `publish-npm.yml`: see [Distribution](#distribution)

After changing any `uses:`, or adding or renaming a workflow, run `gh actions-lock` and commit
`.github/workflows/actions.lock`; never edit that file by hand. It needs `gh auth login`. The
dev container installs it; elsewhere, run `gh extension install github/gh-actions-lock` once.

Dependabot (`.github/dependabot.yml`) opens monthly pull requests for action updates: one for
all minor and patch updates, and one for each major update. Each also updates `actions.lock`.

Before opening or updating a PR, run `make check NEW_FROM_REV=origin/main`, the same check as CI:
the git hooks lint only the files changed in each commit, while CI lints every file changed in the
PR.

## Distribution

Mint is published to PyPI as `mint-ai` and to npm as `mint-ai` (the command stays `mint`).
Wheels wrap the goreleaser-built binaries; the assembly script and per-platform packaging
live under [pypi/](./pypi/) (`build_wheels.py`) and [npm/](./npm/). For local wheel-build/test
steps see [pypi/](./pypi/).

**Release trigger:** push a tag matching `v*.*.*` → `release.yml` builds multi-platform
binaries → `publish-pypi.yml` assembles wheels and uploads to PyPI, and `publish-npm.yml`
publishes the npm packages (both run on `workflow_run` after Release succeeds). The Homebrew
cask in `min0625/homebrew-tap` is updated by goreleaser itself (see `homebrew_casks` in
[.goreleaser.yaml](./.goreleaser.yaml)).

## Project Layout

```
cmd/mint/main.go                     # entry point; cobra root command; viper config wiring
internal/llm/llm.go                  # Completer interface for LLM backends
internal/llm/writer.go               # TrailingNewlineWriter shared by provider backends
internal/httpx/httpx.go              # shared tuned *http.Client used by every provider
internal/provider/
  config.go                          # Config struct; provider validation
  provider.go                        # NewCompleter factory function
  googlegenai/google_genai.go        # Google Gemini HTTP client (implements Completer)
  openai/openai.go                   # OpenAI GPT HTTP client (implements Completer)
  anthropic/anthropic.go             # Anthropic Claude HTTP client (implements Completer)
script/install.sh, install.ps1      # end-user one-liner install scripts (macOS/Linux, Windows)
docs/manual-testing.md               # manual test cases for humans and AI agents
npm/, pypi/                          # npm / PyPI packaging that wraps the released binaries
testdata/sample.txt                  # long-form input used in tests and token-usage measurements
bin/mint                             # compiled binary (gitignored)
.goreleaser.yaml                     # GoReleaser multi-platform release configuration
.github/workflows/release.yml        # GitHub Actions: triggered on v*.*.* tag push
```

## Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `MINT_PROVIDER` | LLM provider: `google-genai`, `openai`, `anthropic` | Yes | — |
| `MINT_API_KEY` | API key for the chosen provider; optional when `MINT_BASE_URL` is set | Conditional* | — |
| `MINT_BASE_URL` | Custom API base URL (domain only; each provider appends its own path); use with `openai` to target any OpenAI-compatible endpoint — local servers (Ollama `http://localhost:11434`, LM Studio `http://localhost:1234`, llama.cpp `http://localhost:8080`) or hosted services (OpenRouter, Groq, DeepSeek); optional for cloud providers to point to a proxy | Conditional* | Provider default |
| `MINT_MODEL_NAME` | LLM model name to use | Required when `MINT_BASE_URL` is set; optional otherwise | Provider default** |
| `MINT_TARGET_LANG` | Target language(s) - single or comma-separated (e.g. `en`, `en,zh-TW,ja`) | Optional | System locale or `en` |
| `MINT_VERBOSE` | Set to `true` to enable verbose diagnostic output to stderr (equivalent to `--verbose`) | Optional | `false` |

**Conditional:* `MINT_API_KEY` required when using the default endpoint; optional when `MINT_BASE_URL` is set (proxy handles auth).*
**Default models:* `google-genai`: `gemini-3.1-flash-lite`, `openai`: `gpt-4o-mini`, `anthropic`: `claude-haiku-4-5`.*

## Documentation

- **Manual test cases** — [docs/manual-testing.md](./docs/manual-testing.md) lists end-to-end CLI cases (with expected output and verbose diagnostics) that AI agents and humans can run to verify behavior; keep it in sync when CLI behavior, flags, or error messages change.
- **Multilingual README sync** — **all** README variants must be kept in sync: `README.md` (English, the canonical source) and every `README.<locale>.md` translation. [LANGUAGES.md](./LANGUAGES.md) is the authoritative list of variants — consult it first to confirm the full set, since new languages are added over time. Whenever one README is updated, apply the equivalent change to *every* other variant listed there. New README language variants follow the pattern `README.<locale>.md`.
- **Language list** — the list of available languages lives **only** in [LANGUAGES.md](./LANGUAGES.md). Each README links to it with a single static line, written **in that README's own language** (e.g. English: `🌐 Other languages`; Traditional Chinese: `🌐 其他語言`). This line never changes when languages are added. To add a language: create `README.<locale>.md` and add one entry to `LANGUAGES.md` — do **not** add a per-language switcher row to every README.
- **Absolute URLs in README headers** — `README.md` is shipped as the PyPI long-description and the npm package readme. PyPI does **not** rewrite relative links, so the `LANGUAGES.md` link in each README must be an **absolute** GitHub URL (`https://github.com/min0625/mint/blob/main/LANGUAGES.md`). Links *inside* `LANGUAGES.md` may stay relative — that file is GitHub-only (not packaged into PyPI/npm).

## Conventions

- **CGO disabled** — keep the binary fully static (`CGO_ENABLED=0` in Makefile).
- **Single binary** — no config files; API keys come from environment variables only.
- **Pipe-friendly** — translation input via args or stdin; results to stdout; errors to stderr.
- **Unix philosophy** — do one thing well; composable with `grep`, `sed`, `xargs`, etc.
- **No unnecessary dependencies** — keep `go.mod` minimal.
- Lint is checked only for *new* violations (`--new-from-rev=$(NEW_FROM_REV)`, default `HEAD`; CI passes
  `HEAD^`, which is `main` before the change). `make lint` and `make fix` hard-fail if that revision does not resolve (shared
  `check-rev` guard). `golangci-lint` itself fails closed there — it warns, reports every issue in the
  repo, and exits 1 — so the guard buys a readable error, not safety. The pre-commit hook already runs
  lint on every commit, so running it by hand is only needed to re-check a different rev.
- Lint config changes do not require fixing the whole codebase. `whole-files: true` +
  `--new-from-rev` is a ratchet: a PR fixes the lint of the files it touches, and untouched
  files carry their debt until someone edits them. After changing `.golangci.yaml`, run
  `golangci-lint run ./...` once (no `--new-from-rev`) to see how much debt the change adds
  repo-wide — read the number, don't fix it. Formatter findings are the exception: apply
  `golangci-lint fmt ./...` repo-wide, since a half-formatted tree contradicts its own config.
- `.golangci.yaml` is not self-contained. `whole-files: true` needs one of the `--new*` modes and
  is silently inert without one, so copying the file into another repo without the `--new-from-rev`
  harness means the whole backlog lands at once — measured at 40–184 issues/KLOC on third-party
  Go. Port the Makefile targets with it, or expect to start from a clean tree.
- **Release workflow** — push a tag matching `v*.*.*` to automatically trigger GoReleaser CI; creates GitHub Release with multi-platform binaries.
- **Local snapshot testing** — run `goreleaser release --snapshot --clean` to validate build configuration before publishing.

## Key Design Decisions

- CLI framework: `github.com/spf13/cobra` — root command with `--target` / `-t` (target language), `--source` / `-s` (source language), and `--verbose` / `-v` (diagnostic output to stderr) flags.
- Configuration: `github.com/spf13/viper` — reads env vars with `MINT_` prefix; no config files.
- LLM backends called directly via raw `net/http` (no heavy SDKs); keeps binary minimal.
- `Completer` interface in `internal/llm/` allows provider backends without breaking changes. `Complete(ctx, system, user, w)` keeps task instructions (`system`) separate from untrusted user input (`user`) so translated content cannot contaminate the instruction context. Each request also embeds a random nonce as a delimiter in the system prompt; the same nonce wraps the user text, preventing injected content from escaping its boundary even if it mimics delimiter syntax. Weaker models that echo the nonce lines back are filtered before the output reaches the caller.
- Language detection: when no source language is given, the input language is inferred — by the LLM in rotation mode, or implicitly by the rewrite prompt for a single target.
- Source language: optional `--source` / `-s` flag (BCP-47 tag); flag-only, no env var (a source is per-input, not a persistent preference). When set it skips detection and anchors the rewrite prompt to translate *from* that language, so cross-language homographs (e.g. French `chat` → English `cat`) and romanized input (e.g. `konnichiwa` → `hello`) are translated rather than treated as already-target text. Empty (the default) preserves the original auto-detect behavior. Pure language-neutral input still passes through unchanged regardless.
- Language-neutral pass-through: if detected language is `neutral`, input is printed unchanged with no translation call.
- Long-input chunking: input over 2000 runes is split at paragraph boundaries (falling back to line breaks, then single whitespace runes — see `cmd/mint/chunk.go`), and each chunk is translated in its own request so no single response can hit the model's output-token cap. Paragraph/line boundaries recognize both `\n` and `\r\n`. Each chunk's original separator (paragraph gap, line break, single space, or nothing) is reprinted verbatim between chunk outputs — the model's own trailing newline is trimmed rather than assumed away, so chunk boundaries never inject or lose whitespace. Rotation-mode detection samples the first chunk that contains letters (falling back to the first chunk); if that sample comes back neutral, a single-chunk document still passes through unchanged, but a multi-chunk document falls back to the first configured target instead of assuming the whole document is neutral. Language-neutral chunks skip the LLM call entirely.
- Same-language behavior: if detected input language matches the target language, the tool performs grammar and spelling correction instead of translation.
- Target language priority: `--target` flag → `MINT_TARGET_LANG` env var → system locale (`$LC_ALL` / `$LC_MESSAGES` / `$LANG`) → `en`.
- Language rotation: `MINT_TARGET_LANG` accepts a comma-separated list (e.g., `en,zh-TW,ja`); when the detected input language matches a tag in the list, the tool translates to the next tag (wraps around). BCP-47 variants sharing the same primary subtag (e.g., `zh-HK` and `zh-TW`) are treated as equivalent.
- Input from positional arg or stdin (auto-detected).

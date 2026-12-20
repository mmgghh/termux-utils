# AGENTS.md

## Purpose
`termux-toolbox` is a Python CLI (`mgt`) that wraps the `termux-*` commands shipped by the `termux-api` package through the Termux:API Android app. Nearly every command is a thin Typer wrapper that translates flags into an argv list and renders text or JSON output. The exception is `sms schedule` / `sms scheduled`, which persists entries locally and uses `termux-sms-send` plus a recurring `termux-job-scheduler` job.

## Stack & Runtime
- Python `>=3.10`, `src/` layout, setuptools build backend (`setuptools>=68`, `wheel`), package name `termux-toolbox`, import package `termux_toolbox`.
- Dependencies (from `pyproject.toml`): `typer>=0.12`, `questionary>=2.0`; dev extra: `pytest>=8.0`.
- Package manager: `pip` (no lockfile, `requirements.txt`, uv/poetry/pdm config, or CI config in the repo).
- Target environment: Termux on Android with the F-Droid Termux:API app (not Play Store) and `pkg install termux-api python`.

## Commands
| Task | Command | Status / basis |
| --- | --- | --- |
| Install (editable + dev) | `pip install -e '.[dev]'` | verified-static — README "Install"; dev extra in `pyproject.toml` |
| Test | `pytest` | verified-static — README "Running tests"; `pytest>=8.0` in `pyproject.toml` |
| Single test | `pytest tests/test_cli.py::test_help_shows_json_flag` | verified-static — standard pytest node ID; test exists |
| Run CLI | `mgt --help` | verified-static — README usage; console script `mgt = termux_toolbox.cli:app` in `pyproject.toml` |
| Build | — | No build command/config documented (setuptools backend is configured; using `python -m build` would be unverified) |
| Lint / Format | — | No linter/formatter configured or documented |
| Typecheck | — | No typechecker configured or documented |

Tests mock every `termux-*` call, so they run anywhere without hardware or permissions. Automated tests cannot catch real flag mismatches; use the manual real-device smoke-test checklist in README for new/changed commands.

## Repository Structure
- `pyproject.toml` — metadata, dependencies, `mgt` entry point, setuptools config.
- `README.md` — install/usage/coverage and manual on-device checklist; `docs/EXAMPLES.md` — examples for every command and flag.
- `src/termux_toolbox/cli.py` — root Typer app; registers top-level commands and sub-apps; root `--json` callback stores `{"json": ...}` in `ctx.obj`.
- `src/termux_toolbox/commands/*.py` — one module per command group: `sensors`, `messaging`, `feedback`, `media`, `device`, `storage`, `dialog`, `system`.
- `src/termux_toolbox/core/exec.py` — only place that runs `termux-*` binaries: `run_termux_api` / `run_termux_api_bytes` (checks `shutil.which`, default 15s timeout, parses stdout as JSON when possible, maps failures/permission errors to `TermuxToolboxError`).
- `src/termux_toolbox/core/errors.py` — `TermuxToolboxError` subclasses and `@handle_errors` decorator (prints `Error: ...` to stderr, exits 1).
- `src/termux_toolbox/core/` output/state helpers: `output.py` — `is_json_mode(ctx)` and `render(data, as_json)`; `scheduled_sms.py` — JSON state file with `fcntl` locking, duration/`--at` parsing, max 3 send attempts.
- `src/termux_toolbox/interactive.py` — builds prompts dynamically from Typer/Click command params and invokes the app via `CliRunner`; requires a real TTY.
- `tests/` — one test module per command/command-group/core module; no `conftest.py`.

## Conventions & Gotchas
- Command pattern: define/reuse a `typer.Typer()` sub-app, decorate callbacks with `@handle_errors`, register with `@<app>.command(...)` (or `app.command(...)` in `cli.py` for top-level commands), accept `ctx: typer.Context`, build an argv list, call `run_termux_api(...)`/`run_termux_api_bytes(...)`, then `render(result, as_json=is_json_mode(ctx))`.
- `--json` is a root callback option and must appear before the subcommand (`mgt --json battery`), not on leaf commands.
- Keep wrapper behavior thin; only diverge when documented (scheduled SMS is the intentional exception).
- Terminal/binary I/O uses `run_termux_api_bytes` (e.g. `saf read`/`write`, `keystore sign`/`verify`); text commands use `run_termux_api`. Don't call `termux-*` binaries directly outside `core/exec.py`.
- Tests patch at the command module's imported name (e.g. `patch("termux_toolbox.commands.messaging.run_termux_api", ...)`) or patch `termux_toolbox.core.exec.shutil.which` / `subprocess.run`. Scheduled-SMS tests must isolate state with `monkeypatch.setenv("TERMUX_TOOLBOX_STATE_DIR", str(tmp_path))` and clamp `messaging.time.time` when testing time behavior.
- Scheduled SMS state lives under `$TERMUX_TOOLBOX_STATE_DIR` if set, otherwise `${XDG_STATE_HOME:-~/.local/state}/termux-toolbox/scheduled_sms.json`. `sms schedule` requires exactly one of `--at`/`--in` resolving to the future, registers fixed job ID `999001` with period `900000`ms (Android's ~15-minute minimum), and retries failures up to 3 times before marking `failed`.
- `sms list` conversation flags are rejected unless `--conversations` is passed. `--conversation-no-order-reverse` alone must inject default sort order `date DESC` because upstream `termux-sms-list` won't forward the flag without a sort order.
- `interactive` checks `sys.stdin.isatty() and sys.stdout.isatty()` and exits 1 without a terminal; commands reading binary stdin (`keystore sign`/`verify`) are awkward in interactive mode.
- Intentional omissions from Termux:API coverage: `termux-sms-inbox`, `termux-callback`, and `termux-sms-list` legacy `-d`/`-n` flags.
- Naming gotcha: folder/repo is `termux-utils`, distribution is `termux-toolbox`, import package is `termux_toolbox`, CLI is `mgt`.
- Python 3.10+ syntax (`X | None`, built-in generics) is used throughout.
- Repo hygiene: do not add or commit `docs/superpowers/` (already git-ignored scratch/specs); do not scan or read any `ignore_me` directory. Do not read or commit `.claude/settings.local.json` (local-only, globally ignored). When a task is done and the repo has changes, remind the user and ask whether to commit and whether to push.

## Verification Checklist
- [ ] `pip install -e '.[dev]'` succeeds in the active environment (only when dependencies need refreshing).
- [ ] `pytest` passes (single test: `pytest tests/test_cli.py::test_help_shows_json_flag`); add/update matching tests under `tests/` for command/core changes, mocking `termux-*` calls.
- [ ] `mgt --help` shows the command/group hierarchy; verify both default text and `mgt --json <command>` output.
- [ ] For on-device commands, run the relevant real-device smoke test from README before relying on flag behavior (automated tests mock the binaries).
- [ ] Confirm `git status` contains no `docs/superpowers/`, secrets, or unrelated artifacts; do not commit unless the user confirms.

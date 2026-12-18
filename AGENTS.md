# AGENTS.md

Loguru-Discord is a typed Python library (3.11+) that forwards [Loguru](https://github.com/Delgan/loguru) records to Discord webhooks through [Clyde](https://github.com/EthanC/Clyde) (`discord-clyde`, imported as `clyde`). It is published to PyPI as `loguru-discord`.

## Commands

The project uses [uv](https://docs.astral.sh/uv/). Run everything through `uv run`.

```console
uv sync --locked --dev            # install
uv run ruff format .              # format
uv run ruff check .               # lint (applies fixes in place; add --no-fix to only report)
uv run ty check                   # type check
uv run python -m pytest           # tests with 100% branch coverage gate
uv run zensical build --clean     # build docs into site/
uv build                          # build sdist and wheel
```

CI (`.github/workflows/workflow.yaml`) runs all of the above on Ubuntu and Windows, plus tox across Python 3.11–3.14 (`uv tool install tox --with tox-uv`, then `uv run tox`). Run every check before calling a change finished.

`pyproject.toml` adds `--cov-fail-under=100` to every pytest run, so a partial run fails on coverage. Pass `--no-cov` when running a single file or test:

```console
uv run python -m pytest tests/loguru_discord/test_sink.py --no-cov -k rich
```

## Layout

| Path | Purpose |
| --- | --- |
| `loguru_discord/_payload.py` | `PayloadConfig` (shared constructor options, webhook template, suppression, payload building) and `DeliveryRecord` |
| `loguru_discord/_delivery.py` | `delivery_active` context variable that guards against logging feedback |
| `loguru_discord/sink.py` | `DiscordSink`, a synchronous `logging.Handler` |
| `loguru_discord/async_sink.py` | `AsyncDiscordSink`, `DeliveryStatistics`, `BufferOverflowError` |
| `loguru_discord/intercept.py` | `Intercept`, routes standard-library logging into Loguru |
| `loguru_discord/*.pyi` | Hand-written stubs shipped with the package |
| `tests/loguru_discord/` | Test suite; `*_probe.py` files are scripts run in subprocesses |
| `docs/`, `zensical.toml` | Zensical site published to https://loguru-discord.e3n.im/ |

## Rules that are easy to break

### Constructor options live in several places

The shared keyword arguments are repeated in `PayloadConfig.__init__`, `DiscordSink.__init__`, `AsyncDiscordSink.__init__`, `sink.pyi`, and `async_sink.pyi`. When adding, renaming, or changing the default of an option, update all five, both constructor docstrings, and the usage docs in `docs/`. New public names also go in `__init__.py`, `__init__.pyi`, and `__all__`.

### Feedback guard

Webhook delivery can itself produce standard-library log records (from the HTTP stack), which `Intercept` would route back into the sink. Any code path that performs webhook I/O or calls a user callback must set `delivery_active` to `True` and reset it in a `finally` block. `Intercept.handle` checks the guard before taking the handler lock; keep that order, because it prevents a lock-order deadlock with Loguru's queue.

### AsyncDiscordSink

- The constructor does no network I/O and reads no files. Avatar modification happens in `start()`.
- `write()` never waits. It admits or drops under `_lock`, and overflow drops the newest record.
- Do not create tasks or invoke callbacks while holding `_lock`. Eager task factories run coroutines immediately and would reenter it.
- Internal tasks and loop callbacks are created with `context=Context()` so they do not inherit the caller's `delivery_active` state.
- `start()`, `complete()`, and `aclose()` must run on the owning event loop. `write()` and `stop()` are thread-safe.
- Counters must stay consistent: every accepted record ends as sent or failed, including records abandoned at shutdown.

### Message limits

Plain output allows 2,000 characters including the code-block fences. It highlights the first whole-word level name through `Markdown.ansi` in an `ansi` code block; when the highlighted body exceeds 2,000 characters, the plain fence is used instead. Rich bodies and attachments never contain ANSI codes. Rich output allows 4,000 characters and `clyde.constants.MESSAGE_TEXT_MAX_SIZE` UTF-8 bytes across heading, body, and footer. Anything larger is sent as a `message.txt` attachment containing the raw text without fences. Tests cover each boundary at -1, 0, and +1, with multi-byte characters.

## Tests

- Tests never reach the network. The `deliveries` fixture in `tests/conftest.py` replaces `Webhook.execute` and captures validated payloads; transport tests patch `clyde.webhook.Session.send`. Use the placeholder URL from the `webhook_url` fixture.
- Add sinks through the `add_sink` fixture. It sets `catch=False` so delivery errors fail the test, and it removes handlers afterwards.
- Behavior that could deadlock or recurse is tested in a subprocess with a timeout (`transport_probe.py`, `deadlock_probe.py`, launched with `python -m` from the repository root). Follow that pattern rather than risking a hung test run.
- Coverage is branch coverage at 100%. Cover new branches with tests; do not add `# pragma: no cover`.
- `xfail_strict` is on.

## Style

- Ruff formats with `skip-magic-trailing-comma` and LF line endings, and lints import order (`I`) and docstrings (`D`, pep257 convention). Tests are exempt from `D`.
- Public docstrings use Google-style `Args:` sections; mkdocstrings renders them on the reference pages, so they are user-facing documentation.
- Annotate everything. The package ships `py.typed`, and `ty check` must pass.
- `msgspec` and `niquests` are imported but arrive transitively through `discord-clyde`. Declare a dependency in `pyproject.toml` before relying on anything Clyde does not already pull in.

## Documentation

Usage guides are `docs/index.md`, `docs/sink.md`, `docs/async_sink.md`, and `docs/transport.md`; the API reference sections are generated from docstrings. Update them in the same change as the behavior they describe. Preview with `uv run zensical serve`. `site/` is ignored by Git. See `.github/CONTRIBUTING.md` for Pages deployment.

## Commits and releases

- Subjects follow `Type(Scope): Summary`, capitalized and imperative, for example `Feat(Sink): Add optional thread ID argument` or `Fix(Intercept): Apply level mappings without mutating records`. Types in use: `Feat`, `Fix`, `Docs`, `Test`, `Chore`.
- A release is a `Chore(Release): Bump version to X.Y.Z` commit that changes `version` in `pyproject.toml` and the matching entry in `uv.lock` (run `uv lock`). Do not bump the version as part of a feature or fix.
- Do not force-push pull request branches.

# Contributing

## Before You Start

- Read [`README.md`](README.md) or [`README_EN.md`](README_EN.md) first.
- Check [`CHANGELOG.md`](CHANGELOG.md) for release-facing changes and [`RELEASING.md`](RELEASING.md) if your change affects the public release process.
- Install any managed CLI you plan to exercise locally before testing it with `doctor`, `switch`, or `run`.
- Use the GitHub issue templates when reporting bugs or requesting features.
- Open an issue or discussion before large behavior changes.
- Keep the CLI surface compatible unless the change is explicitly intended.

## Where to make changes

The CLI runs directly from [ccsw.py](ccsw.py) with Python 3.9+ and the standard library. There is no build step. For shell behavior, check [bootstrap.sh](bootstrap.sh) as well. For example, the shell expands `ccsw op` to `claude op`, while Python expects the tool name.

| Change | Tests to inspect |
| --- | --- |
| Shell functions and startup files | [Bootstrap](tests/test_bootstrap.py) |
| Argument parsing, switching and recovery | [CLI smoke tests](tests/test_cli_smoke.py) and [product behavior](tests/test_cli_productization.py) |
| Codex provider settings and transport | [Configuration](tests/test_codex_config.py) and [WebSockets](tests/test_codex_websockets.py) |

Use the isolated fixtures in [tests/support.py](tests/support.py) when testing changes that write configuration. Keep real CLI state and credentials out of test output.

## Development Workflow

1. Create a feature branch.
2. Make focused changes.
3. Add or update automated tests for every behavior change.
4. Run the verification commands below.
5. Open a pull request with a concise summary, verification notes, and any risks. The repository PR template already asks for exactly that information.

## Verification

Run the minimum suite:

```bash
bash bootstrap.sh --dry-run
python3 ccsw.py -h
python3 -m unittest discover -s tests -q
```

For CLI-level changes, also run:

```bash
python3 -m unittest -q tests.test_bootstrap tests.test_cli_smoke
```

If your change only touches docs, community-health files, or workflow metadata, you can usually skip the unittest suite and instead verify the affected docs/examples plus any changed workflow files. Be explicit in the PR about what you did and did not run.

For docs-only changes to the public repo, run the lightweight docs consistency workflow locally where practical, or mirror its checks before opening the PR: public docs should link the release docs, keep localized quickstarts aligned, and avoid stale wording.
When the README surface changes, keep the visible top structure aligned across all public README variants: banner, language switcher, feature overview, AI-assisted install prompt, manual install, first-provider setup, core commands, and links to support / security / release docs.
The AI-assisted install prompt is a primary user path, not extra background. Keep it visible, and fold only longer compatibility notes or lower-frequency reference material.

Check every `README*.md`, including [Traditional Chinese](README_ZH_TW.md), when changing examples or navigation. Compare the language links, verify filenames on a case-sensitive filesystem, and run `git diff --check`. Check shortcuts against the shell functions and flags against the Python parser.

## Coding Guidelines

- Keep implementations simple and fail closed on ambiguous state.
- Prefer reusing existing helpers over adding parallel logic.
- Treat docs as product surface: update `README*.md`, `CHANGELOG.md`, `RELEASING.md`, and relevant `.github` templates/workflows when public behavior changes.
- Document `doctor --json` as newline-delimited JSON with one payload per tool, not as a single wrapped document.
- When writing shell examples, make it explicit that generated `~/.ccswitch/*.env` files are POSIX shell snippets; non-POSIX shells should translate the emitted exports instead of sourcing those files directly.
- Use env refs by default for secrets. Avoid introducing new plaintext-secret storage paths.
- Keep community-health files and automation simple: issue/PR templates, CODEOWNERS, Dependabot, CI, and CodeQL should stay easy to audit.

## Pull Request Notes

Please include:

- a short summary of the change
- why it changed
- exact verification commands you ran
- any remaining risks or follow-up work
- whether `CHANGELOG.md` or `RELEASING.md` needed updates

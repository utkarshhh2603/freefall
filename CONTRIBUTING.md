# Contributing

Thanks for helping. A few rules keep this project safe to run on people's machines.

## Setup

```bash
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -e ".[dev]"
.venv/bin/python -m pytest
```

### Windows development

What to install, once:

```powershell
winget install --id Python.Python.3.12 -e
winget install --id Rustlang.Rustup -e
winget install --id Microsoft.VisualStudio.BuildTools -e --override "--passive --wait --norestart --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
```

The Build Tools install asks for administrator rights and takes several minutes. Then open a new PowerShell window,
so `rustup` is on PATH, and install the pinned toolchain:

```powershell
rustup toolchain install 1.98.1 --component clippy,rustfmt
```

Rust needs the MSVC linker from the C++ Build Tools; without it nothing builds (`linker link.exe not found`). If
winget lists Build Tools 2022 as installed but its installer exits with code 1, check what is really there:
`& "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe" -products * -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 -property installationPath`.
If that prints nothing, install the newer package above instead. `x86_64-pc-windows-msvc` is the host target, so
it is already there.

Clone with LF line endings. Git for Windows checks out CRLF by default (`core.autocrlf=true`), and then
`ruff format --check` fails on every Python file:

```powershell
git clone -c core.autocrlf=false https://github.com/walidboulanouar/freefall
```

From the checkout in PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m pytest
```

`make` is not on Windows. These run the same checks as the CI targets:

| Target | PowerShell |
| --- | --- |
| lint tools (`make tools`, Python part) | `py -3.12 -m venv .tools\venv`, then `.\.tools\venv\Scripts\python.exe -m pip install --require-hashes -r scripts\ci\requirements-tools.txt` |
| `make ci-style` | `.\.tools\venv\Scripts\ruff.exe check .`, `.\.tools\venv\Scripts\ruff.exe format --check .`, `cargo +1.98.1 fmt --manifest-path clients/Cargo.toml --all -- --check` |
| `make test-windows` | `cargo +1.98.1 test --locked --manifest-path clients/Cargo.toml -p freefall-windows` |
| `make check-windows` | `$env:RUSTFLAGS = "-D warnings"; cargo +1.98.1 check --locked --manifest-path clients/Cargo.toml --workspace --all-targets --target x86_64-pc-windows-msvc; $env:RUSTFLAGS = $null` |
| `make ci-rust` | `cargo +1.98.1 clippy --locked --manifest-path clients/Cargo.toml --workspace --all-targets -- -D warnings` (on a Windows host this is also the Windows-target clippy), then `$env:FREEFALL_PYTHON = (Resolve-Path .venv\Scripts\python.exe).Path; cargo +1.98.1 test --locked --manifest-path clients/Cargo.toml`, then `cargo +1.98.1 test --locked --release --manifest-path clients/Cargo.toml -p freefall-gate --test backtracking` |

`ruff` is not in `.[dev]`; it comes from `scripts/ci/requirements-tools.txt`, which `scripts/ci/tools.sh` installs on
macOS and Linux. Setting `FREEFALL_PYTHON` lets the client tests run against the real brain; without it those tests
skip.

To try the client against a brain you start yourself, add `--only-named-hosted`, as the client's own launch does:
`.\.venv\Scripts\freefall.exe serve --only-named-hosted --provider <vendor:model>`. Without it the brain keeps its
hosted defaults, such as OpenAI speech-to-text, and the client's consent line names them.

Keep Win32 calls behind platform checks. Test event encoding with a fake dispatcher, use synthetic frames, and bind local test servers to loopback only. The Swift app builds on macOS only.

## The merge gate: `make ci`

Nothing merges unless `make ci` passes. CI runs the same targets, one job per
part, on every pull request (macOS and Linux; Windows runs the same pytest and
cargo commands). It stops at the first problem:

| Part | Target | What it checks |
| --- | --- | --- |
| Lint | `make ci-lint` | `ruff check`, `ruff format --check`, `cargo fmt --check`; mypy prints its error count (report only for now) |
| Schema | `make ci-schema` | the protocol schema is valid, its examples validate, the brain's frames match it |
| Python | `make ci-python` | every test, with line coverage at or above the floor in the Makefile (macOS) |
| Rust | `make ci-rust` | `cargo clippy -D warnings` (also for the Windows backends), every client test |
| Swift | `make ci-swift` | `swift build` and `swift test` (macOS only) |
| Security | `make ci-security` | gitleaks on the full history; pip-audit on every pin and lock; cargo-deny (advisories, licenses, crates.io only); actionlint, zizmor and the workflow policy; the leak scan |

`make fmt` formats Python and Rust and applies the safe lint fixes. The tools
are pinned and checksum-verified into `.tools/` by `scripts/ci/tools.sh`
(`make tools`); Rust is the pinned toolchain from rustup (`rustup toolchain
install 1.98.1 --component clippy,rustfmt` and `rustup target add
x86_64-pc-windows-msvc --toolchain 1.98.1`).

Run `make tools` to install the full set. Individual CI targets install only
their required binaries and share the same pinned Python tools environment
when needed. The standalone `make ci-leaks` and `make ci-conflicts` scans
use an existing project interpreter or Python 3.11+ on the path.
`make ci-workflows` checks the tool selection. To run just that check
offline, use `sh scripts/ci/test_tools.sh`.

Workflow policy (checked by `make ci-workflows`): no `pull_request_target`,
every action pinned by full commit SHA, a read-only token by default, a
timeout on every job, no `continue-on-error`. A test that cannot pass on
Windows yet is skipped by name in `tests/conftest.py` with its reason and
issue, never the whole job.

A test that runs over 2 minutes stops pytest with every thread's traceback
(`tests/hang_guard.py`), so a hang fails its job fast instead of at the job's
time limit. A test that needs longer says so with
`@pytest.mark.timeout_s(seconds)`; `FREEFALL_TEST_TIMEOUT_S=0` turns the limit
off for a debugger. Coverage (`make ci-python`) makes tests slower and CI
runners are slower still, so mark any test that takes over 40 s under
`make ci-python` (`--durations=40` lists them). On Windows each asyncio event loop opens
two loopback TCP ports, which stay taken for minutes after the loop closes:
in a test that makes many calls, share one loop (`asyncio.Runner`, as in
`tests/test_gate_always_ask.py`) rather than an `asyncio.run` per call.
`tests/conftest.py` also makes those ports close at once on Windows
(`tests/loopback_pairs.py`).


## How we review contributions

Freefall can see your screen and act in your apps, and many people send
changes, so every change goes through the same steps:

- **Read by the maintainer.** Every change is reviewed by the maintainer
  before it lands (`.github/CODEOWNERS`).
- **Outside pull requests are ported, not merged as they are** (since 15
  December 2026; the first 16 were merged directly). When we take a change
  from an outside pull request, we write it into our own tree with its
  tests, name the pull request in the commit and add its author as a
  co-author (`Co-authored-by`), so you keep the credit.
- **The merge gate.** `make ci` must pass: lint, every test (offline, no
  real screen or input), and the security checks above (secret scan on the
  full history, known-vulnerability audit of every pinned dependency,
  license and source checks, workflow policy).
- **The safety gate holds.** It asks before sending a
  message or email, deleting, purchases and payments, and entering
  credentials. No answer within 60 s means no, a client with no screen
  answers no unless told otherwise, and Space or Return asks when Freefall
  cannot tell what it would press. Quitting an app or closing a window or
  tab asks even with confirmations off. Details: [SECURITY.md](SECURITY.md).

## Rules

1. **Tests stay offline.** No network, no real screen injection. Use `providers/fake.py`, `decide/fake.py`, `httpx.MockTransport` and synthetic frames.
2. **Dry-run stays the default.** Anything that injects input must go through `act/executor.py`, the safety gate and the kill switch.
3. **No vendor SDKs.** Provider adapters use httpx directly and follow `providers/base.py` (`create(model, config)`, set `self.timing`, never put keys in errors).
4. **No remote telemetry or analytics,** ever. Local JSONL only.
5. **Pin exact versions** for any new dependency and explain why it is needed.
6. **No secrets in code, tests, fixtures or git history.**

## Adding a provider

1. Add `src/freefall/providers/<vendor>.py` with `create(model, config) -> Provider`.
2. Register the vendor alias in `providers/__init__.py` (`VENDORS`).
3. Add a key env var default in `config.py` (`DEFAULT_KEY_ENVS`) and a base URL if needed.
4. Add a mocked streaming test in `tests/test_providers.py`.

## Adding a decider

Implement `decide/base.py`'s `Decider` protocol in `decide/<name>.py` with `create(spec_rest, config)`, register it in `decide/__init__.py`, and test it with a mocked transport.

## Windows and Linux clients

The Windows and Linux clients are Rust, in `clients/` (shared core plus one
crate per OS); every test runs on any OS with fake backends:
`make test-clients`. The wire protocol is `protocol/freefall-protocol.v1.json`;
change it first, then the brain and the clients (`make test-protocol`). Layout,
technology choice and the first tasks per OS: `clients/MONOREPO.md`.

## Style

Python 3.11+, type hints, small modules, plain docstrings that say why. Run `make ci` before sending a change.

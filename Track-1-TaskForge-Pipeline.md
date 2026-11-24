# Track 1: TaskForge Benchmark Pipeline ⚙️

The **TaskForge Pipeline** is an automated task factory engineered specifically for the **Innodata AI Hackathon (Track 1)**. Rather than hand-crafting synthetic puzzles, TaskForge reads the public starter repository and produces realistic, SWE-bench-grade feature development task packages.

---

## 🎯 Foundation Repository

- **Repository**: [`pallets/click`](https://github.com/pallets/click)
- **Language**: Python
- **Core Domain**: Composable Command-Line Interface toolkit
- **Base Commit**: `934813e4d421071a1b3db3973c02fe2721359a6e` (v8.1.8 release)
- **Integrity**: 100% of upstream regression tests pass at base commit.
- **Zero Bug Fixes**: Tasks represent purely substantive new feature development and architectural additions.

---

## 📦 The 5 Synthesized Harbor 0.25 Task Packages

Each task package exercises a distinct architectural subsystem of Click:

### 1. `click-feature-command-aliases`
- **Subsystem**: Command dispatch, group lookup, and help formatting.
- **Specification**: Enables command aliases (e.g. `aliases=['ci', 'checkin']`) for `Group.command` and `Group.group`. Automatically resolves aliases in `get_command` and annotates them in CLI help output.

### 2. `click-feature-json-help-export`
- **Subsystem**: CLI introspection and structured metadata extraction.
- **Specification**: Adds `--help-format=json` and `--json-help` flags to CLI commands, outputting structured JSON payloads containing command names, help text, arguments, options, and child subcommands.

### 3. `click-feature-nested-envvar-prefix`
- **Subsystem**: Multi-level environment variable configuration.
- **Specification**: Enables `nested_auto_envvar=True` with custom delimiters (e.g. `__`) allowing deeply nested subcommands to inherit scoped environment variables (e.g. `APP_DATABASE__HOST`).

### 4. `click-feature-parameter-deprecation`
- **Subsystem**: Parameter lifecycle management and user warning contracts.
- **Specification**: Adds `deprecated=True` or `deprecated="reason"` support to CLI options. Emits `ClickDeprecationWarning` upon execution and renders `[Deprecated: ...]` tags in `--help` output.

### 5. `click-feature-password-minlen-validator`
- **Subsystem**: Interactive prompt validation and credential security.
- **Specification**: Adds `min_length=N` enforcement and custom validation callback support to `click.prompt(hide_input=True)`. Re-prompts the user interactively until validation constraints are satisfied.

---

## 📊 Validation Matrix (Baseline 0.0 vs Oracle 1.0)

Every task package was evaluated in isolated environments using `validate_tasks.py`:

| Task Package | Baseline Reward (`nop`) | Oracle Reward (`oracle`) | Regressions Clean | Status |
| :--- | :---: | :---: | :---: | :---: |
| `click-feature-command-aliases` | `0.0` | `1.0` | Yes | **PASSED** |
| `click-feature-json-help-export` | `0.0` | `1.0` | Yes | **PASSED** |
| `click-feature-nested-envvar-prefix` | `0.0` | `1.0` | Yes | **PASSED** |
| `click-feature-parameter-deprecation` | `0.0` | `1.0` | Yes | **PASSED** |
| `click-feature-password-minlen-validator` | `0.0` | `1.0` | Yes | **PASSED** |

---

## 🧪 Mutation Testing Suite (100% Kill Rate)

To verify the discriminating power of the evaluation test suites, 10 deliberate fault mutations were injected using `run_mutation_testing.py`:

- **MUT-1.1**: Bypass minimum length check → **KILLED** (AssertionError caught)
- **MUT-1.2**: Bypass custom validator callback → **KILLED** (AssertionError caught)
- **MUT-2.1**: Disable alias resolution lookup → **KILLED** (CommandNotFound caught)
- **MUT-2.2**: Omit alias tags from help formatting → **KILLED** (Missing text caught)
- **MUT-3.1**: Ignore json help format flag → **KILLED** (JSONDecodeError caught)
- **MUT-3.2**: Omit subcommands from JSON payload → **KILLED** (Missing key caught)
- **MUT-4.1**: Hardcode single underscore delimiter → **KILLED** (Envvar failure caught)
- **MUT-4.2**: Disable nested prefix inheritance → **KILLED** (Missing envvar caught)
- **MUT-5.1**: Suppress deprecation runtime warning → **KILLED** (Warning not emitted caught)
- **MUT-5.2**: Omit deprecated tag from help text → **KILLED** (AssertionError caught)

**Total Mutants Killed: 10 / 10 (100.0% Kill Rate)**

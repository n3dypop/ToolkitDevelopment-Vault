# Engineering Contract — n3dypop/ToolkitDevelopment-Vault

> Stored on the remote-only `autopilot-config` branch (`engineering.md`) and read in CI by `repo-autopilot`
> (Layers 1–5). Keeping this file off the default branch ensures interactive local coding agents never treat CI bot
> constraints as local workspace instructions.

---

## 1. Tech Stack & Runtime

```autopilot
runtime: python
language: Python
framework: Python (stdlib / documentation validation)
package_manager: none
python_version: 3.12
```

- Source code lives in: `guides/`, `patterns/`, `templates/`, `scripts/`
- Tests live in: `scripts/test_*.py`
- Repository agent rules: honor architectural/documentation rules in root `AGENTS.md` (never modify `AGENTS.md`).

---

## 2. Canonical Commands

```autopilot
install: none
typecheck: python scripts/check-vault.py
lint: python scripts/check-vault.py
test: python -m unittest discover -s scripts -p "test_*.py" -v
test_single: python -m unittest <file>
test_coverage: python -m unittest discover -s scripts -p "test_*.py"
coverage_output: coverage.json
```

```autopilot
coverage_exclude:
  - "**/*.generated.*"
  - "**/dist/**"
  - "**/vendor/**"
```

---

## 3. Test File Conventions & Gate 1 (Test-Files-Only) Regex

```autopilot
test_file_regex: ^scripts/test_[^/]+\.py$
```

- Follow existing assertion and fixture conventions in the repository.
- Run every test or typecheck command as a standalone `node /tmp/repo-autopilot/scripts/run-child-cmd.mjs <cmd>` call from the repository root.

---

## 4. Mocking & Determinism Policy

- **Offline deterministic tests ONLY:** no live external network calls, real cloud APIs, or unseeded randomness in tests.
- Stub clocks, timers, and external HTTP boundaries with local fakes/mocks.
- Clean up temporary directories and environment overrides in `afterEach` / `finally`.

---

## 5. Security-Critical Paths

```autopilot
security_critical_paths:
  - "**/migrations/**"
  - "**/auth/**"
  - ".github/**"
  - "AGENTS.md"
```

Changes touching `security_critical_paths` require human review and are rejected by automated fix/prototype gates.

---

## 6. Per-Layer Bot Constraints

### Layer 2 (`ai-nightly-tests`)
- **Test files ONLY** matching `test_file_regex`; **never modify production code** and **never weaken assertions**.
- Every target file's line coverage must strictly increase with zero regressions across existing covered files.

### Layer 4 (`ai-fix`)
- **Minimal diff** directly addressing the labeled Issue/PR; add or update a regression test proving the fix.
- **Never touch** migrations, auth, billing, secrets, or workflow definitions without human review.

### Layer 5 (`ai-prototype`)
- Respect **Strict Non-Goals** in `product.md`, keep operational footprint zero-cost unless explicitly requested, and open as a **Draft PR** with behavior-verifying tests.

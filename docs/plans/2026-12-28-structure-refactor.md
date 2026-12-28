# Structure Refactor Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans.

**Goal:** Refactor flat `deathpwn_*.blood` files into folder-per-namespace layout with split mixed modules.

**Architecture:** Move files into `deathpwn/` and `deathpwn/tools/`, `deathpwn/llm/`. Drop `deathpwn_` prefix. Split tools into registry/subfinder/dirb; split llm into client/tools. Update namespaces and cross-refs. No behavior changes.

**Tech Stack:** Blood 0.0.25.

**Spec:** `docs/structure-refactor-design.md`

## Global Constraints

- Blood 0.0.25; no Python/shell/heavy YAML.
- `blood check` + `blood lint` + `blood test` + `blood build` must pass.
- Preserve all 42 tests.
- Namespaces: `deathpwn`, `deathpwn.domain`, `deathpwn.output`, `deathpwn.config`, `deathpwn.llm`, `deathpwn.cli`, `deathpwn.tools`.

## Review Focus

- A moved file's namespace must match its folder (no stale `deathpwn_x` references).
- Cross-module calls (`deathpwn.cli.run`, `deathpwn.domain.normalize_domain`, etc.) must resolve.
- Test discovery (`*_tests.blood`) must still find all 42 tests.
- No file left behind at root except main.blood, package.blood, .gitignore, blood-lint.json, docs/.

---

### Task 1: Move and split files

**Files:**
- Create dirs: `deathpwn/`, `deathpwn/tools/`, `deathpwn/llm/`
- Move: `deathpwn_domain.blood` → `deathpwn/domain.blood`, tests likewise
- Move: `deathpwn_output.blood` → `deathpwn/output.blood`
- Move: `deathpwn_config.blood` → `deathpwn/config.blood`
- Move: `deathpwn_cli.blood` → `deathpwn/cli.blood`
- Split: `deathpwn_tools.blood` → `deathpwn/tools/registry.blood` (registry + ToolError structs), `deathpwn/tools/subfinder.blood`, `deathpwn/tools/dirb.blood`
- Split: `deathpwn_llm.blood` → `deathpwn/llm/client.blood`, `deathpwn/llm/tools.blood` (tool schemas)
- Move tests: `deathpwn_tools_tests.blood` → `deathpwn/tools/tools_tests.blood`; `deathpwn_llm_tests.blood` → `deathpwn/llm/llm_tests.blood`
- Update namespaces in each file.
- Update main.blood references (none beyond cli.run).
- Update cross-refs inside files (they use fully qualified names, so mostly unchanged; check internal same-namespace calls).

**Interfaces:** unchanged (same public function names).

- [ ] Step 1: Create directories.
- [ ] Step 2: Move files with git mv.
- [ ] Step 3: Split tools and llm.
- [ ] Step 4: Update namespaces.
- [ ] Step 5: Verify `blood check`.
- [ ] Step 6: Commit.

### Task 2: Verify and fix

- [ ] Run blood check, lint, test, build.
- [ ] Fix any resolution errors.
- [ ] Commit.

---

## Execution Handoff

Plan saved. Proceed with subagent-driven? Given mechanical nature, I'll execute directly with a single implementer subagent. Approve? User said "go" earlier; proceed.
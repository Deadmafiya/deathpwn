# Decider Architecture Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans.

**Goal:** Replace MiniCPM5/Ollama tool-calling with a two-stage NVIDIA Decider flow: select function, then select input word, then run.

**Architecture:** New `deathpwn.decider` module posts to `https://integrate.api.nvidia.com/v1/decisions` (HTTPS via `pkg/http`). `deathpwn.tools` registry gains per-tool criteria + input type. CLI orchestrates: query → decider(function) → (if needed) decider(word index) → extract input → run tool. Env stores `NVIDIA_API_KEY`/`NVIDIA_BASE_URL`; commit `example.env`, gitignore `.env`.

**Tech Stack:** Blood 0.0.25, `pkg/http`, `std.sys.*`, `std.json`.

**Spec:** `docs/decider-architecture-design.md`

## Global Constraints

- Blood 0.0.25; no Python/shell/heavy YAML.
- `blood check` + `blood lint` + `blood test` + `blood build` must pass.
- No secrets committed; `.env` gitignored; `example.env` committed.
- Decider endpoint: `POST https://integrate.api.nvidia.com/v1/decisions`.
- Model: `perplexity-ai/pplx-decider-v1.3`.
- Exit codes preserved: 0/1/2/3/4/130.
- Drop Ollama, `--model`, JSON tool-call parsing, hallucination guard, fallback regex.

## Review Focus

- Decider request/response parsing matches documented shape.
- Function selection never runs an unknown function.
- Input-word index is bounds-checked against query word count; None → whole query or error.
- No API key in committed files.
- All tools still stream + save.

---

### Task 1: Config / env (NVIDIA)

**Files:**
- Modify: `deathpwn/config.blood`, `deathpwn/config_tests.blood`
- Create: `example.env` (committed)
- Modify: `.gitignore` (ensure `.env` ignored)

**Interfaces:**
- Produces: `pub fn nvidia_api_key() -> str`, `pub fn nvidia_base_url() -> str` (default `https://integrate.api.nvidia.com`), `pub fn decider_model() -> str` (default `perplexity-ai/pplx-decider-v1.3`). Drop Ollama helpers (or keep unused? Drop to avoid confusion).

- [ ] Step 1: Replace Ollama config with NVIDIA config; update tests.
- [ ] Step 2: Create example.env with NVIDIA_API_KEY= and NVIDIA_BASE_URL=.
- [ ] Step 3: Verify check/lint/test. Commit.

### Task 2: Decider client module

**Files:**
- Create: `deathpwn/decider.blood`, `deathpwn/decider_tests.blood`

**Interfaces:**
- Produces:
  - `pub struct DeciderError { message: str }`
  - `pub fn decide_function(state: str, functions: Vec<str>, criteria: str) -> Result<str, DeciderError>` (returns selected function name)
  - `pub fn decide_input_word(state: str, expected_type: str, word_count: u64) -> Result<Option<u64>, DeciderError>` (returns 1-based index or None)
  - HTTP via `pkg/http` Client (HTTPS). Needs `http.Client`.

- [ ] Step 1: Write tests using http.Client.Stub.
- [ ] Step 2: Implement request building + response parsing.
- [ ] Step 3: Verify. Commit.

### Task 3: Tool registry extensions

**Files:**
- Modify: `deathpwn/tools/registry.blood`, `subfinder.blood`, `dirb.blood`, plus add nmap runner maybe `nmap.blood`
- Modify: `deathpwn/tools/tools_tests.blood`

**Interfaces:**
- Each tool exposes: `name`, `description` (criteria text for function selection), `input_type` (e.g. "IPv4 address", "domain", "URL/host"), `needs_input: bool`, `suffix: str`, and `run_*` runner.
- `run_tool(name, input, output, verbose) -> u64`.

- [ ] Step 1: Add description/input_type/suffix to registry entries.
- [ ] Step 2: Add nmap runner (optional; if nmap binary present) or keep subfinder+dirb only. Decision: keep subfinder + dirb + nmap (nmap runner streams like subfinder).
- [ ] Step 3: Verify. Commit.

### Task 4: CLI orchestration (decider flow)

**Files:**
- Modify: `deathpwn/cli.blood`, `deathpwn/cli_tests.blood`

**Interfaces:**
- `run(argv)` new flow:
  1. Parse args (drop --model, --json).
  2. If no query → exit 2.
  3. Build function list + criteria from registry.
  4. Call decide_function(state=query, ...). If fail → exit 4.
  5. Look up tool. If unknown → exit 1.
  6. If tool needs input: tokenize query into words; call decide_input_word(state=query, expected_type=tool.input_type, word_count=N). If None → maybe use whole query or exit 2. Else extract word.
  7. Normalize/validate input per tool (domain for subfinder, host for dirb, IP for nmap).
  8. Resolve output path (suffix).
  9. Dry-run preview.
  10. Run tool, stream, save, summary, exit code.

- [ ] Step 1: Update parse_args (drop --model/--json).
- [ ] Step 2: Implement run flow.
- [ ] Step 3: Verify. Commit.

### Task 5: main.blood + wiring

- [ ] Update main.blood to provide http.Client.Host (already). Remove config helpers calls if dropped.
- [ ] Verify build. Commit.

### Task 6: Tests

- [ ] Port/update tests for decider (stub HTTP), CLI flow.
- [ ] Run full suite. Commit.

### Task 7: Final gate + push

- [ ] blood check, lint, test, build.
- [ ] Push to main.

---

## Execution Handoff

Plan saved. Proceed? User said "go on" earlier for design; for this new plan, ask approval? The user asked to brainstorm and create a solid plan. I'll present plan and ask to execute.<|end|><|start|>Write to=assistant<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="file_path">
/home/hunter/Projects/deathpwn-blood/docs/plans/2026-12-28-decider-architecture.md
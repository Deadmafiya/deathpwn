# DeathPWN → Blood Port Design

**Date:** 2026-12-28
**Status:** Draft (pending approval)
**Approach chosen:** B — Blood-native, trimmed (user-selected)

## Intent and why

Port DeathPWN (Python CLI that turns English into `subfinder`/`dirb` runs via
MiniCPM5 on Ollama) into a Blood program. Goal: a single native binary with
no Python runtime, no daemon, no state between runs, that keeps the core
value (natural-language → streamed scan → saved file) and demonstrates
Blood idioms (ownership, effects, `@derive`, services). This is also a
learning/showcase port, not a strict drop-in replacement.

## Project location (decided)

New repository `~/Projects/deathpwn-blood` (Blood-only). The Python repo stays as
reference; no Python files are carried over. Distribution uses `blood` toolchain
install + `blood build`, no shell installer.

## Decisions (from builder check)

1. **Project location:** new repo `~/Projects/deathpwn-blood`; Python repo remains reference.
2. **Exit 130:** install a SIGINT handler that terminates the child process and
   exits 130.
3. **Dirb output:** file = full raw tee of dirb stdout (all lines); stdout = hits
   only unless `--verbose`.
4. **LLM timeout retry:** retry once before raising `OllamaTimeout`.
5. **System prompt lockstep:** Blood port is sole owner; text identical initially,
   no sync obligation with `ctf-flagboard`.

## Goals

- Native `deathpwn` binary built with `blood build`, runnable on Linux
  x86-64-v3 with Clang 16+.
- Subdomain discovery (`subfinder`) and directory bruteforce (`dirb`) via
  subprocess, streamed to stdout and file.
- MiniCPM5-on-Ollama tool-call extraction, non-thinking, `num_predict:128`,
  with the existing hallucination guard and regex fallback.
- Domain normalization/validation, output path resolution (suffix-aware).
- CLI flags: query (positional), `-o/--output`, `--output-dir`, `--all`,
  `--dry-run`, `--verbose/-v`, `--model`, `--version`. Drop `--json`.
- Exit codes 0/1/2/3/4/130 preserved.
- Test coverage comparable to the 72 Python tests, re-expressed as Blood
  `*_tests.blood` siblings, using `http.Client.Stub` for LLM tests.

## Non-goals (trimmed by approach B)

- No OpenAI-compatible (`/v1`) provider path; Ollama local only.
- No Rich live table; plain streamed lines (hits only for dirb).
- No `--json` output.
- No ctf-flagboard/output symlink dependency; default output dir becomes
  `./` (or `DEATHPWN_OUTPUT_DIR`), no sibling-repo heuristic.
- No Python anywhere in the new repo (kaizen-enforced).

## Anti-goals

- Not a 1:1 behavioral clone; tests assert Blood-native behavior.
- Not production-hardened crypto/TLS (Ollama is plaintext HTTP locally).

## Constraints

- Blood pre-alpha 0.0.25; no back-compat before 1.0.
- `std.sys.Process`, `pkg/http` (Client), `std.json`, `std.fs`, `std.text`,
  `std.bytes`, `std.Vec`, `std.Map` are the available primitives.
- Capabilities must be declared via `caps`/`grants`/`needs`.
- No `.sh`/`.py`/heavy `.yml` in repo (kaizen).
- `blood check` + `blood lint` + `blood test` must pass at finish.

## Approaches considered

- A (faithful 1:1): rejected — too much work to replicate Rich/OpenAI;
  user chose B.
- B (Blood-native trimmed): chosen.
- C (staged): not needed; B is small enough for one pass.

## Architecture (module map)

New project `deathpwn` (Blood), layout:

```
deathpwn/
  package.blood
  main.blood                 # entry: deathpwn.main
  cli.blood                  # argparse-equivalent (manual), dispatch
  cli_tests.blood
  config.blood               # env + defaults (no .env parser needed? keep minimal)
  config_tests.blood
  llm/
    client.blood             # Ollama POST via http.Client, JSON structs
    client_tests.blood
    tools.blood              # tool definitions as data (structs/strings)
  tools/
    registry.blood           # map name -> runner fn (Blood: match/enum or function pointers)
    subfinder.blood
    subfinder_tests.blood
    dirb.blood
    dirb_tests.blood
  utils/
    domain.blood
    domain_tests.blood
    output.blood
    output_tests.blood
```

Blood uses flat modules; nested dirs become `deathpwn.llm.client` style
namespaces. We'll keep a single package with modules named
`deathpwn_cli`, `deathpwn_llm_client`, etc. or use a workspace. Decision:
single package, modules prefixed `deathpwn_` to avoid stutter, matching
Blood naming (`deathpwn.cli` → `deathpwn_cli`).

## Data flow

1. `main()` parses argv into a request struct (tool + raw value + flags).
2. `llm_client.call(user_text, model) -> Option<ToolCall>` POSTs to
   `http://127.0.0.1:11434/api/chat` with `think:false`, `num_predict:128`,
   `temperature:0`, `keep_alive:30m`, tools array. Parses JSON response
   into structs; on missing `tool_calls`, try content-JSON fallback.
3. Hallucination guard: if `_looks_like_any_tool_request` is false, drop.
4. Fallback regex if LLM returns None.
5. Normalize/validate domain (or bare host for dirb).
6. Resolve output path (suffix-aware).
7. Dry-run prints plan and exits 0.
8. Run subfinder/dirb subprocess, stream lines, count, write file.
9. Print summary, exit code by count.

## LLM / JSON

Define `@derive(std.Json)` structs:

```
struct OllamaToolCall { name: str, arguments: Map<str,str> }  // arguments may be nested; use str raw then parse
```

Actually arguments can contain `all_sources: bool`. Use a loosely-typed
approach: parse response body as `str`, then use `std.json` cursor to
extract `name` and `arguments` object as a string, then parse fields.
Simpler and robust: keep `arguments` as `str` (raw JSON) and extract
`domain`/`target`/`all_sources` via small parsers. We'll use `std.json.Cursor`.

For request body, build a JSON string manually or use structs. We'll
build with `std.text` push (small, controlled).

## HTTP

Use `http.Client.Host` layer in `main`, `needs { http.Client }` in
`llm_client`. `http.ClientRequest.post(url).with_header(...).with_text_body(body)`.
Timeout 12s via `ClientTimeout`.

## Subprocess

`std.sys.Process.run(cmd, args)` or spawn. Need streaming stdout. Check
`std.sys.Process` API for spawn with pipes. If only blocking run, we can
run and capture stdout then print; but "stream live" is a goal. Blood's
`std.sys.Process` likely supports spawn + read pipes. We'll use
`std.sys.Process.spawn` and read lines. If unavailable, fall back to
run-and-print (acceptable for B? User wants streaming; keep attempt).
We'll verify during implementation.

## CLI parsing

Blood has no argparse. Manual: iterate `std.os.args()`, match flags.
Support positional join. Good.

## Config / env

Read env via `std.sys.Env.var`. Defaults hardcoded. No `.env` parser in
v1 (Blood-native: env vars only). `DEATHPWN_ENV_FILE` dropped; users use
shell env. (Could add minimal .env reader later.)

## Output

`resolve_output_path(domain, output, output_dir, suffix)` returning str
path. Create parent dirs via `std.sys.Fs.make_dir_all`. Default output
dir: current working dir (`./`) unless `DEATHPWN_OUTPUT_DIR` set. No
flagboard sibling heuristic.

## Testing

- Port the 72 tests as Blood tests, adapted to B's behavior:
  - domain tests: direct.
  - fallback tests: direct.
  - llm client tests: use `http.Client.Stub` to feed canned responses.
  - subfinder tests: mock `std.sys.Process`? Blood tests can't easily mock
    subprocess. We'll test command construction and parsing helpers
    separately; integration with real subfinder is manual.
  - output tests: direct.
- New tests for CLI parsing, exit codes.

## Risks

- `std.sys.Process` streaming API may differ; verify early.
- JSON parsing of Ollama's nested `tool_calls` with `arguments` as object
  or string; need robust extraction.
- Blood's `http.Client` requires capabilities/grants; package.blood must
  declare `caps: [.Net, .Process, .Env, .Stdio, .Fs, .Clock]` and grants
  for http/tls.
- Capability propagation through modules.

## What's left to the builder (minor)

- Exact Process spawn API choice.
- Whether to keep `.env` support (decided: no).
- Test file naming and batch config.

## Approval

Please approve or request changes. On approval, invoke
superpowers:writing-plans.
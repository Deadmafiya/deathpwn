# DeathPWN Decider Architecture Design

**Date:** 2026-12-28
**Status:** Approved (user: "go on")

## Intent and why

Replace the MiniCPM5/Ollama tool-calling path with a two-stage NVIDIA Decider
(`perplexity-ai/pplx-decider-v1.3`) flow:

1. User query → decider selects which registered function to run (choice among
   function names, with criteria describing each).
2. If the function needs an input that isn't the whole query, a second decider
   call asks which word (1..N, or None) of the user query is that input.
3. Run the selected function with the extracted input.

This removes Ollama, `--model`, JSON tool-call parsing, and the hallucination
guard/fallback regex. It keeps the registry/extensible design and stream+save.

## Goals

- Extensible tool registry: adding a tool = one file + one criteria entry +
  one runner. No LLM prompt edits.
- Two-stage decider: function selection, then input-word selection.
- Env-stored secrets: `NVIDIA_API_KEY` (and base URL) in `.env`, gitignored;
  commit `example.env`.
- Stream stdout live + save to `<input>-<tool>.txt` (suffix per tool).
- Exit codes preserved (0/1/2/3/4/130).
- Blood-native: no Python, no shell scripts.

## Non-goals

- No Ollama support, no `--model` flag.
- No OpenAI-compat dual protocol.
- No Rich UI (plain streaming, as in approach B).

## Constraints

- Blood 0.0.25; `pkg/http` Client for HTTPS (needs TLS grants).
- Decider endpoint: `POST https://integrate.api.nvidia.com/v1/decisions`.
- Request: `{ model, state, questions }` where questions is a map of question_id →
  `{ type: "choice", instructions, criteria }` (choice maps option id → description).
- Response: `answers[question_id]` with `choice` (selected option), probabilities,
  confidence.
- All secrets via env (`NVIDIA_API_KEY`); never committed.

## Decisions

- **Function set (initial):** `subfinder`, `dirb`, `nmap`. Extensible via registry.
- **Input location:** second decider question is type-aware per function
  (e.g. "which word is the IPv4 address?"), options `1..N` + `None`.
- **Output:** stream + save with tool-specific suffix.
- **Drop Ollama** entirely.

## Approaches

- A: Keep a single combined decider call with both questions (function + input
  word) in one request. Simpler, one round-trip. But the second question's
  criteria depend on the selected function, so the decider would have to
  evaluate all functions' input questions at once. Risk: lower accuracy.
- B: Two sequential decider calls: first select function, then select input
  word for that function. Clearer, type-aware. Two round-trips (acceptable).
- C: Single call with a single question whose criteria enumerate functions and
  their expected input type, returning a combined answer. Fragile parsing.

Recommend **B** (two sequential calls). User approved via "go on".

## What's left to the builder

- Exact decider response parsing (structs).
- Whether to run functions that need no input (e.g. a tool with no target).
- Word-tokenization rules (split on whitespace).
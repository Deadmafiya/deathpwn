# DeathPWN (Blood port)

Natural-language bug bounty runner — describe the attack in English, watch it run.

Ported from the Python DeathPWN to [Blood](https://github.com/anomalyco/blood). One-shot CLI:
MiniCPM5 (on Ollama) turns English into a `subfinder` or `dirb` tool call, then streams
results live and saves them to disk.

## Capabilities (v0.1)

- **Subdomain discovery** via `subfinder` → `<domain>-subdomains.txt`
- **Directory bruteforce** via `dirb` (CLI builds `https://<host>`) → `<domain>-dirb.txt`

## Requirements

- Blood 0.0.25+ (`blood --version`)
- Clang 16+
- Ollama with `openbmb/minicpm5:latest` (`ollama serve` + `ollama pull openbmb/minicpm5:latest`)
- `subfinder` and `dirb` on PATH

## Build

```sh
blood build deathpwn.main -o target/deathpwn
```

## Usage

```sh
target/deathpwn "find subdomains for https://example.com"
target/deathpwn "start directory bruteforce on example.com"   # -> dirb https://example.com
target/deathpwn "find subs for example.com" --dry-run
target/deathpwn "find subs for example.com" -o out.txt
target/deathpwn "find subs for example.com" --all
```

### Flags

`query` (positional), `-o/--output`, `--output-dir`, `--all`, `--dry-run`,
`--verbose/-v`, `--model`, `--version`.

Exit codes: `0` success · `1` no results / no matching tool · `2` bad usage / bad domain ·
`3` tool failure · `4` Ollama/model error · `130` interrupted.

## Configuration (env vars)

`DEATHPWN_OLLAMA_HOST` (default `http://127.0.0.1:11434`), `DEATHPWN_API_KEY`,
`DEATHPWN_MODEL` (default `openbmb/minicpm5:latest`), `DEATHPWN_TIMEOUT` (12s),
`DEATHPWN_OUTPUT_DIR`, and aliases (`BASE_URL`, `API_KEY`, `MODEL_NAME`).

## Test

```sh
blood check && blood lint && blood test
```

## License

MIT
EOF
echo written
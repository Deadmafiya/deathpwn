# Blood Port Code Structure Refactor

**Date:** 2026-12-28
**Status:** Approved (user: "go")

## Intent

Restructure the flat `deathpwn_*.blood` files into a folder-per-namespace layout following Blood style (`docs/style.md` §2): fold the `deathpwn_` prefix into a `deathpwn/` folder, split mixed modules, keep tests as siblings.

## Goals

- No stuttered file names (`deathpwn_x.blood` → `deathpwn/x.blood`).
- Folders mirror namespaces (`deathpwn/`, `deathpwn/tools/`).
- Split `tools` (registry + subfinder + dirb) and `llm` (client + tool schemas) into separate files.
- Keep `*_tests.blood` siblings.
- Keep `main.blood`, `package.blood`, `.gitignore` at root.
- All namespaces, imports, and references updated; `blood check`, `lint`, `test`, `build` pass.

## Non-goals

- No behavioral changes; no new features.
- No visibility rework beyond what's needed (keep current pub/priv).

## Approach (Option 2)

```
deathpwn-blood/
  main.blood
  package.blood
  .gitignore
  blood-lint.json
  deathpwn/
    domain.blood
    domain_tests.blood
    output.blood
    output_tests.blood
    config.blood
    config_tests.blood
    llm/
      client.blood
      tools.blood
      llm_tests.blood   (or split)
    cli.blood
    cli_tests.blood
    tools/
      registry.blood
      subfinder.blood
      dirb.blood
      tools_tests.blood
```

Namespaces: `deathpwn.domain`, `deathpwn.output`, `deathpwn.config`, `deathpwn.llm`, `deathpwn.cli`, `deathpwn.tools`, `deathpwn.tools` (subfolder files declare `namespace deathpwn.tools`).

## Constraints

- Blood 0.0.25; folder = namespace today requires explicit `namespace` declaration (verified).
- Cross-file refs use fully qualified names (`deathpwn.domain.normalize_domain`).
- package.blood unchanged (entry `deathpwn.main`).
- Tests must still be discovered (`*_tests.blood`).

## Approval

User approved via "go". Proceed to plan.
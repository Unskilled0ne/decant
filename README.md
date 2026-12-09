> **Moved.** This guard is now `decant` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# decant

**Parsing untrusted YAML safely — `safe_load`, not `load` — proven both ways in CI.**

PyYAML's full loader honours tags like `!!python/object/apply:os.system` that
make the parser *call an arbitrary function* or construct arbitrary objects.
Hand untrusted YAML to `yaml.load` and a document is remote code execution.
`yaml.safe_load` understands only standard YAML types and refuses those tags.
`decant` shows the full loader **executing attacker-chosen calls**, then shows
`safe_load` refusing them — on every push.

```
load_unsafe("!!python/object/apply:os.getuid []")   ─► runs os.getuid(), returns uid  → RCE (the risk)
load_unsafe("!!python/object/apply:os.getcwd []")   ─► runs os.getcwd(), returns cwd  → RCE (the risk)
load_safe(  any python/object tag)                   ─► ConstructorError               → REFUSED
load_safe(  "name: alice\nroles: [user, admin]")     ─► {name: alice, roles: […]}       → OK
```

The proof uses the harmless `os.getuid`/`os.getcwd` to *demonstrate that an
arbitrary callable runs*; in the wild the tag is `os.system` or `subprocess`.

## How it works

[`decant.py`](decant.py):

- **`load_safe(text)`** — `yaml.safe_load`, which constructs only mappings,
  sequences and scalars. The `!!python/object/...` tags raise
  `ConstructorError`, so no function is called and no object is built.
- **`load_unsafe(text)`** — the full `yaml.Loader`, included only to demonstrate
  the execution in the tests.

## Run it

Requires Docker.

```bash
bash tests/run_yaml.sh
```

Expected tail:

```
 decant yaml deserialization: 7 passed, 0 failed
```

## Layout

```
decant.py            load_safe (safe_load) + load_unsafe (the demo)
tests/test_decant.py the two-way proof (arbitrary calls demonstrated, then refused; benign parses the same)
tests/run_yaml.sh    runs it in a pinned Python image
.github/workflows/   CI: the YAML proof + shellcheck
```

## Limits (what this does and does not prove)

- **Default to `safe_load` for anything you did not author.** Config files,
  API bodies, webhook payloads, CI inputs — all untrusted. Only use the full
  loader on YAML entirely under your control, and prefer `SafeLoader` explicitly
  even then.
- **This is the YAML instance of a general rule.** The same "construct data, not
  objects" discipline applies to pickle (don't unpickle untrusted data — see the
  companion `golem` repo), `marshal`, and any format with object tags.
- **`safe_load` is safety, not validation.** It stops code execution; you must
  still validate the *shape* of the parsed data (expected keys, types, ranges)
  before using it, ideally with a schema.
- **`load_unsafe` is a teaching device** that must never ship for untrusted
  input.

## License

MIT — see [LICENSE](LICENSE).

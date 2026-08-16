# .githooks

Repo-tracked git hooks (plain `sh`, zero dependencies — no husky, no npm, matching
this repo's zero-dependency doctrine). `.git/hooks/` itself is never tracked by git,
so hooks live here instead and are opted into per clone.

## Install (once per clone)

```bash
git config core.hooksPath .githooks
```

## What's here

- **`pre-commit`** — regenerates and verifies `sbom.json` before every commit, so a
  content change can never be committed without the SBOM that is supposed to attest
  it. Requires `0n40i4/k0nsult-tools` cloned as a **sibling** directory of this repo
  (same layout CI uses — see `.github/workflows/verify.yml`):

  ```
  <parent-dir>/k0nsult-governance   <- this repo
  <parent-dir>/k0nsult-tools        <- generator (sbom.mjs)
  ```

  If that sibling clone is missing, the hook warns and lets the commit proceed
  unmodified rather than blocking on a tool it cannot find. It only ever blocks on
  a tool it *can* run and that reports a mismatch — and in that case it fixes the
  mismatch itself (regenerates `sbom.json` and stages it into the commit) rather
  than failing the commit outright.

## Why

CI's `verify` job fails the build if `sbom.json` cannot be exactly re-derived from
the tree ("SBOM must be re-derivable (recompute -> exact match)"). That check has
caught real drift after push, repeatedly, across the K0NSULT ecosystem — this hook
moves the same check to before the commit exists, where it's cheaper to fix.

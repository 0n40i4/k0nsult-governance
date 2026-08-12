# KNOWN LIMITATIONS — read before relying on this

**Status: REFERENCE / EXPERIMENTAL.** This repository contains **governance documents** — a charter, a stewardship kit and review materials. Documents describe intent and process; they are not, by themselves, evidence that the process is enforced.

This file is published deliberately. Doctrine: **claim ≤ proof** — we document where this is
incomplete rather than overclaiming. The commons underwent internal adversarial review rounds
plus an external review (RSpace); findings and fixes are public in the git history.

## Known open weaknesses
- **Single-maintainer governance.** These repositories are governed today by one SME
  (K0NSULT sp. z o.o.), **not** by an independent foundation. The charter describes the model we
  aim at; neutrality is aspiration, not current fact.
- **A charter is not a control.** Nothing in this repository technically enforces the rules it
  states; enforcement depends on the maintainer and on public scrutiny.
- **Counters age.** Test counts and component totals cited in documents are point-in-time and can
  drift from the repositories; the authoritative figures are re-derivable from each repo's SBOM.
- **Review materials describe past rounds** and do not certify present state.
- **Human identity ranked as an AI agent (historical incident).** A human identity
  (`did:k0nsult:human:operator`) was found at rank 134/2536 in an agent leaderboard maintained by
  `unionai-core` — a separate, private repository, not part of this commons. This broke the
  agents-not-people invariant stated throughout this commons (zero scoring of natural persons)
  and, independently, EU AI Act Art. 5 (prohibition on classifying/scoring a natural person as an
  AI system). **Fix status:** the DID validator in the companion repo `k0nsult-uni0nai`
  (`did-resolver.mjs`) now enforces rule **V1b** — introduced in commit `56f5577`
  ("agents-not-people egzekwowane w identyfikatorze, nie tylko w kształcie `<model>`") — which
  rejects registration of any DID containing a human-identifying segment
  (`human`/`person`/`operator`/`użytkownik`/`osoba`, any position, case-insensitive), backed by
  regression test `validate-fail-subject-person`. This closes the *intake* path for new
  occurrences going forward. It does **not** confirm that the pre-existing entry (rank 134/2536)
  in the `unionai-core` registry has itself been retroactively removed or corrected —
  `unionai-core` is a separate, private repository outside this audit's visibility, and its
  current registry state is unverified from here. See `KNOWN-LIMITATIONS.md` in `k0nsult-uni0nai`
  (already referenced from `REVIEW-REQUEST-DETAILED.md` and `REVIEW-INVITATION.md`) for related,
  general caveats on that codebase.

## What IS solid
- Findings and fixes from internal rounds and the external RSpace review are public in git history
  and the issue tracker — the review process itself is inspectable, not asserted.

## How to help
Try to break it and open an issue or PR with a reproducing input. That is exactly how the
limitations above were surfaced.

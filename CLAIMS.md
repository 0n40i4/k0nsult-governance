# CLAIMS.md — public claim register (k0nsult-governance)

Generated from [`k0nsult-tools/docs/CLAIMS-TEMPLATE.md`](https://github.com/0n40i4/k0nsult-tools/blob/master/docs/CLAIMS-TEMPLATE.md)
(OSS-0-06).

| id | statement | class | proof_ref / roadmap_ref | repo_status_ref | verified_at |
|---|---|---|---|---|---|
| `clm-0001` | `CONSULTATION-RESPONSE-DRAFT.md` maps EU requirement → K0NSULT artefact → evidence class, and is a DRAFT gated on operator send. | GAP | `README.md`:14 (repo's own explicit table entry: "DRAFT, operator-gated send") — a document that exists but whose external submission is explicitly not-yet-authorised | — | 2026-08-02 |
| `clm-0002` | Irreversible acts (publication, external submission, signing) are human-gated by charter, not by tooling convention alone. | DOWOD | `CHARTER.md`:22 ("**Human Override Always** — irreversible acts (publication, external submission, signing) are human-gated.") — the rule is a verifiable text artefact in this repo | — | 2026-08-02 |
| `clm-0003` | This repo answers specific numbered needs of the EU Open Source Strategy consultation (COM(2026)503): #23 (accelerator template), #24 (stewardship toolkit), #25-28 (foundations), #32 (OSPO track), #15/#38-39 (catalogue). | NARRACJA | — (a positioning/mapping claim between this repo's contents and an external consultation's numbered needs; the numbered-need mapping itself is not machine-checkable from this repo alone — it requires cross-referencing the actual COM(2026)503 consultation document, which is outside this repo) | — | 2026-08-02 |
| `clm-0004` | A bootstrapped SME can steward reusable modules credibly without first founding a legal foundation. | NARRACJA | — (a thesis statement this repo's existence is offered as evidence for, not a fact this repo's files can themselves prove — it is the argument the whole K0NSULT-OSS family makes, evaluated externally, not self-certified) | — | 2026-08-02 |
| `clm-0005` | This repo's proposed `x-k0nsult.status` reflects that it ships governance/process documents, not product code. | GAP | `../k0nsult-eu-shield/generator.config.yml` records `status: CONTROLLED_RESEARCH` for this repo (OSS-1-08 proposed `RESEARCH_LAYER`, not in the canonical enum — see `OSS-0-01`); writing any status into `publiccode.yml` is Fala 1, WYMAGA_ACK: TAK — not yet applied | `k0nsult-governance#x-k0nsult.status` | 2026-08-02 |

## Placeholder row (copy for new claims)

| id | statement | class | proof_ref / roadmap_ref | repo_status_ref | verified_at |
|---|---|---|---|---|---|
| `clm-00NN` | *(exact claim text)* | *(DOWOD\|GAP\|NARRACJA)* | *(ref, or "—" if NARRACJA)* | *(optional, or "—")* | *(YYYY-MM-DD)* |

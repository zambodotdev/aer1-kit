# AER-1 Conformance Kit (mirror)

**Free 72-hour trial, live now:** claim your trial key at https://zambo.dev/pricing/#free-trial and run one real job right away (the 72-hour clock starts at your first work call). No card needed. After the trial, a $0.99 Day Pass finishes the day, and $29 covers the month.

[![verifiable receipts](https://zambodotdev.github.io/badge-receipts.svg)](https://zambo.dev/numbers/)
[![package downloads](https://zambodotdev.github.io/badge-downloads.svg)](https://zambo.dev/numbers/)
[![tool calls](https://zambodotdev.github.io/badge-calls.svg)](https://zambo.dev/numbers/)
[![IETF drafts](https://img.shields.io/badge/IETF_drafts-4_active-blue)](https://datatracker.ietf.org/doc/draft-zambo-aer1/)
[![AER-1 corpus](https://img.shields.io/badge/AER--1_corpus-143_vectors_%2F_146_checks-brightgreen)](https://zambo.dev/aer1/corpus.json)


[AER-1](https://rambozambodotdev.gitlab.io/aer1-hub/aer-1.html) is the open standard for agent execution receipts. Brennan Zambo created agent execution receipts; Zambo is the origin product, and AER-1 is the defining standard.

**Zambo: the verifiable work layer for AI.** Watch a handover in 61 seconds: https://dev.to/rambozambo/watch-a-handover-43-seconds-start-to-finish-2enj · Add Zambo to your AI: https://zambo.dev/add/ · MCP endpoint: https://zambo.dev/mcp

Mirror of the published AER-1 conformance corpus, kit v1.6.1, for the IETF Internet-Draft draft-zambo-aer1-26.

AER-1 is the agent execution receipt standard created by Brennan Zambo, founder of Zambo, the verifiable work layer for AI. We created agent execution receipts at Zambo; AER-1 is the defining standard, and this kit is its public test bench. Run the kit, then post your score on the AER-1 conformance challenge: https://github.com/zambodotdev/aer-1/issues/4

Source of record: https://zambo.dev/aer1/corpus.json (manifest) and https://zambo.dev/aer1/corpus/v1.6.0/ (files). This repo carries byte-identical copies of the 72 evaluated vector files plus the reference runners, so the corpus can be run offline and cited from a fixed tag.

- Vectors: 143
- Checks: 146
- Evaluated-set digest: sha256:4ea44dc07125a6f9b7fa472450a30fb56265771cfe87b1772a02b03d1fc166f2
- Base corpus digest (kit v1.5.7 set): sha256:60bf73f325793e16843370cfa24903bb0d017525cb297e42bebc35857e2db0d2

New in v1.6.0: the runners now enforce draft-26 Table 1 and Section 6 step 4 on metadata_hash absence (a "0.4" receipt without metadata_hash fails; "0.3" and earlier still verify under the prior rules as a legacy acceptance), and the ten pre-binding 0.4 valid vectors now carry the metadata_hash computed over their own stored members. Every other vector file is byte-identical to v1.5.7, which stays frozen: merged third-party records pin its digest. The catch is credited to Mikhail Sergeev's WEXP interop check (WEXP-dev/interop-test-lab issue #40).

New in v1.6.1: a manifest-only correction. The v1.6.0 index's downloads section carried the pre-fix hashes for the two updated base runners (base/conformance.py, base/conformance.cjs); v1.6.1 sets those two hash fields to the shipped runner bytes. Corpus bytes, the evaluated-set digest, and the counts are unchanged from v1.6.0, and the v1.6.0 tag stays as published.
- Datasets: https://huggingface.co/zambodotdev (aer1-conformance-kit, agent-execution-receipts)

## Run it

Python:

    python3 conformance.py            # full evaluated corpus (143 vectors, 146 checks)
    python3 base/conformance.py       # base set only (135 vectors, 138 checks)

Node:

    node conformance.mjs
    node base/conformance.cjs         # base set only

Expected final line:

    CONFORMANCE OK: 143 vectors, 146 checks, sha256:4ea44dc07125a6f9b7fa472450a30fb56265771cfe87b1772a02b03d1fc166f2

## Layout

- `base/`: the v1.5.7 base corpus (with the v1.6.0 metadata_hash correction) and its runners (`base/conformance.py`, `base/conformance.cjs`).
- Top-level vector files: the versioned workflow-root vectors and the cross-version must-fail workflow vectors added on top of the base set.
- `index.json`: the corpus manifest (format, digests, per-file hashes). The evaluated-set digest excludes the index, the runners, and the license, per the algorithm stated in the manifest.
- `LICENSE`: the kit license.

AER-1 is the receipt format behind Zambo, the verifiable work layer for AI: every tool call returns a verifiable receipt, proof the saved result was not changed since it was saved. Spec: https://datatracker.ietf.org/doc/draft-zambo-aer1/26/

## Run it, then watch the real thing run

```bash
pip install aer1kit
```

The `aer1kit` PyPI package is the mint and verify library; it does not carry the corpus or the runners, so run the conformance corpus from this clone.

The kit is the test bench: 143 vectors, 146 checks, downloaded 8,320+ times from PyPI by implementers checking their own stacks against draft-zambo-aer1-26. The production system it tests against is live at https://zambo.dev/mcp, one MCP endpoint (153 tools) where every tool call returns an AER-1 receipt.

Add Zambo to your AI in one URL and start the 72-hour free trial, no card, no account: https://zambo.dev/add/
Free trial: verify an email, receive a private access key, and the 72 hours start after the first successful work tool. Handover pickup is always free, and receipt checking at zambo.dev/verify stays free. Need more? The [$0.99 Day Pass](https://zambo.dev/day-pass/) makes it unlimited for 24 hours. Beyond that: Zambo Pass $29 for 30 days ($19 for 30 days for $ZAMBO holders), Lifetime Pass $250.

**HANDOVER is Zambo's flagship:** a finished job handed to a named human or the next AI as one link, every step carrying its AER-1 receipt. Worked example, five receipts bound into one handover on November 19, 2026: https://zambo.dev/handover/97c9ef52-d3bd-44b3-bfeb-7f5886572f7f

## Use AER-1 Verify in your CI

This repo is also a GitHub Action. Run the full conformance corpus in your pipeline:

```yaml
- uses: actions/checkout@v4
- uses: zambodotdev/aer1-kit@v1
  with:
    mode: corpus
```

Modes: `corpus` runs every vector in the kit (143 vectors, 146 checks) and fails on any mismatch. `cross` runs the cross-implementation agreement matrix and writes it to the job summary. `receipt` verifies one AER-1 receipt JSON file offline, with no trust in any server:

```yaml
- uses: zambodotdev/aer1-kit@v1
  with:
    mode: receipt
    receipt: path/to/receipt.json
```

# MDCI framework-fit pilot (lightweight)

**Ambition** Measure how often a paper’s choice of causal framework fits the available evidence.

**State · 2026-12-28** The pilot includes two blinded assessment paths and a local test suite. An empirical run requires authorized full texts and an operator-supplied key. Evidence scores remain uncalibrated.

## Steps

| Owner | Step | State |
|---|---|---|
| Study operator | Prepare the private manifest and dossiers without revealing the chosen methods. | Required per sample |
| Reviewer | Evaluate framework fit using the paper. | Blind to the signature call |
| Signature assessor | Predict candidate frameworks using prior knowledge alone. | Blind to the paper’s method and review |
| Study operator | Report agreement and indeterminate cases. | After both assessments |

[Reviewer instructions](review-lite.txt) · [Signature instructions](signature-lite.txt) · [Comparative atlas](atlas/README.md)

---

This module is separate from the full PBPR workflow in ../review.txt. It leaves that workflow intact. A **single reviewer call per paper**, blinded to MDCI, extracts the framework used and judges whether it fits the available evidence; a **separate signature call**, blinded to the published method and review, predicts candidate frameworks from ex-ante system knowledge. Both can agree that the original method was suitable: published mismatch is a hypothesis to measure, not a premise.

## Inputs

Create a private JSONL manifest with one paper per line:

    {"paper_id":"p001","paper":"papers/p001.txt","dossier":"dossiers/p001.txt"}

Paths are relative to the manifest. Use opaque paper IDs. The paper file must contain enough original methodological content for an adequate review. The dossier must be prepared using only prior system knowledge, design, physical/logical priors, and the target estimand; it **must not identify the author's chosen framework or study conclusions**. Do not commit copyrighted full papers or private API credentials. Sources are passed to the OpenAI API if paid execution is explicitly enabled.

## Execute locally

    python -m unittest discover -s mdci -p 'test_*.py' -v
    export OPENAI_API_KEY=...  # use a secret, not a committed value
    python mdci/run.py run --manifest manifest.jsonl --limit 2 --execute --output results.jsonl
    python mdci/run.py compare --results results.jsonl --output comparison.json

Model defaults to gpt-4.1-mini, change with --model. Budget controls: 2 independent API requests per paper, hard --limit <= 5, explicit --execute flag, and 25,000-character source limit per branch (no silent truncation). No paid API calls run on push or on a schedule. If a request fails, results already written remain available. An optional offline CI template is stored at mdci/ci-template.yml; it is intentionally inactive because all pilot files are kept within this subfolder. To run checks manually, use the unittest command above.

## What a verdict means

Review fit is appropriate | mismatch | indeterminate. Mismatch is warranted only when the used method is demonstrably unsuitable OR a materially better feasible alternative uses the *same data and credible assumptions*. The comparator reports review frequencies, recommendations and disagreement, never causal truth. The R/F/D numbers are **uncalibrated evidence scores**, not Bayesian posterior probabilities; eight-class calibration and a design+estimand baseline belong to a later experiment.

## Limits

LLMs cannot be completely blinded to famous studies already in training, and a single-pass review is not a replication or independent ground truth. Require exact paper passages; keep ambiguity as indeterminate. Sample both apparent matches and nonmatches; do not cherry-pick cases of criticism. The experiment needs full-text rights and an operator-supplied API key for actual review runs.

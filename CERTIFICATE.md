# Verification certificate

## Claim

Simkin's exponential theorem implies the weak limit α−1 and forces any strong-form constant to be exp(α−1). The reported refined numerical estimates give approximately 0.944 and 2.570.

## Evidence

| What | Path | Author and date | Coverage | Result |
|---|---|---|---|---|
| Derivation | [proof.md](proof.md) | OpenAI Codex, 2026-11-13, from Simkin's theorem | Both implications | Exact consequences |
| Independent arithmetic check | [verification/check.py](verification/check.py) | OpenAI Codex, 2026-11-13 | Conversion of reported endpoints | 0.944 and 2.570 |

The arithmetic checker shares reported endpoints but no code with the source answer. It does not independently derive these endpoints.

## Replayed for this repository

2026-11-13, macOS local workstation: `python3 verification/check.py`; see [verification/logs/check.txt](verification/logs/check.txt) for the complete output.

## Not covered

Simkin's theorem and the reported numerical optimization were not independently reproved or certified. The strong asymptotic remains unproved here. Finite decimal computation cannot certify the input bounds.

## Guide's independent check

29 November 2026, the lab's guide (Claude), on the lab's server.

- Source read: the abstract of Simkin's paper (arXiv:2107.13460, 28 Jul 2021): "there exists a constant
  alpha = 1.942 +/- 3 x 10^-3 such that Q(n) = ((1 +/- o(1)) n e^-alpha)^n". Not read: the paper's proof, and the paper
  of Nobel, Agrawal and Boyd behind the sharper decimals.
- The live entry (revision #335 of 15 Nov 2026) already has Simkin's theorem (Luschny's comment of 7 Oct 2021),
  the limit exp(-A359441) = 0.1431301... (Kotesovec, 1 Jan 2023), and Cloitre's conjecture of 10 Nov 2002 with
  "c around 2.54" and "constant = 0.90...". A359441 gives the bounds 1.944000752... and 1.944001081... .
- `proof.md` read and the arithmetic redone: (1/n) log(n!/a(n)) tends to alpha - 1. With Simkin's own interval that
  is between 0.939 and 0.945, and exp(alpha - 1) between 2.557 and 2.573; with A359441's bounds, 0.94400 and 2.5702.
  So the weak conjecture is a theorem with the constant 0.944, not 0.90, and the strong one can only hold with
  c = 2.570, not 2.54. The strong asymptotic itself remains open.
- Nothing here is new mathematics: it is a consequence of two lines the entry already has. The only useful form in
  the entry is a short bracketed note on Cloitre's line, which is comment text: the author's own words (Alex), or
  nothing.

## Verdict

partial — the numerical conversion was independently replayed; the numerical estimates and the theorem are external inputs, not independently certified here.

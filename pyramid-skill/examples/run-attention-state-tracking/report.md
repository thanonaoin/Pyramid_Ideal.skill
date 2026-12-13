# Sample run: attention bottlenecks and state tracking

Run with the Pyramid skill on claude.ai (single thread, roles simulated sequentially). Dated 13 Dec 2026.

Verification status per level:
- L1: roofline calculation run in Python (ridge ≈ 333 FLOP/byte; standard attention ≈ 64 FLOP/byte for d=128, bf16).
- L2–L4: conditions checked against abstracts and parts of the cited papers. Full proofs not read.

| Level | Question | Type | Result |
|---|---|---|---|
| 1 | Standard attention on 1,000 TFLOP/s and 3 TB/s: compute or memory bound? | deep but answerable | Memory-bound at all sequence lengths |
| 2 | Is FlashAttention's HBM traffic optimal? | deep but answerable | Optimal for M ≥ d² (Saha & Ye); not optimal for M < d² |
| 3 | Can exact-ish attention beat O(N²)? | open frontier | Conditional: near-linear only with bounded entries and d = O(log n), under SETH |
| 4 | Why do parallel models struggle with state tracking? | open frontier | Conditional: TC⁰ ≠ NC¹ separates them from S5; diagonal SSMs also fail on parity |
| 5 (summit) | Fully parallel and fully state-tracking architecture? | real dead end | Not known to exist; no theory gives a clean ceiling |

Summit's plain-language version: a fast computer that splits work across many cores still struggles to play a cup-shuffling game with 5 cups, because each shuffle depends on the previous state. Models that run in parallel have been shown to lack the depth for this under a common complexity assumption; models that track state well do so sequentially and parallelize poorly. Nobody has shown the trade-off is unavoidable.

Caveat: this dead end holds under the TC⁰ ≠ NC¹ conjecture, which is not proven.

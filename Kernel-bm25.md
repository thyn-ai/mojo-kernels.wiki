# Kernel: bm25

`bm25-mojo` is a drop-in faster replacement for [`rank_bm25`](https://pypi.org/project/rank_bm25/) — the same classes, constructor arguments, index attributes, and methods — powered by a clean-room Mojo kernel. Package: [`python/bm25_mojo`](https://github.com/thyn-ai/mojo-kernels/tree/main/python/bm25_mojo) · Kernel: [`kernels/bm25`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/bm25) · `pip install bm25-mojo`

## The algorithm

`rank_bm25` scores each query by walking every (query term × document) pair through a Python dict lookup per pair — interpreter work proportional to corpus size × query length, in pure Python. The kernel inverts the work:

1. **Index build (once):** documents are converted to postings-oriented flat arrays — per-term document lists with term frequencies — plus per-document lengths and the idf table, laid out for sequential access.
2. **Score (per call, batch ABI):** one FFI call scores a whole query against the whole corpus. Only documents that actually contain a query term are touched (postings traversal), and the inner accumulation is SIMD float64 — instead of dict-chasing every pair.
3. **Reference-order arithmetic:** idf, TF saturation, length normalization, and (for BM25L/BM25Plus) the delta flooring follow `rank_bm25`'s formulas and operation order exactly, so results match to the last ulp rather than "approximately".

FFI cost is per query call, not per document — the batch shape is why the speedup survives `ctypes`.

## Parity proof

- **Differential suite** ([`tests/`](https://github.com/thyn-ai/mojo-kernels/tree/main/tests)) asserts element-wise agreement with `rank_bm25` within **1e-8 absolute**, run twice: native backend, then forced fallback (`BM25_MOJO_DISABLE_NATIVE=1`).
- **Measured agreement on the benchmark:** max abs diff **3.6e-15** at 100k docs — the scores are the same numbers, not approximations. The gate runs before every timing pass.
- All three variants — `BM25Okapi`, `BM25L`, `BM25Plus` — are covered, including `get_scores`, `get_batch_scores`, `get_top_n`, and the documented index attributes.

## Measured numbers

Apple M4 Max, macOS 26.6.2 arm64, Python 3.12.14, NumPy 2.5.3, Mojo 1.1.0, rank_bm25 0.2.2; seeded corpora (Zipf-ish 20k-term vocabulary, 30–60 tokens/doc), 20 queries/cell, median of 5. Reproduce: `pixi run bench`.

| corpus | query terms | rank_bm25 ms/query | bm25_mojo ms/query | speedup |
|---:|---:|---:|---:|---:|
| 1,000 | 5 | 0.338 | 0.0029 | 116× |
| 10,000 | 10 | 7.570 | 0.0050 | 1,504× |
| 100,000 | 20 | 162.178 | 0.0185 | **8,769×** |

### vs bm25s — the honest incumbent comparison

[`bm25s`](https://github.com/xhluca/bm25s) (numba-JIT over a precomputed sparse score matrix) is **not** a `rank_bm25` drop-in, so this is a workload-identical speed comparison, not a parity one. Warm steady state, same harness: **bm25s matches or beats bm25-mojo in most cells (0.45–1.02×)** — its index front-loads scoring into a sparse matrix. Where bm25-mojo wins:

- **Cold start:** bm25s pays ~3.95 s numba JIT (float32; +0.72 s float64) plus 200–320 ms for the first query on each fresh index. bm25-mojo is AOT: first query on a fresh index is 0.06–0.17 ms.
- **Index build:** at 100k docs, bm25s 5.55 s vs bm25-mojo 4.68 s (rank_bm25 itself: 1.39 s).
- **Dependencies:** no numba/llvmlite; self-contained wheel plus pure-Python fallback.
- **Semantics:** bit-faithful to `rank_bm25`; bm25s implements its own documented variants (idf flooring differs by design).

For long-lived query-heavy services bm25s is excellent — the repo README says so, in writing.

## Options matrix

| Surface | Status |
|---|---|
| `BM25Okapi(corpus, tokenizer=None, k1, b, epsilon)` | full parity |
| `BM25L(…, delta)`, `BM25Plus(…, delta)` | full parity |
| `get_scores`, `get_batch_scores`, `get_top_n` | full parity |
| Index attributes (`doc_len`, `idf`, `doc_freqs`, …) | same names/values as `rank_bm25` |
| `BM25_MOJO_NATIVE_LIB` / `BM25_MOJO_DISABLE_NATIVE=1` | loader override / force fallback |
| `bm25_mojo.backend_info()` | active backend, ABI version, load errors |

Non-goals (by design): no numba-style sparse pre-scoring (that's bm25s's design point), no GPU, no Windows native (the vendored fallback runs there instead).

## Autopsy: where the time went

At 100k docs and 20 query terms, `rank_bm25` executes ~2M dict lookups and the same number of Python-level float operations per query — 162 ms of interpreter dispatch. The kernel touches only posting-list members (a small fraction of the corpus for typical queries) with SIMD accumulation, hence 0.0185 ms: the gap is interpreter overhead × corpus size, removed. This is the factory's canonical "pure-interpreter loop: 100×+ available" shape — see [Writing a Kernel](Writing-A-Kernel).

---

[Benchmarks](Benchmarks) · [Kernels](Kernels) · [How It Works](How-It-Works) · Apache-2.0, © 2026 Algenta

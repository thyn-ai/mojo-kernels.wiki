# Kernel Catalog

Every package on `main`, with its reference oracle, its Mojo kernel, and its measured warm speedup. Deep dives exist for the three flagship kernels: [bm25](Kernel-bm25) · [Fuse](Kernel-Fuse) · [cclib GaussGrid](Kernel-cclib-GaussGrid). Methodology and lowlights: [Benchmarks](Benchmarks).

## Python (22 packages — `pip install <name>`)

| Package | Accelerates | Domain | Kernel | Speedup (warm) |
|---|---|---|---|---:|
| [bm25-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/bm25_mojo) | `rank_bm25` | text retrieval | [`kernels/bm25`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/bm25) | 116–8,769× |
| [cclib-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/cclib_mojo) | cclib `method.volume` | computational chemistry | [`kernels/gaussgrid`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/gaussgrid) | 72–7,033× |
| [pypdf-filters-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/pypdf_filters_mojo) | pypdf stream filters | PDF | [`kernels/pypdf-filters`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/pypdf-filters) | 12–1,776× |
| [pykalman-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/pykalman_mojo) | pykalman | state-space models | [`kernels/pykalman`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/pykalman) | 3.9–827× |
| [elephant-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/elephant_mojo) | elephant surrogates | neuroscience | [`kernels/elephant-surrogates`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/elephant-surrogates) | 2–342× |
| [uproot-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/uproot-branches_mojo) | uproot | high-energy physics | [`kernels/uproot-branches`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/uproot-branches) | 0.9–172.6× |
| [metpy-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/metpy_mojo) | MetPy `cape_cin` | meteorology | [`kernels/metpy-cape`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/metpy-cape) | 78–156.6× |
| [dynesty-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/dynesty_mojo) | dynesty | Bayesian inference | [`kernels/dynesty`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/dynesty) | 4.3–51.9× |
| [jsonpath-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/jsonpath_mojo) | `jsonpath_ng` | JSON query | [`kernels/jsonpath`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/jsonpath) | 1.7–49.2× |
| [croniter-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/croniter_mojo) | croniter | scheduling | [`kernels/croniter`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/croniter) | 15.3–46× |
| [obspy-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/obspy_mojo) | ObsPy Konno–Ohmachi | seismology | [`kernels/obspy-konno`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/obspy-konno) | 3.9–45× |
| [nx-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/nx_mojo) | networkx | graph analysis | [`kernels/networkx-graph`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/networkx-graph) | 1.2–40× |
| [ruptures-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/ruptures_mojo) | ruptures | change-point detection | [`kernels/ruptures`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/ruptures) | 2.2–48× |
| [ase-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/ase_mojo) | ASE neighbor list | atomistic simulation | [`kernels/ase_neighborlist`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/ase_neighborlist) | 20.3–28.3× |
| [jsonschema-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/jsonschema_mojo) | jsonschema | validation | [`kernels/jsonschema`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/jsonschema) | 2.1–28× |
| [sacrebleu-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/sacrebleu_mojo) | sacrebleu | MT evaluation | [`kernels/sacrebleu`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/sacrebleu) | 2.9–15.2× |
| [toml-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/toml_mojo) | tomllib / tomlkit | config parsing | [`kernels/toml`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/toml) | 1.8–8× |
| [langdetect-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/langdetect_mojo) | langdetect | NLP | [`kernels/langdetect`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/langdetect) | 4.3–6.9× |
| [vader-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/vader_mojo) | vaderSentiment | sentiment | [`kernels/vader`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/vader) | 4.1× |
| [bio-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/bio_mojo) | Biopython `Bio.SeqIO` | bioinformatics | [`kernels/bioparse`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/bioparse) | 1.4–2.3× |
| [ta-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/ta_mojo) | pandas-ta-classic | technical analysis | [`kernels/ta`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/ta) | 1.8–93× |
| [jmespath-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/python/jmespath_mojo) | jmespath | JSON query | [`kernels/jmespath`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/jmespath) | 0.01–1.1× (honest) |

## TypeScript / Node (4 packages — `npm install @<name>-mojo/core`)

| Package | Accelerates | Domain | Kernel | Speedup (warm) |
|---|---|---|---|---:|
| [fuse-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/typescript/fuse-mojo) (`@fuse-mojo/core`) | Fuse.js 7.1.0 | fuzzy search | [`kernels/fuse`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/fuse) | 8.8–38.7× |
| [natural-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/typescript/natural-mojo) (`@natural-mojo/core`) | natural `LevenshteinDistance`, `DamerauLevenshteinDistance` | NLP | [`kernels/natural`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/natural) | 3.7–64.5× |
| [ckmeans-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/typescript/ckmeans-mojo) (`@ckmeans-mojo/core`) | simple-statistics `ckmeans` | clustering | [`kernels/ckmeans`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/ckmeans) | 1.6–3.4× |
| [minisearch-mojo](https://github.com/thyn-ai/mojo-kernels/tree/main/typescript/minisearch_fuzzy_mojo) (`@minisearch-mojo/core`) | MiniSearch fuzzy/prefix/suggest | search | [`kernels/minisearch_fuzzy`](https://github.com/thyn-ai/mojo-kernels/tree/main/kernels/minisearch_fuzzy) | 0.8–3.1× |

## Reading this table

- **Ranges span workload cells**, not run-to-run noise — small inputs and cold starts are where the low ends live. Peak-cell context is in [Benchmarks](Benchmarks).
- **Every package** also ships a vendored pure-language fallback (asserted at the same tolerance), per-platform self-contained binaries, an `<NAME>_MOJO_DISABLE_NATIVE=1` escape hatch, and a `backend_info()` diagnostic. See [Getting Started](Getting-Started).
- **Missing your library?** The target-selection bar and the contribution path are in [Writing a Kernel](Writing-A-Kernel); requests go to [GitHub Issues](https://github.com/thyn-ai/mojo-kernels/issues).

---

Apache-2.0, © 2026 Algenta

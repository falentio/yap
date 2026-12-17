---
title: Which Programming Languages Do LLMs Master Best — The Benchmark Evidence
category: technology
tags: [llm, code-generation, benchmarks, multipl-e, swe-bench, multilangbench, multilingual, low-resource-languages, training-data, cobol, rust]
status: complete
created: 2026-11-15
updated: 2026-11-15
sources:
  - https://arxiv.org/abs/2208.08227
  - https://arxiv.org/pdf/2208.08227v2
  - https://arxiv.org/html/2208.08227v4
  - https://nuprl.github.io/MultiPL-E
  - https://arxiv.org/abs/2504.02605
  - https://arxiv.org/html/2504.02605v1
  - https://multi-swe-bench.github.io/
  - https://github.com/multi-swe-bench/multi-swe-bench
  - https://www.swebench.com/multilingual.html
  - https://openai.com/index/low-resource-programming-languages/
  - https://zeniteq.com/openai-releases-multilangbench-for-legacy-coding-tests-b27cgc
  - https://news.lesbass.com/articles/openai-multilangbench-sqlite-eval-20-languages
  - https://cellcog.ai/blog/openai-cobol-low-resource-languages
  - https://contracollective.com/blog/claude-sonnet-5-vs-gpt-5-6-sol-multi-swe-bench-multilingual-coding-2026
  - https://benchlm.ai/benchmarks/swe-bench-multilingual
  - https://cubic.dev/bugbench/compare/claude-opus-5-5-vs-gpt-6-1-sol
  - https://cubic.dev/bugbench/languages
  - https://cubic.dev/bugbench/stats
  - https://sonarsource.com/blog/openai-gpt-6-1-sol-evaluation
  - https://sota2.com/research/sota/multilingual-code-generation-on-multipl-e-pass-at-1
  - https://sota2.com/research/sota/multilingual-code-evaluation-on-humaneval-x
  - https://trustthebench.com/benchmarks/multi-pl-e
  - https://mceval.github.io
  - https://arxiv.org/abs/2505.13004
  - https://arxiv.org/html/2505.13004v2
  - https://arxiv.org/abs/2507.03160
  - https://arxiv.org/html/2507.03160v4
  - https://arxiv.org/abs/2503.17181
  - https://arxiv.org/abs/2308.09895
  - https://github.com/ianbarber/in-distribution
  - https://raw.githubusercontent.com/ianbarber/in-distribution/main/report/REPORT.md
  - https://hackernoon.com/comparing-llms-coding-abilities-across-programming-languages
  - https://aider.chat/2024/12/21/polyglot.html
  - https://aider.chat/docs/leaderboards/
  - https://platform.claude.com/docs/en/models/sonnet-5-5/overview
  - https://developers.openai.com/api/docs/models/gpt-6-1-sol
confidence: medium
---

# Which Programming Languages Do LLMs Master Best — The Benchmark Evidence

## TL;DR

- **The answer has changed twice, and the second change is the one that matters.** Research through 2025 measured a steep per-language gradient — best Python agent resolving 52.20% of issues against 23.44% Java and 5.06% JavaScript ([Multi-SWE-bench](https://arxiv.org/html/2504.02605v1)). By late 2026 the same benchmark's Java/Python ratio roughly doubled, from 0.45 to about 0.87 ([Sonnet 5 vs GPT-5.6 Sol](https://contracollective.com/blog/claude-sonnet-5-vs-gpt-5-6-sol-multi-swe-bench-multilingual-coding-2026)).
- **The ordering survives; the magnitude collapsed.** Common, well-documented languages (Python, TypeScript, JavaScript, Java, Rust, Go, C++, C#) have converged into a band where the gap between first and last is within a few points and often statistically tied. What still trails is genuinely low-resource: **COBOL, Fortran, Visual Basic, OCaml** ([MultiLangBench, OpenAI 2026-10-19](https://openai.com/index/low-resource-programming-languages/)).
- **One generation moved COBOL 10.9% → 72.1%** on MultiLangBench, and 5.4% → 86.6% on OpenAI's COBOL migration test ([source](https://cellcog.ai/blog/openai-cobol-low-resource-languages)). The data-volume ceiling is real but no longer binding for mainstream languages — GPT-6 Astra clears 83% in 19 of 20 languages.
- **GPT-6.1 Sol (2026-09-29) is not uniformly better per language.** Its Bug Bench relative bug rate is 0.33 Rust, 0.05 Swift, 0.27 C#, 0.52 JavaScript, 0.53 Python — but 1.95 Go and 1.55 shell, and its *type safety and build errors* rate is 2.94 against a 1.00 average, the worst sub-score in its row ([Bug Bench](https://cubic.dev/bugbench/compare/claude-opus-5-5-vs-gpt-6-1-sol)). Language competence is per-language and per-model, not one scalar.
- **Still not answerable**: nobody publishes a current 20-language per-language pass table for frontier models on a *shared* task set, and the newest benchmark with that design (MultiLangBench) is vendor-run by OpenAI with no independent rerun found.

## Context

The question — *which programming languages are LLMs better at?* — is asked to decide tooling (should this service be in Rust if an agent maintains it?), to set review thoroughness per language, and to size expectations when a model leaves Python.

"It depends on the model generation" is not a dodge here; it is the dominant term. Two frontier releases frame the current state: [Claude Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/overview) (2026-09-28) and [GPT-6.1 Sol](https://developers.openai.com/api/docs/models/gpt-6-1-sol) (2026-09-29), with Claude Opus 5.5 on 2026-09-22 and GPT-6 Astra / GPT-6 Luna above and below Sol.

"LLM skill per language" is also not one measurement. It decomposes into four, and benchmarks cover them unevenly:

| Axis | What it measures | Benchmark that isolates it |
|------|------------------|----------------------------|
| Surface correctness of a function | can the model emit compiling, passing code for a spec | MultiPL-E, HumanEval-X, McEval, in-distribution study |
| Repository-scale agency | can an agent read a repo, locate the fault, patch it, pass tests | Multi-SWE-bench, SWE-bench Multilingual |
| Whole-program construction | can it build a working system in that language over a long session | MultiLangBench |
| Defect rate in shipped code | how many bugs per line does its output carry | Bug Bench |

## Findings

### The benchmarks, and what each one actually covers

| Dimension | MultiPL-E | McEval | HumanEval-X | Multi-SWE-bench | SWE-bench Multilingual | MultiLangBench | Bug Bench | Aider polyglot | in-distribution |
|---|---|---|---|---|---|---|---|---|---|
| Languages | 18 + Python | 40 | 5 | 7 + Python | 9 | 20 | 18 | 6 | 8 |
| Task shape | translated HumanEval/MBPP stubs | handwritten gen/explain/complete | translated HumanEval | real GitHub issue → patch | real issue → patch | build a SQLite-compatible engine | bug rate in real reviewed code ([stats](https://cubic.dev/bugbench/stats)) | Exercism edit task | 20 fixed numeric problems |
| Metric | pass@k | pass@1 | pass@1 | resolved % | resolved % | test pass % | relative bugs/line | pass rate (aggregate) | pass@k, k ≤ 128, n = 200 |
| Per-language split published | yes (mixed-effects) | partly | yes | yes | figure only, no numbers | yes | yes | **no** | yes |
| Newest models covered | 2022 | 2024 | 2025 | 2026 | 2026 | 2026 | 2026 | 2025 | 2026 |

Sources: [MultiPL-E](https://arxiv.org/abs/2208.08227) and [its docs](https://nuprl.github.io/MultiPL-E), [McEval](https://mceval.github.io), [HumanEval-X](https://sota2.com/research/sota/multilingual-code-evaluation-on-humaneval-x), [Multi-SWE-bench](https://github.com/multi-swe-bench/multi-swe-bench), [SWE-bench Multilingual](https://www.swebench.com/multilingual.html), [MultiLangBench](https://openai.com/index/low-resource-programming-languages/), [Bug Bench](https://cubic.dev/bugbench/languages), [Aider polyglot](https://aider.chat/2024/12/21/polyglot.html), [in-distribution](https://github.com/ianbarber/in-distribution).

Two of these are the only ones with current frontier coverage *and* a per-language split: MultiLangBench and Bug Bench. Both have caveats — MultiLangBench is OpenAI's own benchmark, run by OpenAI, with no independent rerun located; Bug Bench measures defect density in code an agent wrote inside real reviews, so it is a quality signal conditioned on which repos and tasks its customers happened to run.

### Current state (2026) — the wide table

Per-language numbers for the newest models, each column on its own scale. Bug Bench is **lower-is-better**, indexed to 1.00 = average across all models.

| Language | MultiLangBench GPT-5.6 Sol | MultiLangBench GPT-6 Luna | MultiLangBench GPT-6 Astra | Multi-SWE-bench Sonnet 5 | Multi-SWE-bench GPT-5.6 Sol | Bug Bench GPT-6.1 Sol | Bug Bench Opus 5.5 |
|---|---|---|---|---|---|---|---|
| Python | not reported by language | — | — | 51.2% | 52.0% | 0.53 | 1.01 |
| TypeScript | — | — | — | 45.9% | 43.8% | 0.99 (tied) | 1.02 (tied) |
| JavaScript | — | — | — | not in split | — | 0.52 | 1.24 |
| Java | — | — | — | 44.6% | 40.3% | 0.46 (best model: Opus 5.5) | 0.46 |
| Rust | — | — | — | 33.1% | 29.7% | 0.33 | 1.19 |
| C++ | — | — | — | not in split | — | — | — |
| Go | — | — | — | not in split | — | 1.95 | 1.30 |
| C# | — | — | — | — | — | 0.27 | 1.22 |
| Swift | — | — | — | — | — | 0.05 | 0.85 |
| SQL | — | — | — | — | — | 0.34 | 0.73 |
| Shell | — | — | — | — | — | 1.55 (tied) | 0.99 (tied) |
| OCaml | 25.6% | 34.1% | 85.8% | — | — | — | — |
| Fortran | 21.4% | 31.4% | 83.5% | — | — | — | — |
| Visual Basic | 27.5% | 41.6% | 89.4% | — | — | — | — |
| COBOL | 10.9% | 17.1% | 72.1% | — | — | — | — |

Sources: [MultiLangBench per-language](https://news.lesbass.com/articles/openai-multilangbench-sqlite-eval-20-languages) (OpenAI's four published per-language rows; the other 16 are not disclosed in any source found); [Multi-SWE-bench per-language](https://contracollective.com/blog/claude-sonnet-5-vs-gpt-5-6-sol-multi-swe-bench-multilingual-coding-2026); [Bug Bench per-language](https://cubic.dev/bugbench/compare/claude-opus-5-5-vs-gpt-6-1-sol).

The Bug Bench column is the most surprising and the most useful, because it is the only per-language signal drawn from real code rather than a benchmark harness. It contradicts the training-data prior twice over: Rust is GPT-6.1 Sol's *second-best* language (0.33) while Go is its worst by a wide margin (1.95), and Swift at 0.05 is better than Python's 0.53. It also shows the per-model interaction clearly — in Go, Claude Opus 5.5 (1.30) beats GPT-6.1 Sol (1.95); in Rust the ranking reverses sharply (1.19 vs 0.33).

### What the 2022–2025 generation measured, and why it no longer describes 2026

The historical evidence is not wrong, it is dated. MultiPL-E established the shape with a mixed-effects model that made Python the reference level ([Table 6](https://arxiv.org/pdf/2208.08227v2)):

| Language | Codex β vs Python | Odds ratio |
|---|---|---|
| C++ | +0.17 | 1.19 |
| JavaScript | +0.15 | 1.16 |
| TypeScript | +0.10 | 1.11 |
| PHP | −0.006 (n.s.) | 0.99 |
| Scala | −0.24 | 0.79 |
| Rust | −0.30 | 0.74 |
| Ruby | −0.31 | 0.73 |
| Lua | −0.48 | 0.62 |
| Swift | −0.62 | 0.54 |
| Java | −0.63 | 0.53 |
| Julia | −0.87 | 0.42 |
| Perl | −1.10 | 0.33 |
| Go | −1.14 | 0.32 |
| C# | −1.45 | 0.23 |
| Bash | −1.75 | 0.17 |
| D | −1.97 | 0.14 |
| R | −2.02 | 0.13 |
| Racket | −2.36 | 0.09 |

Those are log-odds: −0.30 for Rust multiplies the odds of passing by e^−0.30 ≈ 0.74, and −2.36 for Racket by ≈ 0.09. The paper used log-odds because raw pass@1 for its 2022 models sat near zero in several languages, where a point-scale difference would be noise.

The repository-scale benchmark told the same story with harder numbers. Under the MagentLess agent, OpenAI-o1 resolved 48.20% of Python issues and then 21.09% Java, 7.11% Rust, 5.80% TypeScript, 5.43% C++, 5.06% JavaScript, 4.44% Go, 1.56% C ([Table 4](https://arxiv.org/html/2504.02605v1)). Best-of-27 per language: 52.20% Python against 23.44% Java, 15.90% Rust, 14.73% C++, 11.16% TypeScript, 8.59% C, 7.48% Go, 5.06% JavaScript. The authors attributed the drop to task composition (77.1% medium and hard issues), Python-tuned execution environments, and Python-heavy training data ([paper](https://arxiv.org/abs/2504.02605), [§6.1.1](https://arxiv.org/html/2504.02605v1)).

SWE-bench Multilingual, on Claude 3.7 Sonnet, reported 43% on 300 tasks across 9 languages versus 63% on SWE-bench Verified, and found resolution rate varies by language with **Rust highest and C/C++ lowest** — an ordering that contradicts everything else here and that the author himself flags as possibly a task-difficulty artefact, since no human difficulty annotations exist ([swebench.com](https://www.swebench.com/multilingual.html)).

### The 2026 compression

Two independent measurements show the mid-tier languages closing on Python.

**Multi-SWE-bench, one generation apart.** The 2025 best-per-language table put Java at 45% of Python's resolved rate and Rust at 30%. These are different runs by different authors on a benchmark that has been revised, so the ratio is indicative rather than a controlled before/after. The 2026 Sonnet 5 / GPT-5.6 Sol run puts Java at 44.6% against Python's 51.2% — **87%** — and Rust at 33.1% against 51.2% — **65%** ([2026 run](https://contracollective.com/blog/claude-sonnet-5-vs-gpt-5-6-sol-multi-swe-bench-multilingual-coding-2026), [2025 table](https://arxiv.org/html/2504.02605v1)). The paper's own framing still holds directionally — "even the best models collapse beyond Python" was its NeurIPS 2025 slide claim — but the collapse is much shallower a year later.

**Aggregate leaderboards moved up in parallel.** SWE Multilingual 2026 ranks Claude Opus 5.5 at 93.9%, Sonnet 5.5 at 90.3%, Opus 5 at 89.5%, Claude Fable 5.1 at 89.1%, and the open-weights Ling 3.1 Flash at 88.5% across 60 evaluated models ([benchlm.ai](https://benchlm.ai/benchmarks/swe-bench-multilingual)), on a benchmark whose task set is documented at the [Multi-SWE-bench project site](https://multi-swe-bench.github.io/). A 2024 baseline of 43% on the same family of tasks ([swebench.com](https://www.swebench.com/multilingual.html)) is a different dataset version, so read the direction, not the delta. The same warning applies to the Java/Python ratio above: it compares a 2025 paper table against a 2026 third-party run.

**MultiLangBench is the cleanest current per-language design** — one spec (a SQLite-compatible engine), 20 languages, same test suite, long-horizon. It is also where the low-resource floor is visible:

| Model | Average | COBOL | Fortran | Visual Basic | OCaml |
|---|---|---|---|---|---|
| GPT-5.6 Sol | 26.8% | 10.9% | 21.4% | 27.5% | 25.6% |
| GPT-6 Luna | 40.3% | 17.1% | 31.4% | 41.6% | 34.1% |
| GPT-6 Astra | 87.4% | 72.1% | 83.5% | 89.4% | 85.8% |

GPT-6 Astra clears 83% in **19 of 20** languages; COBOL is the one exception at 72.1% ([OpenAI](https://openai.com/index/low-resource-programming-languages/), [per-language rows](https://zeniteq.com/openai-releases-multilangbench-for-legacy-coding-tests-b27cgc)). Cost per sample fell too: GPT-6 Luna reaches 40.3% at ~$0.77 versus GPT-5.6 Sol's ~$3.48 for 26.8% ([table](https://news.lesbass.com/articles/openai-multilangbench-sqlite-eval-20-languages)).

OpenAI's companion COBOL migration test is the sharpest single data point in this whole document: **5.4% for GPT-5.6 Sol, 86.6% for GPT-6.1 Sol at low reasoning effort, 97.9% at higher effort**, at 61% of the older model's cost ([OpenAI](https://openai.com/index/low-resource-programming-languages/)). The test requires byte-for-byte output parity on hidden tests, so it is not a fuzzy metric — a migration that rounds decimals where COBOL truncates fails despite producing plausible code.

### Training-data volume was the mechanism — and it is being engineered around

The clearest quantitative account came from a study that froze 20 numerical problems and varied only the language, 200 samples per condition, k up to 128 ([REPORT.md](https://raw.githubusercontent.com/ianbarber/in-distribution/main/report/REPORT.md)):

| Model | Python | TypeScript | Go | Rust | Kotlin | OCaml | Zig | Hack |
|---|---|---|---|---|---|---|---|---|
| GPT-4.1 Mini | .93 | .94 | .95 | .89 | .90 | .76 | .14 | .43 |
| Gemini 3 Flash | .99 | 1.00 | .91 | .94 | .99 | .86 | .55 | .76 |
| OLMo 3.1 32B | .72 | .43 | .46 | .43 | .29 | .08 | .00 | .05 |
| Kimi K2.5 (adjusted) | .97 | .95 | .86 | .95 | .91 | .94 | .79 | .47 |
| GLM-5 (adjusted) | .98 | .95 | .86 | .95 | .93 | .90 | .88 | .68 |

Kimi and GLM rows are computed over non-empty responses only (GLM-5 emitted an empty response 49% of the time, Kimi 59%), so their practical throughput is worse than the table suggests.

For OLMo 3.1, whose training mix is public, pass@1 is log-linear in gigabytes of the language in The Stack — Python 60.40 GB, TypeScript 26.52, Go 23.78, Rust 9.11, Kotlin 5.68, OCaml 1.03, Zig 0.18, Hack 0.00 — with **R² = 0.91, p = 0.001** across the 7 languages with non-zero data. That is a strong fit, and it is the best single explanation for the 2022–2025 ordering.

The 2026 results are what happens when labs attack the bottom of that curve directly. A MultiPL-E follow-up showed semi-synthetic data lifts low-resource languages ([transfer paper](https://arxiv.org/abs/2308.09895)), and OpenAI's own framing for MultiLangBench is explicit: these are "languages [that] have less code and documentation available for models to learn from," and the results "show that our models are becoming significantly better at working with a wide range of programming languages" ([OpenAI](https://openai.com/index/low-resource-programming-languages/)).

Two 2022 claims survive the update. First, the failure mode is *surface* knowledge, not reasoning: GPT-4.1 Mini hit 43% on Hack, absent from code corpora, by writing correct algorithms in obsolete syntax, and Zig failures concentrated on the wrong print function ([REPORT.md](https://raw.githubusercontent.com/ianbarber/in-distribution/main/report/REPORT.md)). Second, reasoning effort flattens the gradient — which is exactly the lever that produced the 2026 jump, since GPT-6.1 Sol's COBOL migration score is 86.6% at low effort and 97.9% at high ([OpenAI](https://openai.com/index/low-resource-programming-languages/)).

### Where the ranking still inverts, today

- **Java is not behind Python in practice.** It is the single language where Claude Opus 5.5 puts up its best per-language bug rate (0.46), and Sonar's Java-only benchmark puts GPT-6.1 Sol at **85.29%** pass rate across 544 test-backed tasks, up from GPT-6 Sol's 83.09% and just under GPT-6 Astra's 85.85% ([Sonar](https://sonarsource.com/blog/openai-gpt-6-1-sol-evaluation)). In the 20-SLM study the pass@1 median is highest for Java (0.25), then Python and JavaScript (0.23), then C++ (0.16) ([paper](https://arxiv.org/abs/2507.03160), [language table](https://arxiv.org/html/2507.03160v4)).
- **Go is GPT-6.1 Sol's weak spot, not Rust.** Bug Bench rates Go at 1.95 and shell at 1.55 against Rust's 0.33 and Swift's 0.05 ([Bug Bench](https://cubic.dev/bugbench/compare/claude-opus-5-5-vs-gpt-6-1-sol)). Its *type safety and build errors* category is 2.94 — nearly three times average — while Rust, the language with the strictest type system, sits at 0.33.
- **Rust keeps over-performing its corpus.** 9.11 GB against Python's 60.40 — a 6.6x deficit — and yet .89 for GPT-4.1 Mini, .95 for Kimi and GLM on in-distribution tasks; statistically tied with Python and Java on all five LeetCode models ([HackerNoon](https://hackernoon.com/comparing-llms-coding-abilities-across-programming-languages)); 33.1% resolved on Multi-SWE-bench against Java's 44.6%; and GPT-6.1 Sol's second-best Bug Bench language. Four independent signals agree, and no source found explains it. Candidate explanations — a strict compiler acting as a self-checking oracle, high documentation density per byte of corpus — remain untested [unverified].
- **C++ and JavaScript sit at the bottom of the repository-scale metric**, not the top: 5.06% and 14.73% best-per-language on Multi-SWE-bench ([Table 4](https://arxiv.org/html/2504.02605v1)), even though Codex's function-level β puts both *above* Python ([MultiPL-E](https://arxiv.org/pdf/2208.08227v2), [appendix](https://arxiv.org/html/2208.08227v4)). Function-level skill and repo-level skill do not rank languages the same way.

### Efficiency is a separate, differently-ordered axis

Correctness and efficiency do not rank languages alike, and this has not been re-measured for 2026 models. Across six languages the most efficient LLM-generated solutions reach only ~62% of human-expert efficiency (Qwen3-32B), and the authors find *better* efficiency in Python, Ruby and JavaScript than in Java, C++ and Go ([EffiBench-X](https://arxiv.org/abs/2505.13004)). Per model it swings hard: DeepSeek-R1's execution-time efficiency is 67.30% in Python but 52.23% in Java, a 15-point drop on the same tasks ([§5.3](https://arxiv.org/html/2505.13004v2)). The dominant failure mode is algorithm choice, not micro-optimisation — GPT-4o's inefficiency is 37.1% algorithmic-complexity-driven.

So the warning stays asymmetric: the language a model *writes* worst is not necessarily where its code is *slowest*.

### What the numbers still cannot tell you

- **Almost nobody publishes a current, complete, per-language table.** MultiLangBench discloses 4 of 20 languages publicly; Multi-SWE-bench's 2026 run publishes 4 of 7; SWE-bench Multilingual reports a resolution-by-language *figure* with no underlying numbers. Any 2026 ranking rests on partial disclosure.
- **The newest per-language evidence is vendor-run.** MultiLangBench was built and executed by OpenAI, and no independent rerun was found as of 2026-10-21. OpenAI itself says production migrations need expert review and testing against business rules ([OpenAI](https://openai.com/index/low-resource-programming-languages/)). Treat 87.4% as OpenAI's measurement of OpenAI's model.
- **Bug Bench is conditioned on real usage.** Its per-language rates come from AI-written code that customers' repos happened to route through cubic's review, so language mix, task mix and reviewer population are not controlled.
- **Aggregates hide the per-language story by construction.** SWE Multilingual's aggregate rose to 93.9% for Opus 5.5 ([benchlm.ai](https://benchlm.ai/benchmarks/swe-bench-multilingual)), but an aggregate over 9 languages cannot say whether Rust improved as much as Python. Same problem at [llm-stats' MultiPL-E page](https://trustthebench.com/benchmarks/multi-pl-e) and Aider's polyglot leaderboard, which still reports one score per model over 225 exercises in six languages ([leaderboards](https://aider.chat/docs/leaderboards/)). The MultiPL-E aggregate leaderboards show the same shape, top score 91.2% for Gemini-3-Pro, with no language split ([sota2](https://sota2.com/research/sota/multilingual-code-generation-on-multipl-e-pass-at-1)).
- **Contamination is unestimated everywhere.** MultiPL-E's own audit rates contamination risk HIGH, with a static snapshot and public test sets ([trustthebench](https://trustthebench.com/benchmarks/multi-pl-e)). MultiLangBench ships its setup on GitHub, which makes independent verification possible but also future contamination likelier.
- **Model generations do not compare.** MultiPL-E's numbers are Codex/InCoder-era; Multi-SWE-bench's 2025 table is GPT-4o/o1/o3-mini/Claude 3.5–3.7; the 2026 columns are Sonnet 5, Opus 5.5, GPT-5.6/6/6.1 Sol and GPT-6 Astra. The *ordering* is far more stable than the *sizes*.

### Decision rule

| If you need to know … | Use | Do not use |
|---|---|---|
| whether to expect more failures reviewing a language | Bug Bench per-language rate for that model, or Multi-SWE-bench's language split | an aggregate HumanEval score |
| how much to trust a one-shot function the model wrote | MultiPL-E / HumanEval-X / in-distribution for that language | a Python score extrapolated |
| whether a maintenance or migration job in a legacy language is tractable | MultiLangBench or the COBOL migration eval, and only as a ceiling | any Python-only benchmark |
| whether the generated code is acceptable in production perf terms | EffiBench-X efficiency ratio, not pass@1 | any pass@k-only benchmark |
| whether the model will pick a sane language at all | the [preferences study](https://arxiv.org/abs/2503.17181) — it mostly will not | any correctness benchmark |

## Open Questions

- No benchmark publishes a current, complete, 20-language per-language pass table for GPT-6.1 Sol and Claude Sonnet 5.5 on a shared task set. MultiLangBench is the closest design; it discloses four languages and its results are vendor-reported.
- Whether multi-agent scaffolds close the AWS multi-language gap or only the harness gap is not resolved. The Multi-SWE-bench best-per-language table is composed of different models under different agents, so its 2025 numbers confound model skill with scaffolding.
- Rust's over-performance against its corpus size now has four independent confirmations and still no published explanation.
- **Type safety and build errors at 2.94 for GPT-6.1 Sol** — nearly triple average, and worst in its row — has no published breakdown by language. That is the single most decision-relevant gap: if those errors are concentrated in Rust or C++, Bug Bench's 0.33 and the in-distribution .89 are both misleading.
- No source measured per-language *review* skill (reading and critiquing human-written code) as distinct from the defect rate of generated code. Every benchmark here measures generation, directly or by proxy.

## Related

- [SVG Icon Sources for Programming Languages, Frameworks, and Dev Tools](./svg-icons-for-programming-languages.md)
- [Context Compaction Across Coding Agents](./coding-agent-compaction-comparison.md)

## Changelog

- 2026-11-15 — created. Repository had no prior coverage of LLM code benchmarks (grepped `research/`, `notes/` for multipl-e, humaneval, llm bench). All primary numbers pulled through TinyFish search and fetch; no fallback tooling used.
- 2026-11-15 — revised for current frontier models. The first pass leaned on GPT-4.1 Mini and Gemini 3 Flash as its most recent per-language evidence; that is a 2025 generation and materially understates 2026 capability. Added GPT-6.1 Sol (2026-09-29), Claude Sonnet 5.5 (2026-09-28), Claude Opus 5.5 (2026-09-22), GPT-6 Astra and GPT-6 Luna via MultiLangBench, the COBOL migration eval, the 2026 Multi-SWE-bench run, Bug Bench per-language rates and Sonar's Java pass rate. Headline finding inverted from "the gradient is large" to "the ordering survives, the magnitude collapsed" — Java/Python on Multi-SWE-bench roughly doubled from 0.45 to 0.87 in one generation, and COBOL went 10.9% to 72.1%. Bug Bench added as the only per-language signal from real reviewed code. Reversals section rewritten: Go is now GPT-6.1 Sol's weak language rather than Rust.

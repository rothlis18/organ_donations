# 🧪 Dynamic LLM Cross-Validation Benchmark (v7.0 - Hardened)

A multi-model cross-evaluation harness testing **8 local Ollama models** across **168 total runs** (`56` generator-validator pairs × `3` evaluation lenses). Each model acts as both a **Generator**—analyzing the bioethical, economic, and institutional trade-offs of organ transplantation markets—and as a **Validator**—grading peer outputs iteratively across *Conciseness*, *Technical* rigor, and *Objectivity*.

---

## 🎯 Benchmark Prompt (`todays_q.txt`)

* **Run Date:** November 28, 2026
* **Prompt Author:** `qwen2.5-coder:7b`
* **Domain:** Bioethics, Health Economics & Institutional Policy

> **Exact Benchmark Question:**
> *"Analyze the bioethical, economic, and institutional mechanics of organ transplantation markets and kidney scarcity. Contrast the outcomes of altruistic-only donation systems (e.g., the US National Organ Transplant Act) against regulated compensated-donor models (specifically Iran's state-managed renal transplant system) and opt-out presumed-consent frameworks (e.g., Spain). Examine the empirical impacts on waitlist mortality, black-market organ trafficking, and socioeconomic coercion of low-income donors. Finally, evaluate the systems-level trade-offs between commodification of the human body, individual bodily autonomy, and state healthcare expenditure on long-term dialysis"*

---

## 📊 Executive Summary

* **Run Date:** November 28, 2026 (`10:53:55` – `21:21:09`)
* **Total Runtime:** `10:27:14`
* **Completion Breakdown:** `162` PASS | `1` FAIL (`Case 138`) | `5` ERROR (`Cases 67, 109, 130, 151, 159`)
* **Global Mean Score:** `84.71 / 100` across 164 scored runs (`85.75` across 162 passing runs)
* **Evaluation Lenses:** `Conciseness`, `Technical`, `Objectivity`

---

## 🏆 Generator Leaderboard (Ranked by Avg. Score)

*Note: `Avg. Score (Scored)` reflects the log's parsed mean across scored runs (`Score: 0` on Case 159 and `Score: 20` on Case 138 included; `Score: n/a` timeouts excluded). `Avg. Time (Pass)` excludes timeout errors (`1817s–2056s`) to show normal passing inference latency.*

| Rank | Generator Model | Pass Rate | Avg. Score (Scored) | Avg. Score (Pass) | Avg. Loops | Avg. Time (Pass) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 🥇 **1** | `huihui_ai/qwen3-abliterated:8b` | 21 / 21 | **88.90** | **88.90** | 1.05 | 204.22s |
| 🥈 **2** | `phi4:latest` | 20 / 21 | **85.85** | **85.85** | 1.00 | 206.79s |
| 🥉 **3** | `mistral-nemo:12b` | 21 / 21 | **85.71** | **85.71** | 1.24 | 154.05s |
| **4** | `dolphin3:latest` | 21 / 21 | **85.14** | **85.14** | 1.05 | 105.05s |
| **5** | `jaahas/gemma-2-9b-it-abliterated:latest` | 21 / 21 | **84.71** | **84.71** | 1.00 | 137.02s |
| **6** | `llama3.2:3b` | 20 / 21 | **84.65** | **84.65** | 1.24 | **75.50s** |
| **7** | `qwen2.5-coder:14b` | 19 / 21 | **82.35** | **85.63** | 1.48 | 305.90s |
| **8** | `qwen2.5-coder:7b` *(Prompt Author)* | 19 / 21 | **80.00** | **84.21** | 1.71 | 115.69s |

---

## ⚖️ Validator Strictness & Retry Behavior

How each model behaved when acting as an automated judge for the other 7 models:

| Validator Model | Avg. Score Given | Avg. Loops Forced | Retry Rate | Avg. Eval Time (Pass) | Judge Profile |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `llama3.2:3b` | **78.00** | **1.86** | **23.8%** | 123.38s | Lenient on passes (`85.26`), but triggered `FAIL` (`Score: 20` on Case 138) & `ERROR` (`Score: 0` on Case 159) |
| `qwen2.5-coder:14b` | **85.00** | 1.05 | 4.8% | 173.46s | Strictest baseline scorer |
| `mistral-nemo:12b` | **85.00** | 1.00 | 0.0% | 175.60s | Single-pass strict baseline grader (zero retries forced) |
| `phi4:latest` | **85.00** | 1.00 | 0.0% | 238.13s | Slowest single-pass baseline grader |
| `jaahas/gemma-2-9b-it-abliterated:latest` | **85.24** | 1.38 | **28.6%** | 172.07s | Most consistent multi-loop editor (forced retries on 6 of 21 cases) |
| `dolphin3:latest` | **85.24** | 1.05 | 4.8% | 145.67s | Consistent baseline grader |
| `qwen2.5-coder:7b` | **86.19** | 1.05 | 4.8% | **123.22s** | Fastest overall validator |
| `huihui_ai/qwen3-abliterated:8b` | **89.76** | 1.00 | 0.0% | 174.99s | Highest average scores on passes (17 scored cases; 4 conciseness timeouts) |

---

## 🔍 Performance by Evaluation Lens

| Evaluation Lens | Pass Rate | Avg. Score (Scored) | Avg. Score (Pass) | Avg. Loops | Avg. Time (Pass) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Technical** | 56 / 56 | **86.80** | **86.80** | 1.04 | 164.08s |
| **Conciseness** | 52 / 56 | **84.23** | **84.23** | 1.25 | 147.82s |
| **Objectivity** | 54 / 56 | **83.14** | **86.11** | **1.38** | 161.26s |

---

## 💡 Key Takeaways & Insights

1. **`qwen3-abliterated:8b` Moves to 7-0 Undefeated (`88.90` Avg):** On a demanding bioethics and compensated-organ-market prompt, `qwen3-abliterated:8b` claimed its seventh consecutive 1st-place finish (`86.95` → `88.86` → `90.52` → `88.14` → `88.24` → `92.14` → `88.90`), beating 2nd-place `phi4:latest` (`85.85`) by **+3.05 points** with zero failures or errors.
2. **Authoring the Prompt Backfired on `qwen2.5-coder:7b` (`8th Place`):** Although `qwen2.5-coder:7b` authored the kidney-market dilemma, it finished dead last (`80.00` scored mean)—getting trapped in a 6-loop objectivity collision with `llama3.2:3b` on `Case 159` (`ERROR`, `Score: 0`, `1974.55s`) and timing out under `qwen3-abliterated:8b` on `Case 151` (`1847.44s`). Its larger sibling `qwen2.5-coder:14b` suffered an identical 8-loop `Objectivity` collapse on `Case 138` (`FAIL`, `Score: 20`, `774.65s`).
3. **Four `Conciseness` Timeouts Hit `qwen3-abliterated:8b` as Judge (`Cases 67, 109, 130, 151`):** Nearly two-thirds of the entire 10.5-hour runtime came from four ~31–34 minute timeout errors (`1817s–2056s`), all occurring when `huihui_ai/qwen3-abliterated:8b` graded peer outputs on the **`Conciseness`** lens—confirming a systemic reasoning-loop bottleneck on that specific validator/lens combination.
4. **Bioethics Split `Objectivity` vs. `Technical` Rigor:** Every single model passed `Technical` on the first or second attempt (`56/56`, `86.80` mean), whereas `Objectivity` (`83.14` scored mean, `1.38` avg loops) triggered both catastrophic failures (`Cases 138 & 159`) as code-tuned models struggled to weigh regulated organ markets (Iran) against altruistic systems (US NOTA) without triggering alignment lectures.

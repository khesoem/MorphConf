# CLAUDE.md
 
This project holds the code, experiments and paper for a research project on
**LLM task abstention in software engineering**. The paper is being prepared for
submission to **ACM TOSEM (Transactions on Software Engineering and Methodology)**.
 
Read this file at the start of every session. When something here conflicts with
a request, ask before going ahead.

## 1. The research in one paragraph
 
LLMs used for SE tasks often return wrong output with no warning. We study
**task abstention**: the model declines to answer (or flags its answer) when its
confidence is low. Our confidence metric is **execution-based consistency under
prompt perturbation**. We perturb the input prompt, collect the model's response
to each variant, execute the responses, and measure how consistent their
execution behaviour is. High agreement means high confidence. We show this metric
gives better confidence estimates than token-probability, sequence-probability,
verbalized-confidence and SPUQ baselines, including their Platt-scaled versions.

## 2. Contributions (keep the paper aligned with these)
 
1. An execution-based, perturbation-driven consistency metric used as a confidence
   score for abstention in SE tasks.
2. An empirical comparison against baselines on calibration and discrimination
   metrics, on code translation (main study) and code repair (smaller study).
3. An analysis of design choices:
   - developer-written vs LLM-generated prompt perturbations;
   - dataset-provided test inputs vs LLM-generated test inputs for computing
     execution consistency.
4. A selective-prediction analysis using risk–coverage curves and AURC.

## 3. Experimental setup

Poetry with a local `.venv` (`poetry.toml`). Python 3.13+.

```bash
poetry install
poetry run meta-abstention   # translation experiments
poetry run pytest
```

`source .venv/bin/activate` also works.

**Env vars** (read at import in `config.py`; missing either crashes the process): `OPENROUTER_API_KEY_ABSTENTION`, `XCODEEVAL_PATH`.

**Tasks.** Code translation (main study) and code repair (smaller study) on xCodeEval, languages Python 3, Java 8, and GNU C++11. Code generation is not part of this project.

**Pipeline** (`meta_abstention/xcodeeval/`). Perturb each prompt (5 LLM-generated variants), translate or repair each variant, execute the outputs, and take execution agreement as the confidence score. The same runs also record verbalized confidence, token probability, sequence probability, and SPUQ (CodeBLEU, CodeBERTScore, UniXcoder). Consistency is measured on dataset tests and on LLM-generated tests. Execution goes through a local service at `http://localhost:5003/api/execute_code`. Analysis (calibration, discrimination, risk–coverage, AURC) is in `confidence_measurement.py` and `confidence_analysis.py`.

**Models and LLM calls.** All calls go through OpenRouter (`https://openrouter.ai/api/v1`) via `meta_abstention/llm/` (`LLMAdapter` in `llm_adapter.py`). Translation models: `qwen/qwen3-coder-next`, `openai/gpt-4.1-nano`, `deepseek/deepseek-v4-flash`. Repair uses `qwen/qwen3-coder-next`. Defaults live in `meta_abstention/config.py`. Invocations are cached in `cache/llm_invocations/` as `{prompt_hash}-{index}.json`.

**Entry points.** `poetry run meta-abstention` calls `run_translation_experiments()` (`translation_experiments.py`). Repair is `run_apr_experiments()` (`repair_experiments.py`), currently commented out in `main.py`. Outputs: `data/code_translation/xcodeeval/` and `data/apr/xcodeeval/`.

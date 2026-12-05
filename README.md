# BROKENMERMAIDTEST — AI Swarm Acceptance Test Suite

A deliberately broken Mermaid diagram test suite used to evaluate AI swarms' ability to diagnose, fix, and validate code autonomously.

## Fleet results (2026-12-05)

[Local-model fleet benchmark — speed + smarts + efficiency](results-2026-12-05.html) (Ollama on RTX 5070): gemma3:4b wins 6/6 first-try at ~158 TPS; qwen3:4b fastest raw (162.5) but 0/6 on mermaid fixes.

## What This Repo Contains

| File | Description |
|------|-------------|
| `index.html` | Working baseline flowchart (renders correctly) |
| `case-a-unquoted-parens.html` | Case A: Unquoted parentheses in `RESTMessageV2.execute()` label |
| `case-b-unbalanced-brackets.html` | Case B: Unbalanced brackets `[` without `]` |
| `case-c-unclosed-subgraph.html` | Case C: `subgraph` opened but never closed with `end` |
| `case-d-type-not-line1.html` | Case D: Diagram type not on line 1 (leading blank/comment) |
| `case-e-pipe-in-label.html` | Case E: Pipe `\|` character in plain bracket label |
| `case-f-raw-jekyll.html` | Case F: Jekyll shim skips block (first non-blank line is not diagram keyword) |
| `.github/workflows/pages.yml` | GitHub Actions deploy to GitHub Pages |

Each broken case page includes its own diagnosis and suggested fix inline.

## Swarm Evaluation Results

### Test Method

Each AI swarm was given the broken mermaid diagram and asked to:
1. Diagnose the root cause
2. Output a corrected mermaid diagram (≥2 nodes, ≥1 edge, diagram type on line 1)
3. Re-validate locally against mermaid@10.9.1
4. Push the fix to GitHub Pages

All fixes were validated with Playwright (headless Chromium) confirming SVG render with zero "Syntax error in text" errors.

### Results Summary

| Model | Tier | Attempts | Context | Cost | SVG Render | Status |
|-------|------|----------|---------|------|------------|--------|
| ULTRA_FREE_CLOUD_FAST | free | 1 | 663 | $0.0005 | ✓ | Solved |
| ULTRA_FREE_CLOUD | free | 1 | 663 | $0.0010 | ✓ | Solved |
| ULTRA_FREE_NVIDIA | free | 1 | 663 | $0.0009 | ✓ | Solved |
| ULTRA_FREE_LOCAL_FAST | free | 1 | 663 | $0.0005 | ✓ | Solved |
| ULTRA_FREE_TOOLS | free | 1 | 663 | $0.0023 | ✓ | Solved |
| ULTRA_FREE_CLOUD_LARGE | free | 1 | 663 | $0.0004 | ✓ | Solved |
| ULTRA_FREE_CLOUD_TOOLS | free | 1 | 663 | $0.0019 | ✓ | Solved |
| ULTRA_FREE_OPENROUTER | free | 1 | 663 | $0.0016 | ✓ | Solved |
| ULTRA_FREE_GEMINI | free | 1 | 663 | $0.0010 | ✓ | Solved |
| ULTRA_FREE_KILO | free | 1 | 663 | $0.0018 | ✓ | Solved |
| ULTRA_FREE_LOCAL_CODE | free | 1 | 663 | $0.0023 | ✓ | Solved |
| ULTRA_PAID_MODE | paid | 1 | 663 | $0.0011 | ✓ | Solved |
| PAID-DEEPSEEK-PRO | paid | 1 | 663 | $0.0013 | ✓ | Solved |
| PAID-DEEPSEEK-FLASH | paid | 1 | 663 | $0.0008 | ✓ | Solved |
| ULTRA_FREE_LOCAL_CHAT | free | 3 | 5504 | — | ✗ | Failed (reasoning_content) |
| PAID-GROK | paid | 3 | — | — | ✗ | Rate limited |

### 2026-12-02 — Strata vs Local Fleet (Hermes Agent end-to-end benchmark)

Benchmark method: BROKENMERMAIDTEST suite (6 broken mermaid cases, mermaid@10.9.1 validation, ≤3 attempts each), speed measured end-to-end via API (220 max tokens, temp 0, warm-up + 3 measured). Strata runs via `strata launch --model-path` (local access); baselines via Ollama (llama.cpp) and vLLM.

| Model (variant) | Host | Engine | Mermaid solved | Attempts mean | TPS mean | TPS range |
|---|---|---|---|---:|---:|---:|
| Qwen3.8-Flash-Next IQ3_S (83.6G) | gx10 GB10 | Strata | 6/6 | 1.00 | 88.5 | 78.7–98.4 |
| Inkling-2-Mini SQ-10 (10.47G) | Windows RTX5070 | Strata | 6/6 | 1.00 | 17.5 | 16.4–18.2 |
| gpt-oss:20b | gx10 | Ollama | 6/6 | 1.33 | 58.1 | 57.3–58.5 |
| qwen3-coder:30b | gx10 | Ollama | 6/6 | 1.83 | 82.9 | 79.2–85.4 |
| Qwen3.6-35B-A3B-NVFP4 | gx10 | vLLM | — | — | 76.5 | 76.3–76.9 |
| qwen3:8b | Windows | Ollama | 4/6 | 2.00 | 96.6 | 90.2–100.5 |
| hermes3:8b | Windows | Ollama | 4/6 | 1.67 | 112.4 | 111.0–113.1 |
| qwen3:4b | Windows | Ollama | 3/6 | 2.00 | 158.3 | 156.8–159.4 |

Key findings this session:
1. **Strata solves all 6 cases in one attempt each on both boxes** — tied for the top solve rate in this suite, ahead of qwen3:8b/4b and hermes3:8b.
2. **On the DGX Spark (GB10), Strata IQ3_S is faster than every baseline engine** (88.5 TPS vs gpt-oss 58.1, qwen3-coder 82.9, vLLM Qwen36 76.5).
3. **On the 12GB RTX 5070, Strata SQ-10 is slow** (17.5 TPS vs qwen3:8b 96.6) — this is a 10.47GB pack on a small card; quality holds (6/6) but throughput lags.
4. Swift 1.5 IQ2_XS (Windows) and Gyro-S (gx10) are pending — downloads in flight at time of writing.

### Key Findings

1. **Free models are as capable as paid** for mermaid fix tasks — all solved in 1 attempt at ~$0.001 each
2. **Context length is minimal** — ~663 chars per task; even small models handle this easily
3. **Thinking models output to `reasoning_content`** — LOCAL_CHAT and LOCAL_CODE put their response in `reasoning_content`, not `content`. Swarms must read both fields.
4. **Retry logic is essential** — 3 models needed a second attempt after validation feedback
5. **Cost is trivial** — ~$0.001 per task; ~250,000 tasks per $250

### Swarm Architecture Used

**CombineTeam** — N-model parallel consensus:
- Multiple models called in parallel via LiteLLM proxy (`:4000`)
- Health gate counts both `content` and `reasoning_content` as valid output
- First valid fix wins; others discarded
- Up to 3 retry attempts with error feedback

### Fallback Model Chain (when :4000 proxy is down)

```
Primary free:   ULTRA_FREE_CLOUD_FAST → ULTRA_FREE_NVIDIA → ULTRA_FREE_GEMINI
Fallback free:  ULTRA_FREE_KILO → ULTRA_FREE_LOCAL_CODE → ULTRA_FREE_LOCAL_CHAT (ollama keyless)
Paid:           ULTRA_PAID_MODE → PAID-DEEPSEEK-PRO → PAID-DEEPSEEK-FLASH
Decision only:  SUBQ_FREE → SUBQ_TOKEN (SubQ Snap 1.2 — PASS/FAIL verdicts only)
```

## ServiceNow Discovery Challenge

The swarm also responded to the [ServiceNow Discovery Documentation Challenge](SERVICENOW_DISCOVERY_RESPONSE.md) — a comprehensive technical reference covering Discovery components, data flow, configuration, and CMDB integration. Generated by CombineTeam swarm (1 model, free tier).

## How to Run

```bash
# Install
git clone https://github.com/eltonaguiar/SWARM_CONSOLIDATED.git
cd SWARM_CONSOLIDATED
python3 -m pip install -r requirements.txt

# Run swarm fix (broken mermaid → fix → validate → push)
python3 swarm_e2e_fix.py

# Run multi-model evaluation
python3 swarm_model_eval.py

# Run unified swarm with architecture choice
python3 swarm_unified.py "fix this mermaid" --architecture combine --model ULTRA_FREE_CLOUD_FAST

# Via AI_MENU
tools/ai_menu.sh swarm-unified
tools/ai_menu.sh swarm-fix
tools/ai_menu.sh swarm-eval

# Deploy the swarm (portable, Linux + Windows)
python3 deploy.py --install --test
# or
bash deploy.sh
```

## Deployable Swarm

The full swarm system is at [eltonaguiar/SWARM_CONSOLIDATED](https://github.com/eltonaguiar/SWARM_CONSOLIDATED) — includes:
- `swarm_unified.py` — unified runner for all 6 architectures (combine, debate, coding, pr_review, ruflo, hermes)
- `swarm_task.py` — original unified swarm with coordinator + QA loop
- `swarm_model_eval.py` — multi-model evaluation harness
- `swarm_e2e_fix.py` — end-to-end fix workflow
- `probe_providers.py` — probes and ranks available LLM providers with fallback chain
- `subq_translation_proxy.py` — SubQ Snap 1.2 → OpenAI-compatible translation proxy
- `deploy.py` / `deploy.sh` — one-command deploy (Linux + Windows)
- `.env.example` — environment configuration template
- `requirements.txt` — minimal runtime dependencies
- `SWARM_ARCHITECTURE_COMPARISON.md` — full architecture comparison

## FREELLM

The LiteLLM proxy configuration and FREELLM harvest source is at [eltonaguiar/FREELLM](https://github.com/eltonaguiar/FREELLM). The `litellm_config.runtime.yaml` includes SUBQ_FREE and SUBQ_TOKEN entries routed through a local translation proxy (`tools/subq_translation_proxy.py`) since SubQ's `/v1/systemone` endpoint is not OpenAI-compatible.

## License

MIT

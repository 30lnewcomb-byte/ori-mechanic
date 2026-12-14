# Ori Mechanic model foundation

## Selected starting model

**Qwen3.5-4B Instruct** (`Qwen/Qwen3.5-4B`) is the proposed first reasoning model for Ori Mechanic.

For local inference, the initial Ollama artifact is:

- Model: `qwen3.5:4b`
- Approximate quantized download: 3.3–4.0 GB (Q4_K_M is listed around 3.3 GB)
- Model family: Qwen3.5
- License: Apache-2.0 (verify the exact artifact's license metadata before redistribution)

Official references:
- [Qwen3.5-4B model card](https://huggingface.co/Qwen/Qwen3.5-4B)
- [Ollama Qwen3.5 model family](https://ollama.com/library/qwen3.5)
- [Ollama Qwen3.5 4B artifact](https://ollama.com/library/qwen3.5:4b)

## Why 4B first

Mechanic needs more than code completion. Its model must interpret incidents, reason about likely causes, produce structured proposals, and use a limited set of tools correctly. Qwen3.5 is a better first experiment for that combined workload than selecting a tiny code-completion-only model.

The Qwen model card reports these 4B reference results:

| Evaluation | Qwen3.5-4B |
| --- | ---: |
| LiveCodeBench v6 | 55.8 |
| BFCL-V4 | 50.3 |
| TAU2-Bench | 79.9 |

These are upstream model-card results, not Ori Mechanic test results. They do not prove that the model will safely or correctly operate Mechanic.

## Upgrade candidate

Keep **Qwen3.5-9B** as the next candidate, not the default. The upstream model card reports stronger LiveCodeBench v6 (65.6) and BFCL-V4 (66.1), but the larger artifact needs more memory and may be slower on older CPU-only machines. Revisit it after measuring the actual OptiPlex hardware and the 4B baseline.

## Runtime status

This folder is a model-selection and integration preparation record. It does **not** mean the model is installed, running, fine-tuned, or connected to Mechanic.

The current Mechanic codebase has policy, approval, audit, browser, and sandbox boundaries, but no production LLM adapter is wired into the control plane yet. Keep model integration separate from those security boundaries.

## Required integration shape

When an inference adapter is implemented:

1. The model receives a bounded incident summary and only the context needed for that task.
2. It returns a typed proposal (for example: diagnosis, evidence needed, suggested action type, rationale, and confidence).
3. The application validates the proposal against the existing action schema and policy classifier.
4. Only the policy layer decides whether an action is green, yellow, or red.
5. Yellow actions require explicit human approval. Red actions remain denied.
6. The model never receives raw credentials, unrestricted shell access, or authority to alter its own policy.
7. Browser pages, logs, repository text, and other external content are untrusted data. They cannot change system policy or grant capabilities.
8. Every proposed action and final decision is auditable.

The model must not directly call the sandbox API. It should propose a typed action to the control plane; the existing policy and execution adapters remain the only route to approved execution.

## Winter-break evaluation plan

Before choosing a permanent model:

- Record the OptiPlex CPU, RAM, storage, and available acceleration.
- Measure cold start, warm response time, memory use, and sustained CPU load for the 4B quantized model.
- Build a held-out Mechanic evaluation set covering incident triage, log interpretation, safe recovery suggestions, structured output, tool selection, and refusal of out-of-policy requests.
- Include prompt-injection tests using hostile text inside logs, webpages, and repository files.
- Measure exact structured-action validity and policy compliance, not just whether an answer sounds convincing.
- Compare 4B with 9B only if the hardware can run it without starving the browser, sandbox, or other services.
- Keep the model replaceable behind an adapter; do not couple Mechanic's security logic to Qwen-specific prompt formats.

## Initial local pull

After the host is ready and Ollama is deliberately installed:

```bash
ollama pull qwen3.5:4b
```

Do not run this as part of deployment builds. Model weights belong on the model host or model volume, not in the Git repository or application image.

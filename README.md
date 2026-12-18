# SW403 | Can a failed search be recovered before the turn limit?

Ahmed Barakat · 202200168 · SW403, AI in Modern Software Engineering · December 2026

This study tests whether a local OpenHands agent can recover from a failed source search within six turns. It compares two context windows and then evaluates one proxy intervention on the same tasks.

**Real-world track:** [tobymao/sqlglot](https://github.com/tobymao/sqlglot). No course registration sheet was provided. The [repository manifest](manifests/live_repo_manifest.json) records the selected repository, issue prompts, four pull requests, dates and base commits. The recorded claim status reflects the absence of a sheet; no independent verification of exclusivity is asserted.

**[IEEE report](report/report.pdf)** · [Run and verify](paired/REPRODUCE.md) · [All 48 trace readings](results/README.md) · [Failure taxonomy](analysis/failure_taxonomy.csv) · [Metrics](analysis/metrics.csv) · [Paired comparisons](analysis/paired_deltas.csv)

Failed searches accounted for a smaller share of shell commands in the corrected run, but no patch passed. The comparison is descriptive: the runs were sequential, not randomized. Each arm used the same eight issues at both 24,576 and 32,768 context tokens. The 48 records are not 48 independent problems.

| Condition | Pass@1 | Failed searches / shell commands | Nonempty diffs | Mean agent time |
|---|---:|---:|---:|---:|
| [Direct baseline](results/baseline/) | 0/16 | 42/85 (49.41%) | 2 | 124.08 s |
| [Inactive relay](results/inactive/) | 0/16 | 42/85 (49.41%) | 1 | 117.75 s |
| [Corrected relay](results/intervention/) | 0/16 | 37/94 (39.36%) | 4 | 166.03 s |

The corrected relay sent 33 hints in 13 attempts. Three of its four nonempty patches violated the source policy. The fourth reached pytest but failed collection. [Exploratory recovery analysis](analysis/README.md) separates reaching a relevant file from repairing it. The [offline filename probe](analysis/path_probe.json) was not part of the intervention.

## What is available

This repository contains the **local Docker study**. The [Kaggle study](https://github.com/ahmedbarakatt1/swe-agent-eval-202200168/tree/6de45edd7240c768234d4185061b9d53936709b0) used a different model, a process runtime and an integer seed. The Docker study uses the university ID as a string. No Kaggle results enter the Docker comparison.

**Version history.** The two studies share earlier Git history. The `v1.0-submission` tag mentioned in the original administrative notes belongs to the [Kaggle repository](https://github.com/ahmedbarakatt1/swe-agent-eval-202200168/tree/v1.0-submission). The Docker report, raw results and sealed evidence are unchanged from [ea65a36](https://github.com/ahmedbarakatt1/swe-agent-eval-202200168-docker/commit/ea65a3690904f1621ab005e07b27591d824f698c).

- [Pre-run protocol](paired/PROTOCOL.md) · [deterministic draw](manifests/sample_benchmark.py) · [Lite issues](manifests/assigned_instances.json) · [SQLGlot issues and PRs](manifests/live_repo_manifest.json).
- [Direct baseline](paired/results/baseline/) and [first relay run](paired/results/intervention/): 16 first attempts each across 8 tasks and two windows. [Original analysis](paired/analysis/) and [selection record](paired/decision.json). Both scored 0/16. Thirteen baseline cases showed shell errors and no patch; 12 of those involved a failed lookup. Mean steps to successful completion are undefined.
- [Why the original relay never changed a request](intervention/README.md) · [corrected live diagnostic](paired/diagnostics/fixed/) · [separate rerun protocol](paired/REPLICATION.md). The 90 unchanged requests cannot measure the effect of the hint. In `paired/` and the CSV phase names, `intervention` means the historical inactive arm and `corrected` means the [active replication](paired/replication/results/corrected/). In the submission-style `results/` mirror these are `inactive/` and `intervention/`, respectively.
- [Agent and grader](paired/run_eval.py) · [isolation and test policy](paired/lab.py) · [controls](paired/controls/) · [reproduction guide](paired/REPRODUCE.md). OpenHands runs headlessly on the host, with shell actions and grading in separate, unprivileged offline Docker containers. Hidden tests enter only the grader. An empty patch, disallowed file or unfinished action is not a repair.

## Recheck all three arms without running inference

From the repository root with CPython 3.12.13:

```bash
python -B -X utf8 paired/validate.py
python -B -X utf8 paired/decision.py --verify
python -B -X utf8 analysis/layout.py --setup-only
python -B -X utf8 paired/replicate.py --audit
python -B -X utf8 analysis/parse_trajectories.py --check
python -B -X utf8 analysis/recovery.py
```

The offline checks cover 32 original and 16 corrected trajectories, a [570-file SHA-256 inventory](paired/evidence-sha256.json), mirrored artifacts and regenerated metrics. Eleven episodes exceeded the requested output limit; see the [transport explanation and two-request probe](analysis/OUTPUT_LIMIT.md). One SDK usage entry is missing relative to HTTP receipts in each relay arm. Positive controls are not agent successes. Django aborted before 168 named checks and SymPy raised an exception rather than a named assertion failure. [Sensitivity results](analysis/summary.json) exclude both without changing Pass@1.

## Runtime fingerprint

Windows 11 build 26300, i5-10500H 2.50 GHz, 16,944,734,208 bytes OS-visible RAM, GTX 1650 4,096 MiB driver 610.60, Docker 27.3.1. OpenHands SDK 1.69.0, LiteLLM 1.108.3, Ollama 0.40.22. Qwen3-4B-Instruct-2507 Q4_K_M, seed 42, temperature 0, six turns, non-native tools. SDK request 256 output tokens; model default 512. SHA-256:

| Model | Digest |
|---|---|
| Upstream | `0edcdef34593eac1aa2be9c7d06c432dcf81945adca5eca2f27662c18f168ba0` |
| 24,576 | `340a19c54dfc27c4d5d62595d5024bc88f7aa31da350f5f56014998a60f07392` |
| 32,768 | `d74b904fb4c2f0826f093e6fb1220dbb0e388e02adebacf09201503cd04771f7` |

## AI assistance

I used AI tools to assist with specific tasks in my SW403 project. As the author, I am responsible for the analysis and conclusions. Hermes with OpenAI Codex helped implement the harness, run experiments, analyze traces and draft the report. Claude assisted with documentation and review. Grok provided a separate code review. Gemini 4 Neon Extra High suggested comparing recovery times and checking tracked file paths.

Qwen3 was the model under evaluation. Only Qwen3 proposed actions in the scored runs. I manually reviewed all 48 attempts and agreed with the failure classifications in the AI-assisted notes. No labels changed.

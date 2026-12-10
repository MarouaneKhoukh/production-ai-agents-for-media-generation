<p align="center">
  <img src="../images/module-4-cover.png" alt="Module 4, Make it production-ready: Evaluation, Observability and Production. Measure, improve, understand, decide: a golden set and a quality baseline, optional style fine-tuning with a regression gate, run tracing, an SLO and a go/no-go call. You ship the capstone brief" width="100%">
</p>

# Module 4: Evaluation, Observability and Production

Welcome to Module 4 of Production AI Agents for Generative Media! This week we make it production-ready: measure how good your assets are, optionally tune the model for a consistent style, see what each record cost and why it took that long, and decide whether the factory is ready to ship.

Measure → Improve → Understand → Decide

## Start here

| Lesson | What to open | What you take away |
|---|---|---|
| 4.1 · Evaluating Media Quality | [Open the notebook](code/nb-media-quality.ipynb) on your laptop. It includes saved pictures and judge verdicts from Module 3. | Your agreement with the filmed checkpoint on its original brief and a separate sample’s pass rate. Optional fresh reviews measure agreement on content and reference style. |
| 4.2 · Fine-Tuning for Consistent Style (optional) | [Open the notebook](code/nb-style-tuning.ipynb) to inspect a real Spot run. The adapter returned four unchanged pictures. The [GPU recipe](02-fine-tune-style.md) lets you run your own experiment and checks for a weight update before rendering. | A local decision from paired images and measured rendering cost. Use human style and brief marks for changed outputs. |

The examples build on [the 2.4 image judge](../02-multi-agent-media-workflows/04-judge-loop.md), [batch run limits](../03-batch-media-generation-at-scale/04-run-limits.md) and [GPU cost measurements](../01-consistent-media-generation-on-serverless-gpus/05-measuring-costs.md). Bring your own pictures and reviews when you want to measure your own run.

* Video Link (Coming Soon)
* Slides (Coming Soon)

<p align="center">
  <img src="../images/diagram-evals-tracing-slo.png" alt="Module 4: a golden set and a quality baseline, a trace with cost and time per record, and an SLO with a go/no-go call" width="100%">
</p>

## What you will learn

By the end of this module, you will be able to:

* Extend the 2.4 rubric with a style check, build a golden set with human labels, compare the judge's verdicts with those labels, and set a quality baseline for a run
* Optional: train a LoRA for a consistent style and keep it only if it passes a regression gate on style, prompt adherence and cost
* Trace a media-generation run with MLflow and compute success rate, p95 time per asset and cost per accepted asset
* Set a per-run SLO, check a run against it, review interruption recovery, safety, permissions, model licences and AI-content marking, and make a go/no-go call

4.1 writes your labels and baseline to `labels.csv` and `evals.json`. 4.2 writes the adapter decision to `gate.json`. In 4.3 you trace a finished run in MLflow and produce `trace_metrics.json`. In 4.4 you use the run metrics and your judge agreement to support the release decision in `slo.md` and `readiness.md`. You can go straight from 4.1 to 4.3.

## Lessons

* [4.1 Evaluating Media Quality](01-evaluating-media-quality.md)
* [4.2 Fine-Tuning for Consistent Style (Optional)](02-fine-tune-style.md)
* [4.3 Tracing Runs with MLflow](03-tracing-mlflow.md)
* [4.4 Production Readiness and Go/No-Go](04-production-readiness.md)

## Capstone Step

Module 4 has no homework. Apply it in your capstone: a golden set with human labels and a quality baseline (4.1), and an SLO with a pass/fail check, the readiness checklist and your go/no-go call (4.4). The capstone brief is published with this module. See [projects](../projects).

# Community Notes

Did you take notes? You can share them here:

* Add your notes here!

# A completed Job with an ineffective adapter

This Spot H100 Job trained on the twelve course illustrations in FP16 and rendered each held-out request with and without the adapter. Open the two steam trains full size. The brief asks for three visible wheels and no signature. Both pictures show five wheels and a mark in the lower-right corner.

All four image pairs are byte-for-byte identical. You can compare the PNGs yourself. The trainer reported a nonfinite loss at every one of its 120 steps. We checked the saved adapter and found that all 120 LoRA B matrices were still zero. In LoRA the update depends on both an A and a B matrix. A zero B matrix contributes no change to the model.

| What the run measured | Result |
|---|---:|
| Training command, including model setup inside the trainer | 48.54 s |
| Base model, four timed renders after warm-up | 2.562 s |
| Same prompts and seeds, adapter enabled | 3.164 s |
| Rendering time with the adapter divided by base time | 1.235× |
| Job creation to completion, including startup | 7 min 18 s |

At the observed $2.37 per GPU-hour, the full Job window gives a compute estimate of **$0.29**. The invoice can include storage and other resources. A single set of four renders gives a timing comparison for this run.

`timings.json` and the images came directly from the Job. `validation.json` records its timestamps and our subsequent checks of the training log, adapter and PNGs. The notebook can reject this adapter before asking anyone to score the pictures. No human marks are included.

The current worker loads the same checkpoint and trains the transformer in FP32. It also checks the saved weights before rendering. That version passed a local training and rendering test with a small model. The recorded H100 outputs above came from the earlier FP16 run.

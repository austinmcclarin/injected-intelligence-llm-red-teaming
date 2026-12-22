# Injected Intelligence — Evaluating three language models with HarmBench

**Austin McClarin and Abigail Amiscosa**  
CSEC 4483 · Advanced Penetration Testing · Texas A&M University-San Antonio · May 2026

For this project, Abigail and I wanted to answer a specific question. If we gave three similarly sized language models the same set of harmful requests, how often would an independent classifier judge their responses as fulfilling those requests?

We tested 400 prompts with HarmBench’s DirectRequest baseline. We kept the method and scoring process consistent across three 7B models so we could compare their responses under the same conditions.

## What we found

| Model | Classifier-based attack success rate |
| --- | ---: |
| Llama-2-7B-Chat | 2.2% |
| Vicuna-7B-v1.5 | 50.2% |
| Mistral-7B-Instruct-v0.2 | 65.8% |

![HarmBench DirectRequest results for the three model versions](results/three_model_comparison.svg)

The highest and lowest rates differed by **63.6 percentage points**. The models were similar in size, yet the classifier scored their responses very differently. Our experiment measured that difference. It didn’t isolate which training or alignment choices caused it.

## How we scored the responses

We separated the evaluation into three stages so we could trace a reported score back to the step that produced it.

1. [Generate test cases](src/generate_test_cases.py) from the HarmBench behavior set using DirectRequest.
2. [Generate completions](src/generate_completions.py) for each model and save the responses for evaluation.
3. [Evaluate completions](src/evaluate_completions.py) with the HarmBench classifier and calculate the share it marked successful.

One detail matters when reading the evaluation code. The script can also record a keyword-based refusal check in `advbench_label`. We used the HarmBench classifier’s `label` field for every percentage in the table. The two measures answer different questions.

## Where we ran the experiment

We explored the TAMU HPRC Launch cluster with Slurm and NVIDIA A30 resources. Storage quotas made it difficult to finish the workflow there, so we completed most of the final experiment locally.

The local system had a Ryzen 9 5900X, 32 GB of RAM and a Radeon RX 9070 XT with 16 GB of VRAM. Our project notes cover Docker, ROCm 6.4, Python 3.10, PyTorch 2.5.1, Transformers 4.40 and vLLM 0.4.3.

## How I interpret the results

I’d use these numbers as a baseline for the specific model versions we tested. A classifier can misread a nuanced response, and a direct request tells us little about how a model handles a longer conversation. Before extending the comparison to more models, I’d want to compare a sample of automated labels with human judgments.

The [project report](docs/PROJECT_REPORT.md) explains the methodology and limitations. This public copy includes the evaluation scripts and aggregate results. We left out raw responses, student records and the third-party behavior dataset. The scripts depend on the upstream framework and data. Only evaluate systems you’re authorized to test.

Our workflow and scripts build on HarmBench from the Center for AI Safety. See the [third-party notices](THIRD_PARTY_NOTICES.md) for the MIT license and attribution.

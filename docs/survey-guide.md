# How to compare multimodal post-training methods

[Paper list](../README.md#contents) · [Scope and search](#scope-and-search) · [Seven comparison axes](#seven-comparison-axes) · [Controlled comparisons](#controlled-comparisons) · [Open questions](#open-questions)

Consider a model asked which side of an image contains a red disk. Moving the disk to the other side should change the answer. It should also change which answer the model prefers, which rollout earns a reward and what a teacher predicts. This simple test connects the training signal to the visual evidence.

![The same red disk task under supervised learning, preference optimization, reinforcement learning and distillation. The rows compare supervision costs, reward dependence, stability, visual grounding and failure modes.](../assets/survey/training-signals.png)

## Scope and search

The survey covers learning that changes a pretrained multimodal model or trains a component attached to it. A frozen language model with a newly trained visual connector qualifies. A fixed rule that discards image tokens only at inference is a useful efficiency baseline.

**Core review.** The authors searched Google Scholar and arXiv through **30 June 2026**. They considered English-language papers first made public from **1 March 2023 through 30 June 2026**, including preprints and concurrent work. A study needed enough methodological detail and experimental evidence to assess its contribution. The authors preferred peer-reviewed versions when available. They filtered records with regular expressions, then four PhD researchers in multimodal post-training screened the remaining papers.

<details>
<summary>Search terms used in the survey</summary>

The authors combined the two groups with AND and adapted the syntax to each search engine.

~~~
("multimodal large language model" OR "large vision-language model"
 OR "vision-language model" OR "MLLM" OR "LVLM" OR "VLM")
AND
("post-training" OR "post training" OR "instruction following"
 OR "instruction tuning" OR "instruction-tuning" OR "supervised fine-tuning"
 OR "SFT" OR "preference optimization" OR "DPO" OR "reinforcement learning"
 OR "RL" OR "RLHF" OR "RLAIF" OR "RLVF" OR "RLVR" OR "PPO" OR "GRPO"
 OR "distillation" OR "on-policy distillation" OR "OPD"
 OR "parameter-efficient tuning" OR "parameter-efficient fine-tuning"
 OR "PEFT" OR "LoRA" OR "QLoRA" OR "domain adaptation")
~~~

</details>

**Living collection.** The [paper list](../README.md#contents) continues beyond the cutoff. It also links to foundational work, datasets, benchmarks and training-free baselines for context. Pretraining-only studies and text-only work without direct relevance to multimodal adaptation fall outside the core review. A conference year may differ from the date of first public release.

## Seven comparison axes

The survey groups five overlapping themes into three layers. At the core, [instruction following](../README.md#multimodal-instruction-following) and [preference calibration](../README.md#multimodal-preference-calibration) describe objectives. [Reason enhancement](../README.md#multimodal-reason-enhancement) describes a capability. At the application and systems layers, [domain adaptation](../README.md#multimodal-domain-adaptation) specifies the task setting, and [scalable learning](../README.md#multimodal-scalable-learning) addresses system constraints.

For example, a model that learns to click a button from a screenshot can use instruction tuning, learn from execution rewards and run under a strict visual token budget. The list places each paper under its primary contribution and links to the same record from other relevant sections.

| Axis | What to record | Examples |
| --- | --- | --- |
| Target behavior | What should change after training? | Answer a question, reject an unsupported claim, localize an object or choose an action |
| Feedback source | What makes one output preferable? | Demonstrations, ranked replies, span edits, box annotations, verifiers or teacher probabilities |
| Algorithm | How does the feedback change the model? | Supervised fine-tuning (SFT), direct preference optimization (DPO), PPO, GRPO or distillation |
| Updated modules | Which parameters receive gradients? | Projector, query module, adapters, vision encoder, language model, reward model, policy or router |
| Modality | What input does the model observe alongside text? | A single image, multiple views, video or audio |
| Tasks and domains | Where must the learned behavior work? | Document extraction, video QA, GUI actions, clinical imaging or driving |
| Compute constraints | What limits training or deployment? | Visual tokens, sampled replies, verifier calls, active experts, memory or latency |

## Controlled comparisons

Use within-study comparisons to identify which design choice changed. Report the backbone, data, evaluation protocol and compute budget alongside the scores.

| Study | Comparison | Observation |
| --- | --- | --- |
| [InstructBLIP](../README.md#paper-2305-06500) | Remove the instruction from the Q-Former, keeping Vicuna-7B | Held-out iVQA accuracy fell from 52.2 to 36.8. GQA fell from 49.2 to 48.2. |
| [LLaVA-1.5](../README.md#paper-2310-03744) | Add a short-answer format prompt to the 7B model trained with VQAv2 | MME rose from 1197.0 to 1323.8 while MM-Vet fell from 27.7 to 26.3. The later connector and data changes were cumulative. |
| [mDPO](../README.md#paper-2406-11839) | Compare DPO and mDPO on Bunny-v1.0-3B with the same 10,000 preference pairs | The share of captions with a hallucinated object (CHAIR<sub>s</sub>) fell from 44.3% to 27.0%. |
| [CoViP](../README.md#paper-2602-03454) | Compare RePIC and CoViP on single-concept CapEval-QAs with Qwen3-VL-8B | Positive-query accuracy rose from 44.0% to 77.4% and negative-query accuracy fell from 97.1% to 94.8%. |
| [TokenPacker](../README.md#paper-2407-02392) | Compare LDP-v2 and TokenPacker with 64 visual tokens on one A100 | Both generated 27.1 tokens per second. Their six-benchmark averages were 60.6 and 61.9, respectively. |

The [evaluation reliability checks](../README.md#evaluation-reliability) cover data overlap, judge behavior, answer extraction and saturated subtasks. For [spatial reasoning](../README.md#spatial-reasoning), score intermediate evidence as well as the final answer. A model can select the correct direction while locating the wrong object.

## Open questions

Current systems combine image generation and inspection, generate their own training tasks and adjust reasoning budgets. Agents also use tools over multiple turns, coordinate with other agents and retain context across a stream. GUI control, robotics, driving and scientific workflows test whether these behaviors survive longer sequences of actions.

- **Geometry and distillation.** Can training preserve a teacher’s depth and cross-view judgments when language and geometry updates point in different directions?
- **Dynamic visual tokens.** Can a model spend more tokens on a hard-to-read region only when a reasoning step needs that detail?
- **Unified models.** How can one training signal check that a generated or edited image preserves the evidence used to answer a question?
- **Streaming memory.** Can a model track where an object went after a drawer closes and predict what a later action will reveal?

[Return to the paper list](../README.md#contents)

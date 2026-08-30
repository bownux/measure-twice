# Back Matter

## Glossary

- **ablation** — a series of runs that re-enables the pieces of a bundled change one at a time, so each consecutive difference isolates one component's contribution.
- **adaptive overfitting** — the loss of a holdout set's validity when it is consulted repeatedly to make choices, leaking information about its specific items into those choices.
- **batch invariance** — the property, not held by most inference kernels, that a request's numerics are independent of what else shares its batch; its absence is a source of execution variation.
- **bootstrap** — estimating a statistic's uncertainty by resampling the observed data with replacement many times and measuring how much the statistic varies across resamples.
- **composite score** — a single figure averaged over many subtasks; stable on average but capable of hiding both a noisy subtask's swing and large offsetting changes underneath.
- **confound** — anything that changed between two runs besides the variable under test, so that the observed difference cannot be assigned cleanly to that variable.
- **contamination** — the leakage of benchmark items into a model's training data, which turns a score into a measure of memorization rather than of the intended capability.
- **control (matched)** — a baseline run differing from the treatment in exactly one variable, run now on the same apparatus, whose job is to absorb everything not under test.
- **decoding variation** — run-to-run differences caused by randomized generation (temperature, top-p, non-fixed seed); eliminated by greedy decoding or averaged over by sampling.
- **error bar** — the reported uncertainty attached to a measurement; a score without one is a rumor.
- **execution variation** — differences between identical runs from non-bit-reproducible arithmetic, notably floating-point reduction order that shifts with batch shape, even at temperature zero.
- **file-drawer problem** — the distortion by which positive results are published and null results shelved, so the visible record overstates what works; also known as publication bias.
- **lucky draw** — a result that reflects sampling or execution noise rather than a real effect, promoted to a finding because it was measured only once.
- **missing (vs. zero)** — the accounting rule that a failed or errored request is recorded as missing and reported as a rate, never scored as a zero that would depress and bias the mean.
- **negative control** — a condition whose result is known in advance (chance-level, or a nonsense input), run to confirm the harness is behaving rather than to test the model.
- **paired comparison** — comparing treatment and control item by item on the same suite, cancelling each item's shared difficulty and greatly reducing the variance of the estimated effect.
- **pass@k** — an estimator of the probability that at least one of k sampled generations passes a test, computed from a larger sample to control its variance.
- **pathological number** — a score so far from plausible that it signals a broken apparatus rather than a model property; when no flag moves it, the cause is outside the space of flags.
- **power (statistical)** — the probability that a comparison will detect a true effect of a given size; a low-powered study risks both missing real effects and inflating the flukes it does report.
- **pre-registration** — committing the metric, suite, run count, and success criteria before the runs, removing the freedom to redefine success after seeing the data.
- **re-measurement** — the rule that a surprising number is rerun before it is believed, and two disagreeing runs earn a third plus a control.
- **regression vs. noise** — the distinction between a consistent drop exceeding run-to-run spread (a real defect) and overlapping run clouds (an unlucky draw), decided by rerunning both states now.
- **sampling variation** — the uncertainty that arises because a suite is a finite draw from the population of interest; its size falls only as the square root of the item count.
- **standard error of a proportion** — the sampling standard deviation of an observed accuracy, equal to the square root of p(1−p)/n; the most optimistic error bar a suite of size n allows.
- **sideways requantization** — re-encoding weights already in a compact low-bit format onto a different grid of the same width; it has no upside and can grow the file.
- **system vs. model** — the reminder that a benchmark measures weights plus engine plus decoding plus scaffolding, so a bare score is a system number wrongly attributed to the weights.

## References

1. Dodge, Gururangan, Card, Schwartz, Smith. *Show Your Work: Improved Reporting of Experimental Results* (2019). Reporting result distributions and search budgets rather than a single tuned maximum. https://arxiv.org/abs/1909.03004
2. Publication bias (the file-drawer problem). Overview of the mechanism and its evidence. https://en.wikipedia.org/wiki/Publication_bias
3. Liang et al. *Holistic Evaluation of Language Models (HELM)* (2022). Standardizing evaluation conditions and reporting many metrics so comparisons reflect models, not incidental choices. https://arxiv.org/abs/2211.09110
4. EleutherAI. *Language Model Evaluation Harness (lm-evaluation-harness)*. A shared task-specification, templating, and scoring framework whose failure modes have been found and fixed by wide use. https://github.com/EleutherAI/lm-evaluation-harness
5. PyTorch. *Reproducibility* notes. Results are not guaranteed bit-for-bit reproducible across hardware, versions, or batch sizes; some operations have no deterministic implementation. https://docs.pytorch.org/docs/stable/notes/randomness.html
6. Thinking Machines Lab. *Defeating Nondeterminism in LLM Inference* (2025). Server-side batching breaks batch invariance, making temperature-zero inference nondeterministic across concurrent load. https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
7. Bootstrapping (statistics). The resampling method for estimating the uncertainty of a statistic. https://en.wikipedia.org/wiki/Bootstrapping_%28statistics%29
8. Chen et al. *Evaluating Large Language Models Trained on Code* (2021). Defines pass@k as a variance-controlled estimator computed from a larger sample. https://arxiv.org/abs/2107.03374
9. Holtzman, Buys, Du, Forbes, Choi. *The Curious Case of Neural Text Degeneration* (2019). Decoding policy is a lever on the distribution of outputs a benchmark measures. https://arxiv.org/abs/1904.09751
10. Dror, Baumer, Shlomov, Reichart. *The Hitchhiker's Guide to Testing Statistical Significance in Natural Language Processing* (2018). Which significance tests suit which metrics, and how underpowered comparisons mislead. https://aclanthology.org/P18-1128/
11. Dwork, Feldman, Hardt, Pitassi, Reingold, Roth. *Preserving Statistical Validity in Adaptive Data Analysis* (2014). Why naive holdout reuse overfits and how bounding adaptive queries preserves validity. https://arxiv.org/abs/1411.2664
12. Hugging Face. *Open LLM Leaderboard — About*. Methodology notes: fixed conditions, reproducible task specifications, and cross-task normalization. https://huggingface.co/docs/leaderboards/open_llm_leaderboard/about
13. Golchin, Surdeanu. *Time Travel in LLMs: Tracing Data Contamination in Large Language Models* (2023). Methods to detect whether a benchmark instance was likely seen during training. https://arxiv.org/abs/2308.08493
14. Carlini et al. *Quantifying Memorization Across Neural Language Models* (2022). Memorization grows with model scale, example repetition, and context length. https://arxiv.org/abs/2202.07646
15. Card, Henderson, Khandelwal, Jia, Mahowald, Jurafsky. *With Little Power Comes Great Responsibility* (2020). Statistical power in NLP evaluation and the detectable effect size for a given suite. https://aclanthology.org/2020.emnlp-main.745/
16. Multiple comparisons problem. Why testing many hypotheses against one dataset inflates false positives. https://en.wikipedia.org/wiki/Multiple_comparisons_problem
17. Bonferroni correction. The blunt, safe adjustment of a significance threshold for the number of comparisons made. https://en.wikipedia.org/wiki/Bonferroni_correction
18. OpenAI. *simple-evals*. Reference evaluation implementations that pin prompt formats and sampling settings which otherwise drift between labs. https://github.com/openai/simple-evals

## A note on measured observations

The concrete measurements described in this book — a fifteen-scenario tool-calling suite swinging
about ten points across identical temperature-zero runs from batch-packing nondeterminism; a
sideways requantization that grew a file rather than shrinking it, caught in the load log within
minutes; a two-tokens-per-second throughput traced to one component misplaced on the CPU; a
community quantization measured both larger on disk and lower on a knowledge suite than the
untouched original; a knowledge-versus-tool-calling divergence under expert quantization; and a
retracted finding whose runs turned out to be harness artifacts (server errors scored as zeros
among them) — are the author's own reproducible observations on the authoring machine: an AMD
Threadripper 9970X with 128 GB of DDR5 and three Blackwell-generation workstation GPUs, running a
large mixture-of-experts model under a self-hosted inference server. They are described in enough
methodological detail to be reproduced and are offered as the author's declared experience, not as
external citations. Quantities that depend on hardware, load, and build will differ on
re-execution; the reproducible claims are the mechanisms and their directions, which any careful
reader can re-derive on comparable apparatus.

## A note on the listings

Every runnable listing in this book is pure–standard-library Python and was executed by the author
during writing; the printed transcripts are the real outputs of those executions under the fixed
seeds shown, and they reproduce exactly on any recent Python. The listings simulate the statistical
phenomena the book describes — sampling error, batch-driven run spread, pairing, ranking
instability, and the after-the-run analysis protocol — so that the reader can run and modify them
without access to any particular model or accelerator.

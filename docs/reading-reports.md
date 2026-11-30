# Reading a diffbench report

Start with behavioral equivalence. Then use the timing rows to decide whether the candidate clears your performance threshold.

## Differential equivalence

`Cases Tested` counts the inputs actually evaluated, including corpus cases, generated edge cases, and seeded random cases. A passing run means the outcomes matched on those inputs. For example, 152 passing cases give no coverage guarantee for inputs outside the run.

On failure, start with `Shrunk Args` and compare the baseline and candidate outcomes. The source, case index, and seed identify how the mismatch was found. Keep the reproducing input in a regression corpus before rerunning the gate.

## Samples and batch size

`30 interleaved rounds (5 warmup, batch=100)` means 30 measured samples per implementation. Each sample times a batch of 100 calls and is reported per operation. Warmup stabilizes the runtimes and is excluded from measurements. The 3,000 calls per implementation do not provide 3,000 independent samples.

Increase `--samples` if the interval is wide or a few slow rounds dominate. Keep the machine, inputs, warmup and batch settings comparable across runs. Record the seed for reruns.

## Confidence interval

Median speedup divides baseline median latency by candidate median latency. A reported 1.20x speedup with a 95% bootstrap interval of [1.05x, 1.33x] supports a speed gain on the measured workload. If the gate requires a lower bound of 1.10x, this run fails that criterion even though the point estimate is 1.20x.

An interval spanning 1.00x leaves no speedup and a slowdown plausible under the sampling setup. Check both one-sided p-values, the interval lower bound and the configured median threshold before calling the gate a pass. See [statistical methodology](./statistical-methodology.md) for defaults and calculations.

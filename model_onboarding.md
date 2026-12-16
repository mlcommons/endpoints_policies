# MLPerf Endpoints Day One: adding a model to an existing workload

A new checkpoint can run an existing Endpoints workload without changing how that workload is
measured. Day One lets the Working Group (WG) review that addition asynchronously, without forming
another task force. A **Model Sponsor** files one **Model Onboarding Package (MOP)** for the exact
checkpoint and benchmark version. A maintainer lists the model when the review closes with no
outstanding supported objection. The MOP contains accuracy evidence; no performance result is due.

Day One does not approve a result, set a first eligible submission date or waive a notice period.
The [supported-model list][models], [reference implementation][reference] and
[rolling submission rules][rolling] still govern their respective parts of the process.

## Which models qualify?

- **Release age.** The open weights must be no more than six calendar months old when the sponsor
  files the complete MOP. Link the original public release and the exact checkpoint revision.
  Weights released on 12 May qualify through 12 November, not 13 November. If the target month has
  no corresponding day, use its last day. A retag, mirror or format conversion of the same weights
  does not restart the clock. The licence must permit benchmarking and sharing the evidence.
- **Reason to add the model.** Name the domain (for example, Data Center or Edge), identify what
  the model adds beyond the models already covered there, and cite the evidence. An architecture
  not yet represented is one reason; a capability exercised by the workload is another. A recent
  release date alone is not a reason. The sponsor need not show customer adoption, a hosted API,
  another organisation's endorsement or a score that beats an incumbent.
- **Fit with the benchmark.** Use the existing workload, load pattern, dataset, tools, scorer and
  evaluation method unchanged. Proposals for a new domain or workload, or changes to those rules,
  go through the [benchmark roadmap][roadmap].
- **Version updates.** Link the listed checkpoint and the publisher's record identifying its
  direct successor. Explain what changed. Apply the same age, evidence and review rules as for a
  new model. A sibling edition counts as a new model.

Any organisation may sponsor an eligible model. There is no nomination quota or advance claim.
If several sponsors propose the same checkpoint and benchmark version, they contribute to one MOP.
Credit each contributor and retain conflicting evidence. Filing first does not confer control over
settings or the right to exclude another sponsor's runs.

## What to file

Open a pull request in the Endpoints reference repository. Name a sponsor contact. Include the
following records or link to immutable copies that WG members can access and verify:

| Record | What a reviewer needs |
| --- | --- |
| `package.yaml` | Sponsor, domain, reason to add, release date, licence, exact weights and tokenizer revisions, benchmark version and, for an update, its predecessor. |
| `recipe/` | Runnable setup and evaluation commands, container image digest, serving framework, precision, model settings and their sources. Include launch arguments and request overrides. |
| `parity/` | The published score and source, evaluation version and split, agent setup, scorer, metric, run plan, tolerance, observed difference and conclusion. |
| `reference/` | Results of the existing benchmark's accuracy evaluation and the logs needed to reproduce its model-specific reference values. |
| `run-manifest.json` | Every planned and attempted run in order, including seeds, configuration fingerprint, scores or failures, log links and hashes. |
| `thresholds.yaml` | Each reference value or bound, its units, source runs, estimation method, unrounded value and version. Distinguish reference guidance from an adopted acceptance rule. |

Use the model owner's published settings for the cited evaluation. For unspecified settings, cite
its public reference code or checkpoint defaults and disclose any remaining gaps. The two accuracy
checks below answer different questions; a sponsor must supply evidence for both.

### Parity Benchmark: can the sponsor reproduce a published score?

1. Choose a score for the **exact checkpoint** on work relevant to the proposed domain and
   benchmark. Prefer a model card score on the benchmark's own evaluation. A reproducible score
   from the evaluation maintainer or another public evaluator can also qualify. For agentic
   coding, a Terminal-Bench result can be relevant if it exercises the required coding and tool
   use. An autocomplete score alone does not show that an agent can resolve a repository issue.
2. Match the published recipe: dataset revision and split, scorer, agent setup, precision,
   template, tool format, reasoning mode, sampling, output cap and scoring convention. Reproduce
   a published low-precision checkpoint at that precision. If the source does not state the
   precision, record the gap. Do not compare `pass@1` against `pass@5`.
3. Before scoring, record the seeds, repeat count, aggregation and acceptable difference in the
   metric's own units. Use the published protocol or the WG's existing plan for that benchmark.
   One deterministic full evaluation can suffice. For stochastic runs, the plan must support the
   comparison being made; there is no universal 20-run requirement. Run the evaluation and report
   the published score, sponsor score, difference and whether it meets the agreed tolerance.
4. Keep every attempt, including low scores. Replace an attempt only for a documented
   infrastructure failure and retain its log. Do not add seeds until the mean passes. An interval
   so wide that it includes the published score does not establish parity. If the evidence is
   inconclusive, the checkpoint is not ready to list. If the recipe changes, repeat the affected
   checks and keep the prior record.

For example, suppose 20 independent sponsor runs average 70.6 with a standard deviation of 0.78
points, and the model card reports one comparable independent run. With similar, approximately
normal variation, twice the estimated standard deviation of the difference is
`2 × 0.78 × sqrt(1/20 + 1/1) ≈ 1.6` points. A published 71.2 is inside that illustrative range;
72.4 is outside. This check helps diagnose a mismatch; the sponsor must still meet the tolerance
set before testing. Do not assume a single published run if the source does not give a repeat count.

### Benchmark-specific accuracy: what does this checkpoint score on the Endpoints workload?

Run the benchmark's specified evaluation with the **same container image digest and effective
serving configuration** used for parity. This includes weights, framework, precision, tokenizer,
chat template, decoding settings, output limits and overrides. The inputs and scorer may differ;
record the differences. Reuse the logs if both evaluations and their settings are identical.
A published parity score does not replace the Endpoints measurement.

For a coding workload that specifies SWE-bench Verified, record the dataset revision, split, issue
count and fraction resolved. Collect inline accuracy and mean output sequence length (OSL, in
tokens) from the same workload runs at one declared concurrency. A four-region accuracy average
uses **one measurement from each region**; those four measurements are not calibration repeats.
No performance curve is needed for onboarding. Other workloads use their own specified measures.

### Guidance for 95% reference bounds

Document the mean and run-to-run spread. Use the benchmark's agreed estimation method and record
sample size, assumptions and uncertainty. The **5th percentile** is a lower bound for a
higher-is-better accuracy score: about 95% of comparable reference scores should meet or exceed
it. For mean OSL, short and long outputs both matter. Use the central 95%, from the **2.5th to
the 97.5th percentile**, in tokens. Keep all planned attempts; do not trim the tails and refit.

Estimate a lower bound for each regional score and a separate lower bound for the four-region
mean. As an illustration only, with a known normal reference mean of 95.0 and standard deviation
of 1.5 points, the single-score lower bound is `95.0 - 1.645 × 1.5 ≈ 92.53`. If four regional
scores are independent with that same distribution, their mean has standard deviation 0.75 and a
lower bound of about 93.77. When regions differ or move together, estimate the distribution of
the mean under the actual protocol. A small sample may not support a reliable tail estimate.

These are bounds for individual statistics, not a confidence interval for the reference mean, a
joint 95% guarantee across checks, or a new submission pass mark. They do not replace the parity
tolerance or the benchmark's [accuracy quality target][accuracy]. Only pool comparable runs from
the same checkpoint, configuration and protocol. If pooling sponsors, weight each independent
organisation equally, show each one's counts, mean and spread, and investigate disagreements
before pooling. Freeze the agreed reference values and their version at listing.

## Review, objections and listing

1. **Open review.** Post the complete MOP and notify the WG. Once both have happened, record the
   start and closing timestamps in UTC on the pull request, **21 calendar days apart**. Neither
   an intent to sponsor nor an incomplete draft starts the clock.
2. **Raise an objection.** Anyone may ask questions or file an objection on the WG tracker, linked
   to the MOP, before the deadline. Name the requirement, show the discrepancy and say what would
   resolve it. A question alone does not delay listing.
3. **Answer.** The sponsor has **seven calendar days from each supported objection** to answer.
   Fix the issue and rerun affected checks. An objection filed on day 20 has a response due on
   day 27: the review window still closes on time, but the model cannot be listed with that issue
   open. If it remains unresolved after the response period, refer it to the normal WG process.
4. **Restart only for a material change.** A change to domain, eligibility evidence, checkpoint,
   serving settings or accuracy evidence that could affect the decision requires a revised,
   complete MOP and renewed WG notice. Start a fresh 21-day review. A typo or clarification keeps
   the original deadline.
5. **List.** At or after the deadline, if the MOP meets the requirements and no supported
   objection remains open, a repository maintainer merges it and lists the checkpoint with its
   versioned reference values. No routine meeting or affirmative vote is required. Anyone may
   subsequently submit results under the existing eligibility, review and publication rules.

**In scope:** evidence that the claimed contribution is already covered or does not fit the stated
Data Center, Edge or other domain; weights too old at filing; an undocumented successor; a licence
that forbids benchmarking or sharing evidence; a changed workload, dataset, tool or scorer; a
checkpoint or recipe mismatch; an irrelevant parity score; or missing, incorrect or selectively
reported runs. For a domain objection, cite the sponsor's claim and the workload or existing model
listing that contradicts it. A release documented for Edge alone does not rule out Data Center use.

**Out of scope:** hardware preference, performance tuning, a request to redesign the benchmark,
or an organisation's statement that it has not run the model yet. These are not grounds to hold
a complete MOP open.

## After listing

Keep the approved MOP and reference version available. Mark the model as in maintenance when its
direct successor becomes active on the same benchmark or all Model Sponsors withdraw. Another
organisation may adopt it by providing current reference evidence. The six-month age test applies
at filing; it does not expire an existing listing or change previously published results.

[models]: endpoints_rules.md#32-supported-models
[reference]: endpoints_rules.md#291-reference-implementation
[accuracy]: endpoints_rules.md#298-accuracy-gate
[roadmap]: endpoints_submission_rules.md#44-benchmark-roadmap
[rolling]: endpoints_submission_rules.md#41-rolling-submission-model

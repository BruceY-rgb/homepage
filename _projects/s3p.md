---
layout: page
title: S3P for long-horizon prediction
permalink: /projects/s3p/
category: Research
importance: 2
illustration: s3p
institution: Hangzhou Dianzi University
advisor: Prof. Guo
role: Third author
period: Sep 2025 – Jun 2026
paper_title: Autoregressive Neural Surrogates with Semigroup-Stable Spectral Propagation
paper_status: Submitted to AAAI 2027
description: I built a benchmark for electromagnetic propagation. On this benchmark, S3P-BG achieved 22% of the rollout path-loss error of a Fourier neural operator.
cv_summary: I built the ADI-TDPE benchmark and designed metrics for error and drift over successive predictions. S3P-BG achieved 22% of the rollout path-loss error of a Fourier neural operator (FNO). I extended S3P to Navier–Stokes flow with a gated FNO residual branch.
---

<div class="project-byline">{{ page.role }} · {{ page.advisor }}, {{ page.institution }} · {{ page.period }}</div>

**{{ page.paper_title }}**<br>
{{ page.paper_status }}

## Why errors grow

To predict how a wave travels, a neural surrogate can use its own prediction as the starting point for the next step. A small error can then grow over many steps, even when the first prediction looks accurate.

We developed S3P to limit how much a single step can amplify each frequency component. The model uses the material field to generate a spectral operator and applies an exponential multiplier. The semigroup property gives us a consistency check. Two short steps should agree with a single step over the same distance.

## Testing the full path

I built an electromagnetic propagation benchmark using ADI-TDPE. I measured how far predictions drifted, how much individual components grew and how the error changed at longer distances. I also checked how closely the predictions satisfied the semigroup property.

On this benchmark, S3P-BG scored **2.470** on our stability metric, compared with **10.131** for FNO-RS. For rollout path-loss error, we compared S3P-BG with a standard Fourier neural operator (FNO). S3P-BG’s error was **22% of FNO’s**.

## From waves to fluid flow

I added a gated FNO residual branch for Navier–Stokes prediction. In this experiment, the final L2 error was 0.0410 and ρ was 0.9960.

[All projects]({{ '/projects/' | relative_url }})

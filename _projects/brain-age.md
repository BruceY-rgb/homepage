---
layout: page
title: Brain age gap as a biomarker
permalink: /projects/brain-age/
category: Research
importance: 4
illustration: brain
institution: Zhejiang University
advisor: Prof. Zhengxing Huang
role: Researcher
period: Apr 2025 – May 2026
description: I trained a model to estimate brain age from MRI scans and studied how the gap between predicted and chronological age relates to health in a cohort of about 40,000 people.
cv_summary: I assembled lifestyle data for about 40,000 participants and trained a 3D vision transformer on MRI scans. Mean absolute error was 2.610 years in cross-validation. On two external datasets, the errors were 2.998 and 3.205 years. I then used survival analysis to study how the age gap related to later health outcomes.
---

<div class="project-byline">{{ page.advisor }}, {{ page.institution }} · {{ page.period }}</div>

## Measuring the gap

Brain age gap is the difference between the age a model estimates from a brain scan and a person’s chronological age. I investigated whether this gap could help researchers understand differences in health outcomes.

I assembled the BAG-Lifestyle dataset using records from UK Biobank, ADNI and PPMI. It covered about 40,000 participants and 20 features across seven areas of daily life.

## Predicting age from an MRI scan

I processed 3-tesla MRI scans with FSL and trained a 3D vision transformer. The model’s mean absolute error was 2.610 years in cross-validation and 2.998 and 3.205 years in two external validation datasets.

## Following participants over time

I used regression and survival analysis to examine associations between brain age gap and later health outcomes. I used multiple imputation for missing values and controlled the false discovery rate across comparisons.

In this cohort, each additional year of brain age gap was associated with a 12% higher risk of death from any cause. This observational result does not establish causation. I also supported a pilot at the Brain Science Center of a Zhejiang University affiliated hospital.

[All projects]({{ '/projects/' | relative_url }})

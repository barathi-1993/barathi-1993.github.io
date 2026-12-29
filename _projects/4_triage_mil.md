---
layout: page
title: TRIAGE-MIL
description: Multi-axis instance selection and semantic hypergraph modeling for WSI survival prediction
importance: 4
category: medical-ai
---

TRIAGE-MIL develops patient-level survival models from whole-slide histopathology images. It combines multi-axis instance selection with semantic hypergraph modeling to retain informative tissue regions and learn higher-order relationships between them.

**Role:** First author; led research on instance selection, model development, and evaluation.  
**Publication:** MICCAI 2026, with a chapter in the Springer conference proceedings.

## Research approach

- Select informative WSI tiles through multi-axis stratified sampling.
- Model interactions between tissue regions using a semantic hierarchical hypergraph.
- Aggregate region-level evidence for patient-level survival-risk prediction.

## Evaluation

- Evaluated on **six cancer cohorts** against **13 baseline methods**, as documented in the updated CV.
- Assessed discrimination using concordance indices and examined risk-group separation.
- Results are specific to the evaluated datasets and protocols; see the paper for cohort-level performance and statistical comparisons.

## Official publication

[Springer proceedings chapter](https://link.springer.com/chapter/10.1007/978-3-032-38172-9_62) · [MICCAI open-access paper (PDF)](https://papers.miccai.org/miccai-2026/paper/4151_paper.pdf)

The publication also appears on the website's [Publications]({{ '/publications/' | relative_url }}) page.

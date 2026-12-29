---
layout: page
title: STARC-9
description: Large-scale multi-class tissue classification dataset for colorectal cancer histopathology
img: assets/img/projects/STARC9_1.jpg
importance: 1
category: medical-ai
---

STARC-9 is a large-scale dataset for multi-class tissue classification in colorectal cancer histopathology. The project focuses on creating morphologically diverse and class-balanced image tiles to improve the robustness, reproducibility, and generalization of tissue-type classification models in computational pathology.

The dataset was developed to support foundation-model-based histopathology analysis and improve downstream tissue map generation for colorectal cancer whole-slide images.

<div class="row mt-4">
  <div class="col-sm-12">
    <img src="/assets/img/projects/STARC9_2.jpg" alt="STARC-9 overview figure" class="img-fluid rounded z-depth-1">
  </div>
</div>
<div class="caption">
  Overview of the STARC-9 dataset construction and multi-class tissue classification workflow.
</div>

## Role

- Lead / equal-contribution researcher

## Key Contributions

- Co-led construction of a 630,000-tile dataset across nine colorectal tissue classes, with source slides from 200 patients.
- Co-developed the DeepCluster++ sampling and curation approach to improve morphological diversity and class balance.
- Contributed to tissue labeling, tile-level preparation, and quality-assurance workflows for reproducible benchmarking.
- Evaluated 17 classification and foundation-model baselines on held-out validation data.

## Reported evaluation

The updated CV reports **99.00% accuracy on Stanford validation data** and **98.85% on TCGA** for CTransPath trained using STARC-9. These are validation results for the reported experimental settings, not a claim of general clinical performance.

## Methods / Tools

- Whole-slide image analysis
- Tile-level tissue classification
- Dataset curation
- Class-balanced sampling
- Foundation-model-based histopathology
- Computational pathology

## Related Publication

Barathi Subramanian*, Rathinaraja Jeyaraj*, Mitchell Nevin Peterson, Terry Guo, Nigam Shah, Curtis Langlotz, Andrew Y. Ng, Jeanne Shen, “STARC-9: A Large-scale Dataset for Multi-Class Tissue Classification for CRC Histopathology,” NeurIPS 2025 Datasets and Benchmarks Track.

*Equal contribution.

[Official NeurIPS paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f90cd97544e17dfd76af5c4f1b698a50-Abstract-Datasets_and_Benchmarks_Track.html) · [STARC-9 dataset](https://huggingface.co/datasets/Path2AI/STARC-9)

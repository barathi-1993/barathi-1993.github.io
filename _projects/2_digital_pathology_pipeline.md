---
layout: page
title: Digital Pathology AI Pipeline
description: Whole-slide image preprocessing, annotation, multimodal modeling and clinical laboratory AI workflows
importance: 2
category: medical-ai
---

<figure style="margin:1.35rem 0;">
  <img src="{{ '/assets/img/research/digital-pathology-workflow.svg' | relative_url }}" alt="Whole-slide image analysis from tissue scanning to automated reporting" class="img-fluid rounded" width="1200" height="350" loading="lazy" style="width:100%;height:auto;">
  <figcaption style="font-size:.8rem;text-align:center;color:var(--global-text-color-light);margin-top:.4rem;">Conceptual research workflow</figcaption>
</figure>


This research brings together the major stages of building reproducible AI systems for histopathology, from whole-slide image (WSI) preparation and quality control to model development, region-level annotation, and downstream analysis.

**Research program:** Multimodal Analysis in Digital Pathology  
**Period:** July 2024 to Present  
**Funder:** National Institutes of Health (NIH), USA  
**Role:** Postdoctoral Researcher

## Whole-slide image workflow

- Developed end-to-end WSI pipelines for tissue classification, tumor-region segmentation, and multimodal pathology analysis.
- Built scalable preprocessing procedures for artifact filtering, tissue/tile extraction, and image quality checks.
- Applied pathology foundation models and image-text representations for downstream analysis and reporting workflows.
- Used QuPath for tumor-region annotation and quality assurance of reference labels.
- Curated large-scale tissue-tile datasets to support robust experimentation and reproducible model evaluation.

## Representative projects

- [STARC-9]({{ '/projects/1_starc9/' | relative_url }}): Equal-first-author work on a nine-class, 630,000-tile colorectal cancer histopathology dataset and DeepCluster++ curation.
- [TRIAGE-MIL]({{ '/projects/4_triage_mil/' | relative_url }}): First-author survival modeling with multi-axis instance selection and semantic hypergraphs, evaluated on six cancer cohorts.
- [MUFASA]({{ '/projects/3_mufasa/' | relative_url }}): Co-authored preprocessing research that removes artifacts and low-information tiles while retaining diagnostically useful tissue.

## Related clinical laboratory automation

This separate, ongoing clinical laboratory AI project develops workflows for serum protein electrophoresis (SPEP) and immunofixation electrophoresis (IFE), including:

- Detecting and quantifying candidate monoclonal (M-protein) peaks in SPEP densitometry profiles.
- Localizing abnormal monoclonal bands in immunofixation gel images.
- Integrating quantitative and image-derived signals into report-oriented analysis workflows.

For the research objectives and scope, see [Clinical Electrophoresis AI: SPEP and IFE]({{ '/projects/11_clinical_electrophoresis/' | relative_url }}).

This clinical chemistry work is described separately from the NIH-funded histopathology pipeline; the funding listed above is not intended as a claim about its specific funding source.

## Research methods and capabilities

The broader research program also covers robust WSI preprocessing, information-aware image selection, tissue-level dataset development, foundation-model representation learning, and patient-level predictive modeling.

For manuscript titles, results, and publication status, see [Publications]({{ '/publications/' | relative_url }}).

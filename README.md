<div align="center">

<h1>CLEAR</h1>

<h3>Context-and-Language Enhanced Affordance Refinement<br>for Open-Vocabulary 3D Object Affordance Grounding</h3>

<p>
  <img src="https://img.shields.io/badge/Task-3D%20Affordance%20Grounding-4c8bf5" alt="task">
  <img src="https://img.shields.io/badge/Setting-Open--Vocabulary-6f42c1" alt="setting">
  <img src="https://img.shields.io/badge/Code-Coming%20Soon-lightgrey" alt="code">
</p>

</div>

---

## Overview

<p align="center">
  <img src="assets/teaser_v2.jpg" width="95%" alt="teaser">
</p>

Existing 3D affordance grounding methods either rely on discriminative models, which localize precisely but tend to miss affordance regions under training-distribution bias, or use an LLM as the predictor, which brings open-world semantics but decodes the mask from a single compressed token.

**CLEAR** organizes 3D affordance grounding as a two-stage **perception &rarr; refinement** process:

- **Multimodal Context-aware Fusion (MCF)** bridges images, point clouds, and interaction semantics through interaction effects, producing a geometry-grounded base prediction.
- **LLM-guided Affordance Refinement (LAR)** places a language model *after* the base prediction and residually refines ambiguous regions, keeping the final localization anchored to the dense geometric prediction.

## Qualitative Results

<p align="center">
  <img src="assets/qualitative_piadv2_v2.jpg" width="95%" alt="qualitative comparison on PIADv2">
  <br>
  <em>Comparison with previous methods on PIADv2 (left: Seen, right: Unseen).</em>
</p>

<p align="center">
  <img src="assets/qualitative_laso.jpg" width="95%" alt="results on LASO">
  <br>
  <em>Additional results of CLEAR on LASO.</em>
</p>

## Release Plan

- [ ] Training and inference code
- [ ] Pretrained checkpoints
- [ ] Tri-part interaction semantics
- [ ] Companion interaction image set for LASO

> Code and data will be released upon acceptance.

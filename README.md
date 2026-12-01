<p align="center">
  <img src="assets/banner.svg" alt="LUTBench: Benchmarking Text-Driven Photographic Look Transfer" width="100%">
</p>

<p align="center">
  <strong>Chuanzhi Xu<sup>1,*,†</sup>, Boyu Wei<sup>1,*</sup>, Chengkun Yue<sup>2</sup>, Xuanhua Yin<sup>1</sup></strong><br>
  <strong>Yiyang Li<sup>1</sup>, Chupeng Liu<sup>1</sup>, Zihan Deng<sup>3</sup>, Weidong Cai<sup>1</sup></strong>
</p>
<p align="center">
  <sup>1</sup>The University of Sydney &nbsp; · &nbsp; <sup>2</sup>Indiana University &nbsp; · &nbsp; <sup>3</sup>The University of Hong Kong<br>
  <sub>* Equal contribution &nbsp; · &nbsp; † Corresponding author</sub>
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2611.23113"><img src="https://img.shields.io/badge/arXiv-2611.23113-A85F65?style=flat-square" alt="arXiv paper"></a>
  <a href="https://arxiv.org/pdf/2611.23113"><img src="https://img.shields.io/badge/Read-Paper-508D8C?style=flat-square" alt="Read the paper PDF"></a>
  <a href="#release"><img src="https://img.shields.io/badge/Code-Release%20upon%20review-8173A5?style=flat-square" alt="Code release upon review"></a>
</p>

<p align="center">
  <a href="#overview">Overview</a> &nbsp; / &nbsp;
  <a href="#benchmark">Benchmark</a> &nbsp; / &nbsp;
  <a href="#findings">Findings</a> &nbsp; / &nbsp;
  <a href="#release">Release</a> &nbsp; / &nbsp;
  <a href="#citation">Citation</a>
</p>

<a href="assets/teaser.jpg"><img src="assets/teaser.jpg" alt="Five input photographs and their canonical target images for seven photographic looks, with example text clauses." width="100%"></a>

<p align="center"><sub>The same photographic look applied across different photographs. Each target column shares one measurement-based look description.</sub></p>

## Overview

**How faithfully does an editing method reproduce a requested photographic look?** LUTBench connects text descriptions, explicit color transformations, and reproducible target images so that methods can be compared under a shared protocol.

Each look is defined by a **3D LUT and a canonical input conversion**. Applying that transformation to each photograph produces its target image. One measurement-based description specifies the look across photographs, allowing evaluation of both the requested color changes and their reproduction in the output.

## Benchmark

- **Reproducible targets.** 91 photographic looks applied to 5,000 MIT-Adobe FiveK photographs yield 455,000 input–target pairs.
- **Measurable descriptions.** Tone and color measurements generate candidate clauses, which are verified using training photographs before composing a description for each look.
- **Shared evaluation.** The protocol separates seen-look reproduction from unseen-look generalization and measures target fidelity alongside text alignment.

<a href="assets/construction.png"><img src="assets/construction.png" alt="LUTBench construction: LUT-rendered targets, measurement-based description generation and verification, and shared evaluation." width="100%"></a>

| Evaluation | What it measures |
| :--- | :--- |
| **Target fidelity** | Agreement with canonical target images through CIEDE2000, PSNR, SSIM, and LPIPS. |
| **Text alignment** | Satisfaction of measurable description clauses and CLIP directional similarity. |
| **Generalization** | Reproduction of seen looks and transfer to unseen looks on new photographs, with similar LUT transformations kept in the same partition. |
| **Input-conversion sensitivity** | Whether paired-comparison conclusions persist across predefined alternative input conversions. |

## Findings

LUTBench evaluates **16 methods through 22 configurations**, spanning CLIP-guided tone adjustment, text style transfer, instruction editing, retouching agents, reference-guided transfer, and supervised variants.

**Text alignment and target fidelity capture different aspects of an edit.** Stronger alignment does not guarantee closer reproduction of the target colors and tones. **Paired supervision improves fidelity across multiple architectures:** six of seven supervised variants outperform the unedited input in the CV, Test, and Seen settings under the paper's paired-comparison rule.

<a href="assets/semantic-fidelity.png"><img src="assets/semantic-fidelity.png" alt="CLIP directional similarity versus canonical target error, with raw configuration means on the left and category-centered values on the right." width="100%"></a>

<p align="center"><sub>Text alignment versus target error. The two panels show configuration means and the relationship after subtracting category means. Lower canonical error indicates better target fidelity.</sub></p>

<details>
<summary><strong>Explore a cross-photograph comparison</strong></summary>

The same held-out look and description are applied to three photographs. Each block shows the input, canonical target, and all 22 method configurations. Annotated values report mean pixelwise CIEDE2000 to the target, where lower is better. Asterisks mark configurations supervised on LUTBench. Click the image to inspect the full-resolution comparison.

<a href="assets/qualitative.jpg"><img src="assets/qualitative.jpg" alt="Cross-photograph qualitative comparison of all 22 configurations under one shared look description." width="100%"></a>

</details>

## Release

**Code release upon review.**

This repository currently presents the paper and visual overview. Release updates will be posted here.

## Citation

```bibtex
@misc{xu2026lutbench,
  title         = {LUTBench: Benchmarking Text-Driven Photographic Look Transfer},
  author        = {Chuanzhi Xu and Boyu Wei and Chengkun Yue and Xuanhua Yin and
                   Yiyang Li and Chupeng Liu and Zihan Deng and Weidong Cai},
  year          = {2026},
  eprint        = {2611.23113},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2611.23113}
}
```

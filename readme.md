<div align="center">



# PixVOSR: Vision-Only Pixel Diffusion for Image Super-Resolution

<p align="center"><i>VAE-free, vision-only pixel diffusion for fast and faithful one-step image super-resolution.</i></p>

<!-- Update the placeholder badge links below once arXiv / HuggingFace / ModelScope links are live -->
[![Paper](https://img.shields.io/badge/Paper-Coming%20Soon-b31b1b.svg)](#release-plan)
[![Code](https://img.shields.io/badge/Code-Coming%20Soon-0D9488.svg)](#release-plan)
[![Weights](https://img.shields.io/badge/Model%20Weights-Coming%20Soon-FCC624.svg)](#release-plan)
[![VOSR](https://img.shields.io/badge/VOSR-CVPR%202026-6246EA.svg)](https://github.com/cswry/VOSR)
[![PixRestore](https://img.shields.io/badge/PixRestore-AAAI%202027-0EA5E9.svg)](https://github.com/csslc/PixRestore)

[Lingchen Sun](https://scholar.google.com/citations?hl=zh-CN&tzom=-480&user=ZCDjTn8AAAAJ) <sup>1,2</sup>|
[Rongyuan Wu](https://scholar.google.com/citations?user=A-U8zE8AAAAJ&hl=zh-CN) <sup>1,2</sup>|
[Zhengqiang Zhang](https://scholar.google.com/citations?user=UX26wSMAAAAJ&hl=en) <sup>1,2</sup>|
[Jixin Zhao](https://scholar.google.com/citations?user=0Z89rfUAAAAJ) <br>
[Yujing Sun](https://scholar.google.com/citations?user=kj3VUSwAAAAJ&hl=en) <sup>1,2</sup>|
[Shuaizheng Liu](https://scholar.google.com/citations?user=wzdCc-QAAAAJ&hl=zh-CN) <sup>1,2</sup>|
[Lei Zhang](https://www4.comp.polyu.edu.hk/~cslzhang/) <sup>1,2</sup><sup>&dagger;</sup>

<sup>1</sup>The Hong Kong Polytechnic University, <sup>2</sup>OPPO Research Institute

<sup>&dagger;</sup> Corresponding author.

</div>

<p align="center">
  <img src="assets/comparison_figure.png" alt="PixVOSR performance, efficiency, and training cost comparison" width="100%">
</p>
<p align="center"><em>Comparison of PixVOSR with representative diffusion-based SR methods in restoration quality on RealSR (left), inference latency and model size at 512&times;512 on an A800 GPU in BF16 (middle), and total training pixel budget (right).</em></p>

> :star: **Stay tuned!** Code and pretrained models are currently being prepared for release. If you find **PixVOSR** interesting or useful, please consider starring and watching this repository for upcoming updates.

---

## &#x1F4CC; Quick Links

- [&#x1F4F0; News](#news)
- [&#x1F5D3;&#xFE0F; Release Plan](#release-plan)
- [&#x1F31F; Overview &amp; Highlights](#overview)
- [&#x1F52C; Pixel vs. Latent Design Insights](#insights)
- [&#x1F4CA; Quantitative Results &amp; User Study](#results)
- [&#x1F5BC;&#xFE0F; Visual Comparisons](#visual-comparisons)
- [&#x1F517; Related Works](#related-works)
- [&#x1F4DA; Citation](#citation)
- [&#x1F4EE; Contact](#contact)

<a id="news"></a>
## &#x1F4F0; News

- **2026.12**: The **PixVOSR** project homepage is live! The paper preprint, training &amp; inference codebase, and pretrained weights will be released soon.

<a id="release-plan"></a>
## &#x1F5D3;&#xFE0F; Release Plan

We are actively organizing the codebase and checkpoints for public release:

- [x] Project homepage, technical overview, and visual comparisons
- [ ] Paper preprint (arXiv)
- [ ] Pretrained weights (`PixVOSR` 1.4B one-step &amp; multi-step models)
- [ ] Inference code (single-GPU &amp; high-resolution tiled inference)
- [ ] Training code (multi-step flow matching pretraining &amp; teacher-free one-step adversarial fine-tuning)

---

<a id="overview"></a>
## &#x1F31F; Overview &amp; Highlights

<p align="center">
  <img src="assets/overview.png" alt="Overview of the PixVOSR framework" width="100%">
</p>
<p align="center"><em>Overview of the PixVOSR framework. Instead of VAE latent coding, PixVOSR patchifies LQ and noisy HQ RGB images directly in pixel space, injects frozen vision-encoder semantic features via cross-attention, and predicts the clean HQ RGB image directly.</em></p>

Many diffusion-based image super-resolution (SR) methods adapt pretrained text-to-image (T2I) models in latent space. While our earlier work [VOSR](https://github.com/cswry/VOSR) (CVPR 2026) showed that strong generative SR models can be trained from scratch using purely visual signals without a T2I backbone, it still relies on a variational autoencoder (VAE) that attenuates fine strokes/textures and introduces non-trivial encoding and decoding latency.

**PixVOSR** removes the VAE altogether and formulates generative SR directly in RGB pixel space:

1. **VAE-Free Pixel Diffusion Transformer**: A 1.4B LightningDiT backbone (width 1536, depth 36, patch size `p = 16`) operates directly on non-overlapping RGB pixel patches, eliminating VAE compression artifacts on fine edges, character strokes, and tiny faces while removing all VAE runtime overhead.
2. **Dual Vision-Only Conditioning (No T2I Backbone, No Text Prompts)**:
   - **LQ Structural Condition**: The resized LQ RGB image is concatenated with the noisy RGB diffusion state and patchified directly into DiT tokens, preserving exact spatial layout, colors, and fine boundaries.
   - **Visual Semantic Condition**: A frozen **DINOv2-Large** vision encoder extracts dense spatial semantic tokens from the LQ image and injects them into DiT blocks via cross-attention.
3. **Clean-Image (*x*<sub>0</sub>) Prediction**: Under linear flow matching with velocity-space supervision, predicting clean RGB images directly outperforms velocity prediction in pixel space by keeping the network focused on structured natural images rather than high-frequency noise.
4. **Teacher-Free One-Step Perceptual &amp; Adversarial Fine-Tuning**: Starting from multi-step flow-matching pretraining (`191.93T` training pixels — matching VOSR2.0 and ~2.8&times;&ndash;3.4&times; lower than T2I-based SR methods), PixVOSR directly fine-tunes a one-step generator (`t = 1`, no CFG, no distillation teacher) using RGB reconstruction, LPIPS, and multi-scale adversarial supervision on frozen **DINOv3-ConvNeXt** features.
5. **Fastest Inference with Top-Two Quality**: At `512×512` resolution (A800, BF16, batch size 1), PixVOSR runs in **69.45 ms** (`4002.04 GFLOPs`, `3.27 GiB` peak memory) — **29.2% faster** than latent VOSR/VOSR2.0 (`98.16 ms`), **16.5% faster** than PiSA-SR (`83.19 ms`), and **44&times;&ndash;123&times; faster** than multi-step T2I methods.

---

<a id="insights"></a>
## &#x1F52C; Pixel vs. Latent Design Insights

<p align="center">
  <img src="assets/scaling_analysis.png" alt="Model and patch scaling in latent vs. pixel SR" width="92%">
</p>
<p align="center"><em>Controlled comparison of latent (Qwen-VAE) vs. pixel SR across model scales (S 0.5B / L 1.4B / XL 3.2B) and patch sizes. Latent compression only wins at the smallest token budget (64 tokens), whereas pixel-space restoration achieves lower LPIPS at matched FLOPs once capacity or token count increases.</em></p>

Our systematic study comparing pixel-space and latent-space SR across prediction targets, model scales, patch sizes, and five degradation levels (`D1–D5`) reveals three practical design rules:

- **Prediction target**: Clean-image (*x*<sub>0</sub>) prediction is essential for pixel diffusion, whereas velocity prediction remains preferable in compact VAE latent space.
- **Compute &amp; patch scaling**: A pretrained VAE helps only under very tight token budgets (`S, 64 tokens`). At matched per-step FLOPs with larger capacity or finer tokens (`L 1.4B, p = 16`), pixel-space DiT surpasses latent diffusion without paying VAE encode/decode costs.
- **Degradation regimes &amp; one-step fine-tuning**: Direct pixel modeling naturally preserves fine details under mild-to-moderate degradations (`D1–D3`), while scaling to 1.4B parameters and applying teacher-free perceptual + adversarial fine-tuning delivers crisp perceptual sharpness even under severe degradations (`D4–D5`).

---

<a id="results"></a>
## &#x1F4CA; Quantitative Results &amp; User Study

### General SR &amp; Inference Efficiency

Across all five general SR benchmarks (**LSDIR**, **DIV2K-Val**, **RealSR**, **DRealSR**, and **ScreenSR**), PixVOSR consistently ranks **top-two** in both fidelity (`PSNR`, `SSIM`, `LPIPS`, `DISTS`, `VHA+`) and perceptual quality (`MANIQA`, `DeQA`, `VQ-R1`), while achieving the lowest latency and FLOPs among all 14 compared methods. Below is a summary on representative real-world benchmarks (**RealSR** &amp; **ScreenSR**) alongside measured runtime (`512×512`, A800, BF16, BS=1):

| Method | Steps / CFG | Params (M) | GFLOPs &darr; | Time (ms) &darr; | RealSR PSNR &uarr; | RealSR LPIPS &darr; | RealSR MUSIQ &uarr; | RealSR DeQA &uarr; | ScreenSR LPIPS &darr; | ScreenSR DeQA &uarr; |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| StableSR | 200 / 1 | 1537.16 | 200,337.09 | 8522.30 | 24.35 | 0.2689 | 62.16 | 3.2415 | 0.2305 | 3.6479 |
| SeeSR | 50 / 5.5 | 2510.76 | 168,874.85 | 3062.72 | 25.30 | 0.2935 | 69.50 | *3.7855* | 0.2220 | *4.1104* |
| DiT4SR | 40 / 8 | 8381.25 | 444,997.25 | 4820.81 | 23.45 | 0.3189 | 68.13 | 3.4723 | 0.2479 | 3.7563 |
| OSEDiff | 1 / 1 | 1765.30 | 4,832.27 | 124.47 | 25.15 | 0.2922 | 69.12 | 3.6594 | 0.2303 | 3.7579 |
| PiSA-SR | 1 / 1 | 1289.95 | *4,480.56* | *83.19* | 25.50 | 0.2672 | 70.15 | 3.6287 | 0.1951 | 3.8672 |
| TSD-SR | 1 / 1 | 2207.33 | 6,161.27 | 95.93 | 24.88 | 0.2739 | **71.08** | 3.6868 | 0.1951 | 3.9252 |
| VOSR | 1 / 1 | 1742.91 | 5,731.29 | 98.16 | 24.70 | 0.2801 | 70.38 | 3.4909 | 0.2179 | 3.7206 |
| VOSR2.0 | 1 / 1 | 1742.91 | 5,731.29 | 98.16 | **27.51** | *0.2241* | 59.81 | 3.1113 | *0.1695* | 3.6670 |
| **PixVOSR** | **1 / 1** | 1701.56 | **4,002.04** | **69.45** | *26.29* | **0.2204** | *70.48* | **3.9139** | **0.1492** | **4.1995** |

<sub>**Bold** and *italic* indicate the best and second-best results among the listed methods. See the paper for complete results across all 14 baselines and all 5 SR benchmarks.</sub>

### Zero-Shot Text &amp; Face Restoration

Without any text-specific or face-specific fine-tuning, losses, or auxiliary priors, pixel-space modeling naturally preserves tiny character strokes and fine facial contours:

| Category / Method | SA-Text CER &darr; | SA-Text WordAcc &uarr; | Real-Text CER &darr; | Real-Text WordAcc &uarr; | WebPhoto MUSIQ &uarr; | WebPhoto MANIQA &uarr; | CelebA Deg &darr; | CelebA LPIPS &darr; |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| *Text-specific:* TADiSR | 65.81% | 25.69% | 46.08% | 57.03% | &mdash; | &mdash; | &mdash; | &mdash; |
| *Text-specific:* TeReDiff | 66.88% | 24.87% | 43.10% | 59.34% | &mdash; | &mdash; | &mdash; | &mdash; |
| *Face-specific:* OSDFace | &mdash; | &mdash; | &mdash; | &mdash; | 73.94 | 0.6288 | 58.57&deg; | 0.3365 |
| PiSA-SR *(General SR)* | 69.74% | 23.60% | 48.25% | 57.67% | 73.23 | *0.6553* | 74.86&deg; | 0.5184 |
| TSD-SR *(General SR)* | 67.13% | 25.79% | 48.26% | 60.26% | *73.99* | 0.6057 | 70.91&deg; | 0.4258 |
| VOSR2.0 *(General SR)* | *58.34%* | **34.68%** | *32.38%* | *70.44%* | 58.25 | 0.5411 | **66.66&deg;** | *0.3707* |
| **PixVOSR *(General SR)*** | **56.05%** | *33.83%* | **29.81%** | **71.30%** | **75.14** | **0.6743** | **66.66&deg;** | **0.3657** |

<sub>**Bold** and *italic* mark the best and second-best results among general SR models shown above. On both SA-Text-test and Real-Text, PixVOSR outperforms specialized text SR models by at least **9.76** and **13.29** percentage points in CER, respectively.</sub>

### Blind Human User Study

<p align="center">
  <img src="assets/user_study.png" alt="Blind user study results" width="68%">
</p>
<p align="center"><em>Blind user study across 24 real-world test images (RealSR, ScreenSR, Real-Text, WebPhoto-Test, LFW-Test) evaluated by 20 participants (480 votes total). PixVOSR is preferred in <strong>57.50%</strong> of cases (95% CI: 45.8%&ndash;67.9%), more than doubling the runner-up PiSA-SR (23.75%).</em></p>

---

<a id="visual-comparisons"></a>
## &#x1F5BC;&#xFE0F; Visual Comparisons

### Natural Scenes &amp; Fine Structures

<p align="center">
  <img src="assets/vis_comp_general.jpg" alt="Qualitative comparison on fine patterns, flowers and stems, and building structures" width="100%">
</p>
<p align="center"><em>Qualitative comparison on (a) fine woven patterns, (b) flowers and stems, and (c) building structures. PixVOSR recovers crisp, high-frequency textures while staying faithful to the input layout.</em></p>

### Zero-Shot Scene Text Restoration

<p align="center">
  <img src="assets/vis_comp_text.jpg" alt="Qualitative comparison on SA-Text-test and Real-Text" width="100%">
</p>
<p align="center"><em>Zero-shot text restoration on (a) SA-Text-test and (b) Real-Text. By modeling RGB pixels directly without VAE downsampling, PixVOSR preserves sharp, legible character strokes where latent SR and specialized text models deform letters.</em></p>

### Zero-Shot Face &amp; Unaligned Small-Face Restoration

<p align="center">
  <img src="assets/vis_comp_face.jpg" alt="Qualitative comparison on WebPhoto-Test face restoration" width="100%">
</p>
<p align="center"><em>Qualitative comparison on WebPhoto-Test. PixVOSR reconstructs clean eye contours and fine hair without face-specific losses or alignment.</em></p>

<p align="center">
  <img src="assets/vis_comp_small_faces.jpg" alt="Qualitative comparison on unaligned small faces in real-world 512x512 scenes" width="100%">
</p>
<p align="center"><em>Unaligned small faces in full 512&times;512 real-world scenes under identical whole-image inference. Specialized face models break down on unaligned full scenes and T2I baselines hallucinate facial features, whereas PixVOSR restores sharp, natural small faces in a single pass.</em></p>

---

<a id="related-works"></a>
## &#x1F517; Related Works from Our Group

- [**VOSR** (CVPR 2026)](https://github.com/cswry/VOSR): *VOSR: A Vision-Only Generative Model for Image Super-Resolution* — our conference foundation introducing vision-only generative SR without pretrained T2I backbones.
- [**PixRestore** (AAAI 2027)](https://github.com/csslc/PixRestore): *PixRestore: Unified Image Restoration via Pixel Diffusion Transformer* — VAE-free pixel-space diffusion transformer for unified multi-task image restoration.

---

<a id="citation"></a>
## &#x1F4DA; Citation

If you find PixVOSR or VOSR helpful for your research, please consider citing:

```bibtex
% Placeholder BibTeX — will be updated with arXiv / journal publication details upon release.
@article{sun2026pixvosr,
  title   = {PixVOSR: Vision-Only Pixel Diffusion for Image Super-Resolution},
  author  = {Sun, Lingchen and Wu, Rongyuan and Zhang, Zhengqiang and Zhao, Jixin and Sun, Yujing and Liu, Shuaizheng and Zhang, Lei},
  journal = {arXiv preprint},
  year    = {2026}
}
```

```bibtex
@inproceedings{wu2026vosr,
  title     = {VOSR: A Vision-Only Generative Model for Image Super-Resolution},
  author    = {Wu, Rongyuan and Sun, Lingchen and Zhang, Zhengqiang and Kong, Xiangtao and Zhao, Jixin and Wang, Shihao and Zhang, Lei},
  booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year      = {2026}
}
```

## &#x1F64F; Acknowledgements

This project builds upon [VOSR](https://github.com/cswry/VOSR), [LightningDiT](https://github.com/hustvl/LightningDiT), [JiT](https://github.com/LTH14/JiT), [DINOv2](https://github.com/facebookresearch/dinov2), [DINOv3](https://github.com/facebookresearch/dinov3), and [OMGSR](https://github.com/wuer5/OMGSR). We sincerely thank the authors for their open-source contributions.

<a id="contact"></a>
## &#x1F4EE; Contact

If you have any questions or suggestions, please feel free to contact:
- Lingchen Sun: `ling-chen.sun@connect.polyu.hk`
- Lei Zhang: `cslzhang@comp.polyu.edu.hk`

## &#x2696;&#xFE0F; License

This project will be released under the Apache License 2.0 unless otherwise noted.

<details>
<summary>Statistics</summary>

![visitors](https://visitor-badge.laobi.icu/badge?page_id=PolyU-VCLab/PixVOSR)
</details>
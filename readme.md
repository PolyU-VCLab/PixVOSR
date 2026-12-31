<div align="center">

# PixVOSR: Vision-Only Pixel Diffusion for Image Super-Resolution

<p align="center"><i>VAE-free, vision-only pixel diffusion for fast and faithful one-step image super-resolution.</i></p>

<!-- Update the placeholder badge links below once arXiv / HuggingFace / ModelScope links are live -->
[![Paper](https://img.shields.io/badge/Paper-Coming%20Soon-b31b1b.svg)](#release-plan)
[![Code](https://img.shields.io/badge/Code-Coming%20Soon-0D9488.svg)](#release-plan)
[![Weights](https://img.shields.io/badge/Model%20Weights-Coming%20Soon-FCC624.svg)](#release-plan)
[![License](https://img.shields.io/badge/License-Non--Commercial-orange.svg)](#license) <br>
[![VOSR](https://img.shields.io/badge/VOSR-CVPR%202026-6246EA.svg)](https://github.com/cswry/VOSR)
[![PixRestore](https://img.shields.io/badge/PixRestore-AAAI%202027-0EA5E9.svg)](https://github.com/csslc/PixRestore)
[![VOVR](https://img.shields.io/badge/VOVR-arXiv%202026-10B981.svg)](https://github.com/PolyU-VCLab/VOVR)

[Lingchen Sun](https://scholar.google.com/citations?hl=zh-CN&tzom=-480&user=ZCDjTn8AAAAJ) <sup>1,2</sup>|
[Rongyuan Wu](https://scholar.google.com/citations?user=A-U8zE8AAAAJ&hl=zh-CN) <sup>1,2</sup>|
[Zhengqiang Zhang](https://scholar.google.com/citations?user=UX26wSMAAAAJ&hl=en) <sup>1,2</sup>|
[Jixin Zhao](https://scholar.google.com/citations?user=0Z89rfUAAAAJ) <sup>1,2</sup> <br>
[Yujing Sun](https://scholar.google.com/citations?user=kj3VUSwAAAAJ&hl=en) <sup>1,2</sup>|
[Shuaizheng Liu](https://scholar.google.com/citations?user=wzdCc-QAAAAJ&hl=zh-CN) <sup>1,2</sup>|
[Lei Zhang](https://www4.comp.polyu.edu.hk/~cslzhang/) <sup>1,2,&dagger;</sup>

<sup>1</sup>The Hong Kong Polytechnic University, <sup>2</sup>OPPO Research Institute

<sup>&dagger;</sup> Corresponding author.

</div>

<p align="center">
  <img src="assets/teaser_comparison.jpg" alt="PixVOSR visual teaser on scene text, unaligned small faces, and building structures" width="100%">
</p>
<p align="center"><em><strong>Direct pixel-space diffusion preserves fine structures where latent SR fails.</strong> Across scene text, unaligned small faces, and building structures, PixVOSR restores sharp, faithful details in a single step without VAE downsampling distortion or T2I hallucination.</em></p>

<p align="center">
  <img src="assets/comparison_figure.png" alt="PixVOSR performance, efficiency, and training cost comparison" width="100%">
</p>
<p align="center"><em><strong>PixVOSR delivers superior restoration quality with the fastest inference and much lower training cost.</strong> It achieves the best LPIPS and MUSIQ balance on RealSR (left), runs in just <strong>69.45 ms</strong> at 512&times;512 on an A800 GPU in BF16 (middle), and trains from scratch with <strong>2.8&times; to 3.4&times; fewer pixels</strong> than T2I-based SR methods (right).</em></p>

> :star: **Stay tuned!** Code and pretrained models are currently being prepared for release. If you find **PixVOSR** interesting or useful, please consider starring and watching this repository for upcoming updates.

---

## &#x1F4CC; Quick Links

- [&#x1F4F0; News](#news)
- [&#x1F5D3;&#xFE0F; Release Plan](#release-plan)
- [&#x1F31F; Overview &amp; Highlights](#overview)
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
- [ ] Paper preprint
- [ ] Pretrained weights
- [ ] Inference code
- [ ] Training code

---

<a id="overview"></a>
## &#x1F31F; Overview

<p align="center">
  <img src="assets/overview.png" alt="Overview of the PixVOSR framework" width="100%">
</p>
<p align="center"><em>Overview of the PixVOSR framework. Instead of VAE latent coding, PixVOSR patchifies LQ and noisy HQ RGB images directly in pixel space, injects frozen vision-encoder semantic features via cross-attention, and predicts the clean HQ RGB image directly.</em></p>

---
<a id="results"></a>
## &#x1F4CA; Quantitative Results &amp; User Study

### General SR &amp; Inference Efficiency

Across all five general SR benchmarks (**LSDIR**, **DIV2K-Val**, **RealSR**, **DRealSR**, and **ScreenSR**), PixVOSR consistently ranks **top-two** in both fidelity (`PSNR`, `SSIM`, `LPIPS`, `DISTS`, `VHA+`) and perceptual quality (`MANIQA`, `DeQA`, `VQ-R1`), while achieving the fastest inference speed (**69.45 ms**, `4002.04 GFLOPs` at `512×512` on an A800 GPU in BF16) among all 14 compared methods.

<details>
<summary><strong>Click to expand Table VII (General SR across 5 Benchmarks)</strong></summary>

<p align="center">
  <img src="assets/table_general_sr.png" alt="Table VII: Quantitative comparison across 5 SR benchmarks" width="100%">
</p>
</details>

<details>
<summary><strong>Click to expand Table VIII (Inference Efficiency at 512&times;512 on A800 BF16)</strong></summary>

<p align="center">
  <img src="assets/table_efficiency.png" alt="Table VIII: Measured inference efficiency at 512x512 on A800 BF16" width="68%">
</p>
</details>

### Text &amp; Face Restoration

Without any text-specific or face-specific fine-tuning, losses, or auxiliary priors, pixel-space modeling naturally preserves tiny character strokes and fine facial contours. PixVOSR achieves the lowest character error rate on both **SA-Text-test (56.05%)** and **Real-Text (29.81%)**, outperforming specialized text SR models by at least **9.76** and **13.29** percentage points, and ranks top-two among general SR models across all six metrics on **WebPhoto-Test** and **CelebA-Test**.

<details>
<summary><strong>Click to expand Table X (Text Restoration on SA-Text-test and Real-Text)</strong></summary>

<p align="center">
  <img src="assets/table_text_sr.png" alt="Table X: Text restoration on SA-Text-test and Real-Text" width="68%">
</p>
</details>

<details>
<summary><strong>Click to expand Table XI (Face Restoration on WebPhoto-Test and CelebA-Test)</strong></summary>

<p align="center">
  <img src="assets/table_face_sr.png" alt="Table XI: Face restoration on WebPhoto-Test and CelebA-Test" width="68%">
</p>
</details>

### Blind Human User Study

Across 24 real-world test images (RealSR, ScreenSR, Real-Text, WebPhoto-Test, and LFW-Test) evaluated by 20 participants (480 blind votes total), **PixVOSR** is preferred in **57.50%** of cases, more than doubling the runner-up PiSA-SR (23.75%).

<details>
<summary><strong>Click to expand Blind Human User Study Results</strong></summary>

<p align="center">
  <img src="assets/user_study.png" alt="Blind user study results" width="68%">
</p>
<p align="center"><em>Blind user study across 24 real-world test images (RealSR, ScreenSR, Real-Text, WebPhoto-Test, LFW-Test) evaluated by 20 participants (480 votes total). PixVOSR is preferred in <strong>57.50%</strong> of cases, more than doubling the runner-up PiSA-SR (23.75%).</em></p>
</details>

---

<a id="visual-comparisons"></a>
## &#x1F5BC;&#xFE0F; Visual Comparisons

Click any section below to view qualitative comparisons against representative diffusion SR and task-specific restoration methods.

<details>
<summary><strong>Click to expand Natural Scenes &amp; Fine Structures (Fine Patterns, Flowers, Buildings)</strong></summary>

<p align="center">
  <img src="assets/vis_comp_general.jpg" alt="Qualitative comparison on fine patterns, flowers and stems, and building structures" width="100%">
</p>
<p align="center"><em>Qualitative comparison on (a) fine woven patterns, (b) flowers and stems, and (c) building structures. PixVOSR recovers crisp, high-frequency textures while staying faithful to the input layout.</em></p>
</details>

<details>
<summary><strong>Click to expand Scene Text Restoration (SA-Text-test &amp; Real-Text)</strong></summary>

<p align="center">
  <img src="assets/vis_comp_text.jpg" alt="Qualitative comparison on SA-Text-test and Real-Text" width="100%">
</p>
<p align="center"><em>Text restoration on (a) SA-Text-test and (b) Real-Text. By modeling RGB pixels directly without VAE downsampling, PixVOSR preserves sharp, legible character strokes where latent SR and specialized text models deform letters.</em></p>
</details>

<details>
<summary><strong>Click to expand Face Restoration (WebPhoto-Test)</strong></summary>

<p align="center">
  <img src="assets/vis_comp_face.jpg" alt="Qualitative comparison on WebPhoto-Test face restoration" width="100%">
</p>
<p align="center"><em>Qualitative comparison on WebPhoto-Test. PixVOSR reconstructs clean eye contours and fine hair without face-specific losses or alignment.</em></p>
</details>

<details>
<summary><strong>Click to expand Unaligned Small-Face Restoration (Real-World 512&times;512 Scenes)</strong></summary>

<p align="center">
  <img src="assets/vis_comp_small_faces.jpg" alt="Qualitative comparison on unaligned small faces in real-world 512x512 scenes" width="100%">
</p>
<p align="center"><em>Unaligned small faces in full 512&times;512 real-world scenes under identical whole-image inference. Specialized face models break down on unaligned full scenes and T2I baselines hallucinate facial features, whereas PixVOSR restores sharp, natural small faces in a single pass.</em></p>
</details>

---

<a id="related-works"></a>
## &#x1F517; Related Works from Our Group

- [**VOSR** (CVPR 2026)](https://github.com/cswry/VOSR): *VOSR: A Vision-Only Generative Model for Image Super-Resolution* — our conference foundation introducing vision-only generative SR without pretrained T2I backbones.
- [**PixRestore** (AAAI 2027)](https://github.com/csslc/PixRestore): *PixRestore: Unified Image Restoration via Pixel Diffusion Transformer* — VAE-free pixel-space diffusion transformer for unified multi-task image restoration.
- [**VOVR** (arXiv 2026)](https://github.com/PolyU-VCLab/VOVR): *VOVR: Effective Vision-Only Video Restoration* — native vision-only generative video restoration trained from scratch on visual and motion cues without pretrained T2I/T2V backbones.

---

<a id="citation"></a>
## &#x1F4DA; Citation

If you find PixVOSR, VOSR, PixRestore, or VOVR helpful for your research, please consider citing:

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

```bibtex
@inproceedings{sun2027pixrestore,
  title     = {PixRestore: Unified Image Restoration via Pixel Diffusion Transformer},
  author    = {Sun, Lingchen and Wu, Rongyuan and Kong, Xiangtao and Zhao, Jixin and Yi, Qiaosi and Sun, Yujing and Liu, Shuaizheng and Zhang, Zhengqiang and Zhang, Lei},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
```

```bibtex
@article{sun2026vovr,
  title   = {VOVR: Effective Vision-Only Video Restoration},
  author  = {Sun, Yujing and Wu, Rongyuan and Sun, Lingchen and Liu, Shuaizheng and Zhang, Zhengqiang and Zhang, Lei},
  journal = {arXiv preprint arXiv:2612.37737},
  year    = {2026}
}
```

## &#x1F64F; Acknowledgements

This project builds upon [VOSR](https://github.com/cswry/VOSR), [PixRestore](https://github.com/csslc/PixRestore), [LightningDiT](https://github.com/hustvl/LightningDiT), [JiT](https://github.com/LTH14/JiT), [DINOv2](https://github.com/facebookresearch/dinov2), [DINOv3](https://github.com/facebookresearch/dinov3), and [OMGSR](https://github.com/wuer5/OMGSR). We sincerely thank the authors for their open-source contributions.

<a id="contact"></a>
## &#x1F4EE; Contact

- Lingchen Sun: `ling-chen.sun@connect.polyu.hk`
- Rongyuan Wu: `rong-yuan.wu@connect.polyu.edu.hk`
- Lei Zhang: `cslzhang@comp.polyu.edu.hk`

<a id="license"></a>
## &#x2696;&#xFE0F; License

This project (including the upcoming code and pretrained models) will be released for **academic research and non-commercial use only**. For commercial licensing inquiries, please contact `cslzhang@comp.polyu.edu.hk`.

<details>
<summary>Statistics</summary>

![visitors](https://visitor-badge.laobi.icu/badge?page_id=PolyU-VCLab/PixVOSR)
</details>
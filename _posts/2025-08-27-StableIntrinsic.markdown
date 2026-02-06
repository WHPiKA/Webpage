---
layout: post
title:  "StableIntrinsic: Detail-preserving One-step Diffusion Model for Multi-view Material Estimation"
date:   2025-07-27 22:21:59 +00:00
image: /images/automatrecon.png
categories: research
author: "Pengfei Zhu"
authors: "Xiuchao Wu*, <strong>Pengfei Zhu*</strong>, Jiangjing Lyu, Xinguo Liu, Jie Guo, Yanwen Guo, Weiwei Xu, Chengfei Lyu†"
venue: "arXiv"
arxiv: https://arxiv.org/abs/2508.19789
---
We introduce StableIntrinsic, a one-step diffusion model for multi-view material estimation that can produce high-quality material parameters with low variance. To address the overly-smoothing problem in one-step diffusion, StableIntrinsic applies losses in pixel space, with each loss designed based on the properties of the material. Additionally, StableIntrinsic introduces a Detail Injection Network (DIN) to eliminate the detail loss caused by VAE encoding, while further enhancing the sharpness of material prediction results.
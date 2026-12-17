---
layout: post
title: "TriRender: Scaling Neural Rendering via Reweighted Hierarchical Attention"
date: 2026-12-17 00:00:00 +00:00
image: /images/TriRender.png
image_alt: "TriRender pipeline showing how a triangle mesh is encoded and decoded into a view of a teapot"
image_link_label: pipeline
categories: research
selected: true
author: "Pengfei Zhu"
authors: "<strong>Pengfei Zhu*</strong>, Yifan Liu*, Maode Shi, Jie Guo, Yanwen Guo†, Chao Li†"
venue: "International Conference on Learning Representations (ICLR)"
publication_year: 2027
paper: https://openreview.net/forum?id=OgcFbxj8Ko
---
TriRender groups nearby triangles into clusters and weights attention by the surface area each triangle or cluster represents. This makes rendering less sensitive to uneven mesh tessellation and lets the model handle scenes with up to one million triangles.

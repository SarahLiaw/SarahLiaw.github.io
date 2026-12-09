---
layout: post
title:  "Just Add Noise: Renoise-Denoise is a Universal Primitive for Generative Control"
date:   2026-11-20 00:00:00 +00:00
image: images/renoise-denoise.png
categories: research
highlight: true
authors: "Emile Anand*, <strong>Sarah Liaw*</strong>, Richard Hoffmann, Jan van den Brand, Jacob Abernethy"
bibtex: |
  @misc{anand2026justaddnoiserenoisedenoise,
        title={Just Add Noise: Renoise-Denoise is a Universal Primitive for Generative Control},
        author={Emile Anand and Sarah Liaw and Richard Hoffmann and Jan van den Brand and Jacob Abernethy},
        year={2026},
        eprint={2612.11776},
        archivePrefix={arXiv},
        primaryClass={cs.LG},
        url={https://arxiv.org/abs/2612.11776},
  }
venue: "arXiv preprint"
tldr: "When the condition changes, partially renoise the existing sample and denoise it under the new condition. This training-free procedure works across images, video, language and robots."
paper: https://arxiv.org/abs/2612.11776
blog: https://sarahliaw.github.io/renoise-denoise/
---

Pretrained diffusion and flow models typically generate every sample from noise, even when an existing one already satisfies much of a new condition. In this work, we study generative control, the problem of updating a sample so that it meets a new condition while staying close to the original. We propose a simple training-free procedure that addresses this problem across modalities: partially corrupt the sample, then resume sampling under the new condition with the same pretrained model. Here, the amount of corruption balances accuracy to the new condition against faithfulness to the original sample. We analyze this process with tools from optimal transport and characterize the tradeoff between target accuracy and source faithfulness. We show how nested corruption channels reduce the divergence between source and target distributions, giving an explanation for the role of the noise level. Finally, our experiments, which sweep across image, video, and language generation, and robotic policy steering, show how pretrained generators can reuse existing samples across tasks and modalities, demonstrating the effectiveness of renoise-denoise for generative control.

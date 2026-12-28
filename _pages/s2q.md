---
layout: archive
title: "S2Q: from segmentation to quantification"
permalink: /s2q/
author_profile: true
description: "A free desktop application for single-cell segmentation and quantification."
---

{% include base_path %}

**S2Q** (Segmentation to Quantification) is a free desktop application, developed in our lab, that finds
the cells in microscopy images, lets you correct the masks, measures every cell and plots the results.
It segments with Cellpose-SAM or StarDist, can train and test a model on your own images, and runs on
your own computer, in one window, without programming. In our own work we use it to count cells, measure
per-cell intensities, draw line profiles across confocal images and measure mitochondria.

<div class="s2q-links">
  <a href="https://github.com/zulfiqarahmadkhan/S2Q" class="btn-modern btn-hero-primary">Download S2Q on GitHub →</a>
  <a href="https://huggingface.co/datasets/aftabnadim/S2Q-segmentation-data" class="btn-modern btn-hero-secondary">Example data</a>
  <a href="https://huggingface.co/datasets/aftabnadim/S2Q_video_tutorials" class="btn-modern btn-hero-secondary">Video tutorials</a>
</div>

<figure class="micro-wide">
  <a href="{{ base_path }}/figures/s2q/workflow.jpg"><img src="{{ base_path }}/figures/s2q/workflow.jpg" alt="The S2Q workflow: a microscopy image is segmented, the masks are corrected, every cell is measured and the values are plotted"></a>
  <figcaption>The S2Q workflow: segment, correct, measure and plot. Corrected masks can be used to train a custom model.</figcaption>
</figure>

## The manuscript

<div class="s2q-paper">
  <p><strong>S2Q: A desktop application for single cell segmentation and quantification</strong><br>
  Khan ZA, Yabrag A, Khan Z, Nadeem A<br>
  <em>Manuscript, 2026</em></p>
</div>

The manuscript describes the application and tests it on our own imaging data:

- **Segment and measure.** Cellpose-SAM, four pretrained StarDist models or a model trained in S2Q, on a
  folder of images or on wells picked from an experiment spreadsheet. Cells can be segmented on one channel
  and measured on another, and every run's settings are saved with the results.
- **Correct the masks.** A full editor with pencil, eraser, magic wand, grow and shrink, and AI-assisted
  addition of missed cells: draw a box and Cellpose-SAM outlines the cells inside it. The editor opens ND2,
  LIF, CZI, LSM, OME-TIFF and OME-Zarr files, including time series and Z-stacks.
- **Train your own model.** A StarDist model trained in S2Q on phase-contrast RAW 264.7 macrophages
  reached an F1 score of 0.94 and an average precision of 0.88 (IoU 0.5) on 30 held-out images, against
  0.39 and 0.24 for the pretrained fluorescence model.
- **Speed.** On a GPU, Cellpose-SAM segments a 2048 × 2048 image in 4.6 s instead of 70 s on the CPU,
  a 15-fold speed-up, and the CPU and GPU masks agree.
- **A biological test case.** S2Q measured TMRM, a dye for mitochondrial membrane potential, in about 4,100
  DLD1 cells. The signal was lower after *Bacillus cereus* 75/95 supernatant than in the control, but not
  after Δ*nheBC* supernatant (one imaged field per condition). See the images in our [microscopy gallery]({{ base_path }}/microscopy/).
- **Plots and statistics.** The companion S2QPlotting draws 126 chart types from S2Q's tables or any CSV
  or Excel file, picks a suitable statistical test and says why.

## See it in action

<figure class="micro-wide">
  <a href="{{ base_path }}/figures/s2q/ai_correction.gif"><img src="{{ base_path }}/figures/s2q/ai_correction.gif" alt="In the S2Q editor, six nuclei are deleted from the mask, then boxes are drawn around them and Cellpose-SAM adds them back" loading="lazy"></a>
  <figcaption>AI-assisted correction: deleted nuclei are added back by drawing a box around them.</figcaption>
</figure>

<figure class="micro-wide">
  <a href="{{ base_path }}/figures/s2q/line_profile.gif"><img src="{{ base_path }}/figures/s2q/line_profile.gif" alt="A line drawn across a three-channel confocal image and the intensity of each channel along it" loading="lazy"></a>
  <figcaption>Intensity of each channel along a line drawn across a confocal image.</figcaption>
</figure>

<figure class="micro-wide">
  <a href="{{ base_path }}/figures/s2q/custom_vs_pretrained.jpg"><img src="{{ base_path }}/figures/s2q/custom_vs_pretrained.jpg" alt="Reference masks, the model trained in S2Q and the pretrained StarDist model on two test images of macrophages" loading="lazy"></a>
  <figcaption>Reference masks, the model trained in S2Q and the pretrained StarDist model on macrophage test images.</figcaption>
</figure>

<p class="micro-credit">
S2Q is released under the BSD 3-Clause licence. Figures and data: © 2026 Aftab Nadeem,
<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>. If you use S2Q, its data or its
tutorials, please cite the S2Q paper.
</p>

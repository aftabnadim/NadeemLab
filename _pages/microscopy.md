---
layout: archive
title: "Microscopy"
permalink: /microscopy/
author_profile: true
description: "Images from our recent papers and from our segmentation project."
---

{% include base_path %}

Imaging is at the centre of how we study bacterial toxins: we watch what they do to host cell membranes,
mitochondria and nuclei, and then measure it cell by cell. The images below come from our recent papers and from
our segmentation project. Click any image to see it larger.

## From our recent papers

Organoids, tumour spheroids, bacterial vesicles and amoebae from papers of the last few years. Each title opens the
page about the paper, with full captions and credits.

<div class="micro-gallery">
  <figure>
    <a href="{{ base_path }}/figures/publications/card-hap.jpg"><img src="{{ base_path }}/figures/publications/card-hap.jpg" alt="Intestinal organoid with red bacterial vesicles" loading="lazy"></a>
    <figcaption><a class="micro-paper" href="{{ base_path }}/publications/hapa-omv-epithelial-junctions/">Intestinal organoid with <em>V. cholerae</em> vesicles (red)</a>. Cropped from Baryalai et al. 2025, <a class="micro-paper" href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/publications/card-tmrm.jpg"><img src="{{ base_path }}/figures/publications/card-tmrm.jpg" alt="Uninfected intestinal organoid with red mitochondria and blue nuclei" loading="lazy"></a>
    <figcaption><a class="micro-paper" href="{{ base_path }}/publications/nheabc-mitochondria-wound-infection/">Intestinal organoid, uninfected, with active mitochondria (red)</a>. Cropped from Ullah et al. 2026, <a class="micro-paper" href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/publications/card-spheroid.jpg"><img src="{{ base_path }}/figures/publications/card-spheroid.jpg" alt="Tumour spheroid glowing red" loading="lazy"></a>
    <figcaption><a class="micro-paper" href="{{ base_path }}/publications/bacterial-protein-oleate-complexes-ferroptosis/">Untreated tumour spheroid with active mitochondria (red)</a>. Cropped from Ullah et al. 2026, <a class="micro-paper" href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/publications/card-cly.jpg"><img src="{{ base_path }}/figures/publications/card-cly.jpg" alt="Red vesicles in green lysosomes" loading="lazy"></a>
    <figcaption><a class="micro-paper" href="{{ base_path }}/publications/clya-vesicles-epigenetic-modulation/">Bacterial vesicles (red) in lysosomes (green) of a colon cancer cell</a>. Cropped from Toh et al. 2025, <a class="micro-paper" href="https://creativecommons.org/licenses/by-nc/4.0/">CC BY-NC 4.0</a>.</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/publications/card-bau.jpg"><img src="{{ base_path }}/figures/publications/card-bau.jpg" alt="Green bacteria inside a red amoeba" loading="lazy"></a>
    <figcaption><a class="micro-paper" href="{{ base_path }}/publications/acinetobacter-colony-phase-variation/"><em>A. baumannii</em> (green) inside an amoeba (actin, red)</a>. Cropped from Mushtaq, Nadeem et al. 2024, <a class="micro-paper" href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/publications/card-aca.jpg"><img src="{{ base_path }}/figures/publications/card-aca.jpg" alt="Amoeba cysts outlined in magenta" loading="lazy"></a>
    <figcaption><a class="micro-paper" href="{{ base_path }}/publications/acanthamoeba-pore-forming-toxins/">Cysts of the amoeba <em>A. castellanii</em> with <em>R. eutropha</em></a>. Cropped from Yabrag et al. 2025, <a class="micro-paper" href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/publications/card-mkasem.jpg"><img src="{{ base_path }}/figures/publications/card-mkasem.jpg" alt="Red blood cell covered in tubules" loading="lazy"></a>
    <figcaption><a class="micro-paper" href="{{ base_path }}/publications/maka-membrane-tubulation-mechanism/">Red blood cell covered in MakA tubules</a>. Cropped from Nadeem et al., <em>eLife</em> 2022, <a class="micro-paper" href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/publications/card-nhe.jpg"><img src="{{ base_path }}/figures/publications/card-nhe.jpg" alt="Cells with rounded green mitochondria" loading="lazy"></a>
    <figcaption><a class="micro-paper" href="{{ base_path }}/publications/nheabc-mitochondria-wound-infection/">Mitochondria (green) rounded by the NheABC toxin</a>. Cropped from Ullah et al. 2026, <a class="micro-paper" href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</figcaption>
  </figure>
</div>

<figure class="micro-wide">
  <a href="{{ base_path }}/figures/publications/bev-em.jpg"><img src="{{ base_path }}/figures/publications/bev-em.jpg" alt="Electron micrographs of bacterial vesicles attached to thin cell extensions" loading="lazy"></a>
  <figcaption><a href="{{ base_path }}/publications/extracellular-vesicles-filopodial-surfing/">Bacterial extracellular vesicles (BEVs) on the thin extensions of a host cell</a>, seen by electron microscopy. Scale bars, 0.5 µm. Fig. 3 of Rehman et al. 2025, unchanged, <a href="https://creativecommons.org/licenses/by-nc-nd/4.0/">CC BY-NC-ND 4.0</a>.</figcaption>
</figure>

## From our segmentation project

In this project we built [S2Q]({{ base_path }}/s2q/), a desktop application that finds every cell in a
microscopy image, lets us correct the masks and measures each cell. Outlines drawn on an image are
segmentation masks made in S2Q.

### Mitochondrial membrane potential after *Bacillus cereus* toxin exposure

DLD1 colorectal cancer cells stained with TMRM (red), which accumulates in mitochondria with an intact
membrane potential, and Hoechst 33342 (blue, nuclei). In these fields, the TMRM signal is lower after
exposure to supernatant of *B. cereus* strain 75/95 than in the control, but not after supernatant of the
Δ*nheBC* mutant, which lacks the NheB and NheC components of the Nhe enterotoxin. One field was imaged per
condition. Spark Cyto (Tecan), 10×; central crops of each field.

<div class="micro-gallery">
  <figure>
    <a href="{{ base_path }}/figures/microscopy/tmrm_control.jpg"><img src="{{ base_path }}/figures/microscopy/tmrm_control.jpg" alt="DLD1 cells, untreated control, TMRM red and Hoechst blue" loading="lazy"></a>
    <figcaption>Control</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/microscopy/tmrm_7595.jpg"><img src="{{ base_path }}/figures/microscopy/tmrm_7595.jpg" alt="DLD1 cells treated with B. cereus 75/95 supernatant, with little TMRM signal" loading="lazy"></a>
    <figcaption><em>B. cereus</em> 75/95 supernatant</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/microscopy/tmrm_dnhe.jpg"><img src="{{ base_path }}/figures/microscopy/tmrm_dnhe.jpg" alt="DLD1 cells treated with 75/95 delta-nheBC supernatant, TMRM signal preserved" loading="lazy"></a>
    <figcaption>75/95 Δ<em>nheBC</em> supernatant</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/microscopy/tmrm_control_outlines.jpg"><img src="{{ base_path }}/figures/microscopy/tmrm_control_outlines.jpg" alt="Control field with corrected S2Q cell outlines" loading="lazy"></a>
    <figcaption>Control field with the corrected S2Q masks (nuclei, grown by 10 pixels) used to measure TMRM per cell</figcaption>
  </figure>
</div>

### Confocal imaging of DLD1 cells

Confocal images of DLD1 cells (Leica SP8, 63×/1.40 oil). The straight yellow line in the second image
marks an intensity profile drawn across the cells in the S2Q editor.

<div class="micro-gallery">
  <figure>
    <a href="{{ base_path }}/figures/microscopy/confocal_composite.jpg"><img src="{{ base_path }}/figures/microscopy/confocal_composite.jpg" alt="Three-channel confocal composite of DLD1 cells: DAPI blue, galectin-3 green, NKCC1 magenta" loading="lazy"></a>
    <figcaption>Nuclei (DAPI, blue), galectin-3 (green) and NKCC1 (magenta)</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/microscopy/confocal_outlines.jpg"><img src="{{ base_path }}/figures/microscopy/confocal_outlines.jpg" alt="The same field with 52 cell outlines and a line profile" loading="lazy"></a>
    <figcaption>The same field with a 52-cell mask and a line profile</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/microscopy/dld1_nuclei.jpg"><img src="{{ base_path }}/figures/microscopy/dld1_nuclei.jpg" alt="DLD1 confocal tile with 117 nuclear outlines" loading="lazy"></a>
    <figcaption>117 nuclei segmented in one confocal tile</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/microscopy/tmrm_nuclear_merge.jpg"><img src="{{ base_path }}/figures/microscopy/tmrm_nuclear_merge.jpg" alt="Mitochondria (TMRM, red) and nuclei (blue) with nuclear outlines" loading="lazy"></a>
    <figcaption>Mitochondria (TMRM, red) and nuclei; one nuclear mask measured on several channels</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/microscopy/hoechst_confocal.jpg"><img src="{{ base_path }}/figures/microscopy/hoechst_confocal.jpg" alt="Hoechst-stained nuclei, confocal" loading="lazy"></a>
    <figcaption>Hoechst-stained nuclei</figcaption>
  </figure>
</div>

### Segmenting macrophages in phase contrast

RAW 264.7 macrophages imaged in phase contrast (Spark Cyto, Tecan). Pretrained models made for fluorescent
nuclei miss these cells, so we trained a custom StarDist model in S2Q and tested it on 30 images it had not
seen.

<div class="micro-gallery">
  <figure>
    <a href="{{ base_path }}/figures/microscopy/raw_ref_pred.jpg"><img src="{{ base_path }}/figures/microscopy/raw_ref_pred.jpg" alt="RAW 264.7 macrophages with reference masks in green and model predictions in magenta" loading="lazy"></a>
    <figcaption>Reference masks (green) against the model trained in S2Q (magenta)</figcaption>
  </figure>
  <figure>
    <a href="{{ base_path }}/figures/microscopy/raw_trained.jpg"><img src="{{ base_path }}/figures/microscopy/raw_trained.jpg" alt="The most crowded test image with outlines from the trained model" loading="lazy"></a>
    <figcaption>The most crowded test image, outlined by the trained model</figcaption>
  </figure>
</div>

<p class="micro-credit">
Images from the segmentation project: <a href="https://huggingface.co/datasets/aftabnadim/S2Q-segmentation-data">S2Q segmentation dataset</a>,
© 2026 Aftab Nadeem, licensed under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.
The TMRM images are cropped from the full fields. From Khan ZA, Yabrag A, Khan Z, Nadeem A. <em>S2Q: A desktop
application for single cell segmentation and quantification</em> (manuscript, 2026).
</p>

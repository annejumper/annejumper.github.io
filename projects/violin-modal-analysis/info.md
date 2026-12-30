---
title: "Violin Modal Analysis"
summary: "Building experimental modal analysis tools for ObieApp over the summer, then validating the method in the fall on aluminum reference plates with a UR3e robot arm, incremental circle fitting and COMSOL, bringing most measured modes to within 8% of prediction."
categories: ["Acoustics", "Research"]
tools: ["Impact testing", "Accelerometer (PCB 352A21)", "FRF / coherence", "Circle fitting", "COMSOL", "UR3e robot arm", "Python", "JavaScript / PyScript", "Plotly"]
course: "Summer Research Intern, Center for Engineering Education and Outreach (CEEO), Tufts; continued as independent research (ME 94) in the fall"
date: "Summer–Fall 2026"
sortDate: "2026-12"
team: "Individual · mentored by Prof. Chris Rogers (CEEO), working alongside Luca Lodewick (guitar bracing research using modal analysis)"
role: "Summer research intern"
featured: 0
hero: "./hero.jpg"
heroAlt: "A violin on the test stand with the tap-point grid projected onto its top"
gallery:
  - src: "./media/violin-on-stand.jpg"
    caption: "Violin mounted on the test stand with the impact hammer"
    group: "Measurements"
  - src: "./media/violin-tap-points.jpg"
    caption: "Tap-point grid marked on a violin top for impact testing"
    group: "Measurements"
  - src: "./media/cantilever-setup.png"
    caption: "Cantilevered aluminum reference plate with accelerometer"
    group: "Validation"
  - src: "./media/projected-stencil.png"
    caption: "Projected stencil: tap points shown on the instrument, advancing as hits are recorded"
    group: "ObieApp tools"
  - src: "./media/stencil-builder.png"
    caption: "Stencil Builder: a scalable node grid with physical coordinates"
    group: "ObieApp tools"
  - src: "./media/projector-setup.png"
    caption: "Test station with projector"
    group: "ObieApp tools"
  - src: "./media/contour-view.png"
    caption: "Contour view of an interpolated mode shape"
    group: "ObieApp tools"
  - src: "./media/frf-view.png"
    caption: "FRF view with averaging and peak finding"
    group: "ObieApp tools"
  - src: "./media/circle-fit.png"
    caption: "Circle Fit tool: modal parameters from Nyquist circles"
    group: "ObieApp tools"
  - src: "./media/violin-frf.png"
    caption: "Impact FRF and coherence on the violin"
    group: "ObieApp tools"
  - src: "./media/poster.png"
    caption: "My ME 94 poster: Experimental Modal Analysis of Reference Plates (full PDF under Documents)"
    group: "Fall: reference plates"
  - src: "./media/robot-station.jpg"
    caption: "Test station: the UR3e arm carries the impact hammer to each grid point"
    group: "Fall: reference plates"
  - src: "./media/hammer-rig-cad-1.png"
    caption: "The hammer rig Leia Hannes and I designed to mount the impact hammer on the arm (CAD)"
    group: "Fall: reference plates"
  - src: "./media/hammer-rig-cad-2.png"
    caption: "Hammer rig, second view (CAD)"
    group: "Fall: reference plates"
  - src: "./media/poster-setup.png"
    caption: "Three ways of supporting the plate: hung on rubber bands, resting on corner screws, and 15 mm clamped in a vise"
    group: "Fall: reference plates"
  - src: "./media/poster-violin-modes.png"
    caption: "First six modes of a free violin top plate (Rayleigh–Ritz model, flat spruce); ★ marks the tap-tone modes luthiers tune"
    group: "Fall: reference plates"
videos:
  - title: "Violin Modal Analysis (overview)"
    youtube: "https://youtu.be/c034S9YDnG0"
    description: "My summer research, explained."
  - title: "Fall: automated data collection (timelapse)"
    file: "media/videos/robot-timelapse.mp4"
    poster: "./media/videos/robot-timelapse.jpg"
    youtube: ""
    description: "The UR3e arm working through the grid on a reference plate, probing each point's height and then striking it with the impact hammer."
  - title: "Fall: hammer rig close-up"
    file: "media/videos/hammer-rig.mp4"
    poster: "./media/videos/hammer-rig.jpg"
    youtube: ""
    description: "The hammer rig striking the clamped plate, then the hits coming in live in ObieApp."
  - title: "Mode animation exported from ObieApp"
    file: "media/videos/mode-animation.mp4"
    poster: "./media/videos/mode-animation.jpg"
    youtube: ""  # paste a YouTube URL here to switch to a YouTube embed
  - title: "Operating shape on the violin's lower bout"
    file: "media/videos/violin-mode.mp4"
    poster: "./media/videos/violin-mode.jpg"
    youtube: ""  # paste a YouTube URL here to switch to a YouTube embed
documents:
  - title: "Poster: Experimental Modal Analysis of Reference Plates"
    file: "docs/poster.pdf"
links:
  - label: "ObieApp on GitHub"
    url: "https://github.com/chrisbuerginrogers/ObieApp"
  - label: "UR3e impact testing code"
    url: "https://github.com/annejumper/UR-Impact-Testing"
  - label: "Incremental circle fit code"
    url: "https://github.com/annejumper/IncrementalCircleFit"
source: ""
guessed: ["summary", "writeup"]  # fields Claude drafted — remove once confirmed
---

This summer I worked as a research intern at the Tufts Center for Engineering Education and Outreach on **ObieApp**, an in-house tool for measuring and visualizing how violins vibrate. Violin plates are tuned by how they vibrate, and modal analysis (tapping a plate at a grid of points and measuring its frequency response) shows which frequencies the plate resonates at and what shape it moves in at each one. My work was building features that make those measurements easier to collect and analyze, and checking whether the results can be trusted.

## Summer: what I built

- **Stencil Builder.** A tool for laying out the grid of tap points: a node grid you can scale, stretch, rotate and drag, with each node's physical position saved in millimeters. The stencil is **projected onto the instrument**, highlighting the next point to tap and advancing automatically as each hit is recorded.
- **Acquisition and mode shapes.** I connected stencils to data acquisition (so every measurement carries its physical coordinates) and refactored the mode-shape viewer to read saved runs instead of duplicating acquisition. I also added a contour view, an orientation cube, animated mode export, and an FRF view with averaging and a peak finder.
- **Circle Fit tool.** A new tool that extracts modal parameters from a measured frequency response. It fits a circle to each resonance in the Nyquist plane (Kåsa least-squares), takes the natural frequency at the maximum sweep rate, and computes the loss factor and modal constant, with residual compensation and 82 passing unit tests. I've tested it on the cantilevered reference plates. Validating those measurements is still an open problem (see below).
- **Measurements** on a violin top (a 4 × 4 grid on the lower bout), a free aluminum plate, a carbon-fiber strip, a spruce plate, and a cantilevered aluminum plate, with an accelerometer and impact hammer through IEPE signal conditioners.

## Summer: validating the data

The most important question was whether the measurements are right. I built COMSOL models of the reference plates and, for the cantilevered aluminum plate (1 mm thick, 135 × 150 mm free span), also calculated the first modes by hand using the Ritz method.

| Mode | Calculated (Hz) | COMSOL (Hz) | Measured (Hz) |
|---|---|---|---|
| 1st bending | 47.0 | 46.8 | 29 |
| 1st torsion | 109.5 | 104.5 | 68 |
| 2nd bending | 287.5 | 276.1 | 177 |
| Mixed | 338.9 | 318.5 | 226 |
| 2nd torsion | 413.5 | 391.9 | 265 |
| 3rd bending | 727.1 | 654.5 | 452 |

The calculation and COMSOL agree closely, and the measured **mode shapes match and come in the right order**, but every measured frequency is about **0.62× the prediction**. Moving the accelerometer between three positions didn't change the results, and striking more lightly and consistently improved coherence. Candidate causes I identified include the clamp's boundary compliance, a fixed 0.3 s acquisition window that truncates the lightly damped ring-down, and undetected double hits. Resolving this offset motivated the Circle Fit tool and automated, repeatable impact testing with a robot arm, which became my fall project (below).

**COMSOL vs. measured mode shapes.** Each pair shows the same mode, with COMSOL on the left and my ObieApp measurement on the right:

![1st bending: COMSOL (left) vs. measured with ObieApp (right)](./media/compare-1st-bending.png)

![1st torsion: COMSOL (left) vs. measured with ObieApp (right)](./media/compare-1st-torsion.png)

![2nd bending: COMSOL (left) vs. measured with ObieApp (right)](./media/compare-2nd-bending.png)

![Mixed mode: COMSOL (left) vs. measured with ObieApp (right)](./media/compare-mixed.png)

![2nd torsion: COMSOL (left) vs. measured with ObieApp (right)](./media/compare-2nd-torsion.png)

![3rd bending: COMSOL (left) vs. measured with ObieApp (right)](./media/compare-3rd-bending.png)


## Other summer challenges

- **Coherence on the violin** dropped at anti-resonances and above ~4 kHz. I traced it to low signal-to-noise at anti-resonances, hammer-tip roll-off and room noise.
- **Software reliability.** The original mode-shape workflow froze after the third node. Moving all acquisition into one module fixed it structurally. The projected stencil ran one node ahead until I synced it to the recorded hit count in each file's metadata.
- **Fixtures.** The hammer rig blocked the projector, so I tested projector mounts, including a mirror setup, and designed small 3D-printed holders for the test station.

I also made two small browser tools for quick audio checks: a live [frequency detector](https://github.com/annejumper/FrequencyDetector) and a [spectrogram viewer](https://github.com/annejumper/spectogram).

## Fall (ME 94): validating the method on reference plates

In the fall, I continued the project as independent research (ME 94) with Luca Lodewick and Chris Rogers, and presented it as a poster. A violin's voice depends on how its spruce top and maple back plates vibrate, and luthiers tune plates by tapping and listening, a skill that is hard to put into numbers. Before trusting our pipeline (hardware, robot and fitting software) on violin plates, we validated it on something we can predict: a 150 × 150 mm aluminum plate, measured at 0.75–0.80 mm thick (0.77 mm nominal, not the 1 mm I had modeled over the summer).

**Three supports.** I tested the plate hung on two rubber bands, resting on four corner screws, and with 15 mm of one edge clamped in a vise, each on a 15 mm grid with 2–5 hits averaged per point, and compared every measurement to COMSOL and to analytical plate solutions. COMSOL and the analytical results agreed within 0.3% for every setup.

**Automated testing with a UR3e arm.** The arm carries the impact hammer, in a rig Leia Hannes and I designed, to each grid point. It probes the plate's height first, then strikes from 0.5 mm above the surface, so the location, angle and force repeat from hit to hit. A plate takes 49–81 points (whatever fits the open area) and about 45 minutes at 72 points × 5 hits. The timelapse and hammer rig videos below show it running.

![The UR3e arm and its workflow: save corners, plan grid, probe heights, hit and log](./media/poster-robot.png)

**Incremental circle fitting.** Near a resonance, the receptance traces a circle in the Nyquist plane: the fastest sweep gives the natural frequency, the spacing of the points gives the damping, and the diameter gives the modal constant. After fitting a mode at every point, the fitted mode is subtracted from every FRF before the next peak is fit, so neighboring modes don't bias each other.

![Incremental circle fitting: pick a peak, circle-fit every point, subtract the mode from all FRFs, and read off frequency, damping and shape](./media/poster-circle-fit.png)

### Results

**Free supports.** On rubber bands, every mode above 290 Hz landed within 3% of COMSOL. The two lowest bending modes were off by −7% and +15%, because the bands' own resonances couple with the plate's lowest modes. The corner screws act like pinned corners: only 2 of the 12 free-plate modes survived.

![Rubber bands vs. screws: measured spectra with COMSOL and analytical modes marked](./media/poster-free-supports.png)

**Clamped plate.** Every mode above 540 Hz was within 3%, while 5 of the 6 modes below 510 Hz ran 5–10% low, because the clamp is not perfectly rigid.

![Clamped plate: measured spectrum with COMSOL and analytical modes marked](./media/poster-clamped.png)

The measured and simulated mode shapes match; only the frequencies shift. Other, smaller sources of error are the accelerometer's mass (about 0.6 g), the plate's uneven thickness, clipped recordings and the 0.2–0.5 Hz frequency resolution.

![Measured (top) and COMSOL (bottom) mode shapes on the free and clamped plate](./media/poster-mode-shapes.png)

Over the summer, every measured frequency came in at about 0.62× the prediction. With the correct thickness, the robot's repeatable strikes and circle fitting, I found 14 of the clamped plate's first 15 COMSOL modes, and all but one are within 8% of the prediction. The one I missed is a torsional mode.

**All 15 clamped-plate modes.** In each clip, my ObieApp measurement (from the robot's roving-hammer FRFs) is on the left and the COMSOL eigenmode is on the right. The COMSOL animations come from the earlier 1.0 mm model; the shapes are the same, and the frequencies below are from the 0.77 mm model.

<div class="mode-grid">
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-01.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 1: measured and COMSOL mode shapes"></video><figcaption>Mode 1: measured 34 Hz vs. COMSOL 36.04 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-02.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 2: measured and COMSOL mode shapes"></video><figcaption>Mode 2: measured 74 Hz vs. COMSOL 80.5 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-03.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 3: measured and COMSOL mode shapes"></video><figcaption>Mode 3: measured 196 Hz vs. COMSOL 212.79 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-04.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 4: measured and COMSOL mode shapes"></video><figcaption>Mode 4: measured 247 Hz vs. COMSOL 245.44 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-05.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 5: measured and COMSOL mode shapes"></video><figcaption>Mode 5: measured 283 Hz vs. COMSOL 302.05 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-06.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 6: measured and COMSOL mode shapes"></video><figcaption>Mode 6: measured 483 Hz vs. COMSOL 504.54 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-07.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 7: measured and COMSOL mode shapes"></video><figcaption>Mode 7: measured 559 Hz vs. COMSOL 549.25 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-08.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 8: measured and COMSOL mode shapes"></video><figcaption>Mode 8: measured 589 Hz vs. COMSOL 634.6 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-09.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 9: measured and COMSOL mode shapes"></video><figcaption>Mode 9: COMSOL 709.4 Hz (torsional mode not found in the measurements)</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-10.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 10: measured and COMSOL mode shapes"></video><figcaption>Mode 10: measured 833 Hz vs. COMSOL 834.71 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-11.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 11: measured and COMSOL mode shapes"></video><figcaption>Mode 11: measured 869 Hz vs. COMSOL 934.46 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-12.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 12: measured and COMSOL mode shapes"></video><figcaption>Mode 12: measured 1061 Hz vs. COMSOL 1042.6 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-13.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 13: measured and COMSOL mode shapes"></video><figcaption>Mode 13: measured 1165 Hz vs. COMSOL 1243.9 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-14.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 14: measured and COMSOL mode shapes"></video><figcaption>Mode 14: measured 1295 Hz vs. COMSOL 1290 Hz</figcaption></figure>
<figure><video class="loop" src="/files/violin-modal-analysis/videos/ref-mode-15.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Mode 15: measured and COMSOL mode shapes"></video><figcaption>Mode 15: measured 1456 Hz vs. COMSOL 1317.4 Hz</figcaption></figure>
</div>

| Mode | Measured (Hz) | COMSOL (Hz) | Difference |
|---|---|---|---|
| 1 | 34 | 36.04 | −6% |
| 2 | 74 | 80.5 | −8% |
| 3 | 196 | 212.79 | −8% |
| 4 | 247 | 245.44 | +1% |
| 5 | 283 | 302.05 | −6% |
| 6 | 483 | 504.54 | −4% |
| 7 | 559 | 549.25 | +2% |
| 8 | 589 | 634.6 | −7% |
| 9 | — | 709.4 | not found |
| 10 | 833 | 834.71 | −0% |
| 11 | 869 | 934.46 | −7% |
| 12 | 1061 | 1042.6 | +2% |
| 13 | 1165 | 1243.9 | −6% |
| 14 | 1295 | 1290 | +0% |
| 15 | 1456 | 1317.4 | +11% |

### Next: my senior thesis

Luthiers voice plates by thinning them. For uniform thinning, thin-plate theory predicts ω ∝ h. Thinning one spot changes stiffness (∝ h³) and mass (∝ h) differently: removing wood where the plate bends most cuts stiffness, so the frequency falls, but where it moves a lot and barely bends, it mainly removes mass, so the frequency can even rise. My [senior thesis](../senior-thesis-violin-plates/) tests whether that holds on real, braced violin plates.

![Future work: vary thickness, map where the plate moves most with a magnet sweep, then scrape there and compare predicted and measured frequency shifts](./media/poster-future-work.png)

Thanks to Leia Hannes and Hannah Loly for their work on the impact-testing code, and to the Music Engineering Department and the Tufts CEEO.

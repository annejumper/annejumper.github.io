---
title: "Laser-Cut Mandolin (M-anne-dolin)"
summary: "A fully acoustic, 8-string A-style mandolin built from stacked laser-cut birch layers, with a neck-to-body joint designed to carry the strings' bending load and 3D-printed PETG bridge and nut."
categories: ["Acoustics", "Design", "Fabrication", "CAD"]
tools: ["Onshape", "Laser cutting (birch)", "3D printing (PETG)", "Audacity"]
course: "Introduction to Music Engineering (ME/MUS 62)"
date: "Fall 2026"
sortDate: "2026-12"
team: "Team of 2 (with Nicole Friedman)"
role: ""
featured: 0
hero: "./hero.jpg"
heroAlt: "The finished laser-cut birch mandolin from above, with two f-holes, a black bridge, a chrome tailpiece and eight strings"
gallery:
  - src: "./media/side-layers.jpg"
    caption: "Side view: the body's stacked horizontal birch layers, and the angled headstock"
    group: "Finished instrument"
  - src: "./media/front.jpg"
    caption: "Front view with the standard mandolin tailpiece and tuners"
    group: "Finished instrument"
  - src: "./media/front-low.jpg"
    caption: "Low front view: the 3D-printed PETG bridge and the layered body"
    group: "Finished instrument"
  - src: "./media/cad-full.png"
    caption: "Onshape model, full view"
    group: "CAD"
  - src: "./media/cad-section.png"
    caption: "Section view: the neck runs into a slot in the body"
    group: "CAD"
  - src: "./media/cad-bracing.png"
    caption: "Bottom view with the back plate removed to show the bracing pattern"
    group: "CAD"
  - src: "./media/progress/neck-taped.jpg"
    caption: "Neck and fingerboard layers laser cut and taped together to check the final shape"
    group: "Build"
  - src: "./media/progress/body-taped.jpg"
    caption: "Body, neck and fingerboard laser cut and taped to check the final shape"
    group: "Build"
  - src: "./media/progress/sanding.jpg"
    caption: "Sanding in progress, with the laser-cut headstock and the braced back plate"
    group: "Build"
  - src: "./media/progress/assembled.jpg"
    caption: "After full assembly and sanding"
    group: "Build"
  - src: "./media/progress/tailpiece.jpg"
    caption: "Tailpiece and tuners on, before the bridge and nut"
    group: "Build"
  - src: "./media/progress/bridge-nut.jpg"
    caption: "Bridge, nut and tailpiece attached, before stringing"
    group: "Build"
audio:
  - title: "Simple Gifts"
    file: "media/audio/simple-gifts.mp3"
    description: "Our song recording for the class's Sound Museum exhibit."
  - title: "Open G string (G3)"
    file: "media/audio/g3-string.mp3"
    description: "196 Hz"
  - title: "Open D string (D4)"
    file: "media/audio/d4-string.mp3"
    description: "294 Hz"
  - title: "Open A string (A4)"
    file: "media/audio/a4-string.mp3"
    description: "440 Hz; the final recording analyzed below"
videos: []
documents: []
links:
  - label: "CAD model (Onshape)"
    url: "https://cad.onshape.com/documents/cbb7760b5441643e9f444472/w/6d5f05bae69f94c74f26e6c4/e/80b52cc04fc1f2c0b4e92ce2"
source: ""
guessed: ["summary", "writeup"]  # fields Claude drafted — remove once confirmed
---
For the final project in Introduction to Music Engineering, Nicole Friedman and I designed and built a mandolin. The mandolin is a plucked instrument in the lute family, invented in the 1600s. It has 8 strings in four pairs, tuned G3, D4, A4 and E5, the same notes as a violin's strings. Ours is fully acoustic: the sound comes only from the strings and the wooden body, so the recordings below show how well it resonates.

## Design

The whole instrument is laser-cut birch, cut in layers and glued together, with standard mandolin hardware (tuners and tailpiece):

- **Body:** horizontal layers stacked into the teardrop shape, with a braced back plate and two f-holes in the top.
- **Neck:** vertical layers that slot into the body.
- **Headstock:** horizontal layers, angled back from the neck.
- **Bridge and nut:** 3D printed in PETG.

The main design challenge was the **joint between the neck and the body**. Eight strings under tension pull the headstock toward the bridge and try to bend the neck up off the body, and that bending moment is largest right at the joint. Cutting the neck in vertical layers means each sheet runs the full length of the neck and extends into a slot in the body, so the string tension bends each sheet in its own plane instead of pulling apart the glue lines between layers. The finished neck and bracing held the full string tension, and the tuners kept the strings at pitch with very little slipping.

We left the instrument **fretless**. Fret positions have to be precise for the instrument to play in tune, and we had already spent a lot of time on fabrication. A fretless neck also lets you play slide notes.

## Sound

We compared two recordings of the open A string (A4, 440 Hz): one from partway through the build and the final instrument.

![In-progress A4: spectrogram and waveform (left) and spectrum (right). Few overtones, and a short decay.](./media/a4-in-progress.png)

![Final A4: spectrogram and waveform (left) and spectrum (right). Many more upper harmonics, a louder attack and a longer decay.](./media/a4-final.png)

- **In progress:** a warm, soft, mellow note with a short decay and little resonance. The spectrum has only a few overtones, and its peaks fall a few cents below 440 and 880 Hz, which matches the note sounding slightly flat.
- **Final:** a brighter note with a sharp, metallic attack and a longer decay that gives a warm, resonant tone. The spectrogram and spectrum show many more upper harmonics, likely partly from a larger pluck, which takes more high frequencies to make. The final note is louder throughout, especially in the attack, though the two envelopes have a similar shape.
- In both recordings the second harmonic (880 Hz) is louder than the fundamental.

The recordings on this page are normalized in volume but otherwise unedited.

## Next time

I'd add frets. Placing them would let us work through the physics of nodes and antinodes and compare the calculated fret positions with where the notes actually fall. I'd also like to try better tonewoods, for example carving a curved spruce top plate, to see how much more resonant the body could be.

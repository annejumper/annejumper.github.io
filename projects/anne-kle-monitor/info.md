---
title: "Anne-kle Monitor: Gait Identifier, Step Counter & Campus Navigator"
summary: "An ankle-worn IMU wearable, built up over three assignments: it classifies standing, walking, running and biking with decision trees, counts steps with an on-board 1D CNN (5.8% error on unseen trials), and finally guides you across campus with no GPS, using a behavior-cloned navigator improved with DAgger (94% of instructions on time)."
categories: ["Controls", "Robotics & Electronics"]
tools: ["Arduino UNO Q", "MPU-6050 IMU", "Python", "scikit-learn", "PyTorch", "k-nearest neighbors", "Behavior cloning + DAgger", "3D printing"]
course: "AI in Mobile Robots (ME 193)"
date: "Fall 2026"
sortDate: "2026-11"
team: "Individual (gait identifier, step counter); team of 2 with Ani Gregori Asadourian (navigator)"
role: ""
featured: 5
hero: "./hero.png"
heroAlt: "Anne-kle Monitor: Gait Identifier, Step Counter & Campus Navigator"
gallery:
  - src: "./media/system.png"
    caption: "System overview: what runs on the microcontroller, the board's Linux side, and the laptop"
    group: "Gait identifier"
  - src: "./media/model1-tree.png"
    caption: "Model 1: a depth-2 tree on peak acceleration up the leg"
    group: "Gait identifier"
  - src: "./media/model2-tree.png"
    caption: "Model 2: decision tree on all six IMU channels"
    group: "Gait identifier"
  - src: "./media/confusion.png"
    caption: "Confusion matrices for both models and k-NN (rows: true activity, columns: predicted)"
    group: "Gait identifier"
  - src: "./media/thresholds.png"
    caption: "Peak-acceleration thresholds: walking and biking overlap, which causes most of Model 1's errors"
    group: "Gait identifier"
  - src: "./media/network.png"
    caption: "The step-counting network: 8 IMU inputs, four convolutional layers of 16 filters, sigmoid output"
    group: "Step counter"
  - src: "./media/example-trial.png"
    caption: "Ten seconds of a slow walk: acceleration, leg rotation, and the network's heel-strike probability"
    group: "Step counter"
  - src: "./media/trials-eval.png"
    caption: "Steps counted by the network vs. by hand on 29 unseen trials, and mean error by trial type"
    group: "Step counter"
  - src: "./media/loss.png"
    caption: "Training loss"
    group: "Step counter"
  - src: "./media/navigator/led-forward.jpg"
    caption: "The LED matrix showing \"Go straight\""
    group: "Campus navigator"
  - src: "./media/navigator/led-left.jpg"
    caption: "\"Turn left\" (not that useful on your ankle, but it's the thought that counts)"
    group: "Campus navigator"
  - src: "./media/navigator/label-tool.png"
    caption: "Our labeling tool: each walk's heading and height chart, the turns and stairs found automatically, and the buttons we tapped while walking"
    group: "Campus navigator"
  - src: "./media/navigator/procedure.png"
    caption: "Procedure, from step counter to DAgger walks and filmed tests"
    group: "Campus navigator"
videos:
  - title: "Navigator: Anne's filmed run to Nolop"
    file: "media/videos/nav-anne-navigates.mp4"
    poster: "./media/videos/nav-anne-navigates.jpg"
    youtube: ""
    description: "The final navigator on a walk it was never trained on, with the phone page on the left."
  - title: "Navigator: Ani's filmed run"
    file: "media/videos/nav-ani-navigates.mp4"
    poster: "./media/videos/nav-ani-navigates.jpg"
    youtube: ""
    description: ""
  - title: "Navigator: recording a demonstration"
    file: "media/videos/nav-recording-demo.mp4"
    poster: "./media/videos/nav-recording-demo.jpg"
    youtube: ""
    description: "Walking the route in Record mode to collect training data."
  - title: "Counting steps: walking, running and stairs"
    file: "media/videos/step-demo.mp4"
    poster: "./media/videos/step-demo.jpg"
    youtube: ""  # paste a YouTube URL here to switch to a YouTube embed
    description: "Live step count and distance over a measured ~6 m course. Least accurate going down stairs, where impact is low."
  - title: "How it works (animation)"
    file: "media/videos/how-it-works.mp4"
    poster: "./media/videos/how-it-works.jpg"
    youtube: ""  # paste a YouTube URL here to switch to a YouTube embed
    description: "IMU data flows through the network to heel-strike probabilities; then how PyTorch trains it. Every number comes from the real trained model."
  - title: "Gait identifier dashboard"
    file: "media/videos/gait-dashboard.mp4"
    poster: "./media/videos/gait-dashboard.jpg"
    youtube: ""  # paste a YouTube URL here to switch to a YouTube embed
    description: "Live sensor data and both models' classifications; biking confuses the peak-acceleration model."
  - title: "LED matrix readout"
    file: "media/videos/gait-led.mp4"
    poster: "./media/videos/gait-led.jpg"
    youtube: ""  # paste a YouTube URL here to switch to a YouTube embed
    description: "The UNO Q's LED matrix shows standing, walking, running or biking."
  - title: "Recording new labeled data"
    file: "media/videos/record-data.mp4"
    poster: "./media/videos/record-data.jpg"
    youtube: ""  # paste a YouTube URL here to switch to a YouTube embed
    description: "Pick a gait, press start, count your steps, and enter the count and distance at the end."
documents: []
links:
  - label: "Gait identifier code"
    url: "https://github.com/annejumper/AI-in-Mobile-Robots/tree/main/GaitIdentifier"
  - label: "Step counter code"
    url: "https://github.com/annejumper/AI-in-Mobile-Robots/tree/main/StepCounter"
  - label: "Campus navigator code"
    url: "https://github.com/annejumper/AI-in-Mobile-Robots/tree/main/BehaviorCloningNavigation"
source: "https://shimmering-cesium-c35.notion.site/"
guessed: ["summary", "writeup"]  # fields Claude drafted — remove once confirmed
---

The Anne-kle Monitor is an Arduino UNO Q and an MPU-6050 IMU in a 3D-printed case worn on the ankle. I built it up over three assignments: first a gait identifier, then a step counter driven by a neural network, and finally, with Ani Gregori Asadourian, a campus navigator built on top of the step counter. Everything runs on the board itself, with a phone web page for live results and for recording new labeled data.

## Part 1: Gait identifier

The UNO Q's microcontroller reads the IMU's 3-axis accelerometer and gyroscope at 100 Hz, and its Linux processor saves the readings and hosts a web page where I labeled 2–5 minutes of each activity from my phone. On my laptop I cut the recordings into overlapping 2-second windows and computed features (peaks, means, spread and stride rate), then trained two decision trees on the first 70% of each recording and tested on the last 30%.

- **Model 1** uses only peak acceleration up the leg (three thresholds) and scored **96.3%**. Most of its errors confused gentle walking with hard pedal strokes.
- **Model 2** uses all six IMU channels and scored **98.2%**, matching a k-NN baseline without searching the training data for every prediction. It separates walking from biking by *how* the leg moves: a sharp backward foot swing vs. smooth, continuous rotation.

The trees run on the board every half second and show the result on the LED matrix and the phone page.

## Part 2: Step counter

I extended the monitor to count steps with a small 1D convolutional neural network (8 IMU inputs, four layers of 16 filters with ReLU, sigmoid output). For every moment it outputs the probability that my heel is striking the ground; each peak above 0.5 is a heel strike, and since the sensor is on one foot, every strike is two steps. Each layer looks further apart in time, building from short motion spikes to a full 1.2 s stride. I trained the 8,145 weights in PyTorch with backpropagation and Adam on 29 hand-counted walks, runs and stair climbs, then ran the trained net in NumPy on the board. Distance is estimated stride by stride with zero-velocity updates (ZUPT) for walking and a cadence-based step-length model for running.

### Results

Every trial was evaluated by a network trained without it (cross-validation), over 771 hand-counted steps:

| Trials | Neural net | Gyro-rule baseline |
|---|---|---|
| Walking (8) | 0–3% | 0–3% |
| Running (7) | 3.1% | 2.1% |
| Stairs (14) | **9.5%** | 13.8% |
| **All (29)** | **5.8%** (95% CI 3.2–9.5%) | 7.7% |

The net had no overall bias (+0.0 ± 1.8 steps per trial) and beat the rule mainly on stairs. Distance was within about 4.5% (±1.5 m over a measured 30 m).

### Challenges

- **More data beat a better model.** At first the net counted two 15-step downstairs flights as 2 and 0 steps. Nine more stair trials cut stair error from 32% to 9.5%.
- **Labeling.** Heel strikes were labeled with a gyroscope rule. On seven trials (mostly stairs) the rule couldn't match my hand count, so I excluded them rather than teach the network mistakes.
- **One model doesn't fit all.** A single distance model was 33% off for running until running got its own model. When a classmate tried the monitor, it counted 2 of his ~40 steps, so I added per-person recording and labeling.

## Part 3: Campus navigator (with Ani)

For the third assignment, Ani and I turned the monitor into a wearable navigator that guides you from our classroom to Nolop without GPS, Wi-Fi positioning or a camera. You follow the instructions on your phone ("Go straight", "Turn left", "Stairs down", "Turn around to the left", "You've arrived"), and the device works out where you are from your own movement alone: how far you've walked, which way you've turned, and when you've gone up or down stairs. The board hosts a phone page that shows a large arrow and reads each instruction aloud, and the LED matrix shows the same arrow.

### How it works

Rather than training on noisy raw IMU data, we built on top of the step counter:

- **Strides.** The step counter's network finds heel strikes, and ZUPT measures each stride's length and height change, which is how stairs are detected.
- **Heading.** The gyro tracks which way you're facing. Because the shank swings with every step, "up" in the sensor's frame changes constantly, so we track it with the gyro and nudge it toward gravity whenever the foot is planted. The gyro's bias is re-measured whenever you stand still.
- **The navigator** is behavior-cloned: it learned the route from our demonstrations. A k-nearest-neighbors model matches the current state of the walk (distance so far, turns and stairs so far, recent turning) to the most similar moments in our demonstrations and copies what we did next. The counts are what tell it where it is on the route ("two rights and a left, and 6 m since"), which is why it doesn't need GPS.
- **Labeling.** Labeling during a walk is unreliable, so we reviewed every recording in a labeling tool we built, which shows each walk's heading and height with the automatically detected turns and stairs. We fixed stair landings misread as stairs up, single stairs the sensor missed, and Ani's two quick lefts at the bottom of the stairs, which we relabeled as one U-turn so every walk taught the navigator the same thing.
- **DAgger.** The navigator then guided us, and whenever it gave a wrong instruction we tapped the correct one on the phone. That gave new training data from exactly the situations where it struggled, reviewed and corrected the same way before retraining.

### Results

We trained on 8 walks, within the 10-walk limit: 3 demonstrations from each of us and one DAgger walk each. In our filmed runs to Nolop (walks the final navigator wasn't trained on), every instruction came on time: 8/8 for me and 7/7 for Ani.

![Both filmed runs: heading, what we did, and what the navigator said at each stride](./media/navigator/filmed-walks.png)

Each walk guided by a model that never saw it:

| Training data | Instructions on time | Stride accuracy |
|---|---|---|
| 3 demos (Anne only) | 22 / 24 | 90% |
| 6 demos (both of us) | 41 / 47 (87%) | 86% |
| + Anne's DAgger walk | 51 / 56 (91%) | 88% |
| + Ani's DAgger walk (final, 8 walks) | 60 / 64 (94%) | 88% |

We didn't have anyone unfamiliar with the route nearby, so as the closest substitute we trained on one partner's walks and tested on the other's. That gave 67–77% on time with demonstrations only, and 79–84% with DAgger, which shows both why training on two walkers matters and where the system's limits are.

![Instructions on time: with more data and DAgger (left), and guiding the partner the model wasn't trained on (right)](./media/navigator/on-time.png)

### Error analysis

- **Nearly all errors are about timing, not direction.** Across 436 strides, the final model made 25 false alarms (6%): 15 were the right instruction 1–2 strides early, 8 repeated an instruction just after it happened, and only 2 were unrelated.
- **The 4 missed instructions** were at the hardest spots: the U-turn after the stairs (twice, both in Ani's demonstrations), the one-stride step up right after a left turn just before Nolop, and the last left in my DAgger walk.
- **Distance differs between walkers.** The navigator partly judges position by distance, and the board measured the same route as 44–53 m on Ani's walks against 46–48 m on mine.
- **Latency.** A stride is only measured about a second after it ends, so instructions are aimed 2 strides ahead, which is why "early by 1–2 strides" is the most common error.
- **Heading drift** of 1–5° per stride on the ~19 m hallway adds up to 15–90°, but corners still stand out at 60–100° within a stride or two.
- **Confidence doesn't reliably flag mistakes** (median 1.00 when right, 0.79 when wrong), so we didn't filter by it.

| Change that helped | Before | After |
|---|---|---|
| Tracking "up" with the gyro, for heading | −12.6° drift per straight stride | ≈ 0° (practice loop) |
| Labeling only the stride where a turn starts | 78% stride accuracy, repeated finished turns | 81%, no repeats |
| Training on both of us | ~80% on the other person | 94% |
| DAgger corrections | 87% on time | 94% on time |

### Reflection

**What we learned.** DAgger fixes the main weakness of behavior cloning. A cloned policy only learns from situations the expert got into, so once it makes a small mistake it ends up somewhere the demonstrations never covered, and the mistakes accumulate. With DAgger, the learned policy is in control while the expert adds what it should have done, and those corrections go into the training data.

**What was tough.** Each training round meant walking the full route, correcting labels by hand, retraining and pushing the model back to the board. Keeping labels consistent across two people meant settling on one rule for stair landings and U-turns and applying it to every walk. The phone also needed a hotspot because Tufts_Robot Wi-Fi cut out on the route.

**Most spectacular failure.** Our first navigator kept saying "Turn right" after we'd already turned, because one turn was spread over two strides and both had been labeled as the turn. We fixed it by labeling only the stride where a turn starts. We also lost the last 20 seconds of our practice walk by unplugging the battery too soon, so the board now saves to storage every second.

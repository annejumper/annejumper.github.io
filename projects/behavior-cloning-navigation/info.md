---
title: "Anne-kle M-Ani-tor: Behavior-Cloning Campus Navigator"
summary: "An ankle-worn IMU that guides you across campus with no GPS, Wi-Fi or camera: a k-nearest-neighbors navigator behavior-cloned from our walks and improved with DAgger, giving 94% of instructions on time on walks it never saw."
categories: ["Robotics & Electronics"]
tools: ["Arduino UNO Q", "MPU-6050 IMU", "Python", "NumPy", "PyTorch", "k-nearest neighbors", "Behavior cloning + DAgger", "ZUPT"]
course: "AI in Mobile Robots (ME 193)"
date: "Fall 2026"
sortDate: "2026-11"
team: "Team of 2 (with Ani Gregori Asadourian)"
role: ""
featured: 0
hero: "./hero.jpg"
heroAlt: "The Anne-kle M-Ani-tor: a blue 3D-printed case with a battery pack, its LED matrix showing a forward arrow"
gallery:
  - src: "./media/led-left.jpg"
    caption: "The LED matrix showing \"Turn left\" (not that useful on your ankle, but it's the thought that counts)"
    group: "The device"
  - src: "./media/led-right.jpg"
    caption: "The LED matrix showing \"Turn right\""
    group: "The device"
  - src: "./media/label-tool.png"
    caption: "Our labeling tool: each walk's heading and height chart, the turns and stairs found automatically, and the buttons we tapped while walking"
    group: "Data and training"
  - src: "./media/procedure.png"
    caption: "Procedure, from step counter to DAgger walks and filmed tests"
    group: "Data and training"
videos:
  - title: "Anne navigates"
    file: "media/videos/anne-navigates.mp4"
    poster: "./media/videos/anne-navigates.jpg"
    youtube: ""
    description: "Filmed test run to Nolop with the final navigator, on a walk it was never trained on. The phone page is on the left."
  - title: "Ani navigates"
    file: "media/videos/ani-navigates.mp4"
    poster: "./media/videos/ani-navigates.jpg"
    youtube: ""
    description: "Ani's filmed test run with the final navigator."
  - title: "Recording a demonstration"
    file: "media/videos/recording-demo.mp4"
    poster: "./media/videos/recording-demo.jpg"
    youtube: ""
    description: "Walking the route to Nolop in Record mode to collect training data."
documents: []
links:
  - label: "Code on GitHub"
    url: "https://github.com/annejumper/AI-in-Mobile-Robots/tree/main/BehaviorCloningNavigation"
source: ""
guessed: ["summary"]  # fields Claude drafted — remove once confirmed
---
For this assignment, Ani Gregori Asadourian and I built a wearable campus navigator that guides you from our classroom to Nolop without GPS, Wi-Fi positioning or a camera. It's built on my [Anne-kle Monitor](../anne-kle-monitor/) gait identifier and step counter: an Arduino UNO Q with an MPU-6050 IMU worn on the ankle. You start at the classroom and follow the instructions on your phone ("Go straight", "Turn left", "Stairs down", "Turn around to the left", "You've arrived"). The device works out where you are from your own movement alone: how far you've walked, which way you've turned, and when you've gone up or down stairs. The Arduino hosts a mobile-friendly web page that shows a large arrow and reads each instruction aloud, and the board's LED matrix shows the same arrow.

## How it works

Rather than training on noisy raw IMU data, we built on top of our step counter:

- **Strides.** The step counter's neural network finds heel strikes, and ZUPT (zero-velocity update) integration measures each stride's length and height change, which is how stairs are detected.
- **Heading.** The gyro tracks which way you're facing. Because the shank swings with every step, "up" in the sensor's frame changes constantly, so we track it with the gyro and nudge it toward gravity whenever the foot is planted. The gyro's bias is re-measured whenever you stand still.
- **The navigator** is behavior-cloned: it learned the route from our demonstrations. A k-nearest-neighbors model matches the current state of the walk (distance so far, turns and stairs so far, recent turning) to the most similar moments in our demonstrations and copies what we did next. The counts are what tell it where it is on the route ("two rights and a left, and 6 m since"), which is why it doesn't need GPS.

**Labeling.** Labeling during a walk is unreliable, so we went through every recording by hand before training. The labeling tool we built shows each walk as a chart of heading and height change, with the turns and stairs it detected automatically and the buttons we tapped while walking. We compared each one with the route we had actually walked and fixed the mistakes: stair landings misread as stairs going up, single stairs the sensor missed, and Ani's two quick left turns at the bottom of the stairs, which we relabeled as one U-turn so every walk taught the navigator the same thing.

**DAgger.** We then used DAgger (Dataset Aggregation): the navigator guided us, and whenever it gave a wrong instruction we tapped the correct one on the phone. That gave new training data from exactly the situations where it struggled. These walks were reviewed and corrected the same way before retraining.

## Results

We trained on 8 walks in total, within the 10-walk limit: 3 demonstrations from each of us and one DAgger walk each.

**Filmed runs to Nolop** (final navigator, on test walks it wasn't trained on):

| Walker | Instructions on time | Stride accuracy | Late or missed |
|---|---|---|---|
| Anne | 8 / 8 | 83% | 0 |
| Ani | 7 / 7 | 87% | 0 |

![Both filmed runs: heading, what we did, and what the navigator said at each stride](./media/filmed-walks.png)

**Effect of more data and DAgger** (each walk guided by a model that never saw it):

| Training data | Instructions on time | Stride accuracy |
|---|---|---|
| 3 demos (Anne only) | 22 / 24 | 90% |
| 6 demos (both of us) | 41 / 47 (87%) | 86% |
| + Anne's DAgger walk | 51 / 56 (91%) | 88% |
| + Ani's DAgger walk (final, 8 walks) | 60 / 64 (94%) | 88% |

**Guiding someone the model has never seen.** We didn't have anyone unfamiliar with the route nearby, so as the closest substitute we trained on one partner's walks and tested on the other's:

| Trained on → guiding | Demos only | With DAgger |
|---|---|---|
| Ani → Anne | 67% | 79% |
| Anne → Ani | 77% | 84% |
| Both of us | n/a | 94% |

![Instructions on time: with more data and DAgger (left), and guiding the partner the model wasn't trained on (right)](./media/on-time.png)

About 80% on time for an unseen walker shows both why training on two walkers matters and where the system's limits are.

## Error analysis

**Nearly all errors are about timing, not direction.** Across 436 strides, the final model made 25 false alarms (6%): 15 were the right instruction 1–2 strides early, 8 repeated an instruction a stride or two after it had happened, and only 2 were unrelated. The navigator almost always knows what comes next on the route; what it gets wrong is exactly when to say it.

**The 4 missed instructions** were all at the hardest spots: the U-turn after the stairs (twice, both in Ani's demonstrations, since she sometimes walked it as two quick lefts), the one-stride step up right after a left turn just before Nolop, and the last left in my DAgger walk.

**Why the timing varies:**

- **Distance differs between walkers.** The navigator partly judges position by distance walked, and the board measured the same route as 44–53 m on Ani's walks against 46–48 m on mine.
- **Latency.** A stride is only measured about a second after it ends, so instructions are aimed 2 strides ahead. That's why "early by 1–2 strides" is the most common error.
- **Heading drift.** On the ~19 m hallway the heading drifts 1–5° per stride, adding up to 15–90° over the hallway. Corners still stand out, at 60–100° within a stride or two.

**Confidence doesn't reliably flag mistakes.** The model's median confidence is 1.00 when right and 0.79 when wrong. Hiding instructions below 0.7 confidence would block 40% of the wrong ones but also 10% of the correct ones, so we didn't filter by confidence.

**Changes that measurably helped:**

| Change | Before | After |
|---|---|---|
| Tracking "up" with the gyro, for heading | −12.6° drift per straight stride | ≈ 0° (practice loop) |
| Labeling only the stride where a turn starts | 78% stride accuracy, repeated finished turns | 81%, no repeats |
| Training on both of us | ~80% on the other person | 94% |
| DAgger corrections | 87% on time | 94% on time |

## Code

- **policy.py:** the behavior-cloned navigator (state features and k-nearest-neighbors vote).
- **main.py:** runs on the UNO Q's Linux side. It reads the IMU, detects strides with the step counter, records demonstration walks, and runs the navigator live with DAgger corrections from the phone.
- **heading.py:** heading from the ankle gyro alone.
- **stepnet.py:** the step counter's network plus ZUPT stride measurement.
- **label_walks.py** and **train_policy.py:** the labeling tool, and leave-one-walk-out training that pushes the model to the board.
- **index.html:** the phone page (Record, Navigate with spoken instructions and DAgger corrections, and Walks).
- **sketch.ino:** the microcontroller side. It samples the MPU-6050 at 100 Hz and shows the current instruction on the LED matrix.

## Reflection

**What we learned.** DAgger fixes the main weakness of behavior cloning. A cloned policy only learns from situations the expert got into, so once it makes a small mistake it ends up somewhere the demonstrations never covered, and the mistakes accumulate. In DAgger the learned policy is in control while the expert adds what it should have done, and those corrections go into the training data before retraining. Our corrected walks went through the same labeling and training process as our demonstrations and improved the final model significantly.

**What we're most proud of.** How well it works with just the ankle IMU: it guided both of us to Nolop with nearly every instruction on time. The phone page's arrows and voice commands made the directions easy to follow, and the same page recorded demonstrations and DAgger corrections while walking. The labeling tool kept the data clean and consistent.

**What was tough.** Each training round meant walking the full route, checking and correcting labels by hand, retraining, and pushing the new model back to the board before walking again. Keeping labels consistent across two people was hard: the stair landing sometimes read as stairs up, and U-turns sometimes read as separate lefts, so we settled on one rule for each and applied it to every walk. We also had to tune how far ahead the navigator announces turns, since the board only knows about a stride a second after it ends. And the phone needed a hotspot because Tufts_Robot Wi-Fi cut out on the route, and service in Nolop is bad.

**Most spectacular failure.** We unplugged the battery right after our practice walk and lost its last 20 seconds of data. The board could see every phone hotspot except ours until we switched. And our first navigator kept saying "Turn right" after we'd already turned, because one turn was spread over two strides and both had been labeled as the turn. We fixed these by saving to the board's storage every second and labeling only the stride where a turn starts.

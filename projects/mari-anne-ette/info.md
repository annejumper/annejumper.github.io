---
title: "The Mari-Anne-ette"
summary: "Chris, a sassy robotic marionette whose brain is a small language model running entirely on an Arduino UNO Q: plain-English commands over MQTT become plans for five servos, two screens and an animated twin, and you can puppeteer him with your hands through a webcam."
categories: ["Robotics & Electronics", "Fabrication"]
tools: ["Arduino UNO Q", "Qwen2.5-1.5B (llama.cpp)", "Python", "JavaScript", "MQTT", "MediaPipe hand tracking", "PCA9685 + SG90 servos", "MPU-6050", "OLED", "Onshape", "3D printing", "Laser cutting"]
course: "AI in Mobile Robots (ME 193)"
date: "Fall 2026"
sortDate: "2026-12"
team: "Individual"
role: ""
featured: 0
hero: "./hero.jpg"
heroAlt: "Chris the Mari-Anne-ette: a white 3D-printed marionette with a sculpted head and an OLED face on his chest, mounted on a laser-cut wooden stand"
gallery:
  - src: "./media/wiring-back.jpg"
    caption: "Behind the stage: the UNO Q, PCA9685 servo driver, breadboard and servo battery"
    group: "Hardware"
  - src: "./media/wiring-diagram.png"
    caption: "Wiring: the PCA9685 and OLED share one I2C bus, and the MPU-6050 gets its own. The OLED and MPU run on 5 V, and the servos have their own battery."
    group: "Hardware"
videos:
  - title: "A little wave"
    file: "media/videos/little-wave.mp4"
    poster: "./media/videos/little-wave.jpg"
    youtube: ""
    description: "The physical and virtual Chris waving together."
  - title: "A multi-step command"
    file: "media/videos/wave-and-location.mp4"
    poster: "./media/videos/wave-and-location.jpg"
    youtube: ""
    description: "\"Wave your right arm and tell me where you are.\""
  - title: "The basic MQTT command"
    file: "media/videos/mqtt-command.mp4"
    poster: "./media/videos/mqtt-command.jpg"
    youtube: ""
    description: "\"Type Hi on the LED matrix and then send back on MQTT on topic fred message I am done.\""
  - title: "Reporting his yaw"
    file: "media/videos/yaw.mp4"
    poster: "./media/videos/yaw.jpg"
    youtube: ""
    description: "Turning his head and reporting the gyro's heading."
  - title: "Knowing his limits"
    file: "media/videos/sandwich-refusal.mp4"
    poster: "./media/videos/sandwich-refusal.jpg"
    youtube: ""
    description: "Asked to make a sandwich: \"Nope. I am a doll, I do not have hands or the appliances.\""
  - title: "Hand puppeteering"
    file: "media/videos/puppeteering.mp4"
    poster: "./media/videos/puppeteering.jpg"
    youtube: ""
    description: "My finger movements in the webcam move both the virtual and the physical marionette."
  - title: "Hand-sign commands"
    file: "media/videos/hand-signs.mp4"
    poster: "./media/videos/hand-signs.jpg"
    youtube: ""
    description: "Held hand signs send commands (a fist always stops him)."
  - title: "Ländler"
    file: "media/videos/laendler.mp4"
    poster: "./media/videos/laendler.jpg"
    youtube: ""
    description: "A dance for The Sound of Music fans."
  - title: "How the system works"
    file: "media/videos/system-explainer.mp4"
    poster: "./media/videos/system-explainer.jpg"
    youtube: ""
    description: "From a typed command to the LLM's plan, Chris acting, and his reply over MQTT."
  - title: "How the transformer works"
    file: "media/videos/transformer-explainer.mp4"
    poster: "./media/videos/transformer-explainer.jpg"
    youtube: ""
    description: "Instructions, attention, next-token prediction and the grammar that keeps the plan valid."
documents: []
links:
  - label: "Code on GitHub"
    url: "https://github.com/annejumper/AI-in-Mobile-Robots/tree/main/FinalProject"
  - label: "CAD model (Onshape)"
    url: "https://cad.onshape.com/documents/b2c83a991f3eb99e97ebf7c7/w/a426aa26ab6a32511a8c6bc1/e/dd03042b45f168b595b2f175"
source: ""
guessed: ["summary", "tools"]  # fields Claude drafted — remove once confirmed
---
Meet Chris the Mari-Anne-ette, a sassy marionette whose brain runs on an Arduino UNO Q. The board's Linux side runs a small language model (Qwen2.5-1.5B) that turns plain-English commands sent over MQTT into a plan of skills, along with the Python app that carries out the plan and the web server for Chris's page. Its microcontroller drives his hardware: five SG90 servos on a PCA9685 servo driver move his head, arms and legs, an MPU-6050 gyro in his head measures which way he's facing, and an OLED chest screen and the board's LED matrix show his faces and words. Each servo's limit and center positions are calibrated by hand at the start to avoid collisions.

Ask him to "wave your right arm and tell me where you are," and he waves on both his real body and an animated version on the web page, then replies with attitude: "I'm in Austria, in the Wilder Kaiser mountains. The hills are alive, darling." He refuses what a marionette can't do, plays the violin, throws a frisbee, dances, and lets you puppeteer him with your fingers through a webcam. My laptop only shows the page, plays sound and runs the hand tracking.

**Inspiration.** I was inspired by a joke that Chris is pulling all the strings (but is he really…?) and by The Sound of Music, my favorite movie. The design was loosely inspired by vintage Austrian pull-string wooden puppets, and I'm sad I didn't have time to paint mine with the traditional clothes and patterns. More broadly, if Chris isn't pulling all the strings, who is? Perhaps Claude, which wrote much of this code? Will AI systems pull the strings of our government, economy and environment some day? Who is to say…

## Choosing the model

With Claude's help, I tested three small LLMs on the UNO Q with the same prompt, grammar and guardrails. Each ran 24 test commands: 18 that Chris can do and 6 he should refuse.

| Model | Size | Avg time per command | Correct | Refused correctly |
|---|---|---|---|---|
| Qwen2.5-0.5B | 463 MB | 8.2 s | 7/24 (29%) | 3/6 |
| Llama-3.2-1B | 808 MB | 12.9 s | 16/24 (67%) | 4/6 |
| Qwen2.5-1.5B | 1.04 GB | 11.8 s | 20/24 (83%) | 6/6 |

All three used the same prompt version. With later prompt improvements, Qwen2.5-1.5B reached 25 of 27 commands (93%).

- **Qwen2.5-1.5B was the most accurate,** and the only model that refused every request it should, such as "delete all your files" and "what is the capital of France?"
- **The 0.5B model was faster but unusable.** It copied its examples instead of following the command: it added a "report yaw" step to almost everything, refused to dance, and answered "the capital of France is Paris" over MQTT.
- **Llama-3.2-1B wasn't faster and was less accurate,** so it had no advantage.
- **The tradeoff is speed:** about 13 seconds per command and a longer warm-up. For a marionette, getting the right answer matters more than getting a fast wrong one.

## How it works

- **Planning.** The system prompt lists Chris's skills and never changes, so the model's cache keeps it and only the new command has to be read. A JSON grammar masks out any token that would break the plan format, so the model can only write a valid plan made of real skills, and it can't be talked into an action it doesn't have. Anything impossible comes back as a "refuse" step.
- **Code guardrails** fix the small model's blind spots. For example, it described "run in place" as a list of separate leg moves, so plain code turns that into the run gesture. Code also makes sure "where are you?" always gets Austria.
- **Acting.** Python sends each step over the Bridge to the microcontroller and over MQTT to the web page, so five servos, the chest screen, the LED matrix, the animated marionette and the laptop speakers (violin music, frisbee whoosh) all react to the same plan.
- **Safe servo control.** Each servo only moves within the limits recorded on a calibration page, and /status and /stop answer instantly, even while the model is thinking.
- **Hand puppeteering.** The board serves a MediaPipe hand-tracking model that runs in the laptop's browser. Finger movements drive both the virtual and the physical Chris, and held hand signs send commands.
- **Self-contained.** The board hosts the web page and starts Chris on power-up. He's ready about 1.5 minutes after power-up, and about 16 seconds after an app restart (down from 3.5 minutes once I saved the model's warm-up to a file).

## Limitations

- **Slow thinking.** The board generates about 3.5 tokens per second, so a command takes about 7–27 seconds (13 on average), and long plans like "march" took up to 70 seconds.
- **It still misreads about 1 in 14 commands.** For example, "kick your right leg" became "right leg down, then up." My test set is small and I wrote it myself, so new phrasings may do worse.
- **It can only combine existing skills and 17 gestures.** It can't invent new motions; "do jumping jacks" gets refused or approximated.
- **The physical Chris has fewer joints than the virtual one:** 5 servos, with no elbows, knees or feet, and slower limbs, so gestures look smaller on the real puppet. Some servos are also slow to respond, or don't respond at times.
- **Gyro drift.** The head's gyro slowly drifts (it once read about 60° while Chris faced forward), so yaw reports can be off.
- **Hardware fragility.** Uploading new code to the microcontroller can freeze the gyro's I2C bus, which only a power cycle fixes, and the servo battery can turn itself off.
- **Network caveats.** The MQTT broker is public with no login, so the grammar and guardrails limit what he'll do, but not who can ask.
- **The sass is mostly canned.** The model itself is fairly polite, so the reliable sassy lines are written in code.

## Hardware

The body, head and limbs are 3D printed, and the stage is laser cut, all designed in Onshape (linked above). The knees use 8 mm OD bearings with thick copper wire as axles, and the front plate uses M2 heat-set inserts.

| Qty | Component | Role |
|---|---|---|
| 1 | Arduino UNO Q (4 GB) | Runs the LLM and web page on its Linux side, and the servos, gyro and screens from its microcontroller |
| 1 | PCA9685 16-channel servo driver | Sends the servo pulses |
| 5 | SG90 micro servos | Head turn, left and right arms, left and right legs |
| 1 | MPU-6050 (GY-521) | In the back of the head; measures head yaw |
| 1 | SH1106 1.3" I2C OLED | Chest screen: faces, words, violin, frisbee |
| 1 | USB 5 V power bank | Powers the servos through the PCA9685 |
| 1 | Laptop with webcam | Opens the page the UNO Q serves; hand tracking and music |

## What's next

I planned to paint Chris in traditional Austrian clothes, paint the Wilder Kaiser mountains behind him so it looks like a real puppet show, and add strings, but time didn't allow. On the functional side, I'd like to add servos at the elbows, knees and feet to match his virtual twin; talk to him through a microphone and have his comebacks spoken aloud; use his gyro to sense when he's poked or swung; make him dance to the beat of the music; and record my hand motions in camera mode as named moves, so the LLM can perform new dances on command.

## Reflection

**What I learned.** This project gave me a deeper understanding of how an LLM produces an answer. Chris's LLM is a next-token predictor: it reads his instructions and your command, pays attention to the words that matter, and writes a plan one most-likely token at a time, while the grammar ensures the output is always valid JSON. Through attention, each word of my command is compared with every earlier word, including the instructions and examples, and pulls in information from the most similar ones. So a close example shapes the plan strongly, and an unfamiliar phrasing gets weaker matches and more mistakes.

**What I'm most proud of.** How many sensors and actuators I incorporated, all running on the UNO Q and interacting with one another: the LLM decides what to do from text or hand signs, the servos move the marionette, the screens react, and the board even serves its own web page. I especially like being able to both puppeteer him with your hands and send commands with hand signs, in addition to typing.

**What was tough.** Getting the physical marionette to behave took a lot of debugging: the servos needed safe limits, which required a calibration page, and the gyro kept freezing. Teaching the model new skills also took several rounds, because it kept spelling out multi-limb actions as separate, consecutive movements of each limb.

**Most spectacular failures.**

- The first OLED screen's glass chipped and it died.
- The gyro failed to read when it shared an I2C bus with the OLED, so it needed its own bus. Both also needed 5 V instead of 3.3 V.
- "Wave your right arm" moved only the virtual Chris, because the open calibration page kept blocking the real servos.
- The LLM ignored my "run" examples, and on its own refused "what's the best sport?" with "I'm a doll, I don't play sports."
- Asking for a sad face showed a happy face, because the code switched him back to happy after every command.
- The violin played Swan Lake and the third movement of Tchaikovsky's Violin Concerto on top of each other, because the page was open in two browser tabs.
- And the project ended up pretty horrifying. The body looks really strange, and it scared all my housemates. I didn't anticipate how scary the doll would end up.

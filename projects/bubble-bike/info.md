---
title: "Bubble Bike"
summary: "Senior design project for Dr. Zigs: a pedal-powered bubble machine that mounts to a bike's seatpost and makes 4–8 bubbles per second while you ride, with no battery."
categories: ["Design", "Simulation", "Fabrication", "Robotics & Electronics"]
tools: ["Onshape", "3D printing (PETG)", "COMSOL 6.4 (two-phase flow, moving mesh)", "MATLAB", "Dynamo + buck converter", "Peristaltic pump", "DC gear motors", "Laser cutting"]
course: "Senior Design"
date: "Fall 2026"
sortDate: "2026-12"
team: "Team of 4 (with Ani Gregori Asadourian, Jake McPherson and Zachary Siminoff)"
role: ""
featured: 1
hero: "./hero.jpg"
heroYoutube: "https://youtu.be/PS3saijwbDg"
heroYoutubeTitle: "Watch: the Bubble Bike in action"
heroAlt: "Prototype 2 of the Bubble Bike: a green 3D-printed bubble machine with the Bubbles Not Bombs logo, mounted behind a bike seat"
gallery:
  - src: "./media/p2-vents.jpg"
    caption: "Prototype 2 on the bike: the side panel carries the Bubbles Not Bombs logo and decorative intake vents"
    group: "Prototype 2 (final)"
  - src: "./media/p2-reservoir.jpg"
    caption: "Reservoir side: a 100 mL Dr. Zigs bottle with our two-piece cap"
    group: "Prototype 2 (final)"
  - src: "./media/bike-diagram.png"
    caption: "How it mounts: quick-release clamp on the seatpost, dynamo on the rear wheel, and a waterproof connector between them"
    group: "Prototype 2 (final)"
  - src: "./media/p2-open.jpg"
    caption: "Side panel off: pump, wand motor, fan, buck converter and wiring"
    group: "Prototype 2 (final)"
  - src: "./media/p2-open-2.jpg"
    caption: "Inside Prototype 2, three-quarter view"
    group: "Prototype 2 (final)"
  - src: "./media/p2-components.png"
    caption: "Key components and the path of the bubble solution"
    group: "Prototype 2 (final)"
  - src: "./media/p2-shroud.jpg"
    caption: "The shroud seals the path from the fan to the wands, so the air goes through the films instead of back out the vents"
    group: "Prototype 2 (final)"
  - src: "./media/wiring-diagram.png"
    caption: "Wiring: the dynamo's AC is rectified and bucked to 3.6 V DC; the fan, wand motor and pump run in parallel, with a 1.8 Ω resistor in series with the fan"
    group: "Prototype 2 (final)"
  - src: "./media/cad-views.png"
    caption: "Third-angle views of the CAD assembly with key components labeled"
    group: "CAD"
  - src: "./media/cad-features.png"
    caption: "Features hidden in the main views: the cavity for wiring and tubing, the wand motor and the small wand gear"
    group: "CAD"
  - src: "./media/wiper-cad.png"
    caption: "Wiper and wand flower: the 12-tooth motor gear drives the 48-tooth wand flower at 4:1"
    group: "CAD"
  - src: "./media/cad-side-panel.png"
    caption: "Side panel CAD with the raised Bubbles Not Bombs artwork and vents"
    group: "CAD"
  - src: "./media/lid-cad.png"
    caption: "Reservoir cap: the tube holder is separate from the screw-on ring so the tube doesn't twist, with a hole for a one-way valve"
    group: "CAD"
  - src: "./media/lid-valve.jpg"
    caption: "The printed cap with its duckbill valve, which lets air in as solution is pumped out"
    group: "CAD"
  - src: "./media/test-setup.jpg"
    caption: "Runtime and bubble-output test: pedaling on a stationary trainer from a full 100 mL reservoir, recorded on video"
    group: "Testing"
  - src: "./media/prototype-comparison.png"
    caption: "Prototype 1 (battery, birch plywood) vs. Prototype 2 (pedal-powered, PETG): exterior, interior, wands and reservoir cap"
    group: "Testing"
  - src: "./media/flatpack-early.jpg"
    caption: "Early hand-cranked, flat-pack concept"
    group: "Hand-cranked flat-pack concept"
  - src: "./media/flatpack-box.jpg"
    caption: "Packed into a Dr. Zigs box"
    group: "Hand-cranked flat-pack concept"
  - src: "./media/flatpack-final.png"
    caption: "Final concept: an 11:1 gear train to a blower fan, with a tall, thin reservoir for the wands to dip into"
    group: "Hand-cranked flat-pack concept"
  - src: "./media/p1-hero.jpg"
    caption: "Prototype 1: a laser-cut wooden enclosure engraved with the Dr. Zigs logo"
    group: "Prototype 1"
  - src: "./media/prototype-overview.png"
    caption: "Prototype 1 overview: pump, reservoir, wand drive, fan and power, labeled"
    group: "Prototype 1"
  - src: "./media/open-front.jpg"
    caption: "Inside: reservoir, peristaltic pump, wand motor, fan and battery in separate compartments"
    group: "Prototype 1"
  - src: "./media/open-three-quarter.jpg"
    caption: "Opened enclosure, three-quarter view"
    group: "Prototype 1"
  - src: "./media/p1-wand.jpg"
    caption: "Prototype 1's circular 9 mm wands and the fan vents"
    group: "Prototype 1"
  - src: "./media/front.jpg"
    caption: "Closed enclosure with air vents"
    group: "Prototype 1"
  - src: "./media/reservoir-side.jpg"
    caption: "Reservoir side: reuses a Dr. Zigs bubble solution bottle"
    group: "Prototype 1"
  - src: "./media/comsol-mesh.png"
    caption: "COMSOL mesh: (a) full axisymmetric domain, (b) refined around the film and wand (about 40 elements across the film). The mesh deforms with the film as it inflates."
    group: "COMSOL: blowing on the soap film"
  - src: "./media/comsol-film-deflection.png"
    caption: "Normalized film-center displacement vs. inlet air speed for each wand size. Circles mark the threshold (film center at 90% of the wand radius)."
    group: "COMSOL: blowing on the soap film"
  - src: "./media/comsol-centerline-speed.png"
    caption: "Air speed along the jet centerline for the 9 mm wand: the jet slows sharply just before the film"
    group: "COMSOL: blowing on the soap film"
videos:
  - title: "Riding with Prototype 2"
    file: "media/videos/riding.mp4"
    poster: "./media/videos/riding.jpg"
    youtube: ""
    description: "Me pedaling the Bubble Bike: the dynamo on the rear wheel powers the machine, so bubbles stream out as long as I keep pedaling."
  - title: "Prototype 1 making bubbles"
    file: "media/videos/bubbles-side.mp4"
    poster: "./media/videos/bubbles-side.jpg"
    youtube: ""
    description: "Bench test of the battery-powered first prototype: the pump feeds solution to the wand while the fan blows the bubbles off."
  - title: "Prototype 1, second angle"
    file: "media/videos/bubbles-fan.mp4"
    poster: "./media/videos/bubbles-fan.jpg"
    youtube: ""
    description: ""
  - title: "Prototype 1, wide shot"
    file: "media/videos/bubbles-front.mp4"
    poster: "./media/videos/bubbles-front.jpg"
    youtube: ""
    description: ""
documents:
  - title: "Final Design Report"
    file: "docs/final-design-report.pdf"
    description: "Full report, with the bill of materials, user guide and technical drawings in the appendices."
links: []
source: ""
guessed: ["summary", "writeup", "tools"]  # fields Claude drafted — remove once confirmed
---
For our senior design project, my team designed and built the **Bubble Bike** for **Dr. Zigs**, a sustainable bubble company. Its founder, Paola Dyboski Bryant, wanted pedal-powered bubbles that work while you ride. Existing bubble bikes are stationary show pieces, and handheld bubble machines can't mount to a bike or run without batteries. The hard part is motion: riding shakes the reservoir, and sloshing solution spills out of an open dip tray and foams up, which stops bubble production.

Our final prototype mounts to the seatpost and runs entirely on pedal power. A dynamo on the rear wheel powers a pump, a spinning wheel of wands and a fan, so it makes bubbles only while you pedal, which fits the client's goal of encouraging active play. In testing it made **4–8 bubbles per second** at **2.5–4 in** across, beating both targets. The video at the top shows it in action and explains how it works.

## Requirements

We turned the client's goals into ranked user needs (efficiency and safety first, then solution stability, bubble enjoyment, accessibility, sustainability, affordability and durability) and set measurable targets:

| Requirement | Target | Threshold |
|---|---|---|
| Bubbles per second | 3 | 1 |
| Assembly time (new user) | 5 min | 15 min |
| Runtime without refill | 60 min | 30 min |
| Cost | $20 | $40 |
| Average bubble size | 2 in | 0.5 in |
| Works in wind up to | 20 mph | 10 mph |
| Weight | 2 lb | 8 lb |
| Clamps bike tubes up to | 2.5 in | 0.75 in |

Because riders will include young children, we designed with the ASTM F963 and ISO 8124 toy-safety standards in mind. That means enclosing moving parts, avoiding finger-sized gaps, and keeping motor stall torque low enough that a caught finger is safe.

## Design decisions

**Never dip the wand.** On a bike, the opening a wand dips into is also where the solution sloshes out, and a wide, open tray foams. Instead, the solution stays in a closed bottle, and a peristaltic pump draws it from the bottom and drips it onto a wiper that coats each wand as it passes. A peristaltic pump keeps the fluid sealed inside its tube, can run at very slow flow rates and primes itself, and unlike pumps that cavitate, it doesn't foam the solution. This worked well in Prototype 1, so we kept it.

**Use the client's bottle as the reservoir.** We considered custom shapes and baffles, but Dr. Zigs' tall, thin 100 mL bottle (injection molded from recycled plastic) already limits the exposed surface of the solution and raises its sloshing frequency above slow riding inputs like pedaling cadence. It's the same reason it's easy to spill water from a sheet pan while walking, but hard to spill from a graduated cylinder. The cap went through three versions: a drilled hole (the tube twisted when you unscrewed it), a mason-jar-style two-piece cap (the sealed bottle then pulled a vacuum against the pump), and finally the two-piece cap with a one-way silicone valve that lets air in.

**Focus the air.** CPU fans move plenty of air, but too slowly to stretch a film on a small wand. We switched to the small, high-speed motor and fan blades from a commercial bubble gun we'd torn down. In Prototype 1, air recirculated out of the intake vents instead of reaching the wands, so for Prototype 2 we added a shroud that seals the path from the fan to the wands.

**Bigger, wedge-shaped wands.** Packing circular wands into a circular airstream leaves gaps where air passes through and is wasted. Prototype 2 uses filleted trapezoid wands that fill the opening, and our COMSOL study (below) showed that larger wands need much less air speed, so we grew them from 9 mm circles to about 12 × 13 mm. Bubble output rose from about 2–5 to 4–8 bubbles per second.

**A dynamo instead of a battery.** Choosing the power source was our hardest decision. We compared a mechanical gear train, a dynamo, solar, a lithium-ion battery and a flywheel against a disposable-battery baseline, weighting sustainability most heavily. Batteries were ruled out by the impact of mining; the gear train and flywheel would have been hard to build and install and might not spin the fan fast enough; and solar doesn't tie bubbles to pedaling. The dynamo scored highest. An LM2596HV module rectifies its AC output and bucks it to a steady 3.6 V. We ruled out storing energy: a capacitor big enough to run the machine for even a few seconds would be unrealistically large.

**Balancing the current.** In Prototype 1, the battery could supply plenty of current for all three components in parallel. On the dynamo, the low-resistance fan motor drew most of the limited current and the wand motor stalled. Adding a 1.8 Ω resistor in series with the fan left enough current for the wand motor while keeping the fan fast enough to blow bubbles.

## Final design

To ride, you clamp the machine to the seatpost with a quick-release clamp, press the dynamo against the rear wheel, and plug the dynamo's cable into a waterproof connector on the back of the machine. When you pedal, the pump draws solution through a 3 mm silicone tube to the wiper, which has channels and two small holes that hold a small reserve of solution. A TT gear motor turns the wand flower on a 684 ball bearing through a 12:48 gear pair, so each of the six wands passes the wiper and is coated, and the fan inflates each film and releases it as a bubble.

All custom parts are 3D printed in PETG for strength and weather resistance. The whole machine uses M3 × 10 mm screws into heat-set inserts (except the M5 bolts to the rack), and every internal component plugs in with a JST-PH connector, so each part can be removed for cleaning or replaced, which extends its life. The side panel carries the logo of **Bubbles Not Bombs**, Paola's NGO that brings bubbles to children affected by war, to raise awareness as riders share bubbles in their communities.

## COMSOL: how much air does it take to blow a bubble?

Prototype 1's bubbles came out smaller than our target, and wand size and fan airflow are the main levers. The key unknown is: **for a given wand, how fast must the air be to form a bubble?** That sets bubble size, fan selection and power draw, which matters on limited bike power. Prototype 1 used a 9 mm inner wand diameter, so I compared it against other sizes, first with a hand calculation and then with a COMSOL sweep.

**Hand calculation.** The film can resist a pressure of at most Δp = 4γ/R<sub>w</sub>, reached when it bulges into a hemisphere spanning the wand (the factor of 4 is for the film's two surfaces). The jet pushes with dynamic pressure ½ρU², so a bubble forms above

U\* = √(8γ / ρR<sub>w</sub>)

With γ ≈ 0.025 N/m for a dish-soap solution and ρ ≈ 1.2 kg/m³, the 9 mm wand needs U\* ≈ 6.1 m/s. This assumes the full jet pressure acts uniformly on the film, and it ignores how the jet slows near the film and flows around the wand.

**COMSOL model.** A 2D axisymmetric Laminar Two-Phase Flow, Moving Mesh model in COMSOL 6.4: rotated about the axis, the square wand cross-section becomes a ring. The soap film is a zero-thickness interface with tension 2γ between two air domains, pinned at the wand's inner edge. The inlet speed ramps linearly (U = 10 m/s² × t), slowly enough that the film settles to the dome it would have at each constant speed. Since the model can't show a bubble detaching, the threshold is the speed at which the film center reaches 90% of the wand radius. I swept wand diameters of 6, 9, 12, 15, 19 and 25 mm. Refining the film from 3 to 40 elements changed the thresholds by less than 3%.

![Pressure coefficient and streamlines for the 9 mm wand at 3.6 m/s (top) and 7.45 m/s (bottom), close-up and full domain](./media/comsol-pressure-streamlines.png)

![Simulated film profiles for the 9 mm wand at increasing air speeds; the dashed line is a hemisphere](./media/comsol-film-profiles.png)

**Results.**

| Inner diameter | Simulated U\* | Hand calc. U\* |
|---|---|---|
| 6 mm | > 10 m/s | 7.45 m/s |
| 9 mm (Prototype 1) | 7.42 m/s | 6.09 m/s |
| 12 mm | 5.82 m/s | 5.27 m/s |
| 15 mm | 4.91 m/s | 4.71 m/s |
| 19 mm | 4.22 m/s | 4.19 m/s |
| 25 mm | 3.45 m/s | 3.65 m/s |

![Threshold air speed vs. wand diameter: COMSOL, hand calculation, and Hamlett et al.'s measurement](./media/comsol-threshold-vs-diameter.png)

The hand calculation agrees with the simulation for larger wands, but smaller wands need progressively more air than it predicts: the jet slows sharply just before the film, so only about 45–60% of its dynamic pressure acts on it. The 6 mm wand never reached the threshold within the 10 m/s ramp. For the 19 mm wand, the simulated 4.22 m/s is below Hamlett et al.'s measured 7 m/s, likely because the model assumes an ideal film, so the thresholds are best read as minimums. Varying the eddy viscosity from 50× to 200× air's changed the 9 mm threshold by −12% to +19% (and the 19 mm by +6%), so the model is most reliable for **comparing wand sizes**, not for exact air speeds.

**Design takeaway.** Required air speed rises steeply below 12 mm. At 1.5× the threshold, the 9 mm wand needs about **74 Pa** of fan pressure, versus 46 Pa at 12 mm, 33 Pa at 15 mm, 24 Pa at 19 mm and 16 Pa at 25 mm, and small fans are pressure-limited. Bubble diameter is about 2× the wand's, so a 12–15 mm wand gives roughly 2.4–3 cm bubbles at a fan pressure that suits the dynamo's limited power. 25 mm wands would make bigger bubbles, but six of them don't fit on the wand flower. This is why Prototype 2 moved to ~12 mm wands.

![Required fan pressure (at 1.5× threshold) and expected bubble diameter vs. wand diameter](./media/comsol-fan-pressure.png)

**Limitations.** The model only predicts the onset of a bubble, not detachment or bursting. In the real machine the wands spin through the jet, aren't always centered or perpendicular to it, and have ridged rims; the fan's flow is nonuniform and turbulent; the film's thickness, surface tension and integrity vary; and riding adds wind.

Getting the model to run took several fixes, each with a physical reason:

1. **A stationary study can't move the film.** With zero mesh velocity, the interface condition reduces to "no flow through the film," so the solver converges to a flat, rigid film. It needs a time-dependent ramp.
2. **Laminar flow diverged above about 0.45 m/s.** At the real Reynolds number (about 10⁴) the jet is turbulent. A constant eddy viscosity of 100× air's viscosity keeps the flow solvable. That is acceptable here because the film responds to dynamic pressure (ρU²), which barely depends on viscosity.
3. **Mesh nodes on the axis must be held to r = 0** but stay free to slide along z. Otherwise they cross the axis and the axisymmetric equations break down.
4. **The film has to be pinned to the wand.** COMSOL's two-phase interface lets contact points slide along walls by default, which suits droplets. An unpinned film is pushed downstream like a piston and inverts the mesh.

## Testing

We pedaled the bike on a stationary trainer from a full 100 mL reservoir and recorded the run on video to count bubbles and time the runtime.

| Requirement | Target | Threshold | Result | Met? |
|---|---|---|---|---|
| Bubbles per second | 3 | 1 | 4–8 average (3–10 range) | Yes |
| Assembly time | 5 min | 15 min | ~15 min first time; ~2 min to reinstall | Threshold; target for reinstall |
| Runtime | 60 min | 30 min | 14.5 min | No |
| Cost | $20 | $40 | $84.36 | No |
| Bubble size | 2 in | 0.5 in | 2.5–4 in | Yes |
| Weight | 2 lb | 8 lb | 4 lb machine, 8 lb full system | Threshold |
| Mounting range | 2.5 in | 0.75 in | Seatposts under 1.26 in (32 mm) | Threshold |
| Safety standards, wind | | | Not tested | |

The runtime was measured under continuous high-speed pedaling, the most solution-hungry case, so normal riding with stops would last longer; a reservoir of about 210 mL would meet the threshold. The cost reflects single-unit prototype purchases, and the commercial bike rack, dynamo, waterproof connector and pump make up about 70% of it. The reservoir never foamed, and we emptied the bottle completely. We also took the machine on two rides totaling an hour, over potholes and curbs, with nothing loosening, cracking or failing.

Two problems showed up. The purchased dynamo overheated with repeated use at our final showcase, melting the glue that held it together and breaking its ground connection, which stopped the machine entirely. And foam built up around the wands inside the housing; it didn't flow out of the drainage holes like a liquid would. Bubbles that pop near the bike can also make the wheels slippery.

## The flat-pack detour

We realized that a safe, ride-ready machine has to be a fully assembled product that Dr. Zigs sells, which works against the client's goal of bringing bubbles to every child. So we explored a second design with Bubbles Not Bombs: for each Bubble Bike sold, a child in a conflict zone would receive a **hand-cranked, flat-packed bubble machine** with no electronics. We went through several versions, from a cardboard and bamboo pulley design to laser-cut plywood and finally an 11:1 printed gear train driving a blower fan. Each version worked better than the last, but blowing a bubble takes a lot of fan power, and the design kept getting more complex, fragile and dependent on custom parts. An open-source version would still need a 3D printer and reliable electricity, which many of the families we hoped to reach don't have.

We also realized we were over-engineering a problem our client had already solved: Bubbles Not Bombs already hands out simple kits of bubble solution, cotton rope and bamboo sticks that need no power and are hard to break. So we concluded that each Bubble Bike sold should fund one of those kits, and we put our time into the Bubble Bike itself. For me, that was the clearest lesson of the project: ethical design sometimes means supporting a solution that already works instead of inventing a new one.

## What I'd do next

- **Power.** Choose a dynamo rated for continuous use, with a converter that can also step voltage *up* so the machine works at low pedaling speeds, and smaller, matched motors that remove the need for the fan's series resistor. Right now there is a 5–10 s delay after you start pedaling before bubbles appear.
- **Bubbles.** Refine the wand shape so bubbles form from the wands instead of the gaps between them, and shorten the tubing to cut the startup delay.
- **Runtime and mess.** A ~210 mL reservoir, a wand area that sheds foam and is easier to clean, and directing bubbles away from the wheels.
- **Production.** Redesign the housing for injection molding from recycled plastic (draft angles, uniform walls, vents that line up with the mold's opening direction), replace the heat-set inserts with thread-forming screws or snap fits, move the wiring onto a PCB, and replace the commercial rack with a lighter custom mount, which would also bring the cost within our threshold.

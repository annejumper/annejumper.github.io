---
title: "Dynamics, Chaos and Control: From the Pendulum to a Passive Walker"
summary: "A nonlinear dynamics study connecting two systems: PD feedback as a bifurcation parameter that makes an inverted pendulum stable, and a motorless passive walker whose slope alone takes it from a steady gait through period doubling to chaos."
categories: ["Dynamics", "Controls", "Simulation"]
tools: ["Bifurcation analysis", "Poincaré maps", "Linear stability (Jacobians)", "PD control", "Python simulation"]
course: "Nonlinear Dynamics and Chaos (Math 153)"
date: "Fall 2026"
sortDate: "2026-12"
team: "Individual"
role: ""
featured: 0
hero: "./hero.jpg"
heroAlt: "My green passive dynamic walker stepping down a wooden ramp"
heroVideo: "media/videos/physical-walker.mp4"
gallery:
  - src: "./media/block-diagram.png"
    caption: "The closed-loop pendulum: the controller measures θ and θ̇ and chooses the motor torque u"
    group: "The pendulum"
  - src: "./media/two-pendulums.png"
    caption: "The walker as two pendulums: the stance leg is an inverted pendulum falling forward, and the swing leg a hanging pendulum"
    group: "The passive walker"
  - src: "./media/steady-gait.png"
    caption: "On a gentle slope: one steady step is a closed loop in phase space (left), and a nudged walker settles back to it (right)"
    group: "The passive walker"
  - src: "./media/cobweb.png"
    caption: "Period doubling on a 1D map: with −1 < λ < 0 the cobweb spirals in; with λ < −1 the fixed point is unstable and the map alternates between two values"
    group: "The passive walker"
videos: []
documents: []
links:
  - label: "Original slideshow (Google Slides)"
    url: "https://docs.google.com/presentation/d/1ysZjBkwG_ymVDZd71JkE4ta8CgI_KMqP7JEENDf4Dgk/edit?usp=sharing"
  - label: "Pendulum lab (SparcBot, Lab 2)"
    url: "/projects/sparcbot-cruise-control/#lab-2-modeling-a-motor-and-balancing-a-pendulum"
source: ""
guessed: ["summary", "tools"]  # fields Claude drafted — remove once confirmed
---
For my Nonlinear Dynamics and Chaos final project, I connected two systems I'd worked with: an inverted pendulum balanced with feedback (from [Lab 2 of my SparcBot controls course](../sparcbot-cruise-control/#lab-2-modeling-a-motor-and-balancing-a-pendulum)) and a passive dynamic walker. Both come down to the same ideas: fixed points, stability from eigenvalues, and bifurcations as a parameter changes. The difference is that the pendulum is a smooth, continuous system, while walking is a hybrid system that has to be studied one step at a time.

## The pendulum: saddles and centers

Measured from upright, the pendulum obeys I θ̈ = mgℓ sin θ − c θ̇ + u, where u is an applied torque. Without input it has two kinds of equilibria: hanging straight down is a **center** (small swings are closed orbits around it), and balancing upright is a **saddle**. Any small error at the top grows, which is why an open-loop torque schedule can't keep it up.

<video class="loop" src="/files/passive-walker/videos/phase-portrait.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Animated phase portrait of the free pendulum: hanging is a center, upright is a saddle, and separatrices divide swinging from rotating over the top"></video>

## Feedback as a bifurcation parameter

Replacing the free pivot with a motor lets us choose the torque. With PD feedback, u = −k<sub>p</sub>θ − k<sub>d</sub>θ̇: the proportional term pushes toward upright in proportion to the tilt, and the derivative term slows the pendulum so it stops at upright instead of swinging through.

Substituting the controller in, the fixed points are where the "spring" torque k<sub>p</sub>θ balances gravity's mgℓ sin θ, i.e. sin θ\* = αθ\* with α = k<sub>p</sub>/mgℓ. (k<sub>d</sub> doesn't appear: damping changes how you approach a fixed point, not where it is.)

![Fixed points are where the spring line crosses the gravity curve: a strong spring crosses only at upright, a weak spring also crosses at two leaning equilibria](./media/fixed-points.png)

From the Jacobian, the trace is always negative, so the determinant decides stability. At upright, Δ = (k<sub>p</sub> − mgℓ)/I: below k<sub>p</sub> = mgℓ upright is a saddle and the pendulum settles at a leaning equilibrium; above it, upright is stable. As the gain rises, the two leaning equilibria slide inward and merge with upright, a **supercritical pitchfork bifurcation**. Choosing a gain means choosing where you sit on this diagram: feedback tunes the bifurcation.

![Bifurcation diagram of fixed points vs. feedback gain: a supercritical pitchfork at α = 1](./media/pitchfork.png)

**Selecting our gains.** Linearized near upright and divided by I, the pendulum is θ̈ + bθ̇ − aθ = Ku, and our frequency-response fit from the [pendulum lab](../sparcbot-cruise-control/#lab-2-modeling-a-motor-and-balancing-a-pendulum) gave b = 2.822, a = 42.04 and K = 53.95. With PD feedback this becomes θ̈ + (b + Kk<sub>d</sub>)θ̇ + (Kk<sub>p</sub> − a)θ = 0, so upright is stable only if k<sub>p</sub> > a/K ≈ 0.78, the pitchfork point. Matching coefficients to a critically damped response (ζ = 1, ω = 15 rad/s) gives k<sub>p</sub> = 4.95 and k<sub>d</sub> = 0.504. That puts k<sub>p</sub> at about 6.4 times the critical gain, well into the stable region. (On the real pendulum, a bug in our code swapped k<sub>p</sub> and k<sub>d</sub>, so it wasn't perfectly stable upright, but it was much better than without control and resisted pushes well. The balancing video is on the [SparcBot page](../sparcbot-cruise-control/#lab-2-modeling-a-motor-and-balancing-a-pendulum).)

## Walking without motors

A passive dynamic walker walks down a gentle slope with no motors, sensors or controller. Each step it drops a little height, so gravity adds energy, and each heel strike is a collision that removes energy; a steady gait is where the two balance. It's really two pendulums: the stance leg is an inverted pendulum falling forward over the foot, and the swing leg is a hanging pendulum swinging from the hip. At heel strike they swap roles.

I used the **simplest walking model** (Garcia et al., 1998): straight rigid legs, a point mass at the hip, negligible foot masses, point feet, and no scuffing. After scaling time by √(ℓ/g), the slope γ is the only parameter, which means every change in behavior can be traced to it. Real walkers, including the original ones (McGeer, 1990) and mine, have curved feet, mass spread along the legs, and must physically clear the ground.

- **A hybrid system.** Walking alternates a smooth swing phase (the equations of motion) with an instantaneous jump at heel strike, when the swing foot reaches the slope (φ = 2θ).
- **Heel strike.** Positions stay the same but velocities jump. Angular momentum about the new contact point is conserved, and only the part of the hip's velocity across the new leg survives: θ̇⁺ = cos(2θ⁻) θ̇⁻. Longer steps lose more energy.
- **Poincaré map.** Instead of watching the motion continuously, I recorded the state (θ, θ̇) just after each heel strike. One step maps that state to the next, x<sub>n+1</sub> = P(x<sub>n</sub>), computed numerically. A steady gait is a fixed point of the map, and it's stable if both eigenvalues of the map's 2×2 Jacobian satisfy |λ| < 1, the discrete version of the pendulum's Re λ < 0.

## From steady steps to chaos

As the slope steepens, more energy goes in per step and the walker takes faster, longer steps. At γ ≈ 0.0151, one eigenvalue of the map passes through −1: errors flip sign every step and grow, and the gait starts **alternating long and short steps** (period doubling).

![Bifurcation diagram of the walker: stance angle after each of the last 128 heel strikes vs. slope, from period 1 through period 2 and 4 to chaos and falling](./media/walker-bifurcation.png)

Reading the bifurcation diagram left to right:

- **Period 1:** every step is the same.
- **γ ≈ 0.0151:** the branch splits in two, and long and short steps alternate.
- **γ ≈ 0.0177:** it splits again, into a four-step cycle.
- **γ ≈ 0.0183:** chaos. Steps never repeat, but the walker still walks.
- **γ ≈ 0.0190:** the walker falls, and no gait exists.

The original steady gait still exists past 0.0151 (dashed), but it's unstable, so the walker never stays on it. All of this happens on slopes of about 1°: the whole route from steady walking through chaos to falling spans less than 0.2°.

![Two walkers starting 10⁻⁸ rad apart: they converge in the steady and period-2 gaits, and diverge exponentially in the chaotic range](./media/sensitive-dependence.png)

In the chaotic range, two walkers that start 10⁻⁸ rad apart take completely different steps within about 50 steps, just like the logistic map. That's no coincidence: near each doubling, only one direction in the (θ, θ̇) plane matters, the eigenvector whose eigenvalue reaches −1. Errors in every other direction die out, so the walker's 2D map acts like a 1D map, and it follows the same universal period-doubling cascade.

<video class="loop" src="/files/passive-walker/videos/walker-slopes.mp4" autoplay muted loop playsinline preload="metadata" aria-label="Simulated walkers on three slopes (period 1, period 2, chaos), with the stance angle after each heel strike plotted on the right"></video>

## Keeping the walker upright

The **basin of attraction**, the set of post-heel-strike states that settle into the steady gait, is surprisingly thin. At γ = 0.009, the simulated walker recovers from a 0.0025 rad nudge to its stance angle, but a 0.003 rad nudge in the wrong direction makes it fall. That's why passive walkers are so finicky in real life: a bump or a slightly wrong launch pushes them out of the basin.

![Basin of attraction: starting states that keep walking (dark), fall forward, or fall backward](./media/basin.png)

Adding a motor at the hip, as with the pendulum's pivot, lets us measure (θ, θ̇) at each heel strike and choose a torque for the next swing, making the step slightly shorter or longer. That changes the Poincaré map itself: good corrections pull its eigenvalues back inside the unit circle, which widens the basin and can stabilize gaits that are unstable on their own. Wisse et al. show that even a simple hip spring makes the basin noticeably larger.

## What the pendulum taught me about walking

| | Pendulum | Walker |
|---|---|---|
| Steady behavior | Fixed point (upright, hanging) | Periodic gait: a fixed point of the Poincaré map |
| Stability test | Jacobian: Re λ < 0 | Jacobian of P: \|λ\| < 1 |
| Bifurcation parameter | Feedback gain k<sub>p</sub> | Slope γ |
| Bifurcation | Pitchfork at k<sub>p</sub> = mgℓ | Period doubling at γ ≈ 0.0151, then chaos |
| States that recover | Leaning vs. upright, depending on gain | Basin of attraction |
| Control | Feedback changes the vector field | Small corrections each step change P |

For a robot, "stable" isn't enough: we also want to know which states it can recover from, and to keep it inside that set. Being in a safe position isn't enough either, since speed matters too. A car inside its lane but drifting fast toward the edge is in a "safe" position, but it can't stop in time, so it's already unrecoverable. Safety-critical control turns this into a design goal: choose inputs that guarantee the state never leaves a safe set, even with disturbances and limited torque. Nonlinear dynamics gives the language for it (fixed points, stability, bifurcations and invariant sets), and robotics uses that language to build machines that walk, balance and stay safe.

The simplest walker has point feet, no scuffing and massless legs, yet it predicts real walker behavior. "All models are wrong, but some are useful." (George E. P. Box)

**Note on tools.** I used Claude to write and run the numerical simulation of the simplest walking model and to generate the figures and animations. The results were checked against the fixed point and period-doubling slope reported by Garcia et al. and the basin of attraction in Wisse et al. (2005).

**References.** Strogatz, *Nonlinear Dynamics and Chaos*; Garcia, Chatterjee, Ruina & Coleman (1998), "The Simplest Walking Model"; McGeer (1990), "Passive Dynamic Walking"; Schwab & Wisse (2001), "Basin of Attraction of the Simplest Walking Model"; Ott, Grebogi & Yorke (1990), "Controlling Chaos"; Iqbal, Zang, Zhu & Chen (2014), "Bifurcations and Chaos in Passive Dynamic Walking: A Review"; Tedrake, *Underactuated Robotics* (MIT course notes).

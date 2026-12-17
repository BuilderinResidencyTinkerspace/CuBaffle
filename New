# Cubaffle: A Deployable Optical Baffle for a 1U CubeSat

*How I went from a research paper and a hunch to a working 3-stage telescoping baffle, using a 3D printer, two micro servos and a Raspberry Pi, and everything that broke along the way.*

<!-- TODO: hero image or GIF of the baffle deploying inside the clear acrylic 1U box -->
<!-- TODO: link to the demo video -->

| | |
|---|---|
| **What it is** | A ground-based demonstrator of a deployable star-tracker baffle |
| **Travel** | 35 mm stowed → 80 mm deployed (45 mm stroke) |
| **Structure** | 3 nested 3D-printed tubes, 2 mm walls, 0.4 mm sliding clearance |
| **Actuation** | 2 × MG90S micro servos, eased (smoothstep) motion over 2.5 s |
| **Brains** | Raspberry Pi 5 + Pi Camera Module 3, Flask dashboard over Wi-Fi |
| **Chassis** | Laser-cut 2.88 mm clear acrylic, 10 × 10 × 10 cm (1U), 94.4 × 94.4 mm usable inside |
| **Built in** | A 10-week sprint at TinkerSpace, Kochi |
| **Status** | Works. One known flaw: the baffle twists slightly when deployed (see [The jam](#integration-week-the-jam)) |
| **Is it flight hardware?** | No. It is a mechanics and kinematics study |

## Contents

- [The spark](#the-spark)
- [Background: why a CubeSat needs a baffle](#background-why-a-cubesat-needs-a-baffle)
- [Scoping: from space hardware to a ground prototype](#scoping-from-space-hardware-to-a-ground-prototype)
- [The journey at a glance](#the-journey-at-a-glance)
- [Build log](#build-log)
  - [The box first](#the-box-first)
  - [Choosing the deployment mechanism](#choosing-the-deployment-mechanism)
  - [Sketches, numbers and clearances](#sketches-numbers-and-clearances)
  - [Can two tiny servos lift it?](#can-two-tiny-servos-lift-it)
  - [CAD without CAD skills](#cad-without-cad-skills)
  - [Printing and the assembly-order mistake](#printing-and-the-assembly-order-mistake)
  - [Electronics](#electronics)
  - [Software and the web dashboard](#software-and-the-web-dashboard)
  - [Integration week: the jam](#integration-week-the-jam)
- [Results: what works, what doesn't, what it proves](#results-what-works-what-doesnt-what-it-proves)
- [What I learned](#what-i-learned)
- [What's next](#whats-next)
- [Build it yourself](#build-it-yourself)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Repository structure](#repository-structure)
- [References and thanks](#references-and-thanks)

---

## The spark

I have been fascinated by CubeSats and small satellites for a long time. They are the rare corner of aerospace where one person with a laptop and a workbench can understand the whole machine.

When I joined the **Builder in Residence (Hardware Edition)** program at TinkerSpace in Kochi, I finally had the tools, the space and a deadline. What I did not have was a project. So I went looking, reading everything I could find on small-satellite payloads, and landed on a research paper about a **deployable conical optical baffle** for a small satellite (Yalagach et al., 2024).

The idea hooked me immediately. Star trackers, the cameras that tell a satellite which way it is pointing, need a long baffle to stay accurate. A CubeSat has almost no room to spare. The paper's answer is to keep the baffle folded for launch and extend it in orbit. It is a clean mechanical problem with a real optical reason behind it.

My plan: build my own version, small enough to fit inside a 1U CubeSat.

<!-- TODO (optional): photo of the notebook pages where I first wrote the plan down -->

## Background: why a CubeSat needs a baffle

### CubeSats in 30 seconds

A CubeSat is a standardised miniature satellite. The base unit, **1U**, is a 10 × 10 × 10 cm cube. Larger ones stack units (2U, 3U and so on). The idea started in 1999 at Stanford and Cal Poly, as a cheap, fast way for universities to get hands-on with space hardware using off-the-shelf parts. Because the cross-section is standard, any CubeSat can ride in a common launcher, the P-POD, which holds the satellite by its **rails**, four rails of at least 8.5 mm along the edges.

### Star trackers and stray light

A star tracker photographs the sky, matches the pattern of stars against a catalogue, and works out the satellite's orientation. The stars it needs to see are faint. The Sun, the Earth and the Moon are enormously brighter. If any of that light reaches the lens directly, the tracker is blinded. This is why every star tracker has a baffle.

### What a baffle does

An optical baffle is a tube (or cone) in front of the lens, lined with **vanes**: knife-edged rings, coated matte black. The design rule is simple:

- Light **inside** the camera's field of view must reach the lens unobstructed.
- Light from **outside** a stray-light exclusion angle must hit a vane, bounce, and lose energy on each bounce until almost nothing gets through.

Three numbers drive the design: the half-aperture `a`, the field-of-view half-angle `θ`, and the exclusion half-angle `α`.

For a conical baffle, the geometry in Yalagach et al. gives the length `L` and the front-opening radius `r`:

```
L = 2a / (tan α − tan θ)
r = L · (tan α + tan θ) / 2
```

(These fall out of two rays through the front rim: the field-of-view ray with slope `(r − a)/L = tan θ` and the exclusion ray with slope `(r + a)/L = tan α`. Subtract them and you get `L`.)

The important part is the denominator. As the exclusion angle `α` gets closer to the field-of-view angle `θ`, the required length explodes. Here is an illustration (these are example numbers, not my design's):

| Aperture half-width `a` | FoV half-angle `θ` | Exclusion half-angle `α` | Baffle length `L` |
|---:|---:|---:|---:|
| 5 mm | 10° | 30° | ~25 mm |
| 5 mm | 10° | 20° | ~53 mm |
| 5 mm | 10° | 15° | ~109 mm |

Tighter rejection means a much longer tube.

### The CubeSat squeeze

Better star trackers have bigger apertures, and the baffle length grows with the aperture until the baffle dominates the size of the whole instrument. A 1U CubeSat is only 100 mm long in total. That is the contradiction: *accuracy wants length, the launch vehicle gives you almost none.*

A **deployable baffle** resolves this. It stows short for launch and telescopes out once in orbit. CubeSats already deploy solar panels and antennas, but they rarely deploy optics, because optical alignment tolerances are tight. That is what makes this an interesting problem.

### Where my project sits

The paper goes further than the two equations above. It extends the geometry to nested, telescoping segments with real wall thickness and overlapping stop tabs, finds each vane position recursively, and estimates the mass of each segment. I studied that model closely. I did **not** implement it in this build. This project is the *mechanical* half of the problem: can I build a nested baffle that stows, deploys, repeats, and fits in 1U? The optical half (placing vanes, black coating) is the next step.

## Scoping: from space hardware to a ground prototype

My first week was spent deciding what this project could honestly be.

A real flight baffle needs a space-grade hold-down and release mechanism (HDRM), vibration and thermal-vacuum testing, and a budget that a solo builder does not have. I could spend ten weeks pretending to build that, or I could build something real and smaller.

So I downgraded the scope on purpose:

| In scope | Out of scope |
|---|---|
| Nested baffle that stows and deploys in a 1U envelope | Flight-qualified materials, outgassing, radiation |
| Repeatable, controllable deploy and stow | A one-shot release mechanism |
| Smooth, observable motion | Launch vibration and thermal testing |
| A way to measure the effect on stray light | Optimised vane geometry and black coatings |
| DIY materials and tools, low cost | CubeSat rails and P-POD compatibility |

This was not a retreat. It turned the project into something I could actually finish, and it kept the focus on the part I wanted to learn: mechanisms, tolerances and kinematics.

## The journey at a glance

| Week | Focus | What came out of it |
|---:|---|---|
| 1 | Scope | Decided to build a ground-based prototype with DIY tools |
| 2 | Literature | Studied Arnoux, Heinisch and Jolliffe, and Yalagach et al.; chose to design the mechanics first and add the optics afterwards |
| 3 | Trade study | Six mechanisms scored on ten weighted criteria; the direct servo arm won |
| 4 | CAD basics + chassis | Laser-cut a 1U acrylic box; 94.4 mm interior set the hard limit |
| 5 | Sketches + maths | 3 stages, 35 → 80 mm, stage radii, torque study |
| 6 | Onam + illness | A lost week; compressed the plan |
| 7 | Parametric CAD | Used an AI CAD agent to generate the four parts |
| 8 | Fabrication + electronics | Printed the baffle, fixed an assembly mistake, wired and tested the servos on a bench |
| 9 | Integration | Arms jammed in the rails; workaround; dashboard, smooth motion and final assembly |

## Build log

### The box first

I started with the chassis rather than the baffle, because it gave me the one constraint I could not negotiate.

I took a finger-joint box design from the open-source generator at [boxes.hackerspace-bamberg.de](https://boxes.hackerspace-bamberg.de/?language=en), edited the SVG in Inkscape, and laser-cut it from 2.88 mm clear acrylic. Taking the wall thickness into account (roughly 2.8 mm each side), the usable interior came to **94.4 × 94.4 mm**. Everything that followed had to fit inside that.

![The laser-cut clear acrylic 1U chassis](https://github.com/user-attachments/assets/fa64e68c-9858-4717-aa88-784f81df6f1b)

*The assembled 1U chassis. The clear acrylic means the mechanism is visible while it runs.*

**A deliberate shortcut: no rails.** The CubeSat Design Specification (Rev 14) requires rails at least 8.5 mm wide so the satellite slides out of a P-POD. Building them into a flat laser-cut box would have added a lot of structural complexity for no benefit on a ground prototype, so I left them out. It is a documented difference, not a hidden one.

![CubeSat rail requirement from the design specification](https://github.com/user-attachments/assets/d25befd6-b4c8-4af7-9b83-02d46c54a846)

*The rail requirement I chose to skip for this ground prototype.*

### Choosing the deployment mechanism

I did not want to pick a mechanism on gut feeling, so I ran a formal trade study. The brief was a mechanism that:

1. stows inside a 1U envelope,
2. deploys to full extension,
3. can be built and tested in about a week,
4. survives many deployment cycles.

**The six candidates**

1. Torsion spring + burn-wire release
2. Torsion spring + servo-driven pin puller
3. Torsion spring + solenoid latch
4. Torsion spring + servo-driven string release
5. Three-stage screw, mounted along the sides, driven by a motor
6. Direct servo arm

**The scoring.** Each was scored 1 to 5 on ten criteria, and each criterion carried a weight reflecting how much it mattered to *this* project:

| Criterion | Weight |
|---|---:|
| Buildability and testability | 5 |
| Repeatability | 5 |
| Stowed volume | 5 |
| Deployment-speed control | 4 |
| Energy consumption | 4 |
| Mechanical complexity | 4 |
| Control simplicity | 3 |
| Visual / demo clarity | 3 |
| Cost and availability | 2 |
| Safety | 2 |

**The result** (weighted score out of 185):

| Mechanism | Weighted | Normalised (of 5) |
|---|---:|---:|
| 6. Direct servo arm | 177 | 4.78 |
| 2. Servo pin puller | 152 | 4.11 |
| 3. Solenoid latch | 141 | 3.81 |
| 4. String release | 133 | 3.59 |
| 1. Burn wire | 124 | 3.35 |
| 5. Three-stage screw | 119 | 3.22 |

The direct servo arm won because it is simple, repeatable, compact and gives direct control of speed. Its one weak spot was energy use, because the servo supplies the deployment torque itself.

**Flight versus ground.** The study also made something clear. For a real satellite, a torsion spring with a burn wire or a pin puller is the right answer, being very compact and needing almost no electrical energy. But the burn wire is a one-shot device: replacing and re-tensioning it after every test would have turned each iteration into a chore. A ground demonstrator needs the opposite, a mechanism I can run fifty times in an afternoon. So the study gave me two answers: **direct servo arm for the demonstrator, torsion spring with pin puller or burn wire for a future flight model.**

The chosen design became a **dual-servo slotted lever** (a Scotch yoke): two servos on opposite sides, each arm carrying a small pin that rides in a slotted rail on the top plate. The servo's rotation becomes the plate's vertical motion, and the slot absorbs the sideways part of the arc.

### Sketches, numbers and clearances

Next, I put the ideas on paper. I drew top, side and bottom views of the stowed and deployed states, with real dimensions on everything.

![Hand sketches of the baffle and lifting mechanism, page 1](https://github.com/user-attachments/assets/f12fbdf4-88fa-4395-bc0f-06098ac76ec2)
![Hand sketches of the baffle and lifting mechanism, page 2](https://github.com/user-attachments/assets/c0e405b8-3007-4c70-9e7b-cf901722b646)
![Hand sketches of the baffle and lifting mechanism, page 3](https://github.com/user-attachments/assets/18a46867-fbfa-44df-9cde-d0d62f694495)

*Pen-and-paper sketches from week 5: stowed and deployed states, with dimensions.*

**Reversing the design order.** The classical way to design a baffle is *optics first*: use the field-of-view and exclusion-angle geometry to place the vanes, then build whatever structure holds them. For a nested telescoping design, that mathematics gets hard quickly, because wall thickness and overlapping stop tabs change every vane position. So I flipped it. I designed the mechanical structure first, around what I could reliably 3D print, and decided to fit the optical features inside those limits afterwards.

**The numbers.** I will be honest about one of them: the **35 mm stowed and 80 mm deployed** lengths were chosen fairly arbitrarily. They felt right for three stages inside a 94 mm box, and everything else was derived from them.

- **3 stages**, 35 mm stowed, 80 mm deployed, a **45 mm stroke**
- **2 mm wall thickness**
- **0.4 mm radial sliding clearance** between stages, chosen as a safe gap for FDM printing

Each stage's inner radius is the previous stage's outer radius plus the clearance:

| Stage | Inner radius | Outer radius | Inner Ø | Outer Ø |
|---|---:|---:|---:|---:|
| Innermost | 7.78 mm | 9.78 mm | 15.56 mm | 19.56 mm |
| Middle | 10.18 mm | 12.18 mm | 20.36 mm | 24.36 mm |
| Outermost | 12.58 mm | 14.58 mm | 25.16 mm | 29.16 mm |

(Check: 9.78 + 0.40 = 10.18, and 12.18 + 0.40 = 12.58.)

The outermost tube is only 29.16 mm across, so the baffle itself takes up very little of the 94.4 mm interior. The remaining space holds the servos, the camera and the wiring.

### Can two tiny servos lift it?

This was the biggest worry of the design phase, and it had two parts.

**1. Torque.** The servo arm is 80 mm long. To get a 45 mm stroke from it, the pin's height must change by 45 mm, and the pin's height is `arm length × sin(arm angle)`, so the sine of the arm angle has to change by 45/80 = 0.5625 over the sweep. The torque a servo needs is the load at its pin times the arm's horizontal reach, `F × ℓ × cos φ`. A long arm gives a good stroke but costs force. Datasheets for the MG90S quote a stall torque somewhere around 1.8 to 2.2 kg·cm depending on supply voltage, so I wrote a torque study (kept in `docs/`) to check the margin at 8 cm. It confirmed that the servos have enough strength to lift the stack.

<!-- TODO: add the key numbers from Baffle_Kinematics_and_Torque_Analysis.md (baffle mass, required torque, safety margin) -->

**2. Twist.** The servos sit on opposite sides. Any slight mismatch in how they push creates a twisting torque on the stack, and with only 0.4 mm of clearance, a tiny twist makes the printed layer lines catch, and the tubes jam.

My plan was to sand every segment very smooth, and add a drop of liquid dish soap between the stages as a lubricant. As it turned out, the sliding stages were never the real problem. I will come back to that.

### CAD without CAD skills

I got to week 7 with a full set of dimensions on paper and almost no practice in Fusion 360. Modelling interlocking telescoping tubes and offset rails by hand, in a sprint, was out of reach. So I treated CAD like code generation.

**The workflow:**

1. Write every dimension and clearance from my sketches as precise text constraints, down to the millimetre offset and the 0.40 mm gaps.
2. Use **Gemini** to turn those constraints into structured, unambiguous prompts.
3. Feed the prompts to an AI CAD agent, **Zoo Design Studio (ZooKeeper AI)**, which outputs parametric KCL scripts.
4. Export the models and import them into **Autodesk Fusion** to check that the assembly fits.
5. Print.

The AI did the translation from description to geometry. The engineering decisions (the dimensions, the clearances, the layout of the mechanism) were mine. The quality of the output was only as good as the quality of the specification I wrote, which is a useful lesson in itself.

<!-- TODO (optional): paste one of the actual prompts here as an example -->

**Four parts came out of it:**

| File | What it is |
|---|---|
| `main.kcl` | 94 × 94 mm, 8 mm thick base plate with two 35 × 35 mm recessed pockets that clamp the MG90 servos horizontally, no glue, with the splines aligned |
| `middle.kcl` | The free-floating middle telescoping tube |
| `topart.kcl` | The top plate and upper segment, with two 90 mm slotted rails matched to the diagonal servo layout |
| `arm.kcl` | The 80 mm servo arm, with a built-in 4 mm sliding pin for the rail |

All the models (`.kcl`, `.step`, `.stl`) are in the [`cad/`](cad/) folder.

### Printing and the assembly-order mistake

I printed the top plate with its upper segment, the middle segment, and the bottom plate with its lower segment. And the first assembly attempt failed.

In my design, the lower segment was fused straight onto the bottom plate. But the stages have overlapping retaining lips, so the middle segment could not be slid over the lower one. It was physically impossible to assemble.

**The fix:** print the lower segment as a separate part, slide the middle segment over it, nest the tubes, and only then super-glue the lower segment to the base plate. After that, the stack nested perfectly.

The lesson: **assembly order is a design parameter.** If I had stepped through the assembly in my head, part by part, I would have caught it on paper.

![The printed three-stage baffle, nested](https://github.com/user-attachments/assets/2b18a011-81c1-4b72-b65a-a64f09effdf0)
![The printed baffle and top plate](https://github.com/user-attachments/assets/daf272ca-30ca-4fd6-92eb-5de9c566553f)
![The fully nested structure](https://github.com/user-attachments/assets/86e4c5b2-5dd7-481d-8665-66b2cca969d5)

*The printed baffle, nested, with the top plate.*

**A note on colour.** An optical baffle should be matte black to absorb stray light. I only had a white spool, so everything is white for now. That is fine for proving the mechanics, but it means the optical results below should not be over-read.

<!-- TODO: add print settings (printer, layer height, infill, material) -->

### Electronics

**Power.** I first thought about running everything from a 3-cell LiPo, then dropped it. Servo stall currents can spike hard enough to brown out a Raspberry Pi, so the two MG90S servos got their own **4 × AA pack (6 V)**, and the Pi runs from its official power supply.

**Wiring.** Everything lives on a small perf board:

| From | To | Note |
|---|---|---|
| AA pack + (6 V) | Servo V+ (both) | Dedicated servo supply |
| AA pack − | Servo GND (both) **and** Pi pin 39 (GND) | Common ground is essential |
| Pi pin 32 (GPIO12, hardware PWM) | Servo signal (both) | Both servos mirror the same motion, so they share one signal |
| Pi 5 | Official power supply | Completely separate from the servo pack |

```mermaid
flowchart LR
    Phone["Phone / laptop browser"] -- Wi-Fi --> Flask["Flask dashboard (Pi 5)"]
    Cam["Pi Camera 3"] --> Flask
    Flask --> PWM["Hardware PWM (GPIO12)"]
    PWM --> S1["Servo 1"]
    PWM --> S2["Servo 2"]
    Pack["4×AA pack (6 V)"] --> S1
    Pack --> S2
    Pack -. common ground .- Flask
```

**Jitter-free PWM.** Software PWM makes servos twitch. To use the Pi's hardware PWM blocks, add this overlay to `/boot/firmware/config.txt` and reboot:

```
dtoverlay=pwm-2chan,pin=12,func=4,pin2=13,func2=4
```

**Known gap:** there is no power switch for the servos. They power up the moment the batteries go in.

I built and tested all of this on a separate bench first, so by the end of week 8 the electronics and the code worked perfectly, and the mechanism worked perfectly, but they had never met each other.

### Software and the web dashboard

**Version 1: a command-line state machine.** The first controller was a simple Python state machine that toggles between `STOWED` and `DEPLOYED`, using placeholder pulse widths. It also has a safety feature: it forces the servos back to the stowed position before the script exits.

**Calibration.** A tuning script found the real pulse widths: about **2300 µs for stowed** and **1600 µs for deployed**.

**Smooth motion.** At first the servos snapped from one position to the other, which is violent for a printed stack and hard to film. I replaced that with a **smoothstep S-curve**: instead of jumping, the pulse width is ramped over 2.5 seconds, so the servos accelerate gently, cruise, and decelerate gently.

```
s(t) = 3t² − 2t³,  for t from 0 to 1
pulse(t) = start + (end − start) · s(t)
```

The core idea in code (a simplified sketch, not the exact file):

```python
def smoothstep(t):
    return t * t * (3 - 2 * t)

def move(start_us, end_us, duration=2.5, steps=100):
    for i in range(steps + 1):
        s = smoothstep(i / steps)
        set_pulse_us(start_us + (end_us - start_us) * s)
        time.sleep(duration / steps)
```

**Version 2: a web dashboard.** I then wrapped the controller in a **Flask** web app that any device on the same Wi-Fi can open at `http://<pi-ip>:5000`. It has three tabs:

1. **Control**: Deploy and Stow buttons, and a live system log.
2. **Live Feed**: a real-time MJPEG stream from the Pi Camera 3, with a button to download the last 15 seconds of footage.
3. **Analysis**: captures one frame when the baffle is stowed and another when it is deployed, measures the mean brightness inside a predefined "glare" region, prints a plain-English verdict on whether stray light increased or dropped, and draws a heatmap of where the difference occurred.

![The Flask dashboard, analysis tab](https://github.com/user-attachments/assets/4b18fa8a-343e-48d6-8873-a45908c6aafd)

*The dashboard's analysis view.*

**How the analysis works:**

1. Capture a frame in the stowed state and another after deployment.
2. Crop both to the same glare region.
3. Compare the mean brightness of that region between the two frames.
4. Turn the difference into a verdict ("stray light dropped" or "increased").
5. Colour-map the pixel-by-pixel difference as a heatmap.

**What the analysis does and does not tell you.** The system has no position sensor, so the "after" frame is captured by waiting for the commanded 2.5 s motion to finish. That is open-loop timing. And since my baffle is white, with no vanes, the verdict demonstrates the *measurement pipeline*, not real optical performance. The pipeline is ready; the hardware to prove the optics is the next step.

### Integration week: the jam

By week 9 everything worked in isolation. I mounted the servos to the bottom plate and slotted the 80 mm arms into the rails on the top plate.

They jammed mid-stroke. Both servos stalled, and the whole mechanism locked.

I tried the obvious fix first: shorten the arms from 8 cm to 7.5 cm and tweak small dimensions. The binding persisted. It was clear the **rails themselves** needed a total redesign. But that meant reprinting the top plate, and I had no time left in the sprint.

**The workaround.** I bypassed the rails. The servo arms now push directly against the flat underside of the top plate. The result is a trade:

- ✅ It deploys and stows incredibly smoothly.
- ❌ Without the rails constraining it, the baffle twists slightly as it rises and sometimes sits at a small angle when fully deployed.

**My working hypotheses** for why the rails jammed (untested, and the first thing I would check in v2):

- **Over-constraint.** Two arms, each pinned in a slot, plus a stack with only 0.4 mm of clearance, means the geometry is trying to satisfy several constraints at once. Any small mismatch between the two servos (their phase, or the pin positions) has nowhere to go.
- **Slot clearance.** The 4 mm pin and the printed slot may simply have been too tight for FDM tolerances. The stage gaps got a clearance study; the slots probably deserved the same.
- **Arc versus line.** The pin sweeps an arc while the plate moves in a line, so the slot has to absorb the horizontal component along its whole length. Any small error is magnified toward the end of the stroke.

The week-5 plan assumed the sliding tubes were the risky part. The real risk was the interface between the actuator and the stack, which I only tested at the very end.

**Final assembly.** The Raspberry Pi 5, the Pi Camera (mounted underneath, looking up through the baffle), the servos and the printed baffle all went inside the clear 1U acrylic chassis. Only the AA pack and the Pi's power brick sit outside the box.

## Results: what works, what doesn't, what it proves

| | Status |
|---|---|
| Fits inside the 1U chassis (94.4 × 94.4 mm interior) | ✅ |
| 35 mm stowed → 80 mm deployed | ✅ |
| Repeatable deploy and stow, no consumable parts | ✅ |
| Smooth, eased motion (2.5 s S-curve) | ✅ |
| Wi-Fi control, live camera feed, one-click before/after analysis | ✅ |
| Constrained, straight travel | ⚠️ No: slight twist without the rails |
| Optical verification of stray-light rejection | ⚠️ Pipeline only: white plastic, no vanes |
| Flight-representative release mechanism | ❌ Out of scope |

**What it proves:** a three-stage telescoping baffle at this scale can be designed, printed, actuated and repeated with hobby-level tools, and that a designed-for-printing clearance of 0.4 mm works for the stages themselves.

**What it does not prove:** that the optical design works, or that the mechanism would survive launch and orbit.

## What I learned

- **Constrain first, optimise later.** Building the box first gave me a hard boundary that made every later decision easier.
- **Assembly order is a design parameter.** A part that cannot be put together is not a finished part.
- **At FDM tolerances, small errors cost a lot.** With 0.4 mm clearances, a tiny twist is enough to jam a stack.
- **Test the interface, not just the parts.** The tubes and the electronics each worked on their own. The failure sat where they met, and I found it in the last week.
- **Integrate early, even with a crude mock-up.** A cardboard-and-servo test in week 5 or 6 would have exposed the rail problem with time left to fix it.
- **AI is a good tool when the specification is good.** It turned a sketch into parametric CAD, but only because the dimensions and the constraints were mine and were precise.
- **Protect your timeline.** I lost a full week to the Onam break and illness. Having a plan to compress the schedule mattered more than pretending the week had not happened.
- **A workaround is better than a missed deadline, if you write it down honestly.**

## What's next

**Version 2 (mechanics and optics):**

- Redesign the slotted rails with realistic slot clearance, and reprint the top plate to restore the constraint and remove the twist.
- Reprint the baffle in **matte black** and run the glare analysis properly.
- Add **internal vanes** using the nested-segment geometry from Yalagach et al.
- Add a **power switch** for the servo supply.

**Toward a flight-style design:**

- Replace the servo arms with a **torsion spring and a servo pin puller** (or a burn-wire release), as the trade study suggested.
- Add CubeSat rails for P-POD compatibility.
- Add position feedback (a limit switch or a Hall sensor) instead of relying on timing.

## Build it yourself

### Components

| Component | Qty | Role |
|---|---:|---|
| Raspberry Pi 5 | 1 | Runs the controller and the dashboard |
| Raspberry Pi Camera Module 3 | 1 | Looks up through the baffle; live feed and analysis |
| MG90S micro servo | 2 | Deploy and stow |
| 4 × AA battery holder (6 V) | 1 | Dedicated servo supply |
| Raspberry Pi 5 official power supply | 1 | Powers the Pi separately |
| 2.88 mm clear acrylic sheet | 1 | Laser-cut 1U chassis |
| 3D printer filament (matte black recommended; PLA or PETG works) | | Baffle stages and plates |
| Perf board, jumper wires, M2.5 / M3 screws, super glue, liquid dish soap | | Wiring, mounting, lubrication |

<!-- TODO (optional): total cost in ₹ -->

### Steps

1. **Laser-cut the chassis** from the SVG in `cad/`.
2. **3D print** the parts from `cad/`. Print the lower segment **separately** from the bottom plate.
3. **Sand** every sliding surface smooth.
4. **Assemble**: slide the middle segment over the lower segment, nest the stages, then glue the lower segment to the bottom plate.
5. **Wire** the servos as in the [wiring table](#electronics) and enable hardware PWM, then reboot.
6. **Run the dashboard:**

```bash
cd code
python3 app.py   # TODO: replace with the actual dashboard filename
```

7. Open `http://<pi-ip>:5000` from any device on the same Wi-Fi.

## Troubleshooting

**The stages bind or stop mid-travel.** Sand the layer lines on the sliding surfaces and put a single drop of dish soap between the stages. Do not use Vaseline.

**The servos jitter.** Check that the PWM overlay is enabled and that you rebooted. Jitter usually means software PWM is being used instead of hardware PWM.

**The Pi resets when the servos move.** The servos must run from the separate 6 V pack with a shared ground. Do not power them from the Pi.

**The baffle sits at an angle when deployed.** This is the known limitation of the no-rail workaround (see [The jam](#integration-week-the-jam)).

## FAQ

**Is this flight hardware?** No. A flight system needs a qualified release mechanism and environmental testing. This is a ground demonstrator.

**Why not a torsion spring and burn wire, like a real satellite?** It is a better flight design, but a burn wire is one-shot. Replacing it after every test would have made iteration painfully slow.

**Why is the baffle white?** It was the only filament I had. A real baffle should be matte black. A black reprint is on the list.

**Why do the servos have their own battery?** Servo stall currents can brown out the Pi. A separate supply with a common ground avoids that.

**Does the glare analysis prove the baffle works?** Not yet. It proves the measurement pipeline. Proving the optics needs a black baffle with vanes.

## Repository structure

- [`docs/`](docs/): project overview, kinematics and torque analysis, trade study, and the weekly sprint logs
- [`code/`](code/): Python controller, hardware PWM and the Flask dashboard
- [`cad/`](cad/): 3D models (`.step`, `.kcl`, `.stl`) and the SVG for the laser-cut chassis

## References and thanks

- Yalagach et al. (2024). *Development of a deployable mechanism for a conical optical baffle for a small satellite.* Advances in Space Research. [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0273117723008931)
- Liu et al. (2021). *A compressed and high-accuracy star tracker with on-orbit deployable baffle for remote sensing CubeSats.*
- Arnoux (1996). *Star sensor baffle optimization: some helpful practical design rules.*
- Heinisch and Jolliffe (1971), on classical baffle design.
- [CubeSat Design Specification, Rev 14](https://static1.squarespace.com/static/5418c831e4b0fa4ecac1bacd/t/62193b7fc9e72e0053f00910/1645820809779/CDS+REV14_1+2022-02-09.pdf)
- [CubeSat.org](https://www.cubesat.org/cubesatinfo) and the [eoPortal CubeSat overview](https://www.eoportal.org/other-space-activities/cubesat-concept#advanced-features)
- Box generator: [boxes.hackerspace-bamberg.de](https://boxes.hackerspace-bamberg.de/?language=en)

Thank you to **TinkerSpace** and the Builder in Residence (Hardware Edition) program for the space, the tools and the deadline.

---

## About me

I'm Vaishnav, a recent B.Tech graduate in Electronics and Communication Engineering working across embedded systems, robotics, aerospace and computer vision. This project was my way of learning what it takes to take an idea from a research paper to hardware that moves.

<!-- TODO: add links (LinkedIn, email, portfolio) -->

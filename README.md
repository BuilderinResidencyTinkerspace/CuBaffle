# Cubaffle - Deployable Optical Baffle Demonstrator 
Star trackers on small satellites face an awkward trade-off. A long optical baffle blocks stray sunlight and makes the sensor more accurate, but a CubeSat has almost no spare volume. The usual answer is a baffle that stays packed down during launch and extends once the satellite is in orbit.
In this project, I built a ground-based demonstrator of exactly that: a 3-stage telescoping baffle that stows in 35 mm and deploys to 80 mm, driven by two micro servos, controlled by a Raspberry Pi 5, and packed inside a laser-cut 1U (10 × 10 × 10 cm) CubeSat chassis. A Pi Camera looks up through the baffle, and a Wi-Fi dashboard lets you deploy, stow, watch the live feed, and compare glare before and after deployment.
This is not flight hardware. A real hold-down and release mechanism needs aerospace budgets and environmental testing, so I scoped the build to a 10-week sprint, a DIY toolset, and a focus on the mechanics and kinematics.

## Repository Structure

- `docs/` — roject overview, mathematical kinematic models, and weekly sprint logs documenting the engineering process, trade studies, and troubleshooting.
- `code/` — Python firmware and scripts to run the hardware PWM, command-line interface, and the web-based visual analysis dashboard.
- `cad/` — 3D models (.step, .kcl, .stl) for the 3-stage telescoping baffle and servo mechanisms, plus the 2D vector file (.svg) for the laser-cut acrylic CubeSat chassis.

## Table of Contents
• What is a deployable optical baffle?
• Key features
• Components required
• Choosing the deployment mechanism
• Designing the baffle: kinematics and clearances
• The 1U chassis
• CAD: parametric design with an AI agent
• 3D printing and assembly
• Circuit and wiring
• Software and web dashboard
• Challenges faced
• Current limitations and future improvements
• Troubleshooting
• Conclusion 

## What is a deployable optical baffle?
An optical baffle is a tube, usually with internal vanes, mounted in front of a camera or telescope. Light from inside the field of view reaches the lens. Light from outside it, especially the Sun, has to bounce off the vanes and lose most of its energy before it can get close.
The catch is length. Better stray-light rejection needs a longer baffle, and in a CubeSat that length eats directly into the payload volume. A deployable baffle solves this by stowing compactly for launch and extending in orbit. CubeSats already use deployables for solar panels and antennas, but rarely for optics, because optical alignment tolerances are tight. That is what makes this a good problem to study.

### Key features
• Fits a 1U form factor: stows to 35 mm and deploys to 80 mm, a 45 mm stroke.
• Repeatable: a servo-driven mechanism that can deploy and stow as many times as you like, with no consumable release parts.
• Smooth motion: an eased (smoothstep) S-curve over 2.5 seconds instead of a sudden snap.
• Built-in verification: the dashboard captures a stowed frame and a deployed frame and reports whether stray light in a glare region increased or dropped.
• Wireless control: any phone or laptop on the same Wi-Fi can operate it.
• Low cost and printable: 3D-printed parts, MG90S servos, a Raspberry Pi, and a laser-cut acrylic box.

## Components required

- Compute & Optics: Raspberry Pi 5, Raspberry Pi Camera Module 3.
- Actuation: 2x MG90S Micro Servos.
- Power: 4x AA Battery Holder (supplying a dedicated 6V to servos), standard RPi 5 power supply.
- Chassis: 2.88mm transparent acrylic sheet (for laser cutting).
- Baffle: 3D Printer filament (Matte Black recommended for optical testing; PLA/PETG acceptable).
- Misc: Perf board, jumper wires, M2.5/M3 screws, super glue, liquid dish soap (for plastic lubrication).
## Choosing the deployment mechanism

Before drawing anything, I ran a formal trade study. Six candidate mechanisms were scored from 1 to 5 across ten weighted parameters, including buildability, repeatability, speed control, stowed volume, control simplicity, energy use, and mechanical complexity. Buildability, repeatability, and stowed volume carried the highest weight of 5.

The direct servo arm won comfortably, because it is simple, repeatable, compact, and gives direct control over speed. Its one weak spot was energy consumption, which scored 3.
For a flight model, the picture changes. A torsion spring with a burn wire or a servo pin-puller is far more compact and uses very little electrical energy. The burn wire is effectively one-shot, though. Replacing and re-tensioning it after every test would have made iteration painfully slow, so it was ruled out for the ground demonstrator.
The chosen design is a dual-servo slotted-lever (Scotch yoke) system. Two servos sit on opposite sides, and each arm carries a small pin that rides in a slotted rail on the top plate to push the baffle open and pull it closed.

## Designing the baffle: kinematics and clearances
The classic way to design a baffle is optics first: place the vanes using the field-of-view and exclusion-angle geometry from the literature (Arnoux, Heinisch and Jolliffe). For a nested, telescoping design, that math gets difficult quickly because of wall thickness and the overlapping stop tabs between stages.
So I reversed the order. I designed the mechanical structure first, sizing segment lengths, wall thickness, and sliding clearance around what I could reliably 3D print, and planned to add optical features within those limits afterward.
The final plan, worked out on paper and checked in a kinematics and torque study:
• 3 stages, 35 mm stowed, 80 mm deployed
• 2 mm wall thickness
• 0.4 mm sliding clearance between stages, chosen for FDM printing
• Stage radii (inner / outer): innermost 7.78 / 9.78 mm, middle 10.18 / 12.18 mm, outermost 12.58 / 14.58 mm
• Servo arm of 8 cm to produce the 4.5 cm vertical stroke
Two worries drove the design. First, whether two MG90 servos could lift the whole stack at that arm length. The torque study said yes. Second, because the servos sit on opposite sides, pushing up can introduce a twisting torque. With only 0.4 mm of clearance, even a slight twist makes 3D-printed layer lines catch and jam. My mitigation was to sand every segment very smooth and add a drop of dish soap between the stages.

## The 1U chassis
The body is a standard 10 × 10 × 10 cm cube. I generated a finger-joint box with an open-source box generator, edited the SVG in Inkscape, and laser-cut it from 2.88 mm transparent acrylic. After accounting for wall thickness, the usable interior is 94.4 × 94.4 mm. That is the hard boundary the stowed baffle has to fit inside.
The official CubeSat Design Specification requires rails of at least 8.5 mm along the edges so the satellite can slide out of a P-POD deployer. Adding rails to a flat laser-cut design would have added a lot of complexity for no benefit on a ground prototype, so I left them out. The clear acrylic also means the mechanism is visible while it runs.

## CAD: parametric design with an AI agent


I did not have the Fusion 360 muscle memory to model interlocking telescoping tubes and offset rails quickly enough for a sprint. So I treated CAD like code generation.
I wrote my Week 5 dimensions and clearances as precise, unambiguous text constraints, used Gemini to turn them into structured prompts, and fed those into an AI CAD agent (Zoo Design Studio) that outputs parametric KCL scripts. I then exported the models into Autodesk Fusion to check the assembly. Four parts came out of this:
1. main.kcl: a 94 × 94 mm, 8 mm thick base plate with 35 × 35 mm recessed pockets that clamp the MG90 servos without glue.
2. middle.kcl: the free-floating middle telescoping tube.
3. topart.kcl: the top plate and upper segment, with two 90 mm slotted rails for the Scotch yoke pins.
4. arm.kcl: an 80 mm servo arm with a built-in 4 mm sliding pin.

## 3D printing and assembly
I printed the top plate with its upper segment, the middle segment, and the bottom plate with its lower segment. The first assembly attempt failed. I had printed the lower segment fused to the base plate, but the overlapping retaining lips made it impossible to slide the middle segment over it.
The fix was to print the lower segment as a separate piece, slide the middle segment over it, nest the tubes, and only then super-glue the lower segment to the base plate. After that, the stack nested correctly.
I printed in white because it was the only spool I had. For real optical testing, the baffle should be matte black to absorb stray light, and I plan to reprint it in black.

## Circuit and wiring
The wiring is deliberately simple:
• Raspberry Pi 5: powered separately from its official power supply.
• Servos: powered from a dedicated 4×AA pack (6 V). I first considered a 3-cell LiPo and dropped the idea. Servo stall torque spikes can brown out or damage the Pi, so the servos get their own isolated supply.
• Common ground: the battery pack ground is tied to Pi pin 39.
• Signal: both servos mirror the same motion, so they share one hardware PWM signal from Pi pin 32.
• No power switch: the servos power up as soon as the batteries are inserted.
To get jitter-free motion, the Pi's hardware PWM blocks are enabled with this overlay in /boot/firmware/config.txt, followed by a reboot:
dtoverlay=pwm-2chan,pin=12,func=4,pin2=13,func2=4

## Software and web dashboard
The controller is written in Python. It started as a command-line state machine that toggles between STOWED and DEPLOYED, using placeholder PWM values and automatically forcing the servos back to stowed before the script exits. A tuning script found the real pulse widths: about 2300 µs for stowed and 1600 µs for deployed.
The final version is a Flask web dashboard, reachable at http://<pi-ip>:5000 from any device on the same Wi-Fi, with three tabs:
1. Control: Deploy and Stow buttons and a live system log.
2. Live Feed: a real-time MJPEG stream from the Pi Camera 3, with a button to download the last 15 seconds of footage.
3. Analysis: captures one frame when stowed and one when deployed, measures mean brightness in a predefined glare region, prints a plain-English verdict on whether stray light increased or dropped, and draws a heatmap of where the difference occurred.

Motion uses a smoothstep S-curve. Instead of snapping from one position to the next, the pulse width is ramped over 2.5 seconds, so the servos accelerate gently, cruise, and decelerate gently. That reduces shock on the printed parts, and it makes the deployment easy to see on camera.

## Challenges faced
• Assembly order: the fused lower segment made the stack impossible to assemble. Printing it separately fixed this.
• Rail jamming: in the final integration the arms jammed mid-stroke inside the slotted rails and stalled both servos. Shortening the arms from 8 cm to 7.5 cm did not fix it, and the rails clearly needed a full redesign.
• Time: a week was lost to the Onam break and illness, which squeezed CAD, printing, and electronics into a compressed schedule.
• CAD skills: manual modelling of nested tubes was too slow, which is why I used an AI agent to generate parametric code.

## Current limitations and future improvements
There was no time left to reprint the top plate, so I used a workaround. The servo arms now push directly against the flat underside of the top plate instead of riding in the rails. It deploys and stows smoothly, but with nothing constraining it, the baffle twists slightly as it rises and can sit at a small angle when fully deployed.
The next steps are:
• Redesign the slotted rails and reprint the top plate to restore the constraint and remove the twist.
• Reprint the baffle in matte black and run the glare analysis on it.
• Add optical vanes inside the stages once the mechanics are stable.
• Add a power switch for the servo supply.
• For a flight-style version, move to a torsion spring with a servo pin-puller or burn-wire release, and add the CubeSat rails.

## Troubleshooting
The stages bind or stop mid-travel. Sand the layer lines on the sliding surfaces and put a single drop of dish soap between the stages. Do not use Vaseline.
The servos jitter. Check that the PWM overlay is enabled and that you rebooted. Jitter usually means software PWM is being used instead of hardware PWM.
The Pi resets when the servos move. The servos must run from the separate 6 V pack with a shared ground. Do not power them from the Pi.
The baffle sits at an angle when deployed. This is the known limitation of the no-rail workaround. 

## Conclusion
This project shows that a deployable optical baffle can be explored with very modest tools. A trade study, careful clearance planning, an AI-assisted CAD workflow, and a simple servo mechanism produced a working 3-stage baffle inside a 1U chassis, with a dashboard to verify its effect. It is not flight hardware, and the twisting issue is the main thing still to fix, but it gives a solid base for a rail-guided, matte-black second version.







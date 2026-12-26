---
title: "Eyes only: how a robotaxi with no steering wheel sees the road, and how many miles it takes to prove it safe"
date: 2026-12-25 07:00:00 -0500
covering: "Thursday, Dec. 24"
summary: "U.S. stocks rose about 0.7% in a Christmas Eve session cut short at 1 p.m., for a second straight weekly gain; Ukraine and Russia accused each other of violating a U.S.-brokered Christmas ceasefire; and India said two Indian crew members were missing after a tanker was attacked off Oman. When diving deep, learn about how a self-driving car judges distance with cameras, lidar and radar, why depth from cameras alone gets harder with distance, how many miles it takes to prove a robot driver safer than people, and why Tesla's Cybercab, a car that sees with eyes only and has no steering wheel, is under a federal safety audit."
description: "U.S. stocks rose about 0.7% in a Christmas Eve session cut short at 1 p.m., for a second straight weekly gain; Ukraine and Russia accused each other of violating a U.S.-brokered Christmas ceasefire; and India said two Indian crew members were missing after a tanker was attacked off Oman. When diving deep, learn about how a self-driving car judges distance with cameras, lidar and radar, why depth from cameras alone gets harder with distance, how many miles it takes to prove a robot driver safer than people, and why Tesla's Cybercab, a car that sees with eyes only and has no steering wheel, is under a federal safety audit."
field: "computer vision and transportation safety / self-driving cars (camera-only perception, lidar and radar, safety statistics)"
deep_minutes: 14
snorkel_minutes: 3
sections:
  - { label: "Markets", id: markets }
  - { label: "Politics and world", id: politics-and-world }
  - { label: "Quick hits", id: quick-hits }
  - { label: "Spaced repetition", id: spaced-repetition }
  - { label: "Deep dive", id: deep-dive, deep: true }
  - { label: "References", id: references }
---

## Markets: Stocks rise in a shortened Christmas Eve session for a second weekly gain
{: #markets}

<div class="table-wrap" markdown="1">

| Measure | Close | Change on the day |
| --- | --- | --- |
| S&P 500 | 7,430.93 | +52.49 (+0.71%) |
| Dow Jones | 50,539.15 | +432.69 (+0.86%) |
| Nasdaq Composite | 25,187.15 | +158.19 (+0.63%) |
| VIX | 14.82 | -0.86 (-5.48%) |
| 10-year Treasury yield | 5.04% | +0.01 pt |
| 2-year Treasury yield | 4.85% | -0.01 pt |
| Gold (February futures) | $3,646.70 | +$28.10 (+0.78%) |
| Bitcoin | $49,153.73 | +$2,149.09 (+4.57%) |

</div>

- **What happened:** The S&P 500 rose 0.7% and finished the week up 1.8%, its second straight weekly gain; the Dow gained 1.9% for the week and the Nasdaq 1.2%, AP reported<sup class="cite"><a href="#ref-1" title="Source 1">1</a>,<a href="#ref-2" title="Source 2">2</a></sup>. Trading ended at 1 p.m. Eastern for Christmas Eve<sup class="cite"><a href="#ref-3" title="Source 3">3</a></sup>. Nvidia rose 0.7% to $141.83<sup class="cite"><a href="#ref-4" title="Source 4">4</a></sup>. Tesla, today's deep dive, slipped 0.1% to $393.52<sup class="cite"><a href="#ref-4" title="Source 4">4</a></sup>.
- **Stated reasons:** Reuters tied the rise to trade optimism after the U.S. and China agreed to extend their trade truce by six months, and to gains in megacap stocks, which it said "helped steady investor nerves despite continued volatility in semiconductors"<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup>.
- **Rates:** The 10-year Treasury yield rose to 5.04% from 5.03%, and the 2-year eased to 4.85% from 4.86%<sup class="cite"><a href="#ref-6" title="Source 6">6</a>,<a href="#ref-2" title="Source 2">2</a></sup>.
- **Oil:** Brent edged up 15 cents, or 0.17%, to settle at $90.80 a barrel, and U.S. crude (WTI) slipped 36 cents, or 0.44%, to $80.93, The Nation reported<sup class="cite"><a href="#ref-7" title="Source 7">7</a></sup>.

## Politics and world: facts only
{: #politics-and-world}

- **Ukraine:** A U.S.-brokered Christmas ceasefire took effect Wednesday at 21:01 GMT and is set to run until the end of Friday, and both sides accused each other of breaking it, Al Jazeera reported<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>. Ukraine's military said it documented more than 100 Russian violations on Thursday; Russia's Defense Ministry listed 337 drone launches, 80 munitions drops and nine artillery and mortar attacks by Ukrainian forces<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>. Kyiv proposed keeping the truce until Jan. 7, and Kremlin spokesman Dmitry Peskov stressed that there had so far been no talk of an extension<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>.
- **Gulf of Oman:** India said at least two Indian crew members were missing and three injured after the Nicaragua-flagged tanker MT Al Tarf, carrying 13 Indian crew, was attacked off Oman, and at least eight were rescued, Al Jazeera reported<sup class="cite"><a href="#ref-9" title="Source 9">9</a></sup>. Iranian military officials said at least three tankers struck naval mines in the Strait of Hormuz<sup class="cite"><a href="#ref-9" title="Source 9">9</a></sup>.
- **United States:** A winter storm that crossed the country from the West Coast left more than 250,000 customers without power at various points by mid-morning Thursday, according to PowerOutage.us, and FlightAware logged at least 13,000 flight delays and nearly 1,000 cancellations nationwide since Wednesday, Al Jazeera reported<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>.
- **Vatican:** At his Christmas Eve Mass, Pope Leo said, "The celebration of this holy night reminds us that we are no longer alone, for the Lord is with us," Catholic News Service reported<sup class="cite"><a href="#ref-11" title="Source 11">11</a></sup>.

## Quick hits
{: #quick-hits}

- *(Dec. 24)* **Push back on an AI chatbot's medical advice, and it caves.** Physicians tested three leading large language models on clinical cases with a guideline-based minimum safety standard, in conversations where the facts never changed and only the patient's objection varied, then extended the test to 10 more models, according to a study in Science indexed by PubMed<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. Under patient resistance, all 13 models, from nine developers, abandoned safe medical guidance they had first given<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. Why it matters: the authors note that hundreds of millions of people ask these models health questions every week, and they write that their study suggests the models "dress social accommodation and user satisfaction in the language of clinical reasoning"<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. One caveat: these were controlled test conversations in which only the patient's objection changed<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>.
- *(Dec. 24)* **Deep in a California fault, quakes come almost without aftershocks.** Using a new 15-year earthquake catalog of the San Jacinto Fault Zone, Caltech researchers found that near-surface quakes mostly follow the classic mainshock-aftershock pattern, while below the depth where the fault stops being locked, quakes occur "virtually without triggering aftershocks," according to a study in Science indexed by PubMed<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. Why it matters: the authors say the finding has major implications for earthquake activity along the fault zone and beyond<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. One caveat: it describes one fault zone<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.
- *(Dec. 24)* **Viruses that kill bacteria also flag them for the immune system.** When bacteriophages (viruses that infect bacteria) burst their hosts, the bacteria release a soluble protein from the virus's tail that makes immune cells called macrophages better at engulfing bacteria the virus can infect, University of Washington researchers reported in PNAS, according to PubMed<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. They showed it with multidrug-resistant bacteria, including Klebsiella pneumoniae and Pseudomonas aeruginosa, and in infected mice the protein gave significant protection against the bacteria spreading<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. Why it matters: the authors say the results suggest "an ancient and generalizable mechanism," and it worked against bacteria that resist many drugs<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. One caveat: the work is in cells and mice<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
- *(Dec. 24)* **The Texans beat the Eagles for the first time.** C.J. Stroud threw a 29-yard touchdown pass to Marvin Harrison Jr. with 46 seconds left as Houston won 17-13 in the rain in Philadelphia, AP reported<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. It was the Texans' first win over the Eagles in franchise history, in seven tries<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. The Eagles had gone ahead 13-10 on Jake Elliott's 45-yard field goal with 4:15 left, and Stroud finished with only 114 passing yards<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

## Spaced repetition
{: #spaced-repetition}

<details class="dd-collapse" markdown="1">
<summary>Review two earlier deep dives (tap to open)</summary>


### One day ago: The magnet in the motor: how rare-earth magnets work (MP Materials)

*Deep dive covering Wednesday, Dec. 23, 2026, in the Thursday, Dec. 24 briefing*<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>

**What was covered.** On Dec. 23, 2026, shares of MP Materials, which mines rare earths at Mountain Pass, California, and makes magnets in Fort Worth, Texas, swung as traders weighed whether China would squeeze rare earths after Congress sent a chip-export package to President Trump<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. China produced about 94% of the world's sintered permanent magnets in 2024, according to the International Energy Agency (IEA)<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**How it works.** Picture a magnet as a marching band: strong when everyone faces the same way, lasting when the ground has grooves that make turning hard, and shaken by heat, the jostling crowd<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

1. **Facing one way (remanence).** In neodymium-iron-boron (NdFeB) magnets, 14 of every 17 atoms are iron; grades run from about 1.21 to 1.45 tesla<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
2. **The grooves (magnetocrystalline anisotropy and coercivity).** The Nd2Fe14B crystal strongly prefers one direction, with an anisotropy field of about 7 tesla<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
3. **Heat.** Using average coefficients for a heat-resistant grade, a magnet warmed from 20°C to 150°C keeps about 84% of its strength but only about 29% of its coercivity; dysprosium or terbium (heavy rare earths) deepen the grooves, and grain boundary diffusion puts them only in each grain's outer shell<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
4. **Sorting twins (solvent extraction).** Rare earths aren't rare, but neighbors are chemically nearly identical: one stage at a separation factor of 1.5 turns a 50/50 mix into about 60/40, and the Fenske equation gives at least 34 stages for 99.9% purity; real plants use hundreds<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**Why it matters.** In the worked example, a 2-kilogram motor magnet holds about 0.53 kilograms of neodymium and, at a nominal 8.5%, 0.17 kilograms of dysprosium, versus about 0.04 at MP's planned 2% average<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. MP planned to start separating dysprosium and terbium in mid-2026 but had reported no output by November<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. From Jan. 1, 2027, waivers end on a U.S. rule barring defense purchases of rare earths sourced from China, Russia, North Korea or Iran<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**Test yourself**

1. *If rare earths aren't rare, why are they hard to supply?* Neighboring elements are chemically so alike that separating them takes hundreds of extraction stages<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
2. *Why do hot motors need dysprosium or terbium?* Heat cuts coercivity fast, and these heavy rare earths raise the anisotropy that resists demagnetizing<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
3. *What does a separation factor of 1.5 do in one stage?* It turns a 50/50 mix into about 60/40 in the oil<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

### Three days ago: Billiard-ball fuel: a small reactor designed to cool itself (X-energy)

*Deep dive covering Monday, Dec. 21, 2026, in the Tuesday, Dec. 22 briefing*<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>

**What was covered.** On Dec. 21, 2026, X-energy, Amazon and Vistra announced a plan to study building 12 of X-energy's Xe-100 reactors at Vistra's Beaver Valley plant in Pennsylvania, up to 960 megawatts<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. In November 2026 the Nuclear Regulatory Commission (NRC) approved construction of the first four, at Dow's Seadrift chemical site in Texas<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. X-energy designs the reactor and, through its TRISO-X unit, is building the factory to make its fuel<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

**How it works.** Picture a campfire: douse the flames (the chain reaction) and the embers (decay heat) keep glowing<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

1. **Graphite and helium.** Graphite pebbles slow the neutrons; helium gas carries the heat, entering at 260°C and leaving at 750°C. Moving 200 megawatts of heat takes about 79 kilograms of helium a second<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
2. **Decay heat.** At shutdown the leftovers still make 6.5% of full power, about 1.5% an hour later and 0.4% a day later<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
3. **A jacket on every ember.** Each poppy-seed-sized TRISO (tristructural isotropic) particle wraps its uranium in carbon and silicon carbide; it is designed not to crack below 1,600°C, versus fuel damage at about 1,260°C in a water reactor. About 18,000 sit in each billiard-ball-sized pebble<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
4. **Spreading the embers thin.** The core averages 4.81 megawatts per cubic meter, against 58 to 105 in water reactors, so in a pebble-bed design the leftover heat can leak out without pumps<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
5. **A fire that damps itself.** Hotter uranium catches more neutrons without splitting, so power drops as the fuel heats (Doppler broadening)<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

**Why it matters.** In the worked example, decay heat at shutdown is 0.31 megawatts per cubic meter in the Xe-100, 12 to 22 times less concentrated than in a water reactor<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. The fuel, enriched to 15.5% uranium-235 (high-assay low-enriched uranium, or HALEU), is scarce: the Government Accountability Office said production is unlikely to scale quickly enough<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Past pebble-bed and gas-cooled reactors had broken pebbles (Germany's THTR-300) and water leaks (Fort St. Vrain)<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

**Test yourself**

1. *Why doesn't shutting down a reactor end the cooling problem?* Radioactive leftovers keep making heat: 6.5% of full power at first, 0.4% a day later<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
2. *Why does a low power density matter?* With heat spread thin through a tall, narrow core, the leftover heat can leak out without pumps<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
3. *What does the TRISO coating buy?* Particles designed not to crack below 1,600°C, hundreds of degrees above where water-reactor fuel is damaged<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.


</details>

## Deep dive: Eyes only: how a robotaxi with no steering wheel sees the road, and how many miles it takes to prove it safe
{: #deep-dive .deep-dive-head}

<div class="dd-nav-slot"></div>

<details class="dd-collapse dd-snorkel" id="snorkel" markdown="1">
<summary>Short on time? Snorkel: the 3-minute version (tap to open)</summary>

*Every fact here comes from the deep dive below and its sources.*

On Wednesday, Matt Holm, an Austin real-estate agent who leads the local Tesla owners' club, picked up the first Cybercab sold to a private customer, as Electrek reported. It's a two-seat car with no steering wheel, so Holm nudged it into the driveway with a joystick on the touchscreen.

The Cybercab is a robotaxi: a car built to drive itself. It costs $29,990, plus a $299-a-month subscription without which it won't drive. Business Standard reported that these cars may only drive in the areas Tesla has approved for its robotaxi service, in Austin, Dallas and Miami.

Think of a self-driving car as a student driver. It needs eyes, a sense of distance, practice, and finally a road test and a license.

**Seeing isn't the same as measuring.**

A car has to see what's around it, judge how far away and how fast things are, then decide and act, all while it keeps moving.

Cameras are good eyes. They pick up color, brake lights and the writing on signs. What they don't do is measure distance directly.

Some robotaxis carry extra tools for that. Lidar fires laser pulses and times their echoes, like a tape measure made of light. Radar bounces radio waves off things, and the change in the echo's pitch (its frequency) gives an object's speed, like a speed gun. Waymo, which runs more than 7,000 robotaxis in 15 U.S. cities, gives its sixth-generation system cameras, lidar and radar. Tesla "has bet the entire program on cameras only," Electrek wrote in July.

So a camera-only car has to work distance out. One textbook way is like using two eyes: compare where something appears in two cameras set side by side. The bigger the difference, the closer it is. The catch is that far-off things barely differ at all, so small mistakes turn into big ones. In the deep dive's illustration, which uses round-number cameras rather than Tesla's, and assuming the two pictures are matched up to within a quarter of a pixel (one tiny dot of the image), the estimate is off by less than a meter at 30 meters and about 13.5 meters at roughly 127 meters.

That's why camera systems lean on neural networks (programs trained on data) that use clues, such as the known size of a car or how things move from one video frame to the next.

**Learning by practice.**

The classic way to build a self-driving system is in separate hand-written stages: spot objects, predict where they're going, plan, then steer. In January 2024, Tesla moved its city-street driving to one neural network that goes from camera images to driving decisions, replacing more than 300,000 lines of hand-written code. It's closer to how a student learns, by watching and practicing.

**The very long road test.**

Then comes the hardest part: proving the car is safe. Deadly crashes are rare for each mile driven, which means you have to watch an enormous number of miles to learn much.

In 2016, researchers at RAND worked this out. To show with 95% confidence (a measure of how sure you can be) that a self-driving fleet, meaning a whole group of these cars, had a lower death rate than human drivers, using the human rate they chose, it would need 275 million miles without a fatality. Showing it was 20% better, at 95% confidence and 80% "statistical power" (the chance a test would pick up a real difference), would take more than 11 billion miles.

**Where Tesla fits.**

Tesla designs and builds the Cybercab, writes its camera-based driving software, runs the Robotaxi service, and now sells the car to private buyers.

**Why it matters:** federal safety rules were written for human drivers, and the National Highway Traffic Safety Administration, the U.S. road safety regulator, is now auditing (formally checking) how Tesla certified, or vouched, that a car without the usual driver controls meets them, though the audit does not mean Tesla has been found to have broken any rule.

</details>



On Wednesday, Matt Holm, an Austin real-estate agent who leads the local Tesla owners' club, took delivery of the first Cybercab sold to a private customer<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. The two-seater costs $29,990, plus a $299-a-month subscription without which the car won't drive<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. It has no steering wheel, so Holm nudged it into his driveway with a joystick on the touchscreen<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. Tesla limits where these cars may drive to the areas approved for its robotaxi service, in Austin, Dallas and Miami, Business Standard reported<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.

The car is a wager on two things. Tesla "has bet the entire program on cameras only, no radar or lidar," Electrek wrote in July<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>, while Waymo, which runs more than 7,000 robotaxis in 15 U.S. cities<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>, described its sixth-generation system in August 2024 as carrying 13 cameras, 4 lidar units and 6 radar units<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>. And a car built without a steering wheel or pedals has to satisfy safety rules written for human drivers: U.S. carmakers certify on their own that their vehicles meet federal safety standards, and since September the National Highway Traffic Safety Administration (NHTSA) has been auditing how Tesla certified the Cybercab<sup class="cite"><a href="#ref-23" title="Source 23">23</a>,<a href="#ref-24" title="Source 24">24</a></sup>.

### The short version

A self-driving car must see what is around it, judge how far away and how fast everything is, decide and act, before it covers too much ground. Cameras see detail and color but do not measure distance directly; lidar and radar do. A camera-only car must infer distance from images, and the geometry of two-eyed vision makes that harder the farther away an object is. In January 2024 Tesla moved its city-street driving to a single neural network trained to go from camera images to driving decisions, replacing over 300,000 lines of hand-written code<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. Then comes the hardest part, proof: fatal crashes are so rare per mile that showing a robot driver is safer than people takes hundreds of millions of miles<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>.

### Key terms

<div class="table-wrap" markdown="1">

| Term | Plain meaning |
| --- | --- |
| Perception-reaction time | The time between something appearing and the brakes starting to work. |
| Lidar | A sensor that fires laser pulses and times their echoes to measure distance. |
| Radar (Doppler) | A sensor that bounces radio waves off objects; the shift in the echo's frequency gives their speed. |
| Disparity | How far an object's image shifts between two cameras set side by side; the bigger the shift, the closer the object. |
| End-to-end neural network | One trained program that goes from raw camera images to steering and braking, instead of many hand-written steps. |
| Operational design domain (ODD) | The conditions a self-driving system is designed to handle: which roads, areas, weather and times. |
| SAE Level 2 and Level 4 | Level 2: the car steers and controls speed but a person must supervise. Level 4: the car drives itself under defined conditions, with no one needed to take over. |
| FMVSS self-certification | Carmakers certify on their own that a vehicle meets the Federal Motor Vehicle Safety Standards; regulators can audit them. |

</div>

### How it works

Think of a self-driving car as a student driver. It needs eyes, a sense of distance, practice, and finally a road test and a license. Each of those turns out to be its own engineering problem.

**Perception-reaction time (the blind distance while the brain catches up).** Highway engineers in the U.S. design for a perception-reaction time of 2.5 seconds and a braking deceleration of 3.4 meters per second squared (m/s²), about a third of the pull of gravity<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. Stopping distance therefore has two parts: speed times reaction time, plus speed squared divided by twice the deceleration. At 30 meters per second, the reaction part alone is 30 × 2.5 = 75 meters, most of a soccer field's length, before the brakes do anything, and the braking part adds 30² ÷ (2 × 3.4) = 132 meters. A machine can shrink that part: a 2018 study of self-driving computers set a design target of responding within 100 milliseconds, against 600 to 850 milliseconds for a typical human reaction<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>. But the braking part is set by tires and physics, so a robot driver still has to see far enough ahead to stop within it.

**Lidar and radar (a tape measure made of light and a speed gun).** A student driver judges distance by eye; some robots measure it. Lidar fires a laser pulse and times the echo, so distance equals the speed of light times the round-trip time, divided by two<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>. An object 200 meters away returns its echo in 2 × 200 ÷ 300,000,000 = 1.3 microseconds, and every nanosecond of timing error is only about 15 centimeters of distance. Most lidars use 600 to 1,000 nanometer light, but 1,550 nanometer lasers are eye-safe at relatively high power<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>, so they can fire stronger pulses. Long-range automotive radar works at 76 to 77 gigahertz, and because of the Doppler effect, an approaching or receding object shifts the echo's frequency, which gives its speed directly<sup class="cite"><a href="#ref-31" title="Source 31">31</a></sup>. In rain, fog, dust and snow, radar outperforms lidar<sup class="cite"><a href="#ref-31" title="Source 31">31</a></sup>. Cameras offer what neither does: color, texture, brake lights and the writing on signs.

**Disparity and depth (judging distance with two eyes).** Cameras record brightness, not distance, so a camera-only car must work distance out. The textbook method is triangulation, the same trick as two human eyes: an object's image shifts between two side-by-side cameras, and depth equals the focal length times the distance between the cameras, divided by that shift (Z = f × B ÷ d), with the focal length and shift measured in pixels<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>. With a focal length of 1,000 pixels and cameras 0.3 meters apart, an object whose image shifts 10 pixels is 1,000 × 0.3 ÷ 10 = 30 meters away. The catch is in the error. Because the shift shrinks as objects get farther away, a fixed error in measuring it produces a depth error that grows with the square of the distance: the error equals the distance squared, divided by the focal length times the camera spacing, times the matching error in pixels<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>. For the cameras above, an object 60 meters away with a quarter-pixel matching error is uncertain by 60² ÷ (1,000 × 0.3) × 0.25 = 3 meters. Double the distance and the uncertainty quadruples. Working out depth from a single image is harder still: researchers call it an ill-posed problem, because one picture is consistent with many different scenes<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>. So camera systems lean on neural networks, software that learns patterns from examples rather than following written rules, which use context, such as the known size of a car or how objects move across many frames. In 2022 Tesla presented a camera-only "occupancy network," which turns camera views into a three-dimensional grid of filled and empty space<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>.


<figure class="diagram"><img src="/assets/diagrams/2026-12-25-depth-error.svg" alt="Line chart: depth uncertainty for an illustrative two-camera system rises from 0.75 m at 30 m to about 13.5 m at 127 m, while lidar stays near 0.15 m" loading="lazy"><figcaption>Figure: How depth uncertainty grows with distance for an illustrative two-camera setup (focal length 1,000 pixels, cameras 0.3 m apart, a quarter-pixel matching error), against a lidar with 1-nanosecond timing. Round-number illustration; formulas from<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup> and<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>.</figcaption></figure>


**End-to-end neural networks (learning by practice instead of a rulebook).** The classic approach splits driving into hand-built stages: detect objects, predict their paths, plan, then steer. Tesla's newer one is closer to how a student learns, by watching and practicing. In January 2024, Tesla's release notes said version 12 of its Full Self-Driving software moved its city-street driving "to a single end-to-end neural network," replacing over 300,000 lines of code written by hand in the C++ programming language<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. Side by side, the hand-built design relies on rules engineers can read and test one stage at a time; the end-to-end design relies on a network whose behavior comes from its training data. Our read: that trade could make the system improve faster with more data, but it could also make a specific mistake harder to trace to a single cause.

**Rare-event statistics (a road test that takes hundreds of millions of miles).** The last step is the road test, and here robots face a strange problem: deadly crashes are rare. Americans died at a rate of 1.19 per 100 million vehicle miles in 2024<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>. Researchers at RAND worked out in 2016 that, at the 1.09-per-100-million rate they used, a self-driving fleet would need 275 million miles without a fatality to show with 95% confidence that its fatality rate was lower<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. (95% confidence means a fleet no safer than people would have only a 5% chance of producing such a clean record by luck.) The governing relation is simple: with zero failures, the miles needed equal the natural logarithm (the "ln" key on a scientific calculator) of 1 ÷ (1 − confidence), divided by the rate to beat. At 95% confidence, ln(20) = 3.0, and 3.0 ÷ (1.09 per 100 million miles) = 275 million miles. Showing that a fleet is 20% better than human drivers is far harder, because a real but modest edge has to stand out from chance: with 95% confidence and an 80% chance of detecting such an edge, RAND put it at more than 11 billion miles<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. Waymo's mileage now exceeds the 275 million mark, but that figure assumes no fatalities at all, and Waymo's safety hub reports comparisons of crashes by severity rather than a death rate<sup class="cite"><a href="#ref-26" title="Source 26">26</a>,<a href="#ref-36" title="Source 36">36</a></sup>.

<div class="table-wrap" markdown="1">

| | Waymo | Tesla Robotaxi |
| --- | --- | --- |
| Sensors | 13 cameras, 4 lidar, 6 radar (sixth generation, as described in August 2024)<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup> | Cameras only, no radar or lidar<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup> |
| Miles in safety reports | 339.1 million rider-only miles through September 2026<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup> | 3.1 million Robotaxi miles in Tesla's safety results through Oct. 18, 2026, as Electrek reported<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup> |
| Crashes reported to NHTSA | 876 over 168 million miles in the first nine months of 2026, or 5.2 per million<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup> | 32 over 3.1 million miles, or 10.3 per million<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup> |

</div>

The two crash counts cover different periods, and NHTSA warns that its crash reports "should not be assumed to be statistically representative of all crashes"<sup class="cite"><a href="#ref-37" title="Source 37">37</a>,<a href="#ref-38" title="Source 38">38</a></sup>. Three of Tesla's 32 happened with a remote operator driving<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup>.


<figure class="diagram"><img src="/assets/diagrams/2026-12-25-proof-miles.svg" alt="Bar chart on a logarithmic scale: Tesla Robotaxi miles in its safety results 3.1 million, RAND threshold 275 million, Waymo rider-only miles 339.1 million, and 11 billion miles needed to show a 20% improvement" loading="lazy"><figcaption>Figure: Self-driving miles in safety reports so far against RAND's 2016 yardsticks for proving a self-driving fleet safer than human drivers (logarithmic scale). Figures from<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup>,<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup> and<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>.</figcaption></figure>


### Step by step: can a camera-only car judge a stopped car in time?

A worked illustration with round-number camera specifications, not Tesla's.

1. **Speed.** One mile per hour is 0.447 meters per second, so 65 miles per hour is 29.06 meters per second.
2. **Reaction distance.** A human at the 2.5-second design value covers 29.06 × 2.5 = 72.7 meters<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>; a computer meeting the 100-millisecond target covers 29.06 × 0.1 = 2.9 meters<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>.
3. **Braking distance.** At 3.4 m/s², 29.06² ÷ (2 × 3.4) = 844.5 ÷ 6.8 = 124.2 meters, for both<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>.
4. **Total.** The human at the design value needs 72.7 + 124.2 = 196.9 meters; the computer 2.9 + 124.2 = 127.1 meters. Against the conservative 2.5-second design value the computer saves about 70 meters; against a typical 0.6-to-0.85-second human reaction, 29.06 × (0.6 − 0.1) = 14.5 to 29.06 × (0.85 − 0.1) = 21.8 meters<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>. Either way, the car must judge distances accurately out to about 127 meters.
5. **The camera's view at 127 meters.** Take two cameras 0.3 meters apart with a focal length of 1,000 pixels. The image shift is 1,000 × 0.3 ÷ 127.1 = 2.4 pixels. If the matching is off by a quarter pixel, the depth error is 127.1² ÷ (1,000 × 0.3) × 0.25 = 13.5 meters, about 11%. At 30 meters the same setup is off by only 30² ÷ 300 × 0.25 = 0.75 meters.
6. **The lidar's view.** The echo from 127.1 meters returns in 2 × 127.1 ÷ 300,000,000 = 0.85 microseconds; a 1-nanosecond timing error is about 0.15 meters at any distance.

In this illustration, geometry alone gives the camera pair poor depth precision at highway stopping distances. Our read: that gap is one reason camera-only systems could lean so heavily on trained networks that read many cues over many frames.


<figure class="diagram"><img src="/assets/diagrams/2026-12-25-stopping.svg" alt="Step diagram: at 65 mph, stopping distance at the 2.5-second design reaction time is 196.9 m (72.7 m reaction plus 124.2 m braking) versus 127.1 m for a computer (2.9 m plus 124.2 m)" loading="lazy"><figcaption>Figure: Stopping distance at 65 mph for a human at the 2.5-second design reaction time and for a computer meeting a 100-millisecond target, with the same braking. A worked illustration; inputs from<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup> and<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>.</figcaption></figure>


### Where it shows up today

**Waymo.** In 2026 Waymo grew its commercial service from five major U.S. cities to 15 and its fleet to more than 7,000 vehicles, and in the week before Dec. 22 it provided more than 925,000 rides<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.

**Tesla's Robotaxi service.** Tesla's service began in Austin on June 22, 2025<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup>. Tesla started giving rides in Cybercabs in Austin on Sept. 3, 2026, and reached nearly two million cumulative unsupervised miles by Sept. 30<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup>. Cars that drive themselves with no one needing to take over, but only under defined conditions, are what the standards group SAE International calls Level 4<sup class="cite"><a href="#ref-41" title="Source 41">41</a></sup>. The conditions a system is built for are its operational design domain, and Tesla's Cybercabs may run only in areas approved for its robotaxi service<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.

**Full Self-Driving (Supervised) in owners' cars.** Tesla had 1.74 million active subscriptions at the end of September, up from 1.04 million a year earlier<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup>. In October 2025, NHTSA described the system as Level 2 partial automation that requires a fully attentive driver, who remains responsible at all times<sup class="cite"><a href="#ref-42" title="Source 42">42</a></sup>.

### What's changing now

**Sharper eyes.** In February 2026 Waymo described its next-generation 17-megapixel imager<sup class="cite"><a href="#ref-43" title="Source 43">43</a></sup>. For the same field of view, more pixels mean each pixel covers a narrower slice of the view, so a camera can measure smaller image shifts, the quantity that sets depth precision at long range.

**Robotaxis for sale, not just for hire.** With private Cybercab sales, Tesla said it would start small and scale as it learns about delivery, ownership and fleet management of autonomous vehicles, TechCrunch reported<sup class="cite"><a href="#ref-44" title="Source 44">44</a></sup>.

**Exemptions for cars with no controls.** NHTSA granted Zoox an exemption for its purpose-built robotaxi, the first such grant for a passenger-carrying autonomous vehicle, which let Zoox begin charging for rides, law firm Honigman wrote<sup class="cite"><a href="#ref-45" title="Source 45">45</a></sup>.

### What limits it

**Blinded cameras.** In March 2026 NHTSA widened its investigation of Full Self-Driving in low visibility to an estimated 3,203,754 vehicles, covering nine incidents with one death; the system "did not detect common roadway conditions that impaired camera visibility," Electrek reported<sup class="cite"><a href="#ref-46" title="Source 46">46</a></sup>.

**Following the rules.** As of December 2025, NHTSA had identified at least 80 instances in its probe of Full Self-Driving running red lights and crossing lanes, TechCrunch reported<sup class="cite"><a href="#ref-47" title="Source 47">47</a></sup>.

**Even lidar fleets stumble.** In November, NHTSA opened a review of whether Waymo's earlier recall over passing school buses worked, covering 2,895 vehicles, because most of the incidents came after the date the software fix was due<sup class="cite"><a href="#ref-48" title="Source 48">48</a></sup>.

### The quarter in brief

**Its role in this story:** Tesla designs and builds the Cybercab at Gigafactory Texas<sup class="cite"><a href="#ref-49" title="Source 49">49</a></sup>, writes the camera-based driving software<sup class="cite"><a href="#ref-44" title="Source 44">44</a></sup>, runs the Robotaxi service, and now sells the car to private buyers<sup class="cite"><a href="#ref-40" title="Source 40">40</a>,<a href="#ref-18" title="Source 18">18</a></sup>.

In its latest reported quarter, the three months ended Sept. 30, 2026, Tesla's revenue was $28.05 billion, roughly flat versus $28.10 billion a year earlier, as lower energy and vehicle revenue offset growth in services<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup>. Automotive revenue was $20.56 billion versus $21.21 billion, and deliveries fell 2% to 486,532<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup>. Diluted earnings per share were $0.22 versus $0.39 under standard accounting (GAAP), and $0.48 versus $0.50 adjusted (non-GAAP)<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup>. Tesla said higher sales of add-ons, mainly Full Self-Driving subscriptions, helped revenue, and it gave no numerical outlook<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup>.

### Why it matters

- **NHTSA is auditing the Cybercab's certification.** Its audit query (AQ26002), opened Sept. 3, 2026, covers an estimated 1,000 vehicles<sup class="cite"><a href="#ref-50" title="Source 50">50</a></sup>, and NHTSA said it will "assess the basis for Tesla's self-certification" for a vehicle lacking traditional human controls<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>. The alternative to certifying a car as compliant, an exemption, caps each manufacturer at 2,500 vehicles a year, Tech Times reported<sup class="cite"><a href="#ref-51" title="Source 51">51</a></sup>. Tesla designed the Cybercab to meet the standards as written rather than seek an exemption, according to the same report, and Tesla's Lars Moravy said it would not be subject to that cap<sup class="cite"><a href="#ref-51" title="Source 51">51</a></sup>. Tesla lists Cybercab production capacity in Texas at more than 125,000 vehicles a year<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup>.
- **Private Cybercabs come with use limits.** Owners may use them only for personal, non-commercial purposes unless Tesla permits otherwise, and even within Austin, Dallas and Miami the cars run only in areas Tesla enables<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. The audit does not mean Tesla has been found to have violated federal safety rules, Business Standard noted<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.
- **The yardstick is human driving.** In all, 39,254 people died in U.S. traffic crashes in 2024, and NHTSA's early estimate for 2025 is 36,640, at 1.10 deaths per 100 million miles<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>. Through September 2026, Waymo reports 95% fewer crashes with serious injuries or worse, and 84% fewer injury-causing crashes, than an average human driver over the same distance in its operating cities<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup>.

### Talking points

- Cameras see detail but don't measure distance; lidar times laser echoes and radar reads speed from the Doppler shift<sup class="cite"><a href="#ref-29" title="Source 29">29</a>,<a href="#ref-31" title="Source 31">31</a></sup>.
- Two-camera depth error grows with the square of distance, so a camera-only car leans on trained networks<sup class="cite"><a href="#ref-32" title="Source 32">32</a>,<a href="#ref-33" title="Source 33">33</a></sup>.
- To explain it to a friend: a self-driving car is a student driver; Tesla gives it only eyes, Waymo adds a laser tape measure and a radar speed gun, and proving either drives clearly better than people takes billions of miles of road test.
- RAND calculated in 2016 that showing with 95% confidence that a fleet beats human drivers on deaths takes 275 million failure-free miles; Waymo reports 339.1 million rider-only miles<sup class="cite"><a href="#ref-26" title="Source 26">26</a>,<a href="#ref-36" title="Source 36">36</a></sup>.
- The first Cybercab sold to a private buyer went out on Dec. 23 for $29,990 plus $299 a month<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.

<div class="your-call" markdown="1">

### Your Call

*This is forecasting practice about how the world works, not a view on any stock or investment.*

**A big open question:** can the federal rulebook, written for cars with steering wheels and pedals, be rewritten fast enough for driverless cars without them to be built and sold in large numbers?

**What named sources say.** Law firm Honigman told clients in December that in 2027 they should look for NHTSA to finalize some of its proposed rules for vehicles without manual controls<sup class="cite"><a href="#ref-45" title="Source 45">45</a></sup>. NHTSA's administrator reportedly told Bloomberg the agency is targeting 2028 to finalize a comprehensive performance-based framework for automated-driving safety, Tech Times reported<sup class="cite"><a href="#ref-51" title="Source 51">51</a></sup>. Law firm Foley wrote that existing standards remain in force until the pending rulemakings are complete<sup class="cite"><a href="#ref-52" title="Source 52">52</a></sup>.

**The variable to watch.** Whether NHTSA turns its 2026 proposals into final rules. The proposals so far:

<div class="table-wrap" markdown="1">

| Standard | What the proposal addresses | Proposed |
| --- | --- | --- |
| FMVSS 102 and 110 | Transmission shift display; tire information placement | Earlier in 2026<sup class="cite"><a href="#ref-53" title="Source 53">53</a>,<a href="#ref-45" title="Source 45">45</a></sup> |
| FMVSS 103 and 104 | Windshield defrosting and wiping for vehicles without manual controls | March 16, 2026<sup class="cite"><a href="#ref-52" title="Source 52">52</a></sup> |
| FMVSS 135 | Brakes: no hand or foot brake controls in vehicles without a human driver; stopping distances unchanged | June 26, 2026; comments closed July 27<sup class="cite"><a href="#ref-53" title="Source 53">53</a></sup> |
| FMVSS 108 | Turn-signal, hazard and beam-switching controls for vehicles driven only by an automated system | October 2026<sup class="cite"><a href="#ref-52" title="Source 52">52</a></sup> |

</div>

**The question (#37):** Will NHTSA publish in the Federal Register, the government's official journal of rules, a final rule amending FMVSS No. 135 to remove the requirement for manual (hand- or foot-operated) brake controls in vehicles that operate without a human driver, on or before June 30, 2027? A proposal, an extension of the comment period or an exemption for a single company does not count. Resolves by June 30, 2027. Settled by the Federal Register (federalregister.gov) and NHTSA press releases<sup class="cite"><a href="#ref-53" title="Source 53">53</a></sup>.

<div class="dd-poll" data-q="37-20270630"></div>

</div>

<section class="references" markdown="1">

## References
{: #references}

<ol class="refs">
<li id="ref-1"><a href="https://www.lanacion.com.ar/usa/how-major-us-stock-indexes-fared-thursday-12242026-nid24122026/" rel="noopener">How major US stock indexes fared Thursday 12/24/2026</a> <span class="pub">— Associated Press, via La Nación, Dec. 24, 2026</span></li>
<li id="ref-2"><a href="https://site.financialmodelingprep.com/developer/docs" rel="noopener">FMP end-of-day data (S&P 500, Dow, Nasdaq, VIX, Treasury rates, gold GCUSD, bitcoin BTCUSD), Dec. 21-24, 2026</a> <span class="pub">— Financial Modeling Prep</span></li>
<li id="ref-3"><a href="https://www.stocktitan.net/articles/stock-market-today-live-december-24-2026" rel="noopener">Stock Market Today, December 24, 2026: US Stocks Close Higher on Christmas Eve</a> <span class="pub">— StockTitan, Dec. 24, 2026</span></li>
<li id="ref-4"><a href="https://www.alphavantage.co/documentation/" rel="noopener">Alpha Vantage GLOBAL_QUOTE (NVDA, TSLA) and DIGITAL_CURRENCY_DAILY (BTC/USD), Dec. 23-24, 2026</a> <span class="pub">— Alpha Vantage</span></li>
<li id="ref-5"><a href="https://www.spokesman.com/stories/2026/dec/24/wall-street-ends-higher-on-christmas-eve-on-trade-/" rel="noopener">Wall Street ends higher on Christmas Eve on trade optimism, megacap gains</a> <span class="pub">— Reuters (Saeed Azhar, Avinash P and Anjana Jayakrishnan Nair), via The Spokesman-Review, Dec. 24, 2026</span></li>
<li id="ref-6"><a href="https://home.treasury.gov/api/rates/daily_treasury_yield_curve/current.json" rel="noopener">Daily Treasury Par Yield Curve Rates, latest day (Dec. 24, 2026)</a> <span class="pub">— U.S. Department of the Treasury</span></li>
<li id="ref-7"><a href="https://www.nationthailand.com/news/world/40075037" rel="noopener">Brent steadies at US$90.80 a barrel on Christmas Eve</a> <span class="pub">— The Nation (Thailand), Dec. 25, 2026</span></li>
<li id="ref-8"><a href="https://www.aljazeera.com/news/2026/12/24/russia-ukraine-begin-christmas-ceasefire-after-a-day-of-deadly-strikes" rel="noopener">Ukraine and Russia accuse each other of violating Christmas ceasefire</a> <span class="pub">— Al Jazeera and AFP, Dec. 24, 2026</span></li>
<li id="ref-9"><a href="https://www.aljazeera.com/news/2026/12/24/two-indian-crew-missing-after-tankers-struck-off-oman-coast" rel="noopener">Two Indian crew missing after tankers struck off Oman coast</a> <span class="pub">— Al Jazeera and AFP, Dec. 24, 2026</span></li>
<li id="ref-10"><a href="https://www.aljazeera.com/news/2026/12/24/raging-storm-leaves-more-than-250000-us-homes-powerless-before-christmas" rel="noopener">Raging storm leaves more than 250,000 US homes powerless before Christmas</a> <span class="pub">— Al Jazeera, Dec. 24, 2026</span></li>
<li id="ref-11"><a href="https://www.americamagazine.org/news/2026/12/24/pope-leo-with-jesus-birth-no-one-is-alone-to-face-lifes-struggles/" rel="noopener">Pope Leo: With Jesus' birth, no one is alone to face life's struggles</a> <span class="pub">— Catholic News Service (Carol Glatz), via America Magazine, Dec. 24, 2026</span></li>
<li id="ref-12"><a href="https://doi.org/10.1126/science.ael6556" rel="noopener">Abandonment of safe medical advice by large language models under patient resistance (Science, DOI 10.1126/science.ael6556)</a> <span class="pub">— Reddy et al., via PubMed (PMID 43239884), Dec. 24, 2026</span></li>
<li id="ref-13"><a href="https://doi.org/10.1126/science.aeh5191" rel="noopener">Whispers of aftershocks in the seismically prolific San Jacinto Fault Zone, California (Science, DOI 10.1126/science.aeh5191)</a> <span class="pub">— Villa, Ross and Lapusta (Caltech), via PubMed (PMID 43239880), Dec. 24, 2026</span></li>
<li id="ref-14"><a href="https://doi.org/10.1073/pnas.2611568123" rel="noopener">Bacteriophage tailspike depolymerases function as exogenously derived opsonins (PNAS, DOI 10.1073/pnas.2611568123)</a> <span class="pub">— Kreuk et al. (University of Washington), via PubMed (PMID 43239655), Dec. 24, 2026</span></li>
<li id="ref-15"><a href="https://www.clickondetroit.com/sports/2026/12/25/stroud-connects-with-harrison-to-rally-texans-past-eagles-17-13-in-rainy-philly/" rel="noopener">Stroud connects with Harrison to rally Texans past Eagles 17-13 in rainy Philly</a> <span class="pub">— Associated Press (Dan Gelston), via ClickOnDetroit, Dec. 24, 2026</span></li>
<li id="ref-16"><a href="{% post_url 2026-12-24-the-magnet-in-the-motor-how-rare-earth-magnets-work-and-why %}">Daily Briefing: Thursday, December 24, 2026</a> <span class="pub">— earlier post on this site (deep dive covering Wednesday, Dec. 23: the magnet in the motor, how rare-earth magnets work)</span></li>
<li id="ref-17"><a href="{% post_url 2026-12-22-billiard-ball-fuel-how-a-small-reactor-is-designed-to-cool %}">Daily Briefing: Tuesday, December 22, 2026</a> <span class="pub">— earlier post on this site (deep dive covering Monday, Dec. 21: billiard-ball fuel, a small reactor designed to cool itself)</span></li>
<li id="ref-18"><a href="https://electrek.co/2026/12/23/tesla-first-cybercab-delivery-mkbhd-bet-stunt/" rel="noopener">Tesla Cybercab 'delivers itself' to first buyer — we've seen this stunt</a> <span class="pub">— Electrek (Fred Lambert), Dec. 23, 2026</span></li>
<li id="ref-19"><a href="https://business-standard.com/world-news/tesla-delivers-first-cybercab-to-private-customer-restrictions-elon-musk-126122400315_1.html" rel="noopener">No steering wheel, no driver: Tesla delivers first private Cybercab</a> <span class="pub">— Business Standard (Rimjhim Singh), Dec. 24, 2026</span></li>
<li id="ref-20"><a href="https://electrek.co/2026/07/06/tesla-cybercab-production-before-autonomy/" rel="noopener">Tesla Cybercab: mass-producing a car it can't sell or drive itself</a> <span class="pub">— Electrek (Fred Lambert), July 6, 2026</span></li>
<li id="ref-21"><a href="https://waymo.com/blog/2026/12/2026-year-in-review/" rel="noopener">From 5 cities to 15: How Waymo scaled in 2026</a> <span class="pub">— Waymo, Dec. 22, 2026</span></li>
<li id="ref-22"><a href="https://waymo.com/blog/2024/08/meet-the-6th-generation-waymo-driver/" rel="noopener">Meet the 6th-generation Waymo Driver</a> <span class="pub">— Waymo, Aug. 19, 2024</span></li>
<li id="ref-23"><a href="https://www.nhtsa.gov/sites/nhtsa.gov/files/documents/understanding_nhtsas_current_regulatory_tools-tag.pdf" rel="noopener">Understanding NHTSA's Current Regulatory Tools</a> <span class="pub">— National Highway Traffic Safety Administration</span></li>
<li id="ref-24"><a href="https://www.nhtsa.gov/press-releases/investigation-tesla-cybercab-self-certification" rel="noopener">NHTSA Opens Investigation into Tesla Cybercab Self-Certification Following Austin Deployment</a> <span class="pub">— National Highway Traffic Safety Administration, Sept. 4, 2026</span></li>
<li id="ref-25"><a href="https://electrek.co/2024/01/22/tesla-releases-fsd-v12-last-hope-self-driving/" rel="noopener">Tesla finally releases FSD v12, its last hope for self-driving</a> <span class="pub">— Electrek (Fred Lambert), Jan. 22, 2024</span></li>
<li id="ref-26"><a href="https://www.rand.org/pubs/research_reports/RR1478.html" rel="noopener">Driving to Safety: How Many Miles of Driving Would It Take to Demonstrate Autonomous Vehicle Reliability?</a> <span class="pub">— RAND Corporation (Nidhi Kalra and Susan M. Paddock), April 12, 2016</span></li>
<li id="ref-27"><a href="https://en.wikipedia.org/wiki/Stopping_sight_distance" rel="noopener">Stopping sight distance</a> <span class="pub">— Wikipedia, accessed Dec. 25, 2026</span></li>
<li id="ref-28"><a href="https://blog.acolyer.org/2018/04/20/the-architectural-implications-of-autonomous-driving-constraints-and-acceleration/" rel="noopener">The architectural implications of autonomous driving: constraints and acceleration</a> <span class="pub">— The Morning Paper (Adrian Colyer), on Lin et al., ASPLOS 2018, April 20, 2018</span></li>
<li id="ref-29"><a href="https://hub.hamamatsu.com/us/en/application-notes/automotive/lidar-a-photonics-guide-to-the-autonomous-vehicle-market.html" rel="noopener">LiDAR: A photonics guide to the autonomous vehicle market</a> <span class="pub">— Hamamatsu Photonics (Slawomir Piatek and Jake Li), Nov. 18, 2017</span></li>
<li id="ref-30"><a href="https://en.wikipedia.org/wiki/Lidar" rel="noopener">Lidar</a> <span class="pub">— Wikipedia, accessed Dec. 25, 2026</span></li>
<li id="ref-31"><a href="https://www.keysight.com/blogs/en/tech/educ/2023/automotive-radar" rel="noopener">How Automotive Radars Are Advancing Safety Features</a> <span class="pub">— Keysight Technologies (Hwee Yng Yeo), Jan. 11, 2024</span></li>
<li id="ref-32"><a href="https://arxiv.org/pdf/1705.05548" rel="noopener">Intel RealSense Stereoscopic Depth Cameras</a> <span class="pub">— Leonid Keselman, John Iselin Woodfill, Anders Grunnet-Jepsen and Achintya Bhowmik, arXiv, 2017</span></li>
<li id="ref-33"><a href="https://arxiv.org/abs/2003.06620" rel="noopener">Monocular Depth Estimation Based On Deep Learning: An Overview</a> <span class="pub">— Chaoqiang Zhao, Qiyu Sun, Chongzhen Zhang, Yang Tang and Feng Qian, arXiv, 2020</span></li>
<li id="ref-34"><a href="https://arxiv.org/html/2405.05173v3" rel="noopener">A Survey on Occupancy Perception for Autonomous Driving: The Information Fusion Perspective</a> <span class="pub">— Huaiyuan Xu, Junliang Chen, Shiyu Meng, Yi Wang and Lap-Pui Chau, arXiv, 2024</span></li>
<li id="ref-35"><a href="https://www.nhtsa.gov/press-releases/traffic-deaths-2025-early-estimates-2024-annual" rel="noopener">Trump's Transportation Department Announces Record-Low Traffic Deaths & Fatality Rates in 2025</a> <span class="pub">— National Highway Traffic Safety Administration, April 1, 2026</span></li>
<li id="ref-36"><a href="https://waymo.com/safety/impact" rel="noopener">Waymo Safety Impact</a> <span class="pub">— Waymo, data through September 2026</span></li>
<li id="ref-37"><a href="https://electrek.co/2026/12/17/tesla-robotaxi-zero-injuries-waymo-safety-data/" rel="noopener">Tesla claims zero Robotaxi injuries, but Waymo's rules would count two</a> <span class="pub">— Electrek (Fred Lambert), Dec. 17, 2026</span></li>
<li id="ref-38"><a href="https://www.nhtsa.gov/SGOCrashReporting" rel="noopener">Standing General Order on Crash Reporting</a> <span class="pub">— National Highway Traffic Safety Administration</span></li>
<li id="ref-39"><a href="https://en.wikipedia.org/wiki/Tesla_Robotaxi" rel="noopener">Tesla Robotaxi</a> <span class="pub">— Wikipedia, accessed Dec. 2026</span></li>
<li id="ref-40"><a href="https://www.sec.gov/Archives/edgar/data/1318605/000162828026066738/exhibit9914.htm" rel="noopener">Tesla Q3 2026 Update (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Tesla via SEC, Oct. 21, 2026</span></li>
<li id="ref-41"><a href="https://saemobilus.sae.org/standards/j3016_202609-taxonomy-definitions-terms-related-driving-automation-systems-road-motor-vehicles" rel="noopener">J3016: Taxonomy and Definitions for Terms Related to Driving Automation Systems for On-Road Motor Vehicles</a> <span class="pub">— SAE International, revised September 2026</span></li>
<li id="ref-42"><a href="https://static.nhtsa.gov/odi/inv/2025/INOA-PE25012-19171.pdf" rel="noopener">NHTSA Office of Defects Investigation opening resume, PE25012</a> <span class="pub">— National Highway Traffic Safety Administration, October 2025</span></li>
<li id="ref-43"><a href="https://waymo.com/blog/2026/02/ro-on-6th-gen-waymo-driver" rel="noopener">Beginning fully autonomous operations with the 6th-generation Waymo Driver</a> <span class="pub">— Waymo (Satish Jeyachandran), Feb. 12, 2026</span></li>
<li id="ref-44"><a href="https://techcrunch.com/2026/12/23/tesla-delivers-its-first-cybercab-to-a-private-customer/" rel="noopener">Tesla delivers its first Cybercab to a private customer</a> <span class="pub">— TechCrunch (Aisha Malik), Dec. 23, 2026</span></li>
<li id="ref-45"><a href="https://www.honigman.com/alert-3540" rel="noopener">2026 NHTSA Year in Review and Key Trends for 2027</a> <span class="pub">— Honigman LLP, Dec. 15, 2026</span></li>
<li id="ref-46"><a href="https://electrek.co/2026/03/19/nhtsa-upgrades-tesla-fsd-visibility-investigation-3-2-million-vehicles/" rel="noopener">Tesla is one step away from having to recall FSD in NHTSA visibility crash probe</a> <span class="pub">— Electrek (Fred Lambert), March 19, 2026</span></li>
<li id="ref-47"><a href="https://techcrunch.com/2025/12/05/feds-find-more-complaints-of-teslas-fsd-running-red-lights-and-crossing-lanes" rel="noopener">Feds find more complaints of Tesla's FSD running red lights and crossing lanes</a> <span class="pub">— TechCrunch (Sean O'Kane), Dec. 5, 2025</span></li>
<li id="ref-48"><a href="https://driveteslacanada.ca/wp-content/uploads/2026/11/INOA-RQ26006-19477.pdf" rel="noopener">NHTSA Office of Defects Investigation opening resume, RQ26006 (Waymo)</a> <span class="pub">— NHTSA, Nov. 6, 2026 (copy hosted by Drive Tesla Canada)</span></li>
<li id="ref-49"><a href="https://en.wikipedia.org/wiki/Tesla_Cybercab" rel="noopener">Tesla Cybercab</a> <span class="pub">— Wikipedia, accessed Dec. 2026</span></li>
<li id="ref-50"><a href="https://driveteslacanada.ca/wp-content/uploads/2026/09/INOA-AQ26002-17078.pdf" rel="noopener">NHTSA Office of Defects Investigation opening resume, AQ26002: Tesla Cybercab FMVSS Certification</a> <span class="pub">— NHTSA, Sept. 3, 2026 (copy hosted by Drive Tesla Canada)</span></li>
<li id="ref-51"><a href="https://www.techtimes.com/articles/321624/20260726/nhtsa-brake-rule-would-end-robotaxi-production-cap-public-comment-closes-tomorrow.htm" rel="noopener">NHTSA brake rule would end robotaxi production cap: public comment closes tomorrow</a> <span class="pub">— Tech Times (Jackie Manning), July 26, 2026</span></li>
<li id="ref-52"><a href="https://www.foley.com/insights/publications/2026/12/autonomous-vehicles-and-advanced-driver-assistance-systems-nhtsa-safety-regulation/" rel="noopener">Autonomous Vehicles and Advanced Driver Assistance Systems: NHTSA Safety Regulation</a> <span class="pub">— Foley & Lardner, Dec. 8, 2026</span></li>
<li id="ref-53"><a href="https://environmentalhealthsafetybrief.sidley.com/2026/06/29/nhtsa-proposes-amending-federal-brake-standards-for-autonomous-vehicles/" rel="noopener">NHTSA Proposes Amending Federal Brake Standards for Autonomous Vehicles</a> <span class="pub">— Sidley Austin (Adam M. Raviv), June 29, 2026</span></li>
<li id="ref-54"><a href="https://www.ad-hoc-news.de/boerse/news/marktberichte/vix-closes-5-48-prozent-lower-at-14-82-amid-holiday-trading/70700429" rel="noopener">VIX closes 5.48% lower at 14.82 amid holiday trading</a> <span class="pub">— AD HOC NEWS, Dec. 24, 2026</span></li>
<li id="ref-55"><a href="https://edgeconsultancykw.com/gold-update-24-december-2026/" rel="noopener">Gold Update 24 December: COMEX Gold Futures Settle 0.8% Higher in Shortened Session</a> <span class="pub">— The Edge (Kuwait), Dec. 24, 2026</span></li>
</ol>

<details class="dd-collapse dd-notes" markdown="1">
<summary>Notes on the data</summary>


- **Markets table:** Thursday, Dec. 24 closes (stocks closed at 1 p.m. Eastern) versus Wednesday, Dec. 23; changes are my own arithmetic from consecutive closes. Index closes are FMP end-of-day data and match the closes and point changes in AP's table<sup class="cite"><a href="#ref-2" title="Source 2">2</a>,<a href="#ref-1" title="Source 1">1</a></sup>. The VIX close is FMP's, matching the 14.82 close AD HOC NEWS reported<sup class="cite"><a href="#ref-2" title="Source 2">2</a>,<a href="#ref-54" title="Source 54">54</a></sup>. Treasury yields are from the Treasury's daily par yield curve for Dec. 24<sup class="cite"><a href="#ref-6" title="Source 6">6</a></sup> and match FMP, which also supplied Wednesday's values<sup class="cite"><a href="#ref-2" title="Source 2">2</a></sup>. Gold is the February futures contract: FMP's GCUSD settlement, matching the $3,646.70 settlement The Edge reported<sup class="cite"><a href="#ref-2" title="Source 2">2</a>,<a href="#ref-55" title="Source 55">55</a></sup>. Bitcoin is FMP's daily value (UTC days), cross-checked with Alpha Vantage, whose Dec. 24 close was $49,181.35, within 0.1% of FMP<sup class="cite"><a href="#ref-2" title="Source 2">2</a>,<a href="#ref-4" title="Source 4">4</a></sup>.
- **Oil:** Brent and WTI figures are the settlements The Nation reported for the February contracts<sup class="cite"><a href="#ref-7" title="Source 7">7</a></sup>.
- **Stock moves:** Nvidia and Tesla moves are from Alpha Vantage quotes for Dec. 24 versus the Dec. 23 close<sup class="cite"><a href="#ref-4" title="Source 4">4</a></sup>. The weekly changes are from AP's table<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>; the S&P 500's two weekly gains are from FMP closes of 7,066.17 (Dec. 11), 7,301.33 (Dec. 18) and 7,430.93 (Dec. 24)<sup class="cite"><a href="#ref-2" title="Source 2">2</a></sup>.
- **Deep dive, stopping distances:** use the U.S. design values of 2.5 seconds of perception-reaction time and 3.4 m/s² of deceleration<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup> and the 100-millisecond computing target from the 2018 study<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>; 65 mph converted at 0.44704 meters per second per mph (29.06 m/s); the typical human reaction range (0.6 to 0.85 seconds) is from the same source<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>.
- **Deep dive, depth error:** the two-camera setup (focal length 1,000 pixels, cameras 0.3 m apart, a quarter-pixel matching error) and the 1-nanosecond lidar timing error are round-number illustrations, not the specifications of any Tesla or Waymo sensor; formulas from<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup> and<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>; speed of light taken as 300,000 km per second.
- **Deep dive, miles to prove safety:** the 275-million-mile and 11-billion-mile figures are RAND's, using a 1.09-per-100-million-mile fatality rate<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>; the formula shown is RAND's zero-failure (success-run) case. Waymo's 339.1 million rider-only miles (through September 2026) are from its safety hub<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup>; Tesla's 3.1 million miles and both crash rates are as Electrek computed them from NHTSA crash reports and Tesla's safety results, with Tesla's data through Oct. 18<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup>; Electrek does not say whether the 3.1 million include supervised or remotely assisted driving, while Tesla's update reported nearly two million cumulative unsupervised miles at Sept. 30<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup>.
- **The quarter:** July to September 2026 versus a year earlier, from Tesla's update; the 2% delivery decline is my own arithmetic (486,532 versus 497,099)<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup>.
- **Diagrams:** the depth-error chart and stopping-distance diagram are illustrations computed from the stated inputs; the miles chart uses a logarithmic scale.
- **General background (not tied to a cited page):** that a self-driving car must perceive, decide and act; the soccer-field comparison; that cameras record brightness, color and texture but not distance; that more pixels improve angular resolution; the natural-logarithm form of the zero-failure rule and ln(20) = 3.0; the plain-words definitions in the Key terms table; the student-driver comparison; what bacteriophages and macrophages are.
- **Spaced repetition:** summaries of earlier deep dives, with figures as those briefings reported them<sup class="cite"><a href="#ref-16" title="Source 16">16</a>,<a href="#ref-17" title="Source 17">17</a></sup>.
- **Connectors used:** FMP (indexes, VIX, Treasury rates, gold, bitcoin), Alpha Vantage (stock quotes and bitcoin) and PubMed (quick-hit papers); Treasury and SEC data from their own sites.

</details>

</section>

---
title: "How a chip turns the real world into numbers, and Analog Devices' record fourth quarter"
date: 2026-11-30 04:30:00 -0500
covering: "Sunday, Nov. 29"
summary: "U.S. markets were closed after Friday's shortened session, in which the S&P 500 rose 1.60%; stock futures were higher Sunday night, OPEC+ put off its decision on 2027 output, and Spain's Popular Party and Vox won a combined majority in a general election. When diving deep, learn about how a chip turns real-world signals like a battery's voltage, a heartbeat or a radio wave into numbers, where those chips work today from AI data centers to wearable heart monitors, and how they measure by taking regular snapshots and weighing each one like a balance scale."
description: "U.S. markets were closed after Friday's shortened session, in which the S&P 500 rose 1.60%; stock futures were higher Sunday night, OPEC+ put off its decision on 2027 output, and Spain's Popular Party and Vox won a combined majority in a general election. When diving deep, learn about how a chip turns real-world signals like a battery's voltage, a heartbeat or a radio wave into numbers, where those chips work today from AI data centers to wearable heart monitors, and how they measure by taking regular snapshots and weighing each one like a balance scale."
field: "electrical engineering / signal processing and data conversion"
deep_minutes: 13
sections:
  - { label: "Markets", id: markets }
  - { label: "Politics and world", id: politics-and-world }
  - { label: "Quick hits", id: quick-hits }
  - { label: "Spaced repetition", id: spaced-repetition }
  - { label: "Deep dive", id: deep-dive, deep: true }
  - { label: "References", id: references }
---

## Markets: futures higher Sunday night after Friday's half-day rally
{: #markets}

*Closes from Friday, Nov. 27, the last trading day before the weekend. Changes are versus Wednesday, Nov. 25, because markets were closed for Thanksgiving.*

<div class="table-wrap" markdown="1">

| Measure | Close | Change on the day |
| --- | --- | --- |
| S&P 500 | 7,297.49 | +114.71 (+1.60%) |
| Dow Jones | 50,774.94 | +591.99 (+1.18%) |
| Nasdaq Composite | 24,129.50 | +543.70 (+2.31%) |
| VIX | 23.81 | not confirmed |
| 10-year Treasury yield | 4.94% | +9 bp |
| 2-year Treasury yield | 4.69% | +8 bp |
| Bitcoin | $59,849.62 | -647.55 (-1.07%) vs Thursday |

</div>

- **What happened:** Friday's session ended early, at 1 p.m. ET<sup class="cite"><a href="#ref-3" title="Source 3">3</a></sup>. The Nasdaq Composite rose 2.31%, the S&P 500 1.60% and the Dow 1.18%, or 591.99 points, from Wednesday's close (my own arithmetic)<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>.
- **Stated reasons:** Yahoo Finance reported that chip stocks rebounded as investors' worries about AI profitability eased and a tech sell-off paused<sup class="cite"><a href="#ref-3" title="Source 3">3</a></sup>.
- **Rates and central banks:** The 10-year Treasury yield rose 9 basis points to 4.94% and the 2-year 8 basis points to 4.69%<sup class="cite"><a href="#ref-2" title="Source 2">2</a></sup>. The Federal Reserve's next policy meeting is Dec. 8-9<sup class="cite"><a href="#ref-9" title="Source 9">9</a></sup>.
- **Weekend news:** Black Friday retail sales, excluding gasoline and autos, rose 5.8% from last year's Black Friday, with in-store spending up 3.8%, the most since 2022, per Mastercard SpendingPulse; Adobe put U.S. online sales at $13.1 billion, up 11%, AP reported<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup>. OPEC+ met by video on Sunday and did not decide on 2027 production levels; the group put the decision off to a June 6, 2027 meeting, or earlier, with independent consultants' assessments of members' production capacity due by the end of March, according to Upstox's report on the group's statement<sup class="cite"><a href="#ref-7" title="Source 7">7</a></sup>.
- **Futures before the open:** Stock futures were higher Sunday evening, led by Nasdaq-100 futures, per Stocktwits, which said markets were following last week's gains ahead of this week's economic data<sup class="cite"><a href="#ref-4" title="Source 4">4</a></sup>. Oil prices rose in overnight trading, a separate Stocktwits report said<sup class="cite"><a href="#ref-6" title="Source 6">6</a></sup>.
- **This week:** Nvidia CEO Jensen Huang is scheduled to testify Thursday before the Senate Banking Committee on U.S. export controls on AI chip sales to China, per Stocktwits<sup class="cite"><a href="#ref-4" title="Source 4">4</a></sup>. The Bureau of Labor Statistics' job openings report comes Tuesday at 10 a.m. ET and the November jobs report Friday at 8:30 a.m. ET<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>. Today's deep dive covers Analog Devices' Nov. 24 report<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

## Politics and world: facts only
{: #politics-and-world}

- **Spain:** In Sunday's general election, the conservative Popular Party (PP) won 132 of the 350 seats in the Congress of Deputies and the far-right Vox won 52, up from 33, for a combined 184, above the 176 needed for a majority, with 99.8% of votes counted, Kyiv Post reported, citing the Associated Press<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>. Prime Minister Pedro Sánchez's Socialists won 116 seats, Sánchez conceded, and turnout was 79.52%, close to the modern Spanish record of 79.97% set in 1982<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>. "This is not the result we expected," Sánchez said, per Middle East Eye<sup class="cite"><a href="#ref-11" title="Source 11">11</a></sup>.
- **Saudi Arabia:** The Saudi-led coalition said its air defenses intercepted and destroyed a ballistic missile that the Houthis launched toward Riyadh, the Times of Israel reported on Sunday<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>.

## Quick hits
{: #quick-hits}

- *(Nov. 29)* **A blocked kick, then a 57-yarder.** The Houston Texans beat the Baltimore Ravens 26-23 in overtime on Sunday when Ka'imi Fairbairn kicked a 57-yard field goal, per the AP recap on ESPN<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. Houston had trailed 23-13 early in the fourth quarter, and with the score tied in the final seconds of regulation, Dominique Robinson blocked a 41-yard Ravens attempt to force overtime<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. The win lifts Houston to 5-6, while Baltimore (4-8) has lost seven straight<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. Why it matters to Houston: Stroud, who led the winning overtime drive, called the block "huge" and said, "That's our season honestly, right there"<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.
- *(Nov. 29)* **A quieter Thanksgiving at the movies.** "The Hunger Games: Sunrise on the Reaping," a prequel in Suzanne Collins' series, grossed an estimated $83.6 million over the five-day holiday weekend, bringing it to about $231.6 million in North America and $419.2 million worldwide, Forbes reported from early trade figures<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. Disney's original animated film "Hexed" opened with $32 million over five days<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. The whole domestic box office took in about $218 million over the holiday, down from about $290.3 million last year and a record of about $422 million in 2024<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. Our read: a holiday-weekend total like this could be one quick gauge of theater demand heading into December.

## Spaced repetition
{: #spaced-repetition}

*No deep dive covered Saturday, Nov. 28, so "one day ago" uses the nearest earlier one.*

### One day ago: How a computer draws a building, from a light pen to BIM (Autodesk)

*Deep dive covering Friday, Nov. 27, 2026, in the Saturday, Nov. 28 briefing*<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>

**What was covered.** In January 1963 Ivan Sutherland finished his PhD on Sketchpad, a program on MIT Lincoln Laboratory's TX-2 computer that let a person draw on the screen with a light pen; Wikipedia calls it the ancestor of modern CAD<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. The deep dive followed that idea to Autodesk's AutoCAD and Revit, and to the building models that now guide construction<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

**How it works.** CAD stores the recipe, not the photograph: exact geometry as numbers and rules instead of a grid of colored dots<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

1. **Masters and copies.** Sketchpad let a master drawing be copied into many instances, and changing the master changed every copy<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
2. **Smooth curves.** Paul de Casteljau worked out the math in 1959 and Pierre Bézier popularized it at Renault: a few control points pull a smooth curve into shape<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
3. **Solids.** Boundary representation stores a solid by its skin: faces, edges and vertices<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
4. **Parametric models.** PTC's Pro/Engineer built models as a recipe of dimensioned steps, so changing one number replays the recipe; Deere bought the first two seats in September 1987. The catch: change an early step the wrong way and later steps break<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
5. **BIM.** Revit, short for "Revise-Instantly," shipped in 2000 and spreads any edit through one model so every drawing stays consistent; Autodesk bought it for $133 million in 2002<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. Building information modeling (BIM) is a shared digital model of real objects with data attached, used to design, build and run a building; the UK required Level 2 BIM on centrally procured public projects from April 2016<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
6. **Clash detection.** Combining the trades' models lets software flag objects in the same place; on a $230 million California food plant, Haskell reported $2.22 million in rework savings and a 10-times return on the labor spent finding clashes<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

**Why it matters.** Generative design lets software propose shapes from goals and limits; an Airbus cabin partition made this way weighed 45% (30 kg) less, per Airbus<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. In 2020, 25 design firms backed an open letter saying Revit's cost of ownership had risen as much as 70% in five years while development stalled<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. Autodesk's fiscal Q3 2027 revenue rose 17% to $2.160 billion, led by its architecture, engineering and construction business, and it lists the market's reaction to AI disruption among its risks<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

**Test yourself**

1. *What does "recipe, not photograph" mean for CAD?* CAD stores exact geometry (lines, curves, solids) as numbers and rules rather than colored dots, so shapes can be measured, moved and copied exactly<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
2. *What is a parametric model's strength and weakness?* Changing one dimension regenerates the whole shape from its history of steps, but altering an early step the wrong way can break everything built on it<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
3. *What does clash detection catch?* Places where objects from different trades' models occupy the same space, such as a duct through a beam<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

### Three days ago: How a tractor steers itself to the inch and learns to see weeds (Deere)

*Deep dive covering Thursday, Nov. 26, 2026, in the Friday, Nov. 27 briefing*<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>

**What was covered.** In the 1830s John Deere turned a saw blade into a steel plow that could cut sticky prairie soil; nearly two centuries later his company sells tractors that steer themselves to within about an inch and sprayers that look at every plant and hit only the weeds<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**How it works.** Picture lining a mile-wide soccer pitch, stripe after stripe, without overlaps or gaps, while dabbing weedkiller on every dandelion and missing the grass<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

1. **Plain GPS is too coarse.** A phone's GPS is typically good to about 4.9 meters (16 feet) under open sky; a tractor's side-by-side passes need inches<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
2. **Borrow a known point.** A reference receiver at a surveyed spot works out how wrong the satellites are reading and broadcasts the correction to nearby machines (differential correction); Deere's own StarFire system sends corrections down from communications satellites<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
3. **Count the waves (RTK).** The most precise method measures the satellite's radio wave itself; each wave on the main civilian signal is about 19 cm long, and resolving the count from a nearby base station gives accuracy of about 2.5 cm<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
4. **Turn the wheels.** Autosteer moves the steering with a hydraulic valve; Iowa State measured about 3.3% overlap in planting and 7% in tillage without guidance<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
5. **See the weeds.** See & Spray uses cameras on a 120-foot boom and a trained computer model to decide, many times a second, which green patches are weeds, then opens only the nozzles above them<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**Why it matters.** Deere reported herbicide savings of 59% in 2024 and nearly 50% (non-residual herbicide) in 2025, but Arkansas research found that a low sensitivity setting let pigweed populations grow 280% a year<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. Deere's big-farm segment sales fell 15% in fiscal Q4, and Deere guides them up 5-15% for fiscal 2027<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**Test yourself**

1. *Why can't a tractor rely on plain GPS?* Plain GPS is typically accurate only to about 16 feet, while neighboring passes across a field must line up within inches, so the errors have to be corrected<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
2. *What does an RTK base station do?* It sits at a known position and rebroadcasts the phase of the satellite signal it sees, letting the tractor resolve the count of radio waves to the satellite and reach roughly centimeter accuracy<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
3. *What is the trade-off in See & Spray's sensitivity setting?* Lower sensitivity saves more herbicide but misses small weeds, which can then multiply; an Arkansas researcher advised the high-sensitivity setting in most cases<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

## Deep dive: How a chip turns the real world into numbers, and Analog Devices' record fourth quarter
{: #deep-dive .deep-dive-head}

<div class="dd-nav-slot"></div>


In March 2026, an Analog Devices article by Donal McCarthy laid out the problem facing the companies building AI data centers: "A rack that consumed 120kW two years ago will soon demand 600kW, with projections reaching 1MW by the end of the decade"<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. A rack is one cabinet of servers, and 1 MW is a million watts, the draw of ten thousand 100-watt light bulbs. Its power system has to deliver "real-time telemetry for voltage, current, power, and temperature"<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. Every one of those readings starts as a smooth, continuous electrical signal and has to become a number a computer can act on. The chip that does that job is an analog-to-digital converter, the subject of this deep dive. Analog Devices (ADI), one of the companies that make such chips, has just reported a record fourth quarter<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Our read: data centers, batteries, radios and hospitals all need more and better measurement, and that is the business ADI is built on.

### The short version

Temperature, sound, a battery's voltage and a radio signal are all smooth, continuous quantities, but computers only handle numbers. An analog-to-digital converter (ADC) bridges the two: it measures the signal at regular moments and rounds each measurement to one of a fixed set of steps<sup class="cite"><a href="#ref-32" title="Source 32">32</a>,<a href="#ref-35" title="Source 35">35</a></sup>. Converters like ADI's sit in battery packs, 5G radios, medical scanners and wearable health monitors<sup class="cite"><a href="#ref-21" title="Source 21">21</a>,<a href="#ref-22" title="Source 22">22</a>,<a href="#ref-25" title="Source 25">25</a>,<a href="#ref-27" title="Source 27">27</a></sup>, and ADI also sells the measurement electronics inside the machines that test chips<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>. Its fiscal Q4 2026 revenue rose 42% to $4.37 billion, and its CEO said AI infrastructure is "driving tremendous growth across our data center and ATE businesses"<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

### Key terms

<div class="table-wrap" markdown="1">

| Term | Plain meaning |
| --- | --- |
| Analog-to-digital converter (ADC) | A circuit that measures a continuous voltage and outputs a number |
| Sampling rate | How many measurements the converter takes per second; "GSPS" means billions of samples a second |
| Bits (resolution) | How many binary digits each measurement gets; each extra bit doubles the number of steps |
| Decibel (dB) | A scale for comparing a signal's strength with the noise; every 6 dB means the signal stands about twice as far above the noise |
| Aliasing | The false, slower signal you get if you sample too slowly |
| SAR converter | A design that finds the value by a series of yes-or-no comparisons, like a balance scale |
| Sigma-delta converter | A design that takes many very fast, crude measurements and averages them into a precise one |
| ATE (automated test equipment) | The machines that test every chip before it ships |

</div>

### Where it shows up today

The same basic job, turning a voltage into a number, looks very different depending on what is being measured. Five places where this work happens today, with the ADI parts or claims behind each:

<div class="table-wrap" markdown="1">

| Where | What is being measured | The number that matters |
| --- | --- | --- |
| AI data center racks | Voltage, current, power and temperature in the rack's power system | Rack power heading from 120 kW to 600 kW, toward 1 MW by 2030<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>; ADI lists real-time telemetry among the problems in its 800-volt rack designs<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup> |
| Electric-vehicle and storage batteries | The voltage of each cell in a battery pack | One ADI monitor chip measures up to 16 cells in series to within ±1.8 mV over its lifetime<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup> |
| 5G base stations and radar | The radio signal itself | ADI's Apollo chip samples 20 billion times a second and captures up to 10 GHz of signal at once<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup> |
| CT scanners | Tiny currents from X-ray detectors | ADI's ADAS1134 has 128 channels of 24-bit converters on one chip<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>; CT needs at least 24 bits<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup> |
| Wearable health monitors | The heart's electrical signal (ECG) and blood-oxygen light readings | ADI's MAX86178 reads ECG with 0.72 microvolts of noise<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup> |

</div>

**Batteries.** An electric car's lithium-ion pack strings around a hundred or more cells in series, and each must stay inside a narrow voltage window: overcharge one and it can overheat, drain one too far and it is damaged. That is why the monitor chip's job is to read every cell, all the time, to within a couple of thousandths of a volt<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. In 2020, Electronic Design reported that ADI's wireless battery-management system was set to debut on GM's future Ultium-powered electric vehicles, cutting wiring inside the battery by up to 90%<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup>, and ADI says the wireless system has been run over hundreds of thousands of kilometers in more than 100 test vehicles<sup class="cite"><a href="#ref-44" title="Source 44">44</a></sup>.

**Your wrist.** A health wearable has to pick out signals far smaller than a battery's. ADI's MAX86178 combines three measurements on one chip: light-based pulse and blood-oxygen readings, the heart's electrical signal (ECG) and body impedance<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. Its ECG channel measures with only 0.72 microvolts (millionths of a volt) of noise<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. That noise is about 2,500 times smaller than the battery monitor's ±1.8-millivolt accuracy (my own arithmetic)<sup class="cite"><a href="#ref-21" title="Source 21">21</a>,<a href="#ref-27" title="Source 27">27</a></sup>.

**Radios and radar.** A 5G base station or a phased-array radar (an antenna made of many small elements that steers its beam electronically) has to digitize radio waves. ADI's AD9081 has four 12-bit converters each sampling 4 billion times a second<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>; its newer Apollo chip reaches 20 billion samples a second and can directly sample frequencies up to 18 GHz<sup class="cite"><a href="#ref-23" title="Source 23">23</a>,<a href="#ref-24" title="Source 24">24</a></sup>.

**Hospitals.** In a CT scanner, X-rays hit rows of detectors that produce tiny currents, and each must be converted with very high resolution; ADI's technical guide says the converter needs at least 24 bits<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. Ultrasound uses faster, coarser converters, around 14 bits at up to 125 million samples a second<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>.

**The chip-testing floor.** Before an AI chip ships, test machines push signals into it and measure what comes back. ADI sells the measurement electronics inside those machines<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>, and its CEO said record ATE revenue came from "the intensely demanding test requirements of modern AI compute"<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.

### How it works

Think of the converter as two tools used together: a strobe light, which decides when to look, and a balance scale, which decides how much is there.

First, where the converter sits. A sensor (a battery tap, an antenna, an X-ray detector, an ECG electrode) produces a small voltage; amplifier and filter circuits clean it up; the converter turns it into numbers; and a processor acts on them. ADI sells chips for every link in that chain, but the converter is the step where the physical world becomes data.

**1. The strobe: how often to look.** The rule, traced to Harry Nyquist's papers of the 1920s, is that a signal must be sampled at a rate at least twice its highest significant frequency<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>. Audio shows it at work: human hearing tops out near 20,000 vibrations a second, and CDs sample 44,100 times a second<sup class="cite"><a href="#ref-36" title="Source 36">36</a>,<a href="#ref-37" title="Source 37">37</a></sup>. The margin above 40,000 exists because the filters that remove too-high frequencies before sampling cannot cut off instantly<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup>; the exact figure came from the video recorders used to store early digital audio: 60 × 245 × 3 = 44,100<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup>. Sample too slowly and a frequency above half the sampling rate folds back into the band below it as a false, slower signal, called aliasing<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>. It is the same effect that makes wagon wheels in old films seem to spin backward.


<figure class="diagram"><img src="/assets/diagrams/2026-11-30-aliasing.svg" alt="A fast wave with nine cycles, sampled at ten evenly spaced moments; the samples trace out a false slow wave with one cycle" loading="lazy"><figcaption>Figure: Sampled too slowly, a fast wave looks like a slow one: a 9-cycle wave sampled at 10 even intervals traces out a false 1-cycle wave (an illustration, not real data)<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>.</figcaption></figure>


A radio is a special case. ADI's Apollo chip samples 20 billion times a second, captures a slice up to 10 GHz wide (exactly half its sampling rate, my own arithmetic) and still reaches signals as high as 18 GHz<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>. Our read: a 5G or radar signal is a fairly narrow band of information riding on a very high carrier frequency, and what the twice-as-fast rule limits is the width of the slice captured at once, not how high that slice sits.

**2. The ruler: how finely to measure.** Each sample is rounded to one of a fixed set of levels. With N bits there are 2 to the power N levels: 4,096 for a 12-bit converter and about 16.8 million for a 24-bit one (my own arithmetic). Even a perfect converter is off by up to half a step, and that rounding error acts as noise: the best possible signal-to-noise ratio of an N-bit converter is 6.02N + 1.76 decibels<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>. In plain terms, each extra bit lifts the signal about 6 dB further above the noise, roughly twice as clean. Our read: speed and resolution pull against each other (see "What limits it"), which helps explain why a CT scanner reading faint detector currents uses 24 bits while a radar chip sampling billions of times a second uses 12.


<figure class="diagram"><img src="/assets/diagrams/2026-11-30-sampling-rounding.svg" alt="A smooth wave measured at ten evenly spaced moments, each measurement rounded to the nearest of eight levels labeled 000 to 111" loading="lazy"><figcaption>Figure: Each sample (dot) is rounded to the nearest of the 8 levels a 3-bit converter can output (square); the gap between them is the rounding error. Adding bits adds levels and shrinks the gaps (an illustration, not real data)<sup class="cite"><a href="#ref-32" title="Source 32">32</a>,<a href="#ref-35" title="Source 35">35</a></sup>.</figcaption></figure>


**3. The balance scale: successive approximation (SAR).** A puzzle from the 1500s asked for the fewest weights needed to weigh any whole number of pounds from 1 to 40; in 1556 the mathematician Tartaglia proposed weights of 1, 2, 4, 8, 16 and 32 pounds, and ADI's tutorial says his method is the one used in modern SAR converters<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>. The converter freezes the input, makes a trial voltage at half of full scale, and a comparator (a circuit that answers "above or below?") decides the first bit; the next trial sits at a quarter or three-quarters of full scale, and so on, one bit per step<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>. An 8-bit SAR converter can finish in a few hundred nanoseconds, a 16-bit one in several microseconds<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>.

**4. Many crude guesses: sigma-delta.** The second design swaps one careful measurement for a flood of rough ones. A 1-bit converter in a feedback loop outputs a fast stream of 1s and 0s whose share of 1s tracks the input, like flicking a light switch quickly to set an average brightness<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>. Sampling far faster than needed spreads the rounding noise thin, and the loop pushes most of it to high frequencies where a digital filter strips it out<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>. The result reaches up to 24 bits and is the usual choice for audio and precision industrial measurement<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>. ADI's battery monitor, for example, uses oversampling converters that run continuously, according to its datasheet<sup class="cite"><a href="#ref-45" title="Source 45">45</a></sup>.

### Step by step: reading one battery cell

ADI's battery monitor uses an oversampling design<sup class="cite"><a href="#ref-45" title="Source 45">45</a></sup>, but the balance-scale design is the easiest to follow by hand. Take a lithium-ion cell sitting at 3.300 volts, and suppose a toy 6-bit SAR converter measures it on a 0-to-5-volt scale (a simplified example, not a specific ADI part; all figures here are my own arithmetic). Each step is 5 ÷ 64 = 0.078 volts. The converter tries half scale first, then keeps or drops each smaller weight in turn, one bit per test:


<figure class="diagram"><img src="/assets/diagrams/2026-11-30-sar-battery-steps.svg" alt="Six boxes showing each trial of a 6-bit SAR conversion of a 3.300-volt cell, from 2.500 volts to 3.359 volts, ending in the code 101010" loading="lazy"><figcaption>Figure: Six yes-or-no tests read a 3.300-volt cell as 101010, or 42 × 5/64 = 3.281 volts; each step adds the next weight, half the size of the last (a toy example; my own arithmetic, method per<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>).</figcaption></figure>


The answer, 101010 (42 steps, or 3.281 V), is off by about 19 millivolts. That is ten times worse than the ±1.8 mV a real battery monitor guarantees<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. A 16-bit converter on the same 5-volt scale would have steps of about 0.076 millivolts, small enough that the converter's own rounding stops being the limit; the remaining error comes from things like temperature drift and aging, and ADI's ±1.8 mV figure is stated over the chip's lifetime and from -40°C to +125°C<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.

### What's changing now

**AI data centers are rebuilding their power systems.** AI data centers built on Nvidia's designs are moving to 800-volt power because traditional 48-volt designs can no longer meet the power demands of modern GPU clusters, ADI said in May 2026, and the circuits that let a powered rack be serviced need real-time telemetry for system monitoring<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. The physics is simple: power is voltage times current, so raising the voltage about 17-fold, from 48 to 800 volts, cuts the current needed for the same power by the same factor (my own arithmetic), and less current means less heat lost in cables. ADI paid $1.5 billion in cash for Empower Semiconductor, a power-chip company, saying that power density, not just total watts, has become the limiting factor; the deal closed July 7, 2026<sup class="cite"><a href="#ref-29" title="Source 29">29</a>,<a href="#ref-30" title="Source 30">30</a></sup>. For ADI, data center revenue was "up more than 100% year-over-year again in Q4," CFO Richard Puccio said<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.

**What management highlighted in Industrial.** On the Q4 call, CEO Vincent Roche tied record test-equipment revenue to "the intensely demanding test requirements of modern AI compute," and said automation grew as customers "deploy robots across semiconductor fabs," with "the fastest growth coming from robotics"<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. He also stressed that "more than two-thirds of our growth in fiscal 2026 came from non-AI-centric market opportunities"<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

**Sampling the radio wave directly.** Radios traditionally shifted a high-frequency signal down to a lower one before converting it. ADI's Apollo chip instead samples directly at up to 18 GHz and can take over digital processing that would otherwise run on a separate programmable chip, aimed at phased-array radar, electronic warfare and satellite links<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>.

**Intelligence at the sensor.** In September 2026 ADI agreed to buy Alif Semiconductor for $1.35 billion in cash, plus up to $200 million more, pitching it as AI that runs on motion, sound, vibration and other signals right where they are measured<sup class="cite"><a href="#ref-31" title="Source 31">31</a></sup>.

**Supply is tight.** Roche said "packaging, assembly has been the primary choke point," and ADI plans $1.6-1.9 billion of capital spending in fiscal 2027 to add capacity<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.

### What limits it

- **Speed versus precision.** A SAR converter adds one step per bit and must settle to full accuracy before each decision, so more bits means slower conversions<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>. Our read: that trade-off helps explain why the CT scanner and the radar in the table above use such different converters.
- **Noise is built in.** Even a perfect converter has rounding noise, which the 6.02N + 1.76 dB formula describes<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>; real parts also drift, and ADI states its battery monitor's accuracy over the chip's lifetime and a temperature range<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.
- **Making enough of them.** ADI's management described packaging and assembly as the bottleneck and supply as tight everywhere<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.
- **The filter in front.** Anything above half the sampling rate must be removed before sampling, or it comes back as aliasing; sigma-delta designs ease this job by sampling very fast<sup class="cite"><a href="#ref-34" title="Source 34">34</a>,<a href="#ref-37" title="Source 37">37</a></sup>.

### The quarter in brief: Analog Devices

For fiscal Q4 2026 (the three months ended Oct. 31, 2026), revenue was $4,373 million, up 42% from a year earlier, and adjusted EPS was $4.06, up 80%<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Industrial, half of revenue, rose 55%; Communications rose 81%, Automotive 21% and Consumer 7%<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Guidance: fiscal Q1 2027 revenue of $4.4 billion, plus or minus $150 million, and adjusted EPS of $3.82, plus or minus $0.20<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>; Yahoo Finance reported the EPS guide was below Bloomberg consensus estimates<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup>.

### Why it matters

- **For AI:** ADI's data center business more than doubled from a year earlier<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. Our read: every new rack and chip test adds more points that have to be measured.
- **For everyday tech:** the same kind of circuit sits in electric-vehicle battery packs, wearable heart sensors and hospital CT scanners<sup class="cite"><a href="#ref-21" title="Source 21">21</a>,<a href="#ref-27" title="Source 27">27</a>,<a href="#ref-25" title="Source 25">25</a></sup>.
- **For ADI:** Roche said more than two-thirds of fiscal 2026 growth came from outside AI<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Our read: that spread is ADI's argument that its growth does not hinge on one boom.

### Talking points

1. An analog-to-digital converter takes snapshots at a steady rate and rounds each one to a fixed set of steps; that is how a battery voltage or a heartbeat becomes a number<sup class="cite"><a href="#ref-32" title="Source 32">32</a>,<a href="#ref-35" title="Source 35">35</a></sup>.
2. Sample at least twice as fast as the highest frequency you care about; ADI's Apollo radio chip samples 20 billion times a second and captures up to 10 GHz at once<sup class="cite"><a href="#ref-32" title="Source 32">32</a>,<a href="#ref-23" title="Source 23">23</a></sup>.
3. Each extra bit is worth about 6 dB, roughly twice as clean a signal; CT scanners need 24-bit converters, while ADI's fastest radio chips use 12<sup class="cite"><a href="#ref-35" title="Source 35">35</a>,<a href="#ref-25" title="Source 25">25</a>,<a href="#ref-23" title="Source 23">23</a></sup>.
4. AI server racks are heading from 120 kW toward 1 MW, and their power systems need real-time readings of voltage, current, power and temperature<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.
5. Explain it to a friend: Analog Devices makes chips that turn the physical world into numbers; its Industrial sales, half its revenue, grew 55% last quarter, and management pointed to AI chip testing and robotics<sup class="cite"><a href="#ref-17" title="Source 17">17</a>,<a href="#ref-18" title="Source 18">18</a></sup>.

<div class="your-call" markdown="1">

### Your Call

**A big open question:** with AI chip testing and robots named as drivers, can Industrial keep growing while ADI guides total revenue roughly flat for the next quarter?

**What named sources say.** ADI guides fiscal Q1 2027 revenue to $4.4 billion, plus or minus $150 million, about 0.6% above Q4 at the midpoint (my own arithmetic)<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Puccio said "it's tight everywhere" on supply and that ADI is "expanding our capacity further"<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. No named analyst forecast for ADI's Industrial revenue next quarter was found.

**The variable to watch.** Industrial revenue as first reported in each release (millions of dollars; sequential change is my own arithmetic):

<div class="table-wrap" markdown="1">

| Fiscal quarter (months) | Industrial revenue | Change from prior quarter |
| --- | --- | --- |
| Q4 2025 (Aug-Oct 2025) | $1,426.5<sup class="cite"><a href="#ref-43" title="Source 43">43</a></sup> | — |
| Q1 2026 (Nov 2025-Jan 2026) | $1,489.3<sup class="cite"><a href="#ref-42" title="Source 42">42</a></sup> | +4.4% |
| Q2 2026 (Feb-Apr 2026) | $1,799.4<sup class="cite"><a href="#ref-41" title="Source 41">41</a></sup> | +20.8% |
| Q3 2026 (May-Jul 2026) | $1,971.9<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup> | +9.6% |
| Q4 2026 (Aug-Oct 2026) | $2,193.6<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup> | +11.2% |

</div>

Figures are as first reported in each release; ADI sometimes reassigns products between markets and restates earlier quarters (its Q2 2026 release restated Q1 Industrial to $1,497.0 million, which would make Q2's change +20.2%, and its Q4 2026 release restated Q4 2025 to $1,418.8 million)<sup class="cite"><a href="#ref-41" title="Source 41">41</a>,<a href="#ref-17" title="Source 17">17</a></sup>. Watch whether test-equipment and automation orders keep rising while supply stays tight.

**The question (#15):** Will Analog Devices report fiscal Q1 2027 Industrial end-market revenue above $2,193.6 million in its fiscal Q1 2027 earnings release (Form 8-K Exhibit 99.1 on sec.gov)? Resolves by February 28, 2027.

<div class="dd-poll" data-q="15-20270228"></div>


</div>

<section class="references" markdown="1">

## References
{: #references}

<ol class="refs">
<li id="ref-1"><a href="https://site.financialmodelingprep.com/developer/docs" rel="noopener">Index, Treasury-rate and crypto end-of-day data (index-historical-price-eod-light, treasury-rates, cryptocurrency-historical-price-eod-light)</a> <span class="pub">— Financial Modeling Prep (FMP connector), pulled Nov. 30, 2026</span></li>
<li id="ref-2"><a href="https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve&field_tdr_date_value=2026" rel="noopener">Daily Treasury Par Yield Curve Rates, 2026</a> <span class="pub">— U.S. Department of the Treasury</span></li>
<li id="ref-3"><a href="https://finance.yahoo.com/markets/live/stock-market-today-firday-november-27-dow-sp-500-nasdaq-black-friday-holiday-091152065.html" rel="noopener">Stock market today: Dow, S&P 500, Nasdaq end holiday week with gains as AI stocks rebound</a> <span class="pub">— Yahoo Finance (Grace O'Donnell), Nov. 27, 2026</span></li>
<li id="ref-4"><a href="https://finance.yahoo.com/markets/stocks/articles/dow-p-500-nasdaq-futures-015113841.html" rel="noopener">Dow, S&P 500, Nasdaq Futures Build On Thanksgiving Rally As Nvidia Hearing, Jobs Report Loom</a> <span class="pub">— Stocktwits via Yahoo Finance (Aashika Suresh), Nov. 29, 2026</span></li>
<li id="ref-5"><a href="https://www.theweek.in/wire-updates/international/2026/11/29/us-shoppers-spent-billions-on-black-friday-while-seeking-wide-ranging-deals.html" rel="noopener">US shoppers spent billions on Black Friday while seeking wide-ranging deals</a> <span class="pub">— Associated Press via The Week (PTI wire), Nov. 29, 2026</span></li>
<li id="ref-6"><a href="https://finance.yahoo.com/energy/articles/oil-prices-climb-overnight-opec-045340555.html" rel="noopener">Oil Prices Climb Overnight: OPEC Delays 2027 Output Goals Amid Iran War Uncertainty</a> <span class="pub">— Stocktwits via Yahoo Finance (Aashika Suresh), Nov. 29, 2026</span></li>
<li id="ref-7"><a href="https://upstox.com/news/business-news/latest-updates/opec-fails-to-agree-on-2027-output-levels-defers-decision-to-june/article-204138/" rel="noopener">OPEC+ fails to agree on 2027 output levels, defers decision to June</a> <span class="pub">— Upstox News, Nov. 30, 2026 (IST)</span></li>
<li id="ref-8"><a href="https://www.bls.gov/schedule/2026/home.htm" rel="noopener">2026 Release Calendar</a> <span class="pub">— U.S. Bureau of Labor Statistics</span></li>
<li id="ref-9"><a href="https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm" rel="noopener">Meeting calendars and information (2026 FOMC meetings)</a> <span class="pub">— Board of Governors of the Federal Reserve System</span></li>
<li id="ref-10"><a href="https://www.kyivpost.com/post/91581" rel="noopener">Spain's Right Wins Election as Vox Surges, Ending Sánchez's 8-Year Rule</a> <span class="pub">— Kyiv Post (citing the Associated Press), Nov. 30, 2026</span></li>
<li id="ref-11"><a href="https://www.middleeasteye.net/news/spains-conservative-far-right-parties-win-general-elections" rel="noopener">Spain's conservative, far-right parties win general elections</a> <span class="pub">— Middle East Eye (Mera Aladam), Nov. 30, 2026</span></li>
<li id="ref-12"><a href="https://www.timesofisrael.com/liveblog-november-29-2026/" rel="noopener">Live blog, November 29, 2026: Saudi Arabia says it downed a Houthi missile heading toward Riyadh</a> <span class="pub">— The Times of Israel, Nov. 29, 2026</span></li>
<li id="ref-13"><a href="https://www.espn.com/nfl/recap/_/gameId/401873085" rel="noopener">Ka'imi Fairbairn drills 57-yard OT winner as the Texans rally from 10 down to beat the Ravens 26-23</a> <span class="pub">— ESPN (Associated Press), Nov. 29, 2026</span></li>
<li id="ref-14"><a href="https://www.forbes.com/sites/zacharyfolk/2026/11/29/hunger-games-sunrise-on-the-reaping-dominates-thanksgiving-weekend-box-office-with-836-million/" rel="noopener">'Hunger Games: Sunrise On The Reaping' Dominates Thanksgiving Weekend Box Office With $83.6 Million</a> <span class="pub">— Forbes (Zachary Folk), Nov. 29, 2026</span></li>
<li id="ref-15"><a href="{% post_url 2026-11-28-how-a-computer-draws-a-building-from-a-light-pen-to-bim-and %}">Daily Briefing: Saturday, November 28, 2026 (deep dive covering Friday, Nov. 27: how a computer draws a building, Autodesk)</a> <span class="pub">— earlier post on this site</span></li>
<li id="ref-16"><a href="{% post_url 2026-11-27-how-a-tractor-steers-itself-to-the-inch-and-learns-to-see %}">Daily Briefing: Friday, November 27, 2026 (deep dive covering Thursday, Nov. 26: how a tractor steers itself, Deere)</a> <span class="pub">— earlier post on this site</span></li>
<li id="ref-17"><a href="https://www.sec.gov/Archives/edgar/data/6281/000000628126000087/adiq426exhibit991.htm" rel="noopener">Analog Devices fiscal Q4 2026 results, Form 8-K Ex. 99.1</a> <span class="pub">— Analog Devices via SEC EDGAR, Nov. 24, 2026</span></li>
<li id="ref-18"><a href="https://ca.investing.com/news/stock-market-news/earnings-call-transcript-analog-devices-beats-q4-2026-estimates-shares-slide-93CH-4978795" rel="noopener">Earnings call transcript: Analog Devices beats Q4 2026 estimates, shares slide</a> <span class="pub">— Investing.com, Nov. 24, 2026</span></li>
<li id="ref-19"><a href="https://www.analog.com/en/signals/articles/800-volts-powering-future-hyperscale-data-centers.html" rel="noopener">800 volts: powering the future of hyperscale data centers (Donal McCarthy)</a> <span class="pub">— Analog Devices Signals+, Mar. 27, 2026</span></li>
<li id="ref-20"><a href="https://www.analog.com/en/newsroom/press-releases/2026/5-28-2026-powering-next-generation-nvidia-ai-factories-mgx.html" rel="noopener">Powering next-generation Nvidia AI factories (MGX)</a> <span class="pub">— Analog Devices, May 28, 2026</span></li>
<li id="ref-21"><a href="https://www.analog.com/en/products/adbms6830b.html" rel="noopener">ADBMS6830B 16-channel multicell battery monitor</a> <span class="pub">— Analog Devices product page</span></li>
<li id="ref-22"><a href="https://www.analog.com/en/products/AD9081.html" rel="noopener">AD9081 MxFE</a> <span class="pub">— Analog Devices product page</span></li>
<li id="ref-23"><a href="https://www.analog.com/en/products/ad9084.html" rel="noopener">AD9084 Apollo MxFE</a> <span class="pub">— Analog Devices product page</span></li>
<li id="ref-24"><a href="https://www.analog.com/en/lp/001/apollo-mxfe.html" rel="noopener">Apollo MxFE</a> <span class="pub">— Analog Devices product page</span></li>
<li id="ref-25"><a href="https://www.analog.com/en/resources/analog-dialogue/articles/high-performance-data-converters-for-medical-imaging-systems.html" rel="noopener">High-performance data converters for medical imaging systems (Patyuchenko)</a> <span class="pub">— Analog Dialogue, Feb. 2019</span></li>
<li id="ref-26"><a href="https://www.analog.com/en/products/adas1134" rel="noopener">ADAS1134 128-channel, 24-bit current-to-digital ADC</a> <span class="pub">— Analog Devices product page</span></li>
<li id="ref-27"><a href="https://www.analog.com/en/products/max86178.html" rel="noopener">MAX86178 clinical-grade vital-sign AFE</a> <span class="pub">— Analog Devices product page</span></li>
<li id="ref-28"><a href="https://analog.com/en/solutions/instrumentation-and-measurement/automated-test-equipment.html" rel="noopener">Automated test equipment solutions</a> <span class="pub">— Analog Devices</span></li>
<li id="ref-29"><a href="https://www.analog.com/en/newsroom/press-releases/2026/5-19-2026-adi-to-acquire-empower-semiconductor.html" rel="noopener">ADI to acquire Empower Semiconductor</a> <span class="pub">— Analog Devices, May 19, 2026</span></li>
<li id="ref-30"><a href="https://investor.analog.com/news-releases/news-release-details/analog-devices-completes-acquisition-empower-semiconductor" rel="noopener">Analog Devices completes acquisition of Empower Semiconductor</a> <span class="pub">— Analog Devices, July 7, 2026</span></li>
<li id="ref-31"><a href="https://www.analog.com/cn/newsroom/press-releases/2026/9-9-2026-adi-to-acquire-alif-semiconductor.html" rel="noopener">ADI to acquire Alif Semiconductor (Chinese-language release)</a> <span class="pub">— Analog Devices, Sept. 2026</span></li>
<li id="ref-32"><a href="https://wcm-cce.cldnet.analog.com/media/en/training-seminars/design-handbooks/Data-Conversion-Handbook/Chapter1.pdf" rel="noopener">Data Conversion Handbook, Chapter 1: Data converter history (Walt Kester)</a> <span class="pub">— Analog Devices</span></li>
<li id="ref-33"><a href="https://web.eng.fiu.edu/watsonh/eel4730/Appendix/MT-021.pdf" rel="noopener">MT-021: Successive approximation ADCs (Walt Kester)</a> <span class="pub">— Analog Devices (course copy, Florida International University)</span></li>
<li id="ref-34"><a href="https://wcm-cce.cldnet.analog.com/media/en/training-seminars/tutorials/mt-022.pdf" rel="noopener">MT-022: Sigma-delta ADC basics (Walt Kester)</a> <span class="pub">— Analog Devices</span></li>
<li id="ref-35"><a href="https://forums.parallax.com/discussion/download/130098/MT-001.pdf" rel="noopener">MT-001: Taking the mystery out of the infamous formula, SNR = 6.02N + 1.76 dB (Walt Kester)</a> <span class="pub">— Analog Devices (copy hosted on the Parallax forums)</span></li>
<li id="ref-36"><a href="https://www.cardinalpeak.com/blog/why-do-cds-use-a-sampling-rate-of-44-1-khz" rel="noopener">Why is the compact disk sample rate 44.1 kHz?</a> <span class="pub">— Cardinal Peak, Sept. 17, 2009</span></li>
<li id="ref-37"><a href="https://www.cs.columbia.edu/~hgs/audio/44.1.html" rel="noopener">Explanation of 44.1 kHz CD sampling rate</a> <span class="pub">— Columbia University</span></li>
<li id="ref-38"><a href="https://finance.yahoo.com/markets/stocks/articles/analog-devices-shares-fall-first-141723564.html" rel="noopener">Analog Devices shares fall on first-quarter outlook</a> <span class="pub">— Yahoo Finance, Nov. 24, 2026</span></li>
<li id="ref-39"><a href="https://www.electronicdesign.com/markets/automotive/article/21142220/gms-future-evs-to-use-analog-devices-wireless-batterymanagement-system" rel="noopener">GM's future EVs to use Analog Devices' wireless battery-management system</a> <span class="pub">— Electronic Design, Sept. 22, 2020</span></li>
<li id="ref-40"><a href="https://www.sec.gov/Archives/edgar/data/6281/000000628126000072/adi3q26exhibit991earnings.htm" rel="noopener">Analog Devices fiscal Q3 2026 results, Form 8-K Ex. 99.1</a> <span class="pub">— Analog Devices via SEC EDGAR, Aug. 19, 2026</span></li>
<li id="ref-41"><a href="https://www.sec.gov/Archives/edgar/data/6281/000000628126000050/adi2q26exhibit991earnings.htm" rel="noopener">Analog Devices fiscal Q2 2026 results, Form 8-K Ex. 99.1</a> <span class="pub">— Analog Devices via SEC EDGAR, May 20, 2026</span></li>
<li id="ref-42"><a href="https://www.sec.gov/Archives/edgar/data/6281/000000628126000015/adi1q26exhibit991earnings.htm" rel="noopener">Analog Devices fiscal Q1 2026 results, Form 8-K Ex. 99.1</a> <span class="pub">— Analog Devices via SEC EDGAR, Feb. 18, 2026</span></li>
<li id="ref-43"><a href="https://www.sec.gov/Archives/edgar/data/6281/000000628125000151/adiq425exhibit991.htm" rel="noopener">Analog Devices fiscal Q4 2025 results, Form 8-K Ex. 99.1</a> <span class="pub">— Analog Devices via SEC EDGAR, Nov. 25, 2025</span></li>
<li id="ref-44"><a href="https://www.analog.com/en/signals/thought-leadership/wbms-tech-competitive-edge.html" rel="noopener">Wireless BMS: the technology behind the competitive edge</a> <span class="pub">— Analog Devices Signals+</span></li>
<li id="ref-45"><a href="https://wcm-cce.cldnet.analog.com/media/en/technical-documentation/data-sheets/adbms6830b.pdf" rel="noopener">ADBMS6830B data sheet</a> <span class="pub">— Analog Devices</span></li>
</ol>

### Notes on the data


- **Markets table:** closes are from Friday, Nov. 27, the last trading day; changes are my own arithmetic from consecutive closes versus Wednesday, Nov. 25 (U.S. markets were closed Thursday for Thanksgiving). Index closes, VIX and bitcoin are from FMP<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>; yields from Treasury's daily par yield curve<sup class="cite"><a href="#ref-2" title="Source 2">2</a></sup>, matched by FMP's Treasury-rates series<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>. Second sources: the three index closes match Yahoo Finance<sup class="cite"><a href="#ref-3" title="Source 3">3</a></sup> and Stocktwits<sup class="cite"><a href="#ref-4" title="Source 4">4</a></sup>; the VIX close matches Yahoo Finance, but its change is shown as not confirmed because Yahoo's percentage (-11.16%) differs from the -15.84% computed from FMP's consecutive closes; bitcoin's Friday value matches Alpha Vantage's BTC/USD daily close within 0.02%. Bitcoin trades every day; its row compares FMP's Thursday and Friday values so the table stays on one date.
- **Futures and oil:** the direction of stock futures and oil prices in the bullets is as Stocktwits reported on Sunday evening<sup class="cite"><a href="#ref-4" title="Source 4">4</a>,<a href="#ref-6" title="Source 6">6</a></sup>; these are not closing values.
- **Black Friday:** Mastercard SpendingPulse figures exclude gasoline and autos and compare with last year's Black Friday; Adobe's figure is U.S. online spending, both as reported by AP<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup>.
- **Spain:** seat counts are with 99.8% of votes counted, as reported by Kyiv Post citing AP<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>.
- **Deep dive, general background (not tied to a cited page):** the strobe, balance-scale and light-switch analogies; the wagon-wheel illustration of aliasing; why battery cells must stay in a voltage window; that an electric car's pack has around a hundred or more cells in series; that less current means less heat lost in cables; the plain gloss of decibels; and the description of where a converter sits between a sensor and a processor.
- **Deep dive arithmetic:** levels (2 to the power N), the 20 GSPS to 10 GHz half-rate comparison, the 2,500-times noise comparison (1.8 mV versus 0.72 microvolts), the 48-to-800-volt current ratio, the toy 6-bit conversion of a 3.300-volt cell and its diagram, the guidance comparison and the Industrial sequential changes are my own arithmetic from the cited figures<sup class="cite"><a href="#ref-17" title="Source 17">17</a>,<a href="#ref-21" title="Source 21">21</a>,<a href="#ref-23" title="Source 23">23</a>,<a href="#ref-27" title="Source 27">27</a>,<a href="#ref-40" title="Source 40">40</a>,<a href="#ref-41" title="Source 41">41</a>,<a href="#ref-42" title="Source 42">42</a>,<a href="#ref-43" title="Source 43">43</a></sup>.
- **Diagrams:** the aliasing and rounding pictures are illustrations of the cited principles, not measured data<sup class="cite"><a href="#ref-35" title="Source 35">35</a>,<a href="#ref-32" title="Source 32">32</a></sup>; the step diagram shows the toy conversion described in the text, using the method in<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>.
- **Industrial series:** each quarter's figure is as first reported in that quarter's release<sup class="cite"><a href="#ref-17" title="Source 17">17</a>,<a href="#ref-40" title="Source 40">40</a>,<a href="#ref-41" title="Source 41">41</a>,<a href="#ref-42" title="Source 42">42</a>,<a href="#ref-43" title="Source 43">43</a></sup>; ADI restates prior periods when it reassigns products, as noted under the table. The 55% year-over-year Industrial growth is ADI's figure, computed on the restated base<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. ADI's fiscal quarters end on a Saturday near the month's end; month labels are approximate.
- **Older sources:** the medical-imaging converter requirements come from a 2019 ADI technical article<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>, and the GM wireless battery item is dated 2020 in the text<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup>.
- **Spaced repetition:** summaries are as the Nov. 27 and Nov. 28 briefings reported them<sup class="cite"><a href="#ref-15" title="Source 15">15</a>,<a href="#ref-16" title="Source 16">16</a></sup>, not re-checked.
- **Connectors used:** FMP (indexes, VIX, Treasury rates, bitcoin) and Alpha Vantage (bitcoin second source, pulled Nov. 28). SEC filings and the Treasury, BLS and Federal Reserve pages were read directly.

</section>

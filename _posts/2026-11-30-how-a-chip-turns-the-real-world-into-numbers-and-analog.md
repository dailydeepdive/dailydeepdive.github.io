---
title: "How a chip turns the real world into numbers, and Analog Devices' fiscal Q4 2026"
date: 2026-11-30 07:00:00 -0500
covering: "Sunday, Nov. 29"
summary: "U.S. markets were closed after Friday's shortened session, in which the S&P 500 rose 1.60%; stock futures were higher Sunday night, OPEC+ put off its decision on 2027 output, and Spain's Popular Party and Vox won a combined majority in a general election. When diving deep, learn about how a chip turns smooth real-world signals like sound into numbers by taking regular snapshots and measuring each one, for example by weighing it like a balance scale, from Alec Reeves's 1937 re-invention of pulse code modulation to Analog Devices' converters today."
description: "U.S. markets were closed after Friday's shortened session, in which the S&P 500 rose 1.60%; stock futures were higher Sunday night, OPEC+ put off its decision on 2027 output, and Spain's Popular Party and Vox won a combined majority in a general election. When diving deep, learn about how a chip turns smooth real-world signals like sound into numbers by taking regular snapshots and measuring each one, for example by weighing it like a balance scale, from Alec Reeves's 1937 re-invention of pulse code modulation to Analog Devices' converters today."
field: "electrical engineering / signal processing and data conversion"
deep_minutes: 10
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
- **This week:** Nvidia CEO Jensen Huang is scheduled to testify Thursday before the Senate Banking Committee on U.S. export controls on AI chip sales to China, per Stocktwits<sup class="cite"><a href="#ref-4" title="Source 4">4</a></sup>. The Bureau of Labor Statistics' job openings report comes Tuesday at 10 a.m. ET and the November jobs report Friday at 8:30 a.m. ET<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>. Today's deep dive covers Analog Devices' Nov. 24 report<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>.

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

## Deep dive: How a chip turns the real world into numbers, and Analog Devices' fiscal Q4 2026
{: #deep-dive .deep-dive-head}

<div class="dd-nav-slot"></div>


In 1937, at the Paris laboratories of the International Telephone and Telegraph Corporation, an engineer named Alec Reeves was looking for a way past the noise and distortion that limited telephone systems, and his answer, a re-invention of a method called pulse code modulation, was to send a voice as a stream of numbers instead of a wave<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

### The short version

Sound, temperature, pressure and radio signals are smooth, continuous quantities, but computers handle only numbers. An analog-to-digital converter bridges the two in two moves: it measures the signal at regular moments, then rounds each measurement to one of a fixed set of steps<sup class="cite"><a href="#ref-17" title="Source 17">17</a>,<a href="#ref-20" title="Source 20">20</a></sup>. Analog Devices (ADI), founded in 1965 by two MIT graduates, is one of the companies that design these converters, and its fiscal Q4 2026 revenue rose 42% from a year earlier to $4.37 billion<sup class="cite"><a href="#ref-23" title="Source 23">23</a>,<a href="#ref-18" title="Source 18">18</a>,<a href="#ref-26" title="Source 26">26</a></sup>.

### Key terms

<div class="table-wrap" markdown="1">

| Term | Plain meaning |
| --- | --- |
| Analog-to-digital converter (ADC) | A circuit that measures a continuous voltage and outputs a number |
| Sampling rate | How many measurements the converter takes per second |
| Nyquist rate | The minimum sampling rate: twice the highest frequency in the signal<sup class="cite"><a href="#ref-17" title="Source 17">17</a>,<a href="#ref-22" title="Source 22">22</a></sup> |
| Aliasing | What happens when frequencies above half the sampling rate fold back into the band below it<sup class="cite"><a href="#ref-20" title="Source 20">20</a>,<a href="#ref-21" title="Source 21">21</a></sup> |
| Bits (resolution) | How many binary digits each measurement gets; each extra bit doubles the number of steps |
| Comparator | A circuit that answers one yes-or-no question: is this voltage above or below that one?<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup> |
| Sigma-delta converter | A design that takes very fast, very crude measurements and averages them into a precise one<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup> |

</div>

### How it works

Think of the converter as two tools used together: a camera with a strobe light, which decides when to look, and a pharmacist's balance, which decides how much is there.

**1. The strobe: how often to look.** Pulse code modulation, which Reeves re-invented in 1937, chops a signal into regular samples and sends each one as a code, and ADI's history of the field says the goal was noise immunity similar to the telegraph's<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. He filed the U.S. patent in 1939, and it was issued in 1942<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. The rule for how often to sample traces to Harry Nyquist's papers of 1924 and 1928: a signal must be sampled at regular intervals at a rate at least twice its highest significant frequency<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Claude Shannon's well-known 1948 paper came later, after pulse code modulation had already been invented<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

Audio shows the rule at work. Human hearing tops out at roughly 20 kHz (20,000 vibrations a second), so audio must be sampled faster than about 40,000 times a second<sup class="cite"><a href="#ref-21" title="Source 21">21</a>,<a href="#ref-22" title="Source 22">22</a></sup>. The compact disc settled on 44,100 samples a second, which can capture tones up to 22,050 per second<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. The margin above 40,000 exists because the filters that strip out too-high frequencies before sampling cannot cut off instantly; they have a finite slope<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>. The odd number itself came from video recorders that engineers repurposed to store digital audio: in 60 Hz video, 245 usable lines per field, 60 fields a second and three samples per line give 60 × 245 × 3 = 44,100<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.

Sample too slowly and the result can mislead. A frequency above half the sampling rate folds back, or aliases, into the band below half the sampling rate<sup class="cite"><a href="#ref-20" title="Source 20">20</a>,<a href="#ref-21" title="Source 21">21</a></sup>. The same effect makes wagon wheels in old films appear to spin backward: the camera's frames catch each spoke slightly short of where the last one was.

**2. The ruler: how finely to measure.** Each sample must then be rounded to one of a fixed set of levels. With N bits there are 2 to the power N levels: 8 for a 3-bit converter and 65,536 for a 16-bit one (my own arithmetic). Even a perfect converter is off by up to half a step, which engineers call half a least significant bit<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. That rounding error acts as noise, and ADI's tutorial gives the best possible signal-to-noise ratio of a perfect N-bit converter as 6.02N + 1.76 decibels, or 74 dB for 12 bits<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. For 16 bits the same formula gives about 98 dB, and each added bit halves the step size and adds about 6 dB (my own arithmetic from the formula).


<figure class="diagram"><img src="/assets/diagrams/2026-11-30-sampling-quantization.svg" alt="A smooth wave sampled at evenly spaced moments, with each sample rounded to the nearest of eight horizontal levels" loading="lazy"><figcaption>Figure: An analog wave (curve) is measured at regular moments (dots), and each measurement is rounded to the nearest of a fixed set of levels (squares); a 3-bit converter has 8 levels (my own arithmetic), and the rounding error is at most half a step<sup class="cite"><a href="#ref-17" title="Source 17">17</a>,<a href="#ref-20" title="Source 20">20</a></sup>.</figcaption></figure>


**3. The balance scale: successive approximation.** In 1556 the mathematician Tartaglia posed a puzzle about weighing with weights of 1, 2, 4, 8, 16 and 32 pounds, and ADI's tutorial says his method is the same one used in modern successive approximation (SAR) converters<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. The converter first freezes the input with a sample-and-hold circuit so it stays still during the measurement<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. An internal circuit then makes a trial voltage at half of full scale, and a comparator decides whether the input is above or below it; that answer becomes the first and most significant bit<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. The next trial sits at a quarter or three-quarters of full scale, and so on down to the smallest step, so an N-bit conversion takes N steps<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.

The method is old. Bell Labs started a secret speech-secrecy project, called Project-X, in 1940<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. In 1947 an engineer named Goodall described a 5-bit converter taking 8,000 samples a second by subtracting binary-weighted charges from a capacitor<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Engineer Bernard Gordon later patented an all-vacuum-tube 11-bit successive approximation converter, and the 1954 DATRAC was the first commercial offering of a complete converter<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. The DATRAC dissipated 500 watts<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Today, an 8-bit SAR converter can finish in a few hundred nanoseconds, a 16-bit one in several microseconds, and one ADI part delivers 18 bits at 2 million samples a second<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.

**4. Many crude guesses: sigma-delta.** The second main design swaps one careful measurement for a great many rough ones. Its core is a 1-bit converter (just a comparator) fed by an integrator, a circuit that keeps a running total; the integrator receives the input combined with a 1-bit version of the comparator's own output, fed back in a loop<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. The output is a fast stream of 1s and 0s, and the fraction of 1s tracks the input<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. Think of flicking a light on and off quickly: the share of time it is on sets the average brightness.

Two tricks turn that crude stream into precision. Oversampling, measuring far faster than the Nyquist rate, spreads the same rounding noise over a much wider range of frequencies, so a filter can remove most of it without touching the wanted signal<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. Noise shaping goes further: the loop passes the signal through while pushing the rounding noise up to high frequencies, where a digital filter strips it out, and the converter then keeps only every Mth result, a step called decimation<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. Oversampling alone is costly, since each extra bit of resolution needs four times the sampling rate (my own arithmetic from the tutorial's rule)<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. With noise shaping, ADI's tutorial gives an example: sampling 64 times faster than needed, an ideal second-order loop can reach about 80 dB, roughly 13 effective bits<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. These converters reach up to 24 bits and are the usual choice for voiceband, audio and precision industrial measurement, and the fast sampling also eases the job of the filter in front<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.

The idea also came from Bell Labs: C. C. Cutler filed a patent in 1954 that introduced oversampling and noise shaping to get higher resolution, and in 1962 and 1963 Inose, Yasuda and Murakami published the papers that first used the name delta-sigma<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.

### Step by step: weighing 45 with six bits

ADI's tutorial works through the balance-scale version with an unknown 45-pound weight and weights of 32, 16, 8, 4, 2 and 1 pounds<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. A 6-bit SAR converter does the same with voltages, one comparator decision per step (my own arithmetic below):

1. Try 32: the scale holds (32 is not more than 45). Keep it. Bit = 1.
2. Add 16: 48 is too heavy. Remove it. Bit = 0.
3. Add 8: 40 holds. Keep. Bit = 1.
4. Add 4: 44 holds. Keep. Bit = 1.
5. Add 2: 46 is too heavy. Remove. Bit = 0.
6. Add 1: 45 balances. Keep. Bit = 1.

The answer, 101101, is binary for 45, as in the tutorial's example<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. A sigma-delta converter would reach a reading differently, by filtering and averaging a long stream of 1-bit answers<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.

### From hand-built modules to single chips

Ray Stata and Matthew Lorber founded Analog Devices in Cambridge, Massachusetts, in 1965, and its first product, the Model 101 operational amplifier (a basic building block that boosts and conditions signals), was a hockey-puck-sized module used in test and measurement equipment<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>. At first the company built these modules by hand for the defense and instrumentation markets<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. Stata recalled in a company history, "I concluded that we had to take bold steps to learn how to design and manufacture ICs, or our success would be short-lived"<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>.

Putting a converter on one chip was hard. The Computer History Museum notes that combining precise analog and digital circuits on one chip made converters one of the last product areas to move to single-chip designs<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>. Fairchild's George Erdi designed one of the first chips dedicated to data conversion, the µA722, in 1968; Paul Brokaw designed a single-chip 10-bit converter in 1978; and two-chip designs remained the norm for 12 bits and above into the early 1980s<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>. In 1973 ADI was the first to launch laser-trimmed wafers and the first CMOS digital-to-analog converter<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>. The company later agreed to buy Linear Technology in an approximately $14.8 billion deal in 2016 and agreed in 2020 to buy Maxim Integrated in an all-stock deal that valued the combined company at $68 billion<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>. It is now based in Wilmington, Massachusetts, with about 24,500 employees as of 2025<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>.

### What limits it

- **Speed versus precision.** In a SAR converter each extra bit adds a step, and the internal circuit must settle to full accuracy before every decision, so higher resolution means slower conversions<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.
- **Noise is built in.** Rounding error sets a floor even for a perfect converter, which the 6.02N + 1.76 dB formula describes<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.
- **The filter in front.** Anything above half the sampling rate must be removed before sampling, or it returns as aliasing; sigma-delta designs ease this by sampling very fast<sup class="cite"><a href="#ref-19" title="Source 19">19</a>,<a href="#ref-22" title="Source 22">22</a></sup>.
- Our read: the choice between a SAR and a sigma-delta design appears to come down to which matters more for a job, speed or resolution, which may be why both designs have lasted for decades.

### The quarter in brief

For fiscal Q4 2026 (the three months ended Oct. 31, 2026), ADI's revenue was $4,373 million, up 42% from fiscal Q4 2025<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. The Industrial market, ADI's largest, brought in $2,194 million, half of revenue, up 55% year over year<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. CEO Vincent Roche said "more than two-thirds of our growth in fiscal 2026 came from non-AI-centric market opportunities"<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. Guidance: ADI expects fiscal Q1 2027 revenue of $4.4 billion, plus or minus $150 million, after guiding Q4 to $4.3 billion, plus or minus $100 million; Q4 came in 1.7% above that midpoint (my own arithmetic)<sup class="cite"><a href="#ref-26" title="Source 26">26</a>,<a href="#ref-27" title="Source 27">27</a></sup>.

### Why it matters

- **Where the converters go.** ADI sorts its sales into industrial, automotive, communications and consumer markets<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>, and its tutorials describe sigma-delta converters as the usual choice for audio and precision industrial measurement<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. Our read: converters sit wherever a machine has to sense the physical world, which could make their demand a broad signal of equipment spending.
- **Date to watch.** ADI filed last year's fiscal Q1 report on Feb. 18, 2026<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>; the fiscal Q1 2027 report settles today's question.

### Talking points

- An analog-to-digital converter does two things: it takes snapshots at a steady rate and rounds each one to a fixed set of steps<sup class="cite"><a href="#ref-17" title="Source 17">17</a>,<a href="#ref-20" title="Source 20">20</a></sup>.
- Sample at least twice as fast as the highest frequency you care about, which is why CDs use 44,100 samples a second for hearing that tops out near 20,000<sup class="cite"><a href="#ref-17" title="Source 17">17</a>,<a href="#ref-21" title="Source 21">21</a></sup>.
- A SAR converter weighs a voltage the way you would weigh a parcel with 32-, 16-, 8-pound weights: one yes-or-no test per bit<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.
- A sigma-delta converter makes many crude 1-bit measurements and averages them, pushing the noise out of the way first<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.
- Each extra bit is worth about 6 dB of signal-to-noise<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.
- Explain it to a friend: Analog Devices makes chips that translate the physical world into numbers, and its Industrial sales, half its revenue, rose 55% from a year earlier in fiscal Q4<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>.

<div class="your-call" markdown="1">

### Your Call

**A big open question:** after four straight quarters of rising Industrial sales, will ADI's largest market keep growing while the company guides total revenue roughly flat for the next quarter?

**What named sources say.** ADI guides fiscal Q1 2027 revenue to $4.4 billion, plus or minus $150 million, about 0.6% above Q4 at the midpoint (my own arithmetic)<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. CFO Richard Puccio said ADI is investing in "capacity that secures supply for our customers' growth"<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. We found no named analyst forecast for ADI's Industrial revenue next quarter.

**The variable to watch.** Industrial revenue, quarter by quarter, as first reported in each release (millions of dollars; sequential change is my own arithmetic):

<div class="table-wrap" markdown="1">

| Fiscal quarter (months) | Industrial revenue | Change from prior quarter | Total revenue |
| --- | --- | --- | --- |
| Q4 2025 (Aug-Oct 2025) | $1,426.5<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup> | — | $3,076.1<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup> |
| Q1 2026 (Nov 2025-Jan 2026) | $1,489.3<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup> | +4.4% | $3,160.3<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup> |
| Q2 2026 (Feb-Apr 2026) | $1,799.4<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup> | +20.8% | $3,623.5<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup> |
| Q3 2026 (May-Jul 2026) | $1,971.9<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup> | +9.6% | $4,021.9<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup> |
| Q4 2026 (Aug-Oct 2026) | $2,193.6<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup> | +11.2% | $4,373.4<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup> |

</div>

Figures as first reported; ADI's latest release restates fiscal Q4 2025 Industrial revenue as $1,418.8 million<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. Watch whether Industrial keeps rising when total revenue is guided close to flat. Our read: if other markets slow, Industrial could carry more of the total, or it could slow along with them.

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
<li id="ref-17"><a href="https://wcm-cce.cldnet.analog.com/media/en/training-seminars/design-handbooks/Data-Conversion-Handbook/Chapter1.pdf" rel="noopener">Data Conversion Handbook, Chapter 1: Data Converter History (Walt Kester)</a> <span class="pub">— Analog Devices</span></li>
<li id="ref-18"><a href="https://web.eng.fiu.edu/watsonh/eel4730/Appendix/MT-021.pdf" rel="noopener">MT-021 Tutorial, ADC Architectures II: Successive Approximation ADCs (Walt Kester)</a> <span class="pub">— Analog Devices (course copy, Florida International University)</span></li>
<li id="ref-19"><a href="https://wcm-cce.cldnet.analog.com/media/en/training-seminars/tutorials/mt-022.pdf" rel="noopener">MT-022 Tutorial, ADC Architectures III: Sigma-Delta ADC Basics (Walt Kester)</a> <span class="pub">— Analog Devices</span></li>
<li id="ref-20"><a href="https://forums.parallax.com/discussion/download/130098/MT-001.pdf" rel="noopener">MT-001 Tutorial, Taking the Mystery out of the Infamous Formula, "SNR = 6.02N + 1.76dB" (Walt Kester)</a> <span class="pub">— Analog Devices (copy hosted on the Parallax forums)</span></li>
<li id="ref-21"><a href="https://www.cardinalpeak.com/blog/why-do-cds-use-a-sampling-rate-of-44-1-khz" rel="noopener">Why is the Compact Disk Sample Rate 44.1kHz? (Howdy Pierce)</a> <span class="pub">— Cardinal Peak, Sept. 17, 2009</span></li>
<li id="ref-22"><a href="https://www.cs.columbia.edu/~hgs/audio/44.1.html" rel="noopener">Explanation of 44.1 kHz CD sampling rate (Henning Schulzrinne)</a> <span class="pub">— Columbia University, Department of Computer Science</span></li>
<li id="ref-23"><a href="https://en.wikipedia.org/wiki/Analog_Devices" rel="noopener">Analog Devices</a> <span class="pub">— Wikipedia</span></li>
<li id="ref-24"><a href="https://www.computerhistory.org/semiconductor/timeline/1968-Data.html" rel="noopener">1968: Dedicated Current Source IC Integrates a Data Conversion Function</a> <span class="pub">— Computer History Museum, The Silicon Engine</span></li>
<li id="ref-25"><a href="https://mitsloan.mit.edu/ideas-made-to-matter/4-secrets-to-business-longevity-analog-devices-ray-stata" rel="noopener">4 secrets to business longevity from Analog Devices' Ray Stata (Tam Harbert)</a> <span class="pub">— MIT Sloan School of Management, Mar. 1, 2019</span></li>
<li id="ref-26"><a href="https://www.sec.gov/Archives/edgar/data/6281/000000628126000087/adiq426exhibit991.htm" rel="noopener">Analog Devices Reports Record Fourth Quarter and Fiscal 2026 Financial Results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Analog Devices via SEC EDGAR, Nov. 24, 2026</span></li>
<li id="ref-27"><a href="https://www.sec.gov/Archives/edgar/data/6281/000000628126000072/adi3q26exhibit991earnings.htm" rel="noopener">Analog Devices fiscal Q3 2026 results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Analog Devices via SEC EDGAR, Aug. 19, 2026</span></li>
<li id="ref-28"><a href="https://www.sec.gov/Archives/edgar/data/6281/000000628126000050/adi2q26exhibit991earnings.htm" rel="noopener">Analog Devices fiscal Q2 2026 results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Analog Devices via SEC EDGAR, May 20, 2026</span></li>
<li id="ref-29"><a href="https://www.sec.gov/Archives/edgar/data/6281/000000628126000015/adi1q26exhibit991earnings.htm" rel="noopener">Analog Devices fiscal Q1 2026 results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Analog Devices via SEC EDGAR, Feb. 18, 2026</span></li>
<li id="ref-30"><a href="https://www.sec.gov/Archives/edgar/data/6281/000000628125000151/adiq425exhibit991.htm" rel="noopener">Analog Devices fiscal Q4 2025 results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Analog Devices via SEC EDGAR, Nov. 25, 2025</span></li>
</ol>

### Notes on the data


- **Markets table:** closes are from Friday, Nov. 27, the last trading day; changes are my own arithmetic from consecutive closes versus Wednesday, Nov. 25 (U.S. markets were closed Thursday for Thanksgiving). Index closes, VIX and bitcoin are from FMP<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>; yields from Treasury's daily par yield curve<sup class="cite"><a href="#ref-2" title="Source 2">2</a></sup>, matched by FMP's Treasury-rates series<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>. Second sources: the three index closes match Yahoo Finance<sup class="cite"><a href="#ref-3" title="Source 3">3</a></sup> and Stocktwits<sup class="cite"><a href="#ref-4" title="Source 4">4</a></sup>; the VIX close matches Yahoo Finance, but its change is shown as not confirmed because Yahoo's percentage (-11.16%) differs from the -15.84% computed from FMP's consecutive closes; bitcoin's Friday value matches Alpha Vantage's BTC/USD daily close within 0.02%. Bitcoin trades every day; its row compares FMP's Thursday and Friday values so the table stays on one date.
- **Futures and oil:** the direction of stock futures and oil prices in the bullets is as Stocktwits reported on Sunday evening<sup class="cite"><a href="#ref-4" title="Source 4">4</a>,<a href="#ref-6" title="Source 6">6</a></sup>; these are not closing values.
- **Black Friday:** Mastercard SpendingPulse figures exclude gasoline and autos and compare with last year's Black Friday; Adobe's figure is U.S. online spending, both as reported by AP<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup>.
- **Spain:** seat counts are with 99.8% of votes counted, as reported by Kyiv Post citing AP<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>.
- **Deep dive, general background (not tied to a cited page):** the wagon-wheel illustration of aliasing, the strobe, balance and light-switch analogies, the plain definitions of an analog-to-digital converter, sampling rate and bits, and the description of an operational amplifier.
- **Deep dive arithmetic:** levels (2 to the power N), the 16-bit signal-to-noise figure from the 6.02N + 1.76 dB formula<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>, the factor of four per extra bit from the oversampling rule in<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>, the 45-pound weighing steps<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>, guidance comparisons and the Industrial sequential changes are my own arithmetic from the cited figures.
- **Industrial series:** each quarter's figure is as first reported in that quarter's release<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>-<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>; ADI restates prior periods when it reassigns products, and its fiscal Q4 2026 release shows fiscal Q4 2025 Industrial revenue as $1,418.8 million<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. The 55% year-over-year Industrial growth is ADI's figure, computed on the restated base. ADI's fiscal quarters end on a Saturday near the month's end; month labels are approximate.
- **Spaced repetition:** summaries are as the Nov. 27 and Nov. 28 briefings reported them<sup class="cite"><a href="#ref-15" title="Source 15">15</a>,<a href="#ref-16" title="Source 16">16</a></sup>, not re-checked.
- **Connectors used:** FMP (indexes, VIX, Treasury rates, bitcoin) and Alpha Vantage (bitcoin second source, pulled Nov. 28). SEC filings and the Treasury, BLS and Federal Reserve pages were read directly.

</section>

---
title: "Batteries to orbit: how a small rocket reaches 7.8 kilometers a second"
date: 2026-12-28 07:00:00 -0500
covering: "the weekend, Dec. 26-27"
summary: "Trump said he would not sign a bill limiting AI chip exports to China but would let it move forward; a student-backed candidate won Serbia's presidential election; an Israeli strike near Beirut killed Hezbollah's chief of staff; and on Monday morning, after Trump announced U.S. strikes on Cuba, S&P 500 futures were down 0.5%. When diving deep, learn about why reaching orbit means going sideways at about 7.8 kilometers a second, why the rocket equation forces a rocket to be mostly propellant and to shed its empty stages, and how Rocket Lab's Electron, which flew its last mission of 2026 this weekend, feeds its engines with battery-powered pumps, the \"batteries\" of the title."
description: "Trump said he would not sign a bill limiting AI chip exports to China but would let it move forward; a student-backed candidate won Serbia's presidential election; an Israeli strike near Beirut killed Hezbollah's chief of staff; and on Monday morning, after Trump announced U.S. strikes on Cuba, S&P 500 futures were down 0.5%. When diving deep, learn about why reaching orbit means going sideways at about 7.8 kilometers a second, why the rocket equation forces a rocket to be mostly propellant and to shed its empty stages, and how Rocket Lab's Electron, which flew its last mission of 2026 this weekend, feeds its engines with battery-powered pumps, the \"batteries\" of the title."
field: "aerospace engineering / rocket propulsion and launch vehicles"
deep_minutes: 13
snorkel_minutes: 3
sections:
  - { label: "Markets", id: markets }
  - { label: "Politics and world", id: politics-and-world }
  - { label: "Quick hits", id: quick-hits }
  - { label: "Spaced repetition", id: spaced-repetition }
  - { label: "Deep dive", id: deep-dive, deep: true }
  - { label: "References", id: references }
---

## Markets: S&P 500 futures down 0.5% on Monday; Trump won't sign chip-export bill
{: #markets}

*Closes from Thursday, Dec. 24, the last trading day (U.S. markets were closed Friday for Christmas); bitcoin for Sunday, Dec. 27 (UTC).*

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
| Bitcoin (Sunday, Dec. 27) | $49,239.82 | -$67.78 (-0.14%) |

</div>

- **Weekend news: chip exports.** On Sunday, Trump said on Truth Social that he would not sign the Export Controls Modernization Act of 2026 but would "allow this misguided Legislation to move forward," Mediaite reported<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>. The House passed the bill 331-0 on Monday, Dec. 21, a day after the Senate approved it unanimously; it would bar the Commerce Department from granting export licenses for restricted chips to companies in China, ABC News reported<sup class="cite"><a href="#ref-2" title="Source 2">2</a></sup>.
- **Futures before the open (Monday morning):** At 4:19 a.m. ET, E-mini S&P 500 futures traded at 7,455.75, down 0.51% from the previous close of 7,494.25, per an FMP quote<sup class="cite"><a href="#ref-3" title="Source 3">3</a></sup>. The quote came after Trump announced U.S. strikes on Cuba early Monday (see Politics and world).
- **Ahead:** Weekly jobless claims are due Thursday, Dec. 31, at 8:30 a.m. ET, and U.S. stock and bond markets close on Friday, Jan. 1, for New Year's Day<sup class="cite"><a href="#ref-4" title="Source 4">4</a></sup>.

### Economic data (8:30 a.m. ET): November goods trade deficit at $162.7 billion; wholesale inventories up 0.2%
<!-- econ-section refs=46-48 -->


- **Goods trade balance (November, advance):** a deficit of $162.7 billion, versus a revised $149.7 billion in October, per the Census Bureau's advance report<sup class="cite"><a href="#ref-46" title="Source 46">46</a>,<a href="#ref-47" title="Source 47">47</a></sup>. Goods exports fell 3.0% from October to $210.9 billion, and goods imports rose 1.8% to $373.6 billion<sup class="cite"><a href="#ref-46" title="Source 46">46</a>,<a href="#ref-47" title="Source 47">47</a></sup>. Capital goods imports rose 5.2% from October to $181.5 billion<sup class="cite"><a href="#ref-46" title="Source 46">46</a></sup>.
- **Wholesale inventories (November, advance):** up 0.2% from October, versus a 1.1% rise in October<sup class="cite"><a href="#ref-47" title="Source 47">47</a>,<a href="#ref-48" title="Source 48">48</a></sup>.
- **Retail inventories (November, advance):** down 0.1% from October to $891.6 billion; excluding motor vehicles and parts, down 0.3% from October<sup class="cite"><a href="#ref-47" title="Source 47">47</a></sup>.

## Politics and world: facts only
{: #politics-and-world}

- **Cuba:** Monday morning: Trump said in a social media post that the U.S. had launched "precision strikes" on Cuba to eliminate its drone and missile program, AP reported<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup>, and ABC News quoted him as saying, "We have destroyed the Military Facility and Naval Shipyard in the Port of Havana"<sup class="cite"><a href="#ref-6" title="Source 6">6</a></sup>. There was no immediate confirmation of an attack from Cuba, AP reported<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup>. Lawmakers had warned against military action, among them Hakeem Jeffries, who said, "A war of aggression is not the answer," NBC News reported on Sunday<sup class="cite"><a href="#ref-7" title="Source 7">7</a></sup>.
- **Serbia:** Radomir Saičić, the presidential candidate backed by Serbia's student movement, won Sunday's election with 84.75% of the vote, against 8.5% for Socialist Party leader Ivica Dačić, according to preliminary results from the Republic Electoral Commission covering 98.5% of polling stations, Euronews reported<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>. The vote followed blasts that destroyed an explosives factory outside Belgrade, killing 20 people and prompting speculation about Russian sabotage, which Moscow denies, AP reported<sup class="cite"><a href="#ref-9" title="Source 9">9</a></sup>.
- **Lebanon:** An Israeli strike late Saturday in Dohet al-Hoss, about 10 kilometers southeast of Beirut, targeted Hezbollah's chief of staff, Mohammad Ali Sharaf, also known as Bilal Abu Issa, and killed three people, according to Lebanon's Health Ministry, AP reported<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>. Hezbollah confirmed on Sunday that its chief of staff had been killed, Al Jazeera reported, calling it the closest attack to the Lebanese capital in months<sup class="cite"><a href="#ref-11" title="Source 11">11</a></sup>.

## Quick hits
{: #quick-hits}

- *(Dec. 27)* **A Sharks record, and Ovechkin one point from 1,700.** Macklin Celebrini extended his point streak to 14 games and scored the only goal of the shootout as San Jose beat Vegas 4-3 on Saturday for its sixth straight win, NHL.com reported<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. The streak ties Erik Karlsson's 2022-23 run for the longest in Sharks history, and Celebrini became the fifth player in the past 30 years with a point streak of at least 14 games before turning 21<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. The same night, Alex Ovechkin's assist in Washington's win over Columbus was his 1,699th NHL point<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. A point streak counts every game in which a player scores or sets up a goal.
- *(Dec. 27)* **"Avengers" holds off a record Christmas debut.** "Avengers: Doomsday" added an estimated $118 million in its second weekend, bringing it to $637.2 million in the U.S. and Canada after 12 days and $1.5 billion worldwide, AP reported<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. "Jumanji: Open World" had the biggest Christmas Day opening ever, $25.9 million (not adjusted for inflation), and an estimated $56 million over the weekend in 3,757 locations<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. Why it matters: the projected $275 million for all films would be the biggest Christmas weekend since 2015, which still holds the record at $296.7 million<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. One caveat: these are studio estimates, before final counts.
- *(Dec. 26)* **An early-church house and a Roman-era kiln at Dendera.** An Egyptian mission led by Mamdouh El-Damaty of Ain Shams University uncovered a house at Dendera, in Egypt, believed to have been tied to the church and service buildings of a town that had been a bishop's seat since the fourth century AD, Ahram Online reported<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. The team also found wine jars called amphorae, the remains of a pottery kiln beneath a shrine to the Roman emperor Claudius, and stone blocks naming King Senusret I and King Ptolemy II<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. Why it matters: the blocks name a Middle Kingdom king and a Ptolemaic one, so a single site spans many centuries of Egyptian history<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

## Spaced repetition
{: #spaced-repetition}

<details class="dd-collapse" markdown="1">
<summary>Review two earlier deep dives (tap to open)</summary>


*No deep dive ran for Saturday, Dec. 26, so "one day ago" uses the nearest earlier one, Friday, Dec. 25.*

### One day ago: Live from Soldier Field: how a live game is compressed and streamed (Netflix)

*Deep dive covering Friday, Dec. 25, 2026, in the Saturday, Dec. 26 briefing*<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>

**What was covered.** On Christmas Day 2026 Netflix streamed two NFL games, including the Bears' 21-19 win over the Packers at Soldier Field<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. A year earlier its Lions-Vikings Christmas game averaged 27.5 million U.S. viewers per Nielsen, a streaming record<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. Netflix holds the rights, prepares the live video itself and delivers the video over its own network, Open Connect<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**How it works.** Picture a flip book mailed to millions of people while it is still being drawn<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

1. **Bitrate (how heavy the flip book is).** Straight from the camera, full high-definition (HD) video runs about 2,970 megabits per second. Netflix recommends a 5-megabit connection, so the video has to shrink about 600 times<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
2. **Quantization (erasing the faint pencil marks).** The codec, the software that shrinks video, treats each small square of the picture as a mix of patterns and rounds off the finest ones, which the eye barely notices. Too much rounding makes blocks appear<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
3. **Keyframes (only redraw what moved).** One complete picture, the keyframe, is followed mostly by instructions such as "copy this patch, shifted left." A damaged picture can spoil the ones copied from it until the next keyframe<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
4. **Adaptive bitrate streaming (several editions of the same book).** The video is cut into short pieces, each made in several qualities, and the player picks one to fit the connection. Keeping three six-second pieces in reserve puts you 18 seconds behind; two-second pieces, 6<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
5. **Caches (a copy in every local library).** Netflix had more than 18,000 of its own servers in more than 6,000 places in July 2025. Each fetches a piece once and serves everyone nearby<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**Why it matters.** In the worked example, 20 million viewers would need 20 million copies of every two-second piece from one central server; caches cut that about 1,100-fold<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. Streams of the 2026 Super Bowl ran 48 to 62 seconds behind the field, against 19 seconds for over-the-air TV<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. NFL TV deals can be reopened after the 2029 season<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**Test yourself**

1. *Why doesn't a codec send every picture in full?* Very little is new from one picture to the next, so describing what moved takes far less data than redrawing everything<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
2. *Why not make the pieces even shorter to cut delay?* Each piece has to open with a full keyframe, the heaviest kind of picture, so shorter pieces compress less well and put more load on servers<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
3. *What do caches do for a live game?* They keep copies of each piece near viewers, so millions of requests don't all reach one central server<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

### Three days ago: Eyes only: how a robotaxi sees the road and proves it safe (Tesla)

*Deep dive covering Thursday, Dec. 24, 2026, in the Friday, Dec. 25 briefing*<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>

**What was covered.** On Dec. 23, 2026, Tesla delivered the first Cybercab sold to a private customer in Austin: a two-seater with no steering wheel, $29,990 plus a $299-a-month subscription without which it won't drive<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Tesla relies on cameras only, while Waymo's sixth-generation system was described in August 2024 with 13 cameras, 4 lidar and 6 radar units<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Since September 2026 the National Highway Traffic Safety Administration (NHTSA) has been auditing how Tesla certified the Cybercab against federal safety standards<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

**How it works.** Picture a student driver who needs eyes, a sense of distance, practice and a road test<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

1. **Reaction distance.** U.S. road design assumes 2.5 seconds of perception-reaction time and 3.4 m/s² braking; at 30 m/s that is 75 meters before braking starts and 132 more to stop<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
2. **Measuring distance.** Lidar times laser echoes (distance = speed of light × round-trip time ÷ 2); long-range radar at 76-77 gigahertz reads speed from the Doppler shift and copes better with rain and fog<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
3. **Judging distance with cameras.** Two-camera depth is focal length × spacing ÷ image shift, and its error grows with the square of distance: in a round-number illustration, 0.75 meters at 30 meters but about 13.5 meters at 127 meters<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
4. **Practice instead of rules.** In January 2024 Tesla moved its city-street driving to a single end-to-end neural network, replacing over 300,000 lines of hand-written code<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
5. **The road test.** RAND calculated in 2016 that 275 million miles without a death are needed to show with 95% confidence that a fleet beats human drivers, and more than 11 billion miles to show it is 20% better<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

**Why it matters.** At 65 mph a computer reacting in 100 milliseconds needs about 127 meters to stop, against about 197 meters at the human design value<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Waymo reports 339.1 million rider-only miles through September 2026; Electrek counted 3.1 million Robotaxi miles in Tesla's safety results<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Exemptions for cars without manual controls cap makers at 2,500 vehicles a year, and NHTSA proposed rewriting the brake standard (Federal Motor Vehicle Safety Standard 135) in June 2026<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

**Test yourself**

1. *Why can't a camera pair judge far-off distances precisely?* The image shift shrinks with distance, so a fixed matching error produces a depth error that grows with the square of the distance<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
2. *Why does proving a robot driver safe take so many miles?* Deadly crashes are rare: about 1.09 per 100 million miles in RAND's analysis, so 275 million clean miles are needed for 95% confidence<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
3. *What does radar measure that cameras can't?* Speed, directly, from the Doppler shift of its echo<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.


</details>

## Deep dive: Batteries to orbit: how a small rocket reaches 7.8 kilometers a second
{: #deep-dive .deep-dive-head}

<div class="dd-nav-slot"></div>

<details class="dd-collapse dd-snorkel" id="snorkel" markdown="1">
<summary>Short on time? Snorkel: the 3-minute version (tap to open)</summary>

*Every fact here comes from the deep dive below and its sources.*

At 2:56 a.m. New Zealand time, a rocket called Electron, 18 meters tall, lifted off from New Zealand. Its job was to put one satellite that observes Earth about 470 kilometers up. It is a small rocket, able to carry at most 300 kilograms to low orbit, and the pumps that feed its engines run on batteries.

#### What the rocket has to do

A satellite in orbit is falling all the time. It also moves sideways so fast that the ground curves away beneath it as quickly as it drops, so it keeps missing the ground. In low orbit, that takes about 7.8 kilometers per second.

A rocket has to supply more than that, because gravity and air take some speed back on the way up. A working figure for the total is 9.4 kilometers per second.

Picture a skateboarder holding a pile of bricks. Each brick thrown backward makes the board roll a little faster. A rocket works the same way. Its bricks are propellant, the fuel and oxygen it burns and throws out the back as hot exhaust. Electron uses kerosene and liquid oxygen.

#### Idea 1: Throw hard, and be mostly bricks

The speed a rocket gains depends on two things. The first is how fast the exhaust leaves. The second is how much lighter the rocket gets, comparing its weight full with its weight empty.

The second one is harsh. Every brick not yet thrown has to be carried, so early throws push a heavy load. Using Electron's exhaust speed in empty space, a rocket built in one piece would need about 94% of its liftoff weight to be propellant to reach 9.4 kilometers per second. Only 6% would be left for engines, tanks, wiring and the satellite. That is why light tanks matter. The tanks in Electron's bottom section are made of carbon composite, the stiff, light material of racing bikes.

#### Idea 2: Drop what you have emptied

Suppose the skateboarder, partway through the pile, drops the heavy cart the bricks came in. Rockets do this too, and it is called staging. A rocket is built in sections called stages, each with its own tanks and engines. When a stage runs dry, it falls away, and the rest has less to carry.

Electron has two main stages. In a round-number illustration (not Rocket Lab's actual figures), two stages reach about 9.4 kilometers per second. The same propellant and empty weight built as one piece reaches only about 7.6, short of orbit.

#### Idea 3: Pumps that run on batteries

Propellant has to be forced into an engine at enormous pressure, so pumps are needed. Most large engines burn some propellant to spin a turbine (a kind of fan wheel driven by hot gas), which drives the pumps. That is called a turbopump.

Electron's engine, called Rutherford, uses electric motors powered by batteries instead. This is mechanically simpler and easier to control, and it may be cheaper to develop and build. The catch is that a battery does not get lighter as it drains. Electron's answer is to drop spent batteries from its second stage during flight.

#### Where Rocket Lab fits

Rocket Lab designs, builds and launches Electron, is developing a bigger rocket called Neutron, and makes its own engines using 3D printing.

#### Why it matters

Electron can give a customer their own orbit and launch date, and whether the company can carry its methods over to the much bigger Neutron, which has not yet flown, is still an open question.

</details>



At 2:56 a.m. New Zealand time, an 18-meter rocket called Electron lifted off from Rocket Lab's launch site on New Zealand's Māhia Peninsula, the company announced on Sunday<sup class="cite"><a href="#ref-18" title="Source 18">18</a>,<a href="#ref-19" title="Source 19">19</a></sup>. Its mission, "The Fast And The Curious," was to place one Earth-observation satellite for an undisclosed customer about 470 kilometers up<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. It was the 26th and last mission of 2026 for Electron and HASTE, its suborbital version (one that flies up and comes back down without circling Earth), and Rocket Lab says all 26 succeeded<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. The year before, Electron flew 21 times, then a record<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.

It is small by rocket standards. Fully fueled it weighs about 13 metric tons, and it can carry at most 300 kilograms to low orbit<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. That is about 2% of its liftoff weight (300 ÷ 13,000), and, as the rocket equation below shows, most of the rest has to be propellant, fuel plus the oxygen to burn it. All of it is there to make one thing happen: going sideways very, very fast. Two odd choices help Electron do that. Its body is made of carbon composite, the stiff, light material of racing bikes, and its engines are fed by pumps that run on batteries<sup class="cite"><a href="#ref-19" title="Source 19">19</a>,<a href="#ref-21" title="Source 21">21</a></sup>. Next year Rocket Lab plans to debut a far bigger rocket, Neutron, designed to carry about 13,000 kg to low orbit, more than 40 times as much<sup class="cite"><a href="#ref-18" title="Source 18">18</a>,<a href="#ref-22" title="Source 22">22</a></sup>.

### The short version

To stay in orbit, a satellite has to travel sideways at about 7.8 kilometers per second, and a rocket has to supply more than that, because gravity and air rob it along the way<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>. A rocket speeds up by throwing burned propellant out the back, and its gain depends on how fast the exhaust leaves and how much lighter the rocket gets as it burns<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>. The math is harsh, so a rocket is mostly propellant, and it is built in sections, called stages, that drop away when empty<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. Electron's engines are fed by battery-powered pumps, which are simpler than the usual kind but carry dead weight<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>.

### Key terms

<div class="table-wrap" markdown="1">

| Term | Plain meaning |
| --- | --- |
| Orbital velocity | The sideways speed at which a falling object keeps missing the ground: about 7.8 km/s in low orbit. |
| Delta-v | The total change in speed a rocket can deliver, its speed "budget." |
| Specific impulse | How much push a rocket gets from each kilogram of propellant; it tells you how fast the exhaust leaves. |
| Mass ratio | A rocket's weight full of propellant divided by its weight empty. |
| Staging | Dropping empty tanks and engines during flight so the rest has less to carry. |
| Turbopump | A pump spun by a turbine, usually driven by burning some of the rocket's own propellant. |
| Electric-pump-fed engine | An engine whose pumps are spun by battery-powered electric motors instead. |

</div>

### How it works

Picture a skateboarder holding a pile of bricks. Throw a brick backward and the board rolls forward a little. Keep throwing and it keeps speeding up. A rocket works the same way: the bricks are its burned propellant, and nothing outside it pushes.

**Orbital velocity (falling sideways fast enough).** A satellite is not floating; it is falling. But it moves sideways so fast that the ground curves away beneath it as quickly as it drops. In low orbit that takes about 7.8 kilometers per second<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>. That is about 28,000 kilometers an hour (7.8 × 3,600). At that speed you would cross a 105-meter soccer pitch in about 13 thousandths of a second (105 ÷ 7,800 = 0.013).

Reaching that speed costs more than 7.8, though. For the first minutes the rocket is fighting its way up through thick air, and every second it spends climbing, gravity pulls some of its speed back. Those losses typically add 1.5 to 2 kilometers per second<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>. So a rocket headed for low orbit needs a speed budget, its *delta-v*, of roughly 9.3 to 9.8 kilometers per second (my own arithmetic). Here, 9.4 serves as the working figure: about what it takes to reach the International Space Station's starting orbit<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>.

**Specific impulse (how hard each brick is thrown).** The skateboarder speeds up more if each brick leaves faster. For a rocket, the measure of that is *specific impulse*: the push it gets for each kilogram of propellant burned<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. It is quoted in seconds, a convention that tells you how long a kilogram of propellant could keep up a push equal to its own weight. That is why converting it takes gravity: multiply it by 9.81, the pull of gravity in meters per second squared, and you get the exhaust speed<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. Electron's Rutherford engine is rated at 311 seconds at sea level and 343 seconds in vacuum<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. So its exhaust leaves at about 3.05 kilometers per second near the ground and 3.36 in space (311 × 9.81 = 3,051 m/s; 343 × 9.81 = 3,365 m/s).

Why the difference? The air outside pushes back on the exhaust as it leaves the nozzle, the bell-shaped opening at the bottom of the engine, which slows it<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. In space nothing pushes back, so the same engine throws harder. Rutherford burns kerosene with liquid oxygen<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. Hydrogen with oxygen throws faster still, around 450 seconds<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>, but it gives less thrust<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. *Thrust* is how hard the engine pushes at any moment: in the analogy, how many bricks leave each second times how fast each one goes. So engineers trade a faster throw against a stronger shove.

**The mass ratio (why a rocket is mostly propellant).** Now the hard part. The skateboarder must carry every brick he hasn't thrown yet, so early throws barely help. Konstantin Tsiolkovsky published the result in 1903<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>:

**Δv = vₑ × ln(m₀ ÷ m_f)**

In words: the speed gained (Δv) equals the exhaust speed (vₑ) times the natural logarithm (ln) of the *mass ratio*, the rocket's weight full (m₀) divided by its weight empty (m_f)<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>. The logarithm is what makes this harsh. In plain terms, every time the mass ratio grows by a factor of about 2.7, a number mathematicians call e, the rocket gains one more exhaust speed. With exhaust at 3.36 km/s, a mass ratio of 2.7 gives 3.36 km/s; 7.4 (e × e) gives 6.7; and about 20 (2.7 three times over) gives 10.1. Each extra step of speed costs nearly three times as much propellant as the one before. Put the other way, the propellant you need grows exponentially with the speed you want<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>.

Try it with Electron's vacuum exhaust speed. 9.4 ÷ 3.36 = 2.8 exhaust speeds, so a single rocket would need a mass ratio of about 16.4 (e multiplied by itself 2.8 times). In other words, only one kilogram in 16.4 could be anything but propellant: 94% of the weight at liftoff would have to be propellant, leaving 6% for engines, tanks, wiring and the satellite. Splitting the rocket into stages eases this, as the next section shows, but each stage still has to be mostly propellant. Electron's first-stage tanks are carbon composite<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>, a lightweight material<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>, and every kilogram of tank saved is a kilogram that doesn't have to be pushed toward orbit.


<figure class="diagram"><img src="/assets/diagrams/2026-12-28-rocket-equation.svg" alt="Curve of the speed a rocket can gain against the share of its liftoff weight that is propellant, with exhaust at 3.36 kilometers per second. The curve rises slowly at first and then steeply; 9.4 kilometers per second is reached only at about 94% propellant" loading="lazy"><figcaption>Figure: Speed gained versus the share of liftoff weight that is propellant, from the rocket equation<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup> with Electron's vacuum exhaust speed<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. Near the top, each extra percentage point of propellant adds more speed, but it also leaves less room for everything else.</figcaption></figure>


**Staging (dropping the empty cart).** Here is the escape. Halfway through his pile, the skateboarder can drop the heavy cart he carried the bricks in. That is *staging*: once a stage's tanks run dry, the whole stage falls away, and the rocket no longer has to haul its dead weight<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. The rocket equation then starts fresh for each stage, and the speeds add up<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>.

Electron has two stages. The first carries nine Rutherford engines and the second a single engine with a longer nozzle built for vacuum<sup class="cite"><a href="#ref-19" title="Source 19">19</a>,<a href="#ref-21" title="Source 21">21</a></sup>. Each Rutherford pushes with 24.9 kilonewtons, enough to hold up about 2.5 metric tons against gravity (24,900 ÷ 9.81 = 2,538 kg)<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. The worked example below shows how much difference one split makes.

**Turbopumps versus electric pumps (how fast the bricks reach the throwing arm).** A rocket engine burns propellant at enormous pressure, and the tanks can't simply pour it in. Pumps have to force it into the engine. Most large engines spin their pumps with a *turbopump*: a small side burner, called a gas generator, burns some of the propellant to drive a turbine, and its exhaust is then dumped overboard and lost, adding little or no thrust<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>. SpaceX's Merlin, also a kerosene engine, works this way<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>.

Rutherford swaps that for an *electric-pump-fed* design, the first of its kind to fly<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. Each engine has two small electric motors, which generate 37 kilowatts, about 50 horsepower, while spinning at 40,000 revolutions per minute, powered by lithium polymer batteries<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. The battery pack can deliver more than 1 megawatt, about 1,300 horsepower<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. None of the propellant is diverted to drive pumps; all of it burns in the main chamber<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. With no hot turbine, the engine is mechanically simpler and easier to control, and it may be cheaper to develop and build<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. Rocket Lab also 3D-prints the combustion chamber, injectors, pumps and main valves<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.

So what's the catch? Back to the skateboarder. A turbopump burns propellant, so its "fuel" leaves with the bricks. A battery never gets lighter as it drains. It is dead weight the rocket must carry all the way, which can cost performance<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. Electron's answer is to throw batteries away too: on the second stage, two of the batteries are jettisoned once they run down<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>, and NASA described the switch between batteries on a 2023 flight<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>.


<figure class="diagram"><img src="/assets/diagrams/2026-12-28-pumps.svg" alt="Two engines side by side. On the left, a gas generator burns some propellant to spin a turbine that drives the pumps, and its exhaust is dumped overboard. On the right, a battery powers electric motors that spin the pumps, and all propellant goes to the main chamber" loading="lazy"><figcaption>Figure: Two ways to drive a rocket's pumps, simplified. Based on<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>,<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup> and<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.</figcaption></figure>


**Old and new, side by side.** The usual turbopump relies on a hot turbine fed by the rocket's own propellant, so whatever powers the pumps leaves the rocket as it is used. The electric pump relies on batteries, which are simpler and easier to control but stay on board as dead weight<sup class="cite"><a href="#ref-29" title="Source 29">29</a>,<a href="#ref-26" title="Source 26">26</a></sup>. Electron's 24.9-kilonewton engines use electric pumps<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. Neutron's Archimedes engine, at about 733 kilonewtons, roughly 30 times Rutherford's thrust (733 ÷ 24.9 = 29), uses a turbopump design instead<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>.

### Step by step: why two stages beat one

Here is a round-number illustration, not Rocket Lab's actual breakdown. It uses Electron's liftoff weight of about 13,000 kilograms and its 300-kilogram maximum payload<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>, with exhaust speeds of 3.05 km/s for the first stage and 3.36 km/s for the second<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.

1. **Split the rocket.** The second stage holds 2,200 kg of propellant and weighs 250 kg empty; with the 300 kg satellite it weighs 2,750 kg in all. The first stage gets the remaining 10,250 kg: 9,450 kg of propellant and 800 kg of tanks and engines.
2. **First stage.** Full, the whole stack weighs 13,000 kg. When the first stage runs dry, 9,450 kg has gone, leaving 3,550 kg. Mass ratio: 13,000 ÷ 3,550 = 3.66. Speed gained: 3.05 × ln 3.66 = 3.05 × 1.298 = 3.96 km/s.
3. **Drop the empty stage.** Its 800 kg falls away, leaving 2,750 kg.
4. **Second stage.** It burns 2,200 kg, leaving 550 kg (its empty tanks plus the satellite). Mass ratio: 2,750 ÷ 550 = 5.0. Speed gained: 3.36 × ln 5.0 = 3.36 × 1.61 = 5.41 km/s.
5. **Add up.** 3.96 + 5.41 = 9.37 km/s, about the 9.4 needed.
6. **Now try one stage.** Same propellant (11,650 kg) and the same total empty weight (1,050 kg). Even with the better vacuum exhaust speed the whole way, 13,000 ÷ 1,350 = 9.63, and 3.36 × ln 9.63 = 3.36 × 2.265 = 7.61 km/s. That is short of orbit, because the rocket carries 800 kg of empty first stage all the way up.


<figure class="diagram"><img src="/assets/diagrams/2026-12-28-staging.svg" alt="Bar chart of the worked example. Two stages: 3.96 kilometers per second from the first stage plus 5.41 from the second, 9.37 in total, reaching the 9.4 line. One stage with the same propellant: 7.61, falling short" loading="lazy"><figcaption>Figure: The worked example. A round-number illustration using Electron's liftoff weight and payload<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup> and Rutherford's exhaust speeds<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.</figcaption></figure>


### Where it shows up today

**Satellites on their own schedule.** Electron's niche is the dedicated ride: one customer, one orbit, one launch date, like Sunday's single satellite, sent to a 470-kilometer orbit<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.

**A busy small rocket.** In 2025, Electron was the second most frequently launched orbital rocket, Rocket Lab says, and it launched 18 Electrons in the first nine months of 2026<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>.

**Hypersonic testing.** HASTE is a suborbital version of Electron<sup class="cite"><a href="#ref-31" title="Source 31">31</a></sup> that provides hypersonic test launches<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>, flying payloads at more than five times the speed of sound. In March 2026 Rocket Lab won a $190 million Defense Department contract for 20 flights over four years<sup class="cite"><a href="#ref-31" title="Source 31">31</a></sup>, and in July a $266 million U.S. Space Force contract for 12 suborbital launches, with up to six more<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>.

### What's changing now

**A bigger rocket made the same way.** Neutron is 43 meters tall and is designed to carry about 13,000 kg to low orbit while its first stage returns to land on a ship at sea<sup class="cite"><a href="#ref-22" title="Source 22">22</a>,<a href="#ref-28" title="Source 28">28</a></sup>. Its structure is carbon composite too, which is where it stumbled. A stage-one tank ruptured in a qualification test on Jan. 21, 2026<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>, and inspectors later found small gaps within the carbon-fiber layers of a tank dome, the curved cap at a tank's end<sup class="cite"><a href="#ref-33" title="Source 33">33</a>,<a href="#ref-28" title="Source 28">28</a></sup>. First launch is now targeted for no earlier than 2027<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>.

**Reuse, still pending.** Rocket Lab's latest quarterly report still describes recovering a stage from space as a "potential ability"<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>.

### What limits it

**Price per kilogram.** On a rideshare flight, many satellites share one rocket. SpaceX's price estimator quotes $350,000 to put 50 kg on one, Space Insider reported<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>. That is $7,000 a kilogram ($350,000 ÷ 50), while Electron's average revenue of $7.8 million per launch, spread over its 300 kg maximum, is at least $26,000 a kilogram ($7.8 million ÷ 300)<sup class="cite"><a href="#ref-28" title="Source 28">28</a>,<a href="#ref-19" title="Source 19">19</a></sup>. Rocket Lab says revenue per launch varies with a customer's orbit requirements and time sensitivity, among other things<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>.

**Failures still happen.** Electron has flown 105 times since May 2017, and four flights failed<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.

### The quarter in brief

**Its role in this story:** Rocket Lab designs, builds and launches Electron and HASTE, is developing Neutron, and 3D-prints its own engines<sup class="cite"><a href="#ref-34" title="Source 34">34</a>,<a href="#ref-21" title="Source 21">21</a></sup>. But most of its revenue now comes from building satellites and their parts, which it calls Space Systems: about 80% in the third quarter (214.8 ÷ 267.8)<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>.

In the third quarter (July to September 2026), revenue was $267.8 million, up 73% from $155.1 million a year earlier<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>. Space Systems brought in $214.8 million, versus $114.2 million, and Launch Services $53.1 million, versus $40.9 million<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>. The net loss was $79.7 million, or $0.12 a share, versus $18.3 million, or $0.03<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>. Backlog reached $3.57 billion<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>. Rocket Lab guided to fourth-quarter revenue of $270 million to $290 million, against $179.7 million a year earlier, after the third quarter beat its August guidance of $250 million to $265 million<sup class="cite"><a href="#ref-34" title="Source 34">34</a>,<a href="#ref-36" title="Source 36">36</a>,<a href="#ref-37" title="Source 37">37</a></sup>.

### Why it matters

- **Rocket Lab plans more hypersonic test flights and a new Alaska launch site in 2027.** It says it will begin operations at a launch site in Kodiak, Alaska, and increase HASTE's launch rate for hypersonic and missile-defense testing<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. Its total launch backlog was a record 117 launches across Electron, HASTE and Neutron, it said in its Nov. 9 results<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>, and it enters 2027 with a multi-year backlog of more than 100 launches, it says<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.
- **A $397 million Space Force satellite contract rides on a rocket that hasn't flown.** In August 2026 the Space Force awarded Rocket Lab up to $397 million to build and launch satellites, with the launch on Neutron<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup>. Commercial operators have also signed more than $515 million of Neutron launches, with the base price raised to $70 million, from $55 million, for several of those missions<sup class="cite"><a href="#ref-34" title="Source 34">34</a>,<a href="#ref-39" title="Source 39">39</a></sup>. Before Neutron flies, Rocket Lab must make and inspect a replacement tank dome, assemble the first-stage tank and finish its hydrostatic (pressurized-water) and cryogenic (super-cold) tests<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>.
- **Launch prices are changing.** SpaceX has reportedly stopped taking new bookings on its Transporter and Bandwagon rideshare flights for dates after late 2028, Space Insider reported<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>. Rocket Lab's finance chief, Adam Spice, has said the company expects to raise Electron and HASTE prices<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup>, and Rocket Lab cites tighter launch capacity across the industry<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>.

### Talking points

- A satellite in low orbit is falling all the time; it just moves sideways at 7.8 km/s, so it keeps missing the ground<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>.
- To explain it to a friend: a rocket is a skateboarder throwing bricks backward. The faster the throw and the more bricks you can shed, the faster you go, and dropping the empty cart halfway is what gets you to orbit.
- Electron's pumps run on batteries delivering more than a megawatt, and it throws spent batteries overboard on the way up<sup class="cite"><a href="#ref-21" title="Source 21">21</a>,<a href="#ref-19" title="Source 19">19</a></sup>.
- Rocket Lab flew 26 Electron and HASTE missions in 2026, all successful by its count<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.

<div class="your-call" markdown="1">

### Your Call

*This is forecasting practice about how the world works, not a view on any stock or investment.*

**A big open question:** can a company scale its methods from a small rocket to a big reusable one, carbon-composite tanks included, without years of delay?

**What named sources say.** Rocket Lab says Neutron's first launch is targeted for no earlier than 2027<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>. Space.com reported that stage testing should finish in the first quarter of 2027 if all goes to plan, and quoted Rocket Lab's chief executive, Peter Beck: "Possible success isn't our standard"<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>. In February 2026 the company was still targeting a first launch in the fourth quarter of 2026<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup>.

**The variable to watch.** The first-stage tank's test campaign: the replacement forward dome, then the pressurized-water and super-cold tests, which Rocket Lab lists as remaining steps<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>.

**The question (#39):** Will Rocket Lab's Neutron rocket lift off on its first orbital launch attempt on or before June 30, 2027? Liftoff counts whether or not the mission reaches orbit; engine firings on the ground and short test hops do not. Resolves by June 30, 2027. Settled by Rocket Lab's press releases (rocketlabcorp.com and its investor site)<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup>.

<div class="dd-poll" data-q="39-20270630"></div>

</div>

<section class="references" markdown="1">

## References
{: #references}

<ol class="refs">
<li id="ref-1"><a href="https://www.yahoo.com/news/politics/articles/trump-says-won-t-sign-223816985.html" rel="noopener">Trump Says Won't Sign 'Ridiculous' Bill Restricting Chip Exports to China, Calling It 'Hostile and Insulting Legislation'</a> <span class="pub">— Mediaite (Sarah Rumpf), via Yahoo News, Dec. 27, 2026</span></li>
<li id="ref-2"><a href="https://abcnews.com/Politics/trump-sign-chip-export-control-bill-become-law/story?id=139199507" rel="noopener">Trump says he won't sign chip export control bill but will let it become law</a> <span class="pub">— ABC News (Shafiq Najib and Lalee Ibssa), Dec. 27, 2026</span></li>
<li id="ref-3"><a href="https://site.financialmodelingprep.com/developer/docs" rel="noopener">FMP end-of-day data (S&P 500, Dow, Nasdaq, VIX, Treasury rates, gold GCUSD, bitcoin BTCUSD), Dec. 23-27, 2026, and an FMP quote for E-mini S&P 500 futures (ESUSD), Dec. 28, 2026</a> <span class="pub">— Financial Modeling Prep</span></li>
<li id="ref-4"><a href="https://www.eoption.com/weekly-event-calendar-12-27-2026-12-31-2026/" rel="noopener">Weekly Event Calendar: 12/27/2026 - 12/31/2026</a> <span class="pub">— eOption, December 2026</span></li>
<li id="ref-5"><a href="https://www.pbs.org/newshour/politics/trump-says-u-s-has-launched-strikes-on-cuba-after-months-of-rising-tensions" rel="noopener">Trump says U.S. has launched strikes on Cuba after months of rising tensions</a> <span class="pub">— Associated Press, via PBS NewsHour, Dec. 28, 2026</span></li>
<li id="ref-6"><a href="https://abc7.com/story/us-has-launched-precision-strike-cuba-pres-trump-announces-truth-social/20201286/" rel="noopener">US has launched 'precision strike against Cuba,' Trump announces on Truth Social</a> <span class="pub">— ABC News (David Brennan), via ABC7, Dec. 28, 2026</span></li>
<li id="ref-7"><a href="https://www.yahoo.com/news/politics/articles/lawmakers-warn-trump-against-military-102345079.html" rel="noopener">Lawmakers warn Trump against military action in Cuba as U.S. flexes muscle</a> <span class="pub">— NBC News (Freddie Clayton), via Yahoo News, Dec. 27, 2026</span></li>
<li id="ref-8"><a href="https://www.euronews.com/2026/12/28/student-movement-backed-radomir-saicic-wins-serbian-presidency-vows-to-be-president-for-al" rel="noopener">Student movement-backed Saicic wins Serbian presidency, vows to be president for all</a> <span class="pub">— Euronews (Jerry Fisayo-Bambi), Dec. 28, 2026, 5:51 CET</span></li>
<li id="ref-9"><a href="https://www.clickondetroit.com/news/world/2026/12/27/polls-open-in-serbias-presidential-vote-held-in-the-wake-of-explosives-factory-blasts/" rel="noopener">Serbia's student movement says its candidate Radomir Saicic won the presidential election</a> <span class="pub">— Associated Press, via ClickOnDetroit, Dec. 27, 2026</span></li>
<li id="ref-10"><a href="https://www.pbs.org/newshour/world/eisenkot-vows-a-firm-hand-after-violent-anti-government-protests-and-other-middle-east-news" rel="noopener">Eisenkot vows a 'firm hand' after violent anti-government protests, and other Middle East news</a> <span class="pub">— Associated Press (Melanie Lidman, Fatma Khaled and Sally Abou AlJoud), via PBS NewsHour, Dec. 27, 2026</span></li>
<li id="ref-11"><a href="https://www.aljazeera.com/news/2026/12/27/israel-says-hezbollahs-chief-of-staff-targeted-in-strike-near-beirut" rel="noopener">Israeli strike kills Hezbollah's chief of staff near Beirut</a> <span class="pub">— Al Jazeera, Dec. 27, 2026</span></li>
<li id="ref-12"><a href="https://www.nhl.com/news/vegas-golden-knights-san-jose-sharks-game-recap-december-26-2026" rel="noopener">Celebrini pushes point streak to 14, lifts Sharks past Golden Knights in shootout</a> <span class="pub">— NHL.com (Max Miller), Dec. 27, 2026</span></li>
<li id="ref-13"><a href="https://www.nhl.com/bluejackets/news/columbus-blue-jackets-washington-capitals-game-recap-december-26-2026-x4957" rel="noopener">Tuch has hat trick, Capitals rally four goals in second period to top Blue Jackets</a> <span class="pub">— NHL.com (Harvey Valentine), Dec. 27, 2026</span></li>
<li id="ref-14"><a href="https://www.clickorlando.com/business/2026/12/27/avengers-doomsday-fights-off-newcomers-jumanji-and-werwulf-at-the-box-office/" rel="noopener">'Avengers: Doomsday' fights off newcomers 'Jumanji' and 'Werwulf' at the box office</a> <span class="pub">— Associated Press (Lindsey Bahr), via ClickOrlando, Dec. 27, 2026</span></li>
<li id="ref-15"><a href="https://english.ahram.org.eg/UI/Front/Inner.aspx?NewsContentID=586729" rel="noopener">Dendera excavations uncover residential building linked to ancient bishopric</a> <span class="pub">— Ahram Online (Nevine El-Aref), Dec. 26, 2026</span></li>
<li id="ref-16"><a href="{% post_url 2026-12-26-live-from-soldier-field-how-a-football-game-is-squeezed %}">Daily Briefing: Saturday, December 26, 2026</a> <span class="pub">— earlier post on this site (deep dive covering Friday, Dec. 25: live from Soldier Field, how a live game is compressed and streamed)</span></li>
<li id="ref-17"><a href="{% post_url 2026-12-25-eyes-only-how-a-robotaxi-with-no-steering-wheel-sees-the %}">Daily Briefing: Friday, December 25, 2026</a> <span class="pub">— earlier post on this site (deep dive covering Thursday, Dec. 24: eyes only, how a robotaxi sees the road and proves it safe)</span></li>
<li id="ref-18"><a href="https://rocketlabcorp.com/updates/mission-success-rocket-lab-closes-out-record-breaking-2026-with-105th-electron-launch-and-nbsp/" rel="noopener">MISSION SUCCESS: Rocket Lab Closes Out Record-Breaking 2026 With 105th Electron Launch</a> <span class="pub">— Rocket Lab, Dec. 27, 2026</span></li>
<li id="ref-19"><a href="https://en.wikipedia.org/wiki/Rocket_Lab_Electron" rel="noopener">Rocket Lab Electron</a> <span class="pub">— Wikipedia, accessed Dec. 28, 2026</span></li>
<li id="ref-20"><a href="https://rocketlabcorp.com/updates/rocket-lab-successfully-launches-for-iqps-ends-2025-with-21-launches-and-100-mission-succes/" rel="noopener">Rocket Lab Successfully Launches for iQPS, Ends 2025 with 21 Launches and 100% Mission Success</a> <span class="pub">— Rocket Lab, Dec. 21, 2025</span></li>
<li id="ref-21"><a href="https://en.wikipedia.org/wiki/Rutherford_(rocket_engine)" rel="noopener">Rutherford (rocket engine)</a> <span class="pub">— Wikipedia, accessed Dec. 28, 2026</span></li>
<li id="ref-22"><a href="https://rocketlabcorp.com/launch/neutron/" rel="noopener">Neutron</a> <span class="pub">— Rocket Lab</span></li>
<li id="ref-23"><a href="https://en.wikipedia.org/wiki/Delta-v_budget" rel="noopener">Delta-v budget</a> <span class="pub">— Wikipedia, accessed Dec. 28, 2026</span></li>
<li id="ref-24"><a href="https://en.wikipedia.org/wiki/Tsiolkovsky_rocket_equation" rel="noopener">Tsiolkovsky rocket equation</a> <span class="pub">— Wikipedia, accessed Dec. 28, 2026</span></li>
<li id="ref-25"><a href="https://en.wikipedia.org/wiki/Multistage_rocket" rel="noopener">Multistage rocket</a> <span class="pub">— Wikipedia, accessed Dec. 28, 2026</span></li>
<li id="ref-26"><a href="https://en.wikipedia.org/wiki/Electric-pump-fed_engine" rel="noopener">Electric-pump-fed engine</a> <span class="pub">— Wikipedia, accessed Dec. 28, 2026</span></li>
<li id="ref-27"><a href="https://en.wikipedia.org/wiki/Specific_impulse" rel="noopener">Specific impulse</a> <span class="pub">— Wikipedia, accessed Dec. 28, 2026</span></li>
<li id="ref-28"><a href="https://www.sec.gov/Archives/edgar/data/0001819994/000181999426000074/rklb-20260930.htm" rel="noopener">Form 10-Q for the quarter ended September 30, 2026</a> <span class="pub">— Rocket Lab via SEC, November 2026</span></li>
<li id="ref-29"><a href="https://en.wikipedia.org/wiki/Gas-generator_cycle" rel="noopener">Gas-generator cycle</a> <span class="pub">— Wikipedia, accessed Dec. 28, 2026</span></li>
<li id="ref-30"><a href="https://www.nasa.gov/blogs/smallsatellites/2023/05/07/electron-performs-battery-hot-swap-2" rel="noopener">Electron Performs Battery Hot Swap</a> <span class="pub">— NASA (Jason Costa), May 7, 2023</span></li>
<li id="ref-31"><a href="https://space.com/space-exploration/launches-spacecraft/rocket-lab-scores-usd190-million-launch-deal-to-test-hypersonic-tech-for-us-military" rel="noopener">Rocket Lab scores $190 million launch deal to test hypersonic tech for US military</a> <span class="pub">— Space.com (Josh Dinner), March 18, 2026</span></li>
<li id="ref-32"><a href="https://investors.rocketlabcorp.com/news-releases/news-release-details/rocket-lab-awarded-record-266m-missile-defense-contract-us-space" rel="noopener">Rocket Lab Awarded Record $266M Missile Defense Contract by U.S. Space Force</a> <span class="pub">— Rocket Lab, July 27, 2026</span></li>
<li id="ref-33"><a href="https://www.space.com/space-exploration/launches-spacecraft/rocket-lab-pushes-1st-launch-of-next-gen-neutron-rocket-to-2027" rel="noopener">Rocket Lab pushes 1st launch of next-gen Neutron rocket to 2027</a> <span class="pub">— Space.com (Michael Wall), October 2026</span></li>
<li id="ref-34"><a href="https://www.sec.gov/Archives/edgar/data/0001819994/000181999426000073/rklb-11092026ex991.htm" rel="noopener">Rocket Lab Announces Third Quarter 2026 Financial Results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Rocket Lab via SEC, Nov. 9, 2026</span></li>
<li id="ref-35"><a href="https://spaceinsider.tech/2026/12/03/how-much-does-it-cost-to-launch-a-satellite-2026/" rel="noopener">How Much Does It Cost to Launch a Satellite in 2026?</a> <span class="pub">— Space Insider, Dec. 3, 2026</span></li>
<li id="ref-36"><a href="https://www.sec.gov/Archives/edgar/data/1819994/000181999426000012/rklb-02262026ex991.htm" rel="noopener">Rocket Lab Announces Fourth Quarter and Full Year 2025 Financial Results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Rocket Lab via SEC, Feb. 26, 2026</span></li>
<li id="ref-37"><a href="https://www.sec.gov/Archives/edgar/data/0001819994/000181999426000061/rklb-08102026ex991.htm" rel="noopener">Rocket Lab second-quarter 2026 results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Rocket Lab via SEC, Aug. 10, 2026</span></li>
<li id="ref-38"><a href="https://investors.rocketlabcorp.com/news-releases/news-release-details/rocket-lab-awarded-397-million-contract-build-and-launch" rel="noopener">Rocket Lab Awarded $397 Million Contract to Build and Launch Satellites for the U.S. Space Force</a> <span class="pub">— Rocket Lab, Aug. 4, 2026</span></li>
<li id="ref-39"><a href="https://payloadspace.com/rocket-lab-ups-neutron-launch-price-ahead-of-27-debut/" rel="noopener">Rocket Lab Ups Neutron Launch Price Ahead of '27 Debut</a> <span class="pub">— Payload (Douglas Gorman), Nov. 10, 2026</span></li>
<li id="ref-40"><a href="https://investors.rocketlabcorp.com/news-releases/news-release-details/rocket-lab-provides-update-neutron-development-and-adjusts" rel="noopener">Rocket Lab Provides Update on Neutron Development and Adjusts Target Launch Timing</a> <span class="pub">— Rocket Lab, Oct. 14, 2026</span></li>
<li id="ref-41"><a href="https://www.lanacion.com.ar/usa/how-major-us-stock-indexes-fared-thursday-12242026-nid24122026/" rel="noopener">How major US stock indexes fared Thursday 12/24/2026</a> <span class="pub">— Associated Press, via La Nación, Dec. 24, 2026</span></li>
<li id="ref-42"><a href="https://www.ad-hoc-news.de/boerse/news/marktberichte/vix-closes-5-48-prozent-lower-at-14-82-amid-holiday-trading/70700429" rel="noopener">VIX closes 5.48% lower at 14.82 amid holiday trading</a> <span class="pub">— AD HOC NEWS, Dec. 24, 2026</span></li>
<li id="ref-43"><a href="https://home.treasury.gov/api/rates/daily_treasury_yield_curve/current.json" rel="noopener">Daily Treasury Par Yield Curve Rates, latest day (Dec. 24, 2026)</a> <span class="pub">— U.S. Department of the Treasury</span></li>
<li id="ref-44"><a href="https://edgeconsultancykw.com/gold-update-24-december-2026/" rel="noopener">Gold Update 24 December: COMEX Gold Futures Settle 0.8% Higher in Shortened Session</a> <span class="pub">— The Edge (Kuwait), Dec. 24, 2026</span></li>
<li id="ref-45"><a href="https://www.alphavantage.co/documentation/" rel="noopener">Alpha Vantage DIGITAL_CURRENCY_DAILY (BTC/USD), Dec. 26-27, 2026</a> <span class="pub">— Alpha Vantage</span></li>
<li id="ref-46"><a href="https://www.actionforex.com/live-comments/665256-us-goods-trade-deficit-widens-to-usd-162-7b-as-capital-goods-imports-surge/" rel="noopener">US Goods Trade Deficit Widens to USD 162.7B as Capital Goods Imports Surge</a> <span class="pub">— ActionForex, Dec. 28, 2026</span></li>
<li id="ref-47"><a href="https://stockanalysis.com/news/us-goods-trade-deficit-november-2026/" rel="noopener">US goods trade deficit widens to $162.7B in November, the widest on record</a> <span class="pub">— StockAnalysis, Dec. 28, 2026</span></li>
<li id="ref-48"><a href="https://tradingeconomics.com/united-states/wholesale-inventories" rel="noopener">United States Wholesale Inventories</a> <span class="pub">— Trading Economics, Dec. 28, 2026</span></li>
</ol>

<details class="dd-collapse dd-notes" markdown="1">
<summary>Notes on the data</summary>


- **Markets table:** U.S. markets were closed on Friday, Dec. 25, so the table shows Thursday, Dec. 24 closes versus Wednesday, Dec. 23; changes are my own arithmetic from consecutive closes. Index closes are FMP end-of-day data and match the closes and point changes in AP's table<sup class="cite"><a href="#ref-3" title="Source 3">3</a>,<a href="#ref-41" title="Source 41">41</a></sup>. The VIX close is FMP's, matching the 14.82 close AD HOC NEWS reported<sup class="cite"><a href="#ref-3" title="Source 3">3</a>,<a href="#ref-42" title="Source 42">42</a></sup>. Treasury yields are from the Treasury's daily par yield curve for Dec. 24<sup class="cite"><a href="#ref-43" title="Source 43">43</a></sup> and match FMP, which also supplied Wednesday's values<sup class="cite"><a href="#ref-3" title="Source 3">3</a></sup>. Gold is the February futures contract: FMP's GCUSD settlement, matching the $3,646.70 settlement The Edge reported<sup class="cite"><a href="#ref-3" title="Source 3">3</a>,<a href="#ref-44" title="Source 44">44</a></sup>. Bitcoin is FMP's daily value for Sunday, Dec. 27 (UTC days) versus Saturday's $49,307.60, cross-checked with Alpha Vantage, whose Dec. 27 close was $49,249.08, within 0.02% of FMP<sup class="cite"><a href="#ref-3" title="Source 3">3</a>,<a href="#ref-45" title="Source 45">45</a></sup>.
- **Monday morning prices:** the S&P 500 futures quote carries FMP's own time stamp (4:19 a.m. ET on Dec. 28) and its previous-close value<sup class="cite"><a href="#ref-3" title="Source 3">3</a></sup>.
- **Serbia:** the shares are preliminary results from the Republic Electoral Commission, as Euronews reported them late Sunday, U.S. time<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>.
- **Box office:** weekend figures are studio estimates as AP reported them on Sunday; the $275 million and $296.7 million are for all films in release<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
- **Deep dive, speed:** 7.8 km/s × 3,600 = 28,080 km/h; a 105-meter pitch divided by 7,800 m/s is 0.0135 seconds. The 9.3 to 9.8 km/s budget adds the 1.5 to 2 km/s of drag and gravity losses to 7.8<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>.
- **Deep dive, exhaust speed:** specific impulse times standard gravity (9.80665 m/s², rounded to 9.81)<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>: 311 s gives 3,051 m/s and 343 s gives 3,365 m/s<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. 24,900 newtons ÷ 9.81 = 2,538 kg; 733 ÷ 24.9 = 29.4. The horsepower figures are Wikipedia's conversions<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.
- **Deep dive, rocket equation:** 3.36 × ln 2.718 = 3.36; 3.36 × ln 7.39 = 6.72; 3.36 × ln 20.1 = 10.1. A single rocket reaching 9.4 km/s needs a mass ratio of e^(9.4 ÷ 3.36) = 16.4, so the propellant share is 1 − 1 ÷ 16.4 = 93.9%. It ignores the losses that change with how the rocket flies.
- **Deep dive, worked example:** a round-number illustration, not Rocket Lab's figures. Only the 13,000 kg liftoff mass, the 300 kg maximum payload to low orbit<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup> and the exhaust speeds<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup> are Electron's; the split between stages and the empty weights are invented. Stage 1 uses the sea-level exhaust speed throughout, which understates it; the one-stage case uses the vacuum value throughout, which overstates it. Electron missions can add a third, small Kick Stage with its own Curie engine, left out here<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.
- **Deep dive, price per kilogram:** $350,000 ÷ 50 kg = $7,000<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>; $7.8 million ÷ 300 kg = $26,000<sup class="cite"><a href="#ref-28" title="Source 28">28</a>,<a href="#ref-19" title="Source 19">19</a></sup>. The $7.8 million is Rocket Lab's average launch revenue per launch in July to September 2026, while the SpaceX figure is a quoted price; many Electron missions carry less than 300 kg.
- **The quarter:** July to September 2026 versus a year earlier, as reported<sup class="cite"><a href="#ref-34" title="Source 34">34</a>,<a href="#ref-28" title="Source 28">28</a></sup>. The fourth-quarter outlook is compared with fourth-quarter 2025 revenue of $179.7 million<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup>; the third-quarter guidance is from the second-quarter release<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup>. Space Systems' share is 214.8 ÷ 267.8 = 80.2%.
- **Diagrams:** the rocket-equation curve is computed from the equation with 3.36 km/s exhaust<sup class="cite"><a href="#ref-24" title="Source 24">24</a>,<a href="#ref-21" title="Source 21">21</a></sup>; the pump drawing is simplified; the staging chart draws the worked example.
- **General background (not tied to a cited page):** that an orbiting object is falling while moving sideways fast enough to keep missing the ground; that gravity and air slow a climbing rocket; the skateboard and cart comparisons; what thrust is; that specific impulse in seconds is the time a kilogram of propellant could hold up its own weight; e and natural logarithms; that a nozzle is the bell-shaped exhaust opening; that hypersonic means more than five times the speed of sound; that a rideshare flight carries many satellites; what a tank dome is; that carbon composite is used in racing bikes; the length of a soccer pitch; that a point streak counts games with a goal or assist; that a lighter tank leaves less mass to push.
- **Spaced repetition:** summaries of earlier deep dives, with figures as those briefings reported them<sup class="cite"><a href="#ref-16" title="Source 16">16</a>,<a href="#ref-17" title="Source 17">17</a></sup>.
- **Connectors used:** FMP (indexes, VIX, Treasury rates, gold, bitcoin, futures) and Alpha Vantage (bitcoin); Rocket Lab's filings were read directly from www.sec.gov, and Treasury data from its own site; Hanging Context, with provenance by Synorb, served as a lead for weekend sports results.

<!-- econ-notes -->
- The 8:30 a.m. figures are advance estimates from the U.S. Census Bureau for November 2026, released Dec. 28, per ActionForex (trade), StockAnalysis (trade and inventories) and Trading Economics (wholesale inventories).
- October's $149.7 billion goods deficit is the revised figure, as stated by ActionForex and StockAnalysis. October's wholesale inventory change (1.1%) is as stated by StockAnalysis and Trading Economics.
- Month-over-month changes are as the sources state them; none were computed here.
<!-- /econ-notes -->

</details>

</section>

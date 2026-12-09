---
title: "How a chip with billions of switches gets designed"
date: 2026-12-09 07:00:00 -0500
covering: "Tuesday, Dec. 8"
summary: "The S&P 500 rose 0.5% and the Nasdaq 0.8% as technology stocks rebounded, with Microsoft up 4.0%, Brent crude settled up 1% at $90.75 after a drone strike on a Saudi gas facility, and the U.S. imposed new sanctions on dozens of Iran-linked targets. When diving deep, learn about how engineers turn a written description of a chip into a map of billions of switches, using design software of the kind Synopsys sells, and why every signal on the chip has to finish its trip before the next tick of its clock."
description: "The S&P 500 rose 0.5% and the Nasdaq 0.8% as technology stocks rebounded, with Microsoft up 4.0%, Brent crude settled up 1% at $90.75 after a drone strike on a Saudi gas facility, and the U.S. imposed new sanctions on dozens of Iran-linked targets. When diving deep, learn about how engineers turn a written description of a chip into a map of billions of switches, using design software of the kind Synopsys sells, and why every signal on the chip has to finish its trip before the next tick of its clock."
field: "electrical and computer engineering / chip design (electronic design automation)"
deep_minutes: 12
snorkel_minutes: 3
sections:
  - { label: "Markets", id: markets }
  - { label: "Politics and world", id: politics-and-world }
  - { label: "Quick hits", id: quick-hits }
  - { label: "Spaced repetition", id: spaced-repetition }
  - { label: "Deep dive", id: deep-dive, deep: true }
  - { label: "References", id: references }
---

## Markets: Stocks rise as tech stocks rebound
{: #markets}

<div class="table-wrap" markdown="1">

| Measure | Close | Change on the day |
| --- | --- | --- |
| S&P 500 | 7,257.08 | +34.54 (+0.48%) |
| Dow Jones | 50,738.80 | +318.19 (+0.63%) |
| Nasdaq Composite | 24,026.10 | +200.06 (+0.84%) |
| 10-year Treasury yield | 5.01% | 0.00 pt |
| 2-year Treasury yield | 4.83% | +0.04 pt |
| Brent crude | $90.75 | +$0.86 (+0.96%) |
| Bitcoin | $47,296.49 | -$95.78 (-0.20%) |

</div>

- **What happened:** The S&P 500 rose 0.5%, the Dow 0.6% and the Nasdaq 0.8% on Tuesday after swinging between gains and losses during the day, per AP<sup class="cite"><a href="#ref-1" title="Source 1">1</a>,<a href="#ref-3" title="Source 3">3</a></sup>. Microsoft rose 4.0% to $476.88<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup>. Bitcoin ended Tuesday down 0.2% (my own arithmetic from FMP daily data)<sup class="cite"><a href="#ref-3" title="Source 3">3</a></sup>.
- **Stated reasons:** AP said technology stocks rebounded from a two-day sell-off and powered the gains, with gains at Microsoft and Apple helping offset losses at companies more focused on artificial intelligence<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>.
- **Rates and central banks:** The 10-year Treasury yield held at 5.01% and the 2-year rose to 4.83% from 4.79% on Monday, per Treasury data and AP<sup class="cite"><a href="#ref-4" title="Source 4">4</a>,<a href="#ref-3" title="Source 3">3</a>,<a href="#ref-2" title="Source 2">2</a></sup>.
- **Oil:** Brent crude rose 86 cents, or 1%, to $90.75 a barrel after a drone strike on a Saudi gas facility brought the risk of further Middle East supply disruptions back into focus, The Nation reported<sup class="cite"><a href="#ref-6" title="Source 6">6</a></sup>.
- **Earnings:** selected large companies that reported on Tuesday, before the open or after the close. Synopsys is today's deep dive, covered there.
    - **AutoZone** (auto parts stores in the U.S., Mexico and Brazil), before the open: first-quarter net sales of $5.0 billion for the 12 weeks to Nov. 21, up 7.2% from the first quarter of fiscal 2026; total same-store sales up 3.7% in constant currency (4.1% as reported); diluted EPS of $37.51, versus $31.04 a year earlier<sup class="cite"><a href="#ref-7" title="Source 7">7</a></sup>.
        - **Quality and guidance:** gross margin rose 170 basis points to 52.7%, and the company says a 167-basis-point net non-cash LIFO (an inventory accounting method) impact drove the increase; operating expenses rose to 34.6% of sales from 34.0%, mainly on investments to support growth<sup class="cite"><a href="#ref-7" title="Source 7">7</a></sup>. The release gives no financial outlook<sup class="cite"><a href="#ref-7" title="Source 7">7</a></sup>.
    - **Lululemon** (athletic apparel), after the close: third-quarter net revenue down 9% to $2.3 billion from the third quarter of 2025; comparable sales down 13% (Americas down 19%); diluted EPS of $1.74, versus $2.59 a year earlier, including $0.56 a share from tariff refunds and interest<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>.
        - **Quality and guidance:** gross margin rose 150 basis points to 57.1%, but $85.5 million of tariff refunds added 360 basis points, so without them the margin would have been about 53.5%, below a year earlier (my own arithmetic)<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>. Full-year 2026 revenue guidance was cut to $10.260 billion-$10.360 billion from $10.350 billion-$10.500 billion, and diluted EPS to $9.34-$9.59 from $9.48-$9.73<sup class="cite"><a href="#ref-8" title="Source 8">8</a>,<a href="#ref-9" title="Source 9">9</a></sup>. The company plans to stop selling footwear in the first half of 2027<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>.
    - **Casey's General Stores** (convenience stores and fuel), after the close: second-quarter diluted EPS of $5.95, up 7.6% from a year earlier, and net income of $220.6 million, up 6.9%; inside same-store sales (everything but fuel) up 4.0%<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>.
        - **Quality and guidance:** fuel same-store gallons fell 1.4%, but the fuel margin rose to 43.5 cents a gallon from 41.6 cents; prepared food and dispensed beverage sales were driven mainly by more customer traffic, with strength in whole pizzas and hot sandwiches<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>. Fiscal 2027 EBITDA growth guidance was raised to 10%-12% from 8%-10%<sup class="cite"><a href="#ref-10" title="Source 10">10</a>,<a href="#ref-11" title="Source 11">11</a></sup>.
    - **GameStop** (video game and collectibles retailer), after the close: third-quarter net sales of $746.0 million, down 9.1% from a year earlier; diluted EPS of $0.06, versus $0.13<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>.
        - **Quality and guidance:** operating income rose to $163.7 million from $41.3 million, and gross profit rose $68.8 million as sales shifted toward higher-margin products; collectibles sales rose 47% to $376.6 million, just over half of net sales, and the sales drop mainly reflects planned store closures and the sale of the French business<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. Net income included a $430.5 million loss on a convertible note exchange and a $330.7 million unrealized gain on eBay shares; the release gives no outlook<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>.
- **Ahead:** the Bureau of Labor Statistics releases the November consumer price index on Thursday, Dec. 10, at 8:30 a.m. ET<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.

## Politics and world: facts only
{: #politics-and-world}

- **Iran war:** The U.S. imposed new sanctions on dozens of Iran-linked individuals, entities and vessels on Tuesday, and the U.S. Treasury said it has sanctioned more than 280 targets since the campaign began, Al Jazeera reported<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. The Saudi-led coalition said its air defenses intercepted missiles the Houthis launched toward Riyadh, and Iranian Foreign Minister Abbas Araghchi said Tehran's proposal for a negotiated settlement "remains on the table," per Al Jazeera<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
- **Water:** The UN Water Conference, co-hosted by the United Arab Emirates and Senegal, runs Dec. 8-10 in Abu Dhabi, Reuters reported<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. Around 2.1 billion people lack safely managed drinking water and 3.4 billion lack safely managed sanitation, according to UN figures cited by Reuters, which said success would mean progress toward a governance framework to be negotiated at a 2028 conference in Dushanbe, Tajikistan<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

## Quick hits
{: #quick-hits}

- *(Dec. 8)* **Spurs and Celtics reach the NBA Cup final.** Victor Wembanyama had 35 points, 14 rebounds and three blocks as San Antonio beat Memphis 109-91, and Jayson Tatum had 33 points and 10 rebounds as Boston beat Atlanta 111-97 in Tuesday's semifinals, per NBA.com<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. The two teams meet for the title on Dec. 11 at Hinkle Fieldhouse in Indianapolis, on the campus of Butler University<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
- *(Dec. 8)* **Pigeons follow each other's gaze to spot a predator.** Pigeons foraging in flocks follow each other's gaze to find where a predator is before they flee, researchers report in PLOS Biology<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Using high-resolution head tracking, the team found the birds responded to how long flockmates looked toward the predator stimulus, rather than to cues such as movement or heads-up watchfulness<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Why it matters: groups gain from passing on warnings, but vague signals can cause false alarms, and following a gaze could let a bird check the threat's location before a costly escape, the authors write<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. The study tested domestic pigeons with a predator stimulus in an experiment<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
- *(Dec. 8)* **A crystal that chills to a sliver above absolute zero.** A europium-based magnetic crystal, Eu2MgSi2O7, shows a giant magnetocaloric effect, researchers report in PNAS<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. Such materials cool down when a magnetic field around them is removed, which can be used for refrigeration. Its peak entropy change, a measure of that cooling power, was about 1.5 times that of a commercial magnetic coolant, and a cooling run reached 151 millikelvin, about 0.15 degree above absolute zero<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. Why it matters: the authors call the material a platform for this kind of sub-kelvin refrigeration<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. The results are laboratory measurements and simulations, not a working refrigerator product<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.
- *(Dec. 8)* **Brain immune cells as delivery trucks.** Researchers cleared mice's own microglia (the brain's resident immune cells) with a drug and transplanted engineered microglia that make BDNF, a growth factor that supports nerve cells, when the mice receive the antibiotic doxycycline, according to a PNAS paper<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. The engineered cells spread through large areas of the brain, and doxycycline raised BDNF levels<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. Why it matters: microglia have been proposed as vehicles for delivering biological medicines, and clearing them with a drug is closer to clinical use than radiation, the authors write<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. It is a proof of concept in mice<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.

## Spaced repetition
{: #spaced-repetition}

<details class="dd-collapse" markdown="1">
<summary>Review two earlier deep dives (tap to open)</summary>


### One day ago: What holds a house up, and why parts of it are built in factories (Toll Brothers)

*Deep dive covering Monday, Dec. 7, 2026, in the Tuesday, Dec. 8 briefing*<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>

**What was covered.** In 2025, 94% of new U.S. single-family homes were framed in wood, and framing took about 3.7 weeks of an average 25.3-week build, per the NAHB (National Association of Home Builders)<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. In September 2026, 57% of builders reported a shortage of framing crews<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. Toll Brothers, which reported its quarter on Dec. 7, makes some of its own wall panels and roof and floor trusses in its own plants<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.

**How it works.** Picture a bucket brigade passing weight hand to hand down to the ground<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.

1. **The load path.** Every load (roof, snow, walls, people, wind) must be handed down an unbroken chain to the soil; builders count loads in psf (pounds per square foot)<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.
2. **Studs.** Upright 2-by-4s (really 1.5 by 3.5 inches), usually 16 inches apart, carry weight by being squeezed; sheathing (plywood or OSB, oriented strand board) nailed to them keeps them from buckling sideways<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.
3. **Trusses.** Triangles keep their shape, so a roof truss of thin boards can span the house<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.
4. **Wind.** Wind racks walls sideways and lifts roofs; sheathed shear walls and metal straps tie the chain together<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.
5. **Footings.** The IRC (International Residential Code) presumes clay can bear 1,500 psf; a wide concrete footing spreads the wall's load so the soil can hold it<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.

**Why it matters.** In the worked example, a wall of a 32-foot-wide house carried 740 pounds per foot: about 2,540 psf on a bare 3.5-inch board, but 740 psf on a 12-inch footing<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. Only 3% of 2025's single-family homes were modular, panelized or pre-cut, and Canadian lumber faces almost 35% in U.S. import taxes<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.

**Test yourself**

1. *What keeps a slender stud from bowing sideways?* The sheathing nailed to it braces it across its thin side<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.
2. *Why do walls stand on wide footings?* Soil is much weaker than wood; spreading the load keeps the pressure under what the ground can bear, such as 1,500 psf for clay<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.
3. *Why can thin boards carry a wide roof?* They are joined in triangles, which cannot change shape without a side changing length<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.

### Three days ago: Why so many kids need glasses, and the contact lens that slows it (CooperCompanies)

*Deep dive covering Friday, Dec. 4, 2026, in the Saturday, Dec. 5 briefing*<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>

No deep dive covered Saturday, Dec. 5, so this is the nearest earlier one.

**What was covered.** About one in three children and teenagers worldwide is nearsighted, up from about 24% in 1990 to about 36% in 2023, per a 2025 review<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. On Dec. 3, 2026, CooperCompanies said MiSight, its contact lens that aims to slow myopia (nearsightedness) in children, grew 11% organically last quarter<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. The deep dive explained why a child's eye can grow too long and how a lens with rings tries to slow it<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.

**How it works.** Picture the eye as a slide projector (the cornea and lens) and a screen on wheels (the retina)<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.

1. **Too long.** In myopia the eyeball has grown too long, so far images focus in front of the retina; a minus-power lens pushes the focus back<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.
2. **Blur steers growth.** When light focuses behind the retina (hyperopic defocus), the eye tends to grow longer; when it focuses in front (myopic defocus), growth tends to slow<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.
3. **Glasses leave the edges behind.** Single-power glasses sharpen the center but can leave the edges of the image focused behind the retina, which can keep the eye growing<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.
4. **The rings.** MiSight has a 3.36-millimeter clear center and treatment rings that create 2.00 D (diopters, a unit of focusing power) of myopic defocus; over three years it cut myopia progression by 59% and eye growth by 52% versus an ordinary one-day lens<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.

**Why it matters.** High myopia (-5 D or worse) makes retinal detachment five or six times more likely<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. In the worked example, slowing a -2.00 D 9-year-old by 59% left her at about -2.62 D instead of -3.50 D after three years<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. The FDA (Food and Drug Administration) approved MiSight in 2019 and authorized Stellest eyeglass lenses (71% less progression over two years) in 2025, but declined Sydnexis's low-dose atropine drop; an advisory committee questioned its evidence on Oct. 30, 2026<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.

**Test yourself**

1. *Why do most nearsighted eyes see far things blurry?* The eyeball is too long, so light from far away focuses in front of the retina instead of on it<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.
2. *How is MiSight meant to slow myopia?* Its treatment rings put part of the light in front of the retina, a "slow down" signal, while the clear center keeps vision sharp<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.
3. *Does myopia control stop nearsightedness?* No; children in the MiSight trial still got more nearsighted, just more slowly<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.


</details>

## Deep dive: How a chip with billions of switches gets designed
{: #deep-dive .deep-dive-head}

<div class="dd-nav-slot"></div>

<details class="dd-collapse dd-snorkel" id="snorkel" markdown="1">
<summary>Short on time? Snorkel: the 3-minute version (tap to open)</summary>

*Every fact here comes from the deep dive below and its sources.*

Nvidia's Blackwell chips, which Nvidia calls the engine behind AI factories, pack 208 billion transistors. A transistor is a microscopic switch that is either on or off, so that is 208 billion switches, and each one has to be wired to others in exactly the right way. Nobody draws that many switches by hand, so how does a chip like this actually get designed?

The easiest way to picture it is to imagine building a whole city out of a catalog of prefab buildings. First the planners write down what the city has to do. Then they pick buildings from the catalog, give each one a lot, lay out the streets, and check that the delivery trucks can finish their rounds on schedule, all before anyone pours any concrete. Chip design follows the same order, just with far smaller pieces.

The first big idea is that engineers describe the chip in code instead of drawing it. They write down what the chip should do, using a special programming language, and that is a bit like the written plan for the city: it says a school should be next to the homes, but it does not say which bricks to use. Software then turns that description into a network of small building blocks called logic gates, which are tiny groups of switches that each make one simple yes-or-no decision. These gates are picked from the chip factory's catalog of ready-made, already tested designs, so the software is really choosing prefab buildings rather than inventing new ones.

The second idea is that the software has to place all those parts and wire them together, and then make sure everything keeps up with the clock. Placing the parts means finding every block a spot on the chip, and wiring them means drawing every connection between them, which uses stacked layers of wires (modern processes can stack more than 10 of them), a bit like a city with streets, overpasses and tunnels. Where things sit matters, because a longer wire takes longer to carry a signal, so blocks that talk to each other a lot should be close together, the way a bakery belongs near the homes it serves. The clock matters too, because most chips work in step to a steady beat. Every signal has to finish its trip before the next tick, or it misses its moment, and software checks every route to catch the ones that would be late. You can think of it as every delivery truck having to reach its next stop before the traffic light changes.

The third idea is to test the design before it goes to the factory. Once a chip is built, mistakes are expensive to fix, so engineers try hard to prove the design really does what the code promised before the final layout is handed off for manufacturing. Simulating a whole large chip on a regular computer is slow, so companies also use emulators, which are racks of special hardware that hold a copy of the design and run it fast enough to test real software on a chip that does not exist yet. The stakes are high: in a 2024 study, only 14% of custom chip projects worked as intended on the first try. Testing like this is a bit like running traffic simulations for months before anyone builds a road.

So where does Synopsys fit in? It does not make the chips in this story; it sells the design software, the emulation hardware and some ready-made design blocks that engineers use to do these steps.

Why does this matter? A modern digital chip has to pass through this pipeline of describing, picking parts, laying out, timing and testing before it is handed off for manufacturing, and because first-try success was only 14% in that study, catching bugs before the factory takes much of the work.

</details>



Nvidia's Blackwell graphics processors, which Nvidia calls the engine behind AI factories, pack 208 billion transistors<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>. A transistor is a microscopic switch, on or off, so that is 208 billion switches, each wired to others in exactly the right way. Nobody draws them by hand. Engineers write down what the chip should do, and software turns that description into the detailed map a factory prints. Synopsys calls itself a global leader in supplying that software<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>. On Dec. 8, it reported record fourth-quarter revenue of $2.612 billion, and CEO Sassine Ghazi said AI "is accelerating demand for compute"<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>. This deep dive follows a chip from a page of code to the file sent to the factory.

### The short version

Engineers describe what a chip must do in a special programming language<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. Software translates that description into a network of small ready-made building blocks called logic gates, picked from a factory's catalog<sup class="cite"><a href="#ref-26" title="Source 26">26</a>,<a href="#ref-27" title="Source 27">27</a></sup>. It then finds every block a spot on the chip and draws the wires between them, on stacked layers of wiring, which modern processes can pile more than ten high<sup class="cite"><a href="#ref-28" title="Source 28">28</a>,<a href="#ref-29" title="Source 29">29</a></sup>. Because the whole chip moves in step to a clock, the software checks that every signal finishes its trip before the next tick<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>. Finally, engineers test the design hard before it goes to the factory, because mistakes found later are costly: in a 2024 industry study, only 14% of custom chip projects worked on the first try<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>. Synopsys sells software and hardware used to design and test chips<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>.

### Key terms

<div class="table-wrap" markdown="1">

| Term | Plain meaning |
| --- | --- |
| Logic gate | A small group of transistors that makes one simple yes-or-no decision; the simplest are basic functions such as NAND, NOR and XOR<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. |
| Hardware description language (HDL) | A programming language that describes what a circuit does and when, which software can turn into a circuit<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. |
| Synthesis | The software step that turns the description into a network of logic gates from a library<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. |
| Standard cell | A pre-designed gate in that library; cells share a fixed height so they can be placed in rows<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. |
| Place and route | Deciding where every part sits on the chip (placement) and drawing every wire between them (routing)<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>. |
| Static timing analysis | A check that computes how long signals take on every path, without running a full simulation<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>. |
| Tape-out | The final stage of design, when the finished layout is handed off for manufacturing<sup class="cite"><a href="#ref-31" title="Source 31">31</a></sup>. |

</div>

### How it works

Here is the picture to carry through: building a whole city from a catalog of prefab buildings. First the planners write down what the city must do. Then they pick buildings from the catalog, find each one a lot, lay the streets, and check that delivery trucks can make their rounds on schedule, all before anyone pours concrete. Chip design follows the same order.

**1. Writing down what it should do (the description).** Chip engineers write code in a hardware description language, such as Verilog. These languages were created to describe a circuit at what engineers call the register-transfer level: how data flows from one storage spot to the next, and when<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. A line might say, in effect, *add these two numbers and keep the answer at the next tick of the clock*. In the city picture, this is the written plan: a school next to the homes, a road linking them. It says what must happen, not which bricks to use.

**2. Picking parts from the catalog (synthesis).** Transistors work in small teams called logic gates: a few switches wired so that together they make one simple yes-or-no decision. Next, synthesis software turns that description into an actual circuit made of logic gates, limited to the gates available in the chip factory's library<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. That library is a set of standard cells: each one is a gate already designed and tested for that factory's process, and the simplest are basic yes-or-no functions such as NAND, NOR and XOR<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. A NAND gate, for example, outputs "off" only when both of its inputs are on, and every kind of logic can be built from enough of them. All the cells share the same height, which lets software line them up in rows, like houses along a street, and makes automated layout easier<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. In the city picture, this is choosing prefab buildings from the catalog.

**3. Finding every part a spot and wiring it (place and route).** Then comes the layout. Placement decides where every component sits, and routing designs all the wires needed to connect them<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>. Wires on the same level cannot cross, so modern chip processes can stack more than 10 layers of metal wiring above the transistors<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>, like a city with streets, overpasses and tunnels. Placement matters because a longer wire takes longer to carry a signal, so blocks that talk to each other often should sit close together. In the city picture, it is like zoning: put the bakery near the homes it serves, or the bread arrives late.

**4. Racing the clock (timing).** Most chips work in step to a clock. A chip running at 2 gigahertz ticks 2 billion times a second, so each tick lasts half a nanosecond, or 500 picoseconds (a picosecond is a trillionth of a second; my own arithmetic). A signal that leaves one storage spot at a tick has to pass through its gates and wires and reach the next storage spot before the following tick. If it arrives too late, it misses the moment it should move on, and static timing analysis flags that as a violation<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>. The slowest route through the chip is called the critical path<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>, and it sets how fast the whole chip can run. Static timing analysis computes these delays without simulating the whole circuit<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>, which lets software check every path. In the city picture, every delivery truck must reach its next stop before the traffic light changes, on every route in town.

**5. Testing before the concrete is poured (verification).** Tape-out is the last stage of design, when the finished layout is handed off to be manufactured<sup class="cite"><a href="#ref-31" title="Source 31">31</a></sup>. Before that, engineers try to prove the design really does what the code promised. Small pieces can be checked in simulation software, but simulating a whole large chip is slow. So companies also use emulators: racks of special hardware that hold a copy of the design and run it fast enough to test real software on a chip that does not exist yet. The stakes are high. In the 2024 Wilson Research Group study for Siemens EDA, only 14% of custom chip projects achieved first-silicon success, meaning the first chips back from the factory worked as intended, and Harry Foster of Siemens wrote that 60% to 70% of the engineering effort in chip projects belongs in verification<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>. In the city picture, this is running traffic simulations for months before anyone builds a road.


<figure class="diagram"><img src="/assets/diagrams/2026-12-09-design-flow.svg" alt="Diagram of the chip design flow as five steps: write the description in code, synthesis turns it into logic gates from a library, place and route puts the gates on the chip and wires them on many stacked layers, timing checks every path against the clock, and verification tests the design before tape-out to the factory" loading="lazy"><figcaption>Figure: The chip design flow, simplified (an illustration). Code is turned into gates<sup class="cite"><a href="#ref-25" title="Source 25">25</a>,<a href="#ref-26" title="Source 26">26</a>,<a href="#ref-27" title="Source 27">27</a></sup>, the gates are placed and wired<sup class="cite"><a href="#ref-28" title="Source 28">28</a>,<a href="#ref-29" title="Source 29">29</a></sup>, every path is checked against the clock<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>, and the design is tested before tape-out<sup class="cite"><a href="#ref-31" title="Source 31">31</a>,<a href="#ref-32" title="Source 32">32</a></sup>.</figcaption></figure>


### Step by step: one signal racing the clock

A worked illustration with round numbers. The gate and wire delays below are assumptions chosen to show the idea, not figures from a real chip.

1. **Set the budget.** At 2 gigahertz, one clock tick lasts 1 ÷ 2,000,000,000 seconds, which is 500 picoseconds (my own arithmetic).
2. **Count the gates.** Suppose a signal must pass through 12 gates, each taking an assumed 30 picoseconds: 12 × 30 = 360 picoseconds (my own arithmetic).
3. **Add the wires.** Suppose the wires between those gates add an assumed 100 picoseconds. The trip takes 360 + 100 = 460 picoseconds, 40 picoseconds inside the budget (my own arithmetic). On time.
4. **A bad placement.** Now suppose placement puts one of those gates on the far side of a busy block, adding an assumed 80 picoseconds of extra wire. The trip takes 540 picoseconds, 40 picoseconds too late (my own arithmetic). That is a timing violation.
5. **Fix it by moving the part.** Move the gate back near its neighbors, so the detour costs only an assumed 20 picoseconds: 460 + 20 = 480 picoseconds, 20 picoseconds to spare (my own arithmetic).
6. **Or slow the clock.** The other fix is to give every signal more time: a 540-picosecond tick means a clock of 1 divided by 540 trillionths of a second, or about 1.85 gigahertz, so the whole chip runs about 7.4% slower (my own arithmetic).


<figure class="diagram"><img src="/assets/diagrams/2026-12-09-timing-steps.svg" alt="Step diagram of a 500-picosecond clock budget: 12 gates at 30 picoseconds make 360, wires add 100 for 460 (on time); a bad placement adds 80 for 540 (40 late); moving the gate back costs 20 for 480 (on time); or the clock slows to about 1.85 gigahertz" loading="lazy"><figcaption>Figure: The worked example, step by step (an illustration; all gate and wire delays are assumptions; the arithmetic is my own). A signal is late when it arrives after the clock tick<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>.</figcaption></figure>


### Where it shows up today

**AI chips the size of a factory's limit.** Nvidia says each Blackwell GPU (graphics processing unit) packs 208 billion transistors in two dies (separate pieces of silicon, the material chips are made on), each as large as the factory's printing equipment allows, joined by a 10-terabyte-per-second chip-to-chip link so they work as one GPU<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>.

**Chips built from several pieces.** On July 23, 2026, Synopsys said AMD used its multi-die tools to design the Instinct MI455X, an AI chip assembled from several pieces of silicon, and ran emulation models as large as 20 billion gates<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>.

**Software before silicon.** Emulators let chip companies start running and fixing the software for a chip before the chip exists. In February 2025, Synopsys put the capacity of its HAPS-200 system at up to 10.8 billion gates and its ZeBu-200 at up to 15.4 billion gates<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>.

### What's changing now

**AI agents join the design team.** On Sept. 28, 2026, Synopsys introduced AgentEngineer: specialized AI agents that direct smaller agents, each completing a specific, bounded engineering task, per Tom's Hardware, with general availability planned for the end of 2026, Synopsys says<sup class="cite"><a href="#ref-35" title="Source 35">35</a>,<a href="#ref-36" title="Source 36">36</a></sup>. One example, per Tom's Hardware: an agent that reads test logs and signal traces to find a bug's root cause, then rewrites small parts of the design code to show the bug is fixed<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>. Our read: bug-hunting could be a natural first job for such agents, since verification takes a large share of a chip team's effort.

**Chips made of several dies.** Some designs join several dies instead of using one giant piece of silicon, as Blackwell (two dies) and the MI455X do<sup class="cite"><a href="#ref-24" title="Source 24">24</a>,<a href="#ref-33" title="Source 33">33</a></sup>. In September 2025, Synopsys said its 3DIC Compiler tool automates wiring between dies and checks the multi-die design as a whole, and had been used in multiple customer tape-outs<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup>. Our read: placement and timing may then have to work across several pieces at once, not just within one.

**Physics joins the logic.** Synopsys completed its acquisition of Ansys, a maker of simulation software that predicts how products will perform in the real world, in July 2025<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup>. On Dec. 8, Ghazi said AI is "driving greater adoption of simulation"<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>. Our read: as chips are stacked and packed more tightly, heat and physical stress could become a larger part of the design work.

### What limits it

**First-try success is rare.** In the 2024 study, only 14% of custom chip projects worked as intended on the first pass, and Foster wrote that even small oversights can lead to respins (redesigning and remaking the chip) costing millions of dollars<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>.

**Cost.** In 2023, the research firm International Business Strategies estimated that developing a fairly large chip from scratch at the 2-nanometer generation (one of the factories' newest manufacturing generations) would cost $725 million, for a company starting without any ready-made blocks of its own<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup>.

### The quarter in brief

**Its role in this story:** Synopsys supplies the tools, not the chips. It sells the electronic design automation software engineers use to design and test chips, and hardware used to validate them<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>. Its Design IP segment sells ready-made blocks that customers drop into their own chips, such as interface, foundation and security blocks<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>. Since July 2025 it has also sold Ansys simulation software<sup class="cite"><a href="#ref-37" title="Source 37">37</a>,<a href="#ref-22" title="Source 22">22</a></sup>.

In its fiscal fourth quarter (August to October 2026), revenue rose to $2.612 billion from $2.255 billion a year earlier; Design Automation revenue was $2,089.0 million versus $1,847.7 million, and Design IP $523.4 million versus $407.2 million<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>. GAAP diluted EPS fell to $0.84 from $2.39, while non-GAAP EPS rose to $4.42 from $2.90<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>. Fiscal 2026 revenue was $9.774 billion, up about 39% from $7.054 billion, with Ansys contributing $3.030 billion, and backlog ended the year at about $14 billion<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>. For fiscal 2027, Synopsys expects revenue of $11.100 billion to $11.200 billion, which it says is consistent with guidance it gave at its Investor Day, versus $9.774 billion in fiscal 2026; the targets assume no further changes to export control restrictions<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>.

### Why it matters

- **U.S. export rules reach chip-design software.** U.S. export rules restrict exports of design software made for developing certain chips and for advanced multi-chip packaging, and China export restrictions, including some imposed in mid-2025 and later rescinded, hurt its business in China, the company says<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>. Our read: without these tools, designing leading-edge chips could be much harder, which may be why they are treated as strategic.
- **Designing the newest chips is costly and risky.** In 2023, International Business Strategies estimated that designing a fairly large 2-nanometer chip from scratch would cost $725 million for a company with no ready-made blocks of its own<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup>, and only 14% of custom chip projects worked on the first try in the 2024 study<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>. Our read: leading-edge design may stay limited to companies with very large budgets, and tools that cut design time or respins could widen that group.
- **AI hardware runs through this pipeline.** Each Blackwell GPU packs 208 billion transistors across two dies<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>, and in July 2026 Synopsys said AMD used its multi-die tools, with emulation models of up to 20 billion gates, to design the MI455X<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>. Our read: as AI chips grow larger and split into several dies, how fast they can be designed and checked could become one of the limits on how quickly new AI hardware arrives.

### Talking points

- An Nvidia Blackwell GPU has 208 billion transistors<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>, far too many to place by hand; place-and-route software does that job<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>.
- Chip design runs like city planning: write the plan, pick catalog parts, place and wire them, race the clock, then test before building<sup class="cite"><a href="#ref-25" title="Source 25">25</a>,<a href="#ref-26" title="Source 26">26</a>,<a href="#ref-28" title="Source 28">28</a>,<a href="#ref-30" title="Source 30">30</a></sup>.
- At 2 gigahertz, a signal has 500 picoseconds to finish its trip before the next tick (my own arithmetic).
- In a 2024 study, only 14% of custom chip projects worked on the first try<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>.
- To explain to a friend: Synopsys sells the design software, emulators and ready-made chip blocks; its quarterly revenue rose to $2.612 billion, and it expects $11.1 billion to $11.2 billion for fiscal 2027<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>.

<div class="your-call" markdown="1">

### Your Call

*This is forecasting practice about how the world works, not a view on any stock or investment.*

**A big open question:** how much of the work of designing a chip can AI agents take over from engineers?

**What named sources say.** In September 2026, Synopsys said general availability of AgentEngineer was planned for the end of 2026<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup>. On Dec. 8, Ghazi said fiscal 2026 positioned Synopsys "to capitalize on the AI transformation of engineering"<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>. Siemens's Harry Foster wrote that 60% to 70% of the engineering effort in chip projects belongs in verification<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>.

**The variable to watch.** Whether Synopsys moves AgentEngineer from announcement to a product customers can buy, and whether it names customers using the agents. Our read: a general-availability release would be one sign that AI agents are moving from demonstrations into everyday chip-design work.

**The question (#23):** Between Dec. 9, 2026 and March 31, 2027, will Synopsys issue a press release announcing that its AgentEngineer platform (or AgentEngineer agents) is generally available to customers? Releases that announce only previews, early access, demonstrations or planned availability do not count. Resolves by March 31, 2027. Settled by Synopsys press releases (news.synopsys.com).

<div class="dd-poll" data-q="23-20270331"></div>


</div>

<section class="references" markdown="1">

## References
{: #references}

<ol class="refs">
<li id="ref-1"><a href="https://www.timesfreepress.com/news/2026/dec/08/technology-stocks-rebound-pushing-the-sp-500-dow-and-nasdaq-higher/" rel="noopener">Technology stocks rebound, pushing the S&P 500, Dow and Nasdaq higher</a> <span class="pub">— Associated Press (Damian J. Troise), via Chattanooga Times Free Press, Dec. 8, 2026</span></li>
<li id="ref-2"><a href="https://www.bnnbloomberg.ca/markets/2026/12/08/wall-street-opens-higher-ending-two-day-sell-off/" rel="noopener">Technology stocks rebound, pushing the S&P 500, Dow and Nasdaq higher</a> <span class="pub">— Associated Press, via BNN Bloomberg, Dec. 8, 2026</span></li>
<li id="ref-3"><a href="https://site.financialmodelingprep.com/developer/docs" rel="noopener">FMP end-of-day data (S&P 500, Dow, Nasdaq, Brent BZUSD, bitcoin BTCUSD, Treasury rates), Dec. 6-9, 2026</a> <span class="pub">— Financial Modeling Prep</span></li>
<li id="ref-4"><a href="https://home.treasury.gov/api/rates/daily_treasury_yield_curve/current.json" rel="noopener">Daily Treasury Par Yield Curve Rates, latest day (Dec. 8, 2026)</a> <span class="pub">— U.S. Department of the Treasury</span></li>
<li id="ref-5"><a href="https://www.alphavantage.co/documentation/" rel="noopener">Alpha Vantage GLOBAL_QUOTE (MSFT) and DIGITAL_CURRENCY_DAILY (BTC), Dec. 8, 2026</a> <span class="pub">— Alpha Vantage</span></li>
<li id="ref-6"><a href="https://www.nationthailand.com/news/world/40074425" rel="noopener">Brent rises 1% on Dec 8 after drone hits Saudi gas facility</a> <span class="pub">— The Nation (Thailand), Dec. 9, 2026</span></li>
<li id="ref-7"><a href="https://www.sec.gov/Archives/edgar/data/866787/000117184326007951/exh_991.htm" rel="noopener">AutoZone 1st Quarter Total Company Same Store Sales Increase 3.7% (Form 8-K, Exhibit 99.1)</a> <span class="pub">— AutoZone via SEC, Dec. 8, 2026</span></li>
<li id="ref-8"><a href="https://www.sec.gov/Archives/edgar/data/1397187/000139718726000149/lulu-20261101xex991.htm" rel="noopener">lululemon athletica inc. Reports Third Quarter Fiscal 2026 Results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Lululemon via SEC, Dec. 8, 2026</span></li>
<li id="ref-9"><a href="https://www.sec.gov/Archives/edgar/data/1397187/000139718726000126/lulu-20260802xex991.htm" rel="noopener">lululemon second quarter fiscal 2026 results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Lululemon via SEC, Sept. 3, 2026</span></li>
<li id="ref-10"><a href="https://www.sec.gov/Archives/edgar/data/726958/000072695826000093/q2fy2027earningspressrelea.htm" rel="noopener">Casey's Announces Second Quarter Results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Casey's General Stores via SEC, Dec. 8, 2026</span></li>
<li id="ref-11"><a href="https://www.sec.gov/Archives/edgar/data/726958/000072695826000084/q1fy2027earningspressrelea.htm" rel="noopener">Casey's first quarter fiscal 2027 results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Casey's General Stores via SEC, Sept. 8, 2026</span></li>
<li id="ref-12"><a href="https://www.sec.gov/Archives/edgar/data/1326380/000132638026000074/a991-fy26q3earningsrelease.htm" rel="noopener">GameStop Discloses Third Quarter 2026 Results (Form 8-K, Exhibit 99.1)</a> <span class="pub">— GameStop via SEC, Dec. 8, 2026</span></li>
<li id="ref-13"><a href="https://www.bls.gov/schedule/2026/home.htm" rel="noopener">Release schedule, 2026</a> <span class="pub">— U.S. Bureau of Labor Statistics</span></li>
<li id="ref-14"><a href="https://www.aljazeera.com/amp/news/liveblog/2026/12/8/iran-war-live-tehran-wants-real-peace-deal-missile-downed-over-riyadh" rel="noopener">Iran war updates: US unveils new sanctions on Iran</a> <span class="pub">— Al Jazeera, Dec. 8, 2026</span></li>
<li id="ref-15"><a href="https://www.al-monitor.com/originals/2026/12/un-water-talks-seek-momentum-after-climate-summit-divisions" rel="noopener">UN water talks seek momentum after climate summit divisions</a> <span class="pub">— Reuters (Sarah El Safty, Simon Jessop), via Al-Monitor, Dec. 7, 2026</span></li>
<li id="ref-16"><a href="https://www.nba.com/news/emirates-nba-cup-live-updates-semifinals-december-8" rel="noopener">Emirates NBA Cup 2026: Spurs and Celtics advance to the Championship</a> <span class="pub">— NBA.com (Ben Lambert), Dec. 8-9, 2026</span></li>
<li id="ref-17"><a href="https://doi.org/10.1371/journal.pbio.3004106" rel="noopener">Pigeons rapidly transmit information about predator location through gaze-following</a> <span class="pub">— Delacoux, Chimento and Kano, PLOS Biology, published online Dec. 8, 2026 (via PubMed, PMID 43153407)</span></li>
<li id="ref-18"><a href="https://doi.org/10.1073/pnas.2603196123" rel="noopener">Giant magnetocaloric effect in a high-spin Shastry-Sutherland dipolar magnet</a> <span class="pub">— Gong et al., PNAS, published online Dec. 8, 2026 (via PubMed, PMID 43153516)</span></li>
<li id="ref-19"><a href="https://doi.org/10.1073/pnas.2525956123" rel="noopener">Controlled delivery of a neurotrophic factor in the adult mouse brain using engineered microglia</a> <span class="pub">— Hofland et al., PNAS, published online Dec. 8, 2026 (via PubMed, PMID 43153505)</span></li>
<li id="ref-20"><a href="{% post_url 2026-12-08-what-holds-a-house-up-and-why-parts-of-it-are-built-in %}">Daily Briefing: Tuesday, December 8, 2026</a> <span class="pub">— earlier post on this site (deep dive covering Monday, Dec. 7: what holds a house up)</span></li>
<li id="ref-21"><a href="{% post_url 2026-12-05-why-so-many-kids-need-glasses-and-the-contact-lens-that %}">Daily Briefing: Saturday, December 5, 2026</a> <span class="pub">— earlier post on this site (deep dive covering Friday, Dec. 4: why so many kids need glasses)</span></li>
<li id="ref-22"><a href="https://www.sec.gov/Archives/edgar/data/883241/000119312526491035/d165275dex991.htm" rel="noopener">Synopsys Posts Financial Results for Fourth Quarter and Fiscal Year 2026 (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Synopsys via SEC, Dec. 8, 2026</span></li>
<li id="ref-23"><a href="https://www.sec.gov/Archives/edgar/data/883241/000088324126000025/snps-20260731.htm" rel="noopener">Synopsys Form 10-Q for the quarter ended July 31, 2026</a> <span class="pub">— Synopsys via SEC</span></li>
<li id="ref-24"><a href="https://www.nvidia.com/en-us/data-center/technologies/blackwell-architecture/" rel="noopener">NVIDIA Blackwell Architecture</a> <span class="pub">— Nvidia</span></li>
<li id="ref-25"><a href="https://en.wikipedia.org/wiki/Hardware_description_language" rel="noopener">Hardware description language</a> <span class="pub">— Wikipedia</span></li>
<li id="ref-26"><a href="https://en.wikipedia.org/wiki/Logic_synthesis" rel="noopener">Logic synthesis</a> <span class="pub">— Wikipedia</span></li>
<li id="ref-27"><a href="https://en.wikipedia.org/wiki/Standard_cell" rel="noopener">Standard cell</a> <span class="pub">— Wikipedia</span></li>
<li id="ref-28"><a href="https://en.wikipedia.org/wiki/Place_and_route" rel="noopener">Place and route</a> <span class="pub">— Wikipedia</span></li>
<li id="ref-29"><a href="https://en.wikipedia.org/wiki/Back_end_of_line" rel="noopener">Back end of line</a> <span class="pub">— Wikipedia</span></li>
<li id="ref-30"><a href="https://en.wikipedia.org/wiki/Static_timing_analysis" rel="noopener">Static timing analysis</a> <span class="pub">— Wikipedia</span></li>
<li id="ref-31"><a href="https://en.wikipedia.org/wiki/Tape-out" rel="noopener">Tape-out</a> <span class="pub">— Wikipedia</span></li>
<li id="ref-32"><a href="https://news.synopsys.com/2025-02-13-Synopsys-Expands-the-Industrys-Highest-Performance-Hardware-Assisted-Verification-Portfolio-to-Propel-Next-Generation-Semiconductor-and-Design-Innovation" rel="noopener">Synopsys Expands the Industry's Highest Performance Hardware-Assisted Verification Portfolio</a> <span class="pub">— Synopsys, Feb. 13, 2025</span></li>
<li id="ref-33"><a href="https://news.synopsys.com/2026-07-23-Synopsys-Enables-AMD-Instinct-TM-MI455X-GPU-Design-with-Comprehensive-Multi-Die-Solution" rel="noopener">Synopsys Enables AMD Instinct MI455X GPU Design with Comprehensive Multi-Die Solution</a> <span class="pub">— Synopsys, July 23, 2026</span></li>
<li id="ref-34"><a href="https://blogs.sw.siemens.com/verificationhorizons/2025/09/03/why-first-silicon-success-is-getting-harder-for-system-companies" rel="noopener">Why first silicon success is getting harder for system companies</a> <span class="pub">— Harry Foster, Siemens Verification Horizons blog, Sept. 3, 2025</span></li>
<li id="ref-35"><a href="https://www.tomshardware.com/uk/tech-industry/semiconductors/synopsys-debuts-autopilot-platform-for-developing-chips-autonomously-using-ai-new-agentengineer-platform-is-poised-for-general-availability-by-the-end-of-2026" rel="noopener">Synopsys debuts Autopilot platform for developing chips autonomously using AI</a> <span class="pub">— Tom's Hardware (Shane Downing), Sept. 28, 2026</span></li>
<li id="ref-36"><a href="https://www.synopsys.com/blogs/chip-design/long-horizon-agentengineer-solutions.html" rel="noopener">Long-horizon AgentEngineer solutions</a> <span class="pub">— Synopsys blog, Sept. 28, 2026</span></li>
<li id="ref-37"><a href="https://news.synopsys.com/2025-07-17-Synopsys-Completes-Acquisition-of-Ansys" rel="noopener">Synopsys Completes Acquisition of Ansys</a> <span class="pub">— Synopsys, July 17, 2025</span></li>
<li id="ref-38"><a href="https://www.tomshardware.com/news/firm-estimates-a-2nm-chip-now-costs-dollar725-million-to-design" rel="noopener">Firm Estimates a 2nm Chip Now Costs $725 Million to Design</a> <span class="pub">— Tom's Hardware (Anton Shilov), Aug. 31, 2023</span></li>
<li id="ref-39"><a href="https://news.synopsys.com/2025-09-24-Synopsys-Collaborates-with-TSMC-to-Drive-the-Next-Wave-of-AI-and-Multi-Die-Innovation" rel="noopener">Synopsys Collaborates with TSMC to Drive the Next Wave of AI and Multi-Die Innovation</a> <span class="pub">— Synopsys, Sept. 24, 2025</span></li>
</ol>

<details class="dd-collapse dd-notes" markdown="1">
<summary>Notes on the data</summary>


- **Markets table:** Tuesday, Dec. 8 closes. Index closes are FMP end-of-day data, and their percentage changes match those AP reported<sup class="cite"><a href="#ref-1" title="Source 1">1</a>,<a href="#ref-3" title="Source 3">3</a></sup>; Treasury yields are from the Treasury's daily yield curve for Dec. 8<sup class="cite"><a href="#ref-4" title="Source 4">4</a></sup>, with Monday's values from FMP Treasury rates, which match Treasury for Dec. 8<sup class="cite"><a href="#ref-3" title="Source 3">3</a></sup>, and AP reported the same levels<sup class="cite"><a href="#ref-2" title="Source 2">2</a></sup>; Brent is FMP's daily value, matching the settlement The Nation reported<sup class="cite"><a href="#ref-6" title="Source 6">6</a></sup>; bitcoin is FMP's daily value for Dec. 8 (UTC), cross-checked with Alpha Vantage's daily series (within 0.1%)<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup>. Changes are versus the previous close (Monday, Dec. 7) and are my own arithmetic.
- **Stock move:** Microsoft's close and change are from an Alpha Vantage quote for Dec. 8 versus Dec. 7<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup>.
- **Earnings:** figures are as reported by each company versus the same quarter a year earlier; guidance changes compare the new range with the range in the previous quarter's release<sup class="cite"><a href="#ref-7" title="Source 7">7</a></sup>-<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. Lululemon's margin without tariff refunds (57.1% minus 3.6 points, about 53.5%) and its year-earlier margin (57.1% minus 1.5 points, about 55.6%) are my own arithmetic.
- **Synopsys:** figures are as reported for its fiscal fourth quarter (August to October 2026) and fiscal year versus a year earlier; the fiscal 2027 outlook is compared with fiscal 2026 actual revenue<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>.
- **Deep-dive arithmetic:** the step-by-step is an illustration. All gate and wire delays are assumptions; the clock-tick lengths, sums, the 1.85-gigahertz figure and the 7.4% slowdown are my own arithmetic.
- **Diagrams:** both are simplified illustrations, showing only what the text says.
- **General background (not tied to a cited page):** that a transistor is a microscopic on/off switch; that a NAND gate outputs "off" only when both inputs are on and that any logic can be built from enough NAND gates; that wires on one level cannot cross; that a longer wire takes longer to carry a signal; that most chips work in step to a clock and that a 2-gigahertz clock ticks 2 billion times a second; that Verilog is a hardware description language; that the critical path sets a chip's top speed; that static timing analysis is what makes checking every path in a very large design practical; that a picosecond is a trillionth of a second; that simulating a whole large chip in software is slow and that emulators hold a copy of a design in special hardware to run software on it; that "reticle-limited" dies are as large as a factory's printing equipment allows; that a multi-die chip joins several pieces of silicon side by side or stacked; that magnetocaloric materials cool when a surrounding magnetic field is removed and that 151 millikelvin is about 0.15 degree above absolute zero; that microglia are the brain's resident immune cells, that BDNF supports nerve cells and that doxycycline is an antibiotic; that entropy change is a measure of a magnetic coolant's cooling power; that "inside" same-store sales at Casey's cover everything but fuel; that a respin means redesigning and remaking a chip and that the 2-nanometer generation is one of the factories' newest manufacturing generations; that the NBA Cup semifinals were played Tuesday; that LIFO is an inventory accounting method; the city-planning analogy.
- **Spaced repetition:** summaries of earlier deep dives, with figures as those briefings reported them<sup class="cite"><a href="#ref-20" title="Source 20">20</a>,<a href="#ref-21" title="Source 21">21</a></sup>.
- **Connectors used:** FMP (indexes, Brent, bitcoin, Treasury rates), Alpha Vantage (Microsoft, bitcoin cross-check), PubMed (quick-hit papers); company releases and the Synopsys 10-Q were read directly from www.sec.gov; Hanging Context, with provenance by Synorb, served as a lead source.

</details>

</section>

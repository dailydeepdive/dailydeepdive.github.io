---
title: "A living drug: how CAR T cells are built to hunt myeloma"
date: 2026-12-23 07:00:00 -0500
covering: "Tuesday, Dec. 22"
summary: "Chip stocks fell after Congress approved limits on advanced chip exports, ending the S&P 500's four-day winning streak; oil rose more than 3% as attacks on tankers near the Strait of Hormuz increased; and Israel's prime minister was set to meet President Trump in Florida. When diving deep, learn about how Gilead's newly approved myeloma treatment gives a patient's own T cells a man-made receptor and then lets them multiply inside the body, the \"living drug\" of the title, and how its small synthetic grabbing piece is designed to latch onto the cancer's BCMA protein and then let go."
description: "Chip stocks fell after Congress approved limits on advanced chip exports, ending the S&P 500's four-day winning streak; oil rose more than 3% as attacks on tankers near the Strait of Hormuz increased; and Israel's prime minister was set to meet President Trump in Florida. When diving deep, learn about how Gilead's newly approved myeloma treatment gives a patient's own T cells a man-made receptor and then lets them multiply inside the body, the \"living drug\" of the title, and how its small synthetic grabbing piece is designed to latch onto the cancer's BCMA protein and then let go."
field: "medicine and immunology / CAR T-cell therapy (multiple myeloma)"
deep_minutes: 13
snorkel_minutes: 2
sections:
  - { label: "Markets", id: markets }
  - { label: "Politics and world", id: politics-and-world }
  - { label: "Quick hits", id: quick-hits }
  - { label: "Spaced repetition", id: spaced-repetition }
  - { label: "Deep dive", id: deep-dive, deep: true }
  - { label: "References", id: references }
---

## Markets: Chip stocks end the S&P 500's four-day winning streak
{: #markets}

<div class="table-wrap" markdown="1">

| Measure | Close | Change on the day |
| --- | --- | --- |
| S&P 500 | 7,318.07 | -31.09 (-0.42%) |
| Dow Jones | 49,781.23 | -18.60 (-0.04%) |
| Nasdaq Composite | 24,745.98 | -271.30 (-1.08%) |
| 10-year Treasury yield | 5.02% | unchanged |
| 2-year Treasury yield | 4.85% | -0.01 pt |
| Brent crude (February) | $93.90 | +$3.29 (+3.63%) |
| WTI crude (February) | $84.34 | +$2.70 (+3.31%) |
| Bitcoin | $47,975.96 | +$2,972.03 (+6.60%) |

</div>

- **What happened:** Losses in Nvidia and other large chip stocks pulled the S&P 500 down 0.4%, ending Wall Street's longest winning streak since October, AP reported<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>. Nvidia fell 4.6% and Advanced Micro Devices 5.8%<sup class="cite"><a href="#ref-2" title="Source 2">2</a></sup>. Gilead Sciences rose 3.8%<sup class="cite"><a href="#ref-2" title="Source 2">2</a></sup> after the FDA approved its cell therapy for an advanced blood cancer, Reuters reported<sup class="cite"><a href="#ref-3" title="Source 3">3</a></sup>; that therapy is today's deep dive.
- **Stated reasons:** AP said chip stocks fell after Congress approved a bill meant to keep the most advanced U.S. chips from reaching China<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>. Reuters also pointed to S&P Global Ratings' downgrade of Nvidia's credit rating to AA- and said the export news compounded investor concerns over debt-backed AI financing<sup class="cite"><a href="#ref-4" title="Source 4">4</a>,<a href="#ref-3" title="Source 3">3</a></sup>.
- **Rates:** The 10-year Treasury yield held at 5.02%, and the 2-year eased to 4.85%<sup class="cite"><a href="#ref-5" title="Source 5">5</a>,<a href="#ref-6" title="Source 6">6</a></sup>.
- **Oil:** Brent rose 3.6% as attacks on tankers near the Strait of Hormuz ramped up amid thin pre-holiday trading, and Iran said four more tankers caught fire, Bloomberg reported via Rigzone<sup class="cite"><a href="#ref-7" title="Source 7">7</a></sup>.
- **Ahead:** Weekly jobless claims are due Thursday at 8:30 a.m. ET<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>.

### Economic data (8:30 a.m. ET): Third-quarter GDP growth unrevised at 4.3%; November core PCE prices up 3.4% from a year earlier; durable goods orders down 1.6% from October
<!-- econ-section refs=61-66 -->


- **GDP, third quarter 2026 (third estimate, BEA):** Real GDP grew at a 4.3% annual rate, the same as the second estimate, versus 2.2% in the second quarter<sup class="cite"><a href="#ref-61" title="Source 61">61</a></sup>. BEA said upward revisions to investment and exports were offset by a downward revision to consumer spending, and it listed increases in investment, consumer spending and government spending as the contributors to growth, partly offset by a decrease in exports<sup class="cite"><a href="#ref-61" title="Source 61">61</a></sup>. Real final sales to private domestic purchasers rose 5.5%, revised down 0.3 percentage point; real gross domestic income rose 4.6%, revised up 0.2 percentage point<sup class="cite"><a href="#ref-61" title="Source 61">61</a></sup>.
- **Personal income and outlays, November 2026 (BEA):** The PCE price index rose 0.1% from October (versus 0.3% in October) and 3.8% from November 2025 (versus 3.8% in October as first reported)<sup class="cite"><a href="#ref-62" title="Source 62">62</a>,<a href="#ref-63" title="Source 63">63</a></sup>. Excluding food and energy, it rose 0.2% on the month (versus 0.3% in October) and 3.4% from a year earlier, versus 3.3% expected in a Reuters poll and 3.2% in FactSet estimates, both per investingLive, and 3.3% in October as first reported<sup class="cite"><a href="#ref-62" title="Source 62">62</a>,<a href="#ref-63" title="Source 63">63</a>,<a href="#ref-64" title="Source 64">64</a></sup>. Personal income rose 0.3% from October (after a revised 0.8% in October), real PCE rose 0.3% from October (after a revised 0.1% decline in October), and the saving rate was 4.2%<sup class="cite"><a href="#ref-62" title="Source 62">62</a></sup>.
- **Durable goods orders, November 2026 (Census Bureau):** New orders fell 1.6% from October, after a revised 0.1% gain in October, per BreakingTheNews and Trading Economics<sup class="cite"><a href="#ref-65" title="Source 65">65</a>,<a href="#ref-66" title="Source 66">66</a></sup>; BreakingTheNews put November orders at $340.6 billion<sup class="cite"><a href="#ref-65" title="Source 65">65</a></sup>. Excluding transportation, orders fell 0.2% from October (after a 0.5% gain in October, per Trading Economics)<sup class="cite"><a href="#ref-65" title="Source 65">65</a>,<a href="#ref-66" title="Source 66">66</a></sup>; excluding defense, they fell 2.1% from October, per BreakingTheNews and Trading Economics<sup class="cite"><a href="#ref-65" title="Source 65">65</a>,<a href="#ref-66" title="Source 66">66</a></sup>. Nondefense capital goods excluding aircraft fell 1.5% from October, per Trading Economics<sup class="cite"><a href="#ref-66" title="Source 66">66</a></sup>.

## Politics and world: facts only
{: #politics-and-world}

- **Israel and Gaza:** Israeli Prime Minister Gadi Eisenkot was set to meet President Trump at Mar-a-Lago in Florida on Tuesday and, according to an official in his office quoted by The Jerusalem Post, to seek "a practical plan and timetable" against Hamas, Al Jazeera reported<sup class="cite"><a href="#ref-9" title="Source 9">9</a></sup>. Gaza's Health Ministry said Israeli attacks killed at least nine people and wounded 32 in the latest 24-hour period<sup class="cite"><a href="#ref-9" title="Source 9">9</a></sup>.
- **Lebanon:** French President Emmanuel Macron met Lebanese President Joseph Aoun near Beirut on Tuesday, a day after saying France is willing, if the framework is clear, to send a new multinational mission to support Lebanon's army once the UN peacekeeping force UNIFIL leaves, Al Jazeera reported<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>. UNIFIL, with nearly 7,500 troops, has a mandate that expires at the end of December; Hezbollah says it would treat a new force as an occupying one<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>.
- **China:** China has confirmed three cases of Middle East respiratory syndrome (MERS) in Urumqi, Xinjiang, including one death, according to the World Health Organization, Al Jazeera reported<sup class="cite"><a href="#ref-11" title="Source 11">11</a></sup>. None of the patients had left the city in the two weeks before falling ill or reported contact with camels or other MERS patients, and the source of infection is unknown<sup class="cite"><a href="#ref-11" title="Source 11">11</a></sup>.

## Quick hits
{: #quick-hits}

- *(Dec. 22)* **DNA from a 300,000-year-old hunting camp.** At Schöningen in Germany, a lakeside site with wooden hunting spears and more than 20,000 large-mammal bones, researchers recovered ancient DNA from a straight-tusked elephant, aurochs, red deer and roe deer, they reported in Current Biology<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. Assuming the site is about 300,000 years old, the aurochs DNA puts the last common maternal ancestor of aurochs and cattle about 440,000 years ago, roughly 100,000 years earlier than previous estimates<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. Why it matters: open-air sites in temperate climates were thought to be poor at preserving DNA, and the authors say Schöningen shows they can hold deep-time genetic records<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>.
- *(Dec. 22)* **Thinking of the wrong word may help you remember it.** A long-standing theory holds that when you try to recall one thing, similar memories that pop up get suppressed, which is one reason we forget<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. Psychologists re-ran a version of a classic 1994 experiment while controlling for competing explanations, and found, if anything, the opposite: an unwanted, unspoken recall seemed to strengthen the memory<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. Why it matters: the authors, writing in PNAS, argue this form of suppression, if it exists, is very unlikely to be a major cause of forgetting<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. One caveat: the tests used word-cue tasks in the lab<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.
- *(Dec. 22)* **Winter changes how immune cells are tagged, and vitamin D partly undoes it.** Researchers in Cape Town tracked chemical tags on the DNA of healthy adults' blood immune cells in summer, in winter and after six weeks of high-dose vitamin D3 in winter<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. Winter brought extensive changes, and the supplement reduced the variability and partly restored the summer pattern, they reported in PNAS<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. Why it matters: the authors say the work links the seasons and vitamin D levels to immune-cell states that influence how the body responds to infection and inflammation<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. One caveat: the study measured molecular changes, not illness<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.

## Spaced repetition
{: #spaced-repetition}

<details class="dd-collapse" markdown="1">
<summary>Review two earlier deep dives (tap to open)</summary>


### One day ago: Billiard-ball fuel: a small reactor designed to cool itself (X-energy)

*Deep dive covering Monday, Dec. 21, 2026, in the Tuesday, Dec. 22 briefing*<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>

**What was covered.** On Dec. 21, 2026, X-energy, Amazon and Vistra announced a plan to study building 12 of X-energy's Xe-100 reactors at Vistra's Beaver Valley plant in Pennsylvania, up to 960 megawatts<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. In November 2026 the Nuclear Regulatory Commission (NRC) approved construction of the first four, at Dow's Seadrift chemical site in Texas<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. X-energy designs the reactor and, through its TRISO-X unit, is building the factory to make its fuel<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

**How it works.** Picture a campfire: douse the flames (the chain reaction) and the embers (decay heat) keep glowing<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

1. **Graphite and helium.** Graphite pebbles slow the neutrons; helium gas carries the heat, entering at 260°C and leaving at 750°C. Moving 200 megawatts of heat takes about 79 kilograms of helium a second<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
2. **Decay heat.** At shutdown the leftovers still make 6.5% of full power, about 1.5% an hour later and 0.4% a day later<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
3. **A jacket on every ember.** Each poppy-seed-sized TRISO (tristructural isotropic) particle wraps its uranium in carbon and silicon carbide; it is designed not to crack below 1,600°C, versus fuel damage at about 1,260°C in a water reactor. About 18,000 sit in each billiard-ball-sized pebble<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
4. **Spreading the embers thin.** The core averages 4.81 megawatts per cubic meter, against 58 to 105 in water reactors, so in a pebble-bed design the leftover heat can leak out without pumps<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
5. **A fire that damps itself.** Hotter uranium catches more neutrons without splitting, so power drops as the fuel heats (Doppler broadening)<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

**Why it matters.** In the worked example, decay heat at shutdown is 0.31 megawatts per cubic meter in the Xe-100, 12 to 22 times less concentrated than in a water reactor<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. The fuel, enriched to 15.5% uranium-235 (high-assay low-enriched uranium, or HALEU), is scarce: the Government Accountability Office said production is unlikely to scale quickly enough<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. Past pebble-bed and gas-cooled reactors had broken pebbles (Germany's THTR-300) and water leaks (Fort St. Vrain)<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

**Test yourself**

1. *Why doesn't shutting down a reactor end the cooling problem?* Radioactive leftovers keep making heat: 6.5% of full power at first, 0.4% a day later<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
2. *Why does a low power density matter?* With heat spread thin through a tall, narrow core, the leftover heat can leak out without pumps<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
3. *What does the TRISO coating buy?* Particles designed not to crack below 1,600°C, hundreds of degrees above where water-reactor fuel is damaged<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

### Three days ago: Why a towering cruise ship doesn't tip over (Carnival)

*Deep dive covering Friday, Dec. 18, 2026, in the Saturday, Dec. 19 briefing*<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. *No deep dive covered Saturday, Dec. 19, so this is the nearest earlier one.*

**What was covered.** On Aug. 17, 2026, the cruise ship Carnival Valor suddenly leaned on the Mississippi River, sending pool water across its deck, and then came back upright<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. Carnival, which reported results on Dec. 18, owns and runs the Valor and the Crown Princess, and orders its ships from shipyards<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**How it works.** Picture standing on a moving bus with your feet apart<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

1. **The floor.** A ship sinks until it has pushed aside water weighing as much as itself; then the water's push matches its weight<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
2. **The wide stance.** When a ship leans, its low side sinks deeper and the water's push moves over to that side, while the weight still pulls down through the middle. Together they twist it upright, and a wide hull gives the push more leverage<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
3. **The heavy boots.** Engines and fuel tanks sit low, and the upper decks are mostly air, so tall doesn't mean top-heavy<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
4. **The bent knees.** Too much of this effect snaps a ship back with a jolt. Passenger ships typically take about 12 seconds to roll over and back; underwater fins smooth the ride but don't keep the ship standing<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
5. **The sharp corner.** In a turn, a ship leans outward; at twice the speed, the pull is four times as strong<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**Why it matters.** In the worked example, 4,200 passengers walking 10 meters to one side tilt a 70,920-ton ship design by about 1 degree, against a limit of 10<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. But a ship can recover and still leave people hurt: the Crown Princess leaned about 24 degrees in 2006 and 298 were injured<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. Water getting inside is a separate danger: a riverboat struck by a tanker in New Orleans capsized in about 22 minutes<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**Test yourself**

1. *Why does a leaning ship come back up?* The water's push moves to the low side while the weight stays in the middle, so the two twist it upright<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
2. *Why don't designers make a ship as steady as possible?* It would snap back too sharply, which is uncomfortable for people aboard<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.
3. *Why does water inside a hull undo all this?* It runs to the low side and pulls the ship further over<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.


</details>

## Deep dive: A living drug: how CAR T cells are built to hunt myeloma
{: #deep-dive .deep-dive-head}

<div class="dd-nav-slot"></div>

<details class="dd-collapse dd-snorkel" id="snorkel" markdown="1">
<summary>Short on time? Snorkel: the 2-minute version (tap to open)</summary>

*Every fact here comes from the deep dive below and its sources.*

What if a cancer treatment could be made from the patient's own cells? That is the idea behind Zenddmya, known during testing as anito-cel. On Dec. 22, the drug company Gilead said the Food and Drug Administration (FDA) had approved it for adults with multiple myeloma that has come back, or stopped responding, after three or more earlier rounds of treatment, which doctors call "lines."

Multiple myeloma is a cancer of plasma cells. These are white blood cells that normally help fight infection by making antibodies, and they live in the bone marrow, the soft inner part of certain bones.

The treatment works through a different kind of white blood cell, the T cell. T cells inspect other cells and kill the ones they recognize as dangerous, much like security guards checking ID badges. Zenddmya gives each guard a new badge reader and wires it to the alarm. The reader is called a chimeric antigen receptor, or CAR ("chimeric" because it is assembled from parts of different proteins), which is where the name "CAR T" comes from. The badge it looks for is a protein called BCMA. It sits on plasma cells, and cancerous ones carry more of it than healthy ones.

Making the treatment takes several steps. Doctors first collect the patient's white blood cells. In a lab, the T cells are given the gene, or set of genetic instructions, for the new reader and are grown into large numbers. The patient also gets a short course of chemotherapy that helps the new cells expand. Then the cells go back into the patient as a single infusion, or drip into a vein: one bag, given once.

CAR T is often called a "living drug" because these cells multiply after they find their target. The new gene becomes part of their DNA, so every copy has the badge reader too.

That same strength can cause harm. The multiplying cells can set off a flood of immune signals that brings high fevers and steep drops in blood pressure, a reaction called cytokine release syndrome. The brain can be affected as well, causing confusion, sleepiness or trouble speaking. In the main trial, cytokine release syndrome occurred in 85% of patients, usually in its mildest form, and one patient died from it. Zenddmya also carries a boxed warning, the FDA's most prominent kind, which includes a risk of new T-cell cancers. Patients should be monitored for life for new cancers.

What sets this treatment apart is its binder, the part of the reader that grabs the badge. It is a small, man-made protein designed to latch onto BCMA and then let go. An earlier therapy of this type has been linked to parkinsonism, a movement disorder that resembles Parkinson's disease. Gilead says there have been no reports of it in more than 400 patients given Zenddmya. Whether the binder is the reason remains an open question.

How well did it work? In the latest update of the main trial, 96% of the 117 patients treated responded, meaning signs of their cancer fell, and 76% had a complete response, meaning standard tests could no longer detect the cancer, although the FDA's own summary gives a lower figure of 61%. The benefit did not always last. By about 26.5 months, half of the patients had seen their cancer start growing again or had died.

Gilead owns the drug through its purchase of a company called Arcellx, and Gilead's cell therapy unit, Kite, makes it and has authorized about 200 locations where patients will receive it.

Why it matters: people whose myeloma keeps returning now have another one-time treatment, but its list price is $618,000. The approval is also an "accelerated" one, granted early on the strength of how many patients responded and for how long, so keeping it may depend on a further trial that confirms the benefit.

</details>



On Dec. 22, Gilead said the Food and Drug Administration had approved Zenddmya, known in trials as anito-cel, for adults with multiple myeloma that has come back or stopped responding after three or more earlier lines of treatment, each line being a regimen used until it stops working<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. It is a single infusion<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>, made from the patient's own immune cells, which are re-engineered to recognize the cancer<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. Its list price will be $618,000, a Gilead spokesperson told STAT<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. It is the third therapy of its kind for myeloma<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>, after Abecma in 2021<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup> and Carvykti in 2022<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>.

Gilead paid about $7.8 billion for Arcellx, closing the deal in April<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup> in what it called a move to maximize anito-cel's long-term potential<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>, while sales of its older cell therapies fell 18% from a year earlier in the third quarter, which Gilead put down to "ongoing competitive headwinds"<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. And the disease is common enough to matter: the American Cancer Society expects about 36,000 Americans to be diagnosed with multiple myeloma in 2026 and about 10,850 to die of it<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>.

The approval is an accelerated one, based on response rates and their durability; keeping it may depend on a confirmatory trial<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

### The short version

A CAR T therapy takes a patient's own T cells, the immune system's killers, and gives them a man-made receptor that recognizes a protein on cancer cells<sup class="cite"><a href="#ref-27" title="Source 27">27</a>,<a href="#ref-28" title="Source 28">28</a></sup>. For myeloma that protein is BCMA, which sits on plasma cells, the cells that turn cancerous in this disease<sup class="cite"><a href="#ref-29" title="Source 29">29</a>,<a href="#ref-30" title="Source 30">30</a></sup>. The cells are modified and grown outside the body, infused once, and then multiply where they find their target<sup class="cite"><a href="#ref-27" title="Source 27">27</a>,<a href="#ref-18" title="Source 18">18</a></sup>. The danger is the same power turned up too far: a flood of immune signals can cause fevers and falling blood pressure, and the brain can be affected<sup class="cite"><a href="#ref-31" title="Source 31">31</a></sup>. Anito-cel's twist is its grabbing piece, a small synthetic protein designed to latch onto BCMA and then let go<sup class="cite"><a href="#ref-32" title="Source 32">32</a>,<a href="#ref-17" title="Source 17">17</a></sup>.

### Key terms

<div class="table-wrap" markdown="1">

| Term | Plain meaning |
| --- | --- |
| T cell | A white blood cell that inspects other cells and kills the ones it recognizes as dangerous. |
| Chimeric antigen receptor (CAR) | A man-made receptor, assembled from parts of different proteins, that lets a T cell recognize a chosen target. |
| BCMA (B-cell maturation antigen) | A protein on the surface of plasma cells and myeloma cells; the target here. |
| Autologous | Made from the patient's own cells. |
| Lymphodepletion | Short chemotherapy before the infusion that clears room for the new cells. |
| Cytokine release syndrome (CRS) | A surge of immune signaling molecules that causes fever and low blood pressure. |
| ICANS | Immune effector cell-associated neurotoxicity syndrome: confusion, sleepiness and speech trouble from the same immune surge. |
| Binder | The tip of the receptor that grabs the target. |

</div>

### How it works

Think of T cells as security guards who check ID badges. A CAR bolts a new badge reader onto each guard and wires it straight to the alarm. The questions are which badge it reads, how loud the alarm gets, and what happens when the badge turns up somewhere else.

**1. Target antigen (the badge on the cancer cell).** Multiple myeloma is a cancer of plasma cells<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>, white blood cells that fight infection by making antibodies<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>, the Y-shaped proteins that latch onto germs. They live in the bone marrow, the soft inner part of certain bones where new blood cells are made<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>. Long-lived plasma cells depend on a surface protein called BCMA to survive<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>. BCMA is found on young and mature plasma cells, more of it on cancerous ones than normal ones, and a 2018 review reported none on other normal tissues<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>. That makes it close to an ideal badge. "Close" matters: later work found signs of it in part of the brain, as mechanism 4 shows.

**2. Chimeric antigen receptor (a new badge reader wired to the alarm).** A receptor is a protein on a cell's surface that senses something outside and sends a message inside, through the membrane, the cell's outer skin. A CAR is built in segments. Outside the cell sits a binder that grabs the target, usually a fragment of an antibody; a hinge and a segment that crosses the cell's membrane hold it in place; and inside sit two signaling pieces: CD3-zeta, the main "go" signal, and a costimulatory domain such as CD28 or 4-1BB that acts as a second signal<sup class="cite"><a href="#ref-28" title="Source 28">28</a>,<a href="#ref-27" title="Source 27">27</a></sup>. The names are just labels for natural protein parts. The second signal is the main design trade-off. CD28 drives faster, stronger expansion (multiplying), while 4-1BB supports longer persistence (staying around)<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>; a 2022 review noted that CD28-based CAR T cells persist about 30 days, while 4-1BB-based cells have been found even four years later<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>. Zenddmya pairs its BCMA binder with 4-1BB and CD3-zeta<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. The receptor's gene is delivered by a lentiviral vector, a virus stripped of its ability to replicate<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>, and the gene is built into the T cell's own DNA<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>, so every daughter cell carries the reader too.


<figure class="diagram"><img src="/assets/diagrams/2026-12-23-car-receptor.svg" alt="Diagram of a CAR on a T cell: binder outside, hinge, membrane-crossing segment, 4-1BB and CD3-zeta inside; beside it, bars comparing binder sizes of 27, 12 to 15 and about 8 kilodaltons" loading="lazy"><figcaption>Figure: The parts of a CAR, simplified and not to scale, with approximate binder sizes. Parts from<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>,<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup> and<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>; sizes from<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup> and<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>.</figcaption></figure>


**3. Manufacturing and expansion (hiring and training the guards).** Doctors first collect the patient's white blood cells with leukapheresis, a procedure in which a machine filters them out of the blood. In the lab, the T cells are stimulated, given the CAR gene and grown to large numbers<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. In the main trial the median time (the middle value: half faster, half slower) from collection to the finished product's release was 34 days<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>; Gilead is targeting a commercial turnaround of less than three weeks<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>. Meanwhile the patient receives lymphodepleting chemotherapy, which helps the new cells expand<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. Then comes one bag: Zenddmya's target dose is 115 million CAR T cells<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup>.

One bag is enough because, after binding their target, T cells multiply and become killers, which is why CAR T is called a living drug<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. Their numbers in the blood peak at a median of 12 days after the infusion<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. For a sense of how fast that can add up, here is a round-number illustration, not a measurement: a population that doubled once a day for 10 days would grow 2 to the 10th power, or 1,024-fold.

**Two approaches, side by side.** Myeloma's off-the-shelf BCMA immune drugs include bispecific antibodies such as teclistamab, which target BCMA and a T-cell protein called CD3<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup>: two-armed molecules that hold a patient's existing T cells against the cancer cell. When teclistamab was approved in October 2022, it was injected weekly until the disease progressed or side effects became intolerable<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup>. A CAR T therapy takes weeks to make but is a one-time dose, because the rewired cells keep the instruction.

**4. Cytokine release syndrome and neurotoxicity (when the alarm is too loud).** When CAR T cells find their target and multiply, they can flood the bloodstream with cytokines, the immune system's signaling molecules, causing dangerously high fevers and steep drops in blood pressure<sup class="cite"><a href="#ref-31" title="Source 31">31</a></sup>. Doctors treat it with tocilizumab, which blocks one of those signals, a cytokine called IL-6, and steroids if needed<sup class="cite"><a href="#ref-31" title="Source 31">31</a></sup>. ICANS, the brain-side effect, brings confusion, excessive sleepiness and impaired speech<sup class="cite"><a href="#ref-31" title="Source 31">31</a></sup>. Side effects are graded by severity, 1 being mildest. In anito-cel's main trial, CRS occurred in 85% of patients, including grade 1 in 68% of all patients, and one patient died of it; ICANS occurred in 8%<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup>.

The rarer problem is the badge turning up in the wrong building. Carvykti's label reports parkinsonism, a movement disorder resembling Parkinson's disease, in 3% of 285 patients<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup>. A 2021 report on one patient found BCMA on nerve cells and their support cells (astrocytes) in the basal ganglia, a deep brain region involved in movement, and public data showing BCMA's RNA, the working copy of its gene, in the caudate, part of that region, in normal brains<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup>. A 2023 study listed risk factors including high CAR T expansion and a lot of cancer in the body<sup class="cite"><a href="#ref-41" title="Source 41">41</a></sup>. So the alarm's loudness and the badge's location both matter.

**5. The binder (a smaller reader that lets go).** Protein sizes are measured in daltons (one is roughly the mass of a hydrogen atom) and kilodaltons (1,000 daltons). Most CARs grab their target with a single-chain variable fragment (scFv), a piece of an antibody weighing about 27 kilodaltons<sup class="cite"><a href="#ref-34" title="Source 34">34</a>,<a href="#ref-28" title="Source 28">28</a></sup>. Carvykti instead uses two single-domain antibodies<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup>, a type that weighs about 12 to 15 kilodaltons each<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>. Anito-cel's D-domain is a completely synthetic protein of 73 amino acids, the building blocks of proteins, about 8 kilodaltons<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>. Check the size: an average amino acid weighs about 110 daltons, so 73 × 110 = 8,030 daltons, or about 8 kilodaltons, under a third of an scFv. It is a bundle of three small coils (helices) with no disulfide bonds<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>, the chemical staples many antibody pieces need, and its compact size and quick folding avoid those steps<sup class="cite"><a href="#ref-42" title="Source 42">42</a></sup>.

Why would size and shape matter? In early tests the D-domain CAR showed consistently high levels on the cell surface and no tonic signaling<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>, meaning the receptor did not fire when no target was present. The binding itself follows a simple rule: affinity, written KD, equals the rate at which the binder lets go (koff, per second) divided by the rate at which it grabs on (kon, per molar per second), where molar is a unit of concentration. A lower KD means tighter binding. As a round-number illustration, a binder with kon of 1,000,000 and koff of 0.001 has KD = 0.001 ÷ 1,000,000 = 0.000000001 molar, or 1 nanomolar (a billionth of a molar); make koff ten times faster, 0.01, and KD rises to 10 nanomolar. The D-domain has nanomolar affinity<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>, and Arcellx reported a fast off-rate<sup class="cite"><a href="#ref-43" title="Source 43">43</a></sup>, so it binds firmly overall while letting go readily; Gilead says it is designed to target myeloma cells and then release<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Gilead also says that across more than 400 patients dosed there have been no reports of parkinsonism<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Our read: the trials differ in patients and follow-up, and the sources here don't show how letting go would prevent harm, so whether the binder explains that record is one open question.

<div class="table-wrap" markdown="1">

| | Abecma | Carvykti | Zenddmya |
| --- | --- | --- | --- |
| FDA approval | March 26, 2021<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup> | Feb. 28, 2022<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup> | Dec. 22, 2026<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup> |
| Earliest approved use | After at least 2 prior lines<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup> | After at least 1 prior line<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup> | After 3 or more prior lines<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup> |
| List price | $528,312 (2025)<sup class="cite"><a href="#ref-44" title="Source 44">44</a></sup> | $571,970<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup> | $618,000<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup> |

</div>

### Step by step: following 129 patients from arm to answer

The main trial, iMMagine-1, enrolled 129 patients; 118 received lymphodepleting chemotherapy and 117 were infused<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup>.

1. **Who got the drug.** 117 ÷ 129 = 91% of enrolled patients were treated; 12 were not.
2. **The dose, per kilogram.** The target dose is 115 million cells for everyone<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup>. For a 70-kilogram patient (a round-number illustration), that is 115 ÷ 70 = about 1.6 million cells per kilogram. Carvykti is dosed by weight, 0.5 to 1.0 million per kilogram<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup>, so the same patient would get 35 to 70 million.
3. **Who responded.** 112 of 117 responded: 112 ÷ 117 = 96%<sup class="cite"><a href="#ref-45" title="Source 45">45</a></sup>.
4. **How deep.** 89 of 117 had a complete or stringent complete response (no detectable cancer on standard tests; stringent adds stricter lab tests): 89 ÷ 117 = 76%<sup class="cite"><a href="#ref-45" title="Source 45">45</a></sup>.
5. **How long.** An estimated 69% were alive without progression (the cancer growing again) at 18 months<sup class="cite"><a href="#ref-45" title="Source 45">45</a></sup>. The median time without progression was 26.5 months<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup>: by then, half the patients had progressed or died.
6. **The safety ledger.** CRS occurred in 85% of patients; ICANS in 9 patients, or 9 ÷ 117 = 8%<sup class="cite"><a href="#ref-38" title="Source 38">38</a>,<a href="#ref-36" title="Source 36">36</a></sup>.

These are trial results for heavily pretreated patients, not a forecast for any one person. Step 1 shows the made-to-order catch: 12 enrolled patients never received cells<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup>.


<figure class="diagram"><img src="/assets/diagrams/2026-12-23-immagine-funnel.svg" alt="Step diagram: 129 enrolled, 118 lymphodepleted, 117 infused, 112 responded, 89 complete responses" loading="lazy"><figcaption>Figure: Patients in iMMagine-1, from enrollment to response. Counts from<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup> and<sup class="cite"><a href="#ref-45" title="Source 45">45</a></sup>.</figcaption></figure>


### Where it shows up today

**Earlier in myeloma.** Carvykti is approved after one prior line of treatment in eligible patients<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup>. Legend Biotech, its co-owner with Johnson & Johnson, said its net trade sales rose 36% from a year earlier to about $710 million in the third quarter<sup class="cite"><a href="#ref-46" title="Source 46">46</a>,<a href="#ref-47" title="Source 47">47</a></sup>.

**Off-the-shelf rivals.** On March 5, 2026, the FDA approved teclistamab with daratumumab after at least one prior line; in the 587-patient MajesTEC-3 trial, the hazard ratio for progression or death was 0.17<sup class="cite"><a href="#ref-48" title="Source 48">48</a></sup>, meaning that at any moment the combination's patients were progressing or dying at about one-sixth the rate of the trial's comparison arm.

**A limited network.** Patients will get Zenddmya at about 200 locations authorized by Kite, Gilead's cell therapy company<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. In one insurance-claims analysis of Carvykti in later-line myeloma, 38.8% of patients received it as outpatients, the National Pharmaceutical Council reported<sup class="cite"><a href="#ref-49" title="Source 49">49</a></sup>.

### What's changing now

**In vivo CAR T.** The newest idea skips the factory: deliver the CAR gene to T cells inside the patient's body<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. Early myeloma trials of AstraZeneca's ESO-T01 and Kelonia's KLN-1010 have reported responses (see Your Call)<sup class="cite"><a href="#ref-50" title="Source 50">50</a>,<a href="#ref-51" title="Source 51">51</a></sup>; one ESO-T01 patient died 19 days after treatment from compression of the spinal cord<sup class="cite"><a href="#ref-50" title="Source 50">50</a></sup>. Gilead has begun dosing patients with its own in vivo BCMA CAR T in an investigator-led trial in China<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>.

**Head-to-head testing.** The phase 3 iMMagine-3 trial is comparing anito-cel with standard therapy<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>, and Gilead says it is targeting brand leadership among patients past three lines of treatment within 18 months of approval<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>.

### What limits it

**Relapse.** Half the trial's patients had progressed or died by about 26.5 months<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup>.

**Reach.** Only about two in 10 eligible patients receive any CAR T therapy, by the National Pharmaceutical Council's estimate<sup class="cite"><a href="#ref-49" title="Source 49">49</a></sup>, and in the trial 12 of 129 enrolled patients were never infused<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup>.

**Second cancers.** In April 2024 the FDA required a boxed warning about T-cell cancers on all autologous CAR T products aimed at BCMA or at CD19, a target used against leukemia and lymphoma, and said patients should be monitored life-long for new cancers<sup class="cite"><a href="#ref-52" title="Source 52">52</a></sup>. Zenddmya's boxed warning includes this risk, along with CRS, ICANS and prolonged low blood counts<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

### The quarter in brief

**Its role in this story:** Gilead owns the drug through its Arcellx acquisition<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>, and its Kite unit manufactures it<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>; patients receive it at Kite-authorized centers<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Gilead is also developing an in vivo BCMA CAR T, one made inside the body<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>.

In its latest reported quarter (July to September 2026), Gilead's total revenues were $8.30 billion, up 7% from $7.77 billion a year earlier; diluted earnings per share were $1.94, versus $2.43, and non-GAAP diluted EPS was $2.55, versus $2.47<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. Cell therapy sales fell 18% to $355 million<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. Gilead raised its 2026 product sales forecast to $31.0 to $31.3 billion from $30.1 to $30.4 billion, and now expects a non-GAAP diluted loss per share of $0.85 to $1.20, versus $0.30 to $0.65 before, reflecting $12.4 billion of charges for acquired research projects, including Arcellx<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>.

### Why it matters

- **Insurers face a $618,000 one-time bill.** That list price is slightly higher than the $572,000 cost of Carvykti, BioPharma Dive reported<sup class="cite"><a href="#ref-53" title="Source 53">53</a></sup>. Gilead has said it targets 90% payer coverage within the first 12 months<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>. Arcellx's former shareholders received $115 a share in cash plus a contingent value right worth $5 a share<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>, payable if anito-cel's cumulative global net sales reach at least $6.0 billion<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup> by the end of 2029<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>.
- **Hospitals must manage serious side effects at scale.** In the trial, grade 3 or higher side effects occurred in 85% of patients, most often low counts of neutrophils, a type of white blood cell (70%), low platelets (26%) and anemia (25%)<sup class="cite"><a href="#ref-54" title="Source 54">54</a></sup>. Gilead plans to activate 80% of its authorized centers within six months<sup class="cite"><a href="#ref-55" title="Source 55">55</a></sup>. Gilead's chief executive, Daniel O'Day, said there were "no cases of delayed neurotoxicity" observed with the drug<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.
- **The FDA's figures are lower than the latest trial update.** The FDA's summary of the approval cites an overall response rate of 95% and a complete or stringent complete response rate of 61%<sup class="cite"><a href="#ref-56" title="Source 56">56</a></sup>, below the 96% and 76% in the December update<sup class="cite"><a href="#ref-45" title="Source 45">45</a></sup>. The FDA gives the 95% figure a 95% confidence interval of 88.8% to 98.0%<sup class="cite"><a href="#ref-56" title="Source 56">56</a></sup>. Teclistamab took the same accelerated route in October 2022<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup> and was converted to traditional approval in March 2026<sup class="cite"><a href="#ref-48" title="Source 48">48</a></sup>.

### Talking points

- Zenddmya is a single infusion of a patient's own re-engineered T cells, listed at $618,000<sup class="cite"><a href="#ref-17" title="Source 17">17</a>,<a href="#ref-19" title="Source 19">19</a></sup>.
- Its grabbing piece is a synthetic protein of 73 amino acids, under a third the size of the usual antibody fragment<sup class="cite"><a href="#ref-32" title="Source 32">32</a>,<a href="#ref-34" title="Source 34">34</a></sup>.
- In the main trial, 96% of patients responded and 76% had complete responses<sup class="cite"><a href="#ref-45" title="Source 45">45</a></sup>.
- To explain it to a friend: doctors give your own immune guards a new badge reader for cancer, grow millions of them, and put them back; once inside, they multiply wherever they find the badge.
- Companies are now testing ways to make CAR T cells inside the body; early myeloma trials have shown responses<sup class="cite"><a href="#ref-50" title="Source 50">50</a>,<a href="#ref-51" title="Source 51">51</a></sup>.

<div class="your-call" markdown="1">

### Your Call

*This is forecasting practice about how the world works, not a view on any stock or investment.*

**A big open question:** can a made-to-order living drug hold its place once T cells can be rewired inside the body, with no factory and no wait?

**What named sources say.** Gilead's Dietmar Berger said in prepared remarks in October that its in vivo program "aims to address existing class challenges" and that patients are being dosed in an investigator-led trial in China<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>. Gilead gave no date for first results<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>. Eli Lilly agreed in April to pay $3.25 billion upfront for Kelonia, developer of the in vivo KLN-1010<sup class="cite"><a href="#ref-57" title="Source 57">57</a></sup>.

**The variable to watch.** Whether in vivo results hold up as more patients are treated. Selected published myeloma readouts (ESO-T01 and KLN-1010):

<div class="table-wrap" markdown="1">

| Readout | Patients | Result |
| --- | --- | --- |
| ESO-T01, July 2025 | 4 | All 4 responded<sup class="cite"><a href="#ref-58" title="Source 58">58</a></sup> |
| KLN-1010, December 2025 | 4 | All 4 responding<sup class="cite"><a href="#ref-57" title="Source 57">57</a></sup> |
| ESO-T01, March 2026 | 5 | 4 responded; 1 death<sup class="cite"><a href="#ref-50" title="Source 50">50</a></sup> |
| KLN-1010, June 2026 | 18 dosed | All evaluable patients responded<sup class="cite"><a href="#ref-51" title="Source 51">51</a></sup> |

</div>

**The question (#35):** Will Gilead or Kite publicly report clinical results (response or safety data from treated patients) from Gilead's in vivo BCMA CAR T therapy, in a press release, an investor presentation or a medical-meeting abstract, by June 30, 2027? A statement that patients have been dosed does not count; results presented by the trial's investigators count if the abstract or a Gilead or Kite release identifies the therapy as Gilead's. Resolves by June 30, 2027. Settled by Gilead press releases and investor materials (gilead.com) and medical-meeting abstracts<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup>.

<div class="dd-poll" data-q="35-20270630"></div>

</div>

<section class="references" markdown="1">

## References
{: #references}

<ol class="refs">
<li id="ref-1"><a href="https://mymotherlode.com/news/national/11410433/how-major-us-stock-indexes-fared-tuesday-12-22-2026.html" rel="noopener">How major US stock indexes fared Tuesday 12/22/2026</a> <span class="pub">— Associated Press, via myMotherLode.com, Dec. 22, 2026</span></li>
<li id="ref-2"><a href="https://www.alphavantage.co/documentation/" rel="noopener">Alpha Vantage GLOBAL_QUOTE (NVDA, AMD, GILD) and DIGITAL_CURRENCY_DAILY (BTC/USD), Dec. 21-22, 2026</a> <span class="pub">— Alpha Vantage</span></li>
<li id="ref-3"><a href="https://1001rss.com/article/4706091-us-stocks-s-p-500-nasdaq-end-lower-on-chip-export-curbs-nvidia-downgrade" rel="noopener">US STOCKS-S&P 500, Nasdaq end lower on chip-export curbs, Nvidia downgrade</a> <span class="pub">— Reuters (Saeed Azhar, Purvi Agarwal and Anjana J Nair), via Devdiscourse/1001rss, Dec. 22, 2026</span></li>
<li id="ref-4"><a href="https://www.devdiscourse.com/article/international/4024702-us-stocks-wall-st-retreats-on-chip-export-curbs-nvidia-extends-losses-on-sp-move" rel="noopener">US STOCKS-Wall St retreats on chip-export curbs, Nvidia extends losses on S&P move</a> <span class="pub">— Reuters, via Devdiscourse, Dec. 22, 2026</span></li>
<li id="ref-5"><a href="https://home.treasury.gov/api/rates/daily_treasury_yield_curve/current.json" rel="noopener">Daily Treasury Par Yield Curve Rates, latest day (Dec. 22, 2026)</a> <span class="pub">— U.S. Department of the Treasury</span></li>
<li id="ref-6"><a href="https://site.financialmodelingprep.com/developer/docs" rel="noopener">FMP end-of-day data (S&P 500, Dow, Nasdaq, Treasury rates, bitcoin BTCUSD), Dec. 18-22, 2026</a> <span class="pub">— Financial Modeling Prep</span></li>
<li id="ref-7"><a href="https://www.rigzone.com/news/wire/oil_surges_as_tanker_attacks_intensify-22-dec-2026-185379-article/" rel="noopener">Oil Surges as Tanker Attacks Intensify</a> <span class="pub">— Bloomberg, via Rigzone, Dec. 22, 2026</span></li>
<li id="ref-8"><a href="https://economics.td.com/domains/economics.td.com/documents/reports/bottom-line/tables/2026-12-18/upcoming.htm" rel="noopener">Upcoming economic releases (week of Dec. 21, 2026)</a> <span class="pub">— TD Economics, Dec. 18, 2026</span></li>
<li id="ref-9"><a href="https://www.aljazeera.com/news/2026/12/22/deadly-israeli-attacks-on-gaza-surge-as-eisenkot-set-to-meet-trump-in-us" rel="noopener">Deadly Israeli attacks on Gaza surge as Eisenkot set to meet Trump in US</a> <span class="pub">— Al Jazeera (Mohammad Mansour), Dec. 22, 2026</span></li>
<li id="ref-10"><a href="https://www.aljazeera.com/news/2026/12/22/frances-macron-proposes-new-multinational-force-in-lebanon" rel="noopener">France's Macron proposes new multinational force in Lebanon</a> <span class="pub">— Al Jazeera, Dec. 22, 2026</span></li>
<li id="ref-11"><a href="https://www.aljazeera.com/news/2026/12/22/mers-cases-confirmed-in-china-heres-what-you-need-to-know" rel="noopener">MERS cases confirmed in China: Here's what you need to know</a> <span class="pub">— Al Jazeera (Nils Adler), Dec. 22, 2026</span></li>
<li id="ref-12"><a href="https://doi.org/10.1016/j.cub.2026.11.065" rel="noopener">Deeply divergent mammalian mitogenomes from Middle Pleistocene Schöningen (Current Biology)</a> <span class="pub">— Weingarten, Verheijen et al., Current Biology, published online Dec. 22, 2026 (via PubMed)</span></li>
<li id="ref-13"><a href="https://doi.org/10.1073/pnas.2624707123" rel="noopener">Assessing inhibition as a major cause of forgetting (PNAS)</a> <span class="pub">— Doppalapudi, Shiffrin et al., Proceedings of the National Academy of Sciences, published online Dec. 22, 2026 (via PubMed)</span></li>
<li id="ref-14"><a href="https://doi.org/10.1073/pnas.2620943123" rel="noopener">Seasonal and vitamin D3-mediated methylome reprogramming of peripheral immune cells and viral responses (PNAS)</a> <span class="pub">— Abhimanyu, Lefebvre et al., Proceedings of the National Academy of Sciences, published online Dec. 22, 2026 (via PubMed)</span></li>
<li id="ref-15"><a href="{% post_url 2026-12-22-billiard-ball-fuel-how-a-small-reactor-is-designed-to-cool %}">Daily Briefing: Tuesday, December 22, 2026</a> <span class="pub">— earlier post on this site (deep dive covering Monday, Dec. 21: billiard-ball fuel, a small reactor designed to cool itself)</span></li>
<li id="ref-16"><a href="{% post_url 2026-12-19-why-a-towering-cruise-ship-doesn-t-tip-over %}">Daily Briefing: Saturday, December 19, 2026</a> <span class="pub">— earlier post on this site (deep dive covering Friday, Dec. 18: why a towering cruise ship doesn't tip over)</span></li>
<li id="ref-17"><a href="https://investors.gilead.com/news/news-details/2026/FDA-Approves-ZENDDMYA-anitocabtagene-autoleucel-or-anito-cel-a-Single-Infusion-CAR-T-Cell-Therapy-for-Relapsed-or-Refractory-Multiple-Myeloma/default.aspx" rel="noopener">FDA Approves ZENDDMYA (anitocabtagene autoleucel), or anito-cel, a Single Infusion CAR T-Cell Therapy for Relapsed or Refractory Multiple Myeloma</a> <span class="pub">— Gilead Sciences, Dec. 22, 2026</span></li>
<li id="ref-18"><a href="https://www.fda.gov/media/197454/download" rel="noopener">ZENDDMYA (anitocabtagene autoleucel) prescribing information</a> <span class="pub">— Kite / U.S. Food and Drug Administration, December 2026</span></li>
<li id="ref-19"><a href="https://statnews.com/2026/12/22/gilead-cart-anito-cel-multiple-myeloma-zenddmya/?amp=" rel="noopener">Gilead's anito-cel approval and list price</a> <span class="pub">— STAT (Lei Lei Wu), Dec. 22, 2026</span></li>
<li id="ref-20"><a href="https://oncodaily.com/hematology/anito-cel-fda-approval-658504" rel="noopener">FDA Grants Accelerated Approval to Anito-cel, the 3rd BCMA-Directed Autologous CAR T for R/R Multiple Myeloma</a> <span class="pub">— OncoDaily (Susanna Mikayelyan), Dec. 22, 2026</span></li>
<li id="ref-21"><a href="https://news.bms.com/news/details/2021/U.S.-Food-and-Drug-Administration-Approves-Bristol-Myers-Squibbs-and-bluebird-bios-Abecma-idecabtagene-vicleucel-the-First-Anti-BCMA-CAR-T-Cell-Therapy-for-Relapsed-or-Refractory-Multiple-Myeloma/default.aspx" rel="noopener">U.S. FDA Approves Bristol Myers Squibb's and bluebird bio's Abecma, the First Anti-BCMA CAR T Cell Therapy</a> <span class="pub">— Bristol Myers Squibb, March 26, 2021</span></li>
<li id="ref-22"><a href="https://www.jnj.com/media-center/press-releases/u-s-fda-approves-carvykti-ciltacabtagene-autoleucel-janssens-first-cell-therapy-a-bcma-directed-car-t-immunotherapy-for-the-treatment-of-patients-with-relapsed-or-refractory-multiple-myeloma" rel="noopener">U.S. FDA Approves CARVYKTI (ciltacabtagene autoleucel)</a> <span class="pub">— Johnson & Johnson, Feb. 28, 2022</span></li>
<li id="ref-23"><a href="https://www.gilead.com/news/news-details/2026/gilead-sciences-completes-acquisition-of-arcellx-ahead-of-potential-commercial-launch-of-anito-cel" rel="noopener">Gilead Sciences Completes Acquisition of Arcellx Ahead of Potential Commercial Launch of Anito-cel</a> <span class="pub">— Gilead Sciences, April 28, 2026</span></li>
<li id="ref-24"><a href="https://www.gilead.com/news/news-details/2026/gilead-sciences-to-acquire-arcellx-to-maximize-long-term-potential-of-anito-cel" rel="noopener">Gilead Sciences to Acquire Arcellx to Maximize Long Term Potential of Anito-cel</a> <span class="pub">— Gilead Sciences, Feb. 23, 2026</span></li>
<li id="ref-25"><a href="https://www.gilead.com/news/news-details/2026/gilead-sciences-announces-third-quarter-2026-financial-results" rel="noopener">Gilead Sciences Announces Third Quarter 2026 Financial Results</a> <span class="pub">— Gilead Sciences, Oct. 29, 2026</span></li>
<li id="ref-26"><a href="https://www.cancer.org/cancer/types/multiple-myeloma/about/key-statistics" rel="noopener">Key Statistics About Multiple Myeloma</a> <span class="pub">— American Cancer Society, revised Jan. 13, 2026</span></li>
<li id="ref-27"><a href="https://en.wikipedia.org/wiki/Chimeric_antigen_receptor_T_cell" rel="noopener">CAR T cell</a> <span class="pub">— Wikipedia, accessed Dec. 23, 2026</span></li>
<li id="ref-28"><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC9097681/" rel="noopener">Review of CAR T-cell design and persistence (Frontiers in Immunology)</a> <span class="pub">— López-Cantillo et al., Frontiers in Immunology, April 28, 2022</span></li>
<li id="ref-29"><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC6095983" rel="noopener">Review of B cell maturation antigen (BCMA) in multiple myeloma (Frontiers in Immunology)</a> <span class="pub">— Cho, Anderson and Tai, Frontiers in Immunology, Aug. 10, 2018</span></li>
<li id="ref-30"><a href="https://www.cancer.org/cancer/types/multiple-myeloma/about/what-is-multiple-myeloma.html" rel="noopener">What Is Multiple Myeloma?</a> <span class="pub">— American Cancer Society, revised Feb. 28, 2025</span></li>
<li id="ref-31"><a href="https://www.cancer.gov/about-cancer/treatment/research/car-t-cells" rel="noopener">CAR T Cells: Engineering Patients' Immune Cells to Treat Their Cancers</a> <span class="pub">— National Cancer Institute, updated Feb. 26, 2025</span></li>
<li id="ref-32"><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC9989524/" rel="noopener">Phase 1 study of CART-ddBCMA for the treatment of subjects with relapsed and refractory multiple myeloma (Blood Advances)</a> <span class="pub">— Frigault et al., Blood Advances 7(5):768-777, 2023</span></li>
<li id="ref-33"><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC8402758/" rel="noopener">Review of lentiviral vectors for T-cell engineering (Viruses)</a> <span class="pub">— Labbé et al., Viruses 13(8):1528, Aug. 2, 2021</span></li>
<li id="ref-34"><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC4959585" rel="noopener">Review of nanobodies and antibody fragments (International Journal of Nanomedicine)</a> <span class="pub">— Wang et al., International Journal of Nanomedicine, July 21, 2016</span></li>
<li id="ref-35"><a href="https://s29.q4cdn.com/585078350/files/doc_financials/2026/q3/GILD-Q326-Prepared-Remarks-29-October-2026.pdf" rel="noopener">Gilead Q3 2026 prepared remarks</a> <span class="pub">— Gilead Sciences, Oct. 29, 2026</span></li>
<li id="ref-36"><a href="https://www.ajmc.com/view/fda-grants-accelerated-approval-to-anito-cel-for-r-r-multiple-myeloma" rel="noopener">FDA Grants Accelerated Approval to Anito-Cel for R/R Multiple Myeloma</a> <span class="pub">— AJMC (Brooke McCormick), Dec. 22, 2026</span></li>
<li id="ref-37"><a href="https://ascopost.com/articles/2022/10-october/fda-approves-teclistamab-cqyv-for-relapsed-or-refractory-multiple-myeloma/" rel="noopener">FDA Approves Teclistamab-cqyv for Relapsed or Refractory Multiple Myeloma</a> <span class="pub">— The ASCO Post, Oct. 26, 2022</span></li>
<li id="ref-38"><a href="https://www.onclive.com/view/longer-immagine-1-follow-up-shows-deep-durable-responses-with-anito-cel-in-relapsed-refractory" rel="noopener">Anito-Cel Shows Durable Responses in Relapsed/Refractory Multiple Myeloma</a> <span class="pub">— OncLive, Dec. 12, 2026</span></li>
<li id="ref-39"><a href="https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=7d040b91-3fb8-41db-ba7f-60a36f06e2c2" rel="noopener">CARVYKTI (ciltacabtagene autoleucel) label</a> <span class="pub">— Janssen, via DailyMed (National Library of Medicine), version published Aug. 12, 2026</span></li>
<li id="ref-40"><a href="https://pubmed.ncbi.nlm.nih.gov/34893771/" rel="noopener">Neurocognitive and hypokinetic movement disorder with features of parkinsonism after BCMA-targeting CAR-T cell therapy (Nature Medicine)</a> <span class="pub">— Van Oekelen et al., Nature Medicine 27(12):2099-2103, Dec. 2021 (via PubMed)</span></li>
<li id="ref-41"><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC10579042" rel="noopener">Neurotoxicity after BCMA CAR T-cell therapy (Blood)</a> <span class="pub">— Graham et al., Blood 142(14):1248, 2023</span></li>
<li id="ref-42"><a href="https://www.arcellx.com/wp-content/uploads/2022/07/1171.pdf" rel="noopener">Preclinical study of a BCMA CAR with a D-domain binder (Molecular Cancer Therapeutics)</a> <span class="pub">— Buonato et al., Molecular Cancer Therapeutics 21(7):1171, 2022</span></li>
<li id="ref-43"><a href="https://www.businesswire.com/news/home/20260204502669/en/Arcellx-Announces-Late-Breaking-Presentation-at-TANDEM-Demonstrating-Unique-High-Target-Specificity-of-anito-cels-D-Domain-Binder" rel="noopener">Arcellx Announces Late-Breaking Presentation at TANDEM Demonstrating Unique High Target Specificity of anito-cel's D-Domain Binder</a> <span class="pub">— Arcellx, via Business Wire, Feb. 4, 2026</span></li>
<li id="ref-44"><a href="https://hmpi.org/2026/02/18/car-t-therapy-escalating-costs-in-an-expanding-market/" rel="noopener">CAR-T Therapy: Escalating Costs in an Expanding Market</a> <span class="pub">— Health Management, Policy and Innovation (Pulice and Schulman), Feb. 18, 2026</span></li>
<li id="ref-45"><a href="https://investors.gilead.com/news/news-details/2026/Anito-cel-Shows-Durable-Disease-Control-as-Multiple-Myeloma-Data-Matures/default.aspx" rel="noopener">Anito-cel Shows Durable Disease Control as Multiple Myeloma Data Matures</a> <span class="pub">— Kite, a Gilead Company, Dec. 12, 2026</span></li>
<li id="ref-46"><a href="https://www.sec.gov/Archives/edgar/data/0001801198/000180119826000026/a991earningsreleaseq32026.htm" rel="noopener">Legend Biotech third-quarter 2026 results (Form 6-K, Exhibit 99.1)</a> <span class="pub">— Legend Biotech via SEC, Nov. 10, 2026</span></li>
<li id="ref-47"><a href="https://www.benzinga.com/news/fda/26/12/64372392/gileads-newly-fda-approved-blood-cancer-cell-therapy-enters-crowded-race-with-earlier-line-rivals" rel="noopener">Gilead's Newly FDA-Approved Blood Cancer Cell Therapy Enters Crowded Race With Earlier-Line Rivals</a> <span class="pub">— Benzinga (Vandana Singh), Dec. 22, 2026</span></li>
<li id="ref-48"><a href="https://www.fda.gov/drugs/resources-information-approved-drugs/fda-approves-teclistamab-combination-daratumumab-hyaluronidase-fihj-relapsed-or-refractory-multiple" rel="noopener">FDA approves teclistamab in combination with daratumumab and hyaluronidase-fihj for relapsed or refractory multiple myeloma</a> <span class="pub">— U.S. Food and Drug Administration, March 5, 2026</span></li>
<li id="ref-49"><a href="https://www.npcnow.org/sites/default/files/2026-08/NPC-CARTPEB_Aug2026_FINAL.pdf" rel="noopener">CAR T-cell therapy policy and evidence brief</a> <span class="pub">— National Pharmaceutical Council, August 2026</span></li>
<li id="ref-50"><a href="https://www.fiercebiotech.com/biotech/astrazenecas-vivo-car-t-bet-eradicates-cancer-3-5-patients-death-mars-dataset" rel="noopener">AstraZeneca's in vivo CAR-T bet eradicates cancer in 3 of 5 patients, death mars dataset</a> <span class="pub">— Fierce Biotech (Darren Incorvaia, James Waldron), March 27, 2026</span></li>
<li id="ref-51"><a href="https://www.biospace.com/press-releases/kelonia-therapeutics-presents-updated-first-in-human-data-from-phase-1-inmmycar-study-of-kln-1010-in-vivo-bcma-car-t-therapy-at-the-2026-american-society-of-clinical-oncology-asco-annual-meeting" rel="noopener">Kelonia Therapeutics Presents Updated First-in-Human Data from Phase 1 inMMyCAR Study of KLN-1010 at the 2026 ASCO Annual Meeting</a> <span class="pub">— Kelonia Therapeutics, via BioSpace, June 1, 2026</span></li>
<li id="ref-52"><a href="https://www.fda.gov/vaccines-blood-biologics/safety-availability-biologics/fda-requires-boxed-warning-t-cell-malignancies-following-treatment-bcma-directed-or-cd19-directed" rel="noopener">FDA Requires Boxed Warning for T cell Malignancies Following Treatment with BCMA-Directed or CD19-Directed Autologous CAR T cell Immunotherapies</a> <span class="pub">— U.S. Food and Drug Administration, April 18, 2024</span></li>
<li id="ref-53"><a href="https://www.biopharmadive.com/news/fda-approves-gilead-multiple-myeloma-zenddmya-anito-cel/886551/" rel="noopener">FDA approves Gilead multiple myeloma cell therapy Zenddmya</a> <span class="pub">— BioPharma Dive (Jonathan Gardner), Dec. 22, 2026</span></li>
<li id="ref-54"><a href="https://www.cancernetwork.com/view/anito-cel-earns-fda-accelerated-approval-in-r-r-multiple-myeloma" rel="noopener">Anito-Cel Earns FDA Accelerated Approval in R/R Multiple Myeloma</a> <span class="pub">— CancerNetwork (Russ Conroy), Dec. 22, 2026</span></li>
<li id="ref-55"><a href="https://www.webull.com/news/15837677710959616" rel="noopener">Gilead (GILD) Q3 2026 Earnings Call Transcript</a> <span class="pub">— Webull, Oct. 29, 2026</span></li>
<li id="ref-56"><a href="https://www.fda.gov/drugs/cancer-approvals/fda-grants-accelerated-approval-anitocabtagene-autoleucel-relapsed-or-refractory-multiple-myeloma" rel="noopener">FDA grants accelerated approval to anitocabtagene autoleucel for relapsed or refractory multiple myeloma</a> <span class="pub">— U.S. Food and Drug Administration, December 2026</span></li>
<li id="ref-57"><a href="https://www.apexonco.com/kelonia-turns-its-ash-late-breaker-buyout" rel="noopener">Kelonia turns its ASH late-breaker into buyout</a> <span class="pub">— ApexOnco, April 2026</span></li>
<li id="ref-58"><a href="https://www.fiercebiotech.com/biotech/cell-therapy-biotech-shares-first-clinical-data-vivo-car-t-attracted-1b-astrazeneca" rel="noopener">Cell therapy biotech shares first clinical data from in vivo CAR-T that attracted $1B AstraZeneca buyout</a> <span class="pub">— Fierce Biotech, July 7, 2025</span></li>
<li id="ref-59"><a href="https://www.nationthailand.com/news/world/40074950" rel="noopener">Oil jumps over 3% on Dec 22 as attacks on Gulf tankers mount</a> <span class="pub">— The Nation (Thailand), Dec. 23, 2026</span></li>
<li id="ref-60"><a href="https://www.asiaone.com/money/oil-settles-higher-middle-east-attacks-outweigh-concerns-about-oversupply" rel="noopener">Oil settles higher as Middle East attacks outweigh concerns about oversupply</a> <span class="pub">— Reuters, via AsiaOne, Dec. 22, 2026</span></li>
<li id="ref-61"><a href="https://www.bea.gov/news/2026/gdp-third-estimate-industries-corporate-profits-state-gdp-and-state-personal-income-3rd" rel="noopener">GDP (Third Estimate), Industries, Corporate Profits, State GDP, and State Personal Income, 3rd Quarter 2026</a> <span class="pub">— U.S. Bureau of Economic Analysis, Dec. 23, 2026</span></li>
<li id="ref-62"><a href="https://www.bea.gov/news/2026/personal-income-and-outlays-november-2026" rel="noopener">Personal Income and Outlays, November 2026</a> <span class="pub">— U.S. Bureau of Economic Analysis, Dec. 23, 2026</span></li>
<li id="ref-63"><a href="https://www.bea.gov/news/2026/personal-income-and-outlays-october-2026" rel="noopener">Personal Income and Outlays, October 2026</a> <span class="pub">— U.S. Bureau of Economic Analysis, Nov. 25, 2026</span></li>
<li id="ref-64"><a href="https://investinglive.com/news/us-pce-preview-core-inflation-near-a-peak-or-still-climbing-as-fed-hike-path-is-tested/" rel="noopener">US PCE preview: core inflation near a peak or still climbing, as Fed hike path is tested</a> <span class="pub">— investingLive, Dec. 2026</span></li>
<li id="ref-65"><a href="https://breakingthenews.net/Article/US-durable-goods-orders-down-1.6-in-November/67832111" rel="noopener">US durable goods orders down 1.6% in November</a> <span class="pub">— BreakingTheNews, Dec. 23, 2026</span></li>
<li id="ref-66"><a href="https://tradingeconomics.com/united-states/durable-goods-orders" rel="noopener">United States Durable Goods Orders</a> <span class="pub">— Trading Economics, Dec. 23, 2026</span></li>
</ol>

<details class="dd-collapse dd-notes" markdown="1">
<summary>Notes on the data</summary>


- **Markets table:** Tuesday, Dec. 22 closes versus Monday, Dec. 21; changes are my own arithmetic from consecutive closes. Index closes are FMP end-of-day data and match the closes and point changes AP reported<sup class="cite"><a href="#ref-6" title="Source 6">6</a>,<a href="#ref-1" title="Source 1">1</a></sup>. Treasury yields are from the Treasury's daily yield curve for Dec. 22<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup> and match FMP, which also supplied Monday's values<sup class="cite"><a href="#ref-6" title="Source 6">6</a></sup>. Brent and WTI are February-contract settlements as Bloomberg reported them via Rigzone; The Nation (Thailand) reported the same settlements<sup class="cite"><a href="#ref-7" title="Source 7">7</a>,<a href="#ref-59" title="Source 59">59</a></sup>. Their changes are from Monday's settlements: Brent's $90.61 from FMP and WTI's $81.64 as Reuters reported it<sup class="cite"><a href="#ref-6" title="Source 6">6</a>,<a href="#ref-60" title="Source 60">60</a></sup>; The Nation gave WTI's gain as $2.67 rather than $2.70. FMP's Dec. 22 Brent value ($91.43, with no volume) did not match the settlement and was not used. Bitcoin is FMP's daily value (UTC), cross-checked with Alpha Vantage (within 0.1%)<sup class="cite"><a href="#ref-6" title="Source 6">6</a>,<a href="#ref-2" title="Source 2">2</a></sup>.
- **Stock moves** were confirmed with Alpha Vantage quotes for Dec. 22<sup class="cite"><a href="#ref-2" title="Source 2">2</a></sup>.
- **Nvidia's rating:** the S&P Global Ratings downgrade is as Reuters described it in its midday story<sup class="cite"><a href="#ref-4" title="Source 4">4</a></sup>.
- **Deep dive, approval date:** Gilead and AJMC date the approval Dec. 22, 2026<sup class="cite"><a href="#ref-17" title="Source 17">17</a>,<a href="#ref-36" title="Source 36">36</a></sup>; the FDA's summary page dates it Dec. 21<sup class="cite"><a href="#ref-56" title="Source 56">56</a></sup>. The FDA's summary page cites a 95% response rate and 61% complete or stringent complete responses; the trial figures in the worked example are from the December 2026 update presented at the American Society of Hematology meeting, with at least 18 months of follow-up<sup class="cite"><a href="#ref-56" title="Source 56">56</a>,<a href="#ref-45" title="Source 45">45</a>,<a href="#ref-38" title="Source 38">38</a></sup>.
- **Doses:** Zenddmya's target dose is 115 million CAR-positive T cells, plus or minus 10 million<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup>. Carvykti's per-kilogram dose is from its label<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup>; the 70-kilogram patient is a round-number illustration.
- **Parkinsonism:** Carvykti's 3% (8 of 285) is pooled across two trials in its label<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup>. The 2021 brain finding is from a single patient<sup class="cite"><a href="#ref-40" title="Source 40">40</a></sup>.
- **Binder sizes:** the scFv and single-domain antibody sizes are typical values from a 2016 review<sup class="cite"><a href="#ref-34" title="Source 34">34</a></sup>; the D-domain's size is from its phase 1 paper<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>. The 110-dalton average amino acid mass is general background.
- **Prices:** Zenddmya's and Carvykti's list prices are as STAT reported them, Carvykti's citing Symphony Health; Abecma's is the 2025 wholesale acquisition cost from HMPI<sup class="cite"><a href="#ref-19" title="Source 19">19</a>,<a href="#ref-44" title="Source 44">44</a></sup>. They are list prices from different dates, not net prices.
- **Uptake:** the two-in-10 figure covers all CAR T therapies, not myeloma alone<sup class="cite"><a href="#ref-49" title="Source 49">49</a></sup>.
- **In vivo readouts:** the ESO-T01 and KLN-1010 results are from small early trials reported by Fierce Biotech, Kelonia and ApexOnco<sup class="cite"><a href="#ref-58" title="Source 58">58</a>,<a href="#ref-50" title="Source 50">50</a>,<a href="#ref-51" title="Source 51">51</a>,<a href="#ref-57" title="Source 57">57</a></sup>.
- **The quarter:** July to September 2026 versus a year earlier, and full-year guidance versus the range Gilead gave in August, as reported in its release<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>.
- **Diagrams:** the CAR drawing is a simplified illustration, not to scale; the binder bars and the patient-count bars are drawn to scale.
- **Round-number illustrations:** the doubling example (2 to the 10th power is 1,024), the affinity example (kon 1,000,000 and koff 0.001) and the 70-kilogram patient are illustrations, not measurements.
- **General background (not tied to a cited page):** that antibodies are Y-shaped proteins that latch onto germs; what a receptor and a cell membrane are; that a line of treatment is a regimen used until it stops working; that leukapheresis uses a machine to filter white blood cells out of the blood; that bispecific antibodies are two-armed molecules that hold T cells against cancer cells; that daughter cells inherit DNA; the median as a middle value; that side effects are graded by severity with 1 the mildest; that RNA is the working copy of a gene; that the basal ganglia are involved in movement and the caudate is part of them; the definition of a dalton and kilodalton; that amino acids are the building blocks of proteins and average about 110 daltons; that a helix is a coil; the relation KD = koff ÷ kon and that molar measures concentration; that neutrophils are a type of white blood cell; what complete and stringent complete responses and progression mean; how to read a hazard ratio; that CD19 is a target used against leukemia and lymphoma; the security-guard comparison; the plain-words definitions in the Key terms table.
- **Spaced repetition:** summaries of earlier deep dives, with figures as those briefings reported them<sup class="cite"><a href="#ref-15" title="Source 15">15</a>,<a href="#ref-16" title="Source 16">16</a></sup>.
- **Connectors used:** FMP (indexes, Treasury rates, bitcoin), Alpha Vantage (bitcoin cross-check and stock quotes) and PubMed (the three journal papers in Quick hits, linked by DOI); Treasury data from its own site.

<!-- econ-notes -->
- GDP figures are from BEA's third-estimate release for the third quarter of 2026; growth rates are seasonally adjusted annual rates, and revisions are BEA's comparisons with its second estimate.
- November PCE price, income, spending and saving figures are from BEA's November release; October's monthly changes are the revised figures in that release's table, and October's year-over-year PCE rates are as first reported in BEA's October release.
- The expected core PCE figures are the Reuters poll and FactSet estimates as reported by investingLive before the release.
- Durable goods figures are from the Census Bureau's report as stated by BreakingTheNews and Trading Economics, which agree on the November change, the October revision and the ex-transportation change; the ex-defense figure is from BreakingTheNews and Trading Economics' components table, and the core capital goods figure and October's ex-transportation change are from Trading Economics.
<!-- /econ-notes -->

</details>

</section>

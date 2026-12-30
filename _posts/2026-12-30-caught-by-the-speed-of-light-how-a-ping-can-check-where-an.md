---
title: "Caught by the speed of light: how a ping can check where an AI chip really is"
date: 2026-12-30 07:00:00 -0500
covering: "Tuesday, Dec. 29"
summary: "U.S. stocks slipped for a second day as chipmakers fell ahead of a new chip export law; U.S. and Cuban diplomats clashed at an emergency U.N. Security Council meeting over the U.S. strikes; Taiwan called Trump's suggestions that it is part of China \"wrongful remarks\"; and Zelenskyy warned of a large Russian strike before a New Year truce. When diving deep, learn about how timing a ping against the speed of light, the \"caught by the speed of light\" of the title, shows how far away an AI chip can be, how several landmark servers narrow down where it is, why a secret key fused into the chip stops a decoy from answering for it, and what the new U.S. export law asks for."
description: "U.S. stocks slipped for a second day as chipmakers fell ahead of a new chip export law; U.S. and Cuban diplomats clashed at an emergency U.N. Security Council meeting over the U.S. strikes; Taiwan called Trump's suggestions that it is part of China \"wrongful remarks\"; and Zelenskyy warned of a large Russian strike before a New Year truce. When diving deep, learn about how timing a ping against the speed of light, the \"caught by the speed of light\" of the title, shows how far away an AI chip can be, how several landmark servers narrow down where it is, why a secret key fused into the chip stops a decoy from answering for it, and what the new U.S. export law asks for."
field: "computer networking and hardware security / AI chip location verification (export controls)"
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

## Markets: Stocks slip again as chipmakers fall; 10-year yield edges up to 5.07%
{: #markets}

*Closes for Tuesday, Dec. 29, compared with Monday, Dec. 28; bitcoin for Tuesday, Dec. 29 (UTC).*

<div class="table-wrap" markdown="1">

| Measure | Close | Change on the day |
| --- | --- | --- |
| S&P 500 | 7,393.40 | -25.57 (-0.34%) |
| Dow Jones | 50,455.94 | -25.98 (-0.05%) |
| Nasdaq Composite | 24,936.33 | -154.30 (-0.61%) |
| 10-year Treasury yield | 5.07% | +0.03 points |
| 2-year Treasury yield | 4.85% | unchanged |
| Brent crude | $89.37 | -$0.78 (-0.87%) |
| Bitcoin | $48,026.36 | -$958.82 (-1.96%) |

</div>

- **What happened:** About 58% of S&P 500 stocks closed lower, and the index ended about 5.5% below its October record, AP reported<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>.
- **Stated reasons:** AP said another pullback in big tech stocks outweighed gains elsewhere, with chipmakers slipping ahead of a new U.S. law tightening China's access to advanced chips<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>. Micron fell 4.5% and Nvidia 1.2%<sup class="cite"><a href="#ref-1" title="Source 1">1</a>,<a href="#ref-2" title="Source 2">2</a></sup>.
- **Rates:** The 10-year Treasury yield closed at 5.07%, up from 5.04%, per the Treasury and FMP<sup class="cite"><a href="#ref-3" title="Source 3">3</a>,<a href="#ref-4" title="Source 4">4</a></sup>; AP said it briefly touched 5.10% during the day<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>.
- **Ahead:** The Federal Reserve releases the minutes of its December meeting today, Wednesday, at 2 p.m. ET, and weekly jobless claims come Thursday at 8:30 a.m. ET<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup>. The chip law takes effect Friday, Jan. 1<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>.

## Politics and world: facts only
{: #politics-and-world}

- **Cuba at the U.N.:** At an emergency U.N. Security Council meeting on Tuesday, U.S. Ambassador Mike Waltz defended the strikes on Cuba, saying of what was hit, "These aren't the kinds of devices you build for peaceful purposes," while Cuba's ambassador, Ernesto Soberón Guzmán, said Cuba "has neither acquired nor developed offensive weapons with which to attack United States territory," AP reported<sup class="cite"><a href="#ref-6" title="Source 6">6</a></sup>. U.N. Secretary-General António Guterres said, "All concerned must step back from further military action"<sup class="cite"><a href="#ref-6" title="Source 6">6</a></sup>.
- **Taiwan:** Taiwan's Foreign Ministry on Tuesday called Trump's suggestions that the island is part of China "wrongful remarks"; in a Sunday post about the chip export bill, Trump had written, "Remember, almost all Chips are made in China (Taiwan!)," AP reported<sup class="cite"><a href="#ref-7" title="Source 7">7</a></sup>. President Lai Ching-te said, "Taiwan is Taiwan"<sup class="cite"><a href="#ref-7" title="Source 7">7</a></sup>.
- **Ukraine:** President Volodymyr Zelenskyy warned on Tuesday that Russia had prepared around 70 missiles for another large strike before a New Year truce that begins at 10:01 p.m. Central European Time on Wednesday and lasts until the same time Friday, Euronews reported<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>.
- **Greece:** Children under 15 in Greece will no longer be able to hold social media accounts from Jan. 1, and companies that fail to comply face fines of up to 6% of their global revenue, AP reported<sup class="cite"><a href="#ref-9" title="Source 9">9</a></sup>.

## Quick hits
{: #quick-hits}

- *(Dec. 29)* **Wembanyama returns with seven blocks.** Back from a left ankle sprain that kept him out of Sunday's game, Victor Wembanyama had 25 points, nine rebounds and seven blocks as San Antonio beat Memphis 123-104 for its sixth straight win, AP reported<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>. Memphis scored 35 points in the first half, its lowest in a half this season<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>.
- *(Dec. 29)* **Boeing starts fueling Starliner for its next space station trip.** Boeing has begun several days of loading monomethyl hydrazine fuel and nitrogen tetroxide oxidizer into its Starliner spacecraft at Kennedy Space Center, ahead of a launch on an Atlas V rocket targeted for no earlier than 2:35 p.m. EST on Tuesday, Jan. 19, NASA said<sup class="cite"><a href="#ref-11" title="Source 11">11</a></sup>. NASA describes the flight to the International Space Station as an engineering evaluation that will deliberately push the propulsion system beyond a normal flight profile<sup class="cite"><a href="#ref-11" title="Source 11">11</a></sup>. Why it matters: the data are needed to certify Starliner for future crewed flights, after propulsion heat-management improvements and changes to helium seals since its Crew Flight Test<sup class="cite"><a href="#ref-11" title="Source 11">11</a></sup>.
- *(Dec. 29)* **A cancer drug cuts bleeding from an inherited blood-vessel disorder.** In a phase 2 trial of 33 adults with hereditary hemorrhagic telangiectasia (HHT), a disorder in which abnormal blood vessels form throughout the body and cause frequent nosebleeds, the drug bevacizumab raised hemoglobin by an average of 3.1 grams per deciliter over 24 weeks, Houston Methodist said; the study is in The Lancet Haematology<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. Patients needed about 69% less intravenous iron than in the 12 weeks before treatment<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. Why it matters: about 1.6 million people worldwide have HHT and no drug is approved specifically for it<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. One caveat: 58% developed new or worsening high blood pressure, and how long the benefit lasts isn't known<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>.
- *(Dec. 29)* **Migrating birds help predict where bird flu will strike.** Researchers combined more than 5,700 gene sequences of the H5N1 bird flu virus with 4,631 wild-bird surveillance records from the United States to build a model that predicts where and when outbreaks are more likely, according to a release on the study in Virologica Sinica<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. The model scored a mean test AUC of 0.93, where 1.0 is a perfect score<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. One caveat: the authors say its projections "indicate trends rather than deterministic forecasts" and that the model relies on citizen-science bird counts with sampling bias<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.

## Spaced repetition
{: #spaced-repetition}

<details class="dd-collapse" markdown="1">
<summary>Review two earlier deep dives (tap to open)</summary>


### One day ago: Ten times the frame: how IMAX makes a picture fill your eyes (IMAX)

*Deep dive covering Monday, Dec. 28, 2026, in the Tuesday, Dec. 29 briefing*<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>

**What was covered.** Over the 2026 Christmas weekend, *Dune: Part Three* played in all 41 theaters worldwide that can still show IMAX 70mm film, and IMAX said it had made $116 million on IMAX screens in its first ten days<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. IMAX, the company, designs the cameras, projectors and theater systems, sells or leases and maintains them, and remasters films into IMAX formats<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.

**How it works.** Picture a photo big enough to cover a wall<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.

1. **The 15/70 frame.** Film grain grows when enlarged. IMAX runs 65mm camera film sideways, 15 perforations (edge holes) per frame, for a 69.6 by 48.5 mm frame: about 9.6 times the area of a 35mm Academy frame (22.0 by 16.0 mm), so it needs about a third of the magnification on the same screen<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
2. **Intermittent motion and the rolling loop.** Each frame must sit still while lit. IMAX film covers about 103 meters a minute. Ron Jones's rolling loop moves the film in waves; each wave lays one frame on registration pins while a vacuum holds it flat against the lens<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
3. **Screen brightness.** For a matte screen, foot-lamberts equal lumens per square foot, so light needed grows with screen area. A 2015 review reported 22 foot-lamberts for IMAX's two-projector laser system, against a 14 standard<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
4. **Laser color.** Purer red, green and blue widen the color gamut; lasers give almost single-color light<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
5. **Field of view.** Every row sits within one screen height, so a 1.43:1 screen spans about 71 degrees across, against about 29 for a 65-inch TV at 9 feet (round-number illustration)<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.

**Why it matters.** Lighting AMC Lincoln Square's 101-by-75.6-foot screen at 22 foot-lamberts takes about 168,000 lumens, 15 times a round-number 800-square-foot screen at 14<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. Film is costly to show: IMAX's chief executive, Rich Gelfond, said a 70mm projector costs $50,000 before prints, and only a finite number of locations can support it<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.

**Test yourself**

1. *Why does a bigger film frame look sharper on a giant screen?* It needs less magnification, so its grain is blown up less: about 440 times instead of about 1,400 on a 101-foot screen<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
2. *What does the rolling loop do differently from an ordinary projector?* It moves the film in gentle waves and only uses the perforations to position each frame on pins, rather than jerking the film along<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
3. *Why do giant screens need two projectors?* Light needed grows with screen area; a screen of about 7,600 square feet at 22 foot-lamberts needs about 168,000 lumens<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.

### Three days ago: Live from Soldier Field: how a live game is compressed and streamed (Netflix)

*Deep dive covering Friday, Dec. 25, 2026, in the Saturday, Dec. 26 briefing*<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>

*No deep dive covered Saturday, Dec. 26, so this is the nearest earlier one.*

**What was covered.** On Christmas Day 2026 Netflix streamed two NFL games, including the Bears' 21-19 win over the Packers at Soldier Field<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. A year earlier its Lions-Vikings Christmas game averaged 27.5 million U.S. viewers per Nielsen, a streaming record<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. Netflix holds the rights, prepares the live video itself and delivers it over its own network, Open Connect<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

**How it works.** Picture a flip book mailed to millions of people while it is still being drawn<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

1. **Bitrate (how heavy the flip book is).** Straight from the camera, full high-definition (HD) video runs about 2,970 megabits per second. Netflix recommends a 5-megabit connection, so the video has to shrink about 600 times<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
2. **Quantization (erasing the faint pencil marks).** The codec, the software that shrinks video, treats each small square of the picture as a mix of patterns and rounds off the finest ones, which the eye barely notices. Too much rounding makes blocks appear<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
3. **Keyframes (only redraw what moved).** One complete picture, the keyframe, is followed mostly by instructions such as "copy this patch, shifted left." A damaged picture can spoil the ones copied from it until the next keyframe<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
4. **Adaptive bitrate streaming (several editions of the same book).** The video is cut into short pieces, each made in several qualities, and the player picks one to fit the connection. Keeping three six-second pieces in reserve puts you 18 seconds behind; two-second pieces, 6<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
5. **Caches (a copy in every local library).** Netflix had more than 18,000 of its own servers in more than 6,000 places in July 2025. Each fetches a piece once and serves everyone nearby<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

**Why it matters.** In the worked example, 20 million viewers would need 20 million copies of every two-second piece from one central server; caches cut that about 1,100-fold<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. Streams of the 2026 Super Bowl ran 48 to 62 seconds behind the field, against 19 seconds for over-the-air TV<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

**Test yourself**

1. *Why doesn't a codec send every picture in full?* Very little is new from one picture to the next, so describing what moved takes far less data than redrawing everything<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
2. *Why not make the pieces even shorter to cut delay?* Each piece has to open with a full keyframe, the heaviest kind of picture, so shorter pieces compress less well and put more load on servers<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
3. *What do caches do for a live game?* They keep copies of each piece near viewers, so millions of requests don't all reach one central server<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.


</details>

## Deep dive: Caught by the speed of light: how a ping can check where an AI chip really is
{: #deep-dive .deep-dive-head}

<div class="dd-nav-slot"></div>

<details class="dd-collapse dd-snorkel" id="snorkel" markdown="1">
<summary>Short on time? Snorkel: the 3-minute version (tap to open)</summary>

*Every fact here comes from the deep dive below and its sources.*

#### Why anyone wants to know

On Monday, Singapore charged a data center company called Megaspeed International with illegally diverting, meaning sending somewhere they weren't allowed to go, 576 servers (powerful computers) containing Nvidia chips. Al Jazeera described it as a case about the illegal transfer of advanced Nvidia chips to China.

A new U.S. law, due to take effect Jan. 1, goes after this problem. Within a year, the Commerce Department must require that advanced AI chips sent abroad have a security feature that can reliably check whether they've been illegally diverted. One option the law names is "ping-based location verification." In plain words: send the chip a question, time the answer, and use that time to work out how far away it can be.

#### The basic idea

Picture your question carried by a courier who has a strict top speed. You start a stopwatch when the courier leaves. If the answer is back quickly, your friend can't be far away, because there wasn't time to travel any farther and return.

For chips, the courier is a signal, and nothing sends it faster than light. In optical fiber, a thin glass cable, it covers about 200,000 kilometers a second, roughly two-thirds of light's speed in empty space.

The question comes from a "landmark server," a trusted computer whose location is known. The time for the question to go out and the answer to come back is the round-trip time. After allowing for the time the chip needs to prepare its reply, that time sets a limit on distance. At fiber speed, each millisecond (a thousandth of a second) of travel there and back allows at most 100 kilometers of distance.

#### Circles that overlap

One landmark can't say which direction the chip is in. It only draws a circle and says the chip is somewhere inside. Add more landmarks, each with its own circle, and the chip has to be where the circles overlap.

Real networks are messy: cables take indirect routes and messages wait in line along the way. Those delays make the circles bigger than necessary, but they don't make them wrong.

#### Making sure the right chip answers

A smuggler could put an ordinary computer next to the landmark and have it answer for the chip. To stop that, each question includes a fresh random number, so an old answer can't be reused. The chip must "sign" that number using a private key, a secret code built into that one chip at the factory that its owner can't read. A matching public key lets anyone check the signature.

The decoy could pass the question on to the real chip far away, but then the message has to make that long trip and come back, and the stopwatch sees the extra time. A reply can always be slowed down, but it can't be sped up past light. So a chip can seem farther away than it is, never closer.

#### What it can't do

The check doesn't work on a chip that is switched off or sitting in a warehouse, and it can only uncover diversion after it has happened. It also shows where a chip is, not who is using it, since a chip can be rented over the internet. And someone with physical access to the hardware could try to pull out the secret key and fake a signal.

#### Where Nvidia fits

Nvidia designs chips the law covers. It builds in the secret keys and the attestation (a way for a chip to vouch for itself) that a signed ping would rely on, and it offers optional software that lets customers monitor their own fleets of chips.

#### Why it matters

Once the law takes effect, the Commerce Department faces deadlines: 270 days to propose rules and one year to require some kind of chip security check, and important details are still to be written.

</details>



On Monday, Singapore charged a data center company called Megaspeed International with illegally diverting 576 servers containing Nvidia chips, valued at $161.8 million, which Al Jazeera described as a case about the illicit transfer of advanced Nvidia chips to China<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. The day before, on Sunday, President Trump said he would not sign the Export Controls Modernization Act of 2026, calling it "not necessary," but would let it become law on Jan. 1<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

One part of that law, its section on chip security, takes aim at exactly the Megaspeed problem. Within a year, the Commerce Department must require that advanced AI chips sent abroad be "secured by a chip security mechanism that enables reliable verification" of whether they have been illegally diverted<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. The law names options, and one of them sounds almost too simple: "ping-based location verification through a trusted landmark server"<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. A *ping* is a short message sent to a machine to see how long it takes to answer. Ask the chip a question, time the answer, and let physics do the rest.

Why can't a smuggler fake it? Because a reply can be slowed down but never sent faster than light, and it must be *signed*: stamped with a secret code that only that chip holds, which anyone can check but no one else can forge.

### The short version

A signal in an optical fiber covers about 200,000 kilometers a second, roughly two-thirds the speed of light in a vacuum<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. So if a server at a known spot sends a challenge and the answer comes back within a few milliseconds, the chip that answered cannot be far away<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. Several such landmark servers, each drawing its own circle, pin the chip to the area where the circles overlap<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. The answer has to be signed with a private key, a secret code written permanently into that one chip's circuitry at the factory, so a nearby decoy cannot answer in its place<sup class="cite"><a href="#ref-22" title="Source 22">22</a>,<a href="#ref-23" title="Source 23">23</a></sup>. It can only say a chip is no farther than some distance<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>, and it can't see a chip that is switched off or in a warehouse<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>.

### Key terms

<div class="table-wrap" markdown="1">

| Term | Plain meaning |
| --- | --- |
| Round-trip time | The time between sending a message and getting the reply back. |
| Landmark server | A trusted computer at a known location that sends challenges and times the replies. |
| Distance bound | The farthest a chip could be, given how fast its reply came back. |
| Constraint-based geolocation | Locating a device by overlapping the distance limits from several landmarks. |
| Nonce | A fresh random number sent with each challenge, so an old answer can't be replayed. |
| Private key | A secret code held by one chip, used to sign answers that others check with a matching public key. |
| Hardware root of trust | A secret key and checking circuitry built into the chip itself, which its owner can't read. |

</div>

### How it works

Picture every message carried by a courier with a strict top speed. Hand the courier a sealed question, start a stopwatch, and wait. If the answer comes back fast, your friend can't be far: there wasn't time for the courier to go any farther and still return.

**Round-trip time and the distance bound (the courier's top speed).** On a network, the courier is a pulse of light. Light in a vacuum travels at exactly 299,792,458 meters a second<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>, about 300 kilometers every millisecond (a thousandth of a second). Inside glass fiber it slows to about 200,000 kilometers a second<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>. Glass holds light back: its *refractive index*, the ratio of light's speed in a vacuum to its speed in the material, is "around 1.52" for fiber, which makes light "slower by about 35%"<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. The message has to go out and come back, so the distance is half the trip: at fiber speed, every millisecond of round trip allows at most 100 kilometers of distance.

That gives the field's one governing relationship: *distance ≤ (round-trip time − processing time) ÷ 2 × signal speed*. Suppose a landmark gets an answer 3 milliseconds after asking, and the chip spent 1 millisecond computing it. That leaves 2 ms of travel, 1 ms each way, so at fiber speed the chip is within 200 kilometers; even at vacuum speed, within 300. The Institute for AI Policy and Strategy (IAPS), a think tank that has studied this method, uses the vacuum figure, 186 miles per millisecond, so a 1-millisecond round trip puts a chip "at most 186/2 = 93 miles away from the trusted landmark server"<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>, about 150 kilometers. Using vacuum speed is the cautious choice: it gives the largest possible distance, whatever link carries the signal.

The trade-off sits in that processing time. A chip that takes an unknown time to answer widens the circle, because the checker has to assume the worst. So the answer must be quick and predictable.

**Constraint-based geolocation (several landmarks, several circles).** One landmark gives you a circle, not a location. One well-known version comes from internet research: a 2004 paper by Bamba Gueye and colleagues showed that "any particular delay measurement immediately provides an upper bound on the great-circle distance between the endpoints" (the shortest route over the globe), and that the device must lie in the region where all the landmarks' circles overlap<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.

Real networks are messier. Cables don't run in straight lines, and the paper measured how roundabout they are, "the degree to which the network path deviates from the great-circle path" between two points<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. Messages also wait in line at busy routers, so the paper took the smallest of several measurements "to avoid taking into account queuing delay"<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. Both effects slow a reply, so they make circles too big, not wrong. With ordinary internet computers, half of the method's estimates were off by less than 25 kilometers in Western Europe and below 100 kilometers in the U.S.<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. For chips, a 2024 report from the Center for a New American Security (CNAS) estimated that "landmark servers placed every few hundred kilometers could be used to establish sufficient coverage"<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>.


<figure class="diagram"><img src="/assets/diagrams/2026-12-30-circles.svg" alt="Three landmark servers on a simplified map, each with a circle around it showing the farthest a chip could be given its reply time. The circles overlap in one small shaded area, where the chip must be. A second dot far outside the circles marks a location that the replies rule out" loading="lazy"><figcaption>Figure: Each landmark's reply time draws a circle the chip must be inside; the chip is where all three overlap. A simplified illustration with round-number distances, based on the method in<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>.</figcaption></figure>


**Challenge-response and the hardware root of trust (a sealed question only one person can answer).** Timing a reply proves nothing if anyone can send it. A smuggler could simply park an ordinary computer next to the landmark and have it answer for the chip. So each challenge carries a *nonce*, a fresh random number; Nvidia's confidential-computing whitepaper for its H100 chips called for a nonce "of at least 128-bits" generated by a secure random number generator<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. The chip must sign that number with its own private key; the landmark checks the signature with the matching public key, which can verify but not create it. Because the number is new every time, a recorded old answer is useless.

The key is where the hardware comes in. Nvidia wrote in August 2023 that on its H100, a data center chip from its Hopper generation, "the device-unique, private identity key is burned into the fuses of each H100 GPU"<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>, tiny links that are blown during manufacturing to record bits permanently, and its whitepaper said the matching public key is retained so the signature can be checked, while all copies of the private keys outside the chip "are destroyed during the manufacturing process"<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. That is the *hardware root of trust*: Nvidia described the chip's protected zone as "anchored in an on-die hardware root of trust"<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>, meaning built into the chip's own silicon. The CNAS report puts the requirement plainly: "the chip itself needs to hold its own private key and prevent anyone from reading it"<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>. If the key could be copied, a decoy holding the copy could answer on the chip's behalf.

**Relay attacks and the one-way guarantee (a courier can dawdle but never speed up).** What if the decoy simply forwards each challenge to the real chip in another country? Then every question must travel to the chip and back before it can be signed, and the stopwatch sees the extra trip. One 2026 paper put it this way: "every millisecond of slack gives an attacker about 100 km of fiber relay to hide behind"<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. So if the rule allows a chip 2 ms more than it needs, the spare time could hide about 200 km of forwarding.

The flip side is that delay is easy to add. CNAS noted that "the response from a device always could be delayed to reduce the precision of the location estimate"<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>. That is why the check can only say a chip is no farther than some distance: a chip can pretend to be farther away, never closer. And because a chip could be moved after a check, a 2024 IAPS report suggested watching each chip's usual reply time, since a time that "suddenly grows or shrinks" could mean it has moved, though changes to the data center or network can do the same<sup class="cite"><a href="#ref-28" title="Source 28">28</a></sup>.



<figure class="diagram"><img src="/assets/diagrams/2026-12-30-relay.svg" alt="Two timelines compared. Top: an honest chip 200 kilometers from the landmark answers a challenge in about 3 milliseconds. Bottom: a decoy next to the landmark forwards the challenge to a chip 3,000 kilometers away, which signs it and sends it back; the reply takes about 31 milliseconds, far over the limit the landmark allows" loading="lazy"><figcaption>Figure: Why a decoy can't hide a faraway chip: the signed answer still has to make the long trip. Round-number illustration at fiber speed<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>, with 1 ms of chip processing assumed.</figcaption></figure>


### Step by step: checking one chip

A round-number illustration. A data center is licensed to run a chip about 200 kilometers from a landmark server, and the rule says the chip must prove it is within 300 kilometers.

1. **Send the challenge.** The landmark sends a fresh 128-bit nonce and starts its clock<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>.
2. **Get the signed answer.** The reply arrives 3.0 ms later, signed with the chip's fused key, and the signature checks out against the matching public key kept for that chip<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>.
3. **Remove processing time.** Assume the chip takes 1.0 ms to sign: 3.0 − 1.0 = 2.0 ms of travel, 1.0 ms each way.
4. **Convert to distance.** At the cautious vacuum speed of about 300 km per ms<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>: 1.0 × 300 = 300 km at most. The chip passes. If the signal went by fiber all the way, at 200 km per ms<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>, the chip is within 200 km; the check uses vacuum speed because some links, such as microwave radio, can be faster than fiber.
5. **Test the smuggling story.** Suppose the chip were really 3,000 km away, behind a decoy next to the landmark. Even at vacuum speed the round trip would take at least 2 × 3,000 ÷ 300 = 20 ms, plus 1 ms to sign: 21 ms. Over real fiber, 2 × 3,000 ÷ 200 + 1 = 31 ms. A 3.0 ms answer is impossible from there.
6. **Narrow it down.** A second landmark 400 km from the first gets a reply in 4.0 ms: (4.0 − 1.0) ÷ 2 × 300 = 450 km. A third, as in the figure above, gets 3.4 ms: (3.4 − 1.0) ÷ 2 × 300 = 360 km. The chip must sit inside all three circles, a smaller area than any one alone.

### Where it shows up today

**Nvidia's own fleet software.** Nvidia launched Fleet Intelligence, "an agent-based managed service for continuous monitoring of NVIDIA data center GPUs," in May 2026, offered free to owners and operators, and lets customers view use "by compute zones, including groups of nodes enrolled in the same physical or cloud location"<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>. It supports Nvidia's Vera Rubin, Blackwell and Hopper chip generations, its software is published openly "for auditability," and "attestation is only supported on Vera Rubin and Blackwell"<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>; attestation here is a chip's signed report vouching for its own hardware and software. As of December 2025, before its launch, Tom's Hardware reported that Nvidia's planned fleet-management software would use "timing measurements taken from communication between customer systems and Nvidia servers" to estimate where a chip is<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>. Nvidia said in December 2025 that the service is opt-in and that its GPUs "do not have hardware tracking technology, kill switches and backdoors"<sup class="cite"><a href="#ref-31" title="Source 31">31</a></sup>.

**A working prototype.** As of May 2025, IAPS reported that "a rudimentary version of location verification of Nvidia H100 chips has already been successfully prototyped," with a landmark in Singapore<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.


### What's changing now

**A legal deadline.** The law gives the Commerce Department's Under Secretary for Industry and Security 270 days to propose rules and one year to require chip security mechanisms on chips classified under export categories 3A090, 4A090 and 5A002.z and related .z categories, and the interim final rule due within that year must require a report "when a chip security mechanism fails to confirm" a chip hasn't been diverted<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. Ping-based verification is "the most likely method," Jeffrey Bean wrote for the Observer Research Foundation<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>.

**Limits written into the law.** It does not direct regulators to require a kill switch or a location check that "requires physical changes to hardware"<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.


**Cell towers as landmarks.** One 2026 paper proposed using 5G mobile networks as landmarks and found that, on default 5G, "honest round trips span about 27 to 57 ms"; its results come from a simulated cell<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>.

### What limits it

**It catches diversion only after the fact.** Location verification "can only uncover diversion after it has happened," and it "can't track offline chips that are in storage, in transit, or have yet to be activated," IEEE Spectrum reported<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>. Its deterrent, said Kyle Miller of the Center for Security and Emerging Technology (CSET): "They know if they turn this chip on, it's going to start pinging these landmark servers"<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>.

**Keys can be attacked.** With physical access, attackers could "extract cryptographic keys and spoof a signal from the intended location"<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>, that is, fake one. Not every chip has the hardware to resist: "not all chips have a hardware root of trust," noted Kristian Rönn, chief executive of Lucid Computing<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>.

**Location isn't use.** "Currently, Chinese companies are legally able to remotely access AI chips abroad through cloud-service providers," Hanna Dohmen, a senior research analyst at CSET, told IEEE Spectrum<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>. A chip that passes every ping can still be rented over the internet.

**Cost and coverage.** IAPS estimated 100 to 500 landmarks, depending on which countries are included, at about $25,000 per landmark per year, or $2.5 million to $12.5 million a year, plus firmware (the chip's built-in software) costing less than $1 million<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.

### The quarter in brief

**Its role in this story:** Nvidia designs the data center chips the law covers, builds in the fused identity keys and attestation a signed ping would rely on, and offers the opt-in fleet software described above<sup class="cite"><a href="#ref-22" title="Source 22">22</a>,<a href="#ref-29" title="Source 29">29</a></sup>. The Commerce Department will write and enforce the rules<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.

In its fiscal third quarter (late July to Oct. 25, 2026), Nvidia's revenue was $115.8 billion, up 103% from $57.0 billion a year earlier and above the $108.0 billion, plus or minus 2%, it had guided to in August; diluted earnings per share were $2.70, versus $1.30 a year earlier<sup class="cite"><a href="#ref-33" title="Source 33">33</a>,<a href="#ref-34" title="Source 34">34</a></sup>. Data center revenue was $107.6 billion, up 110% from a year earlier<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>. For the fourth quarter, which has an extra week, it guided to $130.0 billion, plus or minus 3%, assuming no data center compute revenue from China<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>. Chief executive Jensen Huang resigned on Nov. 11<sup class="cite"><a href="#ref-35" title="Source 35">35</a></sup> over violations of the company's Code of Conduct and Conflict of Interest Policy<sup class="cite"><a href="#ref-36" title="Source 36">36</a></sup> and was reinstated on Nov. 22<sup class="cite"><a href="#ref-37" title="Source 37">37</a></sup>.

### Why it matters

- **Commerce now has fixed deadlines to write the rules.** It must propose rules within 270 days of enactment and require chip security mechanisms within a year, covering chips that are "exported, reexported, or in-country transferred"<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. The House passed the act unanimously on Dec. 21 after the Senate passed it on Dec. 20<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup>. With the law taking effect Jan. 1<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>, the 270-day mark falls on Sept. 28, 2027, and the one-year mark on Jan. 1, 2028.
- **Diversion cases are already in court.** Singapore brought its two charges against Megaspeed under its law on the proceeds of serious crime<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. A separate U.S. arrest on Oct. 1, 2026 concerned "US $300 million worth of GPU-equipped servers" sent to China, IEEE Spectrum reported<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>.
- **China and the White House both object.** China has protested the legislation, AP reported, and Trump called it "misguided Legislation" while saying he would let it take effect<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Separately from the location checks, AP reported that the law bans sales of Nvidia's more advanced Blackwell chips to China<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>, and Nvidia's current outlook already assumes no data center compute revenue from China<sup class="cite"><a href="#ref-33" title="Source 33">33</a></sup>.

### Talking points

- A reply can be slowed down but never sped up past light, so a fast answer proves a chip is close: at fiber speed, each millisecond of round trip allows at most 100 km<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.
- Each answer must be signed with a key fused into the chip at the factory, so a decoy next to the landmark can't answer for a chip far away<sup class="cite"><a href="#ref-22" title="Source 22">22</a>,<a href="#ref-23" title="Source 23">23</a></sup>.
- Explain it to a friend: it's like sending a messenger who can't go faster than 10 km an hour with a question only your friend can answer; if the answer is back in 6 minutes, your friend is no more than 500 meters away.
- The new U.S. law gives Commerce one year to require some way of checking that exported AI chips haven't been diverted, and "ping-based location verification" is one of the options it names<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>.

<div class="your-call" markdown="1">

### Your Call

*This is forecasting practice about how the world works, not a view on any stock or investment.*

**A big open question:** will location checks for exported AI chips move from think-tank prototypes into binding U.S. rules on time, or stall in rulemaking?

**What named sources say.** The law sets a 270-day deadline for proposed rules and one year for the requirement itself<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. Steptoe's lawyers wrote that key details will follow in rulemaking by the Bureau of Industry and Security (BIS)<sup class="cite"><a href="#ref-38" title="Source 38">38</a></sup>. Jeffrey Bean of the Observer Research Foundation called ping-based verification "the most likely method"<sup class="cite"><a href="#ref-32" title="Source 32">32</a></sup>. Trump called the act "not necessary" but said he would let it become law<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>.

**The variable to watch.** Whether BIS publishes a proposed or interim rule for the chip security requirement, against the statutory deadlines of Sept. 28, 2027 (proposed rules) and Jan. 1, 2028 (the requirement)<sup class="cite"><a href="#ref-18" title="Source 18">18</a>,<a href="#ref-17" title="Source 17">17</a></sup>.

**The question (#41):** Will the Commerce Department's Bureau of Industry and Security publish in the Federal Register, between Dec. 30, 2026 and June 30, 2027, a proposed rule or interim final rule implementing the chip security mechanism requirement of the Export Controls Modernization Act of 2026 (Section 4, "Chip Security")? Resolves by June 30, 2027. Settled by the Federal Register (federalregister.gov)<sup class="cite"><a href="#ref-39" title="Source 39">39</a></sup>.

<div class="dd-poll" data-q="41-20270630"></div>

</div>

<section class="references" markdown="1">

## References
{: #references}

<ol class="refs">
<li id="ref-1"><a href="https://www.post-gazette.com/business/economy/stock-markets-today-december-29-2026-V27NEM334B3E5T2WCBUPFT24R4/" rel="noopener">Stocks close lower on Wall Street as another pullback in big tech shares weighs on market</a> <span class="pub">— Associated Press (Alex Veiga), via Pittsburgh Post-Gazette, Dec. 29, 2026</span></li>
<li id="ref-2"><a href="https://www.alphavantage.co/documentation/" rel="noopener">Alpha Vantage GLOBAL_QUOTE (MU, NVDA) and DIGITAL_CURRENCY_DAILY (BTC/USD), Dec. 29, 2026</a> <span class="pub">— Alpha Vantage</span></li>
<li id="ref-3"><a href="https://home.treasury.gov/api/rates/daily_treasury_yield_curve/current.json" rel="noopener">Daily Treasury Par Yield Curve Rates, latest day (Dec. 29, 2026)</a> <span class="pub">— U.S. Department of the Treasury</span></li>
<li id="ref-4"><a href="https://site.financialmodelingprep.com/developer/docs" rel="noopener">FMP end-of-day data (S&P 500, Dow, Nasdaq, Treasury rates, Brent BZUSD, bitcoin BTCUSD), Dec. 28-29, 2026</a> <span class="pub">— Financial Modeling Prep</span></li>
<li id="ref-5"><a href="https://economics.td.com/domains/economics.td.com/documents/reports/bottom-line/tables/2026-12-24/upcoming.htm" rel="noopener">Upcoming economic releases, week of Dec. 28, 2026</a> <span class="pub">— TD Economics, Dec. 24, 2026</span></li>
<li id="ref-6"><a href="https://www.inquirer.com/news/nation-world/us-cuba-attack-un-security-council-emergency-meeting-waltz-guzman-russia-20261229.html" rel="noopener">Top U.S. and Cuban diplomats spar over airstrikes at emergency U.N. Security Council meeting</a> <span class="pub">— Associated Press (Jennifer Peltz, Didi Tang, Andrea Rodríguez), via The Philadelphia Inquirer, Dec. 29, 2026</span></li>
<li id="ref-7"><a href="https://spectrumlocalnews.com/us/snplus/international/2026/12/29/taiwan-rejects-trump-suggestions-it-is-part-of-china" rel="noopener">Taiwan pushes back against Trump's repeated suggestions the island is part of China</a> <span class="pub">— Associated Press, via Spectrum News, Dec. 29, 2026</span></li>
<li id="ref-8"><a href="https://www.euronews.com/2026/12/29/russia-planning-massive-attack-before-new-year-truce-zelenskyy-warns" rel="noopener">Russia planning massive attack before New Year truce, Zelenskyy warns</a> <span class="pub">— Euronews (Mathilde Augustin), Dec. 29, 2026</span></li>
<li id="ref-9"><a href="https://www.ksat.com/news/world/2026/12/29/social-media-ban-for-children-under-15-goes-into-effect-in-greece-on-new-years-day/" rel="noopener">Social media ban for children under 15 goes into effect in Greece on New Year's Day</a> <span class="pub">— Associated Press (Elena Becatoros, Theodora Tongas), via KSAT, Dec. 29, 2026</span></li>
<li id="ref-10"><a href="https://abcnews.com/Sports/wireStory/wembanyama-returns-ankle-injury-lead-spurs-past-grizzlies-139252508" rel="noopener">Wembanyama returns from ankle injury to lead Spurs past Grizzlies 123-104</a> <span class="pub">— Associated Press, via ABC News, Dec. 29, 2026</span></li>
<li id="ref-11"><a href="https://www.nasa.gov/blogs/commercialcrew/2026/12/29/nasas-boeing-starliner-1-spacecraft-fueling-begins/" rel="noopener">NASA's Boeing Starliner-1: Spacecraft Fueling Begins</a> <span class="pub">— NASA, Dec. 29, 2026</span></li>
<li id="ref-12"><a href="https://www.brightsurf.com/news/1WRD0WML/repurposed-cancer-drug-reduces-bleeding-and-anemia-in-patients-with-inherited-blood-vessel-disorder.html" rel="noopener">Repurposed cancer drug reduces bleeding and anemia in patients with inherited blood vessel disorder</a> <span class="pub">— Houston Methodist, via BrightSurf, Dec. 29, 2026 (study in The Lancet Haematology)</span></li>
<li id="ref-13"><a href="https://www.brightsurf.com/news/1EOM64QL/bird-migration-predicts-where-and-when-h5n1-outbreaks-are-more-likely-to-strike.html" rel="noopener">Bird migration predicts where and when H5N1 outbreaks are more likely to strike</a> <span class="pub">— ScholarCAST release (Lanzhou University and Lanzhou Veterinary Research Institute), via BrightSurf, Dec. 29, 2026 (study in Virologica Sinica)</span></li>
<li id="ref-14"><a href="{% post_url 2026-12-29-ten-times-the-frame-how-imax-makes-a-picture-fill-your-eyes %}">Daily Briefing: Tuesday, December 29, 2026</a> <span class="pub">— earlier post on this site (deep dive covering Monday, Dec. 28: ten times the frame, how IMAX makes a picture fill your eyes)</span></li>
<li id="ref-15"><a href="{% post_url 2026-12-26-live-from-soldier-field-how-a-football-game-is-squeezed %}">Daily Briefing: Saturday, December 26, 2026</a> <span class="pub">— earlier post on this site (deep dive covering Friday, Dec. 25: live from Soldier Field, how a live game is compressed and streamed)</span></li>
<li id="ref-16"><a href="https://aljazeera.com/economy/2026/12/28/singapore-charges-megaspeed-with-illegally-transferring-nvidia-chips" rel="noopener">Singapore charges Megaspeed with illegally transferring Nvidia chips</a> <span class="pub">— Al Jazeera (John Power), Dec. 28, 2026</span></li>
<li id="ref-17"><a href="https://www.wral.com/news/ap/c71d4-trump-says-he-won-t-sign-chips-export-control-bill-but-it-can-become-law-without-him/" rel="noopener">Trump says he won't sign chips export control bill but it will become law without him</a> <span class="pub">— Associated Press (Seung Min Kim, Will Weissert), via WRAL, Dec. 27, 2026 (updated Dec. 28)</span></li>
<li id="ref-18"><a href="https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/html/BILLS-119s6088enr.htm" rel="noopener">S. 6088, Export Controls Modernization Act of 2026 (enrolled bill)</a> <span class="pub">— U.S. Congress, via GovInfo, Dec. 2026</span></li>
<li id="ref-19"><a href="https://en.wikipedia.org/wiki/Optical_fiber" rel="noopener">Optical fiber</a> <span class="pub">— Wikipedia, accessed Dec. 30, 2026</span></li>
<li id="ref-20"><a href="https://iaps.ai/research/location-verification-for-ai-chips" rel="noopener">Location Verification for AI Chips</a> <span class="pub">— Institute for AI Policy and Strategy (Asher Brass), May 16, 2025</span></li>
<li id="ref-21"><a href="https://www.cs.bu.edu/fac/crovella/paper-archive/imc04-geolocation-full.pdf" rel="noopener">Constraint-Based Geolocation of Internet Hosts</a> <span class="pub">— Bamba Gueye, Artur Ziviani, Mark Crovella, Serge Fdida, Internet Measurement Conference, 2004</span></li>
<li id="ref-22"><a href="https://developer.nvidia.com/blog/confidential-computing-on-h100-gpus-for-secure-and-trustworthy-ai/" rel="noopener">Confidential Computing on NVIDIA H100 GPUs for Secure and Trustworthy AI</a> <span class="pub">— NVIDIA Technical Blog (Emily Apsey, Phil Rogers, Michael O'Connor, Rob Nertney), Aug. 3, 2023</span></li>
<li id="ref-23"><a href="https://s3.us-east-1.amazonaws.com/files.cnas.org/documents/CNAS-Report-Tech-Secure-Chips-Jan-24-finalb.pdf" rel="noopener">Secure, Governable Chips</a> <span class="pub">— Center for a New American Security (Onni Aarne, Tim Fist, Caleb Withers), Jan. 2024</span></li>
<li id="ref-24"><a href="https://spectrum.ieee.org/find-my-ai-chip" rel="noopener">The Race to Build a 'Find My' for AI Chips</a> <span class="pub">— IEEE Spectrum (Rina Diane Caballar), Nov. 9, 2026</span></li>
<li id="ref-25"><a href="https://en.wikipedia.org/wiki/Speed_of_light" rel="noopener">Speed of light</a> <span class="pub">— Wikipedia, accessed Dec. 30, 2026</span></li>
<li id="ref-26"><a href="https://images.nvidia.com/aem-dam/en-zz/Solutions/data-center/HCC-Whitepaper-v1.0.pdf" rel="noopener">Confidential Compute on NVIDIA Hopper H100 (whitepaper, v1.0)</a> <span class="pub">— NVIDIA, undated (Hopper generation)</span></li>
<li id="ref-27"><a href="https://arxiv.org/html/2611.13437v1" rel="noopener">5G CATS: 5G-Based Cryptographic Authorization Against Trafficking of Semiconductor Devices</a> <span class="pub">— arXiv preprint, Nov. 2026</span></li>
<li id="ref-28"><a href="https://static1.squarespace.com/static/64edf8e7f2b10d716b5ba0e1/t/6670467ebe2a477eb1554f40/1718634112482/Location%2BVerification%2Bfor%2BAI%2BChips.pdf" rel="noopener">Location Verification for AI Chips (full report)</a> <span class="pub">— Institute for AI Policy and Strategy (Asher Brass, Onni Aarne), 2024</span></li>
<li id="ref-29"><a href="https://developer.nvidia.com/blog/introducing-nvidia-fleet-intelligence-for-real-time-gpu-fleet-visibility-and-optimization/" rel="noopener">Introducing NVIDIA Fleet Intelligence for Real-Time GPU Fleet Visibility and Optimization</a> <span class="pub">— NVIDIA Technical Blog (Christian Shrauder, Gail Frederick), May 11, 2026</span></li>
<li id="ref-30"><a href="https://www.tomshardware.com/pc-components/gpus/nvidia-develops-software-based-tracking-for-ai-gpus-to-quash-smuggling-concerns-solution-devised-to-prevent-shipments-to-nations-with-export-controls-in-place" rel="noopener">Nvidia develops software-based tracking for AI GPUs to quash smuggling concerns</a> <span class="pub">— Tom's Hardware (Anton Shilov), Dec. 10, 2025</span></li>
<li id="ref-31"><a href="https://blogs.nvidia.com/blog/optional-data-center-fleet-management-software" rel="noopener">Opt-In NVIDIA Software Enables Data Center Fleet Management</a> <span class="pub">— NVIDIA Newsroom, Dec. 10, 2025</span></li>
<li id="ref-32"><a href="https://www.orfonline.org/research/closing-loopholes-how-the-us-congress-is-expanding-chip-export-controls" rel="noopener">Closing Loopholes: How the US Congress Is Expanding Chip Export Controls</a> <span class="pub">— Observer Research Foundation (Jeffrey D. Bean), Dec. 26, 2026</span></li>
<li id="ref-33"><a href="https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/q3fy27pr.htm" rel="noopener">NVIDIA Announces Financial Results for Third Quarter Fiscal 2027 (Form 8-K, Exhibit 99.1)</a> <span class="pub">— NVIDIA via SEC, Nov. 17, 2026</span></li>
<li id="ref-34"><a href="https://www.sec.gov/Archives/edgar/data/1045810/000104581026000073/q2fy27pr.htm" rel="noopener">NVIDIA Announces Financial Results for Second Quarter Fiscal 2027 (Form 8-K, Exhibit 99.1)</a> <span class="pub">— NVIDIA via SEC, Aug. 26, 2026</span></li>
<li id="ref-35"><a href="https://www.sec.gov/Archives/edgar/data/1045810/000104581026000082/nvda-20261111.htm" rel="noopener">NVIDIA Form 8-K, Item 5.02 (CEO resignation and interim CEO), Nov. 12, 2026</a> <span class="pub">— NVIDIA via SEC</span></li>
<li id="ref-36"><a href="https://www.sec.gov/Archives/edgar/data/1045810/000104581026000100/nvda-20261207.htm" rel="noopener">NVIDIA Form 8-K, Item 5.02 (executive compensation changes), Dec. 9, 2026</a> <span class="pub">— NVIDIA via SEC</span></li>
<li id="ref-37"><a href="https://www.sec.gov/Archives/edgar/data/1045810/000104581026000090/nvda-20261122.htm" rel="noopener">NVIDIA Form 8-K, Item 5.02 (CEO reinstatement), Nov. 23, 2026</a> <span class="pub">— NVIDIA via SEC</span></li>
<li id="ref-38"><a href="https://www.steptoe.com/en/news-publications/international-compliance-blog/congress-passes-sweeping-export-controls-package-with-key-details-to-follow-in-bis-rulemaking.html" rel="noopener">Congress Passes Sweeping Export Controls Package with Key Details to Follow in BIS Rulemaking</a> <span class="pub">— Steptoe (Philip Capers, Jack R. Hayes, Evan T. Abrams), Dec. 23, 2026</span></li>
<li id="ref-39"><a href="https://www.federalregister.gov/agencies/industry-and-security-bureau" rel="noopener">Federal Register: documents from the Industry and Security Bureau</a> <span class="pub">— Federal Register</span></li>
<li id="ref-40"><a href="https://finance.yahoo.com/markets/world-indices/articles/major-us-stock-indexes-fared-213323473.html" rel="noopener">How major US stock indexes fared Tuesday 12/29/2026</a> <span class="pub">— Associated Press, via Yahoo Finance, Dec. 29, 2026</span></li>
<li id="ref-41"><a href="https://www.thestar.com.my/news/world/2026/12/29/crude-futures-settle-lower" rel="noopener">Crude futures settle lower</a> <span class="pub">— Xinhua, via The Star (Malaysia), Dec. 29, 2026 (Monday's settlements)</span></li>
</ol>

<details class="dd-collapse dd-notes" markdown="1">
<summary>Notes on the data</summary>


- **Markets table:** Tuesday, Dec. 29 closes versus Monday, Dec. 28; changes are my own arithmetic from consecutive closes. Index closes are FMP end-of-day data and match the closes and point changes in AP's index table<sup class="cite"><a href="#ref-4" title="Source 4">4</a>,<a href="#ref-40" title="Source 40">40</a></sup>. Treasury yields are from the Treasury's daily par yield curve for Dec. 29 and match FMP, which also supplied Monday's values (5.04% and 4.85%)<sup class="cite"><a href="#ref-3" title="Source 3">3</a>,<a href="#ref-4" title="Source 4">4</a></sup>; AP reported the 10-year at 5.06% late in the day<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>. Brent is FMP's BZUSD value, which matches the $89.37 in AP's story; Monday's $90.15 settlement is FMP's value and Xinhua's<sup class="cite"><a href="#ref-4" title="Source 4">4</a>,<a href="#ref-1" title="Source 1">1</a>,<a href="#ref-41" title="Source 41">41</a></sup>. Bitcoin is FMP's daily value for Tuesday, Dec. 29 (UTC days) versus Monday's $48,985.18, cross-checked with Alpha Vantage, whose Dec. 29 close was $48,029.25, within 0.01% of FMP<sup class="cite"><a href="#ref-4" title="Source 4">4</a>,<a href="#ref-2" title="Source 2">2</a></sup>. Micron's and Nvidia's moves are confirmed by Alpha Vantage quotes: Micron $712.35, down 4.54%; Nvidia $140.11, down 1.23%<sup class="cite"><a href="#ref-2" title="Source 2">2</a></sup>.
- **Fed minutes and claims times:** TD Economics' calendar gives 2 p.m. ET for the minutes and 8:30 a.m. ET for jobless claims<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup>.
- **HHT trial:** the 69% fall in intravenous iron is the change in the midpoint requirement against the 12-week period before treatment<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>.
- **Deep dive, distance bound:** 299,792 km/s ≈ 300 km per ms in a vacuum; 200,000 km/s = 200 km per ms in fiber, so 1 ms of round trip covers at most 100 km of distance in fiber (200 ÷ 2)<sup class="cite"><a href="#ref-25" title="Source 25">25</a>,<a href="#ref-19" title="Source 19">19</a></sup>. Worked example: (3.0 − 1.0) ÷ 2 × 300 = 300 km; at fiber speed, × 200 = 200 km. Relay case: 2 × 3,000 ÷ 300 + 1 = 21 ms; 2 × 3,000 ÷ 200 + 1 = 31 ms. Second landmark: (4.0 − 1.0) ÷ 2 × 300 = 450 km; third: (3.4 − 1.0) ÷ 2 × 300 = 360 km. 93 miles × 1.609 = 150 km. 1 ÷ 1.52 = 0.66, about 34-35% slower. Spare time: 2 ms × 100 km per ms = 200 km. The 1 ms processing time, distances and reply times are round-number illustrations.
- **Deep dive, dates:** the law takes effect Jan. 1, 2027, per AP<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>; 270 days after Jan. 1, 2027 is Sept. 28, 2027, and one year is Jan. 1, 2028.
- **Deep dive, messenger analogy:** 10 km an hour for 6 minutes is 1 km of travel, half of it each way, so 500 meters.
- **The quarter:** Nvidia's fiscal third quarter ended Oct. 25, 2026; comparisons are with the same quarter a year earlier, and the guidance comparison is with the outlook in the second-quarter release of Aug. 26, 2026<sup class="cite"><a href="#ref-33" title="Source 33">33</a>,<a href="#ref-34" title="Source 34">34</a></sup>. Earnings per share are GAAP diluted.
- **Diagrams:** both are round-number illustrations; the circle drawing is simplified and not to a real map.
- **General background (not tied to a cited page):** what a ping is; that light travels more slowly in glass than in a vacuum; what signing and public and private keys are; what fuses on a chip are; what "great-circle" distance means; what a median is; what AUC means; that firmware is a chip's built-in software.
- **Spaced repetition:** summaries of earlier deep dives, with figures as those briefings reported them<sup class="cite"><a href="#ref-14" title="Source 14">14</a>,<a href="#ref-15" title="Source 15">15</a></sup>.
- **Connectors used:** FMP (indexes, Treasury rates, Brent, bitcoin) and Alpha Vantage (bitcoin, Micron, Nvidia); Nvidia's filings were read directly from www.sec.gov and Treasury data from its own site.

</details>

</section>

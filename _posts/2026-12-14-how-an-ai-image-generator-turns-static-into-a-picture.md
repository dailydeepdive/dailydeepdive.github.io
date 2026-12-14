---
title: "How an AI image generator turns static into a picture"
date: 2026-12-14 07:00:00 -0500
covering: "the weekend, Dec. 12-13"
summary: "Explosions at a Serbian explosives factory killed at least 13 people, President Donald Trump signed a stopgap bill funding most of the government through March 19, right-wing protesters blocked a Tel Aviv highway, and on Monday morning S&P 500 futures were up 0.7% before the open. When diving deep, learn about how image generators such as Adobe's Firefly make a picture by starting from pure random static and cleaning it up step by step, steered by the words of a prompt."
description: "Explosions at a Serbian explosives factory killed at least 13 people, President Donald Trump signed a stopgap bill funding most of the government through March 19, right-wing protesters blocked a Tel Aviv highway, and on Monday morning S&P 500 futures were up 0.7% before the open. When diving deep, learn about how image generators such as Adobe's Firefly make a picture by starting from pure random static and cleaning it up step by step, steered by the words of a prompt."
field: "computer science / generative AI (diffusion image models)"
deep_minutes: 11
snorkel_minutes: 3
sections:
  - { label: "Markets", id: markets }
  - { label: "Politics and world", id: politics-and-world }
  - { label: "Quick hits", id: quick-hits }
  - { label: "Spaced repetition", id: spaced-repetition }
  - { label: "Deep dive", id: deep-dive, deep: true }
  - { label: "References", id: references }
---

## Markets: S&P 500 futures and Brent crude rise before Monday's open
{: #markets}

*Closes from Friday, Dec. 11, the last trading day before the weekend; changes are versus Thursday's close.*

<div class="table-wrap" markdown="1">

| Measure | Close | Change on the day |
| --- | --- | --- |
| S&P 500 | 7,066.17 | +19.60 (+0.28%) |
| Dow Jones | 48,993.88 | -154.71 (-0.31%) |
| Nasdaq Composite | 23,587.96 | +253.62 (+1.09%) |
| 10-year Treasury yield | 4.88% | -0.05 pt |
| 2-year Treasury yield | 4.74% | -0.04 pt |
| Bitcoin | $46,927.57 | +$27.48 (+0.06%) |

</div>

- **Friday in one line (covered in Saturday's briefing):** the S&P 500 rose 0.3% and the Nasdaq 1.1%, while the Dow slipped 0.3%, per AP and FMP data<sup class="cite"><a href="#ref-2" title="Source 2">2</a>,<a href="#ref-1" title="Source 1">1</a></sup>.
- **Weekend news: bitcoin edges up.** Bitcoin ended Sunday at $47,580.05, up 1.4% from Friday's $46,927.57 (my own arithmetic from FMP daily data)<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>.
- **Futures before the open (Monday morning):** at 4:20 a.m. ET, E-mini S&P 500 futures traded at 7,115.50, up 0.66% from the previous close of 7,068.75, and at 4:30 a.m. Brent crude was at $85.51 a barrel, up 0.87% from Friday's $84.77, per FMP quotes<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>. In Asia on Monday, Japan's Nikkei rose about 2%, per HDFC Sky and FMP data; HDFC Sky said Brent fell 7.5% last week and named upcoming earnings from Oracle and Micron<sup class="cite"><a href="#ref-4" title="Source 4">4</a>,<a href="#ref-1" title="Source 1">1</a></sup>.
- **Rates and central banks:** the 10-year Treasury yield ended Friday at 4.88% and the 2-year at 4.74%, down 0.05 and 0.04 percentage point from Thursday, per Treasury data<sup class="cite"><a href="#ref-3" title="Source 3">3</a>,<a href="#ref-1" title="Source 1">1</a></sup>.
- **Ahead:** the Bureau of Labor Statistics releases the November producer price index on Tuesday, Dec. 15, and November import and export prices on Thursday, Dec. 17, each at 8:30 a.m. ET<sup class="cite"><a href="#ref-5" title="Source 5">5</a></sup>.

## Politics and world: facts only
{: #politics-and-world}

- **Serbia:** Explosions early Saturday destroyed the Prva Iskra explosives factory in Baric, about 29 kilometers (18 miles) from Belgrade, killing at least 11 people and injuring more than 1,700, AP reported; the town was ordered evacuated, and officials said the cause was not yet known and that sabotage was not being ruled out<sup class="cite"><a href="#ref-6" title="Source 6">6</a></sup>. On Sunday the toll rose to at least 13 dead after two more bodies were found, and special prosecutors for organized crime joined the investigation, Al Jazeera reported<sup class="cite"><a href="#ref-7" title="Source 7">7</a></sup>.
- **U.S. government funding:** President Donald Trump signed the stopgap funding bill on Saturday, TIME reported, funding most federal agencies through March 19, 2027, with full-year funding for the Department of Veterans Affairs, military construction and the legislative branch<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>. The Senate had passed it 82-14 late Friday night<sup class="cite"><a href="#ref-8" title="Source 8">8</a></sup>.
- **Israel:** Hundreds of right-wing protesters blocked Tel Aviv's Ayalon Highway for about five hours on Saturday night, and police used water cannons and stun grenades, the Times of Israel reported; former Prime Minister Benjamin Netanyahu told supporters to "rise up and make your voices heard"<sup class="cite"><a href="#ref-9" title="Source 9">9</a></sup>. A counter-rally at Hostages Square drew several thousand supporters of the new government led by Gadi Eisenkot, per the same report<sup class="cite"><a href="#ref-9" title="Source 9">9</a></sup>.

## Quick hits
{: #quick-hits}

- *(Dec. 13)* **Two NFL finishes, one on the last play.** Wil Lutz kicked a 39-yard field goal on the final play to give the Denver Broncos a 24-22 win over the New York Jets, after the Jets had taken a 22-21 lead with 37 seconds left, the Denver Gazette reported<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>. In Philadelphia, Anthony Richardson threw three touchdown passes as the Indianapolis Colts beat the Eagles 27-0, the Eagles' first shutout since Dec. 31, 2017, AP reported<sup class="cite"><a href="#ref-11" title="Source 11">11</a></sup>. Why it matters: at 10-3, Denver now leads the AFC West by one game over Kansas City, which lost 23-20 at Cincinnati<sup class="cite"><a href="#ref-10" title="Source 10">10</a></sup>.
- *(Dec. 12)* **How plants build the machine that splits water.** Photosystem II is the protein complex in plants, algae and cyanobacteria that splits water, using a cluster of manganese, oxygen and calcium atoms, and it is assembled step by step, both when it is first built and when damaged copies are repaired, a team from German universities and Max Planck institutes writes in Nature Communications<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. Using cryo-electron microscopy (freezing molecules and imaging them with electrons), they solved the structures of two late-stage assembly intermediates from a heat-loving cyanobacterium (a bacterium that photosynthesizes), one bound to a little-studied helper protein, Psb32<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. Why it matters: the authors say the Psb32 complex may be the final assembly step before the water-splitting cluster is installed and switched on, which helps explain how the catalytic side is prepared<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>. The structures are snapshots, and Psb32's role is described as proposed<sup class="cite"><a href="#ref-12" title="Source 12">12</a></sup>.

## Spaced repetition
{: #spaced-repetition}

<details class="dd-collapse" markdown="1">
<summary>Review two earlier deep dives (tap to open)</summary>


*No deep dive ran for Saturday, Dec. 12, so "one day ago" uses the nearest earlier one, Friday, Dec. 11.*

### One day ago: How a fish finder sees through dark water (Johnson Outdoors)

*Deep dive covering Friday, Dec. 11, 2026, in the Saturday, Dec. 12 briefing*<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>

**What was covered.** On Oct. 6, 2026, Johnson Outdoors folded its Humminbird fish-finder brand into Minn Kota and said a Minn Kota Live Sonar product is set to launch in 2027<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. On Dec. 11 it reported fiscal 2026 sales of $629.0 million, up 6%, with Fishing about 78% of the total<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. B.A.S.S. (the Bass Anglers Sportsman Society, which runs the Bassmaster tournaments) is keeping its 50/50 format, banning live sonar in about half of its Elite Series events, in 2027<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.

**How it works.** Picture a hiker in a pitch-dark canyon who maps it by shouting and timing echoes<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.

1. **Shout and listen.** Sound travels about 1,500 meters per second in seawater, more than four times faster than in air; the transducer sends a pulse, and distance is speed times echo time divided by two<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.
2. **Air shouts back.** Fish show up mainly because the air in their swim bladders (gas-filled sacs) reflects sound strongly<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.
3. **High or deep voice.** Fish finders use roughly 20 to 200 kHz (kilohertz, thousands of vibrations per second); low frequencies reach deeper, high ones give narrower beams and more detail; CHIRP (compressed high-intensity radiated pulse) sonar sweeps each pulse across a range of frequencies<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.
4. **Thin slices.** Imaging sonar sends thin fan-shaped beams and builds a picture as the boat moves, showing where the boat has been<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.
5. **Live sonar.** Forward-facing sonar uses a phased array, many small elements fired with tiny timing differences, to steer beams and show fish and lures ahead in real time<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.

**Why it matters.** In the worked example, a fish 6 meters down returned an echo in 8 milliseconds and a 15-meter bottom in 20, allowing up to about 50 pings a second<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>. A Maryland Department of Natural Resources study of pro anglers found live sonar raised catch rates but not average fish size, and both B.A.S.S. and Major League Fishing restrict it<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.

**Test yourself**

1. *Why do fish show up on sonar at all?* The air in their swim bladders reflects sound strongly, because water to air is a big change in material<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.
2. *Why can't one frequency do everything?* Low frequencies reach deeper but blur detail; high frequencies show more detail but fade sooner<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.
3. *How does live sonar steer its beam without moving?* A phased array fires many small elements at slightly different moments so the waves add up in one direction<sup class="cite"><a href="#ref-13" title="Source 13">13</a></sup>.

### Three days ago: How a flock of small satellites photographs nearly all of Earth's land every day (Planet Labs)

*Deep dive covering Thursday, Dec. 10, 2026, in the Friday, Dec. 11 briefing*<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>

**What was covered.** Planet Labs builds and runs its own imaging satellites and sells what they see<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. Its small SuperDoves photograph nearly all of Earth's land almost every day, and on Oct. 30, 2026 its Pelican-12 satellite took its first released image from about 589 km (kilometers) up<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. On Dec. 10, Planet reported quarterly revenue of $107.1 million, up 32%, and a €450 million European defense contract<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.

**How it works.** Picture mowing a huge lawn that slowly slides sideways under the mowers<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.

1. **Falling around the planet.** At 525 km, a satellite falls around Earth at about 7.6 km per second, one lap in about 95 minutes<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
2. **Same time of day.** A sun-synchronous orbit passes each spot at the same local time, so lighting looks the same on every visit<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
3. **Pixels and telescopes.** Each SuperDove pixel covers about 3 meters; finer detail needs a wider telescope or a lower orbit<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
4. **The flock.** Earth turns about 24 degrees per lap, so one satellite's stripes land about 2,640 km apart at the equator; many spread-out satellites fill the gaps<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
5. **Emptying the bag.** Pictures must be radioed to ground stations while one is in view; Planet is testing AI (artificial intelligence) in orbit and relays through SES (a satellite communications company) to deliver faster<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.

**Why it matters.** SuperDoves are a wide net; Pelicans are a zoom lens pointed at chosen targets, at 50 cm (centimeters) now and 30 cm once Pelican-12 is lowered<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>. In the worked example, one 32.5-by-19.6-km scene held about 70.8 million pixels in 8 colors, about 9.1 gigabits, taking about 45 seconds to download at 200 megabits per second<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.

**Test yourself**

1. *Why does a satellite in a sun-synchronous orbit help a camera?* It passes each place at the same local time, so changing shadows are not mistaken for changes on the ground<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
2. *Why does one satellite leave gaps?* Earth turns about 24 degrees during each 95-minute lap, so its 32.5-km stripes land about 2,640 km apart at the equator<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.
3. *How will Pelican-12 get sharper pictures?* By being lowered to its operating altitude, where it is designed for 30-cm detail<sup class="cite"><a href="#ref-14" title="Source 14">14</a></sup>.


</details>

## Deep dive: How an AI image generator turns static into a picture
{: #deep-dive .deep-dive-head}

<div class="dd-nav-slot"></div>

<details class="dd-collapse dd-snorkel" id="snorkel" markdown="1">
<summary>Short on time? Snorkel: the 3-minute version (tap to open)</summary>

*Every fact here comes from the deep dive below and its sources.*

On Dec. 9, 2026, two companies that turn typed words into pictures both had news on the same day. Midjourney released V9, its newest image model, which shows a live preview of the picture while you are still typing your prompt and can enlarge results to 4K, roughly 4,000 pixels across, instead of 2K. Adobe also reported its yearly results that day, and Adobe says its own image generator, Firefly, works in a way called diffusion. The word sounds technical, but the idea behind it is surprisingly easy to picture.

Imagine an art restorer who is so well practiced that you can hand her a canvas covered in nothing but dirt, and she will still "uncover" a convincing painting that was never there. A diffusion model works a lot like her. It does not paint on a blank canvas, and it does not look up pictures it has stored somewhere. It starts from pure random static, like the snow on an old TV screen, and cleans it up a little at a time until a picture appears.

To see how it learns that skill, start with what a digital picture really is: a grid of tiny squares called pixels, where each square is stored as numbers for how much red, green and blue light it holds. Noise just means adding a random bit to those numbers. A little noise makes a photo grainy, but a lot of it turns the photo into static. Ruining a picture this way is easy, because it takes no learning at all, and the computer always knows exactly what noise it added. The 2020 research paper that showed this approach could make high-quality pictures used 1,000 small steps of dirtying, and by the last step nothing of the original picture was left.

That is the clever part, because the computer can dirty clean pictures on purpose and then use them as practice. It shows a neural network, which is a huge formula with lots of adjustable dials, a noisy picture and asks it to guess which noise was added. Since the computer put the noise there itself, it can check every guess and turn the dials so the next guess is a bit better. To get good at guessing the dirt, the network has to pick up what clean pictures tend to look like, such as smooth skies, two eyes on a face and sharp edges, even though nobody programs those rules in. Think of it as the restorer's apprenticeship.

Making a new picture is that same skill run backward. The model starts with pure static, guesses what noise is hiding in it, removes a small part of that guess, and repeats this many times. Because the starting static is random, every run gives a different picture. The model is not retrieving a stored image; it keeps asking, again and again, what a cleaner version would look like.

So how do your words come in? Your prompt gets turned into numbers and fed into the cleanup at every single step, a bit like a client standing at the restorer's shoulder saying "more like a barn." There is also a trick, called guidance, that makes such instructions count for more, and pushing harder with it raises picture quality but makes the results less varied.

As for Adobe, the company says Firefly was trained on licensed content such as Adobe Stock, whose contributors Adobe pays, plus public-domain content, and it sells image generation inside its apps and subscriptions.

This matters because a new way of making pictures, going from static to image, now sits inside Adobe's creative apps. It also matters where the pictures a model learned from came from, since that training data shapes both what the model can draw and the legal questions around it.

</details>



On Dec. 9, 2026, two companies that make pictures from typed words had news on the same day. Midjourney released V9, its newest image model, which shows a live preview of the picture while the prompt is still being typed and can enlarge results to 4K (roughly 4,000 pixels across) instead of 2K<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>. The same day, Adobe reported its fiscal 2026 results: revenue from its AI-first products more than tripled to over $450 million, while it told investors to expect subscription revenue from its creative tools to be roughly flat in fiscal 2027<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. Adobe's own image generator, Firefly, is a diffusion model, Adobe says<sup class="cite"><a href="#ref-17" title="Source 17">17</a></sup>. Such a model does not paint on a blank canvas or look up stored pictures. It starts from pure random static and cleans it up, a little at a time, until a picture appears.

### The short version

A digital picture is a grid of numbers. Sprinkling random noise on those numbers, step after step, ruins any picture until only static is left; the 2020 paper that showed this approach could make high-quality pictures used 1,000 such steps<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. A neural network is then trained to look at a noisy picture and guess which noise was added<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. Run that skill in reverse, starting from pure static and removing a little guessed noise at each step, and a new picture emerges<sup class="cite"><a href="#ref-20" title="Source 20">20</a>,<a href="#ref-23" title="Source 23">23</a></sup>. The words of a prompt steer every cleanup step<sup class="cite"><a href="#ref-21" title="Source 21">21</a>,<a href="#ref-22" title="Source 22">22</a></sup>, and modern systems save work by cleaning up a small compressed sketch of the picture rather than every pixel<sup class="cite"><a href="#ref-21" title="Source 21">21</a>,<a href="#ref-23" title="Source 23">23</a></sup>.

### Key terms

<div class="table-wrap" markdown="1">

| Term | Plain meaning |
| --- | --- |
| Noise | Random speckle added to a picture's numbers, like the static on an old TV screen. |
| Diffusion model | An image generator that learns to remove noise, then makes new pictures by cleaning up pure static step by step<sup class="cite"><a href="#ref-20" title="Source 20">20</a>,<a href="#ref-23" title="Source 23">23</a></sup>. |
| Neural network | A very large formula with millions or billions of adjustable settings, tuned by practice on examples until its guesses come out right. |
| Denoising step | One pass in which the network guesses the noise in the current picture and a little of it is removed<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. |
| Guidance | A way of making extra information, such as a prompt, count for more, by comparing the network's guesses with and without it<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>. |
| Latent space | A small, compressed sketch of a picture that a separate network can expand back into full size<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. |
| Training data | The collection of pictures a model practices on; Firefly's is licensed and public-domain content, Adobe says<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. |

</div>

### How it works

Here is the picture to carry through: an art restorer. Imagine one so practiced that you can hand her a canvas covered in nothing but dirt and she will still "uncover" a convincing painting that was never there. That, in spirit, is what a diffusion model does.

**First, what she works on.** A digital photo is a grid of tiny squares called pixels, and each pixel is stored as numbers: how much red, green and blue light it holds. A 512-by-512 picture has 262,144 pixels, each with three color numbers (my own arithmetic). Noise means adding a random amount, some up and some down, to every one of those numbers. A little noise makes a photo grainy; a lot makes it static. Noise is the restorer's dirt.

**1. Ruining a picture is easy (the forward process).** The 2020 paper by Jonathan Ho, Ajay Jain and Pieter Abbeel, which showed that diffusion models could make high-quality pictures, describes a process that gradually adds noise to an image following a fixed schedule<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. They used 1,000 steps, each adding a small, set amount<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. By the last step nothing of the original is left, only pure static<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. This direction needs no intelligence at all, and the computer always knows exactly which dirt it added: the training studio dirtying clean paintings on purpose.

**2. Learning to see the dirt (training the network).** Here is the clever part. Take a large collection of real pictures. For each one, pick a random step between light and heavy, add the right amount of noise, and show the noisy picture to a neural network along with how noisy it is. The network's only job is to guess the noise that was added<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. Because the computer added the noise itself, it can grade every guess exactly and nudge the network's settings to make the next guess a little better. A neural network is a huge formula with an enormous number of adjustable dials, and training means turning those dials, over and over, so the guesses improve. To guess the dirt well, the network has to absorb what clean pictures tend to look like: smooth skies, two eyes on a face, sharp edges. Nobody programs those rules in. This is the restorer's apprenticeship.

**3. Running it backward (generating from static).** To make a new picture, the model starts from pure static, with no photo underneath at all<sup class="cite"><a href="#ref-20" title="Source 20">20</a>,<a href="#ref-23" title="Source 23">23</a></sup>. The network looks at the static and guesses what noise is "in" it. The system removes a small part of that guess, producing something slightly less random, and repeats. In the 2020 paper, generating one picture took the same 1,000 steps, each one a full pass through the network<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. Because the starting static is random, every run produces a different picture. The model is not retrieving a stored image; it keeps asking what a cleaner version would look like. This is the restorer scraping a canvas of pure dirt, one thin layer at a time.


<figure class="diagram"><img src="/assets/diagrams/2026-12-14-noise-and-back.svg" alt="Diagram: a simple picture of a house becomes static over several noise steps (top row), and a trained model turns fresh static into a different new picture of a house (bottom row), with the prompt steering each cleanup step" loading="lazy"><figcaption>Figure: The two directions, simplified (an illustration, not real model output). Adding noise step by step needs no learning; the trained network runs the other way, from static to a picture, with the prompt steering each step. Process from<sup class="cite"><a href="#ref-20" title="Source 20">20</a>,<a href="#ref-22" title="Source 22">22</a>,<a href="#ref-23" title="Source 23">23</a></sup>.</figcaption></figure>


**4. Words as the client's instructions (steering with a prompt).** A model that only removes noise would produce some random plausible picture. To get "a red barn in snow," the prompt is turned into numbers and fed into the denoising network at every step. The 2021-22 latent diffusion paper from Robin Rombach and colleagues did this with added layers that let the picture-cleaning network look at the prompt's numbers as it works<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. A second trick, called classifier-free guidance, makes such instructions count for more. Jonathan Ho and Tim Salimans trained one network to work both with and without the extra information (an image category, in their tests), then combined the two guesses at each step<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>. Leaning further toward the guess that used the information trades variety for picture quality, they found<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>. For the restorer, it is a client at her shoulder repeating "more like a barn."

**5. Working on a small sketch (latent space).** Cleaning up every pixel of a large picture a thousand times is expensive: Rombach's team noted that training the strongest pixel-based models often took hundreds of days of graphics-chip time<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. Their fix was to do the whole noise-and-cleanup routine on a compressed sketch of the picture made by a separate network called an autoencoder, which shrinks the picture and can expand it back to full size<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. Shrinking each side by a factor of 4 to 16 struck a good balance between speed and picture quality, they found<sup class="cite"><a href="#ref-21" title="Source 21">21</a></sup>. At a factor of 8, a 512-by-512 picture becomes a 64-by-64 grid, 64 times fewer positions to clean at each step (my own arithmetic). Latent diffusion, beginning with Stable Diffusion, greatly reduced the cost, IBM explains<sup class="cite"><a href="#ref-23" title="Source 23">23</a></sup>: the restorer works on a postcard-sized study, and an assistant paints it up to full size.

### Step by step: one pixel, one noise level

A worked illustration with round numbers, using a single pixel instead of a whole picture. Brightness runs from -1 (black) to +1 (white). The values and the network's guess are made up; the mixing rule, part signal and part noise, follows the 2020 paper<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>; the arithmetic is my own.

1. **The clean pixel.** A bright patch of sky has brightness 0.80.
2. **Add noise at the halfway mark.** At this step the picture is half signal and half noise by power, so each part is multiplied by the square root of 0.5, about 0.7071. The random noise drawn is -1.20. Noisy value: 0.7071 × 0.80 + 0.7071 × (-1.20) = 0.5657 - 0.8485 = -0.2828, about -0.283. The bright pixel now looks dark gray.
3. **The network guesses the noise.** Shown -0.283 and told "halfway," the network guesses the noise was -1.10, close but not perfect.
4. **Work back to a clean estimate.** Remove the guessed noise and undo the shrinking: (-0.283 + 0.707 × 1.10) ÷ 0.707 = (-0.283 + 0.778) ÷ 0.707 = 0.700.
5. **Grade the guess.** The true brightness was 0.80, so the estimate is 0.10 too dark, because the noise guess was off by 0.10. Training scores the miss as the squared error, 0.10 × 0.10 = 0.01, and turns the network's dials to shrink it next time.
6. **When generating, take small steps.** When making a new picture there is no true answer to check, so the system moves only part of the way toward its estimate and asks again at the next noise level, until the noise is gone. In the 2020 paper that loop ran 1,000 times<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.


<figure class="diagram"><img src="/assets/diagrams/2026-12-14-one-pixel-steps.svg" alt="Step diagram of the worked example: a clean pixel at 0.80; noise of -1.20 mixed in at the halfway mark gives -0.283; the network guesses noise of -1.10; the clean estimate is 0.700; the miss is 0.10 and the squared error 0.01" loading="lazy"><figcaption>Figure: The worked example, one pixel at a time (an illustration; values and guess are made up; the arithmetic is my own). Mixing rule from<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.</figcaption></figure>


### Where it shows up today

**Inside Adobe's creative apps.** Firefly is what Adobe calls its AI creative studio<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>, and in March 2026 Adobe said it offered more than 30 models there, its own Firefly Image Model 5 alongside models from Google, OpenAI, Runway and Kling<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>. In a Nov. 10, 2026 announcement, Adobe added editing tools such as Edit Object, Relight and Retouch and listed recently added partner models, including Nano Banana 2.1 and two versions of GPT Image 2.6<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>.

**Midjourney's new model.** Midjourney released V9 on Dec. 9, 2026, with a live preview that shows images while the prompt is being typed and an enlarging tool raised from 2K to 4K (roughly 4,000 pixels across), ASCII.jp reported<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup>.

**Billions of pictures, and personal styles.** Adobe said in April 2025 that more than 22 billion assets had been generated with Firefly<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>. In March 2026 it put custom models into public beta: a user can turn a set of their own images into a reusable model of their creative style, private by default<sup class="cite"><a href="#ref-24" title="Source 24">24</a></sup>.

### What's changing now

**Editing pieces, not just making pictures.** In November 2026 Adobe added tools to edit objects, text and lighting within an image<sup class="cite"><a href="#ref-16" title="Source 16">16</a></sup>. When it introduced Firefly Image Model 5 in October 2025, Adobe said the model worked natively at up to 4 megapixels (about 4 million pixels), up from 1 megapixel before, and could treat objects in a picture as separate layers to move or change with a prompt, TechCrunch reported<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>.

**Faster loops.** The 2020 recipe needed 1,000 network passes per picture<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>. Our read: if Midjourney uses a similar step-by-step cleanup, a preview that updates as someone types<sup class="cite"><a href="#ref-26" title="Source 26">26</a></sup> suggests the number of passes, or the cost of each, has come down a long way.

**Labels on AI pictures.** Since Aug. 2, 2026, the EU's AI Act has required providers of generative AI to mark outputs in a machine-readable, detectable format, with systems already on the market given until Dec. 2, 2026, the law firm Goodwin wrote<sup class="cite"><a href="#ref-27" title="Source 27">27</a></sup>. Adobe says it automatically applies Content Credentials, a kind of digital nutrition label recording how a file was made, to certain exports made with Firefly<sup class="cite"><a href="#ref-19" title="Source 19">19</a></sup>.

### What limits it

**Many passes cost computing power.** Each picture takes many trips through a large network, and training is costly<sup class="cite"><a href="#ref-20" title="Source 20">20</a>,<a href="#ref-21" title="Source 21">21</a></sup>; the compressed sketch cut that cost but did not remove it<sup class="cite"><a href="#ref-21" title="Source 21">21</a>,<a href="#ref-23" title="Source 23">23</a></sup>.

**It learns only from what it has seen.** The network learns what pictures look like only from its training data, so what it draws well depends on what it practiced on. Adobe says Firefly was trained on licensed content such as Adobe Stock, used under a license agreement with contributors whom Adobe pays, plus public-domain content whose copyright has expired<sup class="cite"><a href="#ref-18" title="Source 18">18</a></sup>. Other makers have been sued over training: a copyright suit by Disney and other studios against Midjourney was still pending in federal court in California as of March 2026, per Norton Rose Fulbright<sup class="cite"><a href="#ref-29" title="Source 29">29</a></sup>. Our read: limiting training to licensed pictures may trade some breadth for a model Adobe can offer as safer for commercial work.

**Guidance is a balance.** Pushing harder with guidance raises picture quality but reduces variety<sup class="cite"><a href="#ref-22" title="Source 22">22</a></sup>.

### The quarter in brief

**Its role in this story:** Adobe builds its own diffusion image models, Firefly, trained on licensed and public-domain pictures, and sells image generation inside its apps and subscriptions, while also offering other companies' models through Firefly<sup class="cite"><a href="#ref-17" title="Source 17">17</a>,<a href="#ref-18" title="Source 18">18</a>,<a href="#ref-16" title="Source 16">16</a></sup>. Our read: its creative tools may be where outside AI image generators compete most directly with it.

In its fiscal fourth quarter (ended Nov. 27, 2026), Adobe's revenue rose 11% from a year earlier to a record $6.87 billion; subscription revenue for Creativity, its creative tools, rose 6% to $3.01 billion<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. For fiscal 2026, revenue rose 12% to $26.64 billion, and AI-first revenue, from AI-native offerings, more than tripled to over $450 million<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>. Its first outlook for fiscal 2027 calls for revenue of $27.90 billion to $28.10 billion, including about $520 million from an extra week, with Creativity subscription revenue relatively flat<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

### Why it matters

- **A new way to make pictures.** Generation by cleanup, from static to image, now sits inside Adobe's creative apps<sup class="cite"><a href="#ref-16" title="Source 16">16</a>,<a href="#ref-17" title="Source 17">17</a></sup>.
- **Where the pictures come from matters.** Training data shapes both what a model can draw and the legal questions around it<sup class="cite"><a href="#ref-18" title="Source 18">18</a>,<a href="#ref-29" title="Source 29">29</a></sup>.

### Talking points

- A diffusion model learns by guessing the noise added to real pictures, then makes new ones by removing guessed noise from pure static<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>.
- Working on a compressed sketch instead of full pixels, the idea behind Stable Diffusion, cut the cost sharply<sup class="cite"><a href="#ref-21" title="Source 21">21</a>,<a href="#ref-23" title="Source 23">23</a></sup>.
- Adobe says Firefly is a diffusion model trained on licensed Adobe Stock and public-domain content<sup class="cite"><a href="#ref-17" title="Source 17">17</a>,<a href="#ref-18" title="Source 18">18</a></sup>.
- To explain to a friend: Adobe sells AI image tools inside its apps, including Firefly; its AI-first revenue more than tripled in fiscal 2026, but it expects creative subscriptions to be flat next year<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

<div class="your-call" markdown="1">

### Your Call

*This is forecasting practice about how the world works, not a view on any stock or investment.*

**A big open question:** will Adobe keep building new generations of its own Firefly image models, trained on licensed pictures, or lean more on partners' models inside Firefly?

**What named sources say.** Adobe introduced Firefly Image Model 5 in October 2025<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>. At MAX in November 2026 it announced new editing tools and listed partner models, without naming a new Firefly Image model<sup class="cite"><a href="#ref-16" title="Source 16">16</a>,<a href="#ref-28" title="Source 28">28</a></sup>. Adobe's December 2026 outlook expects Creativity subscription revenue to be roughly flat in fiscal 2027<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.

**The variable to watch.** Whether Adobe's next image announcements bring a new Adobe-made image model or mainly more partner models and editing features. Our read: a new Firefly Image model would suggest Adobe still sees its licensed-data model as central.

**The question (#27):** Between Dec. 14, 2026 and June 30, 2027, will Adobe announce, in a press release or on its official blog, a new generation of its own Firefly image-generation model with a whole-number version of 6 or higher (for example "Firefly Image Model 6")? Point releases such as 5.1, new editing features, partner models, video models and custom models do not count. Resolves by June 30, 2027. Settled by Adobe's newsroom (news.adobe.com) and Adobe Blog (blog.adobe.com).

<div class="dd-poll" data-q="27-20270630"></div>

</div>

<section class="references" markdown="1">

## References
{: #references}

<ol class="refs">
<li id="ref-1"><a href="https://site.financialmodelingprep.com/developer/docs" rel="noopener">FMP end-of-day data (S&P 500, Dow, Nasdaq, bitcoin BTCUSD, Treasury rates), Dec. 9-14, 2026, and FMP quotes for E-mini S&P 500 futures (ESUSD) and Brent crude (BZUSD), Dec. 14, 2026</a> <span class="pub">— Financial Modeling Prep</span></li>
<li id="ref-2"><a href="https://www.961bbb.com/2026/12/11/wall-street-halts-a-global-sell-off-after-oil-prices-drop-and-ai-stocks-stabilize-at-least-for-now/" rel="noopener">Wall Street halts a global sell-off after oil prices drop and AI stocks stabilize, at least for now</a> <span class="pub">— Associated Press (Stan Choe), via 96.1 BBB, Dec. 11, 2026</span></li>
<li id="ref-3"><a href="https://home.treasury.gov/api/rates/daily_treasury_yield_curve/current.json" rel="noopener">Daily Treasury Par Yield Curve Rates, latest day (Dec. 11, 2026)</a> <span class="pub">— U.S. Department of the Treasury</span></li>
<li id="ref-4"><a href="https://hdfcsky.com/news/global-markets-today-december-14-2026-asia-rises-us-futures-gain-india-seen-getting-lower-open" rel="noopener">Global Markets Today, December 14, 2026: Asia Rises, US Futures Gain; India Seen Getting Lower Open</a> <span class="pub">— HDFC Sky, Dec. 14, 2026</span></li>
<li id="ref-5"><a href="https://www.bls.gov/schedule/2026/home.htm" rel="noopener">Release schedule, 2026</a> <span class="pub">— U.S. Bureau of Labor Statistics</span></li>
<li id="ref-6"><a href="https://www.pbs.org/newshour/world/huge-blast-levels-serbian-explosives-factory-killing-at-least-11-and-injuring-over-1700" rel="noopener">Huge blast levels Serbian explosives factory, killing at least 11 and injuring over 1,700</a> <span class="pub">— Associated Press (Jovana Gec and Justin Spike), via PBS NewsHour, Dec. 12, 2026</span></li>
<li id="ref-7"><a href="https://www.aljazeera.com/news/2026/12/13/prva-iskra-explosives-factory-blast-what-drives-serbias-arms-trade" rel="noopener">Prva Iskra explosives factory blast: What drives Serbia's arms trade?</a> <span class="pub">— Al Jazeera, Dec. 13, 2026</span></li>
<li id="ref-8"><a href="https://time.com/article/2026/12/12/trump-signs-stopgap-funding-bill-to-fund-government-through-march/" rel="noopener">Trump Signs Stopgap Funding Bill to Prevent Government Shutdown</a> <span class="pub">— TIME (Rebecca Schneid), Dec. 12, 2026</span></li>
<li id="ref-9"><a href="https://www.timesofisrael.com/30-arrested-as-right-wing-protest-blocks-tel-aviv-highway-for-5-hours-netanyahu-were-just-getting-started/" rel="noopener">32 arrested as right-wing protest blocks Tel Aviv highway for 5 hours; Netanyahu: 'We're just getting started'</a> <span class="pub">— The Times of Israel (Noam Lehmann and ToI Staff), Dec. 13, 2026</span></li>
<li id="ref-10"><a href="https://gazette.com/2026/12/13/broncos-stun-jets-on-lutz-field-goal-for-another-one-score-win-24-22/" rel="noopener">Broncos stun Jets on Lutz field goal for another one-score win, 24-22</a> <span class="pub">— The Denver Gazette (Chris Tomasson), Dec. 13, 2026</span></li>
<li id="ref-11"><a href="https://www.foxsports.com/articles/nfl/anthony-richardson-throws-3-td-passes-and-colts-hand-eagles-their-first-shutout-in-9-years-270" rel="noopener">Anthony Richardson throws 3 TD passes and Colts hand Eagles their first shutout in 9 years, 27-0</a> <span class="pub">— Associated Press, via Fox Sports, Dec. 13, 2026</span></li>
<li id="ref-12"><a href="https://doi.org/10.1038/s41467-026-79774-1" rel="noopener">Structural insights into late-stage photosystem II assembly by Psb32</a> <span class="pub">— Bohn et al., Nature Communications, published Dec. 12, 2026 (via PubMed, PMID 43180393)</span></li>
<li id="ref-13"><a href="{% post_url 2026-12-12-how-a-fish-finder-sees-through-dark-water-and-why-live %}">Daily Briefing: Saturday, December 12, 2026</a> <span class="pub">— earlier post on this site (deep dive covering Friday, Dec. 11: how a fish finder sees through dark water)</span></li>
<li id="ref-14"><a href="{% post_url 2026-12-11-how-a-flock-of-small-satellites-photographs-nearly-all-of %}">Daily Briefing: Friday, December 11, 2026</a> <span class="pub">— earlier post on this site (deep dive covering Thursday, Dec. 10: how a flock of small satellites photographs nearly all of Earth's land every day)</span></li>
<li id="ref-15"><a href="https://www.sec.gov/Archives/edgar/data/796343/000079634326000177/adbeex991q426.htm" rel="noopener">Adobe Closes FY26 With Record Revenue and Operating Cash Flow (Form 8-K, Exhibit 99.1)</a> <span class="pub">— Adobe via SEC, Dec. 9, 2026</span></li>
<li id="ref-16"><a href="https://news.adobe.com/news/2026/11/adobe-firefly-expands" rel="noopener">Adobe Firefly Expands as the AI Creative Studio, Bringing Adobe's Trusted Creative Tools to Every Creator</a> <span class="pub">— Adobe, Nov. 10, 2026</span></li>
<li id="ref-17"><a href="https://www.adobe.com/uk/products/firefly/discover/firefly-vs-stable-diffusion" rel="noopener">Firefly vs Stable Diffusion</a> <span class="pub">— Adobe (page copyright 2026)</span></li>
<li id="ref-18"><a href="https://www.adobe.com/ca/ai/overview/firefly/gen-ai-approach.html" rel="noopener">Approach to generative AI with Adobe Firefly</a> <span class="pub">— Adobe (page copyright 2026)</span></li>
<li id="ref-19"><a href="https://helpx.adobe.com/firefly/faq.html" rel="noopener">Adobe Firefly FAQ</a> <span class="pub">— Adobe, last updated Nov. 10, 2026</span></li>
<li id="ref-20"><a href="https://ar5iv.arxiv.org/html/2006.11239" rel="noopener">Denoising Diffusion Probabilistic Models</a> <span class="pub">— Jonathan Ho, Ajay Jain and Pieter Abbeel, arXiv 2006.11239, June 2020 (revised Dec. 2020)</span></li>
<li id="ref-21"><a href="https://arxiv.org/abs/2112.10752" rel="noopener">High-Resolution Image Synthesis with Latent Diffusion Models</a> <span class="pub">— Robin Rombach, Andreas Blattmann, Dominik Lorenz, Patrick Esser and Björn Ommer, arXiv 2112.10752, Dec. 2021 (revised Apr. 2022)</span></li>
<li id="ref-22"><a href="https://arxiv.org/abs/2207.12598" rel="noopener">Classifier-Free Diffusion Guidance</a> <span class="pub">— Jonathan Ho and Tim Salimans, arXiv 2207.12598, July 2022</span></li>
<li id="ref-23"><a href="https://www.ibm.com/think/topics/diffusion-models" rel="noopener">What are diffusion models?</a> <span class="pub">— IBM (Dave Bergmann and Cole Stryker), Aug. 21, 2024</span></li>
<li id="ref-24"><a href="https://blog.adobe.com/en/publish/2026/03/19/adobe-firefly-expands-video-image-creation-with-new-ai-capabilities-custom-models" rel="noopener">Adobe Firefly expands video and image creation with new AI capabilities and custom models</a> <span class="pub">— Adobe Blog (Deepa Subramaniam), Mar. 19, 2026</span></li>
<li id="ref-25"><a href="https://techcrunch.com/2025/10/28/adobe-firefly-image-5-brings-support-for-layers-will-let-creators-make-custom-models/" rel="noopener">Adobe Firefly Image 5 brings support for layers, will let creators make custom models</a> <span class="pub">— TechCrunch (Ivan Mehta), Oct. 28, 2025</span></li>
<li id="ref-26"><a href="https://ascii.jp/en/elem/000/004/459/4459766/" rel="noopener">Image Generation AI "Midjourney" Adds Thinking Mode and 4K Upscaler for Enhanced Usability</a> <span class="pub">— ASCII.jp, Dec. 10, 2026</span></li>
<li id="ref-27"><a href="https://www.goodwinlaw.com/en/insights/publications/2026/08/alerts-technology-dpc-eu-ai-act-transparency-obligations-now-in-force" rel="noopener">Not Delayed, Not Deferred: EU AI Act Transparency Obligations Are Now in Force</a> <span class="pub">— Goodwin, Aug. 3, 2026</span></li>
<li id="ref-28"><a href="https://www.gadgetguy.com.au/adobe-firefly-whats-new-and-who-its-really-for/" rel="noopener">Adobe Firefly at MAX 2026: what's new and who it's for</a> <span class="pub">— GadgetGuy (Valens Quinn), Nov. 12, 2026</span></li>
<li id="ref-29"><a href="https://www.nortonrosefulbright.com/en/knowledge/publications/ce8eaa5f/ai-in-litigation-series-an-update-on-ai-copyright-cases-in-2026" rel="noopener">AI in litigation series: An update on AI copyright cases in 2026</a> <span class="pub">— Norton Rose Fulbright, Mar. 12, 2026</span></li>
<li id="ref-30"><a href="https://tech.yahoo.com/ai/articles/22-billion-ai-assets-generated-090000810.html" rel="noopener">22 billion AI assets have been generated by Adobe Firefly! And that's set to rise, with these new image models</a> <span class="pub">— Digital Camera World (Gareth Bevan), via Yahoo Tech, Apr. 24, 2025</span></li>
</ol>

<details class="dd-collapse dd-notes" markdown="1">
<summary>Notes on the data</summary>


- **Markets table:** Friday, Dec. 11 closes. Index closes are FMP end-of-day data and match the closes and point changes AP reported<sup class="cite"><a href="#ref-1" title="Source 1">1</a>,<a href="#ref-2" title="Source 2">2</a></sup>. Treasury yields are from the Treasury's daily yield curve for Dec. 11<sup class="cite"><a href="#ref-3" title="Source 3">3</a></sup>, with Thursday's values from FMP Treasury rates, which also match Treasury for Dec. 11<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>. Bitcoin is FMP's daily value for Dec. 11 (UTC)<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>. Changes are versus the previous close (Thursday, Dec. 10) and are my own arithmetic.
- **Weekend and futures:** bitcoin's Sunday value is FMP's daily value for Dec. 13 (UTC), compared with Friday's (my own arithmetic)<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>. Futures and Brent are FMP live quotes with their own time stamps (4:20 and 4:30 a.m. ET on Dec. 14) and FMP's previous-close values<sup class="cite"><a href="#ref-1" title="Source 1">1</a></sup>; the Nikkei's rise is as HDFC Sky reported it and matches FMP index data (up 1.94%)<sup class="cite"><a href="#ref-4" title="Source 4">4</a>,<a href="#ref-1" title="Source 1">1</a></sup>.
- **Adobe:** figures are as reported for its fiscal fourth quarter and fiscal 2026 (the year ended Nov. 27, 2026) versus a year earlier; growth rates are as reported, not constant currency. The fiscal 2027 outlook is Adobe's first for that year, and the comparison with fiscal 2026 revenue of $26.64 billion is Adobe's own<sup class="cite"><a href="#ref-15" title="Source 15">15</a></sup>.
- **Deep-dive arithmetic:** the pixel count of a 512-by-512 picture and the 64-fold reduction at a factor of 8 are my own arithmetic; the one-pixel worked example is an illustration with made-up values, using the 2020 paper's rule that a noisy value is part signal and part noise<sup class="cite"><a href="#ref-20" title="Source 20">20</a></sup>, and all its figures are my own arithmetic.
- **Diagrams:** both are simplified illustrations, showing only what the text says; the pictures in the first are drawn, not real model output.
- **Dated sources:** Firefly Image Model 5's 4-megapixel and layers features are as TechCrunch reported at its October 2025 launch<sup class="cite"><a href="#ref-25" title="Source 25">25</a></sup>, and the 22 billion figure is Adobe's claim as of April 2025<sup class="cite"><a href="#ref-30" title="Source 30">30</a></sup>.
- **General background (not tied to a cited page):** that a digital picture is a grid of pixels stored as red, green and blue numbers; that noise means random changes to those numbers, making a photo grainy or, in large amounts, static; that a neural network is a large formula with many adjustable settings tuned on examples, and that training adjusts them to reduce errors; that a network trained to remove noise must learn regularities of real pictures that nobody programs in; that random starting static gives a different picture each run; that a prompt's words are turned into numbers before being fed to the network; that a model draws well what resembles its training data; that adding noise needs no learning and the computer knows exactly which noise it added, so it can grade guesses; that a diffusion model neither paints on a blank canvas nor retrieves stored pictures; that during generation the system moves only part of the way toward its estimate before asking again; that 4K means roughly 4,000 pixels across and a megapixel is a million pixels; the squared-error grading in the worked example; the art-restorer analogy; that Content Credentials record how a file was made; that Thermosynechococcus is a heat-loving cyanobacterium, a bacterium that photosynthesizes; that photosystem II is the water-splitting complex found in plants, algae and cyanobacteria, and that cryo-electron microscopy images frozen molecules with electrons.
- **Spaced repetition:** summaries of earlier deep dives, with figures as those briefings reported them<sup class="cite"><a href="#ref-13" title="Source 13">13</a>,<a href="#ref-14" title="Source 14">14</a></sup>.
- **Connectors used:** FMP (indexes, bitcoin, Treasury rates, futures and Brent quotes), PubMed (quick-hit paper); Adobe's filing was read directly from www.sec.gov and Treasury and BLS data from their own sites; Hanging Context, with provenance by Synorb, served as a lead source.

</details>

</section>

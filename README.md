# Crema Café

A cozy but demanding barista game for iPhone, playable in Safari. Created by Greg Ulicki.

**Play:** https://greguli.github.io/crema-cafe/ (in Safari, tap Share › Add to Home Screen to open it full screen like an app)

## The game

Two modes, chosen on the main menu:

- **Relaxed** (the default): no clock and nobody walks out. A shift ends after its orders are served (6 in shift 1, one more per shift, up to 14). Waiting longer only lowers the tip, and stars come from the share of perfect drinks.
- **Rush:** 90-second shifts with a bean goal, walk-outs and rising pressure, as described below.


You run a small neighbourhood café. Customers queue at the counter, and you have 90 seconds per shift to serve them real café drinks.

- **Barista school:** a lesson for each of the 10 drinks: how it is made in a real café (dose, ratio, milk steaming, cup size), then a guided step-by-step practice with no clock. The first completion of each lesson earns 5 beans.
- **Choose who to serve:** the customer with the yellow "Serving" tag gets your next drink (the first to arrive by default). Tap any customer to switch.
- **Build drinks** by tapping stations: espresso, hot water, steamed milk, foam, plus chocolate, ice and caramel later on.
- **Barista skills:** espresso is pulled by weight, with 18 g of coffee in and about 36 g out (a 1:2 ratio, usually 25–30 s). Short shots taste sour and long ones bitter. Milk is steamed to 55–65 °C. Each uses a hold-and-release gauge. A perfect release pays more, and the gauges get faster every shift.
- **Pressure:** a wrong drink costs 3 beans and resets your combo. Three walk-outs close the café early. Later shifts get busier: up to 3 customers wait at once in shifts 1–2, 4 from shift 3 and 5 from shift 6. The early shifts are relaxed and later ones speed up: patience drops from 35 seconds in shift 1 to 12 seconds from shift 9, customers arrive faster (every 9–11 s in shift 1, every 3.5–5.5 s from shift 8), and the gauges speed up from shift 3. After shift 2, orders stop showing the ingredients, so you have to know the recipes.
- **Progress:** reach each shift's bean goal to unlock new drinks (10 in total) and coffee origin cards with real facts. Spend beans on upgrades (grinder, steam wand, comfy chairs, tip jar). Coming back each day earns a bonus and builds a streak.
- **During a shift:** Pause (resume, restart or recipe book), Recipes (peek at the recipe book with the clock stopped, then return to your shift), and Menu (back to the main menu).

Progress is stored only in the browser you play in. **Start over from shift 1** on the main menu resets everything (after a confirmation).

## Tech

One self-contained `index.html` file (HTML, CSS, SVG and JavaScript) with no build step, served by GitHub Pages from `main`.

## Sound
- Music: original 1920s jazz and blues records, public domain in the US (recordings published before 1926, compositions before 1931) and in the EU (recordings published before 1963; composers died before 1956): Fats Waller "Muscle Shoals Blues" (1922), Fletcher Henderson "Unknown Blues" (1921), King Oliver & Jelly Roll Morton "King Porter" (1924), Jelly Roll Morton "Shreveport Stomp" (1924), Original Memphis Five "The Jelly Roll Blues" (1923). Transfers from the Internet Archive (Great 78 Project, UCSB Edison collection). Mixed in the same shuffled playlist: Chopin, Preludes Op. 28 Nos. 6, 13, 15 ("Raindrop") and 17, recordings from Musopen's Complete Chopin Collection (https://archive.org/details/musopen-chopin), CC0 1.0. Each visit shuffles the order.
- Café: "Restaurant Ambiance" by stephan, SoundBible, public domain. Played softly under the music from random starting points.
- Tap sounds and the Test button: upright piano samples by Simon Dalzell (Ivy Audio), VSCO 2 Community Edition by Versilian Studios, CC0.
- Piano and Café can be switched off on the main menu and pause screen.

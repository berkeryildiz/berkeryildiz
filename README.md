# Hi, I'm Berker

I work in product and data analytics and I build my own products. The biggest one is Macko, a football analysis tool with two forecasting models. I also run a daily film trivia game and I automate the repetitive parts of running a brand's social channels. The part I care about most is the one a screenshot can't show: whether the data is right.

I build mostly in TypeScript and Node.js, with React and Next.js on the front end. I work with Claude Code every day, at the moment with Opus 5.6. I decide what gets built and how it looks. Features come with tests and a measurement script. I check the results myself before anything goes live.

Open to product, data analytics and AI-automation roles in gaming, sports, tech and customer-experience operations.

<a href="https://www.linkedin.com/in/berkeryildiz"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2ZmZmZmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8+PC9zdmc+" alt="LinkedIn"></a> <a href="mailto:berkeryildiz99@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a> <img src="https://img.shields.io/badge/%C4%B0STANBUL%2C_T%C3%9CRK%C4%B0YE-30363d?style=for-the-badge&logo=googlemaps&logoColor=white" alt="İstanbul, Türkiye">

---

## Macko: football match analysis

Macko puts what is known about a match on one screen and adds forecasts from two models. It then keeps score of how often those forecasts were right.

![Macko on desktop: the match window for Barcelona vs Real Madrid in its pre-match view, with the recorded forecast, its confidence grade, who scores and coach tenure](assets/macko-hero.png)

<sub>El Clásico, 25 Oct 2026, reopened in its pre-match view. The forecast recorded three minutes before kick-off (19:57 UTC) was Barcelona 2-1 with high confidence (60%). Real Madrid won 1-2. Galatasaray vs Fenerbahçe, further down, finished 2-1 as forecast.</sub>

Before a match, the useful information is spread over a dozen sites. Most predictions come without a reason or a track record. Macko collects the information, gives a reason for each forecast and shows its record. On a busy day it covers more than 100 matches from the European football leagues, the UEFA competitions, the NBA, the EuroLeague and three more European basketball cups. It is a personal research tool and is not open to the public.

<p align="center"><b>The independent model</b>: Galatasaray vs Fenerbahçe in its own match file, built without market prices. Pre-match view, rebuilt only from data available before match day</p>

<img src="assets/macko-strip-independent.png" alt="Three phone screens from the independent model for Galatasaray vs Fenerbahçe: absentees, probable line-ups and form" width="100%">

<table>
  <tr>
    <td width="33%" align="center"><kbd>Absentees</kbd><br><sub>Who is likely to be missing, with a probability for each name learned from past matches</sub></td>
    <td width="33%" align="center"><kbd>Line-ups</kbd><br><sub>Probable line-ups in club colours, replaced by the real ones once they are announced</sub></td>
    <td width="33%" align="center"><kbd>Form & calendar</kbd><br><sub>Last ten results, rest days and goals against expectation for each match</sub></td>
  </tr>
</table>

<p align="center"><b>The first model</b>: Galatasaray vs Fenerbahçe from the market consensus, adjusted and graded. Recorded at 18:03 UTC, 26 minutes before kick-off. The score came in exactly as forecast</p>

<img src="assets/macko-strip-first.png" alt="Three phone screens from the first model for Galatasaray vs Fenerbahçe: analysis, score probabilities and kick-off weather" width="100%">

<table>
  <tr>
    <td width="33%" align="center"><kbd>Analysis</kbd><br><sub>Result and score with a confidence grade, who scores and what moved the forecast</sub></td>
    <td width="33%" align="center"><kbd>Probabilities</kbd><br><sub>The most likely score for the chosen result, then the full score grid</sub></td>
    <td width="33%" align="center"><kbd>Weather</kbd><br><sub>Kick-off weather from Open-Meteo and how each team has done in it</sub></td>
  </tr>
</table>

### What it does

- The match file has scorers and assists, the last five results, coach tenure, travel distance, rest days and kick-off weather. If a source has nothing, the screen says "no data".
- Likely absentees come with a probability, based on how often players in the same situation sat out in the past. That is 93% for players who missed the last two matches and 86% for suspensions.
- During a game it shows possession, shots, expected goals (xG and xGOT), big chances, PPDA and a pressure timeline. Line-ups appear as soon as they are announced.
- The first model starts from the market consensus and moves away from it within tight caps for form, injuries and weather.
- The second model never sees market prices, which are stored only to measure it. It is a layered Poisson goal model trained week by week on earlier matches. The data since 2024-25 is 5,895 matches from ten leagues with line-ups, player stats and goal events, plus 4,010 matches with results only. The screen shows factor by factor where it disagrees with the market.
- Any finished match can be reopened as it looked before kick-off. The first model's forecast comes from the record locked at kick-off. The second is retrained on matches played before that day. Every screenshot here uses this view, with its on-screen label hidden.

![The independent model on desktop, El Clásico in its pre-match view: its own probabilities, pros and cons per factor, likely absentees, travel, rest and weather](assets/macko-medyum.png)

<sub>El Clásico again, on the independent model's screen. The market had Barcelona at 61% and the independent model (Medyum A in the app) went higher, at 69%. A rule-based variant said 54%, with 24% for the draw. All three favoured Barcelona and all three were wrong. One match says very little, so the numbers below cover 5,849.</sub>

### How often it is right

I backtested the first model on 5,849 finished matches from ten leagues, played between August 2024 and October 2026, using closing prices.

| | Correct result | "High" grade correct | Log-loss (lower is better) |
|---|---|---|---|
| v1, old rule | 51.1% | 49.5% | 0.964 |
| v2, current | **54.9%** | **70.0%** (n=2,215) | **0.954** |
| Market favourite | 55.9% | n/a | 0.954 |

The gain from v1 to v2 came from changing the decision rule. It now picks the result first and then the most likely score for that result. The improvement was similar in every season (+3.6, +3.8 and +4.6 points) and 1-1 picks fell from 30% to 10%.

The model does not beat the market. Picking the favourite every time gets 55.9% on the same matches, and where the model goes against the favourite it loses slightly. I am working on that rule next.

The confidence grade does track accuracy now. High-confidence calls are right 70.0% of the time (95% CI 68–72), medium 50.2% and low 38.7%. In v1 the grade was upside down: "high" was right 49.5% of the time and "medium" 60.0%.

The independent model has no edge over the market yet. In a walk-forward backtest on 5,169 matches its log-loss is 0.985 against the market's 0.955. The app says so on screen and the model stays in beta. I also tested a variant built from my own football intuitions, with its parameters frozen beforehand. It did worse than the data-driven model on 617 matches.

Macko has also recorded its forecasts live since 16 October 2026. So far 1,679 are on file and 1,534 are settled. Of those, 56.8% got the result right (95% CI 54–59). High-confidence calls were right 70.3% of the time (n=596). The market favourite got 57.8% on the same matches. There is a one-month gap from mid-November, when the app wasn't running.

### What changed in November and December

Goals now reach the screen faster. One evening in December the app showed a goal 138 seconds after another live feed had it. The server now checks that feed for changes every two seconds and pushes new scores to the browser, so a background tab gets them too. If a goal is ruled out, the app waits 45 seconds to be sure the score has really dropped and then sends a "goal cancelled" notification.

I also redesigned the interface. Most pages now share one design language, and the whole app uses one typeface and one glossary behind every "?" on the screen. Pointing at a match lifts it and dims the rest, which helps on days with 100 matches. New users get a short tour and a help page sorted by topic.

In November I moved Macko from Next.js 14 to 15 and from React 18 to 19, mainly to close security advisories that the old version would never get a fix for. Before merging I compared 24 screens pixel by pixel against the old version, using recorded data and a frozen clock. Nothing changed beyond anti-aliasing noise. The upgrade did open two new endpoints outside the login check, which I found and closed. The test suite had 332 tests at that point and has 599 now.

`Next.js 15` `React 19` `TypeScript` `Node.js worker threads` `Server-sent events` `Poisson and ridge regression` `walk-forward validation` `ESPN` `FotMob` `FPL` `Open-Meteo` `Wikidata`

## Kutubil: daily film trivia grid ([play it](https://oyna.kutubil.workers.dev))

![Kutubil](assets/kutubil.png)

A daily 3×3 grid for film fans: name an actor who fits both the row and the column. I built it in under 24 hours. The first commit went in on a Saturday evening and by the next afternoon the game was live on Cloudflare, with its data pipeline and online rooms working.

Film data comes from Wikidata and TMDB and is cleaned into six catalogues (global, Turkish film and TV, Korean, Gen-Z and a mix). A generator builds a new grid every night. You can also play a friend in a live room. There is a playable-ad version for seven ad networks as well.

`React 19` `Vite` `TypeScript` `Cloudflare Workers` `D1` `Durable Objects`

## Firing XI: fantasy transfer league (in progress)

![Firing XI](assets/firing-xi.png)

Managers build squads and play each other in a weekly league. I wrote the simulator before the game, because the hard part is making the rules fair for every manager. A rule change has to get through hundreds of simulated seasons and more than 500 tests before it reaches the game. It is designed for phones first, with a pitch view, kit-style player cards and drag-and-drop line-ups. The repo is private for now, but I'm happy to walk anyone through it.

`Node.js` `JavaScript` `CSS` `Headless browser testing`

---

## Automation and brand work

- A job-listing pipeline that I start with one click. It collects new listings, scores each one against my CV with fixed rules and an LLM, then writes the results to a Google Sheet. I audited the reasons the LLM gave against the listing text and found 97–100% of them grounded, with no invented claims.
- The visual identity of Firing XI, designed on a Claude Design canvas: logo, colours, type and templates for posts, stories and thumbnails. The posts and the game's interface read from the same tokens file.
- A social content agent for a football game's accounts. It learned the brand's voice from past posts. It plans a week of ideas, writes an image prompt for each one and checks its own output against the brand rules.
- A football news tool that takes a headline and returns a fact-checked Instagram carousel, with captions for Instagram and X. The slides are rendered from HTML templates, so Turkish characters always come out right.
- A daily digest of Claude and Anthropic news. It is written in Turkish and added every morning as a new page in a Google Slides "magazine".

## Also built

- A match highlight simulation that turns raw player-tracking data into an animated 2D reel, plus a clip list analysts can filter in Excel.
- Tek Taht, a strategy game prototype with design documents, 47 SVG sprites and a playable single-file build.
- Parts of the playable prototype (React, Vite, Playwright) and the landing page (Next.js) of a football management game, as studio work.
- A car-rental website for a client and a small generative-visuals tool for Reels.


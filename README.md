# Berker Yıldız

**I work in product and data analytics, and I build and ship my own products.**

My largest project, Macko, forecasts football matches and records every forecast before kick-off. This is the whole record, misses included:

<img src="assets/live-record.svg" width="100%" alt="Every settled forecast as a dot, grouped by confidence. High: 70% right, the market expected 67%. Medium: 55% right, the market expected 49%. Low: 36% right, the market expected 36%.">

<sub>Each dot is one live forecast since 16 October 2026: 1,563 settled, bright when the result was right. The green line marks how many the market expected.</sub>

Medium-confidence calls did best against the market: 334 came in, where prices implied 297. Every one of them was also the market's favourite, so I read that gap as a good spell for favourites. Always picking the favourite would have been right 57.7% of the time, against 56.8% for Macko.

The low-confidence calls that came in were hard ones. The market gave them a 37% chance on average, and 26% for the toughest, a Cercle Brugge draw.

I'm open to product, data analytics and AI-automation roles in gaming, sports, tech and customer-experience operations.

<a href="https://www.linkedin.com/in/berkeryildiz"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2ZmZmZmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8+PC9zdmc+" alt="LinkedIn"></a> <a href="mailto:berkeryildiz99@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a> <img src="https://img.shields.io/badge/%C4%B0STANBUL%2C_T%C3%9CRK%C4%B0YE-30363d?style=for-the-badge&logo=googlemaps&logoColor=white" alt="İstanbul, Türkiye">

## Projects

<a href="#macko-a-forecast-you-can-check-afterwards"><img src="assets/macko-matches.webp" width="100%" alt="Macko's match page: a click opens Alanyaspor v Trabzonspor inside the list, then a window shows both forecasts, expected goals and the pressure chart"></a>

[**Macko**](#macko-a-forecast-you-can-check-afterwards)<br>
Football forecasts with a reason for each one. In use, private.

<table>
  <tr>
    <td width="50%" valign="top"><a href="#kutubil-from-first-commit-to-live-in-under-24-hours"><img src="assets/kutubil.webp" width="100%" alt="Kutubil's English playable: a wrong answer for Harry Potter and Batman films, then Gary Oldman is correct"></a><br><a href="#kutubil-from-first-commit-to-live-in-under-24-hours"><b>Kutubil</b></a><br>Daily film trivia with live rooms. <a href="https://oyna.kutubil.workers.dev">Play it</a> in Turkish.</td>
    <td width="50%" valign="top"><a href="#firing-xi-a-fantasy-league-i-am-still-building"><img src="assets/firing-xi.webp" width="100%" alt="Firing XI on a phone: the week summary, a finished match and the squad on the pitch"></a><br><a href="#firing-xi-a-fantasy-league-i-am-still-building"><b>Firing XI</b></a><br>Fantasy transfer league. In development, not released yet.</td>
  </tr>
</table>

## Macko: a forecast you can check afterwards

Before a match, the useful information is spread over a dozen sites, and most predictions come without a reason or a track record. Macko puts it on one screen, gives a reason for each forecast and shows how often it has been right. It is a personal research tool and is not open to the public.

Two models sit side by side in every match window. **Piyasa** (Turkish for "market") starts from market prices and adjusts them for form, injuries and weather. The record above is this model's. **Medyum** is the one I built from scratch: it never sees prices and works from goals, line-ups and rest days.

<img src="assets/macko-hero.webp" width="100%" alt="Macko's match window for PSV v Club Brugge, moving through scorers, score probabilities, line-ups and the reasons behind Medyum's forecast">

<sub>PSV v Club Brugge, 4 November 2026, in the pre-match view. Piyasa had 2-1 to PSV on file two minutes before kick-off. Medyum said 1-2 when I ran it the next day on data from before match day, and 1-2 was the score. I chose this match because the models disagreed. They have picked different results in 34 of 196 matches, and there Piyasa was right 18 times and Medyum 6. G, B and M stand for win, draw and loss.</sub>

<details>
<summary><b>The backtest, and the rule it made me change</b></summary>

<br>

I backtested the first model on 5,849 finished matches from ten leagues, using closing prices.

| | Correct result | "High" grade correct |
|---|---|---|
| Old rule | 51.1% | 49.5% |
| Current rule | **54.9%** | **70.0%** |
| Market favourite | 55.9% | n/a |

The gain came from picking the result first and then the most likely score for it. The model does not beat the market. Where it goes against the favourite it still loses slightly, and I am working on that rule next.

The live record has a one-month gap from mid-November, when the app wasn't running.

</details>

<details>
<summary><b>The second model, built without market prices</b></summary>

<br>

Medyum is a layered Poisson goal model trained week by week on earlier matches. In a walk-forward backtest on 5,169 matches its log-loss was 0.985 against the market's 0.955 (lower is better). It has no edge over the market yet, the app says so on screen, and the model stays in beta.

<img src="assets/macko-medyum.webp" width="100%" alt="The Medyum tab for PSV v Club Brugge: attack, defence and goalkeeper form for each team, with the share each one added or took away">

<sub>Each percentage is how much that factor changed the expected goals it affects.</sub>

</details>

<details>
<summary><b>82 bugs, each confirmed by a second agent</b></summary>

<br>

In December I had Claude Code agents audit Macko, split into 13 areas. Every problem they reported went to a second agent that was told to disprove it. That left 82 confirmed bugs, and 50 have a fix so far.

One evening the app showed a goal 138 seconds after another live feed had it. The server now follows that feed and pushes each change to the browser.

</details>

<br>

`Next.js 15` `React 19` `TypeScript` `Server-sent events` `Poisson and ridge regression` `Walk-forward validation`

<sub>Clips are made from real screens of the app, in Turkish. The match list replays data recorded on 8 November 2026 at 18:47: 1 is a home win, X a draw and 2 an away win. Prices, the goal-total rows, one menu item and the "pre-match view" line are hidden. I added the cursor, the percentages beside the bars and the club colours of PSV and Brugge. Piyasa gave PSV 51% on file; the clip shows 50%, recalculated with the match analysis.</sub>

## Kutubil: from first commit to live in under 24 hours

A daily 3×3 grid for film fans: name an actor who fits both the row and the column. The first commit went in on a Saturday evening and by the next afternoon the game was live on Cloudflare, with its data pipeline and online rooms working. [Play it here](https://oyna.kutubil.workers.dev) (in Turkish).

Film data comes from Wikidata and TMDB and is cleaned into six catalogues. A generator builds a new grid every night. The clip comes from the short English version, a playable ad packaged for seven ad networks.

`React 19` `Vite` `TypeScript` `Cloudflare Workers` `D1` `Durable Objects`

## Firing XI: a fantasy league I am still building

A fantasy league where managers build squads through transfers and play each other every week. It is still in development and has not been released.

I wrote the simulator first, because the hard part is making the rules fair for every manager. Bots play each new rule through hundreds of computer-generated seasons, to check that no strategy or draft position gets an unfair edge. The code has more than 500 automated tests.

`Node.js` `JavaScript` `CSS` `Headless browser testing`

## Automation: the repetitive work I handed over

- A job search pipeline that starts with one click. It scores each new listing against my CV with fixed rules and an LLM, then writes the results to a Google Sheet. I checked the LLM's reasons against the listing text: 97–100% were grounded.
- A social content agent for a football game's accounts. It plans a week of ideas and checks its own output against the brand rules.
- A football news tool that takes a headline and returns a fact-checked Instagram carousel.

I work with Claude Code every day. I decide what gets built and how it looks, and I check the results myself before anything goes live.

---

If any of this is close to what your team needs, [send me a message on LinkedIn](https://www.linkedin.com/in/berkeryildiz) or [write to me](mailto:berkeryildiz99@gmail.com).

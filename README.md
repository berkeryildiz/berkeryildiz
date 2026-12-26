# Berker Yıldız

**I'm a product and data analyst, and I build and ship my own products.**

My largest project, Macko, forecasts football matches and records every forecast before kick-off. This is the whole record, misses included:

<img src="assets/live-record.svg" width="100%" alt="Every settled forecast as a dot, grouped by confidence. High: 70% right, the market expected 67%. Medium: 55% right, the market expected 49%. Low: 36% right, the market expected 36%.">

<sub>Each dot is one live forecast: 1,563 settled between 16 October and 24 December 2026, bright when the result was right. The green line marks how many the market expected.</sub>

Medium-confidence calls did best against the market: 334 came in, where prices implied 297. Every one of them was also the market's favourite, so I read that gap as a good spell for favourites. Always picking the favourite would have been right 57.7% of the time, against 56.8% for Macko.

The low-confidence calls that came in were hard ones. The market gave them a 37% chance on average, and 26% for the toughest, a Cercle Brugge draw.

I'm open to product, data analytics and AI-automation roles in gaming, sports, tech and customer-experience operations.

<a href="https://www.linkedin.com/in/berkeryildiz"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2ZmZmZmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8+PC9zdmc+" alt="LinkedIn"></a> <a href="mailto:berkeryildiz99@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a> <img src="https://img.shields.io/badge/%C4%B0STANBUL%2C_T%C3%9CRK%C4%B0YE-30363d?style=for-the-badge&logo=googlemaps&logoColor=white" alt="İstanbul, Türkiye">

## Projects

<a href="#macko-a-forecast-you-can-check-afterwards"><img src="assets/card-macko-matches.webp" width="100%" alt="Macko: Alanyaspor v Trabzonspor opens from the match list, then a window compares two forecasts and shows expected goals and the pressure chart"></a>

<a href="#kutubil-from-first-commit-to-live-in-under-24-hours"><img src="assets/card-kutubil.webp" width="49%" alt="Kutubil: three squares of the film grid are filled in, starting with Gary Oldman for Harry Potter and Batman films"></a> <a href="#firing-xi-a-fantasy-league-i-am-still-building"><img src="assets/card-firing-xi.webp" width="49%" alt="Firing XI on a phone: a drafted squad lined up 4-3-3, ready to play week one"></a>

Click a card to read about [Macko](#macko-a-forecast-you-can-check-afterwards), [Kutubil](#kutubil-from-first-commit-to-live-in-under-24-hours) or [Firing XI](#firing-xi-a-fantasy-league-i-am-still-building). Kutubil is live and you can [play it in Turkish](https://oyna.kutubil.workers.dev).

## Macko: a forecast you can check afterwards

Before a match, the useful information is spread over many sites, and it is hard to tell how often a forecast has been right. Macko puts it on one screen, gives a reason for each forecast and keeps its own record. It is a personal research tool that runs on my computer and is not open to the public. It has no connection to Mackolik, whose stock code is also MACKO, and uses none of its data.

Two models sit side by side in every match window. **Piyasa** (Turkish for "market") starts from market prices and adjusts them for form, injuries and weather. The record above is this model's. **Medyum** is the one I built from scratch: it never sees prices and works from goals, line-ups and rest days.

<img src="assets/macko-hero.webp" width="100%" alt="Macko's match window for PSV v Club Brugge, moving through scorers, score probabilities, line-ups and the reasons behind Medyum's forecast">

<sub>PSV v Club Brugge, 4 November 2026, in the pre-match view. Piyasa had 2-1 to PSV on file two minutes before kick-off. Medyum said 1-2 when I ran it the next day on data from before match day, and 1-2 was the score. I chose this match because the models disagreed. They have picked different results in 34 of 196 matches, and there Piyasa was right 18 times and Medyum 6. G, B and M stand for win, draw and loss.</sub>

**More about Macko.** Click a title to open it.

<table>
<tr>
<td width="2000">
<details open>
<summary><b>How the backtest changed a rule</b></summary>
<br>

I backtested Piyasa on 5,849 finished matches from ten leagues, using closing prices.

- Old rule: 51.1% of results right, and 49.5% of the "High" grade calls
- Current rule: **54.9%** of results right, and **70.0%** of the "High" grade calls
- Market favourite: 55.9% of results right

The gain came from picking the result first and then the most likely score for it. The model does not beat the market, and the live record shows where the gap comes from. It went against the favourite 137 times and was right 39 times, while the favourite won 53. I am working on that rule next.

The live record has a five-week gap, from 10 November to 15 December, when the app wasn't running.

</details>
</td>
</tr>
<tr>
<td width="2000">
<details>
<summary><b>A second model without prices</b></summary>
<br>

Medyum is a layered Poisson goal model trained week by week on earlier matches. In a walk-forward backtest its log-loss was 0.985 against the market's 0.955 (lower is better). That test covers 5,169 matches, because scoring starts in November 2024, once the model had a few months of matches to learn from. It has no edge over the market yet, the app says so on screen, and the model stays in beta.

<img src="assets/macko-medyum.webp" width="100%" alt="The Medyum tab for PSV v Club Brugge: attack, defence and goalkeeper form for each team, with the share each one added or took away">

<sub>Each percentage is how much that factor changed the expected goals it affects.</sub>

</details>
</td>
</tr>
<tr>
<td width="2000">
<details>
<summary><b>82 bugs found in an audit, all fixed</b></summary>
<br>

In December I had Claude Code agents audit Macko, split into 13 areas. A second agent was told to disprove what they reported, and three findings were checked by reproducing them instead. That left 82 confirmed bugs. All of them are fixed.

One evening the app showed a goal 138 seconds behind another source. The server now checks a small list of changes every two seconds and pushes each one to the browser.

</details>
</td>
</tr>
</table>

`Next.js 15` `React 19` `TypeScript` `Server-sent events` `Poisson and ridge regression` `Walk-forward validation`

<sub>Clips use real screens of the app, in Turkish, edited for this page: I added the cursor, captions and percentages and hid market prices and a few rows. The match list replays 8 November 2026 at 18:47, where 1 is a home win, X a draw and 2 an away win. Piyasa gave PSV 51% on file; the clip shows 50%, recalculated with the match analysis.</sub>

## Kutubil: from first commit to live in under 24 hours

<img src="assets/kutubil-wide.webp" width="100%" alt="Kutubil's English version: Christian Bale is wrong for Harry Potter and Batman films, Gary Oldman is right, then two more squares are solved">

A daily 3×3 grid for film fans: name an actor who fits both the row and the column. The first commit went in on a Saturday evening and by the next afternoon the game was live on Cloudflare, with its data pipeline and online rooms working. [Play it here](https://oyna.kutubil.workers.dev) (in Turkish).

Film data comes from Wikidata and is cleaned into six catalogues. A generator builds the grids months ahead, and a new one opens every day. The clips come from the short English version, a playable ad exported in the formats of networks such as Meta, Google Ads and TikTok. I hid its button and hint hand.

`React 19` `Vite` `TypeScript` `Cloudflare Workers` `D1` `Durable Objects`

## Firing XI: a fantasy league I am still building

<img src="assets/firing-xi.webp" width="100%" alt="Three Firing XI phone screens: the home screen, a 2-1 away win in week two and the squad on the pitch">

<sub>Screens from the local build, in Turkish. All players and clubs are made up.</sub>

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

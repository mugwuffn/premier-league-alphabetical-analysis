# Premier League Alphabetical Pre-Season Positional Variance 1992–2027

Before a ball is kicked, every Premier League club has played zero matches, with zero points and zero goals. Under Premier League Handbook Rule C.7, clubs level on points, goal difference and goals scored are deemed to occupy the same position, so the pre-season table is organised for display in alphabetical order.

This project records that alphabetical display position for every club in every Premier League season from 1992/93 to 2026/27, and measures how far each club's name travels up and down the blank table as promotion and relegation change the league's alphabetical make-up.

**Live page:** https://mugwuffn.github.io/premier-league-alphabetical-analysis/

## Headline findings

- **51 clubs, 35 seasons, 706 club-season positions.**
- **Maximum range: 8 places**, shared by Liverpool, Manchester City, Manchester United and Newcastle United (highest in 2012/13, lowest in 2026/27) — the "Accordion Effect" in the middle of the alphabet.
- **Arsenal** held 1st from 1992/93 to 2014/15 after dropping "Woolwich" from their name in 1914.
- **AFC Bournemouth**, who adopted the AFC prefix in 1971 specifically to appear first in alphabetical lists, took 1st on their Premier League debut in 2015/16 and have held it in every season they have contested.
- **Wolverhampton Wanderers** are the zero-variance floor: 20th in all 12 of their Premier League seasons, with no X, Y or Z club ever reaching the league.
- **9 clubs** have a positional range of exactly zero.

## Files

| File | Contents |
| --- | --- |
| `index.html` | The analysis web page (self-contained apart from CDN fonts, Tailwind and Chart.js) |
| `final-results.csv` | 51 clubs: highest and lowest alphabetical position, most recent season at each, range, and seasons in the Premier League |
| `season-by-season.csv` | 706 rows: season, official club name, alphabetical position and number of clubs that season |

## Methodology

- Clubs are sorted by **official names**, not broadcast shorthand (Tottenham Hotspur, not Spurs; Wolverhampton Wanderers, not Wolves; West Bromwich Albion, not West Brom).
- The league had **22 clubs** from 1992/93 to 1994/95 and **20 clubs** thereafter, so early seasons include 21st and 22nd alphabetical positions that no longer exist.
- A club's **range** is its lowest alphabetical position minus its highest. It measures movement caused by other clubs arriving and leaving, not footballing quality.
- Every season's membership was cross-checked: 22 clubs in each of 1992/93–1994/95, 20 in every season since, 51 distinct clubs overall, and the derived highest/lowest/range for each club matches the summary table on the page.

## Sources

- Premier League, [why Arsenal are above Chelsea despite identical records](https://www.premierleague.com/en/news/4183163) (Rule C.7)
- Premier League, [why are Chelsea top and not Liverpool?](https://www.premierleague.com/en/news/2263305)
- Arsenal FC, [why are Arsenal called Arsenal?](https://www.arsenal.com/feature/why-are-arsenal-called-arsenal-aWNvv6s4Nhgm)
- Football Club History Database, [AFC Bournemouth](https://www.fchd.info/AFC-BOUR.HTM)
- [Wimbledon F.C.](https://en.wikipedia.org/wiki/Wimbledon_F.C.) and the 2004 relocation/rebrand
- [Premier League](https://en.wikipedia.org/wiki/Premier_League) history and season membership

Data is free to reuse with attribution.

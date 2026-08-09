# Anthemis

Two agent-based life simulations that ask the same question — **which traits actually lead to a successful life?** — and answer it by running thousands of people through complete lifetimes and reporting what correlated with what.

- **[The United States simulation](https://jadonalam.github.io/anthemis/)** — five thousand people across the nine Census divisions, with immigration and structural race effects. Described below.
- **[The world simulation](https://jadonalam.github.io/anthemis/world/)** — the original: an invented earth-like planet with nine fictional regions, on a rotating pixel globe. See [docs/WORLD.md](docs/WORLD.md).

---

The US model runs five thousand people through full lifetimes across the nine Census divisions. They're born, educated, hired, laid off, married, insured or not, and some of them arrive from somewhere else.

![The map](docs/map.png)

## What it does

Click a division, then click a person. You get everything that ever happened to them, in order:

```
2031  age  6  Started school in the Pacific division.
2043  age 18  Went on to university.
2047  age 22  First work: an engineer.
2052  age 27  Lost his work as an engineer.
2053  age 28  Serious illness. Insured; the bill still came to $9,400.
2054  age 29  Found work again as a manager.
2056  age 31  Married Priya Desai.
2061  age 36  Buried father Tomas Herrera.
2061  age 36  Inherited $71,000.
```

Immigrants arrive every year from fourteen origin streams, each with its own education profile, English proficiency, and undocumented share. They choose where to settle, their credentials are discounted, their wages start below comparable US-born workers, and the gap closes over about a decade. Some naturalize. Some leave. Their children are born citizens.

![A division](docs/division.png)

## Where the numbers come from

Division parameters are approximations of published figures — Census ACS/CPS 2024 for household income and foreign-born share, CDC NCHS state life tables for life expectancy. Everything downstream of those is an assumption written into the code.

The model calibrates to reality reasonably well without being tuned to:

| | Simulation | Actual |
|---|---|---|
| Foreign-born share | 15.2% | ~15% |
| Adults with a degree | 38.2% | ~38% |
| Life expectancy at 30 | 76.7 | ~79 |
| Division population shares | within ~2pp | — |

## What it currently reports

Over ~10,000 completed lives, holding division constant:

| Outcome | Strongest trait | Birth circumstance |
|---|---|---|
| Wealth | conscientiousness, r ≈ 0.11 | **r ≈ 0.22** |
| Life satisfaction | extraversion, r ≈ 0.36 · neuroticism, r ≈ −0.31 | r ≈ 0.21 |
| Lifespan | conscientiousness, r ≈ 0.06 | ~0 |
| Occupational standing | openness, r ≈ 0.16 | **r ≈ 0.38** |
| Children + friends | extraversion, r ≈ 0.42 · agreeableness, r ≈ 0.20 | r ≈ 0.11 |

No single trait wins. Extraversion takes the social and emotional outcomes; conscientiousness quietly takes the material and biological ones; and for wealth and status, where you started outweighs any trait.

### The second generation

| Group | Median peak wealth | Degree | Lifespan |
|---|---|---|---|
| Foreign-born | $323,000 | 33% | 76.9 |
| Second generation | **$1,370,000** | **44%** | 75.8 |
| Third generation + | $1,047,000 | 39% | 77.0 |

This is emergent, not authored. Nothing in the code hands the second generation a bonus. What it gives them is **the place their parents chose** — arrivals over-select divisions with high upward mobility, and their children are raised there. Set *Immigrants pick opportunity* to zero in the RULES tab and the advantage largely disappears.

That mechanism is Abramitzky, Boustan, Jácome & Pérez (2021), who find children of immigrants out-earn children of the US-born nationally, but not compared to children raised in the same place.

### Race

Race enters the model as **four structural penalties applied by institutions**, never as an attribute of a person. Each is calibrated to a specific published estimate and each has its own slider:

| Mechanism | Calibrated to |
|---|---|
| Inherited wealth gap | Fed Survey of Consumer Finances 2022 — median net worth: White $285k, Black $44.9k, Hispanic $61.6k, Asian $536k |
| Hiring callback gap | Quillian, Pager, Hexel & Midtbøen (2017) — White applicants get 36% more callbacks than Black and 24% more than Latino applicants on identical résumés, with no decline since 1989 |
| Health and mortality gap | CDC NCHS 2023 life tables — life expectancy 70.1 (AIAN), 74.0 (Black), 78.4 (White), 81.3 (Hispanic), 85.2 (Asian); infant mortality 10.9 vs 4.5 per 1,000 |
| Employment gap, **men only** | Chetty, Hendren, Jones & Porter (2020) — conditional on parent income, the Black–white income gap is driven entirely by men; there is no such gap between Black and white women |

Set all four to zero, start a new run, and you get the counterfactual: the same people, the same traits, the same luck, without the machinery.

| | Penalties on | Penalties off |
|---|---|---|
| White ÷ Black median peak wealth | 3.4× | 1.3× |
| White ÷ Hispanic | 2.7× | 1.1× |
| Lifespan gap, White − Black | 3.2 years | 0.5 years |
| Degree share, White / Black | 35% / 28% | 35% / 35% |

The residual 1.3× with everything switched off is not discrimination — it's immigration composition. Recent arrivals of every background start near zero wealth, and the Hispanic and Black populations here contain more of them.

**The simulated wealth gap is about half the real one** (3.4× against 6.3×). Some of that is a units mismatch — this measures individual peak lifetime wealth, the SCF measures household net worth at a moment. The rest is channels the model doesn't have: housing and lending discrimination, incarceration, school funding, and neighbourhood effects. Understating a gap is the safer direction to be wrong in, but it is still wrong.

## The thing to read before trusting any of it

**Nothing here was discovered.** Every effect is downstream of assumptions in the source. If the code says conscientiousness raises income, then it does, and the "finding" is the assumption reflected back through eighty years of compounding.

So the assumptions are exposed. The RULES tab has sixteen sliders — luck magnitude, trait/earnings coupling, heritability, inheritance, the hedonic treadmill, arrival rate, settlement bias, the arrival wage gap, undocumented share, removal pressure, and the four race mechanisms above. Move them and start a new run.

See [docs/MODEL.md](docs/MODEL.md) for the mechanics and the limitations.

## Running it

One self-contained HTML file, no build step, no dependencies.

```bash
git clone https://github.com/jadonalam/anthemis.git
cd anthemis
open index.html          # or: python3 -m http.server 8000
```

Roughly 20 ms per simulated year at 5,000 living agents.

## Design notes

- **The map is rasterised per pixel.** Each screen pixel is projected back to a longitude and latitude and looked up in a 468×256 division grid. Metro light density comes from a precomputed field over 47 real metro coordinates.
- **Annual ticks.** A log line is only written when something meaningful happens, so a life reads as ~40 events rather than 800.
- **Personality is only part of it.** Agents carry aptitude, constitution, appeal, inherited circumstance, immigration status, English proficiency, and health coverage. Traits drift with age the way measured personality does.
- **Division boundaries are Voronoi approximations** around division centroids, not real state lines. Western Kansas and the Delmarva peninsula land on the wrong side.

## Repository layout

```
index.html            the US simulation
world/index.html      the world simulation
docs/MODEL.md         US mechanics, sources, limitations
docs/WORLD.md         the world simulation's README
docs/MODEL-WORLD.md   world mechanics
```

Both are single self-contained HTML files with no build step and no dependencies.

## Not yet built

- Family-tree view across four generations
- CSV export of the completed-life archive
- State-level rather than division-level geography
- Save/load of a run seed

## License

MIT — see [LICENSE](LICENSE).

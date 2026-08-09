# Anthemis — the world simulation

An agent-based life simulation that runs 5,000 people through full lifetimes on a pixel-art world, then reports which personality traits actually predicted which outcomes.

It exists to answer a question — *which trait leads to the most successful life?* — and to demonstrate why that question is harder than it looks.

![The globe](world-globe.png)

**[Live demo](https://jadonalam.github.io/anthemis/world/)** — live once GitHub Pages is enabled

---

## What it does

Spin the globe, click a landmass, click a person. You get everything that ever happened to them, in order:

```
2007  age  6  Started school in Vasterin.
2019  age 18  Went on to university.
2023  age 22  First work: an engineer.
2029  age 28  Lost his work as an engineer.
2030  age 29  Took up the violin.
2031  age 30  Found work again as an executive.
2032  age 31  Married Nanfield Delhane.
2037  age 35  Buried father Quinric Rothing.
2037  age 35  Inherited ⌀3.6m.
```

Lives end. New ones begin. The simulation keeps a permanent archive of completed lives and correlates traits against outcomes across all of them.

![A region](world-region.png)

## What it currently reports

Over ~13,000 completed lives, five-factor personality traits against five definitions of "success":

| Outcome | Strongest personality trait | Birth circumstance |
|---|---|---|
| Wealth at death | conscientiousness, r ≈ 0.07 | **r ≈ 0.53** |
| Life satisfaction | extraversion, r ≈ 0.48 · neuroticism, r ≈ −0.41 | r ≈ 0.25 |
| Lifespan | conscientiousness, r ≈ 0.06 | ~0 |
| Occupational standing | extraversion, r ≈ 0.12 | r ≈ 0.32 |
| Children + friends | extraversion, r ≈ 0.41 · agreeableness, r ≈ 0.19 | ~0 |

There is no single winning trait. Extraversion dominates the social and emotional outcomes; conscientiousness quietly wins the material and biological ones; and for wealth specifically, **who you were born to outweighs every trait combined.** That is the finding, not a bug.

The FINDINGS tab reports variance explained alongside correlation, because that is the honest column — even the winning trait accounts for single-digit percentages of most outcomes. A toggle holds region constant, separating *who you are* from *where you started*.

## The thing you should read before trusting any of it

**Nothing here was discovered.** Every effect is downstream of assumptions written into the source. If the code says conscientiousness raises income, then conscientiousness raises income, and the simulation "finding" is just the assumption reflected back through eighty years of compounding.

So the assumptions are exposed. The RULES tab has seven sliders:

| Rule | What it controls |
|---|---|
| How much is luck | Scales every random draw — pay swings, accidents, windfalls, returns |
| Personality → earnings | Strength of trait/income coupling |
| Birth → earnings | Strength of circumstance/opportunity coupling |
| Trait heritability | Share of a child's personality drawn from parents |
| Wealth passed down | Share of a parent's estate reaching children |
| Hedonic treadmill | How fast mood returns to baseline after anything happens |
| Satisfaction is relative | Whether contentment tracks absolute wealth or rank against neighbours |

Set *Personality → earnings* to zero, start a new world, and conscientiousness stops predicting wealth entirely. The model's value is in watching the answer move as you argue with its premises — not in the answer itself.

See [MODEL-WORLD.md](MODEL-WORLD.md) for the mechanics.

## Running it

It's one self-contained HTML file with no build step and no dependencies.

```bash
git clone https://github.com/jadonalam/anthemis.git
cd anthemis
open world/index.html          # or: python3 -m http.server 8000
```

The only external resource is the Google Fonts stylesheet; it degrades to system fonts offline.

## Deploying

The included workflow publishes to GitHub Pages on every push to `main`. Enable it under **Settings → Pages → Source → GitHub Actions**.

## Design notes

- **The world is not Earth.** Nine invented regions on a noise-generated planet. Assigning an "opportunity index" to a real place would be making a claim about real people.
- **The globe is rasterised per-pixel.** Each screen pixel is un-projected back onto the sphere and looked up in a 288×144 land grid — which is why it looks hand-placed rather than smooth.
- **Annual ticks.** Roughly 15 ms per simulated year at 5,000 living agents. A log line is only written when something meaningful happens, so a life reads as ~35 events rather than 800.
- **Personality is only half the model.** Agents also carry aptitude, constitution, appeal, and inherited circumstance. Traits drift with age the way measured personality does: conscientiousness rises, neuroticism falls, openness declines after midlife.

## Not yet built

- Family-tree view, to watch advantage compound across four generations
- CSV export of the completed-life archive, for running your own regressions
- Save/load of a world seed

## License

MIT — see [LICENSE](../LICENSE).

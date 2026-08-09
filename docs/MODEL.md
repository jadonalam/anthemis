# The model

Everything below is an assumption. Where one is grounded in published data it says so; where it is a guess made to keep the simulation stable, it says that too.

## Geography

Nine Census divisions. Each cell of a 468×256 longitude/latitude grid is assigned to the nearest division centroid (with longitude scaled by cos 38° so distances are roughly true). This is a Voronoi approximation, not real state boundaries — western Kansas lands in West North Central only after centroid nudging, and the Delmarva peninsula goes to Middle Atlantic rather than South Atlantic. The coastline is a 66-point polygon; the Great Lakes are five polygon holes. Alaska and Hawaii are insets, both counted as Pacific.

### Division parameters

| Field | Source |
|---|---|
| Median household income | Census ACS / CPS 2024, approximated to division level |
| Life expectancy | CDC NCHS state life tables, aggregated |
| Foreign-born share | Census ACS 2024 |
| Population share | Census 2024 |
| Degree attainment | Census ACS 2024 |
| Cost of living | BEA regional price parities, approximated |
| Health coverage | KFF / Census uninsured rates, approximated |
| Upward mobility | Chetty et al. rank-rank estimates, approximated to division level |

Individual earnings are modelled as 0.62 × the household median. Division-level aggregation loses most of what the mobility literature actually measures, which is commuting-zone variation — so the settlement effect here is weaker than the real one.

## A person

Five-factor personality (openness, conscientiousness, extraversion, agreeableness, neuroticism), each ~N(50,15), plus aptitude, constitution, and appeal. Plus `origin`, a single number combining parental wealth, parental education, and division opportunity — measured on a national scale, not against the local median.

Traits drift with age: conscientiousness and agreeableness rise, neuroticism falls, openness declines after midlife. This follows the maturity principle from longitudinal personality research.

A child's trait = `heredity × midparent + (1 − heredity) × population draw + noise`, heredity defaulting to 0.50.

## Immigration

Fourteen origin streams, weighted to approximate recent arrival composition. Each carries its own degree share, English proficiency, and undocumented share — Mexican and Central American streams have degree shares near 10%, Indian near 75%. Modelling "immigrants" as one group would hide almost everything interesting, so the model doesn't.

**Settlement.** Arrivals over-select divisions with high foreign-born presence and high upward mobility. This is the Abramitzky–Boustan mechanism and it is the only thing generating the second generation's advantage. The `settleBias` slider controls its strength.

**Credentials.** A foreign degree is discounted for job access on arrival and revalued over roughly eight years.

**Wages.** New arrivals start 30% below comparable US-born pay (46% without papers), plus a penalty scaled to English proficiency. The gap closes on an exponential with an 11-year time constant but does not fully close. The second generation starts with no gap at all.

**Status.** Undocumented workers are excluded from licensed occupations, are mostly uninsured, and face removal pressure. Lawful residents can naturalize after five years.

**Departure.** Return migration is heaviest in the first years and falls off; family ties suppress it. The foreign-born population can shrink.

**Health.** Arrivals get a constitution bonus and a mortality discount, representing the well-replicated immigrant mortality paradox — foreign-born Americans out-live the US-born despite lower income.

## Work and money

Thirty-two occupations, each with a pay multiple of the division median, an education requirement, trait weights, occupational risk, prestige, and a variance factor. High-variance work (founder, musician, actor) pays many multiples of median or nothing.

```
income = division_median × job_multiple × skill × economy × noise × arrival_factor
```

Spending is not capped by income — retirees and the unemployed draw down savings, which is what stops wealth compounding without limit. The savings rate lands near 4% of income at the median, rising with income and conscientiousness.

## Health, coverage and mortality

Base annual mortality is Gompertz. Modifiers: current health, division healthcare reach, occupational risk, wealth measured against local costs, conscientiousness (protective) and neuroticism (harmful), social isolation, having a partner, and a 24% penalty for being uninsured.

Coverage depends on age (Medicare at 65), immigration status, and whether a job pays above a threshold — employer-linked, as it is in the US. A serious illness produces a bill; uninsured bills are several times larger and can push a person into medical debt.

## Mood and satisfaction

```
setpoint = 52 + 0.19 × (extraversion − 50) − 0.25 × (neuroticism − 50)
mood     = setpoint + shocks + relative wealth + absolute wealth
           + social + health + purpose + noise
```

Event shocks decay 45% per year toward the setpoint — the hedonic treadmill. Without it, wealth trivially wins every run. Wealth enters satisfaction mostly through rank within division, not absolute amount.

## Race

Race is modelled as four structural penalties applied by institutions, not as an attribute of a person. Each maps to one slider and each is calibrated to a published estimate.

**Inherited wealth.** The wealth a person is born into is scaled by their group's median household net worth relative to White households (SCF 2022). This enters three places: the `origin` term at birth, the rate at which savings compound (asset composition differs — home equity and equities versus cash), and the frequency of family transfers, since White families are roughly three times as likely to receive an inheritance or gift.

**Hiring.** Job access is penalised by the callback gap from Quillian et al. (2017): 36% for Black applicants, 24% for Latino, no decline since 1989. The penalty scales with the pay level of the job.

**Health.** Adult mortality multipliers are derived from CDC 2023 life expectancy at birth. Infant mortality and the uninsured rate are set separately from CDC and KFF figures. The Hispanic advantage is deliberately kept small here, because most of the real Hispanic mortality advantage is immigrant selection, which the model already handles through the first-generation health bonus — setting both at full strength would double-count.

**Employment, men only.** Chetty et al. (2020) find the Black–white income gap conditional on parent income is entirely a male gap. So the extra job-loss risk, the slower re-hiring, and the wage penalty apply only to men, and only for the Black and Native American categories.

Race is assigned at birth from parents, or by population share for the founding cohort, or from origin stream for immigrants. Partnering is assortative at roughly the real US rate (~19% of newlyweds marry out). Children of two different-race parents become Multiracial 42% of the time and otherwise take one parent's category.

## Statistics

Pearson correlations over archived lives that reached 30, recomputed when the archive grows by more than 150. The within-division toggle z-scores predictors and outcomes inside each division before pooling, isolating trait effects among people who started in the same place. Wealth is log-transformed first.

## Known limitations

- **The racial wealth gap comes out about half the real size** — 3.4× against 6.3×. Partly a units mismatch (individual peak lifetime wealth versus household net worth at a point in time), partly missing channels: housing and lending discrimination, incarceration, school funding, neighbourhood effects.
- **Groups below about 2% of the population cannot be simulated at 5,000 agents.** Native American results rest on 30–70 completed lives and are noise. The category also thins over long runs, because a small group with a high out-marriage rate loses members to other categories faster than it gains them. That dynamic is real; its severity here is an artifact of sample size.
- **Asian outcomes come out below the SCF figure** because the model's Asian population is heavily first-generation, carrying the arrival wage gap and zero starting wealth. Published household statistics include long-established households.
- Trait effects on income are authored, not estimated. The magnitudes are plausible, not fitted.
- Division-level geography is far too coarse for the mobility literature it borrows from.
- No student debt, housing market, incarceration, disability, or unpaid labour.
- No policy dynamics: immigration rates and enforcement are sliders, not responses to conditions.
- Same-sex partnerships occur at a low fixed rate and cannot produce children.
- The archive caps at 14,000 lives, so very long runs over-sample recent decades.
- Life expectancy runs about two years below the real US figure.

# The model

Everything below is an assumption. Where an assumption is loosely grounded in published research it says so; where it is a guess made to keep the simulation stable, it says that too.

## An agent

| Field | Range | Notes |
|---|---|---|
| `open` `consc` `extra` `agree` `neuro` | 1–99 | Five-factor personality, drawn ~N(50, 15) |
| `apt` | 1–99 | General aptitude |
| `vigor` | 1–99 | Health endowment at birth |
| `appeal` | 1–99 | Affects partnering only |
| `origin` | ~0.1–1.5 | Birth circumstance: parental wealth, parental education, regional opportunity |

`origin` is deliberately measured on a **global** scale rather than against the local median. An earlier version scored it locally, which produced the nonsense result that being born advantaged predicted dying younger — the local scale inflated in poor regions.

## Personality drift

Traits are not fixed. Between ages 15 and 70, conscientiousness and agreeableness rise, neuroticism falls, openness declines after midlife, extraversion declines slightly after 50. This follows the maturity principle from longitudinal personality research. Large negative events also push neuroticism up.

## Heritability

A child's trait = `heredity × midparent + (1 − heredity) × population draw + noise`, with `heredity` defaulting to 0.50. This lands roughly in the range twin studies report for five-factor traits.

## Education and work

At 18 the odds of higher education are driven by `origin`, aptitude, and conscientiousness. Education gates job access: postgraduate work starts a career at 25, a degree at 22, a trade at 20, nothing at 18.

Thirty-two occupations each carry a pay multiple of the regional median, an education requirement, trait weights, an occupational risk factor, a prestige score, and a variance factor. High-variance work (founder, musician, actor) can pay many multiples of median or nothing at all — capital makes gambling on it easier, so `origin` raises the odds of entering it.

## Income

```
income = regional_median × job_multiple × skill × regional_economy × noise
skill  = 1 + f(conscientiousness, aptitude, extraversion, experience) − f(neuroticism)
```

Savings rate rises with conscientiousness. Positive balances earn a volatile return; negative balances compound at 7%.

## Health and mortality

Base annual mortality is Gompertz: `0.00006 × e^(0.087 × age)`, which yields a life expectancy at 30 of roughly 77 years. Modifiers:

- current health, regional healthcare reach, epidemics, unrest
- occupational risk
- wealth, scaled against local costs — the largest single modifier
- conscientiousness (protective) and neuroticism (harmful), the most replicated personality–longevity finding
- social isolation raises mortality; having a partner lowers it

Infant mortality is applied separately and scales with regional healthcare.

## Mood and satisfaction

```
setpoint  = 52 + 0.19 × (extraversion − 50) − 0.25 × (neuroticism − 50)
mood      = setpoint + shocks + relative wealth + absolute wealth
            + social + health + purpose + noise
```

Event shocks decay 45% per year toward the setpoint — the hedonic treadmill. Without this, wealth trivially wins every run and the simulation answers its own question.

Wealth enters satisfaction mostly through **rank within region**, not absolute amount. The `relative` rule slides between the two.

## Relationships

Partnering draws from a per-region index of eligible singles, rebuilt annually, with drive peaking in the mid-twenties and scaled by appeal, extraversion, agreeableness, wealth, and regional traditionalism. Separation odds rise with combined neuroticism and fall with agreeableness and traditionalism; assets are split evenly.

Fertility peaks around 27, falls with regional opportunity (the demographic transition), rises with traditionalism, and is damped by a soft global carrying capacity. Populations settle near 5,000–5,500 and regions diverge on their own — high-opportunity regions shrink and are refilled by migration.

## Events

**Personal** events fire annually with trait-weighted probabilities: promotion, redundancy, burnout, windfalls, illness, accidents, betrayal, migration, career changes, friendship gained and lost, taking up an art.

**Regional** events fire at a rate set by each region's volatility: booms, recessions, epidemics, unrest, discoveries, reforms, failed harvests. They modify the local economy, mortality, and mood for everyone living there.

## Statistics

Correlations are Pearson, computed over archived lives that reached age 30, recomputed when the archive grows by more than 150. The within-region toggle z-scores both predictors and outcomes inside each region before pooling, which removes between-region variance and isolates trait effects among people who started in the same society.

Wealth is log-transformed before correlating, since its distribution is heavily right-skewed.

## Known limitations

- Trait effects on income are authored, not estimated from data. The magnitudes are plausible but not fitted.
- There is no education quality, no discrimination, no unpaid labour, no disability, and no class mobility mechanism beyond wealth and schooling.
- Regions have fixed cultural parameters that never change, apart from opportunity and healthcare drifting upward via reform events.
- Same-sex partnerships occur at a low fixed rate and cannot produce children.
- The archive is capped at 14,000 lives; older records are dropped, so very long runs sample recent centuries more heavily.

# Movie Industry Analysis: Is a Proven Lead Actor or a Proven Director Worth the Money?

I used Python to test whether movies with a proven lead actor or a proven director earn a better return on their budget than comparable movies without one, and which of the two matters more. I combined box-office data for 1.56 million movies from TMDB with cast and director credits from IMDb, cleaned it down to 7,055 feature films with reliable financials, built a track record for every lead actor and director, and compared returns at similar budgets.

**Tools:** Python (pandas, pyarrow, statsmodels, matplotlib) · Jupyter

## Key takeaways

- **Under $30M, proven talent makes no measurable difference.** Movies with and without a proven lead actor or director turn a profit at about the same rate (63–77%).
- **In the $30–75M range, a proven lead actor is the biggest lever.** Movies with one are profitable 68–71% of the time vs. 56–57% without, and earn a 33% higher revenue multiple after controls.
- **Across all budgets, a proven director is the more reliable bet.** A proven director is linked to a 6.7% higher revenue multiple; a proven lead actor's overall effect (+2.3%) is not distinguishable from zero.
- **Directors with well-reviewed track records show the strongest effect:** +22% when their earlier films average 7.0+ on IMDb.
- **Talent is an edge, not a guarantee.** Budget, era, genre, language and talent together explain only about 7% of the variation in returns.

## Key terms

| Term | Meaning |
|---|---|
| **Lead actor** | The top-billed actor of a movie |
| **Proven lead actor** | A lead actor with 3+ earlier feature films **and** 2+ earlier profitable films |
| **Proven director** | A director with 3+ earlier feature films **and** 1+ earlier profitable film |
| **Proven talent** | The movie has a proven lead actor, a proven director, or both |
| **Talent group** | *Neither* · *Director only* · *Lead actor only* · *Both* |
| **Revenue multiple** | Worldwide box office ÷ production budget |
| **Profitable** | Box office exceeded the production budget |

## Findings

### 1. Most of the data isn't usable

![Cleaning funnel](images/02_cleaning_funnel.png)

Only 1.2% of TMDB's 1.56 million movies report both a budget and a revenue figure, and many of those numbers are wrong: a quarter list a budget of $150 or less, like *Housesitter* (1992) at "$26." After keeping released feature films from 1970–2024 with a matching IMDb ID and at least $1M in budget and revenue, 7,055 movies remained.
→ [`01_data_exploration.ipynb`](notebooks/01_data_exploration.ipynb) · [`02_cleaning_and_merge.ipynb`](notebooks/02_cleaning_and_merge.ipynb)

### 2. Box-office returns are extremely uneven

![Revenue multiple distribution](images/02_roi_distribution.png)

The median movie grossed 1.94× its budget, but 29% didn't earn their budget back at the box office. A few micro-budget hits returned 85–225× (*Saw*, *Rocky*), so I compared medians and the share of profitable movies instead of averages.
→ [`02_cleaning_and_merge.ipynb`](notebooks/02_cleaning_and_merge.ipynb)

### 3. Proven talent goes to bigger budgets

![Talent group by budget tier](images/03_talent_by_budget_tier.png)

44% of movies have a proven director and 67% have a proven lead actor. Proven talent is concentrated in expensive films: the median budget rises from $6.5M (*Neither*) to $32.75M (*Both*), and 64% of $75M+ movies have both. Comparing talent groups without accounting for budget would mostly measure budget.
→ [`03_track_record_features.ipynb`](notebooks/03_track_record_features.ipynb)

### 4. Talent pays off only once budgets get big

![Share of profitable movies by budget tier and talent group](images/04_profitable_by_tier_and_talent.png)

Across all movies, the four talent groups are profitable 69–72% of the time, which suggests talent doesn't matter. Within budget tiers the picture changes. Under $30M, the groups are still within a few points of each other. At $30–75M, movies with a proven lead actor are profitable about 12 points more often. Above $75M, every group with proven talent beats *Neither* by 9–13 points, although that comparison rests on only 30 *Neither* movies.
→ [`04_analysis.ipynb`](notebooks/04_analysis.ipynb)

### 5. Overall, the director matters more than the lead actor

![Estimated effect of proven talent](images/04_talent_effects.png)

I estimated both effects at the same time in a regression that holds budget, release decade, genre and language constant. A proven director is linked to a 6.7% higher revenue multiple (95% CI +0.6% to +13%); a proven lead actor to +2.3% (CI −4.5% to +9.6%), which isn't distinguishable from zero. Both raise the chance of being profitable by about 3 percentage points. The director result holds under a stricter lead-actor rule and grows to +22% when "proven" means a record of well-reviewed films.
→ [`04_analysis.ipynb`](notebooks/04_analysis.ipynb)

### Other findings

| Question | Finding |
|---|---|
| Does the lead-actor effect depend on budget? | Yes. It is concentrated in the $30–75M tier (+33% revenue multiple, CI +12% to +58%) and not significant in other tiers. → [`Notebook`](notebooks/04_analysis.ipynb) |
| Do acclaimed lead actors help? | Not clearly. Lead actors whose earlier films average 7.0+ on IMDb (3% of movies) show +9.5%, with a confidence interval that includes zero. → [`Notebook`](notebooks/04_analysis.ipynb) |
| How current is the data? | Released movies run through December 2026, but I stopped at 2024 because recent films may still be earning. → [`Notebook`](notebooks/01_data_exploration.ipynb) |
| Can TMDB be linked to IMDb? | 62% of movies with financial data have an IMDb ID, and 98.8% of those IDs match IMDb's files. → [`Notebook`](notebooks/01_data_exploration.ipynb) |

## Recommendations

Based on these results, here is how I would think about casting and hiring from a studio's point of view:

1. **Don't pay a premium for names on small films.** Under $30M, proven talent didn't change profitability; concept and genre appear to matter more.
2. **For $30–75M productions, prioritize the lead actor.** This is the tier where a proven lead is linked to the largest gain, about 12 points in profitability.
3. **When choosing a director, look at the quality of their past work, not just their hits.** Directors with well-reviewed earlier films showed the strongest effect in the analysis.
4. **Treat talent as an edge, not insurance.** Even with proven talent, most of the variation in returns is unexplained, and about 3 in 10 movies still don't earn back their budget.

## How I approached it

A few decisions that shaped the results:

- **Setting a minimum budget and revenue.** Many reported figures were placeholders or typos. I tested cutoffs of $10K, $100K and $1M (8,801, 8,245 and 7,055 movies) and used $1M, since raising the cutoff removed mostly junk rather than real films.
- **Counting only earlier films.** A track record for a 2010 movie uses only films released before 2010. Including the movie itself would leak the result into the feature.
- **Measuring experience from all of IMDb.** If experience counted only films with box-office data, many directors would look inexperienced. I counted earlier feature films from IMDb's full catalog and used box-office data only to count earlier profitable films.
- **Raising the bar for lead actors.** Actors make more films than directors, so with one earlier hit 75% of movies would have had a "proven" lead actor and there would be no real comparison group. I required two.
- **Comparing within budget tiers.** The raw comparison showed almost no difference between talent groups, because proven talent is concentrated in mid-budget films that are less often profitable. Splitting by budget, and controlling for it in the regression, revealed the effect.
- **Trying to break the result.** I re-ran the analysis with a stricter lead-actor rule (3+ earlier hits) and with quality-based definitions (earlier films averaging IMDb 7.0+). The director effect held in all three versions.

## Data and method notes

- **Sources:** [Full TMDB Movies Dataset](https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies) on Kaggle (budget, revenue, release date, genres, IMDb ID) and the [IMDb Non-Commercial Datasets](https://developer.imdb.com/non-commercial-datasets/) (`title.basics`, `title.principals`, `title.crew`, `title.ratings`), joined on the IMDb ID.
- **Box office isn't studio profit.** Revenue is worldwide box office, of which studios keep roughly half, and marketing isn't included in budgets. "Profitable" here means box office exceeded production budget.
- **Association, not causation.** Studios attach proven talent to projects they already expect to succeed, which can inflate these effects.
- **Survivorship bias.** Box-office figures are mostly reported for wider releases, so small films that flopped are underrepresented.
- **Track-record coverage.** Earlier profitable films can only be counted from 1970 onward and where financials exist, so some records are understated. Films from the same calendar year are excluded because IMDb doesn't give release order within a year.
- **Remaining data errors.** A few slip through filtering (e.g. *The Book of Mormon*, a stage musical, lists its Broadway gross as revenue). Using medians limits their impact.

## Repository structure

```
├── notebooks/
│   ├── 01_data_exploration.ipynb        data size, quality and coverage
│   ├── 02_cleaning_and_merge.ipynb      cleaning funnel, ROI, IMDb credits
│   ├── 03_track_record_features.ipynb   proven lead actor and director definitions
│   └── 04_analysis.ipynb                tier comparison, regression, robustness checks
├── images/          charts used in this README
└── data/            raw and processed data (not tracked)
```

To reproduce, install the packages (`pip install pandas pyarrow statsmodels matplotlib jupyter`), download the data files above into `data/`, and run the notebooks in order.

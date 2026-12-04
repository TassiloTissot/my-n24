# Power analysis from pilot data

**The question:** If a project continues only after a promising pilot, how much power does the main study really have?

## What you see
The histogram shows the true power of the main studies that go ahead, after each was sized for 80% power from its own pilot. Cards give the share of pilots that stop, the median true power, the share of studies under 50% power and the median sample size. The "aha": plans for "80% power" often deliver far less, because a small pilot is a noisy estimate of the effect and continuing only on promising pilots favours the overestimates.

## The model
- Each pilot (fixed seed, 500 to 1,000 pilots): two groups of n, normal data with SD 1, true mean difference d; observed d = mean difference / pooled SD.
- The project stops when observed d is not above the threshold (or not positive).
- Otherwise main-study n per group = ceil(2*((1.96 + 0.8416)/d_observed)^2).
- Computed: true power of that study = 1 - Phi(1.96 - d*sqrt(n/2)) + Phi(-1.96 - d*sqrt(n/2)).
- Simulated: the pilots. Computed: the power of each main study.

## The evidence
- Albers, C., & Lakens, D. (2018). When power analyses based on pilot data are biased: Inaccurate effect size estimators and follow-up bias. *Journal of Experimental Social Psychology*, 74, 187-195. https://doi.org/10.1016/j.jesp.2017.09.004 — confirmed in the abstract (preprint version via Crossref): sizing a study from pilot effect sizes, and following up on pilots only when the implied sample size is feasible, produces follow-up bias and underpowered main studies. A threshold on d is this page's simple stand-in for that rule. No number is attributed.

## Number check (try these settings; the page must show this)
| Settings | Card / chart | Must show |
|---|---|---|
| defaults (d .3, n 20, threshold .3) | Median power of main studies | 37% |
| defaults | Main studies under 50% power | 70% |
| defaults | Pilots that stop the project | 51% |
| d .5, n 60, threshold .3 | Median power of main studies | 75% |
| d 0, n 20, threshold .3 | Median power of main studies | 5% |
| d 0 (independent check) | power of any main study | 5%: Python 2*Phi(-1.96) = 0.0500; and for d .5 with 64 per group the power formula gives 0.807, matching the 80% design |

## Extend it (pick one; each is one prompt for the AI)
1. Easy: "Add a card with the average pilot d among the pilots that continue, next to the true d."
2. Medium: "Add a slider for the maximum main-study sample size researchers can afford and drop pilots whose planned sample is above it."
3. Harder: "Add a second strategy that plans the main study from the lower bound of the 80% confidence interval of the pilot d, and compare its power histogram."

## Limits of this simulation
- Pilot feasibility (can we recruit, run the procedure, measure?) is a different job from effect-size estimation. This page treats the pilot only as an effect-size estimate; a small pilot can be perfectly fine for feasibility and still be a poor basis for sizing a study.
- Two-group design, equal SD, two-sided alpha .05, normal approximation, plain Cohen's d (the paper also compares other estimators).
- The follow-up rule is a threshold on pilot d, a simplification of the feasibility-based rule in the paper; only 500 to 1,000 pilots, so percentages wobble by a few points.

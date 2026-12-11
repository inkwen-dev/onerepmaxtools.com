# Worked examples: from a completed set to a loadable weight

The examples below use fictional inputs. They show how the calculator's current model connects its numbers; they do not recommend a weight for a real training session. For a personal calculation, enter your own completed set in the [calculator](https://onerepmaxtools.com/).

## Example 1: 100 kg for 3 reps

Using Epley, the calculator estimates:

```text
100 × (1 + 3 / 30) = 110 kg
```

Other formulas give different outputs for the same fictional set:

| Formula | Estimate shown by OneRepMaxTools |
| --- | ---: |
| Epley | 110.0 kg |
| Brzycki | 105.9 kg |
| Lander | 107.2 kg |
| Lombardi | 111.6 kg |
| Mayhew | 114.0 kg |
| O’Conner | 107.5 kg |
| Wathen | 109.0 kg |

These are model outputs, not seven measurements of the lifter and not an error range. The formula page on the website explains the equations and the study context.

[Open the same set with Epley](https://onerepmaxtools.com/?w=100&r=3&u=kg&f=Epley) · [Compare the formulas](https://onerepmaxtools.com/1-rep-max-formula/)

## Example 2: 80% and the plates that fit

Eighty percent of the 110 kg estimate is:

```text
110 × 0.80 = 88 kg target
```

With the site's default 20 kg bar and standard kilogram plates, its current plate solver returns 87.5 kg, which is 0.5 kg under the target. The example assumes the selected plates are available in sufficient quantity. It is not a recommendation to load 87.5 kg.

[Open the percentage chart](https://onerepmaxtools.com/1-rep-max-chart/) · [Open the plate calculator with an 88 kg target](https://onerepmaxtools.com/plate-calculator/?weight=88&unit=kg&bar=20)

## Example 3: RPE 8 on 100 kg for 5 reps

The site's RPE model converts RPE to estimated reps in reserve with `RIR = 10 − RPE`. In this example:

```text
RPE 8 → estimated RIR 2
5 completed reps + 2 estimated reps in reserve = 7 model reps
Epley: 100 × (1 + 7 / 30) = 123.3 kg estimated 1RM
```

RPE is a lifter's judgment, not a sensor reading. The result inherits uncertainty from both that judgment and the formula.

[Open the same RPE example](https://onerepmaxtools.com/rpe-calculator/?w=100&r=5&rpe=8&u=kg)

## Example 4: one completed rep

When the input is one completed rep, the calculator returns the weight entered. No rep-based extrapolation is needed. This still does not verify the lift's technique or turn the entry into a competition record.

## Example 5: a loadable warm-up illustration

For an 87.5 kg working-weight input, the website's adjustable example ramp uses 40% × 5, 60% × 3, 75% × 2, and 85% × 1. With the default 20 kg bar and plate set, the loadable examples are 35 kg, 52.5 kg, 65 kg, and 72.5 kg. The targets are rounded down by the site's plate solver. This is a configurable illustration, not a prescribed warm-up.

## How these values were checked

The values above were checked against the current OneRepMaxTools calculator on 2026-12-11. If a live calculator output changes after a product update, report the changed input and result so this example can be reviewed.

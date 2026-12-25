# Venture dilution model

## Visual analysis

![Scenario analysis](scenario-chart.svg)

A 2m investment at 8m pre-money gives 20% initial ownership. A subsequent 25% dilution reduces it to 15%.

[Calculation code](analysis.py)


Estimate ownership and gross exit proceeds for an illustrative equity investment.

## Run
Run python3 analysis.py. Change the pre money value, investment, dilution and exit value to explore other assumptions.

## Method
Initial ownership equals investment divided by post money value. A $2m investment at $8m pre money buys 20%. A later 25% dilution reduces the stake to 15%. At a $20m exit, gross proceeds are $3m.

## Limits
Fictional ordinary equity, excluding preferences, fees, taxes and follow on investment. Actual terms can change proceeds.

## Research interpretation

**Working view.** Entry ownership and later dilution jointly determine gross exit proceeds.

**Evidence and calculation.** A fictional 2m investment at 8m pre-money buys 20%. A subsequent 25% dilution reduces the stake to 15%, worth 3m at a 20m equity exit.

**Counterargument.** Liquidation preferences, option pools and follow-on capital can change proceeds materially.

**Decision and monitoring.** Request the fully diluted cap table and preference waterfall before underwriting a real return.

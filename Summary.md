# Results & Conclusion

## What We Found

We worked with 35,040 records of energy and emissions data from a steel plant, sampled at 15-minute intervals over roughly a year. The main takeaway was that CO2 emissions depend less on production volume and more on *when* production happens. The same amount of steel made during off-peak weekend hours produces noticeably less CO2 than during peak weekday hours, because grid carbon intensity and load profiles shift throughout the week.

## Model Performance

We built three regression models to predict CO2 from operational inputs like energy use, power factor, reactive power, load type, and hour of day.

| Model             | R²     | MAE      | RMSE     |
|-------------------|--------|----------|----------|
| Lasso             | 0.982  | 0.00131  | 0.00216  |
| Random Forest     | 0.993  | 0.00010  | 0.00134  |
| Gradient Boosting | 0.990  | 0.00011  | 0.00160  |

Random Forest gave the best accuracy (R² = 0.993). Feature importance showed that Usage kWh accounts for ~99.5% of the prediction, but lagging power factor and reactive power still matter as secondary levers we can actually control.

## Schedule Optimisation

We used linear programming to redistribute the same weekly production (17,810 kWh) across 168 hourly slots, minimising total CO2. The solver converged and gave us a schedule that pushes heavy loads into low-CI windows.

- Baseline: 7.77 tCO2/week
- Optimised: 7.35 tCO2/week
- Weekly saving: 0.42 tCO2 (5.4%)
- Annual saving: 21.7 tCO2
- CBAM saving: EUR 1,736/year

This is a pure scheduling change with zero capex.

## Recommendations

Combining LP output with heuristic strategies, we got a bigger picture of total savings:

| Rank | Action | CO2 Saved (tCO2/yr) | CBAM Saving (EUR/yr) | Capex (EUR) | Payback |
|------|--------|---------------------|----------------------|-------------|---------|
| 1 | Cut peak weekday heavy load by 30% | 81.4 | 6,512 | 0 | Immediate |
| 2 | Move 50% of max load to weekend off-peak | 37.7 | 3,017 | 0 | Immediate |
| 3 | LP schedule optimisation | 21.7 | 1,736 | 0 | Immediate |
| 4 | Power factor correction (max load) | 10.9 | 872 | 25,000 | ~29 months |

The top three cost nothing to implement. The fourth one (PF correction capacitors) pays for itself in about 29 months, which is reasonable for most plants.

## Bottom Line

EU CBAM kicks in from 2026, and Indian steel exporters will have to pay for every tonne of CO2 embedded in exports. Our analysis shows that a facility like this one can save around EUR 12,000 per year in CBAM charges just by rescheduling production and fixing power factor issues. No new equipment, no process changes. The data for this already sits in most plant SCADA systems, it just needs the right analytical layer on top.

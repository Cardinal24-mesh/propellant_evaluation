# Project 3: Fuel Comparison and Sensitivity Study

Ranks four LOX-based propellant pairs (RP-1, methane, hydrogen, ethanol) using the Project 2 CEA dataset, and measures which design parameters matter most for performance.

All results are simulated, ideal-equilibrium, vacuum-performance numbers. They are not predictions of real engine performance.

## Questions

1. Which fuel is best, and does the answer change with the criterion (Isp vs. density impulse)?
2. How much do chamber pressure, expansion ratio and mixture ratio each change performance?

## Method

- Data: `propellant_sweep.csv` from Project 2 (5,120 simulated points from NASA CEA via rocketcea).
- Reference condition for the ranking: 70 bar chamber pressure, expansion ratio 40.
- Density impulse = vacuum Isp x bulk propellant density, in s kg/L. Bulk density of the mix is
  `(1 + MR) / (MR / rho_ox + 1 / rho_fuel)`.
- For each pair, two optima were found at the reference condition: the O/F that maximises Isp, and the O/F that maximises density impulse.
- Sensitivity: peak Isp (best O/F at each condition) was tracked across chamber pressure and expansion ratio, and summarised as an elasticity (the percent change in Isp for a 1 % change in the input, from a log-log fit). The cost of running 10 % off the optimum O/F was also measured.

### Propellant densities

| Propellant | Density (kg/m^3) | Condition | Source |
|---|---|---|---|
| LOX | 1141 | normal boiling point (~90 K) | [source] |
| RP-1 | 810 | ~15-20 C | [source] |
| Liquid methane | 422 | normal boiling point (~111 K) | [source] |
| Liquid hydrogen | 71 | normal boiling point (~20 K) | [source] |
| Ethanol | 789 | 20 C | [source] |

## Results (70 bar, expansion ratio 40)

| Propellants | Peak Isp (s) | O/F at peak Isp | Peak density impulse (s kg/L) | O/F at peak density impulse | Rank by Isp | Rank by density impulse |
|---|---|---|---|---|---|---|
| LOX/H2 | 455.1 | 4.84 | >= 184.5 * | >= 8.00 * | 1 | 4 |
| LOX/CH4 | 368.5 | 3.39 | 308.3 | 4.02 | 2 | 3 |
| LOX/RP-1 | 358.2 | 2.73 | 369.2 | 2.89 | 3 | 1 |
| LOX/Ethanol | 346.1 | 1.88 | 342.7 | 1.96 | 4 | 2 |

![Isp and density impulse vs mixture ratio](results/fig_isp_vs_density_impulse.png)

**Findings**

- The rankings flip. Hydrogen has the highest Isp but ranks last on density impulse, because its low density means a given tank volume holds little propellant mass. RP-1 ranks first on density impulse.
- Ethanol outranks methane on density impulse in this dataset, although it has the lowest Isp.
- Density impulse peaks at a higher O/F than Isp for every pair, because the oxidizer is denser than the fuel.

### Sensitivity

| Propellants | Isp gain, expansion ratio 4 to 150 | Isp gain, 10 to 300 bar | Elasticity, expansion ratio | Elasticity, pressure | Isp loss at 10 % off optimum O/F |
|---|---|---|---|---|---|
| LOX/H2 | 80.2 s | 1.4 s | 0.050 | 0.001 | 0.1 to 0.2 % |
| LOX/CH4 | 82.3 s | 6.5 s | 0.064 | 0.005 | 0.5 to 0.7 % |
| LOX/RP-1 | 81.3 s | 7.7 s | 0.065 | 0.006 | 0.5 to 0.7 % |
| LOX/Ethanol | 80.2 s | 6.7 s | 0.066 | 0.006 | 0.7 % |

![Sensitivity of peak Isp](results/fig_sensitivity.png)

- Expansion ratio dominates: about 80 s of gain across its range for every pair, against 1.4 to 7.7 s for chamber pressure.
- Mixture ratio is forgiving: running 10 % off the optimum costs under 0.75 % of Isp. Hydrogen is the flattest.
- Gains from pressure and expansion ratio shrink at the high end of their ranges (diminishing returns), so the elasticities are averages over the range.

## Limitations

- Simulated data from an ideal, equilibrium, one-dimensional model, with vacuum Isp only. Real engines reach lower values, and sea-level nozzles with high expansion ratio suffer flow separation that is not modelled.
- Density impulse is a proxy for tank volume efficiency. It ignores tank and structure mass, pressurization, cooling, handling, cost and storability.
- Densities depend on temperature and are taken from literature.
- Peak O/F values are accurate only to the grid spacing (about 0.07 to 0.26 depending on the pair).
- The study is limited to four LOX-based pairs at the sampled pressures and expansion ratios.

## Reproduce

1. Run the Project 2 notebook to produce `propellant_sweep.csv`, or use the copy in `project2_explorer/data/`.
2. Run `notebooks/project3_fuel_comparison.ipynb`.

Outputs: `fuel_ranking.csv`, `sensitivity_pc_eps.csv`, `sensitivity_mr.csv` and the two figures.

## References

- S. Gordon and B. J. McBride, NASA RP-1311 (NASA CEA), and the rocketcea package
- G. P. Sutton and O. Biblarz, *Rocket Propulsion Elements*
- [density sources]

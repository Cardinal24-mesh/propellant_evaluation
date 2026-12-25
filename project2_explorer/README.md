# Propellant Sweep Dataset

Simulated rocket engine performance for four propellant pairs, generated with NASA CEA through the `rocketcea` Python package. Part of Project 2 (propellant explorer).

**This is simulated data, not experimental data.** Every value comes from an equilibrium thermochemical calculation, not from hardware tests.

## Contents

- File: `propellant_sweep.csv`
- Rows: 5,120 (4 propellant pairs x 8 chamber pressures x 8 expansion ratios x 20 mixture ratios)
- No missing values, no duplicate rows

| Variable | Values |
|---|---|
| Propellant pairs | LOX/RP-1, LOX/CH4, LOX/H2, LOX/Ethanol |
| Chamber pressure | 10, 20, 35, 70, 100, 150, 200, 300 bar (nominal) |
| Expansion ratio (Ae/At) | 4, 8, 16, 25, 40, 60, 100, 150 |
| Mixture ratio (O/F, by mass) | 20 evenly spaced points per pair |

Mixture ratio ranges:

| Pair | O/F range |
|---|---|
| LOX/RP-1 | 1.8 to 3.4 |
| LOX/CH4 | 2.0 to 4.4 |
| LOX/H2 | 3.0 to 8.0 |
| LOX/Ethanol | 1.0 to 2.4 |

## Columns

| Column | Unit | Description |
|---|---|---|
| `propellants` | - | Pair label, e.g. LOX/RP-1 |
| `oxidizer` | - | Oxidizer name as used in rocketcea |
| `fuel` | - | Fuel name as used in rocketcea (ethanol is `C2H5OH`) |
| `MR` | - | Oxidizer-to-fuel mass ratio |
| `Pc_Pa` | Pa | Chamber pressure |
| `eps` | - | Nozzle expansion ratio, exit area / throat area |
| `Isp_vac_s` | s | Vacuum specific impulse from CEA |
| `cstar_m_s` | m/s | Characteristic velocity from CEA |
| `Tc_K` | K | Chamber (combustion) temperature from CEA |
| `gamma` | - | Ratio of specific heats in the chamber, from CEA |
| `mol_weight_kg_kmol` | kg/kmol | Molecular weight of the chamber gas, from CEA |
| `Pc_bar` | bar | Chamber pressure in bar (`Pc_Pa` / 1e5) |
| `Isp_project1_s` | s | Vacuum Isp from the Project 1 ideal-rocket calculator, using the chamber `gamma`, `mol_weight_kg_kmol` and `Tc_K` above |
| `Isp_gap_pct` | % | (`Isp_project1_s` - `Isp_vac_s`) / `Isp_vac_s` x 100 |

## How it was generated

1. Pressures were defined in bar and converted to psia for rocketcea.
2. For each combination, `get_IvacCstrTc` and `get_Chamber_MolWt_gamma` were called.
3. Outputs were converted from English units (psia, Rankine, ft/s) to SI.
4. The Project 1 estimate was computed for every row.

Software versions: rocketcea [1.2.3]
Generated with `notebooks/project2_propellant_explorer.ipynb`. Re-running them reproduces this file.

## Assumptions and limitations

- Equilibrium chemistry, ideal one-dimensional nozzle flow, no friction, heat loss, divergence loss or incomplete combustion. Real engines reach lower Isp than these values.
- Vacuum Isp only. No sea-level performance, and no flow separation effects, so high expansion ratio at low chamber pressure is not a realistic sea-level nozzle.
- `gamma` and `mol_weight_kg_kmol` are chamber values. They are the inputs to the Project 1 estimate, which assumes a constant gamma and frozen composition through the nozzle.
- Peak mixture ratios are only as precise as the grid spacing (about 0.07 to 0.26 depending on the pair). Use a finer local sweep for an exact optimum.

## Checks performed

- Isp increases with expansion ratio and with chamber pressure at every fixed mixture ratio, in all combinations.
- The Isp peak lies inside the sampled mixture ratio range for every pair, pressure and expansion ratio.
- Project 1 vs CEA: mean gap +0.8 %, range about -1.8 % to +6.1 %. The gap grows with expansion ratio and is largest for LOX/H2.
- Not validated against hardware test data.

## Suggested use

Comparing propellants, studying how performance depends on pressure and expansion ratio, and training or testing surrogate models. Do not treat the values as predictions of real engine performance.

## License and citation

License: [choose, e.g. CC BY 4.0 for the data, MIT for the code].

Please cite NASA CEA: S. Gordon and B. J. McBride, *Computer Program for Calculation of Complex Chemical Equilibrium Compositions and Applications*, NASA RP-1311, and the rocketcea package.

# Project 1: Ideal Rocket Performance Calculator

A Python calculator for ideal nozzle performance. Given chamber conditions and an expansion ratio, 
it returns c*, exhaust velocity, thrust coefficient (Cf) and specific impulse (Isp). 
Later projects reuse and compare against it.

## Usage

```bash
python ideal_rocket.py   # runs validation checks, then a demo case
```

```python
from ideal_rocket import ideal_performance

r = ideal_performance(g=1.24, mol_weight=21.9, Tc=3670.0, pc=7.0e6,
                      eps=16.0, pa=101325.0, At=0.01)
print(r["Isp_s"], r["Cf"], r["thrust_N"])
```

| Input | Unit |
|---|---|
| gamma (`g`), exhaust molecular weight (`mol_weight`) | -, kg/kmol |
| Chamber temperature `Tc`, pressure `pc` | K, Pa |
| Expansion ratio `eps` = Ae/At | - |
| Ambient pressure `pa` (0 = vacuum), throat area `At` (optional) | Pa, m^2 |

Only the standard library is needed. The demo inputs are illustrative, not CEA output for a real mixture. 
From Project 2 onward, gamma, molecular weight and Tc come from NASA CEA.

## Assumptions

Perfect gas with constant gamma and M, steady 1-D isentropic flow, 
frozen composition, no friction, heat loss, divergence loss or separation. 
Real engines reach roughly 90-98% of these ideal values, so treat results as upper bounds.

## Validation

- Isentropic table at Mach 2, gamma = 1.4: A/A* = 1.6875, p/p0 = 0.1278 (reproduced)
- ve from the energy equation equals Mach x speed of sound
- With pa = pe, Isp = ve / g0
- Vacuum Cf rises with expansion ratio

**Sutton and Biblarz, *Rocket Propulsion Elements*, 
Example 3-2** (k = 1.30, R = 345.7 J/kg-K, Tc = 2222 K, pc = 2.068 MPa, pa = 0.1013 MPa, mdot = 1 kg/s):

| Quantity | Textbook | This code |
|---|---|---|
| Velocity at 1.379 MPa | 771 m/s | 770.9 m/s |
| Temperature at 1.379 MPa | 2023 K | 2023.6 K |
| Mach number at 1.379 MPa | 0.8085 | 0.8084 |
| Exhaust velocity, optimum expansion | 1827 m/s | 1827.1 m/s |
| Thrust | 1827 N | 1827.1 N |
| Isp | 186 s | 186.3 s |

Two apparent misprints in the printed 
example: the area at 1.379 MPa is given as 658 cm^2 but 0.5072/771 gives 6.58 cm^2 (this code agrees), 
and the Mach line uses 1932 K where the temperature is 2023 K.

## Reference

G. P. Sutton and O. Biblarz, *Rocket Propulsion Elements*, Wiley.

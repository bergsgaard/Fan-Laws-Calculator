# Fan Laws Calculator

A free, browser-based calculator that predicts how a fan's **airflow, pressure and power** change when the **speed** and/or **impeller diameter** change — using the classic fan affinity laws.

👉 **Open the calculator:** https://bergsgaard.github.io/Fan-Laws-Calculator/

No signup, no installation, no network calls — everything runs locally in your browser.

---

## The formulas

With air density fixed at **ρ = 1.2 kg/m³** (standard air):

| Quantity | Law | Formula |
|---|---|---|
| Airflow | scales linearly with speed, with the cube of diameter | `Q₂ = Q₁ · (N₂/N₁) · (D₂/D₁)³` |
| Pressure | scales with the square of both | `P₂ = P₁ · (N₂/N₁)² · (D₂/D₁)²` |
| Power | scales with the cube of speed, fifth power of diameter | `W₂ = W₁ · (N₂/N₁)³ · (D₂/D₁)⁵` |

The most-used consequence: because power follows the cube of speed, a fan running at **80 % speed draws only 51 %** of full-speed power, and at **50 % speed only 12.5 %** — which is why variable-speed fans save so much energy at part load.

## What it does

- Enter the **known operating point**: airflow, pressure, power, impeller diameter and speed
- Enter the **new condition**: new speed and/or new diameter (change one or both)
- Get the **new airflow, pressure and power**, each with the percentage change
- A **speed-change cheat sheet** table with typical speed ratios (50–120 %)

## Units

All units are freely selectable and mix-and-match:

| Quantity | Options |
|---|---|
| Airflow | m³/h or cfm |
| Pressure | Pa or in. w.g. |
| Power | W or kW |
| Diameter | mm or inch |
| Speed | rpm |

Conversions used: 1 cfm = 1.699 m³/h · 1 in. w.g. = 249.089 Pa · 1 inch = 25.4 mm

## Assumptions and limits

- **Air density is fixed at 1.2 kg/m³** — density changes are deliberately excluded for simplicity.
- The fan laws assume the fan operates on the same system and follows the same point on its fan curve — i.e. the system curve is a **pure square law (P ∝ Q²)** passing through the origin.
- A fixed pressure setpoint (pressurised room, minimum duct static, back-pressure) **breaks this assumption** — in that case use the fan curve directly.
- This is an **engineering estimate for preliminary sizing**. Always verify against the fan curve, local codes and on-site measurements before purchase.

## Related tools

- **Fan Noise Calculator** — https://bergsgaard.github.io/fan_noise_calculator/
- **HVLS Fan Efficiency** — https://bergsgaard.github.io/HVLS_efficiency/

---

*Built as a single static HTML file. Hosted for free on GitHub Pages.*

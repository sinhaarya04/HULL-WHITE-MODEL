# 📈 Hull-White Model

> A short-rate lab: calibrating and simulating the Hull-White one-factor interest-rate model.

![Status](https://img.shields.io/badge/status-work%20in%20progress-yellow)
![Python](https://img.shields.io/badge/Python-planned-blue?logo=python&logoColor=white)
![Domain](https://img.shields.io/badge/domain-rates%20%2F%20fixed%20income-purple)

## 🧭 What this will be

The Hull-White model extends Vasicek with a time-dependent drift so the model fits today's term structure exactly:

$$dr_t = \left[\theta(t) - a\, r_t\right]dt + \sigma\, dW_t$$

Planned scope for this repo:

- **Calibration** — fit $\theta(t)$ to an observed yield curve; estimate $a$ (mean reversion) and $\sigma$ from market data
- **Simulation** — Monte Carlo short-rate paths and discount-factor generation
- **Pricing** — zero-coupon bonds and bond options under the model's closed-form solutions
- **Visuals** — fan charts of simulated rates vs. the fitted curve

## 🚧 Status

Work in progress — implementation not yet pushed. Watch this space.

## 🔗 Related work

See [YieldCurve](https://github.com/sinhaarya04/YieldCurve) and [BONDPRICING](https://github.com/sinhaarya04/BONDPRICING) for adjacent fixed-income projects.

# European Option Pricing — Black-Scholes & Greeks

Object-oriented Python implementation of European option pricing using the Black-Scholes closed-form formula, with analytical computation and visualization of the option Greeks.

## Context
Personal project — M2 Applied Mathematics for Finance (ISIFAR), Université Paris-Cité.

This project is the first step of a broader option pricing toolkit. Future extensions will include Monte Carlo pricing, Greeks via finite differences, and variance reduction techniques.

## Architecture

Object-oriented design with a single `EuropeanOption` class that encapsulates option parameters and exposes pricing and Greeks methods.

```python
opt = EuropeanOption(S=100, K=100, T=1, r=0.05, sigma=0.20, option_type="call")
price = opt.black_scholes_price()
delta = opt.delta()
```

## Features

### Pricing
- European call and put pricing via the Black-Scholes formula
- Call-put parity check for validation

### Analytical Greeks
- Delta (Δ) — sensitivity to spot
- Gamma (Γ) — convexity in spot
- Vega (ν) — sensitivity to volatility
- Theta (Θ) — time decay
- Rho (ρ) — sensitivity to risk-free rate

### Visualization
Greeks plotted as functions of the spot price S, with call/put curves on the same axes for direct comparison.

## Mathematical background

Under the risk-neutral measure Q, the underlying follows a geometric Brownian motion: dS_t = r·S_t dt + σ·S_t dW_t
The Black-Scholes price of a European call is: C(S, t) = S·N(d₁) - K·exp(-r·(T-t))·N(d₂)
with `d₁ = [ln(S/K) + (r + σ²/2)(T-t)] / (σ·√(T-t))` and `d₂ = d₁ - σ·√(T-t)`.

The put price follows from call-put parity: `P = C - S + K·exp(-rT)`.

## Stack
Python, NumPy, SciPy, Matplotlib

## Files
- `option_pricing.ipynb` — notebook with the `EuropeanOption` class, tests, and visualizations

## Roadmap
- [x] Object-oriented architecture
- [x] Black-Scholes closed-form pricing
- [x] Analytical Greeks (Delta, Gamma, Vega, Theta, Rho)
- [x] Greeks visualization
- [ ] Monte Carlo pricing
- [ ] Greeks via finite differences (bumping)
- [ ] Variance reduction techniques (antithetic variates, control variates)

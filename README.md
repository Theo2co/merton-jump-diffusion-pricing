# Merton Jump–Diffusion: European Call Pricing and the Implied-Volatility Smirk

Closed-form pricing of European call options under the Merton jump–diffusion model with fixed negative jumps, and recovery of the Black–Scholes implied-volatility surface to visualise the **volatility smirk**.

> Submitted as Assignment 1 of *Advanced Derivatives* (Prof. Elena Perazzi, EPFL — Fall 2025).

---

## Overview

Pure diffusion models (Black–Scholes) cannot reproduce the implied-volatility skew observed in equity index option markets. Adding a Poisson-driven jump component — even a single fixed downward jump — produces an implied-volatility curve that is **steeply downward-sloping at short maturities** and **flattens out at long maturities**, matching the stylised facts.

This project:

1. Implements the closed-form Merton series for the call price.
2. Computes prices on a grid of maturities and moneyness levels.
3. Inverts the Black–Scholes formula by bisection to recover the implied volatility for each price.
4. Plots the implied-volatility curves and discusses the smirk shape and its decay with maturity.

---

## Model

Under the risk-neutral measure $\mathbb{Q}$, with zero dividends and a deterministic jump size $\gamma$, the stock follows

$$\frac{dS_t}{S_t} = \left(r - \lambda^{\mathbb{Q}}\gamma\right)dt + \sigma\, dW_t^{\mathbb{Q}} + \gamma\, dN_t,$$

where $N_t$ is a Poisson process with intensity $\lambda^{\mathbb{Q}}$. With $\gamma < 0$ the jumps are downward.

Conditioning on the number of jumps $j \sim \text{Poisson}(\lambda^{\mathbb{Q}} T)$ gives the Merton series for the European call:

$$C(S_0, K, T) = \sum_{j=0}^{\infty} \frac{e^{-\lambda^{\mathbb{Q}} T}\,(\lambda^{\mathbb{Q}} T)^j}{j!}\; \mathrm{BS}_{\mathrm{call}}\!\left(S_0 (1+\gamma)^j,\, K,\, T,\, \sigma,\, r,\, \lambda^{\mathbb{Q}}\gamma\right),$$

where $\mathrm{BS}_{\mathrm{call}}(\cdot)$ is the Black–Scholes price with effective dividend yield $q_{\mathrm{eff}} = \lambda^{\mathbb{Q}}\gamma$ (negative here, since $\gamma < 0$).

A full derivation is provided in [`merton_jump_diffusion_report.pdf`](merton_jump_diffusion_report.pdf).

---

## Parameters

| Symbol | Value | Description |
|---|---|---|
| $S_0$ | 100 | Initial spot price |
| $r$ | 4% | Continuously-compounded risk-free rate |
| $\sigma$ | 20% | Diffusive volatility |
| $\lambda^{\mathbb{Q}}$ | 0.20 | Jump intensity under $\mathbb{Q}$ (≈ 1 jump every 5 years) |
| $\gamma$ | −8% | Fixed jump size (downward) |
| $T$ | 0.02, 0.08, 0.25, 0.50 | Maturities (years) |
| $K/S_0$ | 0.8, 0.9, 1.0, 1.1 | Moneyness grid |

---

## Results

### Call prices

| T \ K/S | 0.8 | 0.9 | 1.0 | 1.1 |
|---|---|---|---|---|
| 0.02 | 20.0640 | 10.0733 | 1.1802 | 0.0003 |
| 0.08 | 20.2558 | 10.3573 | 2.4489 | 0.1338 |
| 0.25 | 20.8335 | 11.5192 | 4.5488 | 1.1774 |
| 0.50 | 21.8287 | 13.2162 | 6.7183 | 2.8307 |

### Black–Scholes implied volatility

| T \ K/S | 0.8 | 0.9 | 1.0 | 1.1 |
|---|---|---|---|---|
| 0.02 | **31.37%** | 25.04% | 20.21% | 20.06% |
| 0.08 | 22.15% | 20.74% | 20.29% | 20.16% |
| 0.25 | 20.62% | 20.43% | 20.32% | 20.25% |
| 0.50 | 20.45% | 20.38% | 20.33% | 20.29% |

**Reading:** at $T = 0.02$ the 20% OTM put trades at an implied vol of 31.4%, more than 11 vol points above the ATM level — a pronounced short-term smirk. By $T = 0.50$ the entire curve collapses into a 2-bp band around the diffusive volatility $\sigma = 20\%$. The jump effect is averaged out over longer horizons and the diffusion dominates.

This matches the theoretical prediction for a Merton jump–diffusion with $\gamma < 0$: a downward-sloping smirk, most pronounced at short maturities, converging to $\sigma$ as $T \to \infty$.

---

## Implementation notes

- **Poisson weights** are computed via the stable recurrence $p_j = p_{j-1} \cdot \lambda T / j$ from $p_0 = e^{-\lambda T}$, with a truncation tolerance of $10^{-14}$ on the tail mass. This avoids overflow of the factorial and underflow of the exponential.
- **Implied volatility** is recovered by **bisection** on the Black–Scholes price. Newton's method is faster but unreliable for deep-OTM options where vega is tiny; bisection trades speed for robustness, which is the right call on a small grid.
- The shifted spot $S_0 (1+\gamma)^j$ is accumulated multiplicatively inside the loop rather than re-evaluating $(1+\gamma)^j$ from scratch.

---

## Repository structure

```
.
├── merton_jump_diffusion.ipynb        # Jupyter notebook with full implementation
├── merton_jump_diffusion_report.pdf   # Derivation, results and discussion
├── requirements.txt                   # Python dependencies
├── .gitignore
└── README.md
```

---

## How to run

```bash
git clone https://github.com/Theo2Co/merton-jump-diffusion-pricing.git
cd merton-jump-diffusion-pricing
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab                          # then open merton_jump_diffusion.ipynb
```

Requires Python 3.10+.

---

## Authors

Group work submitted for *Advanced Derivatives* at EPFL:

- **Théodore Decaux** — [@Theo2Co](https://github.com/Theo2Co) (repository maintainer)
- **Elias Bourgon**
- **Jason Santangelo**

---

## License

Released under the [MIT License](LICENSE).

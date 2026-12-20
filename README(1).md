# REIT Maturity Value Card

[中文版](README.zh-CN.md)

A concept demo that shows what an investor actually earns from a concession-based public REIT in China (such as a toll-road REIT) when buying at today's price and holding until the concession expires. Every figure carries a label explaining how it is measured.

> Concept demo only. Not an official product of any institution. Not investment advice.

## The problem

Toll-road REITs often show distribution yields of around 9%, which look attractive. But when the toll concession expires, the asset is worth nothing, so part of every distribution is really a return of the investor's own capital. Investors who look only at the distribution yield can easily overestimate their return.

This tool answers one question: **if I buy at today's price and hold to maturity, what is my real annual return after the return of capital?**

## Features

- Presets for two listed toll-road REITs (180202 and 180203), plus custom input for any concession-based REIT
- Two sliders for distribution growth rate and required return, with results updating instantly
- Outputs: remaining years, total remaining distributions, present value of distributions, and the implied annual return (IRR) with a plain-language verdict
- A measurement label under every figure
- A year-by-year calculation table that can be copied straight into Excel

## How it works

1. **Remaining years** T = (expiry date − today) ÷ 365.25
2. **Distribution in year k** = annualized distributable amount per unit × (1 + growth rate)^k × weight, where the final partial year is weighted by the fraction remaining
3. **Present value** = Σ distribution in year k ÷ (1 + required return)^k
4. **Implied return (IRR)**: the discount rate at which the present value equals the current price, found by bisection

Simplifying assumptions: distributions are annual; the asset is worth zero at expiry; no unit issuance, concession extension, taxes or timing differences in payouts.

## Example

For the first preset (price 4.09 per unit, 1% growth, 7% required return), about 9.97 years remain. Total remaining distributions come to about 4.38 per unit, the present value at 7% is about 3.06, and the implied return is about 1.3%, far below the roughly 9% distribution yield.

## Running it

A single HTML file with no installation or build step. Open `index.html` in any modern browser.

Built with plain HTML, CSS and JavaScript and no framework dependencies; fonts load from Google Fonts.

To view it in Google Colab, upload `index.html` and run:

```python
from IPython.display import HTML, display
display(HTML(open("index.html", encoding="utf-8").read()))
```

## Data sources

- **Preset 1 (180202)**: expiry date from the fund's quarterly report; distributable amount per unit of 0.3111 for the first three quarters of 2026, annualized by day count; price of 4.09 is the closing price on 2026-12-18 and should be verified before use.
- **Preset 2 (180203)**: distributable amount per unit of 0.4848 for the first three quarters of 2026, annualized by day count; price of 7.23 is implied from third-quarter data and reflects roughly the end of September, not the latest close.

## Background

This project grew out of the author's competitive analysis of AI assistants in Chinese finance apps. After testing three products on the same research tasks, the author proposed three improvements: labelling how each figure is measured, a dedicated analysis card for concession-based REITs, and data export. This demo is a working prototype of all three.

Author: Ling Yuxiang

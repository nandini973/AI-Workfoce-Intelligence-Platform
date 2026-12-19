# AI Workforce Investment Intelligence

**Know the cost, the benefit and the risk before investing in AI.**

A forecasting and simulation framework for evaluating enterprise AI adoption.

[![Live app](https://img.shields.io/badge/Live%20app-open-4BD5E0?style=for-the-badge)](https://ai-workforce-intel.onrender.com/)

**Live application:** https://ai-workforce-intel.onrender.com/

![Dashboard summary](assets/dashboard-summary.png)

---

## The problem

A company deciding whether to give AI tools to its employees has to commit budget before it knows:

- **What it will cost:** training, setup, hosting and AI service charges
- **How much time is saved:** and how much of that becomes real value
- **How many people will use it:** adoption grows slowly and is hard to predict
- **When it pays back:** possibly late, or not within the year

The usual tool is a static spreadsheet: fixed assumptions in, **one answer** out. The uncertainty behind a major investment stays hidden.

## Our solution

One connected pipeline that turns public data and a company's own inputs into a **range of outcomes with probabilities**.

| | Static spreadsheet | This project |
|---|---|---|
| Answer | One fixed result | A range, with break-even probability |
| Future costs | Typed-in guesses | Forecasts tested against a simple baseline |
| Uncertainty | Mostly hidden | 200 future paths, 5,000 simulations |
| Assumptions | Buried in cells | Shown openly under three outlooks |
| Your company | Manual rework | Enter your own figures and recalculate |

## How it works

```mermaid
flowchart TD
    A[Public data: employment cost, hosting price, AI usage, request and chat activity] --> B[Stage 1: Data exploration and preprocessing]
    B --> C[Stage 2: Forecasting model comparison and selection]
    C --> D[Stage 3: Residual bootstrap, 200 paths per series]
    D --> E[Stage 4: Cost and value engine, Monte Carlo 5,000 iterations]
    F[Company inputs and productivity assumptions] --> E
    E --> G[Stage 5: Streamlit dashboard]
    G -. user customisation .-> F
```

- **Seven public time series**, with about 20 forecasting methods compared using rolling-origin backtesting and MASE.
- A model is selected only if it beats the **seasonal-naive baseline**. The selected models did so on all seven series.
- **Residual bootstrap** creates 200 possible futures per series.
- **Monte Carlo simulation** runs 5,000 iterations with business assumptions to produce cost, benefit, balance and break-even.

![Forecasts with likely ranges](assets/forecasts.png)

## What it tells a company

Illustrative 500-employee company over 12 months. Median total cost: **INR 2.61 crore**.

| Outlook | Estimated benefit | Year-end balance | Chance of break-even |
|---|---|---|---|
| Conservative | −INR 3.77 Cr | −INR 6.38 Cr | 0% |
| Expected | INR 1.67 Cr | −INR 95.6 L | 1.8% |
| Optimistic | INR 3.13 Cr | +INR 50.3 L | 74% (typically around month 10) |

- Most of the cost is people-related: **about 65% training and support** and **about 26% setup and integration**.
- **About 3.3% of working hours saved** gives a 50% chance of break-even (the expected case assumes 2.08%).
- Time saved per person and the share of it converted into value are the biggest drivers.

![What matters most](assets/sensitivity.png)

> These results are illustrative and based on assumptions. They are not actual company results and are not guaranteed.

## The dashboard

An interactive Streamlit app with 10 pages, from the headline view to forecasts, reliability, break-even, sensitivity and a **Try your own numbers** page. Users can enter company figures, recalculate with the same engine, and download results (CSV, PDF and Excel summary).

![Try your own numbers](assets/try-your-own-numbers.png)

Built with **Python and Streamlit**, **Plotly** for interactive charts and **Matplotlib** for reports.

## Quality and reproducibility

- **376 automated tests** (pytest, Streamlit AppTest and Playwright), run on every push with **GitHub Actions**
- **245 hashes** confirming data and output files stayed unchanged during interface development
- **8 forecast-schema checks** completed
- Fixed random seed, configuration files and schema-verified hand-overs

## Limitations

- The example company is illustrative; no real business was observed.
- Salary and hosting data relate to the US, with a fixed currency conversion.
- Productivity assumptions come from published research and may not suit every group of employees.
- Time saved does not always equal financial saving.

## Future work

- Better productivity measurement
- Relationships between influencing factors
- More AI adoption history
- Applying the engine to internal company data

## Team

Department of Computer Science and Engineering, RV University, Bengaluru, India

| Name | USN |
|---|---|
| Ananya N L | 1RUA24CSE0046 |
| Nandini Reddy | 1RUA24CSE0274 |
| Isha Jain | 1RUA24CSE0172 |
| Likhitha K M | 1RUA24CSE0223 |

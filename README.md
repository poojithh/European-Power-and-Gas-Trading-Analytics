# European Gas and Power Market Analytics

**Guguloth Sai Poojith** · B.Tech Mechanical Engineering · IIT Madras · Class of 2027

[LinkedIn](https://www.linkedin.com/in/sai-poojith-58901a29a/) · [Email](mailto:me23b106@smail.iitm.ac.in) · [Original dashboard](https://huggingface.co/spaces/TobGud/power-trader-portfolio) · [Source repository](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO)

[Market view](#market-view) · [Market indicators](#market-indicators) · [Results](#reported-results) · [Validation](#validation-plan) · [Setup](#local-setup)

## Market view

**How does a change in tomorrow’s wind forecast affect German electricity prices?**

In flight dynamics and machining research, I’ve had to decide whether a model captures the physical behaviour that matters for a decision. Here I apply the same question to European power markets, tracing a weather forecast revision through demand, generation and price.

> **Case study** · The software, dashboard and reported results come from the original open-source project. The worked example and validation plan below are my interpretation.

### Worked example

Suppose tomorrow’s average wind generation forecast falls by **3 GW** between forecast runs. Demand and solar generation are unchanged.

| Step | Analyst’s interpretation |
|---|---|
| Calculate the change | Residual load equals demand minus wind and solar generation. The wind revision raises residual load by 3 GW. |
| Check the units | If the revision holds for all 24 hours, other sources must supply an additional **72 GWh** over the day. |
| Assess the price impact | German day-ahead prices could rise if higher-cost gas plants must meet the shortfall. The volume change alone cannot tell us how far prices will move. |
| Look for contrary evidence | Check whether cheaper imports, higher available generation or a downward demand revision could cover the gap. |
| Check timing | Compare the release time of the wind revision with the auction cutoff and the market’s previous expectations. |

### Sample morning note

> The latest wind forecast adds 3 GW to expected German residual load tomorrow. I’d watch the evening hours first, when solar output falls. The case for higher prices weakens if French imports increase enough to cover the shortfall. The next checks are hourly cross-border capacity and the timing of the wind revision.

<details>
<summary><strong>View the original Weather Desk dashboard</strong></summary>

![Weather Desk showing German power price forecasts and overnight revisions](https://raw.githubusercontent.com/Gudbjerg/POWER-TRADER-PORTFOLIO/main/files/screenshots/weather_desk.png)

</details>

## Market indicators

| Market question | Method in the original platform | Where to look |
|---|---|---|
| Can European gas storage reach a target fill level? | Bootstrap historical daily injections across 1,000 paths and examine the distribution of ending inventories. | [Storage simulation](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO/blob/main/models/storage_monte_carlo.py) |
| Does seasonal gas storage cover its costs? | Compare summer purchase and winter sale prices after storage costs. Check how crisis years change the outcome. | [TTF backtest](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO/blob/main/models/ttf_backtest.py) |
| Why are Nordic and continental power prices diverging? | Estimate rolling relationships between prices and physical market drivers. | [Nordic price model](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO/blob/main/models/nordic_decomp.py) |
| Is a spread unusually wide for this pair? | Test cointegration and estimate hedge ratios, spread deviations and mean-reversion speed. | [Quantitative analysis](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO/blob/main/views/2_Quant_Analysis.py) |
| Which news needs a closer read? | Use FinBERT to classify energy headlines from six RSS feeds. Read the source before inferring a supply or demand impact. | [News pipeline](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO/blob/main/data/sentiment.py) |
| What happens if several signals fail together? | Estimate portfolio losses with bootstrapped Value at Risk and Expected Shortfall, then examine outage and weather scenarios. | [Risk dashboard](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO/blob/main/views/6_Risk_Dashboard.py) |

## Reported results

These figures come from the [original project documentation](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO/blob/main/README.md). I have not independently reproduced them.

| Study | Reported result | What I take from it |
|---|---|---|
| [German power forecast](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO/blob/main/models/weather_impact.py) | From 10 October to 8 November 2026, mean absolute error was €22.70/MWh against €33.80/MWh for the previous day’s price. The model called 70% of daily moves correctly. | The forecast reduced average absolute error by about **33%** over this short window. I would check whether the improvement persists through a full winter. |
| [Dutch TTF gas strategy](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO/blob/main/models/ttf_backtest.py) | The full sample had a 43% hit rate. Average profit excluding crisis years was €0.70/MWh. | These figures cover different samples. I would compare gains, losses and storage costs over the same years before judging profitability. |
| [Forward curve analysis](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO/blob/main/views/2_Quant_Analysis.py) | The first principal component explained roughly 85–90% of variation in the synthetic 18-month forward panel. | The construction of the curve can create a strong common factor. I would repeat the analysis with observed futures settlements. |

## Validation plan

My first extension would test whether the weather model still beats a simple benchmark when German wind forecasts change sharply.

1. **Freeze the inputs.** Save each weather forecast with its issue time and delivery period. Exclude revisions published after the forecast cutoff.
2. **Define the comparison.** Evaluate the weather model, yesterday’s price and the same weekday last week on identical delivery dates.
3. **Separate market conditions.** Compare normal days with days in the top 10% of absolute wind revisions. Estimate that threshold using training data only.
4. **Report failures.** Publish the sample size, MAE in €/MWh, directional accuracy and five largest misses for each group. Explain the largest miss in a short market note.

One engineering check comes first. A 1 GW reading averaged over 15 minutes represents **0.25 GWh**. Summing four such readings as hourly energy would overstate generation by a factor of four. The original project documents this exact issue in its German coal series.

## Local setup

<details>
<summary><strong>Run the original Streamlit application locally</strong></summary>

The original repository specifies Python 3.11+ and Streamlit 1.56+. These commands use Windows PowerShell and a local virtual environment.

```powershell
git clone https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO.git
Set-Location POWER-TRADER-PORTFOLIO
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install torch --index-url https://download.pytorch.org/whl/cpu
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Open [localhost:8501](http://localhost:8501). The Weather Desk and several other modules use public data. For wider coverage, configure `ENTSOE_API_KEY` and `AGSI_API_KEY` in your local environment before launching the app. Keep credentials out of version control.

Run the offline tests from the repository directory.

```powershell
.\.venv\Scripts\python.exe -m pip install pytest
.\.venv\Scripts\python.exe -m pytest -m "not network"
```

</details>

## Credits and data

This portfolio case study adapts the documentation for the **European Gas and Power Market Intelligence Platform**. The worked example and validation plan are separate from the original platform’s reported performance.

The original code is distributed under the [MIT licence](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO/blob/main/LICENSE). Keep its copyright and licence notice when reusing the code. Market data and bundled geographic datasets retain their providers’ terms. See the [original data documentation](https://github.com/Gudbjerg/POWER-TRADER-PORTFOLIO/blob/main/data/globe/README.md) for geographic data credits.

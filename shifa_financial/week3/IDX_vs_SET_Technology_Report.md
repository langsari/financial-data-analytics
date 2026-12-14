# Problem Set 3: Descriptive, Diagnostic and Predictive Analytics of the IDX and SET Technology Sectors

**Course:** Financial Data Analytics
**Student:** Ivan Firmansyah
**Major:** Data Science and Analytics
**Markets:** Indonesia Stock Exchange (IDX, IDXTECHNO) vs. Stock Exchange of Thailand (SET, SET Technology)

---

> **Data note (please read first).** The price-based statistics in Sections 5 and 7 come from the analysis notebook (`idx_vs_SET_.ipynb`), which was run with `USE_SAMPLE_DATA = True`. In that mode the index series are **simulated random walks** calibrated to the reported number of trading days and volatility levels, not downloaded market data. Those figures therefore illustrate the method and the workflow. They should **not** be read as the real historical performance of IDXTECHNO or SET Tech. Market-structure, macroeconomic and heavyweight figures (Sections 4 and 6) come from the compiled research notes. Before submission, re-run the notebook with the real CSV files (`IDXTECHNO.csv`, `SET_TECH.csv`, `IDX_COMPOSITE.csv`, `SET_INDEX.csv`) and update the tables in Sections 5 and 7.

---

## 1. Introduction

This problem set compares the technology sectors of Indonesia and Thailand through the Indonesia Stock Exchange (IDX) and the Stock Exchange of Thailand (SET). It aims to understand how both sectors have behaved, what may explain their movements, and what future trends can reasonably be expected.

Three types of analytics are applied:

1. **Descriptive Analytics:** What happened?
2. **Diagnostic Analytics:** Why did it happen?
3. **Predictive Analytics:** What will happen?

## 2. Research Objectives and Questions

**Objectives**

1. Analyze the historical performance of the technology indices in Indonesia and Thailand.
2. Identify the factors that may influence the movements of both indices.
3. Compare the returns and volatility of the two indices.
4. Predict future index movements using time-series forecasting.
5. Evaluate and compare the forecasting performance of both indices.

**Research questions**

1. How have the IDX and SET technology indices performed historically?
2. What factors may explain changes in their values?
3. Which index has shown higher returns and volatility?
4. What are the possible future trends?
5. How accurately can historical data predict future index movements?

## 3. Data and Methodology

| Item | IDX (Indonesia) | SET (Thailand) |
|---|---|---|
| Technology index | IDXTECHNO | SET Technology (SET Tech) |
| Benchmark index | IDX Composite (IHSG) | SET Index |
| Study window in code | 2 Jan 2025 – 11 Dec 2026 | 2 Jan 2025 – 11 Dec 2026 |
| Trading days in dataset | 464 | 471 |
| Frequency | Daily | Daily |
| Variables | Date, Close (Return = daily % change) | Date, Close (Return = daily % change) |
| Sources | idx.id | set.or.th |

**Tools:** Python (pandas, numpy, scipy, statsmodels, scikit-learn, matplotlib, seaborn).

**Descriptive metrics:** mean, median, max, min and standard deviation of price; total return; mean daily return; daily and annualized volatility (daily SD × √252); maximum drawdown; skewness; excess kurtosis; best and worst day.

**Forecasting design:**

- Stationarity is checked with the Augmented Dickey-Fuller (ADF) test on levels and first differences.
- The data is split 80% training / 20% testing (93 test days for IDXTECHNO, 95 for SET Tech).
- ARIMA(2,1,3) is used for IDXTECHNO and ARIMA(3,1,3) for SET Tech, with rolling one-step-ahead forecasts (the model is refitted each day).
- A naive "yesterday's value" forecast is used as a benchmark.
- Accuracy is measured with MAE, RMSE and MAPE.

---

## 4. Market Structure and Sector Composition

### 4.1 Whole market vs. technology sector

| Market | Whole market | Technology sector | Tech share |
|---|---:|---:|---:|
| **Indonesia (IDX)** | **912** IDX Composite stocks (Feb 2026) | **33** IDXTECHNO stocks (Jul 2023 factsheet; up to 47+ in some listings) | ~3.6% |
| **Thailand (SET)** | **638** listed companies (Dec 2025) | **29+** ICT + ETRON stocks (confirmed subset) | ~4.5%+ |

```text
Whole market vs. technology sector (each █ = 50 stocks)

IDX Composite     ██████████████████   912
IDX Technology    ▌                     33
SET (listed)      █████████████        638
SET Technology    ▌                     29+
```

IDX has roughly 43% more listed stocks than SET (912 vs. 638). Even so, both markets host a similar number of technology stocks (about 30–47), so technology is proportionally slightly larger on SET.

### 4.2 Classification systems

| Feature | Indonesia (IDX-IC) | Thailand (SET) |
|---|---|---|
| Hierarchy | 4 levels | 2 levels |
| Structure | 12 sectors → 35 sub-sectors → 69 industries → 130 sub-industries | 8 industry groups → 28 sectors |
| Technology definition | IDXTECHNO sector index | **ICT** (Information & Communication Technology) and **ETRON** (Electronic Components) |

### 4.3 SET industry groups: number of sectors per group

| Statistic | Value |
|---|---:|
| Total sectors | 28 |
| Average per group | 3.5 |
| Median | 3 |
| Minimum / maximum | 2 / 6 |

```text
Industrials              ██████  6   (21.4%)
Services                 ██████  6   (21.4%)
Property & Construction  ████    4   (14.3%)
Consumer Products        ███     3   (10.7%)
Financials               ███     3   (10.7%)
Agro & Food Industry     ██      2   (7.1%)
Resources                ██      2   (7.1%)
Technology               ██      2   (7.1%)
```

Industrials and Services together account for about 43% of all SET sectors. Technology is a small group made of only two sectors.

### 4.4 Technology constituents

**Indonesia (IDXTECHNO).** Membership changes over time (33 stocks in July 2023, with 47+ companies listed under IDX-IC). Key segments are data centres, IT services, digital platforms (e.g., GOTO) and software. Notable names are DCII, MLPT and GOTO.

**Thailand (SET Tech).** Of the 29 confirmed stocks, 24 are ICT (22 ordinary shares plus 2 infrastructure funds, DIF and JASIF) and 5 are ETRON.

| Sector | Symbols |
|---|---|
| **ICT** | ADVANC, AIT, ALT, AMR, APP, BLISS, DIF*, DTCENT, FORTH, HUMAN, ILINK, INET, INSET, INTUCH, ITEL, JAS, JASIF*, JMART, JTS, MFEC, MSC, PT, SAMART, THCOM |
| **ETRON** | CCET, DELTA, HANA, KCE, METCO |

\* Infrastructure fund. The research notes also mention TRUE as an ICT name, but it is not in the confirmed list above, so it is excluded from the counts.

```text
Technology sector only (each █ = 2 stocks)

IDX Technology (IDXTECHNO)  ████████████████▌   33
SET Technology (ICT+ETRON)  ██████████████▌     29+
  ├─ ICT                    ████████████        24+
  └─ ETRON                  ██▌                  5
```

---

## 5. Descriptive Analytics: What Happened?

> **Reminder:** the numbers in this section are from the notebook's **simulated sample data** (see the data note). They demonstrate the analysis pipeline, and the real figures will differ.

### 5.1 Summary statistics

| Metric | IDXTECHNO | SET Tech | IDX Composite | SET Index |
|---|---:|---:|---:|---:|
| Trading days | 464 | 471 | 464 | 471 |
| Mean price | 3,842.03 | 360.52 | 8,310.52 | 1,914.50 |
| Median price | 3,775.63 | 329.52 | 8,412.80 | 1,901.44 |
| Max price | 5,748.42 | 685.91 | 10,031.94 | 2,438.69 |
| Min price | 2,871.65 | 255.91 | 6,452.23 | 1,364.17 |
| Price SD | 655.79 | 91.98 | 826.13 | 245.69 |
| **Total return (%)** | **7.25** | **70.15** | **11.41** | **52.94** |
| Mean daily return (%) | 0.043 | 0.138 | 0.036 | 0.096 |
| Daily volatility (%) | 2.37 | 2.24 | 1.61 | 1.10 |
| **Annualized volatility (%)** | **37.56** | **35.50** | **25.51** | **17.43** |
| **Max drawdown (%)** | **−35.67** | **−37.48** | **−29.26** | **−18.01** |
| Skewness | 0.152 | 0.121 | −0.070 | −0.049 |
| Excess kurtosis | 0.26 | −0.08 | −0.10 | −0.02 |
| Best day (%) | 9.42 | 6.98 | 4.07 | 3.56 |
| Worst day (%) | −7.89 | −6.01 | −4.69 | −3.23 |

```text
Total return, sample data (each █ = 5%)

IDXTECHNO      █             7.3%
SET Tech       ██████████████ 70.2%
IDX Composite  ██            11.4%
SET Index      ███████████   52.9%

Annualized volatility, sample data (each █ = 2.5%)

IDXTECHNO      ███████████████  37.6%
SET Tech       ██████████████   35.5%
IDX Composite  ██████████       25.5%
SET Index      ███████          17.4%
```

### 5.2 Visualizations produced

The notebook generates four charts, saved as `section2_descriptive_charts.png`:

1. Normalized closing price (base = 100) for IDXTECHNO and SET Tech.
2. Daily returns comparison.
3. Distribution of daily returns (histogram with KDE).
4. Historical drawdown.

### 5.3 Descriptive findings (sample-data run)

**IDX Indonesia.** IDXTECHNO shows the highest annualized volatility (37.56%) and the largest single-day moves (+9.42% / −7.89%). Its total return in the sample is only 7.25%, so it carried much more risk than the broad IDX Composite (25.51% volatility) for a comparable return.

**SET Thailand.** SET Tech has a similar volatility level (35.50%) but a much higher total return (70.15%). It also has the deepest drawdown of the four series (−37.48%), so the gain came with substantial risk.

**Comparison.** In both countries the technology index is clearly more volatile than its benchmark. The gap is wider in Thailand (35.50% vs. 17.43%) than in Indonesia (37.56% vs. 25.51%). Daily returns have near-zero skewness and low excess kurtosis, which is expected for simulated normal returns. Real index data will likely show fatter tails.

**Cross-check with the research notes.** The research notes report IDXTECHNO at **+138.35% in 2025**, the best-performing IDX sector. This is far above the 7.25% in the simulated run, which confirms that the sample data does not represent the real series.

---

## 6. Diagnostic Analytics: Why Did It Happen?

### 6.1 Macroeconomic drivers (2025)

| Factor | Indonesia | Thailand | Impact on the technology sector |
|---|---|---|---|
| **Interest-rate cuts** | −125 bps (BI Rate from 6.00% to 4.75%) | −100 bps (BOT Rate from 2.25% to 1.25%) | Shared tailwind for growth stocks. Rates do not explain the divergence between markets. |
| **GDP growth** | ~5.1%, accelerating | Sluggish (~1.5%–2.4%) | Stronger domestic growth supports local digital services in Indonesia. |
| **Inflation** | Stable (~2.2%) | Near deflation (~−0.1%) | Weak domestic price pressure in Thailand contrasts with export-driven tech growth. |
| **Credit conditions** | Lending growth slowed; spare cash moved to securities | Total lending shrank; household debt is a drag | Weak credit in both markets, so lending did not directly drive the rallies. |
| **Main drivers** | Domestic digital economy, data centres, platform integration | Global AI demand, electronics exports, large-cap heavyweights (DELTA) | Different engines behind each rally. |

```text
Policy rate path (each █ = 0.5%)

          Indonesia (BI)                Thailand (BOT)
Q4'24  ████████████  6.00          ████▌  2.25
Q1'25  ███████████▌  5.75          ████   2.00
Q2'25  ███████████   5.50          ███▌   1.75
Q3'25  █████████▌    4.75          ███    1.50
Q4'25  █████████▌    4.75          ██▌    1.25
```

### 6.2 Concentration and index heavyweights

| Market | Dominant stock | Business | Role and impact |
|---|---|---|---|
| **Thailand (SET)** | **DELTA** (Delta Electronics Thailand) | Electronic components / AI power solutions | About **20% of the SET Index**. Its price swings drive the whole exchange, making SET highly sensitive to global AI trends. |
| **Indonesia (IDX)** | **DCII** (DCI Indonesia) | Data centres | Formerly the largest tech weight (~3.31% of IHSG). It was **removed from the IDX Composite calculation on 2 November 2026** under High Shareholding Concentration (HSC) rules. Other major weights are GOTO and MLPT. |

```text
IDX technology market value, Aug 2026 snapshot (each █ = Rp 25 trillion)

DCII  ███████████████████▊  493.9 Trillion IDR
MLPT  ██▊                    70.6 Trillion IDR
GOTO  ██▎                    57.0 Trillion IDR
```

### 6.3 Thai technology stocks: 2026 year-to-date returns

```text
SMT    ████████████████████▋  +414%
KCE    ██████████▌            +210%
HANA   █████████▎             +185%
TEAM   █████▏                 +103%
CCET   █▊                      +37%
DELTA  ▎                        +6%
```

The gains are concentrated in electronics (ETRON) names, consistent with the AI-hardware demand story.

### 6.4 Diagnostic findings

**IDX Indonesia.** The rally is supported by domestic fundamentals (GDP growth ~5%, stable inflation, easier monetary policy) and by data-centre and digital-platform themes. A single name, DCII, dominated sector value (~494 trillion IDR vs. ~71 and ~57 for the next two), so sector performance is sensitive to one stock. Its removal from the IHSG calculation shows that index-methodology rules can matter as much as fundamentals.

**SET Thailand.** Domestic conditions are weak (slow GDP, near-zero inflation, shrinking credit), so Thai tech performance is mostly an external story: global AI infrastructure demand, electronics exports and the weight of DELTA (~20% of the index).

**Comparison.** Both central banks cut rates, so monetary easing is a shared factor and cannot explain the differences. The differences come from the source of growth: **domestic digital demand in Indonesia versus global AI and export demand in Thailand.** The Thai market also carries higher single-stock concentration risk.

---

## 7. Predictive Analytics: What Will Happen?

### 7.1 Macro outlook (2026–2027)

| Factor | Indonesia | Thailand |
|---|---|---|
| Real GDP growth | ~5.1% (2025) → ~5.3% (2026F) → ~5.6% (2027F) | ~2.4% (2026F) → ~2.1% (2027F) |
| Headline inflation | Stable within 2.5% ±1% target | Low, with temporary base-effect deflation (~−1.3% to +1.3%) |
| Qualitative outlook | **Moderately positive to bullish.** Stable macro conditions and digital adoption support domestic tech. | **Driven by global cycles.** Thai tech (especially ETRON) depends on AI infrastructure cycles (Nvidia GPU demand, Nasdaq) more than on domestic GDP. |

```text
Real GDP growth (%), each █ = 0.5%
                 2025        2026F        2027F
Indonesia   ██████████   ██████████▌  ███████████▏  (~5.1 → 5.3 → 5.6)
Thailand        n/a       ████▊        ████▏        (n/a → 2.4 → 2.1)
```

### 7.2 Time-series model development

1. **Stationarity (ADF test).** Both index levels are non-stationary, and first differences are stationary, which supports using d = 1.

   | Series | ADF p-value (level) | ADF p-value (1st difference) |
   |---|---:|---:|
   | IDXTECHNO | 0.555 | 0.0000 |
   | SET Tech | 0.997 | 0.0000 |

2. **Train/test split:** 80/20 (93 test days for IDXTECHNO, 95 for SET Tech).
3. **Models:** ARIMA(2,1,3) for IDXTECHNO and ARIMA(3,1,3) for SET Tech, with rolling one-step-ahead forecasts. Some refits raised convergence warnings, so the estimates should be treated with some caution.
4. **Benchmark:** naive forecast (tomorrow = today).

### 7.3 Model evaluation (sample-data run)

| Index | Model | Test days | MAE | RMSE | MAPE (%) |
|---|---|---:|---:|---:|---:|
| IDXTECHNO | ARIMA(2,1,3) | 93 | 107.61 | 130.70 | 2.228 |
| IDXTECHNO | Naive (yesterday) | 93 | 104.25 | 127.22 | 2.154 |
| SET Tech | ARIMA(3,1,3) | 95 | 9.07 | 11.59 | 1.796 |
| SET Tech | Naive (yesterday) | 95 | 8.82 | 11.36 | 1.750 |

MAE and RMSE are in index points, so they cannot be compared across the two indices. MAPE (%) is the comparable measure.

### 7.4 Prediction results

**IDX Indonesia.** ARIMA(2,1,3) reaches a MAPE of 2.23%. It does **not beat** the naive benchmark (2.15%).

**SET Thailand.** ARIMA(3,1,3) reaches a MAPE of 1.80%, again slightly **worse** than the naive benchmark (1.75%).

### 7.5 Forecast comparison

- Both ARIMA models are marginally less accurate than simply repeating the previous day's value. This is the pattern expected of a random-walk series, where the best one-day-ahead forecast is today's price.
- The result is partly an artifact of the simulated data, which was generated as a random walk with no structure for ARIMA to learn. Real data should be tested before drawing conclusions about ARIMA's usefulness.
- SET Tech has a lower MAPE (1.75–1.80%) than IDXTECHNO (2.15–2.23%), but this reflects the sample series' volatility and should not be over-interpreted.
- Point forecasts of price levels have limited value in highly volatile technology indices. Volatility models (e.g., GARCH) or LSTM could be explored as extensions.

---

## 8. Overall Comparison: IDX vs. SET

| Analytics | IDX Indonesia | SET Thailand |
|---|---|---|
| **Descriptive** | 912-stock market with a 33–47 stock tech sector (~3.6%). Highest volatility of the four series in the sample run (37.6% annualized). Research notes report +138% IDXTECHNO return in 2025. | 638-stock market with a 29+ stock tech sector (~4.5%+). Sample-run volatility of 35.5% against only 17.4% for the SET Index. |
| **Diagnostic** | Supported by domestic growth (~5%), stable inflation, rate cuts of 125 bps, data-centre and platform themes. Concentrated in DCII, which was removed from the IHSG calculation in Nov 2026. | Weak domestic economy, with performance driven by global AI demand and electronics exports. DELTA is ~20% of the SET Index. Rate cuts of 100 bps. |
| **Predictive** | GDP forecast ~5.3% (2026) and ~5.6% (2027). Outlook moderately positive to bullish. ARIMA(2,1,3) MAPE 2.23% vs. naive 2.15% (sample). | GDP forecast ~2.4% (2026) and ~2.1% (2027). Outlook tied to global AI cycles. ARIMA(3,1,3) MAPE 1.80% vs. naive 1.75% (sample). |

---

## 9. Conclusion

This study compared the technology sectors of Indonesia and Thailand using descriptive, diagnostic and predictive analytics.

1. **Structure.** Indonesia's market is about 43% larger by number of listed stocks, but both countries have a similar number of technology stocks. Technology is a slightly larger share of SET (~4.5%+) than of IDX (~3.6%).
2. **Risk.** In the sample run, the technology indices are much more volatile than their benchmarks (35–38% vs. 17–26% annualized), with deep drawdowns of 35–37%.
3. **Drivers.** Monetary easing was common to both countries and does not explain the differences. Indonesia's tech story rests on domestic growth and digital infrastructure, while Thailand's rests on global AI demand and one dominant stock (DELTA).
4. **Concentration risk.** Both markets depend on a few large names (DCII in Indonesia, DELTA in Thailand), and index-rule changes such as the DCII exclusion can change sector results.
5. **Forecasting.** ARIMA did not outperform a naive benchmark for either index, which is consistent with near-random-walk behavior in daily index levels.

**Limitations.**

- The price-based results use simulated data, so Sections 5 and 7 must be re-run with real index data from IDX, SET or another verified provider.
- Constituent counts come from different dates (IDXTECHNO from July 2023, SET from a partial list).
- Some ARIMA fits had convergence warnings.
- The macro forecasts are third-party projections and may be revised.

**Next steps:** replace the sample data with real series, add a GARCH volatility model and an LSTM comparison, and test whether the real data shows different forecasting behavior.

---

## 10. References

1. Indonesia Stock Exchange (IDX). https://www.idx.id/
2. Stock Exchange of Thailand (SET). https://www.set.or.th/en
3. SiamChart, SET sector constituent listings (ICT and ETRON).
4. Bank Indonesia (BI Rate) and Bank of Thailand (policy rate) publications, 2025.
5. IDX-IC classification and IDXTECHNO factsheet (July 2023).
6. Analysis notebook: `idx_vs_SET_.ipynb` (descriptive statistics, ADF tests, ARIMA vs. naive evaluation).

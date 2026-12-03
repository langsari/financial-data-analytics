# Master Document: Technology Sector Analysis & Comparison (IDX Composite vs. SET Index)

---

## Part 1: Stock Counts and Initial Comparison

### 1. IDX Composite & IDXTECHNO
- **IDX Composite (IHSG) Constituents:** **912** (as of 27 February 2026)
- **IDX-IC Technology Sector (IDXTECHNO):** Variable constituent count. An official IDX report counted **33 constituents in July 2023**, but membership changes over time.

### 2. SET Index Technology Sector
In the Stock Exchange of Thailand (SET), technology-related stocks are classified under two official sectors:
1. **ICT** (Information & Communication Technology)
2. **ETRON** (Electronic Components)

#### Partial List of Confirmed SET Technology Stocks

**ICT (Information & Communication Technology)**
| # | Symbol | Company | Source |
|---|---|---|---|
| 1 | ADVANC | Advanced Info Service | SiamChart |
| 2 | AIT | Advanced Information Technology | SiamChart |
| 3 | ALT | ALT Telecom | SiamChart |
| 4 | AMR | AMR Asia | SiamChart |
| 5 | APP | Applicad | SiamChart |
| 6 | BLISS | Bliss-Tel | SiamChart |
| 7 | DIF | Digital Telecommunications Infrastructure Fund | SiamChart |
| 8 | DTCENT | D.T.C. Enterprise | SiamChart |
| 9 | FORTH | Forth Corporation | SiamChart |
| 10 | HUMAN | Humanica | SiamChart |
| 11 | ILINK | Interlink Communication | SiamChart |
| 12 | INET | Internet Thailand | SiamChart |
| 13 | INSET | Infraset | SiamChart |
| 14 | INTUCH | Intouch Holdings | SET, SiamChart |
| 15 | ITEL | Interlink Telecom | SiamChart |
| 16 | JAS | Jasmine International | SET, SiamChart |
| 17 | JASIF | Jasmine Broadband Internet Infrastructure Fund | SiamChart |
| 18 | JMART | Jaymart Group | SiamChart |
| 19 | JTS | Jasmine Technology Solution | SiamChart |
| 20 | MFEC | MFEC | SiamChart |
| 21 | MSC | Metro Systems Corporation | SiamChart |
| 22 | PT | Premier Technology | SiamChart |
| 23 | SAMART | Samart Corporation | SiamChart |
| 24 | THCOM | Thaicom | SET |

**ETRON (Electronic Components)**
| # | Symbol | Company | Source |
|---|---|---|---|
| 1 | CCET | Cal-Comp Electronics (Thailand) | SiamChart |
| 2 | DELTA | Delta Electronics (Thailand) | SiamChart |
| 3 | HANA | Hana Microelectronics | SiamChart |
| 4 | KCE | KCE Electronics | SET, SiamChart |
| 5 | METCO | Muramoto Electron (Thailand) | SiamChart |

---

## Part 2: Whole Market vs. Technology Sector Comparison & Charts

### Data Summary
| Market | Whole Market | Technology Sector | Tech Share |
|---|---:|---:|---:|
| **Indonesia (IDX)** | **912** IDX Composite stocks (Feb 2026) | **33** IDXTECHNO stocks (Jul 2023) | ~3.6% |
| **Thailand (SET)** | **638** listed companies (Dec 2025) | **29+** ICT + ETRON stocks (partial list) | ~4.5%+ |

### Text Charts
```text
Chart 1: Whole market vs. technology sector
(each █ = 50 stocks)

IDX Composite     ██████████████████   912
IDX Technology    ▌                     33
SET (listed)      █████████████        638
SET Technology    ▌                     29+
```

```text
Chart 2: Technology sector only (zoomed in)
(each █ = 2 stocks)

IDX Technology (IDXTECHNO)  ████████████████▌   33
SET Technology (ICT+ETRON)  ██████████████▌     29+
  ├─ ICT                    ████████████        24+
  └─ ETRON                  ██▌                  5
```

---

## Part 3: Exploratory Data Analysis (EDA)

### 1. SET: Number of Sectors in Each Industry Group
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

### 2. Classification Systems Comparison
- **SET:** 2 levels (8 Industry Groups → 28 Sectors).
- **IDX (IDX-IC):** 4 levels (12 Sectors → 35 Sub-sectors → 69 Industries → 130 Sub-industries).

### 3. SET Technology Breakdown (29 Confirmed Stocks)
- **ICT:** 24 stocks (includes 2 infrastructure funds: DIF, JASIF; 22 ordinary shares).
- **ETRON:** 5 stocks (CCET, DELTA, HANA, KCE, METCO).

---

## Part 4: Diagnostic Analytics ("Why did it happen?")

### 1. 2025 Performance & Macro Drivers
- **IDXTECHNO Return (2025):** +138.35% (best-performing IDX sector).
- **Interest Rates (2025 cuts):** 
  - Indonesia (BI Rate): Cut by **−125 bps** (from 6.00% down to 4.75%).
  - Thailand (BOT Rate): Cut by **−100 bps** (from 2.25% down to 1.25%).
  - *Finding:* Shared tailwind; rates do not explain the performance divergence between markets.

```text
Policy rate path (each █ = 0.5%)

          Indonesia (BI)                Thailand (BOT)
Q4'24  ████████████  6.00          ████▌  2.25
Q1'25  ███████████▌  5.75          ████   2.00
Q2'25  ███████████   5.50          ███▌   1.75
Q3'25  █████████▌    4.75          ███    1.50
Q4'25  █████████▌    4.75          ██▌    1.25
```

- **GDP & Inflation:**
  - Indonesia: GDP growth ~5.1%, inflation stable at ~2.2%.
  - Thailand: GDP growth sluggish, inflation near deflation (~−0.1%).
  - *Finding:* Indonesia's stronger domestic growth supported local digital services; Thailand's tech gains relied heavily on global export/AI demand.

---

## Part 5: Predictive Analytics ("What will happen?")

### 1. Factor Forecasts (2026–2027)
- **Real GDP Growth:**
  - Indonesia: Accelerating to ~5.3% (2026) and ~5.6% (2027).
  - Thailand: Slowing to ~2.4% (2026) and ~2.1% (2027).
- **Headline Inflation:**
  - Indonesia: Stable within 2.5% ±1% target.
  - Thailand: Low / temporary base-effect deflation (~−1.3% to +1.3%).

```text
Real GDP growth (%) — each █ = 0.5%
                 2025        2026F        2027F
Indonesia   ██████████   ██████████▌  ███████████▏  (~5.1 → 5.3 → 5.6)
Thailand        n/a       ████▊        ████▏        (n/a → 2.4 → 2.1)
```

### 2. Thai Tech Stock YTD Returns (2026)
```text
SMT    ████████████████████▋  +414%
KCE    ██████████▌            +210%
HANA   █████████▎             +185%
TEAM   █████▏                 +103%
CCET   █▊                      +37%
DELTA  ▎                        +6%
```

---

## Part 6: Index Heavyweights & Concentration Risk

### 1. Market Heavyweights
| Market | Dominant Stock | Business | Role & Impact |
|---|---|---|---|
| **Thailand (SET)** | **DELTA** | Electronic Components / AI Power | Makes up **~20% of the SET Index**. Its price swings directly drive the entire exchange. |
| **Indonesia (IDX)** | **DCII** | Data Centres | Formerly the largest tech weight (~3.31% of IHSG), but **removed from the IDX Composite calculation on 2 November 2026** under High Shareholding Concentration (HSC) rules. |

### 2. IDX Technology Sector Market Values (August 2026 Snapshot)
```text
Market value in the IDX technology sector (each █ = Rp 25 trillion)

DCII  ███████████████████▊  493.9 Trillion IDR
MLPT  ██▊                    70.6 Trillion IDR
GOTO  ██▎                    57.0 Trillion IDR
```
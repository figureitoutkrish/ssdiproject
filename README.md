# What Drives Inflation in India?

**An interactive dashboard that breaks India's consumer prices (CPI) into their parts and tests, with statistics, which ones move the overall number.**

We took 11 years of official monthly price data (January 2015 to December 2025) and built a Streamlit app that walks through the analysis step by step: exploring the data, testing hypotheses, comparing groups with ANOVA, and modelling the overall CPI with regression.

> 👥 **Team project** for the SSDI course at MPSTME, NMIMS, built by Krish Viramgama, Tanvi Khanvilkar and Dhriti Vichivora. See [Team](#team).

![Indian consumer prices, 2015 to 2025](images/cpi_trend.png)

---

## Why it matters: real-world scenarios

The Consumer Price Index (CPI) tracks what a typical basket of goods and services costs. When it rises, the same money buys less.

| Who | Situation | What this analysis tells them |
|---|---|---|
| 🏠 **A family budgeting** | Wants to know why monthly expenses keep rising faster than salary hikes. | Which parts of spending (food, housing, fuel) drove the rise, and by how much. |
| 🏦 **A policymaker or economist** | The RBI targets inflation around 4%; knowing which components push it up guides the response. | How strongly each group tracks the overall index, and how prices behaved before and after COVID. |
| 💼 **An HR team** | Setting annual raises that keep pace with the cost of living. | Overall CPI went from 119.5 to 198.0 over the period, a rise of about 66%. |
| 📈 **An investor** | Real returns are returns minus inflation. | The size and timing of inflation peaks, such as 7.8% year-on-year in April 2022. |

---

## What the data shows

- **Prices rose about 66% in 11 years.** General CPI went from 119.5 in January 2015 to 198.0 in December 2025 (base year 2012 = 100).
- **COVID was a turning point.** The average index was 133.7 from 2015 to 2019 and 175.8 from 2020 onwards.
- **The sharpest jump** in year-on-year inflation was **7.8% in April 2022**.
- **"Miscellaneous" rose the most (+74%)**: services like health, education, transport and personal care. Food rose 64%, and fuel and light rose the least (+56%).
- **Every group moves almost in lock-step** with the overall index (correlations of 0.97 to 0.997), which is why the regression section also tries Ridge and Lasso, two methods built for strongly related inputs.

---

## What's inside the dashboard

| Section | What it does |
|---|---|
| 🏠 **Overview & EDA** | Key numbers, the CPI trend, each group's trend, a correlation matrix and summary statistics, with a year-range filter. |
| 🧪 **Hypothesis testing** | One-sample t-tests: pick a group, a hypothesised mean and a one- or two-sided test, and see the result explained. |
| 📊 **ANOVA** | Do the five groups really differ on average? One-way ANOVA, then Tukey's test to see which pairs differ. |
| 📈 **OLS linear regression** | Models General CPI from the five groups, with actual-vs-predicted charts and diagnostics. |
| 🔵 **Ridge & Lasso** | Regularised regression for strongly correlated inputs, comparing coefficients with plain OLS. |

**The five CPI groups:** Food & beverages · Fuel & light · Housing · Clothing & footwear · Miscellaneous.

---

## Run it yourself

```bash
git clone https://github.com/figureitoutwithkrish/india-inflation-analysis.git
cd india-inflation-analysis
pip install -r requirements.txt
streamlit run app.py
```

The cleaned dataset (`cpi_clean.xlsx`, 132 monthly rows) is included, so it runs offline.

## Data

- **Source:** [MoSPI eSankhyiki](https://esankhyiki.mospi.gov.in), Ministry of Statistics and Programme Implementation, Government of India
- **Series:** CPI, base year 2012 = 100, All India, rural and urban combined
- **Period:** January 2015 to December 2025, monthly

**Built with:** Python, Streamlit, pandas, NumPy, SciPy, statsmodels, scikit-learn, Matplotlib and seaborn.

---

## Team

This was a **group project**, built together by:

- **Krish Viramgama** ([@figureitoutwithkrish](https://github.com/figureitoutwithkrish))
- **Tanvi Khanvilkar** ([@TanviKhanvilkar-blip](https://github.com/TanviKhanvilkar-blip))
- **Dhriti Vichivora**

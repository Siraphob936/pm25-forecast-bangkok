# Next-Day PM2.5 Forecast — Bangkok

Can we predict tomorrow's PM2.5 level in Bangkok, and warn people before an unhealthy day?

**Data:** Daily PM2.5 and weather for Bangkok, Aug 2022 – Nov 2026 (1,581 days), from the free [Open-Meteo](https://open-meteo.com) Air Quality and Historical Weather APIs.
**Tools:** Python — pandas, NumPy, matplotlib, scikit-learn.

---

## What the data shows

- PM2.5 was above the Thai 24-hour standard (37.5 µg/m³) on **356 of 1,581 days (23%)**.
- January is the worst month; July is the cleanest.

## Approach

1. **Target:** tomorrow's average PM2.5.
2. **Features:** PM2.5 for the past days (lags, 3- and 7-day averages, today's change), weather (temperature, rain, wind speed and direction), and season.
3. **Time-based split:** trained on Aug 2022 – Nov 2025 and tested on the most recent 12 months (Dec 2025 – Nov 2026). The split was not random, so the model never sees the future during training.
4. **Baseline:** "tomorrow = today". Any model has to beat this to be useful.
5. **Two feature sets:**
   - **A — today only:** only information known today.
   - **B — + tomorrow's weather:** adds tomorrow's wind, rain and temperature, as a weather forecast would.

## Results (test year)

| Model | MAE (µg/m³) | vs baseline | Bad days caught (recall) | Warnings correct (precision) |
|---|---|---|---|---|
| Baseline (tomorrow = today) | 5.35 | — | 58% | 56% |
| **Random Forest — A (today only)** | **5.25** | **+1.9%** | **67%** | 55% |
| **Random Forest — B (+ tomorrow's weather)** | **5.14** | **+3.9%** | **76%** | 58% |
| Gradient Boosting — B | 5.43 | −1.4% | 73% | 57% |
| Linear (Ridge) — A | 5.51 | −3.0% | 73% | 56% |
| Gradient Boosting — A | 5.55 | −3.8% | 67% | 51% |
| Linear (Ridge) — B | 7.01 | −31.0% | 85% | 39% |

**Key points**
- PM2.5 is very persistent from day to day, so the baseline is hard to beat. The best model improves the average error by only 2–4%.
- The real gain is in **warning before unhealthy days**: Random Forest catches **67–76%** of days above the standard, compared with 58% for the baseline, at a similar precision.
- The most important features are **today's PM2.5** and **tomorrow's wind direction and speed**: a change in wind clears or brings in pollution.
- Linear (Ridge) got much worse when tomorrow's weather was added. I have not yet investigated why; non-linear wind effects are one possible reason.

## How the model was improved

- **First attempt:** Linear Regression and Random Forest predicted the PM2.5 level directly. Both **lost to the baseline** (MAE 5.51 and 5.55 against 5.35).
- **Second attempt:**
  - Predict the **change** from today instead of the level.
  - Add today's change and tomorrow's weather as features.
  - Add Gradient Boosting.
- Result: Random Forest now beats the baseline in both settings.

## Limitations

- **Model data, not station data:** Open-Meteo's PM2.5 comes from the CAMS atmospheric model, not ground monitoring stations. Next step: use station data from Air4Thai (Pollution Control Department).
- **Set B is an upper bound:** it uses the weather that actually happened as a stand-in for a weather forecast. Real forecasts have errors, so real-world results would be between set A and set B.
- **About 4 years of data**, with one test year. Results may vary from year to year.
- One city-centre location represents all of Bangkok.

## Files

| File | Contents |
|---|---|
| `pm25_forecast.ipynb` | Full analysis (runs in Google Colab and downloads the data itself) |
| `model_results.csv` | Metrics for all models |

## Next steps

- Use real weather forecasts (archived forecast data) instead of observed weather.
- Add ground station data from Air4Thai and compare it with the model data.
- Tune the decision threshold to catch more unhealthy days.
- Build a small Streamlit app that shows tomorrow's forecast.

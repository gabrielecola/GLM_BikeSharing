# Bike Sharing Demand with GLMs

How many bikes will be rented today? This project models the daily count of rentals in the Capital Bikeshare system (Washington D.C.) from season, calendar and weather, using generalised linear models built for count data.

![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![tidyverse](https://img.shields.io/badge/tidyverse-1A162D?style=flat-square)
![R Markdown](https://img.shields.io/badge/R%20Markdown-2C5364?style=flat-square)
[![Full report](https://img.shields.io/badge/Read%20the%20full%20report-0E2830?style=flat-square&logo=markdown&logoColor=white)](GLM_BikeSharing.md)

---

## Data

[Bike Sharing Dataset](https://archive.ics.uci.edu/ml/datasets/bike+sharing+dataset), UCI Machine Learning Repository, daily records for 2011–2012.

| | |
|---|---|
| Days | 731 |
| Variables | 16 |
| Target | `cnt`, total rentals per day (22 to 8,714) |
| Predictors | season, year, month, holiday, weekday, weather situation, temperature, humidity, wind speed, day index |

`casual` and `registered` are dropped because they add up to the target: keeping either would leak the answer into the predictors. `atemp` (highly correlated with `temp`), `workingday` (redundant with `weekday`) and the date are dropped too. The data is split 70/30 into training and test sets (`set.seed(123)`).

<p float="left">
  <img src="https://user-images.githubusercontent.com/103529789/177041218-70db5e89-d15e-46be-861d-0565fc51c03a.png" width="350"/>
  <img src="https://user-images.githubusercontent.com/103529789/177041253-e2a02a1b-c0d5-414a-bc99-f3e03c75a1b3.png" width="350"/>
  <img src="https://user-images.githubusercontent.com/103529789/177041256-74d2ad9c-5a9e-4037-8ad0-751a58dc9c91.png" width="350"/>
  <img src="https://user-images.githubusercontent.com/103529789/177041257-4d39716f-1a4e-4d05-a093-e55d386d776f.png" width="350"/>
</p>

---

## Models

| Model | Why |
|---|---|
| Poisson regression | The natural GLM for counts |
| Quasi-Poisson regression | Same mean model, corrects the standard errors for overdispersion |
| Negative binomial regression | Models the overdispersion explicitly with an extra parameter |

The Poisson fit shows strong overdispersion (residual deviance 78,825 on 482 degrees of freedom, Pearson dispersion about 151), which is what motivates the two alternatives. The negative binomial model is reduced with stepwise AIC selection.

---

## Results

Test-set RMSE (same unit as the target, bikes per day):

> The model code in `GLM_BikeSharing.Rmd` is up to date. The rendered report `GLM_BikeSharing.md` still shows the earlier run with `registered` and will match these numbers once the Rmd is knitted again.

| Model | RMSE |
|---|---:|
| **Poisson** | **812.02** |
| **Quasi-Poisson** | **812.02** |
| Negative binomial | 838.05 |

- Poisson and quasi-Poisson give identical predictions: quasi-Poisson only rescales the standard errors, the coefficients are the same.
- Despite the overdispersion, Poisson predicts slightly better than the negative binomial here. Overdispersion inflates the uncertainty of the coefficients, not their values.
- An RMSE of about 800 bikes against a daily mean of about 4,500 is an honest baseline from weather and calendar alone. An earlier version kept `registered` as a predictor and reported an RMSE of 500, which was optimistic because of the leak.

---

## Run it

Open `GLM_BikeSharing.Rproj` in RStudio. The project uses `renv`, so the exact package versions are restored with:

```r
renv::restore()
```

Then knit `GLM_BikeSharing.Rmd`. The dataset is in `Data/bike_rental.csv`.

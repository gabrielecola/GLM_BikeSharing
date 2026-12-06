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
| Predictors | season, year, month, holiday, weekday, weather situation, temperature, humidity, wind speed, registered users |

`casual` is dropped because together with `registered` it adds up to the target; `atemp` (highly correlated with `temp`), `workingday` (redundant with `weekday`) and the date are dropped too. The data is split 70/30 into training and test sets.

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

The Poisson fit shows strong overdispersion (residual deviance 31,295 on 481 degrees of freedom), which is what motivates the two alternatives.

---

## Results

Test-set RMSE (same unit as the target, bikes per day):

| Model | RMSE |
|---|---:|
| **Poisson** | **499.75** |
| **Quasi-Poisson** | **499.75** |
| Negative binomial | 630.65 |

<img src="https://user-images.githubusercontent.com/103529789/182046949-22d38172-ce40-4076-bac6-f2238b2d78ab.png" width="600"/>

- Poisson and quasi-Poisson give identical predictions: quasi-Poisson only rescales the standard errors, the coefficients are the same.
- Despite the overdispersion, Poisson predicts better than the negative binomial here. Overdispersion inflates the uncertainty of the coefficients, not their values.
- An RMSE of about 500 bikes is small against a target that ranges up to 8,714 per day.

---

## Run it

Open `GLM_BikeSharing.Rproj` in RStudio. The project uses `renv`, so the exact package versions are restored with:

```r
renv::restore()
```

Then knit `GLM_BikeSharing.Rmd`. The dataset is in `Data/bike_rental.csv`.

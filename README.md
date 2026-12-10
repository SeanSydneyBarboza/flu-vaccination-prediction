# Predicting Flu Vaccination Among US Adults

Which US adults are least likely to get a flu vaccine, and can we predict it to help a health insurer target its vaccination campaign?

> Group coursework for the MSc Business Analytics at UCL. The health insurer is a hypothetical scenario; public NHIS survey data is used as a stand-in for member data.

## Business problem
Flu causes hundreds of thousands of US hospitalisations each season, and every prevented hospitalisation saves an insurer a costly claim. With a limited campaign budget, the insurer needs to know which members are already likely to get vaccinated and which groups are being missed.

## Data
- National Health Interview Survey (NHIS) Sample Adult files, 2023 to 2025
- Target: flu vaccine in the past 12 months
- 22 predictors in four themes: demographics, socioeconomic, access to care and health
- 79,961 adults after cleaning (93% of the raw rows)

## Approach
1. **Data cleaning:** combined three years of survey files, aligned changing column names, removed refused and unknown answers, and created age and income groups
2. **Exploratory analysis:** vaccination rates by theme, checked within age groups
3. **Feature engineering:** interactions such as age x chronic conditions and age 65+ x doctor visit
4. **Models:** logistic regression and random forest (scikit-learn), tuned with cross-validation
5. **Evaluation:** trained on 2023 to 2024, tested on unseen 2025 data, against a simple "vaccinated if 65+" rule

## Results

| Model | Test accuracy (2025) | ROC AUC |
|---|---|---|
| Rule of thumb: "vaccinated if 65+" | 62.7% | n/a |
| Logistic regression | 67.1% | 0.737 |
| Random forest | 66.9% | 0.735 |

- Both models beat the rule of thumb by about 4 percentage points, and the extra complexity of the random forest adds nothing.
- Age and a recent doctor visit are the strongest predictors of vaccination.
- The survey lacks attitude data such as vaccine hesitancy, which limits how well vaccination can be predicted.


## Recommendations for the insurer

| Segment (2025) | Share of adults | Not vaccinated | Suggested channel |
|---|---|---|---|
| Under 65, recent doctor visit | 54% | 59% | Text reminder |
| 65+, recent doctor visit | 34% | 33% | Prompt at next appointment |
| Under 65, no recent doctor visit | 11% | 82% | Pharmacy or workplace vaccination |
| 65+, no recent doctor visit | 1% | 77% | Phone call and help booking |

## Limitations
- Survey data is a proxy for an insurer's own member data.
- Rows with missing or refused answers were removed (about 7%), which may under-represent some groups.
- No information on attitudes or on responses to past campaigns.

## Tools
Python, pandas, NumPy, Matplotlib, scikit-learn


# Teen Digital Behaviour & Depression Analysis

An exploratory data analysis and statistical modelling project investigating the relationship between digital behaviour, lifestyle patterns and depression among teenagers.

## Project Overview

This project examines how digital behaviour patterns, particularly social media usage, relate to lifestyle factors and depression among teenagers.

It explores how variables such as social media hours, sleep, physical activity, social interaction, stress and anxiety collectively relate to depression outcomes.

Using exploratory data analysis and logistic regression, the project aims to identify which behavioural and lifestyle factors are most strongly associated with depression.

## Research Objectives

This study aims to analyse the impact of digital behaviour patterns, such as social media usage, on key lifestyle factors and their relationship with depression.

The analysis focuses on the following areas:

- Investigating the relationship between social media usage and depression.
- Exploring how sleep, physical activity and social interaction relate to depression outcomes.
- Identifying behavioural and lifestyle factors associated with a higher likelihood of depression.
- Evaluating the relative contribution of digital behaviour and other lifestyle variables using statistical modelling.

**Primary Outcome Variable:** `depression_label`

## Methodology

The project uses exploratory data analysis and statistical modelling to investigate relationships between behavioural variables and depression outcomes.

Key methods include:

- Exploratory Data Analysis (EDA)
- Data visualisation
- Logistic regression
- Statistical significance testing
- Model evaluation and interpretation

## Key Findings

The analysis identified several important relationships:

- **Sleep:** Sleep patterns were among the strongest predictors of depression.
- **Stress and Anxiety:** Both showed strong associations with depression outcomes.
- **Social Media Usage:** Social media usage was also a strong predictor, highlighting the relationship between digital behaviour and mental wellbeing.
- **Addiction Level:** Addiction level did not significantly contribute to the model after controlling for other variables.
- **Platform Choice:** The social media platform used was not a significant predictor after accounting for other factors.

## Model Results

**Logistic Regression**

| Metric | Result |
|---|---:|
| Pseudo R² | 0.6766 |

The logistic regression model achieved a pseudo-R² of 0.6766, indicating substantial explanatory fit within this dataset.

The model provides insight into how behavioural and lifestyle variables relate to depression outcomes among the teenage sample.

## Limitations

- **Cross-sectional data:** Observations were collected at one point in time, meaning causal relationships cannot be established.
- **Class imbalance:** The dataset contains fewer depressed observations, which may affect classification performance.
- **Multiple contributing factors:** Depression is influenced by many factors, and the variables included in this analysis do not capture every possible influence.
- **Predictive limitations:** Model findings describe relationships within the available sample and may not generalise to other populations.

## Conclusion

The findings suggest that sleep, stress, anxiety and social media usage are among the strongest predictors of depression in the teenage sample.

Although digital behaviour is an important part of the analysis, the results also highlight the importance of broader lifestyle and wellbeing factors.

The project demonstrates how statistical modelling can be used to explore relationships between digital habits, lifestyle patterns and mental health outcomes.

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels / Scikit-learn (where applicable)

## Notebook

See the Jupyter Notebook for the complete analysis, visualisations, statistical modelling and findings.

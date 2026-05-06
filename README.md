# Bellabeat Case Study: Smart Device Fitness Data Analysis

**Author:** Thabiso Letlala  
**Date:** May 2026  
**Tools Used:** R, RStudio, `tidyverse`, `ggplot2`, `lubridate`

## 📖 Overview
This repository contains my data analysis portfolio project based on the Google Data Analytics Professional Certificate. The objective of this case study is to analyse smart device usage data in order to gain insight into how consumers use non-Bellabeat smart devices (specifically Fitbit).

These insights are then applied to the Bellabeat product ecosystem to generate high-level, data-driven strategic marketing recommendations aimed at unlocking new growth opportunities.

## 🎯 Business Task
To analyse smart device usage data to identify trends in consumer habits and apply these insights to guide Bellabeat’s marketing strategy, empowering women with knowledge about their health and daily habits.

## 📂 Data Sourcing
The data used in this analysis is the public **Fitbit Fitness Tracker Data**, made available via Kaggle by Mobius. 
*   **Original Source:** [Fitbit Fitness Tracker Data (Kaggle)](https://www.kaggle.com/datasets/arashnic/fitbit)
*   The dataset contains minute-level output for physical activity, heart rate, and sleep monitoring from thirty eligible Fitbit users who consented to the submission of personal tracker data.

*Note: For efficiency and accuracy, this analysis focuses on daily aggregated tables and hourly step data rather than processing redundant minute-by-minute logs. The raw datasets are excluded from this repository via `.gitignore` per data privacy and storage best practices.*

## 🛠️ Methodology (The Data Analysis Process)
1. **Ask:** Defined the business problem and identified key stakeholders (Urška Sršen and Sando Mur).
2. **Prepare:** Evaluated the dataset and selected the most relevant tables (`dailyActivity`, `sleepDay`, `weightLogInfo`, and `hourlySteps`).
3. **Process:** Cleaned the data in R by standardising column names, removing duplicate records, and converting character strings into proper Datetime objects.
4. **Analyse:** Generated summary statistics and merged datasets to uncover correlations between movement, sedentary behaviour, and sleep patterns.
5. **Share:** Developed professional, publication-ready visualisations using `ggplot2` to clearly communicate findings.
6. **Act:** Formulated actionable marketing recommendations based on the analytical insights.

## 📊 Key Findings
* **Sedentary Lifestyles:** Users spend an average of 16.5 hours in a sedentary state per day.
* **Below-Target Steps:** The average daily step count is 7,638, falling short of the widely recommended 10,000 steps.
* **Sleep Impact:** There is a clear negative correlation between excessive sedentary behaviour and total minutes asleep.
* **Activity Trends:** Activity peaks heavily during the late afternoon/evening commutes. Users are highly active on Saturdays but experience a sharp drop-off in movement on Sundays.

## 💡 Strategic Recommendations
Based on the analysis, I recommend that Bellabeat's marketing team focus on:
1. **"Time to Move!" Nudges:** Implementing gentle push notifications to break up the 16.5-hour sedentary average.
2. **The "Sunday Reset" Campaign:** Promoting yoga, light walking, or mindfulness exercises on Sundays to bridge the gap between active Saturdays and the start of the workweek.
3. **Evening Wind-Down Prompts:** Encouraging sleep-hygiene routines around 20:00 to combat the negative effects of daytime inactivity on sleep quality.

## 📎 Files in this Repository
* `bellabeat_case_study.Rmd`: The complete R Markdown script containing the data cleaning, analysis, and visualisation code.
* `bellabeat_case_study.html`: The knitted, interactive HTML report showcasing the final analysis and charts.



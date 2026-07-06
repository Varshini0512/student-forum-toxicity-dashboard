# Student Forum Toxicity Dashboard

An R Shiny dashboard for exploring the cleaned student forum dataset and analyzing toxicity, sentiment, emotion, and department-wise patterns.

## Files

- `Streamlit_Toxic_app.py`: Main Shiny app code.
- `cleaned_student_forum_dataset_20000.csv`: Cleaned dataset used by the dashboard.

## Features

- Upload a cleaned dataset in CSV or XLSX format.
- View summary metrics for total rows, toxic comments, and non-toxic comments.
- Explore toxicity distribution and department-wise counts.
- Filter by department, year of study, gender, and post category.
- Inspect data in an interactive table.

## Requirements

Install these R packages before running the app:

- shiny
- dplyr
- ggplot2
- DT
- shinydashboard
- readxl

## Run Locally

Open R or RStudio in this folder and run:

```r
source("Streamlit_Toxic_app.py")
```

This will load the UI and server and start the app.

## Notes

- The app expects the uploaded dataset to contain columns such as `department`, `year_of_study`, `gender`, `post_category`, `toxicity_label`, `sentiment_score`, and `emotion_category`.
- The current code uses R Shiny, not Streamlit, despite the file name.

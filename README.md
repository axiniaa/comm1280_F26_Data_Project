# Are Movies Getting Longer?
### Feature-Film Runtimes, 1980–2025

Arina Axinia  
COMM 1280: Data Science for Communication | Fall 2026

## Overview

Lengthy films tend to generate more interest, but are films really becoming
lengthier? This project investigates that matter through the use of 363,038
IMDb movies released between 1980 and 2025.

The investigation focuses on the general length trends, variations in genres,
films with more IMDb votes, and the percentage of lengthy films.

## Research question

Have feature-film runtimes increased since 1980, and does the
pattern differ by genre and IMDb vote count?

## Main findings

- The median time is 90 minutes for the years 1980 and 2025.
- Changes in genre were small rather than continuously increasing.
- In 2025, movies with at least 10,000 IMDb votes had a median
  time of 113 minutes, while all eligible movies had a median time
  of 90 minutes.
- The percentage of movies that exceed 120 minutes was variable
  rather than continuously increasing.

In conclusion, the answer varies depending on which movies are
being considered. There is a different story when considering
highly voted movies.

## Data and methods

The main sources are
[IMDb title basics and ratings](https://developer.imdb.com/non-commercial-datasets/).
The sample includes IMDb movies released from 1980–2025 with
recorded runtimes of 40–300 minutes.

The cleaning notebook documents filtering, merging, and validation. It helped sort through the hundreds of thousands data files that were unorganized and paint a clearer view when doing the actual data analysis

The analysis notebook compares yearly mean and median runtimes, genre medians, overlapping vote-count thresholds, and the percentage
of films exceeding 120 minutes. It looks at graphs and charts that show real decade trends and displays very dense information in a way that is understandable to any viewer.

These results describe the eligible IMDb sample, not all theatrical releases. IMDb vote counts measure rating activity, not attendance.
One thing important to note is that the 2020–2025 comparison period is not a full decade given the current time the project was made, however the data within it is still helpful in getting the picture a little closer to the modern day comepared to leaving it out to end around the 2010s..

## Repository guide

| Folder | Contents |
|---|---|
| [data](data/) | Sources, data documentation, and cleaned dataset |
| [data_analysis](data_analysis/) | Notebooks, charts, and summary tables |
| [data_story](data_story/) | Data-story materials |
| [presentations](presentations/) | Project presentation materials |

## Notebooks

1. [Data cleaning](data_analysis/01_data_cleaning.ipynb):
   Reconstructs the cleaning workflow and validates the results
   against the existing analysis dataset.
2. [Runtime analysis](data_analysis/02_runtime_analysis.ipynb):
   Contains the four analyses, visualizations, and interpretations.

To reproduce the analysis, download the repository, open the runtime
analysis notebook in Jupyter, and run the cells in order with
`pandas` and `matplotlib` installed. See the
[analysis README](data_analysis/README.md) for detailed instructions.

AI tools were used to assist with Python coding, including debugging, troubleshooting errors, and developing data-analysis and visualization code. This disclosure applies to coding assistance, not to the written sections of the project.

The model was GPT 6.2 Sol.

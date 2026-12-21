# Data

This folder holds the datasets used in **Are Movies Getting Longer?**, a project that tracks how feature-film runtimes have changed from 1980 to 2025, overall, by genre and by popularity.

## Folder contents

| Folder | What's inside |
|---|---|
| [`raw/`](raw/) | Data as downloaded from its source, unchanged, plus small source tables |
| [`cleaned/`](cleaned/) | Data after cleaning, ready for analysis |

## Data sources

### 1. IMDb Non-Commercial Datasets

- **Source:** [IMDb Non-Commercial Datasets](https://developer.imdb.com/non-commercial-datasets/) (files at https://datasets.imdbws.com/)
- **Downloaded:** December 19, 2026
- **License:** personal and non-commercial use only, under IMDb's terms
- **Files used:**

| File | What it contains | In this repo? |
|---|---|---|
| `title.basics.tsv.gz` | Every IMDb title, with its type (movie, TV episode, short…), release year, runtime in minutes, and up to three genres. About 13 million rows. | **No.** At about 230 MB it is too large for GitHub. Download it from the link above. |
| `title.ratings.tsv.gz` | Average IMDb user rating (1–10) and number of votes for about 1.7 million titles | **Yes:** [`raw/title.ratings.tsv.gz`](raw/title.ratings.tsv.gz) |

IMDb updates these files daily, so a fresh download will have slightly different row counts.

### 2. The Numbers: Top Movies of Each Year

- **Source:** [The Numbers, Top Movies of Each Year](https://www.the-numbers.com/movies/), from Nash Information Services
- **Collected:** December 19, 2026
- **File:** [`raw/the_numbers_top_movie_by_year_1980_2025.csv`](raw/the_numbers_top_movie_by_year_1980_2025.csv), one row per year

This table lists the year's top-grossing film worldwide, along with yearly market figures copied from The Numbers. Each film's IMDb ID, runtime, genres and vote count were added by matching it to the IMDb data. The file lets the project ask a narrower question: **have the biggest blockbusters, the films most people actually see in theaters, gotten longer?**

| Column | Meaning |
|---|---|
| `year` | Release year |
| `total_movies` | Number of movies The Numbers tracks for that year |
| `avg_production_budget_usd` | Average production budget of films with a reported budget (USD, not adjusted for inflation) |
| `combined_worldwide_box_office_usd` | Combined worldwide box office for that year's films (USD, not adjusted for inflation) |
| `top_movie` | Top-grossing film worldwide, as named by The Numbers |
| `imdb_id` | Matching IMDb ID |
| `runtime_min` | Runtime in minutes (from IMDb) |
| `genres` | IMDb genres |
| `num_votes` | Number of IMDb ratings |

## Cleaned data

### `cleaned/imdb_movies_1980_2025.csv.gz`

- **Rows:** 363,038 feature films
- **Created by:** [`data_analysis/01_data_cleaning.ipynb`](../data_analysis/01_data_cleaning.ipynb)
- **Filters applied:**
  - Feature films only (no TV, shorts or video games)
  - Released 1980–2025
  - Runtime between 40 and 300 minutes
  - Ratings added where available
- **Format:** compressed CSV. Open it in Python with `pd.read_csv("imdb_movies_1980_2025.csv.gz")`; there's no need to unzip it first.

| Column | Meaning |
|---|---|
| `imdb_id` | IMDb's unique ID for the film |
| `title` | Film title |
| `year` | Release year |
| `runtime_min` | Runtime in minutes |
| `genres` | Up to three IMDb genres (`Unknown` if none listed) |
| `avg_rating` | Average IMDb user rating, blank if unrated |
| `num_votes` | Number of IMDb ratings, 0 if unrated |
| `main_genre` | First listed genre (`Unknown` if none listed) |
| `decade` | Decade of release |
| `over_2_hours` | True if runtime is over 120 minutes |
| `popularity_group` | Under 1k, 1k–10k, or 10k+ votes |

## How the rows narrow down

| Stage | Rows |
|---|---|
| All IMDb titles | 13,084,178 |
| Feature films only | 764,439 |
| 1980–2025, runtime 40–300 minutes | 363,038 |

AI tools were used to assist with coding in parts of the data cleaning and formatting, not the actual writing but the coding behind making the graphs and checking if the analysis tables were pulled correctly. They were also used to troubleshoot incorrect code or mistakes. GPT 6.2 Sol is the model used.

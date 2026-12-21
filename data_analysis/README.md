# Data Analysis: Are Movies Getting Longer?

This folder contains the Python notebook, visualizations, and summary
tables used to examine changes in feature-film runtimes from 1980 to 2025.

## Research question

Have feature-film runtimes increased from 1980 to 2025, and does the
pattern differ by genre and IMDb vote count?

## Analysis notebook

[02_runtime_analysis.ipynb](02_runtime_analysis.ipynb)

The notebook loads the cleaned IMDb dataset, checks its contents,
and carries out four descriptive analyses. It includes the Python
code, tables, charts, and written interpretations of the results.

### 1. Overall runtime trends

Calculates the median and mean runtime for each release year,
along with the number of eligible films.

### 2. Runtime trends by genre

Compares median runtimes for action, drama, comedy, and horror
films by decade. Films with multiple genre labels appear in
each applicable group.

### 3. Runtime trends by IMDb vote count

Compares yearly median runtimes for:
- All eligible films.
- Films with at least 1,000 IMDb votes.
- Films with at least 10,000 IMDb votes.

These groups overlap. Vote counts measure IMDb rating activity,
not theater attendance.

### 4. Films longer than two hours

Calculates the percentage of eligible films with runtimes
greater than 120 minutes in each release period.

## Input data

The notebook uses:

[`imdb_movies_1980_2025.csv.gz`](../data/cleaned/imdb_movies_1980_2025.csv.gz)

The cleaned dataset contains 363,038 IMDb movies released from
1980 to 2025 with recorded runtimes between 40 and 300 minutes.
It includes release year, runtime, genres, ratings, and vote counts.

The file is gzip-compressed. Pandas reads it directly without
requiring manual extraction.

See the [data documentation](../data/README.md) for source
information, column definitions, and cleaning rules.

## Saved visualizations

| File | Description |
|---|---|
| [yearly_runtime.png](figures/yearly_runtime.png) | Mean and median runtime by release year |
| [runtime_by_genre.png](figures/runtime_by_genre.png) | Median runtime by genre and decade |
| [runtime_by_popularity.png](figures/runtime_by_popularity.png) | Median runtime by IMDb vote-count threshold |
| [share_over_two_hours.png](figures/share_over_two_hours.png) | Percentage of films longer than 120 minutes |

## Summary tables

| File | Description |
|---|---|
| [yearly_runtime_summary.csv](tables/yearly_runtime_summary.csv) | Yearly film counts, median runtimes, and mean runtimes |
| [genre_runtime_summary.csv](tables/genre_runtime_summary.csv) | Median runtimes and film counts by genre and decade |
| [popularity_runtime_summary.csv](tables/popularity_runtime_summary.csv) | Yearly median runtimes and film counts for each vote-count sample |
| [long_film_summary.csv](tables/long_film_summary.csv) | Counts and percentages of films longer than two hours |

## Main findings

- The yearly median runtime was 90 minutes in both 1980 and 2025,
  with declines and recoveries in the intervening years.
- Genre changes were modest rather than consistently upward.
  Action, drama, and comedy had slightly higher medians in
  2020–2025 than in the 1980s, while horror had a lower median.
- In 2025, films with at least 10,000 IMDb votes had a median
  runtime of 113 minutes, compared with 90 minutes for all
  eligible films released that year.
- The share of films longer than two hours fluctuated.
  It increased from 8.97% in the 2010s to 10.99% in 2020–2025,
  but remained below the 1990s share.

These results describe the eligible IMDb sample and should not
be interpreted as evidence that all theatrical movies have
become longer.

## How to run the notebook

1. Download or clone the full repository so the folder structure
   is preserved.
2. Open `02_runtime_analysis.ipynb` in JupyterLab or Jupyter Notebook.
3. Use a Python environment with `pandas` and `matplotlib` installed.
   The notebook also uses Python's built-in `pathlib` module.
4. Keep the notebook's working directory set to `data_analysis`
   so the relative data path resolves correctly.
5. Run the cells from top to bottom.

The notebook reads the cleaned dataset from:

`../data/cleaned/imdb_movies_1980_2025.csv.gz`

Running the analysis saves charts in `figures/` and summary
tables in `tables/`.

## Limitations

- IMDb coverage and the composition of recorded films may vary
  across release years.
- The dataset is not restricted to verified theatrical releases
  and includes documentary-tagged movies.
- The analysis excludes films without usable year or runtime
  information and restricts runtimes to 40–300 minutes.
- Genre groups overlap.
- IMDb vote counts reflect the download date and do not provide
  equal observation time after each film's release.
- The final release-period group covers 2020–2025, not a full decade.
- The analyses describe patterns rather than establish causation
  or statistical significance.

## Related project sections

- [Data and source documentation](../data/README.md)
- [Data story](../data_story/)
- [Presentations](../presentations/)
- [Project home](../README.md)

## AI assistance with coding

AI tools were used to assist with coding in parts of this analysis, not the actual writing but the coding behind making the graphs and checking if the analysis tables were pulled correctly. They were also used to troubleshoot incorrect code or mistakes. GPT 6.2 Sol is the model used.

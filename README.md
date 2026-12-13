# Anime on Kitsu: Collecting, Inspecting, Cleaning and Exploring Real API Data

Final project for **Data Science Methodology** (Fall 2026), Faculty of Computers and Data Science, Alexandria University.

The project takes the 2,000 most popular anime from the public [Kitsu API](https://kitsu.io) and walks through a full data workflow: **collection → inspection → cleaning → exploratory data analysis (EDA)**. Everything is done in a single Jupyter notebook.

## Team

- Anas Mohamed Abdelbasir Mohamed
- Seif Mohamed Abdelhamid Hassan
- Ahmed Gamal Ahmed Mohamed

## Project Overview

| Stage | What we did |
|-------|-------------|
| 1. Data Collection | Pulled up to 2,000 anime records from the Kitsu API, sorted by popularity (`user_count`) |
| 2. Data Inspection | Checked missing values, data types, duplicates, wrong values, inconsistent text and outliers |
| 3. Data Cleaning | Fixed every problem found and documented the reason for each decision |
| 4. EDA | Asked 6 questions about the data and answered each one with a chart |

> **Why Kitsu?** We first planned to use the Jikan API (MyAnimeList), but its server kept timing out. Kitsu offers similar data and needs no API key.

## Data Source

- **API:** `https://kitsu.io/api/edge/anime` (public JSON:API endpoint, no key required)
- **Method:** 100 pages × 20 records per page, sorted by `-user_count`
- **Reliability:** each page is validated and retried with increasing waits (exponential backoff). If a page still fails, the notebook stops instead of silently saving an incomplete dataset.
- **Rate limiting:** a 1-second pause between successful requests, plus a request timeout.
- **Ethics:** only public anime metadata is collected, no personal user data. Used for educational purposes.

Because the ranking is live and changes while pages are being fetched, the result is a **snapshot**: some anime can shift between pages and appear twice, or be missed.

## Dataset

The raw data has **2,000 rows × 21 columns**. After cleaning it has **1,998 rows × 17 columns**.

| Feature | Description |
|---------|-------------|
| `anime_id` | Kitsu ID of the anime |
| `slug` | URL-friendly name |
| `title` | Main title (usually the romanized Japanese name) |
| `title_en` | Official English title, if one exists |
| `title_ja` | Title in Japanese script |
| `show_type` | Format: TV, movie, OVA, ONA, special, music |
| `status` | Airing status (finished, current, tba, ...) |
| `start_date` / `end_date` | First air date / last episode date |
| `episode_count` | Number of episodes |
| `episode_length` | Length of one episode (minutes) |
| `total_length` | Total runtime given by Kitsu (minutes) |
| `average_rating` | Average user rating on Kitsu (0–100) |
| `user_count` | Users who added the anime to their library (popularity) |
| `favorites_count` | Users who marked it as a favorite |
| `popularity_rank` | Rank by `user_count` (1 = most popular) |
| `rating_rank` | Rank by rating (1 = best rated) |
| `age_rating` | Age rating code (G, PG, R, R18) |
| `age_rating_guide` | Free-text description of the age rating |
| `nsfw` | Adult content flag |
| `synopsis` | Story description |

## Data Inspection Findings

- **Missing values:** some are structural, for example currently airing shows have no `end_date` or final `episode_count`. These were kept, not treated as errors.
- **Data types:** dates stored as strings, and count/rank columns stored as floats because of missing values.
- **Duplicates:** repeated `anime_id` rows caused by live pagination. Same title with a different ID (e.g. a movie and a TV version) is a different release and was **not** removed.
- **Wrong values:** a placeholder record titled `deleted`, and a `total_length` column that contradicts `episode_count × episode_length`.
- **Inconsistent text:** mixed casing in `show_type` (`TV` vs `movie`) and many spelling variants in `age_rating_guide`.
- **Outliers (IQR method):** long-running shows, movies and extremely popular titles. These are real values, so they were **kept**.

## Data Cleaning Steps

1. Removed duplicate `anime_id` rows (kept the first) and the `deleted` placeholder record.
2. Dropped unreliable or redundant columns: `total_length`, `nsfw`, `slug`, `age_rating_guide`, `synopsis`.
3. Stripped whitespace and standardized casing for `show_type`, `status` and `age_rating`.
4. Filled missing `title_en`, `title_ja` and `age_rating` with `Unknown`. Structural gaps (`end_date`, `episode_count`) were kept as missing. Impossible values would be set to missing rather than deleting the row.
5. Converted dates to `datetime`, count/rank columns to nullable `Int64`, and labels to `category`.
6. Added a new `start_year` column for time-based analysis.

| | Raw | Clean |
|---|-----|-------|
| Rows | 2,000 | 1,998 |
| Columns | 21 | 17 |
| Missing cells | 351 | 29 |

## Exploratory Data Analysis

Each question is answered with a visualization:

1. How are anime ratings distributed?
2. Do popular anime tend to have higher ratings?
3. Which show type gets the highest ratings on average?
4. How has the number of anime released per year changed since 1990?
5. Does the number of episodes affect the rating?
6. What are the most common age ratings among popular anime?

## Tech Stack

- Python 3
- `requests` for the API
- `pandas`, `numpy` for data handling
- `matplotlib`, `seaborn` for visualization
- `scipy` for statistics

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/isaif88/Anime-on-Kitsu-Data-Project.git
cd Anime-on-Kitsu-Data-Project

# 2. Install dependencies
pip install requests pandas numpy matplotlib seaborn scipy jupyter

# 3. Open the notebook
jupyter notebook
```

Run the notebook from top to bottom. It needs an internet connection for the collection step (about 2 minutes because of the 1-second delay between pages) and generates:

- `anime_raw.csv`: the raw collected data
- `anime_clean.csv`: the cleaned data used for EDA

> Since Kitsu's ranking is live, a new run may return slightly different records than the original snapshot.

## Project Structure

```
Anime-on-Kitsu-Data-Project/
├── <your-notebook-name>.ipynb   # full project: collection → cleaning → EDA
├── anime_raw.csv                # generated by the notebook
├── anime_clean.csv              # generated by the notebook
└── README.md
```

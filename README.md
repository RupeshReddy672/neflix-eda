# Netflix Exploratory Data Analysis

An exploratory data analysis (EDA) project that examines Netflix's catalog to identify patterns in content type, release and addition years, genres, countries, ratings, durations, directors, and content age.


The analysis is implemented in [`netflix_eda.ipynb`](netflix_eda.ipynb), and the generated visualizations are stored in [`images/`](images/).

## Dataset

The project uses [`data/netflix_titles.csv`](data/netflix_titles.csv), a catalog dataset containing 8,807 titles and 12 columns.

| Column | Description |
|---|---|
| `show_id` | Unique title identifier |
| `type` | Movie or TV Show |
| `title` | Title name |
| `director` | Director(s) |
| `cast` | Cast members |
| `country` | Country or countries of production |
| `date_added` | Date the title was added to Netflix |
| `release_year` | Original release year |
| `rating` | Content rating |
| `duration` | Runtime or number of seasons |
| `listed_in` | Genre and category labels |
| `description` | Short title description |

The catalog contains **6,131 movies** and **2,676 TV shows**, with releases ranging from 1925 to 2021.

## Analysis

The notebook covers:

- Dataset inspection and missing-value analysis
- Duplicate removal
- Date parsing and extraction of year and month added
- Correction of duration values stored in the `rating` column
- Missing-value replacement for selected categorical fields
- Creation of duration value/unit and content-age features
- Exploratory visualizations by content type, year, month, country, genre, rating, director, and duration

## Key Findings

- Movies make up approximately 69.6% of the catalog, while TV shows make up approximately 30.4%.
- The most represented country is the United States, followed by India and the United Kingdom.
- The most common genres include International Movies, Dramas, Comedies, International TV Shows, and Documentaries.
- Rajiv Chilaka is the most frequent director in the catalog, followed by Jan Suter and Raúl Campos.

These findings are based on the complete dataset and may change if the source CSV is updated.

## Visualizations

### Movies vs. TV Shows

Compares the number of movies and TV shows in the catalog, showing the overall balance between the two content types.

![Movies vs TV Shows](images/movies_vs_tvshows.png)

### Titles Added Per Year

Shows how many titles of each type were added to Netflix each year, making changes in catalog additions over time easier to compare.

![Titles Added Per Year](images/titles_added_per_year.png)

### Titles Added Per Month

Compares additions across calendar months to highlight seasonal patterns in when titles were added.

![Titles Added Per Month](images/titles_added_per_month.png)

### Titles Added Per Year by Type

Breaks yearly additions down by movies and TV shows in a heatmap; darker cells indicate more titles added.

![Titles Added Per Year by Type](images/titles_added_per_year_by_type.png)

### Top Countries

Ranks the ten countries associated with the most titles. Titles listing multiple countries contribute to each country shown.

![Top Countries](images/top_countries.png)

### Top Genres

Displays the ten most frequent genre labels across the catalog. Titles with multiple labels are counted under each one.

![Top Genres](images/top_genres.png)

### Top Directors

Ranks directors by the number of catalog titles credited to them; titles with multiple directors contribute to each director.

![Top Directors](images/top_directors.png)

### Rating Distribution

Shows the number of titles in each content-rating category, separated by movies and TV shows. Missing ratings are labeled as unknown.

![Rating Distribution](images/rating_distribution.png)

### Movie Duration Distribution

Shows how movie runtimes are distributed in minutes, helping reveal common movie lengths and unusually short or long titles.

![Movie Duration Distribution](images/movie_duration_distribution.png)

### TV Show Seasons Distribution

Shows the distribution of TV show lengths by number of seasons, based on the season count recorded in the dataset.

![TV Show Seasons Distribution](images/tvshow_seasons_distribution.png)

### Content Age Distribution

Compares content age by type, calculated as the year a title was added to Netflix minus its release year. Only non-negative ages are included.

![Content Age Distribution](images/content_age_distribution.png)

## Project Structure

```text
netflix-eda/
├── data/
│   └── netflix_titles.csv
├── images/
│   ├── content_age_distribution.png
│   ├── movie_duration_distribution.png
│   ├── movies_vs_tvshows.png
│   ├── rating_distribution.png
│   ├── titles_added_per_month.png
│   ├── titles_added_per_year.png
│   ├── titles_added_per_year_by_type.png
│   ├── top_countries.png
│   ├── top_directors.png
│   ├── top_genres.png
│   └── tvshow_seasons_distribution.png
├── netflix_eda.ipynb
├── requirement.txt
└── README.md
```

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- NumPy
- pandas
- Matplotlib
- Seaborn

All Python packages used for the development environment are listed in [`requirement.txt`](requirement.txt).

## Setup

Clone or download the project, enter the project directory, and create a virtual environment:

```bash
cd netflix-eda
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install -r requirement.txt
```

## Run the Notebook

Start Jupyter from the project directory:

```bash
jupyter notebook netflix_eda.ipynb
```

Run the notebook cells from top to bottom. The plotting cells save the generated PNG files into the `images/` directory.
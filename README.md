# Netflix Exploratory Data Analysis

An exploratory data analysis of 8,807 Netflix movies and TV shows, using Python, Pandas, Matplotlib and Seaborn. I asked 10 questions about what Netflix offers and how its catalog grew, cleaned a messy real-world dataset, and answered each question with a chart.


The analysis is implemented in [`netflix_eda.ipynb`](netflix_eda.ipynb), and the generated visualizations are stored in [`images/`](images/).


## Dataset


[Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) on Kaggle: 8,807 titles with type, director, cast, country, date added, release year, rating, duration and genres. The catalog snapshot runs to September 2021.
 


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

The dataset isn't included in this repo. To run the notebook, download `netflix_titles.csv` from Kaggle and put it in a `data/` folder.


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

- **Movies dominate.** 70% of titles (6,131) are movies; 30% (2,676) are TV shows.
- **Growth peaked in 2019.** Netflix added 1,424 movies in 2019, up from 253 in 2016. TV additions leveled off at about 590 a year in 2019–2020.
- **The US leads by a wide margin.** The United States appears on 46% of titles with a known country, more than India, the UK and Canada combined.
- **International content is the biggest genre.** "International Movies" (2,752) and "Dramas" (2,427) are the most common tags.
- **Movies run about an hour and a half.** The median is 98 minutes; 64% run 80–120 minutes.
- **Most shows don't get a second season.** 67% of TV shows have only one season.
- **The catalog skews adult.** 46% of titles are rated for mature audiences (TV-MA, R or NC-17).
- **TV arrives fresh; movies arrive older.** 52% of TV shows were added in their release year, compared with 30% of movies.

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

# Method 2
## How to run
 
```
git clone https://github.com/RupeshReddy672/netflix-eda.git
cd netflix-eda
python -m venv .venv
.venv\Scripts\activate        # Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook netflix_eda.ipynb
```
 

## Limitations
 
- 30% of titles have no director and 9% have no country, so those results use only the titles with known values.
- 2021 covers only January to September, so it looks lower than a full year would.
- The data shows what Netflix listed, not what people watched.
## What I learned / what I'd do next
 
- Real data is messy: the cleaning step took longer than the analysis, and small issues (like durations in the rating column) would have broken later charts if I'd skipped it.
- `explode()` is essential whenever one cell holds several values.
- Next, I'd compare US and Indian content side by side and turn the best charts into an interactive Streamlit dashboard.
 
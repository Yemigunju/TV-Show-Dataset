# TV Show & Movie Catalog Analysis

## Project Description
This project explores a catalogue of TV shows and movies using Python and Pandas. It examines the distribution of titles by content type, country, genre, director, date added and duration, while also performing basic data cleaning and exploratory data analysis (EDA).

The analysis is intended to turn a raw content catalogue into useful insights about content distribution and catalogue characteristics.

> **File note:** The uploaded project is a Jupyter Notebook (`.ipynb`) and the analysis is implemented with **Python/Pandas**, not SQL. The README therefore describes the work that is actually contained in the notebook.

## Objectives
- Inspect the structure, completeness and quality of the dataset.
- Standardise selected content-type, country and rating values.
- Convert the `date added` field into a date format and derive year/month fields.
- Separate multiple genres into individual records for genre analysis.
- Identify countries with the largest number of catalogue entries.
- Identify the most frequently appearing director (excluding missing director labels).
- Explore genre popularity, country/genre combinations and content duration.
- Visualise selected relationships using charts.

## Dataset Overview
The notebook analyses **8,790 records** and initially identifies **9 source columns**:

| Column | Description |
|---|---|
| `show_id` | Unique catalogue identifier |
| `Type` | Content type, such as Movie or TV Show |
| `title` | Title of the movie or TV show |
| `director` | Director name |
| `Country` | Country associated with the title |
| `date added` | Date the title was added to the catalogue |
| `rating` | Content age/classification rating |
| `duration` | Movie runtime or TV-show season information |
| `listed_in` | Genre/category labels |

The notebook adds derived fields such as `year`, `year_month`, `genre` (in an expanded genre dataset), and `tv_series_duration`.

## Tools and Libraries
- Python
- Jupyter Notebook / Google Colab
- Pandas
- Matplotlib
- Seaborn
- FuzzyWuzzy is imported in the notebook, although the visible analysis does not rely on it.

## Analysis and Workflow
1. **Data loading and inspection:** Read the CSV into a Pandas DataFrame and inspect sample records, data types, descriptive statistics and unique values.
2. **Missing-value and quality checks:** Check null values and inspect inconsistent entries in categorical columns.
3. **Date transformation:** Convert `date added` to datetime and derive `year` and `year_month`.
4. **Genre expansion:** Split the comma-separated `listed_in` values and reshape them into individual genre rows.
5. **Category standardisation:** Map selected variations in content type, country and rating values to consistent labels.
6. **Director analysis:** Count director appearances after excluding rows labelled `Not Given`.
7. **Country analysis:** Calculate country-level title counts and identify the highest- and lowest-count countries.
8. **Genre and country/genre analysis:** Identify the most common genre and the most frequent country/genre combination.
9. **Duration analysis:** Explore duration values and calculate average duration by country.
10. **Visual exploration:** Create a duration-by-country boxplot, a date-added/duration KDE plot and a country/content-type heatmap.

## Key Findings from the Notebook
- The dataset contains **8,790 catalogue records**.
- The country field's highest counts are **United States (2,952)**, **India (1,047)**, **United Kingdom (620)** and **Pakistan (419)**. The label `Not Given` appears 287 times.
- **Rajiv Chilaka** is returned as the most frequently appearing director after excluding `Not Given`.
- **International Movies** is the most frequently listed genre, with **2,752** occurrences.
- The most frequent country/genre combination reported is **United States – Documentaries**, with **232** occurrences.
- The notebook reports 8,788 successfully parsed `date added` values after date conversion, meaning two values became missing during parsing.

These are the results recorded in the notebook outputs; they have not been independently recalculated from a separate source dataset.

## Visualisations

### 1. Duration by Country — Boxplot
Shows the distribution of the duration field across countries. The notebook's duration-cleaning step removes non-numeric characters, so TV-show season counts and movie runtimes are both represented numerically in this plot. Interpret comparisons cautiously because these are different measures.

![Duration by country boxplot](images/duration_by_country_boxplot.png)

### 2. Date Added vs Duration — KDE Plot
Shows a kernel-density view of the relationship between the date-added field and the numeric duration field, using rows with non-null values for both fields.

![Date added versus duration KDE plot](images/date_added_vs_duration_kde.png)

### 3. Country and Content Type — Heatmap
Shows the count of catalogue entries grouped by country and content type.

![Country and content type heatmap](images/country_content_type_heatmap.png)

## How to Run the Notebook
1. Download or clone this project.
2. Open `TV_Show_Data_Set_Opeyemi_Morakinyo (1) (1).ipynb` in Jupyter Notebook or Google Colab.
3. Upload the source CSV dataset to your environment.
4. Update the `pd.read_csv(...)` path in the first notebook cell to point to the CSV file in your environment.
5. Run the notebook cells from top to bottom.

### Dependencies
Install the main libraries if they are not already available:

```bash
pip install pandas matplotlib seaborn
```

The notebook also includes an installation/import step for `fuzzywuzzy`:

```bash
pip install fuzzywuzzy
```

## Data Quality Notes and Limitations
- The original notebook contains inconsistent values in fields such as `Type`, `Country`, `rating` and `title`. The standardisation mappings cover selected variations only; they do not resolve every possible spelling or abbreviation.
- The initial inspection reports no nulls in the original nine columns, but date parsing later produces two missing dates (`NaT`).
- The notebook's duration conversion strips all non-numeric characters. This converts values such as `90 min` and `1 Season` into numbers, but it also makes movie minutes and TV-show season counts incomparable.
- The subsequent TV-series-duration extraction checks for the word `Season` after the duration field has already been converted to integers. As a result, that step may not correctly retain season descriptions.
- The notebook generates random ratings for titles in one cell. Those generated values are synthetic and should not be treated as actual audience or critic ratings.
- The country-duration boxplot may be difficult to interpret when many countries are displayed, and the KDE plot combines date and duration values with different units.
- Some code comments refer to “movies” even where the analysis includes both movies and TV shows.

## Recommended Improvements
- Keep the original duration field unchanged and create separate numeric fields for `runtime_minutes` and `number_of_seasons`.
- Standardise country names and content types comprehensively, preferably using a documented mapping table.
- Preserve the original raw data and perform cleaning on a copy.
- Use a separate genre-level table/dataframe for genre counts to avoid double-counting titles.
- Add clearer visualisations, such as top 10 countries, content-type distribution, genre ranking and titles added by year.
- Remove synthetic random ratings from any analysis presented as factual.
- If SQL is a project requirement, load the cleaned data into a relational database and write equivalent SQL queries; the current notebook itself does not contain SQL queries.

## Project Structure
```text
TV-Show-Catalog-Analysis/
├── TV_Show_Data_Set_Opeyemi_Morakinyo (1) (1).ipynb
├── README.md
└── images/
    ├── duration_by_country_boxplot.png
    ├── date_added_vs_duration_kde.png
    └── country_content_type_heatmap.png
```

## Author
**Opeyemi Morakinyo**

## Project Purpose
A portfolio project demonstrating data inspection, data cleaning, transformation, exploratory analysis and visualisation using Python and Pandas.

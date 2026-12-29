# Google Play Store App Insights

An end-to-end Exploratory Data Analysis (EDA) project on Google Play
Store applications and user reviews. The project examines app ratings,
categories, installs, pricing, size, update activity, genre performance,
and user-review sentiment to understand patterns in app popularity and
user satisfaction.

## Project Objectives

-   Understand the structure and quality of the Google Play Store
    datasets.
-   Clean and prepare app and user-review data for analysis.
-   Explore app characteristics and distribution patterns.
-   Investigate relationships between ratings, installs, price, size,
    category, genre, and update activity.
-   Analyze user-review sentiment and identify recurring review themes.
-   Present findings through Python visualizations and notebook
    explanations.

## Datasets

The project uses two CSV datasets:

  ---------------------------------------------------------------------------------------
  Dataset                                                 Raw shape Description
  ------------------------------------ ---------------------------- ---------------------
  `googleplaystore.csv`                    10,841 rows × 13 columns App metadata,
                                                                    including category,
                                                                    rating, reviews,
                                                                    installs, type,
                                                                    price, size, content
                                                                    rating, genres, and
                                                                    last-updated date.

  `googleplaystore_user_reviews.csv`        64,295 rows × 5 columns User review text,
                                                                    sentiment label,
                                                                    sentiment polarity,
                                                                    and subjectivity.
  ---------------------------------------------------------------------------------------

Cleaned versions are stored in `data/clean/`.

## Repository Structure

``` text
google-play-store-app-insights/
├── data/
│   ├── raw/
│   │   ├── googleplaystore.csv
│   │   └── googleplaystore_user_reviews.csv
│   └── clean/
│       ├── googleplaystore_cleaned.csv
│       └── googleplaystore_user_reviews_cleaned.csv
├── docs/
│   └── data_dictionary.md
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_medium_level_eda.ipynb
│   └── 05_advanced_level_eda.ipynb
├── reports/
│   ├── figures/
│   └── final_report.md
├── main.py
├── .gitignore
└── README.md
```

## Tools and Technologies

-   **Python** -- analysis and data processing
-   **Pandas** and **NumPy** -- data cleaning, transformation, and
    aggregation
-   **Matplotlib** and **Seaborn** -- data visualization
-   **Scikit-learn** -- TF-IDF text feature extraction
-   **Jupyter Notebook** -- documented analysis workflow
-   **Git and GitHub** -- version control and project hosting

## Project Workflow

1.  **Data exploration:** inspected dataset dimensions, columns, data
    types, missing values, duplicates, and sample records.
2.  **Data cleaning:** corrected malformed data, removed exact
    duplicates, converted columns to appropriate data types, and saved
    cleaned datasets.
3.  **Basic-level EDA:** explored app ratings, categories, size, pricing
    type, content ratings, installs, reviews, and update years.
4.  **Medium-level EDA:** examined correlations, category ratings,
    paid-app ratings, content-rating distributions, popular genres,
    update intervals, app size versus installs, review counts, app
    types, and category installs.
5.  **Advanced-level EDA:** investigated highest-rated apps, update
    trends, ratings by install range and genre, and review
    sentiment/themes.
6.  **Reporting:** summarized findings and limitations in a final
    report.

## Data Cleaning Summary

### Google Play Store apps

-   Original shape: **10,841 × 13**.
-   Removed one malformed row (index 10472).
-   Removed **483 exact duplicate rows**.
-   Cleaned shape: **10,357 × 13**.
-   Preserved repeated app names where records were not exact
    duplicates.
-   Converted `Reviews` and `Installs` to integer values and `Price` to
    numeric values.
-   Converted app size to MB; values recorded in KB were converted,
    while `Varies with device` was represented as missing.
-   Converted `Last Updated` to datetime.
-   Preserved missing ratings and version information rather than
    imputing unsupported values.
-   Set the missing app type for *Command & Conquer: Rivals* to `Free`,
    consistent with its zero price.

### User reviews

-   Original shape: **64,295 × 5**.
-   Removed **26,868** rows with missing review text.
-   Removed **7,735** exact duplicate rows.
-   Cleaned shape: **29,692 × 5**.
-   No missing values remained in the cleaned review dataset.

## Key Findings

### Basic-level EDA

-   Average app rating: approximately **4.19**.
-   Number of app categories: **33**.
-   Free apps: **9,592 (92.61%)**; paid apps: **765 (7.39%)**.
-   Most common content rating: **Everyone**.
-   Apps with ratings of at least 4.0: **6,947**.
-   Free app records had a much higher average review count than paid
    app records.
-   The highest-install records included Google Drive, Google Play
    Games, Facebook, and Instagram, with install counts of 1 billion.
    Google Drive appeared more than once because multiple records were
    retained.
-   The GAME category had the highest average app size among the
    categories shown (**44.13 MB**).
-   **6,934** app records had a last-updated year of 2018.

### Medium-level EDA

-   Install count and rating had a very weak positive correlation
    (**0.0509**).
-   EVENTS had the highest category average rating (**4.44**); DATING
    had the lowest (**3.97**).
-   Paid-app ratings varied across price points; higher prices did not
    consistently correspond to higher ratings.
-   Most content-rating groups had median ratings around **4.2--4.3**;
    some groups had few observations.
-   Among apps with more than one million installs, Tools, Action, and
    Photography were among the most common genres.
-   The average gap between consecutive recorded update dates for
    repeated app records was **7.88 days**. This is not a complete
    update history.
-   The Size-versus-Installs scatter plot did not show an obvious strong
    relationship.
-   Facebook and WhatsApp Messenger records had some of the highest
    review counts; repeated records for the same app were present.
-   Free apps were more numerous than paid apps across every
    content-rating group in the crosstab.
-   GAME had the highest total installs by category, followed by
    COMMUNICATION and SOCIAL.

### Advanced-level EDA

-   The top 10 highest-rated records all had a rating of **5.0**. Ríos
    de Fe had the most reviews in this top 10 (141), while Oración CX
    had the most installs (5,000).
-   Monthly app updates increased over time, with a pronounced peak
    in 2018. No clear repeating seasonal pattern was visible.
-   Average ratings across install bins were generally above 4.0. The
    10M--100M install group had the highest average (approximately
    **4.39**); the 1K--10K group had the lowest (approximately
    **4.03**).
-   After filtering to genres with at least 10 records, Casual;Brain
    Games had the highest average rating (**4.47**) and Educational the
    lowest (**3.87**).
-   The review sentiment analysis included **28,250 matched reviews**.
    High-rated apps had a larger positive-review share (**65.7%**) than
    low-rated apps (**53.2%**). Low-rated apps had a larger
    negative-review share (**27.8%**) than high-rated apps (**20.6%**).
-   TF-IDF terms in high-rated app reviews included "good," "game,"
    "love," "great," and "easy." Low-rated app reviews included terms
    such as "update," "fix," "bad," and "want." These are indicative
    terms, not definitive classifications of each review's meaning.

## Visualizations

The notebooks include plots for distributions and comparisons such as
app-size distribution, ratings by content rating, app size versus
installs, update trends, ratings by install range, genre ratings, common
review terms, and sentiment distribution.

Saved figure files include:

-   `C:\Users\utkar\Desktop\Jobaaj\google-play-store-app-insights\reports\figures\distribution_of_app_sizes.png`
-   `C:\Users\utkar\Desktop\Jobaaj\google-play-store-app-insights\reports\figures\ratings_by_content_rating.png`
-   `C:\Users\utkar\Desktop\Jobaaj\google-play-store-app-insights\reports\figures\app_size_vs_installs.png`

Other charts are available in the relevant notebooks.

## How to Run

1.  Clone the repository:

    ``` bash
    git clone https://github.com/utkarshdhangar5/google-play-store-app-insights.git
    cd google-play-store-app-insights
    ```

2.  Install the required Python packages in your environment:

    ``` bash
    pip install pandas numpy matplotlib seaborn scikit-learn jupyter
    ```

3.  Open the project in VS Code or Jupyter.

4.  Run the notebooks in order, from `01_data_exploration.ipynb` through
    `05_advanced_level_eda.ipynb`.

The notebooks use relative paths to read the cleaned datasets from
`data/clean/`. Run the data exploration and cleaning notebooks first if
the cleaned files are not present.

## Limitations

-   The app dataset contains multiple non-identical records for some app
    names. Many analyses are record-based unless explicitly grouped by
    app name; top-record lists should not automatically be interpreted
    as unique-app lists.
-   Missing ratings and app sizes were not imputed, so calculations
    involving those columns use available values.
-   The app update dataset ends in 2018. The large final-period spike
    and decline should be interpreted in light of possible incomplete
    final-month coverage.
-   The 7.88-day update interval is calculated from consecutive dates
    among repeated records, not a full version-by-version update
    history.
-   Some genre combinations have very few records. Genre comparisons
    were therefore filtered to at least 10 records for the more
    meaningful top/bottom comparison.
-   The review dataset is smaller after removing missing review text and
    exact duplicates. Sentiment findings apply to the matched review
    sample, not necessarily every app user.
-   TF-IDF highlights terms that are statistically informative in the
    selected text groups; it does not independently understand context,
    sarcasm, or the exact reason for dissatisfaction.

## Conclusion

This project uses a structured EDA workflow to understand the Google
Play Store app landscape from both app metadata and user-review
perspectives. The analysis shows that high ratings, popularity, app
size, price, and genre do not move together in a simple way. Review
sentiment adds another perspective: high-rated apps have a greater share
of positive reviews, while low-rated apps show more negative feedback
and terms associated with updates and fixes.

Overall, the findings emphasize the importance of usability,
reliability, ongoing maintenance, and listening to user feedback
alongside app popularity and ratings.

------------------------------------------------------------------------

**Project:** Google Play Store App Insights\
**Author:** Utkarsh Dhangar\
**GitHub:** [utkarshdhangar5](https://github.com/utkarshdhangar5)

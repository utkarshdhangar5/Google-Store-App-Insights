# Google Play Store App Insights

## Final Exploratory Data Analysis Report

**Author:** Utkarsh Dhangar\
**Project type:** Exploratory Data Analysis (EDA)\
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn,
Jupyter Notebook

------------------------------------------------------------------------

## 1. Executive Summary

This project explores Google Play Store application metadata and user
reviews to understand app characteristics, popularity, ratings, update
activity, genre-level performance, and user sentiment. The work follows
a complete EDA process: initial data inspection, cleaning, basic
analysis, medium-level analysis, and advanced analysis.

Two datasets were used: an app metadata dataset containing 10,841 rows
and 13 columns, and a user reviews dataset containing 64,295 rows and 5
columns. After cleaning, the app dataset contained 10,357 rows and the
review dataset contained 29,692 rows.

The analysis found an average app rating of approximately 4.19, a strong
dominance of free apps, a very weak linear relationship between installs
and ratings, and substantial differences in review sentiment between
high-rated and low-rated apps. The findings suggest that app popularity
and ratings are related only weakly in this sample, while user feedback
provides useful signals about satisfaction and possible areas for
improvement.

## 2. Project Objectives

The project aimed to:

1.  Inspect and clean app metadata and user-review data.
2.  Understand the distribution of app ratings, categories, sizes,
    prices, installs, and content ratings.
3.  Compare app characteristics and performance across categories,
    genres, and app types.
4.  Explore relationships between installs, ratings, size, and other app
    attributes.
5.  examine app update activity over time.
6.  Analyze sentiment and recurring terms in user reviews.
7.  Communicate findings and limitations through notebook visualizations
    and this report.

## 3. Dataset Description

### 3.1 Google Play Store app dataset

  -----------------------------------------------------------------------
  Attribute                           Details
  ----------------------------------- -----------------------------------
  File                                `googleplaystore.csv`

  Original dimensions                 10,841 rows × 13 columns

  Main fields                         App, Category, Rating, Reviews,
                                      Size, Installs, Type, Price,
                                      Content Rating, Genres, Last
                                      Updated, Current Ver, Android Ver

  Purpose                             Analyze app characteristics,
                                      ratings, popularity, pricing, and
                                      update activity
  -----------------------------------------------------------------------

### 3.2 User reviews dataset

  ------------------------------------------------------------------------
  Attribute                           Details
  ----------------------------------- ------------------------------------
  File                                `googleplaystore_user_reviews.csv`

  Original dimensions                 64,295 rows × 5 columns

  Main fields                         App, Translated_Review, Sentiment,
                                      Sentiment_Polarity,
                                      Sentiment_Subjectivity

  Purpose                             Examine review sentiment and common
                                      review language
  ------------------------------------------------------------------------

## 4. Data Cleaning and Preparation

### 4.1 App dataset

The original app dataset contained 10,841 rows and 13 columns.

Cleaning steps:

-   Removed one malformed row at index 10472.
-   Removed 483 exact duplicate rows.
-   Retained repeated app names when the records were not exact
    duplicates.
-   Converted `Reviews` and `Installs` to integer values after removing
    formatting characters.
-   Converted `Price` to numeric values after removing currency symbols.
-   Converted `Size` to MB. Values provided in KB were divided by 1,024,
    and `Varies with device` was treated as missing.
-   Converted `Last Updated` to datetime.
-   Preserved missing ratings and version values rather than inventing
    replacements.
-   Filled the missing `Type` for Command & Conquer: Rivals as `Free`,
    based on its zero price.

**Final app dataset:** 10,357 rows × 13 columns.

Selected remaining missing values included 1,465 ratings, 1,526 app
sizes, 8 current-version values, and 2 Android-version values.

### 4.2 User reviews dataset

Cleaning steps:

-   Removed 26,868 rows with missing `Translated_Review`.
-   Removed 7,735 exact duplicate rows.
-   Retained the sentiment and text fields for analysis.

**Final review dataset:** 29,692 rows × 5 columns, with no remaining
missing values.

## 5. Exploratory Data Analysis

The EDA was organized into three levels, covering 25 questions in total.

# 5.1 Basic-Level EDA

### Question 1: What is the average rating of apps?

The average app rating was approximately **4.19**.

**Finding:** The available app records generally have favorable ratings.

### Question 2: How many unique app categories are present?

The dataset contains **33 unique categories**.

**Finding:** The Play Store sample covers a broad range of app purposes
and market segments.

### Question 3: What is the distribution of app sizes?

The app-size distribution was right-skewed. Most apps were relatively
small, while fewer apps had larger file sizes.

**Finding:** Smaller apps are more common in the dataset, although app
size varies considerably by category and app type.

### Question 4: What is the distribution of free and paid apps?

  App type     Number of records   Percentage
  ---------- ------------------- ------------
  Free                     9,592       92.61%
  Paid                       765        7.39%

**Finding:** Free apps dominate the dataset, representing more than nine
out of every ten records.

### Question 5: Which content rating is most common?

The most common content rating is **Everyone**.

**Finding:** The dataset is dominated by apps classified as suitable for
a broad audience.

### Question 6: Which apps have the highest number of installs?

The top install records each had **1 billion installs**. They included
Google Drive, Google Play Games, Facebook, and Instagram. Google Drive
appeared in more than one record.

**Finding:** A small group of widely used apps reaches very high install
counts. Repeated app records mean this is a ranking of records, not
necessarily unique app names.

### Question 7: How many apps have a rating of at least 4.0?

There were **6,947 app records** with ratings greater than or equal to
4.0.

**Finding:** A substantial portion of rated app records received ratings
of 4.0 or above.

### Question 8: What is the average number of reviews for free and paid apps?

  App type     Average reviews
  ---------- -----------------
  Free             437,327.995
  Paid              11,900.550

**Finding:** Free app records have a much higher average review count
than paid app records. This is a difference in review volume, not proof
that free apps are necessarily better.

### Question 9: What is the average app size by category?

The largest average app sizes among the reported categories were:

  Category             Average size (MB)
  ------------------ -------------------
  GAME                             44.13
  FAMILY                           27.93
  TRAVEL_AND_LOCAL                 24.52
  SPORTS                           24.18
  ENTERTAINMENT                    22.64

TOOLS had an average size of **8.77 MB**.

**Finding:** Average app size varies substantially across categories.
GAME apps have the largest average size among the categories reported.

### Question 10: In which year were the most apps last updated?

A total of **6,934 app records** had a last-updated year of 2018.

**Finding:** 2018 accounts for the largest concentration of update
records in this dataset.

# 5.2 Medium-Level EDA

### Question 1: What is the correlation between installs and ratings?

The correlation coefficient was **0.0509**.

**Finding:** This indicates a very weak positive linear relationship.
Install count alone does not explain app ratings well.

### Question 2: Which categories have the highest average ratings?

The highest category averages included:

  Category                Average rating
  --------------------- ----------------
  EVENTS                            4.44
  EDUCATION                         4.38
  ART_AND_DESIGN                    4.36
  BOOKS_AND_REFERENCE               4.35
  PERSONALIZATION                   4.33

DATING had the lowest category average at **3.97**.

**Finding:** Average ratings differ across categories, although the
differences are relatively small for many categories.

### Question 3: How do paid-app ratings vary with price?

Ratings were grouped by price for paid apps. The analysis contained 91
price groups. Examples included:

       Price   Average rating
  ---------- ----------------
      \$0.99             4.30
      \$1.00             4.45
      \$1.20             4.20
    \$379.99             2.90
    \$389.99             3.60
    \$399.99             4.01
    \$400.00             3.60

**Finding:** Higher prices do not consistently correspond to higher
ratings. The number of apps at each price point can also affect the
stability of the average.

### Question 4: How do ratings vary by content rating?

The boxplot showed that the median ratings for most content-rating
groups were around **4.2--4.3**. The Adults only 18+ group had a
higher-looking median, but it contained very few observations. The
Everyone group included several low-rating outliers.

**Finding:** Typical ratings are broadly similar across many
content-rating groups. Groups with few records should be interpreted
cautiously.

### Question 5: Which genres are common among apps with more than one million installs?

The most frequent genres included:

  Genre             App records
  --------------- -------------
  Tools                     187
  Action                    182
  Photography               161
  Communication             146
  Productivity              124
  Arcade                    113
  Sports                    109
  Social                    107
  Entertainment             103
  Shopping                   91

**Finding:** Tools, Action, and Photography are prominent among the
high-install records in this dataset.

### Question 6: What is the average time between consecutive recorded update dates?

The calculated average gap was **7.88 days**.

**Finding:** This value describes gaps between consecutive recorded
dates for repeated app records. It should not be interpreted as the
typical update frequency of all apps because the dataset does not
provide a complete update history.

### Question 7: Is there a relationship between app size and installs?

The scatter plot showed a broad spread of app sizes and install counts,
without an obvious strong relationship. Most records had lower install
counts, while both small and large apps appeared among highly installed
records.

**Finding:** App size alone does not appear to be a strong indicator of
install popularity in this dataset.

### Question 8: Which apps have the highest number of reviews?

The highest review-count records included:

  App record                                       Reviews   Rating
  ------------------------------------------- ------------ --------
  Facebook                                      78,158,306      4.1
  Facebook                                      78,128,208      4.1
  WhatsApp Messenger                            69,119,316      4.4
  WhatsApp Messenger                            69,109,672      4.4
  Instagram                                     66,577,446      4.5
  Instagram                                     66,577,313      4.5
  Instagram                                     66,509,917      4.5
  Messenger -- Text and Video Chat for Free     56,646,578      4.0
  Messenger -- Text and Video Chat for Free     56,642,847      4.0
  Clash of Clans                                44,893,888      4.6

**Finding:** Major social, communication, and gaming apps appear
prominently among the most-reviewed records. Repeated records for the
same app are present.

### Question 9: How are content ratings distributed across free and paid apps?

Free apps outnumbered paid apps in every content-rating group.

  Content rating       Free   Paid
  ----------------- ------- ------
  Adults only 18+         3      0
  Everyone            7,720    662
  Everyone 10+          345     32
  Mature 17+            428     19
  Teen                1,094     52
  Unrated                 2      0

**Finding:** Free apps dominate each content-rating group, particularly
the Everyone category.

### Question 10: Which categories have the highest total installs?

  Category          Total installs
  --------------- ----------------
  GAME              31,544,024,415
  COMMUNICATION     24,152,276,251
  SOCIAL            12,513,867,902
  PRODUCTIVITY      12,463,091,369
  TOOLS             11,452,771,915

**Finding:** GAME and COMMUNICATION have the highest total installs
among the categories shown.

# 5.3 Advanced-Level EDA

### Question 1: What are the top 10 highest-rated apps, and how do their reviews and installs compare?

All ten top records had a rating of **5.0**.

  App                                                   Reviews   Installs
  --------------------------------------------------- --------- ----------
  Ríos de Fe                                                141      1,000
  FD Calculator (EMI, SIP, RD & Loan Eligilibility)         104      1,000
  Oración CX                                                103      5,000
  Barisal University App-BU Face                            100      1,000
  Master E.K                                                 90      1,000
  CL REPL                                                    47      1,000
  AJ Cam                                                     44        100
  AI Today : Artificial Intelligence News & AI 101           43        100
  CS & IT Interview Questions                                43      1,000
  Ek Vote                                                    43        500

**Finding:** Perfect ratings can occur among apps with relatively low
install counts and review volumes. Ríos de Fe had the most reviews in
this top 10, while Oración CX had the most installs.

### Question 2: What trends are visible in app updates over time?

The monthly update chart showed very low update counts in the earlier
years, gradual growth from around 2015 through 2017, and a sharp
increase in 2018. The highest monthly point exceeded **2,500 updates**.

**Finding:** App update activity increased substantially over the period
represented. No clear repeating seasonal pattern was visible. The final
decline may reflect incomplete coverage of the last period in the
dataset.

### Question 3: How does average rating change with the number of installs?

  Install range     Approximate average rating
  --------------- ----------------------------
  1K--10K                                 4.03
  10K--100K                               4.10
  100K--1M                                4.20
  1M--10M                                 4.30
  10M--100M                               4.39
  100M--1B                                4.32

The zero-install group had no visible average-rating bar.

**Finding:** Average ratings were generally above 4.0 and tended to be
slightly higher in larger install ranges, but the pattern was not
perfectly increasing. The 10M--100M group had the highest average rating
at approximately 4.39.

### Question 4: How do ratings vary by app genre?

The analysis identified **115 genre combinations**. To reduce the
influence of very small groups, the final comparison retained genres
with at least 10 records.

**Highest average ratings among filtered genres:**

  Genre                             Average rating   Median rating   Records
  ------------------------------- ---------------- --------------- ---------
  Casual;Brain Games                          4.47            4.50        13
  Events                                      4.44            4.50        45
  Simulation;Action & Adventure               4.43            4.50        10
  Adventure;Action & Adventure                4.42            4.50        13
  Word                                        4.40            4.40        27
  Puzzle                                      4.39            4.40       117
  Education;Pretend Play                      4.38            4.35        18
  Puzzle;Brain Games                          4.37            4.40        18
  Art & Design                                4.36            4.40        56
  Education;Education                         4.35            4.40        44

**Lowest average ratings among filtered genres:**

  Genre                       Average rating   Median rating   Records
  ------------------------- ---------------- --------------- ---------
  Lifestyle                             4.10            4.20       304
  Travel & Local                        4.09            4.25       204
  Entertainment                         4.09            4.20       498
  Card                                  4.09            4.20        45
  Video Players & Editors               4.06            4.20       158
  Maps & Navigation                     4.05            4.20       124
  Tools                                 4.05            4.20       733
  Trivia                                4.04            4.25        28
  Dating                                3.97            4.10       159
  Educational                           3.87            3.95        32

**Finding:** Genre-level ratings vary. Casual;Brain Games and Events are
among the highest-rated filtered genres, while Educational and Dating
are among the lowest. The minimum record threshold makes the comparison
more useful, although group sizes still differ.

### Question 5: What sentiment and themes appear in app reviews?

The sentiment analysis joined app ratings to review text and classified
apps as high-rated (average app rating at least 4.0) or low-rated (below
4.0). The matched dataset contained **28,250 reviews**.

#### Sentiment distribution

  App rating group          Negative         Neutral         Positive    Total
  ------------------ --------------- --------------- ---------------- --------
  High-rated           5,125 (20.6%)   3,414 (13.7%)   16,353 (65.7%)   24,892
  Low-rated              932 (27.8%)     639 (19.0%)    1,787 (53.2%)    3,358

#### Common terms in high-rated app reviews

The leading TF-IDF terms included **good, game, love, great, like, app,
nice, time, best,** and **easy**.

These terms suggest positive experiences, enjoyment, and ease of use are
common topics in the high-rated review group.

#### Common terms in low-rated app reviews

The leading TF-IDF terms included **good, love, app, work, time, like,
update, great, phone,** and **nice**. Other prominent terms included
**fix, bad,** and **want**.

These terms suggest that functionality, updates, fixes, and user
expectations are relevant topics in the low-rated group.

**Finding:** High-rated apps have a larger proportion of positive
reviews, while low-rated apps have larger negative and neutral
proportions. TF-IDF highlights useful vocabulary, but terms must be
interpreted in context: a word's presence does not establish that an
individual review is positive or negative.

## 6. Overall Key Findings

1.  The dataset contains a broad range of apps, but free apps account
    for **92.61%** of app records.
2.  The average app rating is approximately **4.19**, and 6,947 records
    have ratings of at least 4.0.
3.  Install count has only a very weak positive correlation with rating
    (**0.0509**).
4.  App size does not show an obvious strong relationship with installs
    in the scatter plot.
5.  Average ratings and app sizes vary across categories and genres.
6.  GAME and COMMUNICATION lead the reported category totals for
    installs.
7.  Update activity rises considerably in the later years represented,
    with a pronounced 2018 peak.
8.  High-rated apps have a greater share of positive reviews, while
    low-rated apps have higher negative and neutral shares.
9.  Review terms suggest that ease of use, functionality, updates, and
    bug fixes are important topics in user feedback.
10. Duplicate non-identical app records and uneven group sizes must be
    considered when interpreting rankings and averages.

## 7. Recommendations and Practical Implications

Based on the observed patterns:

-   App developers should monitor user feedback and prioritize
    reliability, usability, and timely bug fixes.
-   Update planning should be guided by user needs and quality
    improvements rather than update frequency alone.
-   App teams should monitor both ratings and review volume; a high
    rating based on a small number of reviews is not directly comparable
    to a high rating supported by a large audience.
-   Genre comparisons should include sample sizes and avoid
    overinterpreting groups with few records.
-   Install counts should not be used as a substitute for user
    satisfaction, because the observed install-rating correlation is
    very weak.
-   Future analysis could examine sentiment by individual app, category,
    and rating, and investigate changes in sentiment around app updates.

These are practical implications suggested by the analysis, not causal
conclusions established by the dataset.

## 8. Limitations

-   **Repeated app records:** The cleaned app dataset retains
    non-identical records with the same app name. Some rankings and
    counts therefore refer to records rather than unique apps.
-   **Missing data:** Missing ratings and sizes were preserved. Analyses
    use available values, so sample sizes can differ by question.
-   **Update history:** The dataset contains recorded last-updated
    dates, not a complete time series of every app's releases. The
    7.88-day interval is only based on consecutive recorded dates for
    repeated app records.
-   **End-of-period coverage:** The pronounced 2018 monthly peak and
    subsequent decline may be affected by incomplete coverage of the
    final month or months.
-   **Unequal group sizes:** Category, genre, and price groups contain
    different numbers of records. Averages from small groups are less
    stable.
-   **Review sample:** The sentiment analysis uses only reviews that
    remained after cleaning and could be matched to app ratings. It does
    not necessarily represent all users.
-   **TF-IDF interpretation:** TF-IDF identifies terms with relative
    importance; it does not understand sarcasm, context, or the full
    meaning of a review.
-   **Association versus causation:** Correlations and group comparisons
    do not establish that installs, price, genre, or updates cause
    rating differences.

## 9. Conclusion

The Google Play Store App Insights project demonstrates how app metadata
and user reviews can be combined to understand the app ecosystem from
multiple perspectives. The analysis found that free apps dominate the
sample, app ratings are generally favorable, and category and genre
averages differ. However, install count has only a very weak linear
relationship with ratings, showing that popularity alone is not a
reliable measure of user satisfaction.

The review analysis adds an important qualitative perspective.
High-rated apps have a larger share of positive reviews, while low-rated
apps have a larger share of negative and neutral reviews. Terms related
to updates, fixes, and functionality appear in the low-rated review
group, highlighting areas developers may need to investigate.

Overall, the project shows the value of combining data cleaning,
descriptive analysis, visualization, and text analysis. App success
should be assessed using several indicators together, including reach,
ratings, review volume, reliability, and user feedback.

## 10. Reproducibility and Project Files

The project is organized into the following notebooks:

1.  `01_data_exploration.ipynb`
2.  `02_data_cleaning.ipynb`
3.  `03_exploratory_data_analysis.ipynb`
4.  `04_medium_level_eda.ipynb`
5.  `05_advanced_level_eda.ipynb`

Cleaned datasets:

-   `data/clean/googleplaystore_cleaned.csv`
-   `data/clean/googleplaystore_user_reviews_cleaned.csv`

Selected saved figures:

-   `reports/figures/app_size_distribution.png`
-   `reports/figures/ratings_by_content_rating.png`
-   `reports/figures/app_size_vs_installs.png`

The remaining plots are available in the corresponding notebooks.

### Suggested environment packages

``` bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Run the notebooks in numerical order. The cleaning notebook should be
executed before the EDA notebooks if the cleaned CSV files are not
already present.

------------------------------------------------------------------------

**End of Report**\
**Project:** Google Play Store App Insights\
**Author:** Utkarsh Dhangar\
**GitHub profile:** https://github.com/utkarshdhangar5

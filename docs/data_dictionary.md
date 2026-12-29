# Data Dictionary – Google Play Store App Insights

## 1. Introduction

This document describes the columns, data types, and meanings of the two datasets used in the Google Play Store App Insights project.

The project uses:
1. Google Play Store Apps Dataset
2. Google Play Store User Reviews Dataset

The data dictionary helps understand the structure of the datasets and the purpose of each column during data analysis.

---

## 2. Google Play Store Apps Dataset

**File Name:** `googleplaystore.csv`

**Original Dataset Shape:** 10,841 rows × 13 columns

**Cleaned Dataset Shape:** 10,357 rows × 13 columns

This dataset contains information about applications available on the Google Play Store, including ratings, categories, installs, pricing, size, and update information.

| Column Name | Data Type (Cleaned) | Description |
|---|---|---|
| App | Object | Name of the application. |
| Category | Object | Category to which the application belongs, such as GAME, BUSINESS, or EDUCATION. |
| Rating | Float | Average user rating of the application, ranging from 1 to 5. |
| Reviews | Integer | Number of user reviews received by the application. |
| Size | Float | Application size in MB. Values marked as "Varies with device" are treated as missing. |
| Installs | Integer | Number of application installs. |
| Type | Object | Indicates whether the application is Free or Paid. |
| Price | Float | Price of the application. Free applications have a price of 0. |
| Content Rating | Object | Intended audience classification, such as Everyone, Teen, or Mature 17+. |
| Genres | Object | Genre or subgenre associated with the application. |
| Last Updated | Datetime | Date when the application was last updated. |
| Current Ver | Object | Current version of the application. |
| Android Ver | Object | Minimum Android version required to run the application. |

### Important Data Preparation Notes

- Removed one malformed record.
- Removed 483 exact duplicate records.
- Converted Reviews and Installs into integer format.
- Converted Price into numeric format.
- Converted Size into MB.
- Converted Last Updated into datetime format.
- Preserved missing Rating and version values.
- Repeated app names were retained when their records were not exact duplicates.

---

## 3. Google Play Store User Reviews Dataset

**File Name:** `googleplaystore_user_reviews.csv`

**Original Dataset Shape:** 64,295 rows × 5 columns

**Cleaned Dataset Shape:** 29,692 rows × 5 columns

This dataset contains user-written reviews and sentiment information that can help understand customer experiences and opinions about applications.

| Column Name | Data Type (Cleaned) | Description |
|---|---|---|
| App | Object | Name of the application being reviewed. |
| Translated_Review | Object | User review text translated into English. |
| Sentiment | Object | Sentiment classification of the review: Positive, Negative, or Neutral. |
| Sentiment_Polarity | Float | Measures the positive or negative nature of a review, generally ranging from -1 to 1. |
| Sentiment_Subjectivity | Float | Measures how subjective or opinion-based a review is, generally ranging from 0 to 1. |

### Important Data Preparation Notes

- Removed 26,868 records with missing review text.
- Removed 7,735 exact duplicate records.
- No missing values remained in the cleaned dataset.
- Retained the existing sentiment labels and sentiment scores.

---

## 4. Derived Columns Used During Analysis

The following columns were created during exploratory data analysis. They are analysis-specific and are not original dataset columns.

| Column Name | Dataset | Description |
|---|---|---|
| Install_Bin | Apps | Groups applications into install ranges such as 1K–10K, 10K–100K, and 1M–10M. |
| App_Rating_Group | Merged Reviews | Classifies applications as High-Rated (rating >= 4.0) or Low-Rated (rating < 4.0). |
| Average_Rating | Grouped Analysis | Mean application rating calculated for a category or genre. |
| Median_Rating | Grouped Analysis | Median application rating calculated for a category or genre. |
| App_Count | Grouped Analysis | Number of app records included in a category or genre group. |
| Average_Rating by Install Bin | Grouped Analysis | Mean rating calculated for each install range. |

---

## 5. Dataset Relationships

The two datasets are connected through the `App` column.

- The Apps dataset contains application information and ratings.
- The User Reviews dataset contains review text and sentiment information.
- The `App` column is used to merge the datasets for sentiment analysis.
- The merged dataset allows comparison of user sentiment across high-rated and low-rated applications.

---

## 6. Data Quality Considerations

- Some application names appear in multiple non-identical records.
- Rating and Size contain missing values in the cleaned Apps dataset.
- Some app sizes vary depending on the device.
- Different genres and categories have different numbers of records.
- User-review analysis is based on available review text and successfully matched app records.
- Missing values and duplicate records should be considered when interpreting statistical results.

---

## 7. Conclusion

This data dictionary provides a reference for understanding the two datasets used in the Google Play Store App Insights project. It documents the original columns, cleaned data types, derived analytical fields, and relationships between the datasets.

It also supports reproducibility by explaining how the data was prepared before performing basic, medium, and advanced exploratory data analysis.
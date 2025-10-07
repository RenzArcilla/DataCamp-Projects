# Audible Audiobooks Data Cleaning & Preparation   

This project focuses on cleaning and transforming an audiobook dataset sourced from [Kaggle](https://www.kaggle.com/datasets/snehangsude/audible-dataset). It contains data on audiobooks listed on Audible.in from **1998 to 2025 (including pre-planned releases)**.  

The workflow demonstrates foundational **data cleaning techniques** using Python and pandas—covering data loading, inspection, text cleaning, type conversion, feature extraction, and validation of ranges and missing data.  

---

## Project Objectives  

- Load and inspect raw audiobook data from a CSV file.  
- Clean and standardize text columns (`author`, `narrator`, `language`).  
- Split combined columns (e.g., `stars` → `rating_stars`, `n_ratings`; `time` → `time_mins`).  
- Convert data types for better analysis (`price`, `releasedate`, `rating_stars`).  
- Handle duplicates and missing data.  
- Export the cleaned dataset for future analytics or visualization.  

---

## Data Source  

**Dataset:** [Audible Dataset from Kaggle](https://www.kaggle.com/datasets/snehangsude/audible-dataset)  
**File Used:** `data/audible_raw.csv`  

### Columns Overview  

| Column | Description |
|:--|:--|
| `name` | Name of the audiobook |
| `author` | Author of the audiobook |
| `narrator` | Narrator of the audiobook |
| `time` | Duration (hours and minutes) |
| `releasedate` | Date the audiobook was published |
| `language` | Audiobook language |
| `stars` | Combined rating and number of ratings |
| `price` | Price in Indian Rupees (INR) |

---

## Output Dataset  

- **`audible_clean.csv`** – Fully cleaned dataset ready for analysis and visualization.  

---

## Key Cleaning Steps  

1. **Load and Inspect Data:**  
   - Read `audible_raw.csv` using pandas and explore column data types.  

2. **Clean Text Columns:**  
   - Remove prefixes like `Writtenby:` and `Narratedby:` from text fields.  
   - Standardize language capitalization.  

3. **Extract Numeric Ratings:**  
   - Split the `stars` column into:
     - `rating_stars` → average star rating  
     - `n_ratings` → total number of ratings  
   - Replace “Not rated yet” with `NaN`.  

4. **Fix Data Types:**  
   - Convert `price` to float (replace commas, change “Free” to `0`).  
   - Convert `releasedate` to datetime.  
   - Set `rating_stars` as a categorical variable.  

5. **Transform Time Column:**  
   - Standardize hour/minute formats and extract numerical values.  
   - Combine hours and minutes into `time_mins`.  

6. **Range & Distribution Checks:**  
   - Plot histograms for numeric features.  
   - Use `.describe()` for statistical summaries.  
   - Convert prices from INR to USD (`1 USD = 0.012 INR`).  

7. **Handle Duplicates:**  
   - Identify duplicate records using key attributes (`name`, `author`, `narrator`, `time_mins`, `price`).  
   - Keep the most recent (`keep='last'`) release.  

8. **Handle Missing Data:**  
   - Checked with `.isna().sum()`.  
   - Retained unrated audiobooks to avoid bias.  

9. **Export Clean Data:**  
   - Saved cleaned DataFrame to `audible_clean.csv` for downstream analysis.  

---

## Tools Used  

- **Python 3**  
- **pandas**  
- **NumPy**  
- **Matplotlib**  

---

> This project is a practical exercise in data wrangling and preprocessing—essential steps before analysis or model building. It highlights the importance of structured data transformation pipelines in data engineering workflows.

# DsatProcessing_Spark_TP
Data Processing and Analytics TP — Spark version using PySpark on Colab

# 🧠 Data Processing & Analytics TP (Spark Version)

This project replicates the **Data Processing and Analytics (DPA) TP** that was originally done using **OpenRefine**, but implemented here entirely in **PySpark** using **Google Colab**.


## 📋 Objective
The goal was to perform structured data cleaning and transformation on the **Powerhouse Museum collection dataset** using distributed data processing in Spark.


## ⚙️ Steps Performed
1. **Data Loading**  
   - Loaded the raw TSV dataset into a Spark DataFrame.  
   - Verified encoding and schema.

2. **Data Exploration & Profiling**  
   - Displayed schema, row counts, column summaries, and null values.

3. **Record Cleaning**  
   - Removed invalid and duplicate `Record_ID` values.  
   - Ensured all IDs were unique and numeric.

4. **Category Processing**  
   - Split multi-valued `Categories` using `split()` and `explode()`.  
   - Normalized category names (trimmed spaces, standardized capitalization).  
   - Removed blank categories.

5. **Production Date Cleaning**  
   - Extracted 4-digit years from messy date strings.  
   - Created a clean `Production_Year` column with integer values.

6. **Data Export**  
   - Saved the cleaned dataset as `phm_collection_cleaned_spark.csv` to Google Drive.


## 📊 Results
| Step | Description | Result |
|------|--------------|--------|
| Initial Rows | After import | 75,814 |
| After Cleaning & Deduplication | Unique records | 75,727 |
| After Splitting Categories | Expanded rows | ~167,000 |
| Final Clean Dataset | With standardized fields | `phm_collection_cleaned_spark.csv` |

## 💡 Output
The final dataset is:
- Fully cleaned and standardized.  
- Stored in CSV format with UTF-8 encoding.  
- Ready for downstream analysis or visualization.

## 🧰 Technologies Used
- **Google Colab**
- **PySpark**
- **Python 3.12**
- **Google Drive Integration**

## 📁 File
- `Adam_sparkTP.ipynb` — Complete PySpark notebook with all cleaning steps.

---

### 🔗 Author
**Muhammad Safi Ullah Adam**  
_M2 – Data & Intelligence for Smart Systems (Université Claude Bernard Lyon 1)_

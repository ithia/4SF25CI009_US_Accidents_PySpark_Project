# US Accidents Data Analysis using PySpark

## 1. Project Overview
This project focuses on processing and analysing the US Accidents dataset using Apache PySpark. The main objective is to understand large-scale accident data, perform data cleaning and transformations, and store the processed data in Parquet format.

## 2. Dataset Details
- **Dataset Name:** US Accidents (2016–2023)
- **Source:** [Hugging Face – US Accidents Dataset](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023)
- **File Name:** US_Accidents_March23.csv
- **Original File Size:** Approximately 3.06 GB
- **Number of Records:** Approximately 7.73 million
- **File Format:** CSV

## 3. Tools and Technologies
- Python
- Apache PySpark
- Google Colab
- GitHub

## 4. Project Implementation

### Task 1: Dataset Acquisition
Downloaded the US Accidents dataset in CSV format for large-scale data processing.

### Task 2: Environment Setup
Installed PySpark and created a Spark session in Google Colab.

### Task 3: Dataset Understanding
Loaded the dataset and examined its columns, record count, schema, number of columns and sample records. Important columns were identified and their purposes were understood.

### Task 4: Reading CSV with Options
Read the CSV file using appropriate options such as header, delimiter, schema and parsing mode.

### Task 5: Corrupt Record Detection
Used PERMISSIVE mode and a corrupt-record column to identify malformed records.

### Task 6: Schema Validation and Creation
Examined the data types and converted selected columns into appropriate data types for accurate processing.

### Task 7: Data Exploration and Quality Checks
Examined null values, duplicate records, invalid values and descriptive statistics. State-wise and weather-condition-wise information was also explored.

### Task 8: Data Transformations
Performed meaningful transformations, including:
- Extracting accident year and month.
- Calculating accident duration.
- Categorising accident severity.
- Identifying weekdays and weekends.
- Categorising temperature and visibility.
- Identifying accidents near traffic signals.
- Creating location-related information using city and state.

### Task 9: Null Value Handling
Identified missing values and used mean imputation for selected numerical columns to handle null values.

### Task 10: Duplicate Removal
Identified duplicate records, removed them and compared the record counts before and after removal.

### Task 11: Final Data Validation
Validated the final record count, number of columns, schema, null values and duplicate records. Original and final dataset summaries were also compared.

### Task 12: Parquet Storage
Saved the processed dataset in Parquet format, read it back using PySpark and verified its record count, schema and sample records.

## 5. Observations
- The dataset contains accident information from different locations across the USA.
- Data exploration helped identify missing values, duplicate records and invalid values.
- Data transformations helped derive useful information from the accident records.
- Data cleaning improved the quality of the processed dataset.
- Parquet format provided an efficient way to store the processed data.

## 6. Challenges
- Handling a large CSV dataset.
- Managing missing and malformed records.
- Identifying and converting appropriate data types.
- Performing data cleaning and transformations efficiently.
- Processing large amounts of data in Google Colab.

## 7. Conclusion
This project provided practical experience in using Apache PySpark for large-scale data processing. It helped in understanding dataset acquisition, schema validation, data exploration, cleaning, transformations and Parquet storage.

## 8. Repository Contents
- `US_Accidents_Project.ipynb` – PySpark project notebook.
- `README.md` – Project documentation.
- `screenshots/` – Parquet output screenshot.

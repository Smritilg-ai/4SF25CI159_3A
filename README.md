# US Road Accident Analysis Using PySpark

## Project Overview
This project focuses on analyzing the US Accidents dataset using Apache Spark (PySpark). The main objective is to understand large-scale data processing, data cleaning, data transformation, and storing processed data in Parquet format.

## Dataset Details
- **Dataset:** US Accidents (2016–2023)
- **Domain:** Transportation
- **Format:** CSV
- **Source:** [US Accidents Dataset](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023/resolve/main/US_Accidents_March23.csv?download=true)

## Tools Used
- Python
- Apache PySpark
- Google Colab
- Google Drive
- Parquet

## Operations Performed
1. Loaded the dataset using PySpark.
2. Examined columns, records, and schema.
3. Detected corrupted records.
4. Checked missing values and duplicates.
5. Identified invalid values.
6. Cleaned the dataset.
7. Performed data type conversions.
8. Created new columns using PySpark transformations.
9. Performed aggregations and analysis.
10. Validated the final dataset.
11. Saved the processed dataset in Parquet format.

## Data Transformations
- Extracted year, month, day, and hour from timestamps.
- Created severity categories.
- Calculated accident duration.
- Created duration and distance categories.
- Converted city names to uppercase.
- Added a country column.
- Performed grouping and aggregations.

## Output
The cleaned and transformed dataset was saved in Parquet format.

## Google Colab Notebook
[Open Project Notebook]
https://colab.research.google.com/drive/19awywwyjVFF9-EzWy5ZDRUBtbwCrV8vx?usp=sharing


## Conclusion
This project demonstrates how PySpark can be used to process and analyze large-scale real-world accident data. It also provides practical experience in data cleaning, transformations, validation, and Parquet storage.

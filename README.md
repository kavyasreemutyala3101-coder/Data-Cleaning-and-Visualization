# Hotel Booking Data Cleaning and Visualization

## Project Overview
This project focuses on cleaning, processing, and analyzing hotel booking data using Python. The main objective is to identify data quality issues and extract meaningful insights through data visualization.

## Dataset Information
- Dataset: Hotel Booking Demand
- Original records: 119,390
- Final cleaned records: 87,223
- Final columns: 33

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Data Cleaning Process
1. Handled missing values.
2. Removed duplicate records.
3. Inspected numerical outliers.
4. Corrected suspicious ADR values.
5. Removed invalid zero-guest bookings.
6. Identified unusual large group bookings.
7. Identified long-stay bookings.

## Data Visualization
Created visualizations to analyze:
1. Booking Distribution by Hotel Type
2. Booking Cancellation by Hotel Type
3. Cancellation Rate by Hotel Type
4. Monthly Booking Trends
5. Average Daily Rate by Hotel Type
6. Lead Time vs Booking Cancellation
7. Bookings by Market Segment
8. Bookings by Deposit Type
9. Bookings by Customer Type

## Key Findings
- City Hotels received more bookings than Resort Hotels.
- City Hotel cancellation rate was 30.10%.
- Resort Hotel cancellation rate was 23.49%.
- August recorded the highest number of bookings.
- Online Travel Agents contributed the highest bookings.
- City Hotels had a higher average ADR of 111.17.
- Transient customers formed the largest customer segment.

## Final Data Quality
- Missing values: 0
- Duplicate records: 0
- Invalid zero-guest bookings: 0
- Negative ADR values: 0
- Large group bookings flagged: 12
- Long-stay bookings identified: 20

## Project Files
- `Data_Cleaning_Visualization (1).ipynb` – Analysis notebook
- `cleaned_hotel_bookings (1).csv` – Cleaned dataset

## Conclusion
This project demonstrates practical data cleaning, data preprocessing, exploratory data analysis, and visualization skills using Python. The findings provide useful insights into hotel booking patterns and customer behavior.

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

## Task 2: Predictive Modeling Using Machine Learning

### Project Overview
This task focuses on predicting hotel booking cancellations using Machine Learning classification algorithms. The objective is to identify whether a hotel booking will be cancelled based on booking-related features.

### Dataset Information
- Dataset: Cleaned Hotel Booking Demand
- Total records: 87,223
- Total columns: 33
- Target variable: `is_canceled`
- 0: Not Cancelled
- 1: Cancelled

### Data Preprocessing
1. Selected the target variable `is_canceled`.
2. Removed `reservation_status` and `reservation_status_date` to avoid data leakage.
3. Converted categorical variables into numerical features using One-Hot Encoding.
4. Prepared 247 input features.
5. Split the dataset into 80% training and 20% testing data using stratified sampling.

### Machine Learning Algorithms
Three classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

### Model Evaluation Results

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 79.64% | 0.849 |
| Decision Tree | 82.92% | 0.877 |
| Random Forest | 77.76% | 0.893 |

### Key Findings
- Decision Tree achieved the highest accuracy of 82.92%.
- Random Forest achieved the highest ROC-AUC of 0.893.
- Random Forest achieved the highest cancellation recall of 87%.
- Decision Tree provided the highest cancellation precision of 70%.

### Evaluation Techniques
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC Curve and AUC Score

### Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

### Project Files
- `Data_Cleaning_Visualization (1).ipynb` – Task 1 notebook
- `Final Report Hotel Booking.pdf` – Task 1 report
- `Thiranex task 2.ipynb` – Task 2 notebook
- `Thiranex_Task_2_Predictive_Modeling_Report.pdf` – Task 2 report
- `cleaned_hotel_bookings (1).csv` – Cleaned dataset

### Conclusion
The project demonstrates the application of Machine Learning techniques for hotel booking cancellation prediction. Decision Tree achieved the highest accuracy, whereas Random Forest achieved the highest ROC-AUC and cancellation recall. These models can help hotels understand booking cancellation patterns and support better business decisions.

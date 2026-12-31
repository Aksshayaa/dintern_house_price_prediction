House Price Prediction

A machine learning project built using Python to predict house prices based on details such as area, number of bedrooms, bathrooms, house age and location score.

This project was completed as part of my DInterns Machine Learning Internship.

Tools and Libraries Used

- Python
- Google Colab
- NumPy
- pandas
- Matplotlib
- scikit-learn

About the Dataset

I created a synthetic housing dataset using NumPy with 500 records.

The dataset contains the following features:

 Feature              Description 

 Area                 House area in square feet 
 Bedrooms             Number of bedrooms 
 Bathrooms            Number of bathrooms 
 Age                  Age of the house 
 Location_Score       Location rating 
 Price                House price in lakhs 

I also added some missing values in the dataset to practice handling missing data.

 What I Did

1. Created the housing dataset and explored its features.
2. Checked for missing values and handled them using median imputation.
3. Split the dataset into 80% training data and 20% testing data.
4. Trained a Linear Regression model to predict house prices.
5. Created a mean baseline model to compare its performance with Linear Regression.
6. Evaluated both models using MAE and R² score.
7. Created a graph to compare actual house prices with predicted prices.
8. Tested the model using details of a new house.

 Results

The models gave the following results on the test dataset:

 Model                MAE        R² Score 

 Linear Regression    4.45       0.8458 
 Mean Baseline        11.84     -0.0073 

Linear Regression performed better than the mean baseline, with a lower prediction error and a higher R² score.

 Sample Prediction

I tested the model with the following house details:

- Area: 1500 sq. ft.
- Bedrooms: 3
- Bathrooms: 2
- Age: 5 years
- Location Score: 8

Predicted Price: ₹53.10 Lakhs

 Graph

The following graph shows the actual house prices against the prices predicted by the Linear Regression model.

![Actual vs Predicted House Prices](results/actual_vs_predicted.png)


 Project Files

dintern_house_price_prediction
│
├── data/
│   └── house_prices.csv
│
├── results/
│   ├── actual_vs_predicted.png
│   ├── metrics.csv
│   └── sample_prediction.csv
│
├── house_price_prediction.ipynb
└── README.md


 How to Run

1. Download or clone this repository.
2. Open Google Colab.
3. Upload the `.ipynb` notebook.
4. Select Runtime → Run all.

Install the required libraries if needed:

bash
pip install numpy pandas matplotlib scikit-learn


 Conclusion

Through this project, I got to work with a regression model and understand how house prices can be predicted using different features. I also learned how to handle missing values, compare a model with a baseline and evaluate its performance using MAE and R².

Internship: DInterns Machine Learning Internship

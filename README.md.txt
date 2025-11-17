# IPL Powerplay Score Predictor 🏏

This is a machine learning project that predicts the final score of a T20 Powerplay (the first 6 overs) based on the match's performance after 3 overs.

## Project Overview

The model uses a Random Forest Regressor to analyze ball-by-ball IPL data. It's trained on features like "runs after 3 overs" and "wickets after 3 overs" to predict the "total runs after 6 overs."

## Technologies Used
* Python
* Pandas
* Scikit-learn (RandomForestRegressor)
* Matplotlib

## Results
The model can predict the final Powerplay score with a Mean Absolute Error (MAE) of approximately **7 runs**. The R-squared score is ~0.61, showing a good fit for the data.

![Model Performance Plot](powerplay_prediction_scatter.png)

## How to Run This Project

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR-USERNAME/IPL-Powerplay-Predictor.git](https://github.com/YOUR-USERNAME/IPL-Powerplay-Predictor.git)
    cd IPL-Powerplay-Predictor
    ```
2.  **Install dependencies:**
    ```bash
    pip install pandas scikit-learn matplotlib
    ```
3.  **Download the dataset:**
    This project requires the **IPL Complete Dataset (2008-2020)** from Kaggle.
    * Download it from here: [https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020](https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020)
    * Place the `deliveries.csv` and `matches.csv` files into the `IPL-Powerplay-Predictor` folder.
4.  **Run the script:**
    ```bash
    python predict_powerplay.py
    ```
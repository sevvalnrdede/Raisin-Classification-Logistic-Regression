# Raisin Class Prediction using Logistic Regression

This project aims to classify two different varieties of Turkish raisins (Kecimen and Besni) using their morphological features. A Logistic Regression model was developed and optimized to achieve high accuracy.

## 🍇 Dataset Information

The dataset includes 900 raisin grains (450 of each variety). 7 morphological features were extracted from images:

- Area
  
- Perimeter
  
- MajorAxisLength
  
- MinorAxisLength
  
- Eccentricity
  
- ConvexArea
  
- Extent

## 🛠️ Technologies Used

- Python
  
- Pandas, Numpy (Data Manipulation)
  
- Matplotlib, Seaborn, Plotly (Visualization)
  
- Scikit-Learn (Machine Learning)

## 🚀 Project Steps

1. **Exploratory Data Analysis (EDA):** Visualized feature distributions and correlations.
   
2. **Data Preprocessing:** Handled categorical labels and performed standard scaling.
 
3. **Model Building:** Implemented a Logistic Regression model.
 
4. **Hyperparameter Tuning:** Used `GridSearchCV` to find the best parameters (C, penalty, solver).
 
5. **Evaluation:** Analyzed performance using Confusion Matrix, Classification Report, and ROC-AUC curve.
 
6. **Deployment Preparation:** Saved the final model and scaler using `pickle`.

## 📊 Results

- The model shows strong performance in distinguishing between Besni and Kecimen varieties.
  
- Optimized threshold analysis was performed to balance precision and recall.

## 📁 Files

- `Logistic Regression Project.ipynb`: Full analysis and modeling code.
  
- `final_model_raisins`: The saved Logistic Regression modeL.
  
- `scaler_raisins`: The fitted StandardScaler object.
  

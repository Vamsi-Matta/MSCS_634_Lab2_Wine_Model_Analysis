# Wine Classification Model Evaluation

## Student Information

Student Name: Vamsi Matta  
Course: Advanced Big Data and Data Mining (MSCS-634)  
Assignment: Lab 2  

## Project Overview

This lab evaluates two neighborhood-based classification algorithms using the Wine dataset from scikit-learn. The main focus is to understand how different parameter values influence model accuracy.

The two classifiers used in this lab are:

- K-Nearest Neighbors
- Radius Neighbors

Both models were trained using the same training dataset and tested using the same testing dataset to make the comparison consistent.

## Dataset

The Wine dataset contains chemical measurements for three wine classes. Each record represents a wine sample, and each feature represents a chemical property such as alcohol, malic acid, ash, flavanoids, color intensity, and other measurements.

The target variable represents the wine category.

## Method

The dataset was first loaded and converted into a Pandas DataFrame for easier analysis. Basic exploration was performed to review dataset dimensions, feature names, sample records, descriptive statistics, and class distribution.

The data was then split into training and testing sets using an 80/20 split.

For KNN, the following neighbor values were tested:

- 1
- 5
- 11
- 15
- 21

For Radius Neighbors, the following radius values were tested:

- 350
- 400
- 450
- 500
- 550
- 600

Accuracy was calculated for every model configuration.

## Key Results

The experiment showed that both classifiers were able to classify the Wine dataset effectively. The KNN classifier used a fixed number of neighbors, while the Radius Neighbors classifier used all points within a selected radius.

The results showed that accuracy changed when parameter values changed. This demonstrates that parameter tuning is important for improving classification performance.

## Observations

KNN produced stable results because every prediction was based on a fixed number of nearby samples. Radius Neighbors behaved differently because the number of neighbors could change depending on the selected radius value.

The combined comparison graph and ranking table helped identify which parameter settings produced the highest accuracy.

## Challenges

One challenge was selecting radius values that worked well with the scale of the Wine dataset. Another important decision was using `outlier_label="most_frequent"` for Radius Neighbors to avoid prediction issues when a test sample had no neighbors within the selected radius.

## Conclusion

This lab helped demonstrate how neighborhood-based classification models work and how parameter selection affects model performance. Both KNN and Radius Neighbors performed well, but their behavior differed because they define neighborhoods in different ways.

The main lesson from this lab is that classification performance depends not only on the algorithm but also on the parameter values selected during model development.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
# CodeAlpha_IrisFlowerClassification
# Iris Flower Classification Using Machine Learning

## 1. Introduction

This project uses the Iris flower dataset to predict the species of a flower based on four input features: sepal length, sepal width, petal length and petal width.

Google Colab was used as the programming environment because it provides a convenient platform for writing and executing Python code.

## 2. Dataset Description

The dataset was provided in CSV format and contained 150 rows and 6 columns. These columns included an ID, four flower measurements and the species of each flower.

During data preparation, I discovered that the ID column was not useful for predicting the flower species. Therefore, I removed it from the input features.

## 3. Model Development

The main objective was to train a machine-learning model to recognise flower species from their measurements and make predictions on new observations.

This project used supervised learning because the dataset contained examples with their correct species labels.

I divided the dataset into training and testing data using an 80:20 ratio. This means that 80% of the data (120 records) was used for training, while the remaining 20% (30 records) was used for testing.

The purpose of this division was to evaluate the model using observations it had not encountered during training, rather than simply checking whether it could remember the examples it had already seen.

I used the K-Nearest Neighbors (KNN) algorithm for classification and selected 5 as the value of K. This means that when a new flower is introduced, the algorithm examines its five nearest neighbours and uses majority voting to predict its species.

## 4. Observations

After developing and testing the model, I made the following observations:

1. Iris-setosa was clearly separated from the other two flower species in the visualisations.
2. This made Iris-setosa easier to distinguish based on its measurements.
3. Iris-versicolor and Iris-virginica showed some overlap, meaning that their measurements were more similar in certain areas.

## 5. Model Evaluation

The model achieved an accuracy of **100%** on the 30 testing observations.

The confusion matrix showed that all 30 flowers were correctly classified, with no incorrect predictions.

The precision, recall and F1-score were also 1.00 for all three species.

I also experimented with different K values. The model achieved 96.67% accuracy with K = 1 and K = 7, while K = 3, K = 5 and K = 9 achieved 100% accuracy on the same test dataset.

## 6. Conclusion

In conclusion, this project helped me understand how supervised machine learning can be used to classify data and make predictions. I successfully developed an Iris flower classification model using the K-Nearest Neighbors algorithm.

The model achieved 100% accuracy on the test dataset, showing that it correctly classified all 30 testing observations. I also learned the importance of preparing data, selecting relevant features, dividing datasets into training and testing groups, and evaluating model performance.

Through data visualisation, I discovered that Iris-setosa was easier to distinguish from the other species, while Iris-versicolor and Iris-virginica had some overlapping measurements.

Overall, this project improved my understanding of Python, data analysis and basic machine-learning concepts. It also showed me how data can be used to solve classification problems.

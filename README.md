# README 

# Fashion Forward Forecasting

The aim is to create a predictive model. This model analyzes the age, review, number of positive feedbacks of the product and other factors to determine if the product is recommended by the customer or not. This provides insights on Customer satisfaction, trending products.

## Getting Started

Instructions for how to get a copy of the project running on your local machine.

1. Clone the repository from github link provided
https://github.com/udacity/dsnd-pipelines-project.git and install the dependencies

### Dependencies

This project is built on Python 3 and the libraries need to be installed to run the code are:
scikit-learn
numpy
pandas
spacy



## Project Instructions

The Data:
This section has summary of all features and their datatypes

Load Data:
This section has code for how to load the csv data and check how the data looks like

Preparing features and target:
This section has code for how to prepare the data for feature extraction and prepare it for classification models. The data is split into train and test sets as 90%, 10% respectively.

Data Exploration:
This section has code to explore, visualize the input data.

Building Pipeline:
This section has code to seperate reviews.csv into numerical, categorical and text features.
3 different pipelines are built for each features.
Feature Transforms are used to vectorize textual features and convert them into numbers.

Training Pipeline:
Random Forest classifier is used to fit the pipeline and classify the recommendation as 0 or 1

Fine Tuning Pipeline:
Randomized Search is used to identify best parameters of the model to get best possible accuracy.


## License

[License](LICENSE.txt)

# Sentiment Analysis of Twitter Data

This project performs sentiment analysis on the Sentiment140 dataset, which contains 1.6 million tweets. The goal is to classify tweets as having a positive or negative sentiment.

## Table of Contents
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Technologies Used](#technologies-used)
- [How to Run](#how-to-run)
- [Results](#results)

## Dataset

The project uses the [Sentiment140 dataset](https://www.kaggle.com/datasets/kazanova/sentiment140). It contains 1,600,000 tweets extracted using the Twitter API. The tweets have been annotated (0 = negative, 4 = positive) and can be used to detect sentiment.

The data is a CSV with the following columns:
- `target`: The polarity of the tweet (0 = negative, 4 = positive).
- `ids`: The id of the tweet.
- `date`: The date of the tweet.
- `flag`: The query. If there is no query, then this value is NO_QUERY.
- `user`: The user that tweeted.
- `text`: The text of the tweet.

## Project Workflow

1.  **Environment Setup**: Installs the `kaggle` library to interact with the Kaggle API.
2.  **Data Acquisition**: Downloads the Sentiment140 dataset from Kaggle.
3.  **Data Pre-processing**:
    - The dataset is loaded into a pandas DataFrame.
    - Column names are assigned for clarity.
    - The target labels are converted from `4` (positive) to `1`.
    - Text pre-processing (stemming) is applied to the tweet text to reduce words to their root form and remove stopwords.
4.  **Feature Extraction**: The pre-processed text data is converted into numerical features using `TfidfVectorizer`.
5.  **Model Training**:
    - The dataset is split into training (80%) and testing (20%) sets.
    - A `Logistic Regression` model is trained on the training data.
6.  **Model Evaluation**: The model's performance is evaluated on the test set, achieving an accuracy score.
7.  **Model Persistence**: The trained model is saved as a `.sav` file using `pickle` for future use.
8.  **Prediction**: The saved model is loaded to make predictions on new, unseen tweet data.

## Technologies Used

- **Language**: Python
- **Libraries**:
    - `pandas` for data manipulation and analysis.
    - `numpy` for numerical operations.
    - `nltk` for natural language processing tasks like stemming and stopwords removal.
    - `scikit-learn` for machine learning (TF-IDF, Logistic Regression, train-test split, accuracy metrics).
    - `kaggle` for downloading the dataset.
    - `pickle` for saving the trained model.

## How to Run

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/aryannnsinghhh/Sentiment-Analysis-Using-Py.git
    cd Sentiment-Analysis-Using-Py
    ```

2.  **Install dependencies**:
    ```bash
    pip install kaggle pandas numpy scikit-learn nltk
    ```

3.  **Set up Kaggle API**:
    - Go to your Kaggle account, click on your profile picture, and select "Account".
    - In the API section, click "Create New API Token". This will download a `kaggle.json` file.
    - Place the `kaggle.json` file in the root directory of the project.

4.  **Run the Jupyter Notebook**:
    - Open and run the `SentimentAnalysis.ipynb` notebook. The notebook contains all the steps from data download to model prediction.

## Results

The Logistic Regression model achieved an accuracy of approximately **77.7%** on the test data. This indicates that the model is fairly effective at classifying the sentiment of tweets based on their text.

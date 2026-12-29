# Fake News Detection System

## About the Project
The Fake News Detection System is a Python-based Machine Learning project that identifies whether a news article is **Fake News** or **Real News**.

The project uses Natural Language Processing (NLP) and machine learning algorithms to analyse news content and make predictions.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn
- TF-IDF Vectorization
- Logistic Regression
- Multinomial Naive Bayes

## Machine Learning Models
Two machine learning algorithms were implemented and compared:
1. Logistic Regression
2. Multinomial Naive Bayes

## Dataset
The project uses the Fake and Real News Dataset from Kaggle.

Dataset Link: https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset

Download `Fake.csv` and `True.csv` and place them in the project folder before running the notebook.

## Project Workflow
1. Load and combine fake and real news datasets.
2. Clean and preprocess the news text.
3. Convert text into numerical features using TF-IDF.
4. Split the dataset into training and testing sets.
5. Train machine learning models.
6. Evaluate and compare model performance.
7. Predict whether news content is fake or real.

## How to Run
1. Clone this repository.
2. Install the required libraries:
   `pip install pandas numpy scikit-learn matplotlib seaborn joblib`
3. Download the dataset from Kaggle.
4. Place `Fake.csv` and `True.csv` in the project folder.
5. Open `Fake_News_Detection_System.ipynb` in Jupyter Notebook.
6. Run all cells.

## Project Status
Basic machine learning model development and evaluation completed.

## Author
Shravani Dandane

# Network Threat Intelligence & Intrusion Detection

## About the Project

This is an independent project I developed for my CSC 245 Introduction to Data Science course at the College of Staten Island.

The purpose of this project is to analyze network traffic, identify patterns associated with cyberattacks, and use machine learning to distinguish normal traffic from malicious traffic.

I chose this topic because I am a Computer Science major with a minor in Cybersecurity and have an interest in artificial intelligence and machine learning.

## Dataset

This project uses the UNSW-NB15 cybersecurity dataset developed by the University of New South Wales.

| Dataset | Records |
|---|---:|
| Training | 175,341 |
| Testing | 82,332 |
| Total | 257,673 |

Both datasets contain 45 columns and include normal network traffic and nine categories of cyberattacks.

Dataset source: https://research.unsw.edu.au/projects/unsw-nb15-dataset

## Research Questions

1. Which types of cyberattacks are the most common?
2. What differences exist between normal and malicious network traffic?
3. How accurately can machine learning classify malicious network traffic?

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Anaconda
- Visual Studio Code
- Git and GitHub

## Data Exploration

I explored both datasets by checking their structure, data types, missing values and duplicate records. I also created visualizations to compare attack categories, network protocols and traffic characteristics.

Some of my findings include:

- Neither dataset contained missing values recognized by Pandas.
- Generic and Exploits were the two most common attack categories.
- Approximately 68.1% of the training dataset contained malicious traffic.
- Malicious traffic had an average packet rate approximately 9.7 times higher than normal traffic in the training dataset.
- Repeated observations were found when excluding the ID column.

## Machine Learning

Before training the models, I separated the features from the target variable, converted categorical values using one-hot encoding and scaled the data for Logistic Regression.

After preprocessing, both datasets contained 194 input features.

I implemented three classification models:

- Logistic Regression
- Decision Tree
- Random Forest

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 81.20% | 75.48% | 97.55% | 85.11% |
| Decision Tree | 86.36% | 82.43% | 95.59% | 88.52% |
| Random Forest | 87.19% | 81.88% | 98.53% | 89.44% |

Precision, recall and F1 score measure performance on malicious traffic.

Random Forest performed best overall, achieving the highest testing accuracy, recall and F1 score. It detected approximately 98.53% of malicious traffic in the testing dataset.

## Project Files

- `data/raw/` contains the training and testing datasets.
- `docs/` contains the original dataset documentation.
- `notebooks/01_data_exploration.ipynb` contains the exploratory data analysis.
- `notebooks/02_machine_learning.ipynb` contains the machine learning models and evaluation.
- `reports/` contains the project progress report.

## Limitations and Future Improvements

Although the models performed well, there was a noticeable difference between training and testing accuracy. This may indicate overfitting or differences between the datasets.

I plan to continue improving this project beyond the course by:

- Investigating duplicate records.
- Improving model accuracy and reducing false positives.
- Performing cross-validation and hyperparameter tuning.
- Analyzing feature importance.
- Developing an interactive dashboard.
- Exploring real-time network intrusion detection.

## Running the Project

Install Python and the required libraries listed above. Open the notebooks in Jupyter Notebook or Visual Studio Code.

The dataset paths currently need to be adjusted to match the location of the files on your computer.

Run the data exploration notebook first, followed by the machine learning notebook.

## Author

**Smajl/Sam Demirovic**

Computer Science Major | Cybersecurity Minor

College of Staten Island, CUNY

December 2026

This project was developed independently as part of CSC 245 and will continue to be developed as a personal portfolio project.

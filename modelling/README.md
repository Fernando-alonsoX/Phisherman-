# **TECHNICAL SUPPORT ON HOW TO USE THE MODEL**
---

## **Background**
---
Email Phishing is one of the primary methods for phishing utilized in the current digital era. To deal with this, a email phishing detection model is developed. The current version of the model (a linear SVC (Support Vector Classifier) model) is selected due to its simplicity as well as inference speed, which is comparable to contemporary classical machine learning models. Currently, the chosen structure has performed well, achieving a consistent F1-Score and Recall of higher than 80% across all email phishing sources within the utilized datasets. When tested on other available kaggle datasets,

The original dataset used for training was sourced from a curated dataset, consisting of phishing emails plus a small portion of Spam emails from 1995 to 2022 (can be found [here](https://zenodo.org/records/8339691?preview_file=Nazario.csv)), uploaded by Champa (2023), and utilized by Champa, et. al. in two journals:
1. A. I. Champa, M. F. Rabbi, and M. F. Zibran, “Why phishing emails escape detection: A closer look at the failure points,” in 12th Interna- tional Symposium on Digital Forensics and Security (ISDFS), 2024, pp. 1–6.
2. A. I. Champa, M. F. Rabbi, and M. F. Zibran, “Curated datasets and feature analysis for phishing email detection with machine learning,” in 3rd IEEE International Conference on Computing and Machine Intelligence (ICMI), 2024, pp. 1–7.

Note: Details on the dataset features are explained within the notebook (email_phishing_detection_nb.ipynb)

## **Model Utilization**
---
The SVC model itself is stored as a .pkl file, stored within the root directory of this project. Helper functions are available to preprocess and predict input data, specifically singular input data consisting of an email subject as well as an email body. This function (alongside other helper functions utilized in modelling as well as inference) can be found in helpers.py, but in this case the specific function to utilize has these specific syntaxes:

```python
from helpers import model_predict_singular

model_predict_singular(
    subject="insert_raw_email_subject_text", 
    body="insert_raw_email_body_text",
    path_lemma='insert_lemmatizer_directory',
    lemma_act=actual_lemma_variable,
    path_model='insert_pickled_model_directory',
    model_act=actual_model_variable
)
```

Here, the function also takes inputs in the form of lemmatizer directory or lemmatizer object variable. The same is true for the model parameter itself.

## **File Directories**
```
.
├── datasets_v2/ # Stores all the datasets required for the notebook to run, this includes the training dataset and other separate datasets for testing
│   ├── CEAS_08.csv
│   ├── Dataset_5971.csv
│   ├── dfall_wspam.csv
│   ├── emails.csv
│   ├── Enron.csv
│   ├── Ling.csv
│   ├── Nazario_5.csv
│   ├── Nazario.csv
│   ├── Nigerian_5.csv
│   ├── Nigerian_Fraud.csv
│   ├── phishing_dataset.csv
│   ├── phishing_legit_dataset_KD_10000.csv
│   ├── spam.csv
│   ├── SpamAssassin.csv
│   ├── TREC_05.csv
│   ├── TREC_06.csv
│   └── TREC_07.csv
├── lemmatizer/ # Fitted lemmatizer
├── email_phising_detection_nb.ipynb # Modelling notebook
├── helpers.py # Helper functions for game and modelling
├── README.md # Documentation
├── requirements.txt
└── svc_pipeline.pkl # Model

```
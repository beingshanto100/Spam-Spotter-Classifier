# SpamSpotter: SMS Spam Detector

A small machine learning project where I try to tell **spam** SMS messages from normal (**ham**) ones using basic NLP and classification.

**Status:** Just started, planning the project.

## Why this project?

We all get annoying "You won a free prize, call now!" messages. I wanted to see how well a simple model, the kind we learned in class, can catch them just by reading the words.

## Dataset

- **SMS Spam Collection** from the UCI Machine Learning Repository
- Link: https://archive.ics.uci.edu/dataset/228/sms+spam+collection
- About 5,500 English SMS messages, each labelled `ham` or `spam`
- The file is in the `data/` folder

## Technique

Text classification:

1. Clean the text and remove duplicates
2. Turn messages into numbers with TF-IDF
3. Train Naive Bayes, Logistic Regression and Linear SVM
4. Compare them using accuracy, precision, recall and F1

## Repository structure

```
.
├── data/
│   ├── spam.csv
│   └── DATA_README.md
├── images/                  # charts saved from the notebook
├── spam_classifier.ipynb    # the analysis
├── proposal.md              # project proposal
├── CONFLICT_NOTES.md        # how I fixed my merge conflict
├── .gitignore
└── README.md
```

## How to run

```bash
git clone https://github.com/YOUR-USERNAME/spamspotter-sms-classifier.git
cd spamspotter-sms-classifier
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook spam_classifier.ipynb
```

## Author

YOUR NAME, Ostad course project

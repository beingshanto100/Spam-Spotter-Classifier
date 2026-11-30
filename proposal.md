# Project Proposal: SpamSpotter

**Author:** YOUR NAME
**Technique:** Text classification (basic NLP)

## 1. Research question

> Can a simple bag-of-words model (TF-IDF + a classic classifier) correctly separate spam SMS from normal SMS, and which of three models (Naive Bayes, Logistic Regression, Linear SVM) does it best?

Two smaller questions I also want to answer:

- Which words and message features are the strongest signs of spam?
- Since only about 1 in 8 messages is spam, which model catches the most spam without blocking real messages?

I care about the last point because a spam filter that deletes a real message from a friend is worse than one that lets a spam through once in a while.

## 2. Dataset

| | |
|---|---|
| **Name** | SMS Spam Collection |
| **Link** | https://archive.ics.uci.edu/dataset/228/sms+spam+collection |
| **Source** | UCI Machine Learning Repository (collected by Tiago A. Almeida and José María Gómez Hidalgo) |
| **Size** | 5,572 messages in my copy (4,825 ham, 747 spam) |
| **Columns** | label (`v1`) and message text (`v2`) |
| **License** | CC BY 4.0 (as shown on the UCI page) |

The messages came from several public sources, for example the Grumbletext spam-complaint website, a collection of ham messages from a PhD thesis, the NUS SMS Corpus and volunteer contributions.

Things I noticed when I first opened the file:

- It must be read with `latin-1` encoding.
- Three extra columns are almost empty and can be dropped.
- There are 403 duplicate messages, which I will remove so the same message cannot be in both train and test.
- The data is imbalanced (about 13% spam), so I will not trust accuracy alone.

## 3. Scan of existing work

**Source 1: Almeida, Gómez Hidalgo & Yamakami (2011).** *Contributions to the study of SMS spam filtering: new collection and results.* ACM Symposium on Document Engineering, pp. 259-262. https://doi.org/10.1145/2034691.2034742

This is the paper that introduced the exact dataset I am using. The authors say the main problem in this area was the lack of public SMS spam data, so they released the largest real, public and non-encoded collection they knew of. They also compared several well-known machine learning methods on it and found that a Support Vector Machine did best, so they suggest it as a baseline. They point out that SMS messages are very short, which can make content-based filters work worse than for email.
*How it helps me:* it gives me a fair baseline to compare with (SVM), and it confirms that short text is the hard part. My project is smaller: I use TF-IDF with only three models and I check if I get a similar ranking.

**Source 2: Cormack, Gómez Hidalgo & Puertas Sánz (2007).** *Spam filtering for short messages.* Proceedings of the 16th ACM Conference on Information and Knowledge Management (CIKM '07), pp. 313-320.

This is earlier work by one of the dataset authors, and the UCI page lists it as research that used an earlier version of the same collection. It looks at filtering spam in short text messages and, as I understand it, how email-style spam filters have to be adapted when the text is so short (the same group has a companion paper called *Feature engineering for mobile (SMS) spam filtering*). The idea I take from it is that the choice of features matters a lot for short messages, not only the choice of classifier.
*How it helps me:* it is the reason I try word pairs (bigrams) in TF-IDF and look at extra features like message length and number of digits, instead of only changing models.

**Gap:** both sources are from 2007-2011 and use English messages from the UK and Singapore. I do not expect my model to work well on modern scam SMS or on Bangla/Banglish messages. I will mention this as a limitation.

## 4. Plan

1. Load and clean the data (drop extra columns and duplicates)
2. Explore it: class balance, length, digits, common words
3. Split 80/20 with stratify so both sets keep the same spam ratio
4. TF-IDF features (unigrams + bigrams)
5. Train Naive Bayes, Logistic Regression, Linear SVM
6. Compare with precision, recall, F1 and confusion matrices
7. Look at the top spam words and at the mistakes the best model makes

## 5. Success

- All three models above 95% accuracy, and
- spam F1 score above 0.90 for the best model, and
- a clear explanation of what the mistakes look like

## 6. Possible problems

- Class imbalance can make accuracy look better than it is
- Old English-only data
- I only use a single train/test split. Cross-validation would be a good next step.

# About the data

**File:** `spam.csv`
**Source:** SMS Spam Collection, UCI Machine Learning Repository
**Link:** https://archive.ics.uci.edu/dataset/228/sms+spam+collection
**Collected by:** Tiago A. Almeida and José María Gómez Hidalgo
**License:** CC BY 4.0 (as listed on the UCI page)

## Columns

| Column | Meaning |
|--------|---------|
| `v1` | Label: `ham` (normal) or `spam` |
| `v2` | The text of the SMS |
| `Unnamed: 2`, `Unnamed: 3`, `Unnamed: 4` | Almost empty. They only have text in 50, 12 and 6 rows (extra text from messages with commas). I ignore them. |

## Quick facts (what I found when I opened the file)

- 5,572 rows
- 4,825 ham (86.6%) and 747 spam (13.4%), so the classes are imbalanced
- 403 duplicate rows, which I remove in the notebook
- The file is not UTF-8. Read it with `encoding="latin-1"`.
- Messages are short and full of slang ("u", "ur", "lor", "wif"), so this is a bit harder than normal text.

## Citation

Almeida, T. A., Gómez Hidalgo, J. M., & Yamakami, A. (2011). Contributions to the study of SMS spam filtering: new collection and results. *Proceedings of the 11th ACM Symposium on Document Engineering*, 259-262. https://doi.org/10.1145/2034691.2034742

# Facebook Offensive Language Detection

## Project Description
This project compares machine learning models for classifying Facebook comments as offensive or non-offensive.

## Dataset
The dataset contains 650 manually collected Facebook comments in Filipino, English, and Taglish.

- Input: Comment text
- Labels: 0 = Offensive, 1 = Non-offensive
- Training set: 500 comments
- Initial testing set: 100 comments
- Reserved testing set: 50 comments

The dataset is not included in this repository. Please follow the instructions in `data/README.md` for information about the dataset.

## Models
- Multinomial Naive Bayes (MNB)
- Logistic Regression (LR)

## Feature Extraction
Bag-of-Words using `CountVectorizer`.

## Initial Test Results

| Model | Accuracy |
|---|---:|
| Multinomial Naive Bayes | 96% |
| Logistic Regression | 92% |

## Final Reserved Test
Multinomial Naive Bayes achieved 96% accuracy on the reserved 50-comment test set.

## How to Run
1. Open the notebook in Google Colab.
2. Upload the prepared dataset when prompted.
3. Run the notebook cells in order.

See `requirements.txt` for the required Python packages.

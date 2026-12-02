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

## How to Run the Project

This project can be executed using Google Colab. No local Python installation is required.

### Prerequisites
- A Google account
- Internet connection
- Google Colab
- The prepared dataset in Excel (`.xlsx`) format

### Step 1: Open the Notebook
1. Visit this GitHub repository.
2. Open the `notebooks` folder.
3. Select `Facebook_Offensive_Language_Detection.ipynb`.
4. Click the option to open the notebook in Google Colab.

Alternatively, open [Google Colab](https://colab.research.google.com/), select **File → Open notebook → GitHub**, and search for this repository.

### Step 2: Install the Required Libraries

In the first code cell of the notebook, execute:

```python
!pip install -r https://raw.githubusercontent.com/quobee/facebook-offensive-language-detection/main/requirements.txt
```

### Step 3: Upload the Dataset

1. Open the Files panel in Google Colab.
2. Click the Upload icon.
3. Upload the prepared Excel dataset.
4. Make sure the uploaded filename matches the filename used in the notebook.

**Note:** The original dataset is not publicly included in this repository. Users must obtain an authorized copy of the dataset separately.

### Step 4: Run the Notebook

1. Select **Runtime → Run all**.
2. Execute the notebook cells in order.
3. Wait for the data preprocessing, feature extraction, model training, and evaluation to finish.

### Step 5: Review the Results

The notebook will display:
- Dataset information and exploratory analysis
- Training and testing data preparation
- Bag-of-Words feature extraction
- Multinomial Naive Bayes results
- Logistic Regression results
- Model comparison
- Final evaluation using the reserved test set

### Reproducibility

The experiment uses `random_state=42` for reproducible data partitioning. The same dataset and notebook should be used to reproduce the reported results.

# Dataset Documentation

## Dataset Overview

This project uses 650 manually collected Facebook comments written in Filipino, English, and Taglish.

Each comment was manually classified into one of two categories:

- `0` – Offensive
- `1` – Non-offensive

## Dataset Structure

The dataset contains the following fields:

| Column | Description |
|---|---|
| comment_text | The collected Facebook comment |
| language | Filipino, English, or Taglish |
| label | Offensive or Non-offensive |
| collection_date | Date the comment was collected |

## Dataset Partition

The 650 comments were divided into:

- Training set: 500 comments
- Initial testing set: 100 comments
- Reserved testing set: 50 comments

## Data Privacy

The original dataset is not included in this public repository. Users should obtain permission and respect Facebook's applicable privacy requirements before accessing or redistributing collected comments.

## Usage

To reproduce the experiment, prepare a dataset with the same column structure and upload it to the Google Colab notebook when prompted.

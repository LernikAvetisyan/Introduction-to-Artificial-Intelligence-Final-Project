# Dataset Setup

This project uses the official [UCI Human Activity Recognition Using Smartphones dataset](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones).

## Team notebooks

Download the dataset and extract the outer archive and the inner UCI HAR Dataset.zip archive. Use this directory structure:

```text
data/UCI HAR Dataset/
├── features.txt
├── activity_labels.txt
├── train/
│   ├── X_train.txt
│   ├── y_train.txt
│   └── subject_train.txt
└── test/
    ├── X_test.txt
    ├── y_test.txt
    └── subject_test.txt
```

The PCA and clustering notebook downloads and extracts the dataset automatically in Google Colab under `/content/uci_har`. For local execution, adjust its DATA_DIR to a writable location.

Raw dataset files are excluded from version control. Refer to the UCI dataset page for attribution and usage terms.

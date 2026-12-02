
# Email Spam Detection Using Hugging Face

**Group 29 — Final Project: Applied AI with Hugging Face**

## 1. Project Overview

This project aims to distinguish spam emails from legitimate emails using a pretrained Hugging Face classification model.

The project includes dataset selection, data preprocessing, exploratory data analysis (EDA), model implementation, performance evaluation, error analysis, and an interactive email spam detector.

## 2. Dataset

Dataset: [Email Classification Dataset](https://huggingface.co/datasets/diegovelilla/email-classification-dataset)

- Original testing dataset: 2,725 emails
- Cleaned dataset: 2,699 emails
- Evaluation dataset: 1,000 randomly selected emails
- Classification labels: spam and not_spam

Some messages appear to be synthetically generated, which may limit their representation of real-world email communication.

## 3. Exploratory Data Analysis (EDA)

### 3.1 Class Distribution

Examines the distribution of spam and legitimate emails.

![Class Distribution](class_distribution.png)

### 3.2 Email Length Distribution

Examines differences in text length between spam and legitimate emails.

![Email Length Distribution](email_length_distribution.png)

### 3.3 Spam Vocabulary

Identifies frequently occurring words in spam emails.

![Spam Vocabulary](spam_vocabulary.png)

### 3.4 Email Length Box Plot

Compares the median, variability, and outliers of email lengths.

![Email Length Box Plot](email_length_boxplot.png)

## 4. Model Implementation

The project uses a pretrained Hugging Face classification model based on:

- Pre-trained Model [diegovelilla/message-classifier ]
- TF-IDF (Term Frequency-Inverse Document Frequency)
- Multinomial Naive Bayes
- Scikit-learn Pipeline
- Joblib

The pretrained model was implemented without additional training.

## 5. Model Evaluation

The model was evaluated using six basic custom emails and 1,000 randomly selected emails from the cleaned testing dataset.

### Evaluation Results

| Metric | Score |
|---|---:|
| Accuracy | 99.80% |
| Precision | 99.80% |
| Recall | 99.80% |
| F1-score | 99.80% |

### Confusion Matrix

![Confusion Matrix](confusion_matrix_1000.png)

- True Negatives: 492
- True Positives: 506
- False Positives: 1
- False Negatives: 1
- Correct predictions: 998
- Incorrect predictions: 2

The results demonstrate strong classification performance on the selected dataset.

## 6. Error Analysis

Only two emails were incorrectly classified during the 1,000-sample evaluation.

These errors highlight the importance of understanding email context and ambiguous language.

## 7. Strengths, Limitations and Possible Improvements

### Strengths

- Achieved 100% accuracy on six basic custom emails.
- Achieved 99.80% accuracy on 1,000 dataset samples.
- Uses a lightweight pretrained model without additional training.
- Provides an interactive email spam detector.

### Limitations

- Potential synthetic nature of some messages.
- Potential topic and labelling bias.
- Possible overlap between evaluation data and model training data.
- Limited contextual understanding.
- Differences in Scikit-learn versions may affect reproducibility.

### Possible Improvements

- Evaluate the model using independent real-world email datasets.
- Incorporate sentiment analysis to identify emotional, persuasive, and manipulative language.
- Compare performance with other classification models.
- Fine-tune a suitable model using more representative data.

## 8. Interactive Spam Detector

The notebook includes an interactive spam detector that allows users to enter custom email text and receive a spam or not_spam prediction.

## 9. Conclusion

The project successfully demonstrates the application of artificial intelligence and natural language processing in email spam detection.

The model achieved 99.80% accuracy, precision, recall, and F1-score on 1,000 dataset samples.

Future improvements could include combining sentiment analysis with the existing classification model and evaluating its performance using independent real-world emails.

## 10. Project Files and Resources

- [Open Google Colab Notebook](https://colab.research.google.com/drive/1E-RQMyOIeWljM1JP7NDqt2tKAzNYwvrQ?usp=sharing)
- [Evaluation Metrics](evaluation_metrics.csv)
- [Evaluation Results — 1,000 Samples](evaluation_results_1000.csv)

## 11. Technologies Used

- Python
- Google Colab
- Hugging Face
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- GitHub

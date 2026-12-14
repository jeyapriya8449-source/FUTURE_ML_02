# FUTURE_ML_02: Support Ticket Classification

Dataset: Customer Support Ticket Dataset (Kaggle, suraj520).

## Approach
- Combined Ticket Subject + Description, cleaned text (lowercase, removed placeholders and special characters)
- TF-IDF features (unigrams + bigrams)
- Logistic Regression for Ticket Type (5 classes)
- Logistic Regression for Priority (High / Medium / Low; Critical merged into High)

## Results

| Task | Accuracy | Random baseline |
|---|---|---|
| Ticket Type (5 classes) | 0.2131 | ~0.20 |
| Priority (3 classes) | 0.3294 | ~0.33 |

## Error Analysis
- The dataset appears synthetic, so ticket text has little real relationship with the labels.
- The confusion matrix shows predictions spread across all classes with no strong diagonal.
- Both models perform near random-guess level, which suggests a data limitation rather than a modelling bug.
- With real support tickets, this pipeline could be improved with better labels, more data, and models such as LinearSVC or transformers.

## Business Use
The pipeline shows how tickets can be auto-categorised and prioritised so support teams respond faster. A production version needs real, labelled data.

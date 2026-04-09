# ML Workflow Assignment

## Task 1: Label and Data Leakage Identification

*   **Label:** The **repeat_purchase_flag** is the label because it represents the specific target outcome (the dependent variable) that the model is being trained to predict.
*   **Data Leakage:** The **discount_used_on_repeat_order** column would introduce data leakage because it contains information about the repeat purchase event itself, which would not be available at the time of making a real-world prediction.

## Task 2: Preliminary ML Workflow Steps

The following two steps should be completed before training a complex gradient boosting model:

1.  **Feature Engineering:** This step involves creating or transforming meaningful input features from the raw data. It is essential because the quality and relevance of the features directly determine the model's ability to identify patterns in customer behavior.
2.  **Data Splitting (Train/Validate/Test):** This involves dividing the dataset into separate subsets for training and evaluation. It is critical to perform this before training to ensure there is an independent dataset available to objectively measure how well the model generalizes to new customers rather than just memorizing the training data.

Task 1
Identify which column in the dataset is the label, and which column, if included as a feature, would introduce data leakage. For each, write one sentence justifying your choice.

repeat_purchase_flag

      This is the label because it is a outcome we are trying to predict, whether a customer makes a repeat purchase within 30 days.

discount_used_on_repeat_order

      This column causes data leakage because it contains information about the repeat purchase itself, which would not be available at the time of prediction.      

Task 2
Your manager skips straight to training a gradient boosting model. Suggest two steps from the complete ML workflow that should have been completed first, and briefly explain why each step matters before jumping to a complex model.

1)Data Cleaning and Preprocessing.

       This step ensures the dataset is free from missing values, errors, or inconsistencies, which can negatively affect model performance and lead to incorrect predictions.

2)Exploratory Data Analysis (EDA).
        
        EDA helps us understand patterns, relationships, and distributions in the data, allowing better feature selection and informed decisions before applying complex models.
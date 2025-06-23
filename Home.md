**There is a 50% chance of a client subscribing**

**Full this disclaimer**: _I used an assistive AI tool in getting this project done_ .

Clean and labeled code

Clear explanations in simple language

Graphs (EDA & model interpretation points)

Report summary with evaluation metrics

Tool: R Studio



**1. Exploratory Data Analysis (EDA)**
We inspected the data for:

Missing values ("unknown") → removed

Column types → converted to numeric using dummy encoding


**2. Feature Engineering**
Instead of creating new features, we:

* Converted all categorical variables (like job, education) into numeric ones using dummy variables

* Replaced problematic characters in column names

The most important features (shown via varImpPlot) were:

* duration of call

* poutcome (outcome of previous campaign)

* month

* contact type

![restable](https://github.com/user-attachments/assets/c25e7749-7826-488a-b656-68ccd044fed5)



3. Build the Predictive Model
We used Random Forest:

* A powerful algorithm that combines many decision trees

* Automatically handles feature interactions

* Output is a classification (yes/no or 1/0)


4. Evaluate the Model
We tested on unseen data and got:

![restable](https://github.com/user-attachments/assets/bee45c91-6840-48a0-89d6-bcfde67c8708)


This means:

* The model is overall very accurate

* But it still misses half of the actual subscribers (recall = 50.68%)

* Still useful for prioritizing likely subscribers


**5. Findings and Recommended Actions**
Marketing can:

* Focus on longer calls (duration)

* Follow-up with people who had a successful previous outcome

* Use mobile contact methods (cellular) more

* Time campaigns around months with better conversion (e.g. May, June)




***


**FULL R SCRIPT – Reproducible From Start to Finish**

Step 0: Setup

Clean up the R environment

rm(list = ls())

gc()  # Optional memory cleanup


Install required packages

install.packages("fastDummies")

install.packages("randomForest")

install.packages("pROC")

Load the packages

library(fastDummies)

library(randomForest)

library(pROC)


**Step 1: Load and Clean the Dataset**
Load the original data (adjust the file path to your folder)

bank_data <- read.csv("bank-additional-full.csv", sep = ";")

Remove rows where any value is "unknown"

bank_clean <- bank_data[!apply(bank_data, 1, function(row) any(row == "unknown")), ]

Convert target variable 'y' from yes/no to 1/0

bank_clean$y <- ifelse(bank_clean$y == "yes", 1, 0)


**Step 2: Dummy Encode Categorical Variables**
One-hot encode all categorical variables except y
bank_encoded <- dummy_cols(
  bank_clean,
  remove_first_dummy = TRUE,
  remove_selected_columns = TRUE
)


Ensure the target variable is preserved

bank_encoded$y <- bank_clean$y


**Step 3: Train/Test Split**
Set seed for reproducibility

set.seed(123)

Split data into 70% training and 30% testing

n <- nrow(bank_encoded)
train_indices <- sample(1:n, size = 0.7 * n)

train_data <- bank_encoded[train_indices, ]
test_data  <- bank_encoded[-train_indices, ]

Clean column names (remove hyphens)
clean_names <- function(df) {
  names(df) <- gsub("[-/ ]", "_", names(df))
  return(df)
}

train_data <- clean_names(train_data)
test_data  <- clean_names(test_data)


**Step 4: Build the Random Forest Model**
Train the model
model_rf <- randomForest(
  as.factor(y) ~ ., 
  data = train_data,
  ntree = 100,
  importance = TRUE
)

View model summary
print(model_rf)



**Step 5: Predict and Evaluate Performance**
Predict on the test set

predicted_classes <- predict(model_rf, test_data)


Generate confusion matrix

conf_matrix <- table(Predicted = predicted_classes, Actual = test_data$y)
print(conf_matrix)

Extract values

TN <- conf_matrix["0", "0"]
FP <- conf_matrix["1", "0"]
FN <- conf_matrix["0", "1"]
TP <- conf_matrix["1", "1"]

Metrics
accuracy  <- (TP + TN) / (TP + TN + FP + FN)
precision <- TP / (TP + FP)
recall    <- TP / (TP + FN)
f1_score  <- 2 * (precision * recall) / (precision + recall)

Print results
cat("Model Evaluation Metrics:\n")
cat("Accuracy :", round(accuracy, 4), "\n")
cat("Precision:", round(precision, 4), "\n")
cat("Recall   :", round(recall, 4), "\n")
cat("F1 Score :", round(f1_score, 4), "\n")

![Rplot-pROC](https://github.com/user-attachments/assets/a5f5b4b2-879c-49f6-803e-6d0223744ce9)

Result:
The ROC curve shows the true positive rate (sensitivity) vs false positive rate at different thresholds.

The AUC (Area Under Curve) tells you how well the model distinguishes between classes:

AUC = 1.0: perfect model

AUC = 0.5: no better than random

AUC between 0.7 and 0.9: good performance





[modified data](https://drive.google.com/drive/folders/1g09QxLp3K4BtHZ3fEyayFlAp8fekKFvA?usp=drive_link)
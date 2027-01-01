# Predicting Prolonged Hospital Length of Stay Using SPARCS 2015 Data

Aisha Waggeh, Columbia Mailman School of Public Health

## Question
Can patient and hospital characteristics predict a prolonged hospital stay, defined as length of stay greater than 5 days, well enough to flag high risk patients early for case management consultation within 24 hours of admission?

Because missed high risk patients are missed chances to intervene, sensitivity was prioritized alongside AUC when comparing models.

## Data
2015 New York SPARCS de identified inpatient discharges. A 10% random sample was drawn with a fixed seed (n = 234,693). After restricting to admission time features and removing missing and duplicate rows, the analytic sample was 184,073 records with 13 predictors. About 16.7% of patients had a prolonged stay. Data were split 70/30 into training (n = 128,852) and held out test (n = 55,221) sets, stratified on the outcome.

Post admission variables such as total charges, total costs, disposition, and procedure codes were excluded to avoid data leakage.

## Methods
Three models were compared in R with caret, using 5 fold cross validation and downsampling within folds to handle class imbalance:

- Logistic regression
- Elastic net, tuned over 5 alpha values and 20 lambda values. The selected model was pure lasso, alpha = 1, lambda = 0.00207.
- Random forest, tuned over mtry (2, 4, 6) and number of trees (100, 200, 300). The selected model used 300 trees and mtry = 6.

Platt scaling was applied to elastic net and random forest probabilities to improve calibration.

## Results on the held out test set
| Model | AUC | Accuracy | Sensitivity | Specificity |
|---|---|---|---|---|
| Logistic regression | 0.688 | 0.622 | 0.620 | 0.658 |
| Elastic net | 0.685 | 0.625 | 0.654 | 0.620 |
| Random forest | 0.702 | 0.601 | 0.745 | 0.572 |

Random forest gave the highest AUC and sensitivity, trading specificity for catching more true prolonged stay patients, which fits the early case management goal. Across models, APR severity of illness, diagnosis group, admission type, and age were the most important predictors.

## Ethics
Race, ethnicity, and zip code can improve prediction while encoding existing disparities in care. A model like this should be audited for performance across demographic subgroups before any real use, and should support clinical judgment rather than gate access to care.

## Limitations
A 10% subsample was used for computational reasons. A single 5 day threshold may not mean the same thing across diagnosis groups. APR DRG and severity measures may not be fully known at admission in a live setting, so a deployment version should test performance using only variables confirmed available at admission time.

## Reproducing
Open Final_Project_Models.Rmd and knit. The SPARCS data file is not included in this repository. Place it at Data/Hospital_Inpatient_Discharges__SPARCS_De-Identified___2015.csv or update the path in the data preparation chunk. Packages used: tidyverse, caret, randomForest, glmnet, pROC, lattice.

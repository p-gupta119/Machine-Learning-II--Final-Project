# Machine-Learning-II--Final-Project
DS 4021 final group project repository

GROUP 1: Pavi, Rebqa, and Yusuf

**Research Question:** How much do wearable-derived heart signals (such as resting heart rate and heart-rate variability) and self-reported lifestyle factors improve the prediction of heart disease beyond traditional clinical markers, and is this added value consistent across linear, kernel, ensemble, and neural network models?


## Contents of Repository:

'NOTEBOOKS' -- Consists of all the Jupyter notebooks completed by each group member for the individual component of the project and a final reporting-set evaluation notebook

'OUTPUT' -- Consists of all outputs (tables, figures, etc.) generated

'data' -- Consists of the original data we sourced for the project. Contains 100,000 rows of data total.

'data_subset' -- Consists of the data we scaled down and used for our project. Contains 2,000 rows of data total.

'README.md' -- Consists of a summary of our project.

'final_report.pdf' -- Consists of an in-depth discussion of our project.


# Section 1: Software & Platform

Python version: Python 3.12 (Pavi), 3.11.9 (Yusuf), and 3.14 (Rebqa)


Packages used: numpy, pandas, matplotlib, scipy, sklearn, torch, scikit-learn (preprocessing and metrics, pipelines, GridSearchCV, Random Forest, Gradient Boosting, metrics)


Jupyter notebooks: The group used Google Colab and VSCode to create the Jupyter notebooks. All Jupyter notebooks are in the ‘NOTEBOOKS’ folder of the repository. 


Operating system: macOS and Windows 11 for OS


Shared setup (all models):
- Training data: data_subset/development_set.csv (1,600 rows); reporting set: data_subset/reporting_set.csv (400 rows, used only in the final evaluation)
- Random seed: 1234
- Cross-validation: 5-fold StratifiedKFold, shuffle=True, random_state=1234
- Main metric: ROC AUC (also accuracy, F1, confusion matrix)
- Feature sets: A = clinical, B = clinical + wearable, C = clinical + lifestyle, D = all


# Section 2: Folder Tree

Machine-Learning-II--Final-Project/

|- NOTEBOOKS/ 

 

|         |-- Exploratory_Data_Analysis_Yusuf.ipybm



|         |-- Final_Reporting_Set_Eval.ipynb



|         |-- NeuralNetworkYusuf.ipynb 

 

|         |-- Penalized Model and SVM_Pavi.ipynb 

 

|         |-- ensemblemethodsRebqa.ipynb 

 

|- OUPUT/ 

 

|        |-- student1part_summary.csv  

 

|        |-- student1part_delta_vs_clinical.csv  

 

|        |-- student1part_fold_metrics.csv  

 

|        |-- student1part_best_params_per_fold.csv  

 

|        |-- ensemble_model_comparison.csv 

 

|        |-- ensemble_feature_sets.csv  

 

|        |-- nn_all_tuning_results.csv  

 

|        |-- nn_best_per_feature_set.csv 



|        |-- final_cv_model_comparison.csv



|        |-- final_reporting_set_results.csv

 

|- Data/

 

|         |-- development_set.csv 

 

|         |-- reporting_set.csv 

 

|- data_subset/

 

|        |-- development_set.csv 

 

|        |-- reporting_set.csv 

 

|-- README.md 



|-- final_report.pdf

 
# Section 3: Group Member Responsibilties:

| Group Member | Responsibilities |
| -------- | -------- |
| Pavi Gupta  | Student 1- Penalized Linear Model & SVM + README file & final_report.pdf       | 
| Rebqa Yohannes  | Student 2- Ensemble Methods  + Final reporting set                | 
| Yusuf Shaikh  | Student 3- Neural Network + Exploratory data analysis  | 

 

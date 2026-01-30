\# Sampling Assignment



\## Objective

The objective of this assignment is to study the effect of different sampling techniques on machine learning models when working with an imbalanced dataset.



\## Dataset

The dataset used is a credit card fraud detection dataset.  

It is highly imbalanced, where Class 0 represents non-fraud transactions and Class 1 represents fraud transactions.



\## Sampling Techniques Used

1\. Random Over Sampling  

2\. SMOTE (Synthetic Minority Oversampling Technique)  

3\. Random Under Sampling  

4\. SMOTE + Tomek Links  

5\. Original Dataset (Stratified Sampling)



\## Machine Learning Models Used

\- Logistic Regression  

\- Decision Tree  

\- Random Forest  

\- Support Vector Machine  

\- Naive Bayes  



\## Methodology

The dataset is first preprocessed and scaled.  

Five different sampling techniques are applied to handle class imbalance.  

Each sampled dataset is then trained using five different machine learning models.  

Model performance is evaluated using accuracy.



\## Results

The accuracy scores for each model under different sampling techniques are stored in the file `results.csv`.  

The best sampling technique is identified for each model based on accuracy.



\## Conclusion

Different machine learning models perform best with different sampling techniques.  

Hence, there is no single sampling method that is universally optimal for all models.




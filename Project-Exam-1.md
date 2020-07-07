Project-Exam 1
Team 3:

Name	Class ID	Email
Jagruthi Bobbala	06	jbz5t@mail.umkc.edu 

Lavanya Gadde	12	lavanya.gadde@mail.umkc.edu

Sravani Garikapati	13	sg324@mail.umkc.edu 

Shiva Kumar Murarishetti	31	smpf4@mail.umkc.edu

Introduction:
Machine learning algorithms for supervised and unsupervised learning.

In Supervised learning:
1.	Classification
a.	Nearest Neighbor (k-nearest neighbors (kNN))
b.	Naive Bayes Classifier
c.	Support Vector Machines (SVM)
d.	Decision Trees
e.	Boosted Trees
f.	Random Forest
g.	Neural Networks
Evaluating Model:
•	Confusion Matrix
•	Accuracy
•	Precision
2.	Regression
a.	Linear Regression
Evaluating Model:
•	RMS
•	R2

In unsupervised learning:
1.	Clustering
Evaluating Model:
•	Silhouette
Natural Language Processing
•	Tokenization
•	Part of Speech tagging
•	Stemming
•	Lemmatization
•	Named Entity Recognition
•	CountVectorizer
•	TfidfVectorizer
•	Model Building
•	Evaluating
Objective: Implemented different algorithms to analyze the data for classification, Regression, and clustering in python and predicting which model suits best for the dataset.

Approaches/Methods: 
•Used scikit library to implement SVM, Naive Bayes classifier, Random forest, KNN classifier, Linear Regression, Clustering.
•Undersampling technique for imbalanced dataset.
•In order to evaluate the model's calculated model accuracy, the silhouette score.
•Visualizations performed using Matplotlib Library.
•In NLTK used Tokenization, POS, Stemming, CountVectorizer, TfidfVectorizer
**Workflow:**
**Task 1:**
**Dataset:** https://umkc.app.box.com/s/6cnan5zesgntmsxzlgbjwjoiii6fywmj
•Imported the credit card dataset from above link using pandas library
•Determined datatypes of the data frame
•Checked for the null values
•Created Feature matrix and target Matrix
•Applied KNN before and after Standardizing data:
•Naive Bayes:
•SVM:
•Random Forest:
•Visualized number of samples per class:
As it is binary classification, we can see data points of two colors. As it is unbalanced(no of samples are less of one class, the data points are slightly visible)
**Observation**:
•Used under Sampling technique to deal with unbalanced data set: The idea is to reduce the ratio of instances in the majority and minority levels. You can randomly select observations in the desired ratio — 50/50, 60/40, in a binary case.







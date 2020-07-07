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

1.Classification
a.Nearest Neighbor (k-nearest neighbors (kNN))

b.Naive Bayes Classifier

c.Support Vector Machines (SVM)

d.Decision Trees

e.Boosted Trees

f.Random Forest

g.Neural Networks

Evaluating Model:
  
  •Confusion Matrix
  
  •Accuracy
   
  •Precision

2.Regression
  
 a.Linear Regression
  
    Evaluating Model:
   
    •RMS
   
    •R2

In unsupervised learning:
 
  1.Clustering
     Evaluating Model:
      •Silhouette

Natural Language Processing
  •Tokenization
  •Part of Speech tagging
  •Stemming
  •Lemmatization
  •Named Entity Recognition
  •CountVectorizer
  •TfidfVectorizer
  •Model Building:
  •Evaluating:

**Objective**: Implemented different algorithms to analyze the data for classification, Regression, and clustering in python and predicting which model suits best for the dataset.

**Approaches/Methods:**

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

•After under-sampling technique model is built and evaluated using Random forest classifier.

•Scatter plot is plotted for the new model

**Task 2:**

Dataset: https://umkc.app.box.com/s/lwr3s70prbe3tdifzx6fblq7wqln54xq 

• Imported the customer Dataset from the above link using the panadas library.

• Finding null values.

• Used Label Encoding for converting categorical to numerical.

• Finding a number of clusters using elbow Method.

We can see that number of clusters is 3 from above figure.

• Calculating silhouette score

• Plotting the graphs for modeling clusters

**Observations:**

There are 3 clusters in the dataset(k=3 from elbow graph, so we have taken n_clusters = 3 in K-Means model) In the Graph we can observe that, cluster 1: 0-70K income with spending score 0-100 cluster 2: 70k-140k income with spending score 0-50 cluster 3: 70k-140k income with spending score 50-100.

**Task 3:**

**Dataset:** https://umkc.app.box.com/s/de9bdscv3ys9ff1sjogbfzppzy1o477a 

• Loaded the Temperature Dataset using the Pandas library.

• Applied the Exploratory Data Analysis.

• Determined the datatypes of the dataset.

• Checking for null values. As null values are present in the categorical dataset replacing null values using ‘fillna’ method to Unknown.

• Converting categorical to numerical.

• Correlation matrix of the data frame is done to determine the relation between the feature and the target matrix.

• Visualizing the data using scatter plots.

• Outliers are removed using Z-score.

• Evaluated the model using Linear Regression.

• Calculated R2 and RMSE.

•Model line.

•Bar plot.

**Observations:**

r2 score represents how well the model fits the data. Here R2 score is 0.98 which is close to 1 which means the regression model fits observation good. R-squared is a relative measure of fit.
RMSE is how close the observed data points are to the model's predicted values. RMSE is an absolute measure of fit. Lower values of RMSE indicate a better fit.

**Task 4:**

**Dataset:** https://umkc.app.box.com/s/mlmyznn0667tbgui5urnzbos1i1c48qf 

•Necessary packages are imported and required data is loaded.

•Handled Null values.

•Data cleaning is done by using the following methods.

  Word Tokenization:

  sentence Tokenization:

  Part of Speech tagging:

  Porter Stemmer:

  Lancaster Stemmer:

  Snowball Stemmer:

  Lemmatization:

  calculating NER:

•After preprocessing the data, it is split into train and test.

•raw text data is converted into a feature vector using CountVectorizer and TfidfVectorizer is used to create a matrix.

•Applied Random forest model

**Observations:**

From the above accuracy score, we can see that Tfidf Vectorizer has better performance.

**Task 5:**

**Dataset:**https://drive.google.com/file/d/1H75_s5e5jAisFq-_JVNgIFDDVAN-NXJV/view?usp=sharing 

• Loaded dataset

• Handled null values

• Analyzed categorical and numerical data.

•  Converted categorical to numerical

• Calculated correlation matrix

• Removed outliers

• Applied following models:

Navies Bayes:

KNN Before and after Standardizing Data :

SVM:

• reporting results of the three classifiers.

• SVM with linear and non-linear kernel and report which one gives better performance.

•Performance with Linear Kernel & Non-Linear Kernel SVM

**Observations:**

With Accuracy score of Linear Kernel, Non-Linear Kernel we can see that Non-Linear Kernel has more performance than Linear kernel















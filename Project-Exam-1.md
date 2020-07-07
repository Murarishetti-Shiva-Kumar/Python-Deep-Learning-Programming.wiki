### Team 3:

Name | Class ID | Email
|---|---|---|
Jagruthi Bobbala | 06 | jbz5t@mail.umkc.edu 
Lavanya Gadde | 12 | lavanya.gadde@mail.umkc.edu
Sravani Garikapati | 13 | sg324@mail.umkc.edu 
Shiva Kumar Murarishetti | 31 | smpf4@mail.umkc.edu
### 1) It is important that credit card companies are able to recognize fraudulent credit card transactions so that customers are not charged for items that they did not purchase. [Dataset](https://umkc.app.box.com/s/6cnan5zesgntmsxzlgbjwjoiii6fywmj) for fraud detection.

Description of the dataset

1)Time: Number of seconds elapsed between this transaction and the first transaction in the dataset

2)V1-V28: Result of a PCA Dimensionality reduction to protect user identities and sensitive features

### a) Apply Any classification of your choice (KNN, Naïve Bayes, SVM, Random Forest, …) and report the performance
![image](https://user-images.githubusercontent.com/60225428/86726951-9caf1e80-bff0-11ea-9a3b-6ad7dd8edae7.png)
![image](https://user-images.githubusercontent.com/60225428/86727080-bc464700-bff0-11ea-9542-ff29ce569466.png)
![image](https://user-images.githubusercontent.com/60225428/86727221-db44d900-bff0-11ea-9e3d-150c9dca9015.png)
![image](https://user-images.githubusercontent.com/60225428/86727300-ee57a900-bff0-11ea-82bd-08bf9e2da3b2.png)
![image](https://user-images.githubusercontent.com/60225428/86727374-00d1e280-bff1-11ea-8f59-1ca5c9111cbe.png)
![image](https://user-images.githubusercontent.com/60225428/86727428-0deed180-bff1-11ea-9375-22d378661df6.png)
### b) Visualize the number of samples per class (This is a binary classification, 0: Non-Fraud and 1: Fraud) and report your observation
![image](https://user-images.githubusercontent.com/60225428/86727730-4db5b900-bff1-11ea-8884-23dfd6aab9be.png)
### c) This dataset is unbalanced meaning we don’t have equal number of samples per class. Consequently, we need specific techniques when dealing with unbalanced dataset. Please study one of the techniques or challenges we face while working on unbalanced dataset and discuss it shortly.
[reference](https://medium.com/strands-tech-corner/unbalanced-datasets-what-to-do-144e0552d9cd)

![image](https://user-images.githubusercontent.com/60225428/86728151-c9b00100-bff1-11ea-9ac5-bff596649a58.png)
![image](https://user-images.githubusercontent.com/60225428/86728341-fcf29000-bff1-11ea-8ed6-f69e2c49fe08.png)
![image](https://user-images.githubusercontent.com/60225428/86728450-1693d780-bff2-11ea-8878-dc98c989c4e0.png)

### 2) Apply K-means on the dataset in this [link](https://umkc.app.box.com/s/lwr3s70prbe3tdifzx6fblq7wqln54xq) and visualize the clusters using matplotlib or seaborn.

Description of the dataset:

1)Customer_id

2)Age

3)Annual Income 

4)Spending score

Our goal is to cluster our customers into buying groups based off of their Annual Income and Spending Scores

### a. Report which K is the best using the elbow method.
![image](https://user-images.githubusercontent.com/60225428/86728878-77bbab00-bff2-11ea-99a5-617aa9928adc.png)
### b. Evaluate with silhouette score or other scores relevant for unsupervised approaches (before applying clustering clean the data set if needed)
![image](https://user-images.githubusercontent.com/60225428/86729033-9fab0e80-bff2-11ea-9792-0cbed36568db.png)
### c. Can you interpret the clustering result that you have visualized?
![image](https://user-images.githubusercontent.com/60225428/86729124-bb161980-bff2-11ea-8ada-df514cab7a78.png)

### 3) Use the dataset in this [link](https://umkc.app.box.com/s/de9bdscv3ys9ff1sjogbfzppzy1o477a). Predict the temperature using the weather details specified in the columns

Description of the dataset:

This dataset has 12 columns and we want to predict “Temperature (C)” using other independent variables.

### a) Apply some Exploratory Data Analysis to draw some insight from the data
![image](https://user-images.githubusercontent.com/60225428/86730342-07ae2480-bff4-11ea-9495-c6c7638f37de.png)
![image](https://user-images.githubusercontent.com/60225428/86731070-c9653500-bff4-11ea-9d18-5691803b6cce.png)

### b) Visualize the data and draw the model line
![image](https://user-images.githubusercontent.com/60225428/86730659-65db0780-bff4-11ea-9042-844f619de9e8.png)
![image](https://user-images.githubusercontent.com/60225428/86730724-768b7d80-bff4-11ea-99bd-fae328a045fa.png)
![image](https://user-images.githubusercontent.com/60225428/86730800-84d99980-bff4-11ea-965d-1bd2aaab2f66.png)
![image](https://user-images.githubusercontent.com/60225428/86730871-9327b580-bff4-11ea-9a15-ffe0ada60579.png)
![image](https://user-images.githubusercontent.com/60225428/86730940-a470c200-bff4-11ea-8f24-f8cefdc091e7.png)
![image](https://user-images.githubusercontent.com/60225428/86731167-e13cb900-bff4-11ea-97ac-1d2d2b8af482.png)

### c) Evaluate the model and try to interpret the performance that you get
![image](https://user-images.githubusercontent.com/60225428/86731306-016c7800-bff5-11ea-9598-3ffd945550b0.png)
![image](https://user-images.githubusercontent.com/60225428/86731373-147f4800-bff5-11ea-935f-21a3bf810392.png)

### 4) Use the dataset in this link and apply classification on that.
 
Description of the dataset:

The dataset is Spam Dataset and has two columns

1) class 

2) text

### You need to initially clean the text data and apply the techniques we have learned for transforming the text data into numeric format (TFIDF, Count_Vectorizer, …)
![image](https://user-images.githubusercontent.com/60225428/86733833-2235cd00-bff7-11ea-8403-88259eb2ab33.png)
![image](https://user-images.githubusercontent.com/60225428/86733893-2e218f00-bff7-11ea-8710-d81fca7fd4b5.png)
![image](https://user-images.githubusercontent.com/60225428/86733952-3b3e7e00-bff7-11ea-9a50-9340555bf892.png)
![image](https://user-images.githubusercontent.com/60225428/86734053-4c878a80-bff7-11ea-9442-392cffeff5ce.png)
![image](https://user-images.githubusercontent.com/60225428/86734140-5c9f6a00-bff7-11ea-8231-c98c9603cb9e.png)
![image](https://user-images.githubusercontent.com/60225428/86734222-6a54ef80-bff7-11ea-823d-e17f1584173a.png)
![image](https://user-images.githubusercontent.com/60225428/86734341-822c7380-bff7-11ea-9b5f-3b23a71c51eb.png)
![image](https://user-images.githubusercontent.com/60225428/86734416-91abbc80-bff7-11ea-9463-a75a8417e932.png)

### Evaluate the model and try to interpret the result
![image](https://user-images.githubusercontent.com/60225428/86734524-a8eaaa00-bff7-11ea-9336-ffbb08a694aa.png)
![image](https://user-images.githubusercontent.com/60225428/86734590-b738c600-bff7-11ea-9d5d-091f01e7d210.png)
![image](https://user-images.githubusercontent.com/60225428/86734649-c3bd1e80-bff7-11ea-8e7c-380ec5f77bf2.png)

### 5) Pick any dataset online for the classification problem which includes both numeric and non-numeric features [bank.zip](https://github.com/Murarishetti-Shiva-Kumar/Python-Deep-Learning-Programming/files/4882865/bank.zip)
### a. Perform exploratory data analysis on the data set (it can be anything on your choice that gives insight about the dataset)
![image](https://user-images.githubusercontent.com/60225428/86735186-3b8b4900-bff8-11ea-8b71-ec5292f75fd4.png)
![image](https://user-images.githubusercontent.com/60225428/86735291-5067dc80-bff8-11ea-8f3e-e8a2472c9cb8.png)
![image](https://user-images.githubusercontent.com/60225428/86735461-71303200-bff8-11ea-8720-3816c3762dbb.png)

### b. Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.
![image](https://user-images.githubusercontent.com/60225428/86735674-9329b480-bff8-11ea-91af-f2638ffe0a6c.png)
![image](https://user-images.githubusercontent.com/60225428/86735753-a177d080-bff8-11ea-8f10-f4947db79c9b.png)
![image](https://user-images.githubusercontent.com/60225428/86735970-c9ffca80-bff8-11ea-805f-40846952175e.png)
![image](https://user-images.githubusercontent.com/60225428/86735892-be140880-bff8-11ea-9563-675ef73410fd.png)
![image](https://user-images.githubusercontent.com/60225428/86736149-eb60b680-bff8-11ea-964a-0973c464b063.png)
![image](https://user-images.githubusercontent.com/60225428/86736219-f7e50f00-bff8-11ea-8ac7-6d36d96d7973.png)

### c. Try SVM with linear and non-linear kernel and report which one gives better performance
![image](https://user-images.githubusercontent.com/60225428/86736404-1fd47280-bff9-11ea-9e1e-9e72b4092756.png)
![image](https://user-images.githubusercontent.com/60225428/86736474-2cf16180-bff9-11ea-9154-7c000ac0f486.png)
![image](https://user-images.githubusercontent.com/60225428/86736553-3e3a6e00-bff9-11ea-806a-6676ac667072.png)
![image](https://user-images.githubusercontent.com/60225428/86736618-4a263000-bff9-11ea-928e-9bb74a9e24ed.png)

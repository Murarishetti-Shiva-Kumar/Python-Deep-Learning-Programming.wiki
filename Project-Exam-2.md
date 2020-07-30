### Team 3:

Name | Class ID | Email
|---|---|---|
Jagruthi Bobbala | 06 | jbz5t@mail.umkc.edu 
Lavanya Gadde | 12 | lavanya.gadde@mail.umkc.edu
Sravani Garikapati | 13 | sg324@mail.umkc.edu 
Shiva Kumar Murarishetti | 31 | smpf4@mail.umkc.edu
### 1. Implement text classification on the review’s sentiment [dataset](https://umkc.app.box.com/s/nfaji3a8c86yfy5f4f9pzidmurvj82dz) using CNN model.
*  Imported the test.tsv, train.tsv dataset from above link using pandas library
*  Checked for the null values
*  Created Feature matrix and target Matrix
*  Removed the punctuation marks, capital letters by using regular expressions
*  Tokenized the data 
*  Applied CNN with the embedding layer
*  Used Label encoder to convert target’s categorical data to numerical data
*  Fitting the model
### a. Include Embedding layer in the design of your models and report if that leads to a better performance
![image](https://user-images.githubusercontent.com/60225428/88887739-9b919b80-d202-11ea-9f3e-9a8879a3326e.png)
![image](https://user-images.githubusercontent.com/60225428/88887818-c4b22c00-d202-11ea-9926-22a8f1a041bf.png)
* Predicted the model
![image](https://user-images.githubusercontent.com/60225428/88887925-ee6b5300-d202-11ea-97bf-2d5a2cb52992.png)
### b. Plot loss of the model and report if you see any overfitting problem
![image](https://user-images.githubusercontent.com/60225428/88887965-0642d700-d203-11ea-8427-44d2c83561ce.png)
![image](https://user-images.githubusercontent.com/60225428/88888003-15298980-d203-11ea-99e6-9ed10decf213.png)

**We have found overfitting**
### c. What techniques you can apply to fix overfitting model

**To overcome overfitting we are using early stop method**

![image](https://user-images.githubusercontent.com/60225428/88891254-76a02700-d208-11ea-8305-696f5f1bffc9.png)
![image](https://user-images.githubusercontent.com/60225428/88891344-a5b69880-d208-11ea-8c7a-72d4ae5387de.png)
![image](https://user-images.githubusercontent.com/60225428/88891314-95062280-d208-11ea-8189-cd994b9f1bb8.png)
![image](https://user-images.githubusercontent.com/60225428/88891386-b8c96880-d208-11ea-89fc-4e48e1117335.png)
![image](https://user-images.githubusercontent.com/60225428/88891849-79e7e280-d209-11ea-8c9d-ed308784859e.png)
![image](https://user-images.githubusercontent.com/60225428/88891889-8cfab280-d209-11ea-91f9-8aa80b665985.png)

### 2.	Implement text classification on the 20news_group [dataset](https://umkc.app.box.com/s/qhtpjz7hdb8vdzmwscp7alvs6ilt0zf2) using LSTM model.
* fetched 2 categories from 20news_group_data Dataset 
* Created Feature matrix and target Matrix
![image](https://user-images.githubusercontent.com/60225428/88896652-c33b3080-d20f-11ea-83de-c42a8131091d.png)

* Tokenization of the data 
* Used Label encoder to convert target’s categorical data to numerical data
* Split the data into train and test datasets

![image](https://user-images.githubusercontent.com/60225428/88896811-fda4cd80-d20f-11ea-9271-e8755305eb74.png)
### a. Include Embedding layer in the design of your models and report if that leads to a better performance
![image](https://user-images.githubusercontent.com/60225428/88898225-08f8f880-d212-11ea-855e-3af68df052df.png)
### b. Plot loss of the model and report if you see any overfitting problem
![image](https://user-images.githubusercontent.com/60225428/88898288-1c0bc880-d212-11ea-9d69-6109c09ff43c.png)
![image](https://user-images.githubusercontent.com/60225428/88898337-2f1e9880-d212-11ea-9282-30942d46147a.png)

**We have seen the over fitting, to overcome overfitting we are using early stop method**

![image](https://user-images.githubusercontent.com/60225428/88937095-46c54380-d249-11ea-9e8d-92911ce24c9c.png)
![image](https://user-images.githubusercontent.com/60225428/88937126-55abf600-d249-11ea-8359-f1f9cb0b6e7f.png)
![image](https://user-images.githubusercontent.com/60225428/88937194-6eb4a700-d249-11ea-8a72-aac8b818d9f8.png)


### 3.	Implement image classification with CNN model, using one of the below datasets: 
[10 monkey species](https://www.kaggle.com/slothkong/10-monkey-species)

[natural images](https://www.kaggle.com/prasunroy/natural-images)

* Uploaded datasets to drive and mounted to google colab.
* Assigned train and test directories
* Determined the label info
![image](https://user-images.githubusercontent.com/60225428/88892400-4fe2f000-d20a-11ea-8662-ee3ae1c86fee.png)
![image](https://user-images.githubusercontent.com/60225428/88892438-625d2980-d20a-11ea-8f3a-4bb5793ca9e3.png)

* Checking the image in directory

![image](https://user-images.githubusercontent.com/60225428/88892560-96d0e580-d20a-11ea-8a25-b3e253729526.png)
### a. Report your classification result with and without doing scaling

* With Scaling

![image](https://user-images.githubusercontent.com/60225428/88892749-ef07e780-d20a-11ea-8b46-de5eefec32f2.png)
![image](https://user-images.githubusercontent.com/60225428/88892828-0e067980-d20b-11ea-8222-5d433eab5323.png)
![image](https://user-images.githubusercontent.com/60225428/88892909-30989280-d20b-11ea-8fe6-cd83cca8cb92.png)
![image](https://user-images.githubusercontent.com/60225428/88892975-48701680-d20b-11ea-8086-5186c1380871.png)

* Without Scaling

![image](https://user-images.githubusercontent.com/60225428/88893057-66d61200-d20b-11ea-8f99-06a3f9f9e84b.png)
![image](https://user-images.githubusercontent.com/60225428/88893107-79504b80-d20b-11ea-98c5-4a915698be59.png)
![image](https://user-images.githubusercontent.com/60225428/88893264-b6b4d900-d20b-11ea-9de2-ab5353063763.png)
![image](https://user-images.githubusercontent.com/60225428/88893302-c46a5e80-d20b-11ea-866a-4cc582c8fea2.png)

### b. Save the model and then predict on one of the test data. Report the prediction and check if it has been predicted correctly or not
![image](https://user-images.githubusercontent.com/60225428/88893217-a43a9f80-d20b-11ea-9656-cb84618b5452.png)
![image](https://user-images.githubusercontent.com/60225428/88893144-8cfbb200-d20b-11ea-96cd-405be096413c.png)
![image](https://user-images.githubusercontent.com/60225428/88893377-dd730f80-d20b-11ea-830a-1ce19f4826fb.png)
### 4. The purpose of this question is to learn about text generation. Use New York Times Comments and Headlines to train a text generation language model which can be used to generate News Headlines
* Necessary packages are imported and required data is loaded.
* Loaded the dataset

![image](https://user-images.githubusercontent.com/60225428/88893809-8588d880-d20c-11ea-8fb9-2910bf76d752.png)

* Dataset cleaning

![image](https://user-images.githubusercontent.com/60225428/88893853-96394e80-d20c-11ea-8cbd-f7c1842176c9.png)

* Generating sequence of n_gram tokens 

![image](https://user-images.githubusercontent.com/60225428/88893952-bff27580-d20c-11ea-964b-2b12792bdf9f.png)

* Padding the Sequences and obtain Variables : Predictors and Target

![image](https://user-images.githubusercontent.com/60225428/88894019-db5d8080-d20c-11ea-8750-c33167a29441.png)

* LSTMs for Text Generation

![image](https://user-images.githubusercontent.com/60225428/88894104-ffb95d00-d20c-11ea-9d1d-d4a7ee6110f9.png)
![image](https://user-images.githubusercontent.com/60225428/88894152-12cc2d00-d20d-11ea-9f26-b93e0e9bb1a4.png)

### a. Pass a sample headline or word to the model and predict the generated headline
![image](https://user-images.githubusercontent.com/60225428/88894217-26779380-d20d-11ea-9502-b9d31611861f.png)

### 5. Apply Autoencoder on the Cifar_10 dataset and then pass the result of Autoencoder to CNN or LSTM or three layers model to classify data
* Loaded dataset into x_train, y_train,x_test,y_test
* Reshaped the dataframes
* Used Onehot encoder to convert target’s categorical data to numerical data
![image](https://user-images.githubusercontent.com/60225428/88894811-2035e700-d20e-11ea-8983-9083170e4569.png)
![image](https://user-images.githubusercontent.com/60225428/88895453-67bc7300-d20e-11ea-9b15-583ce3b82d41.png)
![image](https://user-images.githubusercontent.com/60225428/88895742-7efb6080-d20e-11ea-92ee-4fb9af1742ec.png)
![image](https://user-images.githubusercontent.com/60225428/88895785-8cb0e600-d20e-11ea-9ee5-8e925d3eda59.png)
![image](https://user-images.githubusercontent.com/60225428/88895810-963a4e00-d20e-11ea-9822-09f9c36bdff7.png)
![image](https://user-images.githubusercontent.com/60225428/88895852-a2bea680-d20e-11ea-88d8-8f43e3f017ef.png)
![image](https://user-images.githubusercontent.com/60225428/88895879-ae11d200-d20e-11ea-8f6c-956c209036be.png)
![image](https://user-images.githubusercontent.com/60225428/88895922-c08c0b80-d20e-11ea-9222-54b97fe6248c.png)
![image](https://user-images.githubusercontent.com/60225428/88896016-de597080-d20e-11ea-943e-0b1602f8eec3.png)
### a. Repeat the same thing with PCA (apply PCA on the dataset and then pass the result to CNN or LSTM or three layers model)
![image](https://user-images.githubusercontent.com/60225428/88896090-f7622180-d20e-11ea-9d5b-e03be484fa3a.png)
![image](https://user-images.githubusercontent.com/60225428/88896155-0d6fe200-d20f-11ea-9a42-437a323991e4.png)
![image](https://user-images.githubusercontent.com/60225428/88896211-237da280-d20f-11ea-9fb7-32bec5ef4285.png)
### b. Compare the result of both approach
![image](https://user-images.githubusercontent.com/60225428/88896247-37290900-d20f-11ea-9c6e-37f01c144cdb.png)

# DeepLearning Lesson4: Image Classification with CNN
![image](https://user-images.githubusercontent.com/60225428/87746935-7ab75800-c7b7-11ea-943d-ba838ad61240.png)
![image](https://user-images.githubusercontent.com/60225428/87747349-b0107580-c7b8-11ea-84a6-5bbbe233a580.png)
### 1. Follow the instruction below and then report how the performance changed.(apply all at once)
•Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

•Dropout layer at 20%.

•Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

•Max Pool layer with size 2×2.

•Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

•Dropout layer at 20%.

•Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

•Max Pool layer with size 2×2.

•Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.

•Dropout layer at 20%.

•Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.

•Max Pool layer with size 2×2.

•Flatten layer.

•Dropout layer at 20%.

•Fully connected layer with 1024 units and a rectifier activation function.

•Dropout layer at 20%.

•Fully connected layer with 512 units and a rectifier activation function.

•Dropout layer at 20%.

•Fully connected output layer with 10 units and a Softmax activation function
![image](https://user-images.githubusercontent.com/60225428/87746995-a2a6bb80-c7b7-11ea-8992-983def65d0b2.png)
![image](https://user-images.githubusercontent.com/60225428/87747033-c23de400-c7b7-11ea-9549-7b9fc5138626.png)
![image](https://user-images.githubusercontent.com/60225428/87747065-d550b400-c7b7-11ea-9e7a-45619bef513b.png)
### Did the performance change?
![image](https://user-images.githubusercontent.com/60225428/87747161-19dc4f80-c7b8-11ea-8119-906caab79b33.png)
### 2. predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not
![image](https://user-images.githubusercontent.com/60225428/87747196-34162d80-c7b8-11ea-9517-21b1ecff3cb4.png)
### 3. Visualize Loss and Accuracy using the history object
![image](https://user-images.githubusercontent.com/60225428/87747223-485a2a80-c7b8-11ea-9493-ef13e144ea43.png)
### Bonus Question
### Program the question 2 using the saved model (.h5 model)
![image](https://user-images.githubusercontent.com/60225428/87747307-86574e80-c7b8-11ea-8d6c-6c781febe1df.png)
![image](https://user-images.githubusercontent.com/60225428/87747289-78093280-c7b8-11ea-858d-b571dc0b0602.png)
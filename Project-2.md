#  PYTHON PROJECT 2
## TEAM – 5

## INTRODUCTION:
* Python group project with the below team:
### Bindu Gadiparthi -49
###  Harinireddy Anumandla -03
###  Aishwarya -35
###  Sai Prasad Raju -07
### koushik reddy sama -42


## First Program:
# Code:
* Importing the required libraries:

![](https://user-images.githubusercontent.com/66789332/88884125-7fd6c700-d1fb-11ea-973a-9088b7c4b171.png)
* Reading the given datasets and printing them.

![](https://user-images.githubusercontent.com/66789332/88884126-7fd6c700-d1fb-11ea-81b5-ee83f33ad8a5.png)
![](https://user-images.githubusercontent.com/66789332/88884127-806f5d80-d1fb-11ea-9cff-aee9ed725201.png)
* Adding the embedded the layer and printing the history object.
![](https://user-images.githubusercontent.com/66789332/88884117-7ea59a00-d1fb-11ea-9053-927592ca57c7.png)
* Reporting the accuracy score and plotting the graphs of accuracy and loss values of the data.
![](https://user-images.githubusercontent.com/66789332/88884120-7f3e3080-d1fb-11ea-9212-393e8ce5893d.png)
![](https://user-images.githubusercontent.com/66789332/88884122-7f3e3080-d1fb-11ea-968b-785e8590ec73.png)
* After plotting the loss there is an increase in the overfitting model. To minimize it I have included learning rate and there is a decrease in the loss.
![](https://user-images.githubusercontent.com/66789332/88884124-7fd6c700-d1fb-11ea-9aac-a9ff2be49b69.png)




2. Implement text classification on the 20news_group dataset using LSTM model.

a. Include Embedding layer in the design of your models and report if that leads to a better performance

b. Plot loss of the model and report if you see any overfitting problem

## Dataset

The dataset consits of the 20news_group which consits of several information about politics,religion and much more. Considering this data set we are implementing Text classification.

## Explanation 

The given dataset 20news_group is splited into data and test sets. Tokenizer was applied to fit on raw text documents. Input_data is obtained by pad_sequences. Then, the model was built with only one LSTM and Dense layer, accuracy and loss plot is plotted.

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Code1.PNG)

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Code2.PNG)

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Output%201.PNG)

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Output%202.PNG)

Without Embedded Layer



![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Code%201-2.PNG)


![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Code%201-3.PNG)
![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Code%204.PNG)

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Code5.PNG)

The accuracy result somehow was very consistent (.85) despite how many epochs there were and the loss value is gradually decreased.



![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Output%201-1.PNG)

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Output1-2.PNG)




Adding Embedded Layer

* After adding the embedding layer, the model reshaping was no longer needed. There were some tradeoffs even then the training time increased significantly, the accuracy result overall had improved (from .85 to greater than .9).

* Despite the performance difference, the value gap between training and testing score was not significant enough to indicate if there was overfitting in the model. Hence, the model performed better with the embedding layer added.

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Code3.PNG)


![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Code%204.PNG)

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Code5.PNG)


![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Output%203.PNG)


![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Q2/Documentation/Output%204.PNG)

## Task 3

The main objective of this task is to implement image classification with the CNN model for the given datasets. We have imported all the required libraries ad natural images dataset. Then we made the count of the total categories in the dataset.

![image](https://user-images.githubusercontent.com/60243183/89111347-c6f2d100-d422-11ea-96fd-8af23b6518ff.png)

Next, we have plotted the dataset.

![image](https://user-images.githubusercontent.com/60243183/89111361-e853bd00-d422-11ea-81e0-ace772872146.png)

Then we have read the data in the sets and converted them into NumPy arrays. Also shuffled the data.

![image](https://user-images.githubusercontent.com/60243183/89111369-015c6e00-d423-11ea-8d59-fd714695c830.png)
 
Now we have encoded the class names and converted the categorical values. Then we split the data into train and test.

![image](https://user-images.githubusercontent.com/60243183/89111376-11744d80-d423-11ea-88eb-ed3b19efbd88.png)
 
Here we have implemented the model.
 
![image](https://user-images.githubusercontent.com/60243183/89111387-22bd5a00-d423-11ea-886e-123ec5cc6160.png)

Next, we have compiled the model.
 
![image](https://user-images.githubusercontent.com/60243183/89111391-2c46c200-d423-11ea-9c88-0039875d0758.png)

Then we have saved the model as image classifier h5 and calculated accuracy.

![image](https://user-images.githubusercontent.com/60243183/89111396-3799ed80-d423-11ea-8311-14ebd9727a55.png)

We have predicted model here

![image](https://user-images.githubusercontent.com/60243183/89111401-500a0800-d423-11ea-871a-4cf0b41154c9.png)

![image](https://user-images.githubusercontent.com/60243183/89111408-631cd800-d423-11ea-80b0-c53b5df73c94.png)
 
Next, we have implemented a model with scaling. 

![image](https://user-images.githubusercontent.com/60243183/89111419-8051a680-d423-11ea-9ef5-2a0cd8856c28.png)

We calculated accuracy and then we made a prediction. Here accuracy increased to 88.
 
![image](https://user-images.githubusercontent.com/60243183/89111426-95c6d080-d423-11ea-9357-4ecd54b42a5b.png)

Predicted image clarity has been increased 
 
![image](https://user-images.githubusercontent.com/60243183/89111450-daeb0280-d423-11ea-985f-ae99e02d8599.png)

In this task, we have observed that the accuracy increased with scaling than without scaling.

### Task 4:

**The purpose  of  this  question  is  to  learn  about  text  generation.  Use New York Times Comments and Headlines to train a text generation language model which can be used to generate News Headlines**

a.Pass a sample headline or word to the model and predict the generated headline

Code Explanation : 

Imported the required libraries

Load the dataset of New York headlines

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Task4/Documentation/Capture2.PNG)

The Dataset is Preprocessed, By performing Text cleaning which includes Removing of punctuation and Lower Casting all the words in the dataset.

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Task4/Documentation/Capture3.PNG)

Next we need to tokenize the data, which can be used to obtain the tokens and their index. So that every text document in the dataset is converted into sequence of tokens.

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Task4/Documentation/Capture4.PNG)

We need to pad the Sequence of Tokens such that all the sequences are in the same size.

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Task4/Documentation/Capture5.PNG)

Create the Sequential Model and Layers are created and The model is trained with data

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Task4/Documentation/Capture6.PNG)

The Function generate_txt is used to predict the next word based on the input words.We have first tokenized the seed text, pad the sequences and pass it into the trained model to get predicted word.

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-2-python/Task4/Documentation/Capture8.PNG)







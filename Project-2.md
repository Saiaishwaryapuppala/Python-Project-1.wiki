#  PYTHON PROJECT 2
## TEAM – 5

## INTRODUCTION:
* Python group project with the below team:
### Bindu Gadiparthi -49
###  Harinireddy Anumandla -03
###  Aishwarya -35
### koushik reddy sama -42
###  Sai Prasad Raju -07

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








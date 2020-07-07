

# PROJECT 1 
# TEAM – 5

## INTRODUCTION:

### Python group project with the below team:
* Bindu Gadiparthi -49
* Harinireddy Anumandla -03
* Rajeshwari Sai Aishwarya Pupppala -35
* koushik Reddy Sama -42
* Sai Prasad Raju -07
## Objective:
The target of this undertaking is to actualize the distinctive grouping models on the given datasets and picture the outcomes.
## Approaches/Methods:
Both directed and solo strategies are associated with the methodologies of the project.
## Workflow:
In this project, we will examine the dataset which contains 492 fakes out of 284,807 exchanges. Our target of this undertaking is to fit the dataset into any of our AI models (Random Forest classifiers, Logistic Regression, Decision Tree , and Naive Baye) so as to anticipate correctly while managing the exceptionally uneven dataset. 
Our subsequent stage is to manage the lopsided issue. We will utilize the over-inspecting strategy (SMOTE) to resample the dataset to make the quantities of cheats and typical exchanges even. 
The last advance is to think about the AI techniques and we found that Logistic Regression restored the most elevated AUC score.
## TASK 1:
### CODE:
* Input code:
Imported all the libraries and loaded the dataset using pandas. Considering a fraction of data to reduce computational time we reshaped the dataset and plotted it and the number of fraud and non fraud transactions are printed. Using correlation matrix plotted the heatmap and then we found the accuracy and the classifaction report is printed.
![](https://user-images.githubusercontent.com/66789332/86803592-bf1a5980-c03b-11ea-99f0-5aa63aafcf9a.png)
* Output:
![](https://user-images.githubusercontent.com/66789332/86803596-bfb2f000-c03b-11ea-9bb0-8536bb5e31a6.png)
## Visualising the number of transactions for each class.
![](https://user-images.githubusercontent.com/66789332/86803600-c04b8680-c03b-11ea-8e51-c6c3cbc2d467.png)
* The unbalanced would influence the precision of ordering the minor gathering since there was almost no information in the minor gathering. Thus, we chose to manage the unbalanced information by resampling the informational collection. The way toward taking care of unbalanced information included arbitrarily dropping out various occasions in the significant gathering and randomizing the two gatherings together to get another informational collection to prepare with. The outcome turned out with very positive scores.
![](https://user-images.githubusercontent.com/66789332/86803598-bfb2f000-c03b-11ea-89cf-82afa436b040.png)

## Task 2

#  Applying K-means  and clustering on the data set

### Data Set

**Description:**

 The data consists of information such as Customer ID , Annual Income, Spending score and gender. Considering these constraints we are applying 
 clustering mainly on Annual Income and spending score.

### Workflow:
At first we are clearing the data set removing all the nulls if present. Then focus on the data we require and elbow method to calculate the number of clusters is obtained using required constraints. The data is trained and  5 clusters are shown and  plotted and silhouette score is calculated.


### Objective

* The elbow method shows the change in the slope was obtained from 5 clusters
* The  silhouette score of about 0.40 and the data did not need to be cleaned up after checking. A silhouette score of 0.40 indicates that the individual clusters are not too near or dense as a score of 1 would be interpreted as dense clusters and 0 would be too spcacious so the ideal value would be 0.5 for clustering.

* The clustering results shows that the data was split well between 5 clustered groups. We have clustered the data set accordingly and displayed.

## Code

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-1-python/Q-2-Aishwarya/Documentation/Code%201.PNG)

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-1-python/Q-2-Aishwarya/Documentation/Code%202.PNG)

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-1-python/Q-2-Aishwarya/Documentation/Code%203.PNG)

## Output

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-1-python/Q-2-Aishwarya/Documentation/Output%201.PNG)

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-1-python/Q-2-Aishwarya/Documentation/Output%202.PNG)

![](https://github.com/Saiaishwaryapuppala/Python-Project-1/blob/master/Module-1-python/Q-2-Aishwarya/Documentation/Output3.jpeg)


## Task 3

Predicted the Temperature values using the remaining features like Humidity, Apparent Temperature, we have implemented the Linear Regression model to predict Temperature

Here first we have imported all the required libraries and explored the data, next we have checked null values and replaced null values with rain.

![image](https://user-images.githubusercontent.com/60243183/86754456-e6a6fd00-c00e-11ea-9dc7-cebd2459655c.png)

Next dropped the Summary, Daily Summary, Formatted Date, and Loud cover from the data(which are less relevant).

![image](https://user-images.githubusercontent.com/60243183/86754706-181fc880-c00f-11ea-9e5a-881a9e7f43a1.png)

### Building a Linear Regression Model

![image](https://user-images.githubusercontent.com/60243183/86754910-3d143b80-c00f-11ea-90b7-77cdf50c8cd0.png)

### Model Implementation

![image](https://user-images.githubusercontent.com/60243183/86755029-52896580-c00f-11ea-8138-6f360021a96e.png)

![image](https://user-images.githubusercontent.com/60243183/86755107-62a14500-c00f-11ea-84dc-15245bf85eb1.png)

### Output:

![image](https://user-images.githubusercontent.com/60243183/86755222-78af0580-c00f-11ea-80c9-ff109a9195ff.png)

![image](https://user-images.githubusercontent.com/60243183/86755289-86648b00-c00f-11ea-9bcb-a1f763f8feea.png)

![image](https://user-images.githubusercontent.com/60243183/86755376-99775b00-c00f-11ea-9b22-e64ed10d1dcb.png)

![image](https://user-images.githubusercontent.com/60243183/86755431-a3995980-c00f-11ea-928a-8a82a74b5391.png)

![image](https://user-images.githubusercontent.com/60243183/86755702-d4798e80-c00f-11ea-94da-f28088be7f95.png)


## Task 4
The objective of the fourth task is to clean the given dataset and evaluate the model by applying the different techniques TFIDF, Count_Vectorizer and then evaluate the best algorithm by analyzing the results

Code Explanation : 
Imported the required libraries
Imported the given spam.csv and encoded it and then dropped the unnecessary columns
And then described the data as shown in the below screen capture

![image](https://user-images.githubusercontent.com/60243183/86801758-613d4000-c042-11ea-8a17-3bfc08c95cee.png)

Initialize the count vectorizer and fit the data 
And then get into a variable word_count_vector

![image](https://user-images.githubusercontent.com/60243183/86801849-71551f80-c042-11ea-8f98-cb82e956ae19.png)

Using TfidTransformer algorithm got the most frequently used words in the document
Idf_weights gives the least value for the most frequently used word

![image](https://user-images.githubusercontent.com/60243183/86801908-7e720e80-c042-11ea-8f72-6668ff47e00b.png)

Transform spam_data.Text into count_vector
Declared a variable ‘h’ to loop through the document  to get the frequency of most important words
Sort the values by tfidf 
Restricted loop to 3 iterations as there are a lot of rows in the document

![image](https://user-images.githubusercontent.com/60243183/86802059-a3668180-c042-11ea-8f45-2c44c920a92b.png)

Finally trained and tested the data
Split the data by Text and Class
Applied three algorithms CountVectorizer, TfidTransformer, MultinomialNB
Fit the data into the model
Predict the data bypassing x_test
Print the classification of the document
Printed the precision values of class and Text

![image](https://user-images.githubusercontent.com/60243183/86802167-ba0cd880-c042-11ea-95da-6275a66feb42.png)

After analyzing the results CountVector gives better results compared to TFIDF vectorizer
MultinomialNB performed best.


## Task 5

Here we are using the ‘Telco-Customer-Churn.csv file for the problem in classification including dual numeric and non-numeric features and we are performing exploratory analysis with 3 classifier algorithms and analyzing the best classifier.
Now we are importing all the necessary packages required.

![image](https://user-images.githubusercontent.com/60243183/86802402-ffc9a100-c042-11ea-806a-8c1640e6ae49.png)

Now we are loading the dataset and printing all the necessary data in a stable manner.

![image](https://user-images.githubusercontent.com/60243183/86802483-11ab4400-c043-11ea-987c-33581e36d816.png)

We are defining the shape constraint and all the printing all the types of data.

![image](https://user-images.githubusercontent.com/60243183/86802570-27206e00-c043-11ea-8431-b9951d146bc5.png)

We are printing all the sum values which are null.

![image](https://user-images.githubusercontent.com/60243183/86802654-3acbd480-c043-11ea-9574-8380b720e580.png)

Now we print the data which is assigned as an object.

![image](https://user-images.githubusercontent.com/60243183/86802715-49b28700-c043-11ea-9673-540c86e2cd5e.png)

Here we are printing the column values count with value and its total percentage.

![image](https://user-images.githubusercontent.com/60243183/86802794-5d5ded80-c043-11ea-85a0-af85393694b5.png)

We are assigning the true value to the dataset.



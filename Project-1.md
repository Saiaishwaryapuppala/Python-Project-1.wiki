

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





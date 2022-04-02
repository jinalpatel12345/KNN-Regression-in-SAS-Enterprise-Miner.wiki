Welcome to the KNN-Regression-in-SAS-Enterprise-Miner wiki!

File used: Boston.csv

Diagram: 

![image](https://user-images.githubusercontent.com/50104405/161368469-33c697e6-92e9-4251-bc5c-b94f70fd0270.png)


**File Import**

Input Variables: 

![image](https://user-images.githubusercontent.com/50104405/161367991-ab49055f-2282-4adc-9c58-285b511cdd51.png)


Target variable is Medv

**Data Partition**

![image](https://user-images.githubusercontent.com/50104405/161368046-6a78ddc5-ba86-4852-8386-4687923a5329.png)


**MBR Node**

![image](https://user-images.githubusercontent.com/50104405/161368172-3a7486cc-a04c-4c29-9746-3a89e24f68c7.png)

Memory-Based Reasoning node is a modeling tool that uses a k-nearest neighbor algorithm to categorize or predict observations.
Buckets property is used if you are using the RD-Tree method and you want to specify the maximum number of buckets that you want to allow a leaf node to grow. The Number of Buckets property is not relevant for the Scan method.
The Scan method retrieves a nearest neighbor by scanning naively through every observation in the data set and calculating its distance to a probe observation.

Take away:

* The Score Distribution chart plots the proportions of events (by default), non events, and other values on the vertical axis. The values on the horizontal axis represent the model score of a bin.

![image](https://user-images.githubusercontent.com/50104405/161368332-ebefe886-84d7-4e2b-a377-a115daa43cfb.png)


* The Score rankings overlay plot displays both train and validate statistics on the same axis.

![image](https://user-images.githubusercontent.com/50104405/161368341-c6c76791-332e-4e8c-879e-72fc39b2872e.png)


* Fit Statistics table displays statistics for the training, validation and test data sets.

![image](https://user-images.githubusercontent.com/50104405/161368354-c0c0f394-b72c-40e0-85c6-06fb8abd8453.png)

* You can choose a different value of neighbors and run the model again.
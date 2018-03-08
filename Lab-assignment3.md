# Author
By Huzaifa Hussain
# Objective
1) Created a classification algorithm of Logistic Regression and made prediction model by Linear Discriminant analysis 
2) Implemented  Support Vector Machine Classification using Scikit Learn and splitted the data into Testing and Training part then applied Kernels & noted down the accuracy change
3) Appplied Lemmatization on the words of Input file & calculated the biagram frequency
4) Accuracy has been varied by changing the value of K
# Features
Here we have used one of the Regression Techniques i.e. Logistic Regression
Support Vector Machine Classification Uses Linear and RBF Kernel 
Numpy has randint which has low, high, size(int or tuple of ints) and dtype (int64)
Matlab plot and Discriminant analysis has also been used
# Configuration
Pycharm 3.6 with mentioned classes installed
# Input/Output Screenshots
## Task 1
Logistic Regression Model : 
![](https://github.com/HuzaifaHussain/CS5590PythonDeepLearning2018/blob/master/Python%20Assignment3/Documentations/1s.PNG)
## Task 2
Support vector machine classification:
![](https://github.com/HuzaifaHussain/CS5590PythonDeepLearning2018/blob/master/Python%20Assignment3/Documentations/2s.PNG)
## Task 3
Support Lemmetization : 
the rough.txt paragraph is as follows :
Goodwill is the nation’s largest workforce development nonprofit, helping millions of Americans expand their digital skills
and career opportunities. Google.org is putting $10M and 1,000 Google volunteers behind Goodwill to enable 1.2M opportunity youth,
 formerly incarcerated and displaced workers, and veterans to access digital skills and career opportunities in all 156 Goodwills
 across the country over the next 3 years.
![](https://github.com/HuzaifaHussain/CS5590PythonDeepLearning2018/blob/master/Python%20Assignment3/Documentations/3s.PNG)
# Implementation
## Task 1
Created a classification algorithm of Logistic Regression and made prediction model by Linear Discriminant analysis : 
![](https://github.com/HuzaifaHussain/CS5590PythonDeepLearning2018/blob/master/Python%20Assignment3/Documentations/1.PNG)
## Task 2
 Implemented  Support Vector Machine Classification using Scikit Learn and splitted the data into Testing and Training part then applied Kernels & noted down the accuracy change: 
![](https://github.com/HuzaifaHussain/CS5590PythonDeepLearning2018/blob/master/Python%20Assignment3/Documentations/2.PNG)
## Task 3
 Appplied Lemmatization on the words of Input file & calculated the biagram frequency:
![](https://github.com/HuzaifaHussain/CS5590PythonDeepLearning2018/blob/master/Python%20Assignment3/Documentations/3.PNG)
## Task 4
Accuracy change is studied by changing the value of K:
We can also explain this by using program of kNeighboursClassifier by importing from sklearn and making Iris datasets of smaller and bigger values  but the theoretical explanation can be given by:  
                         As we know the value of K can be varied from smaller to bigger integers, let’s assume there is a boundary of decision and it’s shape is controlled by ‘k’, when we enter the very small value of k suppose 1, we are inturn making the prediction region less and blinding the classifier but it works perfectly fine for better variance of the boundary and low bias. Now when we enter the large value of k as 50, the accuracy decreases because accuracy is inversely proportional to the value of k.
# Deployment
All the program codes written in Pycharm 3.6 and made Source code & documentation folders and uploaded  to the Github Account
# Limitation
Felt a bit of difficulty in Lemmetization program as we’ve been introduced to new concept of nltk
Numpy module has miscellaneous functions to use. 
# References
https://scipy.org/

https://python.org/

https://www.codecademy.com

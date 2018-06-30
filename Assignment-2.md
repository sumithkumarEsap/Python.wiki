1)

Comparing Logistic Regression (LR) and Linear Discriminant Analysis(LDA):
LR Is based on maximum likelihood estimation, LDA is based on least squares estimation 
In LR groups may have quite different n, groups should have same n in LDA
LR has not so sensitive outliers, LDA is sensitive to outliers
LR is usually preferred because it is more robust and  less exigent, LDA with all the given requirements met, often classifies better 
Another advantage of LDA is that samples without class labels can be used under the model of LDA
If the additional assumption made by LDA is appropriate, LDA tends to estimate the parameters more efficiently by using more information about the data.

![](https://github.com/sumithkumarEsap/Python/blob/master/Source/ASSIGNMENT-2/Documentation/1.png)

The accuracy for the LDA model on the iris data set is 0.98

2)

![](https://github.com/sumithkumarEsap/Python/blob/master/Source/ASSIGNMENT-2/Documentation/2.png)
To increase the accuracy of svm:
We need to find the most optimal C and gamma values, and also the discriminative feature using the F-score
Model with liner kernel and gamma =4,C =1 and for Rbf kernel C=1,gamm=1.0 has the highest accuracy
Both linear and RBF works well on this data set 
The linear kernel works fine if dataset is linearly separable, which iris data set is and RBF can be used where dataset in linearly inseparable 
I would prefer linear model because, linear svm is a parametric model, an RBF kernel SVM isn't, and the complexity of the RBF grows with the size of the training set increases.


3)

![](https://github.com/sumithkumarEsap/Python/blob/master/Source/ASSIGNMENT-2/Documentation/3-1.png)
![](https://github.com/sumithkumarEsap/Python/blob/master/Source/ASSIGNMENT-2/Documentation/3-2.png)
![](https://github.com/sumithkumarEsap/Python/blob/master/Source/ASSIGNMENT-2/Documentation/3-3.png)

![](https://github.com/sumithkumarEsap/Python/blob/master/Source/ASSIGNMENT-2/Documentation/3-OUT.png)

4)
The k-NN is a non-parametric method used for classification. An object is classified by a majority vote of its neighbors, with the object being assigned to the class most common among its k nearest neighbors (k is a positive integer, typically small). If k = 1, then the object is simply assigned to the class of that single nearest neighbor
As the value of k increases the the model will fit better into our training data by including all the possible regions, 
On way to estimate the best value for k is to start with k=1 and the increment it gradually to fit the data set (70% approx.) so that we can include major part of the data set as it covers most of the samples 
As k=1 it may not include all the samples form the data set and when k=50 it may cover most of the samples form the data set, there by calculating the results more accurately.
hoice of k will be very crucial for smaller values of k there will be higher influence of noise on result and for large value of k (k=50)
it will have the best fit on the dataset
finalyy, to find the best value of k is k=n^(1/2) , where n is number of samples in training data set

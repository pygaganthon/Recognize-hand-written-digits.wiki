# **Recognize hand written digits**
## Introduction: 
This is my first upload to github. I have been learning to implement Machine Learning Algorithms through Prof Andrew ng's course on Coursera. The assignment is divided into two parts. The first part is through applying logistic regression concepts to one-vs-all Multi Class Classification. The second part is by using Feedforward propagation algorithm using parameters(theta1 , theta2) that are already trained.

## Implementing Logistic regression for multi class classification:
**_ex2data1.mat_** contains X(5000by400) and y(5000by1) matrix. X contains 5000 training examples wherein each training example is represented in a row contating 400 floating values(Intensity of 20*20 pixels that form a digit). Each row correspond to a single handwritten digit. y contains labels for training set(from 1 to 10).
Data of X and y is loaded into **_ex3.m_** which calls several functions when it runs. Initially, it picksup random 100 rows from X and calls **_displayData.m_** which displays 100 handwritten numbers in 10by10 grid. 
**_ex2data1.mat_** calls **_oneVsAll.m_**.  **_oneVsAll.m_** takes X,y,num_labels(1 to 10),lambda(for reguarization) and returns all_theta(10by401). **_lrCostFunction.m _** returns rows of all_theta matrix in all the 10 iterations(for every label) and also the gradient. 
**_oneVsAll.m_** clearly explains how logistic regression model from **_lrCostFunction.m _** is used to find parameters for all 10 possible labels (1 to 10 depicted by y) which forms all_theta an matrix which will further help in finding the maximum probability of mapping X*all_theta' with y . A mean of our results will predict accuracy of our algorithm. **_predictOneVsAll.m _**will give a 5000by1 vector that holds the value of a label(1 to 10) predicted according to our classifier(calculated in _predictOneVsAll.m_ using all_theta). Accuracy comes out to be approx 95.1%.


## Implementing feed forward propagation(3 layer)
**_ex3weights.mat_** feeds initially trained data of theta1 and theta2 in **_ex3_nn.m_**. Again, a set of 100 handwritten digits is displayed using **_displayData.m_**. Data from **_ex3data1.mat_** will again be used here. **_ex3_nn.m_** calls 
**_predict.m_**  using (theta1, theta2 and X)which calculates activation for succeeding hidden layers and then the output which is a 5000by10 matrix. max function puts index of the row containing maximum value (of classifier(5000by10) which is the probability) in p vector(5000by1). COmparing p vector with y , we can get accuracy of our prediction that comes out to be 97.52%. A very interesting code runs at the end in **_ex3_nn.m_** which picks up random rws of X and predicts their value using **_predict_**. 





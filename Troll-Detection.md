## DATASET
In order to detect the troll reviews , the dataset “Tweets Dataset for Detection of Cyber-Trolls” is used from https://www.kaggle.com/datasets/dataturks/dataset-for-detection-of-cybertrolls. The dataset has 20001 items of which 20001 items have been manually labeled. The labels are divided into the following 2 categories: 1 (Cyber-Aggressive) 0 (Non-Cyber-Aggressive). 

## MODELS
Four different binary classification models were taken into consideration:
1.	Logistic Regression Model: Logistic Regression is used for binary classification problems. It models the probability that an instance belongs to a particular class. 

2.	Naive Bayes Model: Naive Bayes is based on Bayes' theorem and assumes that features are conditionally independent given the class label. Despite its "naive" assumption, it often performs well, especially in text classification tasks. It's efficient and particularly useful when dealing with high-dimensional data.

3.	Decision Tree Model: Decision trees recursively split the dataset into subsets based on the most significant attribute at each node. Each split is determined by criteria such as Gini impurity or information gain. The final nodes, called leaves, represent the predicted class labels. 

4.	Linear SVC: Linear SVC is a type of Support Vector Machine (SVM) used for binary classification. It works by finding the hyperplane that best separates the classes in feature space. The "linear" part indicates that the decision boundary is a linear function. SVMs aim to maximize the margin between classes, making them robust to outliers.

## DATA PREPARATION
Firstly, the data is split into train and test data, %70 and %30 respectively. The training data was transformed into a count matrix using a CountVectorizer and then transformed to a normalized tf-idf representation using a TfidfTransformer. The CountVectorizer converts a collection of text documents to a matrix of token counts, whereas the TfidfTransformer is needed to scale down the impact of tokens that occur very frequently.
 
## MODEL COMPARISON
First, all the models with their default settings were trained with the train data and the accuracy scores were obtained using the test data.

### Logistics Model Accuracy Score: %75.15

<img width="271" alt="Screenshot 2023-12-21 at 15 20 06" src="https://github.com/talyav6/OpineLocale/assets/98279863/2feec3ab-2ba2-447a-b551-a05a27d88a7d">

### Naive Bayes Model Accuracy Score: %76.77

<img width="303" alt="Screenshot 2023-12-21 at 15 21 33" src="https://github.com/talyav6/OpineLocale/assets/98279863/7b7f0a9a-54fd-4666-baed-6818b61db1f2">

### Decision Tree Model Accuracy Score: %84.90

<img width="297" alt="Screenshot 2023-12-21 at 15 22 47" src="https://github.com/talyav6/OpineLocale/assets/98279863/7d93bf1d-f889-48b1-b584-ab2af5fae59f">

### Linear SVC Model Accuracy Score: % 83.51

<img width="313" alt="Screenshot 2023-12-21 at 15 23 16" src="https://github.com/talyav6/OpineLocale/assets/98279863/066c5b5c-861d-4136-a3a9-781e7535b849">


As can be seen from the above results, the best model that gave us the best accuracy score was the Decision Tree with a score of %84.90.
 

## MODEL TUNING
Since the original models were run with the default settings, tuning for these models must be inspected whether there would a better result obtained or not. To achieve this task, the parameters were analyzed for each model and a combination of these parameter values were inspected by GridSearchCV technique. Below are the results:
For Logistic Regression, 4 different algorithms were used in the optimization problem ('newton-cg', 'lbfgs', 'liblinear', 'sag', 'saga') and 5 different tolerance values for stopping criteria were used (0.0001, 0.001, 0.01, 0.1, 1). The best score obtained was %77.05 with the best parameters: {'solver': 'saga', 'tol': 0.1}
For Naive Bayes, 20 different alpha values were tested starting from 0 up to 1 and the best score obtained was %78.26 with the best parameters: {'alpha': 0.0}
For Decision Tree model, "gini", "entropy", "log_loss" were used as the criterion and "best", "random" values were used for the splitter. The best accuracy score achieved was %83.43 and the best parameters were {'criterion': 'log_loss', 'splitter': 'random'}
For the Linear Svc model penalty parameters were tested for the values ["l1", "l2"] and the "loss"  parameter were tested for "hinge” and  "squared_hinge" values. The best accuracy score was achieved at %83.51 and the best parameters were {'loss': 'squared_hinge', 'penalty': 'l2'}
 
## RESULTS
As can be seen in the graph below the best accuracy was established by the default settings of the Decision tree model which has an accuracy score of %84.90. since this is a satisfactory score this model is selected to be used in the troll detecting system for the Opine Locale site.
<img width="687" alt="Screenshot 2023-12-21 at 15 24 14" src="https://github.com/talyav6/OpineLocale/assets/98279863/bc2e0c77-be87-4d8b-a8b4-2b614107ca8e">


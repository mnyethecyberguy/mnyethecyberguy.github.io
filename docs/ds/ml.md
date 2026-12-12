---
icon: lucide/brain-circuit
tags:
  - Data Science
  - Python
---

# Machine Learning

Machine Learning (ML) is the process of building a mathematical model based on the available data to make predictions or decisions without being explicitly programmed to do so. We made this distinction in the previous section while comparing Expert Systems with Machine Learning. We program decision rules and known facts in a computer code to build an Expert System, and we train machine learning models to learn the complex relationship between its input and output variables. In this sense, a machine learning model is more like a black-box, to which we plug in some variables and get an output, and we are not concerned about what is going on inside the black-box as long as we know that it provides the correct output. The following figure illustrates the overall process of machine learning.

![Machine Learning Process](../assets/images/ml-process-overview.png)

## Terminology

### Target value/Label

A target variable is a system output variable that we are trying to predict using ML. We usually use the term target value if the predicted output is a continuous variable, such as stock price, failure probability, income, etc. We use the term label if the output is a discrete object, such as a type of shape, accept/reject, color, etc.
We will use Y to denote a target variable.

### Feature

A feature is an important, measurable attribute of an object or concept that helps us define the object. For example, the features of a 2D shape include the number of sides, the number of corners, the aspect ratio, and whether it is symmetric or not. We will use xd to denote the value of a feature d.  If an object has D number of features, and we usually represent these features together as $X=[x_1,x_2,x_3,…,x_D]$, which is called a feature vector (the bold font indicates that a variable is a vector or matrix).

The performance of an ML algorithm highly depends on the selection and representation of features. There could be many different ways to describe an object and encode it on the computer. Identifying which features to use and how to describe them require experience and creativity.

### Case or Data Point

A case or data point is a unique observation or sample of an object that we try to predict. We know all features of a case, but we may have a target value or not. A dataset will have N cases, and we will use Xi to denote the feature vector and yi to denote the true target value of the ith case in the dataset. The prediction of the target value for the ith case is shown as follows:

$$
y^′i=f([x_1i,x_2i,x_3i,…,x_Di])
$$
 

### Model

A model defines the relationship between the features and target values. We usually denote a model using a function notation f as follows

$$
Y^′=f([x_1,x_2,x_3,…,x_D])
$$

Sometimes, we will use vector notation $X=[x_1,x_2,x_3,…,x_D]$ as follows

$$
Y^′=f(X)
$$

which means that for a given feature vector X, model f predicts target Y. Note that apostrophe (‘) indicates that Y′ is a predicted value, not the actual one.

### Error

Error is the difference between the true target value Y and predicted target value Y′ for a given feature vector X. We usually use the squared error as follows:

$$
\text{E} = (Y−Y^′)^2
$$

### Loss

Loss is a measure of how poorly the model predicted a case. A loss of zero means perfect prediction, and a large loss means that the model performs poorly. We usually use Mean Square Error (MSE), which is the average squared prediction error over the whole dataset, to indicate the overall performance of a model. MSE is calculated by summing up all squared errors for individual cases and then dividing it by the number of cases as shown below.

$$
\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - f(x_i))^2
$$

We can also write MSE as follows:

$$
\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2
$$

Python’s `sklearn.metrics` module provides functions to calculate various loss functions. For example, the following code demonstrates how to calculate the mse for the two vectors of true and predicted target values.

```py
from sklearn.metrics import mean_squared_error 
y_true = [3, -0.5, 2, 7] 
y_pred = [2.5, 0.0, 2, 8] 
mean_squared_error(y_true, y_pred)
```

### Training

Training means building a model that can learn the relationships between features and target values. We train a model by changing how the features are related to one another in the model and their coefficients. After making a change, then we make predictions and calculate the MSE. If MSE goes down, we accept the new model and continue making changes in the model until MSE stops improving.

## Machine Learning Techniques

Depending on the problem that we are solving, ML techniques are grouped into three major categories: unsupervised, supervised, and reinforcement learning.

### Unsupervised Learning

In unsupervised learning, we have a dataset of cases without any target values. Usually, unsupervised learning involves assigning cases into groups, or clusters, based on their feature similarity or finding relationships between the features. The objective is to discover hidden relationships and structure within our dataset and understand the associations among the features. Therefore, we usually unsupervised ML for exploratory reasons.

A practical application of unsupervised ML is customer segmentation. Online marketers create various customer personas (e.g., big spenders, low spenders) so that they can use the best marketing channels and messages for these distinct groups of customers. Biologists use unsupervised ML group microorganisms that have similar attributes.

### Supervised Learning

Supervised learning involves predicting the target value or the label for a given feature vector. Hence, we have a dataset of cases with a target value. Supervised learning has more applications than unsupervised learning, we can group applications of supervised learning into categories as Classification and Regression

**Class Prediction (Classification)** problem involves predicting the class label for a given feature vector. In classification problems, we try to make predictions such as:

- Is an incoming email spam or not?
- Is a website malicious or not?
- What is the disease?
- Is this an image of a traffic sign or not?

**Numerical Prediction (Regression)** problems have continuous target variables. We try to make predictions such as:

- What will be the price of stock next year?
- What is the failure probability of a component?
- What is the probability that a customer will buy a product?
- What will be sales for the next three months?

### Reinforcement Learning

We can consider reinforcement learning as an agent that creates its dataset and learns from its actions in an unknown environment. A good example of reinforcement learning is an adaptive game agent. At the beginning of the game, the agent has no idea about what action to take against an opponent (machine or human) at the beginning of the game. Therefore, the agent will pick random actions. For each action, the agent will get either a reward if the action results in a positive outcome or a penalty otherwise. Thereby, the agent learns how to act in given circumstances by adjusting the weights of actions in each state.

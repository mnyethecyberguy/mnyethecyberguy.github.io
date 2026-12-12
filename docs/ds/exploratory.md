---
icon: lucide/chart-column-big
tags:
  - Data Science
  - Python
---

# Exploratory Data Analysis



## Exploratory Analysis with Histograms

A histogram presents how frequently observations of a variable occur in the dataset. When analyzing a dataset, a histogram is often the first plot that we should use to get a sense of the variables in the dataset.

Since a variable may have many values, displaying the number of times that a particular value occurs in the dataset has little use. Instead, we divide the range of the variable into contiguous intervals, called bins, and present the number of cases observed in the bins. For example, instead of providing how many students scored 50, 51, 52, 53,…,100, providing how many students scored in bins [50, 60], [60,70],…,[90,100] is a much more intuitive presentation. We call this presentation a histogram.

### Histogram

Matplotlib’s `hist()` function computes and draws the histogram of array x of shape(n,) using b number of bins.
Let us draw a histogram of the test scores of 100 students.

```py
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
 
#test scores array
x=[79, 53, 90, 64, 64, 48, 60, 82, 65, 58, 55, 66, 71, 60, 62, 68, 70, 53, 49, 66, 67, 75, 60, 43, 57, 60, 53, 58, 60, 68, 59, 58, 68, 66, 63, 66, 64, 77, 56, 60, 68, 59, 45, 58, 49, 59, 71, 68, 62, 56, 83, 71, 77, 71, 58, 47, 80, 77, 73, 81, 75, 63, 77, 59, 28, 61, 64, 64, 73, 71, 62, 55, 62, 73, 41, 65, 49, 57, 66, 74, 60, 63, 78, 58, 58, 74, 68, 72, 51, 77, 64, 86, 47, 79, 65, 50,85, 73, 68, 76]
 
plt.figure()
plt.hist(x, bins=10)
plt.ylabel('Number of Students')
plt.title('Histogram of Scores')
plt.grid(True)
plt.xlim(0, 100)
plt.show()
```

### Getting Bins

Above, we specify bins=10, and the `hist()` function calculates the boundaries of 10 equal-sized bins and plots the number of test scores in each bin. It is possible to get the bin boundaries and the number of scores in each bin from the `hist()` function. The `hist()` function returns a tuple of (frequency in bins, bins, patches). Thereby, we can learn more detailed information about test scores. In the following code, we use the returned the bin boundaries to set the x ticks of the histogram, which allows us to see the lower and upper bound of each bin. The variable n holds the number of test scores in each bin.

```py
plt.figure()
n, bins, patches = plt.hist(x, bins=10)
#boundies of the bins
print(bins)
#number of students in the bins
print(n)
plt.ylabel('Number of Students')
plt.xlabel('Score')
plt.title('Histogram ofTest Scores')
plt.xticks(bins)
plt.grid(True)
plt.show()
```

When a dataset has a large number of cases, displaying the ratio of cases in bins makes much more sense than displaying the number of cases. We handle this by setting parameter density=True. Now the y-axis presents the ratio of the cases in each bin (frequency). See the example below.

```py
plt.figure()
n, bins, patches = plt.hist(x, bins=10, density=True)
#boundies of the bins
print(bins)
#number of students in the bins
print(n)
plt.ylabel('Frequency')
plt.xlabel('Score')
plt.title('Histogram of Test Scores')
plt.xticks(bins)
plt.grid(True)
plt.show()
```

### Cumulative Histogram

Let say a student scored a 75 on this test and would like to know what percent of the scores lower than 75. We can certainly calculate this percentage by adding the frequencies of the bins until the bin that includes score 75. However, there is a better way to answer this question: using a cumulative histogram. To create a cumulative histogram, we set cumulative=True as shown below.

```py
plt.figure()
n, bins, patches = plt.hist(x, bins=10, density=True, cumulative=True)
#boundies of the bins
print(bins)
#number of students in the bins
print(n)
plt.ylabel('Number of Students')
plt.xlabel('Score')
plt.title('Histogram of Test Scores')
plt.xticks(bins)
plt.grid(True)
plt.show()
```

## Histogram in Pandas

Pandas’ `plot.hist()` function can be used to plot the histograms of the dataframe columns. Pandas also allows for plotting multiple histograms on the same figure. For example, we randomly generate test scores of Test 1 and Test 2, create a Pandas dataframe, and then plot their histograms.

```py
#generate 100 random normal numbers with mean=50 and standard dev=10
x=np.random.normal(50,10,size=(100,))
#generate 100 random normal numbers with mean=70 and standard dev=10
y=np.random.normal(70,10,size=(100,))
df=pd.DataFrame({'Test1':x, 'Test2':y})
 
plt.figure()
df.plot.hist()
plt.ylabel('Score')
plt.xlabel('Tests')
plt.title('Boxplot of Test Scores')
plt.show()
```

We can use the hist() to create a histogram subplots of the columns.

```py
plt.figure()
df.hist(color='k', alpha=0.5, bins=10)
plt.show()
```

## Exploratory Analysis with Boxplots

A boxplot is another method for graphically displaying descriptive statistics of a numerical variable. A basic boxplot provides the following descriptive statistics:

- **Median (Q2/50th Percentile):** the middle value of the data values, meaning that 50% of the data values are smaller than and the other 50% larger than the median.
- **First quartile (Q1/25th Percentile):** point such that 25% of data values are smaller than Q1.
- **Third quartile (Q3/75th Percentile):** 75% of the data values are larger than
- **Interquartile range (IQR):** The difference between Q3 and Q1.
- **Maximum:** Q3 + 1.5 (Interquartile range)
- **Minimum:** Q1 -1.5(Interquartile range)
- **Outliers:** Data values that fall outside of the minimum and maximum.

```py
x=[79, 53, 90, 64, 64, 48, 60, 82, 65, 58, 55, 66, 71, 60, 62, 68, 70, 53, 49, 66, 67, 75, 60, 43,
 57, 60, 53, 58, 60, 68, 59, 58, 68, 66, 63, 66, 64, 77, 56, 60, 68, 59, 45, 58, 49, 59, 71, 68,
 62, 56, 83, 71, 77, 71, 58, 47, 80, 77, 73, 81, 75, 63, 77, 59, 28, 61, 64, 64, 73, 71, 62, 55,
 62, 73, 41, 65, 49, 57, 66, 74, 60, 63, 78, 58, 58, 74, 68, 72, 51, 77, 64, 86, 47, 79, 65, 50,
 85, 73, 68, 76]
plt.figure()
plt.boxplot(x)
plt.ylabel('Score')
plt.xlabel('Tests')
plt.title('Boxplot of Test Scores')
plt.show()
```

Let us interpret the boxplot of the test scores. In this dataset, we have one outlier. The score of 28 is well below the minimum level. We should also pay attention to whether the distribution of data values is symmetric around the median indicated by the red line. In our example, the median seems to be at the center of the box with almost equal distances to the Q1 and Q3. Furthermore, the maximum (the upper whisker) and the minimum (the lower whisker) have almost the same length. Therefore, we can argue that the test scores are symmetric around the median.

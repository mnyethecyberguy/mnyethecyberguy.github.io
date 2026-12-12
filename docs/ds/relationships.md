---
icon: lucide/chart-scatter
tags:
  - Data Science
  - Python
---

# Discovering Relationships Between Variables

If two variables X and Y tend to change together in some ways, they may have a relationship. In a linear relationship, variables X and Y tend to change together with a constant rate in the same or opposite directions. If variables X and Y tend to increase and decrease together, we say that they are positively correlated. On the other hand, if we observe that while X is increasing, Y tends to decrease or vice versa, variables X and Y are negatively correlated.

To investigate the relationship between two variables X and Y, we typically use a scatter plot, which displays each value of X against its corresponding value of Y on the Cartesian plane. For example, Matplotlib’s scatter(X,Y) function plots pairs (X[1],Y[1]), (X[2],Y[2]), …, (X[n],Y[n]) of arrays X and Y.

## Matplotlib Scatter Plot

In this section, we will plot and analyze greenhouse gas emissions in the USA from 1970 to 2012 (emissions.csv). Download the following data file and copy it to the directory of your code.

Data File: emissions

In our dataset, we have three variable of interest, Nitrous Dioxide (N2O), Methane, and Carbon Dioxide(CO2) emissions in tons. In addition, the dataset includes the population and gross domestic product (GDP) variables.

In the following code, we create scatter plots for all pairs of three greenhouse gases. Note that we use Pandas dataframe in the scatter function.  Start a new code for the rest of this module.

```py
#import modules 
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
 
df=pd.read_csv('emissions.csv')
print(df.head())
plt.figure()
plt.scatter(x=df['N2O'],y=df['Methane'])
plt.ylabel('Methane (tons)')
plt.xlabel('N2O (tons)')
plt.show()
 
plt.figure()
plt.scatter(x=df['N2O'],y=df['CO2'])
plt.ylabel('CO2 (tons)')
plt.xlabel('N2O (tons)')
plt.show()
 
plt.figure()
plt.scatter(x=df['Methane'],y=df['CO2'])
plt.ylabel('CO2 (tons)')
plt.xlabel('N2O (tons)')
plt.show()
```

## Pandas Scatter Plot

Pandas’s `plot.scatter()` function allows us to create a scatter plot with varying marker point sizes and colors. The following code demonstrates how to create a scatter plot directly from a dataframe. Note that the df is the dataframe that we loaded to the memory.

```py
plt.figure()
df.plot.scatter(x='N2O',y='Methane')
plt.show()
```

We can change the size or color of the marker based on the value of another variable. For example, we can change the marker color based on the year using a colormap.

```py
plt.figure()
df.plot.scatter(x='N2O',y='Methane',c='Year',colormap='viridis')
plt.show()
```

## Scatter Matrix

Sometimes, it is helpful to present the scatter plots of all variable pairs in the same figure. Although we can use subplots to combine all plots in the same figure, Panda’s scatter_matrix() function is a handy tool. The scatter_matrix() function plots all specified in a dataframe against each other one as shown in the following code.

```py
plt.figure()
pd.plotting.scatter_matrix(df[['N2O','Methane','CO2'] ])
plt.figure()
```

The scatter matrix plot reveals that the relationships between CO2 and the other greenhouse gases are complex. For example, CO2 and Methane levels seem to be negatively correlated, but the relationship is not exactly a linear one. As data scientists, we should be always cautious about our results and investigate our data deeper. For example, the lack of relationships among the emissions of greenhouse gases is a lit bit puzzling because common sense expects to observe some correlation. At this point, we should ask (i) whether we are plotting the correct data (ii) whether there are other underlying factors affecting our variables?

First of all, greenhouse emissions are an outcome of human activity. Therefore, plotting emissions per person (per capita is the term used in economics) can be more appropriate. This point is also open to argument. From an environmentalist point of view, plotting emissions per capita is meaningless because the environmental impact depends on the total emissions. On the other hand, emissions per capita might be preferred by politicians who want to make a case that the overall economy is becoming greener.

Let us calculate the emissions per capita by dividing the emissions variables by the US population for each year. We will create new columns in our dataframe called N2OPC, CO2PC, MethanePC (PC stands for per capita). Remember that the division operator is applied row-wise in Pandas (no needs for a for-loop).

```py
df['N2OPC']=df['N2O']/df['Population']
df['CO2PC']=df['CO2']/df['Population']
df['MethanePC']=df['Methane']/df['Population']
 
plt.figure()
pd.plotting.scatter_matrix(df[['N2OPC','MethanePC','CO2PC'] ])
```

Now, we should see positive correlations among the variables more clearly. However, the relationship of CO2PC with the other variables is not exactly linear.

---
icon: lucide/chart-line
tags:
  - Data Science
  - Python
---

# Time Series Plots

In datasets where variables depend on time, we use time-series plots to visualize how the variables change over time. Even if we might not be interested in a time-dependent analysis, examining the behavior of variables over time may reveal some other confounding factors and relationships in our dataset. This is particularly important if we have collected samples at different time points.

## Matplotlib's `plot()` Function

We can use Matplotlib’s plot() function to create a time-series plot by assigning a time or sequential variable to the x-axis. The following is an example of using plot() for a time-series plot.

```py
plt.figure()
plt.plot(df['Year'], df['CO2PC'],c='r', marker='o', linestyle='dashed', linewidth=2, markersize=5)
plt.ylabel('CO2 Emissions Per Capita (tons)')
plt.xlabel('Year')
plt.show()
```

## Pandas Line Plot

Pandas’ line(x,y) function plots time series where x is the column to use for the horizontal axis (time) and y represents the columns be plotted. Note that x-axis could be any sequential variable. Let us plot the CO2 column against the Year column using a line plot.

```py
plt.figure()
df.plot.line(x='Year',y=['CO2'])
plt.ylabel('tons')
plt.show()
```

The plot above shows an increasing trend with some downturns. We will discuss the possible causes of these downturns in the following section. As we discussed before, plotting total CO2 emissions may not be meaningful, and let us add the CO2 emissions per capita variable (CO2PC column) to our plot. Notice that we can plot multiple variables together on the same plot. Such a multi-variable line plot is helpful to observe the trends of multiple variables.

```py
plt.figure()
df.plot.line(x='Year',y=['CO2','CO2PC'])
plt.ylabel('tons per capita')
```

This time, the line plot displays both variables on the same figure, but the resulting figure becomes difficult to read due to differences in the scales of the CO2 and CO2PC variables.

Can we do better? One solution is to use the subplot option to plot different variables on different subplots as shown below.

```py
plt.figure()
df.plot.line(x='Year',y=['CO2','CO2PC'], subplots=True)
plt.ylabel('tons per capita')
plt.show() 
```

The line plot above is more comprehensible. If we insist that the plots CO2 and CO2PC on the same figure, we can use the secondary axis (right axis) for one of the variables by setting the secondary_y argument as shown in the following code.

```py
plt.figure()
ax=df.plot.line(x='Year',y=['CO2','CO2PC'],secondary_y=['CO2PC'])
ax.set_ylabel('tons')
ax.right_ax.set_ylabel('tons per capita')
plt.show() 
```

Using the secondary axis improves the readability of the plot. However, if we have many variables with different scales to plot, the figure will get crowded quickly. Let us think about why we would like to plot multiple variables on the same figure? The short answer is probably because we are interested in observing the relationship among variables with respect to time. In other words, we are more concerned about the trends than magnitudes of the variables.

If the scales of the variables are very different, we can normalize variables to bring them to the same scale and then plot the normalized values to observe the trends. In the following example, we normalize the CO2 and CO2PC variables by dividing them by their maximum values. The normalized variables are stored as new columns of the dataframe. This normalization method will set the maximum value of all variables to 1. Finally, we plot the normalized variables.

```py
#Create normalized CO2 and CO2PC columns
df['CO2_Norm']=df['CO2']/df['CO2'].max()
df['CO2PC_Norm']=df['CO2PC']/df['CO2PC'].max()
plt.figure()
#plot the normalized columns
df.plot.line(x='Year',y=['CO2PC_Norm','CO2_Norm'])
plt.ylabel('Normalized  (tons/max tons)')
plt.show()
```

Normalizing our data is always a good trick to plot time series of variables with very different scales. Let us normalized the other variables, which we will use in the next step.

```py
df['N2O_Norm']=df['N2O']/df['N2O'].max()
df['N2OPC_Norm']=df['N2OPC']/df['N2OPC'].max()
df['Methane_Norm']=df['Methane']/df['Methane'].max()
df['MethanePC_Norm']=df['MethanePC']/df['MethanePC'].max()
```

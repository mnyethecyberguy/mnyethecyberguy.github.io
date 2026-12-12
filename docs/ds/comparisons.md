---
icon: lucide/chart-candlestick
tags:
  - Data Science
  - Python
---

# Making Comparisons

The US Congress passed The Clean Air Act (CAA) to regulate all sources of air emissions and established the U.S. Environmental Protection Agency (EPA) to govern the standards for protecting public health and the environment. Congress amended the CAA twice (the last one in 1990) to set more rigorous requirements and to meet unaddressed or insufficiently addressed problems. The question is whether the CAA has made a difference in greenhouse emissions? How can we display the impact of the CAA or lack thereof?

Visualization is a powerful tool to answer these types of questions because humans are terrible at interpreting numbers. In this section, we will discuss how to create plots for comparing datasets.

## Using Boxplot to Compare Groups

To answer the questions above, we need to compare emissions before and after 1990 when the CAA was fully implemented. To so, we will create a new column called CAA, with categorical values Before-CAA and After-CAA, in our dataframe. The following code illustrates how we can create the new categorical column using boolean indexing.

```py
df['CAA']='Before-CAA';
df['CAA'][ df['Year'] >= 1990 ]='After-CAA'
print(df['CAA'])
```

A boxplot is an excellent way to visualize differences among groups. Unfortunately, matplotlib’s basic boxplot function is tricky for group comparisons. Instead we will use Pandas’s boxplot() function, which creates boxplots from dataframe columns, optionally grouped by some other columns. In the following code, we create a boxplot comparing the distributions of CO2PC values grouped by the newly formed CAA column.

```py
plt.figure()
df.boxplot(column=['CO2PC'], by='CAA')
plt.ylabel('Tons')
plt.show()
```

So, what is our conclusion? Has the CAA been effective in reducing CO2 emissions per capita? We need to look at the following clues:

Compare Boxes: We should look at the boxes of the two groups. If two boxes do not overlap along the value axis, then we may say that there is a difference between the two groups.

Compare Medians: We need to compare the median lines. If the median line of a group lies outside of the other group’s box, then the two groups are likely to be different.

Compare Whiskers: We need to contrast the lengths of the whiskers and boxes. Together with the box, the whiskers indicate the level of the variability within the data groups. For example, we can state the CO2 emission per capita has been more consistent after CAA.

Pandas’ boxplot allows us to create a grouped boxplot for multiple variables. In the following code, we compare the normalized emissions of the three greenhouse gases across the CAA column.

```py
plt.figure()
df.boxplot(column=['CO2PC_Norm','N2OPC_Norm','MethanePC_Norm'], by='CAA')
plt.ylabel('Normalized (tons/max tons)')
plt.show()
```

When we have multiple variables in a grouped boxplot, we may want to use the layout option to place the plots on a grid of (rows, columns). For example, the following code places the boxplots of a grid with one row and three columns.

```py
plt.figure()
df.boxplot(column=['CO2PC_Norm','N2OPC_Norm','MethanePC_Norm'], by='CAA',layout=(1, 3))
plt.ylabel('Normalized (tons/max tons)')
plt.show()
```

The above plots show that the CAA made an impact on reducing Methane and N2O emissions per capita. Although we also observe a large reduction in CO2 emissions per capita, the difference may not be statistically significant because the median line of After-CAA is within the box of Before-CAA. We need further statistical analysis for a definitive answer.

---
icon: lucide/boxes
tags:
  - Data Science
  - Python
---

# Group By and Aggregate Functions

Data grouping itself is a reason to learn Pandas. The groupby() method can be used to group large amounts of data and compute operations on these groups.

## groupby

The `groupby()` function partitions the rows of a dataframe into subgroups based on the values in given columns. In the following example, we split our stock price dataset into groups based on the Symbol column, which has three distinct values: MSFT, AAPL, and GOOG. The result will be an object that stores the indexes of the rows that have values of MSFT, AAPL, GOOG in the Symbol column. In the following coded, we name the resulting object as grouped.

```py
grouped = dfs.groupby('Symbol')
print(grouped.groups)
# Indexes of the rows with Symbol=MSFT
print(grouped.groups['MSFT'])
```

Once we have created a Groupby object from the dataset, we can iterate through its elements.

```py
for name, group in grouped:
    print(name)
    print(group)
```

## Aggregating Data

Grouping is quite useful to perform operations on each group independently. For example, we may want to calculate the average opening prices of MSFT, AAPL, and GOOG. Pandas’ aggregate() method can perform such operations on the grouped data.

In the following example, we calculate the averages of the Open and Volume columns for each stock symbol. In this code, the numpy.mean() function is passed to the aggregate() method of Pandas as an argument. (Hint: We can use agg instead of aggregate)

```py
import numpy as np
grouped = dfs.groupby('Symbol')
print(grouped[['Open', 'Volume']].aggregate(np.mean))
```

We can apply multiple numpy functions on the groups. In the following example, we calculate the average and standard deviation of the Open and Volume columns for each stock symbol.

```py
grouped = dfs.groupby('Symbol')
print(grouped[['Open', 'Volume']].aggregate([np.mean, np.std]))
```

It is also possible to use different functions for the different group columns. In the following example, we find the average of the Open column and the maximum of the Volume column.

```py
grouped = dfs.groupby('Symbol')
print(grouped[['Open', 'Volume']].aggregate({'Open':np.mean, 'Volume':np.max}))
```

We perform grouping and aggregation together in one statement using the following syntax:

```py
Dataframe.groupby(Grouping Columns)[Data Columns].aggregate(aggregate functions).
```

The statements below looks a bit convoluted. However, many Pandas tutorials use this compact notation.

```py
print(dfs.groupby('Symbol')[['Open', 'Volume']].aggregate([np.mean, np.std]))
print(dfs.groupby('Symbol')[['Open', 'Volume']].aggregate({'Open':np.mean, 'Volume':np.max}))
```

## GroupBy functions

Groupby also includes many built-in functions that we can use without the aggregate statement. These functions are useful when we perform only one operation on the groups. Several examples of these functions are given below.

```py
print(dfs.groupby('Symbol')[['Open','Volume']].mean())
print(dfs.groupby('Symbol')[['Open','Volume']].median())
print(dfs.groupby('Symbol')[['Open','Volume']].sum())
print(dfs.groupby('Symbol')[['Open','Volume']].min())
print(dfs.groupby('Symbol')[['Open','Volume']].max())
print(dfs.groupby('Symbol')[['Open','Volume']].std())
print(dfs.groupby('Symbol')[['Open','Volume']].var())
print(dfs.groupby('Symbol')[['Open','Volume']].count())
```

Although `aggregate()` provides flexibility and power of numpy functions, the above built-in functions are also quite useful. A comprehensive list of aggregate functions can be found at Pandas Reference Manual.

Grouping with multiple columns
Let us assume that we would like to find the maximum and minimum of the opening price and the volume of the stocks each month. This operation requires two levels of grouping: First, we need to group our data by the Symbol column and then by the Month column as shown in the following example.

```py
grouped = dfs.groupby(['Symbol', 'Month'])
print(grouped[['Open', 'Volume']].aggregate([np.max, np.min]))
# Or in one statement
print(dfs.groupby(['Symbol', 'Month'])[['Open', 'Volume']].aggregate([np.max, np.min]))
```

Alternatively, we can group the dataset by the Month column first, and then Symbol column as shown below. The result will be the same in terms of the data content, but the structure of the output will be different.

```py
grouped = dfs.groupby(['Month', 'Symbol'])
print(grouped[['Open', 'Volume']].aggregate([np.max, np.min]))
# Or in one statement
print(dfs.groupby(['Month', 'Symbol'])[['Open', 'Volume']].aggregate([np.max, np.min]))
```

One useful aggregate function is describe() that generates the descriptive statistics for the groups.

```py
print(dfs.groupby(['Symbol'])['Open'].describe())
```

## Accessing Group Results

So far, we have used grouping and aggregation by only printing the results without actually using the returned results. This is cool, but has no use in practice. Often, we need to access aggregated data values so that we can use them in our code. Let us start with the `describe()` function and run the following code to understand the structure of the output.

```py
stats = dfs.groupby(['Year', 'Month'])[['Volume']].describe()
print(type(stats))
print(stats.index)
print(stats.columns)
```

Above, we assign the result of grouping to the stats variable. The type() function shows that the stats variable is a Pandas dataframe. The index and columns attributes show that the Year and Month columns are row indexes, and the calculated statistics count, mean, std, min, 25%, 50%, 75%, and max are the column indexes (labels). Figuring out the row and column indexes, now we can use this information to access individual values of the stats dataframe. Here are some examples.

```py
# Displaying the count column for all rows
print(stats['Volume','count'])
 
# Displaying the mean column for all rows
print(stats['Volume','mean'])
 
# Displaying the descriptive statistics 
#for year 2020 and month 1 using .loc
print(stats.loc[2020,1])
 
# Displaying the mean column for the first row
print(stats['Volume','mean'][0])
 
# Displaying the mean column for the first row using .iloc notation
print(stats.iloc[0]['Volume','mean'])
 
# Mean statistics for year 2020 and month 1
print(stats['Volume','mean'][2020,1])
 
# Mean statistics for year 2020 and month 1 using .loc notation
print(stats.loc[2020,1]['Volume','count'])
 
# Median (50%) statistics for year 2020 and month 1 using .loc notation
print(stats.loc[2020,1]['Volume','50%'])
```
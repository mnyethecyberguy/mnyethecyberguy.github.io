---
icon: lucide/filter
tags:
  - Data Science
  - Python
---

# Filtering and Searching

Pandas provides various SQL-like operations to search for specific data values or filter dataframes based on given conditions.

## Boolean Indexing

We can use comparison operators (==, >, >=, <, <=, etc.)  along with boolean operators (| for or, & for and, and ~ for not) to filter the data in a dataframe. Let us run and analyze the output of the following statement.

```py
print(dfs['Symbol']=='MSFT')
```

The statement above returns an array of True and False values corresponding to the rows of the dataframe such that if the Symbol column is equal to MSFT, the array will have a True value, or a False value otherwise. Then, we can select the rows where the Symbol column is equal to ‘MSFT’ as follows:

```py
dfs_msft = dfs[ dfs['Symbol']=='MSFT' ]
print(dfs_msft)
```

When we use a boolean operator to combine multiple conditional statements, we must group the conditional statements using parentheses. Here are some examples:
Select the rows where the Symbol column is equal to MSFT or AAPL.

```py
dfs_msftapple=dfs[ (dfs['Symbol']=='MSFT') | (dfs['Symbol']=='AAPL') ])
print(dfs_msftapple)
```

Select the rows for MSFT such that the opening price is more than the closing price.

```py
print(dfs[ (dfs['Symbol']=='MSFT') & (dfs['Open'] > dfs['Close']) ])
```

Select the rows for MSFT and GOOG such that the opening price is more than the closing price.

```py
print(dfs[ ((dfs['Symbol']=='MSFT') | (dfs['Symbol']=='GOOG') ) & (dfs['Open'] > dfs['Close']) ])
```

## Isin

The isin function allows comparing a column with multiple values given as a list. For example, we can compare the Symbol column against   [‘MSFT’, ‘AAPL’] to select rows with MSFT and AAPL values in the Symbol column as follows:

```py
dfs_msftapple=dfs[ dfs['Symbol'].isin(['MSFT','AAPL']) ]
```

## Where

Boolean indexing returns a subset of a dataframe based on a given conditional statement. The where() method returns the whole dataframe by replacing values where the condition is False. Let us try the following statements.

```py
print(dfs[dfs['Symbol']=='MSFT'].shape)
print(dfs.where( dfs['Symbol']=='MSFT').shape)
print(dfs.where( dfs['Symbol']=='MSFT') )
```

The boolean indexing statement returns 254 rows in the first statement whereas the where statement returns 762 rows in the second one. In the last statement above, if a row does not satisfy the condition, its values are replaced by NaN. In addition, where takes an optional another argument for the replacement of values where the condition is False. For example, we replace False rows with 0 in the following statement.

```py
print(dfs.where( dfs['Symbol']=='MSFT', 0))
```

## Searching

In many cases, we would like to get the indexes of the rows for a data value that we search for in the dataframe. We can use boolean indexing to achieve this goal. In the following code, we search for rows where the Symbol column is equal to ‘MSFT’ and return their indexes to a list and a numpy array.

```py
indexes=dfs[ dfs['Symbol']=='MSFT' ].index.tolist() 
print(indexes)
indexes=dfs[ dfs['Symbol']=='MSFT' ].index.to_numpy()
print(indexes)
```

Pandas also have eq(), ge(), le(), gt(), lt(), and ne() methods to search for a specific data value in the dataframe. For example, we can search for a date value without specifying the Date column as follows:

```py
a=dfs[ dfs.eq('4/2/2019') ] 
print(a)
```

The output will be as follows:

```py
         Date Symbol  Open  High  Low  Close  Volume
0    4/2/2019    NaN   NaN   NaN  NaN    NaN     NaN
1    4/2/2019    NaN   NaN   NaN  NaN    NaN     NaN
2    4/2/2019    NaN   NaN   NaN  NaN    NaN     NaN
3         NaN    NaN   NaN   NaN  NaN    NaN     NaN
4         NaN    NaN   NaN   NaN  NaN    NaN     NaN
```

If we want to return the rows that have any matching value, we can use any() logical function as follows.

```py
dfs[ dfs.eq('4/2/2019').any(axis=1) ]
```

Again, we can use `.index.tolist()` to get the indexes of the matching rows as follows:

```py
indexes=dfs[ dfs.eq('4/2/2019').any(axis=1) ].index.tolist() 
print(indexes)
```
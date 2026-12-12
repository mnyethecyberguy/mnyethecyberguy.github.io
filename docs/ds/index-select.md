---
icon: lucide/table-of-contents
tags:
  - Data Science
  - Python
---

# Indexing and Selecting Data 

After loading a file into a dataframe, we usually perform some operations on the columns and rows to get ready for analysis. In the following modules, we will often use the techniques introduced in this section. Therefore, it is important to understand them well.

## Selecting Columns

We use `dataframe[column_names]` to specify the column to select. As we discussed before the column names are also column indexes.

In the following example, we select the Date column of the dfs dataframe and create a new data series called df1 from it.

```py
dfs = pd.read_csv('stock.csv')
df1 = dfs['Date']
print(df1) 
```

We can also select multiple columns. In the following example, df1 is created from the Date, Symbol, and Open columns of the dataframe dsf.

```py
df1 = dfs[['Date', 'Symbol', 'Open']]
print(df1)
```

We can access a row of the selected column by specifying its row index as shown in the following example. Note the dataframe has the default range index (i.e., 0, 1, 2, 3, …)

```py
# The Date column value of the row with index 0
print(dfs['Date'][0])

# The Date column value of the row with index 1
print(dfs['Date'][1])
```

Note that we cannot use NumPy array notation [,] in Pandas. The following statement will return an error.

```py
# The second row of Date column
print(dfs['Date', 1])
```

In Pandas, dfs['Date'] is also called Data Series because it has a single column.

## Label Based Access with .loc[]

We can select rows by using `DataFrame.loc[row_indexes]`. It is also possible to use slicing with row indexes. See the examples below.

```py
dfs = pd.read_csv('stock.csv')
# The row with index 0
print(dfs.loc[0])
# The rows with indexes 0, 3, and 5
print(dfs.loc[[0, 3, 5]])
# The rows with indexes 10 to 30
print(dfs.loc[10:30])
```

We can access and update specific rows and columns of a dataframe using `DataFrame.loc[row_indexes,column_names]`. It is also possible to use slicing with row indexes. See the examples below.

```py
dfs = pd.read_csv('stock.csv')
# The Date column of row with index 0
print(dfs.loc[0, ['Date']])
# The Date column of the rows with indexes from 0 to 10  
print(dfs.loc[0:10, ['Date']]) 
# The Date column of the rows with indexes between 0 to 30  
print(dfs.loc[10:30, ['Date']])
```

We can also select multiple columns by specifying their names as shown in the following example.

```py
dfs = pd.read_csv('stock.csv')
print(dfs.loc[5:10, ['Date', 'Symbol', 'Volume']])
```

We can update the value of a cell in the dataframe using the '=' operator. For example, we update row 0 of the Symbol column as follows.

```py
dfs = pd.read_csv('stock.csv')
print(dfs.loc[0, ['Symbol']])
dfs.loc[0, ['Symbol']]='CISCO'
print(dfs.loc[0, ['Symbol']])
```

It is also possible to update multiple cells at the same time as shown in the following example.

```py
dfs = pd.read_csv('stock.csv')
print(dfs.loc[0, ['Date', 'Symbol', 'Volume']])
dfs.loc[0, ['Date', 'Symbol', 'Volume']]=['4/3/2020', 'CISCO', 2000]
print(dfs.loc[0, ['Date', 'Symbol', 'Volume']])
```

## Integer Location-Based Access with .iloc[]

`Dataframe.iloc[row_position,column_position]` is similar to .loc, but it is purely integer-location based indexing for selection by position. Therefore, we need to know the order of the rows and columns. Note that in our dataframe the row indexes are also the positions. See the examples below.

```py
dfs = pd.read_csv('stock.csv')
# First row the Date column
print(dfs.iloc[0, 0])
# Rows 0 to 10 of the Date column 
print(dfs.iloc[0:10, 0]) 
# Rows 10 to 20 of the Date, Symbol, and Open columns 
print(dfs.iloc[10:30, [0, 1, 2]])
```

## Shape

Dealing with rows and columns through indexes requires knowing the number of rows and columns. The shape attribute stores the number of rows and columns as a tuple (number of rows, number of columns). See the examples below.

```py
# Shape of the dataframe
print(dfs.shape)
# Number of rows
print(dfs.shape[0])
# Number of columns
print(dfs.shape[1])
```

## Accessing Column names

`Pandas.columns` attribute returns the column labels of the dataframe, which allow us to iterate over the column labels. See the example below.

```py
dfs = pd.read_csv('stock.csv')
print(dfs.columns)
print(dfs.keys())
for label in dfs.columns:
    print(label)
```

The `keys()` function can also be used for this purpose.

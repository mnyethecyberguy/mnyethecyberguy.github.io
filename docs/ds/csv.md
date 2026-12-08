---
icon: lucide/table
tags:
  - Data Science
  - Python
---

# Reading CSV Files

The comma-separated values format (csv) stores text-based data in a tabular form by separating individual data values by comma or some other delimiters. Usually, the first line of a csv file includes column names. The `read_csv()` function reads a csv formatted file and returns a Pandas object. We only need to specify the path of the file to be loaded. The following example demonstrates reading `players.csv` file and creating a dataframe from its content.

The example assumes that the `players.csv` file and the Python code are in the same directory. Therefore, the directory path is not specified. You can download the `players.csv` file using the following link:

players.csv

``` py
df = pd.read_csv('players.csv')
# Print the first five rows of the dataframe
print(df.head())
# Print the last five rows
print(df.tail())
# Check the column names 
print(df.columns) 
# Check the datatypes
print(df.dtypes)
```

In the above code, the `head()` and `tail()` methods print the top and bottom five rows of the dataframe, respectively. We usually use them for testing whether the dataframe has been loaded correctly.

Note that the `read_csv()` function has imported the column labels from the first line of the csv file and assigned datatypes to the columns automatically. This is the default behavior of `read_csv()`, which has many other parameters and options to perform complex operations while loading a dataset into the memory. In the following, we will learn the basic techniques, which are frequently used in practice. Refer to the Pandas Reference Manual for details.

## usecols

When the target dataset contains a large number of columns, we may want to load only a specific set of columns into a dataframe. In such cases, the `usecols` parameter specifies the columns to be loaded into the dataframe. In the following example, we load only the Name, Number, Position, and College columns.

``` py
df = pd.read_csv('players.csv', usecols=['Name', 'Number', 'Position', 'College'])
print(df.head())
print(df.dtypes)
```

In some cases, it is easier to skip columns than to specify them. In this case, we can use the `usecols` parameter with a lambda function. In the following example, we load all the columns but not ‘Height’ and ‘Weight’.

``` py
df = pd.read_csv('players.csv', usecols= lambda c : c not in ['Height', 'Weight'])
print(df.head())
```

## skip rows and nrows

The `skiprows` parameter allows us to skip specific rows while loading the csv file into the dataframe. In the following example, rows 1, 3, and 5 are not loaded.

``` py
df = pd.read_csv('players.csv', skiprows=[1, 3, 5])
print(df.head())
```

We can also use the `range()` function to specify a range of rows to be excluded. In the following example, the first 100 rows of the file are excluded while loading it into the dataframe.

``` py
df = pd.read_csv('players.csv', skiprows=range(0, 100))
print(df.tail())
```

The `nrows` parameter allows loading a limited number of rows instead of all rows of a file. This argument is useful if the file is too large. For example, we load only the first 4 rows of the file as follows:

``` py
df = pd.read_csv('players.csv', nrows=4)
print(df.head())
```

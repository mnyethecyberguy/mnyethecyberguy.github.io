---
icon: lucide/table-2
tags:
  - Data Science
  - Python
---

# Dataframes 

The primary, most commonly used Pandas data structure is the dataframe. A dataframe is a two-dimensional, tabular data structure that organizes data into columns and rows, similar to a spreadsheet or SQL table. A column is an array of data values that are accessible by its column name, which is also called a label. Rows correspond to data records, and they are accessed by an index. We can set a column as the index of a dataframe, or Pandas will assign auto-increasing integers as indexes by default. The figure below illustrates the structure of a dataframe.



## DataFrame Function

The `DataFrame()` function is used to create a dataframe from a variety of sources. This example demonstrates creating a dataframe from a Python list.

``` py
import numpy as np
import pandas as pd
data = ['FTP', 'HTTP', 'SSH', 'HTTPS'] 
df = pd.DataFrame(data)
print(df)
```

In the output above, notice that the `DataFrame()` function added the row indexes and the column names to the dataframe df automatically. It is always beneficial to define meaningful column names. This time, we will assign a column name (Protocol) while creating the dataframe.

``` py
data = ['FTP', 'HTTP', 'SSH', 'HTTPS'] 
df = pd.DataFrame(data, columns=['Protocol'])
print(df)
```

Now let us create a dataframe with two columns, called Protocol and Port Number, from a Python nested-list.

``` py
data = [['FTP', 21], ['HTTP', 80], ['SSH', 22], ['HTTPS', 443]] 
df = pd.DataFrame(data, columns=['Protocol', 'Port Number'])
print(df)
```

Realize that we did not specify the data types of the columns in the examples above. Pandas can assign data types automatically. The `dtypes` attribute of a dataframe holds the data types of the columns as shown below.

``` py
print(df.dtypes)
```

There are many ways of creating pandas dataframes, but most of the time, we will read data from a file (e.g, csv, json) or download it from the internet.

## Indexes

Indexing allows us to access particular rows and columns in a dataframe. By default, a column name is the index (also called key) for the column. Hence, if we want to select a particular column, we need to type `dataframe[column_label]` as shown below.

``` py
print(df['Protocol'])
print(df['Port Number'])
```

Rows also have indexes. In fact, we use the term ‘index’ to refer to row indexes. If we do not define an index while creating a dataframe, Pandas assigns a RangeIndex as 0, 1, 2, … by default. We can use the index attribute to figure out the index type of a dataframe as shown below.

``` py
print(df.index)
```

The statement above returns the following output, which means that the dataframe uses the default range indexing.

``` py 
RangeIndex(start=0, stop=4, step=1)
```

We can access a cell by its column name and row index. For example, we can access the element with the index of 0 in the Protocol column as follows:

``` py
print(df['Protocol'][0])
```

In the next example, we will set the Port Number column as the index of the dataframe using the set_index() method. In the following code, we also use the inplace parameter to make the changes permanent. When we set the inplace parameter to True, we modify the dataframe in place (do not create a new Dataframe object). Otherwise, our update will not be applied to the dataframe unless we assign the dataframe to a new one.

``` py
data = [['FTP', 21], ['HTTP', 80], ['SSH', 22], ['HTTPS', 443]] 
df = pd.DataFrame(data, columns=['Protocol', 'Port Number'])
df.set_index('Port Number', inplace=True)
```

Notice that the original dataframe had a RangeIndex, and now it was replaced by the “Port Number” column. Also, the “Port Number” column does not appear as a regular column anymore. Hence, the following statement will return an error.

``` py
print(df['Port Number'])
```

The following statement will also return a KeyError because index 0 does not exist anymore.

``` py
print(df['Protocol'][0])
```

Instead, we should use Port Number as the index to access the rows as shown in the following examples

``` py
print(df['Protocol'][22])
print(df['Protocol'][80])
```

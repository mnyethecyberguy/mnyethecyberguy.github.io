---
icon: lucide/calendar
tags:
  - Data Science
  - Python
---

# Handling Dates

In the ‘stock.csv’ file, the Date column is formatted as MM/DD/YYYY. Unfortunately, this formatting is not very useful for analysis. We can use the parse_dates parameter to identify the columns that will be parsed as a DateTime format. In the following example, the Date column is parsed into the default date format of (YYY-MM-DD), which is called datetime64[ns].

```py
dfs = pd.read_csv('stock.csv', parse_dates=['Date'])
print(dfs.head())
print(dfs.dtypes)
```

Often, we will work with dates for analysis. For example, we would like to find the average monthly opening price of a stock in our dataset. For this analysis, we need to extract the month from the date and create a new column for months. We will use the DatetimeIndex() function to create a series of datetime64[ns] and then use its year, month, and day attributes to extract these features from the series. See the sample code below.

```py
dfs = pd.read_csv('stock.csv', parse_dates=['Date'])
dfs['Year'] = pd.DatetimeIndex(dfs['Date']).year
dfs['Month'] = pd.DatetimeIndex(dfs['Date']).month
dfs['Day'] = pd.DatetimeIndex(dfs['Date']).day
print(dfs.head())
```

Note that we will use the Year, Month, and Day columns in the following sections. Therefore, running the code above is important.

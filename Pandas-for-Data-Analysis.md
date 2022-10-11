## Introduction to the Pandas Library

![Pandas Library](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ed/Pandas_logo.svg/320px-Pandas_logo.svg.png)

(Image Credit: Wikimedia Commons, CC)


***

[Pandas](https://pandas.pydata.org) is a Python Library designed by [Wes McKinney](https://en.wikipedia.org/wiki/Wes_McKinney) for data manipulation and data analysis. Pandas basic [data structures](https://en.wikipedia.org/wiki/Data_structure) objects are [1-dimensional Series](https://pandas.pydata.org/docs/reference/api/pandas.Series.html#pandas.Series) and [2-dimensional DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html#pandas.DataFrame).  

Pandas can read a wide variety of data formats, such as [comma separated values (csv)](https://en.wikipedia.org/wiki/Comma-separated_values), [Microsoft Excel](https://en.wikipedia.org/wiki/Microsoft_Excel) files, [JSON](https://en.wikipedia.org/wiki/JSON), [SQL](https://en.wikipedia.org/wiki/SQL) tables and queries, and more. Pandas is a base tool for [data cleansing](https://en.wikipedia.org/wiki/Data_cleansing) and [data wrangling](https://en.wikipedia.org/wiki/Data_wrangling). 


***

**Learning Objetives**

* Introduction to data structures
* How to create a DataFrame data structure
* Reading input data files into a DataFrame
* DataFrame indexing
* Working with text and categorial variables
* Basic operations on a DataFrame
* How to select rows or columns from a DataFrame
* How to add or delete rows or columns in a DataFrame
* How to merge, join, concatenate and compare DataFrames

***

**Please see Slides:** [tinyurl.com/UAD7-PythonDataAnalysis](https://tinyurl.com/UAD7-PythonDataAnalysis)

***

The [Pandas Python Library](https://en.wikipedia.org/wiki/Pandas_(software)) was developed in 2008 by [Wes McKinney](https://en.wikipedia.org/wiki/Wes_McKinney), for performing data manipulation and analysis. Pandas uses data structures and functions for manipulating numerical tables and time series. 


***What is a DataFrame?***. It is a two-dimensional, size-mutable, potentially heterogeneous tabular data.

![dataframe](https://user-images.githubusercontent.com/97635720/155039557-4ab98001-917a-45ea-b74b-31c057a8a4d0.png)
 
We will again use Google Colab where the Pandas is included in the available software libraries like [NumPy](https://en.wikipedia.org/wiki/NumPy) and [Matplotlib](https://en.wikipedia.org/wiki/Matplotlib) used in the previous two weeks. 
  







#### Some basic operations on a Pandas DataFrame _df_. 

| Function | Action |
| :-: | :-- |
| [pd.read_csv(filename)](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html?highlight=read_csv) | Reads a CSV (comma separated values) file |
| [pd.read_excel(filename)](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_excel.html) | Read an Excel file |
|    | [Reading other file formats](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html) | 
| [pd.to_csv(filename)](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.to_csv.html?highlight=to_csv) | Write the dataframe to a file |
| [df.head()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.head.html)   | Shows the first 5 rows by default. If you wish to print _n_ rows use df.head(n) |
| [df.tail()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.tail.html)   | Shows the last 5 rows by default |
| [df.shape](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.shape.html)    | Prints the dataframe dimensions (rows, columns) |
| [df.info()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.info.html)   | Prints out dataframe information: number of rows, columns, names, data types, number of non null entries and more |
| [df.describe()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.describe.html)  | Returns a statistical analysis of float variables |
| [df['categorical variable'].describe()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.describe.html) | Describes how many they are and how many are different |
| [df['categorical variable'].value_counts().head(10)](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.value_counts.html)  | Counts the number of occurrences of each categorial variable and shows the first 10 |
| [df.columns](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.columns.html) |  Prints the names of the columns |
| [df.columns = ['col1','col2','col3']](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.columns.html) | It names the columns according to list | 
| [df.rename(columns={'Old1' : 'New1', 'Old2' : 'New2'}, inplace=True)](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.rename.html) | Renames some of the columns |
| [df.drop_duplicates(inplace=True)](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.drop_duplicates.html) | Eliminates repeated rows |
| [df.isnull().sum()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.isnull.html) | Returns the sum of missing values in each variable |
| [df.dropna()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.dropna.html) | Will eliminate rows having at least one null value |
| [df.dropna(axis=1)](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.dropna.html) | Will eliminate columns having at least one null value |
| [df.mean()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.mean.html) | Computes the arithmetic mean of the dataframe |
| [df.fillna(x_mean, inplace=True)](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.fillna.html) |  Will replace missing values with given mean value |
| [df.corr()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.corr.html) | Show the correlation between variables |

### Selecting information from a Pandas DataFrame

| Function | Action |
| :-: | :-- |
| df['B'] | Selects column 'B' | 
| df\[ \['A','B'\] \] | Selects columns 'A' and 'B' |
| df_new =  df\[ \['A','B'\] \] | Creates a new dataframe _df_new_ composed by two selected columns of _df_ |
| df['C'] = df['A'] + df['B']  |  Creates a new column in _df_, being the sum of columns 'A' and 'B' |
| df_copy = df.copy() | Creates a new dataframe copy of existing _df_ |   
| df.drop('D', axis=1, inplace=True) | Eliminates column 'D' and redefines _df_ |   
| df.loc['2'] | Returns _df_ row with index '2' |
| df.loc['2','C'] | Returns the specific value of _df_, with index=2, and column='C' |
| df.iloc[2] |  Returns row with index=2 | 
| df.loc['2':'4'] | Returns rows with index '2','3', and '4' |
| df.iloc[2:4] | Returns rows with index '2' and '3', excludes '4' |
| df[df['B'] == 5.0]  | Selects rows where the condition _df['B']_ equals 5.0 |
| df[(df['B'] == 5.0) & (df['D'] <= 2.0)]  | Selects rows that satisfy both conditions simultaneously | 

The standard operators for comparing two values and conditional clauses. 

| Operators |   |
| --- | --- |
| Comparison | '<', '<=', '==', '!=', '>=', '>', | 
| or their wrappers |  '.lt()', '.le()', 'eq()', '.ne()', '.ge()', '.gt()' |
| Conditionals | & (and), \| (or) |   
 
***

### Jupyter Notebook Examples


* [Reading data files in Jupyter Notebooks](https://github.com/clizarraga-UAD7/Notebooks/blob/main/ReadingDataFiles.ipynb)
* [Introduction to Pandas](https://github.com/clizarraga-UAD7/Notebooks/blob/main/PandasIntro.ipynb) 
* [More examples](https://github.com/jupyter/jupyter/wiki#introductory-tutorials)
* [Examples from Python Data Science Handbook](https://github.com/jakevdp/PythonDataScienceHandbook/tree/master/notebooks). Jake VanderPlas.


***

## Available resources 

### Datasets

We list a small collection of repositories having available datasets for practicing data analysis.
 
* [Google Dataset Search](https://datasetsearch.research.google.com)
* [Kaggle](https://www.kaggle.com/datasets)
* [Papers with Code](https://paperswithcode.com/datasets)
* [University of California at Irvine](https://archive-beta.ics.uci.edu/ml/datasets)
* [US Census Bureau](https://www.census.gov/data/datasets.html)
* [US Data.Gov](https://www.data.gov)

### Pandas Cheat Sheets

* [Pandas Cheat Sheet](https://www.dataquest.io/blog/pandas-cheat-sheet/)
* [Pandas Basic](https://datacamp-community-prod.s3.amazonaws.com/f04456d7-8e61-482f-9cc9-da6f7f25fc9b)
* [Data Wrangling 1](https://pandas.pydata.org/Pandas_Cheat_Sheet.pdf) 
* [Data Wrangling 2](https://datacamp-community-prod.s3.amazonaws.com/d4efb29b-f9c6-4f1c-8c98-6f568d88b48f)
* [Importing Data](https://datacamp-community-prod.s3.amazonaws.com/72e88aa1-b4f2-4658-9d86-15becf8263df)




### General References.

* [Pandas Tutorials](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html)
* [Pandas Cookbook](https://pandas.pydata.org/pandas-docs/stable/user_guide/cookbook.html)
* [Pandas User Guide](https://pandas.pydata.org/docs/user_guide/index.html)
* [Python for Data Analysis, 3rd. Edition](https://wesmckinney.com/book/). Wes McKinney (O'Reilly Media, 2021).
* [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/). Jake VanderPlas (O'Reilly Media, 2016).


***


Created: 01/30/2022 (C. Lizarraga); 
Last update: 10/11/2022 (C. Lizarraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)


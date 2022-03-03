## Exploratory Data Analysis with Python

![Data Science Process](https://upload.wikimedia.org/wikipedia/commons/thumb/b/ba/Data_visualization_process_v1.png/640px-Data_visualization_process_v1.png)

(Image Credit: Wikimedia Commons, CC)

***

## Learning objectives

* Describe main characteristics of dataset: number of rows/columns, missing data, data types, preview.
* How to clean corrupted data, handle missing data, invalid data types, incorrect values.
* Visualize data distributions: bar charts, histograms, box plots.
* Calculate and visualize correlations (relationships) between variables with the help of a heat map.


***

### What is Exploratory Data Analysis (EDA)?

Exploratory Data Analysis is a Statistics approach of analyzing data sets in order to quickly summarize their main characteristics, and may be supported with simple data visualization like [box plots](https://en.wikipedia.org/wiki/Box_plot), [histograms](https://en.wikipedia.org/wiki/Histogram), or [scatter plots](https://en.wikipedia.org/wiki/Scatter_plot), among others. 

[John W. Tukey](https://en.wikipedia.org/wiki/John_Tukey) wrote the book Exploratory Data Analysis in 1977, where he held that too much emphasis in statistics was placed on statistical hypothesis testing and more emphasis needed to be placed on using data to suggest hypotheses to test. Exploratory Data Analysis does not need any previous assumption on the statistical distribution of the underlying data.

Tukey suggested computing the five number summary of numerical data: the two extremes (maximum and minimum), the median, and the quartiles since they are defined for all empirical distribution. Turkey also gives a criteria for defining outlier data.1 

***

We enlist some functions which are useful in a EDA. We will find some function previously used. 

| Function | Description |
| :-: | :-- |
| [df.columns](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.columns.html?highlight=columns#pandas.DataFrame.columns)  |  Prints column names of dataframe   |
| [df.compare()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.compare.html?highlight=compare#pandas.DataFrame.compare)    | Compare one dataframe with another and show differences    |
| [df.dropna](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dropna.html?highlight=dropna#pandas.DataFrame.dropna) |   Removes row or column with missing values |
| [df.head()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.head.html?highlight=head#pandas.DataFrame.head) | Prints first n=5 rows os a dataframe |
|   [df.info()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.info.html?highlight=info#pandas.DataFrame.info)  |   Print summary of dataframe  |
|    [df.isnull().sum()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.isnull.html?highlight=isnull#pandas.DataFrame.isnull) |   Sums the number of missing data  |
|  [df.shape](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.shape.html?highlight=shape#pandas.DataFrame.shape)   | Prints the dimensions of a dataframe (rows, columns)   |
|  [df.types](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dtypes.html?highlight=dtypes#pandas.DataFrame.dtypes)   | Prints data types of each column    |  
| [pd.Series.unique()](https://pandas.pydata.org/docs/reference/api/pandas.Series.unique.html?highlight=unique) | Returns unique values from the series |


| Pandas Tools | Situations |
| :-: | :-- |
| [merge, join, concatenate and compare](https://pandas.pydata.org/pandas-docs/stable/user_guide/merging.html) |  Forms of combining different data frames |
| [Working with missing data](https://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html) | Posible available options when missing data | 
| [Group by - split, apply, combine](https://pandas.pydata.org/pandas-docs/stable/user_guide/groupby.html) | Pandas objects can be split on any of their axes |


*** 

## General References

* [Pandas Cookbook](https://pandas.pydata.org/docs/user_guide/cookbook.html?highlight=scaling)


***

Created: 01/30/2022 (C. Lizarraga); 
Last update: 01/30/2022 (C. Lizarraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)


<img src="https://datascience.arizona.edu/sites/default/files/footer-logo.png" width="256">
  

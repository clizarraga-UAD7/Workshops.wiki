## Exploratory Data Analysis with Python and Seaborn.

![Data Science Process](https://upload.wikimedia.org/wikipedia/commons/thumb/b/ba/Data_visualization_process_v1.png/640px-Data_visualization_process_v1.png)

(Image Credit: Wikimedia Commons, CC)

***

## Learning objectives

* Describe main characteristics of dataset: number of rows/columns, missing data, data types, preview.
* How to clean corrupted data, handle missing data, invalid data types, incorrect values.
* Visualize data distributions using the Seaborn Library: bar plots, count plots, histograms, box plots, violin plots, and more
* Calculate and visualize correlations (relationships) between variables with the help of a heat map.


***

### What is Exploratory Data Analysis (EDA)?

Exploratory Data Analysis is a Statistics approach of analyzing data sets in order to quickly summarize their main characteristics, and may be supported with simple data visualization like [box plots](https://en.wikipedia.org/wiki/Box_plot), [histograms](https://en.wikipedia.org/wiki/Histogram), or [scatter plots](https://en.wikipedia.org/wiki/Scatter_plot), among others. 

[John W. Tukey](https://en.wikipedia.org/wiki/John_Tukey) wrote the book Exploratory Data Analysis in 1977, where he held that too much emphasis in statistics was placed on statistical hypothesis testing and more emphasis needed to be placed on using data to suggest hypotheses to test. Exploratory Data Analysis does not need any previous assumption on the statistical distribution of the underlying data.

Tukey suggested computing the five number summary of numerical data: the two extremes (maximum and minimum), the median, and the quartiles since they are defined for all empirical distribution. 

Turkey also gives a criteria for defining outlier data. If _Q<sub>1_, and _Q<sub>3_ are the first and third quartile positions, the interquartile range _IQR = Q<sub>3</sub> - Q<sub>1</sub>_ , then an outlier value will fall below  _Q<sub>1</sub> - 1.5 IQR_ or above _Q<sub>3</sub> + 1.5 IQR_.

![Tuckey Outlier Criteria](https://phhp-faculty-cantrell.sites.medinfo.ufl.edu/files/2012/07/images-mod1-spread10.gif)

(Image credit: [UF Biostatistics Open Learning Textbook, CC](https://bolt.mph.ufl.edu/6050-6052/unit-1/one-quantitative-variable-introduction/understanding-outliers/))

***

We enlist some functions which are useful in a EDA. We will find some function previously used. 

| Function | Description |
| :-: | :-- |
| [df.columns](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.columns.html?highlight=columns#pandas.DataFrame.columns)  |  Prints column names of dataframe   |
| [df.compare()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.compare.html?highlight=compare#pandas.DataFrame.compare)    | Compare one dataframe with another and show differences    |
| [df.corr()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.corr.html?highlight=corr#pandas.DataFrame.corr) | Compute pairwise correlation between columns excluding _NaN/Null_ values |
| [df.describe()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.describe.html?highlight=describe#pandas.DataFrame.describe) | Generate descriptive statistics of numerical values   |
| [df.dropna()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dropna.html?highlight=dropna#pandas.DataFrame.dropna) |   Removes row or column with missing values |
| [df.fillna()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.fillna.html?highlight=fillna#pandas.DataFrame.fillna) | Fill _NaN/Null_ values using a specified method  |
| [df.head()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.head.html?highlight=head#pandas.DataFrame.head) | Prints first n=5 rows of a dataframe |
|   [df.info()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.info.html?highlight=info#pandas.DataFrame.info)  |   Print summary of dataframe  |
| [df.interpolate()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.interpolate.html?highlight=interpolate#pandas.DataFrame.interpolate) | Fill _NaN_ values using an interpolation method |
|    [df.isnull().sum()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.isnull.html?highlight=isnull#pandas.DataFrame.isnull) |   Sums the number of missing data  |
| [df.query()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.query.html?highlight=query) | Query the columns of a dataframe with a boolean operator   |
| [df.sample()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.sample.html?highlight=sample#pandas.DataFrame.sample) | Return a random sample of items from a dataframe row |
|  [df.shape](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.shape.html?highlight=shape#pandas.DataFrame.shape)   | Prints the dimensions of a dataframe (rows, columns)   |
| [df.tail()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.tail.html) | Returns the last n=5 rows of a dataframe |
|  [df.types](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dtypes.html?highlight=dtypes#pandas.DataFrame.dtypes)   | Prints data types of each column    |  
| [pd.Series.unique()](https://pandas.pydata.org/docs/reference/api/pandas.Series.unique.html?highlight=unique) | Returns unique values from the series |


| Pandas Tools | Situations |
| :-: | :-- |
| [merge, join, concatenate and compare](https://pandas.pydata.org/pandas-docs/stable/user_guide/merging.html) |  Forms of combining different data frames |
| [Working with missing data](https://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html) | Posible available options when missing data | 
| [Group by - split, apply, combine](https://pandas.pydata.org/pandas-docs/stable/user_guide/groupby.html) | Pandas objects can be split on any of their axes |

***

## The Seaborn Visualization Library

[**Please see Slides**](https://tinyurl.com/UAD7-EDA).

***

The [Seaborn Library](https://seaborn.pydata.org/examples/index.html) is based on the general visualization library [Matplotlib](https://matplotlib.org/stable/gallery/index). Seaborn makes visualization of a dataset statistical properties more easier to use.

There are [several types of graphics that we can produce with Seaborn](https://seaborn.pydata.org/api.html), we will only show a small set of them, that can be used in performing an Exploratory Data Analysis.

| Function | Description |
| :-:      | :--         |
| **Relational Plots** |     |
| [sns.scatterplot()](https://seaborn.pydata.org/generated/seaborn.scatterplot.html#seaborn.scatterplot) | Basic relational plot between variables |
| [sns.lineplot()](https://seaborn.pydata.org/generated/seaborn.lineplot.html#seaborn.lineplot) | Plot lines between values |
| **Distribution Plots** |  |
|  [sns.histplot()](https://seaborn.pydata.org/generated/seaborn.histplot.html#seaborn.histplot) | Basic frequency distribution plot |
|  [sns.kdeplot()](https://seaborn.pydata.org/generated/seaborn.kdeplot.html#seaborn.kdeplot) | The kernel density estimation plot |
| **Categorical Plots** |  |
|  [sns.stripplot()](https://seaborn.pydata.org/generated/seaborn.stripplot.html#seaborn.stripplot)| Basic distribution categorical plot |
|  [sns.swarmplot](https://seaborn.pydata.org/generated/seaborn.swarmplot.html#seaborn.swarmplot) | Categorical plot without overlapping points |
|  [sns.boxplot()](https://seaborn.pydata.org/generated/seaborn.boxplot.html#seaborn.boxplot) | Categorical box plots |
|  [sns.violinplot()](https://seaborn.pydata.org/generated/seaborn.violinplot.html#seaborn.violinplot) | Categorical violin plots |
|  [sns.boxenplot()](https://seaborn.pydata.org/generated/seaborn.boxenplot.html#seaborn.boxenplot) | Enhanced boxplot for larger datasets |
|  [sns.pointplot()](https://seaborn.pydata.org/generated/seaborn.pointplot.html#seaborn.pointplot) | Point estimates and confidence intervals using scatter plot glyphs |
|  [sns.barplot()](https://seaborn.pydata.org/generated/seaborn.barplot.html#seaborn.barplot) |  Point estimates and confidence intervals as rectangular bars |
|  [sns.countplot()](https://seaborn.pydata.org/generated/seaborn.countplot.html#seaborn.countplot) |  Counts of observations in each categorical bin using bars |
| **Regression Plots** | |
| [sns.lmplot()](https://seaborn.pydata.org/generated/seaborn.lmplot.html#seaborn.lmplot) | Plot data and regression model fits | 
| **Matrix Plots** | |
| [sns.heatmap()](https://seaborn.pydata.org/generated/seaborn.heatmap.html#seaborn.heatmap) | Plot rectangular data as a color-encoded matrix |
| **Multiplot grids** |  |
| [sns.FacetGrid()](https://seaborn.pydata.org/generated/seaborn.FacetGrid.html#seaborn.FacetGrid) | Multi-plot grid for plotting conditional relationships |
| [sns.pairplot()](https://seaborn.pydata.org/generated/seaborn.pairplot.html#seaborn.pairplot) | Plot pairwise relationships in a dataset |
| [sns.joint.plot()](https://seaborn.pydata.org/generated/seaborn.jointplot.html#seaborn.jointplot) | Draw a plot of two variables with bivariate and univariate graphs |


***

**Open or download the** [**Exploratory Data Analysis Jupyter Notebook**](https://github.com/clizarraga-UAD7/Notebooks/blob/main/ExploratoryDataAnalysisExample.ipynb). 

*** 

## General References

* [Exploratory Data Analysis](https://en.wikipedia.org/wiki/Exploratory_data_analysis) Wikipedia article.
* [Exploratory Data Analysis](https://www.itl.nist.gov/div898/handbook/toolaids/pff/eda.pdf). Engineering Statistics Handbook. NIST.gov.
* [Pandas Cookbook](https://pandas.pydata.org/docs/user_guide/cookbook.html?highlight=scaling)
* [Seaborn Visualization Library](https://seaborn.pydata.org/examples/index.html)
* [Matplotlib Visualization Library](https://matplotlib.org/stable/gallery/index)


***

Created: 01/30/2022 (C. Lizarraga); 
Last update: 03/21/2022 (C. Lizarraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)

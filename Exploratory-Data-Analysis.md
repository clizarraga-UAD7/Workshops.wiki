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

Exploratory Data Analysis is a Statistics approach of analyzing data sets in order to quickly summarize their main characteristics, and may be supported with simple data visualization like [box plots](https://en.wikipedia.org/wiki/Box_plot), [histograms](https://en.wikipedia.org/wiki/Histogram),[scatter plots](https://en.wikipedia.org/wiki/Scatter_plot), [cummulative distribution functions](https://en.wikipedia.org/wiki/Cumulative_distribution_function), [quantile-quantile (Q-Q) plots](https://en.wikipedia.org/wiki/Q%E2%80%93Q_plot), among others. 

[John W. Tukey](https://en.wikipedia.org/wiki/John_Tukey) wrote the book Exploratory Data Analysis in 1977, where he held that too much emphasis in statistics was placed on statistical hypothesis testing and more emphasis needed to be placed on using data to suggest hypotheses to test. Exploratory Data Analysis does not need any previous assumption on the statistical distribution of the underlying data.

Tukey suggested computing the five number summary of numerical data: the two extremes (maximum and minimum), the median, and the quartiles since they are defined for all empirical distribution. 

Turkey also gives a criteria for defining outlier data. If _Q<sub>1_, and _Q<sub>3_ are the first and third quartile positions, the interquartile range _IQR = Q<sub>3</sub> - Q<sub>1</sub>_ , then an outlier value will fall below  _Q<sub>1</sub> - 1.5 IQR_ or above _Q<sub>3</sub> + 1.5 IQR_.

![Tuckey Outlier Criteria](https://phhp-faculty-cantrell.sites.medinfo.ufl.edu/files/2012/07/images-mod1-spread10.gif)

(Image credit: [UF Biostatistics Open Learning Textbook, CC](https://bolt.mph.ufl.edu/6050-6052/unit-1/one-quantitative-variable-introduction/understanding-outliers/))

***

### Common plots.

**Histograms** summarize the distribution of the data, by placing observations into intervals (bins) and counting the number of observations in each interval.


**Boxplots** are a box and whisker plot, which provides a compact summary of the distribution of a variable. A standard boxplot consists of:
- a box defined by the 25th and 75th percentiles, 
- a horizontal line or point on the box at the median, and 
- vertical lines (whiskers) drawn from each hinge (quartile) to the extreme value.

The **cumulative distribution function (CDF)** is a function F(X) that is the probability that the observations of a variable are not larger than a specified value.

A **quantile-quantile (Q-Q) plot**, or probability plot, is a graphical means for comparing a variable to a particular, theoretical distribution or to compare it to the distribution of another variable. One common application of the Q-Q plot is to check whether a variable is normally distributed.

**Scatterplots**  are graphical displays of matched data plotted with one variable on the horizontal axis and the other variable on the vertical axis. 

***

## Data analysis with Pandas 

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


| Additional Pandas Tools | Situations |
| :-: | :-- |
| [merge, join, concatenate and compare](https://pandas.pydata.org/pandas-docs/stable/user_guide/merging.html) |  Forms of combining different data frames |
| [Working with missing data](https://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html) | Posible available options when missing data | 
| [Group by - split, apply, combine](https://pandas.pydata.org/pandas-docs/stable/user_guide/groupby.html) | Pandas objects can be split on any of their axes |

***

### Sidetable Library for Pandas 
<details>
  <summary>**Optional** (Click me)</summary>


There is another library we can use in doing Exploratory Data Analysis, this is the [Sidetable Library](https://github.com/chris1610/sidetable) written by Chris Moffitt. 

To install it from a Jupyter Notebook we can enter the `pip` command:
```
!pip install sidetable
```
or if we are using `conda`, from a terminal run
```
conda install -c conda-forge sidetable
```

After we have `sidetable` installed, we load it into the system working memory
```
import pandas as pd
import sidetable
```



The functions we will cover are:
* Freq function
* Counts function
* Missing function
* Subtotal function

#### Freq function
Freq function returns a dataframe that conveys 3 pieces of information.
- The number of observations (i.e. rows) for each category (`value_counts()`).
- The percentage of each category in the entire column (`value_counts(normalize=True)`).
- The cumulative versions of the two above.

#### Counts function
Another useful function of `sidetable` is the count function. It returns the number of unique values in each column along with some other measures.
- The number of non-missing values in each column
- The number of unique categories in each column
- The most and least frequent categories in each column
- The number of values that belong the most and least frequent columns

#### Missing function
The missing function is pretty simple. It returns the count and percentage of missing values in each column.

#### Subtotal function
The subtotal function is best used with the groupby function of Pandas. It adds a subtotal for levels of the grouping.



This is an example on how to use `sidetable`, which will be called thru the Pandas accessor `df.stb.`

```
import sidetable
import pandas as pd
import seaborn as sns

# Load the Titanic dataset
df = sns.load_dataset('titanic')

# Compute the frequency of one variable
df.stb.freq(['column1'], style=True)

# Build a frequency table for one or more columns
df.stb.freq(['column1', 'column2'], style=True)

# See what data is missing
df.stb.missing()

# Group data and add a subtotal
df.groupby(['column1', 'column2'])['col3'].sum().stb.subtotal()

```

We continue with the Titanic dataset loaded into the dataframe `df`.

| Function | Description |
| :--  | :-- | 
| `df.stb.freq(['class'], style=True)` | Similar to Pandas `df['column1'].value_counts(normalize=True)` |
| `df.stb.freq(['sex', 'class'], style=True)` | You can group more than one columns together. |
| `df.stb.freq(['class'], value='fare')` | Specifying a `value` argument, the data should be summed based on the data in another column. |
| `df.stb.freq(['class', 'who'], value='fare', thresh=80)` | Using the `thresh` to define a threshold, selecting only values above that threshold. |
| `df.stb.freq(['class', 'who'], value='fare', thresh=80, other_label='All others')` | Specify the label to be used for all the others. |
| `df.stb.counts()`| Shows how many unique values, most and least frequent values and total count. |
| `df.stb.counts(exclude='number')`| Excludes _numeric_ values (Same syntax as [DataFrame.select_dtypes](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.select_dtypes.html)) | 
| `df.stb.missing(style=True)`| Summary of missing values. |
| `df.stb.missing(clip_0=True, style=True)` | Exclude variables with `0` missing values. |
| `df.stb.subtotal()`| Adds a Grand Total label.  |

(Please see more details in the [sidetable documentation](https://github.com/chris1610/sidetable))

</details>

***

## Low code EDA libraries

Automated EDA packages can perform EDA in a few lines of Python code.

Here is a small list of them:

* [DTale](https://github.com/man-group/dtale). 
* [Pandas Profiling](https://pandas-profiling.ydata.ai/docs/master/)
* [sweetviz](https://github.com/fbdesignpro/sweetviz)
* [autoviz](https://github.com/AutoViML/AutoViz)
* [dataprep](https://github.com/sfu-db/dataprep)
* [klib](https://github.com/akanz1/klib)
* [dabl](https://amueller.github.io/dabl/dev/)
* [speedML](https://github.com/Speedml/speedml)
* [eda-viz](https://github.com/ajaymaity/eda-viz)
* [datatile](https://github.com/polyaxon/datatile)

***

## The Seaborn Visualization Library

[**Please see Slides**](https://tinyurl.com/UAD7-EDA).

***

The [Seaborn Library](https://seaborn.pydata.org/examples/index.html) is based on the general visualization library [Matplotlib](https://matplotlib.org/stable/gallery/index). Seaborn makes visualization of a dataset statistical properties more easier to use.

There are [several types of graphics that we can produce with Seaborn](https://seaborn.pydata.org/api.html), we will only show a small set of them, that can be used in performing an Exploratory Data Analysis.

### Seaborn standard plotting functions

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

### Seaborn objects interface
<details>
  <summary>**Optional** (Click me)</summary>
  
The `seaborn.objects` are a new interface for making Seaborn plots. It offers a more consistent and flexible API, comprising a collection of composable classes for transforming and plotting data.

The objects interface should be imported with the following convention:
```
import seaborn.objects as so
```
The `seaborn.objects`are composed of classes, being  [Plot](https://seaborn.pydata.org/generated/seaborn.objects.Plot.html#) the most important. You specify plots by instantiating a [Plot](https://seaborn.pydata.org/generated/seaborn.objects.Plot.html#seaborn.objects.Plot) object and calling its methods.

| Object | Description |
| :-: |  :--        |
| [so.Plot()](https://seaborn.pydata.org/generated/seaborn.objects.Plot.html#)  | An interface for declaratively specifying statistical graphics. |
| [so.Dot](https://seaborn.pydata.org/generated/seaborn.objects.Dot.html) | A mark suitable for dot plots or less-dense scatterplots.   |
| [so.Dots()](https://seaborn.pydata.org/generated/seaborn.objects.Dots.html) | A dot mark defined by strokes to better handle overplotting. |
| [so.Line()](https://seaborn.pydata.org/generated/seaborn.objects.Line.html) |  A mark connecting data points with sorting along the orientation axis. |
| [so.Lines()](https://seaborn.pydata.org/generated/seaborn.objects.Lines.html) |  A faster but less-flexible mark for drawing many lines. |
| [so.Path()](https://seaborn.pydata.org/generated/seaborn.objects.Path.html) |  A mark connecting data points in the order they appear. |
| [so.Paths()](https://seaborn.pydata.org/generated/seaborn.objects.Paths.html) |  A faster but less-flexible mark for drawing many paths. |
| [so.Dash()](https://seaborn.pydata.org/generated/seaborn.objects.Dash.html) |  A line mark drawn as an oriented segment for each datapoint. |
| [so.Range()](https://seaborn.pydata.org/generated/seaborn.objects.Range.html) |  An oriented line mark drawn between min/max values. |
| [so.Bar()](https://seaborn.pydata.org/generated/seaborn.objects.Bar.html) | A bar mark drawn between baseline and data values. |
| [so.Bars()](https://seaborn.pydata.org/generated/seaborn.objects.Bars.html) |  A faster bar mark with defaults more suitable histograms. |
| [so.Area()](https://seaborn.pydata.org/generated/seaborn.objects.Area.html) |  A fill mark drawn from a baseline to data values. |
| [so.Band()](https://seaborn.pydata.org/generated/seaborn.objects.Band.html) |   A fill mark representing an interval between values.|
| [so.Text()](https://seaborn.pydata.org/generated/seaborn.objects.Text.html) | A textual mark to annotate or represent data values.  |
| [so.Agg(_func='mean'_)](https://seaborn.pydata.org/generated/seaborn.objects.Agg.html) | Aggregate data along the value axis using given method.  |
| [so.Est()](https://seaborn.pydata.org/generated/seaborn.objects.Est.html) | Calculate a point estimate and error bar interval.  |
| [so.Count()](https://seaborn.pydata.org/generated/seaborn.objects.Count.html) |  Count distinct observations within groups. |
| [so.Hist](https://seaborn.pydata.org/generated/seaborn.objects.Hist.html) |  Bin observations, count them, and optionally normalize or cumulate. |
| [so.Perc(_k=5, method='linear'_)](https://seaborn.pydata.org/generated/seaborn.objects.Perc.html) | Replace observations with percentile values.  |
| [so.PolyFit(_order=2, gridsize=100_)](https://seaborn.pydata.org/generated/seaborn.objects.PolyFit.html) |  Fit a polynomial of the given order and resample data onto predicted curve. |
| [so.Dodge(_empty='keep', gap=0, by=None_)](https://seaborn.pydata.org/generated/seaborn.objects.Dodge.html) | Displacement and narrowing of overlapping marks along orientation axis.  |
| [so.Norm(_func='max', where=None, by=None, percent=False_)](https://seaborn.pydata.org/generated/seaborn.objects.Norm.html) | Divisive scaling on the value axis after aggregating within groups.  |
| [so.Stack()](https://seaborn.pydata.org/generated/seaborn.objects.Stack.html) | Displacement of overlapping bar or area marks along the value axis.  |

</details>

***
### Jupyter Notebook Examples

* [Exploratory Data Analysis with Seaborn & Seaborn.objects](https://github.com/clizarraga-UAD7/Notebooks/blob/main/ExploratoryDataAnalysis-Seaborn.ipynb)
* [Exploratory Data Analysis Jupyter Notebook (Pandas/Seaborn)](https://github.com/clizarraga-UAD7/Notebooks/blob/main/ExploratoryDataAnalysisExample.ipynb). 

*** 

## General References

### Exploratory Data Analysis

* [10 automated EDA libraries in one place](https://medium.com/geekculture/10-automated-eda-libraries-at-one-place-ea5d4c162bbb). Implementation of Exploratory Data Analysis libraries with a few lines of Python code.
* [Exploratory Data Analysis](https://en.wikipedia.org/wiki/Exploratory_data_analysis) Wikipedia article.
* [Exploratory Data Analysis](https://www.epa.gov/caddis-vol4/exploratory-data-analysis). Causal Analysis/Diagnosis Decision Information System (CADDIS), U.S. Environmental Protection Agency.
* [Exploratory Data Analysis](https://www.itl.nist.gov/div898/handbook/toolaids/pff/eda.pdf). Engineering Statistics Handbook. NIST.gov.
* [The Essential Data Science Reference Notebook](https://towardsdatascience.com/the-essential-data-science-reference-notebook-d71ebba922b6). Eric Onofrey. 


### Data Visualization

* [Introduction to Data Visualization](https://aeturrell.github.io/coding-for-economists/vis-intro.html#). Coding for Economists, Arthur Turrell. 
* [Pandas Cookbook](https://pandas.pydata.org/docs/user_guide/cookbook.html?highlight=scaling)
* [Seaborn Visualization Library Examples](https://seaborn.pydata.org/examples/index.html)
* [Introduction to Seaborn Tutorial](https://seaborn.pydata.org/tutorial/introduction.html#)
* [Seaborn.objects.Plot](https://seaborn.pydata.org/generated/seaborn.objects.Plot.html#)
* [Matplotlib Visualization Library](https://matplotlib.org/stable/gallery/index)


***

Created: 01/30/2022 (C. Lizárraga); 
Last update: 02/20/2023 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)

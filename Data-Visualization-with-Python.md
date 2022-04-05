## Data Visualization Libraries in Python

<img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/PythonVisualization.png?raw=true" width="840">

(Image credit: Plotly.com)

***

### Introduction

There are many options for doing [Data Visualization](https://en.wikipedia.org/wiki/Data_visualization) in Python. [Matplotlib](https://en.wikipedia.org/wiki/Matplotlib) visualization library is among the most widely used plotting library and first choice for many data scientists and machine learning researchers and practitioners.

[Matplotlib](https://matplotlib.org/stable/gallery/index.html) includes the Pyplot module which provides a MATLAB-like interface. Matplotlib is designed to be as usable as [MATLAB](https://en.wikipedia.org/wiki/MATLAB), with the ability to use Python, and the advantage of being free and open-source.

Among all visualization libraries for Python, we enlist some of the most popular:

* [**Altair**](https://altair-viz.github.io). Altair is a declarative statistical visualization library for Python, based on [Vega](https://vega.github.io/vega/) and [Vega-Lite](https://vega.github.io/vega-lite/). 
* [**Bokeh**](https://bokeh.org). Bokeh is a Python library for creating interactive visualizations for modern web browsers.
* [**Matplotlib**](https://matplotlib.org/stable/index.html). Matplotlib is a comprehensive library for creating static, animated, and interactive visualizations in Python.
* [**Plotly**](https://plotly.com/python/). Plotly's Python graphing library makes interactive, publication-quality graphs.
* [**Plotnine**](https://plotnine.readthedocs.io/en/stable/index.html). plotnine is an implementation of a grammar of graphics in Python, it is based on [ggplot2](https://ggplot2.tidyverse.org) used in R programming language.
* [**Seaborn**](https://seaborn.pydata.org). Seaborn is a Python data visualization library based on Matplotlib. It provides a high-level interface for drawing attractive and informative statistical graphics.

***

### Pandas Plot

Pandas does include some basic plot functions for analyzing a dataframe. So far we may have come across some basic Pandas plot functions: 
| Functions | Description |
| :-: | :-- |
| **Relational Plots** |  |
| [pd.df.plot.line](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.line.html) | Simple (x,y) plot  |
| [pd.df.plot.scatter()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.scatter.html) | Plotting  _y vs. x_ as scatter plot  |
| **Distribution Plot** |   |
| [pd.df.plot.hist()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.hist.html) | Plot a histogram |
| [pd.df.hist() |   |
| [pd.df.plot.kde()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.kde.html) | Generate Kernel Density Estimate plot using Gaussian kernels. |
| [pd.df.plot.hexbin()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.hexbin.html#) | Hexagonal bin distribution plot |
| **Categorical Plots** |   |
| [pd.df.plot.box](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.box.html) | Draw a box and whisker plot |
| [pd.df.boxplot()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.boxplot.html) |   |
| [pd.plotting.boxplot()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.plotting.boxplot.html) |  |
| [pd.df.plot.bar()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.bar.html) | Make a bar plot |
| **Multiplot Grids** |    |
| [pd.plotting.scatter_matrix](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.plotting.scatter_matrix.html) | A matrix of scatter plots |

### Matplotlib

<img src="https://raw.githubusercontent.com/clizarraga-UAD7/ProjectX/main/Images/anatomy.webp" width="840">

**Anatomy of a Matplotlib figure.** (Image credit Matplotlib.org)

Useful resources: 
* [Matplotlib Examples](https://matplotlib.org/stable/gallery/index.html)
* [Matplotlib Basics](https://matplotlib.org/stable/tutorials/introductory/usage.html)]
* [Pyplot Tutorial](https://matplotlib.org/stable/tutorials/introductory/pyplot.html)
* [Matplotlib documentation](https://matplotlib.org/stable/api/index.html)
* [Matplotlib Pyplot Module documentation](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.html#module-matplotlib.pyplot)


There are essentially two ways to use Matplotlib:

* Explicitly create _Figures_ and _Axes_, and call methods on them (the "object-oriented (OO) style").
* Rely on _pyplot_ to automatically create and manage the _Figures_ and _Axes_, and use _pyplot_ functions for plotting.

To load Matplotlib and Pyplot, we enter the following import commands in a code cell:

**import numpy as np**<br>
**import matplotlib as mpl**<br>
**import matplotlib.pyplot as plt** 

Some basic Matplotlib Pyplot functions: 
| Functions | Description |
| :-: | :-- |
| **Relational Plots** |  |
| [plt.scatter()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.scatter.html) | Plotting  _y vs. x_ as scatter plot with varying markers size/color. |
| [pd.df.plot.scatter()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.scatter.html) |   |
| [plt.plot()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html) | Plotting _y vs. x_, as lines or markers  |
| [pd.df.plot.line](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.line.html) |   |
| [plt.hlines()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.hlines.html) | Plot horizontal lines |
| [plt.vlines()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.vlines.html) | Plot vertical lines |
| **Distribution Plot** |   |
| [plt.hist()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.hist.html) | Plot a histogram |
| [pd.df.plot.hist()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.hist.html) |  |
| [pd.df.plot.kde()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.kde.html) | Generate Kernel Density Estimate plot using Gaussian kernels. |
| **Categorical Plots** |   |
| [plt.boxplot()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.boxplot.html) | Draw a box and whisker plot |
| [pd.df.plot.box](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.box.html) | |
| [pd.df.plot.boxplot()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.boxplot.html) |   |
| [plt.bar()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.bar.html) | Make a bar plot |
| [pd.df.plot.bar()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.bar.html) | |
| [plt.violinplot()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.violinplot.html) | Make a violinplot |
| **Multiplot Grids** |    |
| [plt.subplots()](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplots.html) | Creates a figure and a set of subplots |

[See Pyplot full list of functions](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.html).

***

### Seaborn

The [Seaborn Library](https://seaborn.pydata.org/examples/index.html) is based on the general visualization library [Matplotlib](https://matplotlib.org/stable/gallery/index). Seaborn makes visualization of a dataset statistical properties more easier to use.

Useful resources:

* [Seaborn Examples](https://seaborn.pydata.org/examples/index.html)
* [Seaborn Tutorial](https://seaborn.pydata.org/tutorial.html)
* [Seaborn Documentation](https://seaborn.pydata.org/api.html)

To load Seaborn into our working memory, we include the following command into the beginning of the code:

**import seaborn as sns**<br>

There are [several types of graphics that we can produce with Seaborn](https://seaborn.pydata.org/api.html), we will only show a small set of them.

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
| [sns.jointplot()](https://seaborn.pydata.org/generated/seaborn.jointplot.html#seaborn.jointplot) | Draw a plot of two variables with bivariate and univariate graphs |

[More information about Seaborn functions](https://seaborn.pydata.org/api.html)

***

### Plotnine

The Plotnine library 

***

### General References

* [Altair documentation](https://altair-viz.github.io/user_guide/API.html)
* [Bokeh documentation](https://docs.bokeh.org/en/latest/docs/reference.html)
* [Matplotlib documentation](https://matplotlib.org/stable/api/index.html)
* [Matplotlib Pyplot Module](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.html#module-matplotlib.pyplot)
* [Plotly Documentation](https://plotly.com/python-api-reference/)
* [Plotnine documentation](https://plotnine.readthedocs.io/en/stable/api.html)
* [Seaborn Documentation](https://seaborn.pydata.org/api.html) 


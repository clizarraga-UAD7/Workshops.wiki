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
* [**Ggplot**](https://github.com/yhat/ggpy). Ggplot is a Python implementation of the grammar of graphics [ggplot2](https://ggplot2.tidyverse.org). Ggplot is not necessary a feature by feature equivalent of ggplot2, but does have some overlap. 
* [**HoloViews**](https://holoviews.org). HoloViews is an [open-source](https://github.com/holoviz/holoviews/blob/main/LICENSE.txt) Python library designed to make data analysis and visualization seamless and simple.
* [**Matplotlib**](https://matplotlib.org/stable/index.html). Matplotlib is a comprehensive library for creating static, animated, and interactive visualizations in Python.
* [**Plotly**](https://plotly.com/python/). Plotly's Python graphing library makes interactive, publication-quality graphs.
* [**Plotnine**](https://plotnine.readthedocs.io/en/stable/index.html). plotnine is an implementation of a grammar of graphics in Python, it is based on [ggplot2](https://ggplot2.tidyverse.org) used in R programming language.
* [**Seaborn**](https://seaborn.pydata.org). Seaborn is a Python data visualization library based on Matplotlib. It provides a high-level interface for drawing attractive and informative statistical graphics.

***

### Matplotlib Color Tables and Color Maps

Matplotlib comes with a series of [color tables](https://matplotlib.org/stable/gallery/color/named_colors.html) and [colormap options](https://matplotlib.org/stable/tutorials/colors/colormaps.html). You can try different options and select one that suits your needs. 

You can also use different online color map tools, like [Colorbrewer2.org](https://colorbrewer2.org/) or [Paletton.com](https://paletton.com/) to guide you in selecting a color map.

You could also enhance your plots by adding different line types, data markers or shapes.

***

### Pandas Plot

Pandas does include a set of basic plot functions for analyzing a dataframe. We will show more options to supplement our graphics, 

Please remember that, we need to load the Pandas Library before using it by including the command in a code cell:

**import pandas as pd**<br>

So far we may have come across some of these: 

| Functions | Description |
| :-: | :-- |
| **Relational Plots** |  |
| [pd.df.plot.line](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.line.html) | Simple (x,y) plot  |
| [pd.df.plot.scatter()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.scatter.html) | Plotting  _y vs. x_ as scatter plot  |
| **Distribution Plot** |   |
| [pd.df.plot.hist()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.hist.html) | Plot a histogram |
| [pd.df.hist()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.hist.html) |   |
| [pd.df.plot.kde()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.kde.html) | Generate Kernel Density Estimate plot using Gaussian kernels. |
| [pd.df.plot.hexbin()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.hexbin.html#) | Hexagonal bin distribution plot |
| **Categorical Plots** |   |
| [pd.df.plot.box](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.box.html) | Draw a box and whisker plot |
| [pd.df.boxplot()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.boxplot.html) |   |
| [pd.plotting.boxplot()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.plotting.boxplot.html) |  |
| [pd.df.plot.bar()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.plot.bar.html) | Make a bar plot |
| **Multiplot Grids** |    |
| [pd.plotting.scatter_matrix](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.plotting.scatter_matrix.html) | A matrix of scatter plots |

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Info_black.png/240px-Info_black.png" width="48">[Please see more plotting information with Pandas](https://pandas.pydata.org/pandas-docs/stable/reference/plotting.html)
 
***

### Matplotlib

<img src="https://raw.githubusercontent.com/clizarraga-UAD7/ProjectX/main/Images/anatomy.webp" width="840">

**Anatomy of a Matplotlib figure.** (Image credit Matplotlib.org)

Useful resources: 
* [Matplotlib Examples](https://matplotlib.org/stable/gallery/index.html)
* [Matplotlib Basics](https://matplotlib.org/stable/tutorials/introductory/usage.html)
* [Pyplot Tutorial](https://matplotlib.org/stable/tutorials/introductory/pyplot.html)
* [Matplotlib documentation](https://matplotlib.org/stable/api/index.html)
* [Matplotlib Pyplot Module documentation](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.html#module-matplotlib.pyplot)
* [Matplotlib Cheat Sheets](https://matplotlib.org/cheatsheets/)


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

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Info_black.png/240px-Info_black.png" width="48"> [See Pyplot full list of functions](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.html).

***

### Seaborn

The [Seaborn Library](https://seaborn.pydata.org/examples/index.html) is based on the general visualization library [Matplotlib](https://matplotlib.org/stable/gallery/index). Seaborn makes visualization of a dataset statistical properties more easier to use.

Useful resources:

* [Seaborn Examples](https://seaborn.pydata.org/examples/index.html)
* [Seaborn Tutorial](https://seaborn.pydata.org/tutorial.html)
* [Seaborn Documentation](https://seaborn.pydata.org/api.html)
* [Seaborn Cheat Sheet - Kaggle](https://www.kaggle.com/code/nageshsingh/cheat-sheet-seaborn-charts/notebook)
* [Seaborn Cheat Sheet](http://datacamp-community-prod.s3.amazonaws.com/263130e2-2c92-4348-a356-9ed9b5034247)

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

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Info_black.png/240px-Info_black.png" width="48">[More information about Seaborn functions](https://seaborn.pydata.org/api.html)

***

### Plotnine

The Plotnine library 

[Plotnine](https://plotnine.readthedocs.io/en/stable/gallery.html) is a Python data visualizations library that mimics the [ggplot2](https://ggplot2.tidyverse.org) library of R programming. It was designed to keep R programming users in mind to let them use the same interface to develop charts in Python. The ggplot2 is based on the concept of grammar of graphics.

Useful resources:

* [Plotnine Gallery](https://plotnine.readthedocs.io/en/stable/gallery.html)
* [Plotnine Tutorials](https://plotnine.readthedocs.io/en/stable/tutorials.html)
* [Plotnine documentation](https://plotnine.readthedocs.io/en/stable/api.html)
* [Ggplot2 Cheat Sheet](https://github.com/rstudio/cheatsheets/blob/main/data-visualization-2.1.pdf)


To load the Plotnine library to the working memory environment, insert the following command in a code cell. 

**import plotting as p9**<br>

Plotnine has several plotting functions, we will only mention some.


| Function | Description |
| :-:      | :--         |
| **Relational Plots** |     |
| [p9.geoms.geom_jitter()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.geoms.geom_jitter.html#plotnine.geoms.geom_jitter) | Scatter plot with points jittered to reduce overplotting |
| [p9.geoms.geom_point()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.geoms.geom_point.html#plotnine.geoms.geom_point) | Plot points (Scatter plot) |
| [p9.geoms.geom_line()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.geoms.geom_line.html#plotnine.geoms.geom_line) | Connected points |
| [p9.geoms.geom_hline()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.geoms.geom_hline.html#plotnine.geoms.geom_hline) | Horizontal line |
| [p9.geoms.geom_vline()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.geoms.geom_vline.html#plotnine.geoms.geom_vline) | Vertical line |
| **Distribution Plots** |  |
| [p9.geoms.geom_histogram()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.geoms.geom_histogram.html#plotnine.geoms.geom_histogram) | Histogram |
| [p9.geoms.geom_density()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.geoms.geom_density.html#plotnine.geoms.geom_density) | Smooth density estimate | 
| **Categorical Plots** |  |
| [p9.geoms.geom_boxplot()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.geoms.geom_boxplot.html#plotnine.geoms.geom_boxplot) |  Box and whiskers plot | 
| [p9.geoms.geom_violin()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.geoms.geom_violin.html#plotnine.geoms.geom_violin) | Violin plot |
| [p9.geoms.geom_bar()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.geoms.geom_bar.html#plotnine.geoms.geom_bar) | Bar plot |
| [p9.geoms.geom_col()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.geoms.geom_col.html#plotnine.geoms.geom_col) | Bar plot based on the x-axis |
| **Matrix Plots** | |
| [p9.geoms.geom_bin2d()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.geoms.geom_bin2d.html#plotnine.geoms.geom_bin2d) | 2D-bins counts Heatmap |
| **Multiplot grids** |  |
| [p9.facets.facet_grid()](https://plotnine.readthedocs.io/en/stable/generated/plotnine.facets.facet_grid.html#plotnine.facets.facet_grid) | Wrap 1D Panels onto 2D surface  |

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Info_black.png/240px-Info_black.png" width="48">[More information about Plotnine functions](https://plotnine.readthedocs.io/en/stable/api.html#).

***

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Info_black.png/240px-Info_black.png" width="48">[**Jupyter Notebook related with this workshop**](https://github.com/clizarraga-UAD7/Notebooks/blob/main/Data_Visualization_with_Python2.ipynb)

***

### <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Info_black.png/240px-Info_black.png" width="48"> General References

* [Altair documentation](https://altair-viz.github.io/user_guide/API.html)
* [Bokeh documentation](https://docs.bokeh.org/en/latest/docs/reference.html)
* [Matplotlib documentation](https://matplotlib.org/stable/api/index.html)
* [Matplotlib Pyplot Module](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.html#module-matplotlib.pyplot)
* [Plotly Documentation](https://plotly.com/python-api-reference/)
* [Plotnine documentation](https://plotnine.readthedocs.io/en/stable/api.html)
* [Seaborn Documentation](https://seaborn.pydata.org/api.html) 

#### More on Data Visualization

* [Data Visualization. A practical introduction](https://socviz.co/index.html). Kieran Healy.
* [Fundamentals of Data Visualization](https://clauswilke.com/dataviz/). Claus O. Wilke.
* [The misuse of colour in science communication](https://www.nature.com/articles/s41467-020-19160-7.pdf). Fabio Crameri, Grace E. Shephard and Philip J. Heron.

***

Created: 04/04/2022 (C. Lizárraga);
Last Update: 03/16/2023 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)


 
![Jupyter Project](https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/Jupyter_logo.svg/207px-Jupyter_logo.svg.png)
(Image Credit: Wikimedia Foundation, CC)
 
**(URL: [https://github.com/clizarraga-UAD7/Workshops/wiki/Jupyter-Notebooks](https://github.com/clizarraga-UAD7/Workshops/wiki/Jupyter-Notebooks))**
## Getting started with Jupyter Notebooks: A Python Programming Environment for Data Analysis and Modeling.

***

There are multiple scientific [programming environments](https://en.wikipedia.org/wiki/Integrated_development_environment) for carrying out [data analysis](https://en.wikipedia.org/wiki/Data_analysis) and [modeling](https://en.wikipedia.org/wiki/Data_modeling). [Python](https://en.wikipedia.org/wiki/Python_(programming_language)) is one of the [top rated](https://www.tiobe.com/tiobe-index/) general-purpose [programming language](https://en.wikipedia.org/wiki/Programming_language) and widely used in [Data Science](https://en.wikipedia.org/wiki/Data_science). Using Python with a [Jupyter Notebook](https://en.wikipedia.org/wiki/Project_Jupyter#Jupyter_Notebook), provides an efficient way of presenting the input code and the results, offering a reproducible interactive computing environment as well as an explainable technical document for readers to follow.  In this workshop, participants will use a Python programming environment based on Jupyter Notebooks for performing [data analytics](https://en.wikipedia.org/wiki/Analytics) and [data visualization](https://en.wikipedia.org/wiki/Data_visualization).  

**Learning objectives**

* List of offline and online Jupyter Notebooks that support Python programming. 

* Understand how to run and start a Jupyter Notebook session. 

* Describe the Jupyter Notebooks user interface. 

* Identify main Python general libraries and their purpose.  

* Demonstrate how to read data files into Jupyter using the [Pandas library](https://en.wikipedia.org/wiki/Pandas_(software)). 

* Try out [NumPy library](https://en.wikipedia.org/wiki/NumPy) for numerical/mathematical functions. 

* Show the use of [SciPy library ](https://en.wikipedia.org/wiki/SciPy) for scientific computing capabilities. 

* Exhibit the use of [Matplotlib](https://en.wikipedia.org/wiki/Matplotlib) and [Seaborn](https://seaborn.pydata.org) visualization libraries to make simple data plots. 

* Indicate how to save a Jupyter Notebook and end your Jupyter session. 

<a href="https://docs.google.com/presentation/d/1k-SBPxEAESz7K3wyZVZyVfG_UO4W6Y8VOD1lLuFghTE/edit?usp=sharing" target="_blank">Please see the Slides of the Workshop</a>
***

**What are Jupyter Notebooks?**

Jupyter Notebooks is a product of the [Jupyter Project](https://jupyter.org), which is a community dedicated to produce open-source interactive development environment for science and the scientific computing supporting a group of programming languages, mainly [Julia](https://julialang.org), [Python](https://www.python.org) and [R](https://www.r-project.org). Today, there is a community of [150+](https://github.com/jupyter/jupyter/wiki/Jupyter-kernels) options of programming languages that run on Jupyter Notebooks. 

<img src="https://jupyter.org/assets/homepage/labpreview.webp" width="512">

**In what sort of Applications are Jupyter Notebooks being used?**

You can find a wide variety of [scientific applications](https://github.com/jupyter/jupyter/wiki) where Jupyter Notebooks are being used:
* Artificial Intelligence and Machine Learning
* Biology, Chemistry and Physics
* Earth Sciences and Geospatial Analysis
* Economics and Finance
* Linguistics, Natural Language Processing and Text Mining
* Mathematics and Statistics
* Psychology and Neurosciences
* Signal, Sound and Video Analysis
* Many other... 

Jupyter Notebooks is composed of two types of cells. A **Code cell**, where the user inputs segments of code, and a **Text cell**, where the user can input text segments enhanced with [Markdown Language](https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Working%20With%20Markdown%20Cells.html).  

The next generation of Jupyter Notebooks has been named **Jupyter Lab**, which is the one used now, even when people refer to it as a Jupyter Notebook (See [**Jupyter Lab Documentation**](https://jupyterlab.readthedocs.io/en/stable/index.html))

***

## Jupyter Notebook origins. 

[Jupyter Notebooks](https://jupyter.org) started as [IPython Notebooks](https://ipython.org/notebook.html) back in 2011, and became the [Jupyter Project](https://jupyter.org) in 2015. Initially it was designed by [Fernando Perez](http://fperez.org) from UC Berkeley around 2001, when he tried to replicate a [Wolfram Mathematica Notebook](https://www.wolfram.com/featureset/notebooks/) from Wolfram ([Mathematica Notebook Examples](https://notebookarchive.org)).

There are other Notebooks that are used for more special programming environments:
* [BeakerX](http://beakerx.com). BeakerX is a collection of kernels and extensions to the Jupyter interactive computing environment.
BeakerX supports [Java Virtual Machine](https://www.oracle.com/java/), [Python](https://www.python.org) and [JavaScript](https://developer.mozilla.org/en-US/docs/Web/javascript). Also it supports [Groovy](https://groovy-lang.org), [Scala](https://scala-lang.org), [Clojure](https://clojure.org), [Kotlin](https://kotlinlang.org), [Java](https://www.oracle.com/java/), and [SQL](https://en.wikipedia.org/wiki/SQL).
* [Apache Zeppelin](https://zeppelin.apache.org). Is web-based multipurpose notebook designed for big data computing environments. It supports programming languages: [Apache Spark](https://spark.apache.org), [Apache Flink](https://flink.apache.org), [Python](https://www.python.org), [R](https://www.r-project.org), [JDBC](https://www.ibm.com/docs/en/informix-servers/12.10?topic=started-what-is-jdbc), [Markdown Language](https://about.gitlab.com/handbook/markdown-guide/) and [Shell Scripts](https://www.howtogeek.com/67469/the-beginners-guide-to-shell-scripting-the-basics/).


***

## Jupyter Notebooks on local computer.

If desired to work locally on a computer, there several options for installing Jupyter Notebooks. We mention two of them.

**First method:** [Anaconda Python](https://www.anaconda.com/). After downloading and installing it. From a terminal window run the command `jupyter lab`. 
A new tab browser will open with Jupyter. Any new desired package that is not installed, can be installed via the [`conda install` command](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html) using a Command Line Interfase (_i.e._ terminal window).
  
**Second method:** [Jupyter SciPy Notebook - Docker image](https://hub.docker.com/r/jupyter/scipy-notebook/tags). This is a basic Jupyter Notebook with Python common libraries installed. Prior, you need to install [Docker Desktop](https://www.docker.com/products/docker-desktop/) if you don't have it already. Then from a terminal, you need to download the latest Jupyter Notebook with SciPy installed from [DockerHub](https://hub.docker.com). To do this, in the terminal run the command:
```
docker pull jupyter/scipy-notebook:latest
```
You will see that it is downloading a series of different software layers that compose the Docker image. 

After downloading the desired image, in your computer, go to your desired working directory. The next step is to launch a Docker container  by running:
```
docker run -it --rm -v "${PWD}":/home/jovyan/work -p 8888:8888 jupyter/scipy-notebook
```
Your files will be stored in whatever local directory from where you launched the Docker container. You can find more information about [Docker containers](https://github.com/clizarraga-UAD7/Workshops/wiki/Introduction-to-Docker) in these notes.

Then open a new browser tab with URL: `localhost:8888`. It will ask you for a token, go and copy the series of 48 characters that appear after `token=`. Or simply copy the URL included in the running terminal, similar to this `http://127.0.0.1:8888/lab?token=7d5a143bfe924787eba5e20110407204854bc7664fa8f1d4` and paste it into a new browser.

There are several options of [Docker images of Jupyter Notebooks](https://hub.docker.com/u/jupyter). The Docker image jupyter-scipy-notebook has a size of 948MB, and has an Ubuntu OS underneath. 

The [Jupyter Datascience Notebook - Docker Image](https://hub.docker.com/r/jupyter/datascience-notebook/tags) has a larger size of 1.49GB. It includes Python, R and Julia programming language options.   


## Available online Jupyter Notebook programming environments. 

There are several cloud-based options for using Jupyter Notebooks via the web browser, which need no installation or configuration.

**Open Platforms Use:**
* [Google Colab](https://colab.research.google.com). [ [Getting Started](https://colab.research.google.com/#scrollTo=GJBs_flRovLc) ].
* [MyBinder](https://mybinder.org). [ [Getting Started](https://github.com/alan-turing-institute/the-turing-way/blob/main/workshops/boost-research-reproducibility-binder/workshop-presentations/zero-to-binder-python.md) ].

**Reserved to University of Arizona users:**
* [Cyverse.Org](https://cyverse.org). Cyberinfrastructure support for Life Science research, National Science Foundation. 
* [UA HPC](https://public.confluence.arizona.edu/display/UAHPC/HPC+Documentation). University of Arizona High Performance Computing.

***

![Python Libraries](https://github.com/clizarraga-UAD7/LearningResources/blob/main/PythonLibraries.png?raw=true)

## Main libraries used in Python.

Python has a collection of Libraries that are used in data analysis and modeling.

* [NumPy](https://numpy.org). Is the basic Library for scientific computing with Python, it includes all mathematical functions, random number generators, linear algebra tools, Fourier transforms, and more. [ [NumPy Tutorials](https://numpy.org/learn/) | [NumPy User Guide](https://numpy.org/doc/stable/user/index.html) ].

* [Pandas](https://pandas.pydata.org). It is used as a data manipulation and analysis tool. [ [Pandas Tutorial](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html) | [Pandas User Guide](https://pandas.pydata.org/docs/user_guide/index.html) ].

* [Matplotlib](https://matplotlib.org). Is a complete library for creating data visualizations. [ [Matplotlib Tutorials](https://matplotlib.org/stable/tutorials/index) | [Matplotlib User Guide](https://matplotlib.org/stable/users/index.html) | [Matplotlib Example Gallery](https://matplotlib.org/stable/gallery/index.html) ].

* [Seaborn](https://seaborn.pydata.org). Is statistical visualization library based on Matplotlib. [ [Seaborn Tutorial](https://seaborn.pydata.org/tutorial.html) | [Seaborn Example Gallery](https://seaborn.pydata.org/examples/index.html) ].

* [SciPy](https://scipy.org). Is a collection of algorithms for numerical computing. [ [SciPy User Guide](https://scipy.github.io/devdocs/tutorial/index.html#user-guide) | [SciPy Cookbook](https://scipy-cookbook.readthedocs.io) ].

* [Scikit-Learn](https://scikit-learn.org/stable/). Is the collection of Machine Learning algorithms in Python. [ [Scikit-Learn User Guide](https://scikit-learn.org/stable/user_guide.html) | [Scikit-Learn Examples](https://scikit-learn.org/stable/auto_examples/index.html) ].

* [Scikit-Image](https://scikit-image.org). A collection of algorithms for image processing. 

* [Natural Language Toolkit - NLTK](https://www.nltk.org) [ [NLTK Book](https://www.nltk.org/book/) | [NLTK Examples](https://www.nltk.org/howto.html)]
* [Hugging Face](https://huggingface.co). A Machine Learning Library. [[Documentation](https://huggingface.co/docs)]

* More available Python Libraries: [PyPi - Python Packages Index](https://pypi.org) | [Anaconda Packages](https://anaconda.org/anaconda/repo)

**Other specialized Machine Learning Libraries in Python.**

The development of special applications of big data analysis in machine learning modeling, is very dynamic. There is algo a large set of libraries, which we only mention a few. 
* [TensorFlow 2](https://www.tensorflow.org). [ [TensorFlow 2 Overview](https://www.tensorflow.org/overview) ].
* [Keras](https://keras.io). [ [Keras Overview](https://keras.io/about/#keras-amp-tensorflow-2) ].
* [PyTorch](https://pytorch.org). [ [PyTorch Tutorials](https://pytorch.org/tutorials/) ].
* [More...]


***

## Jupyter Notebook Examples.

You can download the following Notebooks to your Google Colab session, to follow the tutorial and do the proposed exercises found there.  

* [Basic introduction to Python](https://github.com/clizarraga-UAD7/Notebooks/blob/main/Intro_to_Python.ipynb)
* [NumPy Basic Tutorial](https://github.com/clizarraga-UAD7/Notebooks/blob/main/NumPy_BasicTutorial.ipynb).
* [Reading data files in Jupyter Notebooks](https://github.com/clizarraga-UAD7/Notebooks/blob/main/ReadingDataFiles.ipynb)
* [More examples](https://github.com/jupyter/jupyter/wiki#introductory-tutorials)
* [Examples from Python Data Science Handbook](https://github.com/jakevdp/PythonDataScienceHandbook/tree/master/notebooks). Jake VanderPlas.

***
## Known datasets.

There are many sources of popular datasets used for learning Data Analysis in Python. 

* [Google Dataset Search](https://datasetsearch.research.google.com)
* [Kaggle](https://www.kaggle.com/datasets)
* [Papers with Code](https://paperswithcode.com/datasets)
* [University of California at Irvine](https://archive-beta.ics.uci.edu/ml/datasets)
* [US Census Bureau](https://www.census.gov/data/datasets.html)
* [US Data.Gov](https://www.data.gov)

More datasets: [Kdnuggets: Complete Collection of Data Repositories (Part 1)](https://www.kdnuggets.com/2022/04/complete-collection-data-repositories-part-1.html)

## Built-in datasets in Python

Some libraries in Python come with a collection of datasets that help us practice data analysis. 

* [pydataset](https://github.com/iamaziz/PyDataset): Package with 700+ datasets,
* [seaborn](https://seaborn.pydata.org/): Data Visualization package,
* [sklearn](https://scikit-learn.org/stable/index.html): Machine Learning package,
* [statsmodel](https://www.statsmodels.org/stable/index.html): Statistical Model package
* [nltk](https://www.nltk.org/): Natural Language Tool Kit package.

For example, the `pydataset`library:
```
# Install pydataset package (if not installed)
!pip install pydataset
# Import package
from pydataset import data
# Check out datasets
data()
```

```
	dataset_id	title
0	AirPassengers	Monthly Airline Passenger Numbers 1949-1960
1	BJsales	Sales Data with Leading Indicator
2	BOD	Biochemical Oxygen Demand
3	Formaldehyde	Determination of Formaldehyde
4	HairEyeColor	Hair and Eye Color of Statistics Students
...	...	...
752	VerbAgg	Verbal Aggression item responses
753	cake	Breakage Angle of Chocolate Cakes
754	cbpp	Contagious bovine pleuropneumonia
755	grouseticks	Data on red grouse ticks from Elston et al. 2001
756	sleepstudy	Reaction times in a sleep deprivation study

```

```
# Load as a dataframe
df = data('iris')
df.head(n=25)
```

Using `seaborn` datasets:

```
# Import seaborn
import seaborn as sns# Check out available datasets
print(sns.get_dataset_names())

```

```
['anagrams', 'anscombe', 'attention', 'brain_networks', 'car_crashes', 'diamonds', 'dots', 'dowjones', 'exercise', 'flights', 'fmri', 'geyser', 'glue', 'healthexp', 'iris', 'mpg', 'penguins', 'planets', 'seaice', 'taxis', 'tips', 'titanic']
```

***

### Python Cheat Sheets.

* [Jupyter Notebook](http://datacamp-community-prod.s3.amazonaws.com/21fdc814-3f08-4aa9-90fa-247eedefd655)
* [Python Basics](https://datacamp-community-prod.s3.amazonaws.com/0eff0330-e87d-4c34-88d5-73e80cb955f2) 
* [NumPy](https://datacamp-community-prod.s3.amazonaws.com/ba1fe95a-8b70-4d2f-95b0-bc954e9071b0)
* [SciPy](https://datacamp-community-prod.s3.amazonaws.com/dfdb6d58-e044-4b38-bab3-5de0b825909b)

***

## General References

* [Python NumPy Tutorial](https://cs231n.github.io/python-numpy-tutorial/). Justin Johnson. CS231n: Deep Learning for Computer Vision. Stanford University. 
* [NumPy Illustrated: A visual guide to NumPy. ](https://betterprogramming.pub/numpy-illustrated-the-visual-guide-to-numpy-3b1d4976de1d). Lev Maximov. 
* [Python for Data Analysis, 3rd. Edition](https://wesmckinney.com/book/). Wes McKinney (O'Reilly Media, 2021).
* [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/). Jake VanderPlas (O'Reilly Media, 2016).
* [Google Colab Tips](https://amitness.com/2020/06/google-colaboratory-tips/). [Amit Chaudhary](https://amitness.com/)
* [VSCode on Google Colab](https://amitness.com/vscode-on-colab/). [Amit Chaudhary](https://amitness.com/) 

**Extra:** 
* [Nbtutor](https://github.com/lgpage/nbtutor). Visualize Python code execution (line-by-line) in Jupyter Notebooks. 
* [Create a presentation from a Jupyter Notebook](https://mljar.com/blog/jupyter-notebook-presentation/). Aleksandra Płońska, Piotr Płoński.
More on the [Data Science Learning Resources Wiki](https://github.com/ua-data7/LearningResources/wiki)

***


Created: 01/22/2022 (C. Lizarraga); 
Last update: 10/04/2022 (C. Lizarraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)

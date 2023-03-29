## Time Series Analysis 

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/32/Air_Passenger_numbers_from_1949_to_1961.jpg/640px-Air_Passenger_numbers_from_1949_to_1961.jpg" width=640>

***
Low-code time series analysis refers to using low-code platforms to perform analysis and modeling of time series data. Time series data refers to data that is collected over time, such as stock prices, temperature readings, or web traffic.

Low-code platforms provide a visual interface for creating and deploying applications without the need for traditional programming skills. In the context of time series analysis, a low-code platform can provide tools for importing and manipulating time series data, as well as building predictive models based on that data.
***

## Best-known Python libraries for Time Series Analysis

There are several Python libraries available for Time Series Analysis. Here are some of the most popular ones:

* [Statsmodels](https://www.statsmodels.org/stable/index.html) is a general-purpose statistics library that includes modules for time series analysis (`tsa`, `ARIMA`, `SARIMA`).

* [Pandas](https://pandas.pydata.org) is a data analysis library that includes a module for time series analysis.

* [Scikit-learn](https://scikit-learn.org/stable/) is a machine learning library that includes a module for time series analysis.

* [sktime](https://github.com/sktime/sktime) is a library for time series analysis in Python. It provides a unified interface for multiple time series learning tasks. Currently, this includes time series classification, regression, clustering, annotation, and forecasting. It comes with [time series algorithms](https://www.sktime.net/en/stable/estimator_overview.html) and [scikit-learn](https://scikit-learn.org/stable/) compatible tools to build, tune and validate time series models.

* [pmdarima](https://github.com/alkaline-ml/pmdarima) (originally pyramid-Arima, for the anagram of 'py' + 'Arima') is a statistical library designed to fill the void in Python's time series analysis capabilities. Pmdarima wraps [statsmodels](https://github.com/statsmodels/statsmodels/blob/master/statsmodels) under the hood, but is designed with an interface that's familiar to users coming from a scikit-learn background.

* [tsfresh](https://github.com/blue-yonder/tsfresh) (Time Series Feature extraction based on scalable hypothesis tests), the package provides systematic time-series feature extraction by combining established algorithms from statistics, time-series analysis, signal processing, and nonlinear dynamics with a robust feature selection algorithm.

* [PyFlux](https://pyflux.readthedocs.io/en/latest/) is a time series analysis library specifically designed for forecasting.

* [TensorFlow](https://www.tensorflow.org/tutorials/structured_data/time_series) is a machine learning library that includes a module for time series analysis.

* [Prophet](https://github.com/facebook/prophet): This is a forecasting library developed by Facebook that provides tools for time-series analysis and forecasting. It has several built-in models for trend analysis, seasonality, and growth, as well as functions for time-series visualization.

* [statsforecast](https://nixtla.github.io/statsforecast/) offers a collection of popular univariate time series forecasting models optimized for high performance and scalability.


These libraries offer a variety of features for time series analysis, including:

- Data import and export
- Data cleaning and preprocessing
- Time series modeling
- Time series forecasting
- Time series visualization

The choice of which library to use will depend on the specific needs of the project. For example, if the project requires a lot of data cleaning and preprocessing, then _Pandas_ or _Scikit-learn_ may be a good choice. If the project involves a lot of time series modeling and forecasting, then _PyFlux_ or _TensorFlow_ may be a good choice.

There are many other libraries available for time-series analysis in Python, but these are some of the most popular and widely used ones.

***

## Low-code libraries for Time Series Analysis. 

There are several low-code Python libraries available for Time Series Analysis. Here are some of the most popular ones:

* [PyCaret Time Series](https://pycaret.gitbook.io/docs/learn-pycaret/official-blog/time-series-101-for-beginners): This is a low-code library for time series forecasting and anomaly detection. It provides a simple and intuitive interface for working with time-series data and includes several built-in models for forecasting and anomaly detection.

* [Darts](https://unit8co.github.io/darts/README.html#): This is a Python library for user-friendly forecasting and anomaly detection on time series. It contains a variety of models, from classics such as ARIMA to deep neural networks.

* [Streamlit Prophet](https://blog.streamlit.io/forecasting-with-streamlit-prophet/): This is a low-code library for building interactive data visualizations, including time-series data. It provides a simple and intuitive interface for building web applications and includes several built-in components for creating charts, tables, and forms.

These low-code libraries can significantly speed up the process of building time-series analysis applications, and make it easier for non-experts to work with time-series data.




***

## References

* [Top Python libraries for Time Series Analysis in 2022](https://moez-62905.medium.com/top-python-libraries-for-time-series-analysis-in-2022-eebe95913085). Moez Ali, Medium. 
* [Time Series 101 - For beginners with PyCaret](https://pycaret.gitbook.io/docs/learn-pycaret/official-blog/time-series-101-for-beginners). 

***

Created: 03/27/2023 (C. Lizárraga); 
Last update: 03/29/2023 (C. Lizárraga)

<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)

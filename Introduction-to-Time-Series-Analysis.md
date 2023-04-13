## Time Series 

<img src="https://upload.wikimedia.org/wikipedia/commons/7/77/Random-data-plus-trend-r2.png" width=640>

***

[... _from Wikipedia article_](https://en.wikipedia.org/wiki/Time_series)

In mathematics, a [time series](https://en.wikipedia.org/wiki/Time_series) is a series of [data points](https://en.wikipedia.org/wiki/Unit_of_observation#Data_point) indexed in time order. Most commonly, a time series is a [sequence](https://en.wikipedia.org/wiki/Sequence) taken at successive equally spaced points in time. Thus it is a sequence of [discrete-time](https://en.wikipedia.org/wiki/Discrete_time_and_continuous_time) data. Examples of time series are heights of [ocean tides](https://en.wikipedia.org/wiki/Tide), counts of [sunspots](https://en.wikipedia.org/wiki/Sunspot), and the daily closing value of the [Dow Jones Industrial Average](https://en.wikipedia.org/wiki/Dow_Jones_Industrial_Average).

A time series is very frequently plotted via a [run chart](https://en.wikipedia.org/wiki/Run_chart) (which is a temporal [line chart](https://en.wikipedia.org/wiki/Line_chart)). Time series are used in [statistics](https://en.wikipedia.org/wiki/Statistics), [signal processing](https://en.wikipedia.org/wiki/Signal_processing), [pattern recognition](https://en.wikipedia.org/wiki/Pattern_recognition), [econometrics](https://en.wikipedia.org/wiki/Econometrics), [mathematical finance](https://en.wikipedia.org/wiki/Mathematical_finance), [weather forecasting](https://en.wikipedia.org/wiki/Weather_forecasting), [earthquake prediction](https://en.wikipedia.org/wiki/Earthquake_prediction), [electroencephalography](https://en.wikipedia.org/wiki/Electroencephalography), [control engineering](https://en.wikipedia.org/wiki/Control_engineering), [astronomy](https://en.wikipedia.org/wiki/Astronomy), [communications engineering](https://en.wikipedia.org/wiki/Communications_engineering), and largely in any domain of applied [science](https://en.wikipedia.org/wiki/Applied_science) and [engineering](https://en.wikipedia.org/wiki/Engineering) which involves [temporal](https://en.wikipedia.org/wiki/Time) measurements.

Time series analysis comprises methods for analyzing time series data in order to extract meaningful statistics and other characteristics of the data. Time series forecasting is the use of a [model](https://en.wikipedia.org/wiki/Model_(abstract)) to predict future values based on previously observed values.

***

Time series analysis and forecasting is a branch of statistics that deals with analyzing and predicting the patterns and trends in time series data. 

Some of the main topics in time series analysis and forecasting include:

* Time series data: This topic covers the different types of time series data and how to collect, organize, and visualize them.
* [Time domain analysis](https://en.wikipedia.org/wiki/Time_domain): This topic covers the basic time domain techniques such as trend analysis, seasonality, and cyclical patterns.
* [Frequency domain analysis](https://en.wikipedia.org/wiki/Frequency_domain): This topic covers the Fourier analysis and other frequency domain techniques to explore and extract the hidden periodicities in time series data.
* [Stationarity and non-stationarity](https://en.wikipedia.org/wiki/Stationary_process): This topic covers the concepts of stationarity, non-stationarity, and how to test and transform time series data to meet the stationarity assumption.
* [Autocorrelation](https://en.wikipedia.org/wiki/Autocorrelation) and [cross-correlation](https://en.wikipedia.org/wiki/Cross-correlation): This topic covers the concepts of autocorrelation and cross-correlation functions and how to use them to detect and measure the relationship between lagged values of a time series.
* [Time series models](https://en.wikipedia.org/wiki/Time_series#Models): This topic covers the different types of time series models such as [ARIMA](https://en.wikipedia.org/wiki/Autoregressive_integrated_moving_average), [Seasonal ARIMA](https://machinelearningmastery.com/sarima-for-time-series-forecasting-in-python/), and [exponential smoothing models](https://en.wikipedia.org/wiki/Exponential_smoothing) and how to estimate and diagnose them.
* [Forecasting](https://en.wikipedia.org/wiki/Forecasting): This topic covers the various methods and techniques used for forecasting future values of a time series, such as [ARIMA](https://en.wikipedia.org/wiki/Autoregressive_integrated_moving_average), [exponential smoothing](https://en.wikipedia.org/wiki/Exponential_smoothing), and [neural network models](https://en.wikipedia.org/wiki/Neural_network).
* Model selection and validation: This topic covers the methods and techniques for selecting the best time series model for a particular data set and how to validate the performance of the selected model.
* [Multivariate time series analysis](https://en.wikipedia.org/wiki/Multivariate_random_variable): This topic covers the analysis of time series data that involve multiple variables, such as [VAR](https://en.wikipedia.org/wiki/Vector_autoregression) and [VECM](https://en.wikipedia.org/wiki/Error_correction_model) models.

Overall, time series analysis and forecasting is a vast and important area of study that has many practical applications in fields such as economics, finance, engineering, and environmental sciences.

***

### Best-known Python libraries for Time Series Analysis

There are several Python libraries available for Time Series Analysis. Here are some of the most popular ones:

* [Statsmodels](https://www.statsmodels.org/stable/index.html) is a general-purpose statistics library that includes modules for time series analysis. ([statsmodels.tsa](https://www.statsmodels.org/stable/tsa.html), [statsmodels.tsa.arima.model.ARIMA](https://www.statsmodels.org/dev/generated/statsmodels.tsa.arima.model.ARIMA.html))

* [StatsForecast](https://nixtla.github.io/statsforecast/). StatsForecast offers a collection of popular univariate time series forecasting models optimized for high performance and scalability.

* [Pandas](https://pandas.pydata.org) is a data analysis library that includes a module for [time series analysis]((https://pandas.pydata.org/docs/user_guide/timeseries.html)).

* [Scikit-learn](https://scikit-learn.org/stable/) is a machine learning library that includes a module for [time series analysis].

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

### Components of a Time Series

Before we begin describing time series, we describe a list of basic concepts:
* [Trend](https://en.wikipedia.org/wiki/Linear_trend_estimation): It refers to whether data values increase or decrease with time.

[<img src="https://gml.noaa.gov/webdata/ccgg/trends/co2_data_mlo.png" width=480>](https://gml.noaa.gov/ccgg/trends/)

* [Seasonality](https://en.wikipedia.org/wiki/Seasonality) and [cycles](https://en.wikipedia.org/wiki/Solar_cycle): Seasonality is a repeated behavior of data that occurs on the regular interval of time. It means that there are patterns that repeat themselves after some interval of the period then we call it seasonality.

[<img src="https://gml.noaa.gov/webdata/ccgg/trends/co2_trend_mlo.png" width=480>](https://gml.noaa.gov/ccgg/trends/)

The difference between _seasonality_ and _cycles_ is that _seasonality_ is always has a fixed and a known frequency. The _cycles_ also have rise and fall peaks but not a fixed frequency. The Solar cycle duration is nearly 11 years.

[<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/63/Solar_Cycle_25_prediction_and_progression.png/576px-Solar_Cycle_25_prediction_and_progression.png" width=480>](https://en.wikipedia.org/wiki/Solar_cycle_25)

* Variations and Irregularities. The variation and irregular patterns are not fixed frequency patterns and they are or short duration and non-repeating.

* [Stationary and Non-Stationary](https://en.wikipedia.org/wiki/Stationary_process). A stationary process has the property that the mean, variance and autocorrelation structure do not change over time. 

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e1/Stationarycomparison.png/480px-Stationarycomparison.png" width=480>

If the series is not stationary then we make the data to be stationary with some method or test.

### Rolling Statistics and Dickey-Fuller Test.

These two tests are performed to check the stationarity of the time series.

The Rolling statistics is that we check of [moving average](https://en.wikipedia.org/wiki/Moving_average) and moving variance of the series that it varies with time or not. It is a kind of visual type test result.

The [Dickey-Fuller test](https://en.wikipedia.org/wiki/Dickey%E2%80%93Fuller_test) is a type of hypothesis test in which the test statistic value is smaller than the p-value then we will reject the null hypothesis. The null hypothesis in this is time series is non-stationary.

### Differentiation and Decomposition

Differentiation and decomposition are two commonly used techniques in time series analysis:

[Differentiation](https://en.wikipedia.org/wiki/Autoregressive_integrated_moving_average#Differencing): It is the process of computing the differences between consecutive observations in a time series. The first difference is the difference between the second observation and the first observation, the second difference is the difference between the third observation and the second observation, and so on. Differentiation is used to remove the [trend](https://en.wikipedia.org/wiki/Linear_trend_estimation) and [seasonality](https://en.wikipedia.org/wiki/Seasonality) in a time series and make it stationary. A stationary time series has a constant mean and variance over time, which makes it easier to model and analyze.

[Decomposition](https://en.wikipedia.org/wiki/Decomposition_of_time_series): It is the process of separating a time series into its constituent parts, namely [trend](https://en.wikipedia.org/wiki/Linear_trend_estimation), [seasonality](https://en.wikipedia.org/wiki/Seasonal_adjustment), and residual (or noise). The trend is the long-term movement of the series, seasonality is the repeated patterns that occur over a fixed period, and the residual is the random fluctuations in the data. Decomposition is used to understand the underlying patterns and components of a time series and to forecast future values.


### Time-series Forecasting


#### Moving Averages

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/6d/Lissage_sinus_bruite_moyenne_glissante.svg/640px-Lissage_sinus_bruite_moyenne_glissante.svg.png" width=480>

In [statistics](https://en.wikipedia.org/wiki/Statistics), a moving average (rolling average or running average) is a calculation to analyze data points by creating a series of [averages](https://en.wikipedia.org/wiki/Average) of different subsets of the full data set. It is also called a moving mean (MM)[[1]](https://en.wikipedia.org/wiki/Moving_average#cite_note-1) or rolling mean and is a type of [finite impulse response](https://en.wikipedia.org/wiki/Finite_impulse_response) filter. Variations include: [simple](https://en.wikipedia.org/wiki/Moving_average#Simple_moving_average), [cumulative](https://en.wikipedia.org/wiki/Moving_average#Cumulative_moving_average), or [weighted](https://en.wikipedia.org/wiki/Moving_average#Weighted_moving_average) and the [exponential moving average](https://en.wikipedia.org/wiki/Exponential_smoothing) forms. 

#### The Moving Average Model

The [moving average model](https://en.wikipedia.org/wiki/Moving-average_model) in time series analysis smoothens the time series curve by computing the average of all the data points in a fixed-width sliding window and replacing those points with the computed value. The sliding window size (w) is fixed, and the window moves with a specified stride over the data, creating a new series from the average values.

Together with the [autoregressive (AR) model](https://en.wikipedia.org/wiki/Autoregressive_model), the moving-average model is a special case and key component of the more general [ARMA](https://en.wikipedia.org/wiki/Autoregressive%E2%80%93moving-average_model) and [ARIMA](https://en.wikipedia.org/wiki/Autoregressive_integrated_moving_average) models of [time series](https://en.wikipedia.org/wiki/Time_series), which have a more complicated stochastic structure. Contrary to the AR model, the finite [MA](https://en.wikipedia.org/wiki/Moving_average) model is always [stationary](https://en.wikipedia.org/wiki/Stationary_process).

The [ARIMA](https://en.wikipedia.org/wiki/Autoregressive_integrated_moving_average) method is similar to a linear regression equation where the prediction depends on the _(p,d,q)_ parameters of the ARIMA model. 

* _p_: is the number of [Auto-Regressive (AR)](https://en.wikipedia.org/wiki/Autoregressive_model) terms. For example, if _p=3_, the predictor for _y(t)_ will be the terms _y(t-1), y(t-2),_ and _y(t-3)_.
* _q_: is the order of the [Moving Average (MA)](https://en.wikipedia.org/wiki/Moving_average). For example, if _q=3_, the terms for estimating the predictor _y(t)_ will be the terms _y(t-1), y(t-2),_ and _y(t-3)_.
* _d_: is the number of differentiations to produce a stationary time series. 

To determine the values of _p_ and _q_, a graphic method can be used involving the following:
* The [Autocorrelation Function (ACF)](https://en.wikipedia.org/wiki/Autocorrelation), which compares the correlation between two consecutive values but with a lag.
* The [Partial Autocorrelation Function (PACF)](https://en.wikipedia.org/wiki/Partial_autocorrelation_function), which measures the association degree between _y(t)_ and _y(t-p)_.
 
The values of _p_ and _q_ are integer numbers, and they can be obtained from the plots of ACF and PACF. This happens when these graphs cross the _1.96 σ_ line, where _σ_ is the standard deviation. The crossing of ACF gives information about _q_ and the PACF gives the information about _p_.

We will work each case: the autoregression AR and moving averages MA and then integrate them in the ARIMA model. 

The [Akaike Information Criterion (AIC)](https://en.wikipedia.org/wiki/Akaike_information_criterion) will be used to select the best model. The best model is the one that has the lowest AIC value. 

After this, with the best ARIMA model, we will construct the Time Series Model (Tmax and Tmin).

If the time series has some seasonality component, then it is better to apply the [SARIMA](https://machinelearningmastery.com/sarima-for-time-series-forecasting-in-python/) model.

📝 The moving-average model should not be confused with the [moving average](https://en.wikipedia.org/wiki/Moving_average), a distinct concept despite some similarities.

#### SARIMA model

If there is seasonality visible in a time series dataset, a SARIMA (Seasonal ARIMA) model should be used. When applying an ARIMA model, we are ignoring seasonality and using only part of the information in the data. As a consequence, we are not making the best predictions possible.

SARIMA models include extra parameters related to the seasonal part. Indeed, we can see a SARIMA model as two ARIMA models combined: one dealing with non-seasonal part and another dealing with the seasonal part.

The _SARIMA(p,d,q)(P,D,Q,S)_ model has all the parameters described above (non-seasonal parameters) and P,D,Q,S that are the seasonal parameters, i.e.,

Non-seasonal orders

* _p_: Autoregressive order.
* _d_: Differencing order.
* _q_: Moving average order.

Seasonal orders

* _P_: Seasonal autoregressive order.
* _D_: Seasonal differencing order.
* _Q_: Seasonal moving average order
* _S_: Length of the seasonal cycle.

### ARIMA and SARIMAX

[ARIMA (Autoregressive Integrated Moving Average)](https://en.wikipedia.org/wiki/Autoregressive_integrated_moving_average) and [SARIMAX (Seasonal Autoregressive Integrated Moving Average with Exogenous Variables)](https://www.statsmodels.org/v0.13.0/examples/notebooks/generated/statespace_sarimax_stata.html) are both time series models used for forecasting. They both have their own advantages and are commonly used in different scenarios.

The advantages of ARIMA models include:

* Simplicity: ARIMA models are easy to understand and interpret, making them accessible to non-experts.
* Flexibility: ARIMA models can be used to model a wide variety of time series data, including non-seasonal and seasonal data.
* Stationarity: ARIMA models require that the time series data be stationary, which can help to improve the accuracy of the forecasts.

The advantages of SARIMAX models include:

* Incorporation of exogenous variables: SARIMAX models can incorporate external variables that may affect the time series being modeled, providing a more accurate forecast.
* Seasonality: SARIMAX models can handle seasonal time series data, which is common in many real-world applications.
* Robustness: SARIMAX models are generally robust to outliers and missing data, making them a good choice for modeling time series data with irregularities.

In summary, ARIMA models are useful for modeling non-seasonal time series data, while SARIMAX models are better suited for seasonal time series data that can be affected by external variables.





***

Please see the corresponding [Jupyter Notebook Example for Time Series Analysis](https://github.com/clizarraga-UAD7/Notebooks/blob/main/IntroTimeSeriesAnalysis.ipynb).

***

## References

* [SARIMAX](https://www.statsmodels.org/dev/generated/statsmodels.tsa.statespace.sarimax.SARIMAX.html). Statsmodels library.
* [Understand Time Series Components with Python](https://pub.towardsai.net/understand-time-series-components-with-python-4bc3e2ba1189). Amit Chauhan. Towards AI, Medium.
* [Time Series Part 1: An Introduction to Time Series Analysis](https://www.jadsmkbdatalab.nl/an-introduction-to-time-series-analysis/). JADS MKB Datalab. 
* [Time Series Part 2: Forecasting with SARIMAX models: An Intro](https://www.jadsmkbdatalab.nl/forecasting-with-sarimax-models/). JADS MKB Datalab. 
* [Time Series Part 3: Forecasting with Facebook Prophet: An Intro](https://www.jadsmkbdatalab.nl/forecasting-with-facebook-prophet-models-an-intro/). JADS MKB Datalab. 
* [Time Series Forecasting with ARIMA , SARIMA and SARIMAX](https://towardsdatascience.com/time-series-forecasting-with-arima-sarima-and-sarimax-ee61099e78f6). Brendan Artley. Towards Data Science, Medium.
* [Forecasting: Principles and Practice (2nd ed)](https://otexts.com/fpp2/). Rob J Hyndman and George Athanasopoulos. Monash University, Australia.
* [Time Series Forecasting in Python](https://github.com/marcopeix/TimeSeriesForecastingInPython). Marco Peixeiro. 
* [A Practical Introduction to Moving Average Time Series Model](https://www.projectpro.io/article/moving-average-time-series-model/716). ProjectPro, Iconiq. 

***

Created: 03/17/2023 (C. Lizárraga); 
Last update: 04/04/2023 (C. Lizárraga)

<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)


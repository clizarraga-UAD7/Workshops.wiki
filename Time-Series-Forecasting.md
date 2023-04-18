## An Introduction to Time Series Forecasting.

<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/6a/WMF_CI_build_concurrency_maximums%2C_moving_medians%2C_and_ARIMA_forecast.png/800px-WMF_CI_build_concurrency_maximums%2C_moving_medians%2C_and_ARIMA_forecast.png" width=800>

***

### What is Time Series Forecasting?

[Time series](https://en.wikipedia.org/wiki/Time_series) forecasting is the process of using historical data to predict future values. It is a powerful tool that can be used in a variety of applications, such as:

* _Business_: Time series forecasting can be used to predict demand for products or services, which can help businesses to make better decisions about production, inventory, and pricing.
* _Finance_: Time series forecasting can be used to predict stock prices, interest rates, and other financial indicators. This information can be used by investors to make better decisions about their investments.
* _Government_: Time series forecasting can be used to predict economic growth, inflation, and other economic indicators. This information can be used by governments to make better decisions about fiscal policy and monetary policy.
* _Healthcare_: Time series forecasting can be used to predict patient demand, disease outbreaks, and other healthcare-related trends. This information can be used by healthcare providers to make better decisions about staffing, resource allocation, and preventive care.
* _Weather_: Time series forecasting can be used to predict weather patterns, such as rainfall, temperature, and wind speed. This information can be used by businesses, governments, and individuals to make better decisions about planning, operations, and safety.

These are just a few of the many applications of time series forecasting. As the amount of data available continues to grow, the potential applications of time series forecasting are only limited by our imagination.

***

### In Time Series Forecasting what is a good choice: Statistical Models or Machine Learning Models?. 

Both statistical and machine learning models have their own advantages and disadvantages for time series forecasting.

* Statistical models are typically easier to understand and interpret than machine learning models. They are also less computationally expensive to train and deploy. However, statistical models can be less accurate than machine learning models, especially for non-linear data.

* Machine learning models can be more accurate than statistical models, especially for non-linear data. However, machine learning models can be more difficult to understand and interpret than statistical models. They are also more computationally expensive to train and deploy.

The best type of model for a particular application will depend on the specific characteristics of the data and the requirements of the forecaster.

Ultimately, the best way to choose between statistical and machine learning models for time series forecasting is to experiment with both types of models and see which one produces the best results for your specific application.

***

### Most popular libraries for doing Time Series Forecasting using Python.

There are many popular Machine Learning Python libraries for doing [time series](https://en.wikipedia.org/wiki/Time_series) forecasting. Some of the most popular libraries include:

* [Prophet](https://facebook.github.io/prophet/docs/quick_start.html#python-api): _Prophet_ is a forecasting library developed by [Facebook](https://en.wikipedia.org/wiki/Facebook). It is a [non-linear](https://en.wikipedia.org/wiki/Nonlinear_system) time series forecasting library that is easy to use and can be used to forecast a wide variety of time series data.
* [DeepAR](https://docs.aws.amazon.com/sagemaker/latest/dg/deepar.html): _DeepAR_ is a forecasting library developed by [Amazon](https://en.wikipedia.org/wiki/Amazon_(company)). It is a deep learning-based forecasting library that can be used to forecast a wide variety of time series data.
* [pmdarima](http://alkaline-ml.com/pmdarima/): _pmdarima_ is a Python library for statistical analysis of time series data. It is based on the [ARIMA model](https://en.wikipedia.org/wiki/Autoregressive_integrated_moving_average) and provides a variety of tools for analyzing, forecasting, and visualizing time series data.
* [pyCaret](https://pycaret.gitbook.io/docs/): _Pycaret_ is an open-source, low-code machine learning library in Python that automates machine learning workflows.
* [sktime](http://www.sktime.net/en/latest/): _Sktime_ is a Python toolkit for working with time-series data. It provides a set of tools for dealing with time-series data, including tools for processing, visualizing, and analyzing data.
* [Darts](https://unit8co.github.io/darts/README.html#): _Darts_ is a Python library for easy manipulation and forecasting of time series. It contains a variety of models, from classics such as [ARIMA](https://en.wikipedia.org/wiki/Autoregressive_integrated_moving_average) to [deep neural networks](https://en.wikipedia.org/wiki/Deep_learning).
* [StatsForecast](https://nixtla.github.io/statsforecast/). _StatsForecast_ offers a collection of popular univariate time series forecasting models optimized for high performance and scalability.

These are just a few of the many popular Machine Learning Python libraries for doing time series forecasting. The best library for you will depend on your specific needs and requirements.

***

### Main steps for doing a time series forecasting

The main steps for doing time series forecasting are:

* [Data preparation](https://en.wikipedia.org/wiki/Data_pre-processing): This step involves cleaning and formatting the data so that it is ready for analysis. This may include removing outliers, imputing missing values, and transforming the data to make it stationary.
* [Time series decomposition](https://en.wikipedia.org/wiki/Decomposition_of_time_series): This step involves breaking down the time series into its component parts, such as [trend](https://en.wikipedia.org/wiki/Linear_trend_estimation), [seasonality](https://en.wikipedia.org/wiki/Seasonality), and [noise](https://en.wikipedia.org/wiki/Noise_(signal_processing)). This can help to identify the underlying patterns in the data and make it easier to forecast.
* [Modeling](https://en.wikipedia.org/wiki/Time_series#Models): This step involves selecting a forecasting model and fitting it to the data. There are many different forecasting models available, each with its own strengths and weaknesses. The best model for a particular application will depend on the characteristics of the data.
* [Forecasting](https://en.wikipedia.org/wiki/Prediction): This step involves using the fitted model to generate forecasts for future values. It is important to evaluate the accuracy of the forecasts before using them to make decisions.
* [Communication](https://en.wikipedia.org/wiki/Communication): This step involves communicating the results of the forecasting process to stakeholders. This includes explaining the assumptions made, the limitations of the forecasts, and the implications of the results.

These are just the main steps involved in time series forecasting. The specific steps involved will vary depending on the application and the data.

***

### Time Series Forecasting Metrics

There are many different metrics that can be used to evaluate the accuracy of time series forecasts. Some of the most common metrics include:

* [Mean absolute error (MAE)](https://en.wikipedia.org/wiki/Mean_absolute_error): The _MAE_ is the average of the absolute errors between the actual and predicted values.
* [Mean squared error (MSE)](https://en.wikipedia.org/wiki/Mean_squared_error): The _MSE_ is the average of the squared errors between the actual and predicted values.
* Root mean squared error (RMSE): The _RMSE_ is the square root of the _MSE_.
* [Mean absolute percentage error (MAPE)](https://en.wikipedia.org/wiki/Mean_absolute_percentage_error): The _MAPE_ is the average of the absolute percentage errors between the actual and predicted values.
* [R-squared (R2) or Coefficient of Determination](https://en.wikipedia.org/wiki/Coefficient_of_determination): This is a statistical measure that represents the proportion of the variance in the dependent variable that is explained by the independent variables.

The best metric to use will depend on the specific application. For example, if the forecast is being used to make decisions about production, then the MAE or MSE may be the best metric to use. If the forecast is being used to make decisions about marketing, then the MAPE may be the best metric to use.

It is important to note that no single metric can perfectly capture the accuracy of a time series forecast. It is always best to use multiple metrics and to consider the specific application when evaluating the accuracy of a forecast.

***

## References

* [Forecasting with sktime](https://www.sktime.net/en/latest/examples/01_forecasting.html).
* [Time Series Forecasting with PyCaret Regression](https://pycaret.gitbook.io/docs/learn-pycaret/official-blog/time-series-forecasting-with-pycaret-regression). 
* [Multiple Time Series Forecasting with PyCaret](https://pycaret.gitbook.io/docs/learn-pycaret/official-blog/multiple-time-series-forecasting-with-pycaret). 
* [Training Forecasting Models on Multiple Time Series with Darts](https://medium.com/unit8-machine-learning-publication/training-forecasting-models-on-multiple-time-series-with-darts-dc4be70b1844).
* [Forecast with ARIMA and ETS in StatsForecast](https://nixtla.github.io/statsforecast/examples/getting_started_with_auto_arima_and_ets.html)
* [Multiple seasonalities forecasting with StatsForecast](https://nixtla.github.io/statsforecast/examples/multipleseasonalities.html)
* [Time-Series Forecasting: Deep Learning vs Statistics — Who Wins?](https://towardsdatascience.com/time-series-forecasting-deep-learning-vs-statistics-who-wins-c568389d02df). Nikos Kafritsas. Towards Data Science, Medium.

***

Created: 04/16/2022 (C. Lizárraga); 
Last update: 04/17/2023 (C. Lizárraga)

<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
# ML_analysis_trading_strategy
Applying ML models for the user to get a future closing price is the goal.

In this code example for the price an ML model will just create a forecast to predict the future price to determine the probability that the trading strategy will lead to future profit or loss.

Both Univarate ML analysis that only uses the closing price and date will be available as options. 
Also, Multivariate ML analysis that uses more than one feature and a more customized model will be available as a regressor

There will be a future strike price with various predictions and a spread factor to assess the validity of the ML run. You can run with AutoTs. Just refer to the documentation on the ML training method for more information such as this one: https://winedarksea.github.io/AutoTS/build/html/index.html
However, using the AutoTs framework limits you to a single dependent variable or feature such as timestamp for the ML generated prediction target such as closing price 

But the first default regression model should be an Extreme Gradient Boost (XGB) regressor and then you can build on the results. You're able to use any number of features with this  classical model and you can test out the feature set to review the model metrics in the final results. Also, there would be a classifier model (e.g. XGb classifier) to test out the future directional prediction of the stock or classify the time series according to some multi-class pattern in the prior period time series. 

The first example in the XGB regression doesn't contain any additional rolling volatility feature but that could be added to boost the model metrics after the first run with simple default parameters. See the Jupyter notebook for running the  first model with lagged price and momentum features. The momentum features are easily obtained with Twelve Data API for stock prices for instance.

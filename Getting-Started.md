Note: This documentation is for the upcoming rewrite of the the regression library.

# Getting Started

## Installation

    composer require mcordingley\Regression

## Basic Usage

    // Load up your data.
    $observations = new mcordingley\Regression\Observations;
    
    // $datapoint and $datum are contrived, of course.
    foreach ($datapoint as $datum) {
        $observations->addObservation($datum->outcome, $datum->predictors);
    }
    
    // Crunch the data. This is the expensive part!
    $regression = new mcordingley\Regression\RegressionAlgorithms\LinearLeastSquares;
    $coefficients = $regression->regress($observations);
    
    // Use the coefficients to make predictions about hypothetical situations.
    $predictor = new mcordingley\Regression\Predictor($coefficients);
    $hypotheticalOutcomes = $predictor->predict($hypotheticalPredictors);
    
    // Bonus Points - Analyze your regression.
    $statisticsGatherer = new mcordingley\Regression\StatisticsGatherer($observations, $coefficients, $predictor);
    $statisticsGatherer->getRSquared();

Usage is extremely simple. Start off with an instance of `Observations` and start adding your data to it. As as much as you like. Just be aware that if you have fewer observations than you have elements in your predictors array, the library may start throwing things. In general, more observations makes for happier code and better predictions.

Once you've loaded up your `Observations` object with your data, you'll need an instance of `mcordingley\Regression\RegressionAlgorithms\RegressionAlgorithm`. Unless you have specific needs otherwise, grab an instance of `mcordingley\Regression\RegressionAlgorithms\LinearLeastSquares`. This will cover most regressions and is by far the faster solution. Calling `regress` on it with your observations will give you an array of coefficients. The first coefficient is your y-intercept term. The rest correspond in order to the predictor variables. You will probably want to store these someplace, like in a database. Getting them is expensive and you'll probably want to reuse them.

With coefficients in hand, you can create a `Predictor` object. Given a hypothetical array of predictors, it'll give you the most likely outcome. Unlike getting the coefficients, making predictions with them is cheap. Go crazy with it, if you want!

Finally, you can create a `StatisticsGatherer` with the components that you've made so far. This object will report statistical data about your regression. It will tell you things like what the average distance actual outcomes are from what what they would have been predicted to be (`getStandardError()`), whether the regression model is statistically valid (`getFStatistic()`), which of the coefficients are statistically valid (`getTStatistics()`), and other useful things. You will need some statistical knowledge to make use of these. At the very least, you'll want to check that `getFStatistic()` returns a value greater than you would find at 95% confidence from the F distribution with `getDegreesOfFreedomModel()` as the value of df1 and `getDegreesOfFreedomError()` as the value of df2. If manually checking the model, [a lookup table](http://www.normaltable.com/ftable.html) is the easy choice.
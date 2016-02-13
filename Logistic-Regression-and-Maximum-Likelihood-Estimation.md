# Logistic Regression and Maximum Likelihood Estimation

Logistic regression is a type of regression that predicts a probability of something being true. This could be the probability of an event being canceled given the temperature, the amount of rain expected to fall, and the presence of lightening. Your independent variables are coded as they would be in a regular regression and your outcome variables are `1`s and `0`s.

As with other non-linear outputs, the prediction engine needs to transform the output value out of linear space. The catch is, the observed values of `1` and `0` cannot be transformed into linear space! If you try feeding either of these values into the inverse of the logistic function, you wind up either taking the logarithm of zero or dividing by zero. This means that we cannot use the analytic linear least squares regression method and instead must use an iterative approximation algorithm.

This library ships with a gradient descent engine to find the approximation. Usage is similar to the regular least squares approach:

    // Load up your data.
    $observations = new mcordingley\Regression\Observations;
    
    // $datapoint and $datum are contrived, of course.
    foreach ($datapoint as $datum) {
        $observations->addObservation($datum->outcome, $datum->predictors);
    }
    
    // Crunch the data. This is the expensive part!
    $linking = new mcordingley\Regression\Linkings\Logistic;
    $regression = new mcordingley\Regression\RegressionAlgorithms\GradientDescent($linking);
    $coefficients = $regression->regress($observations);
    
    // Use the coefficients to make predictions about hypothetical situations.
    $predictor = new mcordingley\Regression\Predictor($coefficients, $linking);
    $hypotheticalOutcomes = $predictor->predict($hypotheticalPredictors);

As with other non-linear outputs, `Predictor` takes an instance of `OutputTransformer`. The `GradientDescent` engine takes an object implementing `Gradient`. The `Linking` classes that ship with this library implement both interfaces, so you can reuse the same linking object for both cases.

For the mathematically curious, the `loss` functions on the supplied `Linking` objects return the derivative with respect to the ith coefficient of the squared error between the observed value and the hypothesized value.

## Warning

Numeric approximations are considerably slower than having mathematically exact expressions to evaluate. This is no exception. Whereas `LinearLeastSquares` completes the unit tests in a matter of milliseconds, `GradientDescent` can take whole minutes. The exact length of time will, of course, depend on the size and variation of your data. No regressions should be run synchronously with a user request, but that holds especially true with maximum likelihood forms of regression like this!

`GradientDescent` does give you the ability to control some parameters regarding the length of the regression. Each iteration, the coefficients are checked for equality against their values from the last iteration with an epsilon value. By default, this is `0.000001`. It can be changed with `$gradient->setCoefficientEpsilon($epsilon);`. You can also enforce an upper limit on the number of iterations performed with `$gradient->setMaxIterations($maxIterations);`. The default is to continue indefinitely or until PHP times out.
# Simulations to add
* Heterogeneous regression
  * regression of Y on W, but heterogeneous depending on X
  * several options: X can change the distribution of W, X can change how W affects Y, X can change Y directly (or any combination of those 3)
    * In GRF if X changes distributions of Y and W simultaneously it is called confounding
  * Two targets
    * for a given X=x, find the regression fit E[Y|W=w, X=x] (like we did with the birth data)
    * Find the causal effect: E[Y|do(W=w)] = integral E[Y|W=w, X=x] P(X=x)
  * Competitors
    * GRF - for some parametric fit, but which satisfies their optimizing equation (they have linear regression Y~W example in their paper)
    * Double Machine Learning - for linear regression Y~W and X can shift only the means of Y and W.
    * Regress Y~W+X and then substitute X=x? (this seems to be very wrong if X affects W)

* Univariate distributions
  * Competitors
     * GRF, QRF, Transformation forests, knn
  * Tasks
     * Estimate mean -> Can use any regression methods such as neural nets
        * Can do weird stuff like estimate the conditional distribution Y|X first and then compare different mean functionals E[f(Y)|X] and we can compare the methods which estimate Y|X (this is similar to our table in the paper) or you can estimate the mean per functional by running regression f(Y)~X and try to be close
     * Estimate some quantile -> QRF, GRF, there is some shit which assumes the quantile function Q_alpha(Y) is linear in X (maybe even works for only 1D X)
     * Estimate CDF

* Conditional correlation 
  * Do we have any competitors for something as simple as that? knn?

* Conditional independence
  * There is bunch of conditional independence testing methods but I am not expert here, but would be great to compare
  * Like generate many datasets (Y1, Y2, X) and then say if Y1 and Y2 (which can be even multivariate) are independent conditionally on X and see how many you got right (even though I do not know what threshold to take for our HSIC shit, maybe just do some other stuff of the form 'as we increase dependence, our measure gets larger much faster')










# Introduction and Related work
* Adaptive neighbourhood: relate to knn and local MLE
* Conditional distribution estimation
  * Hothorn -> parametric
* GRF
  * splitting on univariate target satisfying moment conditions
  * difficult to implement for some target distributions - every application needs reimplementation of splitcrit
* Gini splitting papers: ?
* Many competitors for different applications, many of which make strong assumptions
  * Heterogeneous regression: DML, Xlearner, GRF


# Method description

## Tree building
* describe how we split -> two sample test
* computational complexity analysis
  * link this to changepoint problem
* Energy distance for univariate case
* MMD
  * Fast computation of MMD by not considering all pairs
  * Bochner's theorem: Fourier Features (cite FastMMD paper) 
  * dependence on kernel and bandwidth
  * dependence on the number of features (random two sample test might be better)
* How do we address categorical variables

## What do we do afterwards?
* Get weights which estimate the conditional distribution
* Use the air data for visualization 
  * how the different training sites are weighted (PM2.5 and PM10 could be most interesting)
  * how the estimated conditional distribution looks like for two test sites(O3 and NO2 could be interesting) -> do weighted 2d density
* Use weights to estimate the target quantity
  * do curly F and P hat figure
  * we can either directly integrate weights in the estimating the target or first resample according to those weights
* list possible target quantities that we can estimate
  * target need not be some expected functional of the data, e.g. correlation or independence measure
  * can fit some parametric model (semiparametric estimation)
  * here refer to the applications below

# Theory
* with infinite data we are consistent
* locally our splitting criterion locally is close to "split such that the resulting distribution estimate is closest to the truth" - similarly as in GRF 


# Conditional distribution estimation (Unsupervised case)
## Copula examples
* investigate if it is better to first estimate the marginals and then use mrf on transformed data

## Marginal and univariate distribution estimation
* univariate quantile and mean estimation: compare to ranger and GRF
* compare the resulting statements on marginal means and quantiles with the univariate equivalents
* compare with Hothorn and GRF how we estimate univariate distributions

## Joint probability statements
* competitors?
* soil data?

## Prediction regions
* circles example
* visualize real data

## Conditional independence
* HSIC and corr

## Multivariate quantiles
* do OT on weights
* compare to conditional OT approach

## Distribution estimation for a bunch of benchmark datasets
* pick a random set of responses, predict the rest
* CV split in training and test
* on test we use random linear combinations of the responses and then estimate some quantile 
* compare Fourier, Gini and competitors (which?)


# Heterogeneous regression (Supervised case)
## Heterogeneous treatment effect
* compare with GRF and DML in case of linear effect
* break the competition if the heterogeneity is not only on first moment
* example where it is better not to split only on the variable which affects the target, but on all
* sinusoidal effect simulated data
* smoking dataset?
* multivariate outcome? multivariate treatments? Continuous vs binary treatments and outcomes.
## Fairness application: wage dataset
## Causal effect estimation

# Timeseries
## Trajectory prediction
## Multivariate timeseries prediction
## ETFs
* optimal portfolio
* expected shortfall change in time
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
* Use weights to estimate the target quantity
  * we can either directly integrate weights in the estimating the target or first resample according to those weights
* list possible target quantities that we can estimate
  * target need not be some number
  * can fit some parametric model (semiparametric estimation)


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

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
# Package
What needs to be implemented?
* Having predict convert newdata automatically to right format if we pass just one row of df which is then converted to vector
* Handling the factor variables
  * convert to indicators only inside the package, so predict and train should be able to do it themselves
  * aggregate variable importance across different levels
  * think about 10% rule in the context when some levels are quite rare: do we want to split on them?
* Accept dataframes as X and Y and not just matrices and keep the names of the columns for the variable importance etc
* Think whether the variable importance makes sense statistically
* Check if the code can be parallelized well
* Set the default parameters to fourier with 3 features without node scaling
* Make the package work on Windows
* Prepare the package so that one does not need to compile it with C++ compiler
* Clean up all the unnecessary Wager stuff

Optional stuff
* Implement other kernels for fourier
* Make it modular to enable user to just write some two sample test which will be called in mrf
  * make it available to do from R and not C++
  * have option to do initialization
* Make a library of some functions to be called after training mrf
  * prediction regions
  * conditional pairs plot
* Make some wrappers that use mrf for some special cases like the causal forest
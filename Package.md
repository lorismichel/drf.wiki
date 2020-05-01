What needs to be implemented?
* Fix the initial weights feature, with which we can downweight some observations. Those weights should change subsampling probability for each observation.
* Having predict convert newdata automatically to right format if we pass just one row of df which is then converted to vector
* Handling the factor variables
  * convert to indicators only inside the package, so predict and train should be able to do it themselves
  * aggregate variable importance across different levels
  * think about 10% rule in the context when some levels are quite rare: do we want to split on them?
  * implement wager's dimensionality reduction for the factor variables?
  * for one hot encoding be careful that binary variables have equivalent levels, so we can keep just one
  * be careful that the probability of being chosen in the mtry increases with the number of levels in the current form
* Accept dataframes as X and Y and not just matrices and keep the names of the columns for the variable importance etc
* Set the default parameters to fourier with 3? features without node scaling
* Have the code print the progress bar as it builds the trees
* Add option to have local centering first, i.e. fitting the marginal means and then taking residuals

Things to check and to fix
* Think whether the variable importance makes sense statistically
* Check if the code can be parallelized well
* Make the package work on Windows
* Prepare the package so that one does not need to compile it with C++ compiler
* Clean up all the unnecessary Wager stuff

Optional stuff
* Implement other kernels for fourier (than the Gaussian one).
* Make it modular to enable user to just write some two sample test which will be called in mrf
  * make it available to do from R and not C++
  * have option to do initialization
* Make a library of some functions to be called after training mrf
  * prediction regions
  * conditional pairs plot
* Make some wrappers that use mrf for some special cases like the causal forest
* Check whether this fastfood approximation makes sense for the case d >> p. This case might be useful in some applications.
* missing data support
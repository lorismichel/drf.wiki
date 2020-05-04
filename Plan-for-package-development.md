Features ordered by increasing level of difficulty and priority:

## general package stuff:

- change the name mrf to drf.
- github and CRAN setup of the package.
- check the licencing and approriately cite grf and ranger, and clear whatever could be not useful.
- make sure the package install on any platform of use (some problems with windows appeared).

## API

- fitting function, drf (format of Y and X)

  1) splitting.criterion (get inspiration from ranger). "FourierMMD", "CART"
  2) num.features 
- nice print method for the forest (more in spirit of ranger than grf)
- predict.drf: 
  1) newdata (as before)
  2) functional, "mean", "quantile" (quantile mapping functions), "cor", "cov", "cdf" (maybe full dim as well), "confidenceRegionScore" etc... (if the functional is not provided then weights and Y are returned).
  3) transformation function(y) c(y[1],y[2]^2), if transformation is not provided then it is identity.
  4) name of the functional used.
- set the default parameters to the desired values.


## Simulations for NIPS
- at the end, harmonized the code with the new API.

## issues

- format of the data in input, data.frame? matrix?
- matrix support X, Y what you put in is what you have
- data.frame inputs (proper handling with factors, one-hot), if data.frame is provided for Y and X , we do one hot (without model.matrix, using dummies). (birth)
- vector as prediction (be careful with data.frame prediction)

## extra-dev

### first step
- weights for training observations.
- subset support (train on a subsample, boolean and indices).
- too much weights on a given factor with a lot of levels.
- dummies handling

### second step
- variable importance, permutation, dummies handling.
- online infos about the tree growing process.
- local centering support.

### third step
- other kernels support (fast food approx?). 
- enable user to have their own custom two sample test (very advanced feature).
- NA support.
- python support

## checks 
- 10 percent rule, what is happening (dummies).

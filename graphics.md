## graphics module

Graphics module is the main module used for plotting data. It contains routines for various plot types, fitting of data, simple transformations of data and importantly a proxy to combine commands.

## fitting data

After the transform step, data can be fitted with models stored in `fit_types` directory. These modules contain function `fit`, which takes a dependent variable and arbitrary number of arguments. Furthermore, array called `paramNames` is given, which names the parameters for the display on the figure. Optionally, the module can include function `guess`, which takes dependent and independent variables as dataset (first and second column), and constructs a non-optimized, heuristic guess for the initial values of the parameters. For example, for linear fit, it might be good to approximate the gradient as difference between first and last point, etc.

Basic command for fitting is placed in the `[plot]` datagroup, and has the following syntax

    fit = fit_type datapairIndex

where `datapairIndex` is the index of the row of `cols` item in the `[plot]` datagroup. For example, we could have the following part of the configuration file

    [plot]
    type = scatter
    cols = x 0 y 0
           x 0 y2 0
    fit = linear 0
          quadratic 1

which would fit the data consisting of `x 0` column as dependent variable and `y 0` column as independent variable with linear fit, and the other data with quadratic fit.

There is a number of additional options available, all placed in the `[plot]` datagroup.

 - `fit-points`
 - `fit-label`
 - `params-placement`
 - `fit-xmin`
 - `fit-xmax`
 - `fit-dirty-run`

Option `fit-points` determines the number of points used to visualise the fitter model. Default is two, which is enough only for constant/linear model, for all other models this has to be explicitly set.

Option `fit-dirty-run` does not optimize the parameters of the fit, instead just plots the fit using the `guessFunction` from the fit model.
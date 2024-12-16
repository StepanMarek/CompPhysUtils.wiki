## graphics module

Graphics module is the main module used for plotting data. It contains routines for various plot types, fitting of data, simple transformations of data and importantly a proxy to combine commands.

### styling options

**Axes**

 - `xlabel` - label of the x-axis
 - `ylabel` - label of the y-axis
 - `xlim` - lower and upper (respectively) bounds of x-axis
 - `ylim` - lower and upper (respectively) bounds of the y-axis
 - `xticks` - dataset containing the tick positions (first column) and tick labels (second column) of the ticks for x-axis
    - to completely hide the x-ticks, set `hide-xticks = False`
 - `yticks` - dataset containing the tick positions (first column) and tick labels (second column) of the ticks for y-axis
    - to completely hide the x-ticks, set `hide-yticks = False`
 - `axis-width` - width of the axes lines
 - `hide-axes` - do not show any axes info, just the plot

**Legends**

 - `legend` - whether to include the legend in the graph (default : `True`)
 - `legend-pos` - description of placement of legend, e.g. `upper right`. Can be either a single entry or multiple lines, each with single position. The number of lines has to be the same as number of plotted and fitted columns of the dataset, i.e. for 2 plots and 1 fit, 3 locations need to be specified. The legends at the same locations are grouped together. The fit plots come before the normal plots in legend position order.
 - `legend-cols` - number of columns in a legend - useful for fitting legend to wide but narrow spaces. Single number or multiple lines, with each line determining number of columns for each unique legend position. Default number is 1.
 - `labels` - labels to use with the plotted datasets, one dataset label per line (to allow for spaces in labels)

**Fonts**

 - `font` - sets the font family that will be output in the figures
 - `font-size` - sets the font size, in pt
 - `mathfont` - changes the default math font. Note that while `font` can be any font on the machine, `mathfont` is chosen from fonts covered by backend.

**Figure options**

 - `fig-width-inches` - figure width in inches
 - `fig-height-inches` - figure height in inches
 - `figfile` - name of the target figure file. If not provided, try to initiate interactive matplotlib view.
 - `dpi` - point density for rasterized output formats

**Plot styling**

 - `colorCycle` - matplotlib colors, separated by whitespace, which are cycled through for dataset plottting, e.g. `b` uses blue for all plotted datasets, `g r` alternates between green and red and `tab:blue tab:orange c` uses the tableau blue, orange and standard cyan colors in sequence
 - `linestyleCycle` - for graphs with lines, matplotlib style string for the line, e.g. "-" for solid line, "--" for dashed and ":" for dotted
 - `markerstyleCycle` - for graphs with markers, matplotlib style string for the marker, e.g. "o" for dots

### output options

Without additional info, graphics package will try to initiate interactive rendering of the figure created by the configuration file. Alternatively, one can provide `figfile` option in the `[plot]` group with following syntax

    figfile = output_one.pdf output_two.png

Same figure is plotted in each output file, but different formats of the output files are possible. This is useful for creating figures to multiple destinations (for example, different format might be required for webpage and for LaTeX document).

## transforms

Transforms are predefined operations on the data columns that occur just before plotting the data. They are typically done on individual columns, unlike the combine operations, which are typically done on multiple columns. Furthermore, transforms are typically in-place, i.e. the column transformed is also the modified column. Examples are taking a logarithm of the values in the column. Transforms are evoked through `transform` field in `[plot]` group, e.g.

    [plot]
    ...
    transform  = scale 10 dataset column
        scale 8 dataset other_column
    ...

Custom transform operations can be defined in the `transforms` directory of the configuration directory.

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
 - `fit-labels`
 - `params-placement`
 - `fit-xmin`
 - `fit-xmax`
 - `fit-dirty-run`
 - `fit-show-params`
 - `fit-show-error`
 - `fit-colorCycle`

Option `fit-points` determines the number of points used to visualise the fitter model. Default is 100.

Option `fit-dirty-run` does not optimize the parameters of the fit, instead just plots the fit using the `guessFunction` from the fit model.

Option `fit-show-params` is set to `true` or `false`, defaults to `true` when unspecified, and leads to display of fit parameters in the graph.

Option `fit-show-error` is similar to `fit-show-params`, but only references the error part of the fitted parameters.

## insets

It is possible to include additional axes in the graph by involving the insets. The command is placed in the `[plot]` group and has following syntax

    inset = name_of_inset_config.cfg x y width height

where `x`, `y`, `width` and `height` are the position and dimensions of the inset axes, both in the dimensions of the parent axes. All properties of the plot are then specified in a separate config file.

Several insets are supported, each on a new line. The configuration file of the inset does not need to load the datasets again, it inherits the datasets used by the parent configuration file, even the ones generated in the parent configuration file. Insets are evaluated recursively, i.e. if inset is used in the plot configuration file that is included as inset, it is also evaluated.

Similarly to insets, one can use `overlay`, difference being that the configured axes of the parent plot are used. More overlays can be included on separate lines.

Finally, one can use `twinx` to include a plot that uses the same x-axis as the parent plot, but separate y-axis. Only a single `twinx` plot is supported.
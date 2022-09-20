The directive `savepoint` can be invoked in various places of the configuration files. It is used to extract the data in the processing chain, that would otherwise not be saved. For example, if you want to plot a log-log graph, your plot configuration file would look like

    [dataset.x]
    list = 1 2 3
    
    [dataset.y]
    list = 10 100 1000
    
    [plot]
    type = scatter
    cols = x 0 y 0
    transform = log x 0
        log y 0
    savepoint = transform y cols logY.out
    figfile = logLog.pdf

This would create the figure file `logLog.pdf` and a text file `logY.out` with single column that contains logarithms of the data stored in dataset y. General notation for the savepoint directive is

    savepoint = context [dataset] parserName [parserArgs] [--] [fileName]

Keyword context depends on where the directive is used. In plot configuration files, the keyword can be used in `[plot]` groups with context `transform` to save the data after transformation and in `[data]` groups with context `combine` to save data after combine commands. In `[dataset.*]` groups, it can be used with context `load` for storing the data immediately after loading them, and in `post-process` context to store the data after post-processing. However, in the `[dataset.*]` groups, the `dataset` argument is not present, since it is not necessary - we are explicitly accessing a single dataset.

If the filename is not provided, general rule is to save the data with self-explanatory name such as `data_combine.out`. If there are no `parserArgs` needed for the parser, `filename` can be included directly after the name of the parser. Otherwise, the `--` separator is used to differentiate between file name and arguments of the parser.

Several lines can be included, for output in multiple different formats or for output from different contexts.
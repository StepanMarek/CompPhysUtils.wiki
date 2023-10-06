## Parser module in dataset files

One of the primary ways to access the parser module is through the dataset files. These are configuration files used to define datasets based on data in files. Typical entry in a dataset file looks as follows

    [dataset.x_coords]
    file = coords.xyz
    filetype = coords-xyz
    post-process = level-spacing

Here, the `x_coords` is the name of the dataset that is used for it after loading, `coords.xyz` is the name of the file containing data parser to parser named `coords-xyz`. After the parser is done, further post-processing code `level-spacing` is called on the loaded dataset.

### Available parser codes

 - `coord-xyz` - reads and writes coordinate datasets in the XYZ format. The coordinate datasets have 4 columns, first three columns correspond to atomic positions and last column is lowercase name of the element.
 - `coord-tm` - reads and writes the coordinate datasets in the TURBOMOLE format.
 - `coord-aims` - reads and writes the coordinate datasets in the FHI-AIMS format.
 - `coord-cub` - reads and writes the coordinate datasets in the Gaussian cube (.cub) format. WORK IN PROGRESS
 - `cols` - reads and writes the datasets in text columns
 - `csv` - reads and writes the datasets in CSV format, with option to choose the delimiter
 - `image` - uses matplotlib to read raster image data

Some more specialized codes are also included

 - `eiger` - reads the occupation and energy of MOs from the TURBOMOLE eiger file
 - `tm-mos` - reads the energy and basis components of the molecular orbitals from the TURBOMOLE mos file

### Specification of custom parser codes

Custom parser scripts can be placed in the `~/.config/compphysutils/parsers` directory, and have the following required fields

 - `line(datarow, *parserObjects)` or `file(dataset, *parserObjects)` - functions that are given the data from the dataset line by line (which makes sense for example for the csv format) or as a whole file, and return the row of data that is to be appended to the constructed dataset (`line` function) or the whole constructed dataset (`file` function). `line` function can return `False` for the line to be skipped - no data will be appended to the constructed dataset from the current read line.

These fields are optional, but can greatly improve functionality of the parser

 - `initParserObjects(parserArgs)` - initialize array of objects that are kept throughout parsing of the file. Useful for defining units/keeping track of reading state.
 - `writeLine(datarow, *writerObjects)` or `writeFile` - effectively inverse of `line` and `file`, allows for saving of datasets in the given format
 - `initWriterObjects(writerArgs)` - initialize objects for the write functions
 - `argDefaults` - default arguments supplied to the `initParserObjects` function when no arguments are given by the user
 - `writeHeaders` and `writeFooters` - specific write functions called at the beginning and end of the file, which helps keeping the `writeLine` and `writeFile` functions clean

### Available post-processing codes

Post processing codes available are

 - `gap [ --fractional ]` - used on level + occupation data, determines the difference between last occupied and first unoccupied level, assumes ordered level data in column 0 and corresponding occupation data in column 1. As this was developed specifically for occupation of orbitals in molecules, assumes that the occupation ranges from 0 to 2, and first unoccupied level is identified when occupation is 0. If `--fractional` flag is used, first unoccupied level is instead identified when occupation drops below 1.0.
 - `levels [ --above/--below ] [ --fractional ] [ --homo_align ] levelNum` - Only extracts positions of `levelNum` levels below or above the last occupied level (highest occupied molecular orbital = homo). If the `--homo_align` flag is used, shift all levels so that the differences are conserved and last occupied level sits at 0. Flag `--fractional` has the same meaning as in the `gap` post-process command, and is used to determine the index of the last occupied level. Flag `--below` signifies that the levels below and including the last occupied level should be given as output, flag `--above` signifies that levels above and excluding the last occupied level should be given as output.
 - `level-spacing [ --above/--below ] [ --fractional ] [--homo_align ] levelNum` - Extracts the `levelNum - 1` differences between levels instead of levels themselves. Otherwise the same arguments as in `levels` post-process command. In particular, `level-spacing` first post-processes the data through the `levels` command, and then determines the distance between levels. Hence, it never returns the gap between the last occupied and first unoccupied level. The reason for why this is separated into a gap post-process command is given by the history of the use of the code in the calculations of molecular properties, where the gap has a special significance.
 - `average` - Averages the values in each column of the data
 - `mirror` - Mirrors coordinate dataset along a given axis
 - `plane-rotate` - Defines a plane of rotation in the coordinate datasets and rotates the chosen atoms in this plane by given angle
 - `scale` - Scales the values in chosen column by a scalar

### Specification for custom post-process commands

Custom post-process commands can be added to `~/.config/compphysutils/post_process/` dir, where the module looks and loads them. They have to provide the following functions

 - `def command(dataset, argsList):` - function carries the post-process command on given `dataset` - 2D array of columns of data. Array of strings `argsList` provides any args defined in the post-process invocation in the dataset configuration files.

## Combine commands

In the plot config files or combine config files (which are subset of them), one can define data transformations that are saved to separate datasets. One can also use datasets extracted from multiple files to combine them into single dataset. The key section here is the `[data]` section in the config file. An example is given below for dataset `a`, which contains single column with values `1,2` and dataset `b` with single column and values `3,4`.

    [data]
    combine = sum sum_of_a_b a 0 b 0

which would result in creation of new dataset `sum_of_a_b` with single column of values `4,6`. This section has the following keywords

 - `combine` - defines combine commands to execute. Each indented newline is interpreted as additional command. Commands are executed sequentially. For example, if we have dataset `a`, which contains single column with values `1,2` and dataset `b` with single column and values `3,4`, we could get the sum of these columns, elementwise, by calling
 - `datasetfiles` - read datasets from the listed config files. One can still define the datasets in this (combine) config file as well, and these overwrite the datasets loaded from the `datasetfiles`
 - `savepoint context dataset parser [parserArgs] [--] targetFilename` - saves the dataset in given context in the format supplied by `parser`, to file `targetFilename`. Relevant context for this is `combine`, which saves the dataset after all combine commands have been executed.

### Available combine_commands

 - `average [--stderr] new_name columns_to_average` - averages the dataset values elementwise, i.e. for 7 different given columns, 1 columns is given, where each value in the column is average of 7 values supplied in the rows. Can also calculate standard error of the average.
 - `difference [--abs] new_name positive_column negative_column` - difference of two columns of datasets
 - `integrate-field-axis` - Integrates the unrolled meshgrid along a chosen axis
 - `join` - joins all columns of given datasets into a single new dataset
 - `join-partial` - joins selected columns of given datasets into a singe new dataset
 - `roll-extract` - rolls away an axis in unrolled meshgrid
 - `scale` - scales columns by given scalar
 - `sum` - sums columns together into a new dataset
 - `thermal-average` - produces single value created by averaging over values with weights given by Boltzmann distribution
 - `translate` - translates the column data by given amount
 - `union` - appends values of columns together, i.e. for two columns with 4 values, create a single column of 8 values
 - `union-partial` - same as union, but only for a given subset of columns

More specialised combine_commands are

 - `map-to-fermi-window` - Map energies to value of Fermi/transport window, which gives probability of a transport channel at given energy to be open/unblocked by either electrode.
 - `tm-orbital-sum` - Create an orthogonal sum of molecular orbitals in TURBOMOLE
 - ``
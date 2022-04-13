## Parser module in dataset files

One of the primary ways to access the parser module is through the dataset files. These are configuration files used to define datasets based on data in files. Typical entry in a dataset file looks as follows

    [dataset.x_coords]
    file = coords.xyz
    filetype = coords-xyz
    post-process = level-spacing

Here, the `x_coords` is the name of the dataset that is used for it after loading, `coords.xyz` is the name of the file containing data parser to parser named `coords-xyz`. After the parser is done, further post-processing code `level-spacing` is called on the loaded dataset.

### Available post-processing codes

Post processing codes available are

 - `gap [ --fractional ]` - used on level + occupation data, determines the difference between last occupied and first unoccupied level, assumes ordered level data in column 0 and corresponding occupation data in column 1. As this was developed specifically for occupation of orbitals in molecules, assumes that the occupation ranges from 0 to 2, and first unoccupied level is identified when occupation is 0. If `--fractional` flag is used, first unoccupied level is instead identified when occupation drops below 1.0.
 - `levels [ --above/--below ] [ --fractional ] [ --homo_align ] levelNum` - Only extracts positions of `levelNum` levels below or above the last occupied level (highest occupied molecular orbital = homo). If the `--homo_align` flag is used, shift all levels so that the differences are conserved and last occupied level sits at 0. Flag `--fractional` has the same meaning as in the `gap` post-process command, and is used to determine the index of the last occupied level. Flag `--below` signifies that the levels below and including the last occupied level should be given as output, flag `--above` signifies that levels above and excluding the last occupied level should be given as output.
 - `level-spacing [ --above/--below ] [ --fractional ] [--homo_align ] levelNum` - Extracts the `levelNum - 1` differences between levels instead of levels themselves. Otherwise the same arguments as in `levels` post-process command. In particular, `level-spacing` first post-processes the data through the `levels` command, and then determines the distance between levels. Hence, it never returns the gap between the last occupied and first unoccupied level. The reason for why this is separated into a gap post-process command is given by the history of the use of the code in the calculations of molecular properties, where the gap has a special significance.

### Specification for custom post-process commands

Custom post-process commands can be added to `~/.config/compphysutils/post_process/` dir, where the module looks and loads them. They have to provide the following functions

 - `def command(dataset, argsList):` - function carries the post-process command on given `dataset` - 2D array of columns of data. Array of strings `argsList` provides any args defined in the post-process invocation in the dataset configuration files.
# crystalgen

Crystalgen module was the first module created for the CompPhysUtils package. It features simple tools for generation of clusters of atoms in a specified lattice. The generation takes generally these steps

1. Acquire or write the lattice configuration file.
2. Acquire or write the cluster configuration file.
3. Run `gencluster `*`your_cluster_config_file`*

This page gives basic reference for all of these steps.

## Lattice configuration file

Lattice configuration file consists of the symbol of the element, unit cell length, and several basis vectors. All of the information is given in a python [configparser](https://docs.python.org/3/library/configparser.html) compatible format. An example lattice config file could be as follows

    [base]
    atom = Na
    unit = 4.2906
    
    [vectors]
    real = 0.5,0.5,0.5
        0.5,-0.5,0.5
        0.5,0.5,-0.5
        0.5,-0.5,-0.5
        -0.5,0.5,0.5
        -0.5,-0.5,0.5
        -0.5,0.5,-0.5
        -0.5,-0.5,-0.5
    representation = 1,1,1
        1,-1,1
        1,1,-1
        1,-1,-1
        -1,1,1
        -1,-1,1
        -1,1,-1
        -1,-1,-1

Item `real` of the `[vectors]` group gives all vectors that connect a single lattice points to other lattice points, so that the consecutive adding of lattice points at these locations recreates the whole crystal (example above is for the BCC lattice). Units of the vector components are the unit cell length.

Item `representation` of the `[vectors]` group contains exactly the same information as `real`, but components of the vectors are not in the unit cell length - they are in arbitrary units, but they must be given as integer numbers. The representation basis is used to check during the generation process to check whether lattice point candidate is already present in the cluster.

Item `base` can also include specific basis of atoms that is placed at each lattice point. This is achieved as

    [base]
    atomicbasis = 0,0,0 Na
        0.5,0.5,0.5 Na
    unit = 4.2906


## Cluster configuration file

Cluster configuration file specifies the properties of a given cluster, based on the properties of the lattice. An example cluster configuration file is given below

    [cluster]
    name = cluster.xyz
    lattice = lattice.cfg
    layers = 3
    addatoms = 1
    seed = 23456789

    [post-process]
    sphere-cut = 4.0
    indexdump = True
    add = basis 0 basis 0

In the `[cluster]` group
 - `name` item is used to give a name of the output file (in .xyz format)
 - `lattice` gives the name of the lattice configuration file (can be present in the same directory as cluster configuration file or in common directory `~/.config/compphysutils/lattices`)
 - `layers` item gives the number of iterations of the generation cycle
 - `addatoms` item gives the number of randomaly placed atoms that are added after the generation is completed, on a lattice point neighbouring the cluster
 - `seed` item enables setting of the seed for the random number generator used for addition of atoms

In the `[post-process]` group
 - `indexdump` item leads to display of various basis vectors and lattice points in the generated cluster
 - `sphere-cut` item gives the radius (in real space units) of the sphere, which is used to limit the cluster lattice points to those within the sphere
 - `add` item gives a number of instructions that lead to addition (non-random) of an atom at given position. Instructions can be written in chain of type `vector index`, where `vector` is one of `basis`, `planar`, `mbasis`, `mplanar` and `index` is an integer. The resultant position is the sum of the vectors given in the chain
 - `move` item gives the index of an occupied lattice point and moves the atom at this point by a vector that is a sum of chain of vectors in the same way as in the `add` instructions
 - `delete` item gives instructions for deletion of atom at the given lattice points
 - `random-noise` item leads to addition of random Gaussian noise to each coordinate. The first argument gives the standard deviation of the noise and the second argument gives the random generator seed.

## Running gencluster program

The `gencluster` program is located at the `crystalgen` directory of the installation directory of the CompPhysUtils package, so something like `~/.local/lib/python3.10/site-packages/compphysutils/crystalgen`. Include this directory in `$PATH$`, or symlink the program to your `bin` dir to have the program available in shell.
Running of the program is straight forward:

    gencluster cluster_config.cfg

After the program is done running, a new file named according to the `name` item is created in the current directory.
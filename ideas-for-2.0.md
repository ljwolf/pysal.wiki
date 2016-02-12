# The Soft Dependency

PySAL has always aimed at being very lightweight. To this end, we have attempted to avoid dependencies that are not pure python and that may be difficult for end-users to install, such as GDAL or Proj4. This is not because we do not support their use in general, but because the project, as a whole, has always aimed on having minimal mandatory dependncies outside of `numpy` and `scipy`. 

Going forward, we need to be able to extend the library to take advantage of new tools where available, but continue to keep core computational routines as light as possible. 

To enable this, relying on the [optional dependency decorator](https://github.com/pysal/pysal/blob/master/pysal/spreg/optional_imports.ipynb) will allow us to extend PySAL's core functionality, while maintaining a fierce focus on a restricted subset of code that only depends on `numpy` & `scipy`. Thus, where possible, estimating code for statistical routines should only use those libraries, and can optionally (and safely) be extended using optional imports and conditional imports. 

If it's not possible to provide the functionality without the dependency, then merging should recieve more scrutiny. 

# Nuts & Bolts

At our core, PySAL is an analytics library. However, without file readers, there is no data to analyze. While PySAL should maintain and package our own fast, useful readers, we should develop a flexible [plugin-type FileIO system](https://github.com/jlaura/pysal/tree/fileio/pysal/core). Plugins would allow users to "turn on" a particular set of file readers if they have the given dependencies installed.

 This would enable anyone to use whatever reader they wanted to, and would lessen the burden on maintaining and developing new IO handlers. This could be as simple as checking if the user has Pandas, such as is done in `pysal.pdio`, or if users can import `fiona`. Then, the pysal `open` function would use the appropriate, available reader given a file. Thus, the place for safe conditional importing of these drivers is in `core.FileIO`, and `open` is simply dispatching on availabilty and filetype. 

Since all of this potentially non-numpy/scipy functionality is wrapped in soft dependencies and PySAL ships its own default readers, this introduces no dependencies, but acknowledges that users may have heterogeneous environments, and want to use the tools that they are comfortable with. 

# Data Model

PySAL does not have a core, unified tabular data abstraction. We have a `Table` destination class for tabular data, but we don't treat Shapefile/DBF pairs as unified data, and this makes our interface difficult for users to "click" into. Doing IO and data munging in PySAL's native types is foreign to many users, and there is an increasing number of users who are doing IO in Fiona/Geopandas or Pandas, then converting objects and passing them to PySAL. 

Thus, we should target a GeoPandas-type tabular "data destination" for any of the readers in the FileIO plugins. This would mimic the PostGIS-style geotable interface, where tables of data are stored together with search indexes and other anciliary information. These tables are not necessarily planar, but would simply serve as the "catch-all" target for functions that produce data and functions that require data to construct estimates or results. 

These GeoDataFrames would also be monkeypatched to yield spatial weights objects. A `GeoSeries`-type object could serve as the structured container for computational geometry algorithms, which would be pure python by default, but cython where possible. 

 Adapted for the needs of a lightweight python package, this probably looks like a [NOGR GeoPandas GeoDataFrame](https://github.com/ljwolf/pysal/tree/geodf/pysal/contrib/geodf/geodf).  GDAL/OGR & Proj4 references would get wrapped in safe conditional handling, and would default to pure-python equivalents. FileIO would target this dataframe. Duck typing and monkeypatching of the Pandas Dataframe could take care of *most* concerns. But if there were ever an issue, a robust and fast `asDataFrame` function would be required. This could leverage existing Pandas `from_*` functions, since our only special need is the `geometry` column of the `GeoDataFrame`. 

_This would introduce a Pandas dependency, and should be discussed with developers in general._

# Forward-looking Classes

Most PySAL developers contribute code directly after using it to conduct new science. This code is often focused on generating estimates and presenting statistical results. Often, we do not expose capabilities to use those computational objects in a forward-looking way. This means our classes usually only structure our computation and results, rather than exposing functionality to work with data. 

For instance, our regression and spatial dynamics models have no `predict` or `simulate` methods. Users have to manually produce the linear algebra necessary to construct simulations or predictions from the estimates we provide. Our map classifiers are very fast, and classify data efficiently. But, they do not have `update` methods, to redraw bins given new data, and also have no `find_bin` function, to enable new data to get classified according to the bins used. 

Users *can* write these functions, but shouldn't have to. If you're writing new classes, consider how users might want to use your class in a workflow, in addition to just estimating parameters. If you're using an old class and find yourself wanting something like this functionality, submit a PR!
# FileIO: Metaclass declarataion
## pre-test research
Recommendations from python3porting state that simply allowing `Metaclass = type` will work. I'll just copy the [core/FileIO](https://github.com/ljwolf/pysal/blob/94516d42e72c23af898b31254d817a7a5dd75861/pysal/core/FileIO.py)'s diff statement after automated 2to3 conversion:

```
36
37    -class FileIO(object):  # should be a type?
  37  +class FileIO(object, metaclass=FileIO_MetaCls):  # should be a type?
38         """
39         How this works:
40         FileIO.open(\*args) == FileIO(\*args)
  ====
51         ....for now we'll just return an instance of W on mode='r'
52         .... on mode='w', .write will expect an instance of W
53         """
54    -    __metaclass__ = FileIO_MetaCls
```

Line `54` was a recommendation from python3porting for interoperation between 2to3.

But python3porting also recommends that, if we have complex metaclass issues, to try using [six](https://pypi.python.org/pypi/six). Going to start testing anyway, and then see if this can be done through six. 

##FileIO posttests
### weightsconverter tests
Clearly, something's amiss, as the unit tests are not working for this. Running the tests in core/FileIO stuff, I'm getting a `TypeError: expected bytes, bytearray, or buffer compatible object` error that crashes the IO for the other tests at `self._setW()`. This expected type error fails exactly at 

```
name = name.replace('\0', '')
```

in `test_weight_convert.py` code, but I'm not sure what that does yet. 

### shapefile tests
in shapefile tests, we get lots of `TypeErrors` with 

```
initial_value must be str or None, not bytes
```
or
```
'float' object cannot be interpreted as an integer
```
Basically, this is happening because we get calls from StringIO that look like:

```
dat = StringIO(b"\x01\x00\x00\x00\x00\x00\x00...")
```
which is simply a binary string. Looks like [StringIO changed its functionality here](https://docs.python.org/3.0/whatsnew/3.0.html#text-vs-data-instead-of-unicode-vs-8-bit), so it needs to be reimplemented, maybe like [this](https://stackoverflow.com/questions/11914472/stringio-in-python3)?

### wkt tests
the test_wkt.py works. 

# Hash inheritance in cg:
Running modules with `python2.7 -3` lets python report deprecation warnings on imports. So, I ran through the files using this and, when possible, edited deprecation calls that were not solved through using a linter. In `cg/shapes` this deprecation error was reported: 

```
DeprecationWarning: Overriding __eq__ blocks inheritance of __hash__ in 3.x class LineSegment(object):
```
by re-implementing the `__hash__` method for `LineSegment` the error is addressed. I simply implemented it as a hash of the tuple containing both points of the LineSegment:

```
def __hash__(self):
    return hash((self.p1, self.p2))
``` 
This shouldn't be a problem for `__eq__` cause, even in the case of hash collision, `__eq__` is inherited by LineSegment. 

# Imports

Through doing this, I saw a few issues with circular or unnecessary imports. I don't think this will cause too much trouble, but there may be issues with collision between modules' `utils` functions and the ad hoc behavior of `from .pysal import <arg>`, as quite a few modules ended up importing functions from their `utils` file _and_ importing from the overall PySAL namespace, even though those were listed in the `utils`. This also might linkup with improvements that would make [pysalREST](https://github.com/pysal/pysalREST) easier.

# 2to3 full file conversion
For some reason, 2to3 converted a few files like `weights/_contW_binning` or `spreg/utils` wholesale, without saving a linebyline dif. Not sure what's up.

# Other testing
looks like there are really three big bug sets.

KeyErrors - no clue
IO errors - really only affecting `StringIO` stuff on r/w operations from `pyShpIO` or `pyDbfIO`
Float conversion - no clue

## test_namespace
passes

## esda

### gamma
a nondescript keyerror, where key 16 is missing from `self.__neighbors`. I have no idea what this bug is. It looks like it traces back to the `weights` function or `lag_spatial`.

### mapclassify

`python3 test_mapclassify.py` yields a deprecation warning: 

```
DeprecationWarning: using a non-integer number instead of an integer will result in an error in the future:
    ids = np.random.random_integers(0, n - 1, n * pct)
```
my guess is the noninteger is `n * pct` and could be fixed by `int(.)`

### moran
Moran's I errs with a `TypeError: expected bytes, bytearray, or buffer compatible object` and is tracedback to `core/IOHandlers/pyDbfIO.py`. What a surprise.

### smoothing
many tests error with `TypeError` relating to float objects not being interpreted as integers or `initial value must be str or None, not bytes`. Again, these are likely cascading downards, so the `initial_value` error is due to `StringIO` changes, and these errors cascade downwards into the `float` errors. 

Two tests here fail: spatial_filtering and assuncao_rate. 
spatial_filtering fails due to differences in the list. It looks like the new list contains more elements than needed. 
assuncao_rate fails because decimals are substantially different up to the hundredths place. 

## Meta
this errs because the `wmd.py` isn't python3 ready. It uses urllib2, which is split into two separate libs for python3. This will need manual conversion. 

## Network
this is rather odd, as a traceback on `pysal.network.data` returned `no module named pysal.network`

## Region

###check_contiguity
this errored with the helpful error `AssertionError: False != True` over a call to `self.assertEqual(result, True)` in line 12 of the test. nothing else. 

### maxp
all tests here failed with key errors. 

### randomregion
again, both tests errored with key errors. 

## spatial_dynamics
interaction errored completely due to `pyDbfIO` errors on `name = name.replace('\0', '')' like mentioned above.
Overall, this module seems really well done _wrt_ porting to python3. 

## spreg
all tests here errored due to either the `pyShpIO` or the `pyDbfIO` `StringIO` bug. 

## weights

all until `spatial_lag` error out on `pyShpIO`

`spatial_lag` errors out on a key error in testing `self.cardinalities.items()` or `self.neighbors()`

`weights` all errors out on either key errors (probably same as `spatial lag`) or the now-identified `pyShpIO`/`pyDbfIO` error. 

`Wsets` fails on all tests, showing real poor calculation of neighbors. No surprise there. Fixing `IO` should fix this. 
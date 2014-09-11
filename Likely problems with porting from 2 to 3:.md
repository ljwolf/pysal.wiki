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

## post-tests in FileIO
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
# FileIO: Metaclass declarataion
## pre-test research
Recommendations from python3porting state that simply allowing `Metaclass = type` will work. 
But python3porting also recommends that, if we have complex metaclass issues, to try using [six].(https://pypi.python.org/pypi/six). Using [https://github.com/mitsuhiko/python-modernize](python-modernize) gives a set of 

Currently, the issue looks like it has to do with changes in cStringIO's move to the (io)[https://docs.python.org/3/library/io.html] module and automated string conversion in these translation tools. 

Advice [here](http://lucumr.pocoo.org/2013/5/21/porting-to-python-3-redux/) shows the metaclass conversion itself shouldn't be too difficult. Isolating the problem and getting travis to test it correctly seems to be the most difficult part right now. 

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

# 2to3 full file conversion
For some reason, 2to3 converted a few files like `weights/_contW_binning` or `spreg/utils` wholesale, without saving a line by line dif. Not sure what's up.

# Other testing
looks like there are really three big bug sets.

KeyErrors - no clue
IO errors - really only affecting `StringIO` stuff on r/w operations from `pyShpIO` or `pyDbfIO`
Float conversion - no clue

#Nosetests Issues
Nose fully supports python3. However, nose plugins (like [nose-exclude](https://bitbucket.org/kgrandis/nose-exclude)) dont! This is pits, as the automated tests check through contrib. I'm thinking about just removing contrib for this conversion process only. 

Dropping contrib, we get [these nosetests failures](http://www.public.asu.edu/~lwolf2/dev/pysal_nosetests_python-modernize.txt). Importantly, none are errors. 

However, this is perplexing, as these are failures introduced by python-modernize :(

All except the last two errors appear to be numerical precision errors, with comparisons returning values that are off by the last digit.

The second set of errors is in the weights stuff, and I'm not sure what's up there. 



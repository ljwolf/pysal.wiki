In order to have Python 2.7 and Python 3.4+ compliant code, we need to convert the pysal code upwards from a modernized codebase. Since some constructs in pysal (like FileIO) started while Python 2.* versions were becoming solidified, we need to have a solid, effective Pysal written in solid 2.7 idioms. 

To get this codebase, fork the project and make a branch. 

Then, use [python-modernize](https://github.com/mitsuhiko/python-modernize) to convert PySAL into something with consistent 2.7 idioms. This may break compatibility with Python 2.5 and below. Once you have `python-modernize`  installed and in your `$PATH`, use the command `python-modernize -nw --future-unicode ./pysal` in the root of the git directory to convert all the code within the module to modern Python 2.7 idioms. This command is saying to overwrite all files that change without making backups. In addition, this replaces ambiguous unicode strings with Python2.7's native compatibility package, `__future__`. This does _NOT_ convert the FileIO mess with `io.StringIO` and the `struct` module  being used where `BytesIO` may be the more natural 2.7 idiom.

Then, use the standard `2to3` python module to convert the now-modernized PySAL base to Python 3 using the function call `2to3 -nw ./pysal`. This will overwrite all changed files without making a backup, so that you can add and commit the code easily using git. From here, if you start a `python3` interpreter in the git root, you should be able to `import pysal` without it failing. _This does not mean the library works in total_, as IO is broken. 

To run the nosetests and see what is broken, you have to have `nosetests-3.4` installed. Use `pip3 install nosetests` to get them. 

One issue is that `nose-exclude` does not work in Python 3. We currently use nose-exclude to avoid testing contrib. To prevent `nose` from testing contrib, simply delete the module or move it out of the pysal core, so that it no longer can be called with `pysal.contrib`. _This is a temporary solution_.

Going forward, there seems to be issues only in `FileIO`, and only in making the existing `StringIO` idioms work with Python 3's new, stricter divisions between strings and bytes in the [io](https://docs.python.org/3/library/io.html) module. 

One thing I have explored that may be desirable is making a dedicated `Vagrantfile` for Python 3 testing. Converting the existing Ubuntu-based image over should be easy, and I already have made one using Arch Linux as a base, so that there is minimal overhead.
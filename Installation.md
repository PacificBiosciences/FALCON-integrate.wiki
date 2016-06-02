# The easy way
```
unset PYTHONPATH
export PYTHONPATH
git clone git://github.com/PacificBiosciences/FALCON-integrate.git
cd FALCON-integrate
git checkout 0.4.0  # or whatever version you want
make init
make virtualenv
make check
make -j install
make test  # to run a simple one
```
## Explanation
A small [makefile][] in **[FALCON-integrate][]** uses a pattern-matching rule ([`%:`](http://www.gnu.org/software/make/manual/make.html#Pattern-Rules)) to delegate most targets to a larger makefile in **[FALCON-make][]**, within a Python **[virtualenv][]**.

**[FALCON-make][]** builds and installs the dependencies, and runs a smoke test in **[FALCON-examples]**.

**[FALCON-examples][]** contains a variety of test-cases, some of which are available publicly. It uses **[git-sym][]** to retrieve data, in order to keep the repository size small. You can use **[FALCON-examples][]** as a template for your own testing.

## Choosing a version
We use git's tagging feature to track a set of particular combination of submodules.  If you want to track your own modifications, you should fork the relevent repository, make your modifications and use your own `FALCON-integrate` fork to track it.  As of September 7th, 2016, the lastest tagged release is `0.4.0`. To install that, it is the same as installing the latest master branch, but you need to add `git checkout 0.4.0` to specify the particular combination of the dependent submodules.

[FALCON-integrate]:
  https://github.com/pb-cdunn/FALCON-integrate
[FALCON-examples]:
  https://github.com/pb-cdunn/FALCON-examples
[FALCON-make]:
  https://github.com/pb-cdunn/FALCON-make
[git-sym]:
  https://github.com/cdunn2001/git-sym
[gnu-make]:
  http://www.gnu.org/software/make/manual/make.html
[virtualenv]:
  http://docs.python-guide.org/en/latest/dev/virtualenvs/
[makefile]:
  https://github.com/PacificBiosciences/FALCON-integrate/blob/master/makefile
  "GNU makefile"

### `PYTHONPATH`
Note that Python checks `PYTHONPATH` directories ahead of `site-packages/`. That's just how Python works. So if you are using **virtualenv**, you must beware anything which already exists in your `PYTHONPATH`. Or simply unset it.

On the other hand, if you *want* to set your own `PYTHONPATH`, then as an alternative to **virtualenv**, you could use your own `PYTHONUSERBASE` directory.

*    https://pip.pypa.io/en/stable/user_guide/#user-installs
*    https://www.python.org/dev/peps/pep-0370/
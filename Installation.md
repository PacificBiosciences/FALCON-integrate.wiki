# The easy way
```
git clone git://github.com/PacificBiosciences/FALCON-integrate.git
cd FALCON-integrate
git checkout master  # or whatever version you want
make init
make bootstrap  # well, not technically bootstrapping
make check
make -j install
make test  # to run a simple one
```

## Dependencies
### Python-2.7.9
We recommend using **Anaconda**.

* https://docs.continuum.io/anaconda/install

Whatever you use, be sure to add your Python directory to your `PATH`.

### pip
We use `pip` here. If you do not have it yet, we install
it for you via `make bootstrap`.

* https://pip.pypa.io/en/stable/installing/

### Git
You also need a fairly recent version of **git**, at least `1.7` for full submodules support.

### PATH
Before running tests, you need to add the new `bin` to your `PATH`. With defaults,

    export PYTHONUSERBASE=$(python -c 'import site; print site.userbase')
    export PATH=${PYTHONUSERBASE}/bin

## Explanation
A small [makefile][] in **[FALCON-integrate][]** uses a pattern-matching rule ([`%:`](http://www.gnu.org/software/make/manual/make.html#Pattern-Rules)) to delegate most targets to a larger makefile in **[FALCON-make][]**, within a Python **[virtualenv][]**.

**[FALCON-make][]** builds and installs the dependencies, and runs a smoke test in **[FALCON-examples]**.

**[FALCON-examples][]** contains a variety of test-cases, some of which are available publicly. It uses **[git-sym][]** to retrieve data, in order to keep the repository size small. You can use **[FALCON-examples][]** as a template for your own testing.

## Choosing a version
We use git's tagging feature to track a set of particular combination of submodules.  If you want to track your own modifications, you should fork the relevent repository, make your modifications and use your own `FALCON-integrate` fork to track it.  The lastest tagged release is [here](https://github.com/PacificBiosciences/FALCON-integrate/releases). To install that, it is the same as installing the latest master branch, but you need to add `git checkout <version` to specify the particular combination of the dependent submodules.

### virtualenv
We strongly recommend relying on `PYTHONUSERBASE` rather than **virtualenv**, which has caused us many problems. But if you want to try **virtualenv** yourself, please heed the following warning.

Python checks `PYTHONPATH` directories ahead of `site-packages/`. That's just how Python works. So if you are using **virtualenv**, you must beware anything which already exists in your `PYTHONPATH`. Or simply `unset PYTHONPATH`.

*    http://docs.python-guide.org/en/latest/dev/virtualenvs/
*    https://pip.pypa.io/en/stable/user_guide/#user-installs
*    https://www.python.org/dev/peps/pep-0370/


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
[makefile]:
  https://github.com/PacificBiosciences/FALCON-integrate/blob/master/makefile
  "GNU makefile"
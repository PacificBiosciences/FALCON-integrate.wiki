# The easy way
```
git clone git://github.com/PacificBiosciences/FALCON-integrate.git
cd FALCON-integrate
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
See [Introduction](../Introduction) for more explanation

- git checkout 0.4.0  # or whatever version you want
- **make clean**
- make init
- make virtualenv
- make check
- make -j install
- make test  # to run a simple one

note: do not run make clean after building, binaries are symlinked to the bin directory, not copied.


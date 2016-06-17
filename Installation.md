# The easy way #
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

# The Hard Way on CentOS 7
```bash
$ unset PYTHONPATH
$ export PYTHONPATH
$ git clone git://github.com/PacificBiosciences/FALCON-integrate.git
$ cd FALCON-integrate
$ git checkout 0.4.0  # or whatever version you want
$ make init
$ make virtualenv
mkdir -p /home/UNIXHOME/mlakata/git/FALCON-integrate/fc_env
python2.7 virtualenv/virtualenv.py --no-site-packages  --always-copy /home/UNIXHOME/mlakata/git/FALCON-integrate/fc_env
Cannot find file lib (bad symlink)
make checkNew python executable in /home/UNIXHOME/mlakata/git/FALCON-integrate/fc_env/bin/python2.7
Also creating executable in /home/UNIXHOME/mlakata/git/FALCON-integrate/fc_env/bin/python
Installing setuptools, pip, wheel...
  Complete output from command /home/UNIXHOME/mlaka...fc_env/bin/python2.7 - setuptools pip wheel:
  Traceback (most recent call last):
  File "<stdin>", line 4, in <module>
  File "/usr/lib64/python2.7/tempfile.py", line 32, in <module>
    import io as _io
  File "/usr/lib64/python2.7/io.py", line 51, in <module>
    import _io
ImportError: No module named _io
----------------------------------------
...Installing setuptools, pip, wheel...done.
Traceback (most recent call last):
  File "virtualenv/virtualenv.py", line 2316, in <module>
    main()
  File "virtualenv/virtualenv.py", line 708, in main
    symlink=options.symlink)
  File "virtualenv/virtualenv.py", line 941, in create_environment
    download=download,
  File "virtualenv/virtualenv.py", line 897, in install_wheel
    call_subprocess(cmd, show_stdout=False, extra_env=env, stdin=SCRIPT)
  File "virtualenv/virtualenv.py", line 792, in call_subprocess
    % (cmd_desc, proc.returncode))
OSError: Command /home/UNIXHOME/mlaka...fc_env/bin/python2.7 - setuptools pip wheel failed with error code 1
make: *** [virtualenv] Error 1
pa-dev01 (master)$ module add python/2.7.9
pa-dev01 (master)$ make virtualenv
mkdir -p /home/UNIXHOME/mlakata/git/FALCON-integrate/fc_env
python2.7 virtualenv/virtualenv.py --no-site-packages  --always-copy /home/UNIXHOME/mlakata/git/FALCON-integrate/fc_env
New python executable in /home/UNIXHOME/mlakata/git/FALCON-integrate/fc_env/bin/python2.7
Not overwriting existing python script /home/UNIXHOME/mlakata/git/FALCON-integrate/fc_env/bin/python (you must use /home/UNIXHOME/mlakata/git/FALCON-integrate/fc_env/bin/python2.7)
Installing setuptools, pip, wheel...
  Complete output from command /home/UNIXHOME/mlaka...fc_env/bin/python2.7 - setuptools pip wheel:
  Traceback (most recent call last):
  File "<stdin>", line 4, in <module>
  File "/opt/python-2.7.9/lib/python2.7/tempfile.py", line 35, in <module>
    from random import Random as _Random
  File "/opt/python-2.7.9/lib/python2.7/random.py", line 49, in <module>
    import hashlib as _hashlib
  File "/opt/python-2.7.9/lib/python2.7/hashlib.py", line 138, in <module>
    _hashlib.openssl_md_meth_names)
AttributeError: 'module' object has no attribute 'openssl_md_meth_names'
----------------------------------------
...Installing setuptools, pip, wheel...done.
Traceback (most recent call last):
  File "virtualenv/virtualenv.py", line 2316, in <module>
    main()
  File "virtualenv/virtualenv.py", line 708, in main
    symlink=options.symlink)
  File "virtualenv/virtualenv.py", line 941, in create_environment
    download=download,
  File "virtualenv/virtualenv.py", line 897, in install_wheel
    call_subprocess(cmd, show_stdout=False, extra_env=env, stdin=SCRIPT)
  File "virtualenv/virtualenv.py", line 792, in call_subprocess
    % (cmd_desc, proc.returncode))
OSError: Command /home/UNIXHOME/mlaka...fc_env/bin/python2.7 - setuptools pip wheel failed with error code 1
make: *** [virtualenv] Error 1
$ cd ..
$ rm -rf FALCON-integrate
$ ssh login14-biofx01
```

now continue the instructions in [The easy way](#the-easy-way).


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
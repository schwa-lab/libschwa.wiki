## Building

To generate the configure script initially, or any time that you change the build dependency structure, rerun `./autoreconf.sh`.

```bash
$ ./autoreconf.sh
```

This runs the appropriate autotools command. Once you have a configure script, compile the source in debug mode (`-O0 -g -g3`). If you'd like the resultant binaries in one place, you might want to setup a temporary workspace to build libschwa into.

```bash
$ D=/tmp/$(whoami)/working
$ mkdir -p ${D}
$ ./configure --enable-debug --prefix=${D}
$ make
```

Running the unit tests can be done with `make check`.

```bash
$ make check
```

The doxygen documentation can be built by `make docs`. The configure script currently does not detect if you have doxygen installed or not.

```bash
$ make docs
```

Lines of code can be counted using `make wc`. This excludes unittests and automatically generated source code.

```bash
$ make wc
```

## Branching

This project uses the [nvie branching model](http://nvie.com/posts/a-successful-git-branching-model/). Please follow that branching model when creating feature branches.
The debug builds are linked against [gperftools](https://code.google.com/p/gperftools/wiki/GooglePerformanceTools) if they're installed on your system. If you'd like to not link against these libraries but they are installed on your system, update `./src/lib/Makefile.am` and rerun `./autoreconf.sh`.

```bash
$ ./libtool --mode=execute env CPUPROFILE=/tmp/tim/foo.cpuprofile ./bin/foo
$ ./libtool --mode=execute google-pprof --svg ./bin/foo /tmp/foo.cpuprofile > /tmp/foo.svg
```

## Using GDB with libtool

Normal invocation of `gdb` on the libtool created executable doesn't work as it's a shell script wrapper around the actual executable.
```bash
$ gdb --args ./src/apps/dr-count/dr-count -e -a -i test.dr -d 'doc.doc_id'
"src/apps/dr-count/dr-count": not in executable format: File format not recognised
```

To get around this, invoke the executable via libtool itself (the system libtool wrapper, in fact):
```bash
$ ./libtool --mode=execute gdb --args ./src/apps/dr-count/dr-count -e -a -i test.dr -d 'doc.doc_id'
```
Normal invocation of `gdb` on the libtool created executable doesn't work as it's a shell script wrapper around the actual executable.
```bash
$ gdb --args ./src/apps/dr-count/dr-count -e -a -i test.dr -d 'x'
"src/apps/dr-count/dr-count": not in executable format: File format not recognised
```

To get around this, invoke the executable via libtool itself:
```bash
$ libtool --mode=execute gdb --args ./src/apps/dr-count/dr-count -e -a -i test.dr -d 'x'
```
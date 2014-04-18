# Schwa Lab core NLP tools (libschwa)

libschwa is written in C++11, and as such, you will need a compiler that supports C++11. The autoconf macro which detects compiler support for this is `./m4/ax_cxx_compile_stdcxx_11.m4`.

The distributed processing components and binaries are only built if [ZeroMQ](http://zeromq.org/) (libzmq >= 3) is found.

The debug builds are linked against [gperftools](https://code.google.com/p/gperftools/wiki/GooglePerformanceTools) if they're found on the system.

## For Users

* [[Installing]]


## For Developers

* [[Development]]
* [[Debugging]]
* [[Releasing]]

## Internal Documentation

* [[Docrep Wire Protocol]]
* [[Unicode]]

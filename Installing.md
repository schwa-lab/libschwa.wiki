`libschwa` is written in C++11, and as such, you will need a compiler that supports C++11. The autoconf macro which detects compiler support for this is `./m4/ax_cxx_compile_stdcxx_11.m4`.

The distributed processing components and binaries are only built if [ZeroMQ](http://zeromq.org/) (libzmq >= 3) is found.

The debug builds are linked against [gperftools](https://code.google.com/p/gperftools/wiki/GooglePerformanceTools) if they're found on the system.

## Homebrew
```bash
$ brew tap schwa-lab/homebrew-schwa
$ brew install libschwa
```

## From source

Download the latest release from the [[releases page|https://github.com/schwa-lab/libschwa/releases/latest]].

Autotools is required to be installed, and the depenencies listed above are optional:
```bash
$ brew install zeromq3 gperftools autoconf automake libtool
```

Building from source:
```bash
$ tar zxf libschwa-VERSION.tar.gz
$ cd libschwa-VERSION
$ ./configure
$ make
$ make check  # Run the unit tests to make sure everything works on your system.
$ make install
```

## Building with clang
The same as above, except set `CC` and `CXX` during `configure`:
```bash
$ ./configure CC=clang CXX=clang++
````

## On a Schwa Lab machine
```bash
$ sudo apt-get install libschwa
```

## On an Ubuntu 12.04 machine

To install a version of `gcc` that is compatible:
```bash
# PPA for gcc-4.8 
sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test 
sudo apt-get update 
sudo apt-get install -y gcc-4.8 g++-4.8 
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 40 \
                         --slave /usr/bin/g++ g++ /usr/bin/g++-4.8 
sudo update-alternatives --config gcc
```

To unpack the tarball and make a `.deb` package:
```bash
sudo apt-get install checkinstall
cd /path/to/unpacked/tarball
./configure
sudo checkinstall --exclude=/selinux,/selinux/context
```

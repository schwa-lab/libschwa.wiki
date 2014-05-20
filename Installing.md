## Homebrew
```bash
$ brew install https://raw.githubusercontent.com/schwa-lab/libschwa/develop/dist/libschwa.rb
```

## From source

Download the latest release from the [[releases page|https://github.com/schwa-lab/libschwa/releases/latest]].
```bash
$ tar zxf libschwa-VERSION.tar.gz
$ cd libschwa-VERSION
$ ./configure
$ make
$ make check  # Run the unit tests to make sure everything works on your system.
$ make install
```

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
make
sudo checkinstall --exclude=/selinux,/selinux/context
```
# Building [![To Japanese](../wiki/images/en.png)](Build_jpn)
The build method for FULLOCK is explained below.

1. Install prerequisites before compiling
- Debian / Ubuntu

 ```
aptitude update
aptitude install git autoconf autotools-dev gcc g++ make gdb dh-make fakeroot dpkg-dev devscripts libtool pkg-config
 ```

- Fedora / CentOS

 ```
yum install git autoconf automake gcc libstdc++-devel gcc-c++ make libtool
 ```

1. Clone source codes from Github

 ```
$ git clone git@github.com:yahoojapan/k2hftfuse.git
 ```

1. Building and installing FULLOCK

 ```
$ ./autogen.sh
$ ./configure
$ make
$ sudo make install
 ```

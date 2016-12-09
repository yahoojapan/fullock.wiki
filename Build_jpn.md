# ビルド方法 [![To English](../wiki/images/jp.png)](Build)
FULLOCKをビルドする方法を説明します。

1. 事前環境
- Debian / Ubuntu

 ```
aptitude update
aptitude install git autoconf autotools-dev gcc g++ make gdb dh-make fakeroot dpkg-dev devscripts libtool pkg-config
 ```

- Fedora / CentOS

 ```
yum install git autoconf automake gcc libstdc++-devel gcc-c++ make libtool
 ```

1. clone

 ```
$ git clone git@github.com:yahoojapan/k2hftfuse.git
 ```

1. ビルド、インストール：FULLOCK

 ```
$ ./autogen.sh
$ ./configure
$ make
$ sudo make install
 ```

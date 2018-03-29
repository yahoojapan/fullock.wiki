# ビルド方法 [![To English](../wiki/images/jp.png)](Build)
FULLOCKをビルドする方法を説明します。

1. 事前環境

- Debian / Ubuntu
 ```
$ sudo aptitude update
$ sudo aptitude install git autoconf autotools-dev gcc g++ make gdb dh-make fakeroot dpkg-dev devscripts libtool pkg-config
 ```

- Fedora / CentOS
 ```
$ sudo yum install git gcc-c++ make libtool
 ```

1. clone

 ```
$ git clone git@github.com:yahoojapan/fullock.git
 ```

1. ビルド、インストール：FULLOCK

 ```
$ ./autogen.sh
$ ./configure
$ make
$ sudo make install
 ```

# Building [![To Japanese](../wiki/images/en.png)](Build_jpn)
The build method for FULLOCK is explained below.

1. Install prerequisites before compiling

- Debian / Ubuntu
 ```
$ sudo apt update
$ sudo apt install git autoconf automake libtool g++
 ```

- Fedora / CentOS
 ```
$ sudo yum install git gcc-c++ make libtool
 ```

1. Clone source codes from Github

 ```
$ git clone git@github.com:yahoojapan/fullock.git
 ```

1. Building and installing FULLOCK

 ```
$ ./autogen.sh
$ ./configure
$ make
$ sudo make install
 ```

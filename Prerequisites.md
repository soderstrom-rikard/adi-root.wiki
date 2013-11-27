The following is taken from http://blackfin.uclinux.org/doku.php?id=installing_linux

---

After getting your distribution installed (which is beyond the scope of this documentation), please make sure you have these packages installed (as well as the development versions of them):

    binutils
    gcc
    glibc development files
    ncurses
    zlib
    texinfo
    GTK+
    QT
    TCL/TK
    host side kernel source

### apt-get based distributions

The Debian tool apt-get Advanced Packaging Tool (APT), is very popular, has been adopted by many distributions, as well as Debian based Distributions including Ubuntu.

You can type this exact sequence from the command line. This works on Ubuntu 7.10 _Gutsy Gibbon_ - Release i386 (20071016) - other versions, or other apt-get distributions may vary, but should be close.

##### Ensure you are using the latest packages for everything on your system:
```bash
    $ sudo apt-get upgrade
```
##### Install all the mandatory prerequisites for building c, c++ and kernel compiling
```bash
    $ sudo apt-get install autoconf automake bash binutils bison bzip2 \
       coreutils flex gawk gcc gettext grep intltool iputils-ping libtool \
       linux-libc-dev liblzo2-dev liblzo2-2 libncurses5 libreadline5 \
       libglib2.0-dev libreadline-gplv2-dev libncurses5-dev m4 \
       make pax-utils pkg-config rpm texinfo zlib1g zlib1g-dev uuid-dev
```
##### Install packages required for Fortran development:
```bash
    $ sudo apt-get install libgmp3-dev libmpfr-dev
```
##### If you want to build tools that use Tcl/Tk/X (insight)
```bash
    $ sudo apt-get install libx11-dev
```
##### If you want to use ”make xconfig” instead of ”make menuconfig”, you need a few other things:
```bash
    $ sudo apt-get install g++ qt3-apps-dev libgtk2.0-dev libglade2-dev qt4-qmake
```
##### Install packages required for USB JTAG:
```bash
    $ sudo apt-get install libusb-dev libftdi-dev
```
##### Install all the optional tools needed for testing the toolchain:
```bash
    $ sudo apt-get install bc dejagnu expect psmisc rsh-client xvfb
```
##### Install all the optional tools to help and assist development
```bash
    $ sudo apt-get install ckermit diffstat ftp lrzsz minicom \
                 rsh-client ssh openssh-server subversion tftp-hpa tftpd-hpa  \
                 tree vim xinetd patch git-core 
```
##### If you want to build to a toolchain to run in Windows via mingw
```bash
    $ sudo apt-get install mingw32 nsis
```

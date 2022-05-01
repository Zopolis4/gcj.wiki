Welcome to the gcj wiki!

This is the de facto readme, given that I don't want to modify the gcc source tree.

# Contributing:

Currently, this code will build on a default configuration of gcc. However, if you enable java, it will break for reasons beyond me. Any and all help is welcome in figuring this out

```
make[4]: Entering directory '/home/zopolis4/gcjbuild/x86_64-pc-linux-gnu/libstdc++-v3'
true "AR_FLAGS=rc" "CC_FOR_BUILD=gcc" "CC_FOR_TARGET=/home/zopolis4/gcjbuild/./gcc/xgcc -B/home/zopolis4/gcjbuild/./gcc/" "CFLAGS=-g -O2" "CXXFLAGS=-g -O2 -D_GNU_SOURCE" "CFLAGS_FOR_BUILD=-g -O2" "CFLAGS_FOR_TARGET=-g -O2" "INSTALL=/usr/bin/install -c" "INSTALL_DATA=/usr/bin/install -c -m 644" "INSTALL_PROGRAM=/usr/bin/install -c" "INSTALL_SCRIPT=/usr/bin/install -c" "LDFLAGS=" "LIBCFLAGS=-g -O2" "LIBCFLAGS_FOR_TARGET=-g -O2" "MAKE=make" "MAKEINFO=makeinfo --split-size=5000000 --split-size=5000000   " "SHELL=/bin/bash" "RUNTESTFLAGS=" "exec_prefix=/usr/local" "infodir=/usr/local/share/info" "libdir=/usr/local/lib" "includedir=/usr/local/include" "prefix=/usr/local" "tooldir=/usr/local/x86_64-pc-linux-gnu" "gxx_include_dir=/usr/local/include/c++/12.0.1" "AR=ar" "AS=/home/zopolis4/gcjbuild/./gcc/as" "LD=/home/zopolis4/gcjbuild/./gcc/collect-ld" "RANLIB=ranlib" "NM=/home/zopolis4/gcjbuild/./gcc/nm" "NM_FOR_BUILD=" "NM_FOR_TARGET=nm" "DESTDIR=" "WERROR=" DO=all multi-do # make
make[4]: Leaving directory '/home/zopolis4/gcjbuild/x86_64-pc-linux-gnu/libstdc++-v3'
make[3]: Leaving directory '/home/zopolis4/gcjbuild/x86_64-pc-linux-gnu/libstdc++-v3'
make[2]: Leaving directory '/home/zopolis4/gcjbuild/x86_64-pc-linux-gnu/libstdc++-v3'
make[1]: Leaving directory '/home/zopolis4/gcjbuild'
make: *** [Makefile:1078: all] Error 2                    ^~~~~~~~~~~~~~~~~~~~~~~~
```

## Will this be integrated into gcc?

I hope so!
Right now I'm still waiting on a [response](https://gcc.gnu.org/pipermail/gcc-patches/2022-April/593314.html).
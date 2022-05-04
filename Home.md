Welcome to the gcj wiki!

This is the de facto readme, given that I don't want to modify the gcc source tree.

The mster branch is where active development happens, and pushes are only made to gcjmainbuild once mstr progresses further in the bootstrap process than gcjmainbuild.

# Contributing:

The current combination of configure flags required to progress the furthest into the bootstrap process are `--disable-libstdcxx --disable-bootstrap --enable-languages=java`. The current aim is to have gcj bootstrap and compile fully with all languages enabled (`--enable-languages=ada,c, c++,d,fortran,go,java,lto,objc,obj-c++`), and any and all help is welcome. After that, the plan is to replace GNU Classpath with the OpenJDK, making gcj a fully featured compiler, and then to go about modernizing it.

## Will this be integrated into gcc?

That is the eventual aim, with the hope that it will be merged once it is at a functional state, then the OpenJDK work and similar will be conducted here then merged into upstream, or just directly committed to upstream.
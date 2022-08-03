Welcome to the gcj wiki!

This is the de facto readme, given that I don't want to modify the gcc source tree.

# Branches:
The msterstable branch follows the Debian definition of stable (no regressions), and will only be update every so often when the mster branch has sucessfully rebased on upstream and progressed further into the bootstrap process. The msterrebase branch is where active development happens, although the most up to date branch atm is msterstable due to the large progress being made into the bootstrap process.

# Contributing:

The current configure flags being used to compile gcj are `--enable-languages=java --enable-maintainer-mode`. The current aim is to have gcj bootstrap and compile fully with all languages enabled (`--enable-languages=ada,c,c++,d,fortran,go,java,lto,objc,obj-c++`), and any and all help is welcome. After that, the plan is to replace GNU Classpath with the OpenJDK, making gcj a fully featured compiler, and then to go about further modernizing it.

Currently, bootstrapping breaks on a gcc upstream [issue](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=69410).

# Will this be integrated into gcc?

That is the eventual aim, with the hope that it will be merged once it is at a functional state, then the OpenJDK work and similar will be conducted here then merged into upstream, or just directly committed to upstream.
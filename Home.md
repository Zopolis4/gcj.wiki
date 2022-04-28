Welcome to the gcj wiki!

This is the de facto readme, given that I don't want to modify the gcc source tree.

# Contributing:

Currently, this code will build on a default configuration of gcc. However, if you enable java, it will break on a number of errors (see below). Any and all help is welcome in tackling these errors.

```
../../gcj/gcc/java/lang.cc:70:31: error: ‘handle_nonnull_attribute’ was not declared in this scope
   70 |                               handle_nonnull_attribute, NULL },
      |                               ^~~~~~~~~~~~~~~~~~~~~~~~
```

## Will this be integrated into gcc?

I hope so!
Right now I'm still waiting on a [response](https://gcc.gnu.org/pipermail/gcc-patches/2022-April/593314.html).
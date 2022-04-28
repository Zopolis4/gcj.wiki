Welcome to the gcj wiki!

This is the de facto readme, given that I don't want to modify the gcc source tree.

# Contributing:

Currently, this code will build on a default configuration of gcc. However, if you enable java, it will break on a number of errors (see below). Any and all help is welcome in tackling these errors.

Formatting error:
```
../../gcj/gcc/java/jcf-parse.cc: In function ‘void jcf_parse(JCF*)’:
../../gcj/gcc/java/jcf-parse.cc:1429:66: error: unquoted whitespace character ‘\x0a’ in format [-Werror=format-diag]
 1429 |     fatal_error (input_location, "error in constant pool entry %d\n", code);
```

## Will this be integrated into gcc?

I hope so!
Right now I'm still waiting on a [response](https://gcc.gnu.org/pipermail/gcc-patches/2022-April/593314.html).
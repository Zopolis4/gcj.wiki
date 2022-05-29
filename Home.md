Welcome to the gcj wiki!

This is the de facto readme, given that I don't want to modify the gcc source tree.

# Branches:
The msterstable branch follows the Debian definition of stable (no regressions), and will only be update every so often when the mster branch has sucessfully rebased on upstream and progressed further into the bootstrap process. The mster branch is where active development happens, although the most up to date branch atm is msterrebase.

# Contributing:

The current configure flags being used to compile gcj are `--enable-languages=java --enable-maintainer-mode`. The current aim is to have gcj bootstrap and compile fully with all languages enabled (`--enable-languages=ada,c, c++,d,fortran,go,java,lto,objc,obj-c++`), and any and all help is welcome. After that, the plan is to replace GNU Classpath with the OpenJDK, making gcj a fully featured compiler, and then to go about further modernizing it.

Currently, bootstrapping breaks on an [incorrect allocation of CNI classes](https://gcc.gnu.org/pipermail/gcc-help/2022-May/141597.html), leading to errors such as:

```shell
../../../../gcj/libjava/prims.cc: In function ‘void _Jv_catch_segv(int,
siginfo_t*, void*)’:
../../../../gcj/libjava/prims.cc:182:23: internal compiler error:
Segmentation fault
  182 |     = new java::lang::NullPointerException;
      |                       ^~~~~~~~~~~~~~~~~~~~
0x11bd5af crash_signal
        ../../gcj/gcc/toplev.cc:322
0x7f56707c8d5f ???
        ./signal/../sysdeps/unix/sysv/linux/x86_64/sigaction.c:0
0xbda1b4 location_wrapper_p(tree_node const*)
        ../../gcj/gcc/tree.h:4210
0xbda1b4 tree_strip_any_location_wrapper(tree_node*)
        ../../gcj/gcc/tree.h:4222
0xbda1b4 is_overloaded_fn(tree_node*)
        ../../gcj/gcc/cp/tree.cc:2565
0xbda4d8 really_overloaded_fn(tree_node*)
        ../../gcj/gcc/cp/tree.cc:2607
0xa70eba build_new_1
        ../../gcj/gcc/cp/init.cc:3343
0xa73831 build_new(unsigned int, vec<tree_node*, va_gc, vl_embed>**,
tree_node*, tree_node*, vec<tree_node*, va_gc, vl_embed>**, int, int)
        ../../gcj/gcc/cp/init.cc:4068
0xb2d1b7 cp_parser_new_expression
        ../../gcj/gcc/cp/parser.cc:9307
0xb2d821 cp_parser_unary_expression
        ../../gcj/gcc/cp/parser.cc:8895
0xafbc36 cp_parser_binary_expression
        ../../gcj/gcc/cp/parser.cc:10043
0xafc7be cp_parser_assignment_expression
        ../../gcj/gcc/cp/parser.cc:10347
0xafeb61 cp_parser_constant_expression
        ../../gcj/gcc/cp/parser.cc:10650
0xafec61 cp_parser_initializer_clause
        ../../gcj/gcc/cp/parser.cc:25340
0xb0234c cp_parser_initializer
        ../../gcj/gcc/cp/parser.cc:25280
0xb325e3 cp_parser_init_declarator
        ../../gcj/gcc/cp/parser.cc:22844
0xb0c738 cp_parser_simple_declaration
        ../../gcj/gcc/cp/parser.cc:15315
0xb0e4d0 cp_parser_declaration_statement
        ../../gcj/gcc/cp/parser.cc:14394
0xb0ed49 cp_parser_statement
        ../../gcj/gcc/cp/parser.cc:12471
0xb0fc9d cp_parser_statement_seq_opt
        ../../gcj/gcc/cp/parser.cc:12883
Please submit a full bug report, with preprocessed source (by using
-freport-bug).
Please include the complete backtrace with any bug report.
See <https://gcc.gnu.org/bugs/> for instructions.
make[5]: *** [Makefile:9945: prims.lo] Error 1
make[5]: Leaving directory
'/home/zopolis4/gcjbuild/x86_64-pc-linux-gnu/32/libjava'
make[4]: *** [Makefile:10258: all-recursive] Error 1
make[4]: Leaving directory
'/home/zopolis4/gcjbuild/x86_64-pc-linux-gnu/32/libjava'
make[3]: *** [Makefile:12792: multi-do] Error 1
make[3]: Leaving directory
'/home/zopolis4/gcjbuild/x86_64-pc-linux-gnu/libjava'
make[2]: *** [Makefile:12758: all-multi] Error 2
make[2]: Leaving directory
'/home/zopolis4/gcjbuild/x86_64-pc-linux-gnu/libjava'
make[1]: *** [Makefile:23521: all-target-libjava] Error 2
make[1]: Leaving directory '/home/zopolis4/gcjbuild'
make: *** [Makefile:1085: all] Error 2
```

If you want to help, the best thing you can do is to try and bisect the issue. Something must have changed between 37b204de605563e7932e26099d28ea8c86cb1935 and b43836914bdc2a37563cf31359b2c4803bfe4374, so the issue can eventually be bisected. In order to bisect, you'll need to bisect without checking out (`git bisect start --no-checkout`), and reapply all of my work on the mstermerge branch onto the commit you are rebasing on. 

# Will this be integrated into gcc?

That is the eventual aim, with the hope that it will be merged once it is at a functional state, then the OpenJDK work and similar will be conducted here then merged into upstream, or just directly committed to upstream.
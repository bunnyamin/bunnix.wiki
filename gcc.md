
# Compile
## Configure
* [Environment variables](#environment-variables) that can be passed directly to configure.
* [Variables](#variables) that can be passed directly to configure or exported as environment variables.

Path to `AS` and `LD` can be defined using
* `--with-as="/path/to/$TARGET-as"`
* `--with-ld="/path/to/$TARGET-ld"`
and should also define
* `--with-gnu-as`
* `--with-gnu-ld`
respectively.

### Common installation paths
* `--srcdir` defines the path to source directory.
* `--prefix` defines path for architecture-independent files. Default `/usr/local`.
* `--exec-prefix` defines path for architecture-dependent files. Default `$PREFIX`.
* `--bindir` defines path for user binaries. Default `$EPREFIX/bin`.
* `--libdir` defines path for object code libraries. Default `$EPREFIX/lib`.
* `--libexecdir` defines path to program specific executables. Default `$EPREFIX/libexec`.
* `--includedir` defines path for C header files. Default `$PREFIX/include`.

### Cross compiler
* `--with-build-sysroot`
  when build system (`$MACHTYPE`) is building the system, which directory to use
  to build GCC.
* `--with-build-time-tools`
  defines path to target tools during the build.
* `--enable-version-specific-runtime-libs`
  "Specify that runtime libraries should be installed in the compiler specific
  subdirectory (`libdir/gcc`) rather than the usual places. In addition,
  \[`libstdc++`\] include files will be installed into `libdir` unless you
  overruled it by using `--with-gxx-include-dir=dirname`. Using this option is
  particularly useful if you intend to use several versions of GCC in parallel.
  The default is `yes` for `libada`, and `no` for the remaining libraries."
* `--with-native-system-header-dir`
  "Specifies that *dirname* is the directory that contains native system header
  files, rather than `/usr/include`. This option is most useful if you are
  creating a compiler that should be isolated from the system as much as possible.
  It is most commonly used with the `--with-sysroot` option and will cause GCC
  to search `dirname` inside the system root specified by that option."
  * `--with-sysroot=$SYSROOT` Specifies the sysroot directory.
    For example `/home/user/sysroot`.
  * `--with-native-system-header-dir=/usr/include` Tells GCC where to find system
    headers in the sysroot.
  * The path have to be absolute but its base is the sysroot. For example,
    `--with-native-system-header-dir=/different_include` becomes
    `/home/user/sysroot/different_include`
  * `--with-local-prefix`
     Do not specify /usr as the `--with-local-prefix`!
* `--disable-bootsrap`
    Bootstrapping GCC means building it multiple times to ensure correctness.
    When cross-compiling GCC to run on a different host, a full bootstrap is
    complex because stages 2 and 3 would need to run on the host system.
    Disabling bootstrap builds GCC only once. This is generally fine if you trust
    your build environment and initial cross-compiler.

## Make
* [Environment variables](#environment-variables) that can be passed directly to make.
* [Variables](#variables) that can be passed directly to make or exported as environment variables.

# Search paths
* [3.17 Options for Directory Search](https://gcc.gnu.org/onlinedocs/gcc/Directory-Options.html)

| Parameter | Comment
| --------- | -------
| `-B`      | Defines path for the compiler to binaries, library, include, and data files.
| `-I`      | Defines path for the linker to a directory containing headers.
| `-L`      | Defines path for the linker to a directory containing libraries.
| `-l`      | Defines path for the linker to a specific library file. For example `libc.so` is linked as `-lc`.
| `-Wl,option` | Defines *option* for the linker.
| `-iquote ‘$SYSROOT/quoted/'` | Note: One hyphen, no equal symbol, single quotes. The `-iquote` only affects header files that are included using the `#include` directive. For example, it is observed in `SEARCH_DIR("...")` when `ld.bfd --verbose`.
| `-iquote "=/quoted/"` | Note: One hyphen, no equal symbol, single or double quotes. Shorthand for defining `‘$SYSROOT/quoted/'`.

Note: LD `-I` defines `--dynamic-linker PROGRAM` not an include directory.

## Environment variables
Search paths can be defined as environment variables.
* [3.22 Environment Variables Affecting GCC](https://gcc.gnu.org/onlinedocs/gcc/Environment-Variables.html)

| Environment variable | Description
| -------------------- | -----------
| `LD_LIBRARY_PATH` | Defines path to *shared libraries* for the compiled program, after its compilation. Any static library should be included in the compiled binary.
| `LIBRARY_PATH` | Defines path to shared and static libraries for GCC before compilation.
| `PATH` | Defines path to binaries.

## Variables
GCC accepts some "implicit variables".
* [10.3 Variables Used by Implicit Rules](https://www.gnu.org/software/make/manual/make.html#Implicit-Variables)
* [GCC and linking environment variables and flags](https://stackoverflow.com/questions/16044020/gcc-and-linking-environment-variables-and-flags)

| Variable | Description
| -------- | -----------
| `AR`     | Defines host path to archive binary. Default is (Binutils) `ar`.
| `AS`     | Defines host path to assembler binary. Default is (Binutils) `as`.
| `LD`     | Defines host path to linker binary. Default is (Binutils) `ld`
| `CC`     | Defines host path to C compiler binary. Default is (GCC) `cc`.
| `CCX`    | Defines host path to C++ compiler binary. Default is (GCC) `g++`.
| `CPP`    | Defines host path to C preprocessor binary. Default is (GCC) `$(CC) -E`.
| `OBJCOPY`| Defines host path to `objcopy`. Default is (Binutils) `objcopy`.
| `OBJDUMP`| Defines host path to `objdump`. Default is (Binutils) `objdump`.
| `RANLIB` | Defines host path to `ranlib`. Default is (Binutils) `ranlib`.
| `STRIP`  | Defines host path to `strip`. Default is (Binutils) `strip`.

Arguments can be passed to each respective binary with variables named after
them and a "FLAGS" suffix. For example:
* `ARFLAGS`
* `ASFLAGS`
* `LDFLAGS`
* `CFLAGS`
* `CXXFLAGS`
* `CPPFLAGS`

Additionally each variable can be specified for the build or target compilation
by appending `_FOR_BUILD` and `_FOR_TARGET` respectively. For example
* `CC_FOR_BUILD`
* `CFLAGS_FOR_BUILD`
* `CFLAGS_FOR_TARGET`
Although, no official documentation has been found for `_FOR_BUILD`.

The library path to the linker can also be defined:
* `LDLIBS` Library flags or names given to compilers when they are supposed to
           invoke the linker, ‘ld’. `LOADLIBES` is a deprecated (but still supported)
           alternative to LDLIBS. Non-library linker flags, such as -L, should
           go in the `LDFLAGS` variable.

## System root
The system root defines a path that is prepended to header and library paths. For example:
* Defining the system root as `/path/to/sysroot/` ensures that the paths to header
  and library expand from it, that is if they are defined as `/usr/include/` and
  `/usr/lib/` respectively then their search paths become
  * `/path/to/sysroot/usr/include/` and `/path/to/sysroot/usr/lib/`

| Parameter | Comment
| --------- | -------
| `--sysroot=""` | Two hyphens
| `-isysroot ""` | One hyphen and no equal symbol

If only `-isysroot` is defined then it is prepended only to the header path.
If both `-isysroot` and `--sysroot` are defined then they are prepended to the
header and library path respectively.

# Debugging, errors, troubleshooting

## Building GCC requires GMP 4.2+, MPFR 3.1.0+ and MPC 0.8.0+
The error should be resolved by explicitly defining:
* `--with-gmp-include=/path/to/directory/`  and `--with-gmp-lib=/path/to/directory/`
* `--with-mpc-include=/path/to/directory/`  and `--with-mpc-lib=/path/to/directory/`
* `--with-mpfr-include=/path/to/directory/` and `--with-mpfr-lib=/path/to/directory/`
That is, the path to the directory where the header file and lib.so file resides respectively.
However, the error persisted and the `config.log` documented
```
/usr/include/gnu/stubs.h:7:11: fatal error: gnu/stubs-32.h: No such file or directory
    7 | # include <gnu/stubs-32.h>
```
despite explicitly defining `--disable-multiarch` and `--disable-multilib`, and
building in an exclusively 64-bit environment.

Executing `./contrib/download_prerequisites` resolved the issue, as it installed
all the necessary packages in the source root directory.
* The script requires `wget`
* It must be run from the source root directory

It should be possible to symbolically link to the packages, for example
* `ln -s /path/to/gmp /path/to/gcc/source/gmp`

## C compiler cannot create executables
Compilation fails because of error:
```
checking for C compiler default output file name...
configure: error: in `/path/to/gnu/gcc/8.4.0/compile-aarch64':
configure: error: C compiler cannot create executables
See `config.log' for more details.
```
The cause is either that the host or build system x86-64 binaries are used
instead of the target system aarch64 binaries, or the other way around, for
* `configure` and, or
* `make`.

The remedy is to define the path to the correct binaries. There are several
available methods:
* [Environment variables](#environment-variables) for `configure` and `make`
* [Variables](#variables)  for `configure` and `make`
* Compile [Configure](#configure) for `AS` and `LD`

## LD cannot find modules in path
Compilation fails because of error:
```
...
/path/to/sysroot/bin/aarch64-linux-gnu-ld: cannot find /path/to/sysroot/lib/libc.so.6 inside /path/to/sysroot/
/path/to/sysroot/bin/aarch64-linux-gnu-ld: cannot find /path/to/sysroot/lib/libc_nonshared.a inside /path/to/sysroot/
/path/to/sysroot/bin/aarch64-linux-gnu-ld: cannot find /path/to/sysroot/lib/ld-linux-aarch64.so.1 inside /path/to/sysroot/
collect2: error: ld returned 1 exit status
make[2]: *** [Makefile:985: libgcc_s.so] Error 1
...
```
The cause is because the path is undefined or mangled in `lib.so`:
```
/* GNU ld script
   Use the shared library, but some functions are only in
   the static library, so try that secondarily.  */
OUTPUT_FORMAT(elf64-littleaarch64)
GROUP ( /path/to/sysroot/lib/libc.so.6 /path/to/sysroot/lib/libc_nonshared.a  AS_NEEDED ( /path/to/sysroot/lib/ld-linux-aarch64.so.1 ) )
```
Should be:
```
/* GNU ld script
   Use the shared library, but some functions are only in
   the static library, so try that secondarily.  */
OUTPUT_FORMAT(elf64-littleaarch64)
GROUP ( /lib/libc.so.6 /lib/libc_nonshared.a  AS_NEEDED ( /lib/ld-linux-aarch64.so.1 ) )
```

The remedy is to configure `glibc` with `--prefix=/` and then
install with `DESTDIR="/path/to/sysroot" make install`.
* Compare [Answer by Sajad Banooie (2018-01-19)](https://unix.stackexchange.com/a/418186/212827)
  to question [Can not hardcode library search path of binutils](https://unix.stackexchange.com/questions/350944/can-not-hardcode-library-search-path-of-binutils).







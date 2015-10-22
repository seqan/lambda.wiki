If for some reason none of the following binaries work, you can [build Lambda from source](building from source). This will also result in executables optimized for your specific platform.

### Linux executables

Two flavors of executables  are built for Linux:
  1. generic `x86_64` binary
  2. *AVX*-binary optimized for Intel Sandybridge CPUs and newer

Try the second one first, and if that doesn't work use the generic one. Both binaries are built as static binaries with `g++-5.2.0` on Debian stable and should have no external requirements. 32Bit systems are currently not supported. 

### FreeBSD executables

A generic `x86_64` (also called `amd64`) executable is available for FreeBSD. It is built by `g++-5.2.0` on FreeBSD 10.2. It is statically linked and should also run on older FreeBSDs and require no further packages.

### Mac OS X / Darwin executables

The Mac binaries are built on OS X 10.9.5 / Darwin 13.4.0 by `g++-4.9.1` from MacPorts and require an external GCC to work, e.g. by Macports, Fink oder Homebrew. If you do not have `g++-4.9.1` from MacPorts installed, you need to specify the installation path with `export DYLD_LIBRARY_PATH=/path/to/gcc/lib/` prior to execution. The binaries may or may not work on other versions of Mac OS X. But you can always [[build from source|building from source]].
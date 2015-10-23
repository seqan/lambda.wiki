If for some reason none of the following binaries work, you can [build Lambda from source](building from source). This will also result in executables optimized for your specific platform.

### Linux executables

Two flavors of executables  are built for Linux:
  1. generic `x86_64` binary
  2. *AVX*-binary optimized for Intel Sandybridge CPUs and newer

Try the second one first, and if that doesn't work use the generic one. Both binaries are built as static binaries with `g++-5.2.0` on Debian stable and should have no external requirements. 32Bit systems are currently not supported. 

### FreeBSD executables

A generic `x86_64` (also called `amd64`) executable is available for FreeBSD. It is built by `g++-5.2.0` on FreeBSD 10.2. It is statically linked and should also run on older FreeBSDs and require no further packages.

### Mac OS X / Darwin executables

The Mac binaries are built on OS X 10.11 / Darwin 14.5.0 by `g++-4.9.3` from MacPorts. They are built with target compatibility to 10.9 and have gcc parts compiled in statically. The binaries should be portable, but in case they do not work, I recommend [[building from source|building from source]] (although it is very slow on mac).
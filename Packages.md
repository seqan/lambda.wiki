If for some reason none of the following binaries work, you can [build Lambda from source](building-from-source). This will also result in executables optimized for your specific platform.

# Downstream packages

On the following operating systems there are distribution packages of Lambda that you can install as the root user or ask your administrator to install:

Distribution | package name | command to install
-------------|--------------|-------------------
Ubuntu, Debian, MINT, Devuan... | lambda-align | `sudo apt install lambda-align`

*Please check if the downstream version is up to date and use an upstream package instead if it is newer!*

# Upstream packages

We provide provide our official ("upstream") packages at the GitHub releases page:

**https://github.com/seqan/lambda/releases**

If you don't know how to chose the right download, continue reading!

The file names have the following structure:
```
lambda-$VERSION-$OS-$ARCH.$EXT
```

variable   | explanation
-----------|-----------
`$VERSION` | usually just take the newest one! Some releases are marked as pre-releases, though, so if you want to be on the safe side, take the "Latest release"
`$OS` | one of `Linux`, `FreeBSD` and `Mac`. Pick you operating system :)
`$ARCH` | one of `x86_64_avx2`, `x86_64_sse4` and `x86_64`. If you have a very new processor, try the `_avx2` package, otherwise use the `_sse4` package. In case that also doesn't work, take the general 64bit package (`x86_64`).
`$EXT` | *see below*


## GNU/Linux

Distribution | extension
-------------|----------
Ubuntu, Debian, MINT, Devuan... | `.deb`
RedHat, CentOS, Fedora... | `.rpm`
works everywhere | `.tar.xz`


If you have administrator privileges, you can install the system specific packages, otherwise just unzip the generic tarball with `tar xf lambda-x.y.z-Linux-*.tar.xz`.

The generic Linux packages are compiled on a special system to support the largest subset of all available (and still supported versions) out there.   

## macOS

TODO

## FreeBSD

TODO
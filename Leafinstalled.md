# Installed package format

leaf has a special directory in its configuration directory: `/etc/leaf/installed/`. It contains a file for EVERY package currently installed on the system ending in `.leafinstalled`. The format of this file will be explained here.

> **WARNING**
> 
> These files are not meant to be tampered with by the user! The format is really simple and any human error could lead to leaf crashing or doing DUMB things to say the least.

## Format

The file is newline-based, which allows for fast parsing. This file has to get parsed every time leaf builds up its dependency tree so the file is optimized for fast parsing performance.

### Line 1 - Version

This line versions the `.leafinstalled` file, so changes can be made later on

### Line 2 - Package name

The first line contains the name of the installed package

### Line 3 - Package real version

This line contains the real version of the installed package. It is needed for leaf to be able to see the differences between packages

### Line 4 - Package version

This line provides the installed version string of the package

### Line 5 - Installed MD5 hash

The hash of the currently installed `lfpkg` file of this package.

### Line 6 - Package dependency count

This line contains the package dependency amount. This HAS to match the dependency count, else parsing will result in wrong behavior.

### Line 7 - Package file count

This line contains the amount of package files. This too has to match the count EXACTLY, else parsing will fail.

### Following lines

The next lines will contain the data in the following order:

1. package dependencies

2. package files

## Example

The package `samplepackage` in version `1.10.2` and realversion `123` needs the following dependencies:

```
libexample
mytool
```

and provides the following files:

```
/usr/bin/samplepackage
/usr/lib/samplelibrary
/etc/sampleconfig
```

So the file in version `1` will look as follows:

```
1
samplepackage
123
1.10.2
alsdkfhav323t4t3kj345
2
3
libexample
mytool
/usr/bin/samplepackage
/usr/lib/samplelibrary
/etc/sampleconfig
```

and will be named `samplepackage.leafinstalled`.

# `--force`

The option `--force` has some effects that depend on the action

### install

If leaf is performing the action `install` and `force` is specified, leaf does not check for existing files and just writes over them. This could be useful when installing into an existing system or when resolving errors.

### remove

If the action to be performed is `remove`, leaf does not check for depending packages and just removes the specified package(s) without checking for depeding packages. This may break your system because you could remove dependencies for other packages.





















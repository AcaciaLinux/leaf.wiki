# leaf.pkg
leaf packages contain a file called `leaf.pkg` that holds some general information about the package on hand. Currently there are the following keys to be used:

	->	name
	->	version
	->	real_version
	->	description
	->	dependencies

You may notice that these informations currently are the same that are contained in the package list format, refer to the corresponding [article](PackageList) for more information, and this is no coincidence. This is meant for supporting the installation of local files, not only the fetching from remote repositories.

## WARNING

The `leaf.pkg` file currently gets ignored by leaf, but it is highly recommended to fill it anyway because support for installing local packages is planned and then this file becomes relevant. [branch](https://github.com/AcaciaLinux/branch) fills it for future proofing reasons so manually created packages should too.

### name
This is pretty self-explanatory, the name of the package.

### version
This is the semantic version string of the package. This HAS to match the version of the package when it is extracted, because leaf will use this string to construct the name of the `.leafpkg` file so this can lead leaf to failing the extraction or deployment process.

### real_version
This is the continuous version number used for recognizing updates to packages and comparing package versions
### description
The package description in ONE LINE, newlines start a new key!

### dependencies
The same format as used in the [package-list](PackageList): `[dependency1][dependency2]`, really easy and WITHOUT the version, version support for dependencies is currently not planned.
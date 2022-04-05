# Package Pipeline
leaf packages go through a pipeline to install them:

	->	package list lookup
	->	dependency resolving
	->	fetch
	->	extract
	->	preinstall				(optional)
	->	deploy
	->	postinstall				(optional)
	->	.leafinstalled file

As you can see there are quite some steps to go through, but they are very simple and some even self-explanatory.

## Package list lookup
This is the most important step, it checks if the package is available for leaf to fetch, if you want to install a package that does not exist, leaf will error out here.

## Dependencies
Some packages need other packages to work correctly, which have to be installed preferrably before the installation of the dependent package. The dependencies get looked up by using step 1 (Package list lookup) and then they go through the same pipeline as a normal package including the dependency check.

## Fetching
Most leaf packages are meant to get pulled from the internet for installation. All the packages and their dependencies get pulled at this step. Once all the packages are fetched, the installation can continue. The fetched packages get stored in the leaf cache directory, which normally is at `/var/cache/leaf/downloads/<package-name><package-version>.leafpk`.

## Extracting
The leaf packages get extracted to the leaf cache directory, which normally is `/var/cache/leaf/packages/<package-name><package-version>` for further processing using libarchive.

## Preinstall
The preinstall script of the package gets run if it exists, refer to the [article](Scripts) for further information.

## Deployment
The data/ directory gets copied to the specified or default root path, using the `--root=` option this directory can be changed and packages can be deployed to other roots. This really is the core installation step where "the magic happens", the system receives the files needed for using the package.

## Postinstall
The postinstall script of the package gets run if it exists, refer to the [article](Scripts) for further information.

## .leafinstalled file
A special file, normally in `/etc/leaf/installed/<package-name>.leafinstalled` gets created holding the name, description, dependencies and files held and provided by the installed package. This is needed for the removal of the package. Refer to the [article](Leafinstalled) for more information.

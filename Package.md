# Package format
leaf uses a very simple package format in form of a `tar.xz` archive. The archive contains the following entries:

	-> leaf.pkg
	-> preinstall.sh		(optional)
	-> postinstall.sh		(optional)
	-> data/

This is everything leaf needs to work with packages for now. The `preinstall.sh` and `postinstall.sh` scripts are explained in the [scripts](Scripts) article.

## leaf.pkg

The leaf.pkg file contains information about the package that is being installed, refer to the [leaf.pkg](LeafPkg) article for further information.

## data/

The data directory in the package is the main attraction. Its contents get deployed to the system root that can be specified by using the `--root` option. All the contents in this directory are mapped to the root, say if using `--root=myRoot` the data directory gets copied as follows:

	data/myFile -> myRoot/myFile
	data/mydirectory/myFile -> myRoot/mydirectory/myFile

Symlinks are copied using the respective `std::filesystem::copy_symlink()` C++ call so they should be ok too.

## Processing
leaf packages first get fetched, then extracted and finally installed. For further information on this topic refer to the [package-pipeline](PackagePipeline) article.
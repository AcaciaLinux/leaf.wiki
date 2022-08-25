# Package list

The leaf package list is a file that gets referred to by leaf when it wants to know which packages are available in which version. It is human readable and newline based which allows for eventual tweaking by hand. Every new line in this list represents a new package except empty lines, those get ignored.

## Format

The basic format looks as follows:

```text
<package_name>;<real_version>;<versionString>;<description>;[dep1][dep2];url
```

#### package_name

The name of the package

#### real_version

The continous version number

#### versionString

The semantic versioning string

#### description

A short description of the package contents

#### dependencies

Dependencies get encapsulated between square brackets: **[dependency1][dependency2]**, versions of dependencies are not supported.

#### url

The url leaf has to fetch the package from. This allows for packages to be hosted on other servers and removing the load from the mein server.

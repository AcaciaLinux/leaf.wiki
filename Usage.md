# Usage

leaf works really simple. There are some actions that can be performed, some need packages to work with and leaf's behavior can be controlled by the usage of flags.

## Actions

Leaf supports the following actions:

- [update](#update)

- [install](#install) [packages]

### update

This action does not need any packages to work with. It just downloads the newest version of the package list. This should be done from time to time. Some packages may break if you use a old package list, so keep it up to date.

### install

This command, as the name implies, installs the supplied packages. It will use the package list to determine the download links of the packages, store them, extract them and deploy them. This action will ask you if you are sure about the action after presenting you the changes that will be made.



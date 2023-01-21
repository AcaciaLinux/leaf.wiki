# Hooks
Leaf supports installing hooks that respond to certain operations on packages. \
These hooks are placed at `/etc/leaf/hooks/<name>.hook`
# File layout
An example hook file may look as follows:
```txt
action = install,remove
packages = linux-lts,linux(.*)
when = post
rundeps = [coreutils]
exec = /path/to/my/hook/execution myFlags
```
## action
This is the action that is needed to look for this hook. If leaf executes one of its actions, it searches for all the hooks thats action tag matches the current action.
## packages
The packages that need to get operated on for this hook to engage. If the action and the package matches between the hook and the leaf command, this hook engages.
> **Note**
>
> The regex syntax is provided through the C++ library, the wildcard (`*`) operator needs to be replaced with `(.*)`
## when
This can be either `pre` for hooks that get engaged before the action or `post` for hooks after the action has been taken.
## rundep
The packages that are needed for the hooks `exec` tag to work
## exec
The command to be executed when the hook engages.

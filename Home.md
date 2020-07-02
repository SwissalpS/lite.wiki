**If you would like to add/change something to this wiki and github.com does not permit you to, please open an issue and start the title with 'wiki'**.

lite is a lightweight text editor written mostly in Lua — it aims to provide something practical, pretty, small and fast, implemented as simply as possible; easy to modify and extend, or to use without doing either.

IRC freenode.net #lite

[This post has a lot of information about philosophy/design of lite](https://rxi.github.io/lite_an_implementation_overview.html)

## Building
[FreeBSD users take a look at DennisCGc's fork](https://github.com/DennisCGc/lite/tree/compileOnFreeBsd)

[Apple users take a look at gingerbeardman's fork](https://github.com/gingerbeardman/lite/tree/macos-build)

[Apple users may also be interested in andsve's fork](https://github.com/andsve/lite-macos)

### Dependencies
Install gcc/cmake or similar compiler.
Install release and development packages for Lua and SDL2
### Clone and build
```
git clone https://github.com/rxi/lite.git
cd lite
./build.sh
```
Note that the project does not need to be rebuilt if you are only making changes to the Lua portion of the code.

## Installing
lite is designed to run from it's checked out repository. You can add a symlink to it in a path on search $PATH.
Optionally you can also install a .desktop file to make lite available to gnome. There is a template lite.desktop on branches SwissalpS*.
Also icon.ico is available.

lite is not designed to be made available to multiple users of a system. In fact, you may even find it useful to have multiple variants for the same user.

## Launching
Without arguments, lite will open in the directory the executable resides. lite will always expect data-dir with lua files to be in same directory as the executable.
Passing a directory-path as an argument will cause lite to open in that directory. If multiple directory paths are given, only the last one is used.
Any valid file-paths passed as arguments to lite, will cause lite to open those files.

## Customization

### [Plugins](https://github.com/SwissalpS/lite/wiki/Customizing-With-Plugins)
Additional functionality can be added through plugins. You can write your own or from the plugins repositories ([official rxi](https://github.com/rxi/lite-plugins), [SwissalpS](https://github.com/SwissalpS/lite-plugins)).
### [Style and Colours](https://github.com/SwissalpS/lite/wiki/Customizing-Style-And-Colours)
Additional colour themes can be found in the colours repositories ([official rxi](https://github.com/rxi/lite-colors)).
### [User Module](https://github.com/SwissalpS/lite/wiki/Customizing-With-User-Module)
The editor can be customized by making [changes to the user module](https://github.com/rxi/lite/blob/master/data/user/init.lua).
### Project Module
There is also customization per project possible, [a good example is described at the console plugin](https://github.com/rxi/console).


- lite use strict globals management. To test if a global is set, without causing an error when it is not set, use rawget.
This will throw an error if TESTVAR is not set.
```
local test = TESTVAR or "default"
```
This will work:
```
local test = rawget(_G, "TESTVAR") or "default"
```
Avoid setting globals. If you must, then set them in src/main.c before `require("core")`
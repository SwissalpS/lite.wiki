lite is a lightweight text editor written mostly in Lua — it aims to provide something practical, pretty, small and fast, implemented as simply as possible; easy to modify and extend, or to use without doing either.

## Building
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

## Customization
Additional functionality can be added through plugins. You can write your own or from the plugins repositories ([official rxi](https://github.com/rxi/lite-plugins), [SwissalpS](https://github.com/SwissalpS/lite-plugins)).
Additional colour themes can be found in the colours repositories ([official rxi](https://github.com/rxi/lite-colors)).
The editor can be customized by making [changes to the user module](https://github.com/rxi/lite/blob/master/data/user/init.lua).
There is also customization per project possible, [a good example is described at the console plugin](https://github.com/rxi/console).

### [Plugins](https://github.com/SwissalpS/lite/wiki/Customizing-With-Plugins)
### [Style and Colours](https://github.com/SwissalpS/lite/wiki/Customizing-Style-And-Colours)
### [User Module](https://github.com/SwissalpS/lite/wiki/Customizing-With-User-Module)
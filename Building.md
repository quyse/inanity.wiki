Inanity builds with a lightweight home-made build utility [ice-cpp](https://github.com/quyse/ice-cpp). Get it and follow the instructions in its README.

After that you can build Inanity libraries. Full list of libraries are located in `/configure.js`, which controls build process. For example, you can build a debug version of the base library (`libinanity-base`) with the following command:

    ice-cpp lib:debug/libinanity-base

Note that for now you should manually create directories which are used to place building artifacts. To create them, issue the following command:

    mkdir {archi,deps/{bullet,glew,libpng,lua,sqlite},}/{debug,release}

On both supported platforms (Windows and Linux) the command is the same (but produces different files - `debug/libinanity-base.lib` and `debug/libinanity-base.a` respectively).

You can also build some executables (`ice-cpp exe:debug/luatest`) or separate object files (`ice-cpp o:debug/CompressStream`).
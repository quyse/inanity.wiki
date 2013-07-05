Inanity builds with a lightweight home-made build utility called *ice-cpp*. You can get it [from Google Drive](https://docs.google.com/file/d/0BwTCpCPC0rtuUjFOMEFZTkwzZlk/edit?usp=sharing). Follow the instructions in ice-cpp README to configure it.

After that you can build Inanity libraries. Full list of libraries are located in `/configure.js`, which controls build process. For example, you can build a debug version of the base library (`libinanity-base`) with the following command:

    ice-cpp lib:debug/libinanity-base

Note that for now you should manually create directories which are used to place building artifacts: `/debug`, `/release` and sometimes more `debug` and `release` for third-party libraries (somewhere into `/deps` directory).

On both supported platforms (Windows and Linux) the command is the same (but produces different files - `debug/libinanity-base.lib` and `debug/libinanity-base.a` respectively).

You can also build some executables (`ice-cpp exe:debug/luatest`) or separate object files (`ice-cpp o:debug/CompressStream`).
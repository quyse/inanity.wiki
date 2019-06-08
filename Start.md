# Inanity

Inanity is a cross-platform C++ game engine. It aims to provide full, abstract-from-all low-level solution for developing graphics applications and games.

## Features

* Builds and works on Windows, Linux, macOS, Xbox;
* Base framework (memory, filesystems, streams, compressing, threads);
* Fully abstracted [graphics pipeline](Graphics) with DirectX 11 and OpenGL bindings;
* Cross-API native C++ shader language;
* Platform bindings for Windows (user input via Raw Input, native windowing);
* Platform bindings for Linux and macOS (via SDL);
* Platform bindings for Xbox (UWP);
* Low-level networking framework (via [Boost.Asio](http://www.boost.org/libs/asio/ Boost.Asio));
* Compile-time abstracted bidirectional autobindings for scripts (for now [Lua](http://www.lua.org/), [V8 Javascript Engine](https://code.google.com/p/v8/) and [NPAPI Scripting](https://developer.mozilla.org/en-US/Add-ons/Plugins/Gecko_Plugin_API_Reference/Scripting_plugins) are supported);
* Simple physics (integration with [bullet](http://bulletphysics.org/ bullet));
* Proof-of-concept port to web with [Emscripten](/kripken/emscripten), for example see [F.A.R.S.H. demo](http://quyse.net/farsh/farsh.html).

## Work-in-progress

* [Inanity Oil](/quyse/oil) - realtime collaboration editor. First real end-user tool :)

# Inanity

Inanity is a cross-platform C++ game engine. It aims to provide full, abstract-from-all low-level solution for developing graphics applications and games.

## Features

* Builds on Windows and Linux;
* Base framework (memory, filesystems, streams, compressing, threads);
* Fully abstracted [graphics pipeline](Graphics) with DirectX 11 and OpenGL bindings;
* Cross-API native C++ shader language;
* Platform bindings for Windows (user input via Raw Input, native windowing);
* Compile-time scripting autobindings to C++ classes ([Lua](http://www.lua.org/) is only supported for now);
* Simple physics (integration with [bullet](http://bulletphysics.org/ bullet)).

## Work-in-progress

* Python and Javascript scripting in addition to Lua;
* Networking framework (via [Boost.Asio](http://www.boost.org/libs/asio/ Boost.Asio));
* Platform bindings for Linux (native user input & X.org windowing);
* 3D sounds and audio streaming via XAudio2 (Windows) or OpenAL.

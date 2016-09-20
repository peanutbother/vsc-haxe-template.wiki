# Targets

## Structure

Targets are built upon the Haxe hxml scheme.
A target is registered in 4 files / folders.

* /targets.json             - stores all targets to be compiled on ``build`` task.
* /.vscode/launch.json      - stores running configuration for each target.
* /hxml/``<target>.hxml``   - target compilation config
* /targets/``<target>``     - target specific imports (classpath).
* /build/``<target>``       - build output directory of each target.

## Creating of Target-Configurations

Considering the Structure of a Target, it is fairly easy to create a new target for the template.

Each target has its own classpath for target-specific includes / shims.
While some targets use different apis you can create a shim which provides an Interface which adresses this api.
You can use this to create a shim for e.g. a CommandLine Output.

### /targets.json

When a user starts the build task, vscode reads ``targets.json`` to generate a build.hxml file for haxe compiler.

_targets.json is a json-array of string values._

Every value is surrounded by ``"`` and delimited by a ``,`` - just like a regular json file.

When prepare task is fired, vscode reads all values of this array and reads the corresponding hxml file under ``hxml/<name>.hxml``.
If this file does not exist, preparation aborts and build wont get fired.

### /.vscode/launch.json

Before a user could launch the run task it had to be defined.

```code
[...]
{
    "name": "Launch compiled HAXE (<target>)",
    "type": "node",
    "request": "launch",
    "preLaunchTask": "build",
    "program": "${workspaceRoot}/.vscode/runner.js",
    "args": ["${workspaceRoot}/build/<target>/<executable>"],
    "cwd": "${workspaceRoot}/build/<target>"
},
[...]
```

On first sight it might look frightening, but all you you need to change is generally the following:

* name : name of the task
* args : path of compiled executable
* cwd : working directory of executable

There are exceptions:

1. if the target isn't executable by the system through a native application in path
1. if vscode supports the target as ``type``

#### 1. If the target isn't runnable by default through an application

If the target isn't runnable by default through an application just like SWF or AS3,
we dont't have a way to execute it unfortunately.

For this reason we pass a string as second parameter to runner.js

```code
[...]
{
    "name": "Launch compiled HAXE (AS)",
    "type": "node",
    "request": "launch",
    "preLaunchTask": "build",
    "program": "${workspaceRoot}/.vscode/runner.js",

    "args": ["","ActionScript is not supported to be run from THIS. Please open the file manually."],

    "cwd": "${workspaceRoot}/build/as"
}
[...]
```

This causes runner.js to throw an error with specified message.

#### 2. If vscode supports the target as ``type`` value

E.g. Php supports direct execution and debugging in vscode.
To be able to do this, we need to install the extension [PHP Debug](https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-debug) from Marketplace

```code
>ext install php-debug
```

...and create a launch.json entry.

```code
[...]
{
    "name": "Launch compiled HAXE (PHP)",
    "type": "php",
    "request": "launch",
    "preLaunchTask": "build",
    "program": "${workspaceRoot}/build/php/Main.php",
    "args": [],
    "cwd": "${workspaceRoot}/build/php"
}
[...]
```

* type : target type
* program : path to compiled executable

### /hxml/target.hxml

To create a build target you need to save a target hxml as ``/hxml/<target>.hxml``.

Example content of ``/hxml/<target>.hxml``

```text
# My Target
    -cp targets/<target>/
    -<haxe target> build/<target>
    --next
```

* Lines starting with a ``#`` are comments, they don't do anything but inform the human person what this target is about.
* ``-cp [path]`` : classpath for target specific classes
* ``<haxe target> [path]`` : this instructs the compiler about what target to compile to and where to save compiled resources.
* ``--next`` : this is important, it instructs compiler to go to next build target (if there is one)

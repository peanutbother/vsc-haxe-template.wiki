# Runner.js

Runner.js is the script which executes most compiled targets.

Its arguments are

* path to executable
* [warning message]

If warning message is present, script throws an exception with that message.
We use this behavior for targets such as SWF or AS3 because runner.js can't determine a standard launcher for such filetypes.

## Tweaking

If you want to tweak this behavior just provide an executable in PATH which is able to run the file.

launch.json example

```code
[...]
{
    "name": "Launch compiled HAXE (<target>)",
    "type": "node",
    "request": "launch",
    "preLaunchTask": "build",
    "program": "${workspaceRoot}/.vscode/runner.js",
    "args": ["MYAPP ${workspaceRoot}/build/<target>/<executable>"],
    "cwd": "${workspaceRoot}/build/<target>"
},
[...]
```

Replace MYAPP with your application in PATH.

# Non-Windows OS

If you want to run your targets in vscode on a different OS than Windows you will need mono or an equal framework since Targets like C# only compile to windows binaries.
Runner.js keeps track of this and prepends mono to the first argument.

This assumes that mono is in your PATH. Otherwise Runner.js aborts and throws an exception.

To workaround this, you can either [tweak](#tweaking) this line in runner.js to your path of mono or add mono to your PATH.

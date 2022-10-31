Goal: debug startup issues with release builds of Positron, either from the [Positron Releases](https://github.com/rstudio/positron/releases) page or via a local `yarn gulp vscode` build. 

### Run the Electron binary

Inside `Positron.app` folder, find the Electron binary, and move into that folder.

```sh
% cd Positron.app/Contents/MacOS
```

Then, run Electron with the `--inspect-brk` option. This option starts Electron and then waits for a debugger to attach before running any user script. By default, it listens for the debugger on port 9229. 

```sh
% ./Electron --inspect-brk
```

(source: [Electron Command Line Options documentation](https://www.electronjs.org/docs/latest/api/command-line-switches#--inspect-brkhostport); see for other debugging options)

### Open the debug host

Next, open Chrome and type in the URL `chrome://inspect`. Go to the Devices tab and click "Open dedicated DevTools for Node". 

![image](https://user-images.githubusercontent.com/470418/199071113-5b409834-5a03-4f71-bbbb-0be5c1e4df08.png)

### Connect the debugger

The following window will open. Select the debugger at port 9229 if it isn't already selected.

<img width="1096" alt="image" src="https://user-images.githubusercontent.com/470418/199071248-758d3426-27f9-47d3-9f3b-efe2bcf1f900.png">

Double-click the entry you want and the debugger should launch with a breakpoint at the beginning of user script. From there, you can use Chrome's dev tools to catch exceptions, add additional breakpoints, etc. 
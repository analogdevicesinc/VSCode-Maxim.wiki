## Troubleshooting

Before troubleshooting, ensure that you are using the project files from the latest VSCode-Maxim version, and that the version number of Visual Studio Code and the C/C++ extension match the release notes.  Sometimes, issues are caused by VS Code auto-updates.

Additionally, ensure that your MaximSDK is updated to the latest version. You can use the "MaintenanceTool" application in the root directory of the SDK installation.

### Testing the Setup

Opening a VSCode-Maxim project with `File > Open Folder` should make Maxim's toolchain accessible from the integrated terminal.  To test that everything is working properly :

1. Navigate to the open `TERMINAL` tab on the bottom of the VS Code application.  If a terminal is not open, you can open a new terminal with `Terminal > New Terminal` or (Ctrl+Shift+`).  

   ![Terminal image](https://raw.githubusercontent.com/MaximIntegratedTechSupport/VSCode-Maxim/main/img/Terminal.JPG)

2. The following commands to retrieve version numbers should be able to be run successfully from within the terminal :

    * `make -v`
    * `openocd -v`
    * `arm-none-eabi-gcc -v`
    * `arm-none-eabi-gdb -v`

   For example, the `make -v` command should similar to the following:

   ![Make -v example output](https://raw.githubusercontent.com/MaximIntegratedTechSupport/VSCode-Maxim/main/img/make_test.JPG)

If the tools are not accessible from the terminal, then the system settings and/or project settings must be examined further.

Before proceeding, ensure **that all required components are actually installed** using the `MaintenanceTool` program found in the root directory of the MaximSDK, and that **all components are updated to their latest versions**.

<img src="https://user-images.githubusercontent.com/38844790/195166956-aec86d5e-bc29-4487-a7f4-37612032ac1b.png" width="480"></img>



### Common Issues Caused by a Bad MAXIM_PATH

* Large 'Problem' count when opening VS Code

    ![Problems Screenshot](https://raw.githubusercontent.com/MaximIntegratedTechSupport/VSCode-Maxim/main/img/issue_includeerrors.jpg)

* "Unable to resolve configuration with compilerPath..."

    ![Compiler Path Issue](https://raw.githubusercontent.com/MaximIntegratedTechSupport/VSCode-Maxim/main/img/issue_compilerpath.jpg)

The issues above are usually caused by a missing or improperly set "MAXIM_PATH" global settings.json variable.  

If you see the issues below ensure that you have set "MAXIM_PATH" in your _global_ user settings.json file, and that this path matches the location of the MaximSDK installation on your system.

This can be resolved by double checking that the [Installation](#installation) procedure has been followed exactly.

You can check the MAXIM_PATH on the VS Code terminal with the following commands...

(Windows cmd)

```shell
echo %MAXIM_PATH%
```

(Windows powershell)

```shell
echo $env:MAXIM_PATH
```

(Linux/MacOS)

```shell
printenv | grep MAXIM_PATH
```

... which should print the exact location of the MaximSDK installation.

### Strange Debugger Behavior

If you debugger is behaving strangely (which might consist of skipping code, throwing hard faults, failing to find function definitions, etc.) ensure that the program you're debugging matches the latest build output of the project.  These symptoms are usually caused by a mismatch between the build output file and the contents of the micro's flash.

This issue is can usually be fixed by running the "Flash" build task.  Remember - flashing does not happen automatically when launching the debugger.
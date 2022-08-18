## Introduction

The Segger [J-Link](https://www.segger.com/products/debug-probes/j-link/) Debug Probes are popular, high-quality debug adapters that can be used with VSCode-Maxim.  There are two options for setting them up:

1. [J-Link with OpenOCD Debug Server](#option-1-j-link-with-openocd-debug-server)
    * Easiest to use with the "out of the box" VSCode-Maxim project configurations, but requires overwriting the J-Link adapter's USB drivers.
2. [J-Link with JLinkGDBServer](#option-2-j-link-with-jlinkgdbserver)
    * Uses the native GDB server provided by J-Link, but requires a special set of modified VSCode-Maxim project files.

This guide assumes Windows 10 as the active OS.  The same procedure can theoretically be applied on Linux and MacOS, but has not been tested.  If you're a Linux or MacOS user and would like to contribute to this page, it's more than welcome.

This guide also assumes you already have a working VSCode-Maxim setup.

## Option 1: J-Link with OpenOCD Debug Server

A "standard" VSCode-Maxim project uses the [custom fork of OpenOCD](https://github.com/Analog-Devices-MSDK/openocd) as its GDB server.  This fork retains the built-in support for J-Link debug adapters from the "mainline" OpenOCD repo, and is theoretically compatible with J-Link adapters natively.  However, the USB drivers provided by J-Link for their adapters do _not_ include libusb, which the MSDK's OpenOCD binaries are dependent on.

This option overwrites the J-Link adapter's USB drivers with ones that are compatible with OpenOCD.  As a result, any VSCode-Maxim project can easily target the J-Link adapter, and no special debug profiles or flashing tasks are required.  This is the preferred method for MSDK development, but will effectively "hijack" the J-Link adapter and the native J-Link tools will no longer work with it.  The drivers can be converted back at any time, or Option 2 can be used instead if you'd like to preserve the native drivers, though this option is [officially documented by Segger](https://wiki.segger.com/OpenOCD) to enable use with OpenOCD.

1. Download the [zadig](https://zadig.akeo.ie/) tool.  This is what we will use to overwrite the J-Link adapter's USB drivers.

2. Plug in the J-Link adapter to your host PC.

3. Launch the zadig tool.

4. Under "Options", select "List All Devices".

    <img width="640px" src="https://user-images.githubusercontent.com/38844790/184972343-01b1a422-921b-44a4-ada3-019c39ae4921.JPG">

5. Use the drop-down menu to select "J-Link", and ensure that WinUSB drivers are selected.

    <img width="640px" src="https://user-images.githubusercontent.com/38844790/184972519-5cb7994d-bb6b-495e-ade1-c6d5f359ae0c.JPG">

6. Click "Replace Driver".  The driver installation may take a few minutes but should take no more than 5.  Verify the driver installation completes successfully, then close the zadig tool.

    <img width="640px" src="https://user-images.githubusercontent.com/38844790/184972561-4d1d5b9a-c930-4392-95d9-5d40da05b63e.JPG">

7. Download the [jlink.cfg](https://github.com/Analog-Devices-MSDK/VSCode-Maxim/files/9366686/jlink-cfg.zip) file.  Place it inside of the `Tools/OpenOCD/scripts/interface` folder of your MaximSDK installation.

    <img width="640px" src="https://user-images.githubusercontent.com/38844790/184973014-dc38f44d-49a6-46f7-ac33-11ad522b5e96.JPG">

With the jlink.cfg file placed, the installation steps are complete.  

Now, you only need to set the the `M4_OCD_interface_file` [advanced config option](https://github.com/Analog-Devices-MSDK/VSCode-Maxim/tree/main#advanced-config-options) to `"jlink.cfg"` to configure a project for use with the J-Link adapter.  This setting can be found in the `.vscode/settings.json` file of a VSCode-Maxim project.  (Don't forget to `CTRL+S` to save your changes)  

Ex:

<img width="640px" src="https://user-images.githubusercontent.com/38844790/184974908-911c133d-fb54-4105-9be0-e6df4bd88757.JPG">

The standard [Build tasks](https://github.com/Analog-Devices-MSDK/VSCode-Maxim/tree/main#build-tasks) can now be used.

For example, `Flash`...

<img width="640px" src="https://user-images.githubusercontent.com/38844790/184975808-5220ce27-5359-467f-a5d8-055e3d06ebec.JPG">

Additionally, the standard `GDB (Arm M4)` launch profile can be used to debug the target.

Ex:

<img width="640px" src="https://user-images.githubusercontent.com/38844790/184976204-f299ebd2-cecf-48e4-bcca-8d9f8d2fda7d.JPG">

## Option 2: J-Link with JLinkGDBServer

VSCode-Maxim can also be configured for use with the native JLinkGDBServer program provided by Segger.  The setup for this is more complicated on the Visual Studio Code side, but doesn't require overwriting the USB drivers of your adapter.

1. Download and install the J-Link Software and Documentation Pack from Segger's main download page [here](https://www.segger.com/downloads/jlink).

2. Plug in your J-Link adapter to your PC.

3. Verify the driver installation of the J-Link adapter with Device Manager.  It should look something like this:

    <img width="320px" src="https://user-images.githubusercontent.com/38844790/184977928-c792d195-2ac7-40c9-b6f6-ed0bb715db0d.JPG">

    If the driver is not properly installed (ie. it's showing up under "Other Devices" and has no driver assigned)...

    <img width="320px" src="https://user-images.githubusercontent.com/38844790/184978511-5fe285ba-7d30-4a6b-913f-ccdff8cde455.png">

    ... the drivers can be installed manually using the files in the `SEGGER/JLink/USBDriver` folder of the J-Link Software installation.  Ex:

    <img width="640px" src="https://user-images.githubusercontent.com/38844790/184979361-d14d6cf1-418c-4e35-90ca-cbb3100ff693.jpg">

4. Download [Hello_World-JLink.zip](https://github.com/Analog-Devices-MSDK/VSCode-Maxim/files/9366626/Hello_World-JLink.zip) and extract it to an accessible location.  This is a project containing a special configuration for use with J-Link only.  It comes [pre-configured](https://github.com/Analog-Devices-MSDK/VSCode-Maxim#configuration) for the MAX78000EVKIT.

5. Launch Visual Studio Code.

6. Use `CTRL + SHIFT + P` to open a developer prompt, and find the "Open Settings (JSON)" command.

    <img width="640px" src="https://user-images.githubusercontent.com/38844790/184982242-637fefc5-3ac5-4a29-9303-fee67b0d5e55.JPG">

7. Add a new variable entry `"JLINK_PATH"` and set the value to the installation path of the J-Link Software package.  Ex:

    <img width="640px" src="https://user-images.githubusercontent.com/38844790/184987019-ce2400c5-a499-4639-bcea-93bcfa0d17a0.JPG">

The installation steps are complete.  You can now use the Hello_World-JLink project directly and as a starter project. 

It has a custom `Flash (J-Link)` [Build Task](https://github.com/Analog-Devices-MSDK/VSCode-Maxim#build-tasks):

<img width="480px" src="https://user-images.githubusercontent.com/38844790/184985741-6ca6003b-e1bf-4b3a-b9bc-6b7120cbf5bd.JPG">

As well as a custom `J-Link (M4)` debug profile:

<img width="640px" src="https://user-images.githubusercontent.com/38844790/184985409-287b7a3c-7e1b-4b49-beed-082b519231fc.JPG">

These both use the native JLinkGDBServerCL GDB Server.  They will be integrated into the next Release version of the mainline VSCode-Maxim project.  For now, please use the starter project.







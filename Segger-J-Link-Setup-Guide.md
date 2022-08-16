# Segger J-Link Setup Guide

The Segger [J-Link](https://www.segger.com/products/debug-probes/j-link/) Debug Probes are popular, high-quality debug adapters that can be used with VSCode-Maxim.  There are two options for setting them up:

1. [J-Link with OpenOCD Debug Server](
    * Easiest to use with the "out of the box" VSCode-Maxim project configurations, but requires overwriting the J-Link adapter's USB drivers.
2. [J-Link with JLinkGDBServer](
    * Uses the native GDB server provided by J-Link, but requires a special set of modified VSCode-Maxim project files.

This guide assumes Windows 10 as the active OS, but the same procedure can theoretically be applied on Linux and MacOS as well.  If you are a Linux and/or MacOS user and would like to contribute to this page, it's more than welcome.

## Option 1: J-Link with OpenOCD Debug Server

A "standard" VSCode-Maxim project uses the [custom fork of OpenOCD](https://github.com/Analog-Devices-MSDK/openocd) as its GDB server.  This fork retains the built-in support for J-Link debug adapters from the "mainline" OpenOCD repo, and is theoretically compatible with J-Link adapters natively.  However, the USB drivers provided by J-Link for their adapters do _not_ include libusb, which the MSDK's OpenOCD binaries are dependent on.

This option overwrites the J-Link adapter's USB drivers with ones that are compatible with OpenOCD.  As a result, any VSCode-Maxim project can easily target the J-Link adapter, and no special debug profiles or flashing tasks are required.  This is the preferred method for MSDK development, but will effectively "hijack" the J-Link adapter and the native J-Link tools will no longer work with it.  The drivers can be converted back at any time, or Option 2 can be used instead if you'd like to preserve the native drivers, though this option is [officially documented by Segger](https://wiki.segger.com/OpenOCD) to enable use with OpenOCD.

1. Download the [zadig](https://zadig.akeo.ie/) tool.  This is what we will use to overwrite the J-Link adapter's USB drivers.

2. Plug in the J-Link adapter to your host PC.

3. Launch the zadig tool.

4. Under "Options", select "List All Devices".

    ![zadig-listall](https://user-images.githubusercontent.com/38844790/184972343-01b1a422-921b-44a4-ada3-019c39ae4921.JPG)

5. Use the drop-down menu to select "J-Link", and ensure that WinUSB drivers are selected.

    ![zadig](https://user-images.githubusercontent.com/38844790/184972519-5cb7994d-bb6b-495e-ade1-c6d5f359ae0c.JPG)

6. Click "Replace Driver".  The driver installation may take a few minutes but should take no more than 5.  Verify the driver installation completes successfully, then close the zadig tool.

    ![zadig-success](https://user-images.githubusercontent.com/38844790/184972561-4d1d5b9a-c930-4392-95d9-5d40da05b63e.JPG)

7. Download the jlink.cfg file.  Place it inside of the `Tools/OpenOCD/scripts/interface` folder of your MaximSDK installation.

    ![jlinkcfg](https://user-images.githubusercontent.com/38844790/184973014-dc38f44d-49a6-46f7-ac33-11ad522b5e96.JPG)

With the jlink.cfg file placed, the installation steps are complete.  

Now, you only need to set the the `M4_OCD_interface_file` [advanced config option](https://github.com/Analog-Devices-MSDK/VSCode-Maxim/tree/main#advanced-config-options) to `"jlink.cfg"` to configure a project for use with the J-Link adapter.  This setting can be found in the `.vscode/settings.json` file of a VSCode-Maxim project.  (Don't forget to `CTRL+S` to save your changes)  

Ex:

![m4_ocd_interface_file](https://user-images.githubusercontent.com/38844790/184974908-911c133d-fb54-4105-9be0-e6df4bd88757.JPG)

The standard [Build tasks](https://github.com/Analog-Devices-MSDK/VSCode-Maxim/tree/main#build-tasks) can now be used.

For example, `Flash`...

![flash](https://user-images.githubusercontent.com/38844790/184975808-5220ce27-5359-467f-a5d8-055e3d06ebec.JPG)

Additionally, the standard `GDB (Arm M4)` launch profile can be used to debug the target.

Ex:

![debug](https://user-images.githubusercontent.com/38844790/184976204-f299ebd2-cecf-48e4-bcca-8d9f8d2fda7d.JPG)


## Option 2: J-Link with JLinkGDBServer

VSCode-Maxim can also be configured for use with the native JLinkGDBServer program provided by Segger.  The setup for this is more complicated on the Visual Studio Code side, but doesn't require overwriting the USB drivers of your adapter.

1. Download and install the J-Link Software and Documentation Pack from Segger's main download page [here](https://www.segger.com/downloads/jlink).

2. Plug in your J-Link adapter to your PC.

3. Verify the driver installation of the J-Link adapter with Device Manager.  It should look something like this:

    ![segger-driver](https://user-images.githubusercontent.com/38844790/184977928-c792d195-2ac7-40c9-b6f6-ed0bb715db0d.JPG)

    If the driver is not properly installed (ie. it's showing up under "Other Devices" and has no driver assigned)...

    ![driver-missing](https://user-images.githubusercontent.com/38844790/184978511-5fe285ba-7d30-4a6b-913f-ccdff8cde455.png)

    ... the drivers can be installed manually using the files in the `SEGGER/JLink/USBDriver` folder of the J-Link Software installation.  Ex:

    ![manual-drivers](https://user-images.githubusercontent.com/38844790/184979361-d14d6cf1-418c-4e35-90ca-cbb3100ff693.jpg)

4. (Custom .vscode project folders in progress)...


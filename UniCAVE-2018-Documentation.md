This page details how to install and use the UniCAVE-2018 Unity plugin. The following steps will guide you in creating and testing a simple example. Subsequent pages will explain how to use more complex setups

1. [Installing the UniCAVE-2018 Package](https://github.com/widVE/UniCAVE/wiki/UniCAVE-2018-Documentation#1-installing-the-unicave-2018-package)
2. [Creating a basic CAVE setup](https://github.com/widVE/UniCAVE/wiki/UniCAVE-2018-Documentation#2-creating-a-basic-cave-setup)
3. [Running the program](https://github.com/widVE/UniCAVE/wiki/UniCAVE-2018-Documentation#3-running-the-program)

## 1. Installing the UniCAVE-2018 Package

Pull or download a zip of the current repository to a desired location.

The plugin can be added to a Unity project by clicking the *Assets* menu within the Unity editor, followed by clicking the *Import Package* sub-menu and choosing *Custom Package…*

Select the `UniCavePlugin.unitypackage` in the PluginFiles directory of the repository or extracted zip.

![Import package](https://github.com/widVE/UniCAVE/blob/master/Images/import-300x217.png)

**Important:** Using the Unity Package Manager (*Window -> Package Manager*), install the **Multiplayer HLAPI** package, which is used for UniCAVE networking.

## 2. Creating a basic CAVE setup

There are a number of pre-configured CAVE setups which can be dropped into existing Unity scenes. This document will show the **Single-Monitor** example.

![Single Monitor prefab](https://github.com/widVE/UniCAVE/blob/master/Images/example_preconfig-1.png)

Simply drag and drop this prefab into the scene (or hierarchy panel) to import it. You should see something like this:

![Single Monitor in scene](https://github.com/widVE/UniCAVE/blob/master/Images/example_single_monitor-768x360.png)

This is the simplest possible CAVE setup, which contains 4 essential parts:

1. **Network Manager** object, which facilitates communication between multiple computers and displays
2. **CAVE** object
3. **Head** object, which represents the setup’s physical head and contains information about the head position and eye separation
4. **Display** object, which represents the setup’s only display

This example is already configured to run locally on a single computer, but you must change a few settings for it to work correctly. Namely, you must change the **MachineName** field on the **Network Manager** object and the **Display** object. In general, all `PhysicalDisplay`, `NetworkInitialization`, and `DisplayManager` scripts will need their **HeadMachine** field to be set.
 
![NetworkInitialization HeadMachine](https://github.com/widVE/UniCAVE/blob/master/Images/change_machine_name.png)

![PhysicalDisplay MachineName](https://github.com/widVE/UniCAVE/blob/master/Images/change_machine_name_display.png)

Also it is advised to disable the Unity startup dialog. Turn it off in the *Edit->Project Settings-Player->Resolution and Presentation* panel.

![Unity startup dialog](https://github.com/widVE/UniCAVE/blob/master/Images/player_settings-189x300.png)
![Unity player options](https://github.com/widVE/UniCAVE/blob/master/Images/res_dialog-291x300.png)

## 3. Running the program

To test the program in the editor, press the play button. If you move the **Head** object, you will see that the camera frustrum follows the **Display** object, which is correct behavior for a CAVE setup.

![Moving camera 1](https://github.com/widVE/UniCAVE/blob/master/Images/frustrum_original-768x545.png)

![Moving camera 2](https://github.com/widVE/UniCAVE/blob/master/Images/frustrum_moved-768x545.png)

If you get a blank screen, your **MachineName** fields may not be set correctly.

After it is clear that everything is working correctly, you can build the project executable. The **Cave** object contains a textbox with the Powershell script to correctly launch the executable.

![Powershell script](https://github.com/widVE/UniCAVE/blob/master/Images/launch_script.png)

This example is basic, but all UniCAVE-2018 setups should work using these steps.
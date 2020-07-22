
## Basic Custom Setup

A basic setup consists of four parts: 

![SampleScene hierarchy](https://github.com/widVE/UniCAVE/blob/master/Images/image4.png)

1. A GameObject with Network Manager script and Network Initialization script (see below) 
2. A GameObject with UCNetwork script attached 
3. An assortment of GameObjects with PhysicalDisplay scripts attached 
4. A GameObject with HeadConfiguration script attached (And often a VRPNTrack script)

Parts **2-4** involve simply configuring the respective scripts as described in their sections, but Part **1** involves a few more scripts and configuration.

Object **1** in the Basic Setup:

![Object 1](https://github.com/widVE/UniCAVE/blob/master/Images/image5-768x708.png)

A. Disable “Auto Create Player” on the Network Manager Script
 
B. Enable “Advanced Configuration”, ensure that “Max Connections” is enough for your setup 
 
C. Configure your Network Initialization script as described 

D. For debugging, it is useful to use a `NetworkManagerHUD` script to manually start a server or client, which is normally done by the `NetworkInitialization` script based on the machine name Unity is currently running on.

**Additional Command Line Options:**

Various command line options are available to customize your setup. See them [here](./Command-Line-Options).

**Additional Player Settings – Enabling Active Stereo** 

To enable active stereo setups in Unity: go to *Edit->Project Settings->Player* and enable *Virtual Reality Supported*, add *Stereo Display (non head-mounted)* to the list of SDKs, and remove the other SDKs. 

## Dual Monitor Setup

Setting up UniCAVE to run on a single machine with two displays is relatively straightforward. An example is included with the **DualMonitorOneMachine** prefab in the Prefabs folder of the UniCAVE plugin.

![Dual monitor setup](https://github.com/widVE/UniCAVE/blob/master/Images/SetupGuide/dmom_scene.png)

The prefab contains the following components:

![Dual monitor setup](https://github.com/widVE/UniCAVE/blob/master/Images/SetupGuide/dmom_hierarchy.png)

1. Network Manager
2. CAVE parent object
3. Head Configuration object
4. Physical Displays for the left and right screens

![Network Manager](https://github.com/widVE/UniCAVE/blob/master/Images/SetupGuide/dmom_nm.png)

The Network Manager simply needs to be setup with a `MachineName` matching your local machine. This same `MachineName` will be used for both `PhysicalDisplays`.

![CAVE object](https://github.com/widVE/UniCAVE/blob/master/Images/SetupGuide/dmom_c.png)

The CAVE object simply serves as an organizational object that holds the necessary  `UCNetwork` component.

![Head Configuration](https://github.com/widVE/UniCAVE/blob/master/Images/SetupGuide/dmom_hc.png)

The Head Configuration component needs to be given a reference to a Camera prefab. These Cameras will be spawned for each `PhysicalDisplay` when entering play mode.

![Left Physical Display](https://github.com/widVE/UniCAVE/blob/master/Images/SetupGuide/dmom_pdl.png)
![Right Physical Display](https://github.com/widVE/UniCAVE/blob/master/Images/SetupGuide/dmom_pdr.png)

For two monitors, we need two `PhysicalDisplays`. In this case, no `PhysicalDisplayManager` is needed. Instead, each `PhysicalDisplay` has its 'UseSpecificDisplay` option checked. The left display is set to 0 (for Display 1) and the right display is set to 1 (for Display 2).

To ensure a seamless image, the resolution, size, and position of the displays have to be entered as well. In this case, the two monitors are different resolutions and sizes. Simply measure your displays and enter those values (in meters) into the appropriate boxes: `Width` and `Height` for the physical dimensions of your display, `WindowBounds X` and `Y` for the pixel offsets of each display in Windows, and `WindowBounds W` and `H` for the horizontal and vertical resolution of each display in pixels.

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

Parameter | Description | Valid Options | Example 
--- | --- | --- | ---
`overrideMachineName` | Launch your application as if it was running with a certain machine name | Any string | `overrideMachineName MY_HEAD_MACHINE` 
`appendMachineName` | Launch your application as if it was running with a string appended to its machine name (useful if you have two instances of Unity running on the same machine but want a different display for each of them) | Any string | `appendMachineName _left` 
`eye` | Which eye a certain instance of your application should render (useful if you have one instance of Unity running per eye) | `left`, `center`, `right` | `eye right`
`serverAddress` | (Valid only for NetworkInitialization scripts) What network address the server should start on or connect to | Any IPV4 | `serverAddress 192.168.5.8` 
`serverPort` | What network address the server should start on or connect to (Valid only for `NetworkInitialization` scripts) | Any integer ∈[1,65535] | `serverPort 1234`
`-screen-fullscreen` | Whether to launch the application in exclusive fullscreen mode | `0`, `1` | `-screen-fullscreen 0`
`-popupWindow` | Whether to launch the application without borders | None | `-popupWindow` 
`-show-screen-selector` | Whether to launch the screen selector window (enabled by default, can be disabled in *Edit->Project Settings->Player->Resolution and Presentation->Display Resolution Dialog*) | None | `-show-screen-selector`
`-screen-width` | Width of the window (may be overridden at runtime by `PhysicalDisplay`) | Positive, nonzero integers | `-screen-width 1280`
`-screen-height` | Height of the window (may be overridden at runtime by `PhysicalDisplay`) | Positive, nonzero integers | `-screen-width 720`

**Additional Player Settings – Enabling Active Stereo** 

To enable active stereo setups in Unity: go to *Edit->Project Settings->Player* and enable *Virtual Reality Supported*, add *Stereo Display (non head-mounted)* to the list of SDKs, and remove the other SDKs. 
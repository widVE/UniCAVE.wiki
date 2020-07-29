This page contains a description of some of our homemade UniCAVE setups. These setups can be found as prefabs within the UniCAVE package.

1. [6-Sided CAVE](#6-sided-cave)
2. [PowerWall](#powerwall)
3. [DSCVR System](#dscvr-system)

## 6-Sided CAVE
**Prefab: UW/C6_DualPipe_6PC_2GPU**

![CAVE image]()

This prefab supports our six-sided CAVE system. Each side is a 9.5 foot square.

![CAVE prefab image]()

## PowerWall
**Prefab: UW/UW_PowerWall**

![PowerWall image]()

This prefab supports our PowerWall. It consists of a single rear projection screen, the same size as one of our CAVE walls. The image is produced by six individual projectors, calibrated to produce a seamless image. More information about the PowerWall calibration process can be found [here](UniCAVE-2018-Features#proof-of-concept-for-multi-projector-calibration).

!PowerWall prefab image]()

## DSCVR System
**Prefab: UW/Tiled_TopBottom_20Displays_10PC**

![DSCVR System image]()

This prefab supports our 20-screen display setup, the DSCVR System. More information about the system can be found at: <https://blogs.discovery.wisc.edu/kponto/dscvr/>.

![DSCVR System prefab]()

![Hierarchy]()

The prefab consists of ten `PhysicalDisplayManagers`, each with two `PhysicalDisplays`, as well as an additional `PhysicalDisplay` for the head node.

![Dual display example]()

Each unit consists of two displays, one above and one below. These two displays run on a single machine. The `PhysicalDisplayManager` is set to fullscreen mode.

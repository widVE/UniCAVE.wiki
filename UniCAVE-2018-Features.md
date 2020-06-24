There are some potentially useful new features in UniCAVE-2018!

1. [Create a synchronized video](#create-a-synchronized-video)
2. [Correct for projector warping](#correct-for-projector-warping)
3. [Calibrating Warp](#calibrating-warp)
4. [Blending Shader and Calibration Debug](#blending-shader-and-calibration-debug)
5. [Proof of Concept for multi-projector calibration](#proof-of-concept-for-multi-projector-calibration)

## Create a synchronized video

Unless there is some form of synchronization, videos playing on different machines may run at slightly different speeds depending on a variety of factors including framerate. The `NetworkVideo` script takes care of synchronizing videos between different machines. Attach this script to a GameObject with a `VideoPlayer` script, and synchronization will happen.

![NetworkVideo script](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/01/video_sync.png)

## Correct for projector warping

If a projector is not exactly aligned with the projector screen, or the screen is not perfectly flat, the image will appear warped.

To correct for this, the `PhysicalDisplayCalibration` script can be used, but some additional assets are needed. First, a simple unlit textured material should be created. To do this, create a new material in the assets folder and set it to the **Unlit/Texture** option in the Shader dropdown.

![Unlit texture](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/01/warp_mat.png)

Attach a `PhysicalDisplayCalibration` script to the GameObject that has your `PhysicalDisplay` script; the corners of the warp correction can be set (this uses OpenGL coordinates, in the range [-1, 1]). And also be sure to assign the material you created, so that your final script looks something like this.

![PhysicalDisplayCalibration script](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/01/dewarp.png)

## Calibrating Warp

Attach a `RealtimeCalibrator` script to your base UniCAVE GameObject (the same one with a `UCNetwork` script attached). This script allows calibration of the warp file using the build executable. Calibration settings are automatically saved in a file (in the executable’s directory) with a uniquely identifiable filename which can be later loaded in the Unity Editor.

Controls while running the built executable:
- **Arrow Keys:** Move selected vertex of the selected display
- **Tab:** Select next vertex (proceeds counter-clockwise, starting at upper right)
- **Enter:** Select next display

Editing is simple: use the **arrow keys** to move the selected corner of the warp file until it is in the correct place. Then, press **Tab** to move on to the next vertex. Repeat this process until all vertices are in the correct place, then press **Enter** to move on to the next display. Repeat this process until all displays are calibrated.

![RealtimeCalibrator](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/04/realtimecalibrator.png)

## Blending Shader and Calibration Debug

With two overlapping projectors, a blend region can be used to seamlessly merge the projector images together and avoid the appearance of gaps. UniCAVE can support this type of blending, and the **UW_PowerWall** prefab showcases this well, making use of the *edge_taper* shader, shown below.

![Blending shader](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/05/blend_shader-768x530.png)
*Blending Shader. Blend size for each side of the projector can be configured with this shader. In general, the smaller the blend region, the better.*

![Blending shader debug](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/05/blend_shader_debug-768x530.png)
*Blending Shader Debug Mode. When calibrating overlapping projectors, this debug mode in the shader is useful. Align the red lines in order to achieve proper blending.*

## Proof of Concept for multi-projector calibration

![Original projector overlap](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/05/photograph4-1-768x576.jpg)
*Original projector overlap; This level of distortion is unacceptable.*

![Initial calibration](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/05/photograph3-1-768x576.jpg)
*Initial calibration values.*

![Closeup](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/05/photograph5-1-768x576.jpg)
*Close up of shader guidlines; the center redlines of each edge should be superimposed on one another.*

![Outer edge correction](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/05/photograph6-1-768x576.jpg)
*Outer edges moved to correct locations.*

![More correction](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/05/photograph2-1-768x576.jpg)
*More vertices corrected.*

![Final correction](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/05/photograph7-1-768x576.jpg)
*All vertices in correct locations.*

![Final result](https://unicave.discovery.wisc.edu/wp-content/uploads/2019/05/photograph-1-768x576.jpg)
*Shader debug disabled, showing final result. Due to nonlinear effects of a mis-oriented projector, it is impossible to achieve a perfect seamless effect. To do that, the original projector regions would need to be perfectly rectangular.*
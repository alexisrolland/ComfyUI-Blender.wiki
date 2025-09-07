# Table of Content

* [Setup](https://github.com/alexisrolland/ComfyUI-Blender/wiki/Setup)
* [Usage](#usage)
* [ComfyUI Custom Nodes](https://github.com/alexisrolland/ComfyUI-Blender/wiki/ComfyUI-Custom-Nodes)
* [Blender Add-on Features](https://github.com/alexisrolland/ComfyUI-Blender/wiki/Blender-Add%E2%80%90on-Features)

# Usage

1. In ComfyUI, create a workflow using the Blender nodes (see workflow examples in this repository).

    * The Blender nodes are used to define the inputs and outputs to be displayed in the Blender add-on.
    * The title of the nodes are used as labels in the Blender add-on panel.

![Screenshot ComfyUI](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/screenshot_comfyui.png)

2. Run the workflow to confirm it executes properly.

3. Export the workflow JSON file **in API format**: Top Left Menu > `File` > `Export (API)`.

4. In Blender, import the workflow JSON file (make sure it is in API format): Press `N` > `ComfyUI` > `Import Workflow`.

5. Update the inputs and click on **Run Workflow**.

## Example

Here is an example where I ran a first workflow to generate an image using ControlNet depth. Then I reuse the generated image to generate a 3D mesh using Hunyuan 3D v2.0. I eventually back project the image on the 3D mesh.

![Screenshot Blender ControlNet](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/screenshot_blender_controlnet.png)

![Screenshot Blender 3D](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/screenshot_blender_3d.png)
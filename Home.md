# Usage

1. In ComfyUI, create a workflow using the Blender nodes (see workflow examples in this repository).

    * The Blender nodes are used to define the inputs and outputs to be displayed in the Blender add-on.
    * The title of the nodes are used as labels in the Blender add-on panel.

![Screenshot ComfyUI](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/screenshot_comfyui.png)

2. Run the workflow to confirm it executes properly.

3. Export the workflow JSON file **in API format**: Top Left Menu > `File` > `Export (API)`.

4. In Blender, import the workflow JSON file (make sure it is in API format): Press `N` > `ComfyUI` > `Import Workflow`.

5. Update the inputs and click on **Run Workflow**.

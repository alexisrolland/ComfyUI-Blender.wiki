List of features in the Blender add-on.

[Panels](#panels)

* [Workflow](#workflow)
* [Inputs](#inputs)
* [Outputs](#outputs)

# Panels

## Workflow

The workflow panel is available from the 3D Viewport: Press `N` > `ComfyUI` > `Workflow`.

![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/panel_workflow.png)

- **Use .blend file location**: If `True`, the workflow, input and output files are stored in the same folder as the .blend file. This requires the .blend file to be saved first.
- **Connected / Disconnected**: Display the connection status with the ComfyUI server.
  - On click, display a menu to connect to or disconnect from the ComfyUI server.
- **Show add-on preferences**: Display the add-on preferences window. This is the same as `Edit` > `Preferences` > `Add-ons`.
- **Import Workflow**: Open a select file window to import a workflow.
  - **The workflow must be in ComfyUI API format.**
  - This can also import workflows contained in the metadata of generated outputs.
  - Supported file types are .glb, .json, .png
  - It is possible to import multiple workflow files at once.
  - Workflow files containing non-latin characters in their name are not imported due to Blender's lack of support.
- **Open Workflows Folder**: Open the workflows folder in the file browser.
- **Workflow Dropdown List**: Select a workflow to use.
- **Rename Workflow**: Rename a workflow file.
- **Delete Workflow**: Delete a workflow file from the workflows folder.
- **Queue**: Number of jobs in the queue on the ComfyUI server.
- **Stop Workflow**: Send a request to the ComfyUI server to interrupt the current workflow execution.
- **Clear Queue**: Send a request to the ComfyUI server to remove all pending workflows from the queue.

## Inputs

The inputs panel is available from the 3D Viewport: Press `N` > `ComfyUI` > `Inputs`.

The inputs panel is automatically composed according to the nodes contained in the selected workflow. For more details about the possible inputs, see the features associated to the ComfyUI custom nodes on this page: [ComfyUI Custom Nodes](https://github.com/alexisrolland/ComfyUI-Blender/wiki/ComfyUI-Custom-Nodes)

## Outputs

The outputs panel is available from the 3D Viewport: Press `N` > `ComfyUI` > `Outputs`.

The outputs panel displays the generated outputs according to the nodes contained in the selected workflow. For more details about the possible outputs, see the features associated to the ComfyUI custom nodes on this page: [ComfyUI Custom Nodes](https://github.com/alexisrolland/ComfyUI-Blender/wiki/ComfyUI-Custom-Nodes)

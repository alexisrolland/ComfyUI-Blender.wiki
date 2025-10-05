List of features in the Blender add-on.

[Add-on Preferences](#add-on-preferences)

[Panels](#panels)

* [Workflow Panel](#workflow-panel)
* [Inputs Panel](#inputs-panel)
* [Outputs Panel](#outputs-panel)
* [Paint Panel](#paint-panel)

[Menus](#menus)

* [Outputs Menu](#outputs-menu)
* [File Browser Menu](#file-browser-menu)

# Add-on Preferences

The add-on preferences are available from the small gear icon in the workflow panel, or from Blender menu `Edit` > `Preferences` > `Add-ons` > `ComfyUI-Blender`.

![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/addon_preferences.png)

- **Client Id**: Unique identifier generated when the add-on is registered. It is used to identify the Blender add-on when communicating with the ComfyUI server.
  - It is used when creating the WebSocket connection with the ComfyUI server.
  - It is added to the payload key `client_id` when sending a workflow the ComfyUI server endpoint `/prompt`.
  - It can be manually edited to use a custom value rather than the unique identifier automatically generated.
- **Server Address**: URL of the ComfyUI server.
- **Custom HTTP Headers**: This can be used to add custom HTTP headers to the requests sent to the ComfyUI server.
- **Debug Mode**: Display additional logs in Blender system console, in particular all the WebSocket messages received from the ComfyUI server.
- **Base Folder**: Folder path where workflow, input and output folders are created.
  - The default base folder path is `C:\Users\{your_user}\AppData\Roaming\Blender Foundation\Blender\data\comfyui_blender`.
  - It can be manually edited to use a custom path.
- **Inputs Folder**: Folder path where input files are stored
  - The default inputs folder path is the Base Folder path + `\inputs`.
  - It can be manually edited to use a custom path.
- **Outputs Folder**: Folder path where output files are stored
  - The default outputs folder path is the Base Folder path + `\outputs`.
  - It can be manually edited to use a custom path.
- **Workflows Folder**: Folder path where workflow files are stored
  - The default workflows folder path is the Base Folder path + `\workflows`.
  - It can be manually edited to use a custom path.

# Panels

## Workflow Panel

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

## Inputs Panel

The inputs panel is available from the 3D Viewport: Press `N` > `ComfyUI` > `Inputs`.

The inputs panel is automatically composed according to the nodes contained in the selected workflow. For more details about the possible inputs, see the features associated to the ComfyUI custom nodes on this page: [ComfyUI Custom Nodes](https://github.com/alexisrolland/ComfyUI-Blender/wiki/ComfyUI-Custom-Nodes)

## Outputs Panel

The outputs panel is available from the 3D Viewport: Press `N` > `ComfyUI` > `Outputs`.

The outputs panel displays the generated outputs according to the nodes contained in the selected workflow. For more details about the possible outputs, see the features associated to the ComfyUI custom nodes on this page: [ComfyUI Custom Nodes](https://github.com/alexisrolland/ComfyUI-Blender/wiki/ComfyUI-Custom-Nodes)

- **Open Outputs Folder**: Open the outputs folder in the file browser.
- **Switch Output Layout**: Switch the layout display mode:
  - List mode: outputs are displayed as a list.
  - Thumbnail mode: outputs are displayed with thumbnails.

## Paint Panel

The paint panel is available from the Image Editor: Press `N` > `ComfyUI` > `Paint`.

![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/panel_paint.png)

- Select Brush:
  - **Mask**: A brush used to paint a mask on the image. The mask is the transparent area from the alpha channel.
  - **Eraser**: A brush used to erase the mask previously painted on the image.
  - **Brush Size**: Control the radius of the brush in pixels. Displayed only when a brush is selected.
  - **Brush Strength**: Control how strong the effect of the brush is when applied. Displayed only when a brush is selected.
- **Target Input**: A dropdown list of inputs from the selected workflow that can receive the current image. Typically inputs from the custom nodes [Blender Input Load Image](https://github.com/alexisrolland/ComfyUI-Blender/wiki/ComfyUI-Custom-Nodes#blender-input-load-image) or [Blender Input Mask](https://github.com/alexisrolland/ComfyUI-Blender/wiki/ComfyUI-Custom-Nodes#blender-input-load-mask).
- **Send Image to Input**: Send the image to the selected target input. The image is uploaded on the ComfyUI server and saved locally in the inputs folder.
- **Reset Image**: Reload the current image from disk. This erases the painted mask and reset the image to its original state.

# Menus

## Outputs Menu

The outputs panel provides a contextual menu with the following features for the selected output:

![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/menu_output.png)

- **Import Image**: Import the output image in the Blender scene.
- **Project Material**: Project the output image on the selected 3D meshes as a material.
- **Import Workflow**: Reload the workflow used to generate the output.
- **Send to Input**: Send the image to the corresponding input of the current workflow.

## File Browser Menu

The add-on provides a couple of features in Blender's File Browser:

![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/menu_file_browser.png)

- **Folders Shortcuts**: The ComfyUI panel in the left column of the file browser displays shortcuts to access the add-on folders:
  - Inputs Folder
  - Outputs Folder
  - Workflows Folder
- **Context Menu**: On right click on a JSON, PNG or GLB file, the ComfyUI context menu provides the following actions:
  - **Open Image**: Open the image in the image editor (works only for PNG files).
  - **Import Workflow**: Import the workflow in the add-on (works for JSON files and PNG or GLB files if they contain a workflow in their metadata).
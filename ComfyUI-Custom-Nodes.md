Input nodes

* [Blender Input Boolean](#blender-input-boolean)
* [Blender Input Combo](#blender-input-combo)
* [Blender Input Float](#blender-input-float)
* [Blender Input Integer](#blender-input-integer)
* [Blender Input Load 3D](#blender-input-load-3d)
* [Blender Input Load Image](#blender-input-load-image)
* Blender Input Seed
* [Blender Input String](#blender-input-string)
* [Blender Input String Multiline](#blender-input-string-multiline)

Output nodes

* Blender Output Download 3D
* Blender Output Save Image

# Blender Input Boolean

The node `Blender Input Boolean` allows to display a **checkbox** in the Blender add-on panel.

It provides the following settings in ComfyUI:

* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input should be displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.

# Blender Input Combo

The node `Blender Input Combo` allows to display a **combo box** (aka a dropdown list) in the Blender add-on panel.

It provides the following settings in ComfyUI:

* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input should be displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.
* **list**: The list of values that will be displayed in the combo box in the Blender add-on panel (one item per line).
* **format_path**: If `True` and if the value provided to the node is a path, it will be formatted according the operating system ComfyUI runs on. This is particularly useful for lists of models that are contained in subfolders.

# Blender Input Float

The node `Blender Input Float` allows to display a **float input** in the Blender add-on panel.

It provides the following settings in ComfyUI:

* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input should be displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.
* **min**: Minimum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `-2147483648.00`.
* **max**: Maximum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `2147483648.00`.

# Blender Input Integer

The node `Blender Input Integer` allows to display an **integer input** in the Blender add-on panel.

It provides the following settings in ComfyUI:

* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input should be displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.
* **min**: Minimum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `-2147483648`.
* **max**: Maximum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `2147483648`.
* **step**: Defines how much the value changes when increasing or decreasing the input value.

# Blender Input Load 3D

The node `Blender Input Load 3D` allows to display a custom input in the Blender add-on panel. The input provides a button to prepare the 3D model that should be sent to the ComfyUI server:

* Select one or multiple meshes from the Blender scene.
* Click on **Prepare 3D Model**

This will export the selected meshed into an `.obj` file in the inputs folder of the Blender add-on. When clicking on **Run Workflow**, the `.obj` file is uploaded on the ComfyUI server in the folder `inputs/3d/`.

In ComfyUI, the node `Blender Input Load 3D` provides the following settings:

* **model_file**: Widget that receives the path where the `.obj` file was uploaded on the ComfyUI server (ex: `3d/3d_model.obj`).
* **order**: Indicate in which order the input should be displayed in the Blender add-on panel.

# Blender Input Load Image

The node `Blender Input Load Image` provides the following features in Blender:

* **Import Image**: Import a custom image.
* **Render View**: Render an image from the camera.
* **Render Depth Map**: Render a depth map from the camera.
* **Render Lineart**: Render a lineart from the camera.

# Blender Input String

The nodes `Blender Input String` provides the following settings in ComfyUI:

* **format_path**: If `True` and if the value provided to the node is a path, it will be formatted according the operating system ComfyUI runs on. This is particularly useful for input file paths that are contained in subfolders.

# Blender Input String Multiline

The node `Blender Input String Multiline` provides the following settings in ComfyUI:

* **format_path**: If `True` and if the value provided to the node is a path, it will be formatted according the operating system ComfyUI runs on. This is particularly useful for input file paths that are contained in subfolders.
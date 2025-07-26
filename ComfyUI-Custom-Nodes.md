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

The node `Blender Input Boolean` displays a **checkbox** in the Blender add-on panel.

| ComfyUI Node | Blender Input |
|--------------|---------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_boolean_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_boolean.png) |

The ComfyUI node provides the following settings:

* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input should be displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.

# Blender Input Combo

The node `Blender Input Combo` displays a **combo box** (aka a dropdown list) in the Blender add-on panel.

| ComfyUI Node | Blender Input |
|--------------|---------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_combo_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_combo.png) |

The ComfyUI node provides the following settings:

* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input should be displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.
* **list**: The list of values that will be displayed in the combo box in the Blender add-on panel (one item per line).
* **format_path**: If `True` and if the value provided to the node is a path, it will be formatted according the operating system ComfyUI runs on. This is particularly useful for lists of models that are contained in subfolders.

# Blender Input Float

The node `Blender Input Float` displays a **float input** in the Blender add-on panel.

| ComfyUI Node | Blender Input |
|--------------|---------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_float_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_float.png) |

The ComfyUI node provides the following settings:

* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input should be displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.
* **min**: Minimum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `-2147483648.00`.
* **max**: Maximum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `2147483648.00`.

# Blender Input Integer

The node `Blender Input Integer` displays an **integer input** in the Blender add-on panel.

| ComfyUI Node | Blender Input |
|--------------|---------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_integer_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_integer.png) |

The ComfyUI node provides the following settings:

* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input should be displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.
* **min**: Minimum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `-2147483648`.
* **max**: Maximum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `2147483648`.
* **step**: Defines how much the value changes when increasing or decreasing the input value.

# Blender Input Load 3D

The node `Blender Input Load 3D` displays a custom input in the Blender add-on panel.

| ComfyUI Node | Blender Input |
|--------------|---------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_3d_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_3d.png) |

The ComfyUI node provides the following settings:

* **model_file**: Widget that receives the path where the `.obj` file was uploaded on the ComfyUI server (ex: `3d/3d_model.obj`).
* **order**: Indicate in which order the input should be displayed in the Blender add-on panel.

The input in the Blender add-on provides the following features:

* **Prepare 3D Model**: A button to prepare the 3D model that should be sent to the ComfyUI server. Select one or multiple meshes from the Blender scene and click on the button. This exports the selected meshed into an `.obj` file in the inputs folder of the Blender add-on. When clicking on **Run Workflow**, the `.obj` file is uploaded on the ComfyUI server in the folder `inputs/3d/`.
* **Import 3D Model**: Import the prepared 3D model into the Blender scene.
* **Open File Browser**: Open the Blender add-on inputs folder in a file browser.
* **Delete Input**: Delete the prepared 3D model.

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
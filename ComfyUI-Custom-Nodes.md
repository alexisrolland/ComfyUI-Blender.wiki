Input nodes

* Blender Input Boolean
* [Blender Input Combo](#blender-input-combo)
* Blender Input Float
* Blender Input Integer
* [Blender Input Load 3D](#blender-input-load-3d)
* [Blender Input Load Image](#blender-input-load-image)
* Blender Input Seed
* [Blender Input String](#blender-input-string)
* [Blender Input String Multiline](#blender-input-string-multiline)

Output nodes

* Blender Output Download 3D
* Blender Output Save Image

# Blender Input Combo

The node `Blender Input Combo` provides the following settings in ComfyUI:

* **list**: A list of values that will be displayed in a dropdown box in Blender (one item per line).
* **format_path**: If `True` and if the value provided to the node is a path, it will be formatted according the operating system ComfyUI runs on. This is particularly useful for lists of models that are contained in subfolders.

# Blender Input Load 3D

The node `Blender Input Load 3D` provides the following features in Blender:

* **Prepare 3D Model**: Prepare an `.obj` file with the selected meshes to be sent to the ComfyUI server.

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
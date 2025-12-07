List of ComfyUI custom nodes and their corresponding features in the Blender add-on.

[Input Nodes](#input-nodes)

* [Blender Input Boolean](#blender-input-boolean)
* [Blender Input Combo](#blender-input-combo)
* [Blender Input Float](#blender-input-float)
* [Blender Input Group](#blender-input-group)
* [Blender Input Integer](#blender-input-integer)
* [Blender Input Load 3D](#blender-input-load-3d)
* [Blender Input Load Checkpoint](#blender-input-load-checkpoint)
* [Blender Input Load Diffusion Model](#blender-input-load-diffusion-model)
* [Blender Input Load Image](#blender-input-load-image)
* [Blender Input Load LoRA](#blender-input-load-lora)
* [Blender Input Load Mask](#blender-input-load-mask)
* [Blender Input Sampler](#blender-input-sampler)
* [Blender Input Seed](#blender-input-seed)
* [Blender Input String](#blender-input-string)
* [Blender Input String Multiline](#blender-input-string-multiline)

[Output Nodes](#output-nodes)

* [Blender Output Download 3D](#blender-output-download-3d)
* [Blender Output Save GLB](#blender-output-save-glb)
* [Blender Output Save Image](#blender-output-save-image)
* [Blender Output String](#blender-output-string)

# Input Nodes

## Blender Input Boolean

The node `Blender Input Boolean` displays a **checkbox** in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_boolean_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_boolean.png) |

The ComfyUI node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input should be displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.

## Blender Input Combo

The node `Blender Input Combo` displays a **combo box** (aka a dropdown list) in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_combo_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_combo.png) |

The ComfyUI node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.
* **format_path**: If `True` and if the value provided to the node is a path, it will be formatted according the operating system ComfyUI runs on. This is useful for file paths that are contained in subfolders.
* **list**: The list of values that will be displayed in the combo box in the Blender add-on panel (one item per line).

## Blender Input Float

The node `Blender Input Float` displays a **float** input in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_float_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_float.png) |

The ComfyUI node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.
* **min**: Minimum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `-2147483648.00`.
* **max**: Maximum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `2147483648.00`.

## Blender Input Group

The node `Blender Input Group` allows to group multiple inputs into a box in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_group_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_group.png) |

The ComfyUI node provides the following settings:

* **order**: Indicate in which order the group is displayed in the Blender add-on panel.
* **show_title**: If `True`, the title of the node will be displayed as a label above the group in the Blender add-on panel.
* **compact**: If `True`, inputs in the group will be displayed in a compact layout in the Blender add-on panel.
* **group**: Output socket to connect the group node with other input nodes.

## Blender Input Integer

The node `Blender Input Integer` displays an **integer** input in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_integer_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_integer.png) |

The ComfyUI node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.
* **min**: Minimum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `-2147483648`.
* **max**: Maximum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `2147483648`.
* **step**: Defines how much the value changes when increasing or decreasing the input value.
* **camera_width** : Display a button to set/get the camera width.
* **camera_height** : Display a button to set/get the camera height.

## Blender Input Load 3D

The node `Blender Input Load 3D` displays a custom input in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_3d_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_3d.png) |

The ComfyUI node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **model_file**: Widget that receives the path where the 3D model file was uploaded on the ComfyUI server.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.

The input panel of the Blender add-on panel provides the following features:

* **glb**: A button to upload the input 3D model to the ComfyUI server, as a `.glb` file. Select one or multiple meshes from the Blender scene and click on the button.
* **obj**: A button to upload the input 3D model to the ComfyUI server, as an `.obj` file.
* **Open Inputs Folder**: Open the inputs folder in the file browser.
* **Input File Name**: Clicking on the input file name imports the 3D model into the Blender scene.
* **Delete Input**: Delete the input `.obj` file containing the prepared 3D model.

## Blender Input Load Checkpoint

The node `Blender Input Load Checkpoints` displays a **combo box** (aka a dropdown list) in the Blender add-on panel. The combo box contains the list of checkpoints available on the ComfyUI server in the folder `./ComfyUI/models/checkpoints`. Models loaded via `extra_model_paths.yaml` are also supported.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_checkpoint_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_checkpoint.png) |

The ComfyUI node provides the same features as the native Load Checkpoint node. It inherits from the ComfyUI Python class `nodes.CheckpointLoaderSimple`. The node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **ckpt_name**: Widget that receives the path of the model on the ComfyUI server.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.

## Blender Input Load Diffusion Model

The node `Blender Input Load Diffusion Model` displays a **combo box** (aka a dropdown list) in the Blender add-on panel. The combo box contains the list of diffusion models available on the ComfyUI server in the folder `./ComfyUI/models/diffusion_models`. Models loaded via `extra_model_paths.yaml` are also supported.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_diffusion_model_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_diffusion_model.png) |

The ComfyUI node provides the same features as the native Load Diffusion Model node. It inherits from the ComfyUI Python class `nodes.UNETLoader`. The node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **unet_name**: Widget that receives the path of the model on the ComfyUI server.
* **weight_dtype**: Widget that receives the data type of the model weights.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.

## Blender Input Load Image

The node `Blender Input Load Image` displays a custom input in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_image_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_image.png) |

The ComfyUI node provides the same features as the native Load Image node, except it does not output a mask (see node Blender Input Load Mask for mask usage). It inherits from the ComfyUI Python class `nodes.LoadImage`. The node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **image**: Widget that receives the path where the image file was uploaded on the ComfyUI server.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.
* **choose file to upload**: Button to upload an image on ComfyUI server.

The input panel of the Blender add-on panel provides the following features:

* **Import Image**: Import a custom image to send to the ComfyUI server.
* **Render View**: Render an image from the camera.
* **Render Depth Map**: Render a depth map from the camera.
* **Render Lineart**: Render a lineart from the camera.
* **Open Inputs Folder**: Open the inputs folder in the file browser.
* **Input File Name**: Clicking on the input file name opens the image in the image editor.
* **Delete Input**: Delete the input image file.

Examples of input images:

| Render | Depth Map | Lineart |
|--------|-----------|---------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/render.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/depth_map.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/lineart.png) |

## Blender Input Load LoRA

The node `Blender Input Load LoRA` displays a **combo box** (aka a dropdown list) in the Blender add-on panel. The combo box contains the list of LoRA models available on the ComfyUI server, in the folder `./ComfyUI/models/loras`. Models loaded via `extra_model_paths.yaml` are also supported.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_lora_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_lora.png) |

The ComfyUI node provides the same features as the native Lora Loader Model Only node. It inherits from the ComfyUI Python class `nodes.LoraLoaderModelOnly`. In addition, the node provides the following settings:

* **model**: Input socket to receive the model with which the LoRA is combined.
* **group**: Input socket to connect the node to a parent group node.
* **lora_name**: Widget that receives the path of the LoRA on the ComfyUI server.
* **strength_model**: Strength of the LoRA when it is used.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.

## Blender Input Load Mask

The node `Blender Input Load Mask` displays a custom input in the Blender add-on panel. It expects an image with alpha channel (transparency). The alpha channel is used as mask.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_mask_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_load_mask.png) |

The ComfyUI node provides the same features as the native Load Image node, except it only output a mask made from the image alpha channel. It inherits from the ComfyUI Python class `nodes.LoadImage`. The node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **image**: Widget that receives the path where the image file was uploaded on the ComfyUI server.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.
* **choose file to upload**: Button to upload an image on ComfyUI server.

The input panel of the Blender add-on panel provides the following features:

* **Import Image**: Import a custom image to send to the ComfyUI server.
* **Open Inputs Folder**: Open the inputs folder in the file browser.
* **Input File Name**: Clicking on the input file name opens the image in the image editor.
* **Delete Input**: Delete the input image file.

## Blender Input Sampler

The node `Blender Input Sampler` displays a **combo box** (aka a dropdown list) in the Blender add-on panel. The combo box contains the list of samplers available on the ComfyUI server.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_sampler_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_sampler.png) |

The ComfyUI node provides the same features as the native KSampler Select node. It inherits from the ComfyUI Python class `comfy_extras.nodes_custom_sampler.KSamplerSelect`. The node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **sampler_name**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.

## Blender Input Seed

The node `Blender Input Seed` displays a custom input in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_seed_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_seed.png) |

The ComfyUI node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.
* **min**: Minimum value that can be set by the user for the input in the Blender add-on panel. The hard limit is set to 0.
* **max**: Maximum value that can be set by the user for the input in the Blender add-on panel. The hard limit in Blender is `2147483648`.
* **step**: Defines how much the value changes when increasing or decreasing the input value.

The input panel of the Blender add-on panel provides the following features:

* **Lock Seed**: Fix the seed value sent to the ComfyUI server. If `False`, a new seed value is randomly generated when clicking on **Run Workflow**.

## Blender Input String

The node `Blender Input String` displays a **text string** input in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_string_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_string.png) |

The ComfyUI node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.
* **format_path**: If `True` and if the value provided to the node is a path, it will be formatted according the operating system ComfyUI runs on. This is useful for file paths that are contained in subfolders.

## Blender Input String Multiline

The node `Blender Input String Multiline` displays a **text object** select list in the Blender add-on panel. Blender does not support the display of multiline input fields but the input can contain a multiline string.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_string_multiline_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_input_string_multiline.png) |

The ComfyUI node provides the following settings:

* **group**: Input socket to connect the node to a parent group node.
* **value**: Widget that receives the value from the Blender add-on panel input.
* **order**: Indicate in which order the input is displayed in the Blender add-on panel.
* **default**: Default value of the input in the Blender add-on panel.
* **format_path**: If `True` and if the value provided to the node is a path, it will be formatted according the operating system ComfyUI runs on. This is useful for file paths that are contained in subfolders.

The input panel of the Blender add-on panel provides the following features:

* **Select List**: Select the text object to be used as input.
* **Edit Text**: Open the text object in the text editor.
* **Delete Input**: Delete the text object.

# Output Nodes

The output panel of the Blender add-on provides the following features:

* **Open Outputs Folder**: Open the `outputs/` folder in the file browser.
* **Switch Output Layout (List)**: Switch the display of the outputs to a list.
* **Switch Output Layout (Thumbnail)**: Switch the display of the outputs to thumbnails.

## Blender Output Download 3D

The node `Blender Output Download 3D` displays a 3D model output in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_output_download_3d_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_output_download_3d.png) |

The ComfyUI node provides the following settings:

* **model_file**: Input socket that receives the relative path to the 3D model file from the `output/` folder of the ComfyUI server (ex: `3d/3d_model.obj`).

The output panel of the Blender add-on provides the following features:

* **Import 3D Model**: Import the output 3D model into the Blender scene.
* **Delete Output**: Delete the output from the Blender add-on panel. The output file in the `outputs` folder of the Blender add-on is **not** deleted.

## Blender Output Save GLB

The node `Blender Output Save GLB` displays a 3D model output in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_output_save_glb_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_output_save_glb.png) |

The ComfyUI node provides the same features as the native Save GLB node. It inherits from the ComfyUI Python class `comfy_extras.nodes_hunyuan3d.SaveGLB`.

The output panel of the Blender add-on provides the following features:

* **Import 3D Model**: Import the output 3D model into the Blender scene.
* **Delete Output**: Delete the output from the Blender add-on panel. The output file in the `outputs` folder of the Blender add-on is **not** deleted.

## Blender Output Save Image

The node `Blender Output Save Image` displays an image output in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_output_save_image_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_output_save_image.png) |

The ComfyUI node provides the same features as the native Save Image node. It inherits from the ComfyUI Python class `nodes.SaveImage`.

The output panel of the Blender add-on provides the following features:

* **Open Image**: Open the output image in the image editor.
* **Delete Output**: Delete the output from the Blender add-on panel and from the Blender file. The output file in the `outputs` folder of the Blender add-on is **not** deleted.
* **Import Image**: Import the output image in the Blender scene.
* **Project Material**: Project the output image on the selected 3D meshes as a material.
* **Import Workflow**: Reload the workflow used to generate the output.
* **Send to Input**: Send the image to the corresponding input of the current workflow.

## Blender Output String

The node `Blender Output String` displays a text output in the Blender add-on panel.

| ComfyUI Node | Blender Add-on |
|--------------|----------------|
| ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_output_string_node.png) | ![](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/blender_output_string.png) |

The ComfyUI node provides the same features as the native Preview Any node. It inherits from the ComfyUI Python class `comfy_extras.nodes_preview_any.PreviewAny`.

The output panel of the Blender add-on provides the following features:

* **Edit Text**: Open the output text in the text editor.
* **Delete Output**: Delete the output from the Blender add-on panel and from the Blender file. The output file in the `outputs` folder of the Blender add-on is **not** deleted.
* **Send to Input**: Send the text to the corresponding input of the current workflow.

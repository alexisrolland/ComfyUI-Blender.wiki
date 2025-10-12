# Usage

1. In ComfyUI, create a workflow using the Blender nodes (see workflow examples in this repository).

    * The Blender nodes are used to define the inputs and outputs to be displayed in the Blender add-on.
    * The title of the nodes are used as labels in the Blender add-on panel.

![Screenshot ComfyUI](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/screenshot_comfyui.png)

2. Run the workflow to confirm it executes properly.

3. Export the workflow JSON file **in API format**: Top Left Menu > `File` > `Export (API)`.

4. In Blender, import the workflow JSON file (make sure it is in API format): Press `N` > `ComfyUI` > `Import Workflow`.

5. Update the inputs and click on **Run Workflow**.

# Examples

## Depth Map Conditioning

Examples of workflows using depth map conditioning with ControlNet or LoRA.

### Flux Depth LoRA

Download the workflow here: [example_workflows/Flux Depth LoRA.json.json](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/example_workflows/Flux%20Depth%20LoRA.json)

![Example Flux Depth LoRA ComfyUI](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_flux_depth_lora_comfyui.png)

In Blender, the image is back projected on the primitive mesh.

![Example Flux Depth LoRA Blender](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_flux_depth_lora_blender.png)

### Stable Diffusion XL ControlNet

Download the workflow here: [example_workflows/SDXL ControlNet.json](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/example_workflows/SDXL%20ControlNet.json)

![Example SDXL ControlNet ComfyUI](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_sdxl_controlnet_comfyui.png)

In Blender, the image is back projected on the primitive mesh.

![Example SDXL ControlNet Blender](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_sdxl_controlnet_blender.png)

## Hunyuan3D

Download the workflow here: [example_workflows/Hunyuan3D v2.json](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/example_workflows/Hunyuan3D%20v2.json)

![Example Hunyuan3D ComfyUI](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_hunyuan3d_comfyui.png)

![Example Hunyuan3D Blender](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_hunyuan3d_blender.png)

## Inpainting

Here is an example where I ran a first workflow to generate an image using ControlNet depth. Then I inpainted the generated image to change details. I eventually back project the image on the 3D mesh.

![Screenshot Blender ControlNet 2](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/screenshot_blender_controlnet_2.png)

Download the workflow here: [example_workflows/Qwen Image ControlNet.json](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/example_workflows/Qwen%20Image%20ControlNet.json)

Second generation using inpainting:

![Screenshot Blender Inpainting](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/screenshot_blender_inpainting.png)

Download the workflow here: [example_workflows/Qwen Image Inpainting.json](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/example_workflows/Qwen%20Image%20Inpainting.json)
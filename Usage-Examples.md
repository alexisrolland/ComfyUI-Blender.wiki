# Usage

1. In ComfyUI, create a workflow using the Blender nodes (see workflow examples in this repository).

    * The Blender nodes are used to define the inputs and outputs to be displayed in the Blender add-on.
    * The title of the nodes are used as labels in the Blender add-on panel.

![Screenshot ComfyUI](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/screenshot_comfyui.png)

2. Run the workflow to confirm it executes properly.

3. Export the workflow JSON file **in API format**: Top Left Menu > `File` > `Export (API)`.

4. In Blender, import the workflow JSON file (make sure it is in API format): Press `N` > `ComfyUI` > `Import Workflow`.

5. Update the inputs and click on **Run Workflow**.

# Using ComfyUI API Nodes

Executing workflows with **API nodes** requires an **API key** to be authenticated on Comfy Org servers.

1. Follow this guide to create an API key on Comfy Org website: [Logging in with an API Key](https://docs.comfy.org/interface/user#logging-in-with-an-api-key)

2. Paste the API key in the Blender add-on preferences:

![Update API Key](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/update_api_key.png)

# Examples

## Flux Depth LoRA

Example of workflow using depth map conditioning for Flux.

Download the workflow here: [example_workflows/Flux Depth LoRA.json](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/example_workflows/Flux%20Depth%20LoRA.json)

![Example Flux Depth LoRA ComfyUI](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_flux_depth_lora_comfyui.png)

In Blender, the image is back projected on the primitive mesh used to generate the depth map.

![Example Flux Depth LoRA Blender](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_flux_depth_lora_blender.png)

## Stable Diffusion XL ControlNet

Example of workflow using depth map conditioning for Stable Diffusion XL.

Download the workflow here: [example_workflows/SDXL ControlNet.json](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/example_workflows/SDXL%20ControlNet.json)

![Example SDXL ControlNet ComfyUI](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_sdxl_controlnet_comfyui.png)

In Blender, the image is back projected on the primitive mesh used to generate the depth map.

![Example SDXL ControlNet Blender](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_sdxl_controlnet_blender.png)

## Qwen Image ControlNet

Example of workflow using depth map conditioning for Qwen Image.

Download the workflow here: [example_workflows/Qwen Image ControlNet.json](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/example_workflows/Qwen%20Image%20ControlNet.json)

![Example Qwen Image ControlNet ComfyUI](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_qwen_image_controlnet_comfyui.png)

In Blender, the image is back projected on the primitive mesh used to generate the depth map.

![Example Qwen Image Blender](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_qwen_image_controlnet_blender.png)

## Hunyuan3D

Example of workflow for image to 3D generation using Hunyuan3D v2.0.

Download the workflow here: [example_workflows/Hunyuan3D v2.json](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/example_workflows/Hunyuan3D%20v2.json)

![Example Hunyuan3D ComfyUI](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_hunyuan3d_comfyui.png)

In Blender, the generated 3D mesh is reloaded in the scene.

![Example Hunyuan3D Blender](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_hunyuan3d_blender.png)

## Inpainting

Example of workflow for image inpainting using Qwen Image.

Download the workflow here: [example_workflows/Qwen Image Inpainting.json](https://github.com/alexisrolland/ComfyUI-Blender/blob/main/example_workflows/Qwen%20Image%20Inpainting.json)

![Example Inpainting ComfyUI](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_qwen_image_inpainting_comfyui.png)

![Example Inpainting Blender](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/example_qwen_image_inpainting_blender.png)
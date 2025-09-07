Step-by-step guide for installing the ComfyUI-Blender add-on. If you are new to ComfyUI, refer to the original [ComfyUI](https://github.com/comfyanonymous/ComfyUI) repository to get started.

### ComfyUI Setup

> **Make sure you have the latest version of ComfyUI.**
> At the time of writing this, the latest version was ComfyUI `v0.3.57`.
> That version of ComfyUI required to update some of the ComfyUI-Blender nodes to the custom node schema v3. Making them incompatible with earlier versions of ComfyUI.

Install the ComfyUI-Blender nodes from the [ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager) or by cloning this repository in the custom nodes folder of ComfyUI:

```shell
cd ./ComfyUI/custom_nodes
git clone https://github.com/alexisrolland/ComfyUI-Blender.git
```

If the ComfyUI server runs on a different machine than the Blender client, it must be started with the argument `--listen`. See ComfyUI documentation: [Setting Up LAN Access for ComfyUI](https://docs.comfy.org/installation/comfyui_portable_windows#2-setting-up-lan-access-for-comfyui-portable).

### Install Blender Add-on

> **Make sure you have a recent version of Blender.**
> The add-on has been developed for Blender `v4.5` and above.
> Some features such as the lineart rendering do not work on earlier versions.

Download the add-on package `comfyui_blender_[...].zip` from the **[LATEST RELEASE](https://github.com/alexisrolland/ComfyUI-Blender/releases)**.

In Blender, go to `Edit` > `Preferences` > `Add-ons` > `Install from Disk` > select the zip package.

![Install Blender Add-on](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/install_blender_addon.png)

Update the ComfyUI server address in the add-on preferences:

![Update Server Address](https://github.com/alexisrolland/ComfyUI-Blender-Doc/blob/main/assets/update_server_address.png)
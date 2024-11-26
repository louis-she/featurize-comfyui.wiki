当官方 ComfyUI 升级后，Featurize 并不会主动帮助用户更新已经安装的 ComfyUI 版本。用户需要自己决定是否升级。升级的方法很简单：

1. **关闭 ComfyUI**。如果已经打开 ComfyUI，先将其关闭，右键点击底部的 ComfyUI 应用，选择关闭即可。
2. **打开终端**。点击左下角的「终端」，或在「JupyterLab」应用中，点击「Terminal」。
3. **切换到 ComfyUI 的安装目录**。如果安装在云盘（绝大多数是这样），则运行 `cd ~/work/app/comfyui/ComfyUI/`；如果没有安装在云盘，则运行 `cd ~/app/comfyui/ComfyUI/`。
4. **选择你希望升级的版本**。在 [ComfyUI 官方仓库的 Release 页面中](https://github.com/comfyanonymous/ComfyUI/releases)，找到你希望升级或降级的版本，一般来说选择最新的即可。然后复制版本号之后，在之前的终端中运行：`git fetch --tags; git checkout vx.x.x`，注意 `x` 需要改成具体的数字，例如我如果希望升级到 2024-11-23 号发布的 `v0.3.4` 版本，则应该运行：`git cehckout v0.3.4`。
5. 运行完成后，点击底部的 ComfyUI 应用图标，再次启动即可。
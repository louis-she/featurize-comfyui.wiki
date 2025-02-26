如果 ComfyUI 页面无法正常显示，请<span>依次尝试以下办法</span>，直到能正常使用为止。

**每一步操作尝试之后，都需要<span style="color: red">重新启动 ComfyUI</span>，方法：右键点击底部的 ComfyUI 图标，然后点击「关闭应用」，再点 ComfyUI 图标就能完成重启 ComfyUI 的操作。**

* 云盘满了会导致无法打开 ComfyUI，因此检查云盘是否已满，检查办法是点击右下角的监控，或者打开终端，输入 `df -h | grep work | awk '{print $5}'` 并回车，会输出云盘的使用率。如果云盘满了，可在主页点击头像扩展云盘。

* 在终端中输入 `echo '{}' > /home/featurize/work/app/comfyui/ComfyUI/user/default/comfy.settings.json`。

* 在终端中输入 `rm -rf /home/featurize/work/app/comfyui/.codes/build /home/featurize/work/app/comfyui/.codes/comfyui.egg-info`

* 手动查看日志，请参考：[查看日志](https://github.com/louis-she/featurize-comfyui/wiki/%E5%A6%82%E4%BD%95%E6%9F%A5%E7%9C%8B-ComfyUI-%E6%97%A5%E5%BF%97) 排查。
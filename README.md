# NekoCan

**Windows 离线参考图板** · Windows 10 / 11 x64 · Beta · [English](#english)

NekoCan 让你在同一张画布上对照图片、查看 3D 模型、标出修改意见。把图板置顶，在 Blender 或虚幻引擎里调整模型时，参考图就留在手边。编辑图板无需登录，可离线使用。

[查看发布版本](https://github.com/hopsonho/NekoCan/releases) · [反馈问题](https://github.com/hopsonho/NekoCan/issues)

本仓库用于介绍软件和发布免安装版。首个公开版本正在准备中。发布后，请从 Releases 下载 Windows 压缩包。

## 用一台相机试试 NekoCan

| 你想做什么 | 在画布上怎么做 |
| --- | --- |
| 对比六种机身配色 | 拖入渲染图，框选后点「排布」。其他参考图留在原位。 |
| 把镜头特写和主图放在一起 | 在「层级大纲」中把特写拖为主图的子层。移动主图时，特写跟着走。还可以隐藏备选方案、锁定底图。 |
| 说明快门键要改哪里 | 用画笔圈出按钮，画一条曲箭头指向细节。鼠标指到旁边，按 **T** 写下「快门再高一点」。 |
| 让意见跟着图片走 | 选中图片、笔迹和文字，按 **C** 加半透明注释框。拖动标题，整组一起移动。 |
| 整理设计思路 | 从主图连出「机身细节」和「配色方案」两条分支。选择思维导图模板自动排版，拖动父节点可移动整条分支。 |
| 检查镜头比例 | 双击模型卡片旋转、缩放，切到白模查看轮廓。复制卡片，分别保留正面和侧面视角。 |

## 第一次使用

1. 启动后，在新手教程里打开练习图板，跟着八个步骤试一遍。勾选「不再提示」可关闭启动提示。按 **F1** 或右键选择「帮助 → 新手教程」可随时重开。
2. 拖入自己的图片或模型。用滚轮缩放，中键拖动画布，按 **F** 查看整张图板。
3. 按 **Ctrl + S** 保存可编辑的 `.ncan` 图板。只想分享画面时，可将可见内容导出为 PNG。图板可能包含隐藏图层的原始素材，分享前请检查。

支持 FBX、OBJ、GLB、glTF 等模型格式。3D 视口显示静态网格，材质效果取决于文件格式与贴图。使用外部贴图时，请保留原有文件夹结构。

**仅供个人非商业试用。** 商用授权与问题反馈请联系 [562454835@qq.com](mailto:562454835@qq.com)。

---

## English

**NekoCan is an offline reference board for Windows 10 and 11 (x64).** Keep images, 3D models and review notes on one canvas. Pin it above your modeling app so you can check a design while you work.

- **Compare variations.** Arrange selected renders side by side. Nest detail shots under a parent layer so they move together, or hide and lock layers as needed.
- **Mark up a design.** Sketch over an image, draw a curved arrow and press **T** to place text at the pointer. Press **C** to frame the selection and move the images and notes together.
- **Map related ideas.** Connect references into branches, apply a layout and move an entire branch by dragging its parent.
- **Inspect a model.** Orbit a model, switch to clay shading or keep several camera angles on separate cards. The viewer displays static meshes. Materials depend on the format and available textures.

Press **F1** for the eight-step tutorial and an editable practice board. Scroll to zoom, drag with the middle mouse button to pan, and press **F** to fit the board. Save an editable .ncan file with **Ctrl + S** or export the visible board as a PNG.

The first public Windows build is in preparation. Portable builds will appear under [Releases](https://github.com/hopsonho/NekoCan/releases). For personal, non-commercial evaluation only. For feedback or commercial licensing, contact [562454835@qq.com](mailto:562454835@qq.com).

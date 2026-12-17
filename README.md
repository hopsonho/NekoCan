# NekoCan

**Windows 离线创作画板** · Windows 10 / 11 x64 · Beta · [English](#english)

在创作时，把参考素材、灵感和修改意见放在同一张画布上。你可以用 NekoCan 并排对比图片、随手标注细节、用思维导图梳理想法，也可以置顶图板，边创作边参考。编辑图板无需登录，可离线使用。

**[下载 Windows x64 免安装版 · 1.39.2 Beta（约 71 MB）](https://github.com/hopsonho/NekoCan/releases/download/v1.39.2-beta/NekoCan-1.39.2-Beta-Windows-x64.zip)**

[发行说明](https://github.com/hopsonho/NekoCan/releases/tag/v1.39.2-beta) · [SHA-256 校验清单](https://github.com/hopsonho/NekoCan/releases/download/v1.39.2-beta/SHA256SUMS.txt) · [反馈问题](https://github.com/hopsonho/NekoCan/issues)

完整解压后运行 `NekoCan/NekoCan.exe`，请保留 `_internal` 文件夹。此测试版未签名，仅供个人非商业试用。

## 主要功能

| 功能 | 操作与效果 |
| --- | --- |
| 自由画布 | 拖入图片和 3D 模型，自由缩放、平移和调整位置。可开启网格和轻微吸附。 |
| 自动排布 | 框选多张图片，点击「排布」即可整齐排列，选区外的素材保持原位。 |
| 图层管理 | 在层级大纲里拖动排序、设置父子关系。移动父层时子层跟随，也可以单独隐藏或锁定图层。 |
| 画笔标注 | 用自由笔勾画轮廓、圈出细节，或用直线和曲线箭头标明方向。可调整颜色、粗细与线型。 |
| 文本 | 按 **T** 在指针位置输入文字，自定义字体、字号、粗细和颜色。 |
| 注释框 | 选中素材后按 **C** 添加半透明注释框。拖动标题，框内的图片、文字和笔迹一起移动。 |
| 思维导图 | 拖动连接点建立层级，选择模板自动排版。移动父节点时整条分支跟随，退出编辑后保留连线。 |
| 3D 查看 | 双击模型卡片旋转和缩放，切换材质和白模，或叠加线框查看网格。复制卡片可为同一模型保留多个视角。 |
| 保存与导出 | 保存可编辑的图板，导出选中素材的原件，或将可见画面导出为 PNG。 |

## 第一次使用

首次启动时选择「简体中文」或「English」。之后不再询问，升级时沿用已保存的语言。要更换语言，请在「设置 → 常规」中选择。

1. 在新手教程里打开练习图板，跟着八个步骤试一遍。勾选「不再提示」可关闭启动提示。按 **F1** 或右键选择「帮助 → 新手教程」可随时重开。
2. 拖入自己的图片或模型。用滚轮缩放，中键拖动画布，按 **F** 查看整张图板。
3. 按 **Ctrl + S** 保存可编辑的 `.ncan` 图板。只想分享画面时，可将可见内容导出为 PNG。图板可能包含隐藏图层的原始素材，分享前请检查。

支持 FBX、OBJ、GLB、glTF 等模型格式。3D 视口显示静态网格，材质效果取决于文件格式与贴图。使用外部贴图时，请保留原有文件夹结构。

商用授权与问题反馈请联系 [562454835@qq.com](mailto:562454835@qq.com)。

---

## English

**NekoCan is an offline creative canvas for Windows 10 and 11 (x64).** Collect references, explore ideas and mark up your work on one canvas. Keep the board on top so your references stay in view while you create. You can edit offline without an account.

**[Download NekoCan 1.39.2 Beta for Windows x64 (portable ZIP, 71 MB)](https://github.com/hopsonho/NekoCan/releases/download/v1.39.2-beta/NekoCan-1.39.2-Beta-Windows-x64.zip)**

[Release notes](https://github.com/hopsonho/NekoCan/releases/tag/v1.39.2-beta) · [SHA-256 checksums](https://github.com/hopsonho/NekoCan/releases/download/v1.39.2-beta/SHA256SUMS.txt)

Extract the entire ZIP and run `NekoCan/NekoCan.exe`. Keep the `_internal` folder in place. This beta is unsigned. For personal, non-commercial evaluation only.

- **Canvas and layout.** Drag in images and 3D models, pan and zoom freely, or use the optional grid and snapping. Arrange selected images without moving the rest of the board.
- **Layers.** Drag to reorder and nest layers. Move a parent and its children together, or hide and lock individual layers.
- **Drawing and text.** Sketch, circle details and draw straight or curved arrows. Press **T** to add text at the pointer and customize the typography.
- **Comment frames.** Press **C** to frame a selection. Drag the title to move the images, notes and strokes together.
- **Mind maps.** Connect items, choose a layout and move entire branches. The links remain visible after you finish editing.
- **3D viewing.** Rotate and zoom, switch between materials and clay shading, display the wireframe or save multiple views of a model. The viewer displays static meshes. Materials depend on the format and available textures.
- **Save and export.** Save an editable board, export selected original assets or share the visible board as a PNG.

On first launch, choose Simplified Chinese or English. NekoCan remembers your choice and keeps your existing language on upgrade. To switch languages, open **Settings → General**.

Press **F1** for the eight-step tutorial and an editable practice board. Scroll to zoom, drag with the middle mouse button to pan, and press **F** to fit the board. Save an editable .ncan file with **Ctrl + S** or export the visible board as a PNG.

For feedback or commercial licensing, contact [562454835@qq.com](mailto:562454835@qq.com).

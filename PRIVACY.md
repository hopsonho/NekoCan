# NekoCan 隐私说明

[English](#english) · 2026-12-17 · HopsonHo · 适用于 Windows 微软商店版和 GitHub 免安装版 1.39.2

画板编辑在本机完成，无需注册 NekoCan 账号。NekoCan 不自动上传画板、素材、使用次数、使用时长或崩溃报告。微软商店版由微软处理购买和分发。两种版本的联网场景见下文。

## 图板和本机数据

- 导入时，应用读取你选择的图片、模型及相关的本地材质、贴图等文件。粘贴时可以读取剪贴板中的图片或文件。复制画布对象时，应用在内存中保留所选内容，在系统剪贴板写入临时标记。
- `.ncan` 和本软件旧版的 `.refboard` 文件没有加密。图板及副本可能包含隐藏图层、文字、原图、模型、预览、文件名、路径和照片定位等元数据。导出全部资产也会包括隐藏图层的原件。仅需分享可见画面时，请先导出 PNG 并检查。
- 覆盖保存时，应用在图板旁保留上一版 `.bak`。恢复副本通常位于 `%LOCALAPPDATA%\NekoCan\Recovery`，也会检查旧的「图板」恢复目录。商店版可能由 Windows 重定向到应用专属目录。正常保存或放弃编辑后，应用会尝试清理对应的恢复副本。意外中断可能留下临时文件或恢复副本。删除图板不会删除所有副本。
- 请将敏感文件保存在仅限授权人员访问的文件夹中。你可以在本机备份或删除文件，清理前请确认不再需要恢复。使用共享盘、同步目录或云剪贴板时，对应服务可能按你的设置处理数据。
- 语言、教程偏好、主题、快捷键、布局、3D 设置、更新检查时间和状态等保存在当前 Windows 用户的本机设置中。默认记住上次导入目录。在设置中关闭「记住上次导入目录」并保存，可清除应用记录的该路径。

## 更新和购买

应用默认启动后联网检查更新，每 24 小时最多自动检查一次。在「设置 → 软件更新」关闭自动检查并保存后，仍可手动查询。请求不附带画板、素材、文件路径、用户或设备标识符、诊断摘要。服务提供方可能收到 IP 地址和常规网络请求信息。

- **微软商店版**只通过 Windows 的 Microsoft Store 接口检查更新。应用内开关不改变系统商店自身的更新策略。微软处理商店购买、许可和下载。NekoCan 不读取银行卡信息或支付密码，商店版没有赞赏入口。参阅[微软隐私声明](https://privacy.microsoft.com/privacystatement)。
- **GitHub 免安装版**向 GitHub 的公开发行页查询版本，包括预发布版，无需访问你的账号。参阅[GitHub 隐私声明](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)。仅此版本提供自愿赞赏。二维码保存在本地。主动扫码或打开 PayPal 网页后，微信或 PayPal 按其规则处理访问和付款。作者仅用平台展示的信息核对赞赏、处理争议，不另建用户资料库，不用于营销。

## 反馈与联系

点击「写邮件」只向邮件应用传递收件人和含版本号的主题。复制诊断摘要会替换剪贴板，内容包括软件版本、Windows 版本和图形设置，不含图板内容、文件路径或用户名。应用不会自动发送摘要或附件。

主动发送反馈后，作者会收到你的邮件地址、正文及附件，仅用于答复和排查，并定期清理，不承诺固定天数。邮件由邮件服务商处理。请先遮盖敏感信息，不要发送未经授权的客户文件。请勿在公开问题区提交私人资料。

如需了解作者持有哪些个人信息、申请查阅、更正或删除，请联系 [562454835@qq.com](mailto:562454835@qq.com)。本机文件由你自行管理。涉及第三方账户或付款记录的请求，请联系对应服务商。

## English

NekoCan privacy notice · 17 December 2026 · HopsonHo · Windows version 1.39.2, Microsoft Store and portable GitHub editions

You can edit offline without a NekoCan account. NekoCan does not automatically upload boards, assets, usage counts, session lengths or crash reports. Microsoft handles Store purchases and distribution.

### Boards and local data

- Import reads selected images and models and related local files such as materials and textures. Paste can read images or files from the clipboard. Copying board objects keeps the selection in memory and writes a temporary marker to the system clipboard.
- NekoCan's `.ncan` and legacy `.refboard` files are unencrypted. Boards and copies can include hidden layers, text, original images, models, previews, names, paths and metadata such as photo locations. Export All includes assets on hidden layers. To share only the visible board, export a PNG and review it first.
- Saving over a board keeps the prior version in a nearby `.bak` file. Recovery copies usually go in `%LOCALAPPDATA%\NekoCan\Recovery`. The app also checks its legacy recovery directory. Windows may redirect Store app data to a package folder. The app attempts to remove the active recovery copy after you save or discard edits. Interruptions can leave temporary files or recovery copies. Deleting a board does not delete all copies.
- Restrict access to sensitive files. You can back up or delete them locally. Check for work you need before clearing recovery files. Shared drives, synced folders and cloud clipboard services may process data according to your settings.
- Language, tutorial preferences, theme, shortcuts, layout, 3D options, update check times and status are saved locally for your Windows user. The last import folder is remembered by default. Turn off that option in Settings and save to clear the recorded path.

### Updates and purchases

Automatic online checks run at startup at most once per 24 hours by default. Disable them under Settings → Software updates and save to keep manual checks only. NekoCan does not attach board content, assets, file paths, user or device identifiers or diagnostics to update requests. Providers may receive your IP address and standard request data.

- **Microsoft Store edition.** The app checks only through the Windows Store interface. The app setting does not override the Store's own update settings. Microsoft handles purchases, licenses and downloads. NekoCan does not read payment passwords or card details. There are no tipping options in this edition. See the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement).
- **Portable GitHub edition.** The app checks public GitHub Releases, including prereleases, without accessing your account. See the [GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Only this edition offers voluntary tips. QR codes are local. If you scan a code or open the PayPal page, WeChat or PayPal processes the visit and payment under its own terms. The author uses details displayed by the provider only to verify tips and resolve disputes. The author does not build a separate user database or use those details for marketing.

### Feedback and contact

The email button passes only a recipient and a subject with the app version to your email client. Copying diagnostics replaces your clipboard with app and Windows versions and graphics settings. It excludes boards, file paths and your username. NekoCan never sends the summary or attachments automatically.

If you send feedback, the author receives your address, message and attachments, uses them only to respond and troubleshoot, and clears them regularly without a fixed retention period. Mail providers process messages. Redact sensitive details and do not send client assets without permission. Keep personal information out of public issues.

Email [562454835@qq.com](mailto:562454835@qq.com) to ask what information the author holds about you or to request access, correction or deletion. You manage files on your own device. Contact the relevant provider about its accounts or payment records.

# Privacy Policy for OCR Restore

**OCR Restore – Image to Excel & PDF Table OCR** · Version 1.0.12 · Effective December 30, 2026

OCR Restore helps you extract table data from screenshots, images and PDF files, review and edit the results, and export spreadsheet data. You do not need an account to use this release.

## Information processed and purpose

- When you explicitly select **Capture & crop**, the extension captures the visible area of the active browser tab. It does not continuously observe your browser or collect browsing history in the background.
- When you import an image or PDF, or paste an image, the extension processes the content you selected. This can include website content or personal or financial information if it appears in your selected material. The content is used only for table recognition, review, editing, local history and export.
- The extension processes extracted text, table structure, cell confidence information, your edits, file names and related page information to provide its spreadsheet extraction features.

## Local processing and retention

OCR recognition, PDF processing and spreadsheet generation run inside the browser extension on your device. This release does not send screenshots, files, recognized data, or usage analytics to a developer server or third parties. It does not use a cloud OCR service or require login or payment information.

A user-requested screenshot is temporarily passed to the workspace using Chrome session storage; its handoff entry is removed after the workspace receives it. Recognized tables, rendered source images, file names and saved-result timestamps are stored locally in the browser profile using IndexedDB so that you can reopen them through History. The appearance setting is stored locally. The extension does not use Chrome sync storage for this data.

Saved results have no automatic expiration. Use **History** to delete individual saved results or clear all saved history. The **Clear** workspace button clears the current view but deliberately preserves saved history. Exported files and clipboard contents are managed separately by you. Anyone who can access the same browser profile may be able to view local history; delete sensitive saved results when you no longer need them.

## Permissions

- **activeTab:** enables the user-initiated Capture & crop feature for the visible active tab.
- **storage:** supports temporary screenshot handoff from the extension popup to the workspace.

## Sharing and data use

The extension only uses information to provide its disclosed table-recognition and spreadsheet-export purpose. We do not sell user data, use it for advertising, unrelated profiling or credit decisions, or transfer your files and recognized data to a developer service.

When you choose to copy, download, paste or share a result, the destination application or service handles the information according to its own privacy policy. Review your content before sharing it. Clearing local history does not delete exported files or copies shared elsewhere.

OCR Restore's use of information obtained through Chrome APIs adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Contact

For privacy or deletion questions, please use the developer contact or Support section on the OCR Restore Chrome Web Store listing. Do not send sensitive documents or account credentials when requesting support.

---

# OCR Restore 隐私政策

适用版本：1.0.12 · 生效日期：2026 年 12 月 30 日

OCR Restore 用于将截图、图片和 PDF 中的表格转换成可编辑、复核和导出的电子表格数据。本版本无需注册账号。

## 处理的信息及用途

- 仅当你主动点击 **Capture & crop** 时，扩展会截取当前标签页的可见内容，不在后台持续监控网页或采集浏览历史。
- 导入图片、PDF 或粘贴图片时，扩展处理你主动选择的内容。这些内容可能包含网页信息或个人、财务等敏感信息，仅用于表格识别、复核、编辑、本地历史及导出。
- 扩展处理识别文字、表格结构、单元格置信度、编辑结果、文件名和相关页码，以提供表格转换功能。

## 本地处理与保存

OCR、PDF 处理和电子表格生成均在设备上的浏览器扩展内执行。本版本不会将截图、文件、识别结果或使用分析数据上传到开发者服务器或第三方，不使用云端 OCR 服务，也不需要登录或支付信息。

主动截取的截图通过 Chrome 会话存储暂时传递给工作台，工作台读取后删除临时记录。识别结果、渲染后的源图、文件名与保存时间通过 IndexedDB 保留在当前浏览器配置中，便于在 History 中恢复。外观设置在本地保存，不使用 Chrome 同步存储保存上述数据。

本地历史不会自动过期。你可以在 **History** 中单独删除或清空历史记录。工作台中的 **Clear** 只清空当前工作区，不会删除已保存历史。已导出的文件或剪贴板内容由你自行管理。能够访问同一浏览器配置的人可能看到本地历史；不再需要敏感记录时，建议主动删除。

## 权限说明

- **activeTab**：仅在你主动使用 Capture & crop 时，截取当前可见标签页。
- **storage**：用于将主动截取的截图临时传递到工作台。

## 共享及数据使用

扩展仅为所披露的表格识别及导出目的使用所处理的信息，不出售数据，不将其用于广告、无关画像或信用决策，不向开发者服务传输文件和识别数据。

主动复制、下载、粘贴或分享结果后，目标应用或服务按其自身隐私政策处理数据。分享前请核对内容。清空本地历史不会删除已经导出的文件或在其他位置保存的副本。

OCR Restore 通过 Chrome API 获取的信息遵循 Chrome 网上应用店用户数据政策，包括限制使用要求。

## 联系方式

如有隐私或数据删除问题，请通过 OCR Restore 在 Chrome 网上应用店列出的开发者联系方式或支持页面联系我们。请勿发送敏感文件或账号凭据。
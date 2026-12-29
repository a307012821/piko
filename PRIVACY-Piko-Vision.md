# Piko Vision Privacy Policy · 隐私政策

Piko Vision for Chrome · v0.1.0 · 2026-12-29

[English](#english) · [简体中文](#简体中文)

## English

Piko Vision turns an image you choose into a written prompt using [Piko API](https://pikoapi.com/). You can preview an image and copy its color palette without an API key or an upload.

### What the extension reads

- You select a sample, choose a file, paste or drop an image into the panel, or use the image context menu on a webpage. The extension processes your chosen image, optional instructions, language, mode, model ID and API format. It displays the text the model returns.
- When you choose an image on a webpage, the extension uses the image address in the current tab to locate it. If browser restrictions prevent direct reading, the extension may capture the visible tab in memory and crop it to the visible image area. A crop can include an overlay or nearby content. Check the preview before you send it. The extension does not save or upload the full tab screenshot.
- Your personal Piko API key authenticates the requests you initiate. The extension does not collect a browsing history or run a background monitor of your pages or clipboard.

### What leaves the browser

When you request the model list, the extension sends your API key over HTTPS to Piko for authentication. This request contains no image. When you confirm a generation request, the extension sends your API key, a compressed JPEG of the preview, the selected model, task instructions, output language and any directions you entered to Piko over HTTPS. The extension does not attach the page URL or original file name to that request. Text and people visible in the preview will be visible to the processing service.

Piko receives the network information needed to handle the request, including the connecting IP address. Depending on the model you choose, Piko may route your image and instructions to the model provider for inference. Piko and its providers may process requests for service operation, security and billing under their applicable terms. Consult Piko about server-side logging and retention before sending sensitive content.

The extension has no separate relay server, advertising code or analytics tracker. It does not sell data, use it to target ads, or use it to assess creditworthiness or lending eligibility. It transfers data to provide the features described here.

### Storage and controls

- A saved API key is kept in Chrome extension session storage. Remove it in the connection settings or fully exit the browser. Removing it locally does not revoke it. You can manage keys at [Piko](https://pikoapi.com/keys).
- The model ID, protocol and language preferences are saved in extension local storage until changed or the extension is uninstalled.
- Image previews and generated prompts stay in panel memory. A webpage image may briefly pass through extension session storage to reach the panel. Clear the image or close the panel to discard the current work. The extension does not maintain a prompt history on disk. Text and color codes you choose to copy are placed on your system clipboard.
- Removing local data does not erase requests already sent to Piko. Stopping a request may not stop processing or prevent charges.

For questions about this extension, use the developer contact on its Chrome Web Store listing. For Piko account data, billing and server-side privacy requests, contact [Piko](https://pikoapi.com/). Do not include your API key in a support request.

## 简体中文

Piko Vision 使用 [Piko API](https://pikoapi.com/) 将你选择的参考图转换成文字提示词。预览图片、提取和复制配色无需密钥，也不会上传图片。

### 扩展读取的内容

- 你可以选用样图，选择、粘贴或拖入图片，或通过网页图片的右键菜单选图。扩展会处理你选中的图片、补充要求、语言、模式、模型 ID 和接口格式，并显示模型返回的文字。
- 当你右键选图时，扩展会使用图片地址在当前标签页定位图片。浏览器限制直接读取时，扩展可能在内存中截取标签页可见区域，再裁出目标图片的可见部分。裁剪结果可能包含浮层或邻近内容，请在发送前核对预览。扩展不会保存或上传完整的标签页截图。
- 你输入的个人 Piko API Key 用来验证你发起的请求。扩展不会收集浏览历史，也不会在后台持续监控网页或剪贴板。

### 哪些内容会发送给谁

你点击「获取列表」时，扩展通过 HTTPS 将密钥发送给 Piko 进行身份验证，此次请求不含图片。只有在你确认生成时，扩展才会通过 HTTPS 把密钥、预览图的 JPEG 压缩版本、选定的模型、任务指令、输出语言和补充要求发送给 Piko。扩展不会在请求中附加来源网页地址或原文件名。预览里能看到的人物和文字也会被处理。

处理请求时，Piko 会收到连接所需的网络信息，包括连接的 IP 地址。根据所选模型，Piko 可能将图片和指令转交给模型服务商处理。Piko 及其服务商可能根据适用条款为提供服务、保障安全和计费处理请求。发送敏感内容前，请向 Piko 了解服务器日志和数据保留规则。

扩展不设独立中转服务器，不集成广告代码或行为分析工具。扩展不会出售数据、使用数据投放定向广告，或将其用于信用评估和贷款资格判断。数据传输用于提供上述功能。

### 保存和清除

- 密钥保存在 Chrome 扩展会话存储中。你可以在连接设置里移除密钥，或完全退出浏览器。清除本机密钥不会撤销它，如需撤销请前往 [Piko 密钥管理](https://pikoapi.com/keys)。
- 模型 ID、接口格式和语言偏好保存在扩展本机存储中，直到你修改设置或卸载扩展。
- 图片预览和提示词保存在侧栏内存中。右键选中的图片可能通过扩展会话存储短暂传递到侧栏。你可以清空图片或关闭侧栏来丢弃当前内容。扩展不会在磁盘上保存提示词历史。主动复制的文字和色值会进入系统剪贴板。
- 清除本机数据无法删除已提交给 Piko 的请求。停止等待后，已提交的请求仍可能继续处理和计费。

有关扩展的隐私问题，请通过 Chrome 网上应用店详情页的开发者联系方式咨询。Piko 账号数据、账单及服务器端隐私请求请联系 [Piko](https://pikoapi.com/)。反馈问题时请勿附上密钥。

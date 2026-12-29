# Piko Chat Privacy Policy · 隐私政策

Piko Chat for Chrome · v2.2.0 · 2026-12-29

[English](#english) · [简体中文](#简体中文)

## English

Piko Chat uses your [Piko API](https://pikoapi.com/) key to answer questions, organize data, compare models and work with the active tab. **In version 2.2.0, sending a message from the side panel can automatically share the current page with Piko and start actions on it. There is no separate preview or confirmation.** A notice stays above the message box. Check the tab and the information on screen before you send.

### Messages, selections and memory

- **Send.** The first request goes to Piko with your message, any attached text selection, enabled chat memory, the model ID, output language and task instructions. This request does not include a new page scan. The selected model can answer directly or decide the task requires page access. That first request may be billed even if access later fails. A page task can make up to five API calls including the first one.

- **Selected text.** Using the right-click menu passes the selected text, site and page title to the side panel through Chrome session storage. You can edit or remove the excerpt before sending. The attached text goes with your message without waiting for a webpage preview.
- **Chat memory.** On by default for new chats, it can include your note, recent messages, answers, tables, action summaries and excerpts from earlier turns in that chat. These can contain information from previous pages. Edit your note or turn memory off under **Chat memory** before sending. Turning it off leaves local history intact.
- **Compare models.** Each selected model gets a separate request with the question, any attached excerpt and relevant prior exchanges from the comparison. A synthesis request shares the question, candidate model names and their answers with the model you choose. Continuing from a previous answer can copy exchanges into a new chat.

### Working on a webpage in 2.2.0

1. **Browser permission.** Piko Chat requests required host permissions for `http://*/*` and `https://*/*`. These let the extension read and change data on HTTP and HTTPS sites where Chrome allows access. You can restrict site access in Chrome’s extension settings. Browser pages, the Chrome Web Store and sites where access is blocked are unavailable for page tasks.
2. **Local tab information.** The side panel checks the active tab, its address and title, and tab or navigation changes locally to display the current site and keep a task on the intended tab. The extension does not continuously scan page content, scan background tabs or collect your browsing history.
3. **Automatic sharing.** If the model requests the page, the extension uses `scripting` to inspect the active tab’s main document locally. It then automatically sends Piko the site host, title, visible text, scroll position and details of available controls, such as labels, link destination hosts and dropdown options. Follow-up requests in the same task can include updated page content, earlier excerpts and action results. There is no further prompt before sharing. The extension checks the full address and field state locally. It does not attach raw HTML, URL paths, query strings or existing input values as separate page fields. Visible text, titles and labels can still contain private information.
4. **Automatic actions.** The extension can scroll, click links and buttons, type into ordinary fields, select options and submit a site search without asking at each step. The site can receive the text and actions. These can replace content, trigger requests or change the site’s state. The extension filters sensitive controls and actions, but filters can miss things and websites can react unexpectedly. Avoid confidential pages, passwords, verification codes and payments.
5. **Stopping a task.** You can pause or stop an active page task. Switching tabs stops the page task. Stopping cannot undo completed actions or recall data already sent. Turning off chat memory or using a temporary chat changes how conversation history is used. Page sharing still works as described above.

### If you still use version 2.1.1

Version 2.1.1 uses Chrome’s temporary `activeTab` access. Clicking the toolbar icon can grant access to the current tab. When the model requests the page, the extension first shows a local preview. **In 2.1.1 you must confirm that preview before the extension sends scanned page content or starts automatic actions.** The initial message, attached text and enabled memory have already gone to Piko at that point. Cancelling the preview does not recall the first request. After confirmation, later steps in that task can share updates and act automatically.

### Services receiving data

The extension connects directly over HTTPS to `https://pikoapi.com/v1`. It sends your API key in the authorization header. Fetching the model list uses `/models` without chat or page content. Model requests use `/chat/completions`. Piko receives connection data including your IP address and may route request content to the selected model’s provider. Ask Piko about server-side processing, logs, retention and deletion. Local deletion does not remove data already sent to Piko, model providers or websites.

Links to Piko’s website can include referral tags identifying Piko Chat as the source. The extension has no separate relay server, advertising code or third-party analytics tracker. It does not sell user data or use it for targeted ads, credit scoring or lending decisions.

### Local storage and deletion

- **Key and settings.** The saved key stays in Chrome extension session storage. Choose **Settings → Clear key** or fully exit Chrome to clear it locally. To revoke it, use [Piko’s key manager](https://pikoapi.com/keys). Language, theme, model lists and preferences use extension local storage.
- **History.** By default, local IndexedDB stores messages, answers, tables, notes, model IDs, timestamps, task status and action summaries. Summaries can include the site host, control label, action and outcome. Comparisons can retain source site and title. History does not store page snapshots, attached excerpts or typed action values as separate fields. Messages, answers and tables can reproduce them.
- **Your controls.** Delete chats in **History**. Use **Earlier chats** for comparison and older records. Deleting a chat removes its local contents and index entry. For current chat records, a random ID remains marked as deleted to prevent an older window from restoring them. Delete any separate copies individually.
- **Temporary chat.** Enable it before starting a chat or comparison to keep that conversation out of saved history. The two tools have separate settings. Requests still reach Piko. Opening a comparison in a new tab can temporarily pass the conversation, draft and attachment through Chrome session storage. Manage copied text and downloaded Markdown or CSV files separately.

For general extension questions, use [GitHub Issues](https://github.com/a307012821/piko/issues). Issues are public. Do not post keys, private conversations or personal information. For account, billing or server-side data requests, contact [Piko](https://pikoapi.com/).

## 简体中文

Piko Chat 使用你的 [Piko API](https://pikoapi.com/) 密钥回答问题、整理数据、对比模型和操作当前网页。**在 2.2.0 版的侧栏中点击「发送」后，扩展可能自动将当前网页内容发送给 Piko 并开始操作，无需另行预览或确认。** 输入框上方会持续显示提醒。发送前请核对当前标签页和屏幕上显示的信息。

### 消息、选中文字和会话记忆

- **发送消息。** 首次请求会将本轮消息、附带的文字摘录、已启用的会话记忆、模型 ID、输出语言和任务指令发送给 Piko。首次请求不包含本轮网页扫描结果。所选模型可以直接回答，也可以判断本轮需要使用网页。即使后续无法访问网页，首次请求也可能计费。每轮网页任务含首次判断最多调用 5 次 API。

- **选中文字。** 使用右键菜单时，扩展通过 Chrome 会话存储将选中文字、站点和网页标题传给侧栏。发送前可以编辑或移除摘录。保留的摘录正文会随消息一起发送，无需等待网页预览。
- **会话记忆。** 新对话默认开启记忆，内容可包括本对话的备注、近期消息、回答、表格、操作摘要和较早轮次的摘录，其中可能包含先前网页的信息。请在发送前打开「会话记忆」修改备注或关闭记忆。关闭记忆会保留本机历史记录。
- **多模型对比。** 扩展分别向选定的模型发送问题、附带的摘录和本次对比中相关的历史问答。使用「综合回答」时，你选择的综合模型会收到问题、候选模型名称和对应回答。从以往回答继续提问时，相关问答可复制到新对话中。

### 2.2.0 如何操作当前网页

1. **浏览器授权。** Piko Chat 会向 Chrome 申请 `http://*/*` 和 `https://*/*` 两项必需的网站访问权限。这些权限允许扩展在 Chrome 授权的 HTTP 和 HTTPS 网站上读取和更改数据。你可以在 Chrome 的扩展程序设置中限制网站访问权限。浏览器内置页面、Chrome 应用商店和已限制访问的网站无法执行网页任务。
2. **本机标签页信息。** 侧栏在本机检查当前标签页、网址、标题、标签页切换和页面跳转，以显示当前站点并确保任务在指定标签页上执行。扩展不会持续扫描网页内容、扫描后台标签页或收集浏览历史。
3. **自动发送网页信息。** 如果模型判断需要网页，扩展会通过 `scripting` 在本机读取当前标签页的主文档，随后自动将站点域名、标题、可见文字、滚动位置和可用控件信息发送给 Piko。控件信息可包括标签、链接目标域名和下拉选项。本轮后续请求还可能包含更新后的页面内容、先前的网页摘录和操作结果。发送这些信息前不会再次询问。扩展在本机核对完整网址和字段状态。请求不会将原始 HTML、网址路径、查询参数或输入框已有值作为单独的网页字段发送。可见文字、标题和标签仍可能包含私人信息。
4. **自动操作。** 扩展可自动滚动、点击链接和按钮、填写普通字段、选择下拉选项以及提交站内搜索，无需逐步确认。网站可以收到填写的文字和操作，这些操作可能覆盖原文、触发请求或改变网站状态。扩展会过滤敏感控件和操作，但过滤可能有遗漏，网页的实际反应也可能超出预期。请避开保密页面、密码、验证码和付款操作。
5. **停止任务。** 你可以暂停或停止进行中的网页任务。切换标签页也会停止网页任务。停止无法撤销已执行的操作或收回已发送的数据。关闭会话记忆或使用临时对话会改变对话记录的使用方式，网页信息仍会按上述流程发送。

### 如果你仍在使用 2.1.1 版

2.1.1 版使用 Chrome 的 `activeTab` 临时访问权限。点击工具栏图标时，Chrome 可临时授权扩展访问当前标签页。模型请求使用网页时，扩展会先显示本机预览。**在 2.1.1 版中，只有点击确认预览后，扩展才会发送扫描到的网页内容并开始自动操作。** 展示预览时，首次请求已将消息、附带的文字摘录和启用的会话记忆发送给 Piko。取消预览无法撤回首次请求。确认后，同一任务的后续步骤可自动发送更新并继续操作。

### 数据接收方

扩展通过 HTTPS 直连 `https://pikoapi.com/v1`，在请求的授权头中发送你的 API 密钥。获取模型列表时请求 `/models`，不附带对话或网页内容。模型请求使用 `/chat/completions`。Piko 会收到连接所需的网络信息，包括 IP 地址，并可能将请求内容转交给所选模型的服务商。有关服务器端处理、日志、保留和删除规则，请咨询 Piko。清除本机记录无法删除已经发送给 Piko、模型服务商或网站的数据。

扩展中的 Piko 官网链接可以带有标明来源为 Piko Chat 的推广参数。扩展不设独立中转服务器，不集成广告代码或第三方行为分析工具，不出售用户数据，也不会将数据用于定向广告、信用评分或贷款决策。

### 本机存储和删除

- **密钥和设置。** 密钥保存在 Chrome 扩展会话存储中。可在「设置」里选择「清除密钥」或完全退出 Chrome 来清除本机密钥。如需撤销密钥，请前往 [Piko 密钥管理](https://pikoapi.com/keys)。语言、主题、模型列表和偏好保存在扩展本机存储中。
- **历史记录。** 扩展默认在本机 IndexedDB 中保存消息、回答、表格、备注、模型 ID、时间、任务状态和操作摘要。摘要可包括站点域名、控件标签、操作类型和结果。多模型对比还可能保存摘录来源站点和标题。历史记录不会单独保存网页快照、摘录正文或自动填写的值，但消息、回答和表格可能包含这些内容。
- **删除记录。** 在「历史记录」中删除对话。对比记录和旧版对话可在「以往对话」中删除。删除会移除本机对话内容和索引。新版对话的随机 ID 会保留删除标记，防止旧窗口重新写回。已另存到其他对话的副本需分别删除。
- **临时对话。** 普通对话和多模型对比分别设置。开始前启用「临时对话」可以避免将本次对话写入历史，请求仍会发送给 Piko。在新标签页打开对比时，对话、草稿和附件可能通过 Chrome 会话存储临时传递。已复制到剪贴板的文字和已下载的 Markdown 或 CSV 文件需另外管理。

有关扩展的一般问题，欢迎通过 [GitHub Issues](https://github.com/a307012821/piko/issues) 反馈。该渠道公开可见，请勿发布密钥、私人对话或个人信息。有关账号、账单或服务器端数据的请求，请联系 [Piko](https://pikoapi.com/)。

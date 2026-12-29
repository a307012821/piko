<p align="center">
  <strong>简体中文</strong> &nbsp;·&nbsp; <a href="./i18n/README.en.md">English</a> &nbsp;·&nbsp; <a href="./i18n/README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./i18n/README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./i18n/README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./i18n/README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./i18n/README.vi.md">Tiếng Việt</a>
</p>

[![Piko 大模型 API · 点击进入官网](./piko.svg)](https://pikoapi.com/)

<h1 align="center">Piko 大模型 API</h1>

<p align="center">
  <strong>用同一个 API 地址，为应用接入文本、图像和视频模型。</strong><br>
  也可以把 Piko 接到 Codex CLI、Claude Code 或 OpenCode，继续用熟悉的工具写代码。
</p>

<p align="center">
  <strong><a href="https://pikoapi.com/">访问 Piko 官网 ↗</a></strong>　·　
  <a href="https://pikoapi.com/pricing">模型与价格</a>　·　
  <a href="https://pikoapi.com/about">开发文档</a>　·　
  <a href="https://pikoapi.com/dashboard">进入控制台</a>
</p>

在 [Piko 模型广场](https://pikoapi.com/pricing)，你可以按任务和接口筛选模型，比较价格，再复制对应的调用示例。开发、测试和线上应用可以使用不同的令牌，分别设置额度和有效期，在[控制台](https://pikoapi.com/dashboard)核对每次调用。

## 用 Piko 做一个新品上架页

假设一家咖啡店要推出「橙香冷萃」。店主给了你一张产品照和几句卖点，你要在上架页上放一段介绍、一张横幅和一支 5 秒短片。用 Piko 可以按需分别生成这三份素材。

| 任务 | 可以这样提要求 | 模型示例与接口 |
| --- | --- | --- |
| **写首屏文案** | 「橙皮冷萃，不额外加糖。写三个 12 字以内的标题，每个突出一种口感。」 | `gpt-6.2-sol-02`<br>[文本对话 →](https://pikoapi.com/about#chat) |
| **把产品照改成横幅** | 「保留杯身和标签，把背景换成清晨的木桌。杯子靠右，左侧留白放标题。」 | `gpt-image-2.6-sunburst-02`<br>[图片生成与编辑 →](https://pikoapi.com/about#images) |
| **做一支 5 秒短片** | 「镜头沿杯壁缓慢上移，水珠滑落，橙皮在冰块之间轻轻旋转，最后定格在杯口。」 | `bd-seedance2.5`<br>[视频生成与下载 →](https://pikoapi.com/about#videos) |

如果只想换一句标题，重新请求文本模型就够了。视频生成耗时较长，可以先把文案和图片展示出来，等视频任务完成后再更新页面。

**[打开模型广场，比较可选模型和价格 →](https://pikoapi.com/pricing)**　·　[查看平台热门模型](https://pikoapi.com/rankings)

## 让编程助手帮你接入图片和视频

已经在用 AI 写代码？可以保留当前的对话模型，把生成图片或视频的工作交给 Piko。以图片编辑为例，在[模型广场](https://pikoapi.com/pricing)搜索 `gpt-image`，打开 **详情 → API → 复制给 AI**。这份说明包含对应模型的调用方式、参数和示例。

[![操作演示：搜索图片模型，打开详情，选择 API，复制调用说明给 AI](./model-guide.gif)](https://pikoapi.com/pricing)

把复制的说明粘贴到编程助手里，再补上具体任务。下面这段可以直接用。

> 给新品上架页加一个「生成横幅」按钮。用户上传产品照后，由后端调用图片编辑接口。保留杯身和标签，在画面左侧留出放标题的空间。只生成一张预览，先告诉我需要哪些参数、预计费用和你会改动的文件，等我确认后再发请求。

[查看 Agent 调用指南](https://pikoapi.com/about#agent-tasks)　·　[了解各类任务怎样计费](https://pikoapi.com/about#billing)

## 在编程工具里使用 Piko

如果想让编程助手本身也使用 Piko 提供的模型，先[创建专用令牌](https://pikoapi.com/about#keys)，再按工具选择地址和协议。**注意地址末尾的 `/v1`**，部分客户端会自动补上它。

| 工具 | 服务地址 | 请求协议 | 配置说明 |
| --- | --- | --- | --- |
| Codex CLI | `https://pikoapi.com/v1` | Responses | [配置 Codex](https://pikoapi.com/about#codex) |
| Claude Code | `https://pikoapi.com` | Anthropic Messages | [配置 Claude Code](https://pikoapi.com/about#claude-code) |
| OpenCode | `https://pikoapi.com/v1` | Chat Completions | [配置 OpenCode](https://pikoapi.com/about#opencode) |

### 用 CC Switch 切换供应商

以 Codex CLI 为例，建议先记下当前供应商，方便随时切回。

1. 打开 CC Switch，选 **Codex → 直连 → 添加供应商 → 全部 → 自定义配置**。
2. 名称填 `Piko Codex`，地址填 `https://pikoapi.com/v1`，关闭「完整 URL」。API Key 栏只粘贴令牌原文。
3. 选 **Responses（原生）**，从当前令牌的可用列表中选一个支持 Responses 的文本模型，保留完整的模型 ID。
4. 保存并切换到 Piko，确认显示「使用中」。重新打开终端，启动新的 Codex 会话，发送「只回复 OK，不调用工具」。
5. 在[用量概览](https://pikoapi.com/dashboard)核对请求时间和模型，确认这次对话走的是 Piko。测试请求可能计费。

[查看 CC Switch 完整步骤与切回方法 →](https://pikoapi.com/about#cc-switch)

## 在应用里发出第一条请求

下面用 Python 和 OpenAI SDK 给橙香冷萃写标题。已有使用 Chat Completions 的项目可以对照示例，检查客户端的 `base_url`、令牌和模型 ID。

<details>
<summary><strong>展开 Python 示例，先查模型，再按提示选择是否生成文案</strong></summary>

先在[密钥管理](https://pikoapi.com/keys)创建令牌，运行 `python -m pip install openai` 安装 SDK。示例优先读取本地环境变量 `PIKO_API_KEY`，未设置时会在终端提示你输入令牌，输入内容会隐藏。请勿把真实令牌写进代码、网页前端或聊天记录。

```python
import os
from getpass import getpass
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("PIKO_API_KEY") or getpass("Piko API Key: "),
    base_url="https://pikoapi.com/v1",
    max_retries=0,
)

# 先查询令牌权限，这一步不会生成内容
available = {item.id for item in client.models.list().data}
print("可用模型", sorted(available))
model = "gpt-6.2-sol-02"
if model not in available:
    raise SystemExit("请把 model 换成令牌可用且支持 Chat Completions 的文本模型 ID")

if input("生成文案会消耗额度，继续吗？[y/N] ").strip().lower() != "y":
    raise SystemExit

reply = client.chat.completions.create(
    model=model,
    messages=[{
        "role": "user",
        "content": "为橙香冷萃写三个 12 字以内的标题。卖点是橙皮冷萃、不额外加糖。",
    }],
    max_completion_tokens=128,
    stream=False,
)
print(reply.choices[0].message.content)
```

只想验证令牌时，在确认提示处按回车即可退出。

</details>

<details>
<summary><strong>展开接口速查表，查看请求路径和返回内容</strong></summary>

以下路径均从 `https://pikoapi.com` 开始。已经配置 `/v1` 的客户端无需重复添加。

| 用途 | 方法与路径 | 如何处理结果 |
| --- | --- | --- |
| 可用模型 | `GET /v1/models` | 读取 `data` 中的完整模型 ID |
| 文本对话 | `POST /v1/chat/completions` | 非流式回复取 `choices[0].message.content` |
| Responses | `POST /v1/responses` | 从 `output` 中读取消息文本 |
| Messages | `POST /v1/messages` | 从 `content` 中读取文本块 |
| 图片生成 | `POST /v1/images/generations` | 根据模型支持的格式保存图片 |
| 图片编辑 | `POST /v1/images/edits` | 提交参考图和编辑指令 |
| 视频生成 | `POST /v1/videos` | 保存返回的任务 ID |
| 查询视频 | `GET /v1/videos/{id}` | 等待状态变为 `completed` |
| 下载视频 | `GET /v1/videos/{id}/content` | 将响应保存为视频文件 |

各模型支持的协议和参数不同。打开[模型广场](https://pikoapi.com/pricing)，进入模型详情的 **API** 标签即可查看具体要求。

</details>

不用 Python？文档中也有 [PowerShell 和 Bash 查询命令](https://pikoapi.com/about#models)及[文本调用示例](https://pikoapi.com/about#chat)。

## 用量和费用怎么看？

- **文本**按输入、输出等项目分别计算。比较长文摘要和短句生成的成本时，要分别看输入价和输出价。
- **图片**看成功生成的张数。调试提示词时，先生成一张预览，确认构图后再批量生成。
- **视频**可能按条、按秒或按 Token 计费。比较同一支 5 秒短片的成本时，先选好分辨率，再看参考视频是否计入时长。

模型、价格和可用权限会变化。上面的型号和演示画面仅作示例，使用前请核对[模型广场](https://pikoapi.com/pricing)里的当前分组价格和令牌权限。

<details>
<summary><strong>为什么模型广场能看到，令牌却调不到？</strong></summary>

模型广场展示平台提供的模型。令牌可用范围还取决于分组和模型限制。先[查询可用模型](https://pikoapi.com/about#models)，再核对模型 ID 的大小写、版本后缀和接口协议。

</details>

<details>
<summary><strong>请求成功了，为什么控制台里没有对应记录？</strong></summary>

检查客户端当前启用的供应商和服务地址。使用 CC Switch 时，关闭旧会话并重新启动工具，检查本地环境变量是否覆盖了新配置。再到[用量概览](https://pikoapi.com/dashboard)按时间和模型核对。

</details>

<details>
<summary><strong>视频还没生成完，需要重新提交吗？</strong></summary>

如果已经收到任务 ID，请保留它，间隔 5 至 10 秒查询一次状态。重复提交可能创建新的计费任务。任务完成后，使用同一枚令牌[下载成片](https://pikoapi.com/about#videos)。

</details>

---

<p align="center">
  <strong><a href="https://pikoapi.com/">前往 Piko 官网 →</a></strong>　·　
  <a href="https://pikoapi.com/pricing">选择模型</a>　·　
  <a href="https://pikoapi.com/about#quickstart">接入速查</a>　·　
  <a href="https://pikoapi.com/about#faq">常见问题</a>
</p>

<p align="center">
  <strong>简体中文</strong> &nbsp;·&nbsp; <a href="./i18n/README.en.md">English</a> &nbsp;·&nbsp; <a href="./i18n/README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./i18n/README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./i18n/README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./i18n/README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./i18n/README.vi.md">Tiếng Việt</a>
</p>

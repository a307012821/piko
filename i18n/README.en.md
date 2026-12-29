<p align="center">
  <a href="../README.md">简体中文</a> &nbsp;·&nbsp; <strong>English</strong> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.vi.md">Tiếng Việt</a>
</p>

[![Visit the Piko API website](../piko.svg)](https://pikoapi.com/?lang=en)

<h1 align="center">Piko API</h1>

<p align="center">
  <strong>Use one API base URL to add text, image, and video models to your app.</strong><br>
  You can also connect Piko to Codex CLI, Claude Code, or OpenCode and keep coding with the tools you know.
</p>

<p align="center">
  <strong><a href="https://pikoapi.com/?lang=en">Visit Piko ↗</a></strong> ·
  <a href="https://pikoapi.com/pricing?lang=en">Models &amp; pricing</a> ·
  <a href="https://pikoapi.com/about">Developer docs (Chinese)</a> ·
  <a href="https://pikoapi.com/dashboard">Dashboard</a>
</p>

In the [Piko model catalog](https://pikoapi.com/pricing?lang=en), you can filter models by task and endpoint, compare prices, and copy a sample request. Create separate API keys for development, testing, and production. Give each key its own spending limit and expiration date, then review individual requests in the [dashboard](https://pikoapi.com/dashboard).

## Build a product launch page with Piko

A coffee shop is launching an orange cold brew. The owner sends you one product photo and a few selling points. For the launch page, you need a headline, a banner, and a five-second video. You can generate each asset independently.

| Task | Sample prompt | Example model and guide |
| --- | --- | --- |
| **Write a headline** | “Our cold brew is steeped with orange peel and has no added sugar. Write three headlines of up to six words each. Highlight a different tasting note in each one.” | `gpt-6.2-sol-02`<br>[Text chat →](https://pikoapi.com/about#chat) |
| **Turn the photo into a banner** | “Keep the cup and label intact. Place the cup on the right side of a wooden table in soft morning light. Leave room for a headline on the left.” | `gpt-image-2.6-sunburst-02`<br>[Image generation and editing →](https://pikoapi.com/about#images) |
| **Make a five-second clip** | “Track slowly up the side of the cup as beads of water slide down. Orange peel turns gently between ice cubes. Hold the final shot on the rim.” | `bd-seedance2.5`<br>[Video generation and download →](https://pikoapi.com/about#videos) |

Need a different headline? Call just the text model again. Video takes longer, so you can publish the copy and banner first and add the clip when the video job finishes.

**[Compare models and prices →](https://pikoapi.com/pricing?lang=en)** · [See popular models](https://pikoapi.com/rankings)

## Have your coding assistant add image and video features

Your coding assistant can keep using its current chat model while Piko handles image and video generation. To try image editing, search for `gpt-image` in the [model catalog](https://pikoapi.com/pricing?lang=en), then choose **Details → API → Copy to AI**. This copies the model’s API instructions, parameters, and request examples.

[![Find an image model, open its details, select API, and copy the instructions for your assistant](./model-guide.en.gif)](https://pikoapi.com/pricing?lang=en)

Paste those instructions into your coding assistant and describe the task. Try this prompt.

> Add a “Generate banner” button to the launch page. When a user uploads a product photo, call the image editing API from the backend. Preserve the cup and label, and leave space on the left for a headline. Generate just one preview. Before sending the request, tell me which parameters you need, how much you expect it to cost, and which files you plan to change. Wait for my approval.

[Agent integration guide](https://pikoapi.com/about#agent-tasks) · [How billing works by task](https://pikoapi.com/about#billing)

## Use Piko in your coding tools

To run your coding assistant on a model available through Piko, [create a dedicated API key](https://pikoapi.com/about#keys) and pick the base URL and protocol for your tool. **Check the trailing `/v1`**. Some clients append it automatically.

| Tool | Base URL | Protocol | Setup guide |
| --- | --- | --- | --- |
| Codex CLI | `https://pikoapi.com/v1` | Responses | [Set up Codex](https://pikoapi.com/about#codex) |
| Claude Code | `https://pikoapi.com` | Anthropic Messages | [Set up Claude Code](https://pikoapi.com/about#claude-code) |
| OpenCode | `https://pikoapi.com/v1` | Chat Completions | [Set up OpenCode](https://pikoapi.com/about#opencode) |

### Switch providers with CC Switch

This example uses Codex CLI. Make a note of your current provider so you can switch back later.

1. Open CC Switch and select **Codex → Direct → Add Provider → All → Custom Configuration**.
2. Enter `Piko Codex` as the name and `https://pikoapi.com/v1` as the API URL. Turn off **Full URL**. Paste only the key itself into the **API Key** field.
3. Choose **Responses (native)**. From the models available to your key, select a text model that supports Responses. Use its full model ID.
4. Save the provider and switch to Piko. Check that it shows **In use**. Open a new terminal, start a fresh Codex session, and send “Reply with OK only. Do not call any tools.”
5. Match the request time and model in the [usage dashboard](https://pikoapi.com/dashboard) to confirm that the request went through Piko. Test requests may incur charges.

[Full CC Switch setup and how to switch back →](https://pikoapi.com/about#cc-switch)

## Send your first request from an app

Use Python and the OpenAI SDK to write headlines for the orange cold brew. If your app already uses Chat Completions, compare your client’s `base_url`, API key, and model ID with the example.

<details>
<summary><strong>Python example — list available models, then choose whether to generate copy</strong></summary>

Create a key under [API keys](https://pikoapi.com/keys) and install the SDK with `python -m pip install openai`. The example reads the local `PIKO_API_KEY` environment variable. If it’s unset, the terminal prompts for your key and hides the input. Keep real keys out of source code, frontend code, and chat history.

```python
import os
from getpass import getpass
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("PIKO_API_KEY") or getpass("Piko API key: "),
    base_url="https://pikoapi.com/v1",
    max_retries=0,
)

# Check model access without generating content.
available = {item.id for item in client.models.list().data}
print("Available models", sorted(available))
model = "gpt-6.2-sol-02"
if model not in available:
    raise SystemExit("Set model to the ID of a text model your key can access that supports Chat Completions.")

if input("Generating copy uses credits. Continue? [y/N] ").strip().lower() != "y":
    raise SystemExit

reply = client.chat.completions.create(
    model=model,
    messages=[{
        "role": "user",
        "content": "Write three headlines of up to six words each for orange cold brew steeped with orange peel, with no added sugar.",
    }],
    max_completion_tokens=128,
    stream=False,
)
print(reply.choices[0].message.content)
```

To check your key without generating copy, press Enter at the confirmation prompt.

</details>

<details>
<summary><strong>API quick reference — request paths and responses</strong></summary>

All paths start at `https://pikoapi.com`. If your client’s base URL already includes `/v1`, add only the part that follows it.

| Task | Method and path | What to do |
| --- | --- | --- |
| List models | `GET /v1/models` | Read the full model IDs in `data`. |
| Text chat | `POST /v1/chat/completions` | For a non-streaming reply, read `choices[0].message.content`. |
| Responses | `POST /v1/responses` | Read the message text in `output`. |
| Messages | `POST /v1/messages` | Read the text blocks in `content`. |
| Generate an image | `POST /v1/images/generations` | Save the image in a format the model supports. |
| Edit an image | `POST /v1/images/edits` | Submit a reference image and editing instructions. |
| Generate a video | `POST /v1/videos` | Save the job ID from the response. |
| Check video status | `GET /v1/videos/{id}` | Wait until the status is `completed`. |
| Download a video | `GET /v1/videos/{id}/content` | Save the response as a video file. |

Protocols and parameters vary by model. Open a model in the [catalog](https://pikoapi.com/pricing?lang=en) and check the **API** tab for its requirements.

</details>

Prefer the command line? The docs include [model lookup commands for PowerShell and Bash](https://pikoapi.com/about#models) and [text chat examples](https://pikoapi.com/about#chat).

## How to estimate usage and cost

- **Text** models usually have separate rates for input and output. Check both when comparing the cost of summarizing long documents and generating short headlines.
- **Images** are billed by the number of images generated successfully. Start with one preview to check the composition before generating a batch.
- **Video** may be billed by clip, second, or token. When comparing prices for a five-second clip, choose a resolution and check whether the duration of any reference video counts toward the bill.

Models, prices, and access can change. The model IDs and walkthrough above are examples. Check your group’s current rates in the [model catalog](https://pikoapi.com/pricing?lang=en) and confirm which models your API key can access.

<details>
<summary><strong>Why can I see a model in the catalog but can’t use it with my key?</strong></summary>

The catalog shows models available on the platform. Your group and any model restrictions on your key determine which ones you can call. [List your available models](https://pikoapi.com/about#models), then check the exact capitalization, version suffix, and protocol.

</details>

<details>
<summary><strong>My request succeeded. Why is it missing from the dashboard?</strong></summary>

Check your client’s active provider and base URL. If you use CC Switch, close the old session and restart your tool. Look for local environment variables that may override the new settings. Then match the time and model in the [usage dashboard](https://pikoapi.com/dashboard).

</details>

<details>
<summary><strong>My video is still processing. Should I submit another request?</strong></summary>

If you have a job ID, keep it and check the status every 5 to 10 seconds. Resubmitting can create another billable job. Once the job is complete, use the same API key to [download the video](https://pikoapi.com/about#videos).

</details>

---

<p align="center">
  <strong><a href="https://pikoapi.com/?lang=en">Visit Piko →</a></strong> ·
  <a href="https://pikoapi.com/pricing?lang=en">Choose a model</a> ·
  <a href="https://pikoapi.com/about#quickstart">Quickstart</a> ·
  <a href="https://pikoapi.com/about#faq">FAQ</a>
</p>

<p align="center">
  <a href="../README.md">简体中文</a> &nbsp;·&nbsp; <strong>English</strong> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.vi.md">Tiếng Việt</a>
</p>

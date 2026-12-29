<p align="center">
  <a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.en.md">English</a> &nbsp;·&nbsp; <strong>繁體中文</strong> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.vi.md">Tiếng Việt</a>
</p>

[![Piko 生成式 AI API · 前往官網](../piko.svg)](https://pikoapi.com/?lang=zh-TW)

<h1 align="center">Piko 生成式 AI API</h1>

<p align="center">
  <strong>用同一個 API 網址，讓應用程式串接文字、圖片和影片生成模型。</strong><br>
  也可以將 Piko 串接到 Codex CLI、Claude Code 或 OpenCode，繼續用熟悉的工具寫程式。
</p>

<p align="center">
  <strong><a href="https://pikoapi.com/?lang=zh-TW">前往 Piko 官網 ↗</a></strong>　·　
  <a href="https://pikoapi.com/pricing?lang=zh-TW">模型與價格</a>　·　
  <a href="https://pikoapi.com/about">開發文件（簡中）</a>　·　
  <a href="https://pikoapi.com/dashboard">進入控制台</a>
</p>

在 [Piko 模型廣場](https://pikoapi.com/pricing?lang=zh-TW)，你可以依任務和 API 類型篩選模型、比較價格，再複製對應的呼叫範例。開發、測試和正式環境可以各用一組 API 金鑰，分別設定額度和有效期限，並在[控制台](https://pikoapi.com/dashboard)核對每一筆請求。

## 用 Piko 製作新品上架頁面

假設一家咖啡店準備推出「香橙冷萃咖啡」。店主給了你一張商品照和幾句產品特色，你需要在商品頁放上一段介紹、一張橫幅和一支 5 秒短片。用 Piko 就可以依需求分別製作這三份素材。

| 任務 | 提示詞範例 | 模型範例與 API |
| --- | --- | --- |
| **撰寫頁首文案** | 「這款冷萃咖啡加入了柳橙皮，沒有額外加糖。請寫三個 12 字以內的標題，各自強調一種風味。」 | `gpt-6.2-sol-02`<br>[文字對話 →](https://pikoapi.com/about#chat) |
| **將商品照改成橫幅** | 「保留杯身和標籤，把背景換成灑滿晨光的木桌。杯子靠右，左側留白放標題。」 | `gpt-image-2.6-sunburst-02`<br>[生成與編輯圖片 →](https://pikoapi.com/about#images) |
| **製作 5 秒短片** | 「鏡頭沿著杯壁緩緩往上移，水珠滑落，柳橙皮在冰塊之間輕輕旋轉，最後定格在杯口。」 | `bd-seedance2.5`<br>[生成與下載影片 →](https://pikoapi.com/about#videos) |

如果只想換個標題，重新呼叫文字模型就好。生成影片需要較長的時間，可以先把文案和圖片放上網頁，等影片完成後再更新頁面。

**[到模型廣場比較模型和價格 →](https://pikoapi.com/pricing?lang=zh-TW)**　·　[查看熱門模型排行榜](https://pikoapi.com/rankings)

## 請 AI 程式設計助理幫你串接圖片與影片功能

已經在用 AI 寫程式了嗎？你可以繼續使用目前的對話模型，把生成圖片和影片的工作交給 Piko。以編輯圖片為例，在[模型廣場](https://pikoapi.com/pricing?lang=zh-TW)搜尋 `gpt-image`，依序選擇 **詳情 → API → 複製給 AI**，就能一次複製該模型的呼叫方式、參數和範例。

[![操作示範。搜尋圖片模型、開啟詳情、選擇 API，再將呼叫說明複製給 AI](./model-guide.zh-TW.gif)](https://pikoapi.com/pricing?lang=zh-TW)

將複製的說明貼到 AI 助理的對話框，再補上具體任務。你可以直接使用下面這段提示詞。

> 在新品上架頁面加一個「生成橫幅」按鈕。使用者上傳商品照後，請從後端呼叫圖片編輯 API。保留杯身和標籤，在畫面左側留出放標題的空間。只生成一張預覽圖。請先告訴我需要哪些參數、預估費用，以及你打算修改哪些檔案，等我確認後再送出請求。

[查看 AI 代理程式串接指南](https://pikoapi.com/about#agent-tasks)　·　[瞭解各類任務的計費方式](https://pikoapi.com/about#billing)

## 在開發工具裡使用 Piko

如果也想讓 AI 助理使用 Piko 提供的模型，請先[建立專用 API 金鑰](https://pikoapi.com/about#keys)，再依工具選擇網址和通訊協定。**請留意網址結尾的 `/v1`**，部分用戶端會自動加上這段路徑。

| 工具 | 服務網址 | 通訊協定 | 設定說明 |
| --- | --- | --- | --- |
| Codex CLI | `https://pikoapi.com/v1` | Responses | [設定 Codex](https://pikoapi.com/about#codex) |
| Claude Code | `https://pikoapi.com` | Anthropic Messages | [設定 Claude Code](https://pikoapi.com/about#claude-code) |
| OpenCode | `https://pikoapi.com/v1` | Chat Completions | [設定 OpenCode](https://pikoapi.com/about#opencode) |

### 用 CC Switch 切換供應商

以下以 Codex CLI 為例。建議先記下目前使用的供應商，方便之後切換回來。

1. 開啟 CC Switch，依序選擇 **Codex → 直連 → 新增供應商 → 全部 → 自訂設定**。
2. 名稱填入 `Piko Codex`，網址填入 `https://pikoapi.com/v1`，關閉「完整 URL」。API Key 欄位只需貼上金鑰本身。
3. 選擇 **Responses（原生）**，從這組金鑰可用的模型清單中，選一個支援 Responses 的文字模型，並填入完整的模型 ID。
4. 儲存設定並切換到 Piko，確認畫面顯示「使用中」。重新開啟終端機，啟動新的 Codex 對話，送出「只回覆 OK，不要呼叫工具」。
5. 到[用量總覽](https://pikoapi.com/dashboard)核對請求時間和模型，確認這次對話是透過 Piko 進行。測試請求也可能產生費用。

[查看 CC Switch 完整步驟與切回原供應商的方法 →](https://pikoapi.com/about#cc-switch)

## 從應用程式送出第一筆請求

以下示範如何用 Python 和 OpenAI SDK 為香橙冷萃咖啡撰寫標題。如果你的專案已經在使用 Chat Completions，可以對照範例，檢查用戶端的 `base_url`、API 金鑰和模型 ID。

<details>
<summary><strong>展開 Python 範例，先查詢可用模型，再依提示選擇是否生成文案</strong></summary>

先到[金鑰管理](https://pikoapi.com/keys)建立 API 金鑰，再執行 `python -m pip install openai` 安裝 SDK。範例會優先讀取本機環境變數 `PIKO_API_KEY`。如果尚未設定，終端機會提示你輸入金鑰，輸入的內容不會顯示在畫面上。請勿將實際使用的金鑰寫進程式碼、網頁前端或對話紀錄。

```python
import os
from getpass import getpass
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("PIKO_API_KEY") or getpass("請輸入 Piko API 金鑰 > "),
    base_url="https://pikoapi.com/v1",
    max_retries=0,
)

# 先查詢這組金鑰可用的模型，這一步不會生成內容
available = {item.id for item in client.models.list().data}
print("可用模型", sorted(available))
model = "gpt-6.2-sol-02"
if model not in available:
    raise SystemExit("請將 model 改為這組金鑰可用且支援 Chat Completions 的文字模型 ID")

if input("生成文案會消耗額度，要繼續嗎？[y/N] ").strip().lower() != "y":
    raise SystemExit

reply = client.chat.completions.create(
    model=model,
    messages=[{
        "role": "user",
        "content": "請為香橙冷萃咖啡寫三個 12 字以內的標題。特色是加入柳橙皮冷萃，沒有額外加糖。",
    }],
    max_completion_tokens=128,
    stream=False,
)
print(reply.choices[0].message.content)
```

如果只想驗證金鑰，在確認提示出現時直接按 Enter 即可結束程式。

</details>

<details>
<summary><strong>展開 API 速查表，查看請求路徑和回傳內容</strong></summary>

以下路徑都以 `https://pikoapi.com` 為基礎網址。若用戶端的網址已包含 `/v1`，就不必再加一次。

| 用途 | 方法與路徑 | 處理方式 |
| --- | --- | --- |
| 可用模型 | `GET /v1/models` | 從 `data` 讀取完整的模型 ID |
| 文字對話 | `POST /v1/chat/completions` | 非串流回覆可讀取 `choices[0].message.content` |
| Responses | `POST /v1/responses` | 從 `output` 讀取訊息文字 |
| Messages | `POST /v1/messages` | 從 `content` 讀取文字區塊 |
| 生成圖片 | `POST /v1/images/generations` | 依模型支援的格式儲存圖片 |
| 編輯圖片 | `POST /v1/images/edits` | 上傳參考圖並送出編輯指令 |
| 生成影片 | `POST /v1/videos` | 儲存回傳的任務 ID |
| 查詢影片進度 | `GET /v1/videos/{id}` | 等待狀態變為 `completed` |
| 下載影片 | `GET /v1/videos/{id}/content` | 將回應內容儲存為影片檔 |

各模型支援的通訊協定和參數不同。開啟[模型廣場](https://pikoapi.com/pricing?lang=zh-TW)，在模型詳情的 **API** 分頁就能查看具體要求。

</details>

不用 Python 嗎？開發文件也提供 [PowerShell 和 Bash 查詢指令](https://pikoapi.com/about#models)及[文字對話範例](https://pikoapi.com/about#chat)。

## 如何查看用量和費用？

- **文字**依輸入、輸出等項目分別計費。比較長文摘要和短句生成的成本時，記得分別查看輸入和輸出的單價。
- **圖片**依成功生成的張數計費。調整提示詞時，建議先生成一張預覽圖，確認構圖後再批次生成。
- **影片**可能依支數、秒數或 Token 數計費。比較同一支 5 秒短片的費用時，先選好解析度，再確認是否會把參考影片的長度也算進去。

模型、價格和使用權限都可能調整。上面的型號和操作畫面僅供示範，使用前請核對[模型廣場](https://pikoapi.com/pricing?lang=zh-TW)中目前群組適用的價格與金鑰權限。

<details>
<summary><strong>為什麼模型廣場看得到，卻無法用我的 API 金鑰呼叫？</strong></summary>

模型廣場列出平台提供的模型。金鑰實際可用的範圍還會受到群組和模型限制影響。請先[查詢可用模型](https://pikoapi.com/about#models)，再核對模型 ID 的大小寫、版本尾碼和通訊協定。

</details>

<details>
<summary><strong>請求成功了，為什麼控制台沒有對應的紀錄？</strong></summary>

請檢查用戶端目前啟用的供應商和服務網址。若使用 CC Switch，請先關閉舊對話並重新啟動工具，檢查本機的環境變數是否覆寫了新設定。接著到[用量總覽](https://pikoapi.com/dashboard)，依時間和模型核對紀錄。

</details>

<details>
<summary><strong>影片還沒生成完，需要重新送出請求嗎？</strong></summary>

若已收到任務 ID，請保留該 ID，每隔 5 到 10 秒查詢一次進度。重複送出請求可能會建立另一筆需要付費的任務。等任務完成後，使用同一組金鑰[下載成片](https://pikoapi.com/about#videos)。

</details>

---

<p align="center">
  <strong><a href="https://pikoapi.com/?lang=zh-TW">前往 Piko 官網 →</a></strong>　·　
  <a href="https://pikoapi.com/pricing?lang=zh-TW">選擇模型</a>　·　
  <a href="https://pikoapi.com/about#quickstart">串接速查</a>　·　
  <a href="https://pikoapi.com/about#faq">常見問題</a>
</p>

<p align="center">
  <a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.en.md">English</a> &nbsp;·&nbsp; <strong>繁體中文</strong> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.en.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <strong>日本語</strong> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.vi.md">Tiếng Việt</a>
</p>

[![Piko 生成 AI API 公式サイトへ](../piko.svg)](https://pikoapi.com/?lang=ja)

<h1 align="center">Piko 生成 AI API</h1>

<p align="center">
  <strong>共通のベース URL で、テキスト・画像・動画の生成モデルをアプリに組み込めます。</strong><br>
  Codex CLI、Claude Code、OpenCode にも接続できるので、使い慣れたツールで開発を続けられます。
</p>

<p align="center">
  <strong><a href="https://pikoapi.com/?lang=ja">Piko 公式サイト ↗</a></strong>　·　
  <a href="https://pikoapi.com/pricing?lang=ja">モデルと料金</a>　·　
  <a href="https://pikoapi.com/about">開発ドキュメント（中国語）</a>　·　
  <a href="https://pikoapi.com/dashboard">ダッシュボード</a>
</p>

[Piko のモデル一覧](https://pikoapi.com/pricing?lang=ja)では、用途や API でモデルを絞り込み、料金を比較し、リクエスト例をコピーできます。開発・テスト・本番環境で API キーを使い分ければ、キーごとに利用上限と有効期限を設定でき、[ダッシュボード](https://pikoapi.com/dashboard)で個々のリクエストを確認できます。

## Piko で新商品の紹介ページを作る

カフェの新メニュー「オレンジ香る水出しコーヒー」を紹介するページを作るとします。手元にあるのは、店主から届いた商品写真 1 枚と、商品の特徴をまとめたメモ。Piko なら、紹介文、バナー、5 秒の動画をそれぞれ必要なタイミングで生成できます。

| 作りたいもの | プロンプトの例 | モデル例と API |
| --- | --- | --- |
| **ページ冒頭の見出し** | 「オレンジピールと一緒に水出しした、砂糖不使用のコーヒーです。味わいの異なる特徴に焦点を当てて、各 15 文字以内で見出しを 3 案考えてください。」 | `gpt-6.2-sol-02`<br>[テキスト生成 →](https://pikoapi.com/about#chat) |
| **商品写真を使ったバナー** | 「グラスとラベルはそのままに、朝の光が差し込む木のテーブルに背景を変えてください。グラスは右に寄せ、左側には見出し用の余白を残してください。」 | `gpt-image-2.6-sunburst-02`<br>[画像の生成と編集 →](https://pikoapi.com/about#images) |
| **5 秒のショート動画** | 「グラスの側面をなぞるようにカメラがゆっくりと上がる。水滴が滑り落ち、氷の間でオレンジの皮がふわりと回る。最後はグラスの縁で画面を静止させる。」 | `bd-seedance2.5`<br>[動画の生成とダウンロード →](https://pikoapi.com/about#videos) |

見出しだけを差し替えるなら、テキストモデルをもう一度呼び出すだけです。動画の生成には時間がかかるので、先に文章と画像を公開し、動画が完成してからページを更新できます。

**[モデルと料金を比較する →](https://pikoapi.com/pricing?lang=ja)**　·　[人気モデルのランキングを見る](https://pikoapi.com/rankings)

## コーディングアシスタントに画像・動画生成の組み込みを依頼する

すでに AI を使って開発している場合は、今のチャットモデルを使いながら、画像や動画の生成を Piko に任せられます。たとえば画像編集なら、[モデル一覧](https://pikoapi.com/pricing?lang=ja)で `gpt-image` を検索し、**詳細 → API → AI 用にコピー** の順に選択します。モデルの呼び出し方、パラメーター、リクエスト例をまとめてコピーできます。

[![操作デモ。画像モデルを検索し、詳細の API タブから AI 向けの説明をコピー](./model-guide.ja.gif)](https://pikoapi.com/pricing?lang=ja)

コピーした説明をコーディングアシスタントに貼り付け、実装してほしいことを書き添えます。たとえば、次のように依頼できます。

> 新商品の紹介ページに「バナーを生成」ボタンを追加してください。ユーザーが商品写真をアップロードしたら、バックエンドから画像編集 API を呼び出します。グラスとラベルはそのまま残し、左側に見出し用の余白を確保してください。プレビューは 1 枚だけ生成します。まず必要なパラメーター、概算料金、変更予定のファイルを教えてください。リクエストは私が確認してから送信してください。

[エージェントから API を呼び出す方法](https://pikoapi.com/about#agent-tasks)　·　[タスク別の料金の仕組み](https://pikoapi.com/about#billing)

## 開発ツールで Piko を使う

コーディングアシスタント自体にも Piko のモデルを使うには、まず[専用の API キーを作成](https://pikoapi.com/about#keys)します。次に、ツールに合わせてベース URL とプロトコルを選びます。**URL 末尾の `/v1` にご注意ください。** クライアントによっては自動で追加されます。

| ツール | ベース URL | プロトコル | 設定手順 |
| --- | --- | --- | --- |
| Codex CLI | `https://pikoapi.com/v1` | Responses | [Codex の設定](https://pikoapi.com/about#codex) |
| Claude Code | `https://pikoapi.com` | Anthropic Messages | [Claude Code の設定](https://pikoapi.com/about#claude-code) |
| OpenCode | `https://pikoapi.com/v1` | Chat Completions | [OpenCode の設定](https://pikoapi.com/about#opencode) |

### CC Switch でプロバイダーを切り替える

ここでは Codex CLI を例に説明します。いつでも元に戻せるように、現在のプロバイダー名を控えておきましょう。

1. CC Switch を開き、**Codex → 直接接続 → プロバイダーを追加 → すべて → カスタム設定** の順に選択します。
2. 名前に `Piko Codex`、URL に `https://pikoapi.com/v1` を入力し、「完全な URL」をオフにします。API Key 欄にはキーの値だけを貼り付けます。
3. **Responses（ネイティブ）** を選択します。現在の API キーで使える一覧から Responses 対応のテキストモデルを選び、モデル ID を省略せずに指定します。
4. 設定を保存して Piko に切り替え、「使用中」と表示されることを確認します。ターミナルを開き直し、Codex の新しいセッションで「ツールを使わず、OK とだけ返信してください」と送信します。
5. [利用状況](https://pikoapi.com/dashboard)でリクエスト時刻とモデルを照合し、Piko 経由で応答が返ったことを確認します。テストでも料金が発生する場合があります。

[CC Switch の詳しい設定手順と元に戻す方法 →](https://pikoapi.com/about#cc-switch)

## アプリから最初のリクエストを送る

Python と OpenAI SDK を使って、オレンジ香る水出しコーヒーの見出しを作ってみましょう。すでに Chat Completions を使っている場合は、サンプルと照らし合わせてクライアントの `base_url`、API キー、モデル ID を確認してください。

<details>
<summary><strong>Python のサンプルを開く。利用可能なモデルを確認してから、見出しを生成するか選べます</strong></summary>

[API キー管理](https://pikoapi.com/keys)でキーを作成し、`python -m pip install openai` で SDK をインストールします。サンプルはまずローカルの環境変数 `PIKO_API_KEY` を参照します。未設定の場合はターミナルでキーの入力を求められ、入力した文字は表示されません。実際の API キーをソースコード、フロントエンド、チャットの履歴に残さないでください。

```python
import os
from getpass import getpass
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("PIKO_API_KEY") or getpass("Piko API キーを入力してください > "),
    base_url="https://pikoapi.com/v1",
    max_retries=0,
)

# API キーで利用できるモデルを確認します。この段階ではコンテンツを生成しません。
available = {item.id for item in client.models.list().data}
print("利用可能なモデル", sorted(available))
model = "gpt-6.2-sol-02"
if model not in available:
    raise SystemExit("model に、このキーで利用できる Chat Completions 対応のテキストモデル ID を指定してください")

if input("見出しを生成すると利用枠を消費します。続けますか？ [y/N] ").strip().lower() != "y":
    raise SystemExit

reply = client.chat.completions.create(
    model=model,
    messages=[{
        "role": "user",
        "content": "オレンジピールと一緒に水出しした砂糖不使用のコーヒーに、各 15 文字以内で見出しを 3 案考えてください。",
    }],
    max_completion_tokens=128,
    stream=False,
)
print(reply.choices[0].message.content)
```

API キーの確認だけで終える場合は、続行するか聞かれたら Enter キーを押してください。

</details>

<details>
<summary><strong>API 早見表を開く。リクエストのパスとレスポンスの扱い方</strong></summary>

以下のパスはすべて `https://pikoapi.com` を基準にしています。クライアントのベース URL に `/v1` が含まれている場合は重複させないでください。

| 用途 | メソッドとパス | 処理のポイント |
| --- | --- | --- |
| 利用可能なモデル | `GET /v1/models` | `data` から完全なモデル ID を取得 |
| テキスト生成 | `POST /v1/chat/completions` | 非ストリーミング時は `choices[0].message.content` を取得 |
| Responses | `POST /v1/responses` | `output` からメッセージ本文を取得 |
| Messages | `POST /v1/messages` | `content` からテキストブロックを取得 |
| 画像生成 | `POST /v1/images/generations` | モデルが対応する形式で画像を保存 |
| 画像編集 | `POST /v1/images/edits` | 参照画像と編集指示を送信 |
| 動画生成 | `POST /v1/videos` | 返されたタスク ID を保存 |
| 動画の進捗確認 | `GET /v1/videos/{id}` | ステータスが `completed` になるまで待機 |
| 動画のダウンロード | `GET /v1/videos/{id}/content` | レスポンスを動画ファイルとして保存 |

対応するプロトコルやパラメーターはモデルごとに異なります。[モデル一覧](https://pikoapi.com/pricing?lang=ja)で対象モデルの詳細を開き、**API** タブで要件を確認してください。

</details>

Python を使わない場合は、[PowerShell と Bash でモデルを確認するコマンド](https://pikoapi.com/about#models)や[テキスト生成のサンプル](https://pikoapi.com/about#chat)も利用できます。

## 利用量と料金の見方

- **テキスト**は入力と出力などが別々に計算されます。長文の要約と短文の生成にかかる費用を比較するときは、入力と出力の単価をそれぞれ確認しましょう。
- **画像**は生成に成功した枚数で計算します。プロンプトを調整する際は、まず 1 枚だけプレビューを作って構図を確認し、その後まとめて生成すると効率的です。
- **動画**はモデルにより、動画の本数、秒数、トークン数のいずれかで課金されます。同じ 5 秒の動画でも、解像度と参照動画の長さが料金にどう影響するかを確認しましょう。

モデル、料金、利用権限は変更されることがあります。掲載のモデル名やデモ画面は一例です。ご利用前に[モデル一覧](https://pikoapi.com/pricing?lang=ja)で現在のグループに適用される料金と API キーの権限をご確認ください。

<details>
<summary><strong>一覧にあるモデルを自分の API キーで呼び出せないのはなぜですか？</strong></summary>

モデル一覧には Piko が提供しているモデルが掲載されています。実際に呼び出せる範囲は、グループやモデルの利用制限によっても変わります。まず[利用できるモデルを確認](https://pikoapi.com/about#models)し、モデル ID の大文字・小文字、バージョンの接尾辞、プロトコルを照合してください。

</details>

<details>
<summary><strong>リクエストは成功したのに、ダッシュボードに記録がないのはなぜですか？</strong></summary>

クライアントで有効になっているプロバイダーとベース URL を確認します。CC Switch を使っている場合は、以前のセッションを閉じてツールを再起動し、ローカルの環境変数が新しい設定を上書きしていないか確認します。その後、[利用状況](https://pikoapi.com/dashboard)で時刻とモデルを照合してください。

</details>

<details>
<summary><strong>動画の生成が終わりません。もう一度送信する必要はありますか？</strong></summary>

タスク ID を受け取っていれば、その ID を保管し、5〜10 秒間隔で進捗を確認してください。再送信すると、別のタスクが作成されて追加料金が発生する場合があります。完了したら同じ API キーで[動画をダウンロード](https://pikoapi.com/about#videos)できます。

</details>

---

<p align="center">
  <strong><a href="https://pikoapi.com/?lang=ja">Piko 公式サイトへ →</a></strong>　·　
  <a href="https://pikoapi.com/pricing?lang=ja">モデルを選ぶ</a>　·　
  <a href="https://pikoapi.com/about#quickstart">接続設定の早見表</a>　·　
  <a href="https://pikoapi.com/about#faq">よくある質問</a>
</p>

<p align="center">
  <a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.en.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <strong>日本語</strong> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.vi.md">Tiếng Việt</a>
</p>

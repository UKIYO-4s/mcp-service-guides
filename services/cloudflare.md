# Cloudflare MCP 登録手順

> **DOM調査済み（2026-03-12）**
> 実際の画面を確認しながら作成。ログイン画面・サインアップ画面・npmパッケージの挙動を検証済み。

## 概要

CloudflareのMCPサーバーを使うことで、Claude経由でWorkers・KV・R2・D1・DNS・Zonesなどの操作が日本語で行えます。

- **パッケージ**: `@cloudflare/mcp-server-cloudflare`
- **認証方式**: `wrangler login`（ブラウザOAuth）※APIトークン不要
- **設定方式**: `init`コマンドがClaude Desktopを**自動設定**

---

## 前提条件

- Cloudflareアカウント（持っていない場合は下記「アカウント作成」から）
- Node.js 18以上がインストール済み（確認: `node -v`）
- Claude Desktop がインストール済み

---

## ステップ1：アカウント作成（持っている場合はスキップ）

> **DOM確認済み（2026-03-12）** サインアップ画面の全フィールドを実測確認済み。

**URL**: `https://dash.cloudflare.com/sign-up`

### SSO（推奨・最速）

以下のボタンが表示されます。クリックするだけでアカウント作成完了：

| ボタン名 | 説明 |
|---------|------|
| **「Google で続行」** | Googleアカウントで即登録 |
| **「Apple で続ける」** | Appleアカウントで登録 |
| **「GitHub で続ける」** | GitHubアカウントで登録 |

### メール＋パスワードで登録

1. **「メール」** 欄にメールアドレスを入力
2. **「パスワード」** 欄にパスワードを入力（「表示」ボタンで確認可能）
3. **「私はロボットではありません」** チェックボックスにチェック
4. **「サインアップ」** ボタンをクリック

> 利用規約・プライバシーポリシー・Cookieポリシーへの同意は「サインアップ」クリックで完了

### ログイン（既存アカウント）

`https://dash.cloudflare.com/login` を開き同様に操作。
下部の **「ログイン」** リンクからも移動可能。

---

## ステップ2：Account IDを確認する

MCPの設定に使うAccount IDを取得します。

1. `https://dash.cloudflare.com` にログイン
2. 任意のドメインをクリック（ドメインがない場合はホーム右サイドバーを確認）
3. 右サイドバーの下部に **「アカウント ID」** が表示されている
4. クリックしてコピー（32桁の英数字）

---

## ステップ3：Wrangler でログイン（認証）

```bash
npx wrangler login
```

実行するとブラウザが開き、Cloudflareのログイン画面が表示されます。
ログインして **「Allow」** をクリックすると認証完了。

> ターミナルに `Successfully logged in.` と表示されれば成功

---

## ステップ4：MCPサーバーを初期化（Claude Desktopに自動登録）

```bash
npx @cloudflare/mcp-server-cloudflare init
```

このコマンドが `claude_desktop_config.json` を**自動で編集**します。
Claude Desktopを再起動すると🔨アイコンが表示されます。

> 手動で設定ファイルを書く場合は下記「手動設定」を参照

---

## 手動設定（initコマンドを使わない場合）

`claude_desktop_config.json` に以下を追記します：

```json
{
  "mcpServers": {
    "cloudflare": {
      "command": "npx",
      "args": [
        "@cloudflare/mcp-server-cloudflare",
        "run",
        "ここにAccount IDを入力（32桁）"
      ]
    }
  }
}
```

### 設定ファイルの場所

| OS | パス |
|----|------|
| Mac | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |

---

## ステップ5：動作確認

Claude Desktopを再起動後、以下を試してください：

```
Cloudflareのゾーン（ドメイン）一覧を教えて
```

```
Workers の一覧を見せて
```

```
KV ネームスペースの一覧を教えて
```

正常に応答が返れば設定完了です。

---

## 使えるMCPツール一覧

| カテゴリ | 主な機能 |
|---------|---------|
| KV Store | 取得・保存・削除・一覧 |
| R2 Storage | バケット管理・オブジェクト操作 |
| D1 Database | DB作成・SQLクエリ実行 |
| Workers | 一覧・コード取得・デプロイ・削除 |
| Zones/DNS | ゾーン一覧・作成・有効化確認 |
| Secrets | シークレット管理 |
| Queues | キュー作成・メッセージ送受信 |
| Workers AI | モデル一覧・推論実行 |
| Analytics | アクセス解析（有料プラン必要） |

---

## よくあるトラブル

### `wrangler login` でブラウザが開かない

```bash
npx wrangler login --browser=false
```

表示されたURLを手動でブラウザに貼り付けてください。

### `init` 後にClaude Desktopで🔨が表示されない

- Claude Desktopを完全に終了して再起動
- `claude_desktop_config.json` が正しく書き換えられているか確認：
  Mac: `cat ~/Library/Application\ Support/Claude/claude_desktop_config.json`

### Node.jsのバージョンエラー

```bash
node -v  # 18以上であることを確認
```

18未満の場合は `https://nodejs.org/` から最新LTSをインストール。

### Analyticsが動かない

Analytics機能はCloudflare Workers **有料プラン**が必要です。

---

## 主な使い方の例

```
example.com ゾーンの詳細を教えて
```

```
my-worker というWorkersスクリプトのコードを見せて
```

```
my-db というD1データベースで SELECT * FROM users を実行して
```

```
my-bucket というR2バケットのオブジェクト一覧を見せて
```

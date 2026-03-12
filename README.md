# MCP サービス登録ガイド

> 各ガイドは実際の画面DOM・npmパッケージを調査して作成しています（2026-03-12確認）。

このフォルダには業務で使用するサービスのMCP登録手順をまとめています。
チームメンバーがこのフォルダをもらえば、誰でも同じ環境を再現できます。

---

## 対応サービス一覧

| サービス | ファイル | MCP方式 | 認証方式 |
|---------|---------|---------|---------|
| Cloudflare | [cloudflare.md](services/cloudflare.md) | 公式MCP (`@cloudflare/mcp-server-cloudflare`) | wrangler OAuth |
| GitHub | [github.md](services/github.md) | 公式MCP (`@modelcontextprotocol/server-github`) | Personal Access Token |
| お名前.com | [onamae.md](services/onamae.md) | ブラウザ自動化 (`claude-in-chrome`) | ID/パスワード |

---

## 共通の前提条件

- **Node.js 18以上** がインストール済み → `node -v` で確認
- **Claude Desktop** がインストール済み
- 各サービスのアカウントを保有していること

---

## 設定ファイルの場所

| OS | パス |
|----|------|
| Mac | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |

---

## 全サービスをまとめて設定する場合

以下のJSONを `claude_desktop_config.json` にコピーし、各トークン・IDを埋めてください：

```json
{
  "mcpServers": {
    "cloudflare": {
      "command": "npx",
      "args": [
        "@cloudflare/mcp-server-cloudflare",
        "run",
        "ここにCloudflare Account ID（32桁）"
      ]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_ここにGitHub PATを貼り付け"
      }
    },
    "claude-in-chrome": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/claude-in-chrome"]
    }
  }
}
```

> **Cloudflareの認証について**: 上記のJSONに加えて事前に `npx wrangler login` を実行しておく必要があります。
> または `npx @cloudflare/mcp-server-cloudflare init` を使えば自動設定されます。

---

## クイックセットアップ手順（Mac）

```bash
# 1. Node.jsのバージョン確認
node -v  # 18以上であること

# 2. Cloudflare認証
npx wrangler login

# 3. CloudflareのMCPを自動設定（claude_desktop_config.jsonを自動編集）
npx @cloudflare/mcp-server-cloudflare init

# 4. GitHubのTokenはブラウザで取得後、claude_desktop_config.jsonに追記
# https://github.com/settings/tokens/new
# → repo スコープにチェック → Generate token → コピー

# 5. Claude Desktop を再起動
```

---

## 新しいサービスを追加する場合

`services/` ディレクトリに [テンプレート](templates/service-template.md) をコピーして作成してください。

---

## 各ガイドの調査方法について

各ガイドはブラウザの実際のDOMを解析して作成しています：
- フォームのフィールド名・ラベル・プレースホルダーを実測
- ボタンのテキスト・URL遷移先を確認
- npmパッケージのREADMEで正確なコマンド・設定値を取得

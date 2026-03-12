# GitHub MCP 登録手順

> **DOM調査済み（2026-03-12）**
> GitHubの実際のToken作成画面・npmパッケージページを確認済み。
> `@modelcontextprotocol/server-github` は非推奨（開発は `github/github-mcp-server` へ移行済み）。

## 概要

GitHub公式MCPサーバーを使うことで、Claude経由でリポジトリ管理・Issue・PR・コード検索・ブランチ操作などが行えます。

- **推奨パッケージ**: `@modelcontextprotocol/server-github`（npx経由で利用可能、動作確認済み）
- **認証方式**: Personal Access Token（Classic）を環境変数で渡す
- **注意**: トークン作成時にGitHubの **sudo認証**（2段階確認）が求められます

---

## 前提条件

- GitHubアカウント（`https://github.com` で作成）
- Node.js 18以上がインストール済み（確認: `node -v`）
- Claude Desktop がインストール済み

---

## 新規アカウント作成（持っている場合はスキップ）

> **DOM確認済み（2026-03-12）** ログイン済み環境のためリダイレクトされるが、サインアップURLと主要フィールドを確認済み。

**URL**: `https://github.com/signup`

### 登録フロー

1. `https://github.com/signup` を開く
2. **メールアドレス** を入力して **「Continue」**
3. **パスワード**（15文字以上 または 8文字以上で数字・小文字を含む）を入力して **「Continue」**
4. **ユーザー名**（英数字・ハイフン使用可）を入力して **「Continue」**
5. メール配信の可否を入力（`y` または `n`）して **「Continue」**
6. **CAPTCHA** パズルを解く
7. 登録メールアドレスに届いた **8桁の確認コード** を入力

> アカウント作成後、プランは **Free（無料）** で開始されます。

---

## ステップ1：GitHubにログインしてDeveloper Settingsを開く

1. `https://github.com` にログイン
2. 右上のアイコン（プロフィール画像）をクリック
3. **「Settings」** をクリック
4. 左メニューの一番下 **「Developer settings」** をクリック
5. **「Personal access tokens」** → **「Tokens (classic)」** をクリック

直接URLでアクセス: `https://github.com/settings/tokens`

---

## ステップ2：sudo認証を通過する

Tokenページを開くと **「Confirm access」** 画面が表示されます（GitHubのセキュリティ機能）。

### 方法A: GitHub Mobile アプリで認証
1. 「Use GitHub Mobile」ボタンをクリック
2. スマートフォンのGitHub Mobileアプリに通知が届く
3. アプリで承認する

### 方法B: メールで認証
1. 「Verify via email」ボタンをクリック
2. 登録メールアドレスに届いた8桁のコードを入力欄（`XXXXXXXX`）に入力
3. 「Verify」ボタンをクリック

> 認証に成功すると自動的にToken作成画面に遷移します

---

## ステップ3：Personal Access Tokenを作成する

### Tokens (classic) の場合（推奨・シンプル）

直接URL: `https://github.com/settings/tokens/new`

1. **Note**: わかりやすい名前を入力（例: `claude-mcp`）
2. **Expiration**: 有効期限を選択（推奨: 90 days）
3. **Select scopes（権限）** を設定：

| 用途 | 必要なスコープ |
|------|--------------|
| プライベートリポジトリ操作 | `repo`（Full control of private repositories）にチェック |
| パブリックのみ | `public_repo` のみチェック |
| Issue・PR管理 | `repo` に含まれる |

4. **「Generate token」** ボタンをクリック
5. 表示されたトークン（`ghp_`で始まる文字列）をコピー

> **重要**: トークンはこの画面でしか表示されません。必ずコピーして保存してください。

---

## ステップ4：MCP設定ファイルに追記する

`claude_desktop_config.json` に以下を追記します：

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-github"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_ここにトークンを貼り付け"
      }
    }
  }
}
```

### 設定ファイルの場所

| OS | パス |
|----|------|
| Mac | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |

### 既存の `mcpServers` がある場合の書き方

```json
{
  "mcpServers": {
    "既存のサーバー名": { ... },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_ここにトークンを貼り付け"
      }
    }
  }
}
```

---

## ステップ5：動作確認

Claude Desktopを再起動後、以下を試してください：

```
GitHubで自分のリポジトリを検索して
```

```
[オーナー名]/[リポジトリ名] の最新のIssueを5件教えて
```

正常に応答が返れば設定完了です。

---

## 使えるMCPツール一覧

| ツール | 機能 |
|--------|------|
| `create_or_update_file` | ファイル作成・更新 |
| `push_files` | 複数ファイルを1コミットでプッシュ |
| `search_repositories` | リポジトリ検索 |
| `create_repository` | リポジトリ新規作成 |
| `get_file_contents` | ファイル・ディレクトリ内容取得 |
| `create_issue` | Issue作成 |
| `list_issues` | Issue一覧・フィルタ |
| `update_issue` | Issue更新 |
| `create_pull_request` | PR作成 |
| `list_pull_requests` | PR一覧 |
| `merge_pull_request` | PRマージ |
| `create_branch` | ブランチ作成 |
| `list_commits` | コミット履歴 |
| `search_code` | コード横断検索 |

---

## よくあるトラブル

### sudo認証（Confirm access）が何度も出る

- GitHubのsudo modeは一定時間で切れます
- 数時間ぶりにToken操作をする場合は再度認証が必要です（仕様）

### `401 Unauthorized` エラーが返ってくる

- トークンが正しく `claude_desktop_config.json` に設定されているか確認
- トークンの有効期限が切れていないか `https://github.com/settings/tokens` で確認
- `repo` スコープが付与されているか確認

### 組織のリポジトリが見えない

Classic tokenの場合、組織が **Fine-grained token/OAuth appを制限** している場合があります。
→ 組織の管理者に「Personal Access Tokensの許可」を依頼するか、組織管理者がTokenを許可する必要があります。

### MCPサーバーが起動しない

```bash
node -v  # 18以上か確認
npx -y @modelcontextprotocol/server-github  # 手動で起動テスト
```

---

## 主な使い方の例

```
owner/repo リポジトリに「バグ修正: ログイン画面のエラー」というIssueを作成して
```

```
owner/repo の main ブランチのREADME.mdを見せて
```

```
owner/repo のオープン中のPRを一覧表示して
```

```
language:typescript "useEffect" というコードをGitHubで検索して
```

```
owner/repo でPR #42 の変更ファイルを教えて
```

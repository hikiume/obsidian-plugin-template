# Obsidian Plugin Template

個人用のObsidianプラグイン開発テンプレート。

## セットアップ

1. このテンプレートからリポジトリを作成してclone
2. `manifest.json` と `package.json` の `id` / `name` / `description` を変更
3. `.env.example` をコピーして `.env` を作成し、Vaultのpluginsフォルダを設定
   ```bash
   cp .env.example .env
   ```
4. Vault側にプラグインフォルダを作り、`manifest.json` と `styles.css` をコピー
   ```bash
   mkdir -p "<pluginsフォルダ>/<id>"
   cp manifest.json styles.css "<pluginsフォルダ>/<id>/"
   ```
5. 依存パッケージをインストールして開発開始
   ```bash
   npm ci
   npm run dev
   ```
6. Obsidianの設定 → コミュニティプラグインで有効化

## メモ

- `~/.npmrc` に `ignore-scripts=true` を設定済みの前提
- `npm audit` の警告は開発ツール由来のものが多い。`--force` は使わない

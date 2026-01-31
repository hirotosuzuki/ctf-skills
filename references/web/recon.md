# Web Reconnaissance & OS Exploration

## Overview
Webアプリケーションの脆弱性（LFI/SSRF等）を利用して、サーバー内部の情報を探索する。

## 典型パターン（防衛省サイバーコンテスト 2024より）

### 1. `/proc` ファイルシステムの探索 (Linux)
- **目的**: 実行中のプロセス情報や設定を特定する。
- **重要なパス**:
    - `/proc/self/cmdline`: 現在実行中のプロセスの実行コマンドライン。スクリプトのパスが判明することが多い。
    - `/proc/1/cmdline`: PID 1（init/systemd/supervisord等）のコマンドライン。
    - `/proc/self/environ`: 環境変数。秘密鍵やパスワードが含まれる場合がある。
    - `/proc/self/cwd`: カレントワーキングディレクトリへのシンボリックリンク。

### 2. 設定ファイルの探索
- **Supervisord**: `/etc/supervisord.conf` や `/etc/supervisor/conf.d/*.conf`。起動コマンドの引数にパスワードが直書きされているケースがある。
- **Web Server**: `/etc/nginx/nginx.conf`, `/etc/apache2/sites-enabled/000-default.conf`。

### 3. ソースコードの特定
- `/proc/self/cmdline` から判明したパス（例: `/var/www/app.py`）をLFIで読み取る。

## 典型パターン（防衛省サイバーコンテスト 2023より）

### 4. ユーザー名・IDの列挙 (Spray)
- **メールアドレスからの抽出**: プロフィール一覧などにメールアドレス（例: `user_name@example.com`）が表示されている場合、`@` より前がログインIDである可能性が高い。
- **IDの推測**: 提供されたアカウント（例: `user1`）と実際のID体系が異なる場合があるため、プロフィール詳細ページ等の `id` パラメータを巡回して情報を集める。

### 5. ディレクトリ・ファイル探索 (Discovery)
- **拡張子の指定**: `dirb` や `ffuf` を使う際、特定の拡張子（`.html`, `.php`, `.bak`, `.old` 等）を明示的に指定することで、リンクされていないテスト用ファイル等を発見できる。
    - `ffuf -u http://target/FUZZ -w wordlist.txt -e .html,.php`

## ワークフロー
1. **LFI/Path Traversal の発見**: `../../etc/passwd` が読めるか確認。
2. **プロセス特定**: `/proc/self/cmdline` でアプリケーションのメインファイルを確認。
3. **設定・秘匿情報取得**:
    - 環境変数をチェック。
    - `/etc/supervisord.conf` 等の管理設定ファイルをチェック。
4. **横展開**: 取得したパスワードやパスを用いて、他のポート（例: 管理画面）へのログインを試行。

## ツール
- `curl` / `Burp Suite`
- `ffuf` / `gobuster` (ディレクトリブライニング)

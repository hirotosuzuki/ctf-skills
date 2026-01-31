# Network Analysis (CTF)

## Overview
ネットワークカテゴリでは、パケットキャプチャ（pcap/pcapng）の解析や、特定のプロトコル挙動を利用した問題が出題される。

## 典型パターン（防衛省サイバーコンテスト 2025より）

### 1. プロトコルヘッダの解析 (頭が肝心です / DO_tHe_best)
- **HTTP/TCP/IPヘッダ**: フラグや重要なデータが標準的なヘッダやカスタムヘッダに隠されているケース。
- **Virtual Host / DoH**:
    - 特定のホスト名（例: DNS逆引きで得られた奇妙なドメイン名）を `Host` ヘッダに指定してアクセスすることで、隠されたページを表示させる。
    - `curl -H "Host: <suspicious.domain>" https://<target_ip>/`
- **解析ポイント**:
    - `tshark -Y "http" -T fields -e http.request.full_uri -e http.user_agent`
    - TCPオプションや特定のフラグ（SYN/ACK等）の異常値。

### 2. TCP 3-Way Handshake / Port Scanning
- **接続プロセス**: SYN -> SYN-ACK -> ACK の一連の流れが正しく行われているかを確認。
- **ポートスキャンの判定**: `SYN+ACK` パケットが返ってきているポートを特定する。
- **解析ポイント**:
    - `tcp.flags.syn == 1` などのフィルタで接続開始を特定。
    - 未完了のハンドシェイク（SYN flood等）や、ハンドシェイク内でのデータ隠蔽。

### 3. データ抽出とデコード (decode / FileExtract)
- **ペイロードの抽出**: パケットのデータ部（Rawデータ）からファイルを抽出したり、エンコードされた文字列を復元する。
- **FTP/SMTP解析**: プレーンテキストで流れる認証情報やファイル転送を追跡。
    - 例: FTPのパスワードが、同時に転送されたZIPファイルのパスワードになっているケース。
- **IPアドレス変換**: バイト列（例: `\xac\x1d\xef\xfd`）がそのままIPアドレスを表している場合がある。
    - `python3 -c "print('.'.join(str(c) for c in b'\xac\x1d\xef\xfd'))"` -> `172.29.239.253`

### 4. 通信統計とスコアリング (さあ得点は？)
- **トラフィック分析**: 特定のパケット数、通信量、または特定の条件（成功した通信など）をカウントしてフラグを導き出す。
- **解析ポイント**:
    - `tshark -r capture.pcap -z io,phs` (プロトコル統計)
    - `tshark -r capture.pcap -z conv,tcp` (会話統計)

### 5. Pivot & Lateral Movement
- **ポートフォワーディング**: SSH等でログイン後、内部ネットワーク（例: `192.168.x.x`）のDBやサービスへアクセスするためにトンネルを掘る。
- **権限昇格の足がかり**: SUIDが設定されたバイナリ（`base64`等）を悪用して機密ファイルを読み取る。

## 典型パターン（防衛省サイバーコンテスト 2023より）

### 6. DNS情報探索とフィンガープリント (Transfer)
- **ANYクエリ**: `dig @<target> <domain> ANY` で全レコードを確認。
- **バージョン情報の露出**: `nmap -A` や `nmap -sV` でサービスの詳細を確認すると、バナーや `bind.version` にフラグが隠されていることがある。

### 7. ログ解析 (Analysis)
- **プロキシログ (proxylog.txt)**: 大量の通信ログから不審な接続先を特定する。
    - **見極めポイント**: `Method: CONNECT` かつポート番号が `22` (SSH) や、ドメイン名が紛らわしいもの（例: `amazon_co_jp.ipa-info.net`）に注目。
    - **C&Cサーバー特定**: 頻度やタイミング、ドメイン名の偽装をチェック。

### 8. SNMPによる情報収集 (Enumeration / Ladder)
- **SNMP Enumeration**: UDP 161番ポート。
- **コミュニティ名の特定**: デフォルト（`public`, `private`）以外の場合、辞書攻撃ツール（`onesixtyone` 等）で特定。
    - `onesixtyone -c dict.txt <IP>`
- **システム情報の列挙**: `snmp-check <IP>` で、プロセスリスト、インストール済みソフトウェア、ネットワーク設定、DBの接続情報（コマンドライン引数）などを取得できる。
    - **Pentestフロー**: SNMP -> 稼働プロセス -> DBプロキシや設定の特定 -> 横展開。

## ワークフロー

1. **全体把握**:
   ```bash
   capinfos capture.pcap
   tshark -r capture.pcap -z io,phs -q
   ```
2. **文字列検索**:
   ```bash
   strings capture.pcap | grep -i flag
   tshark -r capture.pcap -Y "frame contains \"flag\""
   ```
3. **ストリーム再構成**:
   Wiresharkの "Follow TCP Stream" または `tshark -z follow,tcp,ascii,0`.
4. **デコード**:
   CyberChefやPythonスクリプトを用いて、抽出したバイナリを変換。

## ツール
- Wireshark / tshark
- tcpdump
- Scapy (Python)
- Pyshark (Python)

## 関連
- ネットワークフォレンジック詳細 → `references/forensics/network-forensics.md`

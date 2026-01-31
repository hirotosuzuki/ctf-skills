# Disk & Image Forensics

## Overview
ディスクイメージ（VHD, E01, RAW等）や外部メディアの残存データを解析し、削除されたファイルの復旧やシステム操作の痕跡（アーティファクト）を特定する。

## 典型パターン（防衛省サイバーコンテスト 2023より）

### 1. 削除ファイルの復旧 (The Deleted Confidential File)
- **Recycle Bin (ゴミ箱) の調査**: 削除されたファイルがゴミ箱に残っている場合がある。
- **ツール**: `FTK Imager` 等を用いてディスクイメージをマウントし、`$Recycle.Bin` ディレクトリを確認。
- **ポイント**: ファイル名が `$R...` や `$I...` に変更されている場合があるが、拡張子やヘッダで特定可能。

### 2. USBデバイスの接続痕跡 (Their Perpetration)
- **シリアルナンバーの特定**: 過去に接続されたUSBデバイスの情報を特定する。
- **イベントログ (.evtx)**: `System.evtx` や `DriverFrameworks-UserMode` ログを調査。
- **レジストリ**: `SYSTEM\CurrentControlSet\Enum\USBSTOR` 等。
- **力技**: ディスクイメージ全体に対して、既知のシリアルナンバーの一部で `grep` (strings) をかけ、近傍の文字列を調査する手法も有効。

### 3. パスワード保護アーカイブの解析 (They Cannot Be Too Careful.)
- **暗号化ZIP**: `zip2john` でハッシュを抽出し、`john` や `hashcat` で `rockyou.txt` を用いた辞書攻撃を行う。
- **OS/環境依存**: Windows版のツールでは文字コードの問題で解けない場合があるため、Kali Linux等の環境でも試行することが重要。

## ワークフロー
1. **イメージのマウント/展開**: `FTK Imager`, `Autopsy`, `mount` (Linux)。
2. **アーティファクト探索**:
    - **ブラウザ履歴**: Chrome/Edge/FirefoxのDB。
    - **ファイル操作**: Lnkファイル, Jump Lists, Recent Files。
    - **システム設定**: Registry (SYSTEM, SOFTWARE, SAM, NTUSER.DAT)。
3. **ファイル復旧**: `foremost`, `scalpel`, `photorec` 等によるカービング。

## ツール
- **FTK Imager**: イメージ作成・簡易閲覧。
- **Autopsy**: 統合解析プラットフォーム。
- **The Sleuth Kit (TSK)**: コマンドライン解析ツール群 (`fls`, `icat` 等)。
- **Registry Explorer**: レジストリ解析。
- **EvtxECmd**: イベントログ解析。

## 関連
- ファイル解析詳細 → `file-analysis.md`
- メモリ解析詳細 → `memory-forensics.md`

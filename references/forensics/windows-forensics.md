# Windows Forensics (CTF)

## Overview
Windows OS特有のアーティファクト（レジストリ、イベントログ、ファイルシステム、認証情報ダンプ）を解析する。

## 典型パターン（防衛省サイバーコンテスト 2023より）

### 1. 認証情報の抽出 (Administrator Hash)
- **lsass.DMP (Minidump)**: `lsass.exe` のメモリダンプからパスワードハッシュや平文パスワードを抽出する。
- **手法**:
    - **Mimikatz**:
        ```powershell
        mimikatz # sekurlsa::minidump lsass.DMP
        mimikatz # sekurlsa::logonpasswords
        ```
    - **pypykatz** (Linux/Python):
        ```bash
        pypykatz lsa minidump lsass.DMP
        ```
- **ハッシュクラック**: 抽出したNTLMハッシュを `CrackStation` や `hashcat` でクラック。

### 2. 外部デバイス（USB）の接続履歴 (Their Perpetration)
- **シリアルナンバーの特定**: どのUSBデバイスがいつ接続されたかを特定する。
- **アーティファクト**:
    - **イベントログ (evtx)**: `Microsoft-Windows-DriverFrameworks-UserMode/Operational` 等。
    - **レジストリ**: `SYSTEM\CurrentControlSet\Enum\USBSTOR`。
- **テクニック**:
    - ログファイルが欠損している場合、ディスクイメージ全体を既知のシリアル（保全用デバイス等）の一部で `strings` 検索し、その近傍にある別のシリアルを探す力業も有効。

### 3. ディスクイメージと仮想ドライブ
- **VHD / VHDX**: Windowsの仮想ハードディスク形式。
- **マウント・抽出**:
    - **Linux**: `guestmount` (libguestfs-tools) または `7z x suspicious.vhd`。
    - **Windows**: 右クリックでマウント。
- **解析**: マウント後、FTK Imager等で削除済みファイルを探索（ゴミ箱の中など）。

### 4. ZIPファイルの特殊ケース (They Cannot Be Too Careful.)
- **暗号化形式**: AES-256暗号化されたZIPは、標準的な `fcrackzip` では解けない場合がある。
- **パスワードクラック**:
    - `zip2john` でハッシュを抽出し、`john` (Kali版推奨) で `rockyou.txt` 等を用いてクラック。
- **文字コード**: Windows環境で作成されたZIPは、ファイル名がShift-JISであることに注意。

## ワークフロー
1. **イメージの特定**: VHD, E01, Raw (dd) 等を確認。
2. **マウント/抽出**: FTK Imager や `7z` を使用。
3. **アーティファクト探索**:
    - `%SystemRoot%\System32\config` (レジストリ)
    - `%SystemRoot%\System32\winevt\Logs` (イベントログ)
    - `$Recycle.Bin` (ゴミ箱)
4. **解析ツール実行**: `mimikatz`, `EvtxECmd` (Eric Zimmerman's tools).

## ツール
- **FTK Imager**: 定番のディスク解析・マウントツール。
- **Mimikatz / pypykatz**: 認証情報抽出。
- **Eric Zimmerman's Tools**: `EvtxECmd`, `RegistryExplorer` 等。
- **John the Ripper / Hashcat**: クラック用。

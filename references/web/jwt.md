# JWT (JSON Web Token) Exploitation

## Overview
JWTは認証によく使われるが、署名の検証不備や秘密鍵の脆弱性により攻撃が可能。

## 典型パターン（防衛省サイバーコンテスト 2024より）

### 1. 署名鍵のオフライン・ブルートフォース
- **概要**: `alg: HS256` (HMAC) の場合、秘密鍵が弱いと辞書攻撃（`rockyou.txt`等）で特定可能。
- **手法**:
    - `hashcat -m 16500 jwt.txt rockyou.txt`
    - またはPythonスクリプトで署名を計算して一致を確認。
- **Python例**:
    ```python
    import hmac, hashlib, base64
    # payload, signature を抽出してループ
    # signature = base64.b64encode(hmac.new(key, data, hashlib.sha256).digest())
    ```

### 2. JWT Manipulation
- **None Algorithm**: `alg: none` を受け入れるサーバーの場合、署名なしでペイロードを改竄可能。
- **Claim Modification**: `sub` や `role` を `admin` に書き換えて権限昇格。

## 典型パターン（防衛省サイバーコンテスト 2023より）

### 3. 多要素認証 (MFA) のバイパス (Location)
- **概要**: ログインプロセスでMFA（メール認証、Google Authenticator等）の選択肢が出る際、検証の不備を突く。
- **手法**:
    - **未選択ログイン**: MFAタイプをラジオボタン等で選択させる場合、**何も選択せずに送信**することでMFAフロー自体をスキップできるケースがある。
    - **JWTの改竄**: MFA選択後に発行される中間トークンが `alg: none` 等で改竄可能な場合、一気に `admin` 権限のセッショントークンへ書き換える。

### 4. IPベースのアクセス制限
- **概要**: JWTのペイロード内に `"ip": "10.10.10.10"` のようなクレイムが含まれている場合、それがサーバー側でのアクセス制限（WAFやアプリロジック）に使われている可能性がある。
- **手法**:
    - `X-Forwarded-For` などのヘッダを試す。
    - JWT内のIPクレイムを自分のIPや許可されたIPに書き換える（署名がバイパス可能な場合）。

## ワークフロー
1. **Decode**: [jwt.io](https://jwt.io/) または `base64 -d` で内容（Header/Payload）を確認。
2. **Identify Algorithm**: `HS256`, `RS256`, `none` 等を特定。
3. **Attack**: 
    - HS256なら鍵の強さを疑う。
    - RS256なら公開鍵からの攻撃（RS256 to HS256等）を検討。
    - `none` が通るか試す。

## ツール
- [jwt.io](https://jwt.io/)
- `hashcat`
- `jwt_tool`: https://github.com/ticarpi/jwt_tool

# Modern Crypto (CTF Jeopardy)

## Jeopardy典型パターン

| 問題の特徴 | 攻撃 | 解法 |
|-----------|------|------|
| RSA, e=3, 小さいm | Low exponent | m = c^(1/3) |
| RSA, 2つの暗号文, 同じn | Common modulus | Bezout's identity |
| RSA, n が複数で共通素因数 | GCD | gcd(n1, n2) |
| RSA, e=65537, c≈n | Coppersmith | small roots |
| AES, 同じブロック繰り返し | ECB mode | ブロック入れ替え |
| AES, サーバーがエラー返す | Padding oracle | CBC復号 |
| AES, IV紛失 (CBC) | Block chaining | 最初のブロック以外は復号可能 |
| LCG, パラメータ既知 | Seed brute-force | $x_{n+1} = (ax_n + b) \pmod m$ の探索 |
| ECDSA, 同じr値 | Nonce reuse | 秘密鍵復元 |
| NTLM, lsass.DMP | Memory dump | `mimikatz` でハッシュ抽出 |

## Skill
- RSA：small e/d, Coppersmith系, CRT誤用, 共通mod/共通素因数, padding事故
- ECC：弱曲線/パラメータ不備、署名nonce再利用、invalid-curve
- AES：ECB痕跡、CBC padding oracle、CTR nonce再利用、GCM nonce再利用/タグ
- NTLM/Windows：`lsass.DMP` からのハッシュ抽出、Pass-the-Hash
- PRNG：seed推定、LCG/MT/XSの復元、状態漏洩
- Protocol：認証欠落、replay、KDF/nonce設計ミス、鍵合意の脆弱性

## RSA Quick Reference
// ... code ...
# Factorization
p = gcd(n1, n2)
q = n // p
```

## Windows / NTLM Quick Reference
- **Hash Extraction (mimikatz)**:
  ```
  mimikatz # sekurlsa::minidump lsass.DMP
  mimikatz # sekurlsa::logonpasswords
  ```
- **Hash Cracking**: [CrackStation](https://crackstation.net/), [Ophcrack](https://ophcrack.sourceforge.io/)

## Attack Heuristics
- 「nonce/IV/seedの再利用」→最優先で疑う
- 「署名」→nonce, hash, encoding, malleability
- 「実装」→ endian/型/切り詰め/比較のタイミング/例外
- 「ハッシュが短い」→ [FactorDB](http://factordb.com/) やオンラインクラックを試す

## Tools
- SageMath（格子/数論）、pycryptodome、gmpy2
- z3（制約）、hashcat（補助）
- RsaCtfTool: https://github.com/RsaCtfTool/RsaCtfTool
- FactorDB: http://factordb.com/

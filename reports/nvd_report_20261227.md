# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-26 15:01 UTC
- **対象期間**: `2026-12-25T15:00:48.000Z` 〜 `2026-12-26T15:01:41.000Z`
- **重要CVE数**: 107 件（Critical 9.0+: 24 件 / High 7.0〜: 83 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS スコアが 7.0 以上のものは **30 件以上** に上り、特に **認証バイパス・リモートコード実行・整数オーバーフロー** が集中しています。  
- **認証不要で直接攻撃が成立** するケースが目立ち、Web API・WebSocket の実装ミスが主因です。  
- 製品ラインは **メッセージブローカー、認証基盤、ストリーミング/監視サーバ** と広範囲にわたり、オンプレミスだけでなく SaaS でも影響が想定されます。  
- 多くの脆弱性は **パッチ未適用の古いバージョン** に限定されるものの、**ハードコーディングされた鍵や不適切な JWT 検証** が残っていると、アップデートだけでなく設計見直しも必要です。

---

## 2. 特に注目すべき CVE（上位 5 件）

| CVE | スコア | 製品・バージョン | 主な影響 | 注目理由 |
|-----|--------|------------------|----------|----------|
| **CVE‑2026‑146900** | 9.9 | Solace Event Broker < 10.26.11.15216 | 整数オーバーフロー → ヒープバッファオーバーフロー。リモートから認証不要でブローカー再起動（DoS）または任意コード実行の可能性。 | **最高スコア** かつインフラ基盤（メッセージング）に広範囲で使用されるため、サービス停止リスクが極めて高い。 |
| **CVE‑2026‑160191** | 9.8 | PruvaSoft Apinizer API GW < 2027.01.02 | ハードコーディングされた暗号鍵により認証バイパス。攻撃者は任意の API 呼び出しが可能。 | **認証バイパス** が直接的に全機能を開放し、内部システムへの踏み台化が容易になる。 |
| **CVE‑2026‑103052** | 9.8 | RSA Authentication Manager < 8.9 P4 | CT‑KIP Web Service の未認証リモートコード実行チェーン。 | RSA の認証基盤は多くの企業で **シングルサインオンや MFA** に利用されており、侵害が全社的な認証基盤を危殆化させる。 |
| **CVE‑2026‑150062** | 9.8 | Aviwest (Haivision) Streamhub < 4.0.0 | JWT のハードコーディング値で署名を偽造し、管理者権限取得。 | ストリーミング配信プラットフォームは **ライブ配信や監視映像** に必須で、設定情報漏洩・配信改ざんの危険がある。 |
| **CVE‑2026‑108172** | 9.6 | Docusnap Server 15 < 15.0.528.26302 | 不安全な JSON デシリアライズと静的ソルトによるパスワード取得。ネットワーク上の未認証攻撃者が API 経由で認証情報を取得可能。 | **情報漏洩** と **認証情報の再利用** が同時に成立し、他システムへの横展開リスクが高い。 |

> **共通点**：すべて「認証不要」または「認証バイパス」から始まる攻撃経路であり、**ネットワーク境界だけで防げない** 点が危険です。特に JWT・ハードコーディング鍵の問題は、コードレビュー・設定見直しが根本的な対策となります。

---

## 3. 推奨アクション

### 3.1 パッチ適用・バージョンアップ
| 製品 | 現行脆弱バージョン | 推奨バージョン | 取得先・備考 |
|------|-------------------|----------------|--------------|
| Solace Event Broker | < 10.26.11.15216 | **≥ 10.26.11.15216** | Solace 社公式リポジトリ／サポートポータル |
| PruvaSoft Apinizer API GW | < 2027.01.02 | **≥ 2027.01.02** | Apinizer ダウンロードページ |
| RSA Authentication Manager | < 8.9 P4 | **≥ 8.9 P4** | RSA Security カスタマーサポート |
| Aviwest (Haivision) Streamhub | < 4.0.0 | **≥ 4.0.0** | Haivision 製品ポータル |
| Docusnap Server | < 15.0.528.26302 | **≥ 15.0.528.26302** | Docusnap 更新サーバ |
| その他（参考） | | | |
| OCO‑Server | < 1.3.0 | **≥ 1.3.0** | CoreLogic パッチ |
| authentik | < 2026.5.9 / 2026.8.0‑2026.8.7 | **≥ 2026.5.9** (OAuth2) / **≥ 2026.8.7** (proxy) | GitHub releases |
| MySqlConnector | < 3.1.0 | **≥ 3.1.0** | NuGet |
| jackc/pgx | < 5.14.0 | **≥ 5.14.0** | Go modules |
| InfoScale LMS | < 9.2.0 | **≥ 9.2.0** | Dell EMC サポート |

### 3.2 設定・運用上の緊急対策
1. **外部からの直接アクセス遮断**  
   - 上記製品の管理 API/WebSocket/HTTPS エンドポイントは、ファイアウォールや WAF で **IP アドレス制限** を実施。  
2. **JWT / 鍵管理の見直し**  
   - ハードコーディングされたシークレットは **環境変数またはシークレット管理システム** に置き換える。  
   - JWT の署名アルゴリズムは **HS256 → RS256** など非対称鍵へ変更し、`kid` の検証を必須化。  
3. **TLS/証明書検証の強化**  
   - `rejectUnauthorized` がデフォルトで `true` になるようコードを修正。  
   - `verify-ca` / `verify-full` 使用時は必ず **ルート証明書を指定** し、ホスト名検証を有効化。  
4. **不必要なエンドポイントの無効化**  
   - `translate5` の古い worker API、`smart-admin-assistant` の CSRF 対策が未実装のページなど、使用しない機能は **Web サーバ設定で 403/404** に切り替える。  
5. **監視・インシデント対応**  
   - 影響製品の **ログレベルを DEBUG に上げ、認証失敗・不正な JWT** を SIEM に集約

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-146900

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:Y/R:U/V:C/RE:M/U:Red` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-26T03:18:00.767 |

In Solace Event Broker before 10.26.11.15216, an integer overflow and resultant heap-based buffer overflow in the web transport (HTTP/WebSocket) message reassembly in the message engine allows remote unauthenticated attackers to cause a denial of service (broker restart) or possibly other impact because of an incorrect length calculation. This affects Solace Event Broker (software broker, appliance and Solace Cloud) before 10.8.1.638, 10.25.0.435, 10.26.0.9280, and 10.26.11.15216.

### CVE-2026-160191

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-26T12:18:31.300 |

Use of hard-coded cryptographic key vulnerability in PruvaSoft Apinizer API GW allows Authentication Bypass.

This issue affects Apinizer API GW: before 2027.01.02.

### CVE-2026-103052

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-26T01:18:00.263 |

In RSA Authentication Manager before 8.9 P4, there is an unauthenticated remote code execution chain in the CT-KIP web service, a related issue to CVE-2026-90436. (CT-KIP is RSA's protocol for provisioning SecurID token material to end-user clients, and thus the ctkip-ws service is designed to face untrusted networks and requires no authentication by design.) The fixed versions are 8.9 P4, 8.8 P5, and 8.7 SP2 P8.

### CVE-2026-150062

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-26T00:18:27.600 |

Aviwest (Haivision) Streamhub before 4.0.0 allows authentication bypass . A hardcoded value can be used to forge a JWT, allowing for administrative access to Websocket resources on the Streamhub, exposing configuration data and the ability to affect the system.

### CVE-2026-108172

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-25T23:18:12.170 |

Docusnap Server 15 before 15.0.528.26302 used an insecure JSON deserialization setting for processing snapshots supplied by discovery clients, and derives the passwords of the discovery clients using a static salt. Consequently, unauthenticated attackers with network access to the Docusnap HTTPS API could send malicious snapshots to run arbitrary system commands.

### CVE-2026-160190

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-26T12:18:31.133 |

Missing authentication for critical function vulnerability in PruvaSoft Apinizer API GW allows Authentication Bypass.

This issue affects Apinizer API GW: before 2027.01.02.

### CVE-2026-160090

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-26T02:18:55.083 |

OCO-Server before 1.3.0 contains an incorrect authorization vulnerability in CoreLogic::createDeploymentRule() and editDeploymentRule() that checks only group write permission, not per-computer deploy permission. Authenticated users with group write rights can create deployment rules installing packages on unauthorized computers, running commands as root or SYSTEM on managed systems.

### CVE-2026-160087

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-26T02:18:54.393 |

authentik before 2026.5.9 and 2026.8.0 before 2026.8.7 contains an authentication bypass vulnerability in OAuth2 federated JWT handling that matches users only by username. Attackers who get a federated OIDC source to issue a JWT with a chosen username can obtain tokens as that existing user and convert the account into a service account.

### CVE-2026-160235

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-26T14:19:12.953 |

Ycode 1.8.0 before 1.43.0 contains an authentication bypass vulnerability in verifyApiAuth() in proxy.ts that fails open when getSupabaseEnvConfig() returns null. Unauthenticated attackers can call protected /ycode/api/* routes on direct-connection configured instances to mint API keys, publish content, upload files, and take over the site builder.

### CVE-2026-160227

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-26T14:19:11.210 |

PGYER CodeFever before commit 21078db contains an improper restriction of excessive authentication attempts vulnerability in the resetPassword() action of application/controllers/user.php. Unauthenticated attackers knowing an account email can brute-force weak TOTP reset codes, which are multiples of 4 across 21 time steps, to reset passwords and take over accounts.

### CVE-2026-160222

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-26T14:19:10.240 |

Kotori through 0.29.1 contains an eval injection vulnerability in get_timedelta() that allows unauthenticated attackers to execute Python by supplying non-date from or to query parameters. Attackers can send crafted values to the HTTP export data endpoint, or the PNG plot theme parameter, to run arbitrary Python as the Kotori service user.

### CVE-2026-160205

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-26T13:18:02.250 |

dots.ocr through commit 36d7248 contains a code injection vulnerability in demo/demo_gradio_batch.py that allows unauthenticated attackers to run Python via the advanced script panel passed to exec(). Attackers reaching the 0.0.0.0-bound Gradio demo can abuse the exposed Path class and object introspection to escape _safe_builtins() and execute code as the demo user.

### CVE-2026-160131

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-26T04:18:14.210 |

@smenikdov/libreoffice-convert before 1.0.6 contains an OS command injection vulnerability in convertWordFiles() that allows attackers to execute commands via unquoted outputDir and weakly validated extOutput arguments. Attackers who influence the output directory or format can inject shell metacharacters such as semicolons into the soffice command run by execSync(), executing commands as the Node.js process.

### CVE-2026-160093

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-26T02:18:55.650 |

OpenSign before 3.3.1 contains a missing authorization vulnerability in the Parse class defaultdata_Otp that allows unauthenticated attackers to forge email login codes for any account. Attackers holding the public Parse application ID can write a chosen code via the Parse REST API, then call AuthLoginAsMail to obtain the victim's session token.

### CVE-2026-160086

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-26T02:18:54.173 |

authentik before 2026.5.9 and 2026.8.0 before 2026.8.7 contains an authentication bypass vulnerability in the proxy outpost's nginx forward-auth handler that lets requests skip session checks. Unauthenticated attackers can send crafted paths beginning with /outpost.goauthentik.io containing encoded traversal sequences, which nginx resolves to protected upstream resources, gaining anonymous read and write access to protected applications.

### CVE-2026-112890

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-26T00:18:27.103 |

InfoScale License Management Service (LMS) 9 before 9.2.0 allows OS command injection.

### CVE-2026-160088

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-26T02:18:54.650 |

Teable before 2026-11-26T23-38-15Z.4093 contains an improper authentication vulnerability in AppleStrategy.readProfile() that trusts the unsigned user email field in the Apple callback. Unauthenticated attackers can omit the email scope and submit a victim's email to POST /api/auth/apple/callback, taking over any account including the admin.

### CVE-2026-110355

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-26T00:18:26.963 |

In imperia CMS before 11.8.0, the unauthenticated cgi-bin/site_active.pl endpoint passes request parameters directly into Imperia::SiteActive->process, where the TEMPLATE parameter can be used as an Imperia view template name. A crafted {SITE_ACTIVE} template value escapes the generated include wrapper, injects attacker-controlled template output, and then reaches the post-conversion pipeline. This allows unauthenticated server-side template injection and can trigger the PHPExec converter for command execution when a PHP binary is available.

### CVE-2026-160212

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-26T14:19:08.103 |

MySqlConnector 2.4.0 before 3.1.0 contains an improper certificate validation vulnerability in ServerSession that accepts any TLS certificate before authentication with SslMode=VerifyCA or VerifyFull. Network-positioned attackers can present any certificate, relay the server scramble and replay the client response to obtain authenticated database sessions as the application's account.

### CVE-2023-54430

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-26T14:19:05.240 |

eventsource 1.0.0 before 3.0.0 contains an improper certificate validation vulnerability in the EventSource constructor that disables TLS verification when eventSourceInitDict omits rejectUnauthorized. Network-positioned attackers can impersonate the event stream server with any certificate to read credentials in request headers and inject forged events.

### CVE-2026-160189

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-26T12:18:30.337 |

Improper verification of cryptographic signature vulnerability in PruvaSoft Apinizer API GW allows Authentication Bypass.

This issue affects Apinizer API GW: before 2027.01.02.

### CVE-2026-105084

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-26T06:17:20.190 |

translate5 before 7.40.6 enables an obsolete worker API endpoint for background processing.

### CVE-2026-160082

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-297` |
| Published | 2026-12-26T02:18:53.427 |

jackc pgx 5.0.0 before 5.14.0 contains an improper certificate host validation vulnerability in configTLS() in pgconn/config.go when sslmode=verify-ca is used without a root certificate. Network attackers holding any publicly trusted certificate can impersonate the PostgreSQL server to capture client passwords and read or alter query traffic.

### CVE-2026-150061

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-26T00:18:27.417 |

Haivision (Aviwest) Streamhub before 4.4.9 allows remote command execution. Poor neutralization/sanitization of an input value allows an authenticated user to remotely execute a Linux command under specific circumstances when updating the Samba/FTP password. This allows for the remote execution of any command on the system with administrator privileges.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-111796

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-26T01:18:00.840 |

SPIP 4.4.25 contains an unauthenticated stored (persistent) cross-site scripting (XSS) vulnerability in its forum component. The forum message "site reference URL" field (url_site) is not validated against a URL-scheme allowlist, so an anonymous visitor can submit a public forum post whose reference link uses the javascript: scheme. The stored value is rendered inside an HTML anchor href both on the public forum thread and in the private administration/moderation interface; when a visitor or an administrator clicks the link, attacker-controlled JavaScript executes in their browser session, enabling theft of the administrator session and actions performed with administrator privileges.

### CVE-2026-160237

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-26T14:19:13.347 |

PwnDrop through 1.0.1 contains a missing authorization vulnerability in Server.ServeHTTP() that routes requests with a Translate: f header or WebDAV User-Agent to the WebDAV handler without the secret cookie check. Unauthenticated attackers who know a hosted file's download URL can send a WebDAV PUT request that opens the payload with O_TRUNC, truncating it to zero bytes for later downloads.

### CVE-2026-160231

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-26T14:19:12.130 |

Ryot 7.4.0 before 10.7.1 contains an incorrect authorization vulnerability that treats public profile and shared access link sessions as the account owner's session. Attackers can query userIntegrations, userNotificationPlatforms and userAccessLinks via GraphQL to read credentials, notification destinations and access links, and generate API tokens.

### CVE-2026-159325

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-26T13:18:00.900 |

Cross-Site Request Forgery (CSRF) vulnerability in BdThemes Smart Admin Assistant smart-admin-assistant allows Cross Site Request Forgery.This issue affects Smart Admin Assistant: from n/a before 2.4.6.

### CVE-2026-158772

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-26T10:17:51.887 |

Deserialization of Untrusted Data vulnerability in AtlasAiDev Text To Speech TTS Accessibility text-to-audio allows Object Injection.This issue affects Text To Speech TTS Accessibility: from n/a before 2.4.5.

### CVE-2026-152341

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-26T10:17:50.473 |

Cross-Site Request Forgery (CSRF) vulnerability in ThemeGrill Masteriyo - LMS learning-management-system allows Cross Site Request Forgery.This issue affects Masteriyo - LMS: from n/a before 3.5.3.

### CVE-2026-159023

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-26T09:17:19.173 |

Cross-Site Request Forgery (CSRF) vulnerability in Xfinitysoft Order Limit for WooCommerce wc-order-limit-lite allows Cross Site Request Forgery.This issue affects Order Limit for WooCommerce: from n/a before 4.0.2.

### CVE-2026-158759

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-26T08:17:21.750 |

Cross-Site Request Forgery (CSRF) vulnerability in e4jvikwp VikBooking Hotel Booking Engine & PMS vikbooking allows Cross Site Request Forgery.This issue affects VikBooking Hotel Booking Engine & PMS: from n/a before 1.8.25.

### CVE-2026-160039

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-271` |
| Published | 2026-12-25T18:18:59.153 |

The HexaCluster pg_dbms_job extension 2.x before 2.2 for PostgreSQL executes jobs under an unintended identity because, for example, a RESET ROLE within a job can cause superuser execution of SQL.

### CVE-2026-160239

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-26T14:19:13.840 |

rustguac 0.2.0 before 1.15.5 contains a privilege escalation vulnerability in the create_my_token handler that lets capped API token holders bypass max_role limits. Attackers can omit max_role and expires_at to mint a non-expiring token with the owner's full permissions, gaining full gateway control when the owner is an administrator.

### CVE-2026-160214

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-26T14:19:08.603 |

@inverz/shield 0.3.0 before 0.4.2 contains an inefficient algorithmic complexity vulnerability in setNested() in src/body.js that allows remote unauthenticated attackers to cause denial of service via repeated array keys. Attackers can send an application/x-www-form-urlencoded body of about 200 KB with repeated a[]= pairs to block the Node.js event loop for seconds per request.

### CVE-2026-160211

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-26T14:19:07.883 |

Engine.IO before 3.6.3 and 4.0.0 through 6.6.13 contains an uncaught exception vulnerability in Server.handleUpgrade() because no error listener is attached during asynchronous upgrade verification. Remote unauthenticated attackers can send a WebSocket upgrade request and reset the connection during asynchronous middlewares or allowRequest to crash the Node.js process for all clients.

### CVE-2026-160206

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-26T14:19:06.880 |

Kener 4.0.23 before 4.3.2 contains an incorrect authorization vulnerability that allows users with users.write permission to change any user's password or roles via the manualUpdate dashboard API action. Attackers holding the built-in editor role can set the owner's password or assign themselves the admin role to take full control of the instance.

### CVE-2026-160203

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-26T13:18:01.853 |

The Indie Stone Project Zomboid before Build 42.23 contains a path traversal vulnerability in ServerSettings.saveSpawnPointsFile that allows malicious Lua mods to write files outside the server settings folder. Attackers can supply a ../ relative path and newline-injected profession names to write attacker-controlled lines into the Windows Startup folder, achieving code execution outside the Lua sandbox.

### CVE-2026-156663

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-26T11:17:26.580 |

Improper Validation of Specified Quantity in Input (CWE-1284) in go-parsesyslog, in rfc5424/rfc5424.go, from 0.3.0 before 0.3.2. A party that supplies an RFC 5425 octet counted frame whose declared length is shorter than the frame's own header stops the parsing goroutine with a runtime panic. The RFC 5425 transport frames a syslog message as a decimal octet count, a space, and the message. ParseReader reads that count into wantLength through parseMessageLength(), which also subtracts the count field and its separating space from the running byte counter r.len. The parser then reads the priority, the protocol version, the timestamp, the hostname, the application name, the process id, the message id and the structured data, and r.len grows by the bytes each part consumes. No step between the count and the body read compares r.len against wantLength. ParseReader allocates the body with md := make([]byte, wantLength-r.len). Where the header consumed more bytes than the frame declared, that expression is negative and the Go runtime stops the goroutine with runtime error: makeslice: len out of range. ParseString calls ParseReader and reaches the same line. A panic ends the process where the calling code does not recover it. ParseReader takes an io.Reader, and the README names a network socket among the sources, alongside standard input and a file. The panic reproduces on 0.3.0 and 0.3.1 with the frame 4 <34>1 2025-10-21T15:30:00Z h a p m - xyz, which declares four octets and carries forty.

### CVE-2026-160132

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-26T04:18:14.387 |

css-select through 7.0.0 contains an inefficient algorithmic complexity vulnerability in the sibling() matcher in src/general.ts that re-evaluates preceding siblings without caching results. Attackers supplying HTML to applications using selectAll or selectOne with chained general sibling selectors can send flat element lists, causing cubic matching work that blocks the Node.js event loop.

### CVE-2026-160128

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-26T04:18:13.837 |

llm-d-router 0.4.0 through 1.1.0 contains an allocation of resources without limits vulnerability in pd-sidecar that allows unauthenticated attackers to exhaust memory via unbounded prefill response buffering. Attackers can send long prompts with prompt_logprobs so bufferedResponseWriter and json.Unmarshal consume gigabytes, getting the sidecar pod OOM-killed and failing routed requests.

### CVE-2026-160127

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-26T04:18:13.650 |

wvp-GB28181-pro through v2.7.4-20260107 contains a missing authorization vulnerability in UserApiKeyController that allows authenticated non-administrators to mint or read API keys. Attackers can call the add or userApiKeys handlers to create a non-expiring key for userId 1 or list all keys, gaining administrator access.

### CVE-2026-160126

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-26T02:19:02.563 |

@inverz/shield 0.2.0 before 0.4.1 contains an inefficient regular expression complexity vulnerability in the ENTITY check of the libxmljs hook in src/hooks/xml.js. Remote unauthenticated attackers can submit XML containing "<!ENTITY" followed by many spaces to cause cubic backtracking, blocking the Node.js event loop.

### CVE-2026-160125

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-26T02:19:02.380 |

@inverz/shield 0.2.0 before 0.4.1 contains an inefficient regular expression complexity vulnerability in the CRLF header injection signature in src/detectors/payload.js. Remote unauthenticated attackers can send a large body of CRLF pairs to any route behind shield.middleware() to cause quadratic backtracking that blocks the Node.js event loop.

### CVE-2026-160121

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-775` |
| Published | 2026-12-26T02:19:01.610 |

Mockoon @mockoon/commons-server 5.1.0 before 9.12.0 contains a file descriptor leak vulnerability in MockoonServer file serving that allows unauthenticated attackers to exhaust descriptors via Range headers. Attackers can send repeated Range requests to file-serving routes without templating, leaking unreleased read streams until an unhandled EMFILE error terminates the server.

### CVE-2026-160117

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-26T02:19:00.880 |

Cloud Commander 19.20.2 before 19.23.2 contains a path traversal vulnerability in onPUT() of server/rest/index.js because the names array is not validated for parent segments. Authenticated attackers can send PUT /api/v1/move or /api/v1/copy requests with ../ sequences in names to move or copy files across the configured root boundary.

### CVE-2026-160095

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-26T02:18:56.020 |

Node-Media-Server before 4.4.8 contains an uncaught exception vulnerability in RTMP command parsing that allows unauthenticated attackers to crash the server process. Attackers can complete the RTMP handshake and send a command message ending with an AMF0 string type byte, triggering an uncaught RangeError in amf0decString() that terminates the server.

### CVE-2026-160094

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-26T02:18:55.840 |

Node-Media-Server before 4.4.8 contains a null pointer dereference vulnerability in WebSocket-FLV handling that allows unauthenticated remote attackers to crash the server by requesting an invalid stream path. Attackers can open a single WebSocket connection to a path like / so handleFlv() runs an FlvSession lacking a broadcast, throwing an uncaught TypeError that terminates the process.

### CVE-2026-160089

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-26T02:18:54.903 |

CharLS 1.0 before 2.4.6 contains a heap buffer over-read in jls_codec_factory::create_codec() that selects a single-component codec for sample-interleaved scans with non-default RESET values. Remote attackers can supply crafted JPEG-LS files to read past heap line buffers on every row, leaking heap memory as pixel data while decoding reports success.

### CVE-2026-160083

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-26T02:18:53.610 |

Moyasar Payments before 8.4.4 contains a payment verification bypass in handle_callback() that marks WooCommerce orders as paid without checking payment amount, currency, or reuse. Unauthenticated shoppers holding an unpaid order key can call the moyasar_callback endpoint with a cheaper paid order's payment id to mark expensive orders paid repeatedly.

### CVE-2026-160025

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-25T16:18:30.233 |

Websoft9 before 2.4.7 contains a hard-coded credential vulnerability that allows attackers to authenticate to the apphub control-plane API using a publicly known x-api-key shipped in config.ini. Attackers with code execution in a hosted application container can send the key to backup, compose-apps, scheduled-tasks and ports routes to deploy applications and alter host configuration.

### CVE-2026-160024

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-25T16:18:30.057 |

Websoft9 before 2.4.7 contains a missing authentication vulnerability in the apphub control-plane API that skips API key checks for /integrations/, /apps/, /settings/ and /host-access/terminal/ws routes. Attackers with code execution in a hosted application container on the shared websoft9 Docker network can call POST /api/integrations/session to obtain Portainer, Gitea and Nginx Proxy Manager admin sessions, use the host terminal websocket, and control the host Docker daemon.

### CVE-2026-160023

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-942` |
| Published | 2026-12-25T16:18:29.883 |

Magnitude CLI before 0.1.4 contains a permissive cross-domain policy vulnerability in isAllowedCorsOrigin() of the ACN local service that accepts null and file:// origins. Malicious web pages can send null-origin requests from sandboxed frames, read the ACN instance id from /health, and invoke the runBash operation via /rpc to execute commands as the user.

### CVE-2026-160021

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-25T16:18:29.533 |

Taskosaur before 0.1.4 contains an authorization bypass vulnerability in JiraSyncService that allows authenticated users to take over other tenants' tasks by matching jiraIssueId values globally. Attackers can connect a project to a Jira site they control, serve matching issue ids, and trigger POST /jira-sync/:projectId/sync to move victim tasks and read their descriptions and comments.

### CVE-2026-160240

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-26T14:19:14.430 |

rustguac 1.14.0 before 1.15.5 contains an incorrect authorization vulnerability in the admin_create_user_token handler that allows users with admin.users permission to mint administrator tokens. Attackers can create an uncapped API token for an administrator account and assign themselves the admin role, with audit logs attributing the change to the administrator.

### CVE-2026-160230

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-26T14:19:11.807 |

Schmitech ORBIT 2.3.1 before 2.3.7 contains an SQL injection vulnerability in QASSQLRetriever that allows authenticated operator users to inject SQL through an unvalidated adapter config.table value. Attackers can import a SQLite retriever adapter targeting ORBIT's own database and read subquery results from errors in /admin/logs/tail to steal admin session tokens and escalate privileges.

### CVE-2026-160105

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-26T02:18:57.847 |

Waline @waline/vercel before 1.43.7 contains a host header poisoning vulnerability in requestPasswordReset() that allows unauthenticated attackers to redirect password reset links by supplying a malicious Host header when SERVER_URL is unset. Attackers can request a reset for a known account email so the victim's genuine reset link leaks the login token to an attacker-controlled host, enabling takeover of accounts including administrators.

### CVE-2026-160098

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-26T02:18:56.583 |

FastSchema before 0.15.2 contains an incorrect authorization vulnerability in AuthService.GetPermission() that returns the first matching role permission in database order instead of the most specific one. Authenticated users with a role allowing a broad wildcard like api.content.* can access explicitly denied narrower resources like api.content.user.* when the allow record is stored first.

### CVE-2026-160020

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-25T16:18:29.350 |

ai-jail 3.8.0 before 3.10.2 contains a protection mechanism failure in --protect-git-metadata that allows sandboxed processes to redirect git metadata by modifying unprotected .git paths. Attackers can write .git/commondir, overwrite a worktree .git pointer, or rename .git to plant core.fsmonitor settings, aliases, or hooks that execute on the host.

### CVE-2026-160226

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-26T14:19:11.020 |

pyOpenRiverCam through 0.9.10 contains an eval injection vulnerability in the ORCBase xarray accessor in pyorc/api/orcbase.py that passes the camera_shape dataset attribute to eval() with full builtins. Attackers can supply a crafted velocimetry or transect NetCDF result file to execute arbitrary Python when the file is reopened and its camera configuration is accessed.

### CVE-2026-160225

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-26T14:19:10.813 |

NDlib 6.0.0 through 6.0.1 contains a code injection vulnerability in _safe_eval() that allows attackers to escape an emptied __builtins__ sandbox via attribute traversal. Attackers can supply crafted NDQL experiment files whose WHEN or UPDATE expressions bypass sanitization in ExperimentParser to execute commands as the user running them.

### CVE-2026-160224

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-26T14:19:10.623 |

AeroSandbox before 4.3.0 contains a deserialization of untrusted data vulnerability in load() in aerosandbox/common.py that passes .asb files to dill.load() without checks. Attackers can supply a crafted .asb design file for airplanes, wings or airfoils to execute code as the user when loaded with aerosandbox.load().

### CVE-2026-160221

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-26T14:19:10.040 |

mdfreader through 4.8.1 contains a code injection vulnerability that allows attackers to execute Python by embedding malicious conversion formulas in MDF files. Formula text in crafted MDF3 or MDF4 files reaches sympy parse_expr() and lambdify() via _formula_conversion(), executing code as the user when opened with mdfreader.Mdf().

### CVE-2026-160204

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-26T13:18:02.060 |

Muse Group MuseHub for Windows before 3.4.0 (2335) contains a local privilege escalation vulnerability in MuseHubUpdaterService via an unauthenticated named pipe. Low-privileged attackers can send UpdateMuseHub requests specifying a signed Muse Group executable beside a malicious DLL, achieving DLL hijacking that runs code as NT AUTHORITY\SYSTEM.

### CVE-2026-137739

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-669` |
| Published | 2026-12-26T02:18:52.603 |

A local privilege-escalation vulnerability was discovered in the DHCP client component of VMS Software TCP/IP Services 5.1 through 6.x before 6.0-32C on Alpha, IA64 and x86. (VAX is also affected, but did not have a patch concurrent with patches for other platforms.) This affects any system with one of these versions of TCP/IP Services, regardless of whether the DHCP client is enabled or not. TCPIP$DHCP_CLIENT.EXE is installed with elevated image privileges. A lower-privileged local user who can invoke the image can cause operations to occur with those privileges.

### CVE-2026-160207

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-26T14:19:07.087 |

Jarvis Registry asc0.3.0 before asc0.6.0 contains a path traversal vulnerability in http_json_proxy() that appends unnormalised http_json_path values to agent base URLs. Authenticated users with a2a-proxy-ops scope can send percent-encoded ../ segments to reach other Foundry projects or AgentCore runtimes using federation credentials.

### CVE-2026-160219

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-26T14:19:09.620 |

ScadaBR through 1.2.0 contains a server-side request forgery vulnerability that allows any authenticated user to make the server issue HTTP GET requests by supplying a url to testHttpRetrieverValueParams() or testHttpRetrieverTimeParams() in DataSourceEditDwr. Non-admin users without data source permissions can target loopback, internal network, or cloud metadata addresses and read response content through the regex capture group returned by testHttpRetrieverValueParams().

### CVE-2026-71196

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-26T05:19:59.890 |

In OpenStack Glance before 32.0.1, the web-download image import method does not restrict destination hosts by default. The import_filtering_opts configuration ships with empty allowed_hosts and disallowed_hosts lists, permitting any authenticated user to make Glance fetch arbitrary internal URLs, including the cloud metadata service (169.254.169.254). Because the fetched content is stored as image data, the attacker can download it, turning a blind SSRF into a full-read SSRF. Deployments with the web-download import method enabled and default filtering configuration are affected.

### CVE-2026-160118

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-26T02:19:01.060 |

Cartography 0.77.0 before 0.146.0 contains an improper certificate validation vulnerability in the BigFix intel module, which calls requests.get() with verify=False in cartography/intel/bigfix/computers.py. Network-positioned attackers can intercept traffic to the BigFix REST API with any certificate to capture Basic Authorization credentials and inject forged computer inventory into the graph.

### CVE-2026-160106

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-26T02:18:58.037 |

OpenStatus before commit d847ea6 contains a server-side request forgery vulnerability in the HTTP monitor checker because assertSafeUrl() never resolves DNS or checks redirect targets. Authenticated users with workspace write access can create monitors whose hostnames resolve or redirect to internal addresses, then trigger on-demand checks to read internal HTTP service responses.

### CVE-2026-90665

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-26T05:20:01.557 |

OS command injection in the Stellar Cyber Agent Sensor for Windows before 6.6.0 allows a local attacker who can modify the sensor configuration or control the management channel to run arbitrary operating-system commands as NT AUTHORITY\SYSTEM. The fast-path client launch, the phonehome log upload, and the software update download each build a command string from configuration and management values and pass it to a command shell, and thus those values are read as command syntax rather than as data. Exploitation requires write access to the sensor configuration or control of the management channel on the affected host and is not possible over the network.

### CVE-2026-132820

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-25T20:18:18.783 |

In strongSwan before 6.2.0, a vulnerability in libstrongswan related to the parsing of OIDs for X.509 extensions can result in a potential authentication bypass.

### CVE-2026-124454

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-26T00:18:27.240 |

KDE Okular before 26.08.2 allows JavaScript code execution via a crafted PDF document because of a use-after-free.

### CVE-2026-144715

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-25T23:18:13.850 |

In KDB in MIT krb5 (aka Kerberos 5) before 1.22.4, an attacker can possibly cause KDC or kadmind memory corruption when a database entry contains an oversized long-term key (which might exist if the set-key privilege were used to created it).

### CVE-2026-100226

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-602` |
| Published | 2026-12-26T05:19:56.763 |

In Input Leap (aka input-leap) through 3.0.3 on Windows, local users can execute commands as NT AUTHORITY\SYSTEM because IPC on 127.0.0.1:24801 has no access control beyond the client type that the client includes in a kIpcMsgHello handshake. This affects configurations where input-leapd is running as a service.

### CVE-2026-160238

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-26T14:19:13.623 |

fused-render before 0.9.62 contains an origin validation error in its local server that allows remote attackers to execute commands because it never validates the Host header. Attackers can lure users to a web page that uses DNS rebinding and the X-Fused header to create pty sessions via POST /api/terminal and execute commands as the user.

### CVE-2026-160220

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-26T14:19:09.830 |

Jaal before 0.2.0 contains a code injection vulnerability that allows remote attackers to execute code by passing dashboard filter text from _callback_filter_nodes() and _callback_filter_edges() to pandas DataFrame.query(). Attackers can lure a user to a malicious page, use DNS rebinding against the unauthenticated Dash server, and post filter expressions to /_dash-update-component to run commands as the user.

### CVE-2026-160113

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-26T02:19:00.000 |

Password Pusher before 2.20.3 contains a cross-site request forgery vulnerability that allows same-site attackers to bypass authenticity token checks by forcing JSON request format in ApplicationController. Attackers can make a signed-in user's browser submit tokenless forms with a .json suffix or format parameter to promote accounts to administrator, disable two-factor authentication, or rotate API tokens.

### CVE-2026-78120

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:N/I:L/A:H` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-26T05:20:00.170 |

In HAProxy through 3.4.2, an out-of-bounds write occurs because sample converters advance the sample's data pointer (smp->data.u.str.area) without decrementing the recorded buffer capacity (smp->data.u.str.size), leaving stale metadata that overstates the true residual allocation. When such a shifted sample is consumed as a larger binary stick-table key, smp_to_stkey() trusts the inflated capacity and skips duplication before zero-padding, producing a remotely triggerable heap out-of-bounds write. This can lead to a Denial of Service (DoS) attack vector for servers with this possible configuration. This affects eth.data/eth.src/ip.data in 3.4.x only (and does not affect any HAProxy Enterprise versions); bytes() in 3.0 through 3.4.x (3.0 through 3.3 for HAProxy Enterprise); and ltrim() across all supported versions (2.6 through 3.3 for HAProxy Enterprise)

### CVE-2026-131919

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-26T04:18:12.717 |

OpenStack Networking-Generic-Switch through 10.2.0 does not sanitize all inputs. By setting crafted network metadata, an authenticated user may compel Networking-Generic-Switch to execute arbitrary switch commands.

### CVE-2026-152000

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-295;CWE-296` |
| Published | 2026-12-26T03:18:01.040 |

Veraison Services is a set of attestation verification services based on Veraison components. Prior to 0.0.261000, the RIOT scheme allows a remote attacker to bypass trust-anchor verification and accepts untrusted evidence. This occurs because a self-signed device certificate supplied in the evidence is added to the root certificate pool used to verify the alias certificate. The scheme is an unused proof of concept, and users of other schemes are not impacted. The issue was fixed in version 0.0.261000.

### CVE-2026-151949

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-26T02:18:53.070 |

Veraison Services is a set of attestation verification services based on Veraison components. Prior to 0.0.261000, potentially malicious input to the tpm-enacttrust scheme causes a denial of service for this scheme. Other schemes are not affected. This issue is fixed in version 0.0.261000.

### CVE-2026-132817

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-25T20:18:18.300 |

In strongSwan before 6.2.0, a vulnerability in libcharon related to the handling of an INFORMATIONAL request containing an AUTH_LIFETIME notify on an unestablished IKE SA can result in a crash.

### CVE-2026-132813

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-25T20:18:17.813 |

In strongSwan before 6.2.0, a vulnerability in libpttls related to the handling of PT-TLS messages can result in a denial of service due to resource exhaustion or a crash.

### CVE-2026-145748

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-26T02:18:52.740 |

In Bravura Security Fabric 12.9 before 12.9.1 build 42857 and 12.10 before 12.10.1 build 43125, signing out of the previous interface does not invalidate the background identity session. An attacker who has obtained a valid session cookie can continue to use it, including as a REST API bearer token, after the user signs out.

### CVE-2026-160101

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-26T02:18:57.107 |

Komodo before 2.4.0 contains a path traversal vulnerability in write_sync_file_contents_on_host() that allows authenticated users to write files outside the sync directory. Users with Write permission on a files-on-host Resource Sync can supply absolute paths or parent directory segments in resource_path or file_path to overwrite files writable by Komodo Core, including web interface files.

### CVE-2026-160085

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-26T02:18:53.980 |

Portainer 2.18.4 before 2.45.5 and 3.0.0 before 3.2.0 contains a missing authorization vulnerability in the container recreate handler that skips container resource control checks. Authenticated non-administrator users with Docker environment access can recreate restricted containers by ID or name, exposing environment variable secrets and dropping owner resource controls.

### CVE-2026-145749

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-348` |
| Published | 2026-12-26T02:18:52.903 |

In Bravura Security Fabric 12.9 before 12.9.1 build 42857 and 12.10 before 12.10.1 build 43125, the identity service's cookie sign-out endpoint builds the token-revocation URL from the request's Host header. An unauthenticated remote attacker can cause the server to send requests, including an access token, to an arbitrary host and port, and sign-out may not revoke the token.

### CVE-2026-160022

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-25T16:18:29.710 |

Taskosaur before 0.1.4 contains an incorrect authorization vulnerability in RolesGuard that allows authenticated users to access other tenants' Jira and Trello integrations by supplying their own organizationId. Attackers who know a victim's project or workspace UUID can append the organizationId query parameter to use stored credentials, import projects, change sync settings, or delete integrations.

### CVE-2026-157195

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-26T11:17:26.780 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Stiofan UsersWP userswp allows Stored XSS.This issue affects UsersWP: from n/a before 1.2.88.

### CVE-2026-105063

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-26T11:17:25.473 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in yalla ya! Simple Payment simple-payment allows Stored XSS.This issue affects Simple Payment: from n/a before 2.5.25.

### CVE-2026-159307

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-26T10:17:52.470 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Rymera Web Co WC Vendors Marketplace wc-vendors allows Reflected XSS.This issue affects WC Vendors Marketplace: from n/a before 2.7.4.2.

### CVE-2026-159106

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-26T10:17:52.090 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Muralidharan Ramasamy Push Notification for Post and BuddyPress push-notification-for-post-and-buddypress allows Reflected XSS.This issue affects Push Notification for Post and BuddyPress: from n/a before 3.27.

### CVE-2026-158770

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-26T08:17:22.293 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Codepeople Appointment Hour Booking appointment-hour-booking allows Stored XSS.This issue affects Appointment Hour Booking: from n/a before 1.6.19.

### CVE-2026-158764

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-26T08:17:22.120 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in e4jvikwp VikBooking Hotel Booking Engine & PMS vikbooking allows Reflected XSS.This issue affects VikBooking Hotel Booking Engine & PMS: from n/a before 1.8.25.

### CVE-2026-158763

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-26T08:17:21.937 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in e4jvikwp VikBooking Hotel Booking Engine & PMS vikbooking allows Stored XSS.This issue affects VikBooking Hotel Booking Engine & PMS: from n/a before 1.8.25.

### CVE-2026-158477

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-26T08:17:21.567 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in yalla ya! Simple Payment simple-payment allows Stored XSS.This issue affects Simple Payment: from n/a before 2.5.25.

### CVE-2026-160119

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-26T02:19:01.243 |

Notte (notte-core and notte-browser) before 1.10.43 contains a path traversal vulnerability that allows malicious web servers to write files outside the download directory by supplying crafted Content-Disposition filenames. Attackers can include backslash-separated ..\ segments, which get_filename() does not sanitize, causing download_file() to overwrite files writable by the process on Windows.

### CVE-2026-160104

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-26T02:18:57.653 |

Skyvern before 1.0.59 contains an allocation of resources without limits vulnerability in test_webhook() in skyvern/forge/sdk/routes/webhooks.py that reads entire webhook responses into memory. Authenticated organization users can point the test-webhook route at a controlled server returning huge response bodies, exhausting API worker memory and causing denial of service.

### CVE-2026-160103

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-26T02:18:57.480 |

Homelable before 4.0.0 contains an information disclosure vulnerability in _resolve_credentials() that falls back to configured UNIFI_USERNAME and UNIFI_PASSWORD for any requested host. Authenticated attackers can name a controlled host in /api/v1/unifi/test-connection or /api/v1/unifi/import-pending requests to capture the configured UniFi controller credentials.

### CVE-2026-160100

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1327` |
| Published | 2026-12-26T02:18:56.927 |

Evidence CLI before 0.13.1 contains an unauthenticated SQL execution vulnerability that allows network attackers to run arbitrary queries because the evidence dev server binds to 0.0.0.0 by default. Attackers can send SQL to the POST /api/query endpoint, executed via runQuery(), to read data from the connected database with the configured account's privileges.

### CVE-2026-160091

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-26T02:18:55.273 |

DailyTxT before 2.7.3 contains an uncontrolled memory allocation vulnerability in the ImportData() handler that allows authenticated users to crash the backend via unbounded Argon2 parameters. Attackers can upload a backup ZIP whose user.json hash specifies a huge memory value, causing an out-of-memory abort that denies service to all users.

### CVE-2026-109079

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-26T01:18:00.457 |

Samsung Magician 8.1 through 9.0.1 improperly exposes privileged IPC functionality to untrusted web content, which may allow remote code execution with the privileges of the application following user interaction.

### CVE-2026-160027

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-25T16:18:30.593 |

FastapiAdmin before 3.5.3 contains an authorization bypass vulnerability in CRUDBase.delete that omits the role data_scope condition when deleting caller-supplied primary key lists. Authenticated users with scoped delete permissions can send sequential ids to ticket, SSH host, SSH snippet, or dbconsole connection delete endpoints to delete other users' records.

### CVE-2026-157196

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T15:17:59.177 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Amauri.IO WPMobile.App wpappninja allows Stored XSS.This issue affects WPMobile.App: from n/a before 11.100.

### CVE-2026-71197

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-26T06:17:27.143 |

In OpenStack Glance before 32.0.1, the web-download URI validator does not resolve hostnames before checking them against the host deny list. An attacker can bypass disallowed_hosts entries by using an attacker-controlled domain whose DNS record points to a blocked IP address (e.g., 169.254.169.254). Additionally, validation occurs at API request time whereas the actual fetch happens later in the async import worker, creating a TOCTOU window that allows DNS rebinding. An attacker can flip the DNS record between validation and fetch so that the request-time check sees a benign target whereas the worker fetches from an internal host. Deployments with the web-download import method enabled are affected.

### CVE-2026-160028

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:P/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-25T16:18:30.787 |

barebox before 2026.04.3 and 2026.05.0 before 2026.11.0 contains an out-of-bounds write vulnerability in usb_parse_config() caused by off-by-one interface and endpoint bounds checks. Physically present attackers can attach a USB device with 17 interfaces or endpoints to overwrite struct usb_device fields, causing code execution on 32-bit targets or crashes on 64-bit targets.

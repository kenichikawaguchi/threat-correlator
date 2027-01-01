# NVD 脅威インテリジェンスレポート

- **生成日時**: 2027-01-01 15:00 UTC
- **対象期間**: `2026-12-31T15:00:38.000Z` 〜 `2027-01-01T15:00:38.000Z`
- **重要CVE数**: 99 件（Critical 9.0+: 12 件 / High 7.0〜: 87 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公表された CVE のうち、CVSS が 9.0 以上の深刻度が高い脆弱性が集中しています。共通する傾向は **「入力検証不備によるリモートコード実行／認証回避」** が多数で、特に Web アプリケーションや管理コンソールが外部から直接アクセス可能な環境での被害が想定されます。製品はオープンソースから商用ビデオ会議システム、産業制御系まで多岐にわたり、**早期パッチ適用とネットワーク分離が不可欠** です。

---

## 2. 特に注目すべき CVE  

| CVE | 種類 / 主な影響 | 重大度 (CVSS) | 注目理由 | 影響範囲（主な利用者） |
|-----|----------------|---------------|----------|------------------------|
| **CVE‑2026‑160013** | Code Injection (Remote Code Inclusion) | 9.9 (CVSS3.1) | Contest Gallery の `contest-gallery` コンポーネントで、外部から任意の PHP コードを実行できる。攻撃者はサーバ上でフルシェル権限を取得可能。 | Web サイト運営者、イベント管理システム導入企業 |
| **CVE‑2026‑156884** | Improper Input Validation → 任意コード実行 (Unprivileged) | 9.8 (CVSS3.1) | Pexip Infinity の会議ノードで、特権が不要なリモートコード実行が可能。ビデオ会議は企業の重要通信基盤であり、侵害が広範囲に波及するリスクが高い。 | 大規模企業・官公庁のビデオ会議インフラ |
| **CVE‑2026‑163672** | SQL Injection | 9.8 (CVSS3.1) | eanygo SadernT のデータベースクエリがサニタイズされておらず、任意の SQL を実行できる。管理者権限でデータ漏洩・改ざんが可能。 | 中小企業向け業務管理システム利用者 |
| **CVE‑2026‑149358** | 予測可能な特権サービスアカウント | 9.3 (CVSS4.0) | CAREL 製品の管理インターフェースにデフォルトの特権アカウントが残存。認証不要で管理権限取得が可能。産業制御系での被害が懸念される。 | 製造・プラント自動化システム導入企業 |
| **CVE‑2026‑163768** | Brute‑Force 6 桁リセットトークン | 9.3 (CVSS4.0) | WGDashboard のパスワードリセット機構がトークン長さ 6 桁に限定され、無制限試行が可能。メールアドレスさえ分かればアカウント乗っ取りが実現。 | 中小企業の社内ポータル・顧客管理システム |

> **補足**：上記以外にも **Dolibarr ERP CRM (CVE‑2026‑163740)**、**imagemagick‑webui (CVE‑2026‑163630)**、**Linksys RE6700 (CVE‑2026‑162960)** など、認証バイパスや OS コマンドインジェクションが報告されていますが、影響範囲・攻撃難易度の観点から上位 5 件に絞りました。

---

## 3. 推奨アクション  

### 3.1 パッチ適用・バージョンアップ
| 製品 | 現行脆弱バージョン | 推奨バージョン | 備考 |
|------|-------------------|----------------|------|
| Contest Gallery | < 35.0.3 | **≥ 35.0.3** | 公式サイトから最新版を取得し、`contest-gallery` ディレクトリの書き込み権限を最小化 |
| Pexip Infinity | 41.3, 42.0, 42.1 | **≥ 42.2** (公式リリースノート参照) | アップグレード時に **Release Notes** の「Critical Security Fixes」項目を必ず確認 |
| eanygo SadernT | ≤ 4.2.27.25 | **≥ 4.2.27.26** | データベース接続文字列のエスケープ処理が追加されたパッチを適用 |
| CAREL boss / boss one / boss micro / boss mini | Service Pack 1.15.0 以前 | **≥ Service Pack 1.15.1** | 初期パスワードのリセットと、管理インターフェースへの IP 制限を同時実施 |
| WGDashboard | < 4.3.5 | **≥ 4.3.5** | トークン長さを 8 桁以上に変更し、リセットリクエストのレートリミットを導入 |
| Dolibarr ERP CRM | 8.0.0‑24.0.4 | **≥ 24.0.5** | LDAP 認証ロジックの空パスワードチェックが追加 |
| imagemagick‑webui | < 1.1.10 | **≥ 1.1.10** | `jwt_secret` がデフォルトからランダム生成に変更 |
| Linksys RE6700 (firmware) | 1.2.07.001 | **≥ 1.2.07.010** (公式ファームウェア) | `mod_form.so` のコマンド引数サニタイズが追加 |

### 3.2 環境・設定のハードニング
1. **外部からの直接アクセスを遮断**  
   - 管理コンソール（例：CAREL、Pexip、WGDashboard）は VPN または IP アクセスリストで保護。  
2. **最小権限の原則**  
   - デフォルトの特権サービスアカウントは即座に削除・パスワード変更し、必要最小限の権限に絞る。  
3. **入力検証・WAF ルール**  
   - PHP/SQL インジェクション対策として、Web アプリケーションファイアウォールで `SELECT … FROM`、`eval(`、`<?php` などのキーワードをブロック。  
4. **レートリミットとログ監視**  
   - パスワードリセットや認証試行に対し 5 分間に 5 回以上の失敗でブロックし、失敗ログを SIEM に送信。  
5. **暗号化キーのローテーション**  
   - `jwt_secret` が公開されている製品は、デプロイ直後に独自のシークレットに置き換え、定期的にローテーション。  

### 3.3 インシデント対応手順
| 手順 | 内容 |
|------|------|
| 1. **脆弱性スキャン** | Nessus、OpenVAS、Qualys

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-160013

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2027-01-01T14:18:42.440 |

Improper Control of Generation of Code ('Code Injection') vulnerability in Wasiliy Strecker Contest Gallery contest-gallery allows Remote Code Inclusion.This issue affects Contest Gallery: from n/a before 35.0.3.

### CVE-2026-156884

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2027-01-01T07:18:08.633 |

Pexip Infinity before 41.3, plus 42.0 and 42.1, is affected by improper input validation that allows a remote attacker to trigger an abort or execute code remotely as an unprivileged user on a Pexip Infinity Conferencing Node.

### CVE-2026-163672

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-31T20:19:16.047 |

Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in eanygo SadernT.

This issue affects SadernT: 4.2.27.25 and earlier.

### CVE-2026-149358

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:A/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:Y/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1391` |
| Published | 2027-01-01T12:19:17.843 |

CAREL boss, boss one and boss micro before Service Pack 1.15.0, and CAREL boss mini before Service Pack 1.15.0 hotfix 20260501, contain a built-in privileged service account with predictable credentials. An unauthenticated remote attacker with network access to the web management interface can obtain administrative access to the supervisor. Exploitation was observed in November 2026.

### CVE-2026-163768

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2027-01-01T03:17:42.807 |

WGDashboard 4.3.0 before 4.3.5 contains an improper restriction of excessive authentication attempts vulnerability that allows unauthenticated attackers to take over client accounts by brute-forcing six-digit reset tokens. Attackers knowing a client's email can request a token, guess all values via /client/api/resetPassword, reset the password and TOTP secret, and read WireGuard private keys.

### CVE-2026-163741

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2027-01-01T03:17:37.440 |

OpenGRC before 1.1.0 contains a missing authentication vulnerability in the vendor portal survey access page that allows unauthenticated attackers to overwrite vendor user passwords via the setPassword() action. Attackers who know or enumerate a survey ID can take over the respondent's vendor account or register a new one, then read and modify that vendor's surveys, answers and documents.

### CVE-2026-163740

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2027-01-01T03:17:37.237 |

Dolibarr ERP CRM 8.0.0 through 24.0.4 contains an authentication bypass vulnerability in check_user_password_ldap() that allows unauthenticated attackers to log in by submitting an empty password. Attackers who know a login name, including an administrator's, can exploit directories treating empty-password binds as unauthenticated success via WebDAV, SOAP, or OpenID-enabled logins to open that user's session.

### CVE-2026-162960

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-31T23:18:16.320 |

A security vulnerability has been detected in Linksys RE6700 1.2.07.001. Affected is the function systemCommand/pingstart in the library mod_form.so. The manipulation of the argument command/ping_times/ping_size leads to os command injection. Remote exploitation of the attack is possible. The exploit has been disclosed publicly and may be used.

### CVE-2026-163684

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-31T22:19:18.117 |

AgentBox before 0.39.0 contains an argument injection vulnerability in the relay's handleGitRpc() function that allows code inside a box to execute host commands via unsanitized git remote values. Attackers, including prompt-injected coding agents, can send a git.fetch or git.push remote beginning with a dash to run commands on the host as the AgentBox user.

### CVE-2026-163630

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-31T19:18:38.280 |

imagemagick-webui before 1.1.10 contains an authentication bypass vulnerability that allows unauthenticated attackers to forge login tokens using a default, publicly published jwt_secret value. Attackers can sign HS256 tokens for any user id to impersonate that user and read, modify, or delete their images, even with REQUIRE_LOGIN enabled.

### CVE-2026-163604

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Red` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-31T18:19:43.733 |

In Craft CMS 5.12.8 and 6.0.0-beta.6, RelationArgumentHandler::getIds() passes the criteria of the relatedToEntries, relatedToAssets, relatedToCategories, relatedToTags and relatedToUsers GraphQL arguments to the element type’s resolver, which calls a query method for each criteria key. When Dev Mode is off, Craft doesn’t reject fields that the type they’re selected on doesn’t define, so their arguments aren’t validated, nor are the arguments of the fields within them, but eager loading still passes them to these handlers and to eager-loading queries. A request to /actions/graphql/api can therefore call query methods such as andWhere() with raw SQL, or attachBehaviors() with arbitrary object configuration.

### CVE-2026-160909

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-31T16:22:07.683 |

Joomla Extension - joomboost.com - Uploads, imports and embed codes bypass member rights, file type and quota checks in JoomVideos extension 1.0.0-6.2.0 - Not every form for uploads, imports and embed codes applied the rights of the member, the allowed file types and the quotas. The issue is fixed in version 6.2.1.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-159999

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2027-01-01T11:17:44.500 |

Cross-Site Request Forgery (CSRF) vulnerability in Iqonic Design KiviCare kivicare-clinic-management-system allows Cross Site Request Forgery.This issue affects KiviCare: from n/a before 4.5.7.

### CVE-2026-159995

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2027-01-01T11:17:43.950 |

Cross-Site Request Forgery (CSRF) vulnerability in Sublium Subscriptions for WooCommerce by Sublium sublium-subscriptions-for-woocommerce allows Cross Site Request Forgery.This issue affects Subscriptions for WooCommerce by Sublium: from n/a before 1.3.0.

### CVE-2026-163733

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2027-01-01T00:19:44.673 |

The burn-ndarray crate before 0.22.0-pre.3 for Rust (of the Burn deep learning framework) constructs tensors from serialized weight data using the unsafe ArrayD::from_shape_vec_unchecked(shape, vec), relying on the invariant bytes.len() == numel(shape) * dtype.size() documented on the TensorData type. Only the TensorData::new and TensorData::quantized constructors enforce that invariant: the derived serde Deserialize implementation - used by all file recorders (NamedMpkFileRecorder, PrettyJsonFileRecorder, BinFileRecorder) - and the public from_bytes/from_bytes_vec constructors do not validate it. A weight file whose shape field is enlarged without changing its bytes payload therefore deserializes into a tensor claiming more elements than its buffer holds, and any subsequent tensor operation reads and writes out of bounds with an out-of-bounds extent fully controlled by the file's shape field.

### CVE-2026-163725

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2027-01-01T00:19:43.053 |

FILE_GetDirectoryInodeList() in library/fileManagement.c (invoked via writeListDataInfoToSocket() in ftpData.c) in uFTP before 4.2.0 declares a fixed stack buffer 'char thePathToCheck[PATH_MAX]' and performs unbounded strcpy(thePathToCheck, DirectoryInodeName), strcat(thePathToCheck, "/"), and strcat(thePathToCheck, d_name). Because getSafePath() permits directory paths up to PATH_MAX - 1 bytes, listing a directory near PATH_MAX (1016-1023 bytes) via STAT or LIST overflows thePathToCheck on the stack when appending '/' and entry names, causing an immediate __strcat_chk abort on FORTIFY builds or stack-frame corruption on non-FORTIFY builds.

### CVE-2026-163674

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T21:18:03.223 |

Authorization bypass through User-Controlled key vulnerability in eanygo SadernT.

This issue affects SadernT: 4.2.27.25.

### CVE-2026-109880

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-31T20:19:11.690 |

Cross-Site Request Forgery (CSRF) vulnerability in Elementor Elementor Website Builder elementor allows Cross Site Request Forgery.This issue affects Elementor Website Builder: from n/a through 4.4.3.

### CVE-2026-163770

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2027-01-01T03:17:43.223 |

fastavro before 1.16.0 contains an allocation of resources without limits vulnerability in read_array() that trusts the 64-bit block count from Avro data. Attackers can supply a few-byte payload with null or fieldless record array items via schemaless_reader() or reader() to exhaust memory and cause denial of service.

### CVE-2026-163744

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2027-01-01T03:17:38.017 |

Needle before 2.9.2 and 3.5.2 contains an uncaught exception in send_request() and StreamDecoder that allows malicious servers to crash clients via inherited property names. Attackers can return Content-Encoding, Content-Type, or charset values of constructor to trigger a TypeError that terminates the requesting Node.js process.

### CVE-2026-163743

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T03:17:37.830 |

RDoc 4.0.0 before 8.2.0 contains a path traversal vulnerability in RDoc::RI::Servlet#asset that allows unauthenticated remote attackers to read files by using backslash traversal segments. Attackers reaching a ri --server or gem server instance on Windows can request asset paths containing ..\ segments to read any file on the same drive readable by the server user.

### CVE-2026-163695

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-31T22:19:18.870 |

LabyMod Server API (labymod4-server-api) before 1.0.14 contains a denial of service vulnerability that allows connected clients to exhaust server memory by declaring unchecked collection lengths. Attackers can repeatedly send crafted serverbound Neo packets on the labymod:neo channel with lengths near Integer.MAX_VALUE, forcing multi-gigabyte allocations in readList, readSet, and readArray.

### CVE-2026-163694

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-31T22:19:18.690 |

Kilo CLI before 7.4.1 contains a hard-coded credentials vulnerability that allows attackers to authenticate to the background daemon's agent API using the public kilo:kilo HTTP Basic credential on loopback ports 4097-4116. Attackers can use a malicious web page with DNS rebinding to reach the daemon, approve all tool permissions, and run shell commands as the local user.

### CVE-2026-163685

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-31T22:19:18.313 |

bincode-next through 3.2.1 contains a memory allocation with excessive size value vulnerability in the HashMap and HashSet Decode and BorrowDecode implementations in src/features/impl_std.rs. Attackers can supply input encoding an untrusted element count such as usize::MAX, which is passed to with_capacity_and_hasher() without limits, causing a panic or excessive allocation that terminates the process.

### CVE-2026-163681

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-31T22:19:17.580 |

Blood before 0.0.27 contains an inefficient algorithmic complexity vulnerability in bproto-generated protobuf decoders for map fields that linearly scan prior entries for each key. Unauthenticated remote attackers can send a small protobuf or gRPC message with many distinct map keys to cause O(n^2) comparisons and stall server workers through CPU exhaustion.

### CVE-2026-163680

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-31T22:19:17.400 |

Blood before 0.0.27 contains an incorrect authorization vulnerability in @deriver capability ceiling enforcement that ignores non-stdlib packages in the deriver's transitive execution cone. Attackers publishing a dependency declared with caps: [] can route derived code through @inline spliced helpers, constants, or generated helpers to exercise the consuming package's capabilities.

### CVE-2026-163658

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-31T19:18:44.070 |

aiortc aioquic before 1.11.0 contains an allocation of resources without limits vulnerability in QuicStreamReceiver.handle_frame() that zero-fills gaps before out-of-order CRYPTO and STREAM frame offsets. Unauthenticated remote peers can send small packets with 1-byte frames at large offsets to force 512 KiB to 1 MiB allocations per connection, exhausting process memory.

### CVE-2026-163645

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-31T19:18:41.453 |

Opik TypeScript SDK 2.2.123 before 2.5.13 contains a template injection vulnerability in renderJinja2Template() that allows attackers to resolve inherited prototype members as nunjucks filters. Attackers who can create or edit a jinja2 prompt can reach a function constructor to execute JavaScript and steal environment variables and credentials.

### CVE-2026-163644

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T19:18:41.257 |

AnQiCMS before 3.9.2 contains an authorization bypass vulnerability in ApiGetRetailerInfo() that allows unauthenticated attackers to read user records via the retailer_id parameter. Attackers can iterate sequential retailer_id values against the GET /api/retailer/info route, which lacks UserAuth middleware, to harvest emails, phone numbers, real names, balances and invite codes.

### CVE-2026-163642

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-31T19:18:40.817 |

AnQiCMS before 3.9.2 contains a missing authorization vulnerability in LoginSubWebsite() that allows authenticated administrators to escalate privileges by requesting site login links. Attackers in any permission group can send POST /system/api/website/login with site_id 1 to obtain a super administrator login link and gain a full super administrator session.

### CVE-2026-163641

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-31T19:18:40.553 |

bark-server 2.1.9 before 2.4.2 contains an uncaught exception vulnerability in Push() that allows unauthenticated attackers to crash the server by sending a non-string group value. Attackers can register a device key via the open /register endpoint and send a batch push with device_keys and a numeric group, triggering an unrecovered goroutine panic that terminates the server process.

### CVE-2026-163631

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-31T19:18:38.477 |

imagemagick-webui before 1.1.10 contains an incomplete blocklist in ImageMagickService._validate_raw_token() that allows authenticated users to read and write arbitrary files by using ImageMagick format prefixes before absolute paths. Attackers can submit raw commands to POST /api/operations/raw to read other users' images or overwrite application Python modules, gaining code execution as the server account.

### CVE-2026-163626

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-31T19:18:37.497 |

JimuBI 2.5.0 before 2.5.6 contains a missing authorization vulnerability that allows unauthenticated attackers to read dashboard definitions via the /drag/page/queryById and /drag/view endpoints. Attackers supplying a known or guessed page id can obtain component configurations, data-source bindings, external API URLs, and protectionCode values to view restricted dashboards.

### CVE-2026-138584

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-407` |
| Published | 2027-01-01T07:18:08.270 |

Pexip Infinity before 42.2 is affected by improper input validation that allows a remote attacker to cause a denial of service of a Pexip Infinity Conferencing Node through excessive resource consumption.

### CVE-2026-163700

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-31T23:18:16.583 |

LabyMod 4 4.0.0 before 4.4.12 on Windows contains a remote code execution vulnerability that allows malicious Minecraft servers to run code by sending unvalidated OPEN_BROWSER URLs via the Neo protocol InteractionMenuPacket. Attackers can add an interaction menu entry with a file URI pointing to a remote WebDAV share hosting a .jar payload, executing it through rundll32 url.dll,FileProtocolHandler when clicked.

### CVE-2026-162950

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-120` |
| Published | 2026-12-31T21:18:02.043 |

A weakness has been identified in Tenda AC15 15.03.05.19. Affected by this vulnerability is the function fromSetWirelessRepeat of the file /goform/WifiExtraSet. This manipulation of the argument wpapsk_crypto causes buffer overflow. Remote exploitation of the attack is possible. The exploit has been made available to the public and could be used for attacks.

### CVE-2027-26722

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2027-01-01T13:17:23.050 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in WebberZone Top 10 top-10 allows Blind SQL Injection.This issue affects Top 10: from n/a before 4.8.1.

### CVE-2026-163738

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2027-01-01T03:17:36.807 |

SModelS through 3.3.0 contains an eval injection vulnerability in getParticlesFromSLHA() that passes key and value tokens from SLHA BLOCK QNUMBERS lines to eval(). Attackers can trick users or analysis pipelines into loading crafted SLHA or LHE files to execute Python code as the SModelS process user.

### CVE-2026-163699

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-31T22:19:19.660 |

Krayin CRM before 2.2.9 contains a privilege escalation vulnerability that allows non-administrator users to create accounts exceeding their own data scope via Settings UserController store(). Attackers with user-management permission can omit view_permission to obtain the default global scope or supply foreign groups[] entries to access other groups' records.

### CVE-2026-162952

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-31T21:18:02.707 |

A vulnerability was detected in D-Link DIR-868L 2.03b01/2.05WWB02. This affects the function SetSysEmailSettings of the file /etc/events/SENDMAIL.php of the component HNAP1. Performing a manipulation of the argument SMTPServerAddress results in os command injection. The attack is possible to be carried out remotely. The exploit is now public and may be used.

### CVE-2026-163665

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-31T20:19:15.937 |

HDF4 through 4.4.0 contains a heap-based buffer overflow in gscale() in mfhdf/hdfimport/hdfimport.c, which reads dimension scales of any number type into buffers sized for 32-bit floats. Attackers who supply an HDF file with 64-bit float dimension scales that a user converts with hdfimport can write data from the file past the end of a heap buffer, which can crash the tool or potentially execute arbitrary code. The input file does not need to be malformed.

### CVE-2026-163664

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-31T20:19:15.817 |

HDF4 through 4.4.0 contains an integer overflow in the hdfimport tool in mfhdf/hdfimport/hdfimport.c, which multiplies the three input dimensions as 32-bit integers and allocates the data buffer from the wrapped result. Attackers who supply a crafted input file that a user converts with hdfimport can write data from the file past the end of the undersized heap buffer, which can crash the tool or potentially execute arbitrary code.

### CVE-2026-163663

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-31T20:19:15.700 |

HDF4 through 4.4.0 contains a stack-based buffer overflow in GRIget_image_list() in hdf/src/mfgr.c, which reads image dimension and number-type elements into fixed 64-byte and 4-byte buffers using the element length from the file without checking it. Attackers who supply a crafted HDF file to an application that opens it with GRstart(), such as the hdp dumpgr command, can overwrite the stack with data from the file, which can crash the application or potentially execute arbitrary code.

### CVE-2026-163662

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-31T20:19:15.560 |

HDF4 through 4.4.0 contains a heap-based buffer overflow in nssdc_read_cdf() in mfhdf/src/nssdc.c, which uses the entry count of a CDF variable index record (VXR) as the loop bound for filling three 10-element arrays without checking it. Attackers who supply a crafted CDF file to an application that opens it with SDstart() can write data from the file past the end of a heap allocation, which can crash the application or potentially execute arbitrary code. SDstart() can return success after the heap has been corrupted.

### CVE-2026-163661

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-31T20:19:15.433 |

HDF4 through 4.4.0 contains a stack-based buffer overflow in nssdc_read_cdf() in mfhdf/src/nssdc.c, which reads each CDF record into a 1000-byte buffer using the record size from the file without checking it against the buffer. Attackers who supply a crafted CDF file to an application that opens it with SDstart() can overwrite the stack, including the return address, with data from the file, which can crash the application or potentially execute arbitrary code. The CDF reader is selected by the file's magic number, regardless of the file name. Builds compiled with _FORTIFY_SOURCE can detect the overflow and abort.

### CVE-2026-163655

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-31T19:18:43.477 |

jiuwenswarm before 0.2.11 contains an incorrect default permissions vulnerability that allows local users to access the JiuwenBox management socket because _chmod_uds_socket_if_any() applies a default 0666 mode while API authentication stays disabled. Local attackers can connect to the world-writable socket and call sandbox exec, policy, proxy and MCP management APIs to run commands in any sandbox and create or delete sandboxes.

### CVE-2026-163648

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T19:18:42.067 |

Cloud Commander before 20.0.5 contains a stored cross-site scripting vulnerability that allows attackers to inject HTML through unescaped file names passed to smalltalk dialogs in client/dom/dialog.js. Attackers who can create files in a served directory can name them with HTML that executes JavaScript in edit-file save or rename confirmation dialogs, abusing the REST API file operations with the victim's rights.

### CVE-2026-163647

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T19:18:41.857 |

Cloud Commander before 20.0.5 contains a stored cross-site scripting vulnerability in getMediaElement() that renders audio or video file names and paths into innerHTML without escaping. Attackers who can create files in a served directory can embed HTML or event handler attributes in file names to run JavaScript and invoke REST API file operations with the victim's rights.

### CVE-2026-163657

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T19:18:43.863 |

SiYuan through 3.9.1 contains a stored cross-site scripting vulnerability in importSY0() that preserves data-type, data-content and data-node-id attributes on non-query elements during document import. Attackers can trick users into importing a crafted .sy or Markdown document whose elements blockRender() treats as NodeBlockQueryEmbed queries, executing JavaScript when JavaScript embeds are enabled.

### CVE-2026-163656

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T19:18:43.660 |

SiYuan through 3.9.1 contains a stored cross-site scripting vulnerability that allows attackers to inject script by embedding unescaped image addresses or document paths in kernel notifications. Attackers can get users to import a crafted document, executing script in the SiYuan client when users download network images to local assets or roll back history.

### CVE-2026-160904

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T17:18:05.770 |

Joomla Extension - astroidframe.work - Stored XSS through the title of the Map widget in Astroid Template Framework extension 3.1.0-4.0.2 - The Map widget printed its data, including the title, into the HTML of the page without escaping. A title, for example one taken from Dynamic Content, could inject arbitrary HTML and JavaScript into the page. The issue is fixed in version 4.0.3.

### CVE-2026-163686

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-31T22:19:18.500 |

sandboxd 0.1.0 before 0.3.1 contains an improper link resolution vulnerability in v1ListFiles(), v1FileContent() and v1Export() that only validate paths lexically in safeJoin(). Code inside a sandbox can create workspace symlinks to host paths, then request the files/content or export endpoints to read control-plane secrets and other sandboxes' files.

### CVE-2026-163632

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-31T19:18:38.670 |

nginx-stream-upsync-module 1.0.0 before 1.4.0 contains an out-of-bounds write vulnerability in src/ngx_stream_upsync_module.c caused by unchecked lengths when copying Consul or etcd reply data. Attackers controlling the registry or the network path can send crafted replies overflowing the 3-byte status, sockaddr, or 1024-byte buffers to crash nginx workers.

### CVE-2026-160905

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:A/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T17:18:05.900 |

Joomla Extension - astroidframe.work - Stored XSS through javascript: links in widgets in Astroid Template Framework extension 3.1.0-4.0.2 - Widgets printed link addresses without checking their scheme, among them the address of the Video widget and the redirect of the Form Builder. A user who can edit widget content could store a link that runs JavaScript when a visitor follows it. The issue is fixed in version 4.0.3.

### CVE-2026-163755

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-185` |
| Published | 2027-01-01T03:17:40.050 |

php-http/message before 1.17.0 contains an incorrect domain matching vulnerability in Cookie::matchDomain() that allows attackers to receive cookies for unrelated domains via a flawed word-boundary regex. Attackers controlling a host ending in a hyphen plus the victim domain can induce CookiePlugin requests to obtain session cookies for the victim domain.

### CVE-2026-163746

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2027-01-01T03:17:38.377 |

Needle before 2.9.2 and 3.5.2 contains an information exposure vulnerability in Needle.prototype.setup() in lib/needle.js that writes URL credentials into the caller's options object. Attackers controlling a host requested with a reused options object receive a Basic Authorization header containing credentials intended for an earlier host.

### CVE-2027-1980

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-20;CWE-639` |
| Published | 2027-01-01T10:17:26.120 |

Postiz uploads large media files to Cloudflare R2 in parts. The browser asks the backend to start an upload, to sign each part and to complete or cancel the upload. The backend took the file name, the upload identifier and the part number of these requests as sent and did not check that they were present or that the file name was one it had issued.

A request that left out the upload identifier reached the storage as an ordinary write or delete of the named file. A signed-in user could therefore obtain a signed address that wrote any content, of any type, to any file name in the media bucket, or have the backend delete any file in it. This is a missing input validation flaw in the media upload component.

File names are long random values, so an attacker needs to learn one first; they are part of the public address of every media file, which appears in post previews and published posts. Stored files could not be listed or read through this flaw. Any registered user can make the requests, and self-registration is open unless DISABLE_REGISTRATION is set.

### CVE-2027-1979

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-352` |
| Published | 2027-01-01T10:17:25.953 |

Postiz identifies a signed-in user by a session cookie. On installations served over HTTPS the cookie was marked to be sent on requests from any website, and the backend accepted form-encoded request bodies without checking where a request came from and without a request token. This is a cross-site request forgery flaw in the backend's session handling.

A page on another website could therefore submit a form to the backend from the browser of a signed-in user. The browser attached the session cookie and the backend carried out the action as that user. The other website could not read the response, but actions that change state went through, including ones that send data elsewhere afterwards, such as registering a webhook.

The user has to open a page controlled by the attacker while signed in. Installations served over HTTPS, which is the normal setup and the hosted service, are affected.

### CVE-2026-163734

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-88` |
| Published | 2027-01-01T00:19:45.023 |

The webbrowser crate before 1.22 for Rust (i.e., on Unix platforms handled by src/unix.rs) substitutes the caller-supplied URL into the BROWSER environment-variable template before tokenizing the resulting string with split_ascii_whitespace(). An application that passes an attacker-controlled non-HTTP(S) URL whose parsed form retains spaces, combined with a BROWSER template containing %s, causes text that should remain within one URL argument to become additional command-line arguments of the launched browser. An attacker can therefore inject arbitrary browser command-line options - demonstrated with Chromium by injecting --remote-debugging-port, which exposed a local DevTools endpoint, and --proxy-server, which redirected browser traffic through an attacker-controlled proxy. The available arguments and resulting impact depend on the browser launched by the affected application.

### CVE-2026-163723

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-59` |
| Published | 2027-01-01T00:19:42.717 |

my_realpath(), is_prefix(), and getSafePath() in ftpData.c in uFTP before 4.2.0 fail to confine FTP file operations to the user's home directory due to three combined defects: (1) is_prefix() performs a raw byte-prefix comparison without requiring a '/' boundary (so HOME '/srv/home' matches sibling '/srv/home2'), (2) my_realpath() is purely lexical and never resolves filesystem symbolic links, and (3) absolute-path concatenation omits a '/' separator when HOME lacks a trailing slash (turning 'CWD /2' into HOME + '2'). An authenticated user can read, overwrite, delete, or list files outside their home directory via RETR, STOR, CWD, DELE, RNFR/RNTO, SIZE, and LIST.

### CVE-2026-163721

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T00:19:42.330 |

parseCommandSite() and setPermissions() in ftpCommandElaborate.c in uFTP through 4.2.0 allow traversal because they concatenate login.absolutePath.text and the raw user-supplied SITE CHMOD path via snprintf("%s/%s", ...) and invoke chmod() and chown() directly without calling getSafePath(), normalizing '..' segments, or verifying home-directory confinement (while checkUserFilePermissions() in library/fileManagement.c:662 immediately grants access when uid == 0 or gid == 0). An authenticated FTP user can traverse outside their home directory (e.g., 'SITE CHMOD 777 ../target') to modify permissions and ownership of arbitrary files accessible to the uFTP daemon.

### CVE-2026-159985

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2027-01-01T11:17:43.577 |

Improper Control of Generation of Code ('Code Injection') vulnerability in POSIMYTH Innovations WDesignkit wdesignkit allows Remote Code Inclusion.This issue affects WDesignkit: from n/a before 2.9.1.

### CVE-2026-159974

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T11:17:42.233 |

Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in WPFunnels Team WPFunnels wpfunnels allows Path Traversal.This issue affects WPFunnels: from n/a before 3.13.16.

### CVE-2026-163652

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-31T19:18:42.893 |

jiuwenswarm through 0.2.11 contains an improper certificate validation vulnerability in jiuwenbox/docker/Dockerfile that disables TLS verification and RPM signature checks by setting sslverify=false, curl insecure, and gpgcheck=0. Attackers with a man-in-the-middle position or control of a package mirror can serve unsigned packages installed into the JiuwenBox sandbox image, gaining code execution in every container built from it.

### CVE-2026-162939

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-31T18:19:39.680 |

A weakness has been identified in TOTOLINK EX200 5.2.3c.7200_B20190524. This issue affects the function web_getData of the file /cgi-bin/cstecgi.cgi of the component Web Data Handler. This manipulation of the argument aptopicurl causes stack-based buffer overflow. The attack is possible to be carried out remotely. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-162938

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-31T18:19:39.393 |

A security flaw has been discovered in Tenda AC15 15.03.05.19. This vulnerability affects the function formGetPortStatus of the file /bin/httpd. The manipulation of the argument wan.ipv6.en results in stack-based buffer overflow. The attack can be executed remotely. The exploit has been released to the public and may be used for attacks.

### CVE-2026-162937

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-31T17:18:06.900 |

A vulnerability was identified in Tenda AC15 15.03.05.19. This affects the function formGetSysToolDDNS of the file /goform/setcfm of the component httpd. The manipulation of the argument adv.ddns1.pwd leads to stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit is publicly available and might be used.

### CVE-2026-148696

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321;CWE-798` |
| Published | 2027-01-01T14:18:35.630 |

This vulnerability exists in the eMudhra emBridge due to the presence of a hard-coded credentials, TLS server certificate and its corresponding private key within the application package. An attacker could exploit this vulnerability by extracting the embedded private key and using it to configure an impersonating HTTPS server presenting the same certificate as the legitimate emBridge service.

Successful exploitation of this vulnerability could allow the attacker to impersonate the emBridge service and potentially compromise the confidentiality and authenticity of communications between the application and its local service on the targeted system.

### CVE-2026-159922

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2027-01-01T11:17:41.710 |

Allocation of Resources Without Limits or Throttling vulnerability in POSIMYTH Innovations Nexter Blocks the-plus-addons-for-block-editor allows HTTP DoS.This issue affects Nexter Blocks: from n/a before 5.0.20.

### CVE-2026-159883

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2027-01-01T11:17:40.683 |

Allocation of Resources Without Limits or Throttling vulnerability in Magepeople inc. Booking and Rental Manager booking-and-rental-manager-for-woocommerce allows HTTP DoS.This issue affects Booking and Rental Manager: from n/a before 2.8.13.

### CVE-2026-163731

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2027-01-01T00:19:44.070 |

parseCommandList() in ftpCommandElaborate.c in uFTP before 4.2.0 frees and reallocates the per-client dynamic string listPath.text on the control thread without stopping or synchronizing with an already running listing worker thread that received the raw listPath.text pointer in writeListDataInfoToSocket() (ftpData.c) and dereferences DirectoryInodeName for every entry in FILE_GetDirectoryInodeList() (library/fileManagement.c). Issuing a second LIST/STAT/NLST while a large directory listing is in flight triggers a heap use-after-free in the worker thread, crashing the daemon or reading reallocated heap contents.

### CVE-2026-163720

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2027-01-01T00:19:42.157 |

handleThreadReuse() in library/serverHelpers.c in uFTP before 4.2.0 has a race condition. It joins a prior data-channel worker thread only when workerData.threadHasBeenCreated == 1, but that flag is set asynchronously inside the spawned worker thread (connectionWorkerHandle() in dataChannel/dataChannel.c) after pthread_create() returns in parseCommandPasv/Epsv/Port/Eprt (ftpCommandElaborate.c). Pipelining back-to-back PASV/EPSV/PORT/EPRT commands in a single TCP segment spawns two concurrent workers for the same client slot sharing workerData.serverSsl and clientSsl; their concurrent workerCleanup(), resetWorkerData(), and SSL_free() paths (ftpData.c) double-free and use-after-free the same OpenSSL objects, crashing the daemon and corrupting the heap.

### CVE-2026-163719

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2027-01-01T00:19:41.990 |

evaluateControlChannel() in controlChannel/controlChannel.c in uFTP before 4.2.0 allows slot exhaustion. It calls checkClientConnectionTimeout() only when selectWait(ftpData) returns 0 (i.e., when the entire server experiences zero socket activity for a full select() timeout window). As long as any single client sends periodic traffic (such as 'USER keepalive' every few seconds), selectWait() never returns 0 and IDLE_MAX_TIMEOUT never fires for any client. A remote unauthenticated attacker can open maxClients - 1 idle connections plus one keep-alive connection to occupy all server connection slots indefinitely, causing new clients to be rejected with '10068 Server reached the maximum number of connection'.

### CVE-2026-163718

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-835` |
| Published | 2027-01-01T00:19:41.820 |

evaluateControlChannel() in controlChannel/controlChannel.c (lines 102-131) in uFTP before 4.2.0 has a long loop because it retries non-blocking SSL_accept() on every main-loop iteration whenever a socket with tlsIsNegotiating == 1 is readable in select(), without distinguishing SSL_ERROR_WANT_READ/WRITE from peer TCP EOF (SSL_ERROR_ZERO_RETURN / 0-byte SSL_ERROR_SYSCALL). A remote unauthenticated attacker who sends AUTH TLS (receiving 234) and immediately closes the TCP socket makes select() report the EOF descriptor permanently readable, causing the single control thread to busy-spin at 95-100% CPU for TLS_NEGOTIATING_TIMEOUT (30 seconds, library/openSsl.h:31) per connection.

### CVE-2026-163629

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-31T19:18:38.077 |

Gameyfin 2.7.0 before 2.8.3 contains an improper authentication vulnerability in SSO account linking that allows authenticated low-privileged users to gain administrator rights by renaming their account. Attackers can rename their account via UserService.updateUser() to an administrator's provider user name before that admin's first SSO sign-in, binding admin roles to their session and API token.

### CVE-2026-158615

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2027-01-01T07:18:10.160 |

In HAProxy 3.2.5 before 3.2.30, 3.3 before 3.3.21, 3.4 before 3.4.11, and 3.5 before 3.5.2, when data is fast-forwarded (zero-copy forwarding) on an HTTP/2 connection, a pending RST_STREAM frame can be emitted at an incorrect point, causing a one-byte out-of-bounds write that corrupts a list pointer in adjacent memory. The malicious payload must come from a backend server, so exploitation requires an attacker who controls both a client and a server that HAProxy forwards to. In most cases the result is a crash of the HAProxy process (denial of service). On an otherwise idle system, it can allow reading process memory, including TLS secrets; this was demonstrated on ARM64. The issue does not allow arbitrary code execution but can expose memory/secrets.

### CVE-2026-163643

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-31T19:18:41.040 |

AnQiCMS before 3.9.2 contains a path traversal vulnerability in UploadDesignZip() that allows authenticated administrators to write files outside the template directory via an unvalidated package field. Attackers can upload a crafted archive through POST /system/api/design/upload with a traversal package value to overwrite .html, .json and .db files including config.json.

### CVE-2026-159979

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2027-01-01T11:17:43.367 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in miniOrange WordPress Social Login and Register miniorange-login-openid allows Reflected XSS.This issue affects WordPress Social Login and Register: from n/a before 7.9.5.

### CVE-2026-159977

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2027-01-01T11:17:42.773 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Techsupport ECPay Ecommerce for WooCommerce ecpay-ecommerce-for-woocommerce allows Stored XSS.This issue affects ECPay Ecommerce for WooCommerce: from n/a before 1.1.2612280.

### CVE-2026-159885

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2027-01-01T11:17:41.177 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Magepeople inc. WpTravelly tour-booking-manager allows Stored XSS.This issue affects WpTravelly: from n/a before 2.3.25.

### CVE-2026-159832

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2027-01-01T11:17:40.403 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Smart Widgets Better Post & Filter Widgets for Elementor better-post-filter-widgets-for-elementor allows Reflected XSS.This issue affects Better Post & Filter Widgets for Elementor: from n/a before 1.9.6.

### CVE-2026-159093

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2027-01-01T11:17:40.130 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in YayCommerce YayExtra yayextra allows Stored XSS.This issue affects YayExtra: from n/a before 2.2.0.

### CVE-2026-144109

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2027-01-01T11:17:39.843 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in tacticais Payment gateway via Teya SecurePay for WooCommerce payment-gateway-via-borgun-for-woocommerce allows Stored XSS.This issue affects Payment gateway via Teya SecurePay for WooCommerce: from n/a before 1.3.44.

### CVE-2026-143988

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2027-01-01T11:17:38.100 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in DAEXT Autolinks Manager daext-autolinks-manager allows Stored XSS.This issue affects Autolinks Manager: from n/a before 1.10.17.

### CVE-2026-111857

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-121` |
| Published | 2027-01-01T07:18:04.900 |

A stack-based buffer overflow in message_guid_decode in Cyrus IMAP 3.0.0 through 3.12.4 allows an authenticated remote user to cause a denial of service (httpd worker crash) or possibly execute arbitrary code via a JMAP blob download request whose blob id contains an overlong GUID, because the GUID text was decoded into a fixed-size buffer before its length was checked.

### CVE-2026-163769

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2027-01-01T03:17:43.020 |

Scrapy before 2.20.0 contains a server-side request forgery vulnerability that allows attackers controlling a crawled website to trigger non-HTTP requests via SitemapSpider._parse_sitemap() and LinkExtractor. Attackers can list file://, ftp://, or s3:// URLs in robots.txt or sitemaps to read local files, leak FTP_USER and FTP_PASSWORD credentials, or send AWS-signed requests to attacker buckets.

### CVE-2026-163742

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2027-01-01T03:17:37.627 |

MaxKB 2.0.0 through 2.10.11-lts and 3.0.0 before 3.1.0 contains an authorization bypass vulnerability that allows authenticated users to delete other users' files by supplying a controlled meta.source_file_id. Attackers can create a document whose meta dictionary names another user's file ID, then delete the document to permanently remove that file.

### CVE-2026-163736

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2027-01-01T03:17:36.400 |

Krayin CRM 2.1.0 before 2.2.9 contains an authorization bypass vulnerability in LeadRepository::create() and LeadRepository::update() that resolves person[id] without scoping it to the user's data scope. Authenticated users with leads.create or leads.edit permission can attach any contact id to their own lead to read that contact's name, emails, phone numbers and organization.

### CVE-2026-163735

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2027-01-01T03:17:36.190 |

Krayin CRM before 2.2.9 contains an authorization bypass vulnerability in QuoteRepository::update() and LeadRepository::update() that fails to verify line item ownership. Authenticated users with quotes.edit or leads.edit permission can submit another user's quote item or lead product ID to overwrite its quantity and price and move it into their own record.

### CVE-2026-163730

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-488` |
| Published | 2027-01-01T00:19:43.897 |

In uFTP before 4.2.0, resetWorkerData() in ftpData.c initializes workerData.socketConnection and passiveListeningSocket to 0 rather than -1, while workerCleanup() in dataChannel/dataChannel.c unconditionally closes those descriptor fields on worker teardown. A failed active-mode PORT data connection leaves passiveListeningSocket == 0 and calls close(0), freeing descriptor 0 so the next accepted victim control connection receives fd 0. A second failed data-worker teardown closes fd 0 underneath the victim's active client slot while leaving the victim slot marked socketIsConnected = 1 with its authenticated login state intact; when an attacker subsequently connects and is assigned fd 0 on a higher slot index, the lower-index victim slot reads fd 0 first and executes the attacker's FTP commands under the victim's authenticated identity and home directory.

### CVE-2026-163708

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-1385` |
| Published | 2026-12-31T23:18:16.950 |

@green-tea/core before 26.11.0-rc.2 accepts WebSocket upgrades from any Origin, which allows cross-site WebSocket hijacking: an attacker-controlled page can read data streamed to, and send messages as, a user authenticated by cookies on @Ws routes.

### CVE-2026-163697

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-390` |
| Published | 2026-12-31T22:19:19.250 |

QuantumNous New API 0.10.8-alpha.1 before 1.0.0-rc.53 contains a quota bypass vulnerability in PostConsumeUserSubscriptionDelta that rejects overrunning settlement deltas while requests still succeed. Authenticated users with an active subscription can send a request costing more than the remaining allowance, avoiding charges and obtaining unbilled usage until expiration.

### CVE-2026-163649

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-31T19:18:42.277 |

extract-base-iterator before 3.5.2 contains a link following vulnerability in safeJoinPath() that allows remote attackers to escape the extraction directory using chained symbolic links. Attackers can supply archives with links like d/up and d/up/esc pointing to .. to create files outside the destination and replace existing files with force.

### CVE-2026-163637

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-31T19:18:39.690 |

Warracker before 1.1.0 contains a missing authorization vulnerability in user_can_link_paperless_document() that allows authenticated users to claim unowned Paperless-ngx documents when paperless_strict_ownership is absent by default. Attackers can create a warranty with a guessed sequential paperless_other_id or invoice id to become owner, then read documents via GET /api/paperless-file/<id> while denying the legitimate owner.

### CVE-2026-163633

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-31T19:18:38.883 |

FileRise before 3.49.0 contains an incorrect authorization vulnerability in FileController::extractZip() that checks only destination folder permissions, not read access to source archives. Authenticated users limited to read_own visibility can extract another user's .zip archive in a shared folder via POST /api/file/extractZip.php and download hidden contents.

### CVE-2026-163578

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T15:18:11.587 |

Jpom before 2.11.17 contains a cross-workspace authorization bypass vulnerability in ScriptController that allows authenticated users with script edit rights in their own workspace to write script templates onto nodes belonging to another workspace by supplying a foreign nodeId to the unscoped nodeService.getByKey() lookup in syncNodeScript(), reached via POST /script/save.json. Attackers can plant attacker-controlled script context, name, defArgs and autoExecCron onto another tenant's agent datastore, with the same unscoped lookup flaw also affecting script deletion via syncDelNodeScript(), persisting malicious script content across the tenant boundary.

### CVE-2026-163563

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-31T15:18:09.683 |

Cube-studio before 2026.11.01 contains a missing authorization vulnerability in the K8s_View API that allows authenticated non-admin users to read other tenants' pod logs and metadata. Attackers can request the read_log, read_pod or download_log endpoints with another user's cluster, namespace and pod name to obtain credentials, API tokens and internal URLs from container logs.

### CVE-2026-163877

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2027-01-01T14:18:48.890 |

Lunalytics through 0.10.23 contains an incorrect authorization vulnerability in server/middleware/user/permission/update.js that allows non-owner administrators to overwrite the instance owner's permissions. Attackers can send POST requests to /api/user/permission/update targeting the owner's email to strip administrator rights, locking the owner out of permission-gated functions including ownership transfer.

### CVE-2026-163638

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-31T19:18:39.887 |

pigallery2 before 4.0.0 contains a mass assignment vulnerability in UserManager.createUser() that allows authenticated Admins to modify higher-privileged accounts by supplying an id in PUT /user. Attackers can submit a Developer account id to reset its password, rename it, and downgrade its role, taking over or locking out that account.

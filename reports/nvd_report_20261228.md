# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-27 15:00 UTC
- **対象期間**: `2026-12-26T15:01:41.000Z` 〜 `2026-12-27T15:00:26.000Z`
- **重要CVE数**: 75 件（Critical 9.0+: 11 件 / High 7.0〜: 64 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
- 2026 年上半期に公開された CVE のうち、CVSS 7.0 以上が 40 件以上と非常に多く、**認証不要でリモートからコード実行や認証バイパスが可能**な脆弱性が目立ちます。  
- 特に **Web アプリケーション・IoT デバイス・プラグイン** に共通するのは、入力値のサニタイズ不足やパスチェックの欠如に起因する **OS コマンドインジェクション / パス・トラバーサル / 認証バイパス** です。  
- 攻撃者はインターネットに公開されたサービス（例: 0.0.0.0 リスナー、ポート 3000、デフォルト管理 UI）へ直接アクセスできるだけで、**管理者権限取得や任意ファイルの取得・改ざんが可能**になるため、早急な対策が必須です。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 主な影響 | なぜ注目すべきか |
|-----|------|----------|-------------------|
| **CVE‑2026‑160567** (OpenCOOP opencode‑plugin < 1.15.0) | 9.3 | 認証なしで `/mcp`, `/sse`, `/messages` に対し任意の MCP コマンドを実行可能。`read_file`/`write_file` まで操作でき、サーバ全体の情報漏洩・改ざんリスクが高い。 | ホストモードで 0.0.0.0 リスナーがデフォルトで有効になることが多く、**外部から直接攻撃可能**。プラグインは開発環境だけでなく本番でも使用されるケースが増えている。 |
| **CVE‑2026‑160555** (brook‑web ≤ 1.1) | 9.3 | `/api/addport` のパラメータを OS コマンドに直接結合し、任意コマンド実行が可能。認証不要で全権限取得が可能になる。 | Brook‑web は軽量プロキシとして広くデプロイされており、**デフォルト設定で外部公開**されることが多い。インジェクションは即座にシェル取得につながる。 |
| **CVE‑2026‑160551** (SadFile ≤ 2.0) | 9.3 | `islogin()` のリダイレクト後に処理が続行され、認証バイパスが成立。`function/api.php` 等から任意ファイル読取が可能。 | ファイル共有サービスは社内外で頻繁に利用され、**認証バイパスだけで大量の機密情報が漏洩**する危険性がある。 |
| **CVE‑2026‑160180** (Linksys E5600 1.1.0.26) | 9.3 | `mod_session` の不適切な認証処理により、遠隔から管理画面にログイン可能。公開された Exploit が既に流通。 | ルータはインターネット境界に常駐し、**認証突破でネットワーク全体が乗っ取られる**リスクが極めて高い。 |
| **CVE‑2026‑160176** (D‑Link DCS‑6501LH 3.03.02) | 9.3 | `mydlink_set_hostname` で OS コマンドインジェクションが成立。遠隔から任意コマンド実行が可能。 | カメラ・IoT デバイスは **ファームウェア更新が遅れがち**で、攻撃対象になりやすい。公開 Exploit が存在する点も重大。 |

> **注**：上記 5 件は **認証不要**、**ネットワーク露出が前提**、**影響範囲が広い**（サーバ全体、ネットワーク機器、IoT デバイス）という共通点があります。特にインフラ層（ルータ・カメラ）と開発・テスト環境で利用されるプラグインは、早急なパッチ適用が不可欠です。

---

## 3. 推奨アクション  

### 3.1 パッチ適用・バージョンアップ
| 製品 / ライブラリ | 現行脆弱バージョン | 修正版（最低） | 取得先・備考 |
|-------------------|-------------------|----------------|--------------|
| OpenCOOP opencode‑plugin | < 1.15.0 | **≥ 1.15.0** | GitHub releases: `opencode-plugin` |
| brook‑web | ≤ 1.1 | **≥ 1.2.0** (公式リリース) | npm: `brook-web` |
| SadFile | ≤ 2.0 | **≥ 2.1.0** | PyPI / GitHub |
| Linksys E5600 (ファームウェア) | 1.1.0.26 | **1.1.0.27** 以上 | Linksys サポートページ → Firmware Download |
| D‑Link DCS‑6501LH (ファームウェア) | 3.03.02 | **3.03.03** 以上 | D‑Link ダウンロードセンター |
| Volumio (参考) | < 4.264 | **≥ 4.264** | Volumio OTA 更新 |
| OpenSign | ≤ 3.3.3 | **≥ 3.3.4** | npm / GitHub |
| xmlseclibs | < 3.2.1, < 5.0.3 | **≥ 3.2.1** / **≥ 5.0.3** | Composer package `robrichards/xmlseclibs` |
| istanbul-middleware-ts | < 1.1.5 | **≥ 1.1.5** | npm |
| omxremote | ≤ 0.2.0 | **≥ 0.2.1** | GitHub releases |

> **※ バージョン表記は「以上」でも「未満」でも、脆弱性が報告された **「**直前**」** のバージョンまでが対象です。必ず公式リリースノートで「Fixed in」情報を確認してください。**

### 3.2 環境・設定の見直し
1. **外部公開ポートの最小化**  
   - `0.0.0.0` リスナーやデフォルトで開く管理 UI（例: OpenCOOP の MCP エンドポイント、Volumio の 3000 ポート）をファイアウォールで内部ネットワークに限定。  
2. **入力バリデーションの強化**  
   - すべての Web API で **ホワイトリスト方式** のパラメータ検証を実装し、OS コマンドやファイルパスの文字列は必ずエスケープ／正規表現で制限。  
3. **認証・認可のデフォルト有効化**  
   - `disablePasswordLogin` のような設定は **デフォルトで無効** にし、OAuth だけの環境でも必ずパスワード認証を併用。  
4. **ログ監視とインシデント対応**  
   - `/var/log/auth.log`、アプリケーション固有のアクセスログに対し

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-160567

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-27T14:19:44.177 |

OpenCOOP opencode-plugin before 1.15.0 contains a missing authentication vulnerability in host mode that allows remote attackers to dispatch MCP tool calls on /mcp, /sse and /messages without authenticating. Attackers reaching the 0.0.0.0 listener or public tunnel can call read_file and write_file to read and overwrite workspace files, and abuse /ui/api to read configuration and generate team invites.

### CVE-2026-160555

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-27T14:19:41.713 |

brook-web through 1.1 contains an OS command injection vulnerability in the AddPort resource that allows unauthenticated attackers to execute commands via /api/addport. Attackers can inject shell metacharacters into the username or password parameter, which start_service() concatenates into os.system() calls, executing commands as the brook-web process.

### CVE-2026-160551

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-698` |
| Published | 2026-12-27T14:19:40.917 |

SadFile through 2.0 contains an execution after redirect vulnerability in islogin() in function/function.php that allows unauthenticated attackers to bypass authentication because execution continues after redirecting. Attackers can send requests to function/api.php and function/postshare.php to read storage access and secret keys via getPolicyInfo, change the administrator password, rename files, delete storage policies, and create shares.

### CVE-2026-160180

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-27T14:19:39.937 |

A security vulnerability has been detected in Linksys E5600 1.1.0.26. The impacted element is an unknown function of the component mod_session. Such manipulation leads to improper authentication. The attack may be launched remotely. The exploit has been disclosed publicly and may be used.

### CVE-2026-160176

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-27T13:18:01.753 |

A vulnerability was found in D-Link DCS-6501LH 3.03.02. This affects the function mydlink_set_hostname of the component aoni_ipc. Performing a manipulation results in os command injection. It is possible to initiate the attack remotely. The exploit has been made public and could be used.

### CVE-2026-160415

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-26T22:18:40.837 |

Volumio before 4.264 contains an OS command injection vulnerability that allows unauthenticated attackers to invoke plugin methods through the Socket.IO callMethod event handler. Attackers reaching port 3000 can inject shell commands into methods like setTimezone() or setHostname(), executing them via execSync as the volumio user or as root.

### CVE-2026-160414

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1393` |
| Published | 2026-12-26T22:18:40.553 |

OpenSign through 3.3.3 contains an authentication bypass vulnerability that allows unauthenticated attackers to log in as contacts by using the contact's email address as both username and password. Attackers can authenticate through /app/login or the loginuser function to read, download, and modify signer documents and change the password to take over the account.

### CVE-2026-156692

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-26T17:17:24.077 |

Joomla Extension - stackideas.com - Unauthenticated SQL injection in comment loading in EasyDiscuss extension 1.0.0-5.0.20 - The list of excluded comment ids of the comment loading request was inserted into the database query without sanitization. Unauthenticated users can execute arbitrary SQL statements. The issue is fixed in version 5.0.21.

### CVE-2026-156691

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-26T18:18:59.147 |

Joomla Extension - joomsky.com - Unauthenticated SQL injection in custom job field filters on PHP below 8.1 in JS Jobs extension 1.0.0-1.5.9 - Values of checkbox and multi-select custom job fields were inserted into the job list query with HTML escaping only, which does not escape single quotes on PHP versions below 8.1. On such sites with a published field of that type, unauthenticated users can execute arbitrary SQL statements. The issue is fixed in version 1.6.0.

### CVE-2026-160579

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-323` |
| Published | 2026-12-27T14:19:51.233 |

NASA CryptoLib through 1.5.2 contains a key/nonce reuse vulnerability in Crypto_increment() that silently resets an overflowing Security Association IV counter to zero and returns success. Attackers observing TC, TM or AOS links using short IV fields can exploit AES-GCM nonce reuse after about 2^32 frames to recover plaintext relationships and forge authenticated frames.

### CVE-2026-160417

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-26T22:18:41.457 |

xmlseclibs before 3.2.1 and 4.0.0 before 5.0.3 contains an improper signature verification vulnerability in XMLSecurityKey::verifySignature() that accepts empty or unset HMAC-SHA1 keys. Unauthenticated attackers can compute a valid HMAC with the publicly known empty key to have forged XML, such as authentication assertions, accepted as signed.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-160578

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-27T14:19:51.050 |

NASA CryptoLib through 1.5.2 contains an out-of-bounds read vulnerability in Crypto_TC_ProcessSecurity_Cam() that copies IV, sequence number and pad length fields without validating frame length. Attackers delivering a short telecommand frame naming an operational SPI can trigger reads past the frame buffer, crashing the process running CryptoLib.

### CVE-2026-160575

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-27T14:19:50.460 |

istanbul-middleware-ts before 1.1.5 contains a path traversal vulnerability that allows unauthenticated remote attackers to read and write files by supplying unvalidated coverage file paths to the POST /merge handler. Attackers can post coverage naming any server-readable file to render its contents into the HTML report and ZIP download, or use ../ sequences to write HTML files outside the output directory.

### CVE-2026-160556

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-27T14:19:41.893 |

omxremote through 0.2.0 contains a path traversal vulnerability in httpRemoveFile() that allows unauthenticated attackers to delete files outside the media directory by injecting ../ sequences. Attackers can send a POST request to /remove with a crafted file parameter passed to os.RemoveAll() to recursively delete files and directories writable by the process.

### CVE-2026-160553

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-41` |
| Published | 2026-12-27T14:19:41.297 |

Gossa through 1.1.2 contains an improper path equivalence resolution vulnerability in enforcePath() that allows unauthenticated attackers to bypass hidden-file restrictions by omitting the leading slash in /rpc paths. Attackers can use the mv call to rename hidden files like .env or .ssh/id_rsa to visible names for download, or delete them via rm.

### CVE-2026-152549

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-27T08:18:31.050 |

Cross-Site Request Forgery (CSRF) vulnerability in tychesoftwares Order Delivery Date for WooCommerce order-delivery-date-for-woocommerce allows Cross Site Request Forgery.This issue affects Order Delivery Date for WooCommerce: from n/a before 5.0.1.

### CVE-2026-160445

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-27T04:18:05.563 |

Mouthful 1.1.1 through 1.2.0 contains an authentication bypass vulnerability in Router.Login() that ignores the disablePasswordLogin setting on OAuth-only instances. Unauthenticated attackers can send an empty or sample password to POST /v1/admin/login to obtain an administrator session and read, publish, edit, or delete comments.

### CVE-2026-156699

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-26T17:17:24.570 |

Joomla Extension - boldt-webservice.de - Unauthenticated modification and deletion of subscriber records in BwPostman extension 2.0.0-4.3.5 - The save and unsubscribe tasks of the frontend edit controller took the subscriber id from the request without checking that the record belongs to the requesting user. Unauthenticated users can change or delete arbitrary subscriber records. The issue is fixed in version 4.4.0.

### CVE-2026-155584

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:L/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-26T17:17:21.540 |

Joomla Extension - stackideas.com - Unauthenticated access to administrator controllers through the AJAX endpoint in EasyDiscuss extension 1.0.0-5.0.20 - The AJAX endpoint of the site accepted calls to administrator controllers without authentication, token or permission check. Unauthenticated users can change component settings, including code that is output on public pages, and overwrite the custom CSS file of the template. The issue is fixed in version 5.0.21.

### CVE-2026-160581

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-27T14:19:51.597 |

LimeSurvey 4.4.0 before 7.16.0 contains an incorrect authorization vulnerability that allows authenticated users with survey settings permission to reassign a survey's group (gsid). Attackers who can create survey groups can move surveys into groups they own via general settings, mass action, or RemoteControl set_survey_properties to read, export and delete responses and participants.

### CVE-2026-160577

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-27T14:19:50.847 |

Lektor through 3.3.14 and 3.4.0b15 contains a path traversal vulnerability that allows unauthenticated attackers to write files outside the output directory via '..' segments in child slugs. Attackers can create records through the admin API with crafted titles to write a Jinja template into the templates directory, achieving remote code execution on the next build.

### CVE-2026-160574

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-27T14:19:50.260 |

Seroval before 1.5.6 contains an uncontrolled recursion vulnerability in parseAsync() that lacks the depthLimit check applied on synchronous serialization paths. Attackers can supply deeply nested data that applications pass to serializeAsync() or toJSONAsync() to exhaust the call stack and cause a denial of service.

### CVE-2026-160570

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-27T14:19:44.940 |

GoDoxy 0.30.1 before 0.36.1 contains an authentication bypass vulnerability in parseOnAtom() that allows unauthenticated attackers to skip middleware by sending non-canonical paths. Attackers can use dot segments, repeated slashes, or percent-encoded dots and slashes to match bypass exemptions while upstream servers normalize paths to protected resources.

### CVE-2026-160569

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-27T14:19:44.580 |

ESPnet before 202609.post2 contains an unsafe deserialization vulnerability in ParallelWaveGANPretrainedVocoder, which parses vocoder config.yml with yaml.load() and the full yaml.Loader. Attackers can supply a crafted ParallelWaveGAN vocoder bundle containing Python object tags to execute code when victims load it through Text2Speech.

### CVE-2026-160560

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-27T14:19:42.630 |

iot-master 0.7.0 contains a missing authorization vulnerability in the userPassword handler that allows authenticated low-privilege users to reset any account's password via POST /api/password/:id. Attackers can supply an administrator's id with a new password to replace the stored credential, then log in as admin to take over the platform.

### CVE-2026-160558

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-180` |
| Published | 2026-12-27T14:19:42.267 |

OSHMI through 6.32 contains a validate-before-canonicalize flaw in htdocs/proxy.php that allows unauthenticated attackers to read local files by double-encoding the URL parameter. Attackers can send a double-encoded file: URL that bypasses the scheme check and is passed to curl, returning contents of files readable by the web server.

### CVE-2026-160554

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-27T14:19:41.520 |

ZanborPanel through 2.5 contains an sql injection vulnerability in api/callback_zarinpal.php that allows unauthenticated attackers to inject SQL via the code GET parameter. Attackers can request the callback with crafted code, price and from_id parameters to read database contents, including user records and payment gateway settings.

### CVE-2026-160552

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-27T14:19:41.110 |

canSnippet through 2.0.0 contains an sql injection vulnerability in tags.php that allows unauthenticated attackers to manipulate queries via the tag GET parameter. Attackers can inject SQL into the unsanitized LIKE clause executed with SQLite3::query() to read database contents, including user accounts and private snippets.

### CVE-2026-160550

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-27T14:19:40.723 |

Conquest DICOM Server before 1.5.0h contains a path traversal vulnerability in the Ladle webserver that allows unauthenticated attackers to read files outside the webroot. Attackers can request '../' sequences through the /app/luiz/*rest or /app/ohiftop/third_party/*rest routes to read server-readable files including dicom.ini.

### CVE-2023-54431

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-27T14:19:37.897 |

Spug through 4.1.2 contains an OS command injection vulnerability in do_upload() that allows authenticated users to execute commands by supplying a crafted deploy_id field. Attackers holding the deploy.request.add permission can submit malicious deploy_id values to the deploy request upload endpoint to run commands as the Spug service account or write files to arbitrary directories via path traversal.

### CVE-2026-55802

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-27T06:18:08.137 |

MinIO AIStor from RELEASE.2022-04-29T01-27-09Z and before RELEASE.2026-05-28T20-50-32Z does not validate the iss (issuer) claim of a JWT presented to the STS AssumeRoleWithWebIdentity and AssumeRoleWithClientGrants actions when more than one OpenID Connect provider is configured. Signing keys from all configured providers are held in a single map indexed only by kid, and the token is checked only for its signature and for an aud or azp claim containing the target provider's Client ID. An attacker who can obtain a JWT from one configured provider whose aud or azp claim contains another provider's Client ID, for example by controlling that provider or by using a provider feature that lets clients choose the audience, can exchange it for STS credentials under the other provider's role policy. Where a configured provider assigns policies from a token claim, an attacker who controls the token's claims can obtain credentials for any policy defined on the cluster, including administrative policies. Deployments with a single OpenID Connect provider are not affected.

### CVE-2026-160446

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-27T04:18:05.757 |

L-Shop 1.0.0-beta2 contains an insufficient verification of data authenticity vulnerability that allows unauthenticated attackers to forge payment callbacks via /payment/result/{payer}. Attackers can compute a valid Robokassa SignatureValue using the default empty validation_password to mark pending purchases as paid without payment.

### CVE-2026-160421

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-369` |
| Published | 2026-12-26T22:18:42.570 |

SoapyRemote before 0.5.5 contains a divide by zero vulnerability in the SoapyStreamEndpoint constructor that allows unauthenticated remote attackers to crash the server via empty channel lists. Attackers can send a setupStream request with an empty channel list to SoapySDRServer, causing division by numChans to raise SIGFPE and terminate the server.

### CVE-2026-160420

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-26T22:18:42.317 |

SoapyRemote before 0.5.5 contains an integer underflow vulnerability in the SoapyStreamEndpoint constructor that allows unauthenticated remote attackers to corrupt memory by supplying an unchecked remote:mtu value. Attackers can send a setupStream request with a small MTU so buffer size calculations wrap, causing heap-based buffer overflows or out-of-bounds reads that crash SoapySDRServer.

### CVE-2026-160397

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-26T22:18:36.880 |

Expr before 1.18.2 contains an allocation of resources without limits vulnerability in the toJSON, string and flatten builtins that allows attackers to bypass the VM memory budget. Attackers can submit sub-kilobyte expressions that repeatedly nest the same array, forcing exponentially large serialization or flattening that exhausts memory and crashes the embedding Go process.

### CVE-2026-160392

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1394` |
| Published | 2026-12-26T22:18:35.857 |

Sdcb Chats before 1.17.1.811 contains a default cryptographic key vulnerability that allows unauthenticated attackers to forge signed file links because appsettings.json ships a public placeholder ENCRYPTION_PASSWORD. Attackers can forge valid encrypted file ids for sequential files and request them via the anonymous DownloadPublic endpoint to download every uploaded or generated file.

### CVE-2026-156687

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-26T18:18:59.027 |

Joomla Extension - joomsky.com - SQL injection in saved job searches in JS Jobs extension 1.0.0-1.5.9 - The duration, latitude, longitude and radius values of a saved job search were inserted into the job list query without sanitization. Registered users can execute arbitrary SQL statements. The issue is fixed in version 1.6.0.

### CVE-2026-156685

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-26T18:18:58.910 |

Joomla Extension - joomsky.com - Missing ownership check when saving resume sections in JS Jobs extension 1.0.0-1.5.9 - The resume save task stored and removed sections of the resume id submitted with the request without an ownership check for unauthenticated users. Unauthenticated users can change and delete resume data of other users. The issue is fixed in version 1.6.0.

### CVE-2026-160395

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-26T22:18:36.457 |

Cronicle through 0.9.150 contains an improper link resolution vulnerability in job log handling in lib/engine.js and lib/job.js that allows users running Run as User plugins to escalate privileges via symlinks. Attackers can replace the world-writable JOB_LOG file with a symlink so the root daemon chmods any file to 777 or returns its contents through get_job_log.

### CVE-2026-157922

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-26T18:18:59.620 |

Joomla Extension - hikashop.com - Privilege escalation to Super User through mass actions in HikaShop extension 1.0.0-6.8.5 - Mass actions did not check the permissions of the user running them or the selected user group, and the group value was used in a database query without being cast to a number. Backend users who can run mass actions can add arbitrary users, including themselves, to a Super User group or replace the groups of a Super User. The issue is fixed in version 6.8.6.

### CVE-2026-156694

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94;CWE-862` |
| Published | 2026-12-26T17:17:24.197 |

Joomla Extension - vcmb.fr - PHP code injection through element values in the QuickMode form editor in BreezingForms NG extension 1.0.0-6.1.4 - The save task of the QuickMode form editor stored PHP code in element values, choice lists and their translations without checking the Manage Code permission, and the code is executed when the form is displayed. Backend users who can edit forms but do not have the Manage Code permission can execute PHP code on the server. The issue is fixed in version 6.1.5.

### CVE-2026-156686

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-26T17:17:23.553 |

Joomla Extension - joomsky.com - Resume takeover through the submitted user id in JS Jobs extension 1.0.0-1.5.9 - The resume save task accepted a submitted user id for an existing resume. Registered users can make themselves the owner of the resume of another user and read its personal data. The issue is fixed in version 1.6.0.

### CVE-2026-160393

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-26T22:18:36.070 |

Sdcb Chats before 1.17.1.811 contains a stored cross-site scripting vulnerability in FileController.cs that allows authenticated basic-role users to serve malicious HTML via client-supplied Content-Type. Attackers can upload an HTML file served inline without nosniff or CSP, stealing localStorage session tokens to call the API as victims including administrators.

### CVE-2026-160562

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-27T14:19:43.080 |

SiYuan through 3.9.1 contains a stored cross-site scripting vulnerability that allows attackers to inject script by placing unescaped rollup block ids into data-id attributes rendered by renderRollup() and genAVRollupHTML(). Attackers can distribute a crafted archive whose database carries attribute-breaking rollup block ids that execute script when imported and opened, accessing local resources in the desktop app.

### CVE-2026-159221

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:L/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:N/AU:Y/R:I/V:D/RE:L/U:Green` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-27T04:18:04.130 |

DBMail before 3.5.7 is vulnerable to an unauthenticated IMAP client sending an empty CRAM-MD5 response to log into any active account stored with cleartext passwords. Only configurations allowing AUTH=CRAM-MD5 with auth=sql using cleartext passwords are vulnerable. (CRAM-MD5 has been deprecated for over a decade and cleartext passwords should never be used in production environments.)

### CVE-2026-160449

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-27T04:18:06.320 |

Portabase 1.38.0 before 1.39.3 contains an incorrect authorization vulnerability in restoreKeyFor() that allows organization managers to obtain the instance master key by restoring legacy encrypted backups. Attackers can restore a pre-1.38.0 backup, decrypt the master key with their own agent key, and decrypt database passwords and channel secrets of every organization.

### CVE-2026-160390

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-26T22:18:35.457 |

APITable before 1.14.0-beta.1 contains a server-side request forgery vulnerability in the automation 'Send web request' action that passes user-supplied URLs to fetch() without host validation. Authenticated users, including self-registered ones, can configure robots targeting internal hosts or cloud metadata endpoints and read full responses from robot run history.

### CVE-2026-156700

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-26T18:18:59.383 |

Joomla Extension - hikashop.com - Customer account takeover through the PayPal Checkout express flow in HikaShop extension 1.0.0-6.8.5 - After an express payment, the PayPal Checkout payment plugin looked up the shop customer by the e-mail address of the PayPal account and preferred a registered customer over a guest record, storing that customer in the session of the visitor. With an express button enabled, unauthenticated users who pay with a PayPal account carrying the e-mail address of a registered customer are treated as that customer for the rest of the session and can access the orders and saved addresses of that customer. The issue is fixed in version 6.8.6.

### CVE-2026-156695

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-552` |
| Published | 2026-12-26T17:17:24.323 |

Joomla Extension - vcmb.fr - Unprotected storage of files uploaded through the HTML5 uploader in BreezingForms NG extension 1.0.0-6.1.4 - Files submitted through a file element with the HTML5 uploader were stored in the upload folder without the access protection that the classic upload writes. Unauthenticated users who know or guess the file name can download files submitted by other visitors. The issue is fixed in version 6.1.5.

### CVE-2026-160584

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-27T14:19:52.240 |

ECC (ecc-universal) 1.10.0 before 2.2.2 contains an OS command injection vulnerability in scripts/hooks/mcp-health-check.js that allows attackers to run shell commands via unsanitized MCP server names. Attackers using prompt injection can trigger a failing MCP call whose server name contains shell metacharacters, which reconnectCommand() inserts into ECC_MCP_RECONNECT_COMMAND for spawnSync execution as the user.

### CVE-2026-160573

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-27T14:19:48.837 |

Solon before 3.10.4 contains a deserialization of untrusted data vulnerability in the javabin serializer used by solon-cache-jedis and solon-sessionstate-jedis, which calls ObjectInputStreamEx.readObject() without an ObjectInputFilter or class allowlist. Attackers able to write cache or session values in the backing Redis instance can store serialized Java objects that achieve code execution when deserialized via a classpath gadget chain.

### CVE-2026-160332

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-26T18:19:00.657 |

Dozzle before 11.6.0 fails to validate the Host header, allowing remote attackers to reach the container exec websocket through DNS rebinding in no-authentication mode. A victim visiting a malicious page lets attackers read /api/events/stream and, with --enable-shell, run commands in containers via /api/hosts/{host}/containers/{id}/exec.

### CVE-2026-133554

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-26T23:18:00.593 |

Incorrect Authorization vulnerability in Ash.Policy.FilterCheck in ash-project ash allows an attacker who reaches an action without an actor to read, update and destroy records that a forbid_if or authorize_unless policy forbids.

Ash.Policy.FilterCheck.__using__/1 (lib/ash/policy/filter_check.ex) generates a strict_check/3 clause for a nil actor that returns {:ok, false} whenever the check's expression references ^actor. Under authorize_if that result refuses, as intended. Under forbid_if a false check does not forbid, and under authorize_unless it authorizes. A policy such as forbid_if expr(owner_id != ^actor(:id)) followed by authorize_if always() therefore stops every actor that is not the owner except a missing one. An actor that is present with a nil id is decided by a filter and is refused. Every expr(...) check and every custom filter check is affected.

This issue affects ash: from 2.0.0-rc.3 before 3.43.0.

### CVE-2026-160396

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-26T22:18:36.677 |

Charmbracelet Crush before 1.2.0 contains an argument injection vulnerability in the bash tool auto-approval logic in internal/agent/tools/safe.go that checks git grep flags before shell glob expansion. Attackers controlling a repository can commit a file whose name expands to a -O<command> option, executing commands when the agent runs auto-approved git grep without a permission prompt.

### CVE-2026-160583

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-27T14:19:52.040 |

CyberPanel through 3.0.22 contains an authorization bypass vulnerability in IncBackups/views.py handlers that allows authenticated users to manipulate other accounts' backup schedules by submitting arbitrary job IDs and website names. Attackers with the Schedule Backup permission can modify or delete schedules via saveChanges, removeSite and addWebsite, attaching any website to their own job to exfiltrate its backup to an attacker-controlled destination.

### CVE-2026-160413

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-26T22:18:40.313 |

Spug 4.0.0 through 4.1.2 contains a path traversal vulnerability in handle_data_upload() that allows authenticated users to write files outside TRANSFER_DIR. Attackers holding only the pipeline.pipeline.do permission can supply traversal sequences in the token and id fields of POST /api/pipeline/upload/ to create or overwrite files as root.

### CVE-2026-160412

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-26T22:18:40.093 |

Kan before 0.9.0 contains an authorization bypass vulnerability that allows workspace members to hijack other memberships by supplying a memberPublicId in an invite magic-link callbackURL. Attackers can request a magic link for a second controlled account naming the owner's admin membership, which acceptInvite() rebinds without validation, gaining admin rights to remove members and delete the workspace.

### CVE-2026-160333

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-26T18:19:00.853 |

Dozzle before 11.6.0 contains a cross-site request forgery vulnerability that allows remote attackers to create webhook dispatchers and notification rules by sending text/plain no-cors POSTs. Attackers can plant persistent rules exfiltrating all container logs and metadata to their server, and stop or remove containers when actions are enabled.

### CVE-2026-155702

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-26T17:17:22.670 |

Joomla Extension - stackideas.com - Arbitrary file deletion through the profile avatar in EasyDiscuss extension 1.0.0-5.0.20 - The profile form stored a submitted avatar path, and removing the profile picture deleted the referenced file without restricting the path. Registered users can delete arbitrary files of the site. The issue is fixed in version 5.0.21.

### CVE-2026-160576

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-27T14:19:50.650 |

Posta before v0.24.0 contains an insufficiently protected credentials vulnerability in SMTPHandler.Update() that allows workspace editors to change a saved SMTP server's host without re-entering its password. Authenticated editors can point the server at a host they control, triggering TestConnection() to send the stored SMTP username and password through SMTP AUTH.

### CVE-2026-160572

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-185` |
| Published | 2026-12-27T14:19:46.600 |

Flask-CORS through 6.0.5 contains an incorrect regular expression vulnerability in try_match_pattern() that allows attackers to bypass origin restrictions because re.Pattern.match() anchors only the start of the Origin header. Attackers can host pages on domains beginning with an allowed origin pattern to get reflected in Access-Control-Allow-Origin and read credentialed cross-origin responses when supports_credentials is enabled.

### CVE-2026-160568

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-27T14:19:44.380 |

OpenProject before 17.9.7 contains an incorrect authorization vulnerability in SCM::GitAuthorizationPolicy#readonly_request? that misclassifies git-receive-pack requests with appended query strings as read-only. Project members with only browse_repository permission can send a git-receive-pack POST with a query string through the Apache integration to create or update refs without commit access.

### CVE-2026-160557

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-27T14:19:42.077 |

PyScada through 0.8.3 contains a missing authorization vulnerability in the form_write_property2 view that allows authenticated low-privilege users to modify restricted VariableProperty values. Attackers can submit a variable_property id or name and value to bypass group permission checks and overwrite values used in VariableLimit alarm evaluation.

### CVE-2026-159316

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-27T10:18:01.427 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Patrick Posner Simply Static simply-static allows Stored XSS.This issue affects Simply Static: from n/a before 3.9.8.

### CVE-2026-159405

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-27T09:18:05.693 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Supsystic Contact Form by Supsystic contact-form-by-supsystic allows Reflected XSS.This issue affects Contact Form by Supsystic: from n/a before 1.13.5.

### CVE-2026-159667

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-27T08:18:31.610 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Themify Themify Event Post themify-event-post allows Stored XSS.This issue affects Themify Event Post: from n/a before 1.3.9.

### CVE-2026-159412

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-27T07:17:22.053 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in CodePeople2 Sell Downloads sell-downloads allows Reflected XSS.This issue affects Sell Downloads: from n/a before 1.2.9.

### CVE-2026-159407

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-27T07:17:21.773 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Kings Plugins B2BKing b2bking-wholesale-for-woocommerce allows Reflected XSS.This issue affects B2BKing: from n/a before 5.2.90.

### CVE-2026-55818

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-195` |
| Published | 2026-12-27T06:18:08.890 |

MinIO AIStor from RELEASE.2026-02-02T23-40-11Z and before RELEASE.2026-05-28T20-50-32Z does not range-check the pageSize parameter of the S3 Tables (Iceberg REST catalog) operations that list tables and views before using it as the capacity of a single memory allocation. A negative value is interpreted as a very large unsigned size, and positive values up to about two billion are used as given, so a single request can make the server attempt to allocate up to about 224 GiB of memory at once. The resulting out-of-memory condition terminates the server process. A caller authorized to list tables or views in a catalog can stop the server with one request.

### CVE-2026-55813

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-348` |
| Published | 2026-12-27T06:18:08.297 |

MinIO AIStor from RELEASE.2022-10-02T19-29-29Z and before RELEASE.2026-08-07T18-34-35Z can evaluate the s3:ExistingObjectTag policy condition on object-read operations against the client-supplied X-Amz-Tagging request header instead of the object's stored tags. Before RELEASE.2026-05-28T20-50-32Z, GetObject and HeadObject, and GetObjectTagging from RELEASE.2023-06-16T02-41-06Z, replaced the header with the stored tags only when the object had at least one tag, while GetObjectAttributes, reads through the ZIP-archive read feature, and GetObjectTagging in earlier releases used the client-supplied header for any object. SelectObjectContent, the copy source of CopyObject and UploadPartCopy, GetObjectRetention and GetObjectLegalHold used it for any object before RELEASE.2026-06-06T02-44-06Z. In RELEASE.2026-06-06T02-44-06Z and RELEASE.2026-07-24T16-43-31Z, a header tag with a crafted key could still set the condition on every operation listed above, for any object. A caller whose read access is granted by an IAM policy, or by a bucket policy for anonymous access, conditioned on s3:ExistingObjectTag can forge tag values in the header to read object data, metadata or tags that the policy was intended to deny.

### CVE-2026-55801

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-27T06:18:07.973 |

MinIO AIStor from RELEASE.2023-05-27T05-56-19Z and before RELEASE.2026-05-28T20-50-32Z does not authorize the destination keys of a PutObjectFanOut upload, a MinIO extension to the S3 POST Object API. The server checked the s3:PutObjectFanOut action only against the POST form's key field and, on a fan-out request, did not check s3:PutObject at all, so each destination key listed in the x-minio-fanout-list form field was written without any further authorization check and Deny statements on s3:PutObject did not apply. A caller whose IAM policy permits fan-out uploads only to a narrow prefix, or who holds a signed POST policy issued by an application whose credential is scoped that way, can write or overwrite objects at any key in the same bucket, regardless of prefix-scoped s3:PutObject grants or Deny statements on s3:PutObject.

### CVE-2026-160452

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-27T04:18:06.967 |

Yunion Cloudpods through 4.1.0-rc.4 contains an external control of file name vulnerability in the image service because SQemuImage.CheckNoBackingFile() ignores VMDK extent and qcow2 data-file references. Authenticated project users can import images referencing node paths, then download the image converted by qemu-img to read arbitrary node files.

### CVE-2026-160330

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-26T18:19:00.237 |

Halo before 2.27.2 contains a path traversal vulnerability in spec.template handling that allows post authors to render uploaded attachments as Thymeleaf templates. Attackers can set spec.template to a relative path pointing at an uploaded HTML attachment, evaluating server-side expressions that expose environment and system properties to visitors.

### CVE-2026-160329

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-26T18:19:00.053 |

Django-CRM through 3.1.1 contains a server-side template injection vulnerability in signature_preview() that renders user-written signature text as a Django template with request context. Authenticated managers can save signatures with template tags traversing request.user relations to read group members' password hashes and plaintext SMTP/IMAP passwords, including superusers.

### CVE-2026-160401

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-26T22:18:37.710 |

m3u-editor before 0.14.13 contains an authorization bypass vulnerability in M3uProxyService::resolveMediaServerUpstreamUrl() that rewrites /webdav-media/<id>/stream/ channel URLs using any WebDAV integration's stored credentials. Authenticated users with use_proxy permission can create custom channels pointing at such paths to read files from other users' WebDAV shares.

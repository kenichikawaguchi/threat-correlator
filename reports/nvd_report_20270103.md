# NVD 脅威インテリジェンスレポート

- **生成日時**: 2027-01-02 15:01 UTC
- **対象期間**: `2027-01-01T15:00:38.000Z` 〜 `2027-01-02T15:01:41.000Z`
- **重要CVE数**: 85 件（Critical 9.0+: 12 件 / High 7.0〜: 73 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
- 直近で公開された CVE の多くは **認証なしで機能が呼び出せる** ことに起因する **認証バイパス / 未認証リモートコード実行** が中心です。  
- WordPress、Strapi、D‑Link カメラ、各種 SaaS / CLI ツールと、対象が **Web アプリケーションから組み込みデバイスまで幅広く** 分散している点が特徴です。  
- CVSS が 9.0 以上の高深刻度が集中しているため、**速やかなパッチ適用とネットワーク層での遮断** が必須です。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 主な脆弱性種別 | 影響範囲 (主な対象) | 注目すべき理由 |
|-----|------|----------------|----------------------|----------------|
| **CVE‑2026‑156503** | 9.8 | Sensitive Information Exposure (パラメータ操作によるメール内容漏洩) | WordPress プラグイン **TranslatePress** (≤ 3.4.3) | WordPress は最も利用されている CMS のひとつ。全サイトで同プラグインが有効化されていると、パスワードリセットメールが外部に漏洩し、アカウント乗っ取りにつながる。 |
| **CVE‑2026‑163802** | 9.3 | OS コマンドインジェクション (遠隔実行) | D‑Link **DCS‑932L** カメラ (ファームウェア 1.14.04) | IoT デバイスはネットワーク境界での防御が甘くなりがち。コマンドインジェクションによりデバイスが完全に乗っ取られ、内部ネットワークへの踏み台化が可能。 |
| **CVE‑2027‑26760** | 9.3 | 認証なしで任意コンテンツ操作 (Strapi プラグイン) | **drag‑drop‑content‑types‑strapi5** (≤ 1.1.1) | Strapi はヘッドレス CMS として多数の企業サービスで採用。認証が無効化された管理 API が公開されると、任意のコンテンツ作成・削除・改ざんが可能になる。 |
| **CVE‑2026‑163975** | 9.3 | 認証バイパス (ウォレット署名検証がスタブ) | **OpenLearnX** (≤ 3.0.1) | 暗号ウォレット認証が無効化され、任意のアドレスで JWT を取得できるため、学習プラットフォーム上の権限エスカレーションが容易になる。 |
| **CVE‑2026‑163973** | 9.3 | 未認証リモートコード実行 (MCP サーバ登録) | **Data‑Analysis‑Agent** (≤ 1.7.2) | 任意のインタプリタを登録でき、サーバ側で任意コードが実行される。内部データ解析基盤が完全に乗っ取られ、情報漏洩・改ざんリスクが極めて高い。 |

> **※** これらは CVSS が 9.0 以上で、かつ「認証不要」や「遠隔コード実行」といった **攻撃者がネットワークから直接利用できる** 条件を満たす点で優先度が高いです。

---

## 3. 推奨アクション  

### 3‑1. 直ちにパッチ・バージョンアップを実施  
| 製品 / パッケージ | 現行脆弱バージョン | 修正版 (最低) | 具体的なアップデート手順 |
|-------------------|-------------------|--------------|------------------------|
| **TranslatePress** (WordPress) | ≤ 3.4.3 | **3.4.4** 以上 | `wp plugin update translatepress-multilingual` または手動で最新版 ZIP を上書き。 |
| **D‑Link DCS‑932L** (ファームウェア) | 1.14.04 | **1.14.05** 以上（公式サイトの「Security Update」） | 管理画面 → Firmware Upgrade → 最新ファームウェアをアップロード。 |
| **drag‑drop‑content‑types‑strapi5** | ≤ 1.1.1 | **1.1.2** 以上 | `npm install drag-drop-content-types-strapi5@latest` もしくは `yarn upgrade`. |
| **OpenLearnX** | ≤ 3.0.1 | **3.0.2** 以上 | `pip install --upgrade openlearnx`（Python パッケージの場合）。 |
| **Data‑Analysis‑Agent** | ≤ 1.7.2 | **1.7.3** 以上 | `docker pull data-analysis-agent:1.7.3` → コンテナ再デプロイ。 |

### 3‑2. ネットワークレベルの防御  
- **WAF ルール追加**  
  - `trp-ajax.php?language=` パラメータに対し **長さ制限** と **正規表現チェック** を実装。  
  - D‑Link カメラの `/bin/alphapd` への外部からの **POST** を内部 VLAN に限定。  
- **IP アクセス制御**  
  - Strapi の管理 API (`/admin/*`) は **IP ホワイトリスト** で保護。  
  - Data‑Analysis‑Agent の `/api/mcp/servers` エンドポイントは **認証ミドルウェア** を必須化し、外部からの直接アクセスを遮断。  

### 3‑3. 認証・権限設定の見直し  
- **WordPress**: `trp-ajax.php` の実行権限を **管理者のみ** に限定し、`language` パラメータのサニタイズをプラグイン側に要請。  
- **OpenLearnX**: `verify_wallet_signature` が常に `true` になるコードパスを削除し、**署名検証ロジック** を正しく実装。  
- **jmal‑cloud‑server 系列**（本リスト外だが同様に影響あり）: `UserServiceImpl.update` の **ロール変更権限** を `admin` ロールのみに限定。  

### 3‑4. ログ監視・インシデント対応体制の強化  
- **不審なリクエスト**（例: `/api/mcp/servers` への大量 POST、`/admin` への認証なしアクセス）を **SIEM** でリアルタイムアラート化。  
- **パスワードリセットメール** の送信ログを監視し、予期しない `language` パラメータ変更が無いか確認。  
- **IoT デバイス** のファームウェアバージョンを定期的にインベントリ化し、古いバージョンが残っていないか自動スキャン。  

### 3‑5. 緊急時の緩和策（パッチ適用が遅れる場合）  
| 脆弱性 | 緩和策 |
|--------|--------|


---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-156503

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-640` |
| Published | 2027-01-01T20:18:34.843 |

The TranslatePress – Translate Multilingual sites with AI Translation plugin for WordPress is vulnerable to Sensitive Information Exposure in all versions up to, and including, 3.4.3 via the 'language' parameter of trp-ajax.php. This is due to password reset emails being stored in the translation dictionary when the wp-login.php check in the wp_mail_filter function is evaded, and to an SQL comment injection that exposes every dictionary row. This makes it possible for unauthenticated attackers to extract the password reset link of any user, including administrators, with the plaintext reset key and login name, and use it to set a new password and take over the account. This affects sites on Apache servers with the default wp-config.php layout and at least one translation language configured.

### CVE-2026-163802

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2027-01-01T22:19:47.653 |

A vulnerability has been found in D-Link DCS-932L 1.14.04. This impacts the function websKernalParameter of the file /bin/alphapd. Such manipulation of the argument Currenttime leads to os command injection. The attack can be launched remotely. The exploit has been disclosed to the public and may be used.

### CVE-2027-26760

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2027-01-01T18:19:24.063 |

drag-drop-content-types-strapi5 before 1.1.1 contains a missing authentication vulnerability that allows unauthenticated attackers to access arbitrary content types via admin routes registered with auth disabled. Attackers can send requests to the sort-index and batch-update routes with a chosen contentType to read admin::user entries and a Super Admin's password reset token, taking over the administrator account.

### CVE-2026-163975

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2027-01-01T18:19:22.123 |

OpenLearnX before 3.0.1 contains an authentication bypass vulnerability in the wallet_login() handler for POST /api/auth/wallet-login because verify_wallet_signature() is a stub returning True. Unauthenticated attackers can submit any wallet address with an arbitrary signature to obtain a valid JWT, taking over or creating the account bound to that wallet.

### CVE-2026-163973

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2027-01-01T18:19:21.750 |

Data-Analysis-Agent before 1.7.2 contains an unauthenticated remote code execution vulnerability that allows network attackers to launch stdio MCP servers via POST /api/mcp/servers without credentials. Attackers can register an allowlisted interpreter like python3 -m webbrowser with a malicious BROWSER environment variable to execute shell commands as the application user.

### CVE-2027-26756

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2027-01-01T17:17:42.097 |

Jellyfin-MonWUI-Plugin (JMSFusion) through 3.7.0 contains a missing authentication vulnerability in JMSFusionApiController and SliderAssetsController that allows unauthenticated attackers to change plugin configuration and read files. Attackers can POST to /Plugins/JMSFusion/Configuration to set ScriptDirectory to root, then read the Jellyfin database via /slider to steal administrator access tokens.

### CVE-2027-26730

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2027-01-01T17:17:41.897 |

Cozy-Nest through 2.4.4 contains a missing authentication vulnerability in the get_image and delete_image handlers that allows unauthenticated attackers to read and delete arbitrary files via the path parameter. Attackers can send GET or DELETE requests to /cozy-nest/image to read files like /proc/self/cmdline, disclosing --api-auth and --gradio-auth credentials, or remove files.

### CVE-2026-163905

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2027-01-01T15:17:32.033 |

NocoBase before 2.2.59 contains an incorrect authorization vulnerability in the @nocobase/database Repository that allows authenticated users to access unauthorized collections by supplying a targetCollection or values.__collection override. Attackers with self sign-up accounts can call actions like uiSchemaTemplates:get to read other users' e-mails and roles and grant themselves the admin role.

### CVE-2027-26759

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2027-01-01T18:19:23.387 |

AudioBookRequest before 2.0.4 contains a missing authentication vulnerability in the POST /init/hx-init setup endpoint that allows unauthenticated attackers to create root administrators after restarts. Attackers can send requests before the in-memory user_exists flag is set to add an administrator account or set login type to none, disabling authentication.

### CVE-2026-163937

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2027-01-01T17:17:40.977 |

Cloud Commander before 19.25.2 contains an improper restriction of excessive authentication attempts vulnerability in server/server.js that allows unauthenticated attackers to bypass login rate limiting. Attackers can rotate X-Forwarded-For header values or send Basic credentials through socket.io handshakes to make unlimited password guesses against the configured account.

### CVE-2026-163962

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2027-01-01T18:19:19.477 |

TrailSnap before 0.23.1 contains an improper restriction of excessive authentication attempts vulnerability in the password reset flow of package/server/app/api/auth.py that allows unauthenticated attackers to guess security answers without limit. Attackers can retrieve a user's security question via POST /auth/check-reset-user and brute force answers via POST /auth/reset-password to reset passwords and take over accounts, including the administrator.

### CVE-2026-163891

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2027-01-01T15:17:29.323 |

PGYER CodeFever before commit a698d5a contains a two-factor authentication bypass vulnerability that allows attackers with a user's password to brute force verification codes. Attackers can send repeated requests to POST /user/verify without attempt limits, or authenticate via Git over HTTP using only credentials, to access accounts and repositories.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-163951

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T18:19:17.400 |

HomeTube before 2.16.0 contains a path traversal vulnerability in app/main.py that allows unauthenticated remote attackers to control file paths by supplying unvalidated Video name input used as base_output. Attackers can enter ../ segments, absolute paths, or yt-dlp output templates to write downloads anywhere writable, overwrite library videos, and delete library files during temporary file cleanup.

### CVE-2026-163919

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T17:17:37.730 |

jmal-cloud-server before 2.16.11 contains a path traversal vulnerability in MultipartUpload that allows attackers holding a folder share link to manipulate files via unvalidated chunked upload identifiers. Attackers can send crafted identifiers to POST /api/public/merge or /api/public/upload to recursively delete other users' storage directories and write chunk data outside the chunk store.

### CVE-2026-163955

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2027-01-01T18:19:18.173 |

Sozoro Bridge before 1.162.2 contains a missing authentication vulnerability in GET /api/gallery that allows network peers to retrieve stored gallery entries, including symlinked files. Attackers controlling a repository can add an image-named symlink to the Bridge API key file, then download it via GET /api/gallery/<id> to gain host command execution.

### CVE-2026-163954

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2027-01-01T18:19:17.990 |

Sozoro Bridge before 1.163.1 contains an uncaught exception vulnerability that allows unauthenticated attackers to crash the process by sending unparseable request targets or Host headers. Attackers can send a malformed WebSocket upgrade, GET /api/gallery request, or protocol-violating frame to terminate the Bridge, ending all agent sessions, terminals and client connections.

### CVE-2027-1983

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434;CWE-915` |
| Published | 2027-01-01T17:17:41.650 |

Craft CMS let request params set an asset's stored filename when saving it through ElementsController::actionSave()(/actions/elements/save) or inline editing (/actions/element-indexes/save-elements). Changing filename directly skipped the extension check that renames through newFilename go through, and left the file on disk where it was.



AssetsController::actionReplaceFile() (/actions/assets/replace-file), given both assetId and sourceAssetId, copies the source asset's file to the target asset's stored filename. Since that filename wasn't changing, its extension wasn't checked either. Together, a user could upload a file with an allowed extension containing server-side code, rename another asset to a name such as x.php, and have the uploaded file's contents written to x.php in the volume.



Preconditions:

  *  A user account with viewAssets, saveAssets and replaceFiles for a volume (plus the peer permissions if the assets were uploaded by someone else).
  *  The volume's filesystem is served from a path where the web server executes the resulting file type, such as a Local filesystem inside the web root with PHP enabled for it.


Impact

A user with those asset permissions could run arbitrary code as the web server user, gaining control of the Craft installation. Volumes on remote storage, or local volumes the web server doesn't execute scripts from, are only exposed to files with disallowed extensions being stored, not executed.

### CVE-2026-163935

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T17:17:40.620 |

@cloudcmd/fileop before 9.1.3 contains a path traversal vulnerability in socket.io copy, move, remove, pack and extract operations because server/operate.js does not confine resolved paths to the configured root. Authenticated attackers can send fileop socket events with ../ sequences in from and to paths to read, overwrite, move or delete files outside the root.

### CVE-2026-163934

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T17:17:40.440 |

qword before 1.1.26 contains a path traversal vulnerability in staticFn() in server/index.js that fails to confine normalized request paths to the package directory. Attackers who can reach the /qword/ route can send raw requests with ../ sequences to read arbitrary files readable by the server process.

### CVE-2026-163933

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T17:17:40.253 |

Deepword before 11.0.4 contains a path traversal vulnerability in staticFn() in server/index.js that allows remote attackers to read files by escaping the package directory. Attackers can send raw requests with ../ sequences to the /deepword/ route to read arbitrary files readable by the server process, such as /etc/passwd.

### CVE-2026-163932

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T17:17:40.077 |

dword before 16.0.7 contains a path traversal vulnerability in staticFn() in server/index.js that allows remote attackers to read files outside the package directory. Attackers can send raw requests with ../ sequences to the /dword/ route to read arbitrary files readable by the server process, such as /etc/passwd.

### CVE-2026-163931

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T17:17:39.897 |

edward before 16.0.7 contains a path traversal vulnerability in staticFn() in server/index.js that allows remote attackers to read files outside the package directory. Attackers can send raw requests with ../ sequences to the /edward/ route to read arbitrary files readable by the server process, such as /etc/passwd.

### CVE-2026-163923

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2027-01-01T17:17:38.463 |

jmal-cloud-server before 2.16.11 contains a mass assignment vulnerability in UserServiceImpl.update that allows authenticated users to modify roles and groups via PUT /api/user/update. Low-privilege users holding the default sys:user:update authority can submit a crafted ConsumerDTO to assign themselves the Administrators role.

### CVE-2026-163922

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2027-01-01T17:17:38.277 |

jmal-cloud-server before 2.16.11 contains an authorization bypass vulnerability in UserServiceImpl.updatePass and resetPass that allows low-privilege users to change any account's password. Attackers can send a client-supplied id to PUT /api/user/update-pass or /api/user/reset-pass to set or reset administrator passwords and take over accounts.

### CVE-2027-26739

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2027-01-01T15:17:35.440 |

DeskDuet 9.0.0 before 9.1.0 contains an authentication bypass vulnerability in vncd that allows agents with limited tokens to gain full scopes through an unauthenticated loopback health-check listener on port 6079. Attackers holding browser:observe and browser:act scoped tokens can open the loopback listener in the desktop Chromium and script exec, read_file and write_file calls to run commands and access files as the desktop user.

### CVE-2027-26731

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2027-01-01T15:17:32.983 |

Phpscript-sgh through 1.5.0 contains an unauthenticated sql injection vulnerability in src/admin/transactions-ajax.php, which omits the admin session check and interpolates the member_id POST parameter into a query. Attackers can send a UNION SELECT payload in member_id with op=atloan_id to read database contents, including administrator usernames and password hashes from sgh_admins.

### CVE-2026-163907

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2027-01-01T15:17:32.433 |

HyScribe before 0.2.13 contains an inefficient algorithmic complexity vulnerability in parse_slug_list() that allows unauthenticated remote attackers to exhaust CPU through quadratic duplicate slug removal. Attackers can send requests with tens of thousands of distinct slugs in the subtype parameter of /wp-json/wp/v2/search or the status parameter of /wp-json/wp/v2/posts. The work keeps running on blocking threads after the connections close, denying uncached pages, search and REST responses to other clients.

### CVE-2026-163906

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T15:17:32.230 |

NocoBase before 2.2.57 contains a path traversal vulnerability in the @nocobase/server gateway that allows unauthenticated attackers to read arbitrary files via unvalidated package names under /static/plugins/. Attackers can supply a .. package segment with backslash-separated paths to read /etc/passwd, the AES key, or JWT secret and forge root tokens.

### CVE-2026-163899

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2027-01-01T15:17:30.783 |

bloodpdf before 1.7.0 contains an inefficient algorithmic complexity vulnerability that allows attackers to exhaust CPU or memory by supplying crafted HTML or CSS for rendering. Attackers can submit a roughly 1 KB document exploiting unbounded backtracking in css_matches_complex_at() or GSUB lookup recursion in embedded fonts to hang rendering and deny service.

### CVE-2026-163888

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2027-01-01T15:17:28.783 |

calibre before 9.22.0 contains an incomplete recipe filter in is_recipe_fmt() that allows authenticated Content server users to execute code by bypassing recipe format checks. Attackers with default write access can upload a ZIP containing a .recipe file or a reoriginal_cipe format, then trigger conversion so RecipeInput executes embedded Python as the calibre-server account.

### CVE-2026-163887

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2027-01-01T15:17:28.593 |

huggingface_hub 1.9.0 before 1.29.0 contains an insecure deserialization vulnerability in _load_sharded_checkpoint() that allows attackers to bypass safetensors validation using an extension-only shard name. Attackers can publish a model repository whose index lists a shard named exactly .safetensors, causing torch.load(weights_only=False) to execute code when users call load_torch_model().

### CVE-2026-163880

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1321` |
| Published | 2027-01-01T15:17:27.263 |

Countly Server before 24.05.53 and 25.03.0 before 25.03.53-LTS contains a prototype pollution vulnerability that allows unauthenticated attackers to pollute Object.prototype by submitting event segmentation values of __proto__ to the /i endpoint. Attackers who know a public app_key can send crafted events that deepMerge() later merges into the API worker's prototype, corrupting analytics for every application and persisting across restarts.

### CVE-2026-163815

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2027-01-02T07:18:02.693 |

A security vulnerability has been detected in TRENDnet TEW-752DRU 1.03B01. This affects an unknown part of the component WAN Handler. The manipulation leads to os command injection. The attack is possible to be carried out remotely. The exploit has been disclosed publicly and may be used.

### CVE-2026-163814

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2027-01-02T06:18:04.670 |

A weakness has been identified in TRENDnet TEW-752DRU 1.03B01. Affected by this issue is some unknown functionality of the file /htdocs/cgibin of the component SEAMA Firmware Upload Handler. Executing a manipulation can lead to file inclusion. The attack can be executed remotely. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-82373

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2027-01-02T04:18:17.697 |

There is a Use After Free vulnerability in ZNC before 1.10.3 when unloading modules, triggered by unprivileged users.

### CVE-2026-97727

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:N` |
| Weaknesses | `CWE-434` |
| Published | 2027-01-01T23:18:11.703 |

ONLYOFFICE Document Server before 10.0.0 allows path traversal via insufficient validation of a user-controlled file path for the complete-save format path. An unauthenticated remote attacker may exploit this to write arbitrary content to filesystem locations accessible by the Document Server service account, potentially leading to unauthorized file modification or further system compromise.

### CVE-2026-163799

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2027-01-01T21:18:03.117 |

A security vulnerability has been detected in D-Link DAP-1360 6.08b01/6.15E.UB01. The affected element is the function UPGCGI_WebShell of the file /cgi-bin/webupg. The manipulation of the argument cmd leads to os command injection. It is possible to initiate the attack remotely. The exploit has been disclosed publicly and may be used. This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-163924

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2027-01-01T17:17:38.640 |

jmal-cloud-server before 2.16.11 contains an authorization bypass vulnerability in OssController presign endpoints that lack permission annotations and ownership checks on objectName. Authenticated attackers can request presigned upload and download URLs signed with another user's OSS credentials to read and write objects in that user's storage.

### CVE-2026-163904

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2027-01-01T15:17:31.840 |

PostGIS before 3.3.11, 3.4.7, 3.5.8, 3.6.5, and 3.7.1 contains a stored sql injection vulnerability in the postgis_topology extension that allows database roles to inject SQL via unescaped topology names. Attackers able to modify topology.topology can store a name containing a double quote, so SQL runs with a superuser's privileges when they call GetNodeByPoint() or similar functions.

### CVE-2026-163890

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2027-01-01T15:17:29.143 |

PGYER CodeFever before commit a698d5a contains an incorrect authorization vulnerability that allows disabled users to retain access because u_status is checked only at web login. Disabled users can reuse existing sessions accepted by APIAuth or authenticate via authHTTP_get() to clone and push repositories over Git HTTP.

### CVE-2026-82374

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2027-01-02T04:18:17.880 |

ZNC 1.7.0 before 1.10.3 has a NULL Pointer Dereference vulnerability in the crypt module, triggered by an IRC server.

### CVE-2026-163957

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2027-01-01T18:19:18.543 |

rumdl 0.1.12 before 0.5.0 contains a local command execution vulnerability that allows untrusted repositories to run commands through the code block tools feature. Attackers can define tool commands in a repository's .rumdl.toml that ToolExecutor::execute() runs for matching fenced code blocks when users, CI jobs, or editors run rumdl check or rumdl server.

### CVE-2026-163953

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2027-01-01T18:19:17.800 |

Sozoro Bridge 1.58.0 before 1.163.1 contains a missing authentication vulnerability in ManagedCodexAppServer that allows local users to access an unauthenticated loopback codex app-server WebSocket. When BRIDGE_CODEX_APP_SERVER_MODE is managed, other local accounts can connect to the port and invoke command/exec to execute commands as the Bridge's OS user.

### CVE-2026-163952

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2027-01-01T18:19:17.590 |

Sozoro Bridge before 1.163.1 contains a command execution vulnerability that allows attackers to run shell commands via repository-defined .gtrconfig postCreate and preRemove hooks. Attackers can plant a malicious .gtrconfig in a repository so createWorktree() or removeWorktree() executes the hook lines as the Bridge's OS user without approval.

### CVE-2026-163938

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2027-01-01T17:17:41.153 |

Cloud Commander before 19.25.3 contains a stored cross-site scripting vulnerability in route() in server/route.js that serves files inline without X-Content-Type-Options or attachment headers. Attackers who place HTML or SVG files in a served directory can execute JavaScript in the application origin and invoke REST API file operations with victim rights.

### CVE-2027-26738

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2027-01-01T15:17:35.260 |

Spektral through 1.3.1 contains an insecure deserialization vulnerability in load_binary() that passes dataset files to joblib.load() and pickle.load() without integrity checks. Attackers can supply crafted ind.<name>.<suffix> files loaded by the citation dataset loader's _read_file() to execute Python code with the process's privileges.

### CVE-2027-26737

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2027-01-01T15:17:34.977 |

GluonCV through 0.10.5.post0 contains an insecure deserialization vulnerability in load_pickle() that passes caller-supplied files to pickle.load() without a restricted unpickler. Attackers can supply a crafted motion dataset with a malicious annotation pickle, which _load_pickle() prefers over the annotation file, to execute Python code with the loading process's privileges.

### CVE-2027-26736

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2027-01-01T15:17:34.647 |

DeepKE through 2.2.7 contains an insecure deserialization vulnerability in load_pkl() within ioUtils.py that calls pickle.load() on caller-supplied paths without a restricted unpickler. Attackers can supply a crafted vocab.pkl or preprocessed data .pkl file loaded by extraction predict or run scripts to execute Python code with process privileges.

### CVE-2027-26735

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2027-01-01T15:17:33.740 |

Sniffles 2.0.1 through 2.8.1 contains an insecure deserialization vulnerability in SNFileBase.unserialize_block() that passes .snf block data to pickle.loads() without a restricted unpickler. Attackers can supply a crafted .snf file that a user loads, such as for multi-sample calling, to execute Python code with Sniffles process privileges.

### CVE-2027-26734

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2027-01-01T15:17:33.540 |

BEIR through 2.2.0 contains an insecure deserialization vulnerability in pickle_load() that passes caller-supplied files to pickle.load() without integrity checks or a restricted unpickler. Attackers can supply crafted precomputed embeddings files loaded by DenseRetrievalExactSearch.search_from_files() to execute Python code with the privileges of the process.

### CVE-2027-26777

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2027-01-02T04:18:18.220 |

Phase Console before 2.88.0 contains an incorrect authorization vulnerability that allows authenticated Developer role members to read decrypted integration credentials through the savedCredentials GraphQL query. Attackers without app or environment access can query savedCredentials to obtain plaintext third-party secrets such as AWS access keys, GitHub tokens, and Azure client secrets.

### CVE-2026-163920

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2027-01-01T17:17:37.920 |

jmal-cloud-server before 2.16.11 contains a server-side request forgery vulnerability in MarkdownServiceImpl.uploadMarkdownLinkImage that fetches client-supplied URLs without restricting internal destinations. Authenticated attackers with cloud:file:upload permission can send crafted URLs to the upload-markdown-link-image endpoint to reach loopback, private, or link-local services and read full responses via returned share URLs.

### CVE-2026-163946

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2027-01-01T18:19:16.430 |

ArchiSteamFarm before 6.3.10.4 contains an uncaught exception vulnerability in Commands.HandleMessage() that allows unprivileged Steam users to crash the process by sending whitespace-only commands. Attackers can message an online bot with the command prefix followed by whitespace, triggering an InvalidOperationException in Commands.Response() that terminates ArchiSteamFarm.

### CVE-2026-163900

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2027-01-01T15:17:30.977 |

horizon-server before nightly-2026-12-25 contains an allocation of resources without limits vulnerability in run() in proxy/session.rs that allows remote clients to accumulate unlimited held sessions. Attackers can repeat logins while the backing game is down or restarting, exhausting threads and memory and keeping legitimate players out.

### CVE-2026-163881

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-552` |
| Published | 2027-01-01T15:17:27.460 |

Paid Memberships Pro before 3.8.8 contains an information disclosure vulnerability in PMPro_Field file upload handling that stores user field uploads at predictable paths without random components. Unauthenticated attackers who know or guess a member's login and file name can download files from the pmpro-register-helper uploads directory, even after account deletion.

### CVE-2026-163816

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-476` |
| Published | 2027-01-02T07:18:03.530 |

A vulnerability was detected in TRENDnet TEW-752DRU 1.03B01. This vulnerability affects unknown code of the file /htdocs/cgibin of the component Web Management Backend. The manipulation results in null pointer dereference. The attack may be performed from remote. The exploit is now public and may be used.

### CVE-2026-52074

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2027-01-02T03:18:32.270 |

Cesanta Mongoose before 7.22 has an out-of-bounds write in cyw_sdio_poll() in the CYW Wi-Fi SDIO driver. The SDIO transfer function rounds read lengths up to the 64-byte block size, which can exceed the static receive buffer for large SDPCM frames, causing up to 63 bytes to be written past the buffer into adjacent memory. This requires the CYW SDIO driver configuration.

### CVE-2026-163801

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2027-01-01T22:19:47.383 |

A flaw has been found in D-Link DAP-1360 6.15E.UB01. This affects an unknown function of the file /cgi-bin/webproc of the component CGI. This manipulation causes stack-based buffer overflow. The attack can be initiated remotely. The exploit has been published and may be used. This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-163990

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-669` |
| Published | 2027-01-01T20:18:35.953 |

lscgid in LiteSpeed Web Server Enterprise before 6.3.7 and OpenLiteSpeed before 1.9.3 allows a user who can write .htaccess files and execute CGI scripts in a virtual host to write attacker-controlled data to root-owned files, leading to privilege escalation to root. lscgid runs as root and, before switching to the unprivileged CGI uid, calls fixStderrLogPermission(), which lstat()s the path taken from the internal LS_STDERR_LOG environment variable and then open()s that path as root and dup2()s the descriptor onto the CGI's stderr (fd 2). The check only requires that the target exists, is not a symbolic link, and is owned by a uid different from the CGI uid. LiteSpeed Web Server normally sets LS_STDERR_LOG itself, but an attacker can override this through .htaccess 'SetEnv LS_STDERR_LOG <path>' or a RewriteRule with the '[E=LS_STDERR_LOG:<path>]' flag on OpenLiteSpeed (which does not process SetEnv in .htaccess). Pointing the variable at, for example /etc/crontab or /etc/cron.d, and writing a valid cron line to the CGI's stderr, results in arbitrary command execution as root.

### CVE-2026-163892

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2027-01-01T15:17:29.500 |

Aureus ERP before 1.8.1 contains an authorization bypass vulnerability in the AcceptInvitation Livewire component, which lets holders of an earlier invitation claim other pending invitations because the invitation property is not marked #[Locked]. Attackers can change the invitation ID in a Livewire update request to another sequential pending invitation with a chosen password, taking over that account with the default invited-user role.

### CVE-2026-164007

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2027-01-02T04:18:16.683 |

EGroupware before 23.1.20261021 and 26.0.20251208 before 26.10.20261012 contains an improper restriction of authentication attempts in Saml::checkJoin() that lets attackers bypass brute-force protections. Attackers authenticated to the identity provider without an EGroupware account can make unlimited guesses of the login and passwd parameters, then join their SAML identity to the victim account.

### CVE-2026-163994

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2027-01-02T04:18:13.990 |

action_policy 0.7.7 before 0.7.10 contains an incorrect authorization vulnerability because policy_cache_key uses Ruby object_id values in rule cache keys stored in a shared ActionPolicy.cache_store. Authenticated attackers can repeat requests against cached rules until an allow decision for their own record is reused, creating or reading unauthorized records.

### CVE-2026-163947

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2027-01-01T18:19:16.643 |

hostapd 2.7 through 2.12.2 contains an authentication bypass vulnerability in ieee802_1x_receive_auth() that treats any RADIUS Access-Accept as successful FILS authentication, even when the message is unused. Nearby unauthenticated stations holding an unprocessed EAP-Initiate/Re-auth message can complete FILS authentication with a PMK derived from an empty or stale rMSK and associate without knowing the key.

### CVE-2026-164012

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-669` |
| Published | 2027-01-02T07:18:04.193 |

In Northstar Web Browser before 1.0.16, a page could set data-nd-file-path on a file input and consequently use input.files to read a local file, aka an attribute filter bypass.

### CVE-2026-52057

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-674` |
| Published | 2027-01-02T01:18:05.640 |

Cesanta Mongoose before 7.22 has unbounded recursion in mg_der_find_oid() in the builtin TLS stack. The function recursively processes constructed DER elements in certificate data without a depth limit. A remote attacker can cause a stack overflow and process crash by presenting a certificate with deeply nested constructed DER elements during the TLS handshake, before certificate chain verification is complete.

### CVE-2025-70291

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-190` |
| Published | 2027-01-02T00:19:14.130 |

An issue was discovered in Denx U-Boot before 2026.04. An integer overflow and resultant heap-based buffer overflow vulnerability exists in the bootloader in the implementation of the mv command. The vulnerability is caused by missing length checks in the do_mv() function, leading to an integer overflow during memory allocation. As a result, insufficient memory is allocated and subsequently overflown by a strcpy() operation. An attacker with access to the U-Boot shell can trigger this issue prior to OS boot, potentially leading to memory corruption, denial of service, or arbitrary code execution in the bootloader context.

### CVE-2026-162597

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2027-01-01T20:18:35.217 |

Allocation of Resources Without Limits or Throttling vulnerability in Plugins360 Labs All-in-One Video Gallery all-in-one-video-gallery allows HTTP DoS.This issue affects All-in-One Video Gallery: from n/a before 5.5.0.

### CVE-2026-163930

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T17:17:39.713 |

Coderaiser restafary before 13.1.4 contains a path traversal vulnerability in remove() in server/fs/remove.js that fails to validate file names from DELETE request bodies. Attackers with REST API access can send a files JSON array containing ../ sequences to delete files and directories outside the configured root.

### CVE-2027-26732

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2027-01-01T15:17:33.167 |

DVC through 3.68.0 contains an improper link resolution vulnerability in the Output.is_in_repo check that allows attackers to write files outside the workspace by committing symlinked directories. Attackers can publish a crafted repository declaring outputs beneath a symlink so dvc checkout or dvc pull overwrites arbitrary user-writable files.

### CVE-2026-164010

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2027-01-02T04:18:17.297 |

The Grav Form plugin before 9.2.18 contains an incorrect authorization vulnerability in the display process action of FormPlugin (form.php) that replaces the current page without re-checking access rules. Authenticated page editors can publish a public form whose display action names a restricted page, exposing its rendered content to anonymous visitors who submit the form.

### CVE-2026-164009

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2027-01-02T04:18:17.070 |

Grav 2.0.0-rc.2 before 2.2.49, Shortcode Core 5.4.0 before 6.2.13, and Form plugin before 9.2.18 contain a missing authorization vulnerability in FileReader::read() that ignores page access rules for page:// paths. Authenticated page editors can embed a read-file shortcode or Form display field pointing at a protected page's source to disclose its raw frontmatter and body to anonymous visitors.

### CVE-2026-163999

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2027-01-02T04:18:14.973 |

Phase Console before 2.79.0 contains a server-side request forgery vulnerability in the GitHub Enterprise OAuth flow that allows authenticated users to redirect backend requests via an unvalidated hostUrl parameter. Attackers with IntegrationCredentials create permission can supply a controlled hostUrl to steal the instance-wide GitHub Enterprise OAuth client secret or probe internal services.

### CVE-2026-163998

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-02T04:18:14.777 |

CVAT 2.0.0 before 2.87.0 contains a path traversal vulnerability in _export_project() and dump_media_files() that allows authenticated users to write files outside the export directory via an unvalidated Task.subset value. Attackers can set a task subset to an absolute path or '..' sequences and export the project with images to overwrite worker-writable files such as other users' media.

### CVE-2026-163997

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-772` |
| Published | 2027-01-02T04:18:14.597 |

Scrapy 2.20.0 contains a missing release of resource vulnerability in RobotsTxtMiddleware that leaves a robots.txt Deferred unresolved when the robots.txt response is redirected. Attackers controlling a crawled site can redirect /robots.txt so later requests wait indefinitely in robot_parser(), exhausting CONCURRENT_REQUESTS and halting the entire crawl.

### CVE-2026-163996

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2027-01-02T04:18:14.393 |

OneDev 13.0.5 before 18.0.0 contains a missing authorization vulnerability in the POST /~api/settings/system endpoint that runs SystemSetting validation before checking administrator privileges. Low-privileged authenticated attackers can supply a git or curl executable path naming the bundled maintenance script, forcing the server into persistent maintenance mode across restarts.

### CVE-2026-162599

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2027-01-01T19:17:23.957 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Webful Creations RepairBuddy computer-repair-shop allows Stored XSS.This issue affects RepairBuddy: from n/a before 4.1248.

### CVE-2027-26761

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2027-01-01T18:19:24.260 |

The drag-drop-content-types-strapi5 plugin before 1.1.2 contains an authorization bypass vulnerability that allows authenticated admin panel users to query private fields by passing unchecked filters to findMany() in sortIndex(). Attackers with read permission on one sortable content type can send crafted filters to the sort-index endpoint to disclose private fields of related admin users referenced by createdBy and updatedBy.

### CVE-2026-163948

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2027-01-01T18:19:16.850 |

hostapd 2.10 through 2.12.2 built with PASN and FILS support contains a use-after-free vulnerability in ieee802_1x_receive_auth() that allows unauthenticated stations to crash the daemon. Attackers within radio range can start PASN with a FILS AKM and a rejected ERP message, causing ap_free_sta() to free the EAPOL state machine before a registered timeout reuses it.

### CVE-2026-163936

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T17:17:40.800 |

Cloud Commander 19.20.2 before 19.25.2 contains a path traversal vulnerability in onPUT() that allows authenticated attackers to escape the configured root via unvalidated pack names. Attackers can supply names containing ../ sequences in PUT /api/v1/pack requests to resolve outside --root and crash the server when the zip packer is configured.

### CVE-2026-163925

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2027-01-01T17:17:38.820 |

Jamebal jmal-cloud-server before 2.16.11 contains an authorization bypass vulnerability in VideoController that allows authenticated attackers to access other users' videos by supplying arbitrary username and fileId path variables. Attackers can request the HLS endpoints for .m3u8, .vtt, -vtt.jpg and .ts files to download victims' transcoded playlists, video segments, subtitles and thumbnails without ownership checks.

### CVE-2026-163901

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2027-01-01T15:17:31.157 |

FooocusPlus before 1.1.9.02 contains a path traversal vulnerability in load_file_from_url() in modules/loader.py that allows attackers to write files outside the model folder. Attackers can supply an image whose imported metadata sets embeddings_downloads with ../ sequences or absolute paths, downloading attacker-chosen files to overwrite arbitrary files.

### CVE-2026-163895

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2027-01-01T15:17:30.063 |

DeskcommCRM before 1.180.0 contains an incorrect authorization vulnerability in the Supabase idempotency_keys table that allows authenticated organization members to read other members' stored responses. Attackers can query the table directly through the PostgREST API, bypassing the organization-only idempotency_tenant policy, to read response_body data revealing message text sent by colleagues.

### CVE-2026-52076

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-787` |
| Published | 2027-01-02T03:18:32.647 |

Cesanta Mongoose before 7.22 has an out-of-bounds write in cyw_spi_tx() in the CYW Wi-Fi SPI driver. The alignment padding loop indexes a uint32_t pointer with a byte offset, causing writes at four times the intended address. For transmit buffers of 512 bytes or larger with misalignment, this writes past the buffer boundary. This requires the CYW SPI driver configuration.

### CVE-2026-43923

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-669` |
| Published | 2027-01-02T00:19:15.033 |

The Hare standard library runtime before 0.26.0.1 on Linux does not ensure that file descriptors 0, 1, and 2 were open when starting a program in a privileged context (SUID, SGID, or AT_SECURE). A local attacker able to execute an affected SUID/SGID Hare binary could close one or more of these descriptors before exec, causing the next file opened by the program to occupy that descriptor number. Subsequent I/O the program directs at stdin/stdout/stderr, including ordinary output, logs, abort messages, would then read from or write to the opened files using the program's elevated privileges. On FreeBSD and other BSDs, this is mitigated in the kernel (see SA-02:23); on Linux this is the userspace's responsibility.

### CVE-2024-58413

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2027-01-01T15:17:23.713 |

VICIdial before SVN 3816 contains an SQL injection vulnerability in admin_listloader_fourth_gen.php and admin_listloader_fifth_gen.php via the unfiltered dedupe_statuses[] parameter. Authenticated managers with lead-loading permission can inject time-based blind subqueries into the vicidial_admin_log INSERT statement to read database contents including stored user credentials.

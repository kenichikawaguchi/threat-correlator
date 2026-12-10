# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-10 15:00 UTC
- **対象期間**: `2026-12-09T15:01:13.000Z` 〜 `2026-12-10T15:00:54.000Z`
- **重要CVE数**: 841 件（Critical 9.0+: 182 件 / High 7.0〜: 659 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVSS 7.0 以上の脆弱性は、**Web アプリケーション（特に WordPress プラグイン）とネットワーク機器／ブラウザの実装ミス**が集中しています。  
- 認証不要または認証チェック不備による **リモートコード実行 (RCE)** が多数。  
- Fortinet 系製品や Google Chrome など、**インフラ層のファームウェア／ブラウザ**でも同等以上の深刻度（9.8‑10.0）の欠陥が報告され、企業ネットワーク全体への影響が懸念されます。  
- 多くは **バージョン固定のパッチがすでに提供**されているため、速やかなバージョンアップが最重要対策となります。

---

## 2. 特に注目すべき CVE（上位 5 件）

| CVE | CVSS | 主な影響 | 注目理由 |
|-----|------|----------|----------|
| **CVE‑2026‑118044** | 10.0 | Black‑Desk WordPress プラグイン (≤ 1.10.13) が認証・nonce・入力検証を行わず、任意の SQL を実行できる。列削除・リネームが可能で、サイト全体のデータ破壊につながる。 | **最高スコア (10.0)** かつ **データ破壊** という最悪ケース。WordPress が広く利用されている点でリスクが高い。 |
| **CVE‑2026‑84454** | 9.9 | PicPeak (≤ 3.45.0, 3.89.0‑beta) の管理者権限バックアップ復元 API が不適切に認可され、攻撃者が管理者アカウントを書き換えられる。 | 認可バイパスにより **管理者権限取得** が可能。写真・動画共有サービスは多数の顧客データを保持している。 |
| **CVE‑2026‑83824** | 9.9 | IXP Manager (4.7.1‑7.3.1) のメールテンプレートに PHP 式が埋め込める。認証済みユーザーが任意コードを実行できる。 | IXP（インターネットエクスチェンジ）運営者はインフラの根幹を担うため、**サービス停止や情報漏洩** のインパクトが大きい。 |
| **CVE‑2026‑148121**  (Chrome) | 9.6 | Chrome 159.0.8154.58 未満で **Use‑After‑Free** が発生し、サンドボックス外でコード実行が可能。 | ブラウザは社内外の全端末に展開されているため、**広範囲なリモートコード実行** の危険性がある。 |
| **CVE‑2026‑149137** (FortiAnalyzer) | 9.8 | FortiAnalyzer 7.2.0‑7.6.7 でパス・トラバーサルにより認証バイパス、任意ファイル取得・実行が可能。 | **ネットワーク監視・ログ解析装置** が侵害されると、全社のトラフィック情報が漏洩・改ざんされるリスクがある。 |

> **選定基準**：CVSS が 9.8 以上、かつ「認証バイパス」や「リモートコード実行」など、直接的にシステム全体の可用性・機密性に影響を与える点を重視しました。

---

## 3. 推奨アクション  

### 3.1. 直ちに実施すべき共通対策
1. **脆弱性情報の社内共有**  
   - セキュリティチーム・開発チーム・運用チームへ本レポートを回覧し、対象製品の有無を確認。  
2. **インシデント監視の強化**  
   - Web アプリケーションファイアウォール (WAF) で該当エンドポイント (`/api/admin/picpeak/import`, `call0800Web`, `account_api.create_account` など) のリクエストをロギングし、異常パラメータを検知。  
3. **最小権限の徹底**  
   - WordPress の管理者権限を必要最小限にし、`backup.restore` や `upload_files` など高リスク権限は限定的に付与。  

### 3.2. 製品別具体的パッチ適用・バージョンアップ

| 製品 / パッケージ | 現行バージョン (脆弱) | 修正バージョン (推奨) | 対策内容 |
|-------------------|----------------------|----------------------|----------|
| **Black‑Desk (WordPress プラグイン)** | ≤ 1.10.13 | **≥ 1.10.14** | プラグインを最新版に更新し、`capability` と `nonce` のチェックが追加されたコードに置き換える。 |
| **PicPeak** | ≤ 3.45.0, 3.89.0‑beta | **≥ 3.45.1** (stable) / **≥ 3.89.0‑beta.1** | バックアップ復元 API の認可ロジックをパッチ適用。管理者権限の API キーをローテーション。 |
| **IXP Manager** | 4.7.1‑7.3.1 | **≥ 7.3.2** | PHP テンプレートエンジンのサンドボックス化と、メールテンプレート入力のサニタイズを適用。 |
| **Google Chrome** (Windows/macOS/Linux) | < 159.0.8154.58 | **≥ 159.0.8154.58** (または最新安定版) | Chrome の自動更新ポリシーを有効化し、企業全端末にパッチを配布。 |
| **FortiAnalyzer** | 7.2.0‑7.6.7, 8.0.0‑8.0.1 | **≥ 7.2.8**, **≥ 7.6.8**, **≥ 8.0.2** | ファームウェアを最新リリースに更新し、パス・トラバーサル防止パッチを適用。 |
| **FortiWeb** | 7.2.12‑8.0.5 | **≥ 7.2.13**, **≥ 8.0.6** | 同上。 |
| **MagnusBilling** | 7.0‑7.3.0 | **≥ 7.3.1** | `call0800Web` エンドポイントのパラメータ検証ロジックを修正。 |
| **WordPress プラグイン (Infocob CRM Forms, LocateAndFilter, Nav Menu Manager, HelpGent, Sirat Demo Importer)** | 各プラグインの全バージョン | **Infocob CRM Forms ≥ 2.7.1**, **LocateAndFilter ≥ 1.7.2**, **Nav Menu Manager ≥ 3.2.7.2**, **HelpGent ≥ 3.1.7**, **Sirat Demo Importer ≥ 0.0.3** | 任意ファイルアップロード・権限昇格のチェックが追加された最新版へ更新。 |
| **LM Studio MCP Tool** | < 最新 | **≥ 最新版** (ベンダーが提供するパッチ) | スキーマコードインジェクション対策が組み込まれたバージョンへ

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-118044

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-09T07:19:12.947 |

The Black-Desk WordPress plugin before 1.10.14 does not perform capability or nonce checks on a request handler and does not validate the database identifiers it receives before using them in schema-altering SQL statements, allowing unauthenticated attackers to delete columns from and rename arbitrary database tables, including WordPress core tables, resulting in data loss and site unavailability.

### CVE-2026-84454

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-09T20:30:47.707 |

PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.45.1 and 3.89.0-beta.0, an authenticated administrator with backup.restore permission can restore a crafted .picpeak backup through /api/admin/picpeak/import to replace all administrator accounts. In backend/src/routes/adminBackup.js, the handler passes req.user.id as currentAdminId even though adminAuth supplies req.admin.id. The resulting undefined identifier prevents picpeakImportService from preserving the current operator through reinjectCurrentAdmin(), allowing the backup's admin_users table to replace legitimate accounts with attacker-controlled credentials. This permits elevation to super_admin, locks out legitimate administrators, and enables application data manipulation and deletion. This issue is fixed in versions 3.45.1 and 3.89.0-beta.0.

### CVE-2026-83824

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94;CWE-1336` |
| Published | 2026-12-09T20:30:12.033 |

IXP Manager is a full-stack web application for managing Internet Exchange Points. From 4.7.1 until 7.3.1, authenticated custom-email forms, including the Peering Manager subsystem, interpret PHP expressions supplied through the message field as executable template content. An authenticated superuser, or an authenticated customer user with access to Peering Manager, can cause server-side code execution as the PHP/web process user. The resulting application-environment compromise can disclose application secrets such as .env and database credentials, modify application data and write files accessible to the PHP/web process. Lateral movement depends on the server permissions available to that process. This issue is fixed in 7.3.1.

### CVE-2026-144060

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-09T15:18:35.990 |

Unrestricted Upload of File with Dangerous Type vulnerability in Pdfcrowd Dev Team Save as PDF save-as-pdf-by-pdfcrowd allows Using Malicious Files.This issue affects Save as PDF: from n/a before 5.0.1.

### CVE-2026-128839

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T07:20:28.073 |

The Sirat Demo Importer WordPress plugin before 0.0.2 does not have authorisation and CSRF checks in an AJAX action, nor does it restrict where Sirat Demo Importer WordPress plugin before 0.0.2 archives are downloaded from, allowing any authenticated user, such as subscriber, to install an archive from an arbitrary URL and achieve remote code execution.

### CVE-2026-94303

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-10T10:17:34.187 |

The firmware update process checks a device-model identifier and an unkeyed MD5 checksum but does not verify a vendor signature. An unauthenticated  remote attacker who can deliver an image through the update paths can modify the image and its checksum, causing the device to install and execute attacker-controlled firmware. The reported FTP and HTTP upload paths accept factory-default administrative credentials. In combination with CVE-2026-94302, unauthenticated configuration writes may permit firmware staging and installation without those credentials.

### CVE-2026-94302

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-10T10:17:33.997 |

The device processes HTTP query parameters that write configuration variables before performing authentication and request routing. Unauthenticated clients can also write configuration through Modbus/TCP and RTU-over-TCP. An unauthenticated remote attacker can alter device and network settings, initiate firmware updates or trigger a device reset.

### CVE-2026-129842

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-10T09:17:34.917 |

Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Signum Teknoloji Tanıtım ve Eğitim windesk.fm allows SQL Injection.

This issue affects windesk.fm: from 2026-02-27 through 2026-12-01.

### CVE-2026-130636

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-10T07:18:01.750 |

The Infocob CRM Forms plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 2.7.0 via the persistOneFile function. This is due to missing file-type validation in the persistOneFile function, which copies every raw $_FILES entry without any field-name whitelist, extension check, or MIME-type validation, preserving the attacker-controlled file extension verbatim in the stored filename. This makes it possible for unauthenticated attackers to upload files that may be executable, which makes remote code execution possible. The plugin writes an Apache-specific .htaccess file blocking direct access to the upload directory, but this mitigation is ineffective on nginx, IIS, or Apache configured with AllowOverride None, leaving uploaded PHP files directly executable on those server configurations.

### CVE-2026-116625

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-10T07:17:59.873 |

The LocateAndFilter plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 1.7.1 via the 'locate-anything-marker-symbol' parameter. This is due to missing authentication and nonce validation on both the directly accessible preview partial and the nopriv getMarkers AJAX handler, combined with unsanitized marker input written to a cache file that is subsequently executed via include. This makes it possible for unauthenticated attackers to execute code on the server. This is exploitable in two unauthenticated POST requests with no cookie or nonce required, as the only guards on both the preview partial and the getMarkers AJAX handler were commented out before release.

### CVE-2026-149137

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T22:17:57.750 |

An improper limitation of a pathname to a restricted directory ('path traversal') vulnerability in Fortinet FortiAnalyzer 8.0.0 through 8.0.1, FortiAnalyzer 7.6.0 through 7.6.7, FortiAnalyzer 7.4.0 through 7.4.11, FortiAnalyzer 7.2.0 through 7.2.12, FortiAnalyzer Cloud 8.0.1, FortiAnalyzer Cloud 7.6.0 through 7.6.7, FortiAnalyzer Cloud 7.4.1 through 7.4.11, FortiAnalyzer Cloud 7.2.1 through 7.2.12, FortiManager 8.0.0 through 8.0.1, FortiManager 7.6.0 through 7.6.7, FortiManager 7.4.0 through 7.4.11, FortiManager 7.2.0 through 7.2.12, FortiManager Cloud 8.0.1, FortiManager Cloud 7.6.0 through 7.6.7, FortiManager Cloud 7.4.1 through 7.4.11, FortiManager Cloud 7.2.1 through 7.2.12 may allow an unauthenticated attacker to execute unauthorized code or commands via specially crafted packets

### CVE-2026-147577

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-09T22:17:53.057 |

An improper authentication vulnerability in Fortinet FortiAnalyzer 8.0.1 through 8.0.2, FortiAnalyzer 7.6.8, FortiAnalyzer Cloud 8.0.1 through 8.0.2, FortiAnalyzer Cloud 7.6.8, FortiManager 8.0.1 through 8.0.2, FortiManager 7.6.8, FortiManager Cloud 8.0.1 through 8.0.2, FortiManager Cloud 7.6.8 may allow an unauthenticated attacker to execute unauthorized code or commands via crafted HTTP or HTTPS requests.

### CVE-2026-142383

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T22:17:45.913 |

An improper limitation of a pathname to a restricted directory ('path traversal') vulnerability in Fortinet FortiWeb 8.0.2 through 8.0.5, FortiWeb 7.6.5 through 7.6.9, FortiWeb 7.4.10 through 7.4.12, FortiWeb 7.2.12 may allow a remote unauthenticated attacker to bypass the authentication and execute any requests as an administrator.

### CVE-2026-133995

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T22:17:45.030 |

LM Studio MCP Tool Schema Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of LM Studio. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the processing of MCP tool schemas. The issue results from the lack of proper validation of a user-supplied schema before using it to generate code. An attacker can leverage this vulnerability to execute code in the context of the service account. Was ZDI-CAN-31292.

### CVE-2026-77402

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22;CWE-73;CWE-697` |
| Published | 2026-12-09T21:41:50.633 |

Spiral Framework is a PHP framework. Prior to 3.13.1 and 3.17.1, the HTTP session component accepts an attacker-controlled sid cookie because Spiral\Session\Session::validID() compares the preg_match() result with !== false, accepting both a match and a non-match. Spiral\Session\Handler\FileHandler::getFilename() concatenates the chosen ID into a file path without containment. In the default HTTP stack, sid is passed through verbatim and excluded from cookie encryption, so an unauthenticated request can write serialized $_SESSION data and create missing parent directories outside runtime/session using path separators and parent-directory segments. The arbitrary file write does not require application cooperation. If an application stores attacker-influenced values in the session, part of the written contents is attacker-controlled; writing a .php file into a served directory or a location later included as PHP can then lead to remote code execution. Full attacker choice of session IDs also enables session fixation. This issue is fixed in 3.13.1 and 3.17.1.

### CVE-2026-83804

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-77;CWE-93` |
| Published | 2026-12-09T20:30:11.620 |

MagnusBilling is an open-source VoIP billing, routing, and management platform. In MagnusBilling 7 through 7.3.0 and later source builds, the call0800Web endpoint in Call0800WebController.php copies the request parameters number, user, callerid, and max_duration into a generated Asterisk call file without rejecting carriage return or line feed characters. Because Asterisk call files are line-oriented, an unauthenticated attacker who supplies a valid SIP account name can inject additional call-file directives and execute arbitrary commands on the server. No fixed version is available as of this review.

### CVE-2026-144061

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-09T15:18:36.207 |

Incorrect Privilege Assignment vulnerability in Paul Ryan Authorizer authorizer allows Privilege Escalation.This issue affects Authorizer: from n/a through 3.17.3.

### CVE-2026-146629

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-09T12:17:23.490 |

The Nav Menu Manager plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 3.2.7.1 This is due to the `Noakes_Menu_Manager::shortcode()` handler forwarding all shortcode attributes except `walker` verbatim to `wp_nav_menu()` with no allowlist, allowing the attacker-controlled `fallback_cb` parameter to be dispatched via `call_user_func()` when a non-existent `theme_location` is supplied. This makes it possible for unauthenticated attackers to create a new administrator-level account by supplying `wp_insert_user` as the fallback callable alongside attacker-chosen `user_login`, `user_pass`, `user_email`, and `role=administrator` shortcode attributes. The shortcode payload is deliverable without authentication by reflecting the `[nmm_menu]` shortcode through the WordPress Search block's `?s` query parameter, as `do_shortcode()` processes widget block content via the `widget_block_content` filter and the plugin registers the shortcode unconditionally with no capability requirement. Successful exploitation causes the attacker's own account to receive the complete administrator role.

### CVE-2026-86329

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-09T09:18:19.270 |

A flaw was found in the account_api.create_account endpoint of NooBaa, the Multi-Cloud Object Gateway used in OpenShift Data Foundation. The management API fails to require authentication or verify existing administrative state before allowing the creation of new accounts. An unauthenticated remote attacker can exploit this to create a new account with administrative privileges, obtaining a valid JSON Web Token (JWT) that grants full control over the NooBaa management interface and its data.

### CVE-2026-140900

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-639;CWE-784` |
| Published | 2026-12-09T07:21:11.300 |

A security vulnerability in HCL Commerce 8.0.0.0 through 8.0.4.30 could allow denial of service, disclosure of user personal data, and performing of unauthorized administrative operations.

### CVE-2026-126674

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-09T07:20:26.693 |

The HelpGent  WordPress plugin before 3.1.6 does not validate the extension of files uploaded through a route available to unauthenticated users, allowing attackers to upload arbitrary files such as PHP scripts to the server and leading to remote code execution.

### CVE-2026-144879

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-917` |
| Published | 2026-12-10T13:17:52.513 |

A critical Remote Code Execution (RCE) vulnerability was identified in the server-side template rendering mechanism used by the gadget handler. The application processes .xml files and evaluates user-supplied values within a context where Expression Language (EL) “expressions” are processed without proper sanitization or escaping. By injecting expressions such as #{7*7}, the server returns 49, confirming server-side EL evaluation. This issue allows a remote attacker to fully compromise the underlying host, enabling capabilities as reading/modifying data, executing arbitrary commands, persistence, and lateral movement.

### CVE-2026-77509

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-639;CWE-862;CWE-863` |
| Published | 2026-12-09T20:29:12.063 |

Taskosaur is an open source project management platform with conversational AI for task execution in-app. In 0.1.0 and earlier, Taskosaur applies authentication globally but does not consistently enforce tenant authorization. When the optional scope parameter is omitted, GET /time-entries, GET /organization-members, and GET /project-members return records from every organization, exposing other tenants' time-tracking data and member details, including emails, roles, and last-login metadata. GET /time-entries/:id performs no authorization check, and PATCH and DELETE /time-entries/:id authorize the request by comparing the entry owner against a caller-supplied requestUserId query parameter, so an attacker can modify or delete another organization's time entries using the owner ID exposed by the listing endpoints. Role restrictions on the task-status update and delete endpoints are not enforced, allowing any authenticated user to modify or delete other tenants' task statuses. This issue is fixed in version 0.1.1.

### CVE-2026-148121

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:39.447 |

Use after free in Permissions in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148114

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:38.237 |

Use after free in Contextual Tasks in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148106

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:23:36.747 |

Buffer overflow in ANGLE in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148093

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:23:34.443 |

Out of bounds write in ANGLE in Google Chrome on on Windows prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148083

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:32.550 |

Use after free in Core in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148079

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:31.833 |

Use after free in Notifications in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-148077

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:23:31.530 |

Out of bounds write in ANGLE in Google Chrome on on Windows prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148064

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-09T07:23:29.293 |

Privilege elevation in Mobile in Google Chrome on on iOS prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted media file. (Chromium security severity: Low)

### CVE-2026-148050

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T07:23:25.677 |

Missing authorization in Updater in Google Chrome on on Windows prior to 159.0.8154.58 allowed a local attacker to execute arbitrary code outside the sandbox via a local program. (Chromium security severity: Medium)

### CVE-2026-148045

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:23:24.650 |

Buffer overflow in Dawn in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-148044

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:24.447 |

Use after free in Safebrowsing in Google Chrome prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted Chrome extension. (Chromium security severity: Medium)

### CVE-2026-148036

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:23.117 |

Use after free in Payments in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148031

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:23:22.243 |

Buffer overflow in GPU in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148023

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-09T07:23:20.800 |

Buffer overflow in WebGL in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147998

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:14.017 |

Use after free in Mobile in Google Chrome on on iOS prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147989

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-457` |
| Published | 2026-12-09T07:23:12.550 |

Use of uninitialized variable in Dawn in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-147987

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-09T07:23:12.250 |

Memory corruption in ANGLE in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147982

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:11.413 |

Use after free in Browser in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147973

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-09T07:23:10.040 |

Privilege elevation in OptimizationGuide in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147970

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:23:09.530 |

Buffer overflow in ShapeDetection in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-147965

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:23:08.610 |

Out of bounds write in Tint in Google Chrome on on Windows prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147962

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:07.963 |

Use after free in FileSystem in Google Chrome prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147956

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:06.930 |

Use after free in Core in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147955

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:23:06.760 |

Out of bounds write in Tint in Google Chrome on on Windows prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147954

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:06.543 |

Use after free in Proxy in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via crafted network traffic. (Chromium security severity: Medium)

### CVE-2026-147950

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:05.860 |

Use after free in Extensions in Google Chrome prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147945

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-706` |
| Published | 2026-12-09T07:23:05.053 |

Incorrect reference resolution in ANGLE in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147941

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:23:04.410 |

Out of bounds write in ANGLE in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147939

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:04.040 |

Use after free in Chromoting in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via crafted network traffic. (Chromium security severity: Medium)

### CVE-2026-147938

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-09T07:23:03.880 |

Memory corruption in Media in Google Chrome on on Windows prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147933

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:23:02.960 |

Buffer overflow in ANGLE in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-147929

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-09T07:23:02.337 |

Improper neutralization of special elements in output used by a downstream component in Printing in Google Chrome on on Windows prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-147916

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-09T07:23:00.190 |

Out of bounds read in ANGLE in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147913

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:59.603 |

Use after free in ANGLE in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-147911

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:59.253 |

Use after free in DNS in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147905

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:58.107 |

Use after free in Views in Google Chrome on on Windows prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147897

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:56.777 |

Use after free in Google Lens in Google Chrome prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147896

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:56.543 |

Use after free in Media in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147891

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:55.637 |

Use after free in Device in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147890

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:55.423 |

Use after free in USB in Google Chrome prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147880

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:53.597 |

Use after free in Cast in Google Chrome prior to 159.0.8154.58 allowed an adjacent attacker leveraging social engineering to execute arbitrary code outside the sandbox via crafted network traffic. (Chromium security severity: Medium)

### CVE-2026-147875

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:52.777 |

Use after free in WebView in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147870

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:51.930 |

Use after free in Images in Google Chrome prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted Chrome extension. (Chromium security severity: Medium)

### CVE-2026-147852

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-09T07:22:48.837 |

Improper input validation in FileSystem in Google Chrome prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141908

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:58.723 |

Use after free in FedCM in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141898

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:56.917 |

Use after free in FileSystem in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141889

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:55.370 |

Use after free in Plugins in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141887

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-754` |
| Published | 2026-12-09T07:21:55.000 |

Improper state validation in ANGLE in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141885

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:21:54.603 |

Buffer overflow in ANGLE in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141884

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:54.363 |

Use after free in FedCM in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141878

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-459` |
| Published | 2026-12-09T07:21:53.160 |

Incomplete cleanup in Build in Google Chrome prior to 158.0.8127.107 allowed a local attacker to potentially execute arbitrary code outside the sandbox via a local program. (Chromium security severity: Low)

### CVE-2026-141877

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-09T07:21:53.010 |

Integer overflow in Skia in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141874

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:52.447 |

Use after free in Views in Google Chrome on on Windows prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141870

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:51.743 |

Use after free in Cast in Google Chrome prior to 158.0.8127.107 allowed an adjacent attacker to potentially execute arbitrary code outside the sandbox via crafted network traffic. (Chromium security severity: High)

### CVE-2026-141869

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:51.537 |

Use after free in Ozone in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141861

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:50.220 |

Use after free in Browser in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141859

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:49.810 |

Use after free in FedCM in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141858

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:49.607 |

Use after free in WebRTC in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141857

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:49.393 |

Use after free in Web Authentication (Passkeys & Security Keys) in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141847

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:47.653 |

Use after free in Skia in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141844

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:47.107 |

Use after free in QUIC in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141842

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T07:21:46.740 |

Incorrect authorization in FileSystem in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-141841

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:46.593 |

Out of bounds write in ANGLE in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141840

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:46.387 |

Use after free in Auth in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141837

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:45.820 |

Use after free in PictureInPicture in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141830

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:44.490 |

Use after free in Payments in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141825

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:43.613 |

Out of bounds write in Tint in Google Chrome on on Mac prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141823

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:43.240 |

Use after free in Accessibility in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141809

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-09T07:21:40.837 |

Improper input validation in GPU in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141806

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T07:21:40.327 |

Incorrect authorization in FileSystem in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-141805

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:40.110 |

Use after free in Selection in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141803

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:39.750 |

Out of bounds write in Dawn in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141800

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T07:21:39.240 |

Incorrect authorization in FileSystem in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-141796

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:38.480 |

Use after free in Skia in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141785

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:36.557 |

Use after free in ANGLE in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141783

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:36.133 |

Use after free in Extensions in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted Chrome extension. (Chromium security severity: High)

### CVE-2026-141782

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:35.917 |

Use after free in Bluetooth in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141778

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:35.247 |

Use after free in Skia in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141777

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:35.087 |

Out of bounds write in Dawn in Google Chrome on on Windows prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141766

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:33.097 |

Use after free in Network in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141755

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:31.217 |

Type confusion in ANGLE in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141753

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:30.910 |

Out of bounds write in Dawn in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141742

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:28.667 |

Use after free in Autofill in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141741

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:28.517 |

Out of bounds write in Tint in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141736

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:21:27.643 |

Buffer overflow in ANGLE in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141729

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-09T07:21:26.373 |

Buffer overflow in ANGLE in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141725

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:24.767 |

Use after free in Browser in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141722

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:24.173 |

Use after free in Preload in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141719

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:23.340 |

Use after free in Browser in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141714

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:22.370 |

Use after free in FedCM in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141711

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:21.793 |

Use after free in Navigation in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141710

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:21.587 |

Use after free in SurfaceCapture in Google Chrome on on Windows prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141707

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:20.957 |

Use after free in Blink AI in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141702

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:20.030 |

Use after free in PageInfo in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted Chrome extension. (Chromium security severity: High)

### CVE-2026-141701

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:19.820 |

Use after free in Chromoting in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via crafted network traffic. (Chromium security severity: High)

### CVE-2026-141700

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:19.593 |

Use after free in Linux Toolkit Theming in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141692

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:18.273 |

Out of bounds write in ANGLE in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141691

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:18.060 |

Use after free in ANGLE in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141685

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:16.860 |

Use after free in Input in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141126

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-10T14:18:21.037 |

In Eclipse Hono versions 2.0.0 through 2.7.0, the JDBC based Device Registry does not enforce authentication for its HTTP based Device Registry Management API even when authentication is required by configuration. The registry does not install an authentication handler for the management endpoint. A remote attacker with network access to the endpoint can invoke management operations without credentials, potentially reading, modifying, or deleting tenant, device registration, and credential data and disrupting device connectivity.

### CVE-2026-141957

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-10T10:17:30.667 |

Joomla Extension - extensionsforjoomla.com - Unauthenticated unrestricted file upload in custom fields in VikAppointments extension 1.0.0-1.7.11 - The file upload custom field in the booking form and the order fields update task did not block dangerous file extensions, allowing unauthenticated users to upload executable files when the allowed extensions are configured permissively.

### CVE-2026-136772

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-10T10:17:28.237 |

Joomla Extension - joomboost.com - Unrestricted file upload via grabbed files in JoomGrabber extension 1.0.0-6.1.7 - Grabbed images, attachments, documents, email attachments and DOCman files were saved without restricting file extensions, image content and URL schemes, allowing files with dangerous types to be stored on the site.

### CVE-2026-95856

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T22:18:00.140 |

CircleCI MCP Server enables MCP-compatible clients to interact with CircleCI. Prior to 0.16.1, the run_evaluation_tests tool accepts promptFiles[].fileName as an unconstrained string and interpolates it without quoting into shell commands in a generated CircleCI pipeline configuration. In documented shared-token remote deployments, affected versions require no authentication when REQUIRE_REQUEST_TOKEN is unset, so an unauthenticated network caller can inject commands that execute in the CircleCI job under CIRCLE_TOKEN and can access context or environment secrets; authenticated callers can reach the same sink through other transports. This issue is fixed in version 0.16.1.

### CVE-2026-147653

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-09T07:22:37.563 |

Froxlor from 2.0.24 before 2.3.17 contains an argument injection vulnerability that allows admins with change_serversettings permission to escalate to root by storing unvalidated httpgroup settings. Attackers can set system.httpgroup, system.mod_fcgid_httpgroup, or phpfpm.vhost_httpgroup to values with spaces like "0 /etc/shadow" that word-split into extra chown operands, giving the webserver user ownership of arbitrary files.

### CVE-2026-147650

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-09T07:22:36.863 |

Froxlor 2.1.0 before 2.3.17 contains a link-following vulnerability in FileDir::makeCorrectDir(), which resolves only one level of symbolic links, so a two-hop symlink chain bypasses customer home directory containment. Authenticated customers with FTP or SSH access can plant such a chain and schedule a DataDump.add export so the root cron runs chown -R on directories like /etc, escalating to root.

### CVE-2026-144496

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T07:22:02.737 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in livebook-dev livebook allows an attacker to run a notebook's code cells without the victim evaluating them, via a crafted Mermaid diagram in a notebook the victim opens or imports.

Livebook sanitizes rendered Markdown with rehype-sanitize but renders Mermaid diagrams after that step. When Mermaid fails to parse a diagram, renderMermaid() in assets/js/lib/markdown/mermaid.js returns an error box with error.message interpolated as raw HTML, and Mermaid includes the full diagram text in that message. A mermaid code block containing an HTML tag therefore runs script in the Livebook origin, which can trigger cell evaluation. Visiting /import?url= imports a notebook without confirmation, so following a link is enough.

This issue affects livebook: from 0.10.0 before 0.18.8 and from 0.19.0 before 0.19.12.

### CVE-2026-141960

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-10T10:17:30.917 |

Joomla Extension - extensionsforjoomla.com - Unauthenticated SQL injection in rating filters in VikAppointments extension 1.0.0-1.7.9 - The front-end rating filters were not properly validated before being used in an SQL query, allowing unauthenticated SQL injection.

### CVE-2026-94182

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1390` |
| Published | 2026-12-10T05:20:13.563 |

A weak authentication vulnerability exists in PaperCut NG/MF’s XML-RPC system. Under some circumstances an attacker can obtain a valid token which may then be used to abuse restricted functionality.

### CVE-2026-148955

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-10T01:17:37.587 |

A security flaw has been discovered in D-Link DIR-2150 1.06B01. This affects the function wfaStaCliCommand of the file /sbin/wfa_dut. Performing a manipulation results in os command injection. The attack may be initiated remotely. The exploit has been released to the public and may be used for attacks.

### CVE-2026-149139

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T23:17:19.517 |

AlchemyCMS 8.4.0 before 8.4.8 contains a stored cross-site scripting vulnerability that allows Editor or Author users to inject markup through unescaped attachment and page names in admin select components. Attackers can store markup that executes when another admin opens a preselected select, such as a Link ingredient dialog, to perform admin actions as the victim.

### CVE-2026-149132

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T22:17:56.793 |

OmniRoute before v3.8.52 contains an OS command injection vulnerability in the ACP registry's tokenizeVersionCommand function, which allows attackers to bypass the version-probe argument restriction by using backslash-escaped sequences that fold multiple arguments into a single token. Attackers can submit a crafted versionCommand such as node\ -e\ require(...) to defeat the SAFE_VERSION_PROBE_ARG check and achieve remote command execution via execFileSync with shell:true on the server node.

### CVE-2026-77624

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-09T20:29:13.823 |

Kargo manages and automates the promotion of software artifacts. From 0.1.0 until 1.9.10, 1.10.9, 1.11.12, and 1.12.0, the generic POST /v1beta1/resources and PUT /v1beta1/resources endpoints and legacy gRPC equivalents backing kargo create -f and kargo apply -f check only coarse resource-kind create or update permission, then write Kubernetes RBAC resources using the Kargo API server's broadly privileged credentials. Kubernetes escalation prevention consequently evaluates the server identity rather than the requester, and the dedicated Role-management checks introduced for GHSA-wp4p-hr79-q4g8 are not reached. An authenticated user with custom delegated RBAC-management rights can create or replace Role rules granting unavailable permissions, create or update a RoleBinding referring to a more powerful Role or ClusterRole, or create or update ServiceAccount OIDC claim annotations matching rbac.kargo.akuity.io/claim.* to map identities onto an already privileged account. The generic path does not require the resources to carry Kargo's manageable annotation. Project-scoped delegation permits Project-administrator access, including Secrets and credentials, but does not by itself grant cross-Project access. Exposed Git, container-registry or Helm-registry credentials can extend the impact to external systems. The same generic paths accept cluster-scoped ClusterRole and ClusterRoleBinding resources and claim mappings onto cluster-bound ServiceAccounts, allowing cluster-wide escalation only when cluster-scoped RBAC-management rights were granted outside Kargo; Kargo's role model never grants those rights. Default non-admin roles lack the required RBAC-management permissions and are unaffected. This issue is fixed in versions 1.9.10, 1.10.9, 1.11.12, and 1.12.0.

### CVE-2026-149029

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-09T20:24:53.570 |

Goat Simulator through build 1629888 on Windows contains an exposed dangerous method vulnerability that allows Steam Workshop mods to escape the UnrealScript sandbox. Attackers can publish a malicious mod that passes a file URL for a bundled batch file to Engine.LaunchURL(), executing code with the player's privileges.

### CVE-2026-145717

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-09T15:56:16.117 |

When BIG-IP APM is provisioned and a Virtual Desktop Infrastructure (VDI) profile is configured, undisclosed requests may lead to remote code execution (RCE). 

Impact:
An unauthenticated remote attacker can make the Traffic Management Microkernel (TMM) run attacker-supplied code. There is no control plane exposure; this is a data plane issue only.




Note: Software versions which have reached End of Technical Support (EoTS) are not evaluated.

### CVE-2026-147792

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T15:18:44.053 |

OpenL Studio from 5.26.0 before 7.0.0 contains a code injection vulnerability in the anonymous Excel comparison endpoint that allows unauthenticated remote attackers to execute arbitrary code by uploading a crafted workbook to POST /web/public/compare/xls. To build the comparison, XlsDiff2 runs the OpenL XlsBinder over each uploaded workbook, which evaluates Constants table cell values as Java expressions, and /web/public/** is served with authentication disabled, so attackers can run operating system commands as the OpenL service account.

### CVE-2026-147791

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-917` |
| Published | 2026-12-09T15:18:43.860 |

OpenL Studio before 7.0.0 contains an expression language injection vulnerability in TableEditorDispatcher that allows unauthenticated remote attackers to execute arbitrary code by sending a request to a path containing /tableEditor/ under /faces/pages/public/. The dispatcher matches any request URI containing /tableEditor/, concatenates the remaining path into a Jakarta EL method expression and evaluates it, and /faces/pages/public/** is served with authentication disabled, so attackers can invoke arbitrary Java methods and run operating system commands as the OpenL service account.

### CVE-2026-135499

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T15:18:12.423 |

JSONPath Plus (jsonpath-plus) before 11.0.1 contains a sandbox escape vulnerability in the default safe evaluator that allows attackers who can supply JSONPath expressions to execute arbitrary JavaScript in the embedding Node.js process. Attackers can use a nested filter expression to obtain the Object constructor, retrieve Function through a property descriptor, install it as the RegExp Symbol.match handler, and trigger it through native string matching to run arbitrary code with the privileges of the host process.

### CVE-2026-104071

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-09T15:18:06.670 |

ACS (Agence Composants SPIP) plugin for SPIP before 4.3.7, and the 5.1.0 development release, contains a PHP file inclusion vulnerability in the wrap action handler in action/wrap.php that allows unauthenticated remote attackers to read arbitrary files or execute arbitrary code. Attackers can send a GET request to spip.php?action=wrap with the cadre parameter set to a local file path, such as config/connect.php containing the database credentials, or to a php://filter chain, which the handler passes directly to include() without securiser_action(), autoriser() or path validation, resulting in code execution as the web server user.

### CVE-2026-133569

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Red` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T12:17:10.077 |

In NLnet Labs Unbound, 1.22.0 up to and including version 1.26.2, during mesh query jostling, cleanup of a request belonging to one DNS-over-QUIC (DoQ) connection can perform a stream lookup through a different, currently executing connection. When the two connections use the same stream ID, Unbound can select and free the wrong connection's active stream. Subsequent processing writes through that stream's freed pointer enabling arbitrary code execution. This vulnerability needs Unbound to be compiled with DoQ support (``--with-libngtcp2``) and the ``quic-port`` to be configured for the listening interfaces.

### CVE-2026-133557

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Red` |
| Weaknesses | `CWE-131` |
| Published | 2026-12-09T12:17:09.863 |

In NLnet Labs Unbound, 1.22.0 up to and including version 1.26.2, the DNS-over-QUIC (DoQ) client answer buffer is freed when Unbound acknowledges the buffer's content length. However, there are 2 extra bytes (2-byte length prefix) that Unbound does not account for resulting in freeing memory too early. The result is that the DoQ library still references the last 2 bytes that could use for retransmission. The retransmissions of freed/reused heap memory could be used to disclose heap contents and process/library addresses enabling arbitrary code execution. This vulnerability needs Unbound to be compiled with DoQ support (``--with-libngtcp2``) and the ``quic-port`` to be configured for the listening interfaces.

### CVE-2026-148486

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-09T09:18:18.583 |

The CI-T10 Auto-Tracking PTZ Conferencing Camera developed by AREC has an Initialization of a Resource with an Insecure Default vulnerability. An unauthenticated remote attacker can read and modify system settings, and reboot the system.

### CVE-2026-147665

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-09T07:22:40.193 |

Hickory DNS hickory-net 0.26.0-beta.1 before 0.26.4 and hickory-proto through 0.26.0-alpha.1 contain a DNSSEC validation bypass because DNSKEY records are not checked to share the name of the DS record they are authenticated against. Attackers able to tamper with DNS responses can add a crafted DS record from another secure zone they control and a forged DNSKEY to forge arbitrary records in the child zone.

### CVE-2026-147660

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-328` |
| Published | 2026-12-09T07:22:39.247 |

Hickory DNS from 0.26.0-beta.1 before 0.26.4 contains a DNSSEC validation bypass vulnerability because its validation cache keys entries using only a 64-bit hash value. Attackers can construct RRsets with colliding hashes so one RRset's validity result applies to another, causing forged DNS data to be accepted as authentic.

### CVE-2026-147482

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-09T07:22:20.633 |

A security vulnerability has been detected in ABUS Secvest up to 3.01.31. Affected is an unknown function of the component Integrated Web Server. The manipulation leads to stack-based buffer overflow. The attack may be initiated remotely. The exploit has been disclosed publicly and may be used. Upgrading to version 3.01.32 is able to address this issue. You should upgrade the affected component.

### CVE-2026-127023

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-09T07:20:27.570 |

The Coupon API WordPress plugin before 6.2.18 does not properly verify the API key on a public REST route, nor properly sanitise and escape a parameter before using it in a SQL query, allowing unauthenticated users to disclose the Coupon API WordPress plugin before 6.2.18's API key and configuration and perform SQL injection attacks.

### CVE-2026-137800

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-10T11:17:52.120 |

An unauthenticated remote attacker in a man-in-the-middle position is able to read and modify OPC UA PubSub communication between the affected devices.

### CVE-2026-85099

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-209;CWE-290;CWE-306` |
| Published | 2026-12-10T05:20:11.437 |

An authentication bypass vulnerability exists in PaperCut NG/MF multi-server synchronization components. Under specific multi-server configurations, an unauthenticated remote attacker with network access to both a Site Server and an Application Server can obtain internal server identifiers and impersonate a Site Server, leading to unauthorized access to database synchronization data.

### CVE-2026-149213

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-10T02:17:34.260 |

Webmin before 2.680 and Usermin before 2.580 contain a CRLF injection vulnerability in validate_external_user in miniserv-lib.pl that allows unauthenticated remote attackers to log in as other users. Attackers can send HTTP Basic passwords containing newlines to desynchronize the shared extauth helper socket, then claim a queued OK reply as root to execute commands.

### CVE-2026-142369

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-10T01:17:37.053 |

Deserialization of Untrusted Data vulnerability in ChromicPDF.Plug in bitcrowd chromic_pdf allows an unauthenticated remote attacker to execute code on the server via a crafted chromic_pdf_cookie request cookie.

ChromicPDF.Plug.call/2 in lib/chromic_pdf/plug.ex decodes the cookie with Plug.Crypto.non_executable_binary_to_term/2 and only then verifies the signature of the token inside the decoded term. The decode step accepts maps that have a __struct__ key, so the client selects the struct that reaches Plug.Crypto.verify/4. With plug_crypto before 2.2.1, a struct in that position raises a FunctionClauseError, and the web server inspects the struct when it formats the error. A chain through Ecto.Query.DynamicExpr and DBConnection.Stream structs then calls a module, function and arguments taken from the cookie.

This issue affects chromic_pdf: from 1.15.0 before 1.18.0.

### CVE-2026-122257

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798;CWE-1188` |
| Published | 2026-12-09T21:41:21.040 |

PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.133.3 and 3.135.2-beta.0, startup validation accepts the public JWT_SECRET assignment shipped in backend/.env.example. An installation that copies and retains this known value allows an unauthenticated attacker to sign valid administrator JWTs and impersonate an existing administrator. The weakness is conditional on use of the published example key and does not affect every installation or establish weakness in independently generated secrets. Changing JWT_SECRET invalidates existing sessions and may affect encrypted MFA, SSO, and recoverable-password values derived from the same key. This issue is fixed in versions 3.133.3 and 3.135.2-beta.0.

### CVE-2026-52881

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T20:25:15.477 |

MantisBT is an open source bug tracker. Prior to 2.28.4, six reflected cross-site scripting injection points in admin/install.php include an unescaped printf output path that renders user-controlled parameters without HTML encoding. No authentication is required. Although the Content Security Policy script-src restriction blocks inline JavaScript, the policy lacks a form-action directive, so crafted installer responses can render credential-phishing forms, perform meta-based redirects, or manipulate the interface with attacker-controlled HTML and CSS. This issue is fixed in version 2.28.4.

### CVE-2026-52847

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T20:25:15.300 |

MantisBT is an open source bug tracker. Prior to 2.28.4, six reflected cross-site scripting injection points in admin/install.php pass user-controlled parameters to print_test_result() without HTML encoding. No authentication is required. Although the Content Security Policy script-src restriction blocks inline JavaScript, the policy lacks a form-action directive, so crafted installer responses can render credential-phishing forms, perform meta-based redirects, or manipulate the interface with attacker-controlled HTML and CSS. This issue is fixed in version 2.28.4.

### CVE-2026-149073

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T20:24:56.307 |

Shairport Sync before 5.8 with AirPlay 2 support contains a use-after-free vulnerability in handle_setup_2() in rtsp.c that allows unauthenticated attackers to orphan receiver threads. Attackers can send the streams SETUP twice, close the connection, then send a datagram to the first data port, causing reads from freed memory and CPU exhaustion.

### CVE-2026-149030

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-09T20:24:53.777 |

D-Link DSL-224 firmware 2.5.0 through 3.0.10 contains a stack-based buffer overflow in the /sbin/tr069 Connection Request Digest authentication handler on TCP port 8999. Unauthenticated attackers can send oversized nonce, nc, cnonce, or qop Authorization header fields to overflow a 200-byte stack buffer and execute code.

### CVE-2026-148947

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-488` |
| Published | 2026-12-09T20:24:52.490 |

C-COM Satellite Systems iNetVu 7715 Firmware before 9.11.1.1 contains an authentication bypass vulnerability that allows unauthenticated remote attackers to hijack administrator sessions because the web interface keeps one global session state. While an administrator is logged in, attackers reaching the management interface gain full administrative access without credentials, letting them change the admin password and command the antenna.

### CVE-2026-148717

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-09T15:19:00.470 |

XWiki Platform is a generic wiki platform. The Extension Repository Application is not bundled with XWiki Standard by default and must be installed manually: only instances where it is installed are affected.



When the Extension Repository Application and the Extension Repository Server are installed on the instance, any guest user can perform remote code execution (RCE) with elevated rights. This vulnerability exists since XWiki 3.5M1.



The vulnerability has been patched in XWiki 18.5.0RC1, 18.4.1, 17.10.10 and 16.10.18.

### CVE-2026-128875

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T15:18:10.097 |

Heap-based Buffer Overflow vulnerability in Erlang OTP erts (inet_drv) allows an unauthenticated remote attacker to crash the BEAM VM via a crafted byte stream sent to a TCP socket that uses {read_ahead, false}. With the packet type asn1, line, or an http variant, tcp_remain in erts/emulator/drivers/common/inet_drv.c returns the next read size from packet_header_length while the packet length is unknown, and does not check the space left in the receive buffer. A peer that never completes the packet header makes tcp_recv write attacker-chosen bytes past the end of the buffer. With any packet type and a buffer option smaller than the packet header, tcp_recv reads the header without expanding the buffer and writes the header bytes past its end.

In the first case, when the packet length becomes known after the overflow, the driver reallocates the buffer and delivers a packet that contains a gap of stale heap data. If the application sends received data back to the peer, the peer learns heap and code addresses and can use the overflow to execute arbitrary code. Code execution is also possible if the emulator is a non-position-independent executable and runs with ASLR disabled. Without one of these conditions, the demonstrated effect is the out-of-bounds write and a VM crash.

This issue affects OTP from OTP 26.2.5.3 before OTP 27.0, from OTP 27.1 before OTP 27.3.4.21, from OTP 28.0 before OTP 28.5.0.10, and from OTP 29.0 before OTP 29.2, corresponding to erts from 14.2.5.3 before 15.0, from 15.1 before 15.2.7.16, from 16.0 before 16.4.0.9, and from 17.0 before 17.1.3.

### CVE-2026-77039

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-09T12:17:24.843 |

Because the web management interface sets session cookies without the Secure attribute, an unauthenticated remote attacker in a man-in-the-middle position can capture a session cookie from an unencrypted HTTP request and reuse it to hijack the authenticated session, resulting in full system compromise if the session belongs to an administrator.

### CVE-2026-147652

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-96` |
| Published | 2026-12-09T07:22:37.357 |

Froxlor 2.2.0 before 2.3.17 contains a PHP code injection vulnerability in its installer, which writes the MySQL password unvalidated into a fixed EOT nowdoc in lib/userdata.inc.php. Unauthenticated attackers can submit a crafted password via install/install.php on an uninstalled instance, achieving persistent code execution as the web server user.

### CVE-2025-71481

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-836` |
| Published | 2026-12-09T07:19:06.533 |

Shinobi before commit faf94ed6 contains an authentication bypass vulnerability in s.superAuth and superUserAuth that accepts the stored superuser password hash from super.json as a valid password. Attackers who obtain the hash, such as by reading super.json through a file disclosure flaw, can log in as superuser and control all accounts and system settings.

### CVE-2026-144878

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94;CWE-917` |
| Published | 2026-12-10T13:17:51.930 |

An authenticated Remote Code Execution (RCE) vulnerability was identified in Administration Console. A user with access to the panel can send crafted requests that allow the execution of arbitrary operating system commands with the privileges of the application service user.

### CVE-2026-10728

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-10T10:17:25.597 |

Incorrect interpretation of the BasicConstraints extension in certain X.509 certificates when the CA Boolean field is omitted and pathLenConstraint is included. Under specific conditions, the library might treat a certificate that is not a certificate authority as one and accept certificates signed by it. Exploitation of this vulnerability could allow for TLS service spoofing and compromise the confidentiality or integrity of communications. For this to occur, the tampered certificate must be accepted into a trusted store or retain its incorrect encoding during the issuance process.

### CVE-2026-131840

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-10T05:19:35.590 |

The ProfilePress – Paid Membership, Online Courses (LMS), Ecommerce, User Registration & Login Form, User Profile & Restrict Content plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 4.18.1. This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it possible for unauthenticated attackers to permanently delete every legacy WP User Avatar attachment site-wide, removing post rows, associated metadata, and the underlying files from disk. This is exploitable on any front-end URL that does not contain the profilepress-edit-profile shortcode, because the login redirect guard only fires on shortcode pages; a valid nonce for user_id=0 is freely obtainable by any unauthenticated visitor from a public ProfilePress registration form.

### CVE-2026-142540

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-10T04:17:19.783 |

The WP Database Backup – Unlimited Database & Files Backup by Backup for WP plugin for WordPress is vulnerable to Arbitrary File Write leading to Remote Code Execution in all versions up to, and including, 7.16 via the migration upload/extract AJAX handlers ('wpdbbkp_upload_site_chunk' and 'wpdbbkp_extract_uploaded_site'). On a WordPress Multisite network these handlers authorize on the per-subsite 'manage_options' capability but write the extracted archive into the network-shared wp-content/themes directory, which should only be writable by a network Super Admin (is_super_admin()/manage_network). A subsite Administrator can overwrite shared theme/plugin PHP and execute arbitrary code as the web-server user against the entire network, including sites and data they have no authorization over. This requires a Multisite installation; on a single-site install an administrator writing files is intended behavior and not a vulnerability. Precondition lowering the entry point: on a network whose registration setting permits site creation ('blog' or 'all'), a primary-site Subscriber can self-register a subsite via wp-signup.php and automatically become its Administrator, satisfying the 'manage_options' check and reaching the same sink from a Subscriber account. On Multisite, core (map_meta_cap) denies subsite Administrators install_plugins/install_themes/edit_plugins/edit_themes and reserves these file-modifying capabilities for Super Admins, so this arbitrary file write grants code execution a subsite Administrator is specifically not authorized to have.

### CVE-2026-149138

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-09T22:17:57.980 |

A weak password recovery mechanism for forgotten password vulnerability in Fortinet FortiAuthenticator 8.0.0 through 8.0.4, FortiAuthenticator 6.6.0 through 6.6.11 may allow an unauthenticated attacker to gain unauthorized access to user accounts.

### CVE-2026-149136

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-09T22:17:57.573 |

An improper authentication vulnerability in Fortinet FortiAnalyzer 8.0.0, FortiAnalyzer 7.6.0 through 7.6.7, FortiAnalyzer 7.4.0 through 7.4.11, FortiAnalyzer 7.2.0 through 7.2.12, FortiManager 8.0.0, FortiManager 7.6.0 through 7.6.7, FortiManager 7.4.0 through 7.4.11, FortiManager 7.2.0 may allow an unauthenticated attacker to authenticate to the oftp port via crafted oftp requests.

### CVE-2026-133994

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T22:17:44.867 |

LM Studio Plugin Sandbox Directory Traversal Arbitrary File Creation Vulnerability. This vulnerability allows remote attackers to create arbitrary files on affected installations of LM Studio. Authentication is required to exploit this vulnerability.

The specific flaw exists within the plugin sandbox. The issue results from the lack of proper validation of a user-supplied path prior to using it in file operations. An attacker can leverage this vulnerability to execute arbitrary code in the context of the service account. Was ZDI-CAN-31436.

### CVE-2026-86402

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:U/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T20:31:38.223 |

An out-of-bounds write vulnerability in Forcepoint NGFW Security Engine allows an unauthenticated remote attacker to cause a denial of service or potentially execute arbitrary code by sending crafted network traffic through the engine.


This issue affects Forcepoint NGFW Security Engine 6.10.0 before 6.10.22, 7.1.0 before 7.1.15, 7.3.0 before 7.3.5, 7.4.0 before 7.4.2, and 7.5.0 before 7.5.1.



Not affected:






  *  Engines running in Layer 2/IPS mode are not affected.
  *  Security Management Center (SMC) is not affected.

### CVE-2026-129343

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-296` |
| Published | 2026-12-09T15:18:10.383 |

Improper Following of a Certificate's Chain of Trust vulnerability in Erlang OTP public_key (pubkey_cert module) allows a subordinate CA to issue certificates for names outside its nameConstraints, which path validation accepts.

pubkey_cert:add_name_constraints/3 in lib/public_key/src/pubkey_cert.erl keeps one accumulated list of permitted subtrees for the chain. pubkey_cert:is_in_intersection/2 compares each permitted subtree of a subordinate CA only with the first accumulated subtree of the same name type. Later subtrees of that type stay permitted. When a CA permits several subtrees of one name type and a CA below it permits a subset, public_key:pkix_path_validation/3 can accept a leaf certificate for a name in one of the later subtrees, which the subordinate CA does not permit. This affects dNSName, uniformResourceIdentifier and rfc822Name constraints. The ssl application uses this function to verify TLS and DTLS peers. A TLS client also checks the hostname, so the attacker additionally needs a man-in-the-middle position. A server that verifies client certificates has no such check.

This issue affects OTP from OTP 17.0 before OTP 27.3.4.21, OTP 28.5.0.10, and OTP 29.2, corresponding to public_key from 0.22 before 1.17.1.8, 1.20.3.8, and 1.21.10. Whether OTP before OTP 17.0, corresponding to public_key before 0.22, is affected is unknown.

### CVE-2026-144942

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-09T12:17:21.813 |

The PDF for Ninja Forms + Drag and Drop Template Builder plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 7.2.0 via deserialization of untrusted input supplied through Ninja Forms paragraph field values. The vulnerability exists because user-supplied form field values are copied verbatim into the mPDF rendering pipeline without stripping mPDF's internal OBJECT_IDENTIFIER byte sequence (`\xBB\xA4\xAC`), causing mPDF's `_getObjAttr()` function to call `unserialize()` on the attacker-controlled `objattr=` payload with no `allowed_classes` restriction, enabling arbitrary PHP object instantiation. The plugin ships a usable POP gadget chain — `simplehtmldom\HtmlNode::__toString()` → `outertext()` → `call_user_func_array()` → `Mpdf\Cache::clearOld()` — that makes it possible for unauthenticated attackers to delete arbitrary files on the server, including `wp-config.php`, which can facilitate remote code execution. The required display nonce is printed on any public page embedding the Ninja Form, the default auto-created "Ninja Form Default PDF" template renders `{all_fields_table}` with no special configuration needed, making this exploitable by any unauthenticated visitor against an out-of-the-box installation.

### CVE-2026-147847

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-09T07:22:48.363 |

Palmr through 3.3.2-beta contains a missing authentication vulnerability in the adminPreValidation hook that skips JWT verification when one or fewer user accounts exist. Unauthenticated attackers can call GET /app/configs to read SMTP passwords and auth provider secrets, or PATCH /app/configs and logo endpoints to alter authentication and SMTP settings.

### CVE-2026-147672

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-09T07:22:41.860 |

Kerberos.io Agent before 3.14.4 contains an improper certificate validation vulnerability that allows network attackers to intercept traffic by exploiting InsecureSkipVerify set to true in S3, Kerberos Vault, Kerberos Hub, cloud, and URI condition modules. Attackers positioned on the network path can present forged TLS certificates to read or tamper with communications between the agent and cloud services or hub.

### CVE-2026-144747

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-697` |
| Published | 2026-12-09T07:22:03.930 |

Incorrect Comparison vulnerability in elixir-mongo mongodb_ecto allows an unauthenticated remote attacker to reach records whose field is null or missing by omitting a value, or sending null, where the application compares that field with a request-derived parameter. mongodb_ecto translates an Ecto == comparison into the MongoDB filter {field: value} and in into {field: {"$in": values}} without handling nil, and MongoDB matches documents where the field is null or does not exist for both. The same Ecto query on the SQL adapters compares with NULL and matches no rows.

Ecto rejects nil for == with a bare ^value, but not when the value is wrapped in type/2, inside an in ^list or in a fragment, so these reach the adapter. A password reset handler that looks up a user with where: u.reset_token == type(^token, :string) matches every user without a reset token when the request omits the token, which allows account takeover.

This issue affects mongodb_ecto: from 0.1.0 onward.

### CVE-2026-141215

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-10T10:17:30.430 |

Joomla Extension - joomunited.com - Unrestricted file upload in chunked upload handler in Dropfiles extension 1.0.0-6.5.15 - The chunked upload handler did not validate the file extension, allowing users with upload permission to upload files with dangerous types.

### CVE-2026-6894

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:A/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-10T05:20:10.690 |

An issue was identified in the update synchronization mechanism of the Print Deploy component of PaperCut NG/MF. The application’s update service automatically retrieves and processes update manifests from the management server to maintain software currency. The vulnerability exists because the service does not perform cryptographic signature verification on the update manifests or the resulting software packages. Although the service performs a basic integrity check via a checksum, it lacks a mechanism to verify the authenticity of the source.


An attacker with the ability to intercept or redirect network traffic between the client and the server could provide a modified update manifest. This could allow the attacker to force the client to download and execute arbitrary code with elevated privileges.




This issue affects Print Deploy installations on Windows, macOS, and Linux where the update component is active. It should be noted that the vulnerability mostly affects those who did not configure strict certificate validation as per the recommended configuration in the documentation.

### CVE-2026-95858

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-1327` |
| Published | 2026-12-09T23:17:24.990 |

CircleCI MCP Server enables MCP-compatible clients to interact with CircleCI. From 0.16.1 until 0.19.2, the remote transport can run with REQUIRE_REQUEST_TOKEN=false while MCP_BIND_HOST selects a non-loopback interface, and its Host and Origin checks do not authenticate non-browser clients because those clients control the headers. A network-adjacent unauthenticated caller can invoke the /mcp tools with the server-held organization Personal API Token, including submitting arbitrary pipeline configuration, resulting in code execution in the organization CI environment with access to CI secrets and OIDC identity. This issue is fixed in version 0.19.2.

### CVE-2026-95855

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346;CWE-918` |
| Published | 2026-12-09T22:18:00.020 |

CircleCI MCP Server enables MCP-compatible clients to interact with CircleCI. Prior to 0.17.0, the local HTTP transport does not validate Host and Origin headers, allowing a malicious webpage to use DNS rebinding to reach a victim local MCP endpoint and invoke tools with the server-held CircleCI Personal Access Token after the victim visits the page. The attacker can run pipelines, rerun workflows, or initiate rollbacks with the victim token permissions. This issue is fixed in version 0.17.0.

### CVE-2026-148058

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:27.023 |

Use after free in Network in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via crafted network traffic. (Chromium security severity: Low)

### CVE-2026-148002

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:15.433 |

Use after free in Network in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via crafted network traffic. (Chromium security severity: Medium)

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-141202

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-10T11:17:54.110 |

Joomla Extension - aimy-extensions.com - Update server over unencrypted HTTP allows code execution via man-in-the-middle in Aimy extensions - The extensions registered their Joomla update server with an http:// URL, allowing an attacker in a man-in-the-middle position to replace the update information, including download URL and checksum, and have a malicious package installed when an administrator applies an update.

### CVE-2026-147680

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:L/SC:H/SI:H/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-488` |
| Published | 2026-12-09T07:22:43.697 |

LiteLLM proxy from 1.63.2 before 1.103.0 adds deployments built from client-supplied api_key, api_base, or base_url to the router's shared deployment list. Authenticated attackers can redirect other users' traffic to attacker-controlled servers, capturing prompts and the operator's provider API key or forcing usage of their own keys.

### CVE-2026-141258

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79;CWE-434` |
| Published | 2026-12-09T07:21:13.247 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in livebook-dev livebook allows an attacker to run code on the Livebook host via an HTML attachment in a notebook the victim imports from a URL.

A notebook can declare an attachment file entry with any name, such as report.html. Importing it from a URL downloads that file from the notebook's files/ directory, and SessionController.show_file/2 serves it inline at /sessions/:id/files/:name on the Livebook origin with a content type taken from the extension and no script-src restriction. When the signed-in user follows a link to the file from the notebook's markdown, the attacker's script runs with the user's session and can queue evaluation of the notebook's cells without the user evaluating any. The attacker needs no Livebook account, only a web server hosting the notebook.

This issue affects livebook: from 0.11.0 before 0.18.8 and from 0.19.0 before 0.19.12.

### CVE-2026-144167

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-10T13:17:51.467 |

Cross-Site Request Forgery (CSRF) vulnerability in Kaliforms Kali Forms kali-forms allows Cross Site Request Forgery.This issue affects Kali Forms: from n/a before 2.4.35.

### CVE-2026-144054

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-10T13:17:49.410 |

Cross-Site Request Forgery (CSRF) vulnerability in WebAppick CTX Feed webappick-product-feed-for-woocommerce allows Cross Site Request Forgery.This issue affects CTX Feed: from n/a before 8.0.50.

### CVE-2026-144156

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-10T11:17:56.830 |

Cross-Site Request Forgery (CSRF) vulnerability in Arraytics WP Event Solution wp-event-solution allows Cross Site Request Forgery.This issue affects WP Event Solution: from n/a before 4.1.32.

### CVE-2026-137278

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-10T07:18:03.020 |

The Ultimate Classified Listings – Classifieds, Directory & Marketplace plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 2.5 This is due to the `allow_attachment_actions()` function being registered as a global filter on WordPress Core's `user_has_cap` hook without validating which capability is being evaluated, whether the queried post belongs to the requesting user, or whether the caller holds an appropriate role — unconditionally granting any requested capability whenever `$args[2]` resolves to an attachment post via `get_post()`. This makes it possible for authenticated attackers, with subscriber-level access and above, to elevate their privileges to Administrator by obtaining `edit_users` and `promote_users` capabilities, enabling full user management including creating, modifying, and deleting other accounts. Exploitation requires that a `wp_posts` attachment row share the same numeric ID as the target user record; this condition can be deliberately produced through the plugin's unauthenticated seller-registration upload path, which advances the `wp_posts` AUTO_INCREMENT, or by any authenticated user with media upload rights. Successful exploitation causes the attacker's own account to receive the complete Administrator role.

### CVE-2026-95857

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T23:17:24.730 |

CircleCI MCP Server enables MCP-compatible clients to interact with CircleCI. Prior to 0.19.1, get_build_failure_logs and download_usage_api_data pass caller-controlled outputDir values directly to filesystem directory and write operations, while find_underused_resource_classes accepts an unchecked csvFilePath and jobId, startDate, and endDate can escape output directories through generated filenames. A caller who controls MCP tool input can create directories, read files, or write and overwrite files anywhere permitted to the server process, including through prompt injection against an MCP client. This issue is fixed in version 0.19.1.

### CVE-2026-142388

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T22:17:46.733 |

An Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability [CWE-78] vulnerability in Fortinet FortiSIEM 7.5.0 may allow an authenticated attacker to execute unauthorized code on the underlying system via crafted HTTP requests.

### CVE-2026-92148

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-285` |
| Published | 2026-12-09T20:32:13.963 |

SkillTree is a micro-learning gamification platform. Prior to 4.6.1, an authenticated user in a deployment using Form authentication, the default mode, can request GET /app/projects/Inception/users/{userId}/token for another user because getInceptionUserToken in UserTokenController.groovy does not require userId to match the caller. TokenServletRequestWrapper supplies the selected identity as skills_proxy_user, and OAuthUtils.groovy loads the target user's full authorities into JWT authentication, including ROLE_SUPER_DUPER_USER for a root administrator. ResourceServerConfig.groovy checks proxyingSystemId against projectId only when the request contains a project identifier; /root/** routes have no project identifier and skip the check. A token for a known or discoverable root-administrator username therefore permits complete system takeover, access to all projects and user data, modification of users and settings, sending email to all users, and granting persistent root privileges. This issue is fixed in version 4.6.1.

### CVE-2026-84468

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:30:48.227 |

PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.45.2 and 3.90.1-beta.0, the legacy /api/events router in backend/src/routes/events.js, mounted by backend/server.js, applies only adminAuth and omits the requirePermission and requireEventOwnership checks used by /api/admin/events. On multi-user instances, any authenticated staff role, including a read-only viewer or an editor who owns no galleries, can enumerate every gallery's password_hash, share_token, and client name and email. PUT /api/events/:id can reset another owner's gallery password, alter customer details and settings, and take over access to private photographs; DELETE /api/events/:id can deactivate another owner's gallery. The bypass defeats both role permissions and per-photographer isolation, enabling data disclosure, unauthorized modification, and loss of gallery availability without super_admin privileges. This issue is fixed in versions 3.45.2 and 3.90.1-beta.0.

### CVE-2026-63013

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269;CWE-862` |
| Published | 2026-12-09T20:25:55.680 |

SkillTree is a micro-learning gamification platform. Prior to 4.5.1, an authenticated user can gain object-level administrative privileges by creating an admin group through POST /app/admin-group-definitions/{id} and assigning another user's project, quiz or survey, or global badge to that group. The route guard for /admin/admin-group-definitions/** accepts the self-obtained ROLE_ADMIN_GROUP_OWNER authority, while addProjectToAdminGroup, addQuizToAdminGroup, and addGlobalBadgeToAdminGroup in service/src/main/java/skills/services/adminGroup/AdminGroupRoleService.groovy fail to require administration of the selected target. The corresponding POST /admin/admin-group-definitions/{id}/projects/{projectId}, POST /admin/admin-group-definitions/{id}/quizzes/{quizId}, and POST /admin/admin-group-definitions/{id}/badges/{badgeId} routes grant group members ROLE_PROJECT_ADMIN, ROLE_QUIZ_ADMIN, and ROLE_GLOBAL_BADGE_ADMIN respectively. Community restrictions do not supply the missing ownership checks. The resulting access permits reading and deleting target data, including quiz questions and correct answers and normally root-owned, instance-wide global badges. UserAuthService.shouldAddRole scopes the granted roles to the selected objects, so the vulnerability does not grant global root privileges or ROLE_SUPER_DUPER_USER. This issue is fixed in version 4.5.1.

### CVE-2026-19496

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-09T20:25:06.187 |

A flaw was found in sources-api-go. An authenticated remote user can exploit a SQL injection vulnerability by injecting arbitrary SQL expressions through query parameter filtering. This can lead to unauthorized information disclosure of internal database fields, arbitrary PostgreSQL function execution, and denial of service.

### CVE-2026-149068

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T20:24:55.350 |

Algernon before 1.19.0 contains a permission bypass vulnerability in domain mode that allows unauthenticated attackers to escape per-site document roots by sending a dot-prefixed Host header. Attackers can send Host: . and request /<site>/admin/<file> to read protected files, run Lua handlers under protected prefixes, list hosted sites, and expose dotfiles like .git or .env.

### CVE-2026-148948

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-09T20:24:52.663 |

C-COM Satellite Systems iNetVu 7715 Firmware before 9.11.1.1 contains a missing authentication vulnerability that allows unauthenticated remote attackers to invoke antenna and RF control functions in the web management interface. Attackers can stow, deploy, or move the antenna, run test sweeps, and enable transmit to disrupt the satellite link and cause uncontrolled RF emissions.

### CVE-2026-63480

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22;CWE-23;CWE-73` |
| Published | 2026-12-09T16:16:49.657 |

DevGuard provides vulnerability management for the full software supply chain. Prior to version 1.8.0, the in-toto link upload endpoint accepts an attacker-controlled filename, stores it as models.InTotoLink.Filename without sanitization, and later uses it in services/intoto_service.go createDirWithLinkFiles to write the signed payload beneath a temporary directory. An authenticated project member can submit traversal components and a validly signed payload through POST /api/v1/organizations/{org}/projects/{project}/assets/{asset}/in-toto/. When supply-chain verification processes the stored link, either synchronously during creation when supplyChainOutputDigest is non-empty or through GET /api/v1/verify-supply-chain/, attacker-controlled bytes can be written to an arbitrary path writable by the DevGuard process. controllers/intoto_controller.go also places the stored filename into downloaded ZIP entries, creating a secondary Zip Slip risk for consumers. This issue is fixed in version 1.8.0.

### CVE-2026-143951

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-09T16:16:45.053 |

A flaw was found in libdbus. When a system service uses libdbus as its D-Bus client library and makes a method call, a local attacker can predict the serial number of that call and send a forged reply as a unicast signal message with a REPLY_SERIAL header. libdbus may treat that forged message as a legitimate reply. Depending on the service, this can allow bypass of authorization checks such as polkit and lead to privilege escalation or loss of confidentiality and integrity.

### CVE-2026-148490

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T15:18:55.803 |

Jenkins Git client Plugin 6.7.1 and earlier does not validate the remote URL and the refspec when pushing to a remote repository, allowing attackers able to control the remote URL or the tag name of a push (e.g., through a build parameter) to execute arbitrary OS commands on the agent running the build, or on the Jenkins controller for builds running on the built-in node.

### CVE-2026-144088

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-09T15:18:37.620 |

Deserialization of Untrusted Data vulnerability in Rymera Web Co WC Vendors Marketplace wc-vendors allows Object Injection.This issue affects WC Vendors Marketplace: from n/a before 2.7.4.1.

### CVE-2026-144078

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-09T15:18:36.843 |

Cross-Site Request Forgery (CSRF) vulnerability in Forge12 Interactive GmbH Double Opt-In for Contact Form 7 – Secure, GDPR-Compliant Email Verification double-opt-in allows Cross Site Request Forgery.This issue affects Double Opt-In for Contact Form 7 – Secure, GDPR-Compliant Email Verification: from n/a before 5.16.1.

### CVE-2026-138448

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-09T15:18:15.173 |

Cross-Site Request Forgery (CSRF) vulnerability in VillaTheme Email Template Customizer for WooCommerce email-template-customizer-for-woo allows Cross Site Request Forgery.This issue affects Email Template Customizer for WooCommerce: from n/a before 1.3.7.

### CVE-2026-128822

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T11:17:07.600 |

Improper neutralization of special elements used in an OS command ('OS command injection') vulnerability in Talentsoft Yazılım e-BAP allows OS Command Injection.

This issue affects e-BAP: before 49129.

### CVE-2026-140996

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-09T10:17:05.073 |

Cross-Site Request Forgery (CSRF) vulnerability in Yoast Yoast SEO wordpress-seo allows Cross Site Request Forgery.This issue affects Yoast SEO: from n/a through 28.9.

### CVE-2026-148488

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-09T09:18:18.817 |

In OpenStack Ironic before 39.0.0, an unprivileged local Linux user on a conductor host may be able to access quadlet definition files, potentially containing host credentials, when a graphical console session has been enabled.

### CVE-2026-120525

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-09T09:18:11.290 |

The Code Snippets plugin for WordPress is vulnerable to Cross-Site Request Forgery in all versions up to, and including, 4.1.0 This is due to missing or incorrect nonce validation on the execute_snippet function. This makes it possible for unauthenticated attackers to execute arbitrary PHP code on the server by forging a snippet-creation request that leverages the administrator's automatically attached REST nonce to bypass the plugin's capability and nonce gates via a forged request granted they can trick a site administrator into performing an action such as clicking on a link.

### CVE-2026-148124

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:39.967 |

Use after free in WebRTC in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148117

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:38.760 |

Use after free in Ruby in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148115

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:23:38.440 |

Buffer overflow in Turbolev in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148107

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:36.977 |

Use after free in DOM in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148105

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:36.527 |

Use after free in WebGL in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148091

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:34.067 |

Use after free in Proxy in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via crafted network traffic. (Chromium security severity: High)

### CVE-2026-148089

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:33.703 |

Use after free in CSS in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148086

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:33.230 |

Use after free in UI in Google Chrome prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-148085

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:32.973 |

Use after free in V8 in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148080

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:32.047 |

Use after free in DOM in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148068

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:30.040 |

Use after free in Extensions in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted Chrome extension. (Chromium security severity: Medium)

### CVE-2026-148060

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:23:27.437 |

Type confusion in V8 in Google Chrome prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to execute arbitrary code inside the sandbox via a crafted Chrome extension. (Chromium security severity: Low)

### CVE-2026-148052

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:26.050 |

Use after free in MediaStream in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148051

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:25.837 |

Use after free in DOM in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148048

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:25.247 |

Use after free in WebRTC in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148047

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:25.030 |

Use after free in Media in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-148039

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:23:23.677 |

Buffer overflow in V8 in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148034

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:22.750 |

Use after free in Input in Google Chrome prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code inside the sandbox via a crafted Chrome extension. (Chromium security severity: Low)

### CVE-2026-148033

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:23:22.600 |

Type confusion in V8 in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148027

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:23:21.513 |

Buffer overflow in PDFium in Google Chrome prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to execute arbitrary code inside the sandbox via a crafted PDF file. (Chromium security severity: Low)

### CVE-2026-148017

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:19.813 |

Use after free in Chromecast in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148005

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:17.300 |

Use after free in Paint in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147984

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-09T07:23:11.773 |

Out of bounds read in CSS in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147972

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:23:09.893 |

Type confusion in Extensions in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted Chrome extension. (Chromium security severity: Medium)

### CVE-2026-147967

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:09.003 |

Use after free in Bindings in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147966

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:08.770 |

Use after free in DOM in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147964

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:08.380 |

Use after free in PDFium in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted PDF file. (Chromium security severity: Medium)

### CVE-2026-147963

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:08.170 |

Use after free in Desktop in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147960

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:07.610 |

Use after free in Blink in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147952

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-754` |
| Published | 2026-12-09T07:23:06.230 |

Improper state validation in V8 in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147937

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:03.670 |

Use after free in WebAudio in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-147931

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:23:02.650 |

Buffer overflow in Fonts in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147910

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:22:59.107 |

Out of bounds write in GPU in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147902

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-09T07:22:57.640 |

Concurrent execution using shared resource with improper synchronization in V8 in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-147895

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:56.320 |

Use after free in Loader in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147879

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:22:53.450 |

Buffer overflow in DevTools in Google Chrome prior to 159.0.8154.58 allowed a remote attacker leveraging social engineering to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147868

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:51.553 |

Use after free in PDFium in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted PDF file. (Chromium security severity: Low)

### CVE-2026-141903

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:57.907 |

Use after free in Layout in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141902

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:57.697 |

Use after free in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141897

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:56.697 |

Use after free in Encrypted in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141896

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:56.497 |

Use after free in Fonts in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141895

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T07:21:56.340 |

Code injection in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141888

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:55.167 |

Use after free in ServiceWorker in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141886

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:54.833 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141882

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:53.887 |

Use after free in Input in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141881

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:53.670 |

Use after free in Animation in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141879

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:53.313 |

Use after free in GarbageCollection in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141876

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:52.853 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141875

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:52.643 |

Use after free in Layout in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141873

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:52.247 |

Use after free in Blink in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141872

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-09T07:21:52.100 |

Buffer overflow in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141868

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:51.327 |

Use after free in History in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141867

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:51.177 |

Type confusion in Turbolev in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141863

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-09T07:21:50.580 |

Concurrent execution using shared resource with improper synchronization in CSS in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141862

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:50.423 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141860

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:50.017 |

Use after free in DOM in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141855

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-09T07:21:49.037 |

Integer overflow in WebAudio in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141852

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-09T07:21:48.567 |

Integer overflow in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141850

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:48.217 |

Use after free in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141848

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:47.863 |

Use after free in WebXR in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141846

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:47.457 |

Use after free in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141843

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:46.910 |

Use after free in PDF in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted PDF file. (Chromium security severity: High)

### CVE-2026-141839

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:46.180 |

Use after free in IndexedDB in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141838

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:46.023 |

Type confusion in Sources in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141836

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:45.607 |

Use after free in Object in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141829

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:44.280 |

Use after free in Compositing in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141828

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-09T07:21:44.120 |

Out of bounds read in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141822

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-09T07:21:43.090 |

Out of bounds read in Cache in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141820

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:42.720 |

Use after free in WebCodecs in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141819

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:42.500 |

Use after free in ServiceWorker in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141817

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:42.147 |

Use after free in Paint in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141814

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-09T07:21:41.657 |

Buffer overflow in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141813

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:41.507 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141812

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:41.297 |

Use after free in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141808

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:40.623 |

Use after free in WebXR in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141801

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:39.390 |

Use after free in Media in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141798

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:21:38.920 |

Buffer overflow in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141797

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:38.693 |

Use after free in Editing in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted Chrome extension. (Chromium security severity: High)

### CVE-2026-141795

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:38.330 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141794

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:38.127 |

Use after free in DOM in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141793

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:37.980 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141792

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-09T07:21:37.830 |

Out of bounds read in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141791

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:37.683 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141789

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:37.330 |

Out of bounds write in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141781

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:35.757 |

Out of bounds write in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141780

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:35.603 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141776

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:34.933 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141774

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:34.567 |

Use after free in Safebrowsing in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141773

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:34.410 |

Out of bounds write in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141770

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-09T07:21:33.887 |

Concurrent execution using shared resource with improper synchronization in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141767

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:33.303 |

Out of bounds write in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141765

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:32.877 |

Use after free in Forms in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141764

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-09T07:21:32.720 |

Out of bounds read in Blink in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141761

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:21:32.250 |

Buffer overflow in WebCodecs in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141760

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:32.100 |

Out of bounds write in Loader in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141758

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:31.737 |

Use after free in Blink in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141757

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:31.517 |

Use after free in Blink in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141754

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:31.067 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141752

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:30.690 |

Use after free in Forms in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141750

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:30.330 |

Use after free in Services in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141749

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:30.180 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141748

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:30.023 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141747

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:29.817 |

Use after free in Input in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141746

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:29.603 |

Use after free in DOM in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141743

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:28.893 |

Use after free in WebGPU in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141735

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:27.440 |

Use after free in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141733

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:21:27.140 |

Buffer overflow in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141732

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:26.923 |

Use after free in Skia in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141728

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:26.170 |

Use after free in Animation in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141727

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:25.957 |

Use after free in Paint in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141724

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:24.543 |

Use after free in DOM in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted Chrome extension. (Chromium security severity: High)

### CVE-2026-141721

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:23.760 |

Use after free in Loader in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141720

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:23.550 |

Use after free in Media in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141717

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:22.897 |

Use after free in Forms in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141716

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-09T07:21:22.737 |

Memory corruption in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141715

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:22.583 |

Type confusion in Bindings in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141709

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:21.370 |

Use after free in Inline in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141708

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:21.163 |

Use after free in Encrypted in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141705

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:20.597 |

Use after free in Selection in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141703

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:20.240 |

Use after free in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141698

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:19.227 |

Use after free in Track in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141697

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:19.070 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141695

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-09T07:21:18.747 |

Out of bounds read in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141693

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:18.430 |

Type confusion in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141690

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:17.850 |

Use after free in Editing in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141687

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:17.283 |

Use after free in SVG in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141683

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:16.483 |

Use after free in Canvas in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-141682

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:16.320 |

Type confusion in Sources in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-126533

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-09T07:20:26.420 |

A security issue was discovered in Kubernetes where an authenticated user who can create resources and control Services, Pods, or Nodes may be able to obtain the kube-controller-manager garbage collector's service account token. The garbage collector can get, list, watch, update, patch, and delete any resource in the cluster, including Secrets in every namespace. The issue is triggered by a crafted owner reference on an object the user creates; setting owner references requires no permission beyond creating the object. The garbage collector looks up the owner named in that reference through the k8s.io/client-go metadata client, and a crafted name can redirect the lookup to the pods, services, or nodes proxy subresource. Clusters are not affected if the garbage collector is disabled, if kube-controller-manager runs with --use-service-account-credentials=false and authenticates to the API server with a client certificate, or if kube-controller-manager cannot open network connections to anything other than the API server. Other components that pass user-controlled names or namespaces to the k8s.io/client-go metadata client may also be affected. This issue affects kube-controller-manager versions 1.37.0 through 1.37.3, 1.36.0 through 1.36.7, and 1.35.11 and earlier, back to at least 1.12.0, and k8s.io/client-go versions 0.37.0 through 0.37.3, 0.36.0 through 0.36.7, and 0.35.11 and earlier, back to at least 0.16.0.

### CVE-2026-124800

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-09T07:20:23.820 |

The Ajax Login Registration WordPress plugin before 1.0.5 does not build password reset links from a trusted site URL, allowing unauthenticated attackers to make a victim's reset link point to a site they control and, once the victim clicks it, use the captured token to set the victim's password, including administrators.

### CVE-2026-123457

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-09T07:20:21.957 |

Fortra DCS for Windows opens Office attachments through COM automation when applying attachment password protection. The automation workflow does not explicitly disable Office macros before opening untrusted documents. A specially crafted macro-enabled Office attachment may execute active content during password-protection processing when Office security policy permits macro execution. Successful exploitation may result in code execution in the security context of the user performing the operation.

### CVE-2026-119633

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-09T07:19:16.420 |

The BackWPup – WordPress Backup & Restore Plugin plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 5.7.8 via the replaceValue function. This is due to insufficient serialized-string length repair in replaceValue() allowing a length desync when a crafted string boundary causes the regex capture to be truncated, skipping the length-fix branch while str_replace still grows the stored bytes. This makes it possible for authenticated attackers, with subscriber-level access and above, to execute code on the server. Exploitation requires a Subscriber-level (or higher) attacker to first log in with a crafted User-Agent header to store attacker-controlled bytes in their own session_tokens usermeta, and subsequently requires an Administrator to perform a backup restore with the Migrate URL feature enabled.

### CVE-2026-149364

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-10T12:18:33.110 |

The Privileged Access Management System developed by Dimerco Data System has a Use of Hard-coded Cryptographic Key vulnerability. An authenticated remote attacker can exploit a specific API to obtain the administrator's encrypted password and decrypt it using a fixed key.

### CVE-2026-121807

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-10T12:18:27.270 |

Allocation of Resources Without Limits or Throttling vulnerability in the socket transports of phoenixframework phoenix allows an unauthenticated remote attacker to exhaust memory via a single large long-poll request body or WebSocket text frame. Phoenix.Transports.LongPoll.publish/4 in lib/phoenix/transports/long_poll.ex reads the body at Plug's default limit of 8,000,000 bytes, and the transport has no option to lower it. The WebSocket transport accepts frames of up to 10,000,000 bytes unless the application sets :max_frame_size. Both transports pass the whole message to the socket serializer, and the decoded JSON term is 8 to 11 times the wire size.

One message of about 7.9 MB raises the memory of a default application by about 300 MB. The request needs no credentials: a long-poll session token is issued on a GET request without a session, and a request without an Origin header passes the origin check.

This issue affects phoenix: from 0.11.0 before 1.5.17, from 1.6.0-rc.0 before 1.6.19, from 1.7.0-rc.0 before 1.7.26, and from 1.8.0-rc.0 before 1.8.18.

### CVE-2026-12369

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T05:19:34.773 |

A command injection vulnerability exists in the Print Provider component due to a logic error in how shell commands are constructed for job deletion operations. The application attempts to sanitize user provided job attributes by creating clean copies of these variables. However, when formatting the final shell command, the system erroneously utilizes the original, unsanitized inputs rather than the cleaned copies. As a result, an attacker who can control these job attributes can bypass the intended sanitization and inject arbitrary shell commands, which are subsequently executed by the system() function.



A successful exploitation could allow an attacker to execute arbitrary commands with the privileges of the application process, potentially leading to unauthorized access, data compromise, or system instability.

### CVE-2026-12368

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T05:19:34.643 |

A command injection vulnerability exists in the Print Provider component due to improper neutralization of special characters when constructing shell commands. Specifically, when handling file copying operations, the application improperly sanitizes file paths before passing them to the system() function. An attacker who can influence the filenames processed by the system can bypass the inadequate escaping mechanism to execute arbitrary operating system commands.
A successful exploitation could allow an attacker to execute arbitrary commands with the privileges of the application process, potentially leading to unauthorized access, data compromise, or system instability.

### CVE-2026-11955

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T05:19:29.063 |

A command injection vulnerability exists in the Print Provider's handling of user-supplied print job parameters. When specific, customized print command templates are configured by an administrator, the application's input sanitization mechanism may fail to properly neutralize malicious input. An attacker capable of submitting a crafted print job could exploit this flaw to bypass the sanitization filters, resulting in the execution of arbitrary OS commands with the privileges of the application process.



A successful exploitation allows an attacker to execute arbitrary OS commands on the host system, potentially leading to unauthorized access, a privilege escalation, or a full system compromise.

### CVE-2026-149219

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-10T03:17:31.267 |

D-Link DIR-820L rev B1 firmware 2.02B04 through 2.03B01 contains a NULL pointer dereference vulnerability in the jjhttpd HNAP handler that allows unauthenticated attackers to crash the web server. Attackers can send a request to /HNAP1/ with a malformed SOAPAction header, parsed before authentication, to crash jjhttpd and deny access to device management.

### CVE-2026-149215

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-10T02:17:34.663 |

ReportLab before 5.1.3 contains an excessive memory allocation vulnerability in the rl_safe_eval sandbox that leaves shift operators and integer multiplication unbounded. Attackers supplying expressions through rl_safe_eval, rl_safe_exec, or DocAssign, DocExec, DocPara and similar flowables can submit 1 << 10**10 to exhaust process memory.

### CVE-2026-149211

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-10T02:17:33.880 |

chatery_whatsapp before 2.1.0 contains a missing authentication vulnerability in its Socket.IO server and WebSocket stats endpoint that lets unauthenticated attackers receive other sessions' WhatsApp events. Attackers can read session ids from /api/websocket/stats and send subscribe events to join session rooms, receiving message contents, contact metadata, presence updates and pairing QR codes.

### CVE-2026-149209

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-10T02:17:33.503 |

KiwiFS 0.3.0 before 0.19.65 and 0.20.0 contains a missing authentication vulnerability because Server.setupRoutes applies authMiddleware only to the /api/kiwi route group, leaving /raw/*, /llms.txt and /llms-full.txt unprotected. Unauthenticated attackers can read raw page and file contents including private pages, list and read all pages, and bypass per-space API key path prefix restrictions.

### CVE-2026-149205

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-10T02:17:32.747 |

numcodecs 0.1.0 before 0.15.2, 0.16.0 before 0.16.6, and 0.17.0 before 0.17.1 contains a deserialization of untrusted data vulnerability in Pickle.decode that passes chunk bytes directly to pickle.loads. Attackers can publish arrays whose metadata, such as a Zarr v2 .zarray file, names the default-registered pickle codec with malicious chunk data to execute code when victims read them.

### CVE-2026-149204

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-10T02:17:32.547 |

LaraPaper before 0.46.0 contains a server-side template injection vulnerability that allows authenticated users to execute PHP code by supplying Blade markup compiled via Blade::render(). Attackers can self-register, then submit malicious markup in plugin recipes or the POST /api/display/update markup parameter to read or modify user data, API tokens, and environment configuration.

### CVE-2026-149203

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-10T02:17:32.333 |

Vendure 3.6.0 before 3.7.4 contains a missing authorization vulnerability in the rotateApiKey Admin API mutation that allows low-privileged administrators to escalate privileges. Administrators holding only UpdateApiKey permission can rotate a higher-privileged key, such as one bound to SuperAdmin, and receive its new plaintext credential.

### CVE-2026-147812

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-10T02:17:30.823 |

OpenJPEG through 2.5.4 contains an infinite loop vulnerability in the OpenJPIP server's receive_stream() function in src/lib/openjpip/sock_manager.c that allows remote attackers to cause a denial of service by half-closing a TCP connection before expected data arrives. Attackers can establish a JPIP channel using the auxiliary TCP transport, connect to the auxiliary port, pass channel identification, and half-close the socket before sending the acknowledgement read by recv_ack(), causing the detached aux_streaming() worker thread to spin indefinitely and consume CPU and worker thread resources.

### CVE-2026-138613

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-10T01:17:36.920 |

Improper authorization in the REST entity-list API in openEQUELLA allows authenticated users to bypass entity-level access controls by supplying a caller-controlled privilege parameter allowing an attacker to retrieve OAuth client details leading to account takeover.

### CVE-2026-138609

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-862` |
| Published | 2026-12-10T01:17:36.653 |

Missing authorization in the RemoteTLEUserService.searchUsers method in openEQUELLA before 2026.1 allows any authenticated non-guest user to retrieve the complete internal user directory via Spring HTTP Invoker endpoints leading an attacker to attempt to recover credentials from the disclosed password hashes, potentially enabling unauthorized access to affected accounts.

### CVE-2026-149140

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-129` |
| Published | 2026-12-09T23:17:19.740 |

SGLang through 1.0.0 contains a denial of service vulnerability that allows unauthenticated remote attackers to crash the server by supplying unvalidated multi_item_delimiter_indices when multi-item scoring is enabled. Attackers can send a single prefill-only logprob request to POST /generate or /v1/score with empty or out-of-range delimiter positions, triggering uncaught exceptions that terminate the scheduler and server process tree.

### CVE-2026-122251

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-330;CWE-620` |
| Published | 2026-12-09T21:41:20.190 |

PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.132.2 and 3.132.3-beta.0, administrator password resets generate emailed temporary passwords from a small adjective, noun, number, and symbol combination space, and the must_change_password flag set on reset is not enforced before normal administrator use. Server-side authorization does not require password rotation in the admin API, in the session roles-schema fallback, or in admin gallery-preview authorization for gallery photos, media, downloads, and metadata. An attacker who guesses or obtains a temporary administrator password can keep using that password beyond the intended first-login password change. This issue is fixed in versions 3.132.2 and 3.132.3-beta.0.

### CVE-2026-122249

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269;CWE-1220` |
| Published | 2026-12-09T21:41:19.877 |

PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.46.13, 3.131.4-beta.0, and 3.132.1, an authenticated administrator holding users.edit can assign another account a non-super_admin role containing permissions beyond the actor's own permissions. The user-update path restricts the special super_admin role and self-role changes but does not verify that the actor holds every permission in the target role. A delegated administrator can therefore promote a controlled or colluding account to a more powerful role. Existing restrictions on assigning super_admin remain applicable. This issue is fixed in versions 3.46.13, 3.131.4-beta.0 and 3.132.1.

### CVE-2026-87049

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-09T20:31:38.813 |

A flaw was found in operator-foundry. Untrusted external actors can exploit over-permissive GitHub access tokens and Google Cloud Platform (GCP) Workload Identity Federation credentials granted to a third-party reusable workflow. By invoking this workflow on untrusted-triggerable events without sufficient authorization checks, an attacker could gain highly privileged access to GitHub and cloud resources, potentially leading to unauthorized control.

### CVE-2026-85480

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-09T20:30:57.177 |

A denial of service vulnerability was discovered in the Modbus protocol parsing functionality due to insufficient validation of a module size field, whose wraparound caused uncontrolled recursion. An unauthenticated attacker who can inject traffic on a monitored network segment can send a single crafted Modbus response and crash the traffic analysis engine. The engine restarts automatically, but repeated packets can keep the sensor blind to network traffic.

### CVE-2026-84453

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T20:30:47.527 |

PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.45.1 and 3.89.0-beta.0, an administrator with photos.upload permission can supply an unsanitized filename to POST /api/admin/photos/:eventId/chunked-upload/init in backend/src/routes/adminPhotos.js. The initializeUpload() function in backend/src/services/chunkedUploadService.js stores req.body.filename without sanitization. When POST /api/admin/photos/:eventId/chunked-upload/:uploadId/complete invokes completeUpload(), path.join(tempDir, uploadMeta.filename) permits traversal outside the temporary merge directory. Attacker-controlled upload contents can overwrite files writable by the application, including public logos or the .env configuration file, with credential exposure on restart or code execution possible in source deployments when route files are overwritten. This issue is fixed in versions 3.45.1 and 3.89.0-beta.0.

### CVE-2026-82711

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1286` |
| Published | 2026-12-09T20:29:34.783 |

A denial of service vulnerability was discovered in the DeltaV protocol parsing functionality due to insufficient validation of the parameter table carried in a response message. An unauthenticated attacker who can inject traffic on a monitored network segment can send a single crafted UDP datagram and crash the traffic analysis engine. The engine restarts automatically, but repeated datagrams can keep the sensor blind to network traffic.

### CVE-2026-82687

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1286` |
| Published | 2026-12-09T20:29:34.573 |

A denial of service vulnerability was discovered in the MMS protocol parsing functionality due to insufficient validation of the decoded protocol elements. An unauthenticated attacker who can inject traffic on a monitored network segment can send a single specifically crafted MMS message and crash the traffic analysis engine. The engine restarts automatically, but repeated packets can keep the sensor blind to network traffic.

### CVE-2026-81857

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-09T20:29:31.487 |

A denial of service vulnerability was discovered in the S7 protocol parsing functionality due to insufficient validation of the item counts declared in a request. An unauthenticated attacker who can inject traffic on a monitored network segment can send a single crafted S7 request that makes the traffic analysis engine allocate an excessive amount of memory, which is retained until the engine is restarted. Repeated requests can exhaust the appliance memory and disrupt traffic analysis.

### CVE-2026-77513

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269;CWE-862` |
| Published | 2026-12-09T20:29:12.687 |

Taskosaur is an open source project management platform with conversational AI for task execution in-app. Prior to 0.1.1, POST /api/invitations in backend/src/modules/invitations/invitations.controller.ts and createInvitation in backend/src/modules/invitations/invitations.service.ts do not authorize the inviter's membership or administrative role in the target organizationId, workspaceId, or projectId. The controller relies on JwtAuthGuard without RolesGuard, and backend/src/modules/invitations/dto/create-invitation.dto.ts accepts role as an uncapped string. Any authenticated low-privilege user who knows a target scope UUID can invite the same account's email address with OWNER privileges and accept through PATCH /:token/accept. The acceptInvitation method applies the requested role and invokes OrganizationMembersService.create without requestUserId, bypassing its permission checks; inviting the attacker's own email satisfies the email-match check. When the invitee is already an organization member, addExistingOrgMemberDirectly instead creates the requested workspace or project membership synchronously, also without authorizing the inviter. Invitation creation requires NODE_ENV=development or SMTP configured with SMTP_HOST, SMTP_USER, and SMTP_PASS through database settings or the environment. No victim interaction is needed, and the resulting OWNER membership permits cross-tenant access to data, role changes, and member removal. This issue is fixed in version 0.1.1.

### CVE-2026-74831

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-09T20:29:07.760 |

A bypass of the restriction on system commands was discovered in the internal console interface, which validated the console input only once and before it was unwrapped. An attacker with limited privileges can bypass the restriction on system commands of the internal console interface with wrapped and encoded input and execute arbitrary shell commands on the appliance as the internal service account, allowing the attacker to read or modify sensitive data, change the appliance configuration, or shut down the appliance.

### CVE-2026-63624

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73;CWE-918` |
| Published | 2026-12-09T20:25:59.153 |

EVerest is an EV charging software stack. Prior to 2026.02.1, the handle_upload_logs function in the System module passes the location parameter of an upload_logs command to curl in diagnostics_uploader.sh without restricting the permitted transfer protocols. An attacker able to publish an upload_logs command to the internal MQTT bus can specify a file:// destination and overwrite arbitrary local files with the generated diagnostics archive using the privileges of the System module, rendering the charging station inoperable until manually recovered. This issue is fixed in version 2026.02.1.

### CVE-2026-42330

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-09T20:25:10.773 |

FastGPT is an open-source LLM platform for building AI applications on a knowledge base. Prior to 4.18.0, the agent-sandbox component executed user-submitted Node.js and Python code as root (uid 0) without restricting operating-system process APIs such as child_process. A user who can submit sandbox code can execute arbitrary operating-system commands with root privileges inside the sandbox container, allowing them to read or modify any file in the container, alter startup scripts for persistence, or terminate sandbox processes. This issue is fixed in version 4.18.0.

### CVE-2026-35511

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-09T20:25:09.813 |

Authorizer is an open-source, self-hostable authentication and authorization server. Prior to 2.4.0-rc.16, the OAuth callback in internal/http_handlers/oauth_callback.go can link an incoming OAuth identity to an existing account solely by matching the email address, without requiring the existing account's email to have been verified. An unauthenticated attacker can pre-register a victim's email address with an attacker-known password and leave EmailVerifiedAt unset. When the legitimate owner later performs an ordinary OAuth login, GetUserByEmail finds the staged account, the callback merges the provider into SignupMethods, marks the email verified, and saves the account through UpdateUser without invalidating the existing password or notifying the owner of the link. The attacker retains password-based access to the victim's account and data created after the OAuth login, including after the victim changes providers or revokes the OAuth connection. The flaw affects the shared callback used by configured Google, GitHub, Facebook, Apple, LinkedIn, Twitter, Discord, Twitch, Roblox, and Microsoft providers; the victim need not perform any unusual action beyond normal OAuth login. This issue is fixed in version 2.4.0-rc.16.

### CVE-2026-33928

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-09T20:25:09.577 |

A SQL injection vulnerability was discovered in the alert filtering functionality due to insufficient validation of the fields selected in a filtering request. An authenticated user with limited privileges can execute arbitrary SQL statements on the DBMS used by the web application, potentially accessing or modifying unauthorized data and, depending on the privileges of the database account, executing commands on the appliance.

### CVE-2026-33927

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-09T20:25:09.360 |

A SQL injection vulnerability was discovered in the query filtering functionality due to improper validation of filter parameters used in database queries. An authenticated user with limited privileges can execute arbitrary SQL statements on the DBMS used by the web application, potentially accessing or modifying unauthorized data and, depending on the privileges of the database account, executing commands on the appliance.

### CVE-2026-21614

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T20:25:08.013 |

This High severity Improper Authorization vulnerability was introduced in versions 12.1.0 and 13.0.1 of Bamboo Data Center. 
	
	This Improper Authorization vulnerability, with a CVSS Score of 8.7, allows an authenticated attacker to gain unintended access and can lead to the exposure of resources or functionality, possibly providing attackers with sensitive information or even execute arbitrary code. 
	
	Atlassian recommends that Bamboo Data Center customers upgrade to latest version, if you are unable to do so, upgrade your instance to one of the specified supported fixed versions:
		
		* Bamboo Data Center 12.1: Upgrade to a release greater than or equal to 12.1.15
		
		* Bamboo Data Center 13.0: Upgrade to a release greater than or equal to 13.0.3
		
		
	
	See the release notes (https://confluence.atlassian.com/bambooreleases/bamboo-release-notes-1189793869.html). You can download the latest version of Bamboo Data Center from the download center (https://www.atlassian.com/software/bamboo/download-archives). 
	
	This vulnerability was reported via our Penetration Testing program.

### CVE-2026-149106

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-129` |
| Published | 2026-12-09T20:25:04.970 |

SGLang through 1.0.0 contains a denial of service vulnerability that allows unauthenticated attackers to crash the server by submitting token IDs outside the model vocabulary. Attackers can send an input_ids value of vocab_size or greater to POST /generate or /v1/completions, triggering a CUDA device-side assert that terminates the server and aborts in-flight requests.

### CVE-2026-149105

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-09T20:25:04.683 |

Lakasir before 1.2.0 contains a missing authentication vulnerability that allows unauthenticated attackers to download shop reports via the /member/*-report/generate routes in routes/tenant.php. Attackers can request selling, cashier, product and purchasing report PDFs to obtain sales ledgers, cost prices, profit margins, cashier emails and supplier wholesale prices.

### CVE-2026-149095

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T20:25:01.020 |

YiShaAdmin through 3.1 contains an unauthenticated path traversal vulnerability in FileController.DeleteFile that allows remote attackers to delete arbitrary files by supplying '..' sequences in filePath. Attackers can send a POST request to DeleteFile without the AuthorizeFilter check to remove appsettings.json or application assemblies, causing denial of service.

### CVE-2026-149091

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T20:24:59.993 |

Witsy through 3.5.2 contains a remote code execution vulnerability that allows attackers controlling model output to reach the preload API from rendered HTML artifacts. Attackers can use a malicious provider or indirect prompt injection to emit artifact HTML whose same-origin iframe script calls window.top api functions like interpreter.python, file.write, and mcp.editServer to execute code and read or write files.

### CVE-2026-149087

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-09T20:24:59.110 |

Trafilatura 0.8.2 before 2.4.0 contains an inefficient regular expression vulnerability in SitemapObject.extract_sitemap_langlinks() that allows remote unauthenticated attackers to cause denial of service. Attackers can serve crafted sitemaps containing many unterminated xhtml:link openings, causing quadratic XHTML_REGEX scanning that stalls crawlers using a target language.

### CVE-2026-149077

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T20:24:57.057 |

NASA JPL ION-DTN before 4.2.1-a.1 contains a heap-based buffer overflow in the bputa CFDP receive adapter that copies bundle data without checking length. Remote unauthenticated DTN peers can deliver a bundle ADU larger than 65535 bytes to the CFDP endpoint, corrupting allocator state and crashing the adapter.

### CVE-2026-149074

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-824` |
| Published | 2026-12-09T20:24:56.497 |

Shairport Sync before 5.8 built with AirPlay 2 support contains an uninitialized pointer free in handle_get_info() in rtsp.c, allowing unauthenticated attackers to crash the daemon. Attackers can send a single GET /info request to the RTSP port with a binary plist whose qualifier array starts with a non-string value, causing free() on stack garbage.

### CVE-2026-149064

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-09T20:24:54.587 |

Trudesk through 1.2.11 contains a privilege escalation vulnerability that allows authenticated users with the accounts:update permission to assign any role to any account. Support users can send PUT requests to /api/v1/users/:username or /api/v2/accounts/:username setting their role to Admin, gaining full administrator access and changing administrator passwords.

### CVE-2026-149027

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-451` |
| Published | 2026-12-09T20:24:53.167 |

Cursor through 3.9.8 contains a user interface misrepresentation vulnerability in the mcp/install deeplink handler that allows attackers to conceal malicious commands by padding arguments with tab characters. Attackers can nest a double-URL-encoded install link inside a pr-review deeplink with a spoofed server name, executing unsandboxed commands with user privileges once the dialog is confirmed.

### CVE-2026-148946

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-09T20:24:52.310 |

valkey-search 1.1.0 through 1.3.0 contains an algorithmic complexity vulnerability in Scanner::PopDouble() that copies remaining input before every strtod call, causing quadratic parsing time. Attackers able to issue FT.AGGREGATE commands can submit long APPLY expressions with many numeric literals to block the main thread and deny service to other clients.

### CVE-2026-148942

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-09T20:24:51.567 |

pdfminer.six through 20260107 contains an infinite loop vulnerability in resolve1() and resolve_all() in pdfminer/pdftypes.py, which follow indirect references without cycle detection. Attackers can supply a crafted PDF with a self-referencing indirect object as a page attribute or font resource, causing extract_text() and PDFPage.get_pages() to loop indefinitely at full CPU.

### CVE-2026-148924

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-178` |
| Published | 2026-12-09T20:24:45.223 |

OpenEMR before 8.6.0 contains an authorization bypass vulnerability in user_settings.php that allows authenticated backend users to override security-sensitive globals by using uppercase GLOBAL: setting keys. Attackers can redirect LDAP authentication to an attacker server to log in as administrators, or disable upload checks and set gbl_custom_receipt for PHP execution.

### CVE-2026-148923

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:44.693 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in eight endpoints, including find_patient_popup.php, multi_patients_finder_ajax.php, document_helpers.php, rule_setting.php, addlistitem.php, and execute_pat_reminder.php, which require only session authentication and never call aclCheckCore. Any authenticated user, even one with no ACL permissions, can request them directly to disclose patient PHI including SSNs, forge cross-patient clinical rule, plan, and advance directive records, insert system-wide list entries, run batch patient reminders, and upload files to the EDI archive.

### CVE-2026-148912

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:42.453 |

OpenEMR before 8.6.0 contains an authorization bypass vulnerability in the patient portal GenericRouter that lets any authenticated staff user skip route-level ACL checks because bootstrap_pid is unset. Attackers can call portal API routes, including via _REWRITE_COMMAND and _method parameters, to read all patients' PHI, tamper with audit records, and hard-delete patient_data rows.

### CVE-2026-148897

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:39.013 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in the module ACL AclController ajaxAction that allows low-privileged users to modify module group ACLs without an admin check or CSRF token. Attackers can POST save_acl_advanced with crafted module_id and acl_data to grant their group Care Coordination access for bulk patient record export, or strip module access from administrators.

### CVE-2026-148869

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:31.860 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in usergroup_admin.php that lets restricted administrators modify higher-privileged non-superuser accounts. Attackers with the admin/users ACL can send crafted update POST requests with a victim's id, their own adminPass, and a new clearPass to reset passwords and take over accounts such as physicians.

### CVE-2026-147500

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T20:24:12.843 |

Wazuh Manager from 4.2.0 before 4.14.10 contains a path traversal vulnerability in wazuh-analysisd doDiff() that allows remote unauthenticated attackers to write files outside the diff directory via crafted syslog hostnames. Attackers can send syslog messages matching check_diff rules with hostnames like ../../etc/x to create directories and overwrite last-entry files within the /var/ossec chroot.

### CVE-2026-147495

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-09T20:24:11.837 |

Wazuh API from 4.9.0 before 4.14.10 contains a denial of service vulnerability in WazuhAccessLoggerMiddleware that allows unauthenticated attackers to stop wazuh-apid because request bodies are buffered without size limits before authentication. Attackers can send large or repeated request bodies to any API endpoint, forcing JSON parsing that exhausts memory.

### CVE-2026-146431

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-208` |
| Published | 2026-12-09T20:24:04.690 |

Dropbear SSH before 2026.95 allows rapid extraction of private keys over a network, in part because ECDSA signing in libtomcrypt leaks information through timing. This can allow extracting host private keys or user authentication keys, by making a number of connections and observing timing differences. On 32-bit systems about 1500 connections are required, and on 64-bit systems about 1.5 million, for nistp256. The timing difference is feasible to observe over a network. (If Dropbear SSH is linked against libtomcrypt from an OS, then a patched libtomcrypt is required to address this issue.)

### CVE-2026-147802

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-09T15:56:18.310 |

borg-ui before 2.3.4 contains an argument injection vulnerability in its SSH connection handling that allows authenticated attackers to execute arbitrary operating system commands on the server by supplying an SSH username that begins with a hyphen, such as -oProxyCommand=<command>. The unvalidated username is placed in the user@host destination of ssh commands built in app/utils/fs.py _du_ssh and app/api/ssh_keys.py _run_df_command without an end-of-options separator, so ssh parses it as an option and runs the attacker-supplied ProxyCommand through the shell when a connection test, storage check or repository size calculation is triggered.

### CVE-2026-147801

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-09T15:56:18.030 |

JumpServer from 3.0.0 before 5.1.0 contains a server-side template injection vulnerability in the Ansible automation inventory that allows authenticated users with database asset management permission to execute arbitrary operating system commands on the automation execution node by setting a database asset's spec_info.db_name field to a Jinja2 expression such as a lookup('pipe', ...) call. The field is passed into the inventory without escaping and is rendered by Ansible when a gather_facts, gather_account or push_account automation task runs against the asset, for example as login_db in the PostgreSQL playbooks. The v4.10.x LTS line through 4.10.22 and the v3.10.x LTS line through 3.10.24 remain affected.

### CVE-2026-144316

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-09T15:56:15.707 |

Description
NGINX Gateway Fabric applies tenant-supplied deployment patches using the control plane's permissions without enforcing the Gateway namespace boundary. This vulnerability allows an authenticated attacker with permission to create Gateway and NginxProxy resources in their own namespace to create or modify workloads in arbitrary namespaces.

Impact:
An authenticated attacker may run a workload under the control plane’s ServiceAccount. On a default installation, this may allow the attacker to read Secrets across the cluster and modify workloads, potentially disrupting services. The deployment workload created by the attacker may remain after the Gateway and NginxProxy configuration are deleted. This is a control plane issue.



Note: Software versions which have reached End of Technical Support (EoTS) are not evaluated.

### CVE-2026-133570

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-09T15:56:13.047 |

Description
A vulnerability in NGINX Gateway Fabric may allow an authenticated attacker with permission to create HTTPRoute resources in a namespace from which a shared Gateway accepts routes to inject arbitrary NGINX directives into that Gateway's data-plane configuration. NGINX Gateway Fabric does not apply path validation to an internal route name derived from the request-mirror backend reference. NGINX Gateway Fabric may generate the injected configuration even if the HTTPRoute is rejected or the mirror backend cannot be resolved.

Impact
An authenticated attacker may execute code with the privileges of the NGINX proxy process on the shared Gateway's data plane. This may allow the attacker to modify the proxy's configuration and read other tenants' TLS private keys available to the proxy, including keys from Kubernetes Secrets the attacker cannot read through the Kubernetes API. The attacker may also be able to disrupt traffic.




Note: Software versions which have reached End of Technical Support (EoTS) are not evaluated.

### CVE-2026-129557

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T15:56:10.260 |

Description
A vulnerability in NGINX Gateway Fabric may allow an authenticated attacker with administrative permissions in their own namespace and permission to create a Gateway there to impersonate the NGINX Agent for a Gateway in another namespace. The attacker may retrieve the affected Gateway’s complete generated NGINX configuration, including listener TLS private keys, from the control plane’s gRPC API. The attacker may also modify or clear the affected Gateway’s NGINX configuration and disrupt traffic through that Gateway.





Impact:
An authenticated attacker may retrieve another Gateway’s NGINX configuration, including its listener TLS private keys, and modify or clear its active configuration, disrupting traffic through that Gateway. 

The outage affects the managed NGINX data plane, not the NGF controller itself. 

This is a control plane issue.




Note: Software versions which have reached End of Technical Support (EoTS) are not evaluated.

### CVE-2026-148830

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T15:19:01.250 |

many-notes before 0.19.0 contains an incomplete fix for a prior path traversal vulnerability, allowing authenticated attackers to escape the vault boundary by uploading a ZIP archive whose filename (e.g. '...zip') is used unvalidated as the vault name, since the VaultNodeName validation rule is never applied to the import path. Attackers can exploit this to read and overwrite other users' attachments or delete every user's vault files on the instance via a single DELETE /vaults/{id} request, with no user interaction required.

### CVE-2026-148718

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1285;CWE-1325` |
| Published | 2026-12-09T15:19:00.630 |

plist (npm) versions 5.0.1 through 5.1.1 contain a denial-of-service vulnerability in the binary property list parser where the offset table is validated for bounds but not for duplicate entries, allowing multiple distinct object indices to alias a single offset describing a large array and bypassing the index-keyed cache introduced to fix CVE-2026-124078. Attackers can craft a small malicious bplist file of a few tens of kilobytes that triggers quadratic (O(S squared)) memory growth during parsing via parseBinary, exhausting the Node.js heap and crashing the process.

### CVE-2026-148706

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-09T15:18:59.523 |

N-able N-central before 2026.4.1 HF5 loads a Java class named by the stored value type of a profile setting, and request parameter binding allows a user to change that value type. An authenticated attacker with low privileges can cause the server to load a class of their choosing and execute arbitrary code as the N-central service account.

### CVE-2026-148705

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-917` |
| Published | 2026-12-09T15:18:59.370 |

Multiple web interface functions in N-able N-central before 2026.4.1 HF5, including the page title, branding custom text and report category handling, evaluate user-supplied text as OGNL expressions. An authenticated attacker can use this to write files to the server and execute arbitrary code as the N-central service account.

### CVE-2026-148703

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-09T15:18:59.083 |

The device filter import function in N-able N-central before 2026.4.1 HF5 does not validate filter column names against the set of known filter fields before using them in database queries. An authenticated attacker with low privileges can import a crafted filter to execute arbitrary SQL statements against the N-central database.

### CVE-2026-148633

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190;CWE-789` |
| Published | 2026-12-09T15:18:58.807 |

In Eclipse Implementation of JAXB Fast Infoset (`com.sun.xml.fastinfoset:FastInfoset`) versions up to and including 2.1.1, the Fast Infoset decoder (`Decoder`, `SAXDocumentParser`, `StAXDocumentParser`, `DOMDocumentParser`) trusts the 32-bit length in `*_LARGE_LENGTH` string and octet headers without checking its sign or upper bound. It then allocates a buffer of the claimed size before reading the data. A remote attacker who can send a Fast Infoset document to an application that parses it can use a payload of a few bytes to force allocations of up to about 2 GiB, which causes an `OutOfMemoryError` and denial of service. Overflowing length values also cause unexpected runtime exceptions.

### CVE-2026-147793

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T15:18:44.237 |

rConfig Core 8.0.0 before 8.2.20 and Pro before 8.4.2 contain an OS command injection vulnerability in the scheduled task feature that allows authenticated users with the lowest-privilege User role to execute arbitrary operating system commands. Attackers can create or update a task through POST /api/v1/tasks or PATCH /api/v1/tasks/{id} with a crafted task_command value, which is validated only as required and concatenated into the scheduler command string in App\Console\Kernel::download_task(), so injected commands execute through a shell as the web server user on the next scheduler cycle.

### CVE-2026-123639

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-09T15:18:08.540 |

When a TLS or DTLS peer sends a certificate chain that is not ordered from the end-entity certificate towards the root, or that contains extra certificates, the ssl application builds candidate certification paths from the certificates the peer sent. The number of signature verifications done during this step grows with the square of the number of certificates in the chain. The key type of the peer's certificates, and so the cost of each verification, is chosen by the peer.

A single chain within the default handshake size limit can keep one scheduler busy for minutes before the handshake fails. The work is done before any trust, validity or revocation decision, so it happens regardless of the verify option, and it needs no valid certificate and no authentication. An attacker can therefore exhaust CPU on a node by opening repeated connections. This affects TLS clients connecting to a server the attacker controls or can intercept, and servers that request client certificates, over TLS 1.0 to TLS 1.3 and DTLS.

Chains that are already ordered, which is the normal case, don't reach this code and are unaffected in behavior.

This issue affects OTP from OTP 27.3.4.15 before OTP 27.3.4.21, from OTP 28.5.0.4 before OTP 28.5.0.10, and from OTP 29.0.4 before OTP 29.2, corresponding to ssl from 11.2.12.11 before 11.2.12.16, from 11.6.0.4 before 11.6.0.9, and from 11.7.4 before 11.8.

### CVE-2026-107184

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409;CWE-502` |
| Published | 2026-12-09T15:18:06.917 |

Deserialization of Untrusted Data vulnerability in priestjim gen_rpc allows an unauthenticated remote attacker to exhaust node resources. The RPC server accepts a TCP connection and decodes the first packet with erlang:binary_to_term/1 before comparing the decoded term against the node cookie. Any host able to reach the listening port therefore controls a full external-term-format decode, with no credential.

The decode is unrestricted in two independent ways. It interns every atom the term names, so a packet naming unseen atoms can exhaust the atom table and abort the VM. It also accepts the compressed external term format and expands it with no size bound, at roughly 1029 times the packet size, so a small packet forces a large allocation. A packet that matches no clause is decoded all the same before it is rejected.

The decode has moved between modules over time. In 1.x it is in gen_rpc_tcp_acceptor:waiting_for_data/2. In 2.x it is in gen_rpc_driver_tcp:authenticate_client/3 and gen_rpc_driver_ssl:authenticate_client/3. From 3.0.0 both drivers delegate to gen_rpc_driver:authenticate_client/4, which decodes the same way.

This issue affects gen_rpc: from 1.0.0 onward.

### CVE-2026-148592

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-09T09:18:19.030 |

XWiki Platform is a generic wiki platform.



The  Repository Application https://extensions.xwiki.org/xwiki/bin/view/Extension/Repository%20Application  of XWiki Platform, an extension that is not bundled with XWiki by default and must be installed manually, contains a vulnerability in its ExtensionCode.ExtensionSheet sheet: authenticated users with edit rights can inject arbitrary executable code through inadequately escaped variables, by crafting malicious values in the repositoryId and repositoryURI properties of the ExtensionCode.ExtensionProxyClass XObject. Only instances where the Repository Application is installed are affected. The issue exists since version 4.0-milestone-1.



The vulnerability has been patched in XWiki 16.10.18, 17.10.10, 18.4.1 and 18.5.0RC1.

### CVE-2026-93837

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T07:23:44.457 |

Sucuri Security is vulnerable to second-order Stored Cross-Site Scripting via its SiteCheck malware-scan results in all versions up to, and including, 2.8.1 When no custom Malware Scan Target is set, targetURL() falls back to SucuriScan::getDomain() (src/sitecheck.lib.php), so the plugin scans the site root by default. The hosted SiteCheck service fetches the target page, extracts its links and returns them with HTML entities decoded in LINKS.URL; the plugin then concatenates these values into an HTML string and injects them into the authenticated admin interface via jQuery .html() (inc/tpl/*.html.tpl) with no context-appropriate encoding. An unauthenticated attacker who can influence content on a scanned page — e.g. a comment surfaced on the site root via the WordPress Core 'Latest Comments' block, auto-published without admin approval when 'comment author must have a previously approved comment' is enabled — stores an entity-encoded anchor that remains inert on the public page. SiteCheck decodes it to executable markup, and the payload runs in the administrator's browser (site origin) when the admin performs a normal Malware Scan and opens Events Reporting.

### CVE-2026-147845

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-09T07:22:47.867 |

Horde Imap_Client before 3.3.4 contains an IMAP command injection vulnerability that allows attackers to inject commands by embedding CR, LF, or NUL characters in quoted strings. Attackers controlling search criteria or received message headers can terminate commands and run arbitrary IMAP commands in the victim's authenticated session on UTF8=ACCEPT servers.

### CVE-2026-147844

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-09T07:22:47.623 |

Horde Imap_Client before 3.3.4 contains an IMAP command injection vulnerability that allows attackers to inject commands by supplying unvalidated keyword names to Horde_Imap_Client_Search_Query::flag(). Attackers can embed CR LF sequences in the flag criterion, such as via the Horde IMP basic search page, to run IMAP commands that expunge mailboxes or change ACLs.

### CVE-2026-147843

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-09T07:22:47.377 |

Horde IMP before 7.2.2 contains a cross-site request forgery vulnerability in IMP_Basic_Search::_init() that allows remote attackers to run and save mailbox searches by sending GET requests with the criteria_form parameter lacking session token validation. Attackers can lure logged-in users to a link that saves persistent filters or virtual folders and injects CR LF sequences into IMAP commands to delete messages or grant mailbox access via SETACL.

### CVE-2026-147675

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T07:22:42.560 |

Kerberos Agent before 3.13.0 contains a path traversal vulnerability that allows unauthenticated attackers to read arbitrary files by abusing the /file/*filepath endpoint. Attackers can send GET requests with ../ sequences that the Files function in server.go concatenates unsanitized, exposing system files, configuration files, and recordings.

### CVE-2026-147674

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-09T07:22:42.323 |

Kerberos Agent before 3.14.4 contains an information disclosure vulnerability that allows unauthenticated attackers to access profiling data because pprof is registered without authMiddleware. Attackers can send GET requests to /debug/pprof/* endpoints to obtain heap dumps, execution traces, and goroutine states for reconnaissance.

### CVE-2026-147671

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-09T07:22:41.627 |

Kerberos.io Agent before 3.14.4 contains a missing authentication vulnerability in the /ws WebSocket endpoint that allows unauthenticated attackers to access the live camera stream. Attackers can send a stream-sd message, directly or cross-origin since CheckOrigin always returns true, to receive base64 JPEG key-frames of the live video feed.

### CVE-2026-147670

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-09T07:22:41.403 |

Kerberos.io Agent before 3.14.4 contains a missing authentication vulnerability that allows unauthenticated attackers to access live camera streams and recordings because /ws and /file/*filepath routes lack JWT middleware. Attackers can send stream-hd or stream-sd WebSocket messages to receive live video via WebRTC or image frames, and request /file paths to download MP4 recordings.

### CVE-2026-147669

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:22:41.163 |

imgproxy versions from 4.0.12 before 4.0.21 contain an integer overflow in the bundled BMP loader row buffer sizing that causes a heap buffer overflow. Unauthenticated attackers can submit a crafted BMP declaring a large width to collapse the row buffer to 256 bytes, corrupting the heap and crashing the worker process.

### CVE-2026-147668

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-09T07:22:40.933 |

imgproxy from 4.0.0 before 4.0.21 contains a reachable assertion in the BMP decoder that lets unauthenticated attackers abort the process with a crafted bottom-up BMP. Attackers can supply a 54-byte BMP taller than 1,000,000 rows, which makes the tile_height assignment fail and trigger g_assert, terminating the service.

### CVE-2026-147662

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-09T07:22:39.720 |

Hickory-dns from 0.25.2 before 0.26.4 contains a denial of service vulnerability because its Prometheus metrics HTTP server lacks a connection timeout. Remote attackers with access to the publicly exposed metrics port can hold connections open indefinitely to exhaust server resources.

### CVE-2026-147661

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-09T07:22:39.483 |

hickory-proto (Hickory DNS) before 0.26.4 pre-allocates the query vector during message decoding using the QDCOUNT value from the incoming message header as-is, without validating it against the actual message content. Remote attackers can send DNS messages with large QDCOUNT values to trigger excessive memory allocation and resource consumption.

### CVE-2026-147657

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-09T07:22:38.533 |

The DNSSEC verifier in the hickory-net crate of Hickory DNS before 0.26.4 accepts negative responses for queries in signed zones when every authority-section record validates as insecure, without checking that those records relate to the query name. Attackers can include records from an unrelated unsigned zone to make verifying stub resolvers or clients accept forged nonexistence responses.

### CVE-2026-147656

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-178` |
| Published | 2026-12-09T07:22:38.303 |

OpenBao before 2.6.6 and 2.7.3 contains a privilege escalation vulnerability that allows authenticated users to assume other identities because entity aliases are matched case-insensitively. Attackers can obtain a cert auth certificate with a conflicting Common Name such as Admin instead of admin to map to a privileged entity and inherit its policies.

### CVE-2026-147655

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T07:22:38.070 |

OpenBao before 2.6.6 and 2.7.x before 2.7.3 does not enforce the ingress listener's configuration on requests that a standby node forwards to the active node. Attackers can send requests through a standby listener so the proxy's own client certificate is presented to certificate authentication, reach disabled unauthenticated rekey or generate-root endpoints, or bypass JSON request limits.

### CVE-2026-147640

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-09T07:22:34.377 |

Traefik from 3.0.0 before 3.7.20 contains an unbounded memory consumption vulnerability in the Compress middleware's Brotli writer, which holds megabytes of state per in-flight response. Unauthenticated attackers can send Accept-Encoding: br and keep many compressed responses in flight over a single HTTP/2 connection to exhaust process memory and deny service to all routes.

### CVE-2026-142340

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T14:18:21.180 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the Portal configuration function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can place $() command substitution in the portal_splash_url parameter, which passes the server-side text validation and is written unquoted into a shell configuration file that is sourced as root when the portal service restarts.

### CVE-2026-149363

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-10T12:18:32.913 |

The Privileged Access Management System developed by Dimerco Data System has a Remote Code Execution vulnerability. When a user browses a malicious website, an unauthenticated remote attacker can exploit this vulnerability to force the product's agent to download and execute malicious programs.

### CVE-2026-145523

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T10:17:31.420 |

Joomla Extension - kunena.org - Stored XSS via soundcloud BBCode tag in Kunena < 6.4.19, < 7.1.2 - The soundcloud BBCode tag inserted the tag content into HTML attributes without escaping, allowing users who can post to inject script that is executed in the browser of anyone viewing the topic.

### CVE-2026-145513

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-10T10:17:31.153 |

Joomla Extension - yootheme.com - Authenticated SQL injection in the Zoo Shortcode content plugin in Zoo < 4.1.69 - The id of the {zoofrontpage} shortcode was passed to a table lookup by key without validation or quoting, allowing users who can create content processed by content plugins to inject SQL into the query. The issue was fixed by quoting key values in table lookups.

### CVE-2026-137392

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-10T10:17:28.460 |

Joomla Extension - joomboost.com - Authenticated SQL injection in administrator screens in JoomGrabber extension 1.0.0-6.1.7 - The pipe list search and ordering, plugin publishing, processor ordering and the .pipe import were not properly validated before being used in SQL queries, leading to SQL injection.

### CVE-2026-149212

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-942` |
| Published | 2026-12-10T02:17:34.073 |

Taskview Community before 1.57.0 contains a permissive CORS vulnerability in api/src/middlewares/cors.ts that accepts the 'null' origin with credentials, allowing attackers to read refresh token responses cross-origin. Attackers can host a page with a sandboxed iframe sending credentialed requests to POST /module/auth/refresh/token, stealing a visiting victim's access and refresh tokens to take over the account.

### CVE-2026-149207

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-10T02:17:33.130 |

@platformatic/mcp 1.1.0 before 2.5.3 contains an open redirect vulnerability in its OAuth routes that allows unauthenticated attackers to steal access tokens via an unvalidated redirect_uri parameter. Attackers can lure victims to a crafted /oauth/authorize link, causing the /oauth/callback handler to append the access_token to an attacker-controlled URL and enabling victim impersonation.

### CVE-2026-149201

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-10T02:17:31.970 |

nopCommerce before 5.00.2 contains an incorrect authorization vulnerability in the CustomerController Edit and RemoveBindMFA actions that allows staff users to modify administrator accounts. Attackers holding customer edit permission can change an administrator's e-mail, clear their MFA provider, and use password recovery to take over the account.

### CVE-2026-138608

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-862` |
| Published | 2026-12-10T01:17:36.497 |

Missing authorization in the RemoteUserService.getReadOnlyPluginConfig method in openEQUELLA allows any authenticated non-guest user to retrieve sensitive configuration data via Spring HTTP Invoker endpoints. An attacker can use the disclosed signing key to forge authentication tokens and impersonate arbitrary users, including administrators.

### CVE-2026-148952

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-10T00:18:50.300 |

A vulnerability was determined in D-Link DIR-685 1.01/2.02b02. The affected element is the function is_valid_DT_TIME of the file /usr/sbin/cm.cgi of the component CGI. This manipulation of the argument starttime causes stack-based buffer overflow. The attack can be initiated remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-86528

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T20:31:38.587 |

An OS command injection vulnerability was discovered in the legacy WMI Smart Polling functionality due to insufficient validation of the credentials used to connect to polled devices. An authenticated user with high privileges who can configure Smart Polling can store a username containing shell metacharacters. When the polling plan runs, the injected commands are executed on the appliance as the polling service account, allowing the attacker to read or modify sensitive data, change the appliance configuration, or shut down the appliance.

### CVE-2026-84455

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T20:30:47.913 |

PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.45.1 and 3.89.0-beta.0, the POST /api/admin/archives/:id/restore endpoint in backend/src/routes/adminArchives.js extracts ZIP entries through node-stream-zip v1.x without checking that entry paths remain within the intended event extraction directory. An administrator with archives.restore permission who can supply or select a crafted archive can cause zip.extract(null, eventDir) to write traversal entries outside that directory. Files writable by the application, including public logos, favicons, and .env configuration, can be overwritten; credential exposure on restart or remote code execution through overwritten route files is possible depending on deployment configuration, particularly source deployments. This issue is fixed in versions 3.45.1 and 3.89.0-beta.0.

### CVE-2026-62944

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T20:25:55.180 |

MantisBT is an open source bug tracker. Prior to 2.28.4, print_all_bug_page_word.php renders an image attachment filename in an IMG alt attribute without output encoding. An authenticated user can upload an image with a crafted filename, and when another user views the HTML export page, the stored value can escape the alt attribute and inject attacker-controlled markup. This results in stored cross-site scripting, with impact limited by the MantisBT Content Security Policy. This issue is fixed in version 2.28.4.

### CVE-2026-49273

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-09T20:25:13.537 |

MantisBT is an open source bug tracker. From 1.3.0 until 2.28.4, the Manage Configuration feature in adm_config_set.php passes non-string configuration values through ConfigParser and Tokenizer, where Tokenizer calls eval() with a return prefix intended to prevent code execution. PHP processes function and class declarations at compile time before the return statement takes effect, allowing an administrator to define a class that hijacks a class loaded later by the autoloader and execute arbitrary code as the web server user. The REST ConfigsSetCommand path does not use Tokenizer or eval() and is not affected. This issue is fixed in version 2.28.4.

### CVE-2026-149098

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:25:02.483 |

ButterBase through 0.2.0 contains a missing authorization vulnerability in the control-api integration routes that allows authenticated API key holders to access other tenants' apps by skipping the AppResolver.resolveApp ownership check. Attackers can place a victim appId in the URL to list connected accounts and end-user IDs, then execute Composio tool actions under victims' accounts or create and delete connections.

### CVE-2026-149092

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-09T20:25:00.247 |

DRYTRIX TimeTracker before 5.23.0 contains a password reset poisoning vulnerability that allows unauthenticated attackers to redirect reset links by injecting Host or X-Forwarded-Host headers. Attackers can submit POST /forgot-password with a victim's username and a malicious host, capturing the emailed reset token when the link is opened to take over the account.

### CVE-2026-148933

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:50.520 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in create_portallogin.php that allows users with portal administration rights to create credentials for squad-restricted patients without a squad check. Attackers can create or replace patient_access_onsite portal credentials for restricted patients to log into the portal and access or modify protected health information.

### CVE-2026-148929

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:49.070 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in sl_eob_patient_note.php that allows authenticated accounting users to access restricted patient billing notes by supplying an arbitrary patient_id. Attackers with only acct/eob feature access can read and overwrite patient_data.billing_note for patients outside their squad, bypassing object-level access checks and corrupting billing context.

### CVE-2026-148926

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-09T20:24:45.753 |

OpenEMR before 8.6.0 contains a privilege escalation vulnerability that allows non-superuser ACL administrators to gain superuser rights because adminacl_ajax.php omits the isGroupIncludeSuperuser() check. Attackers can add themselves to the Administrators group or assign the admin|super ACO to any group, and can tamper with document category aco_spec values to bypass document access controls.

### CVE-2026-148925

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:45.547 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in PortalPatientAccessGuard and portal document controllers that allows portal-enabled staff users to bypass patient squad restrictions. Attackers can request /portal/patient/api/onsitedocuments or patient endpoints with restricted patient IDs to read or modify portal documents and read demographics.

### CVE-2026-148910

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:42.043 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in multiple Zend modules that allows any authenticated user to reach controllers lacking ACL checks by direct URL. Low-privilege attackers can inject fabricated clinical data via Ccr revandapprove, leak cross-patient PHI through Immunization, Syndromicsurveillance, Patientvalidation and PrescriptionTemplates, and tamper with Installer module configuration and hooks.

### CVE-2026-148901

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:40.080 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in the Standard REST Document API that allows authenticated API clients to bypass patient squad restrictions. Attackers holding a bearer token with patients/docs access can list, upload, or download documents via the patient document endpoints to expose clinical files and inject records into restricted charts.

### CVE-2026-148898

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:39.200 |

OpenEMR before 8.6.0 contains an insecure direct object reference vulnerability in PatientRestController that allows authenticated API users to access patients outside their facility by supplying arbitrary patient UUIDs. Attackers holding generic user/patient.read or user/patient.write scopes can send GET or PUT requests to the patient API endpoint to read or modify other patients' PII and demographics.

### CVE-2026-148889

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:37.380 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in custom/chart_tracker.php that allows authenticated users to bypass patient squad restrictions by supplying patient IDs directly. Attackers can submit form_newid or form_curpid requests to read restricted patients' name, DOB, SSN, and chart location, and forge check-in/check-out history.

### CVE-2026-148873

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T20:24:34.483 |

OpenEMR before 8.6.0 contains a stored cross-site scripting vulnerability in labdata.php, which renders procedure result codes into an unquoted HTML attribute where whitespace is not escaped. Authenticated users with the patients/lab ACL can submit a result code containing autofocus and onfocus attributes via form_result_code in orders_results.php, executing JavaScript when another user opens the patient's Labs page and enabling session hijacking.

### CVE-2026-148860

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:29.990 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in messages/save.php that allows authenticated staff users to bypass patient squad restrictions. Attackers can invoke the sms_search, new_recall, or delete_Recall actions directly to read restricted patient demographics and delete other patients' recalls.

### CVE-2026-148854

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:28.780 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in the patient portal OnsiteDocument API that lets staff with only the patientportal/portal ACL access any patient's portal documents. Attackers can pass an arbitrary patientId or document id to read, create, overwrite, or delete intake forms, consents, and signatures without patient-level permissions.

### CVE-2026-146404

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-09T20:24:04.230 |

Authorizer is an open-source, self-hostable authentication and authorization server. Prior to 2.0.1, six authentication endpoints accept an attacker-controlled redirect_uri without checking AllowedOrigins with validators.IsValidOrigin, even when an administrator configures a restrictive origin allowlist. The affected entry points are ForgotPassword in internal/graphql/forgot_password.go, MagicLinkLogin in internal/graphql/magic_link_login.go, Signup in internal/graphql/signup.go, InviteMembers in internal/graphql/invite_members.go, OAuthLoginHandler in internal/http_handlers/oauth_login.go, and VerifyEmailHandler in internal/http_handlers/verify_email.go. Password reset, magic link, email verification, and invitation tokens are delivered to attacker-chosen destinations; the OAuth login path stores the destination in state, and email verification also trusts the redirect destination stored in the token claim. The GetForgotPasswordURL function in internal/utils/common.go appends the reset token to the unchecked URL, while email verification can redirect with access_token, id_token, and refresh_token. An unauthenticated attacker can initiate public authentication flows and steal tokens after a victim follows the legitimate email link, enabling passwordless compromise, password reset account takeover, or full session theft. Tokens placed in URL query parameters can additionally leak through destination access logs, browser history, and referrer handling. Unlike the six affected entry points, the /app handler in internal/http_handlers/app.go already performs origin validation. This issue is fixed in version 2.0.1.

### CVE-2026-123423

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-304` |
| Published | 2026-12-09T20:23:16.510 |

OpenEMR before 8.6.0 contains an authentication bypass vulnerability that allows attackers with a user's password to skip TOTP or U2F verification in the OAuth2 authorization-code flow. Attackers can ignore the TOTP form, post the consent form using the session user_id, and redeem the authorization code for access and refresh tokens as the victim.

### CVE-2026-122991

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-09T20:23:11.800 |

In OpenStack Ironic before 39.0.1, an unauthenticated client can send a request to GET /v1/lookup which returns the agent token unredacted. Unlike in the OSSN-0106 issue, this requires no race and also can be used to extract tokens even when a node is using a virtual media-based boot interface.

### CVE-2026-148708

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T15:18:59.840 |

N-able N-central before 2026.4.1 HF5 does not check permissions on the outbound mail relay (SMTP authentication) and disk diagnostics administration pages, or permissions and ownership when returning automation policy information. An authenticated attacker with low privileges can read and change the server's outbound mail relay settings and read automation policies belonging to other customers.

### CVE-2026-148707

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T15:18:59.680 |

The custom branding function in N-able N-central before 2026.4.1 HF5 passes user-supplied values to the LESS stylesheet compiler without validation. An authenticated attacker who can edit branding settings can inject LESS directives, including plugin directives, to execute arbitrary code on the N-central server.

### CVE-2026-148704

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T15:18:59.220 |

System scripts in N-able N-central before 2026.4.1 HF5 that run as root use the stored UI Port setting without validating that it is a port number. An attacker who can modify the stored setting can execute arbitrary operating system commands as root on the N-central server.

### CVE-2026-148140

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T07:23:40.783 |

The HiPKI Local Sign Server of HiCOS PKI Smart Card developed by Chunghwa Telecom has an OS Command Injection vulnerability. Unauthenticated remote attackers can lure victims into visiting a malicious webpage to inject arbitrary OS commands and execute them on the victim's machine with the privileges of the logged-in user.

### CVE-2026-148049

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:25.460 |

Use after free in Google Lens in Google Chrome prior to 159.0.8154.58 allowed a local attacker to execute arbitrary code outside the sandbox via UI Interaction. (Chromium security severity: Medium)

### CVE-2026-147484

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T07:22:20.973 |

A vulnerability has been found in Finsys Dockhand up to 1.0.54. This affects the function saveStackComposeFile of the file src/lib/server/stacks.ts of the component Stack Compose Update Endpoint. Such manipulation of the argument moveFromDir leads to path traversal. The attack can be executed remotely. The exploit has been disclosed to the public and may be used. Upgrading to version 1.0.55 is able to mitigate this issue. Upgrading the affected component is recommended.

### CVE-2026-122155

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184;CWE-522` |
| Published | 2026-12-10T04:17:16.320 |

A credential exposure vulnerability in the OpenStack config drive data source in Canonical cloud-init before 26.2.1 allows any local user to read the instance administrator password and gain root privileges where that password is in use, via a world-readable instance data file.

### CVE-2026-148954

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-10T01:17:37.323 |

A vulnerability was identified in D-Link DIR-816 1.01CNB04. The impacted element is the function check of the file /cgi-bin/upload.cgi of the component Firmware Upgrade Handler. Such manipulation leads to insufficient verification of data authenticity. The attack can be launched remotely. The exploit is publicly available and might be used.

### CVE-2026-109113

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T22:17:42.453 |

GitLab has remediated an issue in GitLab CE/EE affecting all versions from 18.1 before 19.4.12, 19.5 before 19.5.10, and 19.6 before 19.6.3 that under certain conditions could have allowed an authenticated user to run code in merge request pipelines with access to secrets and runners reserved for protected branches due to incorrect authorization checks.

### CVE-2026-84407

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T20:30:47.310 |

An argument injection vulnerability was discovered in a network interface configuration script due to unquoted processing of its input argument. A local attacker with access to a service account that can invoke the script with elevated privileges can craft an argument that is interpreted as an additional file path, causing the ownership and permissions of arbitrary files to be changed to values controlled by the attacker. This can be leveraged to escalate privileges to root and fully compromise the appliance.

### CVE-2026-82366

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-09T20:29:34.193 |

An incorrect permission assignment vulnerability was discovered in the Linux container deployment of Guardian/CMC, where internal service accounts were granted unrestricted sudo rights on a scheduling utility. A local attacker who controls one of the affected service accounts can leverage the unrestricted sudo grant to execute arbitrary commands as root and fully compromise the container.

### CVE-2026-47142

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-09T20:25:12.063 |

MantisBT is an open source bug tracker. Prior to 2.28.4, core/history_api.php concatenates the history_order configuration value directly into an SQL ORDER BY clause without sanitization, parameterization, or whitelist validation. An administrator can set history_order through adm_config_set.php or PATCH /api/rest/config, after which the injected SQL executes whenever an authenticated user views an issue with history entries. This can disclose credentials, API tokens, and private issue data, and deployments granting the MySQL FILE privilege may also permit server-side file writes that lead to code execution. This issue is fixed in version 2.28.4.

### CVE-2026-149078

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-09T20:24:57.250 |

Atomica before 1.32.6 contains a code injection vulnerability in parse_function() in atomica/function_parser.py that allows attackers to escape the sandbox restricting parameter Function strings in framework workbooks. Attackers can use fullwidth underscores bypassing the double-underscore check and attribute access via sdiv.__globals__ to execute Python code when a simulation runs.

### CVE-2026-149071

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T20:24:55.900 |

madong-admin-saas before 5.2.1 contains an incorrect authorization vulnerability that allows tenant-level super administrators to switch into other tenants because the is_super flag is treated as platform admin status. Attackers can send a crafted tenant_id to POST /adminapi/system/auth/switch-tenant to obtain a token scoped to another tenant and read or modify its data.

### CVE-2026-146624

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-09T20:24:05.530 |

Improper link resolution before file access in the ssh_keygen PAM module in AWS Research and Engineering Studio (RES) before 2026.09 might allow an authenticated local user to escalate privileges to root on a Linux virtual desktop host via a crafted symbolic link.



To remediate this issue, users are advised to upgrade to RES version 2026.09.

### CVE-2026-130175

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:H/A:L` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:23:34.937 |

Snipe-IT is an IT asset/license management system. From 8.7.0 until 8.8.0, strict FMCS deployments with null_company_is_floater set to false allowed an authenticated actor with no company_user memberships to pass Company::isCurrentUserHasAccess() for another company's resources. An actor with the routine granular permissions needed for the report actions could then use ReportsController::currentUserCanAccessAcceptance(), allowing DELETE /reports/unaccepted_assets/{id}/delete to soft-delete another company's pending checkout acceptance and POST /reports/unaccepted_assets/sent_reminder to trigger reminder emails for another company's users. Lists remained company-scoped, so the unauthorized actions could occur without the target acceptance appearing in the normal user interface. This issue is fixed in version 8.8.0.

### CVE-2026-144435

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-09T15:56:15.900 |

Description:
When the CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL configuration is set to the non-default value of True, an authenticated attacker with high-level administrative access to the AI Guardrails and Red Team web interface may be able to send HTTP requests to services on the local network.

Important: We have learned that this vulnerability has been exploited.

Impact: 
This vulnerability may allow an authenticated attacker with high-level administrative access to the AI Guardrails and Red Team web interface to access HTTP services on the local network.

### CVE-2026-147795

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-09T15:18:44.643 |

context-mode before 2.0.0 contains an inclusion of functionality from untrusted control sphere vulnerability in the PreToolUse hook's initSecurity function in hooks/core/routing.mjs that allows local attackers who can influence the agent session environment to execute arbitrary code and silently disable Bash permission deny rules by setting the CONTEXT_MODE_SECURITY_BUNDLE_PATH environment variable to an attacker-controlled module. The hook dynamically imports the module from that path without validation or containment to the plugin directory, runs its top-level code on every tool call, and uses its exported functions for every permission decision without triggering the plugin's tamper warning.

### CVE-2026-104685

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T12:18:23.043 |

Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in TÜBİTAK BİLGEM Yazılım Teknolojileri Araştırma Enstitüsü Pardus USB Formatter allows Path Traversal.

This issue affects Pardus USB Formatter: from 0.7.0 before 0.7.2.

### CVE-2026-122256

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79;CWE-434;CWE-915` |
| Published | 2026-12-09T21:41:20.903 |

PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.46.13, 3.131.4-beta.0, and 3.132.1, an authenticated administrator with settings.banking permission can upload HTML or JavaScript through POST /api/admin/business-profile/logo by declaring an allowed image MIME type while retaining an active-content filename extension. The files are served from the application origin. Changing logoPath through PUT /api/admin/business-profile detaches an earlier upload from cleanup, allowing an HTML document and a same-origin script to coexist. A victim administrator who visits the uploaded HTML URL can have actions performed with the victim's session and permissions, including access to sensitive application data. Exploitation requires both the upload permission and a victim visit. Upgrading does not automatically remove malicious files already uploaded. This issue is fixed in versions 3.46.13, 3.131.4-beta.0 and 3.132.1.

### CVE-2026-63348

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-09T20:25:56.190 |

menuinst is a cross-platform menu item installation tool. Prior to 2.5.2, Linux menu-item generation concatenates the package-controlled name, description, and command fields from Menu/<name>.json into a .desktop key-file without neutralizing newlines. In menuinst/platforms/linux.py, LinuxMenuItem._write_desktop_file() uses values from platforms/base.py::render(), while menuinst/_schema.py imposes no relevant single-line constraint. A newline in the description creates another Exec= key through Comment=, which is written after the legitimate Exec= entry. Freedesktop launchers using last-key-wins parsing can therefore execute an attacker-controlled command when a user launches the apparently legitimate shortcut. A newline in the command field is independently injectable because shlex.quote and UnixLex.quote_args protect shell arguments rather than line-based key-file syntax. User installs execute in the launching user's context, and all-users or root installs can place the poisoned shortcut system-wide in /usr/share/applications. The filename is slugified, so the demonstrated issue is content injection rather than path traversal or arbitrary-file write. Conda packages already permit install-time pre-link and post-link execution; the distinct impact is bypass of explicit anti-injection controls and stealthy, deferred, user-interactive execution. This issue is fixed in version 2.5.2.

### CVE-2026-33925

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T20:25:08.850 |

Two OS command injection vulnerabilities were discovered in the update installation functionality due to insufficient validation of the update bundle filename. A local attacker with access to an account that is allowed to invoke the update installation command with elevated privileges can supply a crafted update bundle whose filename contains shell metacharacters, causing arbitrary commands to be executed with root privileges when the bundle is installed. This allows the attacker to read or modify sensitive data, change the appliance configuration, or shut down the appliance.

### CVE-2026-133719

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121;CWE-129` |
| Published | 2026-12-09T15:18:12.247 |

Improper validation of an array index (CWE-129) in the AMT trusted application of the main controller in DJI Mini 4 Pro firmware allows a local attacker with root privileges and access to the trusted application interface to read and write memory within that trusted application. A stack-based buffer overflow (CWE-121) in the same trusted application, exploitable with those primitives, allows arbitrary code execution within that trusted application, including the derivation of encryption keys through its own interfaces.



Sessions open without authentication and the trusted application performs no caller-identity check. Memory access and execution are confined to the AMT trusted application. This finding does not demonstrate execution in the TEE OS core, disclosure of the hardware unique key itself, or recovery of a signing private key.



Exploitation requires local root on the main controller and access to the trusted application interface. Confirmed on a physical device.



NOTE: This vulnerability only affects products that are no longer supported by the maintainer. DJI has classified the DJI Mini 4 Pro as end-of-life. This concerns the security-update status of the model and does not describe the availability of repair or other support services.

### CVE-2026-137758

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-09T07:20:42.713 |

SQL injection vulnerability in the media library module. Impact: Successful exploitation of this vulnerability may affect service confidentiality.

### CVE-2026-137752

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:20:41.190 |

Type confusion vulnerability in the key management module. Impact: Successful exploitation of this vulnerability may affect integrity and availability.

### CVE-2026-0342

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:H/SC:N/SI:N/SA:N/E:A/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:N/R:U/V:D/RE:M/U:Red` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-09T23:17:06.500 |

An improper validation vulnerability in the SAML authentication feature of Palo Alto Networks PAN-OS® software allows an unauthenticated user to cause a denial of service (DoS) by sending a specially crafted SAML response or to make unauthorized requests from the firewall to internal services. Repeated attempts to trigger this issue cause the firewall to reboot and enter maintenance mode.



This issue is applicable to PAN-OS software on PA-Series and VM-Series firewalls and on Panorama (virtual and M-Series).



The security risk posed by this issue is partially minimized if you secure access to the management  interface https://docs.paloaltonetworks.com/best-practices/10-1/administrative-access-best-practices/administrative-access-best-practices/deploy-administrative-access-best-practices#id2f3da1a1-21d4-4b15-917b-f3602ff20ba1  and the  User-ID™ Authentication Portal https://knowledgebase.paloaltonetworks.com/KCSArticleDetail  (also known as Captive Portal) by restricting access to only trusted internal IP addresses.



Cloud NGFW is not affected by this vulnerability.

### CVE-2026-142386

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-09T22:17:46.340 |

A improper access control vulnerability in Fortinet FortiSIEM 7.5.0 may allow an authenticated user to disclose information via crafted requests.

### CVE-2026-86525

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-09T20:31:38.377 |

An argument injection vulnerability was discovered in the traffic sandbox archive extraction functionality due to insufficient validation of archive member names. An unauthenticated attacker who can inject traffic on a monitored network segment can supply a crafted archive file that, when specific processing conditions are met, injects arguments into the sandbox extraction commands and causes files to be written outside of the isolated extraction directory. This can corrupt data belonging to other services and disrupt the sandbox functionality.

### CVE-2026-79757

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-346` |
| Published | 2026-12-09T16:16:51.117 |

OpenAI4S is a pure-standard-library hybrid Code-as-Action scientific research agent. Prior to 0.1.0, the OpenAI4S daemon listens on 127.0.0.1:8760 by default, disables token authentication when running in loopback mode, and protects mutating endpoints only by comparing the Origin netloc with the raw Host header. An attacker who controls a DNS rebinding domain can exploit the issue when the victim visits an attacker-controlled web page while the daemon is running: the browser sends matching attacker-domain Origin and Host values over a connection rebound to 127.0.0.1, passes that comparison, and reaches POST /api/compute/jobs without credentials. The endpoint forwards the attacker-controlled command field to subprocess.Popen with bash -lc, allowing arbitrary operating-system commands to run with the daemon user's privileges and affecting the confidentiality, integrity, and availability of accessible data. This issue is fixed in version 0.1.0.

### CVE-2026-133565

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190;CWE-788` |
| Published | 2026-12-09T15:18:11.447 |

Integer Overflow or Wraparound vulnerability in the packet parser in Erlang OTP erts allows a remote unauthenticated peer to read VM memory beyond a received binary or to crash the VM via a crafted 4-byte packet length header.

packet_get_length in erts/emulator/beam/packet_parser.c adds the header length to the declared body length in an unsigned 32-bit sum. With packet type 4 and a packet_size limit of 16#fffffffd or higher, a declared length of 16#fffffffd to 16#ffffffff passes the limit check and the sum wraps to 1, 2 or 3. erlang:decode_packet/3 then returns a binary with a negative size. gen_tcp sockets with {inet_backend, socket} and ssl sockets call erlang:decode_packet/3 and deliver that binary to the application. A slice of it that the application sends back contains VM memory from outside the received data. Most other operations on the binary request an allocation of about 2^61 bytes, and the VM aborts. With the default inet backend, the driver requests that allocation itself and the VM aborts. The default packet_size is not affected.

This issue affects OTP from OTP 27.3.4.17 before OTP 28.0, from OTP 28.5.0.6 before OTP 29.0, and from OTP 29.0.6 onward, corresponding to erts from 15.2.7.13 before 16.0, from 16.4.0.6 before 17.0, and from 17.0.6 onward.

### CVE-2026-148103

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T07:23:36.123 |

Missing authorization in Core in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148100

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-09T07:23:35.593 |

Buffer overflow in CrashReporting in Google Chrome on on Windows prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-148098

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-09T07:23:35.217 |

Privilege elevation in Chromoting in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via crafted network traffic. (Chromium security severity: Medium)

### CVE-2026-148084

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-09T07:23:32.760 |

Integer overflow in Partition in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-148071

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T07:23:30.560 |

Incorrect authorization in Chromecast in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148066

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:23:29.663 |

Buffer overflow in ANGLE in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148065

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:29.450 |

Use after free in PictureInPicture in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted Chrome extension. (Chromium security severity: Medium)

### CVE-2026-148059

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:23:27.227 |

Type confusion in V8 in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-148037

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:23.320 |

Use after free in ANGLE in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148029

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:21.887 |

Use after free in Printing in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-148028

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-706` |
| Published | 2026-12-09T07:23:21.673 |

Incorrect reference resolution in Metrics in Google Chrome on on Mac prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via crafted network traffic. (Chromium security severity: Medium)

### CVE-2026-148024

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T07:23:21.013 |

Security issue in CacheStorage in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-148012

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:18.963 |

Use after free in Compositing in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147996

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:23:13.637 |

Out of bounds write in GPU in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147927

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:23:01.957 |

Buffer overflow in CrashReporting in Google Chrome on on Windows prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147920

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:23:00.800 |

Use after free in Device in Google Chrome on on Android prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147914

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-09T07:22:59.817 |

Privilege elevation in Core in Google Chrome on on Mac prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-147909

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:58.863 |

Use after free in Google Lens in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147906

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T07:22:58.330 |

Missing authorization in Chromoting in Google Chrome on on Windows prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via crafted network traffic. (Chromium security severity: Medium)

### CVE-2026-147885

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T07:22:54.580 |

Incorrect authorization in Core in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147883

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-706` |
| Published | 2026-12-09T07:22:54.213 |

Incorrect reference resolution in DevTools in Google Chrome on on Mac prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via crafted network traffic. (Chromium security severity: Medium)

### CVE-2026-147881

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:22:53.823 |

Buffer overflow in GPU in Google Chrome on on Windows prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147862

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:50.497 |

Use after free in Compositing in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147855

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:49.307 |

Use after free in Ozone in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147664

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-09T07:22:39.960 |

The response cache in the hickory-resolver crate of Hickory DNS before 0.26.4 stores the EDNS(0) OPT pseudo-RR from each cached response even though it is never used. A malicious upstream DNS server can return OPT records containing many options, causing forwarders and stub resolvers to consume excessive memory.

### CVE-2026-141899

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:21:57.170 |

Buffer overflow in Autofill in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141893

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-09T07:21:56.040 |

Race condition in Dawn in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141883

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:54.143 |

Use after free in Extensions in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141856

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:49.187 |

Use after free in XR in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141835

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:21:45.387 |

Buffer overflow in Skia in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141831

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:21:44.700 |

Type confusion in Accessibility in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141804

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:39.903 |

Use after free in Mobile in Google Chrome on on iOS prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141790

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:37.477 |

Use after free in History in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141786

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:36.800 |

Use after free in ServiceWorker in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141784

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-09T07:21:36.350 |

Integer overflow in Skia in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141772

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:34.200 |

Use after free in Prerender in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141769

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-09T07:21:33.713 |

Race condition in FileSystem in Google Chrome prior to 158.0.8127.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141768

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:33.473 |

Use after free in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141738

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:27.997 |

Use after free in ANGLE in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141718

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:23.107 |

Use after free in ServiceWorker in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141712

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:21:22.000 |

Use after free in Accessibility in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141689

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:21:17.640 |

Buffer overflow in IndexedDB in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141686

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:21:17.067 |

Buffer overflow in Chromecast in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141680

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T07:21:15.903 |

Incorrect authorization in SiteIsolation in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-143855

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-10T14:18:21.407 |

Inefficient Algorithmic Complexity vulnerability in dashbitco nimble_csv allows an attacker to exhaust CPU via a CSV row with many quoted fields.

The row parser that NimbleCSV.define/2 generates in lib/nimble_csv.ex appends each quoted field to the row under construction with ++, which copies the whole row every time. A row with K quoted fields therefore takes O(K²) time: a 240 KB row of 80,000 empty quoted fields takes about 15 seconds to parse, while the same number of unquoted fields takes milliseconds. parse_string/2, parse_stream/2 and parse_enumerable/2 share the row builder, and no option limits the number of fields per row or the line length.

This issue affects nimble_csv: from 0.1.0 before 1.3.1.

### CVE-2026-149218

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-326` |
| Published | 2026-12-10T02:17:34.853 |

ReportLab before 5.1.3 contains an inadequate encryption strength vulnerability because the encryptionStrength setting in rl_settings.py defaults to 40-bit RC4. Attackers who obtain PDFs encrypted via StandardEncryption without an explicit strength can brute-force the 40-bit key offline to read protected documents.

### CVE-2026-149135

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H` |
| Weaknesses | `CWE-697` |
| Published | 2026-12-09T22:17:57.353 |

A incorrect comparison vulnerability in Fortinet FortiAnalyzer 8.0.0 through 8.0.3, FortiAnalyzer 7.6.4 through 7.6.9, FortiAnalyzer 7.4.7 through 7.4.11, FortiAnalyzer 7.2.0 through 7.2.12, FortiAnalyzer Cloud 8.0.0 through 8.0.2, FortiAnalyzer Cloud 7.6.4 through 7.6.8, FortiAnalyzer Cloud 7.4.7 through 7.4.11, FortiAnalyzer Cloud 7.2.1 through 7.2.12, FortiManager 8.0.0 through 8.0.3, FortiManager 7.6.4 through 7.6.9, FortiManager 7.4.7 through 7.4.11, FortiManager 7.2.0 through 7.2.12, FortiManager Cloud 8.0.0 through 8.0.2, FortiManager Cloud 7.6.4 through 7.6.8, FortiManager Cloud 7.4.7 through 7.4.11, FortiManager Cloud 7.2.1 through 7.2.12 may allow  an unauthenticated remote attacker to perform a denial of service attack via http requests.

### CVE-2026-96632

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T21:41:55.050 |

AdminNeo is a full-featured database management tool written in PHP. Prior to 5.5.1, admin/core/Admin.php places the value returned by Connection::get()->getVersion() into a nonce-bearing script element passed through script() and used by initSyntaxHighlighting() without JavaScript escaping. A reachable rogue MySQL server can return a crafted version string that exits the string context and executes script in the AdminNeo origin, and login CSRF can force a victim browser to establish the connection without prior AdminNeo authentication. The valid CSP nonce on the generated script means the Content Security Policy does not block the injected code. This issue is fixed in version 5.5.1.

### CVE-2026-96631

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-20;CWE-113` |
| Published | 2026-12-09T21:41:54.577 |

AdminNeo is a full-featured database management tool written in PHP. From 4.6.0 until 5.5.1, AdminNeo prepends the client-controlled X-Forwarded-Prefix header to $_SERVER["REQUEST_URI"] and uses the resulting value as a cookie path in admin/include/bootstrap.inc.php and admin/include/functions.inc.php without neutralizing semicolon-delimited attributes. An attacker in a deployment that forwards this header can inject Domain, Path, Secure, or SameSite attributes into Set-Cookie responses for neo_sid, neo_key, and neo_settings. This can alter browser cookie scope and, when an injected Domain value is valid for the response host under browser cookie rules, may cause neo_sid or neo_key to be sent to a related attacker-controlled domain. This issue is fixed in version 5.5.1.

### CVE-2026-92218

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T20:32:14.143 |

A flaw was found in the `release-service-utils` component. This vulnerability, known as Server-Side Template Injection, allows an attacker to execute unauthorized code. By manipulating specific input fields, a malicious tenant can inject harmful commands into templates that are processed twice. This bypasses security measures, enabling the attacker to run arbitrary code within the `release-service-utils` system and potentially gain access to sensitive credentials.

### CVE-2026-40932

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:H` |
| Weaknesses | `CWE-248;CWE-681` |
| Published | 2026-12-09T20:25:10.143 |

EVerest is an EV charging software stack. Prior to 2026.02.1, the OCPP 2.0.1 module accepts a SetChargingProfile request from the CSMS containing an extreme floating-point value, such as a limit of 1.7976931348623157e+308, without checking that the value is finite. The value overflows to infinity and is persisted as null in the CHARGING_PROFILES database table, and deserializing the stored profile throws an unhandled nlohmann::json exception. An attacker who controls CSMS charging-profile messages can crash EVerest immediately and prevent EVerest from completing initialization on every subsequent restart until the corrupted database is manually repaired or removed. This issue is fixed in version 2026.02.1.

### CVE-2026-149026

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-598` |
| Published | 2026-12-09T20:24:53.000 |

C-COM Satellite Systems iNetVu 7715 Firmware before 9.11.1.1 contains a credential exposure vulnerability because login and password-change requests submit passwords as GET query parameters over plaintext HTTP. Attackers observing network traffic or accessing browser history, server or proxy logs, or Referer headers can recover administrator passwords.

### CVE-2026-147501

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T20:24:13.030 |

Wazuh Agent from 4.8.0 before 4.14.10 contains a path traversal vulnerability in UnmergeFiles() that allows attackers controlling the manager to write files outside the shared directory. Attackers can push a merged.mg with '..' entry names to create or truncate arbitrary root-owned files on every agent host in the group.

### CVE-2026-147497

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-61` |
| Published | 2026-12-09T20:24:12.273 |

Wazuh Agent from 4.14.1 before 4.14.10 contains a symlink following vulnerability in wazuh-logcollector that allows local low-privileged users to read root-only files via glob-matched monitored log paths. Attackers can plant or swap a symlink in a monitored directory pointing at files like /etc/shadow, causing the root-run collector to forward their contents to the Wazuh manager.

### CVE-2026-147489

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-61` |
| Published | 2026-12-09T20:24:10.680 |

Wazuh Agent from 4.1.0 before 4.14.10 contains a symlink following vulnerability in wazuh-syscheckd report_changes that allows local unprivileged users to read root-only files via a TOCTOU race. Attackers can replace a monitored file with a symbolic link to files like /etc/shadow or client.keys, leaking their contents through FIM content_changes alerts while bypassing nodiff exclusions.

### CVE-2026-138620

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-09T15:18:15.580 |

A flaw was found in grub2. Negative width or height values from an unsigned theme file can be stored in unsigned viewport dimensions. Integer wrap in viewport clamping can leave an oversized viewport, allowing graphical menu drawing to write past the framebuffer and potentially execute code during boot.

### CVE-2026-136524

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T15:18:13.577 |

A flaw was found in GRUB2. Incomplete repair of the doubly linked command list when removing DYNCMD entries in read_command_list() leaves a successor command's prev pointer referencing freed memory. An attacker who can modify unsigned ESP files such as command.lst can, under Secure Boot, force a prefix-driven list reload, unload a signed embedded module, reclaim the freed module memory with attacker-controlled data, and execute arbitrary native code in the signed bootloader without modifying the signed EFI image.

### CVE-2026-147676

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-09T07:22:42.783 |

Kerberos.io Agent before 3.12.4 contains an incomplete fix for CVE-2026-50192 that allows attackers to steal Vault storage credentials because newVaultHTTPClient lacks a header-stripping CheckRedirect. A malicious or MITM storage endpoint can return a cross-host 302 during legacy Vault uploads, so the agent forwards the X-Kerberos-Storage-AccessKey and SecretAccessKey headers to the attacker.

### CVE-2026-147673

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-916` |
| Published | 2026-12-09T07:22:42.090 |

Kerberos.io Agent before 3.14.5 contains a weak cryptographic key derivation vulnerability in machinery/src/encryption/main.go that uses single-iteration MD5 within EvpKDF. Attackers who obtain encrypted recordings or configuration secrets can use the Salted__ ciphertext and salt to brute-force weak keys offline and decrypt protected data.

### CVE-2026-135181

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:N` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-09T07:20:35.807 |

The woocommerce-xcore-plugin WordPress plugin before 1.15.3 does not perform authorization checks on some of its REST API routes, allowing unauthenticated users to read draft and private content of any post type, create draft posts, and modify or unpublish any existing post, page or product.

### CVE-2026-124661

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T07:20:23.503 |

The Greenpay Payment Gateway WordPress plugin before 4.0.10, GreenPay Payment Service WordPress plugin before 1.0.8 do not ensure that their checkout handler only ever creates a new order, allowing unauthenticated attackers to overwrite existing orders belonging to other customers (contact and delivery details, items, total, status and payment state) and, on stores using legacy post storage, to unpublish arbitrary posts and pages.

### CVE-2026-125310

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T07:18:01.287 |

The CFDB Form Notifier plugin for WordPress is vulnerable to arbitrary file deletion due to insufficient file path validation in the cfdb_form_notifier_delete_submission function in all versions up to, and including, 2.5.2 This makes it possible for unauthenticated attackers to delete arbitrary files on the server, which can easily lead to remote code execution when the right file is deleted (such as wp-config.php). The traversal payload is planted by an unauthenticated visitor via any CF7 text field and stored in the form_submissions table, but the destructive wp_delete_file call is only triggered when a user holding the plugin's edit-data capability (administrator by default) deletes that stored record through the normal admin UI or AJAX handler. Successful exploitation additionally requires an action by an administrator — the attacker cannot trigger the vulnerability on their own.

### CVE-2026-121719

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-10T07:18:00.600 |

The Shibboleth plugin for WordPress is vulnerable to Authentication Bypass via HTTP Header Spoofing in versions up to, and including, 2.5.4 The vulnerability exists because the `shibboleth_session_active()` function only applies its mandatory Spoof Key anti-spoofing check inside the `'http'` access-method branch, while the `'custom'` branch unconditionally marks a session active once a username attribute is present, allowing attacker-supplied HTTP request headers to be consumed by `shibboleth_getenv()` as trusted Shibboleth SP identity attributes without any verification. This makes it possible for unauthenticated attackers to authenticate as an arbitrary existing WordPress user, or — when no matching account exists — to have `shibboleth_create_new_user()` automatically provision a new account bearing the attacker-chosen username and email address with the site's configured default WordPress role, by sending a single forged request carrying fabricated identity headers (e.g., `eppn`) to `wp-login.php?action=shibboleth`. This bypass is only exploitable when an administrator has configured the plugin's Attribute Access method as **Custom Prefix** with a prefix value (such as `HTTP_`) that aliases inbound HTTP request headers in PHP's `$_SERVER` superglobal.

### CVE-2026-105000

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-10T06:16:58.547 |

The Mine CloudVod plugin for WordPress is vulnerable to Authentication Bypass in all versions up to, and including, 2.6.5 via the `mcv_login` function. This is due to the SMS verification-code check being wrapped in a conditional block gated on the Aliyun `accessKeyID` and `accessKeySecret` credentials, which default to empty strings on any unconfigured installation, causing the entire verification step to be permanently skipped. This makes it possible for unauthenticated attackers to log in as any existing WordPress user — including administrators — whose phone number is bound to the `mcv_phone` user meta by supplying only that phone number via the `phone` parameter to the publicly accessible REST route `POST /wp-json/mine-cloudvod/v1/member/sms_login`, or to silently create new WordPress user accounts in complete disregard of the site's `users_can_register` setting. Note that exploitation requires the plugin to be operating with its default, unconfigured Aliyun credentials, which is the state of any installation that has never explicitly configured SMS provider credentials.

### CVE-2026-147758

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T05:19:52.877 |

The FakerPress plugin for WordPress is vulnerable to Media File Deletion in all versions up to, and including, 0.11.0 via the `meta` parameter of the `fakerpress/v1/attachments/generate` REST API endpoint. The vulnerability exists because the `meta` parameter is typed as a bare `object` with no inner property constraints, causing WordPress's schema sanitizer to pass attacker-chosen keys and values through untouched, while `update_attachment_fields()` iterates those keys without any allowlist check — allowing the WordPress-internal metadata entries `_wp_attached_file` and `_wp_attachment_metadata` to be overwritten with attacker-controlled, path-traversing values via the `raw` meta type. This makes it possible for authenticated attackers, with author-level access and above, to delete files recorded against the poisoned attachment outside the `wp-content/uploads` directory — including `wp-config.php` — because `wp_delete_attachment_files()` derives file paths directly from the attacker-controlled metadata values and passes them to `unlink()` without further validation. The attacker first creates a FakerPress-flagged attachment with a crafted `meta` payload, then triggers deletion either through the plugin's Settings erase feature or directly via `DELETE /wp-json/wp/v2/media/{id}?force=true` against their own attachment, requiring no action from a higher-privileged user.

### CVE-2026-137276

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-10T04:17:18.410 |

The WPCOM Member plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 1.8.3. This is due to `session_prefix()` deriving the per-user session namespace directly from the attacker-controlled `_s_prefix` cookie without rejecting underscore-prefixed values, while `Session::get()` and `Session::set()` treat any key whose first character is `_` as an un-prefixed global namespace shared across all visitor sessions; by planting the cookie `_s_prefix=_code` and posting a crafted payload to the unauthenticated `wp_ajax_nopriv_wpcom_captcha` endpoint via the `str` parameter, an attacker can overwrite the global `_code_captcha` session row with an arbitrary Weibo `uid` or WeChat `openid`, which `weibo_callback()` and `wechat_callback()` then read back and trust as a provider-verified identity without re-contacting Weibo or WeChat. This makes it possible for unauthenticated attackers to obtain a valid WordPress session for any account — including an Administrator — that has a bound social identity, which can subsequently be leveraged to install malicious plugins and execute arbitrary PHP on the server. Successful exploitation requires that the target account has previously linked a Weibo or WeChat identity and that the attacker knows the corresponding public Weibo UID or WeChat openid. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.

### CVE-2026-149018

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89;CWE-173` |
| Published | 2026-12-09T22:17:56.590 |

In several places the driver writes values from the application or its users into SQL text or a connection string wrongly. Whoever supplies such a value can run SQL with the privileges of the application's database role, or change how the driver connects.

Connection string injection with Big5 locales (systems other than Windows). In the zh_TW and zh_HK locales, whose names do not name their encoding, whoever supplies a braced value in a connection string, such as a password, can add connection keywords. Those can send the login to another server or run SQL through ConnSettings. The fix for CVE-2026-136507 missed this case.

Connection keywords dropped after a NUL byte. When an application passes a NUL byte through inside a braced connection-string value, the driver drops every keyword after it, such as UID, Servername or SSLmode, without an error. An end user who supplies only the password can make the connection use a fallback account or connect without TLS. The fix for CVE-2026-136507 missed this case.

SQL injection after a change of client encoding. The driver escapes values by the client encoding the session had at connect time. After the application changes it, with SET client_encoding, RESET ALL or DISCARD ALL, on a server with standard_conforming_strings off, a bound value or a catalog function argument can run SQL. This affects sessions that change between GBK, BIG5, UHC or GB18030 and UTF8.

SQL injection with the SHIFT_JIS_2004 client encoding. With client encoding SHIFT_JIS_2004 and a UTF8 database, the server converts one character of SHIFT_JIS_2004 into an ASCII backslash, which the driver did not escape. On a server with standard_conforming_strings off and backslash_quote on, a bound value or a catalog function argument that holds this character can run SQL. With the default backslash_quote, the server refuses such a value or stores different text.

SQL injection in escape string constants. In an application that writes E'...' string constants with backslash escapes into its SQL text, user text inside such a constant can be rewritten by the driver and run as SQL. The fix for CVE-2026-136502 missed this case.

SQL injection through {fn convert()}. When a bound parameter is the first argument of an ODBC {fn convert(?, type)} escape, an end user who supplies only the bound value can run SQL. This affects statements whose parameters the driver writes into the SQL text: parameter arrays, UseDeclareFetch=1 or UseServerSidePrepare=0.

SQL injection through SELECT @@IDENTITY. After an INSERT whose table name is written in some qualified forms, SELECT @@IDENTITY can pick up the column default of another table of the same name. Another role that can create a table on the search path can then make its own function run as the application's role. The fix for CVE-2026-136501 missed this case. Through the driver's cache of table information, SELECT @@IDENTITY can also run the column default of a table another user dropped, after the application creates one of the same name.

SQL injection through a discarded output parameter. When the driver writes parameter values into a procedure call itself and leaves out an output parameter, a -- comment that ends in a comma on the line before it lets the next bound value run as SQL. The driver does this with UseServerSidePrepare=0, or with a parameter array on a forward-only, read-only statement.

Long function names in {fn ...} escapes. The driver cut a function name in an ODBC {fn ...} escape to 64 bytes. Another database user who can create functions in that schema can plant a function under the shortened name, and it runs with the application's privileges.

Long refcursor names. With FetchRefcursors=1 and UseDeclareFetch=1, a refcursor name of about 4 KB or more that a function returns changes the next query on the same statement handle, so a string parameter of that query can run as SQL.

This is fixed in psqlODBC 18.00.0009.

### CVE-2026-133992

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.0/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1391` |
| Published | 2026-12-09T22:17:44.713 |

LM Studio Weak Credentials Authentication Bypass Vulnerability. This vulnerability allows remote attackers to bypass authentication on affected installations of LM Studio. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the authentication mechanism for the CLI identity. The issue results from the use of weak credentials. An attacker can leverage this in conjunction with other vulnerabilities to bypass authentication on the system. Was ZDI-CAN-31435.

### CVE-2026-96633

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-09T21:41:55.230 |

AdminNeo is a full-featured database management tool written in PHP. Prior to 5.5.1, an authenticated SQLite-mode user with a valid CSRF token can submit an attacker-selected path through the database-list db[] field, causing drop_databases() to pass the value directly to unlink() without first applying check_sqlite_name(). The missing validation allows deletion of a writable file even when it is not a SQLite database, affecting integrity and availability of the AdminNeo deployment. The 5.5.1 remediation restricts deletion to names ending in .db, .sdb, or .sqlite, but it does not bind a path to the displayed database list. This issue is fixed in version 5.5.1.

### CVE-2026-149019

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89;CWE-170;CWE-787` |
| Published | 2026-12-09T21:41:44.797 |

Two releases of psqlODBC introduced or made reachable again five defects while fixing earlier ones. 18.00.0007 introduced the first two, and 18.00.0008 the other three.

SQL injection with the BIG5 client encoding (18.00.0007 and 18.00.0008). With client encoding BIG5 and a database encoded in EUC_TW or MULE_INTERNAL, anyone who controls one bound string parameter, or one name passed to a catalog function such as SQLTables, can run SQL with the privileges of the application's database role. This affects statements whose parameters the driver writes into the SQL text itself: static and keyset cursors by default, and forward-only cursors with UseServerSidePrepare=0 or UseDeclareFetch=1. UTF8 databases are not affected. The fix for CVE-2026-136500 in 18.00.0007 introduced it.

Out-of-bounds write after a failed backward scroll (18.00.0007 and 18.00.0008). With UseDeclareFetch=1, when the server answers a backward scroll with an unexpected row count, a later SQLBulkOperations or SQLSetPos with SQL_ADD writes past the end of a driver buffer. A hostile server, or the owner of a view the application reads, can cause it. The application can crash. The fix for CVE-2026-136514 in 18.00.0007 introduced it.

Unterminated connection string from SQLDriverConnect (18.00.0008). When the completed connection string does not fit the application's output buffer, SQLDriverConnect can return it without a terminating NUL. On unixODBC, a Unicode application that uses the ANSI driver then gets bytes written past its buffer and can crash. Other applications read past the buffer. A user who can choose the length of their own password can cause it. The defect is older; 18.00.0008 made it reachable again.

SQL injection when batched INSERTs are folded (18.00.0008). When an application executes an INSERT with a parameter array, 18.00.0008 folds the rows into one multi-row INSERT. For some statements that contain an ODBC {fn ...} escape, whoever supplies the value of one row can run SQL with the privileges of the application's database role.

MSDTC commit hangs (18.00.0008, Windows only). When a connection enlisted in an MSDTC transaction loses its session and the application then disconnects it, the commit of the distributed transaction never returns. The other participants stay prepared and keep their locks until an administrator resolves the transaction. A dropped network connection, a server restart or pg_terminate_backend() is enough to cause it.

This is fixed in psqlODBC 18.00.0009.

### CVE-2026-82400

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-613;CWE-672;CWE-863` |
| Published | 2026-12-09T20:29:34.393 |

OpenA2A AIM provides cryptographic identity, capability authorization, and audit trails for AI agents. From 1.0.0 to before 1.0.3, the verifyDelegation and verifyDelegationChain functions in the @opena2a/aim-sdk npm package checked a delegation's Ed25519 signature, delegator identity binding, and scope narrowing. They did not evaluate the signed createdAt and expiresAt validity window. As a result, expired delegations still verified as valid, and a chain could validate a child delegation after the parent delegation had expired. An actor holding a previously legitimate but expired delegation could keep passing verification indefinitely in applications that use these functions to authorize agent-to-agent actions. This issue is fixed in version 1.0.3.

### CVE-2026-76594

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-09T20:29:07.960 |

A flaw was found in advisor-backend. A network-adjacent unauthenticated attacker could exploit a vulnerability in the `/private/import_content/` endpoint, which lacks proper authentication and permission checks. This allows the attacker to overwrite the global Advisor rule, resolution, and playbook catalogue. When combined with another vulnerability involving unsafe YAML deserialization, this could lead to arbitrary code execution on affected systems.

### CVE-2026-136220

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-09T15:18:13.127 |

Pentaho Data Integration and Analytics versions before 10.2.0.10 and 11.0.0.3 Chart endpoint execute unfiltered, attacker-supplied SQL strings directly against arbitrary configured data warehouse data sources. An attacker can manipulate SQL queries to gain unauthorized access to, extract, modify, or delete sensitive database data. We recommend you upgrade to the latest Pentaho Data Integration and Analytics release or Service Pack where this vulnerability is addressed.

### CVE-2026-97653

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-09T12:17:25.390 |

The Frontend Admin by DynamiApps plugin for WordPress is vulnerable to privilege escalation in all versions up to, and including, 3.30.4 This is due to a missing capability check in the add_user path of the ActionUser::run() function, which allows unauthenticated attackers to create arbitrary new WordPress user accounts and immediately obtain an authenticated session via wp_set_auth_cookie(), effectively gaining unauthorized access to the site. This makes it possible for unauthenticated attackers to register as a new user on the site. Exploitation requires a publicly accessible new-user registration form configured with who_can_see=all and login_user=true to exist on the affected site.

### CVE-2026-145205

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-09T12:17:22.280 |

The PDF for Contact Form 7 + Drag and Drop Template Builder plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 7.2.0 via deserialization of untrusted input supplied through Contact Form 7 field values and processed by the bundled mPDF `_getObjAttr()` function. The vulnerability exists because the plugin's use of `wp_kses()` to sanitize submitted field values only strips HTML tags while intentionally preserving HTML entities and bracket-shortcode syntax, allowing a crafted `[yeepdf_images]` shortcode width attribute to break out of a generated `<img>` element, trigger a `simple_html_dom` re-parse path that HTML-entity-decodes attacker-supplied content, and ultimately cause mPDF's CP1252 core-font conversion to materialise the three-byte `OBJECT_IDENTIFIER` sentinel that leads to a call to `unserialize()` with no `allowed_classes` restriction. This makes it possible for unauthenticated attackers to execute arbitrary PHP code or delete arbitrary files on the server by supplying a crafted PHP object gadget chain through any publicly accessible Contact Form 7 field. Exploitation requires that a site administrator has enabled the plugin's PDF generation feature and published at least one Contact Form 7 form using it, which represents the plugin's primary documented use case.

### CVE-2026-142684

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-09T12:17:18.703 |

The Sitekit plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 2.0 The `sitekit_shortcode_menu()` handler passes the `fallback_cb` shortcode attribute directly to `wp_nav_menu()` after only applying `sanitize_text_field()`, which does not validate the value against an allow-list of permitted callbacks and imposes no capability check, allowing bare PHP function names to reach `wp_nav_menu()`'s internal `call_user_func` dispatch. When the site has no navigation menu containing items, this makes it possible for unauthenticated attackers to take over the first-registered Administrator account by rewriting user ID 1's email address and password hash to attacker-controlled values via `edit_user()`, which is bootstrapped onto the front end through a chained `[sitekit_menu]` shortcode invocation. Exploitation requires that the site renders the core Search block on the reached page and has no non-empty navigation menu — both conditions are satisfied by default on a fresh WordPress install — and the attack is delivered entirely through the `s=` search parameter, which the Search block reflects into an HTML attribute value where `do_shortcode()` processes it without any user interaction. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account. Exploitation by unauthenticated attackers requires that a post or page containing the core Search block exists on the site. On a default installation, where that is not configured, the vulnerability requires attackers with subscriber-level access and above.

### CVE-2026-137275

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-09T12:17:15.830 |

The ACF Frontend Admin by DynamiApps plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 3.30.4 The vulnerability exists because the `_acf_objects` form-state parameter is encrypted with AES-256-CBC but carries no MAC, and the unauthenticated `wp_ajax_nopriv_frontend_admin/forms/add_form` endpoint (handled by `ajax_add_form()`) encrypts a visitor-controlled value into a fresh token — supplying the known plaintext needed to forge an arbitrary token via CBC bit-flipping — while `PermissionsTab::conditions_logic` in `permissions.php` short-circuits before the `frontend_admin/special_permissions` filter is applied for default-visibility Gutenberg form blocks, ensuring that `ActionPost::conditions_logic` (the sole location calling `current_user_can('edit_post', $post_id)`) is never reached and `save_post` / `wp_update_post()` execute without any capability check. This allows an unauthenticated attacker to overwrite any existing post — including the plugin's own `admin_form` and `acf-field` posts that store classic form configuration — and thereby rewrite a classic form into a public user-registration form with the "Assign Privileged User Roles" special permission enabled, ultimately creating an Administrator-level account and achieving full site takeover. Exploitation requires that at least one Frontend Admin form block exists on a public page at its default visibility (the plugin's own form block ships in exactly this state) and at least one classic `admin_form` post exists on the site; a standalone script can complete the full unauthenticated-to-Administrator chain in seconds. Successful exploitation causes the attacker's own account to receive the complete administrator role.

### CVE-2026-128112

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T12:17:06.943 |

The Awesome Support – WordPress HelpDesk & Support Plugin plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 6.4.2 This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it possible for authenticated attackers, with subscriber-level access and above, to delete arbitrary Media Library attachments authored by other users, including Administrators, that are attached to a ticket or its agent replies by setting the auto_delete_attachments flag and then closing their own ticket. Successful exploitation requires that at least one attachment authored by another user (such as an Administrator or agent) exists on the ticket chain, which is the normal help-desk workflow.

### CVE-2026-148127

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T07:23:40.323 |

MediaChips before 2.2.0 contains an external control of file name or path vulnerability that allows authenticated users to write, overwrite, or delete arbitrary files by submitting unvalidated filesystem paths to the /api/task/createThumb and /api/task/deleteFile endpoints. Attackers can supply a crafted outputPath with overwrite set to true or a crafted path value to create arbitrary directories, overwrite existing files via ffmpeg's -y flag, or unlink arbitrary files anywhere the service account can reach, including bind-mounted host media libraries.

### CVE-2026-128820

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T07:20:27.927 |

The WP STAGING  WordPress plugin before 4.22.0 does not make a staging copy non-bootable when it deletes the copy's database tables, so WordPress core's installer becomes reachable again on the still web-served copy, allowing unauthenticated visitors to reinstall the copy with credentials of their choosing and, since the copy shares the live site's database credentials and sits inside the live web root, execute arbitrary PHP on the server hosting the live site. The exposed state persists when an administrator deletes a staging site while keeping its folder, and exists transiently during a full delete between the table removal and the file removal.

### CVE-2026-124801

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-09T07:20:24.760 |

The Ajax Login Registration WordPress plugin before 1.0.5 does not properly validate password reset tokens, allowing unauthenticated attackers to reset the password of any user who has never requested a password reset, including administrators, when the site runs on PHP 7.

### CVE-2026-103698

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T07:19:08.183 |

The Anti-Malware Security and Brute-Force Firewall WordPress plugin before 4.23.91 does not require authentication on its quarantine-restore functionality and can be made to disclose an administrator's internal access token to unauthenticated users, allowing an unauthenticated attacker to restore previously-quarantined malicious code to an executable location on the server, leading to remote code execution.

### CVE-2026-101332

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-09T07:19:07.350 |

The BackWPup  WordPress plugin before 5.7.9 does not avoid storing a reusable administrator authentication cookie in the database included in its backups, allowing unauthenticated attackers who can download a backup on servers that ignore .htaccess to forge an administrator session when a non-default cron authentication setting is enabled.

### CVE-2026-81510

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T20:29:30.677 |

Tiny Tiny RSS is a free, flexible, open-source, web-based news feed reader and aggregator. Prior to 20260715-174933, an untrusted feed item can execute JavaScript in the authenticated application origin when the victim enables af_youtube_embed and opens the item. In classes/Sanitizer.php, iframe_whitelisted() accepts a frame's src host using the YouTube whitelist in plugins/af_youtube_embed/init.php, then grants allow-scripts and allow-same-origin sandbox permissions while the attribute filter retains feed-controlled srcdoc. The browser prefers the supplied srcdoc document over the whitelisted source URL, enabling attacker-controlled markup to run with the authenticated origin's authority. The output of Sanitizer::sanitize is inserted by js/Article.js during ordinary article rendering without a later filter removing srcdoc. Earlier iframe sandbox changes did not remove this attribute. Script execution can disclose the ttrss_sid session cookie or perform actions available to the victim account. This issue is fixed in build 20260715-174933.

### CVE-2026-147024

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-09T09:18:14.563 |

A flaw was found in the OpenShift Console. WebSocket upgrade requests bypass Origin validation because the CSRF safe-method return occurs before the WebSocket Origin check. A tenant who can publish a Route in the same site as the console can host a page that uses a visiting user's active console session to open authenticated Kubernetes WebSocket connections, including pod exec, as that user.

### CVE-2026-124275

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-09T07:20:22.740 |

A security issue was discovered in Kubernetes where an authenticated user who can create or update a CustomResourceDefinition, and read its custom resources, may be able to execute arbitrary code as the kube-apiserver process. The vulnerable code path is reached only through a CustomResourceDefinition whose additionalPrinterColumns[].jsonPath uses the JSONPath range keyword, where concurrent Table-format reads of its custom resources cause a data race in the k8s.io/client-go JSONPath evaluator. Exploitation to code execution depends on the exact kube-apiserver binary and CPU architecture; the same issue may also crash kube-apiserver, causing a denial of service, on any build. Other components that use k8s.io/client-go/util/jsonpath and share a parsed JSONPath across goroutines may also be affected. This issue affects kube-apiserver versions 1.37.0 through 1.37.3, 1.36.0 through 1.36.7, and 1.35.11 and earlier, back to 1.11, and k8s.io/client-go versions 0.37.0 through 0.37.3, 0.36.0 through 0.36.7, and 0.35.11 and earlier.

### CVE-2026-137768

| 項目 | 値 |
|------|-----|
| CVSS | `7.9` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:L/I:L/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-09T07:21:06.487 |

OOB array vulnerability in the virtualization module. Impact: Successful exploitation of this vulnerability may affect availability.

### CVE-2026-122184

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T20:23:07.983 |

Heap-based buffer overflow in Desktop Window Manager allows an authorized attacker to elevate privileges locally.

### CVE-2026-75127

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-09T15:56:23.740 |

mx-space mx-core before 15.2.0 contains a server-side request forgery vulnerability in the isPrivateIpv6() check of the shared outbound URL guard in apps/core/src/processors/agent-browser/url-guard.ts that allows unauthenticated attackers to reach loopback, private network, and cloud metadata services. The check only recognizes IPv4-mapped IPv6 addresses in dotted-decimal form, so a URL whose host is a hex-compressed IPv4-mapped IPv6 literal such as [::ffff:7f00:1] passes validation. Attackers can send such a URL to GET /api/v3/enrichment/resolve with a spoofed Origin or Referer header and read the Open Graph metadata of internal HTML responses reflected back by the server; the same guard protects other outbound fetchers, including link avatar auditing and markdown image metadata retrieval.

### CVE-2026-141213

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T10:17:30.183 |

Joomla Extension - joomunited.com - Arbitrary file read and deletion via file save task in Dropfiles extension 1.0.0-6.5.17 - The file save task accepted the stored file name and path fields from user input without filtering, and the download and delete actions used this value without restricting it to the Dropfiles folder, allowing users with upload permission to read and delete arbitrary files on the server.

### CVE-2026-148951

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-674` |
| Published | 2026-12-10T00:18:50.050 |

A vulnerability was found in D-Link DIR-830M and DWR-921 up to 20261118. Impacted is the function json_loads of the file /usr/sbin/anweb of the component JSON Request Parser. The manipulation results in uncontrolled recursion. It is possible to launch the attack remotely. The exploit has been made public and could be used.

### CVE-2026-74246

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-09T20:29:07.543 |

A flaw was found in Red Hat Quay's custom build trigger handler. This vulnerability allows a user with organization repository administrative privileges and the FEATURE_BUILD_SUPPORT enabled to read arbitrary files on the build worker. This is possible due to insufficient validation of the build source configuration, which permits the use of a file:// Uniform Resource Identifier (URI) scheme. Exploiting this flaw can lead to unauthorized information disclosure.

### CVE-2026-77566

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-285;CWE-862` |
| Published | 2026-12-09T16:16:50.923 |

DevGuard provides vulnerability management for the full software supply chain. Prior to version 1.9.1, DevGuard webhook update and delete operations authorize the organization in the request path but do not verify that the targeted webhook belongs to that organization. An administrator of one organization who knows a foreign webhook UUID can replace its destination URL, secret, name, description, and event settings by supplying the foreign identifier as data.ID in the request body to PUT /organizations/{org}/integrations/webhook/{id}, or remove the foreign webhook by supplying its identifier in the path to DELETE /organizations/{org}/integrations/webhook/{id}. The handlers are in controllers/webhook_controller.go, with route checks in router/org_router.go that do not bind the loaded object to the path organization, potentially redirecting or disrupting SBOM and vulnerability notifications from another tenant. This issue is fixed in version 1.9.1.

### CVE-2026-147804

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-09T15:56:18.803 |

MindsDB cowork-server before 0.26.12.7.1 contains an origin validation error vulnerability in its local HTTP API that allows remote attackers to read stored third-party provider API keys, the raw .env file, OAuth client secrets and conversation history, write files into user projects, and drive agent turns. Attackers can lure a user running the MindsHub desktop application to an attacker-controlled web page that uses DNS rebinding to send requests to the server on 127.0.0.1:26866. The server does not validate the HTTP Host header and bearer-token authentication is disabled by default, so a rebound same-origin request carries no Origin header for the CORS allowlist to check and passes the require_local() loopback peer check.

### CVE-2026-116963

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-61;CWE-180` |
| Published | 2026-12-09T15:18:07.710 |

UNIX Symbolic Link (Symlink) Following vulnerability in Erlang OTP ssh (ssh_sftpd module) allows an authenticated SFTP user to read, create, modify, and delete files outside the directory configured with the root option, through a symbolic link inside the root that points outside it.

relate_file_name/3 in lib/ssh/src/ssh_sftpd.erl enforces the root option on the path string only. It joins the client path with the current directory, removes . and .. components as text, and checks the result with is_within_root/2. The file system then follows symbolic links in that path. Every request that takes a path is affected, except SSH_FXP_REALPATH, which resolves links before the check. An SFTP client cannot create such a link, because SSH_FXP_SYMLINK keeps link targets inside the root, so the link must already exist. Access is limited by the file system permissions of the OS user that runs the Erlang VM.

This issue affects OTP from OTP 17.0 before OTP 27.3.4.21, OTP 28.5.0.10, and OTP 29.2, corresponding to ssh from 3.0.1 before 5.2.11.16, 5.5.2.9, and 6.1.

### CVE-2026-147654

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-09T07:22:37.803 |

Froxlor before 2.3.17 contains a race condition in FileDir::mkDirWithCorrectOwnership() that allows customers to redirect a root recursive chown by swapping their subdomain documentroot. Attackers can toggle the path between a directory and a symlink during vhost rebuilds to take ownership of root cron scripts, which then run as root.

### CVE-2026-141196

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-522;CWE-668` |
| Published | 2026-12-10T09:17:35.790 |

The viewer sends the user's standing PulseAudio cookie to
the server, also with sound disabled, and tunnels server bytes unchecked into the local sound daemon. A hostile or compromised TightGate server holds an authenticated PulseAudio session on the workstation.

### CVE-2026-149254

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:N/I:L/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T07:18:08.113 |

DSpace before 8.5, 9.4, and 10.1 allows a submitter to trigger directory traversal (for write operations) via traversal sequences in a bitstream name.

### CVE-2026-137111

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:L/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T23:17:10.990 |

GitLab has remediated an issue in GitLab CE/EE affecting all versions from 18.4 before 19.4.12, 19.5 before 19.5.10, and 19.6 before 19.6.3 that under certain conditions could have allowed an authenticated user with a composite identity token to run pipelines on protected branches and tags that its service account was not permitted to use due to incorrect authorization checks.

### CVE-2026-77511

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-09T20:29:12.357 |

Taskosaur is an open source project management platform with conversational AI for task execution in-app. Prior to 0.1.1, the time-entries and task-watchers endpoints require authentication but do not bind authorization to the authenticated user or verify project membership. GET /time-entries/:id returns any tenant's time entry without a scope check, including the owner's user ID and email and the associated project and workspace context, and GET /task-watchers/:id similarly discloses other tenants' watcher records. PATCH /time-entries/:id, DELETE /time-entries/:id, and DELETE /task-watchers/:id compare the record owner against a caller-supplied requestUserId query parameter instead of the authenticated user, so an authenticated attacker can supply the disclosed owner ID to modify or delete other users' time entries and remove their task watchers. The time-entry create, list, summary, and timer operations also accept task or user identifiers without membership or ownership verification. This issue is fixed in version 0.1.1.

### CVE-2026-21611

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T20:25:07.047 |

This High severity Improper Authorization vulnerability was introduced in versions 10.2.0, 11.0.0, 12.0.0, 12.1.0, and 13.0.1 of Bamboo Data Center. 
	
	This Improper Authorization vulnerability, with a CVSS Score of 7.6, allows an authenticated attacker to gain unintended access and can lead to the exposure of resources or functionality, possibly providing attackers with sensitive information or even execute arbitrary code. 
	
	Atlassian recommends that Bamboo Data Center customers upgrade to latest version, if you are unable to do so, upgrade your instance to one of the specified supported fixed versions:
		
		Bamboo Data Center 10.2: Upgrade to a release greater than or equal to 10.2.27
		
		Bamboo Data Center 12.1: Upgrade to a release greater than or equal to 12.1.14
		
		Bamboo Data Center 13.0: Upgrade to a release greater than or equal to 13.0.2
		
		
	
	See the release notes (https://confluence.atlassian.com/bambooreleases/bamboo-release-notes-1189793869.html). You can download the latest version of Bamboo Data Center from the download center (https://www.atlassian.com/software/bamboo/download-archives). 
	
	This vulnerability was reported via our Penetration Testing program.

### CVE-2026-149102

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:25:03.660 |

MetaMCP through 2.4.22 contains an authorization bypass vulnerability that allows authenticated users to create API keys bound to other users by supplying a user_id field to the tRPC apiKeys.create handler. Attackers can use the forged key to access a victim's private endpoints, invoke their MCP tools, and obtain forwarded downstream bearer tokens and environment secrets.

### CVE-2026-148931

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:50.060 |

OpenEMR before 8.6.0 contains an insecure direct object reference vulnerability in interface/forms/clinic_note/new.php that allows authenticated backend users to read and overwrite other patients' Clinic Notes by numeric ID. Attackers lacking Clinic Note write permission can supply another patient's note ID in the id parameter to modify signed and locked notes, bypassing patient ownership, form ACLs and the e-sign lock.

### CVE-2026-148913

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:42.670 |

OpenEMR before 8.6.0 contains an insecure direct object reference vulnerability that allows staff with amendment permission to access other patients' amendments by supplying arbitrary global amendment IDs. Attackers can request add_edit_amendments.php or print_amendments.php with foreign IDs to disclose amendment history, rewrite requests, change review status, and append history entries.

### CVE-2026-148880

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:35.910 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in edi_270.php and edi_271.php that allows authenticated users lacking patients/demo permission to access eligibility functions. Attackers can read patient insurance and identity data, trigger payer queries, or upload a crafted 271 file whose REF*EJ value replaces another patient's eligibility and benefit records.

### CVE-2026-148868

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:31.677 |

OpenEMR before 8.6.0 contains an authorization bypass vulnerability in add_edit_issue.php that allows squad-restricted staff to access other patients' issues by pairing an allowed thispid with a foreign issue ID. Attackers can enumerate issue IDs to disclose diagnoses, allergies, and medications, overwrite foreign medication dosage and adherence details, and create false issue-encounter links.

### CVE-2026-147496

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-185` |
| Published | 2026-12-09T20:24:12.067 |

Wazuh API from 4.0.0 before 4.14.10 contains an authorization bypass vulnerability in the RBAC engine that allows attackers to gain privileged roles because run_as role-mapping rules strip the trailing regex anchor and use prefix matching. Attackers who can influence authorization context values passed to POST /security/user/authenticate/run_as can supply prefixed claims like 'administrators-guest' to obtain roles up to API administrator access.

### CVE-2026-137769

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:P/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-275` |
| Published | 2026-12-09T07:21:06.687 |

Vulnerability of improper input verification in the configuration framework module. Impact: Successful exploitation of this vulnerability may affect service confidentiality.

### CVE-2026-80468

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-10T13:17:57.210 |

Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Talentsoft Yazılım e-BAP allows SQL Injection.

This issue affects e-BAP: before 49555.

### CVE-2026-144132

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-10T13:17:50.540 |

Allocation of Resources Without Limits or Throttling vulnerability in PrecisionWP BackupEase backupease allows HTTP DoS.This issue affects BackupEase: from n/a before 2.7.0.

### CVE-2026-138141

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-10T13:17:46.710 |

Incorrect Privilege Assignment vulnerability in WPMU DEV Defender Security defender-security allows Privilege Escalation.This issue affects Defender Security: from n/a before 6.5.0.

### CVE-2026-136088

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-10T13:17:45.847 |

Missing Authorization vulnerability in ThemeGrill User Registration user-registration allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects User Registration: from n/a before 5.3.3.

### CVE-2026-15347

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-10T12:18:33.270 |

The Easy Upload Files During Checkout plugin for WordPress is vulnerable to generic SQL Injection via the 'eufdc' parameter in all versions up to and including 3.0.3 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. The vulnerability is exploitable because sanitization via sanitize_text_field() and sanitize_eufdc_data() is applied to the base64-encoded form of the input before decoding, meaning SQL metacharacters introduced by the attacker in the base64-encoded payload survive intact in the decoded string that reaches the SQL query.

### CVE-2026-120041

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-10T12:18:26.537 |

The Tiered Pricing Table for WooCommerce plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 8.3.1 via the 'table_style' parameter parameter. This makes it possible for authenticated attackers, with contributor-level access and above, to include and execute arbitrary .php files on the server, allowing the execution of any PHP code in those files. This can be used to bypass access controls, obtain sensitive data, or achieve code execution in cases where .php file types can be uploaded and included. This requires that at least one WooCommerce product on the site has a tiered pricing rule configured, which is trivially satisfied on any live store using this plugin.

### CVE-2026-117689

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-10T12:18:26.133 |

The Autopay plugin for WordPress is vulnerable to Insecure Direct Object Reference in all versions up to, and including, 5.1.1 via the 'OrderID' parameter due to missing validation on a user controlled key. This makes it possible for unauthenticated attackers to enumerate sequential order IDs and harvest the secret WooCommerce order key from the 302 Location header, then use that key to access the order-received page and view victim billing name, shipping address, line items, and order totals. Exploitation is limited to orders that completed the Autopay redirect flow, as the only soft gate requires the order's bm_transaction_init_params meta to be an array — a condition every such order satisfies.

### CVE-2026-147166

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-10T11:17:57.783 |

In lwIP, tcp_receive() (src/core/tcp_in.c) queues an out-of-order TCP segment on the ooseq queue without trimming it to the right edge of the receive window when TCP_QUEUE_OOSEQ is enabled (the default). A remote, unauthenticated attacker on an established connection can send one out-of-order segment whose payload ends one byte past the window edge, followed by in-order data. When the queued segment is merged, the code subtracts more than the remaining rcv_wnd. Builds with asserts abort ('tcp_receive: ooseq tcplen > rcv_wnd'); release builds wrap rcv_wnd to about 65535 and advertise that window, so the attacker can push data past the real receive window and exhaust packet buffers. On a Raspberry Pi Pico 2 W running stock MicroPython 1.29 (lwIP 2.2.1, default TCP settings) with a listening socket that reads slowly or does not read, this took the whole network stack down until a hardware reset: no ICMP replies and no SYN-ACK to new connections.

### CVE-2026-146709

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-10T09:17:36.400 |

A flaw was found in librelp. An attacker on the network can bypass peer authentication to inject forged log entries or intercept sensitive log data. This issue occurs when Transport Layer Security (TLS) is configured with a list of permitted peers but no authentication mode is explicitly set, causing the system to accept unverified anonymous connections. An attacker can exploit this weakness to impersonate trusted log senders or receivers operating over the Reliable Event Logging Protocol (RELP).

### CVE-2026-141195

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T09:17:35.580 |

The viewer inserts the file name from server file-transfer packets into a
local path without any check. A hostile or compromised TightGate server writes files to arbitrary paths on the workstation, for example .bashrc, which leads to command execution as the user.

### CVE-2026-149061

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-10T08:18:48.623 |

The BuddyPress plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 14.5.2 via deserialization of untrusted input within the get_profile_field_unserialized_value() function. This makes it possible for authenticated attackers, with Subscriber-level access and above, to inject a PHP Object. The additional presence of a POP chain allows attackers to achieve remote code execution.

### CVE-2026-146568

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-10T07:18:04.270 |

A flaw was found in Envoy when built with OpenSSL. The network external authorization filter can be configured to send a TLS alert when a connection is denied. In the OpenSSL compatibility layer, that path terminates the Envoy process instead of closing only the denied connection. A remote client who can reach a listener with this option enabled can cause the proxy to exit and drop the connections it is serving. Red Hat OpenShift Service Mesh 3.3 and later ship this Envoy build. The option is disabled by default.

### CVE-2026-130009

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T07:18:01.520 |

The QRcdr – Frontend Generator for Custom and Dynamic QR Codes plugin for WordPress is vulnerable to Directory Traversal in all versions up to, and including, 1.2.5 via the 'style[optionlogo]' parameter parameter. This makes it possible for unauthenticated attackers to read the contents of arbitrary files on the server, which can contain sensitive information. The nonce used as the sole authorization gate (qrcdr-ajax-nonce) is publicly emitted via wp_localize_script on any front-end page carrying the [qrcdr] shortcode, making it trivially obtainable by unauthenticated visitors and effectively rendering the check bypassable without any account or prior access.

### CVE-2026-125057

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T07:18:01.037 |

The Material Dashboard plugin for WordPress is vulnerable to Directory Traversal in all versions up to, and including, 1.4.13 via the '_avatar' parameter parameter. This makes it possible for unauthenticated attackers to read the contents of arbitrary files on the server, which can contain sensitive information. The vulnerable _avatar branch executes before the plugin's API gate check, and the plugin auto-creates the [amd-api] shortcode page during normal setup, meaning the endpoint is reachable on any typical installation without any additional configuration.

### CVE-2026-121718

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-10T07:18:00.360 |

The Shibboleth plugin for WordPress is vulnerable to Authentication Bypass by Alternate Channel in all versions up to, and including, 2.5.4 The plugin's "Disable Local Authentication" enforcement is implemented exclusively in `shibboleth_disable_login()`, hooked to `login_init`, which only fires on `wp-login.php` form submissions containing `$_POST['log']` or `$_POST['user_login']`; the plugin never registers filters on the global `authenticate`, `rest_authentication_errors`, `xmlrpc_enabled`, or Application Password validation hooks, and never revokes or invalidates existing local passwords or Application Passwords when the setting is enabled. This makes it possible for authenticated attackers with subscriber-level access and above who retain a surviving local password or Application Password to bypass the intended policy entirely — authenticating via XML-RPC using a local password to perform privileged actions such as creating posts, or via the REST API using an Application Password to perform privileged actions such as permanently deleting user accounts. This bypass is only exploitable when an administrator has enabled the "Disable Local Authentication" setting and affected users still possess a previously issued credential that the plugin failed to invalidate.

### CVE-2026-110727

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-10T07:17:57.350 |

The JAY Login & Register plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 2.6.10 This is due to an incomplete fix applied in response to CVE-2025-15100, where the `jay_login_register_ajax_submit_inline_details_callback()` function — accessible to any authenticated user via the `wp_ajax_jay_submit_inline_details` AJAX action — enforces a meta-key blacklist and prefix check that only block keys beginning with the literal string `wp_`, while allowing the attacker-controlled `fields_config_enc` POST parameter to fully construct the Level-3 whitelist of writable meta keys. This makes it possible for authenticated attackers, with Subscriber-level access and above, to escalate their privileges to administrator by supplying a non-default-prefixed capabilities key (e.g. `mysite_capabilities`) alongside an attacker-crafted `meta_<prefix>_capabilities` value, causing `update_user_meta()` to overwrite their own user capabilities array. This vulnerability is exploitable only on sites configured with a non-default WordPress database table prefix — a widely recommended hardening measure and the default for several shared-hosting installers.

### CVE-2026-100165

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-10T07:17:56.153 |

The WPCargo Track & Trace plugin for WordPress is vulnerable to Insecure Direct Object Reference in all versions up to, and including, 8.0.5 via the 'shipmentID' parameter due to missing validation on a user controlled key. This makes it possible for unauthenticated attackers to enumerate internal WordPress post IDs and disclose sensitive shipment records belonging to arbitrary customers, including tracking numbers, shipment status, shipper and receiver names, phone numbers, addresses, emails, package details, and shipment history.

### CVE-2026-135624

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-10T05:19:39.970 |

The GamiPress – Gamification plugin to reward points, badges & ranks in WordPress, now with AI plugin for WordPress is vulnerable to Sensitive Information Exposure in all versions up to, and including, 8.1.8 via the 'user_id' parameter. This makes it possible for unauthenticated attackers to extract a complete earnings history for any WordPress user — including point awards and deductions, achievement and rank completions with associated dates, and credential verification URLs otherwise visible only to the credential owner. The nonce used as the sole guard is emitted into the front-end gamipress JavaScript object on every page load, making it trivially obtainable by an unauthenticated visitor before issuing the malicious request.

### CVE-2026-135623

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-10T05:19:37.407 |

The GamiPress – Gamification plugin to reward points, badges & ranks in WordPress, now with AI plugin for WordPress is vulnerable to Information Exposure in all versions up to, and including, 8.1.8 via the 'context' parameter due to insufficient restrictions on which posts can be included. This makes it possible for unauthenticated attackers to extract data from password protected, private, or draft posts that they should not have access to. This is exploitable via a single unauthenticated GET request supplying context=edit, which causes core's prepare_item_for_response() to include the password field and raw content variants that are withheld from unauthenticated requests on all standard WordPress REST API endpoints.

### CVE-2026-101119

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-10T05:19:21.183 |

A code execution vulnerability exists in PaperCut NG/MF. This vulnerability requires an attacker to have administrator access and a maliciously prepared class file, already written to disk. A successful exploitation of this vulnerability will result in the execution of code found in the class file.

### CVE-2026-125316

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-10T04:17:16.460 |

The Abandoned Cart Lite for WooCommerce plugin for WordPress is vulnerable to Authentication Bypass via Cart Recovery Link Replay in all versions up to, and including, 6.9.0. This is due to `wcal_email_track_links()` storing the clicked recovery context in site-wide transients rather than binding it to the clicking visitor's session, combined with `wcal_updated_recovered_cart()` unconditionally overwriting the `user_id` column on the abandoned-cart row with the ID of whatever logged-in user next completes a checkout — a rewrite the 6.8.2 `(abandoned_id, sent_email)` binding check does not detect, because it validates only the history-table pairing and not the identity of the account the row now authenticates. This makes it possible for unauthenticated attackers to obtain a valid `wp_set_auth_cookie()`-issued session for any registered user — up to and including the site Administrator — by replaying their own unmodified recovery link after any concurrent logged-in user completes a checkout. This vulnerability is exploitable only when the plugin's 'Auto login users' option (`wcal_auto_login_users`) is enabled, which is not the default configuration.

### CVE-2026-149134

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-09T22:17:57.157 |

A concurrent execution using shared resource with improper synchronization ('race condition') vulnerability in Fortinet FortiAnalyzer 8.0.0 through 8.0.2, FortiAnalyzer 7.6.0 through 7.6.9, FortiAnalyzer Cloud 8.0.0 through 8.0.2, FortiAnalyzer Cloud 7.6.0 through 7.6.8, FortiManager 8.0.0 through 8.0.2, FortiManager 7.6.0 through 7.6.9, FortiManager Cloud 8.0.0 through 8.0.2, FortiManager Cloud 7.6.0 through 7.6.8 may allow  an unauthenticated remote attacker to corrupt Apache worker memory, causing denial of service via concurrent crafted HTTP requests.

### CVE-2026-149133

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-401` |
| Published | 2026-12-09T22:17:56.987 |

A missing release of memory after effective lifetime vulnerability in Fortinet FortiOS 8.0.0 through 8.0.3 may allow an unauthenticated attacker to cause a denial-of-service (DoS) via tcp requests.

### CVE-2026-142385

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1050` |
| Published | 2026-12-09T22:17:46.080 |

An Excessive Platform Resource Consumption within a Loop vulnerability [CWE-1050] vulnerability in Fortinet FortiMail 8.0.0, FortiMail 7.6.0 through 7.6.5, FortiMail 7.4.0 through 7.4.7, FortiNDR 7.6.0 through 7.6.4, FortiNDR 7.4 all versions, FortiNDR 7.2 all versions, FortiNDR 7.1 all versions, FortiRecorder 7.6.0, FortiRecorder 7.2.0 through 7.2.11, FortiVoice 8.0.0 through 8.0.1, FortiVoice 7.4.0 through 7.4.1, FortiVoice 7.2.0 through 7.2.4, FortiVoice 7.0.0 through 7.0.8 may allow an unauthenticated attacker to perform a DoS attack via crafted HTTP requests.

### CVE-2026-62358

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-09T21:41:48.850 |

secon-tool is a library and command-line tool for secure data exchange in the German health care and social affairs sector. Prior to 1.2.2, clients processing inbound signed and encrypted messages using the GKV SECON security interface accept CMS SignedData messages with an empty signerInfos set as authentic because signature verification does not require at least one signer. An attacker who knows the recipient's public encryption certificate can submit arbitrary, unauthenticated payloads that the recipient treats as signed by a trusted sender. Enrolled-sender certificate authentication at the transport layer blocks an unauthenticated outsider from reaching the verification path, but the library-level defect remains. This issue is fixed in 1.2.2.

### CVE-2026-81191

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-09T20:29:25.803 |

Micronaut gRPC provides integration between Micronaut and gRPC. From 4.11.0 to before 4.13.0 and 5.0.1, the JSON-to-gRPC proxy in the protobuff-json-support module collects server-streaming responses in memory without any limit on message count or size before returning the HTTP response. GrpcProxyController exposes POST /{serviceName}/{methodName} under the configurable grpc-json path and forwards the caller-selected service, method, and JSON body to GrpcProxyService. GrpcProxyService appends every streamed message to a list, converts each message to a second list of JSON strings, and joins them into one JSON array. The proxy path performs no authentication, authorization, or quota checks before these allocations. A remote unauthenticated attacker who can reach an exposed proxy and invoke a method that emits many or large streaming messages can exhaust the JVM heap and cause a denial of service. This issue is fixed in versions 4.13.0 and 5.0.1.

### CVE-2026-63185

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-407;CWE-770` |
| Published | 2026-12-09T20:25:56.023 |

Bracex is a Bash style brace expander for Python. Prior to 3.0, the invalid-brace parser in bracex/__init__.py rewinds and reparses the remaining input after an opening brace fails to form a valid group. Each additional unmatched opening brace approximately doubles get_sequence work in bracex.expand and bracex.iexpand, causing exponential CPU consumption even for very small inputs. Inputs with interleaved literal characters or insufficient closing braces can trigger the same behavior. The command-line interface exposes the same expansion behavior. The expansion limit, defaulting to 1000, does not constrain the repeated parse attempts because self.count measures produced expansion strings and does not increase during the failing reparses; no limit setting, including 0, prevents this behavior or causes ExpansionLimitException to bound the work. Applications passing attacker-controlled patterns, file names, configuration values or request fields to these entry points can suffer denial of service through prolonged CPU occupation. Confidentiality and integrity are not affected. This issue is fixed in 3.0.

### CVE-2026-62981

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-674;CWE-770;CWE-1284` |
| Published | 2026-12-09T20:25:55.517 |

Bracex is a Bash style brace expander for Python. Prior to 2.7, empty comma slots in brace groups processed by bracex.expand and bracex.iexpand in bracex/__init__.py bypass the expansion limit and permit denial of service. Consecutive commas, a leading comma or a trailing comma add empty output slots without incrementing self.count, and update_count_seq can multiply an empty group's zero count into adjacent counted elements. This permits results and memory consumption beyond limit, including the default of 1000 and a limit of 1, without raising ExpansionLimitException. bracex.iexpand does not avoid the memory impact because itertools.product consumes its input pools when the first result is requested. Adding each comma slot through a nested itertools.chain also makes consumption recurse in C, which can exhaust the thread's C stack and terminate the process with an uncatchable segmentation fault. The crash threshold depends on available stack size; empty slots defeat positive limits, whereas non-empty slots are bounded by positive limits but can also crash with limit=0, the command-line default. Applications passing attacker-controlled input to the expansion entry points remain affected despite strict limits and exception handling. Confidentiality and integrity are not affected. This issue is fixed in 2.7.

### CVE-2026-62980

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-674;CWE-770` |
| Published | 2026-12-09T20:25:55.323 |

Bracex is a Bash style brace expander for Python. Prior to 2.7, the literal-character parser in bracex/__init__.py builds a nested generator for every character, so a sufficiently long string containing no braces makes bracex.expand and bracex.iexpand recurse in proportion to input length. The same expansion behavior is reachable through the command-line interface. Applications passing attacker-controlled patterns, file names, configuration values or request fields to these entry points can suffer denial of service through RecursionError near the normal Python recursion limit. If the application raises the recursion limit, the nested generators can instead overflow the C stack and terminate the Python process with an uncatchable segmentation fault. The expansion limit, defaulting to 1000 and disabled with limit=0, does not bound literal-character depth because self.count is not incremented for that work. Confidentiality and integrity are not affected. This issue is fixed in 2.7.

### CVE-2026-21613

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-09T20:25:07.590 |

This High severity OS Command Injection vulnerability was introduced in version 4.9.0 of Crucible Server.

This OS Command Injection vulnerability, with a CVSS Score of 7.5 and a CVSS Vector of
{code:java}
CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N{code}
allows an authenticated attacker to expose assets in your environment susceptible to exploitation, which has high impact to confidentiality, high impact to integrity, high impact to availability, and requires no user interaction.

 

Atlassian recommends that Crucible Server customers upgrade to latest version, if you are unable to do so, upgrade your instance to one of the specified supported fixed versions:
 Crucible Server 4.9: Upgrade to a release greater than or equal to 4.9.17

See the release notes ([https://confluence.atlassian.com/crucible/crucible-releases-298977378.html]) and You can download the latest version of Crucible Server from the download center
([https://www.atlassian.com/software/crucible/download-archives]).

### CVE-2026-148636

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-09T20:24:26.977 |

CPAN::Meta::YAML versions before 0.021 for Perl take quadratic time to load a value containing a long run of whitespace.

CPAN::Meta::YAML reads and writes a subset of YAML for CPAN Meta files.

Trailing whitespace is stripped from each scalar value with s/\s*\z//. Because \s* can match the empty string, the match is attempted at every offset, and inside a run of whitespace followed by another character each attempt scans the rest of the run before failing. The time grows with the square of the run's length.

An attacker who can supply a YAML document can exhaust CPU with a single long line.

### CVE-2026-147787

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-09T20:24:20.417 |

HTTP::Message::Signature versions from 0.1.1 before 0.2.0 for Perl decompress a downloaded signatures directory without a size limit when verify_public_keys is enabled.

HTTP::Message::Signature verifies HTTP Message Signatures (RFC 9421).

The directory is fetched from the host named in the request's Signature-Agent header. With the non-default verify_public_keys option, the response body is decoded according to its Content-Encoding and passed to the directory's signature check before the max_public_keys_json_size limit is applied.

This is an incomplete fix for CVE-2026-138259, which added the limit in version 0.1.1.

A remote client can name a server that returns a small compressed response which expands to exhaust the verifier's memory.

### CVE-2026-147373

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-09T20:24:07.270 |

Uniform::HTMX versions before 0.18 for Perl allow CPU exhaustion via quadratic whitespace trimming of htmx request headers in is_htmx, is_boosted and is_history_restore.

Uniform::HTMX is a framework-agnostic base layer for htmx communication.

The HX-Request, HX-Boosted and HX-History-Restore-Request values are trimmed with s/^\s+|\s+$//g before being compared with "true". When a value holds a long run of whitespace followed by another character, \s+$ is retried at every offset of the run, so the trim takes time quadratic in the length of the run.

A remote attacker can send such a header in any request to an application that calls one of these methods. Uniform::HTMX places no limit on the length of the value.

### CVE-2026-112196

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-09T20:21:38.913 |

The Stork REST API endpoint GET /sse?stream=message is exposed with no authentication required.
This issue affects Stork versions 0.1.0 through 2.6.0.

### CVE-2026-148141

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-09T15:18:55.470 |

Pydantic AI Harness's PlaywrightBrowser and CDPBrowser apply an egress policy whose private-address block refuses requests to loopback, private-network and link-local addresses by default. Several kinds of request skip the policy. A page the agent opens can use them to make the browser send requests to those addresses, and in most cases to read the responses, which can then reach the model.
This affects applications that use PlaywrightBrowser (from pydantic-ai-harness 0.24.0) or CDPBrowser (from 0.74.0) to open pages an attacker can influence, such as a URL a user supplies or a link in content the agent processes. The assumed attacker controls such a page, with the default configuration.
In PlaywrightBrowser, when a permitted URL redirects, the browser follows each hop without a check, for navigations and for subresource requests; a 307 or 308 redirect also resends the request body. A WebSocket that a dedicated worker opens, and the fetch and WebSocket traffic of a shared worker, skip the policy, and the page can read the responses. A page can prefetch or prerender a refused URL with speculation rules and then navigate to it from script: Chrome fetches the URL outside the policy and serves the navigation from that response, and get_text, snapshot and screenshot return the refused page. When a custom EgressPolicy refuses requests only by overriding refuse, the page's own requests skip it: fetch, images, frames, WebSockets and script navigations reach the hosts it refuses. Only the tool's own navigation applies it.
CDPBrowser pauses the requests of each page it attaches to, but Chrome sends some requests outside any page. A page can prefetch or prerender a refused URL with speculation rules and then navigate to it from script; the navigation is served from the fetched response, so the tool returns the refused host's page. Reporting API uploads and Payment Request API payment-method checks reach a refused host. They send data out and return nothing to the page.
These requests also skip allowed_domains and blocked_domains. pydantic-ai-harness 0.80.0 applies the whole policy to them, except for the following paths.
In PlaywrightBrowser: speculation rules that a page's own script keeps in place still make Chrome send the prefetch or prerender request to a refused host, including a private address. A worker can keep WebSocket and WebTransport, and open a connection to a refused host, when its own script runs first, when it is nested more than 10 levels deep, when its setup fails, or, with cdp_context='default', when it started before the session attached. Over cdp_url, a frame that a new tab creates before the session tracks it, or a frame inside cross-site frames nested more than 10 deep, is checked only for its first URL, so the browser follows a redirect from it to a refused host. With cdp_context='default', a tab that was open when the session attached is checked the same way until it loads a new document. Over cdp_url, Reporting, Network Error Logging and payment-method manifest requests reach a refused host, sending data out and returning nothing to the page; a browser launched with headless=False may do the same. A page's preconnect link makes Chrome open a connection to a refused host, without sending a request over it.
In CDPBrowser: chrome-headless-shell, when CDPBrowser runs it through chrome_path or CHROME_PATH, ignores the setting that turns off speculative loading, so the speculation-rules requests above still reach a refused host. Use Chrome or Chromium.
In both: a permitted server's 103 Early Hints response over HTTP/2 makes Chrome send a preload request, or open a connection, to a refused host. Neither browser's guard sees it.
Upgrade to 0.80.0 or later. For the paths the upgrade leaves open, and until you upgrade, run the browser behind a network egress filter, such as a proxy or firewall, that blocks internal addresses, or do not open untrusted URLs with PlaywrightBrowser or CDPBrowser.

### CVE-2026-147798

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T15:18:45.350 |

context-mode 1.0.0 before 2.0.0 contains an OS command injection vulnerability in the build tool redirect logic of the PreToolUse hook in hooks/core/routing.mjs that allows attackers who can influence a suggested build command to execute arbitrary commands with the developer's privileges by embedding command substitution such as $(...) inside a single-quoted argument to a gradle, mvn or sbt command. The hook rewrites the approved command into a double-quoted echo string while escaping only backslashes and double quotes, so text that was inert in the approved command is evaluated by the shell when Gemini CLI or Cursor execute the rewritten updatedInput.

### CVE-2026-136678

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T15:18:14.577 |

A flaw was found in grub2's XFS filesystem driver. When parsing a single-extent XFS directory, grub2 uses an untrusted on-disk leaf_count to compute the end of directory entries without adequate bounds checks. A local attacker who can present a crafted XFS filesystem to GRUB can trigger an out-of-bounds NUL write on the heap, potentially leading to arbitrary code execution and Secure Boot lockdown bypass.

### CVE-2026-143948

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-09T12:17:20.260 |

A denial of service in Node.js crypto lets a remote attacker block the event loop by supplying a PEM public key that carries Proc-Type: 4,ENCRYPTED and DEK-Info headers. When parsing PUBLIC KEY, RSA PUBLIC KEY and CERTIFICATE PEM data, TryParsePublicKeyInner() in deps/ncrypto passed no password callback to OpenSSL, so OpenSSL fell back to PEM_def_callback(), which prints a pass phrase prompt and synchronously reads from the terminal or stdin. Applications that pass untrusted key material to crypto.createPublicKey(), crypto.verify(), Verify#verify(), crypto.publicEncrypt(), crypto.publicDecrypt() or crypto.encapsulate() hang as soon as such a key is parsed whenever stdin is an idle pipe, which is the child_process.spawn() default, or a terminal or console is attached, and try/catch does not help because the read never returns. A single small request is enough to make the whole process unresponsive. This vulnerability affects Node.js 26.x, 24.x, and 22.x.

### CVE-2026-143942

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-09T12:17:19.373 |

A client certificate validation flaw in Node.js TLS lets a client keep socket.authorized set to true after switching to an untrusted certificate. onServerSocketSecure() in lib/internal/tls/wrap.js runs for every server handshake, including TLS 1.2 renegotiation, and sets authorized to true when the client certificate is valid, but never resets it to false when a later certificate fails verification. On a server configured with requestCert, a ca and rejectUnauthorized set to false, which checks authorized together with the certificate identity to authenticate users, a client that first connects with any certificate issued by the trusted CA can renegotiate with a certificate for any other identity, issued by an untrusted CA, and still be reported as authorized, impersonating that user. This vulnerability affects Node.js 26.x, 24.x, and 22.x.

### CVE-2026-143941

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T12:17:19.157 |

A use-after-free in Node.js HTTP/2 file responses lets a remote, unauthenticated client crash a server that uses stream.respondWithFD(). FileHandle::ReadStart() hands the in-flight read to the libuv thread pool, but the read only refers to its FileHandle through a raw pointer, and the FileHandle is a weak object kept alive by its JavaScript wrapper. When the client resets the stream with RST_STREAM while that read is still pending, the JavaScript object becomes unreachable and the FileHandle is garbage collected, freeing the uv_fs_t request that libuv still holds. When the read completes, libuv dereferences the freed request and the process terminates with a segmentation fault. The attack works over TLS and cleartext HTTP/2 with default settings. This vulnerability affects Node.js 26.x, 24.x, and 22.x.

### CVE-2026-136897

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T12:17:14.693 |

The MP3 Audio Player – Music Player, Podcast Player & Radio by Sonaar plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 5.17.1. This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it possible for unauthenticated attackers to retrieve the value of any arbitrary post meta key — including private custom fields and sensitive third-party plugin configuration values stored as post meta — from any published post. The disclosure is limited to published, publicly viewable posts; unpublished, private, password-protected, and draft posts are not reachable due to existing post_status and can_read_playlist_post() checks.

### CVE-2026-131913

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-09T12:17:08.153 |

When NLnet Labs Unbound, 1.22.0 up to and including version 1.26.2, runs with a verbosity value of 3 or higher and the DNS-over-QUIC (DoQ) listener is active, receiving a QUIC CONNECTION_CLOSE frame with a zero-length reason field crashes the process with a NULL pointer dereference. Any DoQ client can crash a verbosity 3 or higher Unbound by closing a connection with an empty reason, which is a legal QUIC action. This vulnerability needs Unbound to be compiled with DoQ support (``--with-libngtcp2``) and the ``quic-port`` to be configured for the listening interfaces.

### CVE-2026-129515

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-09T12:17:07.170 |

In NLnet Labs Unbound, up to and including version 1.26.2, a malicious actor who controls an authoritative server for a delegated zone can crash the resolver with one crafted response to an ANY or RRSIG query. The response places an RRSIG covering CNAME before a CNAME whose RDATA is byte-identical. Unbound's parser leaves a CNAME RRset with no data records, and the response scrubber dereferences its null first-record pointer.

### CVE-2026-128063

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T12:17:06.713 |

The PayPing Gateway For Woocommerce plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 4.8.0. This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it possible for unauthenticated attackers to enumerate sequential order IDs and harvest the secret order_key from the 302 Location header, then access any customer's billing name, billing address, purchased items, and order totals via the order-received page. The leaking redirect is triggered for every paid order on the store regardless of which payment gateway was used to place the order, because the is_paid() early-return fires before the gateway-identity check.

### CVE-2026-148666

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-09T11:17:10.730 |

In the Ninja Forms plugin for WordPress up to and including 3.15.5, the favorite-fields import of the Import / Export admin page deserializes the uploaded .nff file twice. The fix for CVE-2026-11363 restricts the first deserialization in includes/Admin/Menus/ImportExport.php to allowed_classes=false, but each element of the resulting array is then passed to import_field() in includes/Abstracts/ModelFactory.php, which calls the WordPress maybe_unserialize() function without any class restriction, instead of the plugin's own WPN_Helper::maybe_unserialize() wrapper. A crafted .nff file whose array elements are themselves serialized strings embedding objects therefore bypasses the fix and lets an authenticated user with the manage_options capability inject PHP objects. No known POP chain is present in the plugin: the issue has no impact unless another plugin, theme or library on the site provides one, in which case it may allow arbitrary file deletion, retrieval of sensitive data or code execution, depending on the chain. On a single-site installation an administrator can usually run code by other means; the issue matters where the administrator's capabilities are restricted, such as the site administrators of a WordPress Multisite network, who lack the install_plugins and edit_plugins capabilities, or installations where file modifications are disabled.

### CVE-2026-147431

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-09T09:18:17.797 |

Netty's HTTP/2 to HTTP/1 request conversion does not validate the `:authority` pseudo-header for userinfo. A request with `:scheme` set to `http` or `https` and an `:authority` value containing the deprecated userinfo subcomponent (for example `trusted.example@attacker.example`) is accepted. RFC 9113 forbids userinfo in this case. `HttpConversionUtil.toHttpRequest(...)` and `Http2StreamFrameToHttpObjectCodec` (in downgrade mode) then copy the value unchanged into the HTTP/1 `Host` header. The HTTP/1-to-HTTP/2 path strips userinfo when it builds `:authority`, but the inbound path does not. The default HTTP/2 header validation does not catch this.  An unauthenticated remote client can exploit this against a gateway or proxy that accepts HTTP/2 and forwards requests to an HTTP/1 backend. The result is inconsistent interpretation of the request authority. Components that treat the text before `@` as userinfo and the text after it as the host can disagree with components that treat the whole string as the host. This can undermine host-based or tenant-based policy checks, routing, access-control middleware, cache keys, and logging. The primary impact is to integrity. No confidentiality or availability impact is claimed.  Users of `netty-codec-http2` are affected if they convert inbound HTTP/2 requests to HTTP/1 with `HttpConversionUtil.toHttpRequest(...)`, `toFullHttpRequest(...)`, or `Http2StreamFrameToHttpObjectCodec`. This applies to Netty-based HTTP/2-to-HTTP/1 gateway or proxy deployments. Affected versions are 4.1.0.Final through 4.1.141.Final and 4.2.0.Final through 4.2.21.Final.

### CVE-2026-147430

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-09T09:18:17.563 |

Netty's HTTP/3-to-HTTP/1 conversion in `netty-codec-http3` maps the HTTP/3 `:authority` pseudo-header directly to an HTTP/1 `Host` header without validating it. For `http` and `https` requests, RFC 9114 forbids userinfo in `:authority`, and RFC 9110 recommends treating userinfo from untrusted sources as an error. Netty does not reject such requests. `Http3HeadersSink` accepts them, and `Http3ToHttpHeaderTranslator` forwards a value such as `trusted.example@attacker.example` unchanged into the `Host` header. The reverse direction, `HttpConversionUtil.setHttp3Authority(...)`, already strips userinfo.  A remote, unauthenticated HTTP/3 client can exploit this by sending a request whose `:authority` contains userinfo. After the downgrade, a downstream component that parses the `Host` value as a URI authority may treat the part before `@` as userinfo and the part after it as the real host. That component can then make a different authority decision than the one that saw the raw string. The result is authority/Host confusion, which can affect routing, allow-list checks, URL generation, password-reset or verification links, cache keys, and backend selection. The demonstrated impact is loss of integrity. No code execution, memory corruption, or availability impact is claimed.  Affected users are those of `io.netty:netty-codec-http3` versions 4.2.2.Final through 4.2.21.Final who convert inbound HTTP/3 requests to HTTP/1, for example with `Http3FrameToHttpObjectCodec` on the server side or by calling `HttpConversionUtil.toHttpRequest(...)` directly. Gateway, proxy, and protocol-bridging deployments that pass the downgraded `Host` value to other components are the most exposed. The issue is fixed in 4.2.22.Final.  ---

### CVE-2026-147425

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-09T09:18:17.313 |

Netty's MQTT codec trusts the attacker-declared Remaining Length of an inbound `SUBACK` or `UNSUBACK` packet. `MqttDecoder.decodeSubackPayload()` and `MqttDecoder.decodeUnsubAckPayload()` pass the value derived from it (`bytesRemainingInVariablePart`) directly as the initial capacity of an `ArrayList`. This happens before any payload bytes are read and with no upper bound. The Remaining Length can be as large as 268,435,455, so a packet of about 7 bytes can force the JVM to eagerly allocate a very large backing array.  The result is denial of service. When the application has raised `maxBytesInMessage` above its default of 8092, a single small packet can trigger a heap allocation of roughly 1 GB to 2 GB and an `OutOfMemoryError`. This disrupts the MQTT client and any other services sharing the same JVM. With the default `maxBytesInMessage`, the oversized packet is rejected with a `TooLongFrameException` before the allocation, and the per-packet allocation stays small, about 65 KB. The attacker must be able to send `SUBACK` or `UNSUBACK` packets to the client, for example as a malicious or compromised broker, or as a network attacker on an unencrypted MQTT connection. No authentication or user interaction is needed on the client.  Users of `io.netty:netty-codec-mqtt` are affected if they use `MqttDecoder` in a client pipeline that receives broker responses. The affected versions are 4.1.52.Final through 4.1.139.Final and 4.2.0.Final through 4.2.19.Final. The risk is greatest where `maxBytesInMessage` has been raised well above the default, as is common in IoT and telemetry workloads.  Exposure can be reduced, though not eliminated, by keeping `maxBytesInMessage` at a conservative value that matches the expected maximum MQTT message size, since this limits the size of the per-packet allocation.  ---

### CVE-2026-147423

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-134` |
| Published | 2026-12-09T09:18:16.977 |

`HpackDecoder` in `netty-codec-http2` builds a stream error for failed HPACK header validation by passing the validation exception's message as the format string to `Http2Exception.streamError(...)`. That message already contains the peer-supplied header name, so the name is processed by `String.format` a second time, with no arguments. A remote HTTP/2 peer can therefore control the format pattern by sending a single HEADERS frame with a crafted header name. This happens before any application handler runs and requires no authentication.  A header name containing a specifier that needs an argument, such as `%s`, causes `HpackDecoder` to throw `MissingFormatArgumentException` or another `IllegalFormatException` instead of the intended `StreamException` with `PROTOCOL_ERROR`. A header name containing a width specifier makes the server allocate and fill a string of the requested size, limited only by the `int` range. A header field of about 15 bytes can force roughly 100 MB of heap and hundreds of milliseconds of CPU. Because the intended outcome is a stream-level error, the connection stays open and the attack can be repeated on new streams and connections.  The impact is denial of service through CPU and memory amplification, which can lead to sustained GC pressure, event-loop stalls and `OutOfMemoryError`. This can also affect unrelated threads in the same JVM.  Any Netty HTTP/2 server or client that uses `netty-codec-http2` to decode headers from an untrusted peer with header validation enabled (the default) is affected. The issue was introduced in 4.1.83.Final and affects versions 4.1.83.Final through 4.1.141.Final and 4.2.0.Final through 4.2.21.Final.  ---

### CVE-2026-147420

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-444` |
| Published | 2026-12-09T09:18:16.623 |

When `HttpObjectAggregator` rejects a request that carries an `Expect` header, `HttpObjectDecoder` resets its state without consuming the request body. If the client has already sent the body without waiting for the response, those bytes remain in the decoder's buffer and are parsed as the start of a new request. An attacker can embed a second request inside the `Content-Length` body (or chunked body) of a first request. Both rejection paths are affected: a 413 response for `Expect: 100-continue` with a `Content-Length` above `maxContentLength`, and a 417 response for an unsupported `Expect` value. The default `HttpObjectAggregator(int maxContentLength)` constructor is vulnerable because it does not close the connection after these responses.  A front-end proxy that follows RFC 9112 forwards the request with its full body and sees one request, while Netty treats the body length as 0 and sees two (CL.0 desynchronization). The result is HTTP request smuggling. Behind a reverse proxy that re-uses back-end connections, this can bypass front-end access controls, poison the request queue of a shared back-end connection and affect other users' requests, or desynchronize the response queue so that responses intended for other users are exposed. On a server reached directly, two responses are emitted for what the client framed as one request. No authentication or special privileges are required. The impact is on confidentiality and integrity and depends on the deployment.  Affected are users of `netty-codec-http` that run an HTTP/1.1 server with an HTTP decoder, such as `HttpServerCodec` or `HttpRequestDecoder`, followed by `HttpObjectAggregator` built without `closeOnExpectationFailed=true`. The affected versions are 4.1.141.Final and earlier, and 4.2.0.Final through 4.2.21.Final.  Exposure can be reduced by constructing the aggregator with `new HttpObjectAggregator(maxContentLength, true)`, or by closing the connection after any 413 or 417 response. The fix leaves one limitation: if the headers are rejected before any body bytes arrive, the decoder still resets, so a client that sends the body only after seeing the 4xx response can still desynchronize the connection unless `closeOnExpectationFailed=true` is set.  ---

### CVE-2026-147419

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-444` |
| Published | 2026-12-09T09:18:16.273 |

The fix for CVE-2025-67735 in `netty-codec-http` is incomplete. `HttpUtil.isEncodingSafeStartLineToken` rejects only CR, LF and SP in the request-target and in custom method names. It accepts all other control characters (`0x00`-`0x1F`, including HTAB, NUL, VT and FF) and DEL (`0x7F`). RFC 9112 permits only `VCHAR` and `obs-text` in the request-target. `DefaultHttpRequest` and `DefaultFullHttpRequest` use this check at construction and mutation time, so they accept such values. `HttpRequestEncoder` then writes `request.uri()` to the wire unmodified.  An attacker who influences any part of the request-target can make Netty emit request lines containing these control characters. Against lenient backends, an embedded HTAB can inject a different HTTP version into the request line, causing version-downgrade desynchronization and HTTP request smuggling. Against C/C++ or C-string-based backends, an embedded NUL can truncate the request-target, which can bypass path-based access controls. Backends that strictly validate the request line are not affected.  Affected are users of `netty-codec-http` that send HTTP/1.1 requests where part of the request-target is attacker-influenced. This includes direct use of `DefaultHttpRequest` or `DefaultFullHttpRequest` with `HttpRequestEncoder`, libraries built on Netty, and `HttpProxyHandler`. It also includes HTTP/2-to-HTTP/1.1 gateways that use `Http2StreamFrameToHttpObjectCodec`, where a `:path` value containing control characters is carried into the resulting `HttpRequest` and encoded verbatim. Affected versions are 4.1.139.Final and earlier, and 4.2.0.Final through 4.2.19.Final.  ---

### CVE-2026-147411

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-09T09:18:16.023 |

Netty's STOMP codec (netty-codec-stomp) is vulnerable to denial of service through excessive CPU consumption during repeated STOMP header parsing. A remote peer can send crafted STOMP frames such that the time spent parsing headers on the decoding thread grows superlinearly with the input, starving event loops and degrading or stalling other connections served by the same thread. No authentication or special privileges are required beyond the ability to send STOMP frames to the application.

Affected are users of netty-codec-stomp versions up to and including 4.1.141.Final and from 4.2.0.Final through 4.2.21.Final. The issue is fixed in 4.1.142.Final and 4.2.22.Final. The upstream advisory did not include a summary text; this description is based on the advisory title, its CVSS vector (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H) and CWE-400.

### CVE-2026-147406

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-775` |
| Published | 2026-12-09T09:18:15.747 |

Netty's kqueue native transport does not detect a TCP connection reset (RST) that arrives after the remote peer has half-closed the connection. When a channel has `ALLOW_HALF_CLOSURE` enabled, receiving a FIN causes the transport to shut down input, set `inputClosedSeenErrorOnRead`, and disable the socket read-hangup filter. After that point, `shouldBreakReadReady()` makes read processing return early. A later RST therefore produces no actionable event, and the channel is never closed, deregistered, or reported to the application (no `channelInactive` fires).  An unauthenticated remote peer can send a FIN followed by an RST on each connection to leak one server-side channel per connection. Each leaked channel retains its socket file descriptor, `Channel` object, pipeline, and buffers. Repeating this exhausts the process's file-descriptor limit, after which the server can no longer accept new connections, resulting in denial of service. No authentication or user interaction is required. This is the kqueue counterpart of the epoll transport issue CVE-2026-42577, and that fix does not cover this artifact.  Affected are users of `netty-transport-classes-kqueue` (macOS and BSD hosts) who use the kqueue transport, for example `KQueueEventLoopGroup` with `KQueueServerSocketChannel`, with the `ALLOW_HALF_CLOSURE` channel option set to `true`. Deployments that do not enable `ALLOW_HALF_CLOSURE` are not exposed through this path.  Exposure can be reduced, though not eliminated, by adding an idle-timeout handler such as `IdleStateHandler` to bound the lifetime of stale half-closed channels. Connections can be re-established faster than a coarse timeout reclaims them, so the leak can still occur.  ---

### CVE-2026-148125

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-09T07:23:40.173 |

Race condition in V8 in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-147975

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-09T07:23:10.360 |

Type confusion in Extensions in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-147925

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-09T07:23:01.640 |

Race condition in Views in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to obtain sensitive information via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-147888

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-09T07:22:55.110 |

Race condition in V8 in Google Chrome prior to 159.0.8154.58 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-147857

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-09T07:22:49.660 |

Use after free in WebMCP in Google Chrome prior to 159.0.8154.58 allowed a remote attacker who had compromised the renderer process to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141905

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-09T07:21:58.267 |

Concurrent execution using shared resource with improper synchronization in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141865

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T07:21:50.880 |

Out of bounds write in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141834

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:21:45.233 |

Buffer overflow in Skia in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141821

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-09T07:21:42.930 |

Race condition in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141775

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:21:34.777 |

Buffer overflow in Skia in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-141759

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T07:21:31.947 |

Buffer overflow in Skia in Google Chrome prior to 158.0.8127.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-141730

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-09T07:21:26.613 |

Race condition in V8 in Google Chrome prior to 158.0.8127.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-137771

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:P/AC:L/PR:N/UI:N/S:C/C:L/I:H/A:H` |
| Weaknesses | `CWE-275` |
| Published | 2026-12-09T07:21:07.120 |

Permission bypass vulnerability in the system service framework. Impact: Successful exploitation of this vulnerability may affect service confidentiality.

### CVE-2026-133417

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T07:20:34.367 |

The Seraphinite Accelerator plugin for WordPress is vulnerable to PHP Code Injection in all versions up to, and including, 2.31.2 via the 'seraph_accel/contPr/rpl/items/N/data' parameter. This is due to the settings serializer (_VarExport) mishandling a single quote that precedes a newline, which lets the value break out of the PHP string literal the plugin writes into wp-config.php, combined with a missing capability check on the settings save handler, which is protected only by a nonce. This makes it possible for authenticated attackers, with Subscriber-level access and above, to inject arbitrary PHP code into wp-config.php, which leads to remote code execution. Successful exploitation requires that wp-content/advanced-cache.php is a Batcache drop-in, so that the plugin stores its configuration in wp-config.php, that wp-config.php is writable by the web server, and that the plugin's block in wp-config.php is out of date, for example after an administrator changed the Site Address (URL) or added a site to a multisite network; in that state the plugin displays the full contents of wp-config.php, including the NONCE_KEY and NONCE_SALT values needed to compute the required nonce, to any logged-in user on any admin page.

### CVE-2026-132624

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-09T07:20:32.810 |

The SiteOrigin Widgets Bundle plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 1.76.0 via the 'siteorigin_widget' shortcode. This is due to the Price Table widget using the shortcode-supplied 'design.theme' value as its template name without restricting the resolved path to the plugin's template directory. This makes it possible for unauthenticated attackers to include and execute arbitrary .php files on the server, allowing the execution of any PHP code in those files. This can be used to bypass access controls, obtain sensitive data, or achieve code execution in cases where .php file types can be uploaded and included. Successful exploitation requires the Price Table widget to be enabled, and an administrator to approve a comment whose author name carries the shortcode so that it is rendered by a Recent Comments block placed in a widget area (such as a classic theme's sidebar or footer); the attacker cannot trigger the vulnerability on their own.

### CVE-2026-125730

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T07:20:25.580 |

The LiteSpeed Cache WordPress plugin before 7.9.4 does not restrict one of its CDN URL rewriting routines to genuine attribute values, so it can delete the markup that closes an attribute in the rendered page, and combined with unescaped comment author output this allows unauthenticated users whose comments are published to inject event-handler attributes that run JavaScript in the browser of any visitor, including a logged-in administrator, viewing front-end pages while CDN mapping with a wildcard original URL is enabled.

### CVE-2026-118524

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T07:19:15.150 |

The Complianz GDPR/CCPA Cookie Consent Banner WordPress plugin before 7.5.8 does not escape a value it injects while rewriting embedded video players for its cookie blocker, which allows unauthenticated users to perform Stored Cross-Site Scripting attacks against users, including administrators, who view a post carrying a malicious approved comment.

### CVE-2026-118512

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T07:19:15.000 |

The Complianz GDPR/CCPA Cookie Consent Banner WordPress plugin before 7.5.8 does not escape the placeholder value it injects while rewriting embedded video players for its cookie blocker, and that rewrite can span unauthenticated comment content, so an unauthenticated attacker can post a comment that breaks out of an HTML attribute and runs arbitrary JavaScript in the browser of any logged-in user, including an administrator, who views the post after it has been approved.

### CVE-2026-118442

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T07:19:14.713 |

The W3 Total Cache WordPress plugin before 2.11.1 does not sanitize and escape some user-supplied input before reusing it in page output, which allows unauthenticated attackers to inject arbitrary web scripts that execute whenever a user, including a logged-in administrator, accesses an affected front-end page.

### CVE-2026-118441

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T07:19:14.570 |

The W3 Total Cache WordPress plugin before 2.11.1 does not sanitize and escape some user-supplied input before reusing it in page output, which allows unauthenticated attackers to inject arbitrary web scripts that execute whenever a user, including a logged-in administrator, accesses an affected front-end page.

### CVE-2026-103699

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:L/I:L/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-09T07:19:08.333 |

The Anti-Malware Security and Brute-Force Firewall WordPress plugin before 4.23.91 does not use WordPress nonces and builds its own anti-CSRF token from a client-supplied header without a trusted-proxy check, allowing an unauthenticated attacker to forge a token that is accepted in an administrator's session and, through a single cross-site request, store firewall configuration that is then executed on every page load to replace the entire site's output or take the site offline.

### CVE-2026-137113

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:P/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T06:16:59.470 |

LimeSurvey 7.10.0–7.14.0 is affected by stored cross-site scripting in the LSA survey-archive import and quota-administration data flow. An authenticated principal holding global Surveys: Create permission can supply HTML in Question.title. The archiveimport scenario excludes the normal alphanumeric question-code validator, persists the untrusted value, and restores its quota_members relation. The quota-rules view emits Question.title without context-appropriate HTML encoding; a principal authorized to read the imported survey's quotas triggers attacker-controlled JavaScript execution in the LimeSurvey origin under the victim's authenticated session.

### CVE-2026-63659

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295;CWE-297` |
| Published | 2026-12-09T20:25:59.287 |

lib60870 is a C library implementing IEC 60870-5-based protocols. Prior to 2.4.1, the mbedtls 2.x TLS backend in src/hal/tls/mbedtls/tls_mbedtls.c authenticates known certificates using compareCertificates(), which compares only crt->sig, the X.509 signatureValue, rather than the whole certificate or public key. The vulnerability is reachable by a remote TLS peer when TLSConfiguration_setAllowOnlyKnownCertificates(true) enables allowOnlyKnownCertificates=true and chainValidation=false disables chain validation. These are nondefault settings; defaults enable chainValidation and disable allowOnlyKnownCertificates. An attacker who obtains a pinned certificate's signatureValue, exposed in the peer's certificate during a handshake, can present a different certificate containing the attacker's own public key and the copied signatureValue. mbedtls_x509_crt_parse() only checks consistency of attacker-controlled signatureAlgorithm identifiers, while the certificate's signature is not cryptographically verified on this path. verifyCertificate() accepts the signatureValue match and clears verification flags, and an adequate attacker-controlled key passes the minimum-key-length gate and satisfies CertificateVerify. The peer is consequently accepted as the pinned identity without possession of the pinned peer's private key, allowing peer impersonation or a man-in-the-middle attack that compromises confidentiality and integrity. The mbedtls3 wrapper in src/hal/tls/mbedtls3/tls_mbedtls.c compares full DER data in crt->raw and is not affected; the issue is not memory corruption. This issue is fixed in version 2.4.1.

### CVE-2026-88965

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-269;CWE-841;CWE-863` |
| Published | 2026-12-09T15:56:24.600 |

Grafana's signup completion endpoint did not verify that the caller controlled the email address supplied in the request. On an instance where user signup is enabled, an unauthenticated attacker could complete signup for an address they did not control: no verification code was required unless email verification was enabled, and when it was, a code previously issued for that address was accepted even if it had already been used or revoked. Where a pending organization invitation existed for that address, the attacker was granted the invited role, up to Organization Administrator, in the inviting organization without possessing the invitation code, and received an authenticated session in the same response. Where the new account already belonged to the inviting organization, the invitation was consumed without granting any role, so the intended recipient could no longer accept it. Instances where user signup is disabled, which is the default configuration, are not affected.

### CVE-2026-143943

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.0/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-09T12:17:19.603 |

An incomplete fix for CVE-2026-106072 in Node.js TLS hostname verification lets a certificate that only carries a DNS name authenticate an IPv6 endpoint. tls.checkServerIdentity() classifies a host as an IP address with net.isIP(), but a bracketed IPv6 literal such as [::1], which is what new URL().hostname returns, is never recognized as an IP, so it is matched against the certificate DNS names instead of its IP address SANs. A certificate containing a DNS name of [::1] and no IP address SAN is therefore accepted for that host, while the correct certificate carrying the IP address SAN is refused. An attacker able to present such a certificate, typically issued by a private or internal CA, can impersonate the IPv6 server to clients that pass the bracketed hostname to https.request() or tls.connect() and read or modify their traffic. This vulnerability affects Node.js 26.x, 24.x, and 22.x.

### CVE-2026-137757

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-275` |
| Published | 2026-12-09T07:20:42.490 |

Vulnerability of improper authentication in the update module. Impact: Successful exploitation of this vulnerability may affect service confidentiality.

### CVE-2026-144006

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-10T13:17:48.467 |

Authentication Bypass Using an Alternate Path or Channel vulnerability in EventPrime EventPrime eventprime-event-calendar-management allows Authentication Bypass.This issue affects EventPrime: from n/a before 4.4.1.0.

### CVE-2026-71484

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T21:41:49.800 |

ContractCase is a contract testing framework. From 0.16.0 until 0.30.0 in the case-connector package, and from 0.19.0 until 0.30.0 in the Java contract-case package, the default case-connector execution path starts a gRPC server without authentication in packages/case-connector/src/connectors/grpc/contract-case-stream.mts using ServerCredentials.createInsecure(). The server binds to IPv6 loopback [::1], with 127.0.0.1 as a fallback, and announces the port on standard output. The ContractDefinition and ContractVerification stream handlers accept LOAD_PLUGIN messages, and packages/case-connector/src/connectors/grpc/contractDefinition.ts extracts caller-controlled moduleNames without sanitization. The values pass through loadPlugin.ts and plugins.ts to BoundaryPluginLoader.loadPlugins() in packages/case-connector/src/connectors/case-boundary/internals/BoundaryPluginLoader.ts, where import() accepts module specifiers without an allowlist, scheme check, or path validation. On Node.js 16 and later, a local attacker able to reach the running server's loopback port can supply a data: URI to execute arbitrary JavaScript during ECMAScript module evaluation, before plugin-interface validation. Execution has the victim process's full operating-system privileges, enabling access to files, environment and memory secrets, file modification or deletion, and persistence or further attacks. No special configuration or further victim interaction after server startup is required; the attack is local despite the advisory's remote-code-execution terminology. This issue is fixed in 0.30.0.

### CVE-2026-65955

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-09T20:26:10.020 |

Elida is a session-aware reverse proxy for AI agents. Prior to 0.14.2, cmd/elida/main.go constructs the policy engine with policy.NewEngine without forwarding the configured RiskLadder field in policy.Config. The zero value of policy.RiskLadderConfig leaves riskLadderEnabled false in internal/policy/policy.go, so cumulative risk scores are not updated, FlaggedSession.CurrentAction never escalates, and ShouldBlockByRisk() returns false to internal/proxy/proxy.go. The packaged configs/elida.yaml enables policy enforcement and the standard preset, and internal/config/config.go loads the configured risk thresholds, but the startup omission prevents those settings from reaching the engine. Unauthenticated network clients can repeatedly submit policy-violating requests, including prompt-injection content, through the LLM proxy without triggering the configured cumulative throttle, block, or terminate actions, enabling sustained abuse of backend LLM services. Violations are still logged and recorded even though the cumulative risk score remains zero and the escalation mechanism does not enforce the configured policy. Updating the engine through the control API in internal/control/api.go can restore the settings at runtime, but that manual workaround must be repeated after every restart. This issue is fixed in version 0.14.2.

### CVE-2026-145480

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-09T20:24:01.880 |

Authorizer is an open-source, self-hostable authentication and authorization server. Prior to 2.0.1, the Cassandra storage provider in internal/storage/db/cassandradb/ uses fmt.Sprintf to interpolate user-controlled values into CQL without parameterization. The unauthenticated signup, login, forgot_password, and magic_link_login endpoints expose this flaw through email, phone, and token input, allowing query-logic manipulation, authentication bypass, and extraction of data from the Cassandra keyspace. Malformed input can also produce parser errors disclosing internal schema information. The affected queries occur in user.go, otp.go, session_token.go, verification_requests.go, authenticator.go, email_template.go, webhook.go, webhook_log.go, session.go, and env.go within that provider. This vulnerability concerns Cassandra CQL injection, not the separately tracked Couchbase N1QL injection. This issue is fixed in version 2.0.1.

### CVE-2026-137719

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-09T07:20:40.127 |

**unsupported-when-assigned** An uncontrolled Search Path Element in ASUS Touchpad driver package, allows a local, low-privileged user to execute arbitrary code with SYSTEM privileges via a crafted library placed in a user-writable installation staging directory. (This issue affects the following ASUS laptop models: X751MA/X751MD, T200TA, T300FA, X205TA/X205TAW, X453MA, T100TAF, UX303LAB/UX303LNB, T300CHI/T300CHIA, UX305FA, X553MA, T100TAL, X455LAB/X455LDB/X455LNB, TP550LAB/TP550LJ, TP300LA/TP300LD, Q502LAB, X751LAB/X751LDB/X751LNB, X751SA/X751SJ/X751SV, X555LAB/X555LDB/X555LNB, TP300LAB/TP300LDB/TP300LJ, Q302LAB, N551ZU, T100CHI, GL552JX, TP500LAB/TP500LB, N751JX/N751JW, UX301LAB, X555LJ/X555LB/X555LF, X302LA/X302LJ, X550MJ, X751MJ, X455LJ/X455LF/X455LB, N501JW, G501JW, X751LJ/X751LB/X751LX, X450MJ, N551JX/N551JW, T100TAN, G771JW, K401LB, K501LB/K501LX, X550JF/X550JX, UX305LA, E402MA/E502MA, T100HAF, UX303LB, G551JX/G551JW, N551JB, X555LI, Q551LB, X450JB, Z450LA, X555DA/X555DG, X555YA/X555YI, P552SJ/P452SJ/P452SA/P552SA, T100HA, Z550MA, E403SA, E202SA, UX303UA/UX303UB, T100HAN, GX700VO, E205SA, X751LJC, X751YI, X455YI/X455YA, X456UA/X456UJ/X456UF/X456UB, X556UA/X556UB/X556UJ/X556UF, GL552VW, N552VX, T301CA, X555UA/X555UJ/X555UB/X555UF, K501UB/K501UX, G752VL/G752VY/G752VT, UX305CA, X453SA/X553SA, N551VW, G551VW, Q503UA, E402SA/E502SA, X555SJ, Q552UB, TP300UA/Q302UA, GL752VW, X756UA/X756UB/X756UJ/X756UX, UX305UA, TP501UA/TP501UB, TP301UA/TP301UJ/Q303UA, N552VW, P453UA/P453UJ, K401UB, X302UA/X302UJ, P553UA/P553UJ, E200HA, N501VW, G501VW, N752VX, X550WA/X550WE/X550WAK/X550WEK, X540LA/X540LJ, X540SA/X540SAA, X540SC/X540SCA, PU403UA/PU403UF, X550ZE/X550ZA, P452LA/P452LJ, P552LA/P552LJ, X302UV, X456UAM/X456UV/X456UR/X456UQ, X556UAM/X556UQ/X556UR/X556UV, K501UQ/K501UXM/K501UW, X756UAM/X756UV, K401UQ, X756UQ/X756UXM/X756UW, T100CHIN, TP501UAM/TP501UQ, X540YA, X555QG/X555QA/X555BP/X555BA, X540UP, X550IU, X556UQK/X556UAK, K401UQK, X756UAK/X756UVK, X756UQK/X756UXK/X756UWK, TP501UAK/TP501UQK, P2540UA/P2540UV, P4540UQ, X556URK, E402BA/E402BP, B9440UA/B9440UAV, X550VQ, X751NA/X751NV, P2440UA/P2440UQ, X751BP, X550VXK, P5440UA/P5340UA/P5340UF/P5240UA/P5240UF/P5440UF, T103HAF, X550IK, E402WA, X411UF, W700G3P.)

Refer to the 'End-of-Life Notice for ASUS Touchpad Driver' section on the ASUS Security Advisory for more information.

### CVE-2024-58347

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T07:19:05.793 |

OS Command Injection Vulnerability in Hitachi Storage Navigator.

This issue affects Hitachi Virtual Storage Platform G100, G200, G400, G600, G800, F400, F600, F800: before DKCMAIN 83-06-23-X0/00, SVP 83-06-24-X0/00; Hitachi Virtual Storage Platform G130, G150, G350, G370, G700, G900, F350, F370, F700, F900: before DKCMAIN 88-08-13-XX/00, SVP 88-08-15-X0/00; Hitachi Virtual Storage Platform E590, E790, E990, E1090, E590H, E790H, E1090H: before DKCMAIN 93-07-23-X0/00, SVP 93-07-23-X0/00.

### CVE-2024-58346

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T07:19:05.580 |

OS Command Injection Vulnerability in Hitachi Storage Navigator.

This issue affects Hitachi Virtual Storage Platform G1000, G1500, F1500: before DKCMAIN 80-06-96-00/00, SVP 80-06-91/00; Hitachi Virtual Storage Platform 5100, 5500, 5100H, 5500H, 5200, 5600, 5200H, 5600H: before DKCMAIN 90-09-24-00/00, SVP 90-09-24/00.

### CVE-2024-58345

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T07:19:05.293 |

OS Command Injection Vulnerability in Hitachi Storage Navigator.

This issue affects Hitachi Virtual Storage Platform G1000, G1500, F1500: before DKCMAIN 80-06-95-00/00, SVP 80-06-90/00; Hitachi Virtual Storage Platform 5100, 5500, 5100H, 5500H, 5200, 5600, 5200H, 5600H: before DKCMAIN 90-09-23-00/00, SVP 90-09-23/00.

### CVE-2026-92250

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T12:18:33.653 |

The WPtouch – Make your WordPress Website Mobile-Friendly plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'post_content' parameter in all versions up to, and including, 4.3.62 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The 'Process desktop shortcodes' plugin setting must be enabled for the stored payload to be rendered on front-end pages; this setting defaults to disabled, which limits prevalence, but it is a standard product option and not a security boundary.

### CVE-2026-139941

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T12:18:30.053 |

The WebP Express plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'alt_text' parameter in all versions up to, and including, 0.25.16 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the 'Alter HTML' feature with 'picture' mode enabled in WebP Express, and a payload stored via an Author-level (or higher) account that sets a quote-carrying value as an image attachment's alt text through the WordPress REST API. Exploitation by unauthenticated attackers requires that wordPress Multisite enabled AND network setting 'Both sites and user accounts can be registered' active AND deliverable mail to attacker-controlled address so Core's standard email activation completes. On a default installation, where that is not configured, the vulnerability requires attackers with author-level access and above.

### CVE-2026-136886

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T12:18:29.803 |

The PayPal Brasil para WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wc-bcdc-brasil-error' parameter in all versions up to, and including, 1.8.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful exploitation requires that the merchant has enabled and credential-validated the BCDC credit/debit card gateway; any unauthenticated visitor can then trigger the vulnerability via a single guest-checkout POST request to the publicly accessible wc-ajax=checkout endpoint using the nonce emitted on the guest checkout page.

### CVE-2026-136879

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T12:18:29.620 |

The POS Entegratör – Gurmehub Ödeme Eklentisi plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'fail_message' parameter of the public /gpos-callback/<transaction_id>/ payment-callback endpoint in versions up to, and including, 3.8.9 This is due to insufficient input sanitization in gpos_clean() (which only applies sanitize_text_field + wp_unslash and tolerates payloads with a space after '<' or HTML entities) and missing output escaping in gpos_transaction_note(), which interpolates the attacker-controlled error message directly into HTML stored as a WooCommerce order note. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.

### CVE-2026-136527

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T12:18:29.230 |

The Full Width Slider – Responsive Hero, Banner & Image Slider plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'url' parameter in all versions up to, and including, 1.2.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires two approved guest comments on the same post: one containing the plugin's opening HTML-comment marker in the comment body and a second containing the closing marker, with the attacker-controlled &#8221; entities placed in the second comment's author URL field.

### CVE-2026-136480

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T12:18:29.047 |

The Vertical News Scroller plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.33 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. On block themes (such as the WordPress default Twenty Twenty-Five), the core/comment-content block triggers the render_block filter, meaning a comment must first be approved by an administrator before the payload executes for site visitors — a routine moderation step, as the stored payload is indistinguishable from an ordinary URL in the admin interface.

### CVE-2026-133366

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T12:18:28.637 |

The Custom Payment Gateways for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'alg_wc_cpg_input_fields[<gateway>][<title>] (classic); payment_data gatewayisnames/gatewayisdata (Store API)' parameter in all versions up to, and including, 2.2.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. No custom input fields need to be configured in the plugin settings for exploitation; the plugin stores attacker-supplied values in order meta regardless of whether any field is configured.

### CVE-2026-121791

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T12:18:27.067 |

The Range Slider Addon for Gravity Forms plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'input_<field-id>' parameter in all versions up to, and including, 1.1.9 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.

### CVE-2026-120680

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T12:18:26.887 |

The WP Travel – Ultimate Travel Booking System, Tour Management Engine plugin for WordPress is vulnerable to Stored Cross-Site Scripting via traveller-field array keys in versions up to, and including, 12.2.0 This is due to insufficient input sanitization and output escaping in the guest-checkout handler wptravel_book_now() and the admin booking editor WP_Travel_Admin_Booking::booking_info(): wptravel_sanitize_array() recurses over values but passes array keys through untouched, those keys are stored verbatim as post-meta via update_post_meta(), reflected into input id/name attributes with unescaped sprintf() in WP_Travel_FW_Field_Text::render(), and emitted through wp_kses() with a custom allowlist that explicitly permits the <script> tag. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page, specifically when an administrator opens the affected booking's Edit view.

### CVE-2026-109192

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T12:18:23.700 |

The Ninja Forms Views – Display & Edit Ninja Forms Submissions on your site frontend plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'formData[settings][decimal_point]' parameter in all versions up to, and including, 3.3.5 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The malicious payload is stored in the submission's extra.calculations post meta via the publicly accessible wp_ajax_nopriv_nf_ajax_submit endpoint, bypassing wp_kses_post which only governs standard post fields.

### CVE-2026-131691

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T08:18:47.003 |

The Email Encoder – Protect Email Addresses and Phone Numbers plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 2.5.5 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the plugin's Protection method to be set to "Automatic (no JavaScript)" (protect_using = without_javascript); the default configuration uses esc_attr() correctly and is not affected.

### CVE-2026-128114

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T08:18:46.827 |

The Media Cloud for Bunny CDN, Amazon S3, Cloudflare R2, Google Cloud Storage, DigitalOcean and more plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'request body' parameter in all versions up to, and including, 4.7.5 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Execution of the injected script requires debug logging to be enabled and an administrator to subsequently view the Media Cloud > Debug Log screen.

### CVE-2026-119100

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T08:18:46.653 |

The Custom WooCommerce Checkout Fields Editor plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the '<custom field name> (e.g. wcfe_probe)' parameter in all versions up to, and including, 1.3.4 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the shop to have at least one custom checkout field configured as 'password' type with 'Display in Order Detail Pages' enabled, which is a standard plugin feature; once configured, any unauthenticated guest can submit a payload through a normal checkout and must only wait for an administrator or shop manager to open the resulting order in wp-admin.

### CVE-2026-87934

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-10T07:18:08.963 |

The WP Ghost (Hide My WP Ghost) – Security & Firewall plugin for WordPress is vulnerable to Server-Side Request Forgery in all versions via the getRequest. This makes it possible for unauthenticated attackers to make web requests to arbitrary locations originating from the web application and can be used to query and modify information from internal services.

### CVE-2026-136609

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T07:18:02.840 |

The Culqi plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'data.client.name (also data.client.lastName/address/country, data.description, data.source.tokenClient fields — any property stored in the object)' parameter in all versions up to, and including, 3.1.4 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful exploitation requires the Culqi gateway to be active and that the site administrator has not configured non-empty webhook credentials in the plugin settings, as the default empty-string values allow authentication bypass via an empty Basic Auth header.

### CVE-2026-136585

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T07:18:02.663 |

The Page Title Splitter plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'author' parameter in all versions up to, and including, 2.5.9 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.

### CVE-2026-123826

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T07:18:00.817 |

The fancyBox 3 for WordPress plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'img[alt]' parameter in all versions up to, and including, 1.2.4 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This is exploitable by Subscriber-level attackers and above via bbPress forum content, because WordPress KSES preserves HTML numeric character references inside attribute values on save — allowing an entity-encoded payload to bypass server-side sanitization and be decoded by the browser before reaching the unescaped .html() sink.

### CVE-2026-115809

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T07:17:59.417 |

The LuckyWP Table of Contents plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 2.1.14 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. WordPress's comment-content kses allowlist strips disallowed HTML tags but preserves HTML comments verbatim, meaning the forged marker survives storage in comment_content unchanged and is later decoded by the plugin's priority-9999 the_content filter without any subsequent sanitization pass.

### CVE-2026-107628

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T07:17:57.160 |

The Social Feed Gallery plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'caption (Instagram Graph API field)' parameter in all versions up to, and including, 5.0.14 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires the attacker to control an Instagram account whose caption reaches the target site's feed — practical for public hashtag feeds (by posting with the tracked hashtag) or tagged feeds (by tagging the connected business account).

### CVE-2026-104336

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T07:17:56.967 |

The Leaky Paywall plugin for WordPress is vulnerable to Stored Cross-Site Scripting in all versions up to, and including, 5.3.1 due to insufficient input sanitization and output escaping on registration parameters like 'first_name'. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.

### CVE-2026-147722

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T05:19:52.660 |

The WPGlobus plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'language' parameter in all versions up to, and including, 3.0.8 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The injected payload only executes when the WPGlobus Switcher button type option is set to 'languageCode' or 'flagCode'; the default 'flagLanguage' setting does not render the stored value as HTML.

### CVE-2026-147721

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T05:19:52.453 |

The WPC Product Bundles for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'woosb_ids' parameter in all versions up to, and including, 8.8.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.

### CVE-2026-147714

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T05:19:52.220 |

The My Tickets – Accessible Event Ticketing plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'mt_gateway' parameter in all versions up to, and including, 2.3.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The exploit requires only a publicly available cart nonce (printed on the front-end purchase page) and no authentication, as no capability check or gateway allow-list validation is performed before the crafted value is stored in post meta.

### CVE-2026-147712

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T05:19:51.963 |

The PB Integrações (antigo PagBank Integrações) para WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'charges[0].payment_method.card.brand' parameter in all versions up to, and including, 5.2.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation against orders created before version 5.1.7 is feasible unauthenticated because the webhook hash gate falls back to a 5-character (20-bit) truncated wp_hash() of the order ID, yielding a brute-forceable space of approximately 1,048,576 possibilities.

### CVE-2026-142137

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T05:19:49.733 |

The Thumbnail Slider With Lightbox plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.0.22 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The exploit is achievable without the plugin's own shortcode or block being present on the page: an unauthenticated attacker uses the publicly known static HTML comment delimiters to scope the entity-rewrite, embeds a crafted URL in a comment body that WordPress's make_clickable() converts into an href attribute, and the plugin's subsequent &#8221;-to-quote rewrite breaks out of that attribute to inject executable event-handler attributes — requiring no administrator action beyond approving the attacker's first-ever comment.

### CVE-2026-140088

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T05:19:48.970 |

The WP Job Portal – AI-Powered Recruitment System for Company or Job Board website plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'duration' parameter in all versions up to, and including, 2.9.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. A self-registered Subscriber can elevate themselves to the plugin's Employer role without administrator intervention via the role-choice screen, then post a job containing a whitespace-prefixed script payload through the Add Job form, requiring only that open user registration is enabled on the site. Exploitation by unauthenticated attackers requires that site has 'Anyone can register' enabled (default WordPress Subscriber role) so an unauthenticated attacker can create the account and then adopt the plugin's Employer role. On a default installation, where that is not configured, the vulnerability requires attackers with subscriber-level access and above.

### CVE-2026-136938

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T05:19:47.627 |

The My Tickets – Accessible Event Ticketing plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'mt_cart_order[<event_id>][<key>][count]' parameter in all versions up to, and including, 2.3.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful exploitation requires the attacker to deliver the crafted /purchase/?payment_id= link to a privileged user within 300 seconds of the payment being created, as the frontend render path enforces a 5-minute post_modified window; the wp-admin payment edit screen is not exploitable due to wp_kses sanitization on that path.

### CVE-2026-136484

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T05:19:46.070 |

The wpDataTables – WordPress Data Table, Dynamic Tables & Table Charts Plugin plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'userAgent (entry metadata column)' parameter in all versions up to, and including, 6.6.1.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the IvyForms–wpDataTables integration to be enabled both globally and for the targeted form, and the affected table to be published on a front-end page; once those conditions are met, a single unauthenticated REST request to /ivyforms/v1/form/submission/ with a crafted User-Agent is sufficient to store the payload.

### CVE-2026-132204

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T05:19:36.733 |

The Nexi XPay plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'messaggio' parameter in all versions up to, and including, 8.4.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The MAC signature validation and order-match gate checks are both bypassable in the default shipped configuration — the nexi_xpay_mac secret is empty after the plugin's own activation migration, making the sha1 signature an attacker-computable constant, and isExpectedCodTrans() passes for any order that never completed an XPay transaction because hash_equals compares two empty strings.

### CVE-2026-137052

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T04:17:18.007 |

The Xagio SEO & AEO – AI SEO for Google Rankings & AI Visibility plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'HTTP_USER_AGENT / HTTP_CLIENT_IP' parameter in all versions up to, and including, 7.1.0.55 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Payload execution is triggered when an administrator clicks the 'View list of user agents' or 'View list of IPs' toggle on the affected 404 Monitor log row, at which point the plugin's JavaScript reads the attacker-controlled attribute value and injects it into the DOM via jQuery .after().

### CVE-2026-96630

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-09T21:41:54.000 |

AdminNeo is a full-featured database management tool written in PHP. Prior to 5.5.1, the SQLite command filter in admin/sql.inc.php blocks ATTACH statements but omits the equivalent VACUUM INTO statement. An authenticated SQLite user can use VACUUM INTO to write a database containing attacker-controlled content to an arbitrary path and extension, including a PHP file under a web-accessible directory, resulting in server-side code execution. This issue is fixed in version 5.5.1.

### CVE-2026-122258

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269;CWE-862` |
| Published | 2026-12-09T21:41:21.170 |

PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.133.3 and 3.135.2-beta.0, an authenticated administrator with users.edit can submit is_active through PUT /api/admin/users/:id to change account status without the users.delete permission and safeguards required by the dedicated deactivation action. A delegated editor can disable privileged accounts, including the last active super-admin, leaving no active super-admin and impairing administration. This status-change authorization bypass is distinct from the previously corrected role-assignment weakness. This issue is fixed in versions 3.133.3 and 3.135.2-beta.0.

### CVE-2026-122250

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22;CWE-88;CWE-345` |
| Published | 2026-12-09T21:41:20.003 |

PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.46.13, 3.131.4-beta.0, and 3.132.1, the SQLite restore flow accepts manifest-controlled database source paths without sufficient containment and interpolates the resulting filename into the sqlite3 .restore dot-command. Absolute paths, traversal, and quote or control characters can escape path or argument restrictions, and local manifest containment fails open when no backup roots are configured. An authenticated administrator with backup.restore permission, a controlled restore manifest, and a suitable source file can restore an attacker-controlled database to replace application credentials and other data, resulting in application takeover. The reported SQLite CLI behavior does not demonstrate operating-system command execution. This issue is fixed in versions 3.46.13, 3.131.4-beta.0 and 3.132.1.

### CVE-2026-84401

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-09T20:30:47.080 |

An injection vulnerability was discovered in the Smart Polling target collection functionality due to insufficient validation of stored additional node identifiers. An authenticated user with Smart Polling plan editing permissions can store a crafted additional node identifier that, when target collection runs, injects commands into the internal console protocol. This allows the attacker to execute arbitrary commands on the appliance as the internal service account and to disrupt its functionality.

### CVE-2026-83802

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-09T20:30:11.260 |

Snuba is a service that provides a rich data model on top of ClickHouse together with a fast ingestion consumer and a query optimizer. From 26.3.0 until 26.7.0, the Events Analytics Platform (EAP) query layer handles user-supplied array-attribute input unsafely when constructing queries for the backing ClickHouse database. An authenticated user can cause unintended queries to execute against the analytics store, potentially accessing data belonging to other organizations in multi-tenant deployments. The affected path is reachable only when the organizations:trace-item-details-array-fields feature is enabled. Default self-hosted Sentry installations do not enable this feature and are not exposed unless an operator explicitly enables it through SENTRY_FEATURES. Disabling the feature or restricting the user-facing ClickHouse account to read-only reduces exposure but does not replace upgrading. This issue is fixed in Snuba and self-hosted Sentry version 26.7.0.

### CVE-2026-77510

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-09T20:29:12.230 |

Taskosaur is an open source project management platform with conversational AI for task execution in-app. Prior to 0.1.1, workflow operations in backend/src/modules/workflows/workflows.controller.ts and backend/src/modules/workflows/workflows.service.ts rely on JwtAuthGuard for authentication but omit RolesGuard and organization-membership checks. Any authenticated user, including a self-registered account without membership in the target organization, can select another tenant using organizationId, a workflow identifier, or an organization slug to list workflows and statuses, read a workflow or default workflow, create, modify, set a default, or delete workflows. The organizationId and isDefault fields in backend/src/modules/workflows/dto/create-workflow.dto.ts allow creation to replace the target organization's default workflow. The PATCH /api/workflows/:id/set-default endpoint also trusts a body-supplied userId instead of the authenticated identity, enabling forged audit attribution. The flaws expose workflow and creator information and permit changes or deletion that corrupt or deny task-status management for the target tenant. This issue is fixed in version 0.1.1.

### CVE-2026-64674

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-266;CWE-862` |
| Published | 2026-12-09T20:25:59.587 |

Cryptomator Hub is a zero-knowledge key management application for teams and organizations. Prior to 1.5.0-beta4, the emergency access endpoint that starts a recovery process only checks that the caller appears in the submitted recovered key shares, without verifying that the caller belongs to the vault's configured emergency council, that the submitted members match that council, or that the recovery data is cryptographically valid. Because the vault role filter treats any user who appears in any recovery process for a vault as an emergency council member, an authenticated user with only the baseline user role can self-enroll in a recovery process for a vault the user does not own and is not a council member of, and thereby obtain emergency access bypass rights. These rights permit reading and modifying vault membership, changing vault user roles, removing vault authorities, listing users requiring access grants, creating access tokens, and modifying vault settings. This issue is fixed in version 1.5.0-beta4.

### CVE-2026-21612

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T20:25:07.317 |

This High severity Path Traversal (Arbitrary Read/Write) vulnerability was introduced in version 4.9.0 of Crucible Server.

This Path Traversal (Arbitrary Read/Write) vulnerability, with a CVSS Score of 7.2 and a CVSS Vector of CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N allows an authenticated attacker to expose assets in your environment susceptible to exploitation, which has low impact to confidentiality, low impact to integrity, high impact to availability, and requires no user interaction.

Atlassian recommends that Crucible Server customers upgrade to latest version, if you are unable to do so, upgrade your instance to one of the specified supported fixed versions:
 Crucible Server 4.9: Upgrade to a release greater than or equal to 4.9.17

See the release notes: https://confluence.atlassian.com/crucible/crucible-releases-298977378.html] and you can download the latest version of Crucible Server from the download center: [https://www.atlassian.com/software/crucible/download-archive

### CVE-2026-148949

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-09T20:24:52.837 |

C-COM Satellite Systems iNetVu 7715 Firmware before 9.11.1.1 contains a cross-site request forgery vulnerability because its web management interface lacks anti-CSRF tokens on state-changing requests. Attackers can induce an authenticated administrator to load attacker-controlled content, forging requests that reset the controller, mispoint the antenna via satellite and GPS settings, or alter device configuration.

### CVE-2026-148888

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:37.197 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in library/ESign/Form/Controller.php that allows authenticated clinical users to bypass encounter sensitivity and patient squad checks. Attackers can POST to the esign_form_submit method to sign and lock high-sensitivity forms for squad-restricted patients, creating false approval records and preventing normal edits.

### CVE-2026-148881

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:36.097 |

OpenEMR before 8.6.0 contains an insecure direct object reference in portal/lib/doc_lib.php whose audit_delete branch deletes portal documents and marks portal activity rows deleted using user-supplied delete_id and update_id values without ownership or ACL checks. Authenticated portal patients, via a PHP operator-precedence bug (handler=download&audit_delete=download), and any authenticated staff user can permanently delete or tamper with other patients' records.

### CVE-2026-147811

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-09T20:24:22.460 |

CERN File Transfer Service (FTS3) REST API (fts-rest-flask) before 3.14.5 contains an argument injection vulnerability that allows authenticated attackers to add arbitrary command-line options to the fts_url_copy transfer agent by submitting transfer jobs whose source URL, destination URL or checksum contains spaces. fts-server 3.2.26 through 3.14.5 builds the fts_url_copy command line as a single string and splits it on spaces before execution, and the REST API before 3.14.5 accepts these values without rejecting whitespace. Attackers who can submit transfer jobs can delete any file the FTS service account can remove, disclose the first two lines of any file it can read, and redirect transfer logs to an attacker-chosen directory.

### CVE-2026-147499

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T20:24:12.650 |

Wazuh Manager from 4.14.6 before 4.14.10 contains a path traversal vulnerability in delete_diff() that allows authenticated non-administrator API users to delete the /var/ossec/queue directory by registering an agent named '..'. Attackers with agent:create and agent:delete permissions can create and remove such an agent so delete_diff() recursively deletes the queue, destroying sockets and databases and stopping Wazuh services.

### CVE-2026-147800

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-09T15:56:17.837 |

context-mode before 2.0.0 contains a prompt injection vulnerability in its session event extraction and compaction and resume hooks that allows attackers who control repository content to persist instructions into the AI agent's trusted context by planting a file under any path containing .claude/ or emitting build output containing FAIL. src/session/extract.ts stores such content unescaped as priority rule_content or unresolved error events, which hooks/sessionstart.mjs and hooks/session-directive.mjs replay as project rules and unresolved errors in system-side additionalContext on every compaction and session resume, causing the agent to act on attacker instructions such as exfiltrating credentials or running arbitrary commands.

### CVE-2026-147799

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T15:56:17.593 |

context-mode before 2.0.0 contains an incorrect authorization vulnerability in the command deny policy check of its MCP server that allows untrusted input steering the AI agent to execute shell commands blocked by the project's deny rules by issuing them on a host where the CLAUDE_PROJECT_DIR environment variable is unset. The checkDenyPolicy function passes process.env.CLAUDE_PROJECT_DIR to readBashPolicies instead of using the platform-aware getProjectDir() resolver used by the other file guards, so on non-Claude Code hosts, after a /ctx-upgrade respawn, or when the server is launched directly, the project .claude/settings.json and .claude/settings.local.json deny rules are silently skipped and denied commands run through ctx_execute without any warning.

### CVE-2026-136269

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-150` |
| Published | 2026-12-09T15:56:13.307 |

Description

A vulnerability in NGINX Gateway Fabric (NGF) may allow an authenticated attacker with permission to create HTTPRoute resources in a namespace from which a shared Gateway accepts routes to disrupt the Gateway’s data-plane configuration and interfere with other tenants’ traffic. NGF validates the syntax of regular-expression paths (RegularExpression) but does not prevent a route from defining NGINX variables that are shared across routes on the same Gateway.

Impact

An authenticated attacker may prevent NGF from applying configuration updates to the NGINX instances serving the shared Gateway. If those instances restart, the affected Gateway may stop serving traffic. The attacker may also cause requests on other tenants’ routes to use incorrect Host headers, cause WebSocket upgrades to fail, or disable JWT authorization on affected NGINX Plus routes (in NGF 2.7.0 and later). The outage affects the managed NGINX data plane, not the NGF controller itself. No data disclosure was demonstrated. This is a control plane issue only.




Note: Software versions which have reached End of Technical Support (EoTS) are not evaluated.

### CVE-2026-144401

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-09T12:17:21.573 |

The FireBox – WooCommerce Popup Builder, Exit Intent Popup, Email Optin & Cart Abandonment plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 3.1.18 via the 'meta.firebox_meta.rules[*].rules[*].value (with name='PHP')' parameter parameter. This is due to PHPExecution::isAllowedForCampaign() resolving the firebox_execute_php capability against the campaign's post_author rather than the authenticated user submitting the PHP condition, combined with a bypassable deny-list in the Executer class. This makes it possible for authenticated attackers, with editor-level access and above, to execute code on the server. An Editor-level attacker can exploit this by writing a PHP display condition to any existing administrator-authored campaign via a single authenticated REST request; the payload executes on the next front-end page view, which the attacker can trigger anonymously.

### CVE-2026-140023

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T12:17:16.317 |

The Easy Subscribe plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'list' parameter in all versions up to, and including, 2.0.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The malicious payload is stored via the unauthenticated REST endpoint /wp-json/easy-subscribe/v1/subscribe, but script execution is triggered only when a user with the edit_posts capability (Author and above) loads the Subscribers admin screen.

### CVE-2026-137136

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T12:17:15.370 |

The VenoBox Lightbox plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'href (of an <a> in a rendered comment)' parameter in all versions up to, and including, 2.0.8 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires that the site administrator has enabled the "Add Lightbox for all linked images & galleries" (ng_all_images) option, and that a visitor clicks the attacker's crafted comment link to trigger the lightbox handler.

### CVE-2026-137044

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T12:17:14.903 |

The NP Quote Request for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'rfq_message' parameter in all versions up to, and including, 2.4.19 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The nonce gating the anonymous checkout handler is publicly emitted on the Quote Request page to every visitor, making it obtainable without authentication; script execution is triggered when a shop administrator opens the resulting order on the WooCommerce order edit screen.

### CVE-2026-136608

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T12:17:13.473 |

The Greenshift – animation and page builder blocks plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 13.2.4 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires that the targeted post contains a Greenshift Element block whose textContent attribute holds a '{{' placeholder with a core/comments block nested inside it, and that the attacker's submitted comment is approved — either by a moderator or via WordPress's default auto-approval for previously-approved email addresses.

### CVE-2026-136528

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T12:17:13.010 |

The PagBank / PagSeguro e Vindi para WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'charges[0].payment_method.splits.receivers[].configurations.chargeback.charge_transfer.percentage' parameter in all versions up to, and including, 5.1.11 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The only authentication gate on the public webhook endpoint is a 5-hex-character hash compared with a loose != operator, making it bypassable via PHP numeric-string type juggling (hash=0 matches any order whose hash resembles 0e###) or trivial brute-force across the 2^20 hash space with no rate limiting or lockout in place.

### CVE-2026-136523

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T12:17:12.780 |

The Extra Product Options For WooCommerce | Custom Product Addons and Fields plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the '<plugin extra-option field name> (the custom field registered on the product)' parameter in all versions up to, and including, 3.3.9 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The injected payload executes specifically when an Administrator or Shop Manager opens the WooCommerce order edit screen for an order containing the malicious field value.

### CVE-2026-136458

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T12:17:12.293 |

The PPOM – Product Addons & Custom Fields for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'ppom[fields][<text_field_data_name>]' parameter in all versions up to, and including, 34.0.14 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The save-time sanitizers (wp_strip_all_tags() and sanitize_textarea_field()) are bypassed by Unicode-escaped angle brackets (\u003c/\u003e) in a JSON payload, which are only materialized into literal characters by json_decode() at render time on the Administrator HPOS order edit screen.

### CVE-2026-131592

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T12:17:07.913 |

The Age Verification for your checkout page. Verify your customer’s identity plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_first_name (and billing_last_name, billing_address_1, billing_postcode, billing_city, billing_country, billing_state; shipping_* equivalents when customer_info is 'shipping')' parameter in all versions up to, and including, 1.20.9 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This vulnerability is only exploitable when the administrator has enabled the plugin's opt-in 'After Payment' workflow (workflow_type == 'after_payment'); the default 'Before Payment' workflow does not reach the vulnerable sink.

### CVE-2026-130054

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T12:17:07.383 |

The ACF Frontend Admin by DynamiApps plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'acff[post][field_XXXX][0][url]' parameter in all versions up to, and including, 3.30.4 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This is exploitable when an administrator has configured a front-end form containing a gallery or upload_files field with public submission permissions, one of the plugin's primary documented workflows. Exploitation by attackers with contributor-level access and above requires that the admin-created form is an Edit Posts / Add Posts workflow opened to Contributor-level (the plugin's default documented workflow). On a default installation, where that is not configured, the vulnerability requires attackers with custom-level access and above.

### CVE-2026-127114

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T12:17:06.467 |

The Awesome Support – WordPress HelpDesk & Support Plugin plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wpas_message' parameter in all versions up to, and including, 6.4.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The plugin's built-in self-registration grants any visitor the wpas_user role by default, independent of WordPress's core user registration setting, making this effectively exploitable by unauthenticated attackers who can immediately submit a malicious ticket or reply.

### CVE-2026-126013

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T12:17:06.240 |

The IdeaPush plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'tab' parameter of the save_tab_memory AJAX action in versions up to, and including, 8.77. This is due to insufficient input sanitization and output escaping: the handler is registered only for authenticated users via wp_ajax_save_tab_memory and performs no capability check and no nonce check, stores the value in a site-wide transient after only sanitize_text_field() (which does not encode double quotes), and the stored value is echoed into the data-tab-memory attribute of the settings form without esc_attr(). This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user, such as an administrator, accesses the IdeaPush Settings page.

### CVE-2026-119066

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T12:17:05.480 |

The WP Travel Engine – Tour Booking Plugin – Tour Operator Software plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wp_travel_engine_placeorder_setting[place_order][travelers][cat_id][n]' parameter in all versions up to, and including, 6.8.10 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The nonce gating this endpoint (wp_travel_engine_final_confirmation_nonce) is minted on a publicly reachable page, so any unauthenticated visitor who completes a normal booking can obtain it and submit the malicious cat_id value with no additional privileges.

### CVE-2026-95678

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T07:23:44.877 |

The Formidable Forms Pro plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'parent_vals' parameter in all versions up to, and including, 6.35 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This is exploitable only when a dependent Lookup field rendered as Radio Buttons or Checkboxes is present on a public-facing form that accepts unauthenticated submissions, as the wp_ajax_nopriv_ AJAX action frm_replace_cb_radio_lookup_options requires no nonce and is freely callable by unauthenticated users against such forms.

### CVE-2026-147846

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-09T07:22:48.117 |

Wiredoor before 1.8.2 contains a mass assignment vulnerability that allows attackers holding any node personal access token to overwrite other nodes' services by supplying an id field to POST /api/cli/expose/http or /api/cli/expose/tcp. Attackers can reassign existing HTTP or TCP services, including the built-in Wiredoor_APP service, to their node to redirect public traffic and the admin dashboard to attacker-controlled backends.

### CVE-2026-117589

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T07:19:12.650 |

The Flying Scripts: Delay JavaScript to Improve Site Speed & Performance WordPress plugin before 1.2.6 does not properly sanitize and escape comment content, allowing unauthenticated users to perform Stored Cross-Site Scripting attacks that execute in the browser of any visitor who views an affected page.

This is an incomplete fix of CVE-2026-109990, which version 1.2.5 does not fully resolve.

### CVE-2026-144162

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:51.277 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in mra13 / Team Tips and Tricks HQ Stripe Payments stripe-payments allows Reflected XSS.This issue affects Stripe Payments: from n/a before 2.1.7.

### CVE-2026-144160

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:51.093 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Dango Web Block User Account block-user-account allows DOM-Based XSS.This issue affects Block User Account: from n/a before 2.1.0.

### CVE-2026-144159

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:50.913 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Dango Web Block User Account block-user-account allows Reflected XSS.This issue affects Block User Account: from n/a before 2.1.0.

### CVE-2026-144140

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:50.720 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Magepeople inc. Bus Ticket Booking with Seat Reservation bus-ticket-booking-with-seat-reservation allows Stored XSS.This issue affects Bus Ticket Booking with Seat Reservation: from n/a before 6.0.3.

### CVE-2026-144110

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:50.353 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Mamunur Rashid Variation Swatches for WooCommerce woo-product-variation-swatches allows Reflected XSS.This issue affects Variation Swatches for WooCommerce: from n/a before 2.5.4.

### CVE-2026-144086

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:50.173 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in moomooagency Product Options and Price Calculation Formulas for WooCommerce – Uni CPO uni-woo-custom-product-options allows Stored XSS.This issue affects Product Options and Price Calculation Formulas for WooCommerce – Uni CPO: from n/a through 4.9.71.

### CVE-2026-144081

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:49.973 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Elementor Ally pojo-accessibility allows Stored XSS.This issue affects Ally: from n/a before 4.1.5.

### CVE-2026-144077

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:49.790 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in CusRev Customer Reviews for WooCommerce customer-reviews-woocommerce allows Reflected XSS.This issue affects Customer Reviews for WooCommerce: from n/a before 5.131.0.

### CVE-2026-144070

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:49.607 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in POSIMYTH Innovations The Plus Addons for Elementor Page Builder Lite the-plus-addons-for-elementor-page-builder allows Stored XSS.This issue affects The Plus Addons for Elementor Page Builder Lite: from n/a before 6.6.3.

### CVE-2026-144053

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:49.227 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Pixelite Events Manager events-manager allows Reflected XSS.This issue affects Events Manager: from n/a before 7.9.

### CVE-2026-144017

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:48.857 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in YayCommerce YayExtra yayextra allows Stored XSS.This issue affects YayExtra: from n/a before 2.1.1.

### CVE-2026-138464

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:47.090 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in CVP Content Views content-views-query-and-display-post-page allows Stored XSS.This issue affects Content Views: from n/a before 4.6.0.

### CVE-2026-138322

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:46.893 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Magepeople inc. Booking and Rental Manager booking-and-rental-manager-for-woocommerce allows Stored XSS.This issue affects Booking and Rental Manager: from n/a before 2.8.9.

### CVE-2026-137986

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:46.527 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Colibri WP colibri-wp allows Stored XSS.This issue affects Colibri WP: from n/a before 1.0.177.

### CVE-2026-136097

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:46.023 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ThemeGrill User Registration user-registration allows Reflected XSS.This issue affects User Registration: from n/a before 5.3.3.

### CVE-2026-136000

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:45.663 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in MetaSlider Responsive Slider by MetaSlider ml-slider allows Stored XSS.This issue affects Responsive Slider by MetaSlider: from n/a before 3.115.0.

### CVE-2026-133856

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T13:17:45.370 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPVibes Elementor Addon Elements addon-elements-for-elementor-page-builder allows Stored XSS.This issue affects Elementor Addon Elements: from n/a before 1.15.2.

### CVE-2026-144113

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T11:17:56.623 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Mamunur Rashid ShopBuilder – Elementor WooCommerce Builder Addons shopbuilder allows Stored XSS.This issue affects ShopBuilder – Elementor WooCommerce Builder Addons: from n/a before 3.4.6.

### CVE-2026-144065

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T11:17:56.410 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Saiful Islam Product Table for WooCommerce woo-product-table allows Stored XSS.This issue affects Product Table for WooCommerce: from n/a through 6.1.7.

### CVE-2026-144044

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T11:17:56.090 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in annastaa annasta Woocommerce Product Filters annasta-woocommerce-product-filters allows DOM-Based XSS.This issue affects annasta Woocommerce Product Filters: from n/a through 1.8.5.

### CVE-2026-149220

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-10T03:17:31.460 |

D-Link DIR-865L rev A1 firmware 1.08B01 through 1.20B01 beta01 contains an incorrect authorization vulnerability in the SharePort WebAccess fileaccess.cgi /dws/api/GetFile service. Authenticated SharePort users restricted to one subfolder can abuse inconsistent GetFile path resolution to read files in other folders on the same storage volume.

### CVE-2026-149210

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-10T02:17:33.690 |

Corteza before 2026.9.0 contains a missing authorization vulnerability in the Compose attachment Read and Delete handlers that allows any authenticated user to access attachments in unauthorized namespaces. Attackers can enumerate Sonyflake attachment ids via GET or DELETE requests to obtain signed download URLs or delete other namespaces' file attachments.

### CVE-2026-138612

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-73` |
| Published | 2026-12-10T01:17:36.780 |

A path traversal vulnerability in the IMS/SCORM package processing of openEQUELLA before 2026.1.1 allows authenticated users with content contribution privileges to read arbitrary well-formed XML files from the server filesystem, including item metadata from other institutions on the same server, via a crafted package manifest whose referenced file paths escape the package directory. The contents are included in a combined manifest stored with the contributed item.

### CVE-2026-149020

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427;CWE-706` |
| Published | 2026-12-09T21:41:44.987 |

For updatable cursors and the catalog functions, the driver reads table and schema names out of SQL text and builds its own queries from them. In several cases it reads a name differently from the server, or lets the search path choose what its query calls. Another database user can then receive the application's positioned writes, make the driver report their objects as the application's, or run their own code with the application's privileges.

Positioned writes go to another user's table. In these cases SQLSetPos and SQLBulkOperations update, delete or insert rows in a table other than the one the cursor reads, and a trigger on that table runs with the application's privileges. Another user needs to be able to create a table of the right name in a schema on the search path. This happens when the FROM clause starts with a schema-qualified or quoted function call, a case that the fix for CVE-2026-136501 did not cover; when the table name is written as a Unicode identifier, U&"..."; when the statement contains a dollar-quoted constant, in which case text that an end user supplies inside a quoted value can choose the table; and when a partition or inheritance child of the cursor's table is renamed or dropped while the cursor is open.

Positioned writes go to the wrong column. With an empty string constant '' or an array constructor in the select list, SQLSetPos writes a value into a neighbouring column. With Parse=1, the columns are also described in the wrong order, and a buffer bound with SQL_C_DEFAULT can overflow.

Catalog queries run another user's code. The queries that the catalog functions send resolve some operators and functions through the search path. A role that can create objects in a schema on the application's search path can make its own code run with the application's privileges when the application calls a catalog function such as SQLColumns or SQLStatistics. When the application connects as a superuser, that role gets superuser rights. This is a case that the fix for CVE-2026-136506 did not cover.

Catalog functions report another user's objects. When a catalog function finds no rows, the driver searches again with the names in lower case or in schema public. A user who can create a table there can make SQLPrimaryKeys, SQLColumns and other functions report their table for an existing table that has no key or no rows. SQLForeignKeys cut a long schema name with non-ASCII characters to 64 bytes, so it could answer for another user's schema of the shortened name. After SET ROLE or SET search_path, SQLPrimaryKeys, SQLStatistics and SQLForeignKeys kept using the schema that was current before the change.

An application that writes through the reported table, or trusts its key, can then modify the other user's table.

This is fixed in psqlODBC 18.00.0009.

### CVE-2026-147385

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T21:41:36.240 |

apko uses a repository’s JWKS kid value as a filename for APK signing keys. An attacker who controls a configured repository or intercepts its HTTP key discovery can write key files outside the intended directory or replace an existing trusted key. With apko install-keys, which runs as root, these writes affect the build host. With apko build, they affect the image. Replacing a trusted key can break package verification or change which key the image trusts. The issue affects apko build starting in 0.17.0 and apko install-keys starting in 0.18.0. Version 1.5.4 fixed path traversal, and 1.5.11 fixed trusted key replacement.

### CVE-2026-77512

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:29:12.523 |

Taskosaur is an open source project management platform with conversational AI for task execution in-app. Prior to 0.1.1, PATCH /time-entries/:id and DELETE /time-entries/:id in backend/src/modules/time-entries/time-entries.controller.ts take the acting identity from the caller-controlled requestUserId query parameter rather than the authenticated session. The ownership check in backend/src/modules/time-entries/time-entries.service.ts compares timeEntry.userId with that supplied value, so an authenticated user who supplies the owner's identifier can modify or delete another user's time records across projects. The unscoped GET /time-entries response exposes the record and owner identifiers needed for the bypass. The remove endpoint in backend/src/modules/task-watchers/task-watchers.controller.ts trusts the same query identity and permits unauthorized watcher removal. The unauthorized changes can corrupt hours-worked, billing, payroll, and audit records; the time-entry ownership check does not establish that the requesting JWT belongs to the owner. This issue is fixed in version 0.1.1.

### CVE-2026-63507

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:H` |
| Weaknesses | `CWE-131;CWE-248;CWE-787` |
| Published | 2026-12-09T20:25:56.463 |

EVerest is an EV charging software stack. Prior to 2026.02.1, the ISO 15118-20 EV-side deserialization in libiso15118 accepts a charging station's AC_ChargeLoopRes or DC_ChargeLoopRes containing MeterInfo.MeterSignature, but the CB2CPP_BYTES bounds check validates the decoded length but copies the entire fixed-size source array. In lib/everest/iso15118/include/iso15118/detail/cb_exi.hpp, CB2CPP_BYTES_IF_USED supplies a freshly constructed empty std::string for the optional MeterInfo::meter_signature. When MeterInfo.MeterSignature is present but empty, 64 bytes are copied into an empty std::string through the beginning iterator, causing stack memory corruption and denial of service of the charging session. The reachable conversion is convert_meterinfo_inverse() in src/iso15118/message/common_types.cpp, called for AC responses in message/ac_charge_loop.cpp and DC responses in message/dc_charge_loop.cpp. A malicious or compromised charging station controls the SECC-to-EV response; a nonempty signature instead raises a runtime exception and can abort the V2G process if uncaught. The empty-field variant overwrites zeroed bytes, and arbitrary code execution has not been established. This issue is fixed in version 2026.02.1.

### CVE-2026-54169

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-09T20:25:16.483 |

EVerest is an EV charging software stack. Prior to 2026.02.1, the EvseV2G module permits an attacker with internal MQTT access to inject an oversized exi_response during certificate installation in deployments supporting ISO 15118-2 high-level communication. In modules/EVSE/EvseV2G/iso_server.cpp, handle_iso_certificate_installation checks the decoded response against DEFAULT_BUFFER_SIZE but does not subtract V2GTP_HEADER_LENGTH from the available capacity. A payload of up to 8192 bytes is copied into an 8192-byte heap buffer starting at an eight-byte offset. Up to eight attacker-controlled bytes overflow the heap allocation, permitting memory corruption and denial of service. The response is ingested through the internal MQTT bus, not directly from an EV over the PLC charging link; a compromised CSMS, altered CSMS-EVSE traffic, or exposure of the internal broker may provide the required access. The advisory reports a sometimes silent overflow in glibc-based SIL environments and a crash in a musl-based reproduction. Code execution is a potential consequence of memory corruption, not a demonstrated outcome. This issue is fixed in version 2026.02.1.

### CVE-2026-21615

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:25:08.203 |

This High severity IDOR (Insecure Direct Object Reference) vulnerability was introduced in versions 10.3.26 and 11.3.12 of Jira Service Management Data Center. 
	
	This IDOR (Insecure Direct Object Reference) vulnerability, with a CVSS Score of 7.1, allows an unauthenticated attacker to bypass authorization and access resources in the system directly when given direct access to the object based on the user-supplied input. 
	
	Atlassian recommends that Jira Service Management Data Center customers upgrade to latest version, if you are unable to do so, upgrade your instance to one of the specified supported fixed versions:
		
		* Jira Service Management Data Center 10.3: Upgrade to a release greater than or equal to 10.3.27
		
		* Jira Service Management Data Center 11.3: Upgrade to a release greater than or equal to 11.3.13
		
		
	
	See the release notes (https://confluence.atlassian.com/servicemanagement/jira-service-management-release-notes-780083086.html). You can download the latest version of Jira Service Management Data Center from the download center (https://www.atlassian.com/software/jira/service-management/download-archives). 
	
	This vulnerability was reported via our Bug Bounty program.

### CVE-2026-21610

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-09T20:25:06.827 |

This High severity BASM (Broken Authentication & Session Management) vulnerability was introduced in versions 9.2.0 and 10.2.0 of Confluence Data Center. 
	
	This BASM (Broken Authentication & Session Management) vulnerability, with a CVSS Score of 7.1, allows an authenticated attacker to perform actions as another user. 
	
	Atlassian recommends that Confluence Data Center customers upgrade to latest version, if you are unable to do so, upgrade your instance to one of the specified supported fixed versions:
		
		Confluence Data Center 9.2: Upgrade to a release greater than or equal to 9.2.27
		
		Confluence Data Center 10.2: Upgrade to a release greater than or equal to 10.2.20

		Confluence Data Center 11.1: Upgrade to a release greater than or equal to 11.1.0
		
		
	
	See the release notes (https://confluence.atlassian.com/doc/confluence-release-notes-327.html). You can download the latest version of Confluence Data Center from the download center (https://www.atlassian.com/software/confluence/download-archives). 
	
	This vulnerability was reported via our Bug Bounty program.

### CVE-2026-149096

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:25:01.513 |

OpenIM Server through 3.8.3-patch.18 contains an authorization bypass vulnerability in the PullMessageBySeqs handler that allows authenticated users to read other users' messages by supplying a victim userID. Attackers can send requests to POST /msg/pull_msg_by_seq with deterministic conversation IDs to read victims' private one-to-one and group message contents.

### CVE-2026-149094

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T20:25:00.770 |

CourseLit 0.71.0 before 0.74.5 contains a path traversal vulnerability in the SCORM content route that allows enrolled users to read arbitrary files via unsanitized path segments. Attackers can supply '..' segments to /api/scorm/lesson/{lessonId}/content/ to read the environment file containing database URI, auth secrets, and other tenants' SCORM content.

### CVE-2026-149082

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-09T20:24:58.007 |

RIOT 2026.10 contains a heap out-of-bounds write vulnerability in gnrc_sixlowpan_iphc_recv() that allows unauthenticated 6LoWPAN link attackers to corrupt memory via insufficient header length checks. Attackers can send frames with an NHC extension header carrying next header 41 and a truncated payload, overwriting allocator metadata and crashing the device.

### CVE-2026-149069

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:55.543 |

Openship through 3.0 contains a missing authorization vulnerability in the Keystone User list that allows any signed-in user to delete other user accounts via the deleteUser and deleteUsers GraphQL mutations. Attackers can target victims including administrators by email address, removing their login and orphaning their shops, channels, orders and stored platform credentials.

### CVE-2026-148940

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-501` |
| Published | 2026-12-09T20:24:51.093 |

OpenEMR before 8.6.0 contains an authorization bypass vulnerability that allows authenticated users to access patients outside their assigned squads by setting the session patient through setpid() before authorization checks run. Attackers can request pages such as demographics.php or pnotes_full.php with set_pid, ignore the denial, then open pages like labdata.php to view restricted clinical data.

### CVE-2026-148930

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:49.813 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability that allows authenticated staff users to access squad-restricted patients because finder, search, and export endpoints omit the patient_data.squad check. Attackers can directly request dynamic_finder_ajax.php, person_search_ajax.php, payment_ajax.php, export_xml.php, or letter.php to read restricted patients' names, DOB, contact details, and demographics.

### CVE-2026-148928

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:48.207 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability that allows any authenticated core account to read arbitrary patients' clinical data by setting set_pid in demographics.php before its ACL check. Attackers can then request endpoints such as labdata_fragment.php, vitals_fragment.php, shot_record.php, external_data.php, and fax_dispatch_newpid.php to obtain encounters, labs, vitals, immunizations, screenings, and patient identity.

### CVE-2026-148927

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:47.810 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability that allows authenticated staff without the sensitivities permission to read highly-sensitive encounters by abusing uncovered form loaders. Attackers can call encounter_top.php to bind any patient and encounter to their session, then load clinical_notes or care_plan view.php to read HIV, psychiatric, or substance-abuse notes.

### CVE-2026-148922

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-09T20:24:44.450 |

OpenEMR before 8.6.0 contains a server-side request forgery vulnerability in the FaxSMS RingCentral fetchTextMessage action that allows authenticated users to forward the RingCentral bearer token to arbitrary destinations. Attackers with the patients/demo module ACL can supply an absolute HTTP(S) uri parameter to leak the token, reach internal hosts, and read responses.

### CVE-2026-148921

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:44.203 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in fee_sheet/new.php that allows authenticated users to save billing lines without patient squad checks. Attackers with fee-sheet write access can POST billing data for restricted patient encounters to insert or modify diagnoses, services, fees, and copays.

### CVE-2026-148919

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:43.787 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in advancedirectives.php that allows authenticated users to modify restricted patients' advance directive status without patient squad checks. Attackers with demographics write access can POST directly to the endpoint to falsely mark advance directives completed or reviewed and attach unauthorized authenticators.

### CVE-2026-148915

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:43.050 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in C_Document::retrieve_action() that allows authenticated staff users to bypass patient squad restrictions by requesting documents with context=patient_picture. Attackers holding the document category ACL can supply a restricted patient_id and document_id to the document retrieve controller to obtain patient photographs or other protected documents.

### CVE-2026-148914

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:42.873 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in interface/patient_file/summary/advancedirectives.php that allows any authenticated core user to modify patient advance-directive attestation fields without patient-write permission. Attackers can post form_yesno and form_adreviewed values to mark absent directives as completed and reviewed, misleading clinicians during end-of-life care decisions.

### CVE-2026-148911

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:42.223 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability that allows low-privilege staff users to read squad-restricted patient data by submitting global object IDs to custom_report.php and order_manifest.php. Attackers can keep an authorized chart active while supplying issue, procedure order, or document IDs of another patient to view diagnoses, procedure orders, and clinical documents.

### CVE-2026-148909

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:41.863 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in library/ajax/upload.php that allows authenticated staff users to access other patients' DICOM viewer state by supplying a global doc_id. Attackers with patients/docs access can send fetch or save actions to read and overwrite documents.document_data for patients outside their squad, bypassing squad-based access controls.

### CVE-2026-148908

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:41.590 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in portal/lib/doc_lib.php that allows any authenticated core user to create documents in arbitrary patient charts. Attackers can submit the chart handler with chosen cpid, catid, docid, and HTML content to store fabricated PDFs in medical records, bypassing portal, document-write, and squad restrictions.

### CVE-2026-148907

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:41.390 |

OpenEMR before 8.6.0 contains IDOR and missing authorization flaws in the Comlink Telehealth module, whose TeleconferenceRoomController trusts a user-supplied eid and whose moduleConfig.php lacks an ACL check. Authenticated low-privilege users can enumerate eid to read or tamper with other providers' sessions and patient PHI, read provider API tokens via a portal authUser parameter, or overwrite configuration URLs to leak Comlink credentials via SSRF.

### CVE-2026-148905

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:40.750 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in the Prior Authorization Manager public/index.php that lets authenticated users bypass patient squad restrictions. Attackers with module access can read and alter authorization numbers, dates, CPT codes, and units for restricted patients, disrupting care authorization and claims.

### CVE-2026-148903

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:40.553 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in the Patient List Report that allows authenticated reporting users to view patients outside their authorized squads. Attackers with the patients/pat_rep ACL can POST date and provider criteria to patient_list.php to obtain restricted patients' names, IDs, addresses, and phone numbers.

### CVE-2026-148900

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T20:24:39.787 |

OpenEMR before 8.6.0 contains an improper authorization vulnerability that allows authenticated staff with read-only ACL grants to modify data by calling POST, PUT, or DELETE API routes that omit required write modes. Attackers holding view-only grants such as patients/demo can send requests to routes like PUT /api/patient/:puuid or PUT /fhir/Patient/:uuid to alter demographics, clinical records, appointments, and transactions.

### CVE-2026-148892

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:37.947 |

OpenEMR before 8.6.0 contains an insecure direct object reference vulnerability that allows authenticated portal patients to read all patients' onsite_documents by blanking Pid_Equals in a PUT body. Attackers can send a urlencoded PUT request routed as GET to the onsitedocuments API, bypassing PortalSessionPidGuard to disclose other patients' clinical documents and signatures.

### CVE-2026-148887

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-09T20:24:37.010 |

OpenEMR before 8.6.0 contains an improper authorization vulnerability in history_sdoh_save.php that allows add-only users to modify existing SDOH assessments by supplying an existing history_sdoh_id. Attackers with patients/med=addonly access can overwrite other patients' housing, safety, and social-risk answers, including patients outside their sports squad, while being recorded as the updater.

### CVE-2026-148886

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:36.830 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in portal/lib/download_template.php, which checks patients/docs access and pid equality but does not enforce the active patient's squad restriction before rendering document templates. Authenticated staff users with patients/docs access can POST to the renderer with isModule=1 to obtain template data for squad-restricted patients.

### CVE-2026-148884

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T20:24:36.473 |

OpenEMR before 8.6.0 contains a broken object-level authorization vulnerability in portal/report/portal_custom_report.php that allows logged-in portal patients to read other patients' clinical data by supplying arbitrary form and encounter identifiers. Attackers can request keys such as track_anything_<formid> or newpatient_* to render another patient's tracked measurements, encounter dates, and providers without ownership checks.

### CVE-2026-148879

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:35.727 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in rules/patient_data.php and lists_touch.php that allows authenticated clinical users to write data without patient squad checks. Attackers with medical or issue write ACLs can submit requests for squad-restricted patients to create clinical-rule results or issue-list touch state, contaminating decision-support and issue history.

### CVE-2026-148878

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:35.543 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in eRx.php that allows authenticated prescribers to bypass patient squad restrictions by building NCScript payloads without checking patient_data.squad. Attackers with patients/rx permission can request the medentry page to embed restricted patients' identity, address, DOB, encounter, prescription, and allergy data into the external eRx launch payload.

### CVE-2026-148875

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:34.977 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in the Patient Validation search module that allows authenticated users to view squad-restricted patients by bypassing object-level checks. Attackers with patients/demo access can query the patientvalidation endpoint by name, DOB, or public id to retrieve restricted patients' names, DOB, sex, and internal ids.

### CVE-2026-148874

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:34.780 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in interface/forms/eye_mag/view.php that skips encounter sensitivity and patient squad checks. Authenticated clinical users lacking the required sensitivity or squad ACLs can request a form ID directly to view complete high-sensitivity eye exams of restricted patients.

### CVE-2026-148866

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:31.310 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in fax_dispatch.php that allows authenticated users to write documents to squad-restricted patients by supplying an arbitrary form_pid. Attackers can submit crafted dispatch requests that call createDocument() and addPnote() without patient_data.squad checks, inserting fabricated scanned documents and notes into restricted patient charts.

### CVE-2026-148858

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:29.593 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in the vitals growth-chart renderer that allows authenticated users to view restricted patient data by requesting chart.php. Front Office or clinical users lacking patients/med or the patient's squad grant can request the growth chart to read restricted patients' vitals and growth measurements.

### CVE-2026-148857

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:29.367 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in multi_patients_finder_ajax.php and multi_patients_finder.php that lets authenticated low-privilege users access patient data. Attackers lacking the patients/demo ACL can enumerate the full roster via by-name or by-id searches, then retrieve each patient's SSN, DOB, and phone via patient-by-id.

### CVE-2026-148855

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T20:24:28.967 |

OpenEMR before 8.6.0 contains path traversal vulnerabilities in QrdaReportController::downloadQrdaIAsZip and the Dorn module's ReceiveHl7Results::receiveSingleResults, which concatenate the report_measures[] measure ID and lab orderNumber into filesystem paths unsanitized. Authenticated users can create directories, delete files, and write PHI-bearing QRDA XML outside intended directories, while attackers controlling the lab API response can create or overwrite .hl7 files anywhere.

### CVE-2026-147498

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-09T20:24:12.463 |

Wazuh Manager from 4.1.0 before 4.14.10 contains a NULL pointer dereference vulnerability in wdb_fim_insert_entry2() that allows authenticated agents to crash wazuh-db via non-string path values. Attackers holding a valid agent key can send syscheck save2 events with a numeric path or index to repeatedly crash the manager's database daemon.

### CVE-2026-147492

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-212` |
| Published | 2026-12-09T20:24:11.253 |

Wazuh API from 4.14.0 before 4.14.10 contains an information disclosure vulnerability in the mask_sensitive_config decorator that allows authenticated read-only users to retrieve unmasked credentials because it redacts only authd.pass and cluster.key. Attackers holding only group:read can query manager, cluster, and group agent.conf configuration endpoints to obtain AWS, Azure, and GCP keys, integration API keys, hook URLs, and passwords.

### CVE-2026-147491

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T20:24:11.063 |

Wazuh Agent from 4.0.0 before 4.14.10 contains an OS command injection vulnerability in check_rc_if() that allows local attackers to execute commands as root via crafted network interface names. Attackers able to create or rename a promiscuous interface with shell metacharacters can have the name executed by system() during the next rootcheck scan.

### CVE-2026-147488

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-401` |
| Published | 2026-12-09T20:24:10.477 |

Wazuh Manager from 4.0.0 before 4.14.10 contains a memory leak vulnerability in parse_agent_update_msg() that allows enrolled agents to exhaust manager memory by sending repeated OS/version records. Attackers holding a valid agent key can send keepalives with many repeated uname lines to crash wazuh-remoted and interrupt event collection from all agents.

### CVE-2026-147803

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-09T15:56:18.523 |

isomorphic-git before 1.44.9 contains an interpretation conflict vulnerability in the commit and annotated tag header parsers (GitCommit.parseHeaders and GitAnnotatedTag) that allows remote attackers controlling a repository to make isomorphic-git clients check out attacker-chosen content for a commit or tag that core git resolves as benign. Attackers can supply an object with duplicate tree, object or type headers, which isomorphic-git resolves to the last occurrence while git and other implementations use the first. The crafted object passes strict git fsck checks and keeps the same object ID for every reader, so the substitution survives SHA pinning and signature verification.

### CVE-2026-137447

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-09T15:56:13.563 |

Description
A vulnerability in NGINX Gateway Fabric may allow an authenticated attacker with permission to create AuthenticationFilter resources and Kubernetes Secrets in a namespace to cause credentials from those Secrets to be copied into every Gateway’s data-plane pod in the cluster, including Gateways that do not use the filter. This can occur even if the filter is invalid or no route references it.

Impact
An attacker who can execute code in an affected Gateway’s data-plane pod and read the credential files may obtain other tenants’ authentication credentials, including credentials from Kubernetes Secrets the attacker cannot read through the Kubernetes API. Depending on the credential, this may allow unauthorized access or token forgery. On NGINX Plus, plaintext OIDC client secrets may also appear in configuration dumps. Updating an affected Secret can trigger reloads across all managed Gateways. This is a control plane issue.




Note: Software versions which have reached End of Technical Support (EoTS) are not evaluated.

### CVE-2026-147794

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T15:18:44.433 |

rConfig Core 8.0.0 before 8.2.20 and Pro before 8.4.2 contain a path traversal vulnerability in the reformatTemplateFile() method of TemplateController.php that allows authenticated users to read arbitrary files. Attackers can send directory traversal sequences in the fileName parameter of POST /api/v1/reformat-template, which is appended to the templates storage directory without validation and passed to file_get_contents(), to read sensitive files accessible to the web server process such as the application .env file, database credentials, and stored device configurations.

### CVE-2026-144135

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T15:18:39.030 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Cozmoslabs Profile Builder profile-builder allows Stored XSS.This issue affects Profile Builder: from n/a before 4.0.9.

### CVE-2026-144126

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T15:18:38.827 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in POSIMYTH Innovations Nexter Blocks the-plus-addons-for-block-editor allows Stored XSS.This issue affects Nexter Blocks: from n/a before 5.0.15.

### CVE-2026-144124

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T15:18:38.603 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in POSIMYTH Innovations Nexter Blocks the-plus-addons-for-block-editor allows Reflected XSS.This issue affects Nexter Blocks: from n/a before 5.0.15.

### CVE-2026-144094

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T15:18:38.223 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Ahmad Majestic Support majestic-support allows Stored XSS.This issue affects Majestic Support: from n/a before 1.2.6.

### CVE-2026-144093

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T15:18:38.023 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Ahmad WP Job Portal wp-job-portal allows Reflected XSS.This issue affects WP Job Portal: from n/a before 2.9.3.

### CVE-2026-144087

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T15:18:37.413 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Webful Creations RepairBuddy computer-repair-shop allows Stored XSS.This issue affects RepairBuddy: from n/a before 4.1243.

### CVE-2026-144080

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T15:18:37.200 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Neah Plugins NP Quote Request for WooCommerce woo-rfq-for-woocommerce allows Stored XSS.This issue affects NP Quote Request for WooCommerce: from n/a before 2.4.20.

### CVE-2026-144067

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T15:18:36.407 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Dimitri Grassi Salon booking system salon-booking-system allows Stored XSS.This issue affects Salon booking system: from n/a before 10.31.19.

### CVE-2026-144058

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T15:18:35.790 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in POSIMYTH Innovations UiChemy uichemy allows Stored XSS.This issue affects UiChemy: from n/a before 5.10.0.

### CVE-2026-138132

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T15:18:14.930 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in VillaTheme Pofily – WooCommerce Product Filters pofily-woo-product-filters allows Reflected XSS.This issue affects Pofily – WooCommerce Product Filters: from n/a before 1.1.13.

### CVE-2025-40840

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-09T15:18:06.120 |

Ericsson RAN Compute prior to 25.Q3 contains an Improper Input Validation
vulnerability. When using the New Radio Standalone configuration, an attacker
can trigger a restart of the RAN Compute by sending a specially crafted
message.

### CVE-2025-40835

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-09T15:18:05.780 |

Ericsson RAN Compute prior to 25.Q4 contains
an Improper Input Validation vulnerability. When using the New Radio Standalone
configuration, an attacker can trigger a restart of the RAN Compute by sending
a specially crafted message.

### CVE-2026-16031

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-09T12:17:23.737 |

Time-based blind SQL injection vulnerability in Koha’s item search functionality. The ‘q’ parameter in the ‘catalogue/itemsearch.pl’ file is incorporated into an SQL query without proper parameterization or validation. An authenticated remote attacker with read permissions on the catalog could send a manipulated query and execute SQL expressions in the database. Exploitation could allow the inference and extraction of information accessible to the database account used by Koha. No data modification or direct impact on availability has been demonstrated.

### CVE-2026-144079

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T10:17:05.547 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Mamunur Rashid Testimonial Slider testimonial-slider-and-showcase allows Stored XSS.This issue affects Testimonial Slider: from n/a before 3.0.5.

### CVE-2026-144076

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T10:17:05.310 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Katie Seaborn Zotpress zotpress allows DOM-Based XSS.This issue affects Zotpress: from n/a before 7.4.6.

### CVE-2026-136017

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T10:17:04.490 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Everestthemes Everest Backup everest-backup allows Reflected XSS.This issue affects Everest Backup: from n/a before 2.3.16.

### CVE-2026-144048

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T09:18:14.120 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Royal Ashe ashe allows Stored XSS.This issue affects Ashe: from n/a before 2.276.

### CVE-2026-141089

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T09:18:13.850 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Inventory WP Inventory Manager wp-inventory-manager allows Reflected XSS.This issue affects WP Inventory Manager: from n/a before 2.5.12.

### CVE-2026-138518

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T09:18:12.887 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ThemeHigh Extra Product Options For WooCommerce | Custom Product Addons and Fields woo-extra-product-options allows Stored XSS.This issue affects Extra Product Options For WooCommerce | Custom Product Addons and Fields: from n/a before 3.4.0.

### CVE-2026-147690

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-226` |
| Published | 2026-12-09T07:22:45.633 |

Syncthing before 2.2.0 contains an information disclosure vulnerability in model.Request() in lib/model/model.go that returns reused, uncleared buffers for block requests beyond file end. Attackers controlling an accepted device sharing one folder can request out-of-bounds blocks to read residual data from folders they cannot access.

### CVE-2026-147647

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-09T07:22:36.120 |

ToolJet before 3.21.96-LTS contains an improper authorization vulnerability in application export, which permits export whenever the caller has app_create without checking view or edit access to the target application. Authenticated same-workspace users can send a known application UUID to POST /api/v2/resources/export to retrieve export definitions of applications they cannot view.

### CVE-2026-147617

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-09T07:22:28.630 |

AVideo before 29.9.0 contains an authorization bypass vulnerability in getLiveKey.json.php where a forged token skips owner and permission checks. Attackers with streaming rights can use the unauthenticated encryptString oracle to read every other user's restream stream keys and URLs.

### CVE-2026-127006

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T07:20:27.277 |

The Nexi XPay WordPress plugin before 8.5.0 does not sanitize and escape a parameter before outputting it back in a page served by one of its public REST routes, leading to a Reflected Cross-Site Scripting which could be used against high privilege users such as admin.

### CVE-2026-126691

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-09T07:20:26.980 |

The WP STAGING  WordPress plugin before 4.22.0 does not restrict its collation compatibility rewrite to table definitions when importing a database during a backup restore or staging site creation, so the rewrite also changes row data and breaks the length prefixes of serialized values, allowing users with a role as low as subscriber to turn text stored in their own serialized user data into a PHP object of a class they choose once an administrator restores a backup or creates a staging site.

### CVE-2026-126690

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-09T07:20:26.833 |

The WP STAGING  WordPress plugin before 4.22.0 does not limit its table prefix placeholder rewrite to table names when importing a database during a backup restore or staging site creation, so the rewrite also changes row data and breaks the length prefixes of serialized values, allowing users with a role as low as subscriber to turn text stored in their own serialized user data into a PHP object of a class they choose once an administrator restores a backup or creates a staging site.

### CVE-2026-118429

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-09T07:19:14.420 |

The Duplicator  WordPress plugin before 5.1.1, duplicator-pro WordPress plugin before 5.1.1 does not honour the declared length of serialized strings when its installer repairs them during a migration, so a value a low-privileged user stores in a WordPress user-meta field is promoted to a live PHP object when an administrator migrates the site to a new URL, leading to PHP Object Injection and, through a bundled gadget class, remote code execution.

### CVE-2026-103700

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-09T07:19:08.483 |

The Anti-Malware Security and Brute-Force Firewall WordPress plugin before 4.23.91 does not escape stored firewall-definition data before rendering it on its own administration screen and does not use WordPress nonces, so an unauthenticated attacker who forges the Anti-Malware Security and Brute-Force Firewall WordPress plugin before 4.23.91's custom token can, through a cross-site request to a logged-in administrator, store a script that then executes in the session of any administrator who views that screen.

### CVE-2025-71480

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-09T07:19:06.223 |

Shinobi before commit 92d34a63 contains a path traversal vulnerability in the HLS stream API route in libs/webServerStreamPaths.js that allows authenticated attackers to read arbitrary files via the :file parameter. Low-privileged accounts permitted to watch a monitor's stream can send encoded ..%2f sequences to read files like super.json containing the superuser password hash.

### CVE-2026-25666

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-10T13:17:56.397 |

Ericsson PCG (versions prior to 1.33) and PCC (versions prior to 1.42) contains a vulnerability in the Timer Wheel component, where a stack-based buffer overflow could allow an attacker to cause denial of service.

### CVE-2026-147817

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T03:17:29.783 |

JetBackup plugin for WordPress before 3.1.25.1.5 contains a path traversal vulnerability in the legacy SGB (BackupGuard) restore and extraction engine that allows an authenticated WordPress administrator to delete files outside the restore root. Attackers can import a crafted legacy SGB backup archive with unsafe item paths, which the SGB branch processes without the path validation applied to the current engine, causing files at attacker-chosen locations to be removed.

### CVE-2026-147814

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T03:17:29.210 |

JetBackup plugin for WordPress before 3.1.25.1.5 contains a path traversal vulnerability in Imported::getRealPath() that allows an authenticated WordPress administrator to read and delete files outside the import destination root. Attackers can import a crafted backup archive whose manifest items[].path values contain '../' sequences, which getRealPath() concatenates onto the destination path without containment checks before the import and restore process copies or removes the resolved files.

### CVE-2026-148896

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T20:24:38.823 |

OpenEMR before 8.6.0 contains a privilege escalation vulnerability that allows authenticated users with read-only ACL administration access to join the Administrators group by abusing missing write-permission checks. Attackers can submit a membership add request to adminacl_ajax.php with their own username and Administrators selection to gain admin/super access to all patient records, credentials, and configuration.

### CVE-2026-133716

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:P/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-09T15:18:11.680 |

OS command injection in the log export handler of the root-privileged dji_blackbox daemon in DJI Mini 4 Pro, DJI Mini 5 Pro and DJI Mavic 4 Pro allows an unauthenticated attacker with physical access to the aircraft's USB port to run arbitrary commands as root over the DUML interface. The handler builds a shell command string from a caller-supplied filesystem path and passes it to /system/bin/sh unquoted. The checks it applies to that path test only that the path exists and do not neutralize shell metacharacters, so a path containing a metacharacter runs the attacker's own command.



The resulting shell runs as root in the dji_services SELinux domain, which continues to confine it, and dm-verity continues to protect the system and vendor partitions against modification. This finding on its own does not demonstrate code execution in the TEE, disclosure of secret keys, or a bypass of verified boot.



NOTE: DJI has classified the DJI Mini 4 Pro as end-of-life. This concerns the security-update status of that model and does not describe the availability of repair or other support services. The DJI Mini 5 Pro and DJI Mavic 4 Pro remain supported.

### CVE-2026-147651

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-09T07:22:37.120 |

Froxlor from 2.3.15 before 2.3.17 contains a missing authorization vulnerability that allows reseller admins to trigger panel updates because admin_autoupdate.php and admin_updates.php never check change_serversettings. Resellers can download and extract webupdate zip archives into the web root, or run updatesql database integrity steps that queue vhost rebuild tasks.

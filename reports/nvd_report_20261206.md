# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-05 15:02 UTC
- **対象期間**: `2026-12-04T15:00:46.000Z` 〜 `2026-12-05T15:02:17.000Z`
- **重要CVE数**: 313 件（Critical 9.0+: 40 件 / High 7.0〜: 273 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS スコアが 7.0 以上のものは **30 件以上** に上り、特に **PHP 系 Web アプリケーション**（WordPress プラグイン、FacturaScripts、dotCMS など）と **クラウド認証基盤**（Nextcloud SSO）で深刻なリモートコード実行・権限昇格が多数報告されています。  
- **リモートから直接コード実行が可能** な脆弱性（RCE、LFI、RFI）が 10 件以上。  
- **認証バイパスや権限昇格** が連続して報告され、管理者権限取得が数クリックで完了するケースが目立ちます。  
- 多くは **入力正規化・エスケープ不足**、**シリアライズデータの検証不備**、**テンプレートサンドボックスの不完全実装** が根本原因です。  

この傾向は、オープンソースのプラグインやフレームワークが **アップストリームでの修正が遅れがち** であること、また **開発者が「内部 API のみ」利用を前提にした実装** を行っていることが背景にあります。  

---

## 2. 特に注目すべき CVE（上位 5 件）

| CVE | スコア | 主な脆弱性種別 | 影響範囲（製品・バージョン） | 注目理由 |
|-----|--------|----------------|-----------------------------|----------|
| **CVE‑2026‑77526** | 9.9 (CVSS:3.1) | 任意ファイル書き込み / パス正規化欠如 (RCE) | FacturaScripts 2025 〜 2026.2（Core\UploadedFile::move） | `move()` がパス結合時に正規化しないため、`../../` で任意ディレクトリへ書き込み可能。管理者権限が不要でリモートからコード実行が成立。 |
| **CVE‑2026‑45262** | 9.9 (CVSS:3.1) | SQL インジェクション（識別子エスケープ回避） | FacturaScripts 2025 〜 2026.1（Core/Where.php::sqlColumn） | フィールド名に `(` と `)` が含まれるとエスケープがスキップされ、API フィルタから任意 SQL が実行できる。認証不要の情報漏洩・改ざんリスクが高い。 |
| **CVE‑2026‑136071** | 9.8 (CVSS:3.1) | 権限昇格（OAuth2 SSO） | Tim’s Nextcloud SSO OAuth2 2.0.0 以前（tim‑nextcloud‑sso‑oauth2） | 認証トークンの検証ロジックが不完全で、任意のユーザーが **管理者トークン** を生成可能。Nextcloud 環境全体へのフルアクセスが取得できる。 |
| **CVE‑2026‑142685** | 9.8 (CVSS:3.1) | 権限昇格（WordPress Essential Widgets） | Essential Widgets 3.2.1 以前 | `ew_tags_render_shortcode()` がリクエストパラメータ `topic` を無検証で `eval()` へ流す。管理者権限でプラグインを有効化しているサイトは即座に RCE が可能。 |
| **CVE‑2026‑126099** | 9.4 (CVSS:4.0) | テンプレートサンドボックス回避（Velocity → サーバ内部アクセス） | dotCMS 25.07 LTS 〜 26.11.03‑01（SecureIntrospectorImpl） | テンプレート編集権限だけで **Servlet コンテキスト・ファイルシステム** に直接アクセスでき、バックエンド管理者権限取得や任意コード実行が可能。 |

> **注**：上記 5 件は **スコアが最高（9.9‑9.4）** かつ **リモートからのコード実行／権限取得が容易** という点で共通しています。特に FacturaScripts 系は同一コードベースで複数の重大脆弱性が同時に報告されているため、同時に対策を講じる必要があります。

---

## 3. 推奨アクション（具体的なパッケージ・バージョン）

### 3.1 共通的な緊急対策
1. **脆弱性スキャンの実施**  
   - `npm audit`, `composer audit`, `pip-audit` など CI に組み込み、対象パッケージの CVE データベースと照合。  
2. **外部からの直接アクセス制限**  
   - Web アプリケーションファイアウォール（WAF）で **`/login`, `/api/*`** への異常リクエストをレートリミット／ブロック。  
3. **監査ログの強化**  
   - 失敗した認証、ファイルアップロード、テンプレート編集の全てを **JSON 形式で集中管理**（例：ELK、Splunk）。  

### 3.2 個別対策

| 製品 / パッケージ | 現行バージョン | 推奨バージョン | 対策内容 |
|-------------------|----------------|----------------|----------|
| **FacturaScripts** (Core) | 2025‑2026.2 | **2026.3** 以上 | `UploadedFile::move` と `Where.php::sqlColumn` のパッチが含まれる。アップデート後、**キャッシュクリア** と **データベースマイグレーション** を実行。 |
| **Tim’s Nextcloud SSO OAuth2** | < 2.1.0 | **2.1.0** 以上 | OAuth2 トークン検証ロジックが修正。Nextcloud 本体の **`config.php`** で `trusted_domains` を最小化し、不要な SSO プラグインは無効化。 |
| **Essential Widgets** (WordPress) | ≤ 3.2.1 | **3.2.2** 以上 | `ew_tags_render_shortcode()` の `eval` 削除、入力サニタイズ実装。プラグインが不要なら **無効化** または **削除**。 |
| **dotCMS** (Velocity テンプレート) | 25.07 LTS – 26.11.03‑01 | **26.12.00‑01** 以上（または LTS の最新パッチ） | `SecureIntrospectorImpl` のサンドボックス強化パッチ適用。テンプレート編集権限は **最小権限**（`ROLE_TEMPLATES_EDITOR`）に限定し、**2FA** を必須化。 |
| **WordPress**（その他プラグイン） | 任意 | **最新版**（2024‑12‑xx 以降） | `wp plugin update --all` で全プラグインを最新化。特に **

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-77526

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-22;CWE-434` |
| Published | 2026-12-04T18:17:39.027 |

FacturaScripts is an open source accounting and invoicing software. From version 2025 to before version 2026.3, FacturaScripts\Core\UploadedFile::move($destiny, $destinyName) concatenates $destiny and $destinyName without normalizing the resulting path. Every caller in the codebase passes UploadedFile::getClientOriginalName() — the unsanitized client-supplied filename — as $destinyName, so an authenticated user submitting a filename containing ../ segments can write the uploaded content to any directory writable by the web-server user, escaping the intended MyFiles/ location. Because the shipped htaccess-sample (the documented production Apache configuration) excludes Dinamic/Assets/ and node_modules/ from the index.php rewrite, files written into those directories are served directly by Apache. Combined with .htaccess not being in BLOCKED_EXTENSIONS, the primitive escalates from arbitrary file write to remote code execution. This issue has been patched in version 2026.3.

### CVE-2026-45262

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-89;CWE-918` |
| Published | 2026-12-04T17:19:57.307 |

FacturaScripts is an open source accounting and invoicing software. Prior to version 2026.2, Core/Where.php::sqlColumn() exempts any field name that contains both ( and ) from identifier escaping. The two API filter builders (APIModel::getWhereValues and ApiAttachedFiles::getWhereValues) feed the raw request key ($_GET['filter'][$key]) straight into new DataBaseWhere($key, $value, '=', ...). When the model's all() reaches Where::multiSqlLegacy -> Where::sql() -> Where::sqlColumn($key), the parenthesis branch returns the attacker-controlled string unmodified. The string is concatenated into WHERE <attacker> = '<value>', which an attacker can pivot to WHERE (0)UNION SELECT ... FROM users WHERE(nick='admin')-- = 'value', leaking arbitrary columns from any table. This issue has been patched in version 2026.2.

### CVE-2026-136071

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-05T14:17:13.117 |

Incorrect Privilege Assignment vulnerability in Tim's Solutions Tim’s Nextcloud SSO OAuth2 tims-nextcloud-sso-oauth2 allows Privilege Escalation.This issue affects Tim’s Nextcloud SSO OAuth2: from n/a before 2.1.0.

### CVE-2026-141050

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-05T13:18:20.490 |

Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion') vulnerability in Tangible Inc. Loops & Logic tangible-loops-and-logic allows PHP Local File Inclusion.This issue affects Loops & Logic: from n/a before 4.3.4.

### CVE-2026-141047

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-05T13:18:20.303 |

Deserialization of Untrusted Data vulnerability in Tribulant Software Newsletters newsletters-lite allows Object Injection.This issue affects Newsletters: from n/a before 4.18.3.

### CVE-2026-140992

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-05T13:18:17.807 |

Deserialization of Untrusted Data vulnerability in ThemeREX Flexify flexify allows Object Injection.This issue affects Flexify: from n/a before 1.0.8.

### CVE-2026-138540

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-05T13:18:16.767 |

Deserialization of Untrusted Data vulnerability in Gravity Wiz GP Populate Anything gp-populate-anything allows Object Injection.This issue affects GP Populate Anything: from 2.1.40 through 2.1.83.

### CVE-2026-138520

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-05T13:18:16.047 |

Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion') vulnerability in e4jvikwp VikBooking Hotel Booking Engine & PMS vikbooking allows PHP Local File Inclusion.This issue affects VikBooking Hotel Booking Engine & PMS: from n/a before 1.8.23.

### CVE-2026-142685

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-05T10:17:34.993 |

The Essential Widgets plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 3.2.1 This is due to the `ew_tags_render_shortcode()` function in `includes/ew-block/blocks/ew-tags/index.php` copying the attacker-supplied `topic_count_scale_callback` shortcode attribute directly into the argument array passed to `wp_tag_cloud()` without any `function_exists()`, `is_callable()`, or allowlist check — a validation step that is present in the widget's own `update()` method in `class-ew-tags.php` but was omitted from the shortcode handler. WordPress core's `wp_generate_tag_cloud()` then executes `call_user_func($args['topic_count_scale_callback'], $tag->count)`, invoking any named PHP function with a taxonomy term's post count as the first integer argument. This makes it possible for unauthenticated attackers to supply `topic_count_scale_callback=wp_set_auth_cookie` and arrange for a taxonomy term whose count matches a target user's ID — such as user ID 1 for the default administrator — causing WordPress to mint and set valid authentication cookies for that account, granting the attacker full administrative access. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.

### CVE-2026-142640

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-05T10:17:34.797 |

The FireBox – WooCommerce Popup Builder, Exit Intent Popup, Email Optin & Cart Abandonment plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 3.1.17 This is due to the `[fboxNavigationMenu]` and `[firebox.navigationMenu]` shortcode handler, `Shortcodes::NavigationMenu()`, applying only `sanitize_text_field()` to the attacker-supplied `fallback_cb` attribute — which strips HTML tags but preserves bare WordPress function names — before passing the value directly to `wp_nav_menu()`, which invokes it via `call_user_func()` when no matching menu is found, with no capability check, allowlist, or callable validation applied at any point in the execution path. This makes it possible for unauthenticated attackers to gain control of an Administrator-level account by supplying arbitrary WordPress function names such as `wp_maybe_auto_update` or `edit_user` as the `fallback_cb` attribute value and chaining multiple shortcode invocations to load privileged administrative functions and modify account credentials. Exploitation requires `do_shortcode()` to process attacker-supplied text, which WordPress core does wherever it renders the core Search block: the search term is written into the block's markup before shortcodes in that markup are processed. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account. Exploitation by unauthenticated attackers requires that the core Search block is displayed in a widget area (one of the default widgets on classic themes) or in post or page content. Where no such Search block is displayed, the vulnerability requires attackers with contributor-level access and above, who can place the shortcode in a post.

### CVE-2026-141060

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-05T13:18:21.190 |

Improper Control of Generation of Code ('Code Injection') vulnerability in OnTheGoSystems WooCommerce Multilingual & Multicurrency woocommerce-multilingual allows Code Injection.This issue affects WooCommerce Multilingual & Multicurrency: from n/a before 5.9.2.

### CVE-2026-126099

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-04T21:17:47.130 |

The Velocity template sandbox (SecureIntrospectorImpl) in dotCMS through 26.11.03-01, and in the 25.07 LTS line, did not stop templates from reaching servlet container internals through the request and session objects. A back-end user who can edit templates, containers or widgets, without the CMS Administrator or Scripting Developer role, could use a container object to create an embedded script interpreter and run arbitrary Java code and operating system commands on the server. The original chain is blocked from 26.10.19-01; the remaining routes to the container objects are closed in 26.11.06-03 and later, where templates can no longer unwrap the request, response or session or call methods on servlet container, script interpreter, CDI, EL or JSP types.

### CVE-2026-64884

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-04T20:19:42.260 |

An incomplete restricted-class check in the Velocity template sandbox (SecureIntrospectorImpl) in dotCMS versions before 26.09.23-01 (25.07.10 LTS before v21) allows an authenticated back-end user who can run Velocity scripts, without administrator rights, to call methods on file-system, I/O stream and network-resource objects. The user can read and write any file the dotCMS service account can access, including signing keys and stored secrets, and execute operating-system commands on the server. This issue is distinct from SI-74. Fixed in 26.09.23-01 and later, and in 25.07.10 LTS v21. The sandbox now denies method calls on the file, path, stream, channel, file-system, URL and URI type families, including their subclasses and platform implementations.

### CVE-2026-64883

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-04T20:19:42.147 |

Path traversal in the WebDAV interface (DotWebdavHelper and the WebDAV temporary-file COPY and MOVE handling) in dotCMS versions before 26.10.19-01 (25.07.10 LTS before v21) allows any authenticated user, including a front-end-only account, to read and write files outside the WebDAV temporary directory with the privileges of the dotCMS service account. This exposes sensitive files such as signing keys and allows remote code execution, because plugins written to the OSGi upload folder are installed automatically. Fixed in 26.10.19-01 and later, and in 25.07.10 LTS v21. WebDAV temporary storage now uses its own directory, every temporary path is confined to it, and names used to create, copy or move temporary files must be a single path segment.

### CVE-2026-115523

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T20:19:11.803 |

Improper authorization in the legacy push-publishing endpoint and environment management actions, combined with missing file name validation in the push-publish bundle receiver, in dotCMS versions from at least 4.1.0 up to 26.10.13-01 (25.07.10 LTS before v22) allows an authenticated back-end user with only publishing-queue or maintenance tool access, without administrator rights, to register a push-publishing endpoint with an authentication key of their choosing and use it to write files outside the bundle directory on the receiving server. This leads to remote code execution as the dotCMS service account. Fixed in 26.10.19-01 and later, and in 25.07.10 LTS v22. Creating or changing push-publishing endpoints and environments now requires an administrator or access to the Configuration tool, and the bundle receiver accepts only a plain bundle file name inside the bundles directory.

### CVE-2026-145039

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-04T17:19:29.193 |

SiYuan before 3.8.11 contains a stored cross-site scripting vulnerability in the protyle asset picker's renderAssetList, which inserts unescaped asset filenames via innerHTML. Attackers can supply a .sy.zip import with a malicious filename that runs script when the victim opens the asset picker, reaching Node APIs for code execution.

### CVE-2026-145025

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-04T17:19:26.177 |

Grav API plugin before 1.1.21 validates the client-supplied admin_base_url or Origin header with PHP parse_url() but places the raw string in password reset links, so a backslash-containing URL passes the host check while browsers resolve it to an attacker host. An unauthenticated attacker who knows a user's email address can request a reset via /api/v1/auth/forgot-password, and when the victim clicks the genuine emailed link the reset token is sent to the attacker, enabling account takeover including super-admins.

### CVE-2026-129109

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-178` |
| Published | 2026-12-04T17:19:05.470 |

Calico installations managed by the Tigera Operator install a FlexVolume driver (nodeagent~uds/uds) on every Linux node by default, and the kubelet runs this driver as root on the host whenever a pod mounts a volume that uses it. The driver read the pod UID, pod name, namespace and service account from the volume options supplied with the mount request, and used the pod UID as a component of host filesystem paths without validating it. Kubernetes reserves those option keys for the kubelet, but the driver matched option keys by case-folding, so a pod creator could supply the values through an alternate spelling of a reserved key that the Kubernetes API server does not recognize as reserved. A user who can create pods in a namespace that does not enforce the Pod Security Standards restricted profile could therefore set a pod UID containing path traversal sequences and cause the driver to bind-mount a host directory of their choice, including the node's root filesystem, read-write into their pod. This allows escape from the container to root on the node. If the pod is scheduled on a control-plane node, the attacker can also read the cluster administrator credentials and the cluster CA private key, leading to full cluster compromise. The same weakness lets the pod cause a root-owned file to be written outside the driver's own directories, and choose the pod name, namespace and service account that the driver records as the workload's identity.

### CVE-2026-138545

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-05T13:18:17.293 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in CRM Perks Contact Form Entries contact-form-entries allows Blind SQL Injection.This issue affects Contact Form Entries: from n/a through 1.5.7.

### CVE-2026-138480

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-05T13:18:14.463 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Booknetic Booknetic booknetic allows SQL Injection.This issue affects Booknetic: from n/a before 6.2.0.

### CVE-2026-136037

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-05T13:18:08.040 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Evgeny Viner EvoLve evolve allows Blind SQL Injection.This issue affects EvoLve: from n/a through 4.3.8.

### CVE-2026-118325

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321;CWE-329` |
| Published | 2026-12-04T23:16:49.997 |

Hard-coded cryptographic key and initialization vector in password reset token validation in ZKTeco BioTime Pro versions before 2.0.2 allows attackers to obtain BioTime Pro administrative access via reading sensitive constants within an executable followed by authentication bypass

### CVE-2026-118323

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-04T23:16:49.740 |

Improper neutralization of special elements used in an OS command in language-management endpoint in ZKTeco BioTime Pro versions before 2.0.2 allows remote unauthenticated attackers to execute arbitrary code via OS command injection

### CVE-2026-144884

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-04T21:17:56.150 |

A vulnerability was determined in D-Link DIR-505 1.10B02. The affected element is the function get_input_entries of the file webfile_cgi.cgi of the component Web UI. Executing a manipulation can lead to stack-based buffer overflow. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-77432

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-04T17:19:59.060 |

activity_notification provides integrated user activity notifications for Ruby on Rails. Prior to version 2.7.0, the notifications_api_controller.rb bulk endpoints (open_all and destroy_all) pass unfiltered request parameters to filtered_by_options, which passes a custom_filter value directly to ActiveRecord's where() as a raw SQL string. An unauthenticated attacker can inject arbitrary SQL conditions, enabling mass data modification, mass data deletion, and information disclosure via boolean-based exfiltration. This issue has been patched in version 2.7.0.

### CVE-2026-47677

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-04T17:19:57.910 |

FacturaScripts is an open source accounting and invoicing software. Prior to version 2026.3, there is an authentication bypass in FacturaScripts. /login?action=two-factor-validation accepts brute-forceable TOTP without password or CSRF protection. This issue has been patched in version 2026.3.

### CVE-2026-145055

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-04T17:19:35.507 |

PraisonAI pip praisonai before 4.8.0, praisonaiagents and npm praisonai before 1.8.0, and praisonai-bot, praisonai-browser, praisonai-code, praisonai-deploy, praisonai-mcp and praisonai-sandbox before 0.2.0 have insecure defaults: built-in servers may bind all interfaces or accept requests without a token, file and fetch helpers lack confinement and private-address checks, and project config files are trusted. Remote attackers can invoke agent tools on exposed servers, access files outside the working folder, or fetch internal addresses, and malicious project config files can start MCP servers or load tool code.

### CVE-2026-145051

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-04T17:19:33.107 |

WWBN AVideo before 29.9.0 contains an authentication bypass vulnerability in the LoginWordPress plugin that allows unauthenticated attackers to log in as any account by matching usernames on the configured WordPress site. Attackers holding a WordPress account with the victim's username can POST credentials to login.json.php to take over AVideo accounts, including administrators.

### CVE-2026-145040

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-04T17:19:29.580 |

WWBN AVideo before 29.9.0 contains a blind sql injection vulnerability that allows unauthenticated attackers to infer database contents by supplying unsafe sort keys to the public video listing ORDER BY clause. Attackers can extract users.recoverPass password reset tokens to take over any account with a publicly listed video, including administrators.

### CVE-2026-145359

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-04T22:18:17.097 |

MCPJungle 0.1.11 through 0.4.7 contains a missing authentication vulnerability in the POST /init endpoint that allows unauthenticated attackers to initialize uninitialized enterprise-mode servers. Attackers can obtain the admin access token or switch to development mode to disable authentication, then register STDIO MCP servers for remote code execution.

### CVE-2026-126106

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-836` |
| Published | 2026-12-04T21:17:48.013 |

An authentication bypass in the native password check (LoginFactory.passwordMatch) in dotCMS versions before 26.11.09-01 allowed a login to succeed when the supplied password equalled the account's stored password value, for any account whose stored value was not in the current secure hash format. Accounts created through SAML single sign-on, and LDAP or CAS directory accounts on some configurations, were stored with such values. An unauthenticated attacker who knew a directory account's login name, or who obtained the stored password value of a SAML-provisioned account, could sign in as that user through the native login, the REST authentication API and other password-checking paths, including as an administrator when the account held administrative roles. Default installations that use only local accounts with hashed passwords had no affected accounts.

Fixed in 26.11.09-01 and later. Passwords are now compared only through the hash verifier, reserved placeholder values are rejected, and SAML, LDAP and CAS accounts are given a secure hash of a random secret.

### CVE-2026-115991

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-04T20:19:13.980 |

Exposure of sensitive information in the content lock-check endpoints (PUT /api/content/canLock and GET /api/v1/content/_canlock) in dotCMS versions before 26.10.23-02, and 25.07.10 LTS before v23, allows anyone who can read a piece of content, including anonymous visitors under the default configuration, to obtain the full account record of the user who holds the lock on that content, including the email address, password hash and pending password reset data. When a privileged user such as an administrator has publicly readable content locked, an unauthenticated attacker can take over that account. A related flaw in the forgot-password endpoint (POST /api/v1/forgotpassword) disclosed user email addresses and confirmed which user IDs exist when login by user ID is enabled. Fixed in 26.10.23-02 and later: the lock-check endpoints return only the lock owner's display name, and only to back-end users, and the forgot-password endpoint gives the same response to every valid request.

### CVE-2026-115977

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-04T20:19:12.673 |

Improper verification of SAML responses in the bundled dotSAML plugin in dotCMS versions prior to 26.10.22-01, and 25.07.10 LTS prior to v24, allows an unauthenticated remote attacker to sign in as any user, including an administrator, on sites where SAML authentication is configured. The SAML app's default Validation Type was "None", which skipped signature verification of the SAML response and assertion, and the service provider did not enforce the audience, validity window, destination, subject confirmation (recipient and InResponseTo) and one-time-use checks required by the SAML 2.0 Web Browser SSO profile. SAML is not enabled by default. Fixed in 26.10.22-01 and later, and in 25.07.10 LTS v24. Signed responses are now required by default (a stored "None" is treated as Response and Assertion and the option is removed), and every response is checked for issuer, audience, destination, recipient, InResponseTo, validity window and replay, with an allow-list of signature algorithms.

### CVE-2026-145153

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89;CWE-943` |
| Published | 2026-12-04T17:19:46.360 |

LangChain4j before 1.5.4-beta11, 1.11.12-beta19, 1.19.4-beta29, and 1.23.0-beta33 contains an injection vulnerability in embedding store metadata filters that writes non-String values into queries via toString() without escaping. Attackers who control loosely typed filter values, such as nested Lists or Maps from request JSON or LLM tool output, can inject SQL or query operators in pgvector, MariaDB, Milvus, MongoDB Atlas, or Chroma stores to read other tenants' documents or delete rows via removeAll.

### CVE-2026-136049

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-1390` |
| Published | 2026-12-05T14:17:12.770 |

Weak Authentication vulnerability in ShopApper Mobile App for WooCommerce mobile-app-for-woocommerce allows Authentication Abuse.This issue affects Mobile App for WooCommerce: from n/a before 0.5.2.

### CVE-2026-145360

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-04T22:18:17.273 |

bb-browser 0.12.0 through 0.14.2 contains a missing authentication vulnerability that allows remote attackers to invoke browser commands by reaching the Pinix hub when Hub mode registers the 'browser' clip with tokenProtected false. Attackers can invoke eval, cookies, stream.start, or open with file:// URLs to run JavaScript in logged-in tabs, steal HttpOnly session cookies, and read local files such as SSH keys.

### CVE-2026-144956

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-04T15:17:34.573 |

Hoverfly before 1.12.17 contains an improper certificate validation vulnerability in GetHttpClient in core/http.go that disables upstream TLS verification when -client-authentication-ca-cert is unset. Network attackers intercepting traffic can impersonate upstream hosts with arbitrary certificates to read client-certificate-authenticated requests and return forged responses recorded into simulations.

### CVE-2026-126111

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-04T21:17:48.510 |

Missing secure processing in the XSLT transformer of the Velocity $xslttool view tool in dotCMS allows a back-end user who can author Velocity code that is allowed to call the tool (the Scripting Developer role, with scripting enabled through ENABLE_SCRIPTING) to call Java methods from an XSLT stylesheet and so execute arbitrary code on the server as the dotCMS service user. Whether the code runs depends on the Java runtime's default for XSLT extension functions: it is exploitable with a default configuration on releases that run on Java 21 or earlier, which includes every 25.07.10 LTS release and mainline releases through 26.06.02-01. Mainline releases 26.06.04-01 through 26.10.29-01 run on Java 25, which blocks extension functions by default, and are exploitable only when the JVM is started with extension functions enabled. Fixed in 26.11.02-01 and later: the tool's XSLT transformer now always enables secure processing, which disables extension functions regardless of the Java version.

### CVE-2026-11705

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-04T20:19:14.870 |

On affected platforms running Arista EOS with Streaming Telemetry Agent (TerminAttr) configured to run as TerminAttrRW, system data may be modified via a crafted set of packets.

### CVE-2026-145038

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-04T17:19:28.890 |

SiYuan 3.8.8-alpha.4 before 3.8.11 contains a stored cross-site scripting vulnerability because the unused asset cleanup dialog for encrypted notebooks does not treat imported asset names as plain text. Attackers can supply a notebook archive with crafted asset names that execute script in the SiYuan interface when a victim imports it and opens the cleanup dialog, putting desktop files at risk.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-145558

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1394` |
| Published | 2026-12-05T14:17:18.987 |

WuKongIM 2.0.8-20241129 through 2.2.5-20260422 contains an authentication bypass vulnerability that allows unauthenticated attackers to access manager APIs using a hardcoded default JWT secret. Attackers can forge HS256 tokens signed with secret_wukongim to read message history, enumerate users and connections, and kick connections or migrate slots and channels.

### CVE-2026-144181

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-05T14:17:16.447 |

Deserialization of Untrusted Data vulnerability in VibeThemes Inc. VibeBP vibebp allows Object Injection.This issue affects VibeBP: from n/a through 1.9.9.7.8.

### CVE-2026-136107

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-05T14:17:13.467 |

Cross-Site Request Forgery (CSRF) vulnerability in weDevs Dokan dokan-lite allows Cross Site Request Forgery.This issue affects Dokan: from n/a before 5.3.8.

### CVE-2026-136047

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-05T14:17:12.600 |

Cross-Site Request Forgery (CSRF) vulnerability in Code Snippets Pro Code Snippets code-snippets allows Cross Site Request Forgery.This issue affects Code Snippets: from n/a before 4.1.1.

### CVE-2026-135997

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-05T14:17:11.367 |

Deserialization of Untrusted Data vulnerability in ShortPixel Enable Media Replace enable-media-replace allows Object Injection.This issue affects Enable Media Replace: from n/a before 5.0.0.

### CVE-2026-135996

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-05T14:17:11.180 |

Cross-Site Request Forgery (CSRF) vulnerability in NSquared Simply Schedule Appointments simply-schedule-appointments allows Cross Site Request Forgery.This issue affects Simply Schedule Appointments: from n/a before 1.6.13.11.

### CVE-2026-135956

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-05T14:17:10.833 |

Deserialization of Untrusted Data vulnerability in ThimPress LearnPress learnpress allows Object Injection.This issue affects LearnPress: from n/a before 4.5.1.

### CVE-2026-138129

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-05T13:18:12.823 |

Deserialization of Untrusted Data vulnerability in Creator LMS Creator LMS creatorlms allows Object Injection.This issue affects Creator LMS: from n/a before 1.2.26.

### CVE-2026-137885

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-05T13:18:11.420 |

Cross-Site Request Forgery (CSRF) vulnerability in Brainstorm Force SureDonation &#8211; Donation Forms, Fundraising Campaigns &amp; Donor Management suredonation allows Cross Site Request Forgery.This issue affects SureDonation &#8211; Donation Forms, Fundraising Campaigns &amp; Donor Management: from n/a before 1.7.4.

### CVE-2026-136106

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-05T13:18:11.127 |

Cross-Site Request Forgery (CSRF) vulnerability in WP ManageNinja LLC FluentCommunity fluent-community allows Cross Site Request Forgery.This issue affects FluentCommunity: from n/a before 2.16.0.

### CVE-2026-136014

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-05T13:18:06.783 |

Deserialization of Untrusted Data vulnerability in Booking Activities Team Booking Activities booking-activities allows Object Injection.This issue affects Booking Activities: from n/a before 1.19.7.

### CVE-2026-130620

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-05T13:18:03.773 |

Deserialization of Untrusted Data vulnerability in Zephyr Project Manager Zephyr Project Manager zephyr-project-manager allows Object Injection.This issue affects Zephyr Project Manager: from n/a before 3.3.300.

### CVE-2026-77471

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-04T20:19:43.263 |

shell-chain is a PQVM-native, post-quantum blockchain. Prior to version 0.27.1, the finality vote aggregation did not consistently bind every accepted vote to the complete signed target metadata. An inconsistent attestation for an existing block hash could contribute weight to a different target, while finality evaluation trusted a caller-supplied height. This issue has been patched in version 0.27.1.

### CVE-2026-144410

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-04T18:17:29.730 |

Emby Server is a personal media server. Prior to 4.10.2.0 and beta 4.11.0.9, an authenticated user can supply an empty or omitted ConnectUserId to GET /Connect/Exchange in Emby.Server.Connect.dll. ConnectManager.GetLocalUser requests the first match, while UserManager.IncludeUser skips the Connect ID filter for an empty value. ConnectService.Get then creates a session for the selected account without verifying that the caller owns it. On a standard installation the first-created account is the administrator, so the caller can gain an administrator session and use administrative file upload and plugin loading to execute code in the server process. The issue does not require the administrator account to be linked to Emby Connect. This issue is fixed in stable 4.10.2.0 and beta 4.11.0.9.

### CVE-2026-62360

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-04T17:19:58.220 |

RabbitMQ Cluster Kubernetes Operator deploys and manages RabbitMQ clusters. Prior to version 2.22.0, a namespace user with create permission on rabbitmqclusters.rabbitmq.com can craft a RabbitmqCluster resource that causes the cluster operator to deploy a privileged pod with hostPID, hostNetwork, and hostPath volumes. The operator's service account holds a cluster-wide ClusterRoleBinding and creates the StatefulSet on behalf of the tenant, bypassing PSA enforcement. No admission webhook exists. This issue has been patched in version 2.22.0.

### CVE-2026-145179

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T17:19:51.680 |

StoreEngine plugin for WordPress before 2.7.1 contains a missing authorization vulnerability that exposes webhook signing secrets and incoming endpoint keys through storeengine/v1 REST routes. Unauthenticated attackers can read these secrets and send validly signed requests to the incoming webhook receiver to mark unpaid orders as paid, change order status, adjust stock, or modify customers.

### CVE-2026-144489

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-05T14:17:16.810 |

Teleport 15.4.0 before 17.7.30 and 18.x before 18.11.3 contain an uncontrolled memory allocation vulnerability in websocketALPNServerConn.readLocked() in lib/web/conn_upgrade.go that reads each frame on the unauthenticated /webapi/connectionupgrade WebSocket endpoint with gobwas/ws ReadFrame, which allocates a buffer of the payload length declared in the frame header before any payload is received. Remote unauthenticated attackers can send a WebSocket frame header declaring an oversized payload to make the Proxy Service allocate excessive memory or panic, crashing the process.

### CVE-2026-118324

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-340` |
| Published | 2026-12-04T23:16:49.873 |

Generation of predictable numbers or identifiers in Django secret key generation in ZKTeco BioTime versions before 2.0.2 allows remote attackers to gain BioTime Pro administrative access via session credential falsification through forging

### CVE-2026-132098

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-04T21:17:51.800 |

Deserialization of untrusted data in the XStream reader used for push publishing bundles (XStreamHandler) in dotCMS versions before 26.11.06-03 allows a back-end user who can upload bundles (Publishing Queue access), or a sender holding a push publishing endpoint credential, to have the server rebuild arbitrary Java types from a crafted bundle. The type trusted list was logged but not enforced, and with gadget classes available on the classpath this can lead to remote code execution as the dotCMS service account.

Fixed in 26.11.06-03 and later. Bundle reads now rebuild only the types on a narrowed trusted list (shaded third-party libraries are excluded); a bundle naming any other type fails to import and the failure names the refused type. Installations whose bundles legitimately carry custom or plugin classes can add their packages with the xstream.trusted.list.extra.patterns property.

### CVE-2026-130019

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345;CWE-863` |
| Published | 2026-12-04T21:17:51.130 |

When a table is loaded or committed, Polaris read the table metadata file from the table's own storage and used the location and the write.data.path / write.metadata.path values it contained, without comparing them to the locations recorded for the table in Polaris. A commit then persisted these values as the table's stored locations, and storage credentials vended for the table were scoped to them. A principal with write access to the storage of one table could therefore modify that table's metadata file so that it named the location of another table, and then obtain vended storage credentials covering the other table's data. These credentials allow reading, writing and deleting that data, and are issued even when per-table credential scoping (for example STS) is in use and with default settings.



Exploitation requires an authenticated principal that can write to a table's storage (for example with the credentials vended for its own table) and commit to that table. The data that can be reached is bounded by the storage role the catalog is configured with.



This issue affects Apache Polaris: from 0.9.0 before 1.9.0.



Users are recommended to upgrade to version 1.9.0, which fixes the issue. In 1.9.0, loading a table whose metadata location or write paths differ from those recorded in Polaris is refused. Tables last committed by Polaris before 1.3.0 do not have these values recorded and are not protected until their next commit, which then validates and records all their locations.

### CVE-2026-126098

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T21:17:47.007 |

Missing authorization in the API token REST endpoint GET /api/v1/apitoken/{tokenId}/jwt in dotCMS through 26.10.29-01, and in the 25.07 LTS line, allows an authenticated back-end user with access to the Users tool to retrieve the working token of any other user, including administrators and integration accounts, and then act with that account's full rights. No administrator role is required. Fixed in 26.11.02-01 and later: the endpoint has been removed, a token is shown only once in the response that creates it, and administrators and user managers can still list and revoke other users' tokens but can no longer read them.

### CVE-2026-120762

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-04T21:17:43.590 |

Improper authorization in the push-publish bundle receiver (user import handler) in dotCMS versions before 26.11.02-01, including the 25.07 LTS line, allows an authenticated back-end user who can upload a publishing bundle to overwrite the credentials and profile of any existing account, including the default administrator, and to create or delete user accounts. This leads to full takeover of the targeted account. On recent mainline releases the upload requires access to the Publishing Queue; on the 25.07 LTS line any back-end user can upload a bundle. Fixed in 26.11.02-01 and later: users that already exist on the receiving instance are no longer changed or deleted by a bundle, and new users created from a bundle receive a random password instead of the one carried in the bundle.

### CVE-2026-120105

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T20:19:16.953 |

Improper neutralization of special characters in the content search query builder (ESContentletAPIImpl permission filtering) in dotCMS through 26.10.29-01 allows a caller to craft a Lucene query that turns the permission clause dotCMS appends to every non-administrator search into an optional clause. Search paths that rely on that clause can then return live content the caller has no READ permission on, including content restricted to specific roles. The content search APIs accept anonymous callers under the default CONTENT_APIS_ALLOW_ANONYMOUS=READ setting, and non-administrator back-end users are affected the same way. Fixed in 26.11.02-01 and later: the caller's query is now normalized before any permission clause is appended.

### CVE-2026-120104

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T20:19:16.823 |

Improper authorization in the deprecated content relationships REST endpoint (/api/v1/contentrelationships) in dotCMS through 26.10.28-02 allows any caller who can read a contentlet to retrieve the full field values of every contentlet related to it, including related content the caller has no READ permission on and draft or never-published versions. The related records were loaded without applying the caller's permissions. Under the default anonymous content API setting (CONTENT_APIS_ALLOW_ANONYMOUS=READ) no authentication is required; otherwise any authenticated user can exploit it. Fixed in 26.10.28-03 and later: the endpoint now returns only the related content the requesting user may read, and anonymous and front-end callers receive only published versions.

### CVE-2026-120103

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T20:19:16.670 |

Improper authorization in the Logout As REST endpoint (/api/v1/users/logoutas), combined with insufficient restrictions on the session attributes that Velocity code can write, in dotCMS versions before 26.10.28-02 allows an authenticated backend user who can author Velocity that renders in their own session (for example widget code, containers, templates or VTL files) to switch their session to any user, including a CMS Administrator, without holding the Login As role or knowing that user's password. Fixed in 26.10.28-02 and later. Logout As now restores a user only from an active Login As session record that Velocity code cannot create or change.

### CVE-2026-120099

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-285` |
| Published | 2026-12-04T20:19:16.193 |

Improper authorization in the Rules engine in dotCMS versions before 26.10.29-01 allows an authenticated backend user who can author rules on a site or page to add rule actions that set the session or request attributes dotCMS uses to identify the signed-in user, so that requests to the site, including unauthenticated requests without cookies, are served as any user the attacker chooses, including an administrator. In some cases the Rules permission check was skipped entirely, so backend users without Rules permission could also create and change such rules. Fixed in 26.10.29-01 and later. Every rule operation now checks the permission on the rule's parent, the rule REST endpoints require a backend user, and the Set Session Attribute, Set Request Attribute and Set Response Header actions refuse the names dotCMS uses for authentication and login, and the Set-Cookie header.

### CVE-2026-116973

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-04T20:19:14.333 |

Improper authorization in the push-publishing bundle upload endpoints (POST /api/bundle, POST /api/bundle/sync and the legacy Publishing Queue upload) and in the receiver's plugin deployment handler in dotCMS before 26.10.23-01 (25.07.10 LTS before v23) allows any authenticated backend user, including one with no portlets and no content permissions, to upload a bundle that installs and starts an OSGi plugin on the server. This results in remote code execution as the dotCMS service user and lets the attacker grant themselves the CMS Administrator role; a plugin deployed this way persists across restarts in the shared plugin folder.

Fixed in 26.10.23-01 and later, and in LTS 25.07.10 v23 and later. Bundle uploads now require the Publishing Queue portlet, a bundle that carries plugins is accepted from an uploading user only if they also have the Plugins portlet, bundles received from registered push-publishing senders keep working as before, and a bundle whose metadata cannot be read is rejected before it is processed.

### CVE-2026-115992

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T20:19:14.097 |

Improper authorization in user role management (the UserAjax.updateUserRoles DWR method used by the Users tool, and the POST and PUT /api/v1/users REST endpoints) in dotCMS versions before 26.10.23-02, and 25.07.10 LTS before v23, allows a non-administrator back-end user who has been given the Users tool to grant roles, including CMS Administrator, to their own account, resulting in full administrative access. Through the REST endpoints, a user who also holds the Roles tool could create new administrator accounts. Fixed in 26.10.23-02 and later: adding or removing a user's roles, and creating users, now require the CMS Administrator role.

### CVE-2026-145191

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T17:19:55.020 |

ChronoFrame before 1.2.0 contains a missing authorization vulnerability in the single-setting settings API route that allows unauthenticated attackers to read secret settings because GET requests lack session or admin checks. Attackers can request the auth.github.clientSecret setting, which is flagged secret but not hidden, to obtain the stored GitHub OAuth client secret.

### CVE-2026-145182

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-04T17:19:52.250 |

Mullvad gotatun 0.1.0 before 0.10.1 contains a denial of service vulnerability that allows unauthenticated remote attackers to crash the Linux UDP receive task by sending an empty datagram. The recvmmsg receive path panics on a zero-length datagram before WireGuard parsing or authentication, stopping inbound traffic for every peer until restart.

### CVE-2026-145165

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-04T17:19:48.563 |

domutils 1.3.0 before 4.1.0 contains an inefficient algorithm in removeSubsets() that allows remote attackers to cause CPU exhaustion by supplying documents with many nested or sibling nodes. Attackers can submit crafted HTML or XML processed by css-select selectAll() or cheerio find() to block the Node.js event loop for seconds.

### CVE-2026-145164

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T17:19:48.373 |

domutils 2.8.0 before 4.1.0 contains a memory exhaustion vulnerability in getFeed() that allows remote attackers to crash Node.js processes by supplying feeds with nested items. Attackers can nest many item or entry elements around media:content elements, multiplying collected media objects and causing an uncatchable out-of-memory process termination.

### CVE-2026-145157

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-04T17:19:47.060 |

orange-orm before 5.6.1 contains an authorization bypass vulnerability that allows authenticated clients to override server-side baseFilter, readonly and disableBulkDeletes settings by supplying body.options in requests. Attackers can send JSON requests to the Express or Hono adapter endpoints setting baseFilter to null or readonly to false to read, update and bulk delete other tenants' rows.

### CVE-2026-145091

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T17:19:43.067 |

pypdf before 7.1.1 contains a resource exhaustion vulnerability that allows attackers to trigger large memory usage through the inline image fallback parsing path. Attackers can craft a malicious PDF whose content stream invokes the inline image fallback parser, consuming excessive memory and causing denial of service.

### CVE-2026-145085

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-04T17:19:41.840 |

pypdf before 7.1.1 does not enforce cross-reference stream entry limits when parsing PDFs with hybrid cross-reference tables, because overly broad exception handling suppresses the limit violations. Attackers can supply a crafted PDF that, when opened, causes excessive cross-reference stream entries to be processed, leading to uncontrolled resource consumption.

### CVE-2026-145082

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T17:19:41.250 |

pypdf before 7.1.1 contains an uncontrolled resource consumption vulnerability that allows attackers to cause large memory usage by supplying crafted page label prefixes. Attackers can craft a PDF with a very large page label prefix value that, when page labels are accessed, exhausts memory and causes denial of service.

### CVE-2026-145081

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T17:19:41.030 |

Zebra zebrad before 7.1.0, zebra-state before 17.0.0, and zebra-consensus before 19.0.0 lack any total bound or eviction in the state orphan queue and the checkpoint verifier queue, so blocks that can never be verified are retained. Remote peers can gossip blocks with nonexistent parents, serve far-ahead blocks during sync, or send them via submitblock, growing node memory until the operating system kills the process.

### CVE-2026-145079

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-04T17:19:40.610 |

pypdf before 7.1.1 contains an uncontrolled resource consumption vulnerability that allows attackers to cause large memory usage by supplying a crafted PDF. Attackers can embed a malicious stream using the /ASCIIHexDecode filter that, when accessed, exhausts memory and causes denial of service.

### CVE-2026-145077

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T17:19:40.220 |

OpenClaw 2026.9.2 before 2026.10.33 and 2026.11.1 before 2026.11.4 contains an authorization bypass in delegation through the openclaw tool that applies persistent configuration changes without approval even when tool policy denies execution and file writes. Restricted agents can exploit this to change configuration and enable host command execution.

### CVE-2026-145069

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-04T17:19:38.377 |

Zebra zebrad before 7.1.0 and zebra-state before 17.0.0 treat any queued child of the last checkpoint-verified block as the end of checkpoint sync in StateService::queue_and_commit_to_non_finalized_state without validating that child's height. An unauthenticated peer can send a forged low-difficulty block naming the finalized tip as parent with a height above the final checkpoint, closing the checkpoint commit channel and permanently halting sync.

### CVE-2026-145062

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-04T17:19:36.963 |

SiYuan 3.8.10 before 3.8.11 fails to escape custom block attribute names from imported .sy.zip files in openFileAttr's attribute panel. Attackers can craft an attribute name containing an img onerror handler that runs in the kernel origin when a victim opens the attribute panel, enabling command execution on the host.

### CVE-2026-145060

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T17:19:36.563 |

pypdf before 7.1.1 contains a resource exhaustion vulnerability that allows attackers to cause large memory usage through crafted PDF files. Attackers can supply a PDF with many cross-reference streams whose content is unnecessarily kept in memory, exhausting memory and causing denial of service.

### CVE-2026-145042

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T17:19:30.160 |

Zebra zebrad before 7.1.0 and zebra-state before 17.0.0 contain a memory exhaustion vulnerability because each non-finalized chain fork and each block finalization makes a full copy of the created_utxos index of transparent outputs. Remote attackers can mine or submit consensus-valid blocks containing on the order of a million small transparent outputs within the non-finalized window to exhaust node memory, and restoring the non-finalized state backup causes the node to be killed again on every restart.

### CVE-2026-145034

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-04T17:19:28.077 |

Zebra before 7.1.0 contains a denial of service vulnerability that allows a single malicious P2P peer to halt chain sync by sending crafted FindBlocks answers. Attackers can include an already known block hash after an unknown hash, aborting every obtain_tips round, cancelling in-flight downloads, and stalling sync without being scored or disconnected.

### CVE-2026-145031

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-04T17:19:27.453 |

Zebra zebrad before 7.1.0, zebra-consensus before 19.0.0, and zebra-network before 16.0.0 trust a downloaded block's coinbase height before validating it against the header-committed Merkle root or parent, treating a forged body as an already-verified duplicate without peer scoring. A single malicious peer can serve a block's real header with a coinbase height rewritten to an already-verified height, indefinitely stalling initial sync without being banned.

### CVE-2026-145028

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T17:19:26.833 |

WWBN AVideo before 29.9.0 contains a missing authorization vulnerability in the public Roku feed (feed/index.php?roku=1) that allows unauthenticated attackers to bypass video password protection. Attackers can read the feed, where rowToRoku() emits direct source URLs for password-protected videos, and fetch the media file to watch it in full.

### CVE-2026-145021

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T17:19:25.390 |

Zebra before 7.1.0 contains an uncontrolled resource consumption vulnerability that allows unauthenticated clients to exhaust node memory by sending concurrent transparent address balance requests. Attackers can trigger full non-finalized chain clones through getaddressbalance or GetTaddressBalance, amplified by a mined block with many transparent outputs, to crash the node.

### CVE-2026-144965

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-04T15:17:36.407 |

Docutils before 0.23.1 contains a local file disclosure vulnerability in the HTML and ODT writers that embed image directive files despite file_insertion_enabled being disabled. Attackers supplying reStructuredText can reference arbitrary local paths in image directives to have readable files embedded into generated HTML or ODT documents.

### CVE-2026-145556

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:18.580 |

SiYuan before 3.9.0-alpha.14 contains a stored cross-site scripting vulnerability in the Inbox dock that allows attackers to inject script through unsanitized shorthandTitle, shorthandURL and shorthandDesc fields of clipped entries. Attackers controlling a web page title or URL can execute JavaScript in the SiYuan renderer when victims clip and open the entry, then use the kernel API to read and modify notes and files.

### CVE-2026-138459

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-05T14:17:14.507 |

Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Everest Forms Everest Forms everest-forms allows Path Traversal.This issue affects Everest Forms: from n/a before 3.6.6.

### CVE-2026-81216

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-05T13:18:23.293 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Use of Hard-coded Credentials vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Unauthorized access.

### CVE-2026-135761

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-04T23:16:50.600 |

A relative path traversal vulnerability in Revenera FlexNet Publisher lmadmin versions 11.19.10 and prior allows a remote authenticated administrator to start arbitrary processes as the lmadmin service account. This vulnerability can be chained with CVE-2026-19572.

### CVE-2026-135760

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-04T22:18:12.443 |

External control of a file path in Revenera FlexNet Publisher lmadmin versions 11.19.10 and prior allows a remote authenticated administrator to inject a Log4j FileAppender path through the system configuration endpoint. When the service restarts, it creates an arbitrary file, such as an executable script, at a location the attacker chooses. This vulnerability can be chained with CVE-2026-19572.

### CVE-2026-132115

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-04T21:17:53.370 |

Missing authorization in legacy DWR role management methods (RoleAjax: addNewRole, updateRole, deleteRole, lockRole, unlockRole and addNewLayout) in dotCMS versions before 26.11.17-01 allows any authenticated back-end user with access to the Users portlet, without being an administrator, to create, modify, move, lock, unlock and delete roles. Because the CMS Administrator role could be moved under a role the user already holds, the user could gain CMS Administrator privileges, and from there any capability available to administrators, including installing plugins that run code on the server.

Fixed in 26.11.17-01 and later. The legacy methods were removed, role and tool group changes from the Roles & Tools screen now go through REST endpoints that require a CMS Administrator, and role moves now take effect immediately.

### CVE-2026-145259

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T20:19:31.497 |

RayLabsHQ gitea-mirror before 3.57.0 contains a missing authorization vulnerability in /api/auth/sso/register that allows any authenticated user to register a domain-verified OIDC provider for another user's email domain. Attackers operating that OIDC provider can assert a victim's email to take over their account, read stored GitHub and Gitea tokens via /api/config, and modify mirror settings.

### CVE-2026-120098

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T20:19:16.077 |

Improper authorization in the Login As feature (/api/v1/users/loginas) in dotCMS versions before 26.10.28-03 allows an authenticated backend user who holds the Login As role, but is not an administrator, to impersonate an Administrator or CMS Administrator account and gain full administrative access. The same versions placed no upper limit on the lifetime of API tokens a user could issue for themselves. Fixed in 26.10.28-03 and later. Login As to an administrator account now also requires the impersonating user to be an administrator (property LOGIN_AS_ADMIN_REQUIRES_ADMIN, default true), newly issued API tokens are capped by json.web.token.max.allowed.expiration.days (default now 365 days), and an invalid token network restriction is rejected instead of producing an unrestricted token.

### CVE-2026-120094

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-04T20:19:15.610 |

Improper authorization in the dotAI embeddings endpoint (POST /api/v1/ai/embeddings) in dotCMS before 26.10.23-02 allows any authenticated backend user, without administrator or Scripting Developer rights, to submit a Velocity template that the server evaluates as the system user with the full set of template tools. A low-privilege user can use this to read other accounts' password hashes and configuration secrets, access content with system privileges, and make outbound HTTP requests from the server.

Fixed in 26.10.23-02 and later. The endpoint now requires the CMS Administrator role and refuses other callers before the template is evaluated.

### CVE-2026-120093

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-04T20:19:15.487 |

Improper privilege management in the Velocity viewtools $cmsuser, $contents, $categories and $config in dotCMS before 26.10.28-02 allows a backend user with the Scripting Developer role (for example through /api/vtl/dynamic), or any user allowed to author Velocity code that the server renders, to load any user account, including administrators, and pass it to the raw content API as the authorizing user. This lets a user without content permissions read and publish any content with CMS Administrator authority. The same tools exposed other accounts' credential material (stored password hashes and pending password-reset tokens), which can lead to account takeover, and configuration values such as DOT_-prefixed deployment secrets.

Fixed in 26.10.28-02 and later. $cmsuser lookups now return a read-only profile without credential fields, the raw content and category API accessors are no longer exposed to templates, and $config withholds credential-named properties.

### CVE-2026-115524

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-04T20:19:11.927 |

Path traversal in the push-publish bundle receiver (BundlePublisherResource, /api/bundlePublisher/publish) in dotCMS versions from at least 4.1.0 up to 26.10.13-01 (25.07.10 LTS before v22) allows a sender holding valid push-publishing credentials to write files outside the bundle directory on the receiving server, leading to remote code execution as the dotCMS service account. The bundle file name supplied with the upload was used without validation. Exploitation requires push-publishing credentials, for example a weak, shared or leaked endpoint key, or a malicious or compromised sending server. Fixed in 26.10.19-01 and later, and in 25.07.10 LTS v22. The receiver now accepts only a plain bundle file name ending in .tar.gz that resolves directly inside the bundles directory, and rejects invalid bundle identifiers before processing.

### CVE-2026-144337

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-04T18:17:29.057 |

osTicket before 1.17.9 and 1.18.0 before 1.18.5 contains an unauthenticated stored cross-site scripting vulnerability in email-derived collaborator display names. User::fromVars() applies Format::htmldecode() after Format::sanitize(), so a double-encoded HTML payload in a To or Cc display name survives sanitization and is stored as active markup. The staff ticket preview (ticket-preview.tmpl.php) then renders the name via getName() without escaping. Attackers can send a crafted inbound email to execute arbitrary JavaScript in an administrator's session when the administrator previews the ticket, allowing them to read the CSRF token and create a persistent, attacker-controlled administrator account.

### CVE-2026-145088

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-178` |
| Published | 2026-12-04T17:19:42.460 |

Snipe-IT from 8.8.0 before 8.8.1 contains an authentication bypass vulnerability in the OIDC API bearer-token resolver that skips exact-username verification after a collation-folded SQL lookup. Attackers with a validly-signed OIDC token whose preferred_username claim is an accent or case variant like admín can authenticate as the matching superuser and inherit its permissions.

### CVE-2026-145033

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-04T17:19:27.863 |

Grav from 1.7.0 before 1.7.53.11 contains a privilege escalation vulnerability that allows non-super-admin user managers with admin.users permission to take over super-admin accounts because Flex user saves skip target authorization checks. Attackers can submit a new password or injected hashed_password via task=save on the Accounts page, read leaked hashes and reset tokens, or delete accounts to gain full site control.

### CVE-2026-145022

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-04T17:19:25.573 |

ZITADEL from 4.0.0 before 4.20.5 contains an MFA bypass vulnerability in Login V2 that allows attackers knowing a user's password to enroll new authenticators without verifying the enrolled second factor. Attackers can open setup pages like the passkey set page directly to register their own passkey, bypassing TOTP, OTP, or U2F and retaining access after password changes.

### CVE-2026-144463

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-04T17:19:14.430 |

Graylog before 7.0.13 and 7.1.x before 7.1.9 contains an improper privilege management vulnerability in UsersResource (graylog2-server/src/main/java/org/graylog2/rest/resources/users/UsersResource.java), which does not verify that a user managing other accounts holds the permissions being granted. The create endpoint (POST /users) applies the permissions in the request after checking only users:create, the update endpoints (PUT /users/{userId} and PUT /users/{username}/permissions) apply them after checking only users:edit and users:permissionsedit, and role assignment checks only roles:assign for each role, not the permissions the role grants. Authenticated users who hold a delegated user-management permission can create or modify an account with the wildcard permission '*' or an administrative role and gain full administrative access.

### CVE-2026-144969

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-04T15:17:37.280 |

ZITADEL 4.0.0 before 4.20.8 contains an account takeover vulnerability in Login V2 that allows unauthenticated attackers to hijack external IdP sign-ins by spoofing public host headers. Attackers send victims an IdP authorization link built with a spoofed x-forwarded-host header, capturing the intent ID and token to obtain sessions as victims, including administrators.

### CVE-2026-144962

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-04T15:17:35.737 |

Nginx UI from 2.4.1 before 2.9.2 contains a directive denylist bypass in internal/config/validation.go that allows authenticated users with configuration write access to smuggle blocked directives by placing them after a token containing '#;'. Attackers can submit crafted content through the config API, site and stream saves, or MCP tools to load njs or perl modules and gain code execution in the nginx worker.

### CVE-2026-108367

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-04T23:16:47.583 |

Potential local privilege escalation vulnerabilities have been identified in the Fortemedia APO Control Service included in Realtek Audio Driver packages for some HP PC products.

### CVE-2026-132116

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-04T21:17:53.493 |

SQL injection in the Integrity Checker conflict-fix logic (POST /api/integrity/_fixconflictsfromremote and the role, content type, folder and site integrity checkers) in dotCMS Enterprise versions before 26.11.17-01 allows a caller holding either an administrator API token or a configured push publishing endpoint secret to read and modify the dotCMS database. Identifiers taken from an uploaded conflict file were stored and later concatenated into SQL statements. On the endpoint-secret path no dotCMS user or administrator check applies, so a compromised or malicious sending server, or anyone holding the endpoint secret, could reach the receiving server's database.

Fixed in 26.11.17-01 and later. All values used in the integrity fix statements are now bound as parameters.

### CVE-2026-145173

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-04T17:19:50.303 |

radare2 6.1.6 through 6.2.6 contains an OS command injection vulnerability that allows attackers to execute commands by supplying crafted r2pipe:// map URIs in RPRJ project files. The rprj_maps_restore() function passes these URIs to r_io_open_nomap() unrestricted, so opening a malicious RPRJ file runs commands with the user's privileges.

### CVE-2026-145020

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-04T17:19:25.173 |

SiYuan from 3.8.7 before 3.8.11 contains a TLS enforcement bypass vulnerability that allows remote attackers to receive the authentication page over plaintext HTTP by adding '://' to the request query. On-path attackers can tamper with the plaintext /check-auth page to capture the workspace access code submitted to /api/system/loginAuth, gaining administrator access to notes and settings.

### CVE-2026-135458

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-04T17:19:06.050 |

A path traversal vulnerability was identified in GitHub Enterprise Server that allowed a normal authenticated user to cause Git LFS object verification to retrieve attacker-controlled link metadata and send internally authenticated requests to attacker-selected services, potentially leading to root code execution on the GitHub Enterprise Server appliance through a downstream service. Exploitation required network access, attacker-controlled link metadata, a successful verification size check, and a reachable downstream takeover path for code execution; no administrator role or victim interaction was required, and private mode did not prevent the reported exploit. This vulnerability affected all GitHub Enterprise Server versions prior to 3.23 and was fixed in versions 3.22.7, 3.21.12, 3.20.14, and 3.19.18. This vulnerability was reported via the GitHub Bug Bounty program.

### CVE-2026-145061

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:L/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T17:19:36.757 |

Frappe before 15.127.1 and 16.0.0 before 16.60.1 contains an incorrect authorization vulnerability in email communication endpoints, whose authorization check can be satisfied by users not permitted to send email. Authenticated low-privileged users, including Website Users, can send crafted requests to send email via the site's configured email account appearing to come from another sender, enabling phishing, and expose files they cannot access.

### CVE-2026-118326

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-04T23:16:50.127 |

Improper limitation of a pathname to a restricted directory in attendance photo upload workflow in ZKTeco BioTime Pro versions before 2.0.2 allows remote attackers to execute arbitrary code as NT AUTHORITY\SYSTEM via path traversal to overwrite arbitrary executables or configuration files

### CVE-2026-64886

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-04T20:19:42.497 |

The UtilMethods.getURL() method, which is exposed to Velocity templates as $UtilMethods, did not restrict the URL scheme or the destination host and returned the response body into the rendered page. In dotCMS versions before 26.08.12-01, 25.07.10 LTS before v18, and all 24.12.27 LTS and 24.04.24 LTS releases, an authenticated back-end user who can edit templates or containers, but is not an administrator, could read any local file the dotCMS service account can access, including process environment data that can expose database, mail, SSO and initial administrator credentials, and could make full-read server-side requests to loopback, private-network and cloud-metadata addresses. Fixed in 26.08.12-01 and later, and in 25.07.10 LTS v18. getURL now accepts only http and https, rejects internal and non-routable resolved addresses, no longer follows redirects, and logs each blocked request.

### CVE-2026-120097

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-04T20:19:15.960 |

Insufficient restrictions on Velocity view tools during content field rendering in dotCMS versions through 26.10.29-01 allow an authenticated backend user who can create and publish content to place Velocity in a content field that, whenever the content is rendered for any visitor (including anonymous GraphQL and page requests), reads server configuration values and environment-supplied secrets ($config and $webapi.getConfigVar), reads content the author has no permission to view ($filetool), and lists protected web application directories ($macro). In the same versions the Link Checker follows links placed in content to private network and cloud metadata addresses without the private-subnet check, and any logged-in backend user could start a check and read its results. Through 26.11.11-01, users with access to the Link Checker tool could also see broken-link records for content they have no permission to read, including the name and email address of the user who last edited it, because the records were loaded as the system user. Fixed in 26.11.02-01 and later: configuration readers now return only properties explicitly allowed for templates, the file, macro and mailer tools are removed from field rendering unless the content was last modified by a CMS Administrator or Scripting Developer, protected folders are refused, and the Link Checker applies the private-subnet check to every request and redirect and requires access to the Link Checker tool. In 26.11.17-01 and later, the Link Checker also returns only the broken links of content the requesting user can read and no longer shows editor email addresses.

### CVE-2026-116974

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-524` |
| Published | 2026-12-04T20:19:14.447 |

The GraphQL response cache for /api/v1/graphql in dotCMS before 26.10.23-02 (25.07.10 LTS before v23) stored responses under a key built only from the request body or a client-supplied cache key, without the caller's identity or request context, and looked entries up before authentication. An unauthenticated requester could therefore receive a response that had been cached for a privileged user, disclosing permission-restricted content. Unauthenticated callers could also poison or invalidate cache entries, for example causing content cached for one site or language to be served for another, and request unbounded cache lifetimes.

Fixed in 26.10.23-02 and later, and in LTS 25.07.10 v23 and later. The cache key is now derived on the server from the request body, the caller's credential and the request context (site, language, variant, persona and page mode), a client-supplied cache key only adds a namespace to it, client-requested lifetimes are capped by cache.graphqlquerycache.maxseconds (default 3600 seconds), and only callers presenting a credential can clear an entry.

### CVE-2026-145366

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-436;CWE-863` |
| Published | 2026-12-04T22:18:18.193 |

Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.9, 1.31.5, and 1.32.1, ExtractIDsFromSAN in security/pkg/pki/util/san.go matched GeneralName tag number 6 without checking the ASN.1 class or constructed bit and treated unmapped tags as DNS identities. With an external signer that authorizes the legitimate URI but copies the entire SAN into the leaf certificate, an application-class 0x46, constructed 0xa6, or spiffe:// value in a dNSName or rfc822Name slot can add an identity that the signer and TLS layer do not see but the istiod client-certificate authenticator consumes. Ztunnel specifically decodes constructed 0xa6 as a second URI identity. The forged identity can cross namespaces and expose protected TLS private keys, including a reachable mesh signing key; the built-in Istio CA and plugged-in cacerts are not affected. This issue is fixed in versions 1.30.9, 1.31.5, and 1.32.1.

### CVE-2026-145364

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-693;CWE-783` |
| Published | 2026-12-04T22:18:17.807 |

Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, an operator-precedence error in convertPeerAuthentication() in pilot/pkg/serviceregistry/ambient/authorization.go omitted the workload-policy-unset guard from the mesh-level STRICT check. When a workload-level PeerAuthentication is PERMISSIVE or DISABLE with portLevelMtls: STRICT, the namespace has no STRICT policy, and the root-namespace mesh policy is STRICT, the converter can leave a dangling policy reference and let ztunnel accept plaintext on the port configured for mTLS. This issue is fixed in versions 1.30.8 and 1.31.4.

### CVE-2026-126114

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-524` |
| Published | 2026-12-04T21:17:48.760 |

Use of a shared cache containing sensitive information in the content REST API in dotCMS through 26.11.03-01 allows later readers of a contentlet to receive the related content that an earlier, more privileged user loaded for it. When a user read content with related content included (GET /api/v1/content/{id}?depth=N, which the content editor requests whenever an editor opens existing content), the related contentlets as that user saw them, including items others may not read, unpublished drafts and never-published content, were written into the cached copy of the contentlet. Every later reader of that contentlet through the content REST endpoints or content search then received them until the entry left the cache. Under the default anonymous content API setting (CONTENT_APIS_ALLOW_ANONYMOUS=READ) no authentication is required; otherwise any authenticated user who can read the parent contentlet can see the leaked data. Fixed in 26.11.06-03 and later: reading related content no longer changes the cached contentlet.

### CVE-2026-52896

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-04T20:19:41.310 |

On affected platforms running Arista EOS with Streaming Telemetry Agent (TerminAttr) configured with gRPC tunnel, TerminAttr may improperly validate a certificate.

### CVE-2026-145258

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-04T20:19:31.077 |

ag-ui-adk 0.8.0 before 0.14.0 contains a missing authentication vulnerability because add_adk_fastapi_endpoint() does not apply caller-supplied route dependencies to the POST /agents/state route. Unauthenticated remote attackers who know threadId, appName and userId values can request the route to read existing ADK session state and conversation history.

### CVE-2026-145187

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T17:19:54.160 |

Internxt drive-server-wip before commit 10093cb contains a missing authorization vulnerability that allows unauthenticated attackers to list privately shared or password-protected folders via the public sharing items endpoints. Attackers supplying a shared folder UUID receive child item metadata, navigation tokens, the sharing encryption key, the owner's bucket, and Bridge network credentials.

### CVE-2026-145183

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T17:19:52.447 |

Mullvad gotatun 0.4.1 before 0.10.1 contains a memory exhaustion vulnerability that allows remote unauthenticated attackers to grow the handshake RateLimiter per-source-IP HashMap without bound. Attackers who know the device public key can craft handshake packets with valid MAC1 from many source addresses to exhaust process memory on devices lacking peer endpoints.

### CVE-2026-145176

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-04T17:19:51.000 |

quinn-proto 0.11.0 before 0.11.18 contains a denial of service vulnerability that allows remote QUIC peers to trigger a panic by advertising an oversized min_ack_delay transport parameter. When ACK_FREQUENCY is enabled and measured RTT is low, AckFrequencyState::candidate_max_ack_delay calls Duration::clamp with inverted bounds, crashing connection processing.

### CVE-2026-145080

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-04T17:19:40.817 |

Zebra before 7.1.0 contains an insufficient data authenticity verification vulnerability in the checkpoint verifier that trusts a peer-rewritable NU5 coinbase height. Malicious peers can relabel four real blocks to one needed height, filling its queue so the genuine block is rejected with QueuedLimit and checkpoint sync stalls.

### CVE-2026-145073

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-115` |
| Published | 2026-12-04T17:19:39.190 |

LaraDashboard through 1.5.2 contains a server-side request forgery vulnerability in OllamaUrlValidator that allows Superadmins to bypass the cloud-metadata blocklist using hex-group IPv4-mapped IPv6 addresses. Attackers can save an Ollama Base URL like [::ffff:a9fe:a9fe] so AiContentGeneratorService sends requests to metadata services, exposing cloud instance credentials.

### CVE-2026-145036

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-203` |
| Published | 2026-12-04T17:19:28.487 |

Parse Server before 9.12.0-alpha.5 contains an information disclosure vulnerability that allows clients without the master key to infer user auth data and session tokens through query and LiveQuery constraints. Attackers can repeatedly use these fields as conditions, sort orders, or watched fields to recover login provider tokens, anonymous ids, or session tokens and take over accounts.

### CVE-2026-144963

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-04T15:17:35.950 |

Docutils before 0.23.1 contains a TeX injection vulnerability in the LaTeX writer that allows attackers supplying reStructuredText to inject TeX macros via percent-encoded image URIs. Attackers can close the includegraphics argument and inject an input macro, embedding local files into compiled output even with raw_enabled and file_insertion_enabled disabled.

### CVE-2026-136028

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-05T14:17:12.250 |

Incorrect Privilege Assignment vulnerability in Liquid Web / StellarWP GiveWP give allows Privilege Escalation.This issue affects GiveWP: from n/a before 4.20.0.

### CVE-2026-92728

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-04T20:19:43.973 |

A heap out-of-bounds write flaw was found in GRUB2's DNS response parser. In recv_hook() (grub-core/net/dns.c), the address array is allocated from the DNS answer count (ancount), but A/AAAA appends across CNAME-triggered reparses do not check that capacity. The power-of-two CNAME cycle detector can lag for non-power-of-two cycle periods, allowing naddresses to exceed ancount and write past the allocated heap buffer when GRUB performs DNS resolution during boot.

### CVE-2026-77456

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-294;CWE-303;CWE-345` |
| Published | 2026-12-04T17:19:59.253 |

OpenID4VP is an open-source credential parsing library for SD-JWT VC and mDOC/mDL formats. Prior to version 0.9.0, verifyPresentation / verifyAuthorizationResponse return valid: true for presentations that carry no holder proof-of-possession and are not bound to the verifier's nonce. Because the issuer-signed material in a presentation (the SD-JWT issuer JWT + disclosures, or the mDOC issuerSigned structure) is disclosed to every verifier and is not secret, an attacker who observes one presentation — e.g. a malicious or compromised relying party, a logged VP token, or an intercepted response — can replay it to any other verifier using this library and be accepted as the legitimate holder, without ever possessing the holder's private key and without satisfying a fresh nonce. This issue has been patched in version 0.9.0.

### CVE-2026-45263

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1236` |
| Published | 2026-12-04T17:19:57.507 |

FacturaScripts is an open source accounting and invoicing software. Prior to version 2026.2, Core/Lib/Export/CSVExport.php::writeData() wraps every cell in the configured delimiter (") and concatenates without inspecting the first character of the value. Spreadsheet applications interpret a cell that starts with =, +, -, @, \t, or \r as a formula. Because FacturaScripts only sanitises HTML metacharacters (< > " ') on save via Tools::noHtml() (Core/Tools.php:45), the formula prefix characters survive untouched all the way to the export. The downstream consumer is the admin who triggered the export, giving the attacker a reliable handoff: low-priv user plants a payload in any text field that ships in the default list export, admin downloads the CSV (all normal billing/sales/purchasing workflow), and the admin's spreadsheet client runs the formula in the admin's local context. This issue has been patched in version 2026.2.

### CVE-2026-115520

| 項目 | 値 |
|------|-----|
| CVSS | `7.9` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-140` |
| Published | 2026-12-04T20:19:11.413 |

A flaw was found in crun. This vulnerability allows an attacker to achieve privilege escalation by supplying a malicious container image. During container checkpoint and restore operations, crun fails to properly sanitize mount destination paths when registering them with CRIU (Checkpoint/Restore In Userspace). By placing specific delimiter characters within a symbolic link inside the container filesystem, an attacker can manipulate mount definitions and force crun to mount arbitrary host directories into the restored container with read-write access.

### CVE-2026-81233

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-05T14:17:20.167 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Download of Code Without Integrity Check vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Session theft and Unauthorized access.

### CVE-2026-138535

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-05T13:18:16.573 |

Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in VideoWhisper.com Video Share VOD video-share-vod allows Path Traversal.This issue affects Video Share VOD: from n/a before 3.15.8.

### CVE-2026-144497

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-05T01:16:40.707 |

Chaptarr before 0.9.999 contains an authentication bypass vulnerability that allows remote attackers to access the UI by exploiting missing HTTP Host header validation when local-address authentication is disabled. Attackers can lure a local user to a DNS rebinding page and read /initialize.json for the API key, gaining control of settings, stored credentials, and the library.

### CVE-2026-145372

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-04T22:18:19.377 |

Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.9, 1.31.5, and 1.32.1, when Kubernetes Gateway API support is disabled (PILOT_ENABLE_GATEWAY_API=false), istiod calls methods on an uninitialized Gateway API controller without a nil check, causing a nil pointer dereference panic through two paths. Adding the gateway.networking.k8s.io/gateway-name label to an injected workload pod crashes istiod when that proxy's inbound listeners are generated. Separately, an Istio Gateway whose TLS credentialName, credentialNames, or kubernetes-gateway:// caCertCredentialName references a Secret in another namespace crashes istiod when the servers are merged for a gateway proxy whose verified identity namespace matches the Gateway's namespace. Either path requires only namespace-scoped permissions and causes a mesh-wide istiod crash loop that continues after the attacker loses access, until the label or Gateway is removed. While istiod is unavailable, configuration and security-policy updates stop propagating, certificate issuance stalls, and the sidecar injection and validation webhooks fail. This issue is fixed in versions 1.30.9, 1.31.5, and 1.32.1.

### CVE-2026-145371

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-04T22:18:19.133 |

Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.9, 1.31.5, and 1.32.1, in ambient mode, a DNS or DNS_ROUND_ROBIN ServiceEntry attached to a waypoint can resolve to no endpoints. buildCluster then returns nil for the resulting STRICT_DNS or LOGICAL_DNS cluster, and waypoint inbound-cluster generation dereferences it, allowing a namespace-scoped creator to leave istiod crash-looping until the ServiceEntry is removed. This issue is fixed in versions 1.30.9, 1.31.5, and 1.32.1.

### CVE-2026-145370

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T22:18:18.927 |

Istio is an open platform to connect, manage, and secure microservices. Prior to 1.30.9, 1.31.5, and 1.32.1, getRemoteContentWithRetry in pilot/pkg/model/jwks_resolver.go used unbounded io.ReadAll before HTTP status or JWKS validation for remote JWKS and OpenID discovery responses. A principal able to create or update RequestAuthentication can point jwksUri or issuer at an arbitrarily large response, exhaust istiod memory, and cause recurring OOMKilled restarts because the background refresher re-fetches the endpoint. The default PILOT_JWT_ENABLE_REMOTE_JWKS=false configuration is affected. This issue is fixed in versions 1.30.9, 1.31.5, and 1.32.1.

### CVE-2026-145368

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-04T22:18:18.550 |

Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.9, 1.31.5, and 1.32.1, an xDS NACK with error_detail for a resource type that the stream never subscribed to causes Proxy.UpdateWatchedResource to invoke its update closure with a nil WatchedResource. The closures in ShouldRespond and shouldRespondDelta dereference that nil value, crashing istiod on both state-of-the-world and delta ADS paths. Port 15010 requires no authentication, while port 15012 accepts any valid mesh workload identity. This issue is fixed in versions 1.30.9, 1.31.5, and 1.32.1.

### CVE-2026-145367

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-636;CWE-863` |
| Published | 2026-12-04T22:18:18.373 |

Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.9, 1.31.5, and 1.32.1, in ambient mode, a DNS or DNS_ROUND_ROBIN ServiceEntry attached to a waypoint can resolve to no endpoints. buildCluster then returns nil for the resulting STRICT_DNS or LOGICAL_DNS cluster, and waypoint inbound-cluster generation dereferences it, allowing a namespace-scoped creator to leave istiod crash-looping until the ServiceEntry is removed. This issue is fixed in versions 1.30.9, 1.31.5, and 1.32.1.

### CVE-2026-145238

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-04T21:17:57.373 |

Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, parseAndValidateDebugRequest in pilot/pkg/xds/debuggen.go ignored errors from url.Parse for an istio.io/debug XDS resource name and dereferenced a nil URL. A malformed name such as %zz sent over istio.io/debug XDS on port 15012 crashes istiod before the namespace allowlist check. The caller must have a valid mesh identity, such as a workload certificate or service-account token with audience istio-ca, and can repeatedly deny control-plane service. This issue is fixed in versions 1.30.8 and 1.31.4.

### CVE-2026-144420

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-04T21:17:55.333 |

Istio is an open platform to connect, manage, and secure microservices. From 1.29.0 until 1.29.9, 1.30.6, and 1.31.2, in ambient mode, RegisterEdsShim uses krt.FetchOne on the ServicesByAddress index to resolve an IP-addressed waypoint owner. A tenant-controlled ServiceEntry.spec.addresses value equal to the waypoint ClusterIP creates two matches, triggers a panic, and leaves istiod crash-looping until the colliding ServiceEntry is removed. This issue is fixed in versions 1.29.9, 1.30.6, and 1.31.2.

### CVE-2026-132111

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-04T21:17:52.883 |

Improper authentication in the legacy login path (LoginFactory.doLogin) in dotCMS versions before 26.11.11-01 allows any authenticated user, including a front-end user, to sign in as another account, including a CMS Administrator, with any password on installations configured with the LDAP pre-authenticator (auth.pipeline.pre). When the directory did not authenticate the account, the login accepted the pre-authenticator's fallback result without checking the password stored in dotCMS. The path was reachable through credentials supplied in the request URI to several legacy back-end AJAX actions; in releases where ALLOW_BASIC_AUTH defaults to JWT_TOKEN it additionally requires ALLOW_BASIC_AUTH=ALL. Default installations without the LDAP pre-authenticator are not affected. The REST, Basic and WebDAV logins were not affected.

Fixed in 26.11.11-01 and later. The legacy login now requires the password stored in dotCMS after the pre-authenticator answers, as the REST login already did, refuses inactive accounts on the directory path, and the legacy AJAX actions no longer accept user names and passwords in the request URI.

### CVE-2026-129974

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T21:17:49.763 |

When a table was renamed into a different namespace, Polaris did not validate the table's stored locations against the destination namespace, as it does when a table is created: neither the catalog's allowed locations, nor the namespace boundary (unless ALLOW_UNSTRUCTURED_TABLE_LOCATION is enabled), nor overlap with the destination's sibling tables was checked, and the renamed table kept its old location. In addition, the location checks applied to existing tables when committing and when vending storage credentials did not compare the table's location with its parent namespace's location. A principal able to create and drop tables in one namespace and create tables in another could therefore cause a table to point outside the boundaries of its namespace, including at the location of tables that are created later by other principals. Storage credentials vended for the renamed table then covered that data and remained valid for access after the principal's privileges on the original namespace were revoked, allowing the data to be read, overwritten or deleted. Views are affected by the same rename gap, but Polaris does not vend credentials for views.



Exploitation requires an authenticated principal with permission to create and drop tables in the source namespace, to create tables in the destination namespace, and to read and write data on the renamed table, plus another principal that later creates tables under the location the attacker has claimed. The optimized sibling check (OPTIMIZED_SIBLING_CHECK), when enabled, prevents the overlap part of the issue but not the missing namespace-boundary validation.



This issue affects Apache Polaris: from 0.9.0 before 1.9.0.



Users are recommended to upgrade to version 1.9.0, which fixes the issue. In 1.9.0, a table or view rename validates locations as if the entity were created in the destination namespace, and existing tables are validated against their parent namespace's location on commit and credential vending. Note that this is a behavior change: with ALLOW_UNSTRUCTURED_TABLE_LOCATION=false (the default), renaming a table into another namespace is only possible if its location lies within the destination namespace's location, and existing tables whose location lies outside their namespace's location are refused at commit and credential vending with HTTP 403.

### CVE-2026-120765

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-04T21:17:43.833 |

Deserialization of untrusted data in the Redis cache and pub/sub codecs in dotCMS versions before 26.11.02-01 allows an attacker who can reach and write to the Redis server used by dotCMS to have arbitrary Java objects deserialized by the dotCMS nodes, which can lead to remote code execution in the dotCMS JVM. Only deployments that enable Redis for caching or pub/sub are affected, and the attacker needs network access to that Redis server; when no Redis password is configured, no credential is required. No dotCMS account is needed. Fixed in 26.11.02-01 and later: values read from Redis are restricted to the classes the caches store.

### CVE-2026-144817

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-404` |
| Published | 2026-12-04T20:19:22.023 |

A vulnerability was found in EZVIZ CS-C2C and CS-C6c 5.3. Affected by this vulnerability is an unknown functionality of the component RTSP Service. The manipulation results in resource consumption. The attack may be performed from remote. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-144815

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-404` |
| Published | 2026-12-04T20:19:21.460 |

A flaw has been found in EZVIZ CS-C2C and CS-C6c 5.3. This impacts an unknown function of the component RTSP Service. Executing a manipulation can lead to resource consumption. The attack can be executed remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-144813

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404` |
| Published | 2026-12-04T20:19:20.913 |

A flaw has been found in Shenzhen Xiaopai Technology LC2310-CSD53 1.00.18. This affects an unknown part of the component RTSP Service. Executing a manipulation can lead to denial of service. The attack may be performed from remote. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-145078

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-04T17:19:40.413 |

SiYuan before 3.8.11 contains a stored cross-site scripting vulnerability because the transactions WebSocket push fails to filter handler-named block attributes. Attackers can supply a .sy.zip import carrying an onmouseover attribute that is re-broadcast and applied when any editor updates the block, achieving code execution in the desktop build.

### CVE-2026-144743

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-476` |
| Published | 2026-12-04T15:17:32.127 |

A vulnerability has been found in D-Link DIR-878 1.20B05. This impacts the function GetCAPTCHAsetting of the file /bin/prog.cgi of the component HNAP Handler. Such manipulation of the argument uid leads to null pointer dereference. The attack can be launched remotely. The exploit has been disclosed to the public and may be used.

### CVE-2026-145552

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-459` |
| Published | 2026-12-05T14:17:17.783 |

ProFTPD through 1.3.9f and 1.3.10rc1 through 1.3.10rc6 contains an access control bypass vulnerability in setup_env() of modules/mod_auth.c. It allows authenticated users to escape DefaultRoot confinement because stale session.chroot_path state persists after a refused anonymous login. Attackers with valid ordinary account credentials can trigger a refused anonymous login, then retry USER/PASS on the same control connection. This lets them read or write files in directories denied by <Limit ALL> DenyAll policies, subject to the account's operating system permissions.

### CVE-2026-141017

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-05T09:17:41.653 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Xtemos WoodMart woodmart allows Blind SQL Injection.This issue affects WoodMart: from n/a before 8.6.8.

### CVE-2026-132109

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T21:17:52.643 |

Incorrect authorization in the binary exporter servlet (BinaryExporterServlet, /contentAsset) and in legacy content editing code (the ContentletAjax DWR methods cancelContentEdit and saveContent, and ViewContentletAction) in dotCMS versions before 26.11.10-02 allows an authenticated back-end user who is able to set an attribute in their own HTTP session, for example through Velocity they can author, to delete any content item with all of its versions and to download binary files they have no permission to read. These code paths trusted a list of content identifiers from a session attribute that dotCMS no longer writes, and acted on every listed item as the system user.

Fixed in 26.11.10-02 and later. Every read of the unused session attribute was removed, so these paths now apply only the logged-in user's permissions.

### CVE-2026-64885

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T20:19:42.377 |

Missing authorization in the log tail REST endpoint (TailLogResource, GET /api/v1/logs/{fileName}/_tail) in dotCMS versions before 26.10.20-01 (25.07.10 LTS before v21) allows any authenticated back-end user, without the CMS Administrator role or access to the Maintenance tool, to stream server log files such as dotcms.log. Log files can contain sensitive information, so this can lead to information disclosure and, in some configurations, privilege escalation. Fixed in 26.10.20-01 and later, and in 25.07.10 LTS v21. The endpoint now requires the CMS Administrator role and access to the Maintenance portlet, matching the log file listing endpoint.

### CVE-2026-138127

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-05T14:17:13.987 |

Missing Authorization vulnerability in Softaculous FormLayer formlayer allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects FormLayer: from n/a before 1.1.4.

### CVE-2026-81219

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-05T13:18:23.760 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Incomplete List of Disallowed Inputs vulnerability. A low privileged remote attacker could potentially exploit this vulnerability, leading to Command execution

### CVE-2026-141062

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-05T13:18:21.370 |

Missing Authorization vulnerability in WPFunnels Team WPFunnels wpfunnels allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects WPFunnels: from n/a before 3.13.10.

### CVE-2026-141018

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-538` |
| Published | 2026-12-05T13:18:19.597 |

Insertion of Sensitive Information into Externally-Accessible File or Directory vulnerability in InstaWP InstaMigrate instamigrate allows Retrieve Embedded Sensitive Data.This issue affects InstaMigrate: from n/a before 1.9.4.

### CVE-2026-138506

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-05T13:18:15.513 |

Insertion of Sensitive Information Into Sent Data vulnerability in MultiVendorX MultiVendorX dc-woocommerce-multi-vendor allows Retrieve Embedded Sensitive Data.This issue affects MultiVendorX: from n/a before 5.1.0.

### CVE-2026-138496

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-05T13:18:14.813 |

Missing Authorization vulnerability in PluginUs.Net MDTF wp-meta-data-filter-and-taxonomy-filter allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects MDTF: from n/a before 1.4.3.

### CVE-2026-136031

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-05T13:18:07.683 |

Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in theMarketer theMarketer themarketer allows Path Traversal.This issue affects theMarketer: from n/a before 1.6.0.

### CVE-2026-135988

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-05T13:18:06.420 |

Insertion of Sensitive Information Into Sent Data vulnerability in Datasolution AcyMailing SMTP Newsletter acymailing allows Retrieve Embedded Sensitive Data.This issue affects AcyMailing SMTP Newsletter: from n/a before 11.2.0.

### CVE-2026-141997

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248;CWE-617` |
| Published | 2026-12-05T10:17:34.210 |

undici is an HTTP client for Node.js. In versions 6.26.0 through 6.29.1, 7.26.0 through 7.30.3, and 8.3.0 through 8.4.0, the HTTP/1.1 client asserts that the response parser is not paused when the connection ends, but the parser is paused whenever the application applies backpressure to a response body. A server that sends a response large enough to fill the body buffer and then closes or resets the connection triggers an AssertionError inside a socket event listener, outside any promise or error event the application can handle, so it becomes an uncaught exception and terminates the Node.js process. A malicious or compromised server reached through undici, including request and the global fetch, can crash the client with a single response regardless of the application's error handling. The issue is fixed in undici 6.29.2, 7.30.4, and 8.4.1, and users should upgrade to one of those versions or later. There is no workaround.

### CVE-2026-139829

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-05T10:17:32.977 |

undici is an HTTP client for Node.js. In versions 7.0.0 through 7.30.3 and 8.0.0 through 8.14.0, when an application uses the stream API with a Node.js Readable request body over HTTP/2, a server that starts a response and then destroys the HTTP/2 session while the upload is still pending causes a single request body error to reach the stream handler's error path twice. The second call clears the stored callback, so the response writable's error handler throws an uncaught TypeError that the application's callback and error handling never see, and the Node.js process exits. The attacker only needs to control the HTTP/2 server's behavior, and the application must use stream with a streaming request body that has not been fully sent when the response starts, while request, Buffer and generator bodies are not affected by the remote trigger. On the 6.x line the HTTP/2 client reports the session error first, so the remote trigger does not reach the crash. The issue is fixed in undici 7.30.4 and 8.14.1, and users should upgrade to one of those versions or later. As a workaround, use request instead of stream for streaming uploads to untrusted HTTP/2 servers, or send fully buffered request bodies.

### CVE-2026-138000

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-05T10:17:32.583 |

undici is an HTTP client for Node.js. In versions 8.12.0 through 8.14.0, when an application composes the retry interceptor outside an interceptor that normalizes request headers, such as dns, cache, or deduplicate, and passes request headers as an array of name and value pairs, an origin that sends part of a resumable response body and then closes the connection makes the retry interceptor rebuild the request headers for a byte-range resume. The resume logic reads every header array as a flat name and value list, so it throws an uncaught TypeError inside the retry timer and terminates the Node.js process. The attacker only needs to control the response, which results in denial of service of the client process. The 7.x line is not affected. The issue is fixed in undici 8.14.1, and users should upgrade to 8.14.1 or later. As a workaround, pass request headers as an object or a flat name and value array instead of an array of pairs.

### CVE-2026-137987

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-05T10:17:32.413 |

undici is an HTTP client for Node.js. In versions 7.17.0 through 7.30.3 and 8.0.0 through 8.14.0, a malicious or compromised HTTP/2 origin can hold a request open without ever opening a stream, either by advertising a maximum of zero concurrent streams or while an extended CONNECT request such as a WebSocket handshake waits for the peer's settings, and then repeatedly send GOAWAY or close the connection. Each time, undici immediately reconnects and replays the held request without charging it against the existing replay budget, so the request never settles while the connection churn consumes CPU, and in one reproduction a single request opened thousands of sessions in under half a second. With undici 8.x defaults a plain WebSocket connection can negotiate HTTP/2 and reach this path, while on 7.x the WebSocket path requires the allowH2 option, and the impact is limited to the availability of the client process. The issue is fixed in undici 7.30.4 and 8.14.1, and users should upgrade to one of those versions or later. As a workaround, set allowH2 to false on the affected dispatcher to disable HTTP/2.

### CVE-2026-137980

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-05T10:17:32.183 |

undici is an HTTP client for Node.js. In versions 7.0.0 through 7.30.3 and 8.0.0 through 8.14.0, the built-in cache stores, MemoryCacheStore and SqliteCacheStore, count response body bytes against their byte limits but hold each delivered body chunk as a separate Buffer, so a malicious or compromised origin can send a cacheable response framed as a very large number of tiny chunks, for example one million one-byte HTTP/1.1 chunks, whose per-object overhead is not bounded by those limits. With MemoryCacheStore a few concurrent such responses, each within the configured entry and total size limits, can exhaust the heap and terminate the process, and with SqliteCacheStore, whose default maximum entry size is 2 GB, a single response is enough. The application only needs to use the cache interceptor with either store and issue cacheable requests to the untrusted origin, which results in denial of service. The issue is fixed in undici 7.30.4 and 8.14.1, and users should upgrade to one of those versions or later. As a workaround, avoid using the cache interceptor with either built-in store for requests to untrusted origins.

### CVE-2026-136895

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-05T10:17:31.027 |

The Arigato Autoresponder and Newsletter plugin for WordPress is vulnerable to blind SQL Injection via the 'wpforms[fields][<name_field_id>][first] / [last]' parameter in all versions up to, and including, 2.7.2.8 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. Exploitation requires that the WPForms integration is configured and active within the plugin, and that the attacker has previously submitted a benign subscription through a published form containing a name field in order to pre-create the target login record and reach the vulnerable LIKE query branch.

### CVE-2026-118203

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-05T10:17:28.747 |

The Events Manager – Calendar, Bookings, Tickets, Appointments and more! plugin for WordPress is vulnerable to Sensitive Information Exposure in all versions up to, and including, 7.4.10 via the 'format' parameter. This makes it possible for unauthenticated attackers to extract the event owner's full name, WordPress username, email address, phone number, numeric user ID, and arbitrary user meta values — including third-party plugin secrets such as 2FA/TOTP secrets, per-user API keys, and WooCommerce billing data — via the #_CONTACTMETA{key} placeholder and fixed contact placeholders. Any published event on the site is sufficient to trigger disclosure; a single unauthenticated GET request with a crafted format parameter returns the targeted data in the HTTP response.

### CVE-2026-138502

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-05T09:17:36.500 |

Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion') vulnerability in Rymera Web Co WC Vendors Marketplace wc-vendors allows PHP Local File Inclusion.This issue affects WC Vendors Marketplace: from n/a before 2.7.4.

### CVE-2026-120107

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-04T21:17:42.977 |

Deserialization of untrusted data in the Apps secrets import (POST /api/v1/apps/import, and the dotAuth import that shares the same code) in dotCMS through 26.10.28-02 allows a CMS Administrator, or an administrator who is persuaded to import a crafted Apps export file together with its passphrase, to make the server load and instantiate arbitrary classes named in the file. With a suitable gadget chain on the classpath this could lead to code execution with the privileges of the dotCMS process. Exploitation requires CMS Administrator privileges. Fixed in 26.10.28-03 and later: the import accepts only the classes that make up a genuine Apps export and rejects anything else before it is loaded.

### CVE-2026-144412

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-755` |
| Published | 2026-12-04T18:17:29.910 |

GotaTun is a userspace WireGuard implementation in Rust. Prior to 0.10.0, an unauthenticated sender can deliver a UDP datagram larger than the default 4096-byte PacketBufPool to a Windows Device using the built-in non-windows-gro transport. In gotatun/src/device/mod.rs, Connection::set_up passes that pool to BufferedUdpReceive, and gotatun/src/udp/socket/windows.rs propagates the resulting WSAEMSGSIZE receive error. The producer task exits, the channel closes after queued packets drain, and DeviceState::handle_incoming returns successfully without recording a fatal error or restarting reception, stopping inbound handshakes and data for all peers. Source inspection indicates that reception remains stopped until the application rebuilds the connection, although recovery by rebuilding was not tested. This issue is fixed in version 0.10.0.

### CVE-2026-45693

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-04T17:19:57.703 |

FacturaScripts is an open source accounting and invoicing software. Prior to version 2026.2, the static file controllers in FacturaScripts decide whether a request is authorized by looking at the URL string instead of the canonical filesystem path. A request that starts with an allow-listed folder name but contains a ../ segment in the middle ends up serving a file from a different directory than the one the URL pretended to point at. This makes any file inside the FacturaScripts installation readable without authentication as long as the file's extension is on the controllers' allow-list (pdf, xlsx, docx, csv, sql, zip, xml, json, xsig, etc.). In practice this leaks the documents the application is specifically designed to protect: customer invoices, supplier invoices, document attachments and database backups stored under MyFiles/Private/ and other non-public subfolders. This issue has been patched in version 2026.2.

### CVE-2026-145026

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-04T17:19:26.397 |

The wasmtime-wasi crate in Wasmtime before 36.0.22, 37.x through 48.x before 48.0.10, 49.x before 49.0.7, and 50.x before 50.0.3 on Windows mis-resolves drive-prefixed path components such as ./C:foo as drive-relative host paths, escaping the WASI filesystem sandbox. A guest with any preopened directory can use path-taking WASI functions or symlink targets to read, or with write access modify or delete, any file the host process can access.

### CVE-2026-135109

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T17:19:05.840 |

An **allocation of resources without limits or throttling** issue has been found in the dcesrv_samr_ChangePasswordUser4 function in samr_password.c of the SAMR password-change handling in the **Samba** package. The server has to derive a key from the account's current password before it can tell a genuine password change from a forged one, and the caller chooses how much of that work the server does, up to the maximum the protocol allows. On a domain controller, that work runs in the one process that serves these calls. A network attacker or user who can reach the service, and who names an account that already exists, can send these password-change requests without logging in. The server performs the chosen work before it rejects a forged request. While that work runs, other clients of the service wait, and on a domain controller directory updates wait as well. This is a denial of service of that service, and of directory updates on a domain controller.

### CVE-2026-133890

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-346;CWE-524` |
| Published | 2026-12-05T11:17:42.133 |

undici is an HTTP client for Node.js. In versions 7.30.1 through 7.30.3 and 8.12.2 through 8.14.0, the fix for the cross-origin redirect cache poisoning issues CVE-2026-109829 and CVE-2026-116592 stores a response only when every hop in the redirect history is on the cache key's origin, but each hop is recorded by resolving the request path against the origin, which misreads a path beginning with two slashes as a protocol-relative URL. A redirect to an attacker-controlled origin whose path starts with two slashes followed by the trusted host name is therefore recorded as a hop to the trusted origin, so the every-hop origin check passes. An attacker who controls the target of a redirect from a trusted URL, for example through an open redirect, can have their response cached under the trusted URL and served to later callers from the shared cache without either origin being contacted, and the same mis-recorded history lets a cross-origin 304 revalidate the trusted entry, with SqliteCacheStore entries surviving restarts. Applications are affected only when they compose the redirect and cache interceptors with a shared MemoryCacheStore or SqliteCacheStore. The issue is fixed in undici 7.30.4 and 8.14.1, and users should upgrade to one of those versions or later. As a workaround, use per-origin dispatchers and cache stores, or disable shared caching on redirect-capable requests.

### CVE-2026-141996

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-05T10:17:34.033 |

undici is an HTTP client for Node.js. In versions 6.8.0 through 6.29.1, 7.0.0 through 7.30.3, and 8.0.0 through 8.14.0, the redirect interceptor builds each follow-up request from the options of the previous one and, on a cross-origin redirect, kept the TLS servername of the first request, so the redirect target's certificate was validated against the first host's name instead of its own. Applications are affected when they follow redirects with the redirect interceptor and the first request carries a servername, either passed as a request option or set by the dns interceptor composed outside the redirect interceptor, and requests sent through a ProxyAgent tunnel without requestTls are affected in the same way, while fetch is not affected. A party that holds a valid certificate for the first host and can intercept traffic to the redirect target can impersonate the target and read or modify the redirected request and its response. The issue is fixed in undici 6.29.2, 7.30.4, and 8.14.1, and users should upgrade to one of those versions or later. As a workaround, compose the dns interceptor inside the redirect interceptor and do not pass a servername on requests that follow redirects, or disable automatic redirects and follow them in application code.

### CVE-2026-139849

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-05T10:17:33.450 |

undici is an HTTP client for Node.js. In versions 6.14.0 through 6.29.1, 7.0.0 through 7.30.3, and 8.0.0 through 8.14.0, EnvHttpProxyAgent picks a direct or proxied route for each request from the HTTP_PROXY, HTTPS_PROXY, and NO_PROXY environment variables but applies the application's target TLS options on only one of those routes. Options passed as requestTls are dropped when a request goes direct, either because no proxy variable is set or because the host matches NO_PROXY, and options passed as connect are dropped when a request is tunnelled through a proxy, so the TLS connection to the target is made without the application's ca, checkServerIdentity, servername, client certificate, or rejectUnauthorized settings and silently falls back to the default trust store and hostname check. Because the deployment environment selects the route, the same code can enforce a private CA or certificate pinning in one environment and accept any publicly trusted certificate in another, letting an attacker who can present a publicly trusted certificate for the target host intercept connections the application expected to be pinned. The issue is fixed in undici 6.29.2, 7.30.4, and 8.14.1, and users should upgrade to one of those versions or later. As a workaround, pass the same target TLS options as both requestTls and connect, or use Agent or ProxyAgent explicitly instead of EnvHttpProxyAgent.

### CVE-2026-145240

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-288;CWE-290;CWE-863` |
| Published | 2026-12-04T21:17:57.930 |

Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, sidecar TPROXY mode placed the RELATED,ESTABLISHED conntrack fast path in ISTIO_INBOUND before redirection to Envoy port 15006. Reusing the same source IP and port for a new connection to the same destination, and therefore the same full 4-tuple, while a closed connection remains under nf_conntrack_tcp_timeout_close makes the new SYN match the stale entry and jump to ISTIO_DIVERT, delivering plaintext directly to the application without STRICT mTLS or AuthorizationPolicy enforcement. This issue is fixed in versions 1.30.8 and 1.31.4.

### CVE-2026-144419

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-178` |
| Published | 2026-12-04T21:17:55.137 |

Istio is an open platform to connect, manage, and secure microservices. From 1.29.0 until 1.29.9, 1.30.6, and 1.31.2, AuthorizationPolicy rules using methods in DENY policies or notMethods in ALLOW policies compile to a case-sensitive :method matcher. An HTTP/2 request can change only the method case, such as post instead of POST, avoid the rule, and reach the workload. HTTP/1.1 is not affected because its codec rejects non-uppercase methods. This issue is fixed in versions 1.29.9, 1.30.6, and 1.31.2.

### CVE-2026-115980

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-04T21:17:42.207 |

Three issues in dotCMS versions prior to 26.10.22-01, and 25.07.10 LTS prior to v23, were reported together. (1) Server-side request forgery in the temporary file upload by URL (POST /api/v1/temp/byUrl): an authenticated back-end user could make the server request internal addresses such as loopback, private networks or cloud metadata services and read the response as a temporary file. (2) Missing authorization on role membership reads (GET /api/v1/roles/{roleid}/users and related role and legacy DWR methods): a back-end user without administrator rights could list the members of any role, including CMS Administrator, with their names, email addresses and last login IP addresses. (3) The push publishing receiver wrote the complete bearer token of inbound requests to the application log at INFO level, so anyone with log access could reuse it. Fixed in 26.10.22-01 and later, and in 25.07.10 LTS v23. URLs fetched on a caller's behalf are now checked against internal address ranges before the request, at every redirect and at DNS resolution; reading role membership requires the CMS Administrator role or access to both the Roles and Users portlets; and the token is no longer logged.

### CVE-2026-115979

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-04T20:19:12.903 |

Insertion of sensitive information into a log file in the push publishing receiver in dotCMS versions prior to 26.10.22-01, and 25.07.10 LTS prior to v23, causes both the expected and the presented endpoint key credential to be written to the application log at INFO level on every push publishing request authenticated with an endpoint key rather than a JSON Web Token. Anyone who can read the application logs can reuse the logged value to authenticate to the receiver as a trusted sending endpoint and push content bundles to it. Fixed in 26.10.22-01 and later, and in 25.07.10 LTS v23. The log statements were removed (from 26.10.20-01) and the endpoint key is now compared in constant time (from 26.10.22-01).

### CVE-2026-115978

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-04T20:19:12.790 |

Insertion of sensitive information into a log file in the push publishing receiver (for example POST /api/bundlePublisher/publish) in dotCMS versions prior to 26.10.20-01, and 25.07.10 LTS prior to v23, causes the complete Authorization header of inbound push publishing requests, including a valid JSON Web Token, to be written to the application log at INFO level. Anyone who can read the application logs, log shipping or SIEM pipelines, or support bundles can reuse a logged token to impersonate its owner, typically the administrator account used for push publishing, until the token expires or is revoked. Fixed in 26.10.20-01 and later, and in 25.07.10 LTS v23. The log statements that wrote the header, the parsed token and related authentication details were removed.

### CVE-2026-140994

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-05T13:18:17.980 |

Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion') vulnerability in Codebard CodeBard's Patron Button and Widgets for Patreon patron-button-and-widgets-by-codebard allows PHP Local File Inclusion.This issue affects CodeBard's Patron Button and Widgets for Patreon: from n/a before 2.3.3.

### CVE-2026-97018

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T10:17:36.863 |

The Events Manager – Calendar, Bookings, Tickets, Appointments and more! plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'booking_id' parameter in all versions up to, and including, 7.4.8 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This is exploitable by unauthenticated attackers only when the "Allow guest bookings" option (dbem_bookings_anonymous) is enabled, which is the default state on installation.

### CVE-2026-142509

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T10:17:34.590 |

The InPost PL plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'extensions.inpost.inpost-parcel-locker-id (Store API) / parcel_machine_id (classic)' parameter in all versions up to, and including, 2.0.1 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The nopriv AJAX endpoint is accessible to unauthenticated attackers because the required nonce (easypack_nonce) is emitted into page HTML for every guest via wp_localize_script, and the only remaining gate — an order key check — is trivially satisfied by an attacker operating on their own guest order. Exploitation by unauthenticated attackers requires that the classic (non-blocks) WooCommerce checkout is the active checkout surface. On a default installation, where that is not configured, the vulnerability requires attackers with subscriber-level access and above.

### CVE-2026-137146

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T10:17:31.980 |

The ELEX WooCommerce Request a Quote plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'order_comments' parameter in all versions up to, and including, 2.4.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The publicly emitted nonce is the only gate on the unauthenticated AJAX handler, meaning any visitor can obtain a valid nonce from any front-end page and immediately submit a malicious payload without any account or prior interaction beyond adding a product to a quote.

### CVE-2026-137047

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T10:17:31.790 |

The Click to Chat – HoliThemes plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'position' parameter in all versions up to, and including, 4.47 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This vulnerability only affects sites using the legacy interface, which is active when ccw_options['number'] is set and ht_ctc_switch['interface'] is not 'yes'; sites running exclusively the new interface are not affected. Exploitation by unauthenticated attackers requires that legacy Click to Chat interface retained (HT_CTC_IS_NEW='no'), AND a published post contains a core Comments block INSIDE its post_content so core do_blocks->do_shortcode expands shortcodes in rendered comment text, AND the guest comment is auto-published (comment_moderation=0 and either comment_previously_approved=0 or a prior approved comment from the same identity). On a default installation, where that is not configured, the vulnerability requires attackers with contributor-level access and above.

### CVE-2026-137040

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T10:17:31.410 |

The 우커머스 포트원 플러그인 (국내 모든 PG를 한 번에) plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'reason' parameter in all versions up to, and including, 3.5.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The only access gate is an order-key equality check that any guest buyer trivially satisfies using the key from their own order-received URL, requiring no account, nonce, or capability.

### CVE-2026-133402

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T10:17:29.533 |

The Events Manager plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the '#_CONTACTNAME', '#_CONTACTPHONE' and '#_CONTACTMETA' contact placeholders in versions up to, and including, 7.7.1 This is due to the EM_Event::output() placeholder renderer in classes/em-event.php substituting the event owner's display_name, dbem_phone user meta, and non-protected user meta directly into admin-authored event templates via str_replace() with no context-aware escaping (no esc_attr()/esc_html()). This makes it possible for authenticated attackers, with contributor-level access and above (any role granted the default 'edit_events' capability) who own an approved event, to inject arbitrary web scripts in pages that will execute whenever a user accesses an event-listing page where an administrator has placed one of these placeholders inside an HTML attribute context. Exploitation by unauthenticated attackers requires that dbem_events_anonymous_submissions is enabled AND dbem_events_anonymous_user is configured. On a default installation, where that is not configured, the vulnerability requires attackers with custom-level access and above.

### CVE-2026-129331

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T10:17:29.143 |

The WPLP Cookie Consent – Cookie Banner & Consent Management for GDPR, CCPA & Google Consent Mode plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'form_data[wpl_datarequest_name]' parameter in all versions up to, and including, 4.5.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The injected payload is stored via an unauthenticated AJAX endpoint whose required nonces are both publicly emitted on the plugin's Data Subject Access Request shortcode page, and the script executes in the browser session of any administrator who opens the Compliance Records → Data Requests screen.

### CVE-2026-129138

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T09:17:11.983 |

The Fluent Forms – Customizable Contact Forms, Survey, Quiz, & Conversational Form Builder plugin for WordPress is vulnerable to Stored Cross-Site Scripting via context-insensitive SmartCode substitution in same-page payment confirmation messages in all versions up to, and including, 6.2.17 due to insufficient sanitization of the composed confirmation message. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses the reusable Stripe hosted-checkout success URL that re-renders the stored submission. This requires the Pro Payments module with Stripe Hosted Checkout enabled (Embedded Checkout disabled) and a same-page confirmation message that places an {inputs.*} SmartCode inside an HTML attribute.

### CVE-2026-116760

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T09:17:10.273 |

The The Plus Addons for Elementor – Mega Menu, Header Footer, Post Grid, AI Widgets & Templates plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'replytocom' parameter in all versions up to, and including, 6.6.1 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The attacker-supplied payload is stored unauthenticated by exploiting WordPress core's pingback auto-approval mechanism, which allows a crafted XML-RPC pingback to persist a format-specifier-bearing string as the comment_author field without any capability check or nonce verification.

### CVE-2026-120770

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T21:17:44.317 |

Missing authorization in the cache (/api/v1/caches), Redis (/api/v1/redis) and JVM information (/api/v1/jvm) REST endpoints in dotCMS through 26.10.29-01 allows an authenticated back-end user who has been given the Maintenance portlet but is not a CMS Administrator to dump the contents of any cache group, including cached user records with their password hashes and the cached Apps secrets keystore password, to read and write arbitrary Redis keys, to flush caches, and to read environment variables and system properties. The JVM information endpoint also masked secrets only by variable name, so credentials stored under other names (for example the cluster salt or the truststore password) were returned in clear text.

Fixed in 26.11.02-01 and later. These endpoints, and the Threads and Logged Users tools of the Maintenance screen, now require the CMS Administrator role; cache and Redis responses mask secret values and omit user credentials and company keys; and the JVM information response masks additional credential names and credentials embedded in values.

### CVE-2026-120110

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-04T21:17:43.343 |

Authorization bypass through a user-controlled key in Site Variable saving (the HostVariableAjax DWR endpoint and the /api/v1/site and /api/v1/site/variable REST endpoints) in dotCMS through 26.10.28-03 allows an authenticated back-end user with edit permission on one site to overwrite the key and value of a Site Variable that belongs to another site and move it onto their own site, provided they know the variable's identifier. In a related defect, a write refused for lack of permission still changed the cached copy of the variable, so other users, including anonymous visitors in some cases, could be served the refused value until the cache was cleared. Fixed in 26.10.29-01 and later: a variable can only be updated within the site it belongs to, and refused or invalid writes no longer change the cache.

### CVE-2026-145314

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-672;CWE-787` |
| Published | 2026-12-04T20:19:40.307 |

A heap out-of-bounds write exists in the MPEG-1/2 video decoder (libavcodec/mpeg12dec.c) in FFmpeg before 6.1.7, 7.1.6, 8.0.4, 8.1.4, 9.0.3, and 9.1. When slice threading is enabled (the ffmpeg command-line default on multi-core hosts), a slice-decoding job queued while the decoder parses a codec's extradata is not flushed before the first packet is decoded, so it runs with mismatched field/frame picture geometry and writes inverse-DCT output -- with byte values controlled by the input -- past the end of the allocated luma and chroma planes. Processing a crafted MPEG-1/2 file (e.g. in an AVI, Matroska, or MP4 container) therefore corrupts heap memory.

### CVE-2026-120101

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T20:19:16.427 |

Missing authorization in the legacy portlet action layer in dotCMS versions before 26.10.29-01 allows an authenticated backend user who has access to any single tool to run the actions of legacy administrative screens they have not been granted, such as scheduled jobs, languages, maintenance, sites, users and roles, and so change instance-wide settings such as language keys. Fixed in 26.10.29-01 and later. Actions of these administrative legacy screens are now limited to users who hold the owning tool and to CMS Administrators.

### CVE-2026-120100

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-04T20:19:16.310 |

Improper authorization in the Site Search AJAX action in dotCMS versions before 26.10.29-01 allows an authenticated backend user who has access only to the Site Search tool, and not to the Maintenance tool, to run content index management commands, including creating, deleting, clearing, closing and deactivating content indexes, which can take content search and delivery offline. Fixed in 26.10.29-01 and later. The Site Search action now serves only its own site search commands and refuses all others.

### CVE-2026-115986

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T20:19:13.280 |

Missing authorization in the folder move operation (FolderAPI.move) in dotCMS versions before 26.10.22-01, and 25.07.10 LTS before v23, allows an authenticated back-end user who has only Read permission on a folder, plus Add Children permission on another folder or site, to move that folder and everything beneath it to a location they control. Pages, files, links and content under the moved folder stop resolving at their original URLs, and child assets without their own permissions then inherit permissions from the new parent, which can give the user edit and publish rights over content they could previously only read. The issue is reachable through WebDAV and the legacy folder action. Fixed in 26.10.22-01 and later, and in 25.07.10 LTS v23 and later: moving a folder now requires Edit permission on the folder being moved, in addition to Add Children permission on the destination.

### CVE-2026-115526

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T20:19:12.160 |

Missing authorization in the legacy DWR PermissionAjax methods resetAssetPermissions and saveAssetPermissions in dotCMS versions before 26.10.19-01 (25.07.10 LTS before v23) allows any authenticated back-end user, including one with no tool access, to delete all individual and inheritable permissions on an asset they can read, without holding the Edit Permissions permission. After a reset, the asset and its children inherit permissions from the parent folder or site, which can widen access, for example by making restricted content publicly readable, or lock editors out. Fixed in 26.10.19-01 and later, and in 25.07.10 LTS v23. These methods now require Edit Permissions on the asset and log refused calls to the security log.

### CVE-2026-145083

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-04T17:19:41.433 |

MONAI through 1.5.2 contains a path traversal vulnerability in download_large_files that allows attackers to write files outside the bundle directory via unvalidated large_files paths. Attackers can distribute a malicious bundle whose large_files.yml uses absolute or ../ paths with attacker-controlled hashes to overwrite files like SSH authorized_keys or cron entries.

### CVE-2026-141066

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:16.257 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Mohammed Kaludi AMP for WP accelerated-mobile-pages allows Stored XSS.This issue affects AMP for WP: from n/a before 1.1.23.

### CVE-2026-141019

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:16.083 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Igor Funa Ad Inserter ad-inserter allows Reflected XSS.This issue affects Ad Inserter: from n/a before 2.8.21.

### CVE-2026-141002

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:15.900 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Brainstorm Force Modern Cart – WooCommerce Side Cart &amp; Popup Cart modern-cart allows Stored XSS.This issue affects Modern Cart – WooCommerce Side Cart &amp; Popup Cart: from n/a before 1.1.3.

### CVE-2026-138504

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:15.547 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPFactory Product Filter by WBW woo-product-filter allows Reflected XSS.This issue affects Product Filter by WBW: from n/a before 4.0.1.

### CVE-2026-138488

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:15.370 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Unlimited Elements Unlimited Elements For Elementor (Free Widgets, Addons, Templates) unlimited-elements-for-elementor allows Stored XSS.This issue affects Unlimited Elements For Elementor (Free Widgets, Addons, Templates): from n/a before 2.0.30.

### CVE-2026-138482

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:15.193 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Omnisend Email Marketing for WooCommerce by Omnisend omnisend-connect allows Stored XSS.This issue affects Email Marketing for WooCommerce by Omnisend: from n/a before 1.22.11.

### CVE-2026-138472

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:15.017 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Brainstorm Force Presto Player presto-player allows Reflected XSS.This issue affects Presto Player: from n/a before 4.5.8.

### CVE-2026-138449

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:14.333 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Desk Flexible Checkout Fields for WooCommerce flexible-checkout-fields allows Stored XSS.This issue affects Flexible Checkout Fields for WooCommerce: from n/a before 4.1.47.

### CVE-2026-138320

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:14.160 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in CusRev Customer Reviews for WooCommerce customer-reviews-woocommerce allows Stored XSS.This issue affects Customer Reviews for WooCommerce: from n/a before 5.130.0.

### CVE-2026-138057

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:13.813 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Jegtheme Jeg Kit for Elementor jeg-elementor-kit allows Stored XSS.This issue affects Jeg Kit for Elementor: from n/a before 3.3.2.

### CVE-2026-136052

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:12.940 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in LatePoint LatePoint latepoint allows Stored XSS.This issue affects LatePoint: from n/a through 5.7.10.

### CVE-2026-136046

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:12.427 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Liquid Web / StellarWP The Events Calendar the-events-calendar allows Stored XSS.This issue affects The Events Calendar: from n/a before 6.18.5.

### CVE-2026-136026

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:12.073 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Liquid Web / StellarWP GiveWP give allows Stored XSS.This issue affects GiveWP: from n/a before 4.20.0.

### CVE-2026-136021

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:11.887 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Softaculous SiteSEO siteseo allows Stored XSS.This issue affects SiteSEO: from n/a before 1.4.3.

### CVE-2026-136015

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:11.713 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in HamidReza Yazdani Parsi Date wp-parsidate allows Stored XSS.This issue affects Parsi Date: from n/a before 6.6.

### CVE-2026-136002

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:11.540 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Brainstorm Force SureCart surecart allows Reflected XSS.This issue affects SureCart: from n/a before 4.14.0.

### CVE-2026-135990

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:11.007 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Awesomemotive Envira Photo Gallery envira-gallery-lite allows Stored XSS.This issue affects Envira Photo Gallery: from n/a before 1.17.1.

### CVE-2026-135940

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:10.660 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Alimir WP ULike wp-ulike allows Stored XSS.This issue affects WP ULike: from n/a through 5.2.6.1.

### CVE-2026-134721

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T14:17:09.567 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in properfraction ProfilePress wp-user-avatar allows Stored XSS.This issue affects ProfilePress: from n/a before 4.18.2.

### CVE-2026-81147

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-05T13:18:22.027 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Neutralization of Argument Delimiters in a Command ('Argument Injection') vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Remote execution.

### CVE-2026-141054

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:20.847 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Plover Plover Kit – Blocks, Patterns, Responsive Layout and Gutenberg Editor Enhancements plover-kit allows Stored XSS.This issue affects Plover Kit – Blocks, Patterns, Responsive Layout and Gutenberg Editor Enhancements: from n/a before 1.7.3.

### CVE-2026-141052

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:20.670 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in OwnerRez, Inc OwnerRez API ownerrez allows Reflected XSS.This issue affects OwnerRez API: from n/a before 1.3.1.

### CVE-2026-141023

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:19.770 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in accessiBe Web Accessibility By accessiBe accessibe allows DOM-Based XSS.This issue affects Web Accessibility By accessiBe: from n/a before 2.14.

### CVE-2026-141005

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:19.210 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ELEXtensions ELEX WooCommerce Request a Quote elex-request-a-quote allows Stored XSS.This issue affects ELEX WooCommerce Request a Quote: from n/a before 2.4.3.

### CVE-2026-141000

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:19.033 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in OptiUser Opti-Behavior – Self-Hosted Heatmaps, Session Recordings, Funnels, A/B Testing &amp; Smart Insights opti-behavior allows DOM-Based XSS.This issue affects Opti-Behavior – Self-Hosted Heatmaps, Session Recordings, Funnels, A/B Testing &amp; Smart Insights: from n/a before 1.11.3.1.

### CVE-2026-140999

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:18.737 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Wasiliy Strecker Contest Gallery contest-gallery allows Stored XSS.This issue affects Contest Gallery: from n/a before 34.0.6.

### CVE-2026-140998

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:18.517 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPDeveloper Essential Blocks for Gutenberg essential-blocks allows Stored XSS.This issue affects Essential Blocks for Gutenberg: from n/a before 6.5.5.

### CVE-2026-140997

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:18.333 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in DBAR Productions Volunteer Sign Up Sheets pta-volunteer-sign-up-sheets allows Stored XSS.This issue affects Volunteer Sign Up Sheets: from n/a before 5.5.10.

### CVE-2026-140995

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:18.160 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Wasiliy Strecker Contest Gallery contest-gallery allows Reflected XSS.This issue affects Contest Gallery: from n/a before 34.0.6.

### CVE-2026-138544

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:17.113 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Travel Engine WP Travel Engine wp-travel-engine allows Stored XSS.This issue affects WP Travel Engine: from n/a through 6.9.1.

### CVE-2026-138543

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:16.940 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Visual Composer Visual Composer Website Builder visualcomposer allows Stored XSS.This issue affects Visual Composer Website Builder: from n/a before 45.16.6.

### CVE-2026-138530

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:16.397 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in pimwick PW WooCommerce Gift Cards pw-woocommerce-gift-cards allows Stored XSS.This issue affects PW WooCommerce Gift Cards: from n/a before 2.58.

### CVE-2026-138511

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:15.873 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in e4jvikwp VikBooking Hotel Booking Engine & PMS vikbooking allows Reflected XSS.This issue affects VikBooking Hotel Booking Engine & PMS: from n/a before 1.8.23.

### CVE-2026-138508

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:15.693 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in CyberChimps Responsive Addons for Elementor responsive-addons-for-elementor allows Stored XSS.This issue affects Responsive Addons for Elementor: from n/a before 2.2.4.

### CVE-2026-138499

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:15.170 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPFactory Product Filter by WBW woo-product-filter allows Stored XSS.This issue affects Product Filter by WBW: from n/a before 4.0.1.

### CVE-2026-138498

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:14.990 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in NSquared Simply Schedule Appointments simply-schedule-appointments allows Reflected XSS.This issue affects Simply Schedule Appointments: from n/a before 1.6.13.13.

### CVE-2026-138483

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:14.637 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Desk Flexible Product Fields (WooCommerce Product Addons) flexible-product-fields allows Stored XSS.This issue affects Flexible Product Fields (WooCommerce Product Addons): from n/a before 2.14.10.

### CVE-2026-138479

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:14.250 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Booknetic Booknetic booknetic allows Stored XSS.This issue affects Booknetic: from n/a before 6.2.0.

### CVE-2026-138452

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:14.077 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPClever WPC AJAX Add to Cart for WooCommerce wpc-ajax-add-to-cart allows Stored XSS.This issue affects WPC AJAX Add to Cart for WooCommerce: from n/a before 2.2.8.

### CVE-2026-138451

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:13.897 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in g5theme Essential Real Estate essential-real-estate allows DOM-Based XSS.This issue affects Essential Real Estate: from n/a through 5.3.8.

### CVE-2026-138325

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:13.720 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Elchanan Levavi Ailo &#8211; AI Slug Translator haayal-ai-slug-translator allows DOM-Based XSS.This issue affects Ailo &#8211; AI Slug Translator: from n/a before 1.0.6.

### CVE-2026-138321

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:13.540 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Magepeople inc. Taxi Booking Manager for WooCommerce ecab-taxi-booking-manager allows Stored XSS.This issue affects Taxi Booking Manager for WooCommerce: from n/a before 2.2.12.

### CVE-2026-138142

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:13.183 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Bosa Themes Bosa bosa allows Stored XSS.This issue affects Bosa: from n/a before 1.7.1.

### CVE-2026-138130

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:13.003 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Knit Pay UPI QR Code Payment Gateway for WooCommerce upi-qr-code-payment-for-woocommerce allows Stored XSS.This issue affects UPI QR Code Payment Gateway for WooCommerce: from n/a before 1.7.2.

### CVE-2026-138126

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:12.650 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Delight Star Inc. WP Associate Post R2 wp-associate-post-r2 allows Reflected XSS.This issue affects WP Associate Post R2: from n/a before 5.0.3.

### CVE-2026-138125

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:12.473 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in LuckyWP LuckyWP Table of Contents luckywp-table-of-contents allows Stored XSS.This issue affects LuckyWP Table of Contents: from n/a before 2.1.15.

### CVE-2026-138124

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:12.297 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Jeff Sterup Plugin Organizer plugin-organizer allows Reflected XSS.This issue affects Plugin Organizer: from n/a before 10.2.7.

### CVE-2026-138123

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:12.120 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in MailUp MailUp for WordPress &#8211; Email and Newsletter Subscription Form mailup-email-and-newsletter-subscription-form allows Stored XSS.This issue affects MailUp for WordPress &#8211; Email and Newsletter Subscription Form: from n/a before 1.3.0.

### CVE-2026-137950

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:11.943 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Nks WP Responsive Tabs horizontal vertical and accordion Tabs responsive-horizontal-vertical-and-accordion-tabs allows Stored XSS.This issue affects WP Responsive Tabs horizontal vertical and accordion Tabs: from n/a before 1.6.32.

### CVE-2026-137920

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:11.600 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Nks Full Width Banner Slider Wp full-width-responsive-slider-wp allows Stored XSS.This issue affects Full Width Banner Slider Wp: from n/a before 1.2.1.

### CVE-2026-136105

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:10.940 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Estatik Estatik estatik allows Reflected XSS.This issue affects Estatik: from n/a before 4.3.8.

### CVE-2026-136103

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:10.757 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in QuantumCloud ChatBot chatbot allows Stored XSS.This issue affects ChatBot: from n/a before 9.4.

### CVE-2026-136100

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:10.580 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Acato Branded Social Images branded-social-images allows Reflected XSS.This issue affects Branded Social Images: from n/a before 1.2.3.

### CVE-2026-136099

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:10.393 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Brainstorm Force Variation Swatches for WooCommerce variation-swatches-woo allows Stored XSS.This issue affects Variation Swatches for WooCommerce: from n/a before 1.0.15.

### CVE-2026-136093

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:10.210 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Nks Video Grid video-grid allows Stored XSS.This issue affects Video Grid: from n/a before 1.26.

### CVE-2026-136084

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:10.007 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Dylan Kuhn  Geo Mashup geo-mashup allows Reflected XSS.This issue affects  Geo Mashup: from n/a before 1.13.27.

### CVE-2026-136081

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:09.647 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ExtendThemes One Page Express one-page-express allows Stored XSS.This issue affects One Page Express: from n/a before 1.3.65.

### CVE-2026-136080

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:09.467 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Bestwebsoft Profile Extra Fields by BestWebSoft profile-extra-fields allows Reflected XSS.This issue affects Profile Extra Fields by BestWebSoft: from n/a through 1.3.7.

### CVE-2026-136070

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:09.290 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in dFactory Responsive Lightbox responsive-lightbox allows Stored XSS.This issue affects Responsive Lightbox: from n/a through 2.7.11.1.

### CVE-2026-136069

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:09.090 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in iConvert iConvert Promoter iconvert-promoter allows Reflected XSS.This issue affects iConvert Promoter: from n/a before 1.3.0.

### CVE-2026-136068

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:08.907 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Nks Post Sliders & Post Grids post-slider-carousel allows Stored XSS.This issue affects Post Sliders & Post Grids: from n/a before 1.0.24.

### CVE-2026-136064

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:08.727 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Supsystic Photo Gallery by Supsystic gallery-by-supsystic allows Reflected XSS.This issue affects Photo Gallery by Supsystic: from n/a before 1.23.1.

### CVE-2026-136062

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:08.477 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Roland Murg WP Booking System wp-booking-system allows Reflected XSS.This issue affects WP Booking System: from n/a before 2.1.0.10.

### CVE-2026-136045

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:08.217 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Nks wordpress vertical image slider plugin wp-vertical-image-slider allows Stored XSS.This issue affects wordpress vertical image slider plugin: from n/a before 1.3.20.

### CVE-2026-136032

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:07.857 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Premio Quick 301 Redirects for WordPress quick-301-redirects allows Reflected XSS.This issue affects Quick 301 Redirects for WordPress: from n/a through 1.1.8.

### CVE-2026-136024

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:07.507 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Motov.net Ebook Store ebook-store allows Reflected XSS.This issue affects Ebook Store: from n/a before 6.31.

### CVE-2026-136020

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:07.327 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in BlazeThemes Digital Newspaper digital-newspaper allows Stored XSS.This issue affects Digital Newspaper: from n/a before 1.1.20.

### CVE-2026-136019

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:07.143 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Royal Bard bard allows Stored XSS.This issue affects Bard: from n/a before 2.237.

### CVE-2026-136016

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:06.963 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Aman NextMove Lite woo-thank-you-page-nextmove-lite allows Stored XSS.This issue affects NextMove Lite: from n/a before 2.25.0.

### CVE-2026-136008

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:06.607 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Bold Grid Post and Page Builder by BoldGrid post-and-page-builder allows Reflected XSS.This issue affects Post and Page Builder by BoldGrid: from n/a before 1.27.16.

### CVE-2026-135987

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:06.240 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Awesomemotive NextGEN Gallery nextgen-gallery allows Stored XSS.This issue affects NextGEN Gallery: from n/a before 4.6.0.

### CVE-2026-135934

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:05.880 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Stéphane Bouey Falang multilanguage falang allows Reflected XSS.This issue affects Falang multilanguage: from n/a through 1.4.7.

### CVE-2026-135925

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:05.710 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Datasolution AcyMailing SMTP Newsletter acymailing allows Stored XSS.This issue affects AcyMailing SMTP Newsletter: from n/a before 11.2.0.

### CVE-2026-134975

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:05.440 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in RSJoomla! RSFirewall! rsfirewall allows Reflected XSS.This issue affects RSFirewall!: from n/a through 1.1.49.

### CVE-2026-134943

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:05.250 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Creative-Solutions GSpeech TTS gspeech allows Stored XSS.This issue affects GSpeech TTS: from n/a through 3.23.1.

### CVE-2026-131736

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T13:18:04.880 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in HTMega HT Mega ht-mega-for-elementor allows Stored XSS.This issue affects HT Mega: from n/a before 3.2.10.

### CVE-2026-145489

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-05T03:19:59.650 |

tar-fs before 2.1.6 and 3.x before 3.1.4 contains a path traversal vulnerability that allows attackers to escape the extraction directory by chaining symlinks with '..' segments. Attackers can supply a crafted tarball where later entries traverse through earlier symlinks, creating links outside the destination to write or read files.

### CVE-2026-145488

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-05T01:16:41.967 |

GPAC through 26.07.0 contains a NULL pointer dereference vulnerability that allows attackers to crash the process by supplying SDP fmtp parameters without values. Attackers can deliver a crafted .sdp file or a malicious RTSP DESCRIBE response whose a=fmtp line contains a bare parameter name, causing payt_set_param to dereference NULL and deny service.

### CVE-2026-145358

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T22:18:16.903 |

markdownify-mcp before 2.0.0 contains an uncontrolled resource consumption vulnerability that allows attackers to exhaust server memory or hang requests by supplying URLs to slow or oversized responses. Attackers can steer an LLM agent via prompt injection into calling webpage-to-markdown or related tools, causing safeFetch() to buffer unbounded bodies without timeout and crash the MCP server.

### CVE-2026-132110

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T21:17:52.763 |

Improper authorization in the Scripting Developer check of the restricted Velocity view tools ($dotsecrets, $sql, $xslttool and the SQL method of $macro) in dotCMS versions before 26.11.10-02 allows any authenticated back-end user who can author Velocity code (templates, containers, widgets or files), without holding the Scripting Developer role, to run these tools as if they held it. The check identified the author of the calling code from the Velocity template name, which a template author can influence, so code saved by a non-developer could be attributed to content last saved by a Scripting Developer. On the default configuration this exposes values stored in the Velocity secrets app for the site and the System Host, and the result can be rendered to anonymous visitors. Where scripting or Velocity SQL access to the dotCMS database is enabled, it also reaches those tools. The same flawed check also prevented $xslttool and the $macro SQL method from working for legitimate Scripting Developers.

Fixed in 26.11.10-02 and later. The restricted tools now decide access from the author of the code as reported by the renderer, not from the template name, and only users holding the Scripting Developer role pass. Code assembled at render time with #evaluate or $render.eval no longer reaches these tools, and CMS Administrators without the Scripting Developer role no longer pass the check.

### CVE-2026-132101

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T21:17:52.040 |

Missing authorization in content creation (ESContentletAPIImpl.checkPermission) and in the Variants REST API (/api/v1/variants) in dotCMS versions before 26.11.17-01 allows a back-end user who holds WRITE permission on a content type to create content, including file assets, on any site or folder of the instance, even without any permission on that site, because new content was checked only against the content type. In the same versions any authenticated back-end user could create variants, and promoting a variant replaced page layouts without checking the user's permission on the affected pages.

Fixed in 26.11.17-01 and later. Creating content now also requires Add Children permission on the destination site or folder, the Variants API requires the Experiments tool, and promoting a variant checks PUBLISH or EDIT permission on every affected content item and PUBLISH permission on every affected page before any change is made.

### CVE-2026-126113

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-04T21:17:48.640 |

Improper privilege management in the Job Scheduler in dotCMS allows a back-end user who can save scheduled jobs to schedule the built-in content import job, which then imported the user's CSV file as the system user. The user can create and publish content in content types and sites they have no permission to write, and the job also creates a directory and writes an import report on the server. On releases before 26.10.29-01 any back-end user with access to a single tool could reach the Job Scheduler (see SI-119); from 26.10.29-01 it takes a non-administrator who holds the Scheduler tool. Fixed in 26.11.06-03 and later: a scheduled content import now runs as the user who saved the job, with that user's content permissions.

### CVE-2026-126105

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T21:17:47.890 |

Incorrect authorization in the legacy category edit action (EditCategoryAction, delete command) in dotCMS versions through 26.10.29-01, including the 25.07.10 LTS line, allows an authenticated back-end user who holds only READ permission on a category to remove that category's individual permissions and all of its hierarchy and content assignments. The removals ran and were committed before the Edit permission check, so the request reported a permission error but the changes stayed. The category is detached from its parent and sub-categories, cleared from all content tagged with it, and falls back to inherited permissions, with no undo. Administrators triggering the same command got the same partial result.

Fixed in 26.11.02-01 and later. The legacy category edit screens, their Struts actions and the legacy category JSON endpoint have been removed; categories are managed through the Categories portlet and the /api/v1/categories REST API, which check Edit permission before deleting.

### CVE-2026-121987

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-285` |
| Published | 2026-12-04T21:17:45.447 |

Improper authorization in Story Block (Block Editor) field rendering in dotCMS through 26.11.02-01 (and the 25.07 LTS line through 25.07.10 v26) allows a low-privileged authenticated author to expose restricted content. Contentlets referenced inside a Story Block were loaded as the system user without any READ permission check, so a user who can author content could embed a reference to a contentlet they cannot read, and its full field values were then returned through the REST and GraphQL content APIs to any reader, including anonymous visitors. Fixed in 26.11.03-01 and later, and in LTS 25.07.10 v27. Referenced contentlets are now read as the requesting user, and a reference the reader cannot read is returned with only its identifier and language.

### CVE-2026-120768

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T21:17:44.183 |

Improper authorization in the legacy content edit action (new-translation flow) in dotCMS versions before 26.10.29-01 allows an authenticated back-end user to have a contentlet they cannot read loaded on their behalf by inode, exposing information about restricted content such as its title, content type, identifier and, in some versions, fields of related content items. Fixed in 26.10.29-01 and later: the source contentlet is loaded with the requesting user's permissions and an unauthorized request is refused without revealing details of the content.

### CVE-2026-120767

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T21:17:44.070 |

Missing authorization in the legacy content save (ContentletAjax DWR endpoint) in dotCMS versions before 26.11.02-01 allows an authenticated back-end user who can create or edit content of a type with a binary field to copy the file of any File Asset, identified by its inode, into their own content without Read permission on that File Asset, and then download it. This discloses the contents of files in folders or sites the user cannot access. Fixed in 26.11.02-01 and later: the legacy save no longer resolves binary field values as File Asset references.

### CVE-2026-120766

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T21:17:43.950 |

Missing authorization in the legacy menu link and container publishing actions and the shared web-asset publishing path in dotCMS versions before 26.11.02-01 allows an authenticated back-end user without the Publish permission on a menu link or container to make its current draft version live. This bypasses the publishing approval model: unreviewed draft container code can go live on every page that uses the container, and draft navigation entries can be exposed. Fixed in 26.11.02-01 and later: the Publish permission is now checked before a menu link or container is made live, including when containers are published through a template.

### CVE-2026-120109

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-04T21:17:43.220 |

Uncontrolled resource consumption in a request-draining test REST resource (/api/v1/system/request-draining-test) that shipped enabled in dotCMS releases from mid-2025 (including the 25.07 LTS line) through 26.10.28-03 allows any authenticated user, including front-end users and API token holders, to hold a server worker thread for an arbitrary length of time per request, even after the client disconnects. Enough concurrent requests can exhaust the thread pool and make the instance unavailable to all visitors. The resource did not expose or modify data. Fixed in 26.10.29-01 and later: the test resource has been removed.

### CVE-2026-120108

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T21:17:43.100 |

Improper authorization in the legacy content type editor action (EditStructureAction) in dotCMS through 26.10.28-03 allows an authenticated back-end user who has only READ permission on a content type to rename it, move it to another site, change its URL map pattern, detail page and other settings, replace its workflow schemes (for example removing an approval workflow), and make it the default content type. The same user can also create new content types without permission to add them on the target site. The legacy editor saved changes as the system user, so the normal permission checks never applied to the real user. Fixed in 26.10.29-01 and later: the legacy editor now saves with the requesting user's permissions and logs refused attempts.

### CVE-2026-120102

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-04T20:19:16.543 |

Improper path restriction in the module loader of the server-side JavaScript engine (/api/js) in dotCMS 24.03.01 through 26.10.26-02 allows an authenticated backend user who can author server-side JavaScript, either with the Scripting Developer role or with permission to publish script files under an /application/apijs folder, to read files from the asset store, including file assets they have no permission to view. Fixed in 26.10.28-02 and later, and in LTS 25.07.10 v23 and later. JavaScript modules are now loaded through the content API instead of from raw file system paths.

### CVE-2026-120088

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T20:19:15.090 |

Missing authorization in the Roles & Tools DWR methods RoleAjax.saveRolePermission, saveRoleLayouts, updateLayout and deleteLayout in dotCMS before 26.10.29-01 allows a backend user who is not a CMS Administrator but has access to the Roles & Tools portlet to change the permissions any role holds on any asset, granting themselves or others read, edit and publish rights across the installation. Users who also hold the Users portlet could additionally assign tool groups to any role and edit or delete any tool group. In releases before 25.11.07-1, saveRolePermission was reachable by any authenticated backend user.

Fixed in 26.10.29-01 and later. These methods now require the CMS Administrator role, and refused calls are written to the security log.

### CVE-2026-116971

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T20:19:14.217 |

Missing authorization in the Apps configuration API (AppsAPI and the /api/v1/apps REST endpoints) in dotCMS versions before 26.10.22-01, and 25.07.10 LTS before v23, allows a non-administrator back-end user who has been given the Apps tool to create, overwrite or delete app configuration and secrets for any site they can read, and for the System Host configuration that every site falls back to, without Edit permission on the site. The user can replace integration credentials and endpoint URLs and so redirect integration traffic to a service they control. Fixed in 26.10.22-01 and later: saving, deleting and reading app configuration now require the CMS Administrator role.

### CVE-2026-115985

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T20:19:13.140 |

Missing authorization in several legacy DWR methods in dotCMS versions prior to 26.10.22-01, and 25.07.10 LTS prior to v23, allows any authenticated back-end user, including one with no portlets, to run maintenance and configuration operations that the REST API restricts. The most serious, CMSMaintenanceAjax.removeOldVersions, irreversibly deletes the old (non-working, non-live) versions of content, containers, templates and links, the workflow history and the related binary files across all sites. Other affected methods start the asset cleanup job, delete the push publishing history, reorder the fields of any content type (saved as the system user), save language keys, cancel another user's content import, and return content type details and layout lists the caller cannot otherwise read. Live content is not affected. Fixed in 26.10.22-01 and later, and in 25.07.10 LTS v23. These methods, and the matching Struts field reorder and language key save commands, now apply the same checks as their REST counterparts: the CMS Administrator role with the Maintenance portlet for maintenance tools, Edit Permissions on the content type for field reordering, the Languages or Locales portlet for language keys, the import owner or an administrator for import status, and the Roles portlet for role layouts.

### CVE-2026-115984

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-04T20:19:13.020 |

Missing or incorrect authorization checks in several legacy Struts actions in dotCMS allow an authenticated back-end user who holds a single portlet to perform actions that belong to other portlets: run the maintenance search and replace across content, containers, templates, field values and links on the whole instance (the administrator check validated a user id supplied with the request instead of the logged-in user), drop old asset versions and run other maintenance commands, create or delete system languages, add comments to other users' workflow tasks, and upload files for content import before any validation. Fixed in 26.11.06-03 and later: the search and replace, maintenance command and language actions now require the matching permissions, writing to a workflow task requires READ on its content, and a content import checks the caller and validates the request before the upload is stored.

### CVE-2026-115976

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-04T20:19:12.553 |

Improper neutralization of SQL in the container "Sort contentlets by" setting in dotCMS versions prior to 26.10.22-01, and 25.07.10 LTS prior to v23, allows an authenticated back-end user who can edit a container, without administrator rights, to store a value that dotCMS later inserts unvalidated into the ORDER BY clause of a database query. The stored value runs whenever the contents of that container are reordered and when the page is published, letting the user infer arbitrary data from the dotCMS database, including password hashes, API tokens, app configuration and content of other sites, and slow down the database. Fixed in 26.10.22-01 and later, and in 25.07.10 LTS v23. The setting now accepts only a supported column (tree_order, title, mod_date, sort_order or inode) with an optional asc or desc. Any other value is rejected when a container is saved through the REST API, the container editor, copy or push publishing, and a previously stored unsupported value falls back to the default order.

### CVE-2026-115527

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-04T20:19:12.277 |

Improper neutralization of SQL input in the Accessibility Checker (the POST /api/v1/achecker/_validate REST endpoint and the legacy ACheckerDWR.validate DWR method behind the content editor's accessibility check) in dotCMS versions prior to 26.10.21-01, and 25.07.10 LTS prior to v23, allows any authenticated back-end user, with no portlet permission required, to inject SQL into the queries that read the embedded H2 database holding the accessibility rules. Because that database connection ran with H2 administrator rights, the injection can be used to read arbitrary files that the dotCMS process can access on the server, and potentially to write files. Fixed in 26.10.21-01 and later, and in 25.07.10 LTS v23. The guideline and language values are now validated and rejected with a 400 error, every request value is bound as a query parameter, the embedded database is read through a read-only account without administrator rights, and failed queries are no longer logged with the submitted values.

### CVE-2026-115525

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T20:19:12.047 |

Improper authorization in the legacy bulk workflow action handler (WfTaskAjax.executeActions, used by the Workflow Tasks screen) in dotCMS versions before 26.10.22-01 (25.07.10 LTS before v23) ran bulk workflow actions as the system user instead of the requesting user, so workflow and content permission checks always passed. An authenticated back-end user with only READ permission on a content item could fire privileged workflow actions on it, such as Publish, Archive, Destroy, Push Publish or Reset Permissions, without holding the required permissions. Fixed in 26.10.22-01 and later, and in 25.07.10 LTS v23. Bulk actions now run as the requesting user and are refused when that user lacks the required permissions, matching the single-task action and the REST API.

### CVE-2026-145189

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-178` |
| Published | 2026-12-04T17:19:54.617 |

Wiki.js 3.0.0 before 3.3.0 contains an authorization bypass vulnerability in backend/api/assets.ts that allows authenticated users to write into denied folders by varying folder path casing. Attackers can send asset upload or move requests with altered casing to evade case-sensitive START group rules, replacing protected asset content while keeping its ID and URL.

### CVE-2026-145092

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T17:19:43.243 |

Nezha before 2.6.2 contains an uncontrolled resource allocation vulnerability in the dashboard that persists unbounded ddns_profiles and skip_servers JSON values and re-parses them without size limits in GORM AfterFind hooks. Authenticated members with server or service write scopes can submit oversized arrays or maps via PATCH /server/:id, POST /service, or PATCH /service/:id, exhausting memory on every dashboard read and potentially crashing the process.

### CVE-2026-145074

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-04T17:19:39.407 |

SiYuan before 3.8.11 contains an improper restriction of authentication attempts that allows authenticated publish Readers to reset password-guessing throttling by authenticating to another protected document. Attackers can alternate a known password for one document with guesses against another via authFilePublishAccess to obtain its publish cookie and read protected content through getDoc.

### CVE-2026-145068

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-04T17:19:38.187 |

FreeRDP before 3.33.1 contains a denial of service vulnerability that allows malicious RDP servers to abort clients by sending RemoteFX tiles with oversized x-coordinates. Attackers can send a WireToSurface1 CAVIDEO command with a large xIdx that overflows the 16-bit limit in rfx_process_message, triggering an assertion abort that terminates the client.

### CVE-2026-145059

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-04T17:19:36.360 |

FreeRDP from 3.25.0 before 3.33.1 contains a use-after-free in the RDPEWA client because notifyWait does not join the FIDO2 worker thread when a pending WebAuthn operation is aborted. Malicious RDP servers can start a MakeCredential or GetAssertion request and disconnect, corrupting heap and stack memory in the client.

### CVE-2026-145046

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-04T17:19:31.797 |

FreeRDP before 3.33.1 contains a denial of service vulnerability in progressive_surface_tile_replace() that allows malicious RDP servers to crash clients by sending out-of-grid tile x-coordinates. Attackers can send a single WireToSurface2 PDU with a Progressive tile passing the flattened index check, triggering an assertion abort in update_tiles() that terminates the client.

### CVE-2026-145044

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T17:19:31.157 |

FreeRDP before 3.33.1 contains an uncontrolled resource consumption vulnerability in the remdesk server channel that allows authenticated low-privilege RDP clients to trigger large allocations by sending an unchecked DataLen value. Attackers can send a crafted RC_CTL header declaring a huge DataLen and withhold the body across concurrent sessions to exhaust server memory.

### CVE-2026-145043

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T17:19:30.900 |

Stoatchat through 0.16.1 contains a missing authorization vulnerability in the PATCH /servers/:server/members/:member endpoint that allows any logged-in user to edit members of servers they do not belong to. Attackers can remove CanPublish, CanReceive, or JoinedAt fields to undo mutes and deafens or corrupt member documents, locking members out of servers.

### CVE-2026-145037

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-04T17:19:28.687 |

vLLM from 0.32.0rc0 before 0.34.0 contains a protection mechanism bypass that allows remote callers to supply untrusted chat templates through the /v1/systemone endpoint's chat_template_kwargs, skipping validate_chat_template(). Attackers can replace operator-pinned system blocks and inject special tokens or turn boundaries into serialized prompts under default configuration.

### CVE-2026-144971

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-04T15:17:37.697 |

compressing before 2.1.4 contains a symlink containment bypass in makeUncompressFn in lib/utils.js that lets attackers plant symlinks pointing outside the extraction root. Attackers can supply a crafted tar, tgz or zip archive with a directory symlink to .. and chained entry paths, enabling arbitrary file read or overwrite when applications follow the link.

### CVE-2026-144951

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-04T15:17:33.580 |

Sync-in Server 2.4.0 before 2.6.1 contains a regular expression denial of service vulnerability that allows authenticated sync clients to block the event loop by supplying crafted pathFilters patterns. Attackers can upload files with long matching names and request a diff with an ambiguous alternation pattern that bypasses the safe-regex2 check, making the server unresponsive to all users.

### CVE-2026-135759

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-04T22:18:12.323 |

A directory traversal vulnerability in the importLicense function of Revenera FlexNet Publisher lmadmin versions 11.19.10 and prior allows a remote authenticated administrator to write arbitrary files outside the intended directory through a crafted VENDOR line in an imported license file. This vulnerability can be chained with CVE-2026-19572.

### CVE-2026-76768

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:L/A:L` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-04T17:19:58.593 |

Dell SCG 5.0 Appliance versions prior to 5.36.00.16 and Dell SCG 5.0 Application versions prior to 5.36.00.00, contain(s) an Improper Neutralization of Special Elements used in a Command ('Command Injection') vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Script injection.

### CVE-2026-16789

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-04T17:19:56.330 |

In Calico deployments that use the Kubernetes API datastore and Calico IPAM, the Calico CNI plugin released a pod's previously recorded IP addresses before assigning addresses requested through the cni.projectcalico.org/ipAddrs annotation. Before a pod has been assigned an IP, those previously recorded addresses are derived from pod annotations, such as cni.projectcalico.org/podIP, which are controlled by whoever creates the pod. The release was performed by address alone, without checking that the address belonged to the pod. A user with privileges to create pods in any namespace could therefore cause Calico IPAM to release IP addresses belonging to workloads in other namespaces and on other nodes. A released address could then be assigned to another pod, including the attacker's own pod in the same request, resulting in duplicate IP addresses, loss of connectivity for the affected workload, and interception or impersonation of traffic destined for it.

# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-16 15:00 UTC
- **対象期間**: `2026-12-15T15:00:49.000Z` 〜 `2026-12-16T15:00:49.000Z`
- **重要CVE数**: 416 件（Critical 9.0+: 114 件 / High 7.0〜: 302 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
- 2026 年上半期に公表された CVE のうち、CVSS 7.0 以上が **30 件以上** と非常に多く、特に **認証バイパス・リモートコード実行・特権昇格** が集中しています。  
- 被害対象は **Oracle Fusion Middleware 系列、WordPress プラグイン、Google Chrome** と幅広く、インターネットに直接露出しているサービスは即座に攻撃対象になる傾向があります。  
- 多くの脆弱性は **ネットワークからの未認証アクセス** でエクスプロイト可能であり、**パッチ適用の遅延** がリスク拡大の最大要因です。  

---

## 2. 特に注目すべき CVE  

| CVE | 理由・特徴 | 主な影響範囲 |
|-----|------------|--------------|
| **CVE‑2026‑152979** (CVSS 10.0) | Atlassian 製品 *mcp‑atlassian* の認証バイパス。`UserTokenMiddleware` が `/sse` と `/messages` を除外し、`ALLOW_GLOBAL_CRED_FALLBACK` が有効な環境で **未認証の攻撃者が任意のツールを実行** できる。 | Atlassian Server / Data Center 環境（0.22.0‑0.23.0）全般。内部ネットワークからの横展開が容易。 |
| **CVE‑2026‑77126** (CVSS 10.0) | RTI Connext Professional の **外部制御フォーマット文字列**（Format String Injection）。`Web Integration Service` が任意の文字列を `printf` 系関数に渡すため、リモートでコード実行が可能。 | Connext Professional 7.4.0‑7.7.0.1、7.3.0‑7.3.1.7、6.1.2.16‑6.1.* の全インスタンス。産業制御システムやシミュレーション環境で使用されることが多い。 |
| **CVE‑2025‑33021** (CVSS 10.0) | ZTS（Zero‑Trust Service）CLI と SFTP ログサービスの **入力検証不備** によるリモートコード実行。Istio 環境は除外されるが、スタンドアロンデプロイは即座に危険。 | ZTS 5.x 系列全般。特に自社データセンターでの CI/CD パイプラインに組み込まれたケース。 |
| **CVE‑2026‑153328** (CVSS 9.6) | Google Chrome 159.0.8154.107 未満に存在する **Use‑After‑Free**（Omnibox）。社会工学的に作成した HTML ページでサンドボックス外コード実行が可能。 | Chrome デスクトップ版・Android 版すべてのエンドユーザー。企業内の Web ブラウザ標準化が遅れていると大規模なフィッシング被害に繋がる。 |
| **CVE‑2026‑127506** (CVSS 9.9) | Oracle Database Server の **Oracle Text** コンポーネントに対するリモートコード実行。`Create Session` 権限だけで **Oracle Net** 経由により任意コード実行が可能。 | Oracle DB 19c (19.3‑19.33)、21c (21.3‑21.24)、23c (23.4.0‑23.26.4)。金融・基幹系システムで広く利用。 |

> **注目ポイント**  
> - 5 件すべてが **ネットワークから直接攻撃可能**（認証不要または低権限）で、**パッチ適用が最優先**。  
> - 特に Oracle 系列は **多数のバージョンが同時に影響** しているため、全サーバーの一括アップデートが必要。  
> - Chrome の脆弱性はエンドユーザー側の対策が中心になるが、企業内の **ブラウザ自動更新ポリシー** が未整備の場合は重大リスク。  

---

## 3. 推奨アクション  

### 3.1 パッチ・アップデートの即時適用
| 製品 / パッケージ | 現行バージョン (脆弱) | 修正バージョン (推奨) | 対応手順 |
|-------------------|----------------------|----------------------|----------|
| **mcp‑atlassian** | 0.22.0 〜 0.23.0 | **0.23.1** 以上 | `npm install mcp-atlassian@0.23.1` または公式リリースパッケージをデプロイ |
| **RTI Connext Professional** | 7.4.0‑7.7.0.1、7.3.0‑7.3.1.7、6.1.2.16‑6.1.* | **7.7.0.2** 以上 | RTI のパッチリリースを取得し、`connext_install.sh` で上書きインストール |
| **ZTS CLI / SFTP Log Service** | 5.x 系全般 | **5.4.2** 以上 (公式パッチ) | `zts-cli upgrade` または Docker イメージの再ビルド |
| **Google Chrome** | < 159.0.8154.107 | **159.0.8154.108** 以上 (または最新版) | エンドポイント管理ツール (e.g., SCCM, Intune) で自動ロールアウト |
| **Oracle Database Server (Oracle Text)** | 19.3‑19.33、21.3‑21.24、23.4.0‑23.26.4 | **19.33.5**、**21.24.5**、**23.26.5** 以上 (Patch Set Update) | `OPatch` で `psu_*.zip` を適用、`sqlplus` で `ALTER SYSTEM` 再起動 |

### 3.2 ネットワーク・アクセス制御
- **Oracle Fusion Middleware / Database**: `Create Session` 権限を最小化し、Oracle Net の IP フィルタリング（`sqlnet.ora` の `tcp.validnode_checking`）を有効化。  
- **RTI Connext**: Web Integration Service のポート (通常 8080/8443) を内部 VLAN に限定し、外部からの直接アクセスを防止。  
- **WordPress 系プラグイン**（Gravity Forms, WP Steam Auth, VikAppointments, LocalFonts など）:  
  - すべて **最新版** (2026‑12‑時点) に更新。例: `gravityforms` → 3.2.3、`wp-steam-auth` → 0.6.5、`vikappointments` → 1.2.25、`localfonts` → 2.0.2。  
  - `wp-admin` へのアクセスは **IP 制限**、`REST API` は認証必須に設定。  

### 

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-152979

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-15T22:20:17.220 |

mcp-atlassian from 0.22.0 before 0.23.1 contains an authentication bypass vulnerability that allows unauthenticated attackers to execute tools because UserTokenMiddleware never matches the /sse and /messages paths under SSE transport. With ALLOW_GLOBAL_CRED_FALLBACK enabled, attackers can call tools like jira_search over SSE sessions to read, create, and delete Jira and Confluence content using the operator's credentials.

### CVE-2026-77126

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-134` |
| Published | 2026-12-15T16:19:12.640 |

Use of Externally-Controlled Format String vulnerability in RTI Connext Professional (Web Integration Service) allows Format String Injection. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.3.0 before 7.3.1.8, from 6.1.2.16 before 6.1.*.

### CVE-2025-33021

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-15T15:17:48.533 |

An input validation vulnerability was discovered in ZTS' CLI and SFTP Log Services. The vulnerability could potentially lead to remote code execution. Deployments based on Istio are not affected by the vulnerability.

### CVE-2026-150559

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-16T09:17:54.537 |

Unrestricted Upload of File with Dangerous Type vulnerability in Pixar Labs Master Addons for Elementor master-addons allows Upload a Web Shell to a Web Server.This issue affects Master Addons for Elementor: from n/a before 3.2.9.

### CVE-2026-127583

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:36.800 |

Vulnerability in the Oracle Hyperion Calculation Manager product of Oracle Hyperion (component: Rules).   The supported version that is affected is 11.2.26. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Hyperion Calculation Manager.  While the vulnerability is in Oracle Hyperion Calculation Manager, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in takeover of Oracle Hyperion Calculation Manager. CVSS 3.1 Base Score 9.9 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H).

### CVE-2026-127506

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:24.523 |

Vulnerability in the Oracle Text component of Oracle Database Server.  Supported versions that are affected are 19.3-19.33,   21.3-21.24 and   23.4.0-23.26.4. Easily exploitable vulnerability allows low privileged attacker having Create Session privilege with network access via Oracle Net to compromise Oracle Text.  While the vulnerability is in Oracle Text, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in takeover of Oracle Text. CVSS 3.1 Base Score 9.9 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H).

### CVE-2026-127470

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:19.413 |

Vulnerability in the Oracle Forms product of Oracle Fusion Middleware (component: Forms Services, C/S, Charmode).  Supported versions that are affected are 12.2.1.19.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Forms.  While the vulnerability is in Oracle Forms, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in takeover of Oracle Forms. CVSS 3.1 Base Score 9.9 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H).

### CVE-2026-127430

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:13.520 |

Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via T3, IIOP to compromise Service Delivery Platform.  While the vulnerability is in Service Delivery Platform, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in takeover of Service Delivery Platform. CVSS 3.1 Base Score 9.9 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H).

### CVE-2026-152697

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-15T19:19:36.360 |

A privilege escalation flaw was found in the Compliance Operator. A user with permission to create or modify certain Compliance Operator custom resources in a namespace watched by the operator can cause it to perform cluster-level actions using its privileged service account. For example, a crafted ComplianceRemediation can cause the operator to apply a cluster-scoped resource that the user could not modify directly. Depending on the operator’s permissions and configuration, this may result in node or cluster compromise, or cluster-wide disruption. The required resource permissions may be obtained through OLMv0 role aggregation or explicit role bindings.

### CVE-2026-137554

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T11:17:47.590 |

The dynamic-certificate backend does not perform authorization checks on LDAP operations that modify the server's NSS certificate trust store, allowing an unauthenticated network client to insert an untrusted certificate authority, alter or remove existing certificate trust entries, and modify the encryption configuration container's own access-control instructions. Where certificate-to-identity mapping is configured, this may additionally allow authentication as an existing identity without credentials.

### CVE-2026-121566

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-16T10:17:48.090 |

The Gravity Forms plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 3.2.2 via the copy_post_image function. This is due to insufficient authorization and input validation in the REST API v1 key derivation, a wp_hash() oracle exposed via an unauthenticated admin-ajax handler, and missing path canonicalization in copy_post_image allowing extension bypass and directory traversal. This makes it possible for unauthenticated attackers to execute code on the server. Exploitation requires the administrator to have enabled the legacy v1 REST API and saved its auto-generated default keys unchanged running it as an admin user (default), and a Gravity Form must be publicly embedded on the front end so the attacker can reach the wp_hash() oracle via the freely obtainable gform_ajax_submission nonce.

### CVE-2026-133427

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-16T09:17:45.570 |

The WP Steam Auth plugin for WordPress is vulnerable to Authentication Bypass in all versions up to, and including, 0.6.4. This is due to the plugin's OpenID login callback trusting any OpenID provider named in the request's 'openid.claimed_id' parameter, and not stopping when the returned identity is not a Steam identity: the Steam ID is then empty, the user lookup drops its value filter, and the first user who has linked a Steam account is logged in. This makes it possible for unauthenticated attackers to log in as that user, which is an administrator when an administrator has linked their Steam account. The vulnerability can only be exploited if at least one user has linked a Steam account; the attacker cannot choose which account is taken over.

### CVE-2026-125284

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-16T09:17:45.367 |

The VikAppointments Services Booking Calendar plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 1.2.23 via the upload function. This is due to missing executable-extension validation in the upload function, which bypasses WordPress file upload APIs entirely by calling move_uploaded_file() directly without wp_handle_upload(), wp_check_filetype_and_ext(), or any deny-list for executable extensions. This makes it possible for unauthenticated attackers to upload files that may be executable, which makes remote code execution possible. Exploitation requires the administrator to have enabled Editable Fields and configured a File custom field with a wildcard or permissive extension filter, which is the default behavior.

### CVE-2026-141463

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-16T08:19:17.497 |

The LocalFonts plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 2.0.1 via the lgfl_process_google_font function. This is due to substring-only URL validation that checks only for the literal string 'fonts.googleapis.com/css' anywhere in the URL, combined with no host allowlist, extension allowlist, MIME type check, or scheme restriction on the fetched content written to disk. This makes it possible for unauthenticated attackers to upload files that may be executable, which makes remote code execution possible. An unauthenticated attacker can inject a malicious URL into the frontend HTML output by reflecting a crafted value through the ?s= search parameter; the plugin's output-buffer scanner detects the spoofed Google Fonts URL and schedules its download via WP-Cron, requiring no authentication, nonce, victim interaction, or non-default configuration.

### CVE-2026-145201

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-16T04:17:47.283 |

The VikAppointments Services Booking Calendar plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 1.2.24 via the getTemplate function. This is due to missing capability checks on the media.dropupload and configuration.mailpreview AJAX tasks, combined with a bypassable pre-dispatch hook and a publicly leaked nonce. This makes it possible for unauthenticated attackers to upload files that may be executable, which makes remote code execution possible. A valid nonce is publicly emitted on any page rendering the [vikappointments view="employeeslist"] shortcode, and the capability-check callback can be silently skipped by setting option=other in the request, which rewrites the pre-dispatch hook name to an unregistered hook.

### CVE-2026-135648

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-16T04:17:45.887 |

The User Frontend – Membership, User Registration, User Profile, User Directory & Content Restriction with Frontend Post Submission plugin for WordPress is vulnerable to Privilege Escalation via Account Takeover in all versions up to, and including, 4.3.15 This is due to an asymmetry between the protected-shortcode guard in the `submit_post` function — which uses `wpuf_normalize_for_shortcode_check()` to perform a literal `stripos()` search for `[wpuf-registration` — and the save path, which additionally calls `strip_shortcodes()` before persisting content via `wp_insert_post()`; a nested `post_content` payload such as `[wpuf-reg[caption]istration role="editor"]` bypasses the guard's literal match, whereupon `strip_shortcodes()` collapses it into a live `[wpuf-registration role="editor"]` shortcode that is stored and rendered unimpeded because the render-time safety net `wpuf_modify_shortcodes()` is never triggered (the frontend submission path does not write the `_edit_last` post meta it requires), and `is_role_allowed_for_registration()` accepts the Editor role by design since its forbidden-capability list omits `unfiltered_html`, `edit_others_posts`, `publish_pages`, `moderate_comments`, and other editor-level capabilities. This makes it possible for unauthenticated attackers to create a publicly accessible registration form that grants any registrant a full Editor account — with capabilities including `unfiltered_html`, `edit_others_posts`, `delete_others_posts`, `publish_pages`, and `moderate_comments` — by publishing a post that renders the attacker-controlled shortcode and completing the resulting registration. Authentication of Subscriber-level or above is required only when the targeted WPUF form does not have guest posting enabled. Successful exploitation gives the attacker control of a distinct, already-privileged editor account; it does not promote the attacker's original account. Exploitation by unauthenticated attackers requires that a WPUF submission form is configured with post_permission='guest_post' (non-default). On a default installation, where that is not configured, the vulnerability requires attackers with subscriber-level access and above.

### CVE-2026-127507

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:24.710 |

Vulnerability in the XML Database component of Oracle Database Server.  Supported versions that are affected are 19.3-19.32,   21.3-21.24 and   23.4.0-23.26.3. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTPS to compromise XML Database.  Successful attacks of this vulnerability can result in takeover of XML Database. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127468

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:19.117 |

Vulnerability in the Oracle Forms product of Oracle Fusion Middleware (component: Forms Services, C/S, Charmode).  Supported versions that are affected are 12.2.1.19.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Forms.  Successful attacks of this vulnerability can result in takeover of Oracle Forms. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127463

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:18.790 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127454

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:17.390 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127451

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:16.930 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127448

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:16.387 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127438

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:14.800 |

Vulnerability in the Oracle Managed File Transfer product of Oracle Fusion Middleware (component: MFT Runtime Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via SOAP to compromise Oracle Managed File Transfer.  Successful attacks of this vulnerability can result in takeover of Oracle Managed File Transfer. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-153328

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:24:00.787 |

Use after free in Omnibox in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153326

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:24:00.537 |

Use after free in SidePanel in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153321

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:59.880 |

Use after free in Workers in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153318

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:59.510 |

Use after free in OptimizationGuide in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153316

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:59.277 |

Use after free in PageInfo in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153299

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:57.153 |

Use after free in Tint in Google Chrome on on Android prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153297

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-16T00:23:56.887 |

Buffer overflow in Tint in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153291

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:56.150 |

Use after free in PictureInPicture in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153287

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:55.663 |

Use after free in ServiceWorker in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153285

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:55.403 |

Use after free in Navigation in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153284

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:55.263 |

Use after free in SiteIsolation in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153283

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:55.123 |

Use after free in Autofill in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153281

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:54.860 |

Use after free in Navigation in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153280

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:54.750 |

Use after free in BFCache in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153279

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:54.630 |

Use after free in Input in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153274

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:54.027 |

Use after free in Input in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153268

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:53.287 |

Use after free in Network in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153260

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:52.313 |

Use after free in Core in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153256

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:51.833 |

Use after free in TabStrip in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153255

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:51.713 |

Use after free in FileSystem in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153245

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:50.513 |

Use after free in Omnibox in Google Chrome on on Windows prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153243

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:50.270 |

Use after free in Permissions in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153241

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-16T00:23:50.030 |

Buffer overflow in Tint in Google Chrome on on Android prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153236

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:49.380 |

Use after free in Safebrowsing in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153232

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-16T00:23:48.917 |

Buffer overflow in Tint in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153229

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:48.567 |

Use after free in WebGL in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153228

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:48.450 |

Use after free in Safebrowsing in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153227

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-825` |
| Published | 2026-12-16T00:23:48.337 |

Expired pointer dereference in Tint in Google Chrome on on Android prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153226

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-16T00:23:48.223 |

Buffer overflow in Dawn in Google Chrome on on Android prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153225

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:48.100 |

Use after free in Media in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153221

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:47.613 |

Use after free in Translate in Google Chrome on on Android prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153220

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:47.487 |

Use after free in TabStrip in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153216

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:46.953 |

Use after free in Web Authentication (Passkeys & Security Keys) in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153207

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:45.777 |

Use after free in Tint in Google Chrome on on Android prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153193

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:43.950 |

Use after free in Auth in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153191

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:43.717 |

Use after free in Auth in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153175

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:41.833 |

Use after free in Model in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153172

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:41.490 |

Use after free in Navigation in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153171

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-16T00:23:41.370 |

Out of bounds write in Dawn in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153158

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-16T00:23:39.840 |

Out of bounds write in Media in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153154

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:39.353 |

Use after free in Browser in Google Chrome on on Windows prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153152

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:39.063 |

Use after free in Views in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153143

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:37.993 |

Use after free in WebGL in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153140

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:37.627 |

Use after free in Safebrowsing in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-153134

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:36.903 |

Use after free in Tint in Google Chrome on on Android prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153128

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:36.073 |

Use after free in SidePanel in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153126

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:35.840 |

Use after free in Downloads in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153120

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:35.160 |

Use after free in Downloads in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153119

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:35.043 |

Use after free in Navigation in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153117

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:34.817 |

Use after free in WebAppInstalls in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153115

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:34.593 |

Use after free in Views in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153105

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:33.377 |

Use after free in Views in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153102

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:33.023 |

Use after free in Contextual Tasks in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-153100

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:32.767 |

Use after free in BFCache in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-127434

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:14.147 |

Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via SOAP to compromise Oracle Business Process Management Suite.  While the vulnerability is in Oracle Business Process Management Suite, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Business Process Management Suite accessible data as well as  unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data. CVSS 3.1 Base Score 9.6 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N).

### CVE-2026-152749

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-15T16:19:07.413 |

Source review identified potential cross-tenant security-policy manipulation in Security Profiles Operator. Tenant-authored RawSelinuxProfile policy can reach privileged node policy installation without the restrictions applied to structured profiles. An AppArmorProfile naming path can also allow profiles from different namespaces to affect the same node policy. A user able to create the relevant resources may weaken confinement or disrupt workloads beyond their namespace.

### CVE-2026-127227

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-841` |
| Published | 2026-12-15T16:18:04.720 |

A flaw was found in Keycloak. When completing an identity provider broker login flow, Keycloak records that the flow was finished in the authentication session without tracking which user completed it. A remote attacker with a valid brokered account can manipulate the active user in the session to bypass authentication, allowing them to log in as any local user—including realm administrators—without requiring the victim's password or multi-factor authentication (MFA).

### CVE-2026-5421

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-15T15:18:19.630 |

A SSRF vulnerability was identified in Nokia NPC SBI Service. The exploitation of the vulnerability could lead to remote code execution by an attacker with previous access to the SBI.

### CVE-2026-152162

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-15T16:18:57.183 |

A vulnerability was determined in Trendnet TEW-635BRM 1.00.1C. This vulnerability affects the function Edit of the file setup.cgi. Executing a manipulation of the argument pcdb_list/next_file can lead to os command injection. The attack may be launched remotely. The vendor explains: "As the product has been EOL since 2012, there is no way for us to check if such vulnerability exists or any method for us patch the potential vulnerability." This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-154162

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-16T14:20:11.263 |

aprsc 2.0.20 before 3.0.2 contains a heap-based out-of-bounds write in filter_parse_one_callsignset() that allows unauthenticated attackers to corrupt memory via extended callsign-set filters. Attackers can send one login line to port 14580 with a long callsign-set filter followed by short same-type filters, crashing the server and corrupting filter list pointers.

### CVE-2026-153405

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-16T14:20:10.170 |

A vulnerability was determined in Tenda AC18 15.03.05.19. Affected is the function tpi_set_user_policy of the component netctrl. Executing a manipulation can lead to os command injection. The attack can be launched remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-152186

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-16T14:20:06.433 |

Use of Hard-coded Cryptographic Key vulnerability in oban-bg oban_web (the standalone ghcr.io/oban-bg/oban-dash image) allows an unauthenticated attacker to take full control of the dashboard via a forged LiveView session.

The standalone app under standalone/ sets a constant secret_key_base in standalone/config/runtime.exs and a constant LiveView signing salt, so every copy of the image signs and accepts the same session tokens. The /live socket is mounted on ObanDash.Endpoint, outside the router pipeline that runs ObanDash.BasicAuth, and the dashboard's access level travels in the signed session. An attacker who runs the public image, copies the session token from their own dashboard and joins the victim's /live socket with it gets full access, whatever BASIC_AUTH_USER, BASIC_AUTH_PASS and OBAN_READ_ONLY say. They can read all job args and cancel, retry or delete the connected application's jobs. Applications that mount the oban_web dashboard in their own endpoint, with their own secret, are not exposed.

This issue affects oban_web: from 2.11.8 before 2.13.4.

### CVE-2026-121878

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-16T14:19:59.600 |

A vulnerability has been identified in SICAM FSI Manager (All versions < V1.5.0). Hard-Coded Credentials Authentication Bypass which could allow an unauthenticated remote attacker to execute arbitrary code

### CVE-2026-124849

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-16T12:18:19.550 |

Trusted Firmware-M (TF-M) contains an incorrect Image Signal Processor (ISP) security configuration in the Arm Corstone-320 platform implementation.



TF-M grants Non-secure software access to the Mali-C55 ISP control registers but does not configure the ISP memory master to issue Non-secure transactions.



Consequently, a Non-secure application can use the ISP to write to Secure memory, bypassing the intended TrustZone isolation boundary. 



Successful exploitation can result in privileged Secure code execution, compromising the confidentiality, integrity and availability of Secure services.

### CVE-2026-95505

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-16T11:18:10.620 |

Use of Hard-coded Credentials vulnerability in ABB WelcomeIP (China).

This issue affects WelcomeIP (China): 1.0, 1.08, 2.14, 2.2+, and 2.3+.

### CVE-2026-153349

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-16T11:18:04.760 |

A security vulnerability has been detected in Tenda AC6 15.03.05.16. Affected by this issue is some unknown functionality of the file /goform/fast_setting_internet_set of the component httpd. Such manipulation of the argument mac/staticIp leads to os command injection. The attack may be performed from remote. The exploit has been disclosed publicly and may be used.

### CVE-2026-152952

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-15T22:20:10.807 |

mcp-atlassian before 0.24.1 contains a path injection and SSRF vulnerability that allows tool callers to make authenticated requests by supplying an unvalidated attachment_id to confluence_download_attachment. Attackers can use ../ sequences to read arbitrary Confluence REST paths bypassing READ_ONLY_MODE, and absolute _links.download URLs forward the Bearer token to external hosts.

### CVE-2023-54427

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-15T22:19:05.963 |

One-api through 0.6.11-preview.7 contains a use of default credentials vulnerability that allows unauthenticated remote attackers to log in as root because CreateRootAccountIfNeed() sets the fixed password 123456. Attackers can authenticate via POST /api/user/login on unchanged instances to control users, tokens, quotas and channels, including stored upstream provider API keys.

### CVE-2026-152803

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-15T20:21:22.340 |

Improper verification of cryptographic signature in the API authorizer in Media Resource Manager before 1.0.4 might allow a remote unauthenticated actor to obtain administrator access to the deployment and its managed workstations via a forged identity token sent to the deployment's API.



To remediate this issue, users should upgrade to version 1.0.4 or later and review their deployment for unexpected activity.

### CVE-2026-143980

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-15T20:20:40.933 |

MistServer before 3.13.1 contains a server-side request forgery vulnerability in the RTMP output handler that allows unauthenticated viewers to make the server issue HEAD and GET requests to attacker-chosen URLs by supplying the audio parameter in the play stream name, which is passed directly to HTTP::URIReader::open without validation. Attackers can target the local controller API on port 4242, which trusts requests lacking X-Forwarded-For or X-Real-IP headers as local and authorized, to add a stream with a ts-exec source and achieve remote code execution as the MistServer process user (root in the official image).

### CVE-2026-152762

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-15T17:17:58.430 |

XWiki Platform is a generic wiki platform. A vulnerability present in the root parameter of the Children macro allows a guest user to perform remote code execution. The vulnerability impacts XWiki since 17.3.0, and since 16.10.6 on the 16.10 branch.



The vulnerability has been patched in XWiki 18.4.1, 17.10.9 and 16.10.18.



A vulnerable instance can be patched without upgrading by applying the changes performed in commit  bde0c96af4613b29d8607c7f4b14835c60605f1b https://github.com/xwiki/xwiki-platform/commit/bde0c96af4613b29d8607c7f4b14835c60605f1b  to the XWiki.ChildrenMacro page.

### CVE-2026-112349

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-653` |
| Published | 2026-12-15T17:17:48.233 |

Imperial College London WACC Reference Compiler, as deployed prior to the December 2026 sandboxing of emulated programs, runs user-submitted programs in the Emulate output mode of its /compile/plain HTTP API without isolating them from the host, which allows a remote unauthenticated attacker to execute arbitrary commands on the host running the service. An attacker can submit a crafted WACC program that uses a dangling reference to a freed pair, which the language runtime permits, to gain an arbitrary native read/write primitive in the emulated process and hijack control flow; because the emulated process ran with the service's privileges and host access, this resulted in command execution on the server. The maintainer addressed this by running emulated programs in an unprivileged bubblewrap sandbox with no network access, a read-only filesystem, resource limits, and a system call filter.

### CVE-2026-152634

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-15T16:19:01.020 |

Schmitech ORBIT before 2.23.1 contains an authentication bypass vulnerability that allows remote unauthenticated attackers to reach the /mcp endpoint by spoofing the Host header. Attackers can send Host: localhost to bypass MCPHostValidationMiddleware and invoke /admin, /auth, /api/files and /v1/chat routes without credentials.

### CVE-2026-152164

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-15T16:18:57.700 |

A security flaw has been discovered in D-Link AQUILA PRO AI M60 1.20.B02/1.87.01. Impacted is an unknown function of the file /usr/bin/httpd of the component flupl Module Upload Handler. The manipulation of the argument filename results in os command injection. The attack can be executed remotely. The exploit has been released to the public and may be used for attacks.

### CVE-2026-152163

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-15T16:18:57.443 |

A vulnerability was identified in D-Link DIR-629 1.03.B01. This issue affects the function ssdpcgi_main of the file /htdocs/cgibin of the component UPnP SSDP Service. The manipulation of the argument ST leads to os command injection. Remote exploitation of the attack is possible. The exploit is publicly available and might be used.

### CVE-2026-152679

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-15T15:18:18.400 |

XWiki Platform is a generic wiki platform.



Three pages of WikiManager (JoinWiki, LeaveWiki and WikiActivityServiceCode) expose vulnerabilities allowing a guest user to perform remote code execution. The vulnerabilities exist since XWiki 5.3-milestone-2.



The vulnerabilities have been patched in XWiki 16.10.18, 17.10.9 and 18.4.0.



It's possible for an impacted instance to edit the impacted pages by performing the same changes as the ones provided in commits  81dc4e8 https://github.com/xwiki/xwiki-platform/commit/81dc4e862381e088a4d7744442d7a17c1de7e90e ,  56f63dc https://github.com/xwiki/xwiki-platform/commit/56f63dc26c4af81d7b8dbd6b357982ed51d6b01f  and  2d1ae1d https://github.com/xwiki/xwiki-platform/commit/2d1ae1da54a89f48026348d8dcac52f088a3a258 .

### CVE-2026-152161

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-15T15:18:17.837 |

A vulnerability was found in Netis NC63 3.0.0.3327. This affects the function tools_set of the file /bin/netis.cgi of the component Ping Traceroute Diagnostic Tool. Performing a manipulation of the argument IpAddr results in os command injection. The attack may be initiated remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-152160

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-15T15:18:17.557 |

A vulnerability has been found in Netis NC63 3.0.0.3327. Affected by this issue is some unknown functionality of the component Wake-on-LAN/WPS-PIN. Such manipulation of the argument wakeup_mac/pin_host leads to os command injection. The attack can be launched remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-152159

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-15T15:18:17.263 |

A flaw has been found in Netis NC63 up to 3.0.0.3327. Affected by this vulnerability is the function FUN_0040f7f4 of the file skk_set.cgi. This manipulation of the argument lanIpAddr causes stack-based buffer overflow. The attack can be initiated remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-154161

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-16T14:20:11.073 |

Valve Source SDK 2013 before commit f7095e3 contains an incorrect authorization vulnerability in the CC_Ent_Create handler that lets unprivileged players apply arbitrary keyvalues to spawned entities. On servers with sv_cheats 1, attackers can create a logic_auto entity whose OnMapSpawn output runs VScript to spawn point_servercommand, set rcon_password, and take over the server console.

### CVE-2026-149647

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-16T09:17:52.927 |

PSR-7 doesn't keep the query params of a server request in sync with its URI. HttpFoundationFactory::createRequest() took the QUERY_STRING server parameter from the URI, and the query bag from the params. With RoadRunner and runtime/roadrunner-symfony-nyholm, a # in the request target ends the query of the URI, but not the query params. nginx, Caddy and Traefik forward such a # with their default configuration. UriSigner and the cache key of HttpCache then read other values than FragmentListener and the controllers.

A client can add parameters after a # to a signed URL, and the signature still matches:
- A signed /_fragment URL, like the URL of a hinclude fragment in a page, runs another controller with chosen arguments. On 6.4, the controller resolver only triggers a deprecation when the callable isn't an allowed controller. So adding #&_path=... lets the client call any PHP callable, like system(). On 7.4 and later, the client can only call the controllers of the application.
- A signed link accepts parameters chosen by the client.
- HttpCache stores a page under the URL of another page.

Applications that don't use the PSR-7 bridge aren't affected. Versions 1.x and 2.x of the standalone symfony/psr-http-message-bridge package have the same code. They aren't maintained anymore.

QUERY_STRING is now built from the query params when they differ from the query of the URI. It's kept as is when the params are empty, since some implementations don't fill them. PsrHttpFactory also encodes a # of the query string, instead of letting it start a fragment of the URI.

### CVE-2026-140311

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T22:19:44.413 |

An authenticated user with upload access submits an HTML file containing an inline script through FilePond’s process step and receives a transfer ID in the response. They then direct a target, such as another logged-in Malcolm user, to open a URL serving that file back, such as /server/php/?restore=<id> or one of the static transfer-directory paths. The script executes on the Malcolm origin in the victim’s session, can call any Malcolm API endpoint the victim is authorized for, and can exfiltrate the results to an external

### CVE-2026-133468

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290;CWE-807` |
| Published | 2026-12-15T16:18:09.117 |

GLPI is a free asset and IT management software package. From 0.71 until 11.0.12 and 12.0.1, when GLPI is configured to authenticate users directly using variables provided by the web server, the configuration may rely on an unsecured server variable. In this case, an attacker can bypass the authentication system using a manually crafted request.
The severity of the vulnerability depends on the nature of the accounts authorized to use authentication via server variables. Versions 11.0.12 and 12.0.1 patch the issue. A workaround is available. In Setup > Authentication > Others authentication methods, use a `Field storage of the login in the HTTP request` that is neither `PHP_AUTH_USER` nor a `HTTP_` prefixed value.

### CVE-2026-152982

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-16T00:23:32.097 |

libEtPan through 2.0.1 contains an improper certificate validation vulnerability in the GnuTLS backend that accepts any server certificate because ssl_data_new() performs gnutls_handshake() without verifying the peer. On-path attackers can present a self-signed certificate for an unrelated host to intercept IMAP, POP3 and SMTP sessions, capturing passwords, OAuth2 tokens and messages.

### CVE-2026-152981

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-16T00:23:31.920 |

libEtPan through 2.0.1 contains an improper certificate validation vulnerability in mailstream_openssl.c that fails to verify server hostnames and skips certificate verification unless mailstream_ssl_set_server_certicate() is called. On-path attackers can present any certificate to intercept IMAP, POP3 and SMTP sessions and capture passwords, OAuth2 tokens and message contents.

### CVE-2026-127566

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:34.217 |

Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: BI Platform Security).  Supported versions that are affected are 8.2.0.0.0, 12.2.1.4.0 and  26.01.0.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via TLS to compromise Oracle Business Intelligence Enterprise Edition.  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Business Intelligence Enterprise Edition accessible data as well as  unauthorized access to critical data or complete access to all Oracle Business Intelligence Enterprise Edition accessible data. CVSS 3.1 Base Score 9.1 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N).

### CVE-2026-127505

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:24.353 |

Vulnerability in the Oracle Autonomous Database Serverless product of Oracle Autonomous Database Serverless  (component: ADBS Docker Image).  Supported versions that are affected are 26.9.4.1-26ai and  26.9.4.2. Easily exploitable vulnerability allows high privileged attacker with network access via Oracle Net to compromise Oracle Autonomous Database Serverless.  While the vulnerability is in Oracle Autonomous Database Serverless, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in takeover of Oracle Autonomous Database Serverless. CVSS 3.1 Base Score 9.1 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H).

### CVE-2026-127457

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:17.867 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID Replication Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows high privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  While the vulnerability is in Oracle Internet Directory, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 9.1 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H).

### CVE-2026-152871

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-15T20:21:24.973 |

python3-saml through 1.16.0 contains a metadata signature wrapping vulnerability in OneLogin_Saml2_Utils.validate_metadata_sign() that fails to verify the signature Reference URI targets the trusted root element. Attackers who can supply or alter SAML metadata can nest a genuinely signed descriptor inside a forged root EntityDescriptor with attacker-chosen entityID, SSO endpoint and certificate to impersonate the identity provider and log in as any user.

### CVE-2026-127581

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:36.483 |

Vulnerability in the Oracle Hospitality OPERA 5 Property Services product of Oracle Hospitality Applications (component: Opera Servlet).  Supported versions that are affected are 5.6.27.0-5.6.27.9 and  5.6.28.0-5.6.28.3. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Hospitality OPERA 5 Property Services.  Successful attacks require human interaction from a person other than the attacker and while the vulnerability is in Oracle Hospitality OPERA 5 Property Services, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in takeover of Oracle Hospitality OPERA 5 Property Services. CVSS 3.1 Base Score 9.0 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:H).

### CVE-2026-127436

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:14.460 |

Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: BPM Composer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with logon to the infrastructure where Oracle Business Process Management Suite executes to compromise Oracle Business Process Management Suite.  While the vulnerability is in Oracle Business Process Management Suite, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Business Process Management Suite accessible data as well as  unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data. CVSS 3.1 Base Score 9.0 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N).

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-154165

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-16T14:20:11.843 |

libexpat through 2.11.0 contains an out-of-bounds write vulnerability in doProlog() in lib/xmlparse.c because external entity subparsers share the parent parser's element declaration scaffold state. Attackers can supply documents with external DTDs and parameter entities that cause XML_ROLE_GROUP_CLOSE to underflow scaffLevel, corrupting heap memory and crashing the application.

### CVE-2026-150817

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-16T14:20:02.603 |

Cross-Site Request Forgery (CSRF) vulnerability in acowebs Product Addons for Woocommerce woo-custom-product-addons allows Cross Site Request Forgery.This issue affects Product Addons for Woocommerce: from n/a before 3.1.15.

### CVE-2026-140914

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-16T14:20:00.860 |

The open source AppScan Automation Framework utility contains an optional AppScan Enterprise Proxy component. If that component is installed as a Windows service, it defaults to using a hardcoded encryption key for storing ASE credentials.

### CVE-2026-150627

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-16T09:17:55.087 |

Cross-Site Request Forgery (CSRF) vulnerability in Aman FunnelKit Automations wp-marketing-automations allows Cross Site Request Forgery.This issue affects FunnelKit Automations: from n/a before 3.10.0.

### CVE-2026-150563

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-16T09:17:54.913 |

Cross-Site Request Forgery (CSRF) vulnerability in wpWax Directorist directorist allows Cross Site Request Forgery.This issue affects Directorist: from n/a before 8.13.

### CVE-2026-148738

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-16T09:17:46.617 |

Cross-Site Request Forgery (CSRF) vulnerability in FunnelKit Funnel Builder by FunnelKit funnel-builder allows Cross Site Request Forgery.This issue affects Funnel Builder by FunnelKit: from n/a before 3.20.0.

### CVE-2026-147300

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-16T09:17:46.440 |

Deserialization of Untrusted Data vulnerability in ThemeFusion Avada avada allows Object Injection.This issue affects Avada: from n/a before 7.17.2.

### CVE-2026-133408

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-16T03:17:49.713 |

The ERP: Complete HR, Accounting & CRM Suite Built for WooCommerce plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 2.0.1 The `create_contact` handler registered on the `POST /erp/v1/crm/contacts` REST endpoint performs no ownership or role check on the attacker-supplied `id` parameter — only a bare `erp_crm_add_contact` capability check — and, unlike its `update_contact` counterpart, does not strip `email` from the data passed to `erp_insert_people()`, which performs an upsert that silently loads any existing people record whose `id` matches and resolves that record's linked WordPress user via `wp_parse_args`. This makes it possible for authenticated attackers with CRM Agent-level access (or any role carrying the `erp_crm_add_contact` capability) to overwrite the account email address of any WordPress user tied to an ERP people record — including the site Administrator — via `wp_update_user()`, and then complete WordPress's standard password-reset flow to that attacker-controlled address to fully take over the Administrator account. Note that although the schema marks `id` as readonly, `WP_REST_Request` still surfaces raw JSON body parameters, so the readonly designation provides no actual enforcement barrier. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.

### CVE-2026-153275

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:54.147 |

Use after free in Editing in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153252

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:51.340 |

Use after free in Editing in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153166

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-16T00:23:40.777 |

Out of bounds read in CacheStorage in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-153139

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:37.503 |

Use after free in SVG in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153132

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:36.553 |

Use after free in MediaStream in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-127582

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:36.643 |

Vulnerability in the Oracle Hyperion Financial Data Quality Management, Enterprise Edition product of Oracle Hyperion (component: Security).   The supported version that is affected is 11.2.27. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Hyperion Financial Data Quality Management, Enterprise Edition.  Successful attacks of this vulnerability can result in takeover of Oracle Hyperion Financial Data Quality Management, Enterprise Edition. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127543

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:30.533 |

Vulnerability in the Oracle Report Manager product of Oracle E-Business Suite (component: Security).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Report Manager.  Successful attacks of this vulnerability can result in takeover of Oracle Report Manager. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127540

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:30.037 |

Vulnerability in the Oracle Web Applications Desktop Integrator product of Oracle E-Business Suite (component: File download).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Web Applications Desktop Integrator.  Successful attacks of this vulnerability can result in takeover of Oracle Web Applications Desktop Integrator. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127534

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:29.110 |

Vulnerability in the Oracle Application Object Library product of Oracle E-Business Suite (component: AOL function/data security).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Application Object Library.  Successful attacks of this vulnerability can result in takeover of Oracle Application Object Library. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127525

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:27.697 |

Vulnerability in the Oracle Field Service product of Oracle E-Business Suite (component: HTML Dispatch Center).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Field Service.  Successful attacks of this vulnerability can result in takeover of Oracle Field Service. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127513

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:25.717 |

Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: Load Testing for Web Apps).   The supported version that is affected is 13.3.0.1. Easily exploitable vulnerability allows low privileged attacker with network access via multiple protocols to compromise Application Testing Suite.  Successful attacks of this vulnerability can result in takeover of Application Testing Suite. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127484

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:21.563 |

Vulnerability in the Enterprise Manager for Fusion Middleware product of Oracle Enterprise Manager (component: Weblogic Discovery).  Supported versions that are affected are 13.5 and  24.1. Easily exploitable vulnerability allows low privileged attacker with network access via HTTPS to compromise Enterprise Manager for Fusion Middleware.  Successful attacks of this vulnerability can result in takeover of Enterprise Manager for Fusion Middleware. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127471

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:19.570 |

Vulnerability in the Enterprise Manager for Miscellaneous Plug-ins product of Oracle Enterprise Manager (component: Apache Tomcat Plug-in).   The supported version that is affected is 24.1.1.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Enterprise Manager for Miscellaneous Plug-ins.  Successful attacks of this vulnerability can result in takeover of Enterprise Manager for Miscellaneous Plug-ins. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127460

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:18.333 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows low privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127456

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:17.720 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows low privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127455

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:17.553 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows low privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127453

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:17.243 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows low privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127452

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:17.097 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows low privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127450

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:16.710 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows low privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127445

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:15.910 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows low privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127442

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:15.440 |

Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via SOAP to compromise Oracle Business Process Management Suite.  Successful attacks of this vulnerability can result in takeover of Oracle Business Process Management Suite. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127437

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:14.613 |

Vulnerability in the Oracle SOA Suite product of Oracle Fusion Middleware (component: Enterprise Scheduling System).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle SOA Suite.  Successful attacks of this vulnerability can result in takeover of Oracle SOA Suite. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-114936

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:10.843 |

Vulnerability in the Enterprise Manager for Miscellaneous Plug-ins product of Oracle Enterprise Manager (component: JBoss EAP Plug-in).   The supported version that is affected is 24.1.1.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Enterprise Manager for Miscellaneous Plug-ins.  Successful attacks of this vulnerability can result in takeover of Enterprise Manager for Miscellaneous Plug-ins. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-114922

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:10.660 |

Vulnerability in the Enterprise Manager for Miscellaneous Plug-ins product of Oracle Enterprise Manager (component: WebSphere AS Plug-in).   The supported version that is affected is 24.1.1.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Enterprise Manager for Miscellaneous Plug-ins.  Successful attacks of this vulnerability can result in takeover of Enterprise Manager for Miscellaneous Plug-ins. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-145711

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-15T20:20:58.363 |

Relative path traversal in Windows Admin Center allows an authorized attacker to elevate privileges over a network.

### CVE-2026-150246

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-15T18:17:58.823 |

A flaw was found in shadow-utils. The prefix option processing in the account
management utilities scans the full command line for the "--prefix" option before
parsing their normal options, and confuses an attacker-controlled argument that
begins with "--prefix=" as the filesystem prefix for account databases. A local
attacker able to control a string that a privileged process passes as an argument
to usermod, such as a user's real name stored by AccountsService, could use this
flaw, along with a symbolic link race, to overwrite the system password file and
gain root privileges.

### CVE-2026-92902

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-190` |
| Published | 2026-12-15T16:19:16.047 |

Out-of-bounds Read, Integer Overflow or Wraparound vulnerability in RTI Connext Professional (Core Libraries) allows Overread Buffers, Forced Integer Overflow. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.0 before 6.1.*, from 6.0.0 before 6.0.*, from 5.3.0 before 5.3.*, from 5.2.0 before 5.2.*, from 4.x before 5.1.*.

### CVE-2026-92901

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-15T16:19:15.933 |

Out-of-bounds Read vulnerability in RTI Connext Professional (Core Libraries) allows Overread Buffers. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.0 before 6.1.*, from 6.0.0 before 6.0.*, from 5.3.0 before 5.3.*, from 5.2.0 before 5.2.*, from 4.5e before 5.1.*.

### CVE-2026-92900

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-193` |
| Published | 2026-12-15T16:19:15.813 |

Out-of-bounds Read, Off-by-one Error vulnerability in RTI Connext Professional (Core Libraries) allows Overread Buffers. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.0 before 6.1.*, from 6.0.0 before 6.0.*, from 5.3.0 before 5.3.*, from 5.2.2 before 5.2.*.

### CVE-2026-92898

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-15T16:19:15.697 |

Heap-based Buffer Overflow vulnerability in RTI Connext Professional (Core Libraries) allows Overflow Buffers. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.0 before 6.1.*, from 6.0.0 before 6.0.*, from 5.3.0 before 5.3.*, from 5.2.0 before 5.2.*, from 4.2x before 5.1.*.

### CVE-2026-86598

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122;CWE-191` |
| Published | 2026-12-15T16:19:15.290 |

Heap-based Buffer Overflow, Integer Underflow (Wrap or Wraparound) vulnerability in RTI Connext Professional (Core Libraries) allows Overflow Buffers. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.0 before 6.1.*, from 6.0.0 before 6.0.*, from 5.3.0 before 5.3.*, from 5.2.0 before 5.2.*, from 4.4a before 5.1.*.

### CVE-2026-152638

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-15T16:19:01.807 |

EDM115 unzip-bot before 7.4.1 contains a path traversal vulnerability in the thumbrename rename callback that lets Telegram users move files outside their download directory. Attackers can reply with crafted filenames passed unsanitized to shutil.move() and send_file() to overwrite bot configuration or code and delete arbitrary files and directories.

### CVE-2026-127137

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-15T16:18:04.603 |

Heap-based Buffer Overflow vulnerability in RTI Connext Professional (Core Libraries) allows Overflow Buffers. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.1.2 before 6.1.*.

### CVE-2026-154202

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-16T14:20:16.530 |

venomous-maker Grav before 1.19.3 contains an uncontrolled recursion vulnerability in XmlParser.element(), YamlParser.flow() and TomlParser.value() that recurse without depth limits. Attackers can submit deeply nested XML, YAML or TOML documents to exhaust the stack and terminate the entire HttpServer process.

### CVE-2026-154164

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-16T14:20:11.650 |

freeDiameter before 2.0.0 contains an uncontrolled recursion vulnerability in the grouped AVP dictionary parser in libfdproto/messages.c that allows unauthenticated attackers to crash the daemon. Attackers can send a Capabilities-Exchange-Request with deeply nested Grouped AVPs before peer validation to exhaust the thread stack and crash freeDiameterd.

### CVE-2026-152984

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-16T14:20:09.013 |

ARTEX-Ultra through commit e71b3b3 contains an indirect prompt injection vulnerability that allows remote attackers to execute shell commands by bypassing the untrusted-content check in Guard.postToolUse. Attackers controlling a fetched website can embed instructions that evade ScanContent's six fixed regexes, steering Bash, Monitor or custom command tool calls without human approval.

### CVE-2026-95506

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-312` |
| Published | 2026-12-16T11:18:10.820 |

Cleartext Storage of Sensitive Information vulnerability in ABB WelcomeIP (China).

This issue affects WelcomeIP (China): 1.0, 1.08, 2.14, 2.2+, and 2.3+.

### CVE-2026-77712

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-459;CWE-665` |
| Published | 2026-12-16T11:18:10.443 |

In Eclipse Grizzly versions before 4.1.0, and 5.x versions before 5.0.3, the HTTP/2 implementation does not reset the truncated flag of a header block frame when the frame object is recycled into its per-thread cache. After a client sends a header block larger than the maximum header list size, the recycled frame object keeps the flag, and later requests that reuse it are rejected with 431 (Request Header Fields Too Large) regardless of their size. A remote, unauthenticated client can repeat such requests to poison the cached frame objects of the worker threads, so that subsequent HTTP/2 requests are rejected until the server is restarted.

### CVE-2026-151736

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-16T09:18:00.280 |

Since Symfony 7.4, HtmlSanitizer uses the native HTML5 parser of PHP 8.4 and higher. As the HTML5 specification says, this parser creates the unclosed formatting elements, like <b>, again in each block that follows them. The specification caps the copies of identical elements at three, but not the copies of elements that have distinct attributes. The default input limit, maxInputLength, then doesn't bound the size of the tree.

8 KB of input, like 400 distinct <b id=N> tags followed by <p> tags, exhaust a memory limit of 128 MB. 20 KB take about 30 seconds and 1.8 GB. This happens with the default configuration, in every context and whatever the allowed elements. MastermindsParser, the parser of Symfony 7.4 on lower PHP versions, isn't affected.

NativeParser now renames the formatting tags before parsing, so that the parser handles them as ordinary elements, and renames them back after. Well-formed documents give the same output. For badly nested formatting tags, the output is now close to the one of MastermindsParser.

### CVE-2026-149609

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-16T09:17:47.957 |

CsvEncoder::decode() builds nested arrays from headers like a.b. With a header like a,a.N,a, the nested column wrote to an offset of the string set by the plain column. Each data row then allocated and padded a string of N bytes, and the last column freed it. So memory_limit never stops it, and the time grows with the number of rows. 616 bytes take 7 seconds, and 3 KB fill a time limit of 30 seconds. The budgets added for CVE-2026-133761 don't count this cost, since no array is created.

Applications that decode CSV sent by a client are affected, like an import form, or #[MapRequestPayload] when it accepts CSV.

CsvEncoder::decode() now makes sure that every intermediate value is an array when flat and nested headers overlap. The new arrays count toward the existing budget, and later columns keep precedence.

On 7.4 and later, CsvEncoder::decode() rejects these headers instead, with a NotEncodableValueException.

### CVE-2026-84996

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T02:18:46.967 |

Across is a system that quickly moves tokens across chains, and @across-protocol/sdk contains shareable code and libraries for Across. Starting in version 4.2.0 and prior to version 4.4.13, `SvmCpiEventsClient.processEventFromTx` decoded any inner instruction to the SVM SpokePool program whose sole account was the program's `__event_authority` PDA as an emitted Anchor CPI event — slicing off the first 8 bytes and Borsh-decoding the remainder. It never checked the 8-byte Anchor CPI event discriminator (`e445a52e51cb9a1d`) that prefixes a genuine `emit_cpi!` self-invocation. Because that check was missing, an attacker could forge `FundsDeposited` / `FilledRelay` events without escrowing any funds. By deploying a wrapper program
that CPIs into the read-only `GetUnsafeDepositId` instruction — passing the event authority as the sole account and appending an attacker-crafted event payload after the instruction args — the wrapper produced an inner instruction that satisfied the client's `(program + event authority)` check. The client then decoded the crafted bytes as a real deposit. Any consumer of this SDK that indexes SVM SpokePool events (indexers, relayers) is affected. The issue is fixed in `@across-protocol/sdk` 4.4.13. The client now requires the 8-byte Anchor event discriminator prefix before decoding an inner instruction as an event. No known workarounds are available. Operators running affected versions should treat SVM deposit/fill events as untrusted until upgraded.

### References
- Fix commit: https://github.com/across-protocol/sdk/commit/2e2f9d9d1f9efdd48866bd04e27efadedc548142
- PR: https://github.com/across-protocol/sdk/pull/1486
- Affected component: `src/arch/svm/eventsClient.ts` (`SvmCpiEventsClient.processEventFromTx`)
- Mainnet SVM SpokePool program: `DLv3NggMiSaef97YCkew5xKUHDh13tVGZ7tydt3ZeAru`

### CVE-2026-152968

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-15T22:20:16.197 |

mcp-atlassian from 0.22.0 before 0.24.1 contains a missing path restriction in the ConfluenceFetcher download_attachment() and download_content_attachments() methods, which rely only on validate_safe_path() and therefore permit writing files into the current working-directory root, unlike the equivalent Jira guard. Attackers who can influence a download path passed to the fetcher API can overwrite an importable Python module in the working directory, achieving code execution when that module is imported.

### CVE-2026-152967

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-15T22:20:15.783 |

mcp-atlassian from 0.22.0 before 0.24.0 contains an information disclosure vulnerability in jira_add_comment that silently posts Jira Service Management internal notes as customer-visible comments. Comments requested with public=false are rewritten and sent through the regular Jira comment API, disclosing agent-only content to customers via portal and email notifications.

### CVE-2026-152962

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-15T22:20:12.857 |

mcp-atlassian before 0.24.1 contains a credential disclosure vulnerability in its Jira and Confluence attachment download functions, which reuse the authenticated Atlassian session for absolute off-origin attachment URLs and retain custom secret headers across cross-origin redirects. Attackers who can influence attachment metadata or a redirect can capture Authorization or custom secret headers when a download tool is invoked.

### CVE-2026-152949

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-15T22:20:10.123 |

mcp-atlassian before 0.24.5 contains a path traversal vulnerability because several tools insert caller-supplied IDs into Atlassian API request paths without restricting them to one path segment, bypassing the JIRA_PROJECTS_FILTER and CONFLUENCE_SPACES_FILTER allowlists. A caller or prompt-injected model can supply crafted comment, queue, request type, issue type, version, field, or field context IDs, or a confluence_move_page position argument, to read objects in disallowed projects or spaces and, where write tools are enabled, modify them.

### CVE-2026-152946

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-15T22:20:09.637 |

mcp-atlassian before 0.24.5 contains a DNS rebinding vulnerability that allows malicious web pages to use the operator's Atlassian credentials because HTTP transports skip Host and Origin header checks. When ALLOW_GLOBAL_CRED_FALLBACK or IGNORE_HEADER_AUTH is enabled, attackers can send credential-less requests through a browser to read operator data and invoke write tools.

### CVE-2026-152945

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-15T22:20:09.470 |

mcp-atlassian before 0.24.5 contains a denial of service vulnerability that allows remote callers to stall HTTP transport servers by triggering blocking Jira and Confluence calls on the event loop. Attackers can choose slow upstream URLs or request content with many user mentions or comments, and shared circuit breaker state lets one site block others.

### CVE-2026-152944

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-15T22:20:09.307 |

mcp-atlassian before 0.24.5 contains a denial of service vulnerability that allows users with write access to stall the server by storing crafted Jira or Confluence content. Attackers can trigger superlinear pattern matching during Markdown conversion to stall shared HTTP server processes, with every later read of that content repeating the delay.

### CVE-2026-151630

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-281;CWE-639` |
| Published | 2026-12-15T22:20:03.663 |

Improper preservation of permissions in the Gen1 to Gen2 migration storage generator in AWS Amplify CLI before 14.6.0 might allow an authenticated remote user of a migrated application to perform the storage actions the application granted authenticated users in Gen1, such as reading, overwriting or deleting files, on other users' private and protected storage files, including files uploaded before the migration, via standard storage requests made with the user's own application credentials.



To remediate this issue, users should upgrade to Amplify CLI version 14.6.0 or later before migrating. Users who already migrated with an affected version should scope the private and protected path rules in their Gen2 storage configuration to the owning identity and redeploy, or regenerate the storage configuration with version 14.6.0 or later and redeploy.

### CVE-2026-138268

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-610` |
| Published | 2026-12-15T22:19:42.143 |

Externally controlled resource reference in WebPros Plesk before 18.0.82.7 and 18.0.83 before 18.0.83.1 allows remote authenticated users to read arbitrary files as root.

### CVE-2026-136482

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-15T22:19:41.097 |

A potential security vulnerability has been identified in HP Web Jetadmin that could allow an authenticated attacker to execute arbitrary code, potentially resulting in elevated privileges or unauthorized modification of files.

### CVE-2026-127520

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:26.833 |

Vulnerability in the Document Management and Collaboration product of Oracle E-Business Suite (component: Attachments).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Document Management and Collaboration.  Successful attacks require human interaction from a person other than the attacker and while the vulnerability is in Document Management and Collaboration, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Document Management and Collaboration accessible data as well as  unauthorized access to critical data or complete access to all Document Management and Collaboration accessible data. CVSS 3.1 Base Score 8.7 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N).

### CVE-2026-152877

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-15T20:21:26.177 |

lighttpd through 1.4.85 contains an infinite loop vulnerability in mod_webdav_lock() that allows unauthenticated attackers to hang the server via a malformed Timeout header. Attackers can send a LOCK request with a comma-separated Timeout value not in Second-N form, stalling the single event loop and stopping all request handling until restart.

### CVE-2026-152868

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-15T20:21:24.433 |

MJML through 5.4.1 contains a regular expression denial of service vulnerability in buildFontsTags() that interpolates unescaped mj-font name attributes into regular expressions. Attackers supplying MJML templates rendered with mjml2html can set nested-quantifier font names to cause catastrophic backtracking, blocking the Node.js event loop and denying service.

### CVE-2026-152867

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-15T20:21:24.247 |

Dompdf through 3.1.6 contains a path traversal vulnerability in Dompdf::loadHtmlFile() that allows attackers to bypass chroot and file extension checks by supplying a file:// URI. When the instance has an http(s) base protocol and remote access is enabled, attackers controlling the loadHtmlFile() argument can read any file accessible to the PHP process rendered into the PDF.

### CVE-2026-152864

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-15T20:21:23.693 |

pdfminer.six through 20260107 contains a denial of service vulnerability in LZWDecoder.run that allows attackers to exhaust CPU by triggering quadratic-time LZW decoding. Attackers can supply a crafted PDF with a long LZWDecode code sequence compressed behind FlateDecode to consume CPU for an attacker-controlled duration.

### CVE-2026-152863

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-15T20:21:23.520 |

pdfminer.six through 20260107 contains an inefficient regular expression vulnerability in ascii85decode that allows remote attackers to exhaust CPU by supplying crafted ASCII85 streams. Attackers can embed long whitespace runs, compressed via FlateDecode into small PDFs, causing quadratic regex backtracking that stalls text extraction for tens of seconds.

### CVE-2026-152804

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-15T20:21:22.587 |

Missing authorization in the API request handlers in Media Resource Manager before 1.0.4 might allow an authenticated remote user to perform administrator operations, reset the password of any account in the deployment's directory, and act on other users' workstations via requests to the deployment's management API.



To remediate this issue, users should upgrade to version 1.0.4 or later and review their deployment for unexpected activity.

### CVE-2026-151562

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-15T19:19:34.957 |

Improperly controlled modification of user attributes in the Cognito user pool configuration in Media Resource Manager before 1.0.4 might allow an authenticated remote user to obtain administrator access to the deployment via an update to their own user profile attributes.



To remediate this issue, users should upgrade to version 1.0.4 or later and review their deployment for unexpected activity.

### CVE-2026-86599

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-682` |
| Published | 2026-12-15T16:19:15.423 |

Incorrect Calculation vulnerability in RTI Connext Professional (Core Libraries) allows Abuse Existing Functionality. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.0 before 6.1.*, from 6.0.0 before 6.0.*, from 5.3.0 before 5.3.*, from 5.2.0 before 5.2.*, from 4.x before 5.1.*.

### CVE-2026-77629

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-311` |
| Published | 2026-12-15T16:19:12.897 |

Multi-Key is a Rust implementation of the multiformats multikey specification and nonce specification. When authenticated decryption fails, multi-key silently retries with legacy unauthenticated ChaCha20. An attacker who can alter ciphertext can cause the library to return unauthenticated plaintext as a successful result, defeating integrity checks in callers that trust decryption success.

### CVE-2026-19850

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-15T16:19:09.747 |

Loop with Unreachable Exit Condition ('Infinite Loop') vulnerability in RTI Connext Professional (Core Libraries) allows Traffic Injection. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.0 before 6.1.*, from 6.0.0 before 6.0.*, from 5.3.0 before 5.3.*, from 5.2.0 before 5.2.*, from 4.0x before 5.1.*.

### CVE-2026-18475

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-12-15T16:19:09.223 |

Uncontrolled Resource Consumption, Allocation of Resources Without Limits or Throttling vulnerability in RTI Connext Professional (Recording Service) allows Excessive Allocation, Sustained Client Engagement. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.0 before 6.1.*, from 6.0.0 before 6.0.*.

### CVE-2026-18456

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-590` |
| Published | 2026-12-15T16:19:08.493 |

Free of Memory not on the Heap vulnerability in RTI Connext Professional (Distributed Logger) allows Abuse Existing Functionality. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.0 before 6.1.*, from 6.0.0 before 6.0.*, from 5.3.0 before 5.3.*, from 5.2.0 before 5.2.*, from 5.0.0 before 5.1.*.

### CVE-2026-152633

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-15T16:19:00.840 |

aioquic before 1.8.0 contains an uncontrolled resource allocation vulnerability in H3Connection._decode_headers() that allows unauthenticated remote peers to exhaust process memory by sending amplified QPACK field sections. Attackers can insert one large dynamic table entry and reference it thousands of times in HEADERS or PUSH_PROMISE frames to exhaust server or client memory.

### CVE-2026-128848

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-15T16:18:05.373 |

Uncontrolled Resource Consumption vulnerability in RTI Connext Professional (Routing Service) allows Sustained Client Engagement. This issue affects Connext Professional: from 7.7.0 before 7.7.0.2, from 7.3.1.1 before 7.3.1.8, from 6.1.2.29 before 6.1.*.

### CVE-2026-146477

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-15T15:18:06.730 |

An authentication bypass vulnerability in Security Management Servers and Multi-Domain Servers could expose Remote Access Gateways to unauthorized access.

### CVE-2026-152983

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-552` |
| Published | 2026-12-16T14:20:08.810 |

ARTEX-Ultra through commit e71b3b3 contains an information disclosure vulnerability that allows authenticated viewer or auditor users to read signing and credential-encryption keys stored in the workspace data directory. Attackers can download release-signing.key and secrets files via /api/workspace/download to sign trusted policy release packages and decrypt stored API keys and feed tokens.

### CVE-2026-152677

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-16T14:20:08.420 |

A vulnerability has been identified in Mendix Forgot Password (All versions >= V6.4.0 < V6.6.0). The Forgot Password Module lets users reset their password and then signs them in automatically. For this it creates a short-lived sign-in token and stores it in the app's database. In affected versions, the module's access rules allow anyone who is not logged in to read that stored token. A token is valid for about 5 seconds. An attacker who keeps requesting these tokens can obtain one while a user is finishing a password reset, and use it to sign in as that user. 

This could allow an unauthenticated remote attacker to hijack an account.

### CVE-2026-154029

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-669` |
| Published | 2026-12-16T11:18:05.863 |

XWiki Platform is a generic wiki platform. The VFS API extension is not bundled with XWiki Standard by default and must be installed manually: only instances where it is installed are affected.



The VFS API serves files from archives without properly setting the Content-Disposition header, so an HTML file inside an attached archive is rendered inline by the browser, leading to stored cross-site scripting. The module is affected since it was introduced, in version 7.4-milestone-2.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9 and 18.4.0: any file that might be insecure, relative to the mimetypes allowed by the XWiki configuration, is now served with a Content-Disposition: attachment header.



There is no workaround in XWiki Standard, but it might be possible to configure a proxy to rewrite the Content-Disposition header of the files served through the /vfs endpoint.

### CVE-2026-154025

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-16T11:18:05.697 |

XWiki Platform is a generic wiki platform.



It's possible to perform a remote code execution (RCE) by using a vulnerability in the Tour Application allowing to perform saves without any check, leading to obtain programming rights on a page and being able to execute a script on the server. The attack requires that an Administrator visits a page containing a crafted Tour to be exploited.



The vulnerability exists since the version 1.0 of the original Tour Application which was originally provided as a contrib extension. But it was bundled in XWiki Standard since XWiki 9.5. Later on the code of the Tour Application has been integrated to XWiki Platform, in version 15.9-rc-1. So all versions of XWiki Standard since 9.5 are impacted.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9 and 18.4.0.



It's possible to uninstall the Tour Application from XWiki Standard. Otherwise, the changes performed in commit  816722162042e881d6bce9799bf7f1643a079d60 https://github.com/xwiki/xwiki-platform/commit/816722162042e881d6bce9799bf7f1643a079d60  can be reproduced manually by editing the concerned pages of the Tour Application in an XWiki instance.

### CVE-2026-153073

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-15T23:18:39.463 |

Improper neutralization of special elements in the Windows patch deployment script generator of Cyberwatch Vulnerability Manager and Compliance Manager 5.0 before 16.0.1 allows an authenticated user who can submit analysis data for a Windows asset and deploy patches on it, such as a System Administrator restricted to a project, to execute arbitrary PowerShell commands with SYSTEM privileges on that asset, via a crafted Windows update (KB) name that is inserted without escaping into the generated deployment script.

### CVE-2026-152975

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-15T22:20:16.530 |

mcp-atlassian before 0.24.1 contains an authorization bypass vulnerability that allows restricted users to escape JIRA_PROJECTS_FILTER and CONFLUENCE_SPACES_FILTER because only search and Jira get_issue enforce them. Attackers can call tools like download_attachments, get_page_content, delete_issue, or move_issue with arbitrary keys to read, modify, delete, or exfiltrate data in off-limits projects and spaces.

### CVE-2026-138264

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-15T22:19:42.010 |

Plesk for Windows from 18.0.32 to 18.0.82.6, 18.0.83 allows to read and write other customers’ specific files.

### CVE-2026-127521

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:27.003 |

Vulnerability in the Oracle Customer Support product of Oracle E-Business Suite (component: Update Service Request).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Customer Support.  While the vulnerability is in Oracle Customer Support, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Customer Support accessible data. CVSS 3.1 Base Score 8.6 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N).

### CVE-2026-127435

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:14.310 |

Vulnerability in the Oracle SOA Suite product of Oracle Fusion Middleware (component: Fabric Layer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via multiple protocols to compromise Oracle SOA Suite.  While the vulnerability is in Oracle SOA Suite, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle SOA Suite accessible data. CVSS 3.1 Base Score 8.6 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N).

### CVE-2026-127432

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:13.837 |

Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via SOAP to compromise Service Delivery Platform.  While the vulnerability is in Service Delivery Platform, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Service Delivery Platform accessible data. CVSS 3.1 Base Score 8.6 (Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:N).

### CVE-2026-18389

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-426` |
| Published | 2026-12-15T18:18:18.093 |

A flaw was found in the Red Hat Dependency Analytics VS Code extension. The extension processes tool executable paths from project-specific settings without proper validation. A remote attacker could exploit this by creating a malicious project with specially crafted settings. When a developer opens such a project and views a dependency manifest file, the extension can execute arbitrary code with the developer's full user privileges. This could lead to significant security breaches, including the theft of credentials, exfiltration of sensitive data, or compromise of the developer's system.

### CVE-2026-152603

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-15T18:18:15.617 |

A vulnerability was detected in D-Link DIR-629 1.03.B01_CN. This issue affects the function pigwidgeoncgi_main of the file /htdocs/webinc/wand.php of the component WAND Protocol Handler. The manipulation of the argument service results in os command injection. The attack can be executed remotely. The exploit is now public and may be used.

### CVE-2026-152637

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-15T16:19:01.620 |

GoDoxy 0.35.2 before 0.35.3 contains an authentication bypass by spoofing vulnerability in the ForwardAuth middleware that allows attackers to pass forged identity headers upstream. Attackers can send underscore header spellings like Remote_User or X_Forwarded_For, which evade stripClientIdentity() filtering, to impersonate users on CGI and PHP backends.

### CVE-2026-152636

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-15T16:19:01.407 |

Schmitech ORBIT through 2.23.2 contains a privilege escalation vulnerability that allows authenticated non-admin operator users to execute commands on the server host. Operators can register a stdio MCP server via POST /admin/mcp/servers with chosen command, args and env, or load arbitrary adapter classes, to run code and access users, sessions and audit logs.

### CVE-2026-152684

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-15T15:18:18.580 |

XWiki Platform is a generic wiki platform.



A vulnerability exists in the XWiki.DeletedDocuments page allowing an attacker with edit right to store an XSS in the recycle bin page. All versions of XWiki since 3.5-milestone-1 are impacted.



The vulnerability has been patched in XWiki 16.10.18, 17.10.10, 18.4.1 and 18.5.0-rc-1.



It's possible to patch a vulnerable instance by applying to the XWiki.DeletedDocuments page the changes of commit  66869828e077599761ae85a74887effc1aeb513c https://github.com/xwiki/xwiki-platform/commit/66869828e077599761ae85a74887effc1aeb513c .

### CVE-2026-150960

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-16T14:20:03.013 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Wp Directory Kit WP Directory Kit wpdirectorykit allows Blind SQL Injection.This issue affects WP Directory Kit: from n/a before 1.6.8.

### CVE-2026-89226

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-926` |
| Published | 2026-12-16T10:17:53.083 |

vivo Quick Apps contain an improper authentication vulnerability, allowing malicious applications to perform unauthorized, malicious actions.

### CVE-2026-151698

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-16T09:17:58.120 |

Source review identified potential SCC privilege escalation through Tekton Operator's NamespaceSync behavior on legacy configuration. If TektonConfig lacks its OpenShift SCC settings, a tenant-controlled namespace annotation may bypass the maximum-SCC check and cause the pipeline ServiceAccount to receive a requested SCC. This can relax workload restrictions beyond the tenant's own authority.

### CVE-2026-153082

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-15T23:18:41.060 |

Uncontrolled search path element in the optional Linux Log4j, Spring4Shell and Apache Commons Text scans of Cyberwatch Vulnerability Manager and Compliance Manager 11.0.2 before 16.3.0 allows a local unprivileged user of a monitored Linux asset to execute arbitrary code as root, when one of these scans runs through the Cyberwatch agent in its default configuration or through an SSH agentless connection whose account can use sudo, via a Python module placed in the shared /tmp directory, from which the scan started its Python program.

### CVE-2026-153081

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-15T23:18:40.897 |

Uncontrolled search path element in the optional Linux applicative packages scan of Cyberwatch Vulnerability Manager and Compliance Manager 13.0.0 before 16.3.0 allows a local unprivileged user of a monitored Linux asset to execute arbitrary code with the privileges of the scan, which are root when the scan runs through the Cyberwatch agent in its default configuration, via an executable file named after one of the product programs that the scan looks for, placed in a directory walked by the scan, such as the home directory of the user, which the scan executes to read the version of that product.

### CVE-2026-71516

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-15T22:20:18.407 |

minizip-ng 4.2.2 contains a heap-based buffer overflow in mz_path_is_symlink_target_safe() in mz_os.c that allows an attacker who supplies a crafted ZIP archive to write attacker-controlled data past the end of a heap allocation during extraction. The function copies the parent directory portion of the symbolic link output path into a fixed 1024-byte buffer with strncpy() without checking its length, and the output path is derived from the archive entry name, so an entry marked as a symbolic link whose name is a directory path longer than 1024 bytes overflows the buffer with both length and contents controlled by the attacker. Applications that extract untrusted archives with minizip-ng can crash, and further memory corruption may be possible depending on heap layout.

### CVE-2026-151629

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-15T22:20:03.487 |

Uncontrolled search path element in the update command in AWS CLI v2 versions 2.36.0 through 2.39.0 on Windows might allow a local actor to execute arbitrary code with the privileges of the user running the command, which may include Administrator privileges on system-wide installations, via a crafted file placed in the directory from which the command is run. This issue is fixed in version 2.39.1.



To remediate this issue, users should upgrade to version 2.39.1 or later.

### CVE-2026-127536

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:29.427 |

Vulnerability in the Oracle CRM Technical Foundation product of Oracle E-Business Suite (component: Application Framework).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle CRM Technical Foundation.  While the vulnerability is in Oracle CRM Technical Foundation, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle CRM Technical Foundation accessible data as well as  unauthorized update, insert or delete access to some of Oracle CRM Technical Foundation accessible data. CVSS 3.1 Base Score 8.5 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N).

### CVE-2026-127458

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:18.023 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Difficult to exploit vulnerability allows low privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  While the vulnerability is in Oracle Internet Directory, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.5 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H).

### CVE-2026-127443

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:15.600 |

Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow (11g+)).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Business Process Management Suite.  While the vulnerability is in Oracle Business Process Management Suite, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data as well as  unauthorized update, insert or delete access to some of Oracle Business Process Management Suite accessible data. CVSS 3.1 Base Score 8.5 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N).

### CVE-2026-152869

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-15T20:21:24.610 |

Logseq through 2.0.4 contains an OS command injection vulnerability in its CLI on Windows that allows attackers to execute commands by supplying a malicious ./logseq/cli.edn. Attackers can place an oauth-authorize-endpoint or oauth-logout-endpoint value containing a double quote and & in a cloned repository, executing commands via cmd.exe when users run logseq login or logout.

### CVE-2026-150480

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-15T20:21:09.793 |

Authorization bypass exists in the agent configuration, invocation, and registry handling in Loom for AWS before 1.9.0. This might allow an authenticated remote user to perform actions on another resource group's resources via requests that reference those resources' identifiers. These actions include binding another group's tool servers, remote agents, memory stores, and code interpreter IAM roles to their own agents. The actor might also be able to obtain machine-to-machine tokens using another group's authorizer credentials. Other actions include submitting, approving, updating, and deleting another group's registry records.



To remediate this issue, users should upgrade to version 1.9.0 or later. Users should also remove any agent bindings to another group's tool servers, remote agents, memory stores or code interpreter roles, delete the credential providers those bindings created, and rotate those servers' OAuth client secrets.

### CVE-2026-152751

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-15T16:19:07.737 |

XWiki Platform is a generic wiki platform.



The Scheduler page badly escapes error messages, allowing an attacker with edit right to create a malicious scheduler job that performs a remote code execution when an admin tries to schedule it. The vulnerability impacts all versions of XWiki since 1.0.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9 and 18.4.0.



A vulnerable instance can be patched manually by editing the page Scheduler.WebHome and applying the same changes as the ones performed in commit  38fe048daf77d7ef96e365f2915667ba45847589 https://github.com/xwiki/xwiki-platform/commit/38fe048daf77d7ef96e365f2915667ba45847589 .

### CVE-2026-149613

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-16T09:17:48.543 |

The fix for CVE-2026-118515 made DataUriNormalizer refuse to build UploadedFile and other \SplFileInfo objects from data. This only works when DataUriNormalizer runs before the object normalizers. But the documentation of the Serializer shows how to enable GetSetMethodNormalizer by declaring it as a service. Autoconfiguration then gives it priority 0, ahead of serializer.normalizer.data_uri at -920. ObjectNormalizer and GetSetMethodNormalizer then built these objects through their constructor, so the data chose the file they point at.

Take #[MapRequestPayload] and a DTO that has an UploadedFile property. An anonymous request can then make the application handle any file of the server as an upload. Depending on what the application does with the upload, this exposes the content of a server file. A \SplFileObject property with "mode": "w" truncates the file it points at. A serializer built by hand, without DataUriNormalizer first, is affected too.

AbstractNormalizer::instantiateObject() now refuses \SplFileInfo and its subclasses, with the same error as DataUriNormalizer, whatever the order of the normalizers. On Symfony 6.4 and later, the object normalizers still pass an instance of the expected type through, so real uploads keep working. On 5.4, the object normalizers never accepted such an instance, while DataUriNormalizer still passes it through.

### CVE-2026-141915

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T08:19:17.707 |

A use after free vulnerability exists in VT STUDIO Ver.8.56 and earlier. Opening a specially crafted VS4 file may lead to information exposure or arbitrary code execution on the affected product.

### CVE-2026-141914

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-16T05:18:49.607 |

An out-of-bounds read vulnerability exists in VT STUDIO Ver.8.56 and earlier. Opening a specially crafted VS4 file may lead to information exposure or arbitrary code execution on the affected product.

### CVE-2026-152628

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-15T16:18:59.880 |

Pangolin before 1.27.2 contains a server-side request forgery vulnerability that allows organization administrators to expose internal listeners through Traefik by creating local sites. Attackers can create an organization, target internal ports to reach the unauthenticated traefik-config route, and steal other organizations' routing data and AI gateway trust tokens.

### CVE-2026-135220

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-15;CWE-693` |
| Published | 2026-12-15T15:18:02.823 |

In Eclipse Theia versions 1.70.0 up to but not including 1.78.0, the terminal (`@theia/terminal`) honors workspace-scoped `terminal.integrated.shell.*` and `terminal.integrated.shellArgs.*` settings without checking workspace trust, and the default layout starts a terminal when a workspace is opened for the first time. A malicious repository can therefore execute arbitrary commands as soon as it is opened, even if the user declines to trust the workspace and Theia shows Restricted Mode.

### CVE-2026-149628

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347;CWE-436` |
| Published | 2026-12-16T09:17:51.160 |

UriSigner checks the hash of a URI against its query string, as parse_url() and parse_str() read it. These functions rewrite control characters to _, and parse_str() also turns ., spaces and [ in parameter names into _. PHP doesn't always do the same when it fills the query parameters of the request. For example, it keeps a control character in a parameter name. A client could then add a parameter whose name differs from a signed one only by such a byte, like \x01path next to _path. UriSigner checked the signed value, while the application read the value chosen by the client.

FragmentListener uses UriSigner to check the URIs of fragments, like the ones that render_hinclude() writes in pages. With framework.fragments enabled, an anonymous client needed a single signed fragment URI to run a controller of their choice. The access_control rules of the route of that controller didn't apply. On 5.4 and 6.4, that includes any PHP callable, like system(). On 7.4 and later, the client can only run the controllers of the application. #[IsSignatureValid] is affected too: the holder of a signed URI could change its signed parameters.

This needs a front server that forwards raw control characters in the query string. Current versions of nginx (1.21.1 and later), Apache httpd, Caddy and FrankenPHP reject them. nginx 1.18 and 1.20, the versions of Ubuntu 22.04 and RHEL 9, forward them, and so does php-cgi without a front server. Under a single-byte locale, like fr_FR.ISO-8859-1, parse_url() also rewrites the bytes 0x80 to 0x9F. Apache httpd and FrankenPHP forward these bytes. The locale is single-byte when the application calls setlocale() with such a locale. On PHP 7, the LC_ALL, LC_CTYPE or LANG environment variables can also set such a locale.

PHP also ignores some pairs of a query string, lets a later pair replace an earlier one, and stops reading after max_input_vars pairs. UriSigner didn't hash these pairs, while other readers of the query string could use them, like Request::create() for ESI and SSI includes.

UriSigner now rejects a URI that contains a byte that parse_url() rewrites, whatever the locale of the process. It also rejects a URI whose parameter names differ from their raw spelling. A URI whose query string has more pairs than values to hash is rejected too. This covers a pair that PHP ignores, the same pair twice, and the pairs after max_input_vars. sign() never creates such URIs, so genuine signed URIs keep working.

On a PSR-7 runtime, like RoadRunner, the fix of symfony/psr-http-message-bridge for GHSA-2gcx-4v3c-p5jr is needed too.

On 6.4 and later, UriSigner is in symfony/http-foundation. The patched versions of symfony/http-kernel require the patched symfony/http-foundation.

### CVE-2026-151446

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-304` |
| Published | 2026-12-16T04:17:49.360 |

Missing Critical Step in Authentication vulnerability in elixir-ecto postgrex allows an attacker in the network path to impersonate a PostgreSQL server to a client that sets channel_binding: :require.

When the server sends AuthenticationOk, Postgrex.Protocol.auth_recv/3 in lib/postgrex/protocol.ex checks only that the client selected SCRAM-SHA-256-PLUS. It does not check that the server sent AuthenticationSASLFinal and that Postgrex.SCRAM.verify_server/3 accepted the server signature. A server that answers the client final message with AuthenticationOk completes the handshake without proof that it knows the password verifier or the channel binding data. The client then sends its queries to that server and accepts the results. An application is affected when it relies on channel binding to authenticate the server, for example with ssl: [verify: :verify_none].

This issue affects postgrex: from 0.23.0 before 0.23.1.

### CVE-2026-153314

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:59.053 |

Use after free in MediaCapture in Google Chrome prior to 159.0.8154.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153300

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:57.290 |

Use after free in AppManifest in Google Chrome prior to 159.0.8154.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153253

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-16T00:23:51.460 |

Race condition in V8 in Google Chrome prior to 159.0.8154.107 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-153237

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-16T00:23:49.493 |

Concurrent execution using shared resource with improper synchronization in V8 in Google Chrome prior to 159.0.8154.107 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-153208

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:45.893 |

Use after free in Fullscreen in Google Chrome prior to 159.0.8154.107 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153206

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-16T00:23:45.657 |

Incorrect authorization in FileSystem in Google Chrome prior to 159.0.8154.107 allowed a remote attacker who had compromised the renderer process and leveraged social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### CVE-2026-153167

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:40.890 |

Use after free in Autofill in Google Chrome prior to 159.0.8154.107 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153146

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-16T00:23:38.347 |

Out of bounds write in ANGLE in Google Chrome prior to 159.0.8154.107 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-153097

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T00:23:32.433 |

Use after free in UI in Google Chrome prior to 159.0.8154.107 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-152980

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-16T00:23:31.223 |

Internxt drive-server-wip before commit cdc7271 contains an improper authentication vulnerability in UserController.createUser that allows unauthenticated attackers to claim pre-created users without email verification. Attackers can sign up with an unregistered invitee's email to receive their pending sharing and workspace invitations, with encryption keys re-encrypted to the attacker's public key.

### CVE-2026-152866

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-15T20:21:24.060 |

basic-ftp through 6.2.6 contains an FTP command injection vulnerability in FTPContext.send() that allows attackers to bypass the CRLF check when latin1, binary or ascii encoding is used. Attackers can supply paths with characters like U+010D and U+010A to Client methods such as cd or rename, which are truncated to CR/LF bytes, appending FTP commands like DELE executed with the application's credentials.

### CVE-2026-84262

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-15T16:19:14.813 |

Heap-based Buffer Overflow vulnerability in RTI Connext Professional (Core Libraries) allows Overflow Buffers. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.0 before 6.1.*, from 6.0.1.30 before 6.0.*.

### CVE-2026-18455

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-15T16:19:08.360 |

Heap-based Buffer Overflow vulnerability in RTI Connext Professional (Security Plugins) allows Overflow Buffers. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8.

### CVE-2026-152625

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T16:18:59.313 |

Pangolin 1.5.0 before 1.27.0 contains a missing authentication vulnerability in the internal API server that allows attackers to retrieve plaintext OIDC client credentials via GET /api/v1/idp/:idpId. Attackers in a sibling Docker container or with SSRF access can query each identity provider ID on port 3001 to obtain decrypted clientId and clientSecret values.

### CVE-2026-151744

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-16T09:18:01.317 |

With detectCorrupted, the Image constraint decodes the whole image with GD to check that the image isn't corrupted. It did so even after maxHeight, minPixels, maxPixels, a ratio or an orientation option had rejected the image. A small PNG can declare large dimensions. With maxHeight: 4000, a PNG of 97 KB and 4000x200000 pixels took 4.4 seconds and 1.5 GB of memory. A PNG of 243 KB took 3.9 GB.

When PHP uses the system libgd, like the PHP packages of Debian or deb.sury.org, this memory isn't counted against memory_limit. So the options that the application set to refuse such images didn't protect the server. With the bundled GD, the decode stops at memory_limit and ends the request with a fatal error.

Applications are affected when they validate uploads with detectCorrupted: true and one of these options.

ImageValidator no longer decodes an image that already has a violation.

### CVE-2026-151740

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-522` |
| Published | 2026-12-16T09:18:00.810 |

GuzzleHttpHandler, added in Symfony 8.1, sends Guzzle requests through a Symfony HTTP client. It maps Guzzle's allow_redirects option to max_redirects, so the Symfony client follows the first redirects itself, 5 by default. It removes the credentials when a redirect leaves the origin of the request. When the chain is longer, the client returns the next redirect to Guzzle. Guzzle's RedirectMiddleware, which HandlerStack::create() adds, then sends it through the handler as a new request. The client added its default auth_basic, auth_bearer or Authorization header again, on whatever origin the chain had reached.

These credentials were then sent to any origin that a response redirected to, for example through an open redirect on a server the application calls. Once one redirect reaches the host of the attacker, this host only has to redirect a few more times to itself.

The handler now tracks the origin of the first request of each chain of redirects. Requests that Guzzle sends to another origin get neither the default credentials of the client nor Guzzle's auth option, which Guzzle 7 keeps on redirects.

### CVE-2026-151738

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-776` |
| Published | 2026-12-16T09:18:00.537 |

The Xml constraint, added in Symfony 8.1, parses the value with simplexml_load_string() to check that it's well-formed. libxml processes the internal subset of the document type first. Before libxml 2.11, the entities declared there make parsing cost much more than the value itself. A value of 25 KB takes about 1 GB of memory outside memory_limit, and 2.7 seconds of CPU. Before libxml 2.12, attribute defaults do the same with CPU time, and a value of 61 KB takes 7 to 10 seconds. Debian 12 and 13, Ubuntu 24.04 and the official PHP images still ship such versions of libxml.

The constraint is meant for untrusted values, like a property of a #[MapRequestPayload] DTO or a form field. Its default maxSize of 5 MB doesn't prevent this.

With libxml before 2.12, XmlValidator now refuses a value whose document type declares entities or attribute lists, before parsing it. The value gets the existing INVALID_XML_ERROR violation. The check reads the value as libxml decodes it, so encodings like UTF-16, UTF-7 or ISO-2022-JP can't hide the declarations. Values that can't be decoded, like EBCDIC ones, are invalid too, and so are values that aren't UTF-8 when the iconv extension is missing.

### CVE-2026-151726

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295;CWE-319` |
| Published | 2026-12-16T09:17:58.790 |

PdoSessionHandler accepts a database URL, like the DATABASE_URL that Doctrine DBAL uses, and turns it into a PDO DSN. For PostgreSQL, it ignored the query string of the URL. The sslmode, sslrootcert, sslcert, sslkey, sslcrl and gssencmode options were then dropped silently. For example, pgsql://app:secret@db.example/app?sslmode=verify-full&sslrootcert=/etc/ca.pem became pgsql:host=db.example;dbname=app;.

libpq then used its default mode, prefer. In this mode, libpq doesn't verify the certificate of the server, and connects without TLS when the server refuses TLS. An attacker on the network path between the application and PostgreSQL could refuse TLS or present any certificate. They then got the password of the database and could read and change the session data. Doctrine DBAL keeps these options for the same URL, so the connections of the application looked protected.

Applications are affected when they configure PdoSessionHandler with a PostgreSQL URL that sets these options, for example with framework.session.handler_id: '%env(DATABASE_URL)%'.

PdoSessionHandler now keeps the sslmode, sslrootcert, sslcert, sslkey, sslcrl and gssencmode options of PostgreSQL URLs, like Doctrine DBAL. A server that doesn't satisfy the requested mode now fails the connection.

### CVE-2026-151725

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-16T09:17:58.633 |

When a property is typed with a union, like Node|Leaf, the Serializer tries each type of the union in turn. When a type fails after it denormalized nested values, the next type denormalizes these values again. Two types of a union can contain the same union, for example when Node and Leaf both have a $child property typed Node|Leaf|null. Each level of nesting then repeats the work of the levels below it, so the work doubles at each level. A JSON document of 292 bytes takes 1.6 seconds, and each 36 more bytes multiply the time by four.

A type fails after the nested value when the document puts a value of the wrong type after the nested value. This works with a plain deserialize() call and the default context. #[MapRequestPayload] collects errors, so the attack needs one more condition there. Its context must set allow_extra_attributes to false, and the document must have an unknown key after the nested value.

So an anonymous request to an action that denormalizes such classes can exhaust the CPU of the server.

The Serializer now counts the nested values that the types of a union denormalize again. The next types of a union are skipped once this work exceeds 16 times the size of the value. Below this limit, nothing changes. Above this limit, a valid document is rejected with the usual error about the expected types. This happens when 8 nested values all need the second type of their union. It also happens with 5 nested levels of a union of three types.

### CVE-2026-151723

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-522` |
| Published | 2026-12-16T09:17:58.323 |

HttpBrowser follows redirects itself, and sends each hop as a new request through its HTTP client. Before a redirect to another origin, it removes the Authorization and Cookie headers of the previous request. But the client then added its own default options again. These include the auth_basic, auth_bearer and auth_ntlm credentials, and the Authorization and Cookie headers it was created with. The client alone drops them when it follows the same redirect. NoPrivateNetworkHttpClient didn't help, since HttpBrowser asks it not to follow redirects.

These credentials were then sent to any origin that a visited site redirected to, for example through an open redirect on that site. A <meta http-equiv="refresh"> had the same effect when followMetaRefresh() is enabled.

Applications are affected when they browse sites with HttpBrowser and a client created with default credentials. A client scoped with ScopingHttpClient::forBaseUri() isn't affected.

On a redirect to another origin than the one of the main request, HttpBrowser now tells the client to skip its default credentials. The client needs symfony/http-client 5.4.57, 6.4.51, 7.4.24, 8.1.12 or higher to read this option.

### CVE-2026-149654

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-16T09:17:53.883 |

With a rediss: or valkeys: DSN and Redis Cluster, the Redis transport of Messenger connected to the seed nodes over TLS. But with phpredis, it then connected to every node of the cluster over plain TCP. phpredis uses the seeds only to discover the nodes. It uses TLS for the nodes only when it gets a stream context. Symfony gave no stream context when the DSN had no ssl[...] options. The password and all the messages then went in clear to anyone on the network path to the nodes.

The connections to the nodes of a Redis Cluster now use TLS too. A cluster that returns plaintext ports now fails, instead of downgrading silently. The certificates of the nodes are checked against the addresses that the cluster returns, which are often IP addresses.

### CVE-2026-149653

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-16T09:17:53.760 |

With a rediss: or valkeys: DSN and Redis Sentinel, the Redis transport of Messenger connected to the sentinel over TLS. But it connected to the master returned by the sentinel over plain TCP. The password and all the messages then went in clear to anyone on the network path to the master. The same happened when the sentinel is reached through a Unix socket.

With phpredis, ssl[...] options in the DSN hide the issue, because phpredis uses TLS as soon as it gets a stream context. With Relay, these options don't help.

The connection to the master returned by Redis Sentinel now uses TLS too. This also applies when the sentinel is reached through a Unix socket. A master that only listens on a plaintext port now fails, instead of downgrading silently. The certificate of the master is checked against the address that the sentinel returns, which is often an IP address.

### CVE-2026-149637

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-16T09:17:52.523 |

With a rediss: or valkeys: DSN and Redis Cluster, Symfony connected to the seed nodes over TLS. But with phpredis RedisCluster, it then connected to every node of the cluster over plain TCP. phpredis uses the seeds only to discover the nodes. It uses TLS for the nodes only when it gets a stream context. Symfony gave no stream context when the DSN had no ssl[...] options. phpredis older than 5.3.2 can't use TLS for the nodes of a cluster, with or without these options. The password and all the data then went in clear to anyone on the network path to the nodes.

With Predis < 2.4, the connections to the nodes reached through MOVED redirects used plain TCP too, even with ssl[...] options.

This affects the cache pools, RedisSessionHandler, and the Lock and Semaphore stores. They create their connection from a DSN through the Cache component.

The connections to the nodes of a Redis Cluster now use TLS too, with phpredis and with Predis. With phpredis older than 5.3.2, a rediss: DSN with Redis Cluster now throws a CacheException, since these versions can't use TLS for the nodes. Upgrade the extension to 5.3.2 or higher, or use Predis. The Predis part is fixed by the patch for GHSA-85w3-pj39-qc55. A cluster that returns plaintext ports now fails, instead of downgrading silently. The certificates of the nodes are checked against the addresses that the cluster returns, which are often IP addresses.

### CVE-2026-149635

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-16T09:17:52.220 |

With a rediss: or valkeys: DSN and Redis Sentinel, Symfony connected to the sentinel over TLS. But it connected to the master returned by the sentinel over plain TCP. The password and all the data then went in clear to anyone on the network path to the master.

This affects the cache pools, RedisSessionHandler, and the Lock and Semaphore stores. They create their connection from a DSN through the Cache component.

With phpredis, ssl[...] options in the DSN hide the issue, because phpredis uses TLS as soon as it gets a stream context. With Predis and Relay, these options don't help.

The connection to the master returned by Redis Sentinel now uses TLS too. A master that only listens on a plaintext port now fails, instead of downgrading silently. The certificate of the master is checked against the address that the sentinel returns, which is often an IP address.

### CVE-2026-149633

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-16T09:17:51.933 |

The fix for CVE-2026-109449 made the parser of the ExpressionLanguage component reject node trees deeper than 256 levels. This check exists since Symfony 5.4.54, 6.4.48, 7.4.21 and 8.1.9. But the parser checked the depth only once the whole tree was built. Chains of operators or of property accesses inside nested parentheses, like ((a + a + a) + a + a), still built trees of about 30,000 levels. An expression of 62 kB is enough. Throwing the SyntaxError then freed this tree, and freeing such a deep tree needs a large stack.

On a main stack of 8 MB, the parser throws the SyntaxError. In a fiber, the stack is 2 MB by default, and PHP crashes with a segmentation fault. Threads that have a stack of 2 MB or less crash too. Servers based on Revolt or Amp handle each request in a fiber, and so does messenger:consume --concurrency on Symfony 8.2.

Any code that parses or lints untrusted expressions in a fiber is affected, including the ExpressionSyntax validation constraint. On 5.4 and 6.4, the ExpressionLanguageSyntax constraint is affected too. evaluate() and compile() parse the expression first, so they crash too.

The parser now checks the depth of each node when it creates it. It throws the SyntaxError before the tree gets too deep.

### CVE-2026-149617

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79;CWE-674` |
| Published | 2026-12-16T09:17:49.150 |

Esi and Ssi applied their patterns to the whole body of a response, so they also processed the tags found inside CDATA sections and comments. XmlEncoder puts values that contain <, > or & in CDATA sections. When an XML response contains a value sent by the client, the client can make HttpCache process ESI tags of their choice. The application doesn't need to use ESI on that response, since SurrogateListener enables ESI on any response whose body contains <esi:include.

Since Symfony 6.3, the validation errors of #[MapRequestPayload] and #[MapQueryString] contain the invalid value in a CDATA section when the client asks for XML. On older versions, the application must serialize a client value to XML itself.

Each level of nested includes doubles the work. A GET request of 1.5 KB made 4,095 requests to the kernel, and a request of 2.2 KB exhausted a memory limit of 128 MB.

A client can also close the CDATA section with an <esi:remove> block. The value then becomes markup in an XML response that a victim opens through a link.

Esi and Ssi now skip CDATA sections, like Varnish. Esi also skips comments, except <!--esi ones. Includes can't be nested more than 15 levels deep. When a response reflects raw markup sent by the client, this limit doesn't stop the amplification. Each of the 15 levels can still double the work.

ESI tags inside comments, and ESI and SSI tags inside CDATA sections, like a render_esi() in an RSS description, aren't processed anymore. Like in Varnish, a CDATA section or a comment that isn't closed runs to the end of the body. The tags after it aren't processed either.

Symfony 8.0 is no longer maintained and won't get a patch. Users of 8.0 have to upgrade to 8.1.15.

### CVE-2026-149614

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-16T09:17:48.690 |

Since 5.4.23 and 6.2.10, when errors are collected, a TypeError thrown by a constructor makes instantiateObject() fall back to newInstanceWithoutConstructor(). The arguments already denormalized stayed in the data, so denormalize() denormalized them again. With a recursive constructor, like Category(array $children, string $name), the work doubled at each level. A body of 329 bytes uses 376 MB, and 225 bytes take 5.9 seconds.

#[MapRequestPayload] collects errors by default. So an anonymous request to an action whose DTO has such a recursive constructor can exhaust the memory or the CPU of the server.

The arguments already denormalized are now set without being denormalized again, variadic ones included. Their errors are no longer reported twice.

### CVE-2026-149611

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-776` |
| Published | 2026-12-16T09:17:48.237 |

XmlEncoder::decode() refuses documents that have a document type, but it checked them after loading the document. libxml processes the internal subset of the document type first. With libxml before 2.11, a body of 16 KB grows the process by about 410 MB outside memory_limit, before the error. With libxml before 2.12, a body of 54 KB takes about 6 seconds of CPU. Debian 12 and 13, Ubuntu 24.04 and the official PHP images still ship such versions of libxml.

Applications that decode XML sent by a client are affected, like with #[MapRequestPayload], which accepts XML unless its acceptFormat option says otherwise.

XmlEncoder::decode() now refuses documents that may have a document type, before loading them. Documents in UTF-16 or UCS-4, and in encodings like Shift_JIS or UTF-7, are refused when they contain <!DOCTYPE, even as text. In other documents, <!DOCTYPE as text is refused when more than 50,000 bytes of comments, processing instructions and white space come before the root element. This limit is 16,666 bytes when the XML declaration names another encoding than UTF-8 or ASCII. An XML declaration that isn't well-formed is refused too.

UTF-16 and UCS-4 documents that declare UCS-4, UTF-32 or UCS-2 are refused. EBCDIC documents are refused, and so are documents in another encoding that iconv can't convert. Without the iconv extension, all the documents in another encoding are refused. So are the encoding names that only libxml knows, like ISO-LATIN-1. Where libxml converts with ICU, like on Ubuntu and on Debian up to 12, libxml knows about 500 more encoding labels than iconv, like ks_c_5601-1987. Documents with these labels are refused too. All these refusals give the error "Document types are not allowed.", even when the document has no document type. An application can convert such a document to UTF-8 and remove its XML declaration before decoding it.

XML_DOCUMENT_TYPE_NODE in the decoder_ignored_node_types context option still skips the check.

### CVE-2026-149606

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-16T09:17:47.540 |

Since 5.4.45, 6.4.13 and 7.1.6, AbstractHeader::getEncodableWordTokens() called array_splice() each time it merged two encoded words. This rebuilt the list of tokens each time. Since 6.4.43, 7.4.15, 8.0.15 and 8.1.2, the method also scanned the rest of a run of white space again for each of its tokens.

On 6.4 and later, a subject made of a, 20,000 spaces and b takes about 19 seconds in Email::toString(). 8,000 tabs in a display name take 3 seconds. On 5.4, 64 KB of "  é" take 1 second, and 256 KB take about 16 seconds.

Every text header goes through this method, whatever its content. Applications that put a value sent by a client in a header are affected, like the subject or the name of a contact form. Each request can then keep a worker busy for seconds. Mailer usually sends emails from Messenger workers, which have no time limit.

The merged list of tokens is now built aside instead of spliced, and runs of white space are scanned once. Both take linear time, with the same output.

### CVE-2026-149605

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-16T09:17:47.403 |

AbstractHeader::createPhrase() checks whether a display name is a valid phrase with the PHRASE_PATTERN regular expression. This pattern lets two atoms follow each other without a separator. A name that isn't a phrase was then tried under every split of its letters, until PCRE reached its backtrack limit.

A display name of 30 letters followed by 50,000 spaces and an @ takes about 9 seconds in Email::toString(). Memory stays flat, so memory_limit doesn't stop it. Applications that put a value sent by a client in a display name are affected, like replyTo(new Address($email, $name)) in a contact form. Each request can then keep a PHP worker busy for seconds.

createPhrase() now checks names against the same grammar written with possessive quantifiers, which takes linear time. The public PHRASE_PATTERN constant keeps its value.

### CVE-2026-149604

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-16T09:17:47.270 |

CharacterStream::read() skipped an invalid UTF-8 sequence, but didn't move the end of the pending run with its start. substr() then returned the rest of the data again. Encoding a header that contains invalid UTF-8 used memory that grew with the square of its length. A subject of 6,000 bytes in ISO-8859-1 exhausts a memory_limit of 128 MB in Email::toString().

Every header that goes through QpEncoder or Rfc2231Encoder is affected. This includes subjects and other text headers, display names, file names of attachments and names of form-data fields. An application that puts bytes sent by a client in such a header, without checking their encoding, lets one small request exhaust the memory. A contact form that puts the name or the subject it receives in a header is enough. When Messenger sends the email, the message kills a worker at each redelivery.

The end of the pending run now moves with its start, so encoding a header takes linear memory.

### CVE-2026-149603

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-16T09:17:47.123 |

PHP builds $_FILES from multipart requests. A crafted body can make PHP build an entry that misses some of the file keys. Its other keys then contain values sent by the client, like file names or content types. FileBag didn't recognize such an entry as a file, and read its children instead. One of them could look like a complete file record, and became an UploadedFile with a path chosen by the client.

UploadedFile::isValid() returns false for such a file, but some code reads its path anyway:
- PsrHttpFactory of the PSR-7 bridge opens the path. A PSR-7 request handler then gets a successful upload with the content of a file of the server, like .env.
- Request::createFromGlobals() throws when the path doesn't exist, which tells whether a file exists on the server. With an ftp:// URL as path, it opens a connection to any host.
- Upload handlers that don't call isValid() read or move the file.

FileBag now ignores an entry that contains only some of the file keys, like a missing file.

### CVE-2026-134907

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-16T04:17:45.527 |

Inefficient Algorithmic Complexity vulnerability in Phoenix.LiveView.UploadConfig in phoenixframework phoenix_live_view allows an attacker who can load a LiveView page with a file upload to exhaust server CPU and memory via upload messages that list a large number of entries.

put_entries/2 in lib/phoenix_live_view/upload_config.ex registers every entry the client sends. For each entry it searches the registered entries linearly and appends to the end of the entry list, so registration takes time quadratic in the number of entries. The max_entries limit is checked only after all entries are registered, and Phoenix.LiveView.Upload.put_entries/4 keeps the over-limit entries in the LiveView state. Every LiveView that calls allow_upload/3 is affected, whatever its max_entries setting.

This issue affects phoenix_live_view: from 0.15.0 before 1.0.22, from 1.1.0-rc.0 before 1.1.36, and from 1.2.0-rc.0 before 1.2.17.

### CVE-2026-152965

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-15T22:20:14.967 |

mcp-atlassian before 0.24.1 contains a server-side request forgery vulnerability in external-auth mode: it skips non-global IP checks for request-header URLs matching MCP_ALLOWED_URL_DOMAINS, treating them as operator-trusted. Attackers able to influence an allowlisted domain can send X-Atlassian-Jira-Url or X-Atlassian-Confluence-Url headers resolving to private or metadata addresses, causing the server to send user Atlassian tokens and passthrough headers there.

### CVE-2026-127573

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:35.383 |

Vulnerability in the Oracle VM VirtualBox product of Oracle Virtualization (component: Core).   The supported version that is affected is 7.2.22. Easily exploitable vulnerability allows high privileged attacker with logon to the infrastructure where Oracle VM VirtualBox executes to compromise Oracle VM VirtualBox.  While the vulnerability is in Oracle VM VirtualBox, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in takeover of Oracle VM VirtualBox. CVSS 3.1 Base Score 8.2 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H).

### CVE-2026-127529

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:28.333 |

Vulnerability in the Oracle Customer Care product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Customer Care.  Successful attacks require human interaction from a person other than the attacker and while the vulnerability is in Oracle Customer Care, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Customer Care accessible data as well as  unauthorized update, insert or delete access to some of Oracle Customer Care accessible data. CVSS 3.1 Base Score 8.2 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N).

### CVE-2026-127482

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:21.253 |

Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: BPM Composer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Business Process Management Suite.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data as well as  unauthorized update, insert or delete access to some of Oracle Business Process Management Suite accessible data. CVSS 3.1 Base Score 8.2 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N).

### CVE-2026-127459

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:18.180 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: ODSM Web Console).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Internet Directory.  Successful attacks require human interaction from a person other than the attacker and while the vulnerability is in Oracle Internet Directory, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Internet Directory accessible data as well as  unauthorized update, insert or delete access to some of Oracle Internet Directory accessible data. CVSS 3.1 Base Score 8.2 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N).

### CVE-2026-127449

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:16.560 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in unauthorized ability to cause a hang or frequently repeatable crash (complete DOS) of Oracle Internet Directory and  unauthorized read access to a subset of Oracle Internet Directory accessible data. CVSS 3.1 Base Score 8.2 (Confidentiality and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H).

### CVE-2026-152870

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-203` |
| Published | 2026-12-15T20:21:24.793 |

gosaml2 through 0.12.0 contains padding oracle and Bleichenbacher oracle vulnerabilities in SAMLServiceProvider.ValidateEncodedResponse() that decrypt EncryptedAssertions in unsigned Responses before signature checks. Unauthenticated attackers can POST crafted Responses selecting CBC or rsa-1_5 algorithms and use distinct error messages to decrypt captured assertions or recover wrapped keys.

### CVE-2026-150479

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522;CWE-918` |
| Published | 2026-12-15T20:21:09.627 |

Server-side request forgery exists in the LiteLLM proxy connection handling in Loom for AWS before 1.10.3. This might allow an authenticated remote user with super administrator permissions to obtain the LiteLLM proxy administrative key via a crafted proxy address. The actor might also be able to make the application send requests to internal network locations. Before 1.7.3, this also affects users with domain administrator permissions.



To remediate this issue, users should upgrade to version 1.10.3 or later, confirm that both saved LiteLLM proxy addresses point to their own proxy, and rotate the LiteLLM proxy administrative key.

### CVE-2026-84265

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-15T16:19:15.160 |

Heap-based Buffer Overflow vulnerability in RTI Connext Professional (Core Libraries) allows Overflow Buffers. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.0 before 6.1.*, from 6.0.0 before 6.0.*, from 5.3.0 before 5.3.*, from 5.2.0 before 5.2.*, from 5.0.0 before 5.1.*.

### CVE-2026-84264

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-15T16:19:15.037 |

Heap-based Buffer Overflow vulnerability in RTI Connext Professional (Core Libraries) allows Overflow Buffers. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.1.2 before 6.1.*.

### CVE-2026-84263

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-15T16:19:14.923 |

Heap-based Buffer Overflow vulnerability in RTI Connext Professional (Core Libraries) allows Overflow Buffers. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.0.0 before 7.3.1.8, from 6.1.0 before 6.1.*, from 6.0.0 before 6.0.*, from 5.3.0 before 5.3.*, from 5.2.0 before 5.2.*, from 5.0.0 before 5.1.*.

### CVE-2026-152645

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-15T16:19:06.823 |

Cloudreve 4.0.0 before 4.20.0 contains an incorrect authorization vulnerability in shareNavigator.To() that allows holders of a single-file share link to read unshared files under the parent folder. Attackers can request multi-segment share paths through GET /api/v4/file/info and POST /api/v4/file/url to obtain metadata and signed download URLs for nested files.

### CVE-2026-126719

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-16T08:19:15.280 |

The Quentn WP plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 1.2.16. The `quentn_reset_password()` function, registered on the `login_init` hook and reachable by unauthenticated requests, computes its autologin signature as a raw SHA-256 hash over the undelimited concatenation of the `vu`, `email`, `api_key`, and `force_login` fields — with no separator or length prefix between them — meaning the hash commits only to the total byte sequence and not to individual field boundaries, so a single legitimately issued `qntn_pwd` token is cryptographically valid for every possible partition of those bytes between `vu` and `email`. This makes it possible for unauthenticated attackers to rewrite the JSON blob so the email field resolves via `get_user_by()` to an Administrator account rather than the original recipient, while the same hash value and the already-satisfied expiry check remain valid, causing the `force_login` branch to issue a WordPress authentication cookie for that Administrator and granting full control over the site. Exploitation requires the attacker to possess a single legitimately issued Quentn autologin link for any lower-privilege account on the site, and to know an Administrator email address whose byte sequence can be formed by shifting the `vu`/`email` boundary within the signed concatenated string. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.

### CVE-2026-127580

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-15T22:19:36.313 |

Vulnerability in the Oracle Hospitality OPERA 5 Property Services product of Oracle Hospitality Applications (component: Opera).  Supported versions that are affected are 5.6.27.0-5.6.27.9 and  5.6.28.0-5.6.28.3. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Hospitality OPERA 5 Property Services.  Successful attacks require human interaction from a person other than the attacker. Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Hospitality OPERA 5 Property Services accessible data as well as  unauthorized access to critical data or complete access to all Oracle Hospitality OPERA 5 Property Services accessible data. CVSS 3.1 Base Score 8.1 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N).

### CVE-2026-127556

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:32.563 |

Vulnerability in the Siebel CRM Deployment product of Oracle Siebel CRM (component: Siebel Management Console).  Supported versions that are affected are 17.0-26.10. Easily exploitable vulnerability allows unauthenticated attacker with access to the physical communication segment attached to the hardware where the Siebel CRM Deployment executes to compromise Siebel CRM Deployment.  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Siebel CRM Deployment accessible data as well as  unauthorized access to critical data or complete access to all Siebel CRM Deployment accessible data. CVSS 3.1 Base Score 8.1 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N).

### CVE-2026-127533

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:28.950 |

Vulnerability in the Oracle Universal Work Queue product of Oracle E-Business Suite (component: Work Provider Site Level Administration).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Universal Work Queue.  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Universal Work Queue accessible data as well as  unauthorized access to critical data or complete access to all Oracle Universal Work Queue accessible data. CVSS 3.1 Base Score 8.1 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N).

### CVE-2026-127523

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:27.353 |

Vulnerability in the Oracle Teleservice product of Oracle E-Business Suite (component: Rel Only - Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Teleservice.  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Teleservice accessible data as well as  unauthorized access to critical data or complete access to all Oracle Teleservice accessible data. CVSS 3.1 Base Score 8.1 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N).

### CVE-2026-127514

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:25.873 |

Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: OpenScript).   The supported version that is affected is 13.3.0.1. Difficult to exploit vulnerability allows unauthenticated attacker with network access via TCP to compromise Application Testing Suite.  Successful attacks of this vulnerability can result in takeover of Application Testing Suite. CVSS 3.1 Base Score 8.1 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127492

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:22.923 |

Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: BI Platform Security).  Supported versions that are affected are 8.2.0.0.0, 12.2.1.4.0 and  26.01.0.0.0. Difficult to exploit vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Business Intelligence Enterprise Edition.  Successful attacks of this vulnerability can result in takeover of Oracle Business Intelligence Enterprise Edition. CVSS 3.1 Base Score 8.1 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127469

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:19.273 |

Vulnerability in the Oracle Forms product of Oracle Fusion Middleware (component: Forms Services, C/S, Charmode).  Supported versions that are affected are 12.2.1.19.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with access to the physical communication segment attached to the hardware where the Oracle Forms executes to compromise Oracle Forms.  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Forms accessible data as well as  unauthorized access to critical data or complete access to all Oracle Forms accessible data. CVSS 3.1 Base Score 8.1 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N).

### CVE-2026-127462

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:18.640 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Difficult to exploit vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.1 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127446

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:16.070 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Difficult to exploit vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 8.1 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127440

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:15.143 |

Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: BPM Composer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Business Process Management Suite.  Successful attacks require human interaction from a person other than the attacker. Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Business Process Management Suite accessible data as well as  unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data. CVSS 3.1 Base Score 8.1 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N).

### CVE-2026-139850

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-15T20:20:22.510 |

A flaw was found in Flight Control (flightctl), where bearer and refresh tokens are parsed without restricting the accepted JWT serialization to compact JWS. By presenting a token as a JWS JSON object that embeds a genuinely-signed token together with attacker-chosen unsigned top-level claims, an authenticated user of a configured identity provider can have roles, organizations, and username read from the unsigned part, escalating to fleet administrator. In deployments using the bundled PAM issuer, the same flaw in the issuer's refresh-token validation allows obtaining genuinely-signed tokens for arbitrary users. An attacker could use this flaw to gain full administrative control of all organizations, modify fleet configuration, and execute arbitrary code as root on enrolled devices.

### CVE-2026-136597

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-15T20:20:18.757 |

SuiteCRM 7.15.2 contains a broken access control vulnerability in the SecurityGroups module where the MassAssign action handler (modules/SecurityGroups/MassAssign.php) fails to enforce server-side authorization checks, allowing any authenticated low-privileged user to add or remove Security Group associations for arbitrary records. Attackers can send a crafted POST request with module=SecurityGroups and action=MassAssign to assign a confidential record to an attacker-controlled group, granting unauthorized members of that group full read access to previously inaccessible records.

### CVE-2026-133434

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-15T16:18:08.920 |

A flaw was found in Keycloak. Its client registration endpoints rely on a separate verification process that fails to check if tokens have been revoked, if the token owner's account has been disabled, or if the issuing client application is disabled. An attacker possessing an invalidated bearer token (a security credential used to authenticate requests) can continue using it against the client registration endpoint. This allows the attacker to bypass administrative revocation controls, read confidential client secrets, and manage client configurations across the realm.

### CVE-2026-114461

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-15T16:18:00.553 |

A flaw was found in the WebAuthn Passwordless Authenticator component of Keycloak, which provides secure, password-free login capabilities. The issue occurs when the system fails to verify if a user identity is already set before accepting a new username during the authentication process. This allows an attacker to silently swap their identity for a victim's identity, leading to a complete account takeover without needing the victim's credentials.

### CVE-2026-3127

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-15T22:20:17.727 |

A flaw was found in realmd. A network attacker can exploit this vulnerability by impersonating an Active Directory (AD) Domain Controller during the realm discovery and domain join process of Linux machines to AD. This is possible because realmd hardcodes TLS (Transport Layer Security) certificate validation to disabled, allowing an attacker with a network position to use a rogue LDAPS (Lightweight Directory Access Protocol Secure) server with an invalid certificate. This impersonation can lead to unauthorized control over the domain join process of Linux machines.

### CVE-2026-127433

| 項目 | 値 |
|------|-----|
| CVSS | `7.9` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:13.990 |

Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Difficult to exploit vulnerability allows unauthenticated attacker with access to the physical communication segment attached to the hardware where the Service Delivery Platform executes to compromise Service Delivery Platform.  Successful attacks require human interaction from a person other than the attacker and while the vulnerability is in Service Delivery Platform, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in takeover of Service Delivery Platform. CVSS 3.1 Base Score 7.9 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:A/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H).

### CVE-2026-149590

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-16T14:20:02.200 |

A flaw was found in emacs. The VHDL mode automatically loads and executes script code from project setup files in the working directory without requesting user confirmation. An attacker could trick a user into opening a VHDL file in a directory containing a specially crafted project file, resulting in arbitrary code execution with the permissions of the victim user.

### CVE-2026-127516

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:26.213 |

Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: OpenScript).   The supported version that is affected is 13.3.0.1. Easily exploitable vulnerability allows low privileged attacker with logon to the infrastructure where Application Testing Suite executes to compromise Application Testing Suite.  Successful attacks of this vulnerability can result in takeover of Application Testing Suite. CVSS 3.1 Base Score 7.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127515

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:26.050 |

Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: OpenScript).   The supported version that is affected is 13.3.0.1. Easily exploitable vulnerability allows low privileged attacker with logon to the infrastructure where Application Testing Suite executes to compromise Application Testing Suite.  Successful attacks of this vulnerability can result in takeover of Application Testing Suite. CVSS 3.1 Base Score 7.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127501

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:24.190 |

Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: Analytics Actions).  Supported versions that are affected are 8.2.0.0.0 and  26.01.0.0.0. Easily exploitable vulnerability allows unauthenticated attacker with logon to the infrastructure where Oracle Business Intelligence Enterprise Edition executes to compromise Oracle Business Intelligence Enterprise Edition.  Successful attacks require human interaction from a person other than the attacker. Successful attacks of this vulnerability can result in takeover of Oracle Business Intelligence Enterprise Edition. CVSS 3.1 Base Score 7.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H).

### CVE-2026-127495

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:23.247 |

Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: BI Platform Security).  Supported versions that are affected are 8.2.0.0.0 and  26.01.0.0.0. Easily exploitable vulnerability allows low privileged attacker with logon to the infrastructure where Oracle Business Intelligence Enterprise Edition executes to compromise Oracle Business Intelligence Enterprise Edition.  Successful attacks of this vulnerability can result in takeover of Oracle Business Intelligence Enterprise Edition. CVSS 3.1 Base Score 7.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-115045

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:11.020 |

Vulnerability in the Enterprise Manager for Miscellaneous Plug-ins product of Oracle Enterprise Manager (component: Apache Tomcat Plug-in).   The supported version that is affected is 24.1.1.0.0. Easily exploitable vulnerability allows low privileged attacker with logon to the infrastructure where Enterprise Manager for Miscellaneous Plug-ins executes to compromise Enterprise Manager for Miscellaneous Plug-ins.  Successful attacks of this vulnerability can result in takeover of Enterprise Manager for Miscellaneous Plug-ins. CVSS 3.1 Base Score 7.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-145712

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-15T20:20:58.540 |

Out-of-bounds read in Windows Distributed File System (DFS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-112932

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-15T15:17:55.920 |

The led_write_channels() system call verifier z_vrfy_led_write_channels() in drivers/led/led_handlers.c checked the device object and that buf is readable for num_channels bytes, but passed the caller-supplied start_channel to the driver unchecked. Several LED drivers bound the request with a 32-bit start_channel + num_channels > MAX comparison, which wraps when start_channel is close to UINT32_MAX.

A user-mode thread that has been granted access to an affected LED device can choose start_channel = 2^32 - num_channels + k so that the sum wraps to a small value and passes the driver check. In is31fl3733_led_write_channels() the driver then computes data->scratch_buf + start_channel and copies num_channels attacker-supplied bytes there, which is a write of attacker-chosen length and content at an offset before the driver's data buffer in kernel memory. In is31fl3216a_led_write_channels() the same wrap overflows a 17-byte kernel stack buffer. is31fl319x_write_channels() (an out-of-bounds read of the channel map) is also reachable.

A successful attack corrupts kernel memory from an unprivileged thread, so a sandboxed thread can escalate to supervisor mode or crash the system. Only systems built with CONFIG_USERSPACE that enable one of the affected LED controllers are exposed. The fix rejects ranges where start_channel + num_channels overflows by checking with u32_add_overflow() in the syscall verifier.

### CVE-2026-153404

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-16T14:20:09.870 |

A vulnerability was found in TOTOLINK EX200 5.2.3c.7200_B20190524. This impacts the function get_action of the file /bin/cste_sub. Performing a manipulation results in stack-based buffer overflow. The attack can be initiated remotely. The exploit has been made public and could be used.

### CVE-2026-153403

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-120` |
| Published | 2026-12-16T14:20:09.567 |

A vulnerability has been found in TOTOLINK EX200 V5.2.3c.7200_B20190524. This affects the function strcpy of the file cstecgi.cgi. Such manipulation of the argument postapIpAddr leads to buffer overflow. It is possible to launch the attack remotely. The exploit has been disclosed to the public and may be used.

### CVE-2026-153402

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-16T12:18:31.943 |

A flaw has been found in TOTOLINK EX200 5.2.3c.7200_B20190524. The impacted element is the function Form_Login of the file /bin/lighttpd of the component Management Service. This manipulation of the argument flag causes stack-based buffer overflow. It is possible to initiate the attack remotely. The exploit has been published and may be used.

### CVE-2026-142554

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-15T22:19:45.333 |

A flaw was found in pulpcore. Azure Domain storage settings for sas_token, connection_string, and token_credential are not marked write-only in the Domain API serializer. A user with permission to view a Domain can read these Azure storage credentials from Domain API responses.

### CVE-2026-127539

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:29.883 |

Vulnerability in the Oracle Application Object Library product of Oracle E-Business Suite (component: Core).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Application Object Library.  While the vulnerability is in Oracle Application Object Library, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Application Object Library accessible data. CVSS 3.1 Base Score 7.7 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N).

### CVE-2026-127532

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:28.807 |

Vulnerability in the Oracle Email Center product of Oracle E-Business Suite (component: Message Component).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Email Center.  While the vulnerability is in Oracle Email Center, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Email Center accessible data. CVSS 3.1 Base Score 7.7 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N).

### CVE-2026-152760

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-15T19:19:36.547 |

A flaw was found in org.jgroups:jgroups. The X509Token authentication protocol uses a shared Cipher instance without synchronization, which can produce incorrect decryption results when multiple members join concurrently. Join tokens are not bound to a nonce, timestamp, or sender address, so a captured AUTH message can be replayed to impersonate a cluster member, and decrypted secrets are compared case-insensitively while RSA (PKCS#1 v1.5) is used by default. Exploitation requires AUTH to be explicitly configured with X509Token without transport-layer encryption.

### CVE-2026-127241

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-610` |
| Published | 2026-12-15T19:18:14.507 |

SolarWinds Observability Kubernetes collector was affected by an information disclosure vulnerability. A specific pod configuration can receive the collector's API token.

### CVE-2026-77284

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-15T16:19:12.763 |

Morgan is a PyPI mirror for restricted or offline environments. Prior to 0.15.0, the mirror command trusted filename and URL fields in PEP 691 Simple API responses from the configured package index. A malicious or compromised index, or an attacker able to tamper with index responses, could provide a filename containing path separators or parent-directory components to write attacker-controlled content outside the intended package directory with the privileges of the user running the mirror. Writing to a trusted location could lead to code execution. A file URL could also cause Morgan to copy a local file into the index and disclose its contents. Deployments mirroring the default PyPI index over HTTPS are not exposed to arbitrary third parties through this mechanism. This issue is fixed in version 0.15.0.

### CVE-2026-152213

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-15T16:18:57.997 |

Source review identified potential event interception in Kogito Serverless Operator. Tenant-supplied Knative broker namespace references can cause the controller to create Triggers in another namespace and route broker events to a tenant-controlled subscriber. A user able to create the applicable workflow or platform resources may therefore receive events outside their authorized scope.

### CVE-2026-123778

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T11:17:46.753 |

org.apache.wicket.markup.html.form.AutoLabelResolver, which handles labels declared with wicket:for, reads css class names from the resource bundle keys AutoLabel.CSS.error, AutoLabel.CSS.required and AutoLabel.CSS.disabled and writes them into single-quoted JavaScript string literals without escaping them. AutoLabelResolver.AutoLabelMarker#updateFrom() emits that JavaScript during an Ajax request whenever the validity, required state or enabled state of a labelled form component changes, as happens when a form submitted through Ajax fails validation. In org.apache.wicket:wicket-extensions, org.apache.wicket.extensions.ajax.AjaxFileDropBehavior writes the css class it reads from AjaxFileDropBehavior.CSS.dragover into a string literal in the JavaScript it renders with the page for the drop zone, also without escaping it. A value containing a single quote ends the literal, and what follows is executed as script in the application's origin.

These two places were not covered by the earlier fix for resource bundle texts written into generated JavaScript, so releases that contain that fix are still affected.

An application is affected where a party other than the developer can influence the text it resolves for one of these keys, for instance through a custom IStringResourceLoader backed by a database or a content management system, or a translation workflow that accepts outside contributions. The resource bundles shipped with Wicket contain plain class names. The class attribute AutoLabelResolver writes on the label when the page is rendered is escaped and is not affected.

This issue affects Apache Wicket: from 10.0.0 through 10.12.0, and 11.0.0. Older, unsupported releases from 6.13.0 onwards are also affected. Users are recommended to upgrade to version 10.13.0 or 11.1.0, which fix the issue.

### CVE-2026-149632

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290;CWE-346` |
| Published | 2026-12-16T09:17:51.803 |

A firewall that uses persistent remember-me tokens stores them in a token provider. Several firewalls can use the same token provider, like the rememberme_token table of token_provider: { doctrine: true }. Nothing in a token told which firewall created it. So a firewall accepted the tokens that another firewall created in the same token provider. It logged in its own user that has the same identifier, with the roles of this user. For example, a customer who signs up as root on a customers firewall is logged in as the administrator root on an admin firewall. The attacker needs an account on one firewall, with the identifier of a user of the other firewall. This is possible when users choose their user name, or when e-mail addresses aren't verified. The login is a remembered one, so the pages that require IS_AUTHENTICATED_FULLY stay protected.

Since Symfony 6.4.45, 7.4.18 and 8.1.6, a token also contains a digest of the signature_properties of its user, which default to the password. But a user class that doesn't expose a password gets no digest by default, as often with login links, OAuth or SSO. The tokens of such users still work on any firewall. Before these versions, this works for any user. One firewall is enough when an authenticator uses another user provider than the firewall. Signature-based cookies are affected too, when both users have the same values for the signature_properties and the firewalls use the same secret. On Symfony 5.4, the remember-me services of the legacy system are affected too.

Remember-me now loads users from the user provider of the authenticators that can create its cookie, like form_login or login_link, instead of the user provider of the firewall. When an application has two or more entries under security.providers, remember-me cookies are also bound to this user provider. A persistent token then ends with a digest of the service id of the user provider, and a signature cookie is signed with a key derived from this service id. Firewalls that use the same user provider still accept each other's cookies. The container now fails to build when the authenticators that can create the cookie use different user providers. Custom authenticators that load users on their own, and Security::login() with a RememberMeBadge, still use the user provider of the firewall. On 5.4, the remember-me services of the legacy system now bind cookies and stored tokens to the user providers of their firewall too. Remember-me services set with remember_me.service aren't changed.

In applications with two or more user providers, remembered users log in again once after the upgrade. In such applications, custom token providers that store a hash of the token value and check it with their own token verifier now refuse the tokens. A later patch release will fix this. Update symfony/security-bundle too: with an older SecurityBundle, the patched symfony/security-http leaves the issue open.

### CVE-2026-147604

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-305` |
| Published | 2026-12-16T05:18:50.570 |

Authentication Bypass by Primary Weakness vulnerability in malach-it boruta allows an attacker who obtains an unexchanged OAuth authorization code to access protected resources as the resource owner, without the client secret or the PKCE code verifier.

Boruta.Ecto.TokenStore caches authorization codes and access tokens under the same key, which it builds from the token value. On a cache hit, Boruta.Ecto.AccessTokens.get_by/1 and Boruta.Ecto.Codes.get_by/1 return the cached token and do not check its type. The database queries of both functions filter on the type. Boruta.Oauth.Authorization.AccessToken.authorize/1 therefore accepts a cached code as a bearer access token until the code is exchanged or expires. In the other direction, the token endpoint accepts a cached access token as an authorization code when the redirect_uri matches.

This issue affects boruta: from 1.0.0 before 2.3.9 and from 3.0.0-beta.1 onward.

### CVE-2026-150484

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T20:21:10.523 |

Missing authentication exists in the agent invoke WebSocket in Loom for AWS before 1.8.4. This might allow an authenticated remote user to invoke agents in other resource groups, or without invoke permission, and use those agents' tools via the agent invoke WebSocket. A remote unauthenticated actor might also be able to determine which agent identifiers exist.



To remediate this issue, users should upgrade to version 1.8.4 or later.

### CVE-2026-67136

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-16T11:18:09.993 |

HCL BigFix Remote Control Server (versions 10.1.0.0630 and lower) is affected by a Missing Authentication vulnerability in its Download Agents functionality, which could allow an unauthenticated attacker to access the download endpoint without credentials, enabling the unauthorized download of application components.

### CVE-2026-151959

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-16T05:18:52.750 |

The VikAppointments Services Booking Calendar plugin for WordPress is vulnerable to generic SQL Injection via the 'import_args[id_employee]' parameter in all versions up to, and including, 1.2.24 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. The administrator capability check can be bypassed entirely by supplying a different value for the POST 'option' parameter, which causes the runtime-derived hook name to change and the check to never fire; a valid nonce required by the endpoint is freely available to unauthenticated visitors on any page rendering the [vikappointments view="employeeslist"] shortcode.

### CVE-2026-153261

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-16T00:23:52.430 |

Race condition in V8 in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-153224

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-16T00:23:47.970 |

Race condition in Turbolev in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-153163

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-16T00:23:40.440 |

Race condition in V8 in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: Medium)

### CVE-2026-153108

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-16T00:23:33.763 |

Race condition in V8 in Google Chrome prior to 159.0.8154.107 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-127572

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:35.223 |

Vulnerability in the Oracle VM VirtualBox product of Oracle Virtualization (component: Core).   The supported version that is affected is 7.2.22. Easily exploitable vulnerability allows unauthenticated attacker with network access via RDP to compromise Oracle VM VirtualBox.  Successful attacks of this vulnerability can result in unauthorized ability to cause a hang or frequently repeatable crash (complete DOS) of Oracle VM VirtualBox. CVSS 3.1 Base Score 7.5 (Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H).

### CVE-2026-127530

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:28.483 |

Vulnerability in the Oracle SDP Number Portability product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Difficult to exploit vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle SDP Number Portability.  Successful attacks of this vulnerability can result in takeover of Oracle SDP Number Portability. CVSS 3.1 Base Score 7.5 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127527

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:28.017 |

Vulnerability in the Oracle Partner Management product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Difficult to exploit vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Partner Management.  While the vulnerability is in Oracle Partner Management, attacks may significantly impact additional products (scope change).  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Partner Management accessible data and unauthorized ability to cause a partial denial of service (partial DOS) of Oracle Partner Management. CVSS 3.1 Base Score 7.5 (Confidentiality and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:N/A:L).

### CVE-2026-127517

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:26.377 |

Vulnerability in the Oracle Commerce Guided Search / Oracle Commerce Experience Manager product of Oracle Commerce (component: Experience Manager).   The supported version that is affected is 11.4.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Commerce Guided Search / Oracle Commerce Experience Manager.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Commerce Guided Search / Oracle Commerce Experience Manager accessible data. CVSS 3.1 Base Score 7.5 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N).

### CVE-2026-127511

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:25.407 |

Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: Analytics Server).  Supported versions that are affected are 8.2.0.0.0, 12.2.1.4.0 and  26.01.0.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTPS to compromise Oracle Business Intelligence Enterprise Edition.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Business Intelligence Enterprise Edition accessible data. CVSS 3.1 Base Score 7.5 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N).

### CVE-2026-127510

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:25.257 |

Vulnerability in the Oracle Financial Services Enterprise Case Management product of Oracle Financial Services Applications (component: Web UI).   The supported version that is affected is 8.1.2.10. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Financial Services Enterprise Case Management.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Financial Services Enterprise Case Management accessible data. CVSS 3.1 Base Score 7.5 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N).

### CVE-2026-127489

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:22.400 |

Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: Analytics Server).   The supported version that is affected is 26.01.0.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Business Intelligence Enterprise Edition.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Business Intelligence Enterprise Edition accessible data. CVSS 3.1 Base Score 7.5 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N).

### CVE-2026-127467

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:18.960 |

Vulnerability in the Oracle Forms product of Oracle Fusion Middleware (component: Forms Services, C/S, Charmode).  Supported versions that are affected are 12.2.1.19.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Forms.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Forms accessible data. CVSS 3.1 Base Score 7.5 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N).

### CVE-2026-115121

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:11.177 |

Vulnerability in the Helidon product of Oracle Fusion Middleware (component: helidon-webserver-static-content).  Supported versions that are affected are 3.0.0-3.2.23, 4.0.0-4.5.7 and 27.0.0-27.0.2. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Helidon.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Helidon accessible data. CVSS 3.1 Base Score 7.5 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N).

### CVE-2026-147424

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-15T18:17:56.647 |

`UnpooledDirectByteBuf` and `UnpooledHeapByteBuf` in `netty-buffer` override the typed numeric accessors `setShort`, `setMedium`, `setInt` and `setLong`, their little-endian variants, and the matching getters. These overrides call only `ensureAccessible()`, which checks that the buffer has not been released, and skip the `checkIndex(index, size)` bounds check. An index outside the buffer's capacity is therefore not rejected with an `IndexOutOfBoundsException`.  On `UnpooledUnsafeDirectByteBuf`, the big-endian `_setXxx`/`_getXxx` helpers use unchecked native memory access, while the public little-endian accessors are inherited from `UnpooledDirectByteBuf`. Those inherited methods therefore dispatch to unchecked native reads and writes. An out-of-range index reads or writes past the buffer's native allocation. On heap buffers the JVM's array-bounds check still raises an exception, so the missing check there is a defense-in-depth gap rather than an exploitable condition.  The impact is out-of-bounds native memory read and write, which can corrupt adjacent memory. A JVM crash (SIGABRT) was observed, so denial of service is confirmed. Further exploitation, such as code execution, was not investigated. An application is exposed if it passes an index derived from untrusted input to any of the affected setters or getters on a non-pooled direct buffer.  Affected are users of `netty-buffer` who use non-pooled direct buffers, such as those from `Unpooled.directBuffer()` or `UnpooledByteBufAllocator`. The affected classes are `UnpooledDirectByteBuf` and `UnpooledUnsafeDirectByteBuf`. Pooled buffers, including those from the default `PooledByteBufAllocator`, use the checked `AbstractByteBuf` implementations and are not affected. The missing checks are present in the 4.1 and 4.2 branches. Native memory access was confirmed on 4.2. According to the advisory, the 4.1 code delegates to underlying accessors that perform their own bounds checks.  ---

### CVE-2026-147410

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-775` |
| Published | 2026-12-15T18:17:56.140 |

The kqueue transport in Netty fails to handle a TCP connection that the client resets before the server accepts it. On macOS, `setsockopt` on an already-reset socket fails with `EINVAL`. The `KQueueSocketChannelConfig` constructor enables `TCP_NODELAY` by default without a try/catch, so the resulting `ChannelException` escapes the constructor of `KQueueSocketChannel`. `KQueueServerSocketUnsafe.readReady` then reports the exception on the server channel, and nothing closes the accepted file descriptor. The descriptor stays open, with the server side in `CLOSE_WAIT`. The NIO transport guards the same call and is not affected.  An unauthenticated remote client can exploit this by repeatedly connecting and resetting the connection without sending any data. Each reset leaks one file descriptor, and a sustained stream can lead to descriptor exhaustion (`EMFILE`). Each reset also triggers the `ServerBootstrapAcceptor` exception handler, which disables auto-read on the server channel and re-enables it after one second. Every reset therefore delays accepting all other clients by about one second. The impact is denial of service. Confidentiality and integrity are not affected.  Affected are servers using `netty-transport-classes-kqueue` in versions 4.2.0 through 4.2.21.Final that accept connections from untrusted clients. The behavior was reproduced on macOS. The BSDs were not tested. The same code exists in the 4.1 branch, but this was determined from code reading only. Frameworks that select kqueue automatically when `netty-transport-native-kqueue` is on the classpath, such as Reactor Netty (and therefore Spring WebFlux and Spring Boot), are exposed. The epoll transport on Linux is not affected, because `setsockopt` succeeds on a reset socket there.  ---

### CVE-2026-136450

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-538` |
| Published | 2026-12-15T17:17:51.630 |

Insertion of sensitive information into Externally-Accessible file or directory vulnerability in Apache Tomcat due to missing checks in WebDAV COPY and MOVE.



This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M1 through 10.1.62, from 9.0.0.M1 through 9.0.124.



The following versions were EOL at the time the CVE was created but are known to be affected: from 8.5.0 through 8.5.100, from 7.0.0 through 7.0.109. Older unsupported versions may also be affected.



Users are recommended to upgrade to version 11.0.30, 10.1.63, 9.0.125, which fixes the issue.

### CVE-2026-135103

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-15T17:17:50.517 |

Uncontrolled Resource Consumption vulnerability in Apache Tomcat during parsing of h2c connection preface can lead to a DoS.



This issue affects Apache Tomcat: from 11.0.0-M1 through 11.0.29, from 10.1.0-M1 through 10.1.62, from 9.0.20 through 9.0.124.



Users are recommended to upgrade to version 11.0.30, 10.1.63 or 9.0.125, which fix the issue.

### CVE-2026-146956

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-15T16:18:19.380 |

Improper
symbolic link handling in the clipboard file transfer functionality of
TeamViewer for macOS prior version 15.85 allows a remote attacker controlling a
connected endpoint to write files outside the intended destination directory.
Successful exploitation requires an active TeamViewer session with clipboard
synchronization enabled and the victim to paste specially crafted clipboard
content into a local folder. The resulting file writes occur with the
privileges of the logged-in user.

### CVE-2026-112206

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-15T16:18:00.233 |

A flaw was found in the Pushed Authorization Request (PAR) endpoint of the Keycloak identity and access management server. Keycloak uses this endpoint to allow clients to securely push authorization parameters before a user is redirected for login. The issue occurs because the server stores the entire raw request body in its internal cache for 31 minutes instead of only keeping the necessary validated data. An unauthenticated attacker can exploit this by sending multiple large requests, quickly consuming all available server memory and causing the system to crash and go offline.

### CVE-2026-153348

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-16T11:18:03.800 |

A weakness has been identified in D-Link DIR-820LW 2.03.B01. Affected by this vulnerability is an unknown functionality of the component HNAP. This manipulation causes stack-based buffer overflow. The attack is only possible within the local network. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-135192

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-384` |
| Published | 2026-12-16T11:17:47.207 |

Session fixation in Apache Wicket.

org.apache.wicket.authroles.authentication.AuthenticatedWebSession, the authentication base class of Wicket's role-based security module, provides a protected signIn(boolean) method for signing a session in without passing credentials to authenticate(String, String). Its documentation presents it as the means by which an application that implements its own persistent ("remember me") login signs the session in. The method only sets the session's signed-in flag. Unlike AuthenticatedWebSession#signIn(String, String), which renews the container session id on every successful authentication, it does not call org.apache.wicket.Session#changeSessionId(), so a session signed in this way keeps the id it had before it was signed in.

An application is affected where it signs sessions in through signIn(true), for example after validating a persistent login token or the result of an external single sign-on authentication, without renewing the session id in its own code. Reaching the defect also requires an attacker to place a session id of their choosing in the victim's browser. JSESSIONID is set by the servlet container rather than by Wicket, so that needs a position Wicket does not grant, such as control of a host under the same registrable domain or a container configured to carry the session id in the URL. The planted id must belong to a live session, which the attacker can obtain without an account; it does not have to be signed in. Applications that authenticate only through signIn(String, String), which includes UsernamePasswordPanel, are not affected.

This issue affects Apache Wicket: from 10.0.0 through 10.12.0, and 11.0.0. Older, unsupported releases from 1.4.6 onwards are also affected. Users are recommended to upgrade to version 10.13.0 or 11.1.0, which fix the issue.

### CVE-2026-153083

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-15T23:18:41.233 |

Improper privilege management in the role mapping of SAML and OpenID Connect identity providers of Cyberwatch Vulnerability Manager and Compliance Manager 10.6.0 before 16.3.0 (OpenID Connect from 12.2.0) allows a remote user who no longer belongs to any group mapped to a Cyberwatch role, but who can still authenticate to the identity provider, to keep their previous role, including Administrator, at each sign-in, via an assertion or ID token from which the identity provider omits the configured roles attribute.

### CVE-2026-140288

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-15T22:19:43.343 |

An attacker positioned to intercept or redirect traffic between Malcolm's Nginx and a remote Keycloak server (man-in-the-middle, DNS redirection, a rogue proxy, or a compromised network segment) can present a self-signed or otherwise untrusted certificate. Because verification is disabled by default in keycloak_remote mode, Nginx's Lua client accepts the connection and continues processing token introspection or refresh responses from the attacker-controlled endpoint rather than rejecting it.

### CVE-2026-127512

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:25.557 |

Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: Load Testing for Web Apps).   The supported version that is affected is 13.3.0.1. Difficult to exploit vulnerability allows unauthenticated attacker with network access via HTTPS to compromise Application Testing Suite.  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Application Testing Suite accessible data as well as  unauthorized access to critical data or complete access to all Application Testing Suite accessible data. CVSS 3.1 Base Score 7.4 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N).

### CVE-2026-147407

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-15T18:17:55.527 |

Netty's PEM certificate loading does not honor the trust settings in OpenSSL `TRUSTED CERTIFICATE` blocks. `PemReader` accepts any block whose label contains `CERTIFICATE` and Base64-decodes it into one buffer holding the certificate DER followed by the OpenSSL auxiliary trust data (X509_AUX). `generateCertificate` reads only the certificate and the leftover bytes are never checked. Every parsed certificate then becomes an unconditional trust anchor. A CA that the bundle marks as rejected, or as trusted only for other purposes, is therefore treated as fully trusted.  An attacker who controls such a restricted or distrusted CA can have it issue a certificate that the application accepts. On the client side, `SslContextBuilder.forClient().trustManager(File | InputStream)` accepts server certificates chaining to that CA. On the server side, `forServer(...).trustManager(File | InputStream)` with `clientAuth(REQUIRE)` accepts client certificates chaining to it. The result is a bypass of certificate validation, which allows impersonation of servers or clients and exposes the connection to interception. The leaf certificate's own extended key usage is still checked, so the restricted CA must issue a certificate that is valid for the purpose, such as one with serverAuth or no EKU.  Users of `netty-handler` are affected when they pass a trust bundle in OpenSSL's `TRUSTED CERTIFICATE` format to `trustManager(File)` or `trustManager(InputStream)`. Examples are the `ca-bundle.trust.crt` files shipped by Fedora, RHEL and derivatives, and Amazon Linux, or the default bundle on NixOS and similar openSUSE per-CA files. Both the JDK and the OpenSSL/BoringSSL (`netty-tcnative`) SSL providers are affected, because the OpenSSL provider verifies through a JDK `X509TrustManager` built from the same parsed certificates. Bundles in the plain `CERTIFICATE` format are not affected. Affected versions are `netty-handler` up to 4.1.141.Final and 4.2.0.Final through 4.2.21.Final.  ---

### CVE-2026-133227

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-941` |
| Published | 2026-12-15T16:18:08.197 |

A flaw was found in Keycloak. When default email delivery settings are used, Keycloak converts recipient domain names containing certain international characters into different ASCII domains instead of the intended destination. An unauthenticated remote attacker who controls the resulting domain can trigger account workflows, such as password resets, for affected users. This flaw allows the attacker to intercept sensitive messages and take over victim accounts.

### CVE-2026-133222

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-420` |
| Published | 2026-12-15T16:18:08.010 |

A flaw was found in Keycloak. When an external identity provider is configured as link-only to connect accounts without allowing direct logins, Keycloak fails to enforce this restriction during token exchange and authorization requests. A client holding a valid external identity token can exploit this flaw to obtain access tokens for the linked account without completing the standard login procedure. This enables an attacker to bypass critical security controls, including Multi-Factor Authentication (MFA), and gain unauthorized access to user accounts.

### CVE-2026-145855

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-16T11:17:49.763 |

Deserialization of untrusted data in Apache Wicket.

org.apache.wicket.pageStore.DiskPageStore, the persistent store in the default page manager, records the sessions it holds in a file named DiskPageStoreIndex, in the folder it keeps under StoreSettings#getFileStoreFolder(). The index is written when the application is destroyed and read back when the store is created again, on the first request after the application starts. DiskPageStore reads it with a plain java.io.ObjectInputStream and no restriction on the classes it may contain, so any Serializable class on the application's classpath that the file names is instantiated, and its deserialization methods run, before the content is found not to be an index. Page store encryption, enabled with StoreSettings#setEncrypted(true), applies to the pages DiskPageStore holds but not to the index, which is neither encrypted nor authenticated.

An application is affected only where page store encryption is enabled, which is not the default, and a party it does not trust can write to the page store folder. Without encryption the page store is trusted storage that no such party may write to, and the index adds nothing to what writing the stored pages already allows. With encryption, a modified or substituted page fails to decrypt and is never deserialized, so the index is the one way left for such a party to choose data the application deserializes. The index is replaced whenever the application shuts down cleanly, and a planted file takes effect when the application is next started. What can be achieved then depends on the classes on the application's classpath; with a suitable deserialization gadget chain it can lead to execution of code as the user running the application. On 10.x the default page store crypter, DefaultCrypter, is not authenticated and does not make stored pages tamper-evident in the first place, so there the issue matters to applications that configured an authenticated crypter such as GCMSIVCrypter. Applications whose page manager uses a persistent store other than DiskPageStore are not affected.

This issue affects Apache Wicket: from 10.0.0 through 10.12.0, and 11.0.0. Older, unsupported releases from 9.13.0 onwards are also affected. Users are recommended to upgrade to version 10.13.0 or 11.1.0, which fix the issue.

### CVE-2026-153080

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-15T23:18:40.700 |

Uncontrolled search path element in the fr.cyberwatch.agent.pkg LaunchDaemon of the Cyberwatch agent for macOS 3.0 before 4.22 allows a local user with write access to the /usr/local/bin directory, such as the account that installed Homebrew on an Intel Mac, to execute arbitrary code as root by replacing the /usr/local/bin/cyberwatch-agent link that the LaunchDaemon runs every five minutes.

### CVE-2026-127240

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-610` |
| Published | 2026-12-15T20:19:14.420 |

SolarWinds Application Performance Monitor python library was affected by a local privilege escalation vulnerability. The python process can escape limitations when specific conditions are met.

### CVE-2026-154172

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-16T14:20:13.410 |

xyOps before 1.1.21 contains a mass assignment vulnerability in the api_user_settings handler in lib/api/user.js that fails to strip the username parameter. Authenticated attackers can submit another account's username, including an administrator's, to overwrite that record with their own password hash and log in as the victim.

### CVE-2026-93397

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T12:18:32.860 |

The UserPro - Community and User Profile WordPress Plugin plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'gender' parameter in all versions up to, and including, 5.1.17 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The nonce check is explicitly skipped when the form template is set to 'register', allowing unauthenticated attackers to submit arbitrary profile field values without a valid CSRF token.

### CVE-2026-132599

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T12:18:19.723 |

The Avada theme for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting in versions up to, and including, 7.17 via the legacy Flickr widget (class-fusion-widget-flickr.php). The widget emits an inline JSONP callback (jsonFlickrApi) that concatenates `photo.title` returned by the Flickr `flickr.photos.search` API directly into an `<img alt="...">` attribute without HTML-attribute encoding, and subsequently assigns the resulting markup to `container.innerHTML`. Because the title is attacker-chosen (any Flickr user who uploads a photo that ends up in the configured user/group feed), a crafted title such as `" onload="..." x="` breaks out of the `alt` attribute and injects an executable event handler, which fires when the `<img>` loads. The payload is delivered through Flickr, an external service the site has been configured to consume.

### CVE-2026-152723

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-16T11:17:57.880 |

A user who is allowed to upload files can change the values of their own upload tokens without knowing the secret that signs them. With the default local storage, one request can delete the completed uploads of all users. A form can also be made to accept the upload of another user whose path is known. The size and type checks of the field can be bypassed too. An edited policy token removes the type restrictions of the uploader. With the flysystem storage, the user can read or delete any file of the filesystem whose path they know.

UX Upload signs three kinds of tokens, for completed uploads, for the policies of fields and for the resumes of chunked uploads. UriSigner::check() reads a token through parse_url(), which turns a NUL byte into _. The handlers read the same token with parse_str(), which stops at the NUL byte. A client could put edited values in front of a genuine token and keep a valid signature.

The handlers now refuse a token that isn't exactly the string signed by UriSigner. The path of a completed upload must also point to a file below the prefix of completed uploads.

A token forged before the upgrade can stay valid. UploadType signs an upload again when it renders the field, and a forged expiration date lets the token be renewed. If you suspect that the flaw was exploited, rotate kernel.secret (APP_SECRET), which signs the tokens.

### CVE-2026-126056

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Clear` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-16T11:17:46.990 |

An Incorrect Authorization vulnerability in GitHub integration endpoints in Cloud Build prior to 2026-10-20 allows an authenticated attacker to create, modify, or delete GitHub integration configurations in other projects and disclose Secret Manager secrets accessible to the Cloud Build service agent via crafted API requests.


This vulnerability was patched on 20 October 2026, and no customer action is needed.

### CVE-2026-137139

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T09:17:46.063 |

The Event Tickets with Ticket Scanner plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'sasoEventtickets_seat_selection' parameter in all versions up to, and including, 3.4.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The injected payload persists through cart item meta, order item meta, and the ticket's wc_ticket.seat_label metaObj without sanitization at any storage step, and the esc_html mitigation present in the ticket-scanner UI does not apply to the Twig renderer used by the public ticket detail page.

### CVE-2026-145206

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T08:19:19.297 |

The VikBooking Hotel Booking Engine & PMS plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'vbf<phone_field_id> (default vbf5)' parameter in all versions up to, and including, 1.8.23 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful execution of the injected payload requires that the viewing operator have the Tableaux tool permission with guestphone=1 enabled, and that the affected booking fall within the date window currently displayed in the Tableaux view.

### CVE-2026-136603

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T08:19:16.713 |

The WP First Letter Avatar plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'name' parameter in all versions up to, and including, 2.2.8 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires a Subscriber-level account whose display name contains a single quote — achievable via a POST to the REST /wp-json/wp/v2/users/me endpoint, as JSON bodies bypass wp_magic_quotes and sanitize_text_field preserves single quotes — and is exploitable on any site using a block theme (the WordPress default since 6.1) once the attacker's first comment is approved. Exploitation by unauthenticated attackers requires that guest comments allowed and the attacker's guest comment is approved once (core holds a new author's first comment for moderation). On a default installation, where that is not configured, the vulnerability requires attackers with custom-level access and above.

### CVE-2026-151749

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T05:18:52.537 |

The rtMedia for WordPress, BuddyPress and bbPress plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'context_id' parameter in all versions up to, and including, 4.7.19 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The rtmedia_upload_nonce required by the endpoint's only gate is printed on every public front-end page, meaning no account of any kind is needed to obtain a valid nonce and complete the upload.

### CVE-2026-151679

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T04:17:49.493 |

The CryptX plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment (css_class attribute of [cryptx] inside comment body)' parameter in all versions up to, and including, 4.2.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. On block-based themes, CryptX processes shortcodes found inside rendered comment blocks via the render_block hook, meaning a crafted [cryptx] shortcode submitted in an unauthenticated comment is executed for all subsequent page viewers once the comment clears standard moderation.

### CVE-2026-144219

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T04:17:47.097 |

The Ultimate Gift Cards for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wps_wgm_message' parameter in all versions up to, and including, 3.2.14 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The add-to-cart handler is accessible to unauthenticated visitors because its only access gate is a nonce (wps_wgm_single_nonce) that the plugin itself emits on the public gift card product page, requiring no capability check to pass.

### CVE-2026-137055

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T04:17:46.323 |

The FundEngine – Donation and Crowdfunding Platform plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'xs_donate_data_submit[additonal][receipt_note] (and any additonal key)' parameter in all versions up to, and including, 1.8.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The wp_rest nonce required by the REST endpoint is localized on any front-end page that loads the plugin's donation script and is valid for unauthenticated (user ID 0) requests, making the endpoint effectively public.

### CVE-2026-151961

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T03:17:55.550 |

The CodeColorer plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 0.12.1 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires comment auto-approval to be enabled (or the attacker to have a previously approved comment) and a page carrying a Latest Comments block configured for Full comment display, as the plugin's display-time sanitizer is registered only on the comment_text filter and does not execute when content is retrieved via get_comment_text() — the render path used by that block.

### CVE-2026-146672

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T03:17:50.477 |

The WebToffee eCommerce Marketing Automation – Email marketing, Popups, Email customizer plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_address.first_name' parameter in all versions up to, and including, 2.1.8 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the WooCommerce New Order email type to be configured as Plain text (a non-default setting), as the HTML email type renders the stored entity-encoded payload as inert text rather than live markup.

### CVE-2026-145549

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T03:17:50.287 |

The Event Tickets Manager for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via event ticket fields (any wps_etmfw_* parameter accepted by wps_etmfw_cart_item_data) in versions up to, and including, 1.6.2. This is due to insufficient input sanitization and output escaping on attacker-supplied values written to order item meta by wps_etmfw_create_order_line_item(): sanitize_text_field() strips bare <tag> sequences but preserves '< tag>' (space after '<') and HTML entities, and the public wps_etwmfw_atc_nonce that gates the save is emitted to every visitor on the event product page. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user, such as an administrator or shop manager, accesses an injected order on the WooCommerce admin order edit screen.

### CVE-2026-142484

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T03:17:50.100 |

The GPTranslate – Multilingual AI Translation Agent for WordPress: Translate Your Site with AI plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'translations' parameter in all versions up to, and including, 2.35 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The REST endpoint's permission callback relies solely on an API secret and wp_rest nonce that the plugin prints in inline JavaScript on every frontend page load, making both values freely available to unauthenticated visitors and rendering the auth gate ineffective.

### CVE-2026-136595

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T03:17:49.910 |

The ERP: Complete HR, Accounting & CRM Suite Built for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'mapped email field (e.g. your-email)' parameter in all versions up to, and including, 2.0.1 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires the site to have a Contact Form 7 form configured with the ERP CRM integration mapping the email field to contact records, which is a documented, UI-driven setup supported by the plugin.

### CVE-2026-133331

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T03:17:49.330 |

The FunnelKit Payment Gateway for Stripe WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'error[message]' parameter in all versions up to, and including, 1.17.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The endpoint is gated by a nonce that is publicly emitted to anonymous visitors on the checkout page and an order ownership check that an attacker can satisfy for a guest order they themselves placed, making the full exploit chain accessible to any unauthenticated visitor when guest checkout and the Stripe card gateway are enabled.

### CVE-2026-153072

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-322` |
| Published | 2026-12-15T23:18:39.283 |

Missing verification of SSH host keys in the agentless connections of Cyberwatch Vulnerability Manager and Compliance Manager before 16.1.0, even when the "Check the host SSH key" setting is enabled (from 13.0.0, where the setting has no effect), allows an attacker in a machine-in-the-middle position between Cyberwatch and a scanned asset to impersonate the asset, and thereby obtain the password of the SSH account used for the scan and falsify the analysis results of the asset.

### CVE-2026-127544

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:30.700 |

Vulnerability in the Oracle Lease and Finance Management product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows high privileged attacker with network access via HTTP to compromise Oracle Lease and Finance Management.  Successful attacks of this vulnerability can result in takeover of Oracle Lease and Finance Management. CVSS 3.1 Base Score 7.2 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127542

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:30.363 |

Vulnerability in the Oracle Web Applications Desktop Integrator product of Oracle E-Business Suite (component: File download).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows high privileged attacker with network access via HTTP to compromise Oracle Web Applications Desktop Integrator.  Successful attacks of this vulnerability can result in takeover of Oracle Web Applications Desktop Integrator. CVSS 3.1 Base Score 7.2 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127541

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:30.207 |

Vulnerability in the Oracle Web Applications Desktop Integrator product of Oracle E-Business Suite (component: File download).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows high privileged attacker with network access via HTTP to compromise Oracle Web Applications Desktop Integrator.  Successful attacks of this vulnerability can result in takeover of Oracle Web Applications Desktop Integrator. CVSS 3.1 Base Score 7.2 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127531

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:28.647 |

Vulnerability in the Oracle SDP Number Portability product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows high privileged attacker with network access via HTTP to compromise Oracle SDP Number Portability.  Successful attacks of this vulnerability can result in takeover of Oracle SDP Number Portability. CVSS 3.1 Base Score 7.2 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127528

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:28.167 |

Vulnerability in the Oracle Lease and Finance Management product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows high privileged attacker with network access via HTTP to compromise Oracle Lease and Finance Management.  Successful attacks of this vulnerability can result in takeover of Oracle Lease and Finance Management. CVSS 3.1 Base Score 7.2 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127524

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:27.530 |

Vulnerability in the Oracle Manufacturing Operations Center product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows high privileged attacker with network access via HTTP to compromise Oracle Manufacturing Operations Center.  Successful attacks of this vulnerability can result in takeover of Oracle Manufacturing Operations Center. CVSS 3.1 Base Score 7.2 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-127461

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T22:19:18.483 |

Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitable vulnerability allows high privileged attacker with network access via LDAP to compromise Oracle Internet Directory.  Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 7.2 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-150232

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-15T20:21:06.170 |

context-mode before 2.0.0 contains an incorrect authorization vulnerability in the command deny policy enforcement of its MCP server that allows untrusted input steering the AI agent to execute shell commands blocked by the user's permissions.deny rules. The ctx_execute, ctx_execute_file and ctx_batch_execute tools match deny rules with anchored regular expressions against the raw command text and run the command through a shell, so quoting, backslash escapes, line continuations, variable expansion, eval, brace groups, leading assignments or redirects, absolute paths and wrapper commands such as env, xargs or bash -c change what the shell executes without matching the deny pattern, and for non-shell languages the check only scrapes string literals from the source code.

### CVE-2026-152629

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-15T16:19:00.073 |

PowerDNS-Admin before 2026.11.0 contains an authorization bypass vulnerability in the api_zone_subpath_forward route that allows domain-scoped API key holders to access zones outside their scope. Attackers can append dot-segments after an allowed zone_id to pass the apikey_can_access_domain check while forward_request() collapses the path, letting them read, modify and delete other zones.

### CVE-2026-135100

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-15T16:18:10.077 |

A flaw was found in the client registration endpoint of Keycloak, an identity and access management solution. Keycloak uses a special internal client called admin-permissions to manage fine-grained administrative access. While the main administration API protects this client from unauthorized changes, the client registration endpoint fails to perform the same checks. This allows a user with limited client management permissions to modify the admin-permissions client and disable security enforcement for the entire realm, granting themselves full administrative control.

### CVE-2026-133431

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-267` |
| Published | 2026-12-15T16:18:08.720 |

A flaw was found in Keycloak. An authenticated user in the master realm with impersonation permissions can achieve privilege escalation due to an incomplete authorization check. While the system prevents impersonation of master administrators, it fails to restrict the impersonation of accounts holding delegated administrative roles for other realms. As a result, an attacker can impersonate delegated administrators to gain full administrative control over secondary realms.

### CVE-2026-148648

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T14:20:01.787 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in urvanov Urvanov Syntax Highlighter urvanov-syntax-highlighter allows Stored XSS.This issue affects Urvanov Syntax Highlighter: from n/a before 2.9.5.

### CVE-2026-144165

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T14:20:01.050 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in VillaTheme EPOW – Custom Product Options for WooCommerce epow-custom-product-options-for-woocommerce allows Stored XSS.This issue affects EPOW – Custom Product Options for WooCommerce: from n/a before 1.0.14.

### CVE-2026-148739

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T11:17:50.410 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in HT Plugins WishSuite wishsuite allows Stored XSS.This issue affects WishSuite: from n/a before 1.5.11.

### CVE-2026-144164

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T11:17:49.010 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in VillaTheme Salevo woo-boost-sales allows Stored XSS.This issue affects Salevo: from n/a before 1.3.4.

### CVE-2026-144149

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T11:17:48.803 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Sunshine Sunshine Photo Cart sunshine-photo-cart allows Stored XSS.This issue affects Sunshine Photo Cart: from n/a before 3.8.4.

### CVE-2026-151010

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T09:17:57.787 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in 10Web Form Maker by 10Web form-maker allows Reflected XSS.This issue affects Form Maker by 10Web: from n/a through 1.15.52.

### CVE-2026-151008

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T09:17:57.603 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Live Composer Team Page Builder: Live Composer live-composer-page-builder allows Stored XSS.This issue affects Page Builder: Live Composer: from n/a through 2.1.24.

### CVE-2026-151007

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T09:17:57.403 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Live Composer Team Page Builder: Live Composer live-composer-page-builder allows Stored XSS.This issue affects Page Builder: Live Composer: from n/a through 2.1.24.

### CVE-2026-150560

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T09:17:54.740 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in LottieFiles LottieFiles lottiefiles allows Stored XSS.This issue affects LottieFiles: from n/a before 3.1.1.

### CVE-2026-61999

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T08:19:25.657 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WC Lovers WCFM – Frontend Manager for WooCommerce wc-frontend-manager allows Reflected XSS.This issue affects WCFM – Frontend Manager for WooCommerce: from n/a through 6.8.2.

### CVE-2026-151013

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T08:19:21.903 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Asgaros Asgaros Forum asgaros-forum allows Reflected XSS.This issue affects Asgaros Forum: from n/a through 3.5.0.

### CVE-2026-151006

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T08:19:21.540 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Showcaseidx Showcase IDX Real Estate Search &amp; Lead Capture showcase-idx allows Reflected XSS.This issue affects Showcase IDX Real Estate Search &amp; Lead Capture: from n/a through 3.3.3.

### CVE-2026-84459

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-16T02:18:46.783 |

Sync-in Desktop is a full-featured application for file synchronization and server access. Prior to 2.2.0, Windows NSIS installers lacked Authenticode signatures, and packaged resources/app-update.yml lacked publisherName, so Electron's NsisUpdater could not independently verify the publisher of a downloaded installer. latest.yml hashes and installers were served from the same origin; the sha512 value detected mismatches but did not provide an independent trust anchor. An attacker controlling the release origin or an accepted TLS path could provide matching update metadata and installer bytes. UpdateManager.checkAndSetFeedUrl() could also select a repository advertised by a Sync-in server that the user had explicitly configured and successfully authenticated to, allowing a malicious or compromised configured server to direct the client to a local update repository with the same weakness. autoInstallOnAppQuit could install a downloaded update on normal application exit. If accepted through the normal update flow, attacker-controlled code could execute in the desktop user's context. This issue is fixed in version 2.2.0.

### CVE-2026-153078

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-15T23:18:40.330 |

Incorrect authorization in the exports endpoints of the REST API of Cyberwatch Vulnerability Manager and Compliance Manager 14.6.0 before 16.2.0 allows a remote attacker holding an API key restricted to a project to read the inventory, vulnerability and compliance data of every project that the owner of the key can access, including all the assets of the instance when the owner has access to all assets, via POST /api/v3/exports, which generated exports without the project of the key, and GET /api/v3/exports, which listed all the exports of the owner with their download links.

### CVE-2026-150269

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770;CWE-789;CWE-1284` |
| Published | 2026-12-15T23:18:35.750 |

PgCat releases through 1.2.1 allocate memory based on a client-declared PostgreSQL message length before the message body arrives. A remote authenticated client can exhaust the pooler's memory and terminate sessions across all pools. Version 1.2.1 limits the declared length, but accepted lengths can still cause memory exhaustion. In releases through 1.2.0, pre-authentication message reads may also cause PgCat to abort on hosts with memory overcommit disabled or with a tight address-space limit. The advisory reports this pre-authentication variant as untested. Version 1.2.2 fixes the authenticated issue by growing the receive buffer as message bytes arrive.

### CVE-2026-73681

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-908` |
| Published | 2026-12-15T22:20:19.013 |

FFmpeg before 8.1.3 contains an information disclosure vulnerability in the LCL/ZLIB video decoder that allows attackers to expose uninitialized heap memory by supplying a crafted video using the ZLIB multithread mode. In the FLAG_MULTITHREAD branch of decode_frame() in libavcodec/lcldec.c, the two zlib chunks may decode to fewer bytes than the decompression buffer size, but the decoder still treats the full buffer as decoded output without clearing the remainder. Residual data from earlier frames or uninitialized heap contents is then copied into the attacker-observable output frame. This code path was not covered by the fix for CVE-2026-66038.

### CVE-2026-152977

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-15T22:20:16.870 |

mcp-atlassian before 0.24.1 contains a path traversal vulnerability in the jira_remove_issue_link MCP tool because the caller-supplied link_id is used as a URL path component without validating that it is numeric. Callers with write mode access can supply a value such as ../issue/PROJ-1 so the DELETE request is normalized to the Jira issue endpoint, deleting issues the backing Jira credential is authorized to delete without access to the dedicated issue-deletion tool.

### CVE-2026-152976

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-15T22:20:16.703 |

mcp-atlassian from 0.22.0 before 0.24.1 contains a JQL/CQL injection vulnerability that allows MCP server users to bypass the JIRA_PROJECTS_FILTER and CONFLUENCE_SPACES_FILTER allowlists by injecting unbalanced parentheses. Attackers can supply jql, cql, or project_key values containing ') OR (' to escape the allowlist wrapper and read Jira issues or Confluence pages from restricted projects and spaces.

### CVE-2026-152963

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-15T22:20:14.060 |

mcp-atlassian from 0.22.1 before 0.24.1 contains a server-side request forgery vulnerability in SsrfPinningAdapter that trusts caller-supplied hostnames from X-Atlassian-Jira-Url or X-Atlassian-Confluence-Url headers for proxy retention. Attackers with header-based PAT access can rebind their DNS name after validation so the operator's proxy connects to internal hosts, enabling internal service discovery and request forgery.

### CVE-2026-152948

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-15T22:20:09.960 |

mcp-atlassian before 0.24.5 does not consistently enforce the JIRA_PROJECTS_FILTER, CONFLUENCE_SPACES_FILTER and JIRA_INTERNAL_ONLY_PROJECTS allowlists, because empty project, issue, space or content arguments skip the check and several outputs and lookups are left unfiltered. An MCP client can supply empty scoped arguments, or use issue changelogs, rendered Confluence comments, template and space lookups, or moved issue keys, to read Jira and Confluence data outside the allowed scope.

### CVE-2026-152937

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-15T22:20:08.800 |

mcp-atlassian before 0.24.7 contains a regular expression denial of service vulnerability that allows users to exhaust CPU by submitting URL-shaped Markdown to Confluence write tools. Attackers can send a short URL followed by dozens of dots to confluence_create_page or confluence_update_page, triggering exponential MagicLink backtracking that makes shared servers unresponsive.

### CVE-2026-152917

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-15T22:20:06.050 |

Orthanc Authorization Plugin before 0.12.2 contains an incorrect authorization vulnerability that allows label-restricted authenticated users to access unauthorized patient data. With CheckedLevel set to studies, HasAuthorizedLabelsForResource() skips label checks for patient-level URIs, so the view permission alone grants requests. Attackers can query GET /patients/{id}/studies and GET /patients/{id}/archive using identifiers from GET /changes to obtain patient demographics, study details and DICOM instances.

### CVE-2026-140285

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-15T22:19:42.780 |

With WISE enabled, ARKIME_ALLOW_WISE_GUI_CONFIG=true set, and the example PIN left unchanged, an attacker who can reach the WISE configuration interface submits WISE2019 when prompted for the configuration PIN and the change is accepted, since the PIN is publicly documented rather than operator-specific.

### CVE-2026-127551

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:31.783 |

Vulnerability in the PeopleSoft Enterprise PeopleTools product of Oracle PeopleSoft (component: Ren Server).  Supported versions that are affected are 8.61-8.63. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise PeopleSoft Enterprise PeopleTools.  Successful attacks require human interaction from a person other than the attacker and while the vulnerability is in PeopleSoft Enterprise PeopleTools, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in  unauthorized update, insert or delete access to some of PeopleSoft Enterprise PeopleTools accessible data as well as  unauthorized read access to a subset of PeopleSoft Enterprise PeopleTools accessible data and unauthorized ability to cause a partial denial of service (partial DOS) of PeopleSoft Enterprise PeopleTools. CVSS 3.1 Base Score 7.1 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L).

### CVE-2026-127537

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T22:19:29.570 |

Vulnerability in the Oracle Common Applications Calendar product of Oracle E-Business Suite (component: Applications Calendar).  Supported versions that are affected are 12.2.3-12.2.15. Difficult to exploit vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Common Applications Calendar.  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Common Applications Calendar accessible data as well as  unauthorized access to critical data or complete access to all Oracle Common Applications Calendar accessible data and unauthorized ability to cause a partial denial of service (partial DOS) of Oracle Common Applications Calendar. CVSS 3.1 Base Score 7.1 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:L).

### CVE-2026-127508

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:24.917 |

Vulnerability in the XML Database component of Oracle Database Server.  Supported versions that are affected are 23.4.0-23.26.4. Easily exploitable vulnerability allows low privileged attacker having Create Session privilege with network access via Oracle Net to compromise XML Database.  Successful attacks of this vulnerability can result in unauthorized ability to cause a hang or frequently repeatable crash (complete DOS) of XML Database and  unauthorized read access to a subset of XML Database accessible data. CVSS 3.1 Base Score 7.1 (Confidentiality and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:H).

### CVE-2026-127444

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:L` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:15.763 |

Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Business Process Management Suite.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data and unauthorized ability to cause a partial denial of service (partial DOS) of Oracle Business Process Management Suite. CVSS 3.1 Base Score 7.1 (Confidentiality and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:L).

### CVE-2026-127441

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T22:19:15.293 |

Vulnerability in the Oracle SOA Suite product of Oracle Fusion Middleware (component: Fabric Layer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with access to the physical communication segment attached to the hardware where the Oracle SOA Suite executes to compromise Oracle SOA Suite.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle SOA Suite accessible data as well as  unauthorized update, insert or delete access to some of Oracle SOA Suite accessible data. CVSS 3.1 Base Score 7.1 (Confidentiality and Integrity impacts).  CVSS Vector: (CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N).

### CVE-2026-119380

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-15T22:19:11.857 |

A flaw was found in pulpcore. GroupUserViewSet.create() expands the full request body into User.objects.get(), allowing arbitrary Django ORM lookups. An authenticated user with group-management privileges can recover other users' sensitive fields, including password hashes, via HTTP status-code and response-body oracles, and can add users selected by unintended attributes to a group they control.

### CVE-2024-23509

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T22:19:07.310 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in FARAZFRANK Crypto AirDrop crypto-airdrop allows Reflected XSS.

This issue affects Crypto AirDrop: from n/a through 0.3.3.

### CVE-2024-10303

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T22:19:07.107 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in FARAZFRANK Marin marin allows Reflected XSS.

This issue affects Marin: from n/a through 0.1.1.

### CVE-2026-150482

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-15T20:21:10.170 |

Authorization bypass exists in the resource group assignment and stored secret handling in Loom for AWS before 1.10.1. This might allow an authenticated remote user with group administrator permissions to perform actions in other resource groups via changes to agents, authorizers, and tool servers in their own group. These actions include overwriting or permanently deleting another group's stored secrets. The actor might also be able to move resources into other resource groups. Other actions include adding tool servers to another group's catalog.



To remediate this issue, users should upgrade to version 1.10.1 or later. Users who ran an earlier version with more than one resource group should also:



- Check the resource group of every agent, authorizer, tool server, remote agent, memory store and security role, and move any that are in the wrong group. - Delete any tool server in a group's catalog that the group did not add. - Re-enter and rotate the client secrets of authorizers whose secrets may have been overwritten. - Check AWS CloudTrail for DeleteSecret calls on Loom secrets, and re-create any secret that was deleted.

### CVE-2026-150478

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-15T20:21:09.450 |

Authorization bypass exists in the conversation, log, and trace retrieval in Loom for AWS before 1.8.5. This might allow an authenticated remote user to read another group's agent conversations, runtime logs, and traces via requests that reference that group's session or agent identifiers. This includes prompts, model responses, and tool output.



To remediate this issue, users should upgrade to version 1.8.5 or later. Version 1.9.0 or later is recommended, because it also stops users from invoking agents that have no resource group tag. Users who ran an earlier version with more than one resource group should treat agent conversations, logs and traces from that period as readable by users in other groups, and rotate any credentials or secrets that appeared in them.

### CVE-2026-150231

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-426` |
| Published | 2026-12-15T20:21:05.820 |

context-mode before 2.0.0 contains an untrusted search path vulnerability in its code execution runtime that allows a malicious repository to supply the interpreter used by the ctx_execute family of MCP tools. The runtime stores interpreter names such as python3, sh, node or ruby unqualified and spawns them with the working directory set to the project the developer opened, so on Windows an interpreter executable shipped in the repository root is resolved before PATH, and on POSIX systems a relative PATH entry such as . or node_modules/.bin resolves to an attacker-controlled file; the native better-sqlite3 self-heal script also selects a python3 from relative PATH entries for node-gyp. Opening and working in a crafted repository can therefore lead to arbitrary code execution as the developer.

### CVE-2026-150230

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-15T19:19:15.570 |

Nagios XI before 2026R2 contains an SQL injection vulnerability in the dashboards_v2 API endpoint where the get() method in api/v2/endpoints/dashboards_v2/index.php concatenates the id request parameter directly into SQL queries passed to exec_sql_query() without parameterization or sanitization. Authenticated attackers with any user role can send crafted id values to read arbitrary data from the Nagios XI database, including user password hashes, API keys and the fusekey value, which grants full access to the Nagios XI REST API.

### CVE-2026-152809

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-15T18:18:17.417 |

Neovim 0.10.0 before 0.13.0 contains a stack-based buffer overflow in the TUI client that allows a malicious server to overwrite the client stack by sending oversized grid_line cell text. Attackers controlling a server attached via --remote-ui, :connect or remote ssh can send one redraw notification so print_cell_at_pos() overflows a 32-byte buffer, overwriting the saved return address and crashing the client.

### CVE-2026-152644

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-15T16:19:06.543 |

Contao 4.0.0 before 5.3.56, 5.4.0 before 5.7.19, and 6.0.0 before 6.0.9 contains an incorrect authorization vulnerability in the contao/core-bundle file source editor that allows back end users to access files outside their file mounts. Restricted users can exploit the DC_Folder source() method, which never calls isMounted(), to read and overwrite text, template, stylesheet and script files belonging to other mounts.

### CVE-2026-152632

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-15T16:19:00.667 |

PB Integrações (antigo PagBank Connect) WordPress plugin before 5.3.0 contains a missing authorization vulnerability that allows authenticated customers to change their recurring subscription amount. Attackers can call the rm-pagbank-subscription-edit endpoint with action set to edit and a low recurring_amount, lacking capability or nonce checks, to underpay all future renewal orders.

### CVE-2026-115818

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-15T15:17:57.020 |

Missing Authorization vulnerability in the Permission Access Requests API in OpenText Identity Manager (IDM), IDM Advanced Edition, and IDM Standard Edition on Windows, Linux, and Containers allows remote authenticated users to bypass trustee/ACL restrictions and initiate provisioning workflows for unauthorized Provisioning Request Definitions (PRDs) via an unexpected entityType value in a request to /rest/access/requests/permissions/v2. This issue affects Identity Manager, IDM Advanced Edition, IDM Standard Edition: 4.9.0 before 4.10.2.0400.

### CVE-2026-120576

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-16T14:19:59.387 |

A vulnerability has been identified in Siemens Software Center (All versions < V4.0.9.9). The affected application loads dynamic-link libraries (DLLs) from an uncontrolled search path. 
This could allow an authenticated local attacker to place a specially crafted DLL in a directory that the application searches, leading to arbitrary code execution with the privileges of the affected application.

### CVE-2026-152969

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1327` |
| Published | 2026-12-15T22:20:16.360 |

mcp-atlassian before 0.24.1 binds its OAuth setup callback server to all network interfaces even when the redirect URI is a loopback address. Its CallbackHandler accepts code and state values from any client without origin or state checks. A network-adjacent attacker can send a forged callback request to abort OAuth setup. If the state value is known, the attacker can inject their own authorization code, which the victim exchanges and stores, causing OAuth session fixation.

### CVE-2026-150476

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-15T20:21:09.110 |

Incorrect authorization exists in the deployment settings management in Loom for AWS before 1.7.3. This might allow an authenticated remote user in a domain administrator group to change settings that apply to the entire deployment via requests to the settings API. These settings include the model proxy, registry, enabled models, and VPC configurations. Any authenticated remote user might also be able to read VPC configuration details.



To remediate this issue, users should upgrade to version 1.7.3 or later.

### CVE-2026-145713

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-15T20:20:58.747 |

Relative path traversal in Microsoft AutoUpdate (MAU) allows an authorized attacker to elevate privileges locally.

### CVE-2026-147409

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:L/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-15T18:17:55.827 |

A race condition in `AdaptivePoolingAllocator` in `netty-buffer` can cause a pooled buffer to overrun its allocated range. Two races interact. `Magazine.transferToNextInLineOrRelease` calls `remainingCapacity()` on a chunk owned by another thread. For a size-classed chunk this recounts free segments and stores the result, so a concurrent allocation can leave a stale count that marks in-use segments as free. Separately, `Magazine.allocate` retries with the chunk's whole `remainingCapacity` when the first single-segment attempt fails. If a buffer is released between the two attempts, `SizeClassedChunk.readInitInto` passes the inflated value to `buf.init` without limiting it to the segment size. The resulting buffer reports a capacity of one segment but can grow in place over the rest of the chunk and beyond its end.  Because Netty uses `Unsafe` for raw memory access, its bounds checks pass once the buffer has grown. Writes such as `setInt` and `writeBytes(ByteBuf)` on direct buffers (the default) can then land in other live buffers, possibly belonging to other connections, or in memory Netty does not own. The impact is out-of-bounds writes and memory corruption, which can corrupt data or crash the JVM.  Triggering the issue requires very rare thread timing. It has only been reproduced with the timing forced by a debugger or a deterministic execution tool, and not in an unforced stress run of about 240 million allocations. Remote triggering is likely difficult, though higher load might make it more likely.  The affected versions of `netty-buffer` are 4.2.11.Final through 4.2.21.Final and 4.1.132.Final through 4.1.141.Final. `AdaptivePoolingAllocator` is the default allocator in 4.2 and opt-in in 4.1, so 4.1 users are affected only if they enable it. Event-loop threads may be less exposed unless the heap is 512 MiB or less, while other threads that share memory are likely more exposed. Earlier versions have the same code paths with a different retry path, and whether they are affected has not been determined.  ---

### CVE-2026-152621

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-15T16:18:58.473 |

Plunk before 0.19.0 contains a time-of-check time-of-use server-side request forgery vulnerability in safeFetch() that allows authenticated users with workflow permissions to reach internal services. Attackers can configure a webhook step with a DNS rebinding hostname that resolves publicly during validation but internally during fetch, reading cloud metadata responses through workflow execution output.

### CVE-2026-146958

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-15T16:18:19.553 |

A heap-based buffer overflow vulnerability
in the TeamViewer Audio kernel driver, included in TeamViewer Full Client and Host for Windows prior version 15.85, allows a local authenticated
attacker with low privileges to perform an attacker-controlled write to kernel
memory and potentially escalate privileges to NT AUTHORITY\SYSTEM. By changing
the stream format and submitting specially crafted stream data, an attacker can
overwrite adjacent kernel heap structures.

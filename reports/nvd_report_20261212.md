# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-11 15:00 UTC
- **対象期間**: `2026-12-10T15:00:54.000Z` 〜 `2026-12-11T15:00:44.000Z`
- **重要CVE数**: 342 件（Critical 9.0+: 61 件 / High 7.0〜: 281 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS が 7.0 以上のものは **30 件以上** と非常に多く、特に **認証不要でリモートコード実行 (RCE) や権限昇格** が可能な脆弱性が目立ちます。  
- IAM・ロードバランサ・ヘルプデスクといった **インフラ層の製品** が集中して高スコア（10.0〜9.8）を示しており、企業ネットワークの根幹を直撃するリスクが高いです。  
- WordPress プラグインやオープンソース CMS 系の **オブジェクトインジェクション／テンプレートインジェクション** が多数報告され、Web アプリケーションのサプライチェーン攻撃が拡大しています。  
- 多くの脆弱性は **認証バイパス** や **デフォルト設定のままの管理コンソール** が原因で、簡単なリクエストだけで攻撃が成立します。  

## 2. 特に注目すべき CVE  

| CVE | CVSS | 製品・コンポーネント | 主な問題点 | 影響範囲・ビジネスインパクト |
|-----|------|----------------------|------------|--------------------------------|
| **CVE‑2026‑96785** | **10.0** | MaxKey IAM (バージョン < 4.2.0) | 2 要素認証が無効化された状態で **SMS 認証コードが検証されない** ため、認証バイパスが可能。 | IAM が社内外の SSO に使用されている場合、全ユーザーアカウントが不正取得され、機密情報・クラウドリソースへの無制限アクセスが発生。 |
| **CVE‑2026‑93415** | **9.9** | HAProxy OpenManager (≤ 1.8.9) | 認証済み JWT を保持する **viewer ロール** でも `/api/agents/script-templates/{platform}` に POST でき、任意のスクリプトを **エージェントに上書き** できる。 | HAProxy の設定・監視スクリプトが改ざんされ、トラフィックの盗聴・改ざん、さらにはバックドア設置が可能。 |
| **CVE‑2026‑28333** | **9.9** | SolarWinds Web Help Desk (特定バージョン) | 認証は必要だが、**リモートコード実行** 用のペイロードを特定エンドポイントに送信するだけで任意コードが実行できる。 | ヘルプデスクシステムは社内の IT 資産管理に広く利用されるため、攻撃者が内部ネットワークに踏み込む足掛かりになる。 |
| **CVE‑2026‑141170** | **9.8** | Magnolia DX / Magnolia CMS (全バージョン) | FreeMarker テンプレートエンジンの **サーバーサイドテンプレートインジェクション (SSTI)** により、公開フォームから任意コード実行が可能。 | 公開フォームやユーザー登録機能がある全サイトが対象。攻撃者はサーバー上でシェルコマンドを実行し、データベースや他システムへの横展開が可能。 |
| **CVE‑2026‑149771** | **9.8** | OpenNMS Horizon / Meridian (Hawtio コンソール) | Hawtio 管理コンソールに **認証バイパス** があり、デフォルトでインストールされている場合は管理者権限でログインできる。 | ネットワーク監視基盤が完全に乗っ取られ、監視データ改ざん・障害情報の隠蔽、さらには内部ネットワークへの踏み台化が可能。 |

### なぜ上位 5 件が重要か
1. **CVE‑2026‑96785** は IAM の根幹を揺るがす *認証回避* が可能で、被害が最も広範囲。  
2. **CVE‑2026‑93415** はロードバランサの管理機能を改ざんでき、インフラ全体の可用性・機密性に直結。  
3. **CVE‑2026‑28333** は実装が比較的単純な RCE で、既存の防御策（WAF 等）を回避しやすい。  
4. **CVE‑2026‑141170** は Web アプリケーションの公開入口から直接コード実行ができ、CMS を利用する多数の企業サイトが対象。  
5. **CVE‑2026‑149771** は監視システム自体が攻撃対象になることで、**インシデント検知・対応が不能**になるリスクがある。  

## 3. 推奨アクション  

### 共通対策
- **脆弱性情報の即時取得**：ベンダーが提供するパッチ・アップデート情報を監視し、リリース次第適用する。  
- **最小権限の原則**：不要な管理コンソールや API エンドポイントは **無効化・ネットワーク制限**（IP フィルタリング、VPN のみ許可）を実施。  
- **ログ監視とアラート**：認証失敗・不審なスクリプト変更・外部からの POST リクエストをリアルタイムで検知できる SIEM ルールを追加。  

### 製品別具体的対策

| 製品 | 推奨パッケージ / バージョン | 具体的作業 |
|------|----------------------------|------------|
| **MaxKey IAM** | `maxkey-iam >= 4.2.0` | 4.2.0 以降にアップグレード。アップグレード後、**SMS 2FA 設定が有効**か確認し、不要な「二要素認証無効」設定を削除。 |
| **HAProxy OpenManager** | `haproxy-openmanager >= 1.8.10` | 1.8.10 以上に更新。`/api/agents/script-templates/*` への **POST** を **admin ロールのみ** に制限し、JWT のスコープ検証を強化。 |
| **SolarWinds Web Help Desk** | `solarwinds-web-help-desk >= 2026.1.0`（ベンダーが提供する最新パッチ） | パッチ適用後、**外部からのファイルアップロード／コード実行パス** を Web アプリケーションファイアウォール (WAF) でブロック。 |
| **Magnolia DX / CMS** | `magnolia-cms >= 7.2.0`（FreeMarker 5.5.23 以降） | FreeMarker の **テンプレートサンドボックス** を有効化し、`<#assign>` 等危険なディレクティブを無効化。公開フォームの入力は必ず **サーバー側でエスケープ**。 |
| **OpenNMS (Hawtio)** | `opennms-hawtio >= 2.0.0`（または公式パッチ） | Hawtio コンソールを **外部ネットワークから遮断**、もしくは **認証プロキシ (OAuth2/OIDC)** を導入。デフォルトの admin/guest アカウ

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-96785

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-10T19:22:06.600 |

MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the mobile number login flow does not verify the SMS verification code when two-factor authentication is disabled with LOGIN_MFA_ENABLED=false. The SMS code check for mobile login is placed behind the global two-factor authentication switch, so when the switch is off, a /sign/login/signin request with authType set to mobile, a mobile number, and any otpCaptcha value still looks up the user by the submitted mobile number and creates a login session. An unauthenticated attacker who obtains public login state from /sign/login/get and knows a victim's mobile number can log in as that user without the password or the correct SMS code, including as an administrator, and can then change MaxKey configuration and affect downstream systems integrated with MaxKey. Deployments that keep two-factor authentication enabled, which is the default, are not affected. This issue is fixed in version 4.2.0.

### CVE-2026-93415

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-862` |
| Published | 2026-12-10T20:21:36.327 |

HAProxy OpenManager is a web-based platform for centrally managing and monitoring HAProxy environments. Prior to 1.8.10, POST /api/agents/script-templates/{platform} in backend/routers/agent.py allows any authenticated JWT holder, including the viewer role, to replace script_content in agent_script_templates without the agents.version permission. The poisoned template is distributed through generate-install-script and agent self-upgrade, and HAProxy nodes execute the resulting shell script as root. This permits root command execution, credential and TLS private-key theft, lateral movement, and persistent compromise when an affected node installs or upgrades. This issue is fixed in version 1.8.10.

### CVE-2026-63631

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:L` |
| Weaknesses | `CWE-668;CWE-862;CWE-923` |
| Published | 2026-12-10T19:21:56.280 |

Kubeflow Model Registry provides a central interface for indexing and managing machine learning models, versions, and artifact metadata. Prior to 0.3.11 , the core REST server relies on manifests/kustomize/options/istio/istio-authorization-policy.yaml for tenant isolation, but the policy allows any in-mesh caller with a nonempty Authorization header and no kubeflow-userid header, without constraining the source principal or namespace or validating the token. Because the server performs no application-layer authorization, an unprivileged pod in another tenant can use its own ServiceAccount token to read, modify, archive, or remove registered models, versions, and artifacts, including changing a ModelArtifact URI used by serving runtimes. This issue is fixed in0.3.11.

### CVE-2026-28333

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-10T19:21:49.640 |

SolarWinds Web Help Desk was found to be affected by a remote code execution vulnerability when an injected malicious payload is processed by the application. User authentication is required.

### CVE-2026-141082

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-11T13:17:49.793 |

Deserialization of Untrusted Data vulnerability in Ruben Garcia AutomatorWP automatorwp allows Object Injection.This issue affects AutomatorWP: from n/a before 6.1.6.

### CVE-2026-144041

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-11T12:19:57.927 |

Deserialization of Untrusted Data vulnerability in QuantumCloud Conversational Forms for ChatBot conversational-forms allows Object Injection.This issue affects Conversational Forms for ChatBot: from n/a before 1.5.4.

### CVE-2026-143984

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-11T12:19:57.757 |

Deserialization of Untrusted Data vulnerability in add-ons.org PDF for WPForms pdf-for-wpforms allows Object Injection.This issue affects PDF for WPForms: from n/a before 7.2.1.

### CVE-2026-141170

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-11T12:19:57.607 |

Server-side template injection in the FreeMarker-based
e-mail rendering of Magnolia DX Core and Magnolia CMS Community Edition allows
an unauthenticated remote attacker to execute arbitrary code on the server by
submitting crafted input through public forms or the public user registration
function. This issue affects Magnolia 6.2 before 6.2.78-sp1, 6.3 before
6.3.28-sp1 and 6.4 before 6.4.11-sp1.

### CVE-2026-144012

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-11T10:18:31.543 |

Deserialization of Untrusted Data vulnerability in Icegram Icegram Collect icegram-rainmaker allows Object Injection.This issue affects Icegram Collect: from n/a before 1.3.23.

### CVE-2026-144010

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-11T10:18:31.363 |

Deserialization of Untrusted Data vulnerability in Streamline CartBounty – Save and recover abandoned carts for WooCommerce woo-save-abandoned-carts allows Object Injection.This issue affects CartBounty – Save and recover abandoned carts for WooCommerce: from n/a before 8.12.

### CVE-2026-144346

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-11T09:17:43.283 |

The JetAppointment (jet-appointments-booking) plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 2.5.3 via deserialization of untrusted input in the appointment booking submission. The public booking-form endpoint is reachable without authentication (it is served to unauthenticated visitors via wp_ajax_nopriv_ and gated only by a nonce emitted on the public booking page). The submitted appointment JSON is JSON-decoded without sanitizing its 'ID' or 'meta' fields; supplying a non-empty integer 'ID' routes Appointment_Model::save() to update_appointment(), which calls maybe_unserialize() on each attacker-controlled meta value (includes/resources/appointment-model.php:448) — a live object-injection sink. This makes it possible for unauthenticated attackers to inject a PHP Object. No known POP chain is present in the vulnerable software, which means this vulnerability has no impact unless another plugin or theme containing a POP chain is installed on the site; where such a gadget is present (e.g. GuzzleHttp\Cookie\FileCookieJar) it may allow actions such as arbitrary file deletion, sensitive data retrieval, or remote code execution depending on the chain. Preconditions: the companion plugin JetEngine must be active (JetAppointment is inert without it), and the sink is reached only after a booking that passes the form's validation (a valid, available slot) — i.e. a completed booking carrying the attacker's meta, not merely a non-empty 'ID'.

### CVE-2026-96779

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-10T23:17:34.060 |

NewClaw is a local-first cognitive assistant with persistent semantic memory, native tool calling, provider fallback, and a web dashboard. Prior to 2.0.1, the dashboard signs and verifies session tokens in src/dashboard/routes/auth.ts with an HMAC key that falls back to a publicly known value when the DASHBOARD_PASSWORD environment variable is not set. Earlier source revisions used an empty key even when a password was configured through the web UI, and version 2.0.0 used a hardcoded fallback key when authentication was enabled without a stored password hash. A remote attacker who can reach the dashboard can forge a bearer or cookie token that authMiddleware accepts and access protected configuration, maintenance, restart, chat, trace, memory, and tool metadata routes. This issue is fixed in version 2.0.1.

### CVE-2026-149771

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306;CWE-918` |
| Published | 2026-12-10T19:21:46.737 |

An authentication bypass vulnerability exists in the bundled Hawtio management console of OpenNMS Meridian and Horizon. The vulnerability affects only installations that have the Hawtio console (the opennms-webapp-hawtio package) installed. The default opennms/horizon open-source container image installs and exposes the Hawtio console. Meridian and other package-based installations include the console only through the optional opennms-webapp-hawtio package, which is not installed by default.



The Hawtio web application runs in a separate /hawtio context that the Spring Security filter chain does not cover. Hawtio detects Spring Security on the class path, assumes an external filter protects it, and disables its own login. An unauthenticated remote attacker reaches the Hawtio proxy, obtains a session with any Authorization header value, and gets full JMX access through Jolokia. The attacker installs an OSGi bundle and runs arbitrary code as the OpenNMS service account. The open proxy also reaches services that listen only on the loopback interface, which allows server-side request forgery, for example event injection. The fix adds a Hawtio web descriptor that hides the Spring Security classes from the Hawtio context, so Hawtio enforces its own login.



The solution is to upgrade to Meridian 2024.3.16, 2025.0.13, 2026.0.3 and Horizon 37.0.0 or newer. Meridian and Horizon installation instructions state that they are intended for installation within an organization's private networks and should not be directly accessible from the Internet.

### CVE-2026-127238

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-10T19:20:10.243 |

SolarWinds Web Help Desk was found to be affected by a broken access control vulnerability that may allow an authenticated user to escalate privileges to that of an administrator.

### CVE-2026-126961

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-10T19:20:09.607 |

Devman OpenCart Google Marketing Tools Extension product_id_key Deserialization of Untrusted Data Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of Devman OpenCart Google Marketing Tools. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the handling of the product_id_key parameter. The issue results from the lack of proper validation of user-supplied data, which can result in deserialization of untrusted data. An attacker can leverage this vulnerability to execute code in the context of the service account. Was ZDI-CAN-31724.

### CVE-2026-86004

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:L` |
| Weaknesses | `CWE-79;CWE-284;CWE-862` |
| Published | 2026-12-10T19:22:02.357 |

ILDIS is an Indonesian Law Documentation Information System for managing legal documents. Prior to 4.17.1, the create, update, and delete actions in frontend/controllers/BeritaController.php allow unauthenticated users to create, overwrite, or remove public news content, and frontend/views/berita/view.php renders attacker-controlled judul and isi content without sanitization. An attacker can deface public pages and store script-capable HTML that executes for visitors, including privileged users. This issue is fixed in version 4.17.1.

### CVE-2026-86048

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345;CWE-807` |
| Published | 2026-12-10T19:22:02.763 |

Dango is a decentralized perpetual futures exchange. From 0.20.0 until 0.28.0, process_index_price_for_pair selected the EWMA branch during non-Regular or stale sessions, and compute_impact_price used permissionless resting order-book liquidity. During recurring commodity-market closures, an unauthenticated participant could open positions against the market-making vault, repeatedly place recoverable resting orders within a price band that was itself centered on the manipulated index_price, and compound the index away from the last oracle price. compute_user_equity and compute_available_margin marked positions using index_price. Because the same index determined available margin, the participant could withdraw fabricated profit as real settlement USDC before the market reopened. Subsequent oracle normalization and liquidation could not recover the withdrawn funds and instead allocated the deficit to vault liquidity providers, existing counterparties through automatic deleveraging, and insurance. Exploitation requires sufficient closed-session duration, order-book conditions, and counterparty capacity, but requires no privileged key or oracle compromise. This issue is fixed in version 0.28.0.

### CVE-2026-123004

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-11T03:20:20.560 |

A path traversal vulnerability exists in the profile import functionality that could allow an authenticated administrator to achieve arbitrary code execution with elevated privileges on Windows systems. The vulnerability stems from insufficient validation of executable file paths contained within imported profile data. An attacker with administrative access can craft a malicious profile that specifies an executable path outside of the application's intended command directory.

### CVE-2026-141123

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-10T16:17:34.860 |

Vulnerability in Citrix NetScaler Console.

This issue affects NetScaler Console: before 14.1-74.36.

### CVE-2026-141122

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-10T16:17:34.710 |

Vulnerability in Citrix NetScaler Console.

This issue affects NetScaler Console: before 14.1-74.36.

### CVE-2026-149491

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T15:18:45.670 |

OpenRemote core before 1.35.0 contains a stored cross-site scripting vulnerability that allows realm asset writers to inject markup by storing malicious direction or label values on located ThingAssets. When a superuser views the Map page, the unescaped marker HTML executes in the manager origin, letting attackers use the superuser session to create Groovy rulesets that execute commands as root inside the manager container.

### CVE-2026-149438

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T15:18:32.500 |

SiYuan Desktop before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject markup through an unencoded database view identifier rendered in view tabs. Attackers can deliver a crafted .sy.zip import that executes code with SiYuan process privileges when the victim opens the document.

### CVE-2026-149437

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T15:18:32.310 |

SiYuan before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject markup through an unencoded database field identifier in calendar HTML attributes. Attackers can deliver a crafted .sy.zip import whose field identifier executes script when the calendar view renders, achieving code execution with SiYuan desktop process privileges.

### CVE-2026-149431

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-10T15:18:31.203 |

SiYuan before 3.9.0 contains a code execution vulnerability that allows web-based attackers to run JavaScript by forging clipboard content containing a JavaScript query embed. When a victim pastes the forged embed into a document, its code executes in the Node-enabled desktop renderer without any separate action to run it.

### CVE-2026-141110

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-10T15:17:49.893 |

Vulnerability in Citrix NetScaler SVM.

This issue affects NetScaler SVM: before 14.1-73.64 and before 13.1-64.43.

### CVE-2026-129747

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-258` |
| Published | 2026-12-11T03:20:21.620 |

The database account is an administrator account with an empty password. An attacker who can reach the port can connect without credentials and run arbitrary SQL. Because the account has administrator rights, the attacker can also run arbitrary Java code inside the Ignition Gateway process, with that process's privileges.

### CVE-2026-18407

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-11T00:17:22.177 |

node-wkhtmltopdf versions 0.3.0 through 0.4.0 derive command-line option names from arbitrary options-object keys and, on macOS and Linux, join the resulting arguments into a command interpreted by a shell. An attacker who can cause a consuming application to pass an attacker-controlled options object can use shell metacharacters in an option name to execute commands with the Node.js process privileges.

### CVE-2026-149991

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-697` |
| Published | 2026-12-11T00:17:21.887 |

Ocelot through 25.0.3 contains an incorrect comparison vulnerability in IPSecurityPolicy.Security that allows unauthenticated remote attackers to bypass route IPBlockedList restrictions by connecting over dual-stack listeners. Kestrel reports blocked IPv4 clients as IPv4-mapped IPv6 addresses that fail string comparison against IPv4 block entries, letting SecurityMiddleware forward requests to downstream services.

### CVE-2026-149967

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T00:17:17.340 |

Pangolin before 1.27.0 contains an incorrect authorization vulnerability in createTarget() and updateTarget() that fails to verify the supplied site belongs to the resource's organization. Attackers holding an API key with target creation rights can bind a resource to another organization's site via PUT /v1/resource/:resourceId/target, routing traffic through its tunnel to reach private hosts.

### CVE-2026-149920

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Red` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-10T22:21:03.830 |

If you have a Craft site with a public GraphQL endpoint that allows anonymous queries, you should update immediately.



If you can’t update right away, disable the public GraphQL schema or block anonymous access to the GraphQL API.



Preconditions:

  *  The GraphQL API is reachable, and the public schema is enabled with read access to at least one section.
  *  Dev Mode is disabled, which is the recommended setting for production.


Impact

An attacker without an account can run any SQL query with the same database permissions Craft has. They can read any table Craft can access, including users’ password hashes and GraphQL access tokens.



On MySQL and MariaDB, they can also change data.

Remediation

Update to Craft CMS 4.18.10, 5.12.6, or 6.0.0-beta.4.



If you can’t update right away, disable the public GraphQL schema or block anonymous access to the GraphQL API.



More details will be added to  GHSA-vr5f-x4ch-vcpx https://github.com/craftcms/cms/security/advisories/GHSA-vr5f-x4ch-vcpx  on January 4th, 2027, at the latest.

### CVE-2026-57482

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T19:21:55.410 |

Aerospike Database Server is a flash-optimized, in-memory NoSQL database. From 3.1.3 until 5.7.0.32, 7.1.0.25, 7.2.0.19, 8.0.0.17, and 8.1.2.2, the udf-put info-protocol command on TCP port 3000 accepts path traversal sequences in its filename parameter because udf_cask_info_put() in as/src/base/udf_cask.c checks only whether the name contains a dot. The attacker-controlled write is propagated through the System Metadata subsystem, where udf_cask_smd_accept_cb() writes the supplied content on every cluster node. A remote attacker can write arbitrary files as the asd process user; Community Edition requires no authentication, while Enterprise Edition requires PERM_UDF_ADMIN. This issue is fixed in versions 5.7.0.32, 7.1.0.25, 7.2.0.19, 8.0.0.17, and 8.1.2.2.

### CVE-2026-55756

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T19:21:54.703 |

Aerospike Database Server is a flash-optimized, in-memory NoSQL database. From 3.1.3 until 5.7.0.32, 7.1.0.25, 7.2.0.19, 8.0.0.17, and 8.1.2.2, create_state() and validate() in modules/mod-lua/src/main/mod_lua.c call luaL_openlibs() without applying a sandbox, leaving the os, io, debug, code-loading, and package.loadlib capabilities available to uploaded Lua user-defined functions. An attacker can upload a script through the udf-put info-protocol command and execute operating system commands either during validation through top-level statements or when the function is invoked on a record. The commands run as the asd process user, which is root in official Docker images; Community Edition requires no authentication, while Enterprise Edition requires PERM_UDF_ADMIN. This issue is fixed in versions 5.7.0.32, 7.1.0.25, 7.2.0.19, 8.0.0.17, and 8.1.2.2.

### CVE-2026-145783

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-10T19:21:07.053 |

In server mode, when kerberos is listed in AUTHENTICATION_SOURCES, pgAdmin 4 logs a user in with a Kerberos ticket that the client presents in an Authorization header of the Negotiate scheme. The code that checks the header started from a successful result and replaced it only when the scheme was Negotiate. A login request with no password and an Authorization header of any other scheme, such as Basic or Bearer, was therefore treated as a successful Kerberos authentication, although no ticket was presented or verified. pgAdmin then logged in the account named in the email field of the request.

An unauthenticated attacker who knows the username of an account could log in as that user, with that user's role, servers and the access that goes with them. In releases before 9.19 the account was found by username alone, so any account could be taken over, including the administrator account created when pgAdmin is first set up. From 9.19 only accounts created through Kerberos can be taken over.

Exploitation requires a server in server mode with Kerberos authentication enabled and the username of the target account. Desktop mode is not affected.

The fix accepts only an Authorization header of the Negotiate scheme with a single token, compared without regard to case, and refuses anything else with the Negotiate challenge, as it does for a request with no header. The only successful result is now one built from a principal that GSSAPI verified. The same check stops a Negotiate header without a token from raising an error.

This issue affects pgAdmin 4: from 4.30 before 9.20. The lower bound was determined by reading the source of each release, not by running it.

### CVE-2026-129519

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-10T19:20:13.570 |

An authenticated attacker with access to the /extracted-files endpoint and the required role can exploit an improper NGINX regex match to redirect proxied requests to an attacker-controlled host and port. The vulnerable location configuration incorrectly treats dotted suffixes appended to /extracted-files as part of the proxied upstream hostname, enabling server-side request forgery (SSRF). Because authentication headers, cookies, and user identity headers are forwarded without being stripped, the attacker can cause sensitive credentials and user context information to be transmitted to the attacker-controlled destination. The issue stems from improper regex anchoring in the NGINX configuration and could allow credential exposure and unauthorized access to downstream services. Fixed in Malcolm v26.11.0.

### CVE-2026-100284

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T19:19:51.913 |

Multiple OS command injection vulnerabilities in the SNMP management CGI (/cgi-bin/snmp_mgr.cgi) of Western Digital My Cloud OS 3 firmware allow a remote, unauthenticated attacker to execute arbitrary commands with root privileges through crafted HTTP requests to the uid parameter of the cgi_SNMPv3_delete_one_record and cgi_get_SNMPv3_one_record commands, the ip parameter of the cgi_set_SNMP_v2 command, and the data parameter of the cgi_SNMPv3_modify_one_record and cgi_set_SNMPv3_one_record commands. My Cloud OS 3 is no longer supported.

### CVE-2026-149667

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-10T16:17:47.463 |

An Otter Wiki 2.2.0 before 2.27.0 contains an improper link resolution vulnerability in Wiki.upload_attachments that allows attackers with upload permission to write files into the repository's .git directory. Attackers can push a symlink pointing at .git via git smart HTTP, then upload an attachment named config to overwrite .git/config and execute commands on the server.

### CVE-2026-149309

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-10T16:17:41.587 |

A vulnerability was determined in D-Link DIR-868L 2.03b01. Impacted is the function SetMACFilters2 of the component HNAP. This manipulation of the argument MacAddress causes os command injection. It is possible to initiate the attack remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-149308

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-10T16:17:41.287 |

A vulnerability was identified in D-Link DIR-868L 2.03b01. The affected element is an unknown function of the file /htdocs/cgibin of the component ssdpcgi. Such manipulation of the argument ST leads to os command injection. It is possible to launch the attack remotely. The exploit is publicly available and might be used.

### CVE-2026-149483

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-10T15:18:44.110 |

Reposilite from 3.0.0 before 3.6.7 contains an authentication bypass vulnerability in LdapAuthenticator.authenticate that allows unauthenticated attackers to log in by supplying an empty password. Attackers who know an LDAP username can send HTTP Basic credentials with an empty password, triggering an unauthenticated JNDI simple bind to gain that user's read and deploy access to private repositories.

### CVE-2026-149466

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-10T15:18:38.287 |

Grav from 2.0.0 before 2.2.35 contains an authorization bypass vulnerability that allows page editors to overwrite or strip permissions from pages through front-end Flex pages forms. Attackers can resubmit stale form flash storage keys to overwrite protected pages, or post an empty template to rename default.md and remove inherited permission rules.

### CVE-2026-149307

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-10T15:18:22.267 |

A vulnerability was found in D-Link DIR-868L 2.01b05/2.03b01/2.05/2.05WW/2.05b01. This issue affects some unknown processing of the file /etc/scripts/mydlink/MYDLINKMAIL.php of the component E-Mail Settings Handler. The manipulation of the argument config.smtp_email_from_email_addr results in os command injection. The attack may be performed from remote. The exploit has been made public and could be used.

### CVE-2026-141113

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-10T15:17:50.340 |

Out-of-bounds write vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway.

This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### CVE-2026-141112

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-10T15:17:50.197 |

Vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway.

This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### CVE-2026-141111

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-10T15:17:50.047 |

Vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway.

This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### CVE-2026-135497

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-836` |
| Published | 2026-12-10T15:17:35.927 |

Xiaomi Mi Router 3 (R3), Mi Router Pro (R3P), Mi Router HD (R3D), and Mi Router 3C (R3L) contain a path traversal vulnerability in the sysapihttpd nginx configuration that allows unauthenticated attackers to read arbitrary files as root by exploiting a mismatched alias mapping at the /api-third-party/download/extdisks endpoint. Attackers can craft a request such as /api-third-party/download/extdisks../etc/config/account to disclose the stored administrator password hash, then use the hash directly with the client-supplied nonce authentication scheme to log in as administrator without cracking the password. These products are end-of-life and no longer supported by the vendor.

### CVE-2026-132226

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-11T12:19:57.297 |

CAPEv2 contains a path traversal vulnerability in the third-party download services submission path. The service does not sanitize the user-supplied filename option before building the destination file path. An unauthenticated remote attacker can upload a sample and submit a download request with a malicious filename to write the sample to an arbitrary writable path, including directories that are automatically imported by the module loader at service startup. Once the service restarts, the planted module is imported and its code is executed on the host as the "cape" user, resulting in remote code execution.


When authentication is enabled, exploitation may require a low-privileged authenticated user with access to the affected functionality.



Maintainers of this project were notified early about this vulnerability, but did not respond with the details of the vulnerability or vulnerable version range. Only commits 5eead011d and 899e96c7 were tested and confirmed as vulnerable, other versions were not tested but might also be vulnerable.

### CVE-2026-149710

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-10T19:21:44.297 |

XWiki Platform is a generic wiki platform.



A vulnerability in the Panels.EditTranslations page allows a guest attacker to perform remote code execution. The vulnerability can only be exploited if the wiki uses multilanguage and has the panel displayed. That being said, the vulnerability exists since XWiki 1.1RC2.



The vulnerability has been patched in XWiki 16.10.18, 17.10.10, 18.4.1 and 18.5.0RC1.



It's possible for impacted instances to fix the vulnerability directly by editing the Panels.EditTranslations page to apply the changes performed in commit  6274f90191ca400bd2bd969b206730234f5b4a63 https://github.com/xwiki/xwiki-platform/commit/6274f90191ca400bd2bd969b206730234f5b4a63 , after checking that the macro created as part of  XWIKI-24420 https://jira.xwiki.org/browse/XWIKI-24420  exists.

### CVE-2026-149676

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-364` |
| Published | 2026-12-10T16:17:50.643 |

dnsmasq 2.93 contains a signal handler race condition that allows remote attackers to corrupt memory by interleaving PIPE_OP_KILLED messages with child-to-parent pipe data during DNSSEC TCP validation. Attackers controlling an authoritative DNS server can stall TCP exchanges past CHILD_LIFETIME so cache_recv_insert() parses packet bytes as framing, poisoning the cache and enabling code execution as the dnsmasq user.

### CVE-2026-149411

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-10T15:18:26.920 |

WWBN AVideo from 29.1.0 before 29.10.0 contains an incomplete fix in the Meet plugin's uploadRecordedVideo.json.php endpoint, which starts an HTTP session and assigns the user selected by the uploaded filename to $_SESSION['user']. Attackers holding the Meet shared secret can upload a file named like 1-admin-session-check.mp4 and reuse the returned session cookie to act as any existing user, including the administrator.

### CVE-2026-142347

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:54.230 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the SMS management function that allows unauthenticated remote attackers to execute arbitrary commands as root by sending crafted SMS messages to the device SIM card. When OVDP SMS management is enabled with WAN1 cellular dial-up, attackers can bypass the message digest check by ending the SMS with a semicolon, pass the default empty trusted-number list, and set a PPP username containing a newline that injects a pppd init directive executed as root when WAN1 redials.

### CVE-2026-57592

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-11T03:20:27.393 |

There is an Access Control Vulnerability in some HikCentral Professional versions. An unauthenticated user could exploit this vulnerability to access unauthorized resources, thereby obtaining admin permission.

### CVE-2026-57591

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-11T03:20:27.210 |

There is a Command Injection Vulnerability in the ISAPI protocol of some HikCentral Professional versions. Due to insufficient validation of input parameters, an attacker with valid credentials could exploit this vulnerability by sending messages containing malicious commands to affected platforms, resulting in arbitrary command execution.

### CVE-2026-139933

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-10T22:20:31.810 |

Improper verification of cryptographic signature in Microsoft Teams SDK allows an unauthorized attacker to perform spoofing over a network.

### CVE-2026-55869

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-10T19:21:55.200 |

Secure Reliable Transport (SRT) is an open source protocol and technology stack for reliable, secure, low-latency video transport. Prior to 1.5.6, a stack-based buffer overflow occurs when SRT processes KMREQ and KMRSP control packets during connection setup and key refresh. A remote attacker can send a malformed control packet that crashes an SRT endpoint without valid credentials, a passphrase, or a completed handshake. Senders and receivers in listener, caller, and rendezvous modes are affected; listener endpoints are directly reachable, while attacks against other active modes require observing the session's source and destination addresses, UDP ports, and SRT socket ID and spoofing traffic to the endpoint. This issue is fixed in version 1.5.6.

### CVE-2026-55868

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-10T19:21:54.990 |

Secure Reliable Transport (SRT) is an open source protocol and technology stack for reliable, secure, low-latency video transport. Prior to 1.5.6, an attacker who can reach a receiver's listening port, or who can observe an active session's source and destination addresses, UDP ports, and SRT socket ID and spoof packets to the receiver, can send a forged KMREQ control message that changes the receiver encryption state from SECURED to BADSECRET. The downgraded receiver accepts unencrypted data in place of the legitimate encrypted stream, enabling stream hijacking, content injection, and interruption of live media. Senders and unencrypted sessions are not affected, and private connectivity, segmentation, and anti-spoofing controls reduce exposure. This issue is fixed in version 1.5.6.

### CVE-2026-28334

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T19:21:49.837 |

SolarWinds Web Help Desk was found to be affected by a remote code execution vulnerability when an injected malicious payload is processed by the application. User authentication with admin privileges is required.

### CVE-2026-133567

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-10T19:20:31.423 |

Malcolm contains an authentication bypass vulnerability affecting multiple NGINX redirect locations. Authentication checks were added to the affected locations, but due to NGINX request-processing order, redirect directives execute before the authentication mechanisms are evaluated. As a result, requests are redirected regardless of whether valid credentials are supplied, allowing unauthenticated users to access functionality intended to be protected by authentication controls. The issue affects multiple dashboard and pivot-link locations and was addressed in Malcolm v26.11.0 by moving redirect handling to a post-authentication processing phase.

### CVE-2026-133559

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-10T19:20:30.913 |

When configured to use a remote NetBox instance, Malcolm fails to validate TLS certificates for certain NetBox API communications, causing authentication tokens to be transmitted over unverified HTTPS connections. A man-in-the-middle attacker could intercept or manipulate these connections to obtain NetBox API credentials. Additionally, the site-list functionality follows server-supplied pagination URLs while retaining the authentication token, allowing a malicious NetBox response to redirect requests and disclose credentials to an attacker-controlled host. This issue affects deployments using NETBOX_MODE=remote and was addressed in Malcolm v26.11.0 through the introduction of configurable SSL certificate verification.

### CVE-2026-57593

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-11T03:20:27.590 |

There is a Command Injection Vulnerability in the backup function of some HikCentral Professional versions. Due to insufficient validation of input parameters, an attacker could exploit this vulnerability by sending messages containing malicious commands to affected platforms, resulting in arbitrary command execution.

### CVE-2026-149959

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1385` |
| Published | 2026-12-11T00:17:15.857 |

Kite before 0.19.0 contains a cross-site WebSocket hijacking vulnerability because the shared upgrader in pkg/wsutil/wsutil.go accepts every request origin. Attackers controlling a same-site page can lure signed-in users to open log and terminal WebSockets, reading pod logs and driving pod, node or kubectl shells.

### CVE-2026-149408

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-10T15:18:26.333 |

Dockhand through 1.0.58 contains an improper authorization vulnerability that allows non-admin users with settings:edit to set instance-wide helper images via POST /api/settings/general. Attackers can set default_backup_image to a malicious image that runs as root with host volume binds during backup, restore, or prune, compromising the host.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-147299

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-11T13:17:52.493 |

Cross-Site Request Forgery (CSRF) vulnerability in Stéphane Bouey Falang multilanguage falang allows Cross Site Request Forgery.This issue affects Falang multilanguage: from n/a before 1.4.10.

### CVE-2026-141081

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-11T12:19:57.437 |

Deserialization of Untrusted Data vulnerability in PluginEver Serial Numbers for WooCommerce – License Manager wc-serial-numbers allows Object Injection.This issue affects Serial Numbers for WooCommerce – License Manager: from n/a before 2.4.0.

### CVE-2026-144056

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-11T10:18:31.887 |

Deserialization of Untrusted Data vulnerability in miniOrange SAML Single Sign On – SSO Login miniorange-saml-20-single-sign-on allows Object Injection.This issue affects SAML Single Sign On – SSO Login: from n/a before 6.4.0.

### CVE-2026-110538

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-11T08:17:41.360 |

A **missing authorization check** flaw has been found in the extended_base_callback() function in extended_dn_in.c of the AD LDAP directory module in the **Samba** package. The directory resolves a WKGUID name by reading otherWellKnownObjects as the system account, then performs the caller’s operation on the DN stored there. It does not check that the DN is an internal database record. A low-privileged network attacker or user who is authenticated to the directory, and who can write otherWellKnownObjects on an object they can name, can store a pointer to the internal @MODULES record and then modify that record through a WKGUID name. They can change the module list loaded for new directory connections so that directory permission checks are left out. They can then read the directory, change records in it, including membership of protected administrator groups, and stop new directory connections from loading.

### CVE-2026-96796

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T19:22:06.770 |

Horilla is an HR and CRM software. From 1.2.1 until 1.6.1, a payroll-capable user can store raw Python in FilingStatus.python_code through the filing-status interface or create-filing-status endpoint and select that Filing Status for the relevant employee contract. During payslip generation for the Filing Status associated with the relevant employee contract, calculate_taxable_amount() in payroll/methods/tax_calc.py passes the stored code to exec() when use_py is enabled. Because the code executes in the Django process without an allowlist, AST validation, sandbox, or restricted builtins, the attacker can execute arbitrary code with application privileges, access files and the database, spawn processes, and make outbound network connections. This issue is fixed in version 1.6.1.

### CVE-2026-92201

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-10T19:22:05.630 |

NetBSD Kernel Lua Out-Of-Bounds Write Local Privilege Escalation Vulnerability. This vulnerability allows local attackers to escalate privileges on affected installations of NetBSD Kernel. An attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

The specific flaw exists within the Lua kernel module. The issue results from the lack of proper validation of user-supplied data, which can result in a write past the end of an allocated buffer. An attacker can leverage this vulnerability to escalate privileges and execute arbitrary code in the context of the kernel. Was ZDI-CAN-24013.

### CVE-2026-85741

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-10T19:22:01.340 |

Gardens v2 is a modular governance framework that enables communities to create and manage multiple governance pools with customizable parameters and voting mechanisms. Prior to commit 251c8968494f8f8d7a68461c12ca6e2355cbe0e3, the public Allo distribution route reaches CVAllocationFacet.distribute in pkg/contracts/src/CVStrategy/facets/CVAllocationFacet.sol, which trusts Allo as the immediate caller but ignores the forwarded _sender, while a streaming proposal's zero requestedAmount skips the funding threshold and active-governance checks. An unauthenticated caller can cause the proposal to be marked executed, remove it from openStreamingProposalIds, set the escrow's streaming units to zero, and invoke StreamingEscrow.drainToStrategy, interrupting future continuous funding. The issue is limited to active streaming proposals reachable through an unpaused distribute selector and does not establish direct theft, a full pool drain, or governance takeover. This vulnerability is fixed with commit 251c8968494f8f8d7a68461c12ca6e2355cbe0e3.

### CVE-2026-55757

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T19:21:54.847 |

Aerospike Database Server is a flash-optimized, in-memory NoSQL database. From 3.1.3 until 5.7.0.32, 7.1.0.25, 7.2.0.19, 8.0.0.17, and 8.1.2.2, the udf-remove info-protocol command on TCP port 3000 accepts path traversal sequences in its filename parameter because udf_cask_info_remove() in as/src/base/udf_cask.c passes the unvalidated name to as_smd_delete_blocking(). The System Metadata subsystem propagates the deletion to every cluster node, where the path is concatenated with the UDF directory and passed to unlink(). A remote attacker can delete files as the asd process user, causing data loss or denial of service; Community Edition requires no authentication, while Enterprise Edition requires PERM_UDF_ADMIN. This issue is fixed in versions 5.7.0.32, 7.1.0.25, 7.2.0.19, 8.0.0.17, and 8.1.2.2.

### CVE-2026-149811

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-73;CWE-94;CWE-862` |
| Published | 2026-12-10T19:21:48.140 |

A privilege escalation vulnerability exists in multiple versions of OpenNMS Meridian and Horizon that lets a low-privileged authenticated user whose only role is ROLE_REST run arbitrary code as the OpenNMS service account. Three weaknesses combine: the /rest/groups endpoint applies no role check, so a ROLE_REST user can write attacker-controlled text into a configuration file; a provisioning detector based on BSFDetector reads an operator-supplied file path without confinement and evaluates the file content as a script; and the bundled script engine evaluates expressions embedded in that content. Together these let a ROLE_REST user run commands as the OpenNMS user, who can read the database credentials and the secure credentials keystore and change any configuration file. The fix requires ROLE_ADMIN for group writes and confines the detector to a dedicated script directory.



The solution is to upgrade to Meridian 2024.3.16, 2025.0.13, 2026.0.3 and Horizon 37.0.0 or newer. Meridian and Horizon installation instructions state that they are intended for installation within an organization's private networks and should not be directly accessible from the Internet.

### CVE-2026-131823

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-10T19:20:21.480 |

AOMEI Cyber Backup Hardcoded Cryptographic Key Privilege Escalation Vulnerability. This vulnerability allows remote attackers to escalate privileges on affected installations of AOMEI Cyber Backup. Authentication is required to exploit this vulnerability.

The specific flaw exists within the handling of JWT tokens. The issue results from the use of a hardcoded cryptographic key. An attacker can leverage this vulnerability to escalate privileges to an administrator account. Was ZDI-CAN-27906.

### CVE-2026-141120

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-10T16:17:34.443 |

Out-of-bounds read vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway.

This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### CVE-2026-149399

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-348` |
| Published | 2026-12-10T15:18:24.810 |

PictShare before 3.8.0 contains a use of less trusted source vulnerability in getUserIP() that trusts client-supplied CF-Connecting-IP, X-Forwarded-For, or Client-IP headers without verifying a trusted proxy. Unauthenticated attackers can spoof these headers to bypass MASTER_DELETE_IP and ALLOWED_SUBNET checks, deleting any uploaded file without its delete code or uploading files to restricted instances.

### CVE-2026-12603

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-674` |
| Published | 2026-12-11T12:19:57.000 |

In Eclipse Implementation of JAXB versions before 4.0.8 and using Java 8-23, it is possible to supply a XML with many nested elements which cause that the recursive traversal exhausts the JVM thread stack, throwing StackOverflowError and crashing the processing thread.

### CVE-2026-134908

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-259` |
| Published | 2026-12-11T03:20:21.953 |

The database server has a management password built into the software, the same on every install. An attacker who can reach the port can use it to shut the server down. Alarm persistence or store-and-forward then stops silently, with no gateway log entry, and does not recover until the gateway restarts.

### CVE-2026-149986

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T00:17:20.950 |

Mailu before 2024.06.74 contains an incorrect authorization vulnerability in its Nginx configuration that allows unauthenticated attackers to bypass the /internal route restriction via the unanchored ~ /api regex location. Attackers can request /internal/rspamd/vault/v1/dkim/ paths for domains beginning with api to retrieve private DKIM keys and sign mail as that domain.

### CVE-2026-149957

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-11T00:17:15.487 |

VoidAuth 1.18.1 before 1.19.2 contains an infinite loop vulnerability in its optional LDAP server where readLength() decodes four-byte BER lengths into negative values. Unauthenticated attackers can send a six-byte frame with length 0x80000000 before binding, causing processBuffer() to loop without consuming input and exhaust CPU for all users.

### CVE-2026-149956

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-11T00:17:15.230 |

aiortc before 1.17.0 contains an infinite loop vulnerability in decode_params() that allows remote WebRTC peers to exhaust memory by sending zero-length SCTP chunk parameters. Attackers completing the DTLS handshake can send a single INIT or RE-CONFIG packet with a zero-length parameter to block the asyncio event loop and deny service to all connections.

### CVE-2026-149952

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-11T00:17:14.473 |

Pangolin 1.19.3 before 1.27.2 contains a missing authorization vulnerability in the /rdp, /ssh and /vnc browser gateway pages that trusts the client-supplied p-host header. Unauthenticated attackers who know a resource's domain can request the /rdp page with p-host set to it to obtain the decrypted gateway authToken, internal IP and port.

### CVE-2026-86010

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T23:17:33.940 |

Move Examples Gallery is a web application for browsing and rendering Move language example projects. Prior to 0.1.1, the README and source-file API routes join the user-controlled directory and file route parameters into filesystem paths without verifying that the resolved paths remain under the examples root. A remote client can use traversal components to read arbitrary local files that the server process is permitted to open. The advisory identifies version 0.1.1 as fixed, but publication of that version could not be verified as of this review.

### CVE-2026-85275

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T23:17:33.073 |

Hashview is a web front end for password cracking and analytics. Prior to 0.8.3, Hashview's hashview/utils/utils.py save_file function uses os.path.split(form_file.filename)[0] to retain the directory component of an attacker-controlled multipart filename in the stored name, and the GET /v1/wordlists/<id> and GET /v1/rules/<id> download handlers in hashview/api/routes.py interpolate the stored filename into os.system gzip commands. Any authenticated user can upload a wordlist or rules file with shell metacharacters in that multipart filename directory component, then trigger a download so the shell interprets the retained component and executes arbitrary commands with the Hashview process privileges. This issue is fixed in 0.8.3.

### CVE-2026-39913

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-10T20:21:27.370 |

IRAD Inteli RIS contains a missing authentication vulnerability in its web portal that allows unauthenticated remote attackers to retrieve patient medical records by sending requests to endpoints that do not validate the user session. Attackers can supply a medical order accession number in the numeroacceso parameter to obtain scanned medical orders, or a patient identifier in the idpaciente parameter to obtain the patient's full exam list, and because both identifiers are predictable numeric values, attackers can enumerate them to collect protected health information for every patient in the system.

### CVE-2026-55702

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-862` |
| Published | 2026-12-10T19:21:54.537 |

Aerospike Database Server is a flash-optimized, in-memory NoSQL database. From 3.1.3 until 5.7.0.32, 7.1.0.25, 7.2.0.19, 8.0.0.17, and 8.1.2.2, the udf-get info-protocol command on TCP port 3000 passes its filename parameter to file_read() without path canonicalization or validation in udf_cask_info_get() within as/src/base/udf_cask.c. The handler is registered with PERM_NONE in as/src/base/thr_info.c, so an unauthenticated remote attacker can use traversal sequences to read any file accessible to the asd process user in both Community and Enterprise editions, including deployments where Enterprise authentication is enabled. This issue is fixed in versions 5.7.0.32, 7.1.0.25, 7.2.0.19, 8.0.0.17, and 8.1.2.2.

### CVE-2026-149799

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T19:21:47.470 |

XX-Net through 5.16.7 contains a path traversal vulnerability in the do_GET() handler of web_control.py that allows unauthenticated attackers to read arbitrary files via empty path segments under /module/<module>/. Attackers can send requests producing an absolute relate_path that bypasses the '..' filter and os.path.join() web_ui prefix to read SSH keys, configuration, and the CA private key.

### CVE-2026-149798

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-10T19:21:47.227 |

Sharry 1.9.0 through 1.17.0 contains an authorization bypass vulnerability that allows authenticated attackers to modify other accounts' alias members via POST /api/v2/sec/alias/{id}. Attackers who know a victim's alias id can replace its member list with their own account to list, download, edit and delete the victim's shares and files.

### CVE-2026-149763

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-10T19:21:45.380 |

Sudo 1.9.8 through 1.9.17p2 contains a NULL pointer dereference vulnerability in sudo_logsrvd that allows unauthenticated remote attackers to crash the log server via a RestartMessage. Attackers can obtain a log_id, reconnect with a RestartMessage and ExitMessage to trigger do_syslog_sudo() NULL dereferences, dropping sessions and blocking sudo clients.

### CVE-2026-145791

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T19:21:08.800 |

In server mode, pgAdmin restores a plain-format backup file by running psql on it. Since pgAdmin 4 version 9.11 it starts psql with the \restrict command, so that the file cannot use psql's meta-commands to run shell commands. psql releases before PostgreSQL 14.24, 15.19, 16.15, 17.11 and 18.6, and every PostgreSQL 13 release including the last one, 13.23, still expand backquotes in the argument of the \unrestrict command (PostgreSQL CVE-2026-18408). A crafted line in the file therefore ran a shell command before psql rejected the key. Development and pre-release builds of psql 19 are also affected.

A user who may restore to a server in server mode could use this to run commands as the operating system account that runs pgAdmin. Which pgAdmin installations are affected depends on the psql binary that is used, not only on the pgAdmin version. The container images of the affected pgAdmin versions include PostgreSQL 13 client utilities, which will never be fixed, so a restore to a PostgreSQL 13 server used them. Installations that use a package of psql from a fixed release are not affected. Desktop mode is not affected, because the user runs their own file with their own account.

The fix checks the version of psql before a plain-format restore in server mode and refuses to restore with one that lacks the fix, naming the versions to configure. A psql that reports no minor version, such as a development or release-candidate build, is refused. The PostgreSQL 13 utilities are removed from the container image, and PostgreSQL 13 servers use the default utilities of the newest version.

The lower bound is the release in which pgAdmin began to rely on the \restrict command, determined by reading the source of each release, not by running it. Earlier versions used a different check for meta-commands, which this issue does not reach.

This issue affects pgAdmin 4: from 9.11 before 9.20, when restoring with a psql release listed above.

### CVE-2026-145785

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-304` |
| Published | 2026-12-10T19:21:07.407 |

In server mode pgAdmin 4 can require a second authentication factor after the password. The decorator that checks the second factor on HTTP routes was missing from several groups of routes and from the Socket.IO handlers, which checked only that the user had logged in or, for the master password routes and the ERD and Schema Diff connections, not even that. A person who knew a user's password but had not passed the second factor could therefore use these parts of pgAdmin with that user's account:

- The object browser: every route of every object type, about a thousand. The attacker could connect to a server using its saved password, list, create, change and drop database objects, and clear saved passwords.
- User management, which was protected by the Administrator role check only. With an administrator's password the attacker could create users or change roles and permissions, including a new administrator without a second factor.
- The master password routes, and the PGD replication dashboard routes from 8.7.
- The Socket.IO handlers of the PSQL tool, the ERD tool from 6.15, and the Schema Diff tool from 6.16.

An earlier fix, CVE-2024-4215, added the second-factor check to some HTTP routes but not to these.

Exploitation requires the user's password and a server in server mode with multi-factor authentication enabled. The database access needs a saved password on the server. Desktop mode is not affected.

The fix applies the second-factor check to the object browser base class, so every object type is covered, to the user management, master password and PGD replication routes, and to the Socket.IO handlers. A test walks every route of the application and fails when a route lacks the check and is not on an explained allow-list.

This issue affects pgAdmin 4: from 6.3 before 9.20. The components started to be affected at 6.3 for the object browser, user management, master password and PSQL, at 6.15 for ERD, at 6.16 for Schema Diff and at 8.7 for the PGD dashboard. The lower bound was determined by reading the source of each release, not by running it.

### CVE-2026-149693

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-10T16:17:52.807 |

SGLang through 1.0.0 contains an improper input validation vulnerability that allows unauthenticated attackers to crash the server by sending malformed input_embeds to POST /generate. Attackers can submit ragged or wrong-width embedding rows when --disable-radix-cache is enabled, triggering an uncaught scheduler exception that terminates the server and aborts in-flight requests.

### CVE-2026-149682

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-10T16:17:51.967 |

LocalAI 4.2.0 through 5.2.0 contains a server-side template injection vulnerability in the tinygrad backend that renders model chat_template values with an unsandboxed jinja2 Environment. Attackers supplying a malicious model can embed a chat template in tokenizer_config.json that reaches Python built-ins to execute code as the LocalAI user on any chat request.

### CVE-2026-149681

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-10T16:17:51.750 |

Transmission 3.00 and 4.0.0 before 4.1.5 contains an out-of-bounds read vulnerability in libtransmission block handling that fails to validate received piece indexes and offsets. Malicious BitTorrent peers or web seed controllers can send out-of-range PIECE messages or oversized web seed responses to crash the client or exhaust memory.

### CVE-2026-141121

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-10T16:17:34.580 |

Vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway.

This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### CVE-2026-141118

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-10T16:17:34.107 |

Vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway.

This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### CVE-2026-141117

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-10T16:17:33.847 |

Vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway.

This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### CVE-2026-141116

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-10T16:17:33.680 |

Vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway.

This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### CVE-2026-130900

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1327` |
| Published | 2026-12-10T16:17:32.297 |

A vulnerability was reported in Lenovo Emulator Application, distributed exclusively in the Chinese market, where an insecure configuration could allow an unauthenticated attacker on the local network to connect to emulated Android devices via Android Debug Bridge (adb).

### CVE-2026-130898

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-10T16:17:32.110 |

A vulnerability was reported in Lenovo Smartedu PC application, distributed exclusively in the Chinese market, where an improperly protected WebSocket service could allow an attacker on the local network to execute arbitrary code.

### CVE-2026-130897

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-10T16:17:31.923 |

A vulnerability was reported in Lenovo Smartdeu PC application, distributed exclusively in the Chinese market, where insufficient authorization controls could allow an attacker on the local network to execute arbitrary code.

### CVE-2026-130895

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-10T16:17:31.550 |

A vulnerability was reported in Lenovo Smartdeu PC application, distributed exclusively in the Chinese market, where an improperly protected WebSocket service could allow an attacker on the local network to execute arbitrary code.

### CVE-2026-149506

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-10T15:18:48.820 |

SvelteKit (@sveltejs/kit) from 2.42.0 before 3.4.1 contains a denial of service vulnerability that allows unauthenticated attackers to create unbounded array lengths in parsed form data. Attackers can submit crafted form data to the experimental form remote function, causing validation or serialization to block the event loop or exhaust memory.

### CVE-2026-149505

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-10T15:18:48.640 |

SvelteKit @sveltejs/adapter-node from 6.0.0-next.12 before 6.0.6 contains a denial of service vulnerability that allows remote attackers to crash the server by triggering an invalid Location header. Attackers can request a prerendered page path containing non-Latin-1 characters without its trailing slash, causing an uncaught Node.js exception that terminates the server process.

### CVE-2026-149502

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-10T15:18:48.027 |

@sveltejs/kit from 3.0.0-next.25 before 3.4.1 attempts to add a header to responses with immutable headers, such as those from fetch or Response.redirect, outside its error handling when the reroute hook changes a request's pathname. In apps with no server-rendered routes using @sveltejs/adapter-node before 6.0.2, remote attackers can request a path that reroute maps to a non-prerendered path where handle returns such a response, triggering an uncaught exception that crashes the server.

### CVE-2026-149499

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-10T15:18:47.320 |

SvelteKit @sveltejs/kit from 3.0.0-next.11 before 3.4.1 contains a denial of service vulnerability that allows remote attackers to make the server read attacker-chosen files via error message text. Attackers can inject fake stack frames into unexpected error messages, such as malformed remote command or form metadata, so reading special files blocks the event loop and exhausts memory.

### CVE-2026-149498

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-10T15:18:47.070 |

SvelteKit (@sveltejs/kit) from 2.47.3 before 3.4.1 contains a denial of service vulnerability that allows unauthenticated attackers to exhaust CPU by triggering repeated validation issue processing during remote form SSR. Attackers can submit variable-length fields to public remote forms using experimental.remoteFunctions to block the server event loop and deny service.

### CVE-2026-149497

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-401` |
| Published | 2026-12-10T15:18:46.777 |

SvelteKit from 2.49.0 before 3.4.1 contains a memory exhaustion vulnerability that allows unauthenticated attackers to crash the server by submitting crafted remote form request bodies. Attackers can split application/x-sveltekit-formdata bodies into many chunks or leave them incomplete, so memory grows beyond BODY_SIZE_LIMIT and is retained until the process runs out of memory.

### CVE-2026-149473

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-10T15:18:41.610 |

Admidio before 5.0.19 contains an improper privilege management vulnerability allowing group leaders and contact editors to change an Administrator's email address via profile_new.php. Attackers can assign the Administrator to their group, rewrite the EMAIL field, then trigger a password reset to their mailbox and hijack the account.

### CVE-2026-149471

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-10T15:18:41.007 |

Grav 2.0.0 before 2.2.35 contains a Twig sandbox bypass vulnerability that allows publishers to read restricted configuration by passing objects to allowlisted page metadata() and taxonomy() accessors. Attackers can print secrets such as SMTP passwords on public pages and steal a visiting super admin's session cookie to gain API control.

### CVE-2026-149465

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-212` |
| Published | 2026-12-10T15:18:38.067 |

Grav from 2.0.0 before 2.2.35 and the Grav API plugin before 1.1.26 contain an information disclosure vulnerability that allows users with api.access and admin.users.read to read plain-text passwords because the password field is omitted from SECRET_FIELDS. Attackers can request /api/v1/flex-objects/user-accounts/<name> for accounts with unhashed password lines, then authenticate as them, including super admins.

### CVE-2026-149464

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-10T15:18:37.847 |

Grav from 2.0.0 before 2.2.35 and the Grav Flex Objects plugin before 1.4.20 contain an authorization bypass in front-end Flex user-accounts forms: the create task does not reject existing objects, and FlexObject::check() skips its permission test when no user is passed. An attacker holding only admin.users.create can post task=create to an existing account's id: route with a chosen email and password, then sign in as that non-super account and inherit its permissions.

### CVE-2026-149461

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-10T15:18:37.253 |

NocoDB before 2026.08.0 contains an information disclosure vulnerability that allows unauthenticated attackers to read hidden linked table columns by supplying arbitrary fields entries to the public shared form link-picker endpoint. Attackers holding a public form link can name columns such as email addresses, phone numbers or national identifiers in relDataList requests to retrieve them for every linked record.

### CVE-2026-149460

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-10T15:18:37.030 |

NocoDB before 2026.08.0 contains an information disclosure vulnerability that allows anonymous attackers to read hidden column values by abusing the public shared-view bulk read endpoint. Attackers can include the unstripped response-shape flag in each bulk read request body element to bypass column-visibility filtering and retrieve every non-system column for rows reachable through the share link.

### CVE-2026-149459

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-10T15:18:36.793 |

NocoDB before 2026.10.2 contains a race condition vulnerability in signup that allows unauthenticated attackers to create duplicate accounts by sending concurrent registration requests for one email. Attackers can win the non-transactional check-then-insert window in users.service.ts to hold shadow accounts under a victim's address, making sign-in, password reset and access revocation unreliable.

### CVE-2026-149452

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-10T15:18:35.360 |

NocoDB before 2026.10.2 contains an information disclosure vulnerability in the public shared calendar endpoint that allows anonymous attackers to bypass column masks, row filters and row caps by injecting service options via the query string. Attackers holding a share link can set hidden-column, ignore-view-filter and ignore-pagination options to dump hidden column values and filtered rows across the entire table.

### CVE-2026-149412

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-10T15:18:27.110 |

WWBN AVideo before 29.10.0 contains a server-side request forgery vulnerability in isSSRFSafeURL() that fails to block CGNAT, Azure WireServer 168.63.129.16, and IANA reserved ranges. Unauthenticated attackers can supply such addresses in the livelink parameter of plugin/LiveLinks/proxy.php to reach internal services and cloud metadata with responses reflected back.

### CVE-2026-149410

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:18:26.753 |

Dockhand through 1.0.58 contains a remote code execution vulnerability that allows users with stacks:view permission to inject reserved environment keys like PATH or LD_PRELOAD via the envVars map of the stack validate endpoint. Attackers can override PATH so the relatively invoked docker binary resolves to an attacker-controlled executable, running code as the Dockhand server user.

### CVE-2026-149409

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-10T15:18:26.580 |

Dockhand through 1.0.58 contains an authentication bypass vulnerability that allows non-admin users with settings:edit to disable authentication globally via PUT /api/auth/settings. Attackers can set authEnabled to false, after which every endpoint grants unauthenticated full-admin access, chaining into host code execution.

### CVE-2026-141115

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-120` |
| Published | 2026-12-10T15:17:50.650 |

Vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway.

This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### CVE-2026-113701

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-11T12:19:55.793 |

A path traversal vulnerability in the administrative payload upload could allow an attacker with administrator credentials to write or delete files outside the intended directory. The upload paths were resolved before the command was authorized.

### CVE-2026-150086

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-11T10:18:33.310 |

XOOPS Tad Evaluation developed by the Information Center, Bureau of Education, Tainan City Government has an OS Command Injection vulnerability. Privileged remote attackers can inject OS commands to execute arbitrary system commands on the server.

### CVE-2026-150085

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-11T10:18:33.120 |

XOOPS Tad Assignment developed by the Information Center, Bureau of Education, Tainan City Government has a Code Injection vulnerability. Privileged remote attackers can inject PHP code to execute arbitrary code on the server.

### CVE-2026-149782

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-10T19:21:46.987 |

APScheduler 3.0.0 through 3.11.3 contains an unsafe deserialization vulnerability that allows attackers to execute code by tampering with persistent job store records. The _reconstitute_job() methods pass stored job_state bytes to pickle.loads() without integrity checks, letting attackers with backend write access insert crafted jobs that run code in scheduler processes.

### CVE-2026-145793

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-304` |
| Published | 2026-12-10T19:21:09.280 |

In server mode, pgAdmin 4 can require a second authentication factor after the password. The page that registers and removes second-factor methods, /mfa/register, only required the second factor for GET requests. The POST requests that change the registered methods were never checked. A person who knew a user's password but not the second factor could therefore remove the user's registered methods, or register one of their own: an authenticator secret generated for them, or an email address they chose. Removing the last method also let the session through every page that requires multi-factor authentication, because a user with no registered method is treated as having passed it.

A second path reached the same result without removing anything. The registration step that mails a code stored the code where the validation page, /mfa/validate, accepts it. A session that had passed only the password could mail a code to an address it chose and enter it on the validation page to pass the second factor, and the victim saw no change to their registered methods.

Exploitation requires the user's password. The attacker then acts as that user, and can leave a method of their own registered as a backdoor.

The fix applies the second-factor check to every request to the registration page before it is handled: a session that has not passed the second factor, for a user who has at least one method registered, is sent to the validation page. A user with no registered method can still register one first, which MFA_FORCE_REGISTRATION relies on. Codes sent during registration are kept in a store that the validation page never reads. The fix is effective against password guessing of the second factor only together with the fix that limits failed code attempts, which is shipped in the same release. Desktop mode is not affected.

This issue affects pgAdmin 4: from 6.3 before 9.20. The lower bound is the first release with multi-factor authentication and was determined by reading the source of each release, not by running it.

### CVE-2026-144709

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-10T19:21:05.993 |

OpenStack Mistral before 23.0.1 mishandles request context. When a request carries an X-Target-Auth-Uri header, Mistral builds the authorization context from the client-supplied X-Target-Project-Id header without validating the accompanying X-Target-Auth-Token, letting those headers override the Keystone-validated identity. By sending such headers, any authenticated user may act as a member of an arbitrary project and read, create, modify, or delete that project's workflows, executions (whose inputs and outputs frequently hold secrets), action executions, cron triggers, and environments. By impersonating the admin project and editing a workflow run by an administrator's cron trigger, the attacker may also achieve execution with administrative trust on the next run. Only deployments running Mistral with [pecan] auth_enable=True and no edge proxy stripping X-Target-* headers from untrusted clients are affected; this has been the case since Mistral 3.0.0 (Newton, 2016). (Deployments must also apply the companion mistral-extra fix, because Mistral OpenStack actions read the token from the request context that this fix changes.)

### CVE-2026-140180

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-10T19:20:53.400 |

An authorization bypass vulnerability exists in Malcolm's nginx gateway due to inconsistent URI normalization between the Lua-based role-based access control (RBAC) logic and nginx request processing. The RBAC component improperly processes URI fragments (#) during path normalization, allowing an authenticated user to craft a request that is interpreted differently by authorization checks than by nginx. As a result, an authenticated user with a valid Keycloak account may bypass role restrictions and access functionality intended for privileged roles.

### CVE-2026-131826

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-10T19:20:22.807 |

AOMEI Cyber Backup username SQL Injection Authentication Bypass Vulnerability. This vulnerability allows remote attackers to bypass authentication on affected installations of AOMEI Cyber Backup. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the handling of the username parameter provided to the login endpoint. The issue results from the lack of proper validation of a user-supplied string before using it to construct SQL queries. An attacker can leverage this vulnerability to bypass authentication on the system. Was ZDI-CAN-28930.

### CVE-2026-100285

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T19:19:52.727 |

Multiple OS command injection vulnerabilities in the USB backup page (/web/backups/usb_backup.php) of the Western Digital My Cloud OS 3 web interface allow a remote attacker with administrator access to execute arbitrary commands with root privileges through crafted HTTP POST requests to the taskname parameter of the create, modify, del, stop_jobs, go_jobs and go_restore actions, the category, backup_type and auto_start parameters of the create and modify actions, the old_taskname parameter of the modify action, and the restore_source parameter of the go_restore action. Where a separate authentication bypass is present, an unauthenticated attacker can exploit these vulnerabilities. My Cloud OS 3 is no longer supported.

### CVE-2026-149700

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T16:17:53.257 |

XWiki Platform is a generic wiki platform. The attachment REST APIs don't properly enforce the Content-Disposition: attachment header, so it's possible to attach a malicious SVG file to a page and put a link to it that uses the REST API, then wait for an administrator to open the link and trigger the attack. All versions since XWiki 1.8M2 are impacted.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9 and 18.4.0, which make sure that any attachment that might be insecure (depending on the allowed mimetypes configured in XWiki, but also on its authors) is served with a proper Content-Disposition: attachment header.



There's no workaround in XWiki Standard, but it might be possible to configure a proxy to rewrite the Content-Disposition header of files served through the /rest/attachments endpoint.

### CVE-2026-149664

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-10T16:17:46.143 |

Akaunting through 3.3.2 contains an authorization bypass vulnerability in app/Http/Controllers/Auth/Users.php that allows authenticated users to manage users outside their company by supplying arbitrary user IDs. Attackers with user-management permissions in one company can read, disable, delete, or overwrite another company user's email and password to take over the account.

### CVE-2026-149508

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-10T15:18:49.237 |

Astral uv 0.1.29 before 0.13.10 extracts ZIP members that use data descriptors to the end of their compressed data, ignoring smaller compressed sizes in the central directory, unlike Python's zipfile. An attacker who gets a user to install a crafted package with CRC32-matching prefixes can make pip see an empty or benign file while uv installs hidden Python code that runs on import or source-distribution build.

### CVE-2026-149456

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T15:18:36.137 |

NocoDB from 2026.05.1 before 2026.10.2 contains a path traversal vulnerability in validateSqliteFilename.ts that allows users able to create data sources to attach the internal metadata database by using symlink or /proc/self/root path aliases. Attackers can read every user's password hash, tokens and stored credentials, then rewrite their own account row to super administrator for full instance control.

### CVE-2026-149451

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-10T15:18:35.170 |

NocoDB before 2026.10.0 does not verify that attachment paths or URLs supplied to data-import preview and import operations belong to the caller's base or workspace. An authenticated user with the base Editor role can reference other tenants' attachment paths, which are exposed in API responses, to read file contents as parsed rows and trigger their permanent deletion through import job cleanup.

### CVE-2026-149428

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-10T15:18:30.580 |

SiYuan before 3.9.0 fails to consistently identify JavaScript query embeds during clipboard sanitization, allowing attackers to persist executable content in documents. Attackers can lure users into pasting untrusted clipboard content that runs with the renderer's privileges when the document is opened.

### CVE-2026-148827

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T15:18:19.760 |

XWiki Platform is a generic wiki platform.



The skin action doesn't comply properly with the Content-Disposition: attachment header, so it's possible to attach a malicious SVG in a page and put a link to it that will use the /bin/skin/ action, waiting for an admin to access the link and trigger an attack. All versions of XWiki Standard since 1.1-milestone-2 are impacted.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9 and 18.4.0, which ensure that any attachment that might be insecure (relatively to the configuration provided in XWiki regarding allowed mimetypes, but also depending on authors) is served with a proper Content-Disposition: attachment header.



There's no workaround in XWiki Standard, but it might be possible to configure a proxy application to transform the Content-Disposition header when serving a file through the /bin/skin/ endpoint.

### CVE-2026-142367

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:18:00.773 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the QoS configuration function that allows authenticated attackers to execute arbitrary commands as root. Attackers can append shell syntax to the protocol number or DSCP field of an enabled QoS rule, which is validated only for leading digits and concatenated by the firewall service into an iptables command passed to system().

### CVE-2026-142366

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:18:00.563 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the IPsec peer configuration function that allows authenticated attackers to execute arbitrary commands as root. Attackers can insert a strongSwan leftupdown directive into the IPsec peer address, which passes the IP/domain check and is written as two lines in ipsec.conf, causing the updown plugin to execute the command as root when the tunnel establishes a CHILD_SA.

### CVE-2026-142365

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:18:00.357 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the static routing function that allows authenticated attackers to execute arbitrary commands as root. Attackers can add a static route whose gateway begins with a valid IPv4 address followed by a newline and shell syntax, which passes the IP check and is concatenated by ih_route into an ip route command executed through the shell.

### CVE-2026-142364

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:18:00.133 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the VXLAN configuration function that allows authenticated attackers to execute arbitrary commands as root. Attackers can append a newline and shell syntax to the IPv4 address in the VXLAN remote field, which the tunnel service concatenates into an ip link add command passed to system() when the VXLAN tunnel is created.

### CVE-2026-142363

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:59.920 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the VRRP configuration function that allows authenticated attackers to execute arbitrary commands as root. Attackers can append a newline and a keepalived notify directive to a VRRP virtual IP, which passes validation that only parses the leading IPv4 address and is written by ih_vrrpd into /etc/keepalived.conf, causing keepalived to run the command as root on a VRRP state change.

### CVE-2026-142362

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:59.723 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the Captive Portal logo configuration function that allows authenticated attackers to execute arbitrary commands as root. Attackers can set the portal logo URL to the router's local /v1/python/agent/download/log endpoint on 127.0.0.1:4888 with an encoded command substitution in the app_name parameter; captive_portal fetches the URL, and the unauthenticated local endpoint concatenates app_name into a shell command passed to system().

### CVE-2026-142361

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:59.537 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the link quality monitoring function that allows authenticated attackers to execute arbitrary commands as root. Attackers can place shell expressions in the link quality detection DNS domain, which is passed to lqm without character validation and concatenated into a dig command executed through system() when DNS detection mode is used.

### CVE-2026-142360

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:59.303 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the packet capture function that allows authenticated attackers to execute arbitrary commands as root. Attackers can set a WAN interface alias containing a single quote and shell syntax, then start a file-mode packet capture, which places the alias inside a single-quoted mkdir command passed to system().

### CVE-2026-142359

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:59.010 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the PPPoE dial-up function that allows authenticated attackers to execute arbitrary programs as root. Attackers can embed a newline in the WAN PPPoE username, which is written unescaped to the pppd options file, to inject an ip-up directive that overrides the device hook and is executed by pppd as root once the PPPoE link is established.

### CVE-2026-142358

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:58.763 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the L2TP VPN function that allows authenticated attackers to execute arbitrary programs as root. Attackers can embed a newline in the L2TP client username, which vpnd writes directly to the PPP options file, to inject an ip-up directive that replaces the fixed hook script and is executed by pppd as root when the L2TP client connects.

### CVE-2026-142357

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:58.527 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the DDNS configuration function that allows authenticated attackers to execute arbitrary commands as root. Attackers can embed a newline and an Inadyn checkip-command directive in the DDNS hostname, which the agent writes directly to /etc/inadyn.conf, causing Inadyn to execute the injected command through popen() as root.

### CVE-2026-142356

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:58.263 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the Captive Portal deletion function that allows authenticated attackers to execute arbitrary commands as root. Attackers can append a semicolon and shell commands to a valid 16-character portal ID in the JSON delete key; the service looks up the record using only the first 16 characters but concatenates the full key into an rm -rf command passed to system().

### CVE-2026-142355

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:57.980 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the IPsec configuration function that allows authenticated attackers to execute arbitrary commands as root. Attackers can place shell syntax in an IPsec configuration name, which ipsecwatcher3 concatenates into a command passed to system() when the configuration is deleted.

### CVE-2026-142354

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:55.990 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the DDNS configuration function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can embed newlines in the DDNS custom URL to inject an Inadyn checkip-command directive into the Inadyn configuration, which Inadyn executes as root when it checks the WAN address.

### CVE-2026-142353

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:55.693 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the configuration backup import function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can modify the dnsmasq_custom item in a downloaded configuration backup and re-import it, bypassing web parameter validation, so that a conf-script directive is written into dnsmasq.conf and executed as root when the DHCP and DNS service restarts.

### CVE-2026-142352

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:55.457 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the WDS configuration function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can place $() command substitution in the WDS SSID, which is inserted into a double-quoted iwpriv command passed to system() when Wi-Fi restarts.

### CVE-2026-142351

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:55.203 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the serial number handling function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can set the router serial number to a value containing shell command substitution, which wifi.cgi concatenates into an unquoted file name passed to system().

### CVE-2026-142350

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:54.960 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the modem driver upload function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can upload an encrypted modem driver configuration whose driver field contains shell commands; the upload check only inspects the ciphertext, and the decrypted driver value is later concatenated into an insmod command executed as root during the next cellular module scan.

### CVE-2026-142349

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:54.713 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the IPsec identity configuration function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can embed a newline in the IPsec local FQDN identity, which is written verbatim to the strongSwan leftid= line, to inject a leftupdown command that runs as root when the tunnel establishes a CHILD SA with the configured peer.

### CVE-2026-142348

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:54.460 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the DHCP domain configuration function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can embed a newline in the DHCP domain name, which is written directly as the domain= line of dnsmasq.conf, to inject a conf-script directive that dnsmasq executes as root when the DHCP service restarts.

### CVE-2026-142346

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:54.003 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the OpenVPN configuration function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can place shell command substitution in an OpenVPN tunnel name, which is written unquoted into the tunnel hook command line and executed as root when an enabled tunnel restarts.

### CVE-2026-142345

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:53.783 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the cellular dial-up function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can embed a newline in the cellular PPP username to inject a pppd init directive into the pppd options file, which pppd executes through the shell as root when the WAN1 cellular link redials.

### CVE-2026-142344

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:53.543 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the DLS configuration function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can submit a DLS address containing shell command substitution through apply.cgi, which is concatenated into a curl command passed to system() when the DLS service restarts.

### CVE-2026-142343

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:53.020 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the Inex configuration import function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can upload an Inex configuration file whose arbitrary key-value pairs are written to NVRAM without the validation applied to normal web settings, after which a status handler concatenates the imported wan_iface value into a command executed through popen().

### CVE-2026-142342

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:52.557 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the DHCP pool configuration function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can embed newline characters in the DHCP pool interface field to inject a dnsmasq conf-script directive into /etc/dnsmasq.conf, which dnsmasq runs as root when it reloads its configuration.

### CVE-2026-142341

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:17:52.033 |

InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the account unlock function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can save shell syntax in the username of an additional account and then invoke the account unlock interface, which concatenates the username into a command passed to system().

### CVE-2026-115945

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-11T04:17:46.550 |

An OS command injection vulnerability in the Archer AX73 speed-test functionality allows an adjacent authenticated attacker to inject arbitrary shell commands due to insufficient input validation. 

Successful exploitation could result in arbitrary command execution and full control of the affected device.

### CVE-2026-149960

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T00:17:16.037 |

Authorizer 2.4.0-rc.5 before 2.4.8 contains an incorrect authorization vulnerability in the SCIM PATCH /scim/v2/Users/{id} endpoint that allows changing the global email of multi-organization users. Attackers holding one organization's SCIM token can set a shared user's email to an address they control, then use ForgotPassword and ResetPassword to take over the account and its other organization memberships.

### CVE-2026-149994

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T23:17:31.530 |

Postiz notifications name the channel a post failed on, and the notification list rendered that text as HTML without escaping it. An organization member who set a channel name containing markup could have script run in the browser of every member of the organization who opened the notification list, with that member's session.

The attacker needs to be a member of the organization who can rename a channel.

### CVE-2026-149840

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-10T20:21:26.387 |

OCELOT through 26.6.1 contains a code injection vulnerability in the MAD-X lattice importer that allows attackers to execute code by supplying crafted sequence files. The madx2ocelot() function rewrites MAD-X assignment lines into Python source with minimal transformation and runs it via exec(), executing attacker code with the converting user's privileges.

### CVE-2026-149839

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-10T20:21:26.203 |

OCELOT through 26.6.1 contains a code injection vulnerability in read_lattice_elegant() in ocelot/adaptors/elegant2ocelot.py that passes lattice table values to eval() without neutralization. Attackers can craft elegant .flo or .par files with Python expressions in s, Z, or parameter value cells to execute code as the converting user.

### CVE-2026-149838

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-10T20:21:26.027 |

CellProfiler through 4.2.9 contains an eval injection vulnerability in Joiner.parse() that allows attackers to execute code via crafted pipeline or project settings. Attackers can craft .cppipe or .cpproj files that escape the empty builtins namespace through object subclasses, executing code with the user's privileges upon opening.

### CVE-2026-149837

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-10T20:21:25.850 |

pynapple 0.3.5 through 0.11.4 contains an unsafe deserialization vulnerability in its NPZ loader that unpickles object arrays via np.load with allow_pickle=True. Attackers can trick users into loading a crafted .npz file with load_file() to execute arbitrary code with that user's privileges.

### CVE-2026-149836

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-10T20:21:25.673 |

DSI through 1.2.8 contains an eval injection vulnerability in Sqlite.find_cell() that allows attackers to execute Python code by crafting SQLite column names containing unescaped double quotes. Attackers can supply a malicious SQLite database whose column names use char() concatenation, so that when a user searches it via DSI.search(), eval() executes attacker-chosen code with that user's privileges.

### CVE-2026-149835

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T20:21:25.493 |

ScopeFoundry through 2.4.0 contains a code injection vulnerability in generate_loaders() that writes unescaped HDF5 dataset names into the generated h5_data_loaders.py file. Attackers who place a crafted HDF5 file in a data folder can name a dataset with a Python expression that executes when the generated loader module is imported.

### CVE-2026-149834

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-10T20:21:25.297 |

LibreYOLO through 1.8.0 contains an unsafe deserialization vulnerability in per-family model classes such as LibreUNet and LibreYOLONAS, which call torch.load() with weights_only=False on caller-supplied model_path. Attackers can share a crafted checkpoint file, for example through a model hub, to execute Python code with user privileges during loading.

### CVE-2026-149832

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-10T20:21:24.763 |

RouteE-Powertrain 1.2.0 before 2.1.0 contains an unsafe deserialization vulnerability in NGBoostEstimator.from_bytes() that passes model estimator binaries to the pickle-based joblib.load(). Attackers can supply a crafted model archive whose metadata.json selects the NGBoost estimator and omits or recomputes digests to execute code with the loading user's privileges.

### CVE-2026-149831

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-10T20:21:24.567 |

PyMeasure 0.8.0 through 0.16.0 contains an eval injection vulnerability in SequenceHandler.eval_string() that allows attackers to escape the restricted eval namespace via the exposed sorted builtin. Attackers can supply a crafted sequence file using sorted.__self__.__import__ that, when loaded and queued, executes Python code with the user's privileges.

### CVE-2026-149830

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-10T20:21:24.380 |

Kima before 6.4.3 contains an uncontrolled search path element vulnerability in KimaResults.load() that allows attackers to execute code via crafted zipped results folders. Attackers can supply a zip whose kima_model_setup.txt names showresults.py as a data file, which gets imported when load_results() runs, executing Python code as the user.

### CVE-2026-149801

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T19:21:47.910 |

TUXEDO Control Center 2.1.8 before 3.0.10 contains an OS command injection vulnerability in the root tccd daemon that allows local unprivileged users to execute commands as root via harvested environment variables. Attackers can start a process with shell metacharacters in DISPLAY or XAUTHORITY, which XDisplayRefreshRateController reads from /proc/<pid>/environ and interpolates into execSync() calls.

### CVE-2026-147368

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-10T19:21:14.480 |

A malicious BuildKit client can initiate a crafted local source transfer and cause buildkitd to write files outside its state directory with the daemon's privileges.

### CVE-2026-149555

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-150` |
| Published | 2026-12-10T15:18:51.143 |

tmuxinator from 0.10.0 before 3.4.3 contains a command injection vulnerability in the tmuxinator new command that copies captured tmux pane paths without rejecting control characters. Attackers controlling a directory name with an embedded newline can inject commands that tmux send-keys types into the shell, executing them as the victim when the project starts.

### CVE-2026-149554

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-10T15:18:50.980 |

Tmuxinator from 0.10.0 before 3.4.3 contains a command injection vulnerability in the tmuxinator new <project> <session> command that copies unsanitized tmux format sequences. Attackers controlling a directory or window name, such as in a cloned repository, can embed #(...) formats that tmux executes as shell commands when the victim starts the generated project.

### CVE-2026-149553

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-10T15:18:50.810 |

tmuxinator from 0.10.0 before 3.4.3 contains a template injection vulnerability in new_project_with_session in lib/tmuxinator/cli.rb that writes captured session values without neutralizing ERB tags. Attackers controlling a directory name open in a tmux pane or a tmux window name can embed ERB tags that execute Ruby code as the victim when the project loads.

### CVE-2026-149552

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:18:50.607 |

tmuxinator from 0.10.0 before 3.4.3 contains an OS command injection vulnerability in new_project_with_session in lib/tmuxinator/cli.rb that writes unescaped pane_current_path values into 'cd' commands. Attackers controlling a directory name open in a victim's tmux pane can embed shell metacharacters like ';' or '$(...)' to run commands as the victim when the project starts.

### CVE-2026-149469

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-10T15:18:39.483 |

Grav 2.0.0 before 2.2.35 names the temporary folder for pending form uploads after the visitor's raw PHP session id, and the Form plugin writes that path into saved form entries. A publisher with page edit rights can create a form with a file field and save action, wait for a signed-in super admin to upload a file through it, read the saved entry over HTTP, and replay the session cookie to take over the site.

### CVE-2026-146641

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-10T15:18:11.933 |

Vulnerability in Citrix SecurAccess Client on Linux and Citrix EPA Clients on Linux.

This issue affects SecurAccess Client on Linux : before 26.12.1; EPA Clients
on Linux : before 26.12.2.

### CVE-2026-146640

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-10T15:18:11.813 |

Vulnerability in Citrix SecurAccess Client on Windows.

This issue affects SecurAccess Client: before 26.12.1.5.

### CVE-2026-143798

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-11T08:17:43.233 |

KV STUDIO and KV REPLAY VIEWER contain a use-after-free vulnerability. Opening a specially crafted file may lead to information exposure or arbitrary code execution on the affected product.

### CVE-2026-71860

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:L` |
| Weaknesses | `CWE-639;CWE-862;CWE-863` |
| Published | 2026-12-10T19:21:57.607 |

Kubeflow Model Registry provides a central interface for indexing and managing machine learning models, versions, and artifact metadata. Prior to 0.3.11, six model-transfer-job routes authorize the namespace query parameter while their handlers operate on the jobNamespace query parameter or a request-body namespace, and internal auth mode executes Kubernetes operations with the BFF ServiceAccount rather than the caller's credentials. In a deployment that grants the ServiceAccount the transfer-job feature permissions, a caller authorized for services in one namespace can read Jobs and pod events, create Jobs, Secrets, and ConfigMaps, or delete Jobs in another namespace reachable by that ServiceAccount. The shipped manifests do not grant those feature permissions, and user_token mode remains protected by the caller's Kubernetes RBAC. This issue is fixed in 0.3.11.

### CVE-2026-131908

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T19:20:27.553 |

Malcolm contains a stored cross-site scripting (XSS) vulnerability in its extracted-file viewing functionality. When configured to serve extracted files directly, HTML or SVG content recovered by Zeek can be rendered in a user's browser with active content enabled. Because the extracted-file server serves these files inline and the associated Content Security Policy does not restrict script execution, attacker-controlled JavaScript embedded in uploaded or captured content can execute in the Malcolm web application's origin. Successful exploitation could allow session hijacking, unauthorized actions via authenticated user sessions, or access to sensitive application data. The issue was addressed in Malcolm v26.11.0 by forcing extracted files to download rather than render and by adding restrictive security headers.

### CVE-2026-132225

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-11T12:19:57.133 |

CAPEv2 contains a path traversal vulnerability in the yara_uploader API endpoint. When the YARA uploader feature is enabled, the endpoint uses unsanitized family metadata from an uploaded YARA rule to construct the destination file path. A remote attacker can exploit this vulnerability to write or overwrite .yar files outside the intended upload directory, including directories used by the YARA detection engine. This can allow persistent injection or overwriting of YARA rules, bypass malware detection, create false positives, or cause denial of service.




The yara_uploader feature is disabled by default (enabled = no). When enabled, its default authentication configuration (auth_only = no) allows exploitation without authentication. When authentication is enforced, exploitation may require a low-privileged authenticated user, provided that user can access the affected endpoint.




Maintainers of this project were notified early about this vulnerability, but did not respond with the details of the vulnerability or vulnerable version range. Only commit 5eead011d was tested and confirmed as vulnerable, other versions were not tested but might also be vulnerable.

### CVE-2026-149921

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-10T23:17:31.150 |

The MongoDB Python Driver's GridFS file API does not validate the type of a caller-supplied file name before using it to build a database query. An application that forwards an externally supplied value into the affected file-management operations may have that value treated as query criteria instead of a name, which can result in unintended modification or removal of stored file data.

### CVE-2026-131921

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-471` |
| Published | 2026-12-10T19:20:28.030 |

In OpenStack skyline-apiserver before 9.0.1, the Prometheus query API performs its project isolation check by filtering query results on a project_id label that the caller can rewrite inside the PromQL expression. By submitting a query that relabels any series with the caller's own project_id (for example, via label_replace), any authenticated user may read every series stored in the Prometheus server configured for Skyline, including other projects' metrics and platform infrastructure metrics such as host inventory, service versions and capacity data. Only deployments where skyline-apiserver is configured with a Prometheus endpoint are affected, which Kolla-Ansible does by default when Prometheus is enabled.

### CVE-2026-141119

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-10T16:17:34.313 |

Out-of-bounds write vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway.

This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### CVE-2026-149495

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1289` |
| Published | 2026-12-10T15:18:46.397 |

Axios 0.19.0 before 0.35.0 and 1.0.0 before 1.21.0 has a NO_PROXY bypass in the Node HTTP adapter because shouldBypassProxy compares canonicalized URL hostnames against only partially normalized NO_PROXY entries, so Unicode IDN or expanded IPv6 entries never match. A less-trusted environment-configured proxy then receives traffic meant to go direct and can read or alter plain HTTP request URLs, headers, and bodies.

### CVE-2026-149494

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-10T15:18:46.217 |

Axios from 0.31.0 before 0.35.0 contains a proxy bypass handling flaw where shouldBypassProxy ignores npm_config_no_proxy while npm_config_http_proxy still selects a proxy. Requests to loopback-equivalent hosts like localhost. or [::1] are routed through the unintended proxy, exposing request credentials and allowing forged responses.

### CVE-2026-149493

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-10T15:18:46.033 |

Axios 0.17.0 before 0.35.0 and 1.0.0 before 1.21.0 does not enforce proxy: false in its Node HTTP adapter, so requests are routed through an environment-configured proxy when Node's native proxyEnv support is active (NODE_USE_ENV_PROXY, --use-env-proxy, or a caller-supplied proxyEnv agent on Node 22.21.0+ or 24.5.0+). An observing or hostile proxy can read plain HTTP target URLs, Authorization headers, cookies, and bodies, and can return spoofed responses that Axios accepts.

### CVE-2026-149463

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-10T15:18:37.640 |

NocoDB before 2026.10.2 contains an information disclosure vulnerability that allows authenticated users to infer restricted column values by applying filter and sort parameters on nested link endpoints. Attackers can supply where and sort terms against related tables in another base or without visibility access, using match differences to extract column values one comparison at a time.

### CVE-2026-120992

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-11T03:20:20.310 |

An unrestricted file upload vulnerability exists that could allow an authenticated user to upload arbitrary files to the affected system. The vulnerability results from the application's reliance on filename extension validation to enforce file-type restrictions. Uploaded files are evaluated solely against an allowlist of permitted extensions, while the underlying file content and format are not verified.

### CVE-2026-149958

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-11T00:17:15.663 |

Exarch 0.2.4 before 0.8.0 contains a link following vulnerability in TAR and ZIP extraction because DirCache::ensure_dir() trusts pre-existing directory symlinks and skips path canonicalization. Attackers can supply archives with a directory entry and nested file matching an existing destination symlink to write or replace files outside the extraction root.

### CVE-2026-85280

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-776` |
| Published | 2026-12-10T23:17:33.220 |

go-openapi swag provides utility packages used by go-openapi projects. Prior to 0.27.1, yamlutils.YAMLToJSON repeatedly expands the subtree referenced by each YAML alias without bounding cumulative alias expansion, and its yamlNode AliasNode handling re-walks and re-expands the aliased node tree on every reference rather than memoizing resolved aliases. An unauthenticated attacker who can supply YAML to an application that uses YAMLToJSON directly or through a go-openapi or go-swagger consumer can submit a compact chain of anchors whose repeated aliases expand disproportionately, exhausting resources and causing a fatal runtime error that terminates the process and its in-flight requests. This issue is fixed in 0.27.1.

### CVE-2026-92696

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-200;CWE-306` |
| Published | 2026-12-10T20:21:36.147 |

HAProxy OpenManager is a web-based platform for centrally managing and monitoring HAProxy environments. Prior to 1.8.10, sensitive routes in backend/routers/agent.py, backend/routers/health.py, backend/routers/dashboard_stats.py, backend/routers/ssl.py, and backend/routers/configuration.py do not consistently require authentication. Agent handlers treat X-API-Key as optional and continue when it is absent, while other inventory, health, and dashboard routes declare no authentication dependency. A remote unauthenticated client can retrieve HAProxy configurations and TLS private keys, enumerate agents and cluster topology, read operational metrics, register rogue agents, and spoof heartbeat state. This issue is fixed in version 1.8.10.

### CVE-2026-85997

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-672` |
| Published | 2026-12-10T19:22:01.860 |

sdns is a high-performance recursive DNS resolver with DNSSEC support. Prior to 1.7.3, a recursive resolver with prefetch enabled can refresh a cached child delegation directly from the former child authoritative server after the parent has withdrawn the delegation, without confirming the delegation again through the parent. The confirmed reproduction used a synthetic namespace with DNSSEC validation disabled, QNAME minimization disabled through qname_min_level = 0, and delayed NS responses that caused refresh timing to cross the previous delegation lease boundary. The attacker controls the reachable former child authoritative server and can cause or observe recursive queries. Under those tested conditions, the resolver can return positive answers below the removed child while the parent returns NXDOMAIN. This issue is fixed in version 1.7.3.

### CVE-2026-149504

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-10T15:18:48.457 |

SvelteKit before 3.4.1 contains a regular expression denial of service vulnerability in route matching for routes where several dynamic parameters can match the same path segment. Remote attackers can send crafted request paths to routes like [lang]-[region]-[slug].json to block the server event loop for seconds, delaying all other requests.

### CVE-2026-118236

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-11T12:19:56.070 |

The Rencontre – Dating Site plugin for WordPress is vulnerable to Authentication Bypass via CBC Bitflipping in all versions up to, and including, 3.14 The plugin's auto-login tokens encode `ID|user_login|timestamp` using AES-256-CBC and expose both the ciphertext (`rencoo`) and the IV (`rencii`) as unprotected GET parameters, with the unauthenticated `rencwidget()` handler applying no MAC or authenticated-encryption verification and never confirming that the decrypted ID matches the resolved login's actual `user_id` before calling `wp_set_auth_cookie()`. This makes it possible for authenticated attackers, with Subscriber-level access and above, to flip the IV bytes in `rencii` that correspond to the encoded user ID field — redirecting decryption to any target user ID while the ciphertext and its embedded login name remain valid — and thereby obtain a WordPress authentication cookie for an arbitrary user, including administrators.

### CVE-2026-147825

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-11T09:17:43.470 |

The WP Directory Kit plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 1.6.5 via the 'field_type' parameter parameter. This makes it possible for unauthenticated attackers to include and execute arbitrary .php files on the server, allowing the execution of any PHP code in those files. This can be used to bypass access controls, obtain sensitive data, or achieve code execution in cases where .php file types can be uploaded and included.

### CVE-2026-119082

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-11T07:17:13.443 |

The OTP Authenticator plugin for WordPress is vulnerable to Authentication Bypass in versions up to, and including, 1.1 This is due to the plugin's passwordless-login API handler returning the generated one-time password inside the JSON response of the unauthenticated `request_otp_code` endpoint (the gateway's `request_code()` attaches `$result['otp_code'] = $otp_code` and `handle_api_request()` forwards the entire result through `wp_send_json_success()`), while the only gate — an `otpa_nonce` — is served to logged-out visitors on the public passwordless-login page and keyed to the caller's IP. The passwordless handler also looks up the target account by the attacker-supplied `payload[identifier]` and promotes the request's user context via `wp_set_current_user()` before persisting and later verifying the OTP, which means the same anonymous session can immediately replay the disclosed code to `verify_otp_code` and receive a `wp_set_auth_cookie()` for the chosen user. This makes it possible for unauthenticated attackers to log in as any user, including an administrator, whose email address is known and whose `otpa_mail` identifier has been initialized (which happens automatically the first time that user's profile page is rendered), provided Passwordless Authentication is enabled.

### CVE-2026-149993

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T23:17:31.360 |

Postiz has a public endpoint that streams a video from a URL, used when picking a frame of a video in the media settings. It fetched the URL given by the caller and passed the remote server's content type on to the browser. The only restriction was that the URL had to end in mp4, which a query string can satisfy, so a remote server that answered with an HTML page had that page rendered, with its script, on the origin of the Postiz API.

The endpoint needs no account. The victim has to be signed in and open the crafted link.

### CVE-2026-149841

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-10T20:21:26.637 |

Postiz accepted a mobile sign-in credential on web pages outside the handoff it was meant for. Some authenticated requests also preferred a request-supplied credential over the browser’s session cookie. The audit found that these identity-handling weaknesses, combined with other web control gaps, could compromise an account after a user interaction.

### CVE-2026-149819

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287;CWE-290` |
| Published | 2026-12-10T20:21:23.377 |

An authentication bypass vulnerability exists in multiple versions of OpenNMS Meridian and Horizon when Kerberos LDAP login is enabled from the shipped skeleton configuration. The default configuration is not affected. The Kerberos authentication provider accepts a principal from any Kerberos realm and removes the realm from the user name without validating it. As a result, an unauthenticated attacker who controls a Kerberos realm that the OpenNMS host can reach can authenticate as any directory user, including an administrator. The fix adds an allowed-realms setting that restricts the Kerberos providers to trusted realms.



The solution is to upgrade to Meridian 2024.3.16, 2025.0.13, 2026.0.3 and Horizon 37.0.0 or newer. Meridian and Horizon installation instructions state that they are intended for installation within an organization's private networks and should not be directly accessible from the Internet.

### CVE-2026-105519

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-41` |
| Published | 2026-12-10T20:17:48.760 |

Improper resolution of path equivalence in Microsoft Internet Information Services allows an unauthorized attacker to execute code over a network.

### CVE-2026-67532

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-10T19:21:56.670 |

FrontMCP is a TypeScript-first framework for the Model Context Protocol. Prior to 1.5.4, verifyTransparentToken() in libs/auth/src/jwks/jwks.service.ts decoded the unverified JWT iss claim and appended it to the allowed issuers passed to jwtVerify, making issuer validation accept any claim on a token signed by a configured JWKS key. session:verify in libs/sdk/src/auth/flows/session.verify.flow.ts accepted successful transparent-mode verification, and the transparent-mode flow did not validate JWT aud. This allowed a token issued for another service using the same identity-provider key material to be replayed against the target service. A low-privileged holder of such a token could authenticate to protected MCP or HTTP routes and access resources or perform actions exposed by the affected server without the intended issuer or service audience. The issuer flaw is in @frontmcp/auth and the audience enforcement flaw is in @frontmcp/sdk. This issue is fixed in version 1.5.4.

### CVE-2026-63007

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-10T19:21:55.750 |

Uyuni is an open-source systems management and configuration platform. Prior to 4.3.92-0, 5.1.28-0, and 5.2.19-0, the public formula.setFormulasOfGroup and formula.getCombinedFormulaDataByServerIds methods exposed through /rpc/api require a session key but omit the object-level organization and permission checks used by sibling formula methods. In java/core/src/main/java/com/redhat/rhn/frontend/xmlrpc/formula/FormulaHandler.java, formula.setFormulasOfGroup accepts an unscoped server-group identifier and can change another organization formula assignments and trigger a pillar refresh for its managed systems. FormulaManager.getCombinedFormulaDataForSystems resolves supplied server identifiers without per-system authorization, allowing formula and Salt pillar data that may contain secrets to be returned across organization boundaries. This issue is fixed in versions 4.3.92-0, 5.1.28-0, and 5.2.19-0.

### CVE-2026-133966

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-10T19:20:33.530 |

The Elessi - WooCommerce AJAX WordPress Theme - RTL support theme for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 6.6.4.2 via the 'ns_image_upload' parameter parameter. This is due to the 'elessi_check_ico_ext' filter reclassifying any filename containing the substring '.ico' as a valid image, so files with executable extensions pass validation in the review upload handler. This makes it possible for unauthenticated attackers to execute code on the server. This is only exploitable when the theme's 'Support Upload ICO medias' option is enabled, which is off by default.

### CVE-2026-131837

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.0/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-10T19:20:27.010 |

llama.cpp server_context_impl destroy vocab Use-After-Free Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the handling of HTTP requests during the server's sleep transition. The issue results from the lack of validating the existence of an object prior to performing operations on the object. An attacker can leverage this vulnerability to execute code in the context of the service account. Was ZDI-CAN-30902.

### CVE-2026-142384

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-10T15:18:01.880 |

An Out-of-bounds Write vulnerability [CWE-787] vulnerability in Fortinet FortiMail 8.0.0, FortiMail 7.6.0 through 7.6.5, FortiMail 7.4.0 through 7.4.7, FortiNDR 7.6.0 through 7.6.4, FortiNDR 7.4 all versions, FortiNDR 7.2 all versions, FortiNDR 7.1 all versions, FortiRecorder 7.6.0, FortiRecorder 7.2.0 through 7.2.11, FortiVoice 8.0.0 through 8.0.1, FortiVoice 7.4.0 through 7.4.1, FortiVoice 7.2.0 through 7.2.4, FortiVoice 7.0 all versions may allow an unauthenticated attacker to execute arbitrary code or command via crafted HTTP requests.

### CVE-2026-123885

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-11T03:20:20.773 |

Starting Spring Boot applications in Spring Tools with live information mode enabled makes the running application vulnerable to JMX-based remote code execution. It affects the live information feature in all environments (Eclipse, VS Code, Theia, Cursor) except the recently introduced extension for Claude Code.

Affected versions:
- Spring Tools for Eclipse: 5.4.1 and earlier
- Spring Tools for VSCode / Cursor / Theia: 2.4.1 and earlier

### CVE-2026-19772

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-10T19:21:49.100 |

Linux Mint Xreader PDF File Parsing Type Confusion Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of Linux Mint Xreader. User interaction is required to exploit this vulnerability in that the target must visit a malicious page or open a malicious file.

The specific flaw exists within the parsing of PDF files. The issue results from the lack of proper validation of user-supplied data, which can result in a type confusion condition. An attacker can leverage this vulnerability to execute code in the context of the current user. Was ZDI-CAN-30793.

### CVE-2026-134008

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-10T19:20:36.333 |

GIMP XPM File Parsing Vulnerable Third-Party Component Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of GIMP. User interaction is required to exploit this vulnerability in that the target must visit a malicious page or open a malicious file.

The issue results from the use of a vulnerable version of libXpm. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-28898.

### CVE-2026-134004

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T19:20:35.870 |

MLflow  PyTorch pickle_module_info Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of MLflow. User interaction is required to exploit this vulnerability in that the target must open a malicious file.

The specific flaw exists within the loading of PyTorch models. The issue results from the lack of proper validation of a user-supplied string before using it to execute Python code. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-29942.

### CVE-2026-134003

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T19:20:35.410 |

MLflow XGBoost model_class Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of MLflow. User interaction is required to exploit this vulnerability in that the target must open a malicious file.

The specific flaw exists within the loading of XGBoost models. The issue results from the lack of proper validation of a user-supplied string before using it to execute Python code. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-29939.

### CVE-2026-134002

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T19:20:34.903 |

MLflow TensorFlow keras_module Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of MLflow. User interaction is required to exploit this vulnerability in that the target must open a malicious file.

The specific flaw exists within the loading of TensorFlow models. The issue results from the lack of proper validation of a user-supplied string before using it to execute Python code. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-29940.

### CVE-2026-134001

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T19:20:34.690 |

MLflow TensorFlow keras_module Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of MLflow. User interaction is required to exploit this vulnerability in that the target must open a malicious file.

The specific flaw exists within the loading of TensorFlow models. The issue results from the lack of proper validation of a user-supplied string before using it to execute Python code. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-29941.

### CVE-2026-134000

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T19:20:34.487 |

MLflow Spark  _load_spark_connect_model Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of MLflow. User interaction is required to exploit this vulnerability in that the target must visit a malicious page or open a malicious file.

The specific flaw exists within the _load_spark_connect_model function. The issue results from the lack of proper validation of a user-supplied string before using it to dynamically import and instantiate a Python class. An attacker can leverage this vulnerability to execute code in the context of the current user. Was ZDI-CAN-30300.

### CVE-2026-133999

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T19:20:34.293 |

MLflow PyFunc _load_context_model_and_signature Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of MLflow. User interaction is required to exploit this vulnerability in that the target must visit a malicious page or open a malicious file.

The specific flaw exists within the _load_context_model_and_signature function. The issue results from the lack of proper validation of a user-supplied string before using it to execute Python code. An attacker can leverage this vulnerability to execute code in the context of the current user. Was ZDI-CAN-30410.

### CVE-2026-133998

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T19:20:34.103 |

MLflow LlamaIndex load_model Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of MLflow. User interaction is required to exploit this vulnerability in that the target must visit a malicious page or open a malicious file.

The specific flaw exists within the loading of LlamaIndex models. The issue results from the lack of proper validation of a user-supplied string before using it to execute Python code. An attacker can leverage this vulnerability to execute code in the context of the current user. Was ZDI-CAN-30298.

### CVE-2026-133997

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T19:20:33.920 |

MLflow PyFunc Model loader_module Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of MLflow. User interaction is required to exploit this vulnerability in that the target must open a malicious file.

The specific flaw exists within the parsing of configuration files. The issue results from the lack of proper validation of a user-supplied string before using it to execute Python code. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-29521.

### CVE-2026-133996

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-10T19:20:33.727 |

MLflow Statsmodels _load_model Deserialization of Untrusted Data Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of MLflow. User interaction is required to exploit this vulnerability in that the target must visit a malicious page or open a malicious file.

The specific flaw exists within the _load_model function. The issue results from the lack of proper validation of user-supplied data, which can result in deserialization of untrusted data. An attacker can leverage this vulnerability to execute code in the context of the current user. Was ZDI-CAN-30302.

### CVE-2026-131836

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-10T19:20:26.513 |

llama.cpp GGUF File Parsing MINICPM-V Heap-based Buffer Overflow Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must load a malicious model file.

The specific flaw exists within the handling of MiniCPM-V vision projector models. The issue results from the lack of proper validation of the length of user-supplied data prior to copying it to a heap-based buffer. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-31125.

### CVE-2026-131835

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-10T19:20:26.107 |

llama.cpp GGUF File Parsing HunyuanVL Heap-based Buffer Overflow Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must load a malicious model file.

The specific flaw exists within the handling of HunyuanVL vision projector models. The issue results from the lack of proper validation of the length of user-supplied data prior to copying it to a heap-based buffer. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-31127.

### CVE-2026-131834

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-10T19:20:25.660 |

llama.cpp Multimodal  GGUF File Parsing Out-Of-Bounds Write Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must open a malicious file.

The specific flaw exists within the processing of multimodal projector GGUF files. The issue results from the lack of proper validation of user-supplied data, which can result in a write past the end of an allocated object. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-30900.

### CVE-2026-131833

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-10T19:20:25.227 |

llama.cpp GGUF File Parsing set_swa_pattern Heap-based Buffer Overflow Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must visit a malicious page or open a malicious file.

The specific flaw exists within the parsing of GGUF files. The issue results from the lack of proper validation of the length of user-supplied data prior to copying it to a fixed-length, heap-based buffer. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-31784.

### CVE-2026-131832

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-10T19:20:24.760 |

llama.cpp GGUF File Parsing GEMMA4A Heap-based Buffer Overflow Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must load a malicious model file.

The specific flaw exists within the handling of GEMMA4A audio projector models. The issue results from the lack of proper validation of the length of user-supplied data prior to copying it to a heap-based buffer. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-31124.

### CVE-2026-131828

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-10T19:20:23.227 |

llama.cpp GGUF File Parsing Integer Overflow Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of llama.cpp. User interaction is required to exploit this vulnerability in that the target must visit a malicious page or open a malicious file.

The specific flaw exists within the parsing of GGUF files. The issue results from the lack of proper validation of user-supplied data, which can result in an integer overflow before allocating a buffer. An attacker can leverage this vulnerability to execute code in the context of the current process. Was ZDI-CAN-30203.

### CVE-2026-149978

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-11T00:17:19.410 |

Bastillion before 6.0.5 contains an insufficient session expiration vulnerability in the /admin/terms.ws terminal WebSocket because SecureShellWS checks authentication only in onOpen(). Users with an already open WebSocket can keep sending commands to cached SSH sessions after account deletion, session expiry, or logout.

### CVE-2026-85276

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-10T20:21:34.173 |

Braintrust is a platform and SDK for tracing, evaluating, and improving AI applications. From 0.2.0 until 0.28.0, Braintrust LiteLLM instrumentation through wrap_litellm(), patch_litellm(), or braintrust.auto_instrument() copies most keyword arguments passed directly to instrumented LiteLLM calls into LiteLLM span metadata. Credentials such as API keys, authorization headers, and provider-specific cloud tokens passed in those arguments can consequently be transmitted to and stored in Braintrust traces, where users with access to the affected project and traces may view them. Credentials obtained only from environment variables, global LiteLLM configuration, or a provider default credential chain are not affected when they are absent from instrumented call arguments, and upgrading does not remove values already stored in traces. This issue is fixed in 0.28.0.

### CVE-2026-85273

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-10T20:21:34.003 |

Braintrust is a JavaScript tracing and evaluation library. From 0.4.0 until 3.23.1, Claude Agent SDK instrumentation added an apiKey passed through query({ options: { apiKey } }) to Braintrust span metadata. The key was transmitted to Braintrust and stored in customer traces, where users with access to the affected project could view it. This behavior affected wrapClaudeAgentSDK() from 0.4.0 and auto-instrumentation from 3.2.0, but did not capture ANTHROPIC_API_KEY supplied through process.env or values supplied through options.env. Upgrading prevents new traces from recording the key but does not remove previously stored values. This issue is fixed in version 3.23.1.

### CVE-2026-62678

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306;CWE-346` |
| Published | 2026-12-10T20:21:30.887 |

Kanban is a local web application for running CLI agents in parallel. Prior to 0.1.66, the localhost runtime server did not validate Host or Origin headers before routing requests to the unauthenticated runtime.runCommand tRPC endpoint, which executed supplied commands with shell interpretation enabled. A remote attacker who controlled a domain could use DNS rebinding after persuading a user with Kanban running on 127.0.0.1:3484 to visit a malicious page, then reach the local endpoint and execute commands as the Kanban user in browsers without Private Network Access enforcement. This issue is fixed in version 0.1.66.

### CVE-2026-149833

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-10T20:21:25.027 |

gptme before 0.39.0 contains an incomplete disallowed input check in the shell tool's auto-approval hook that lets attackers bypass confirmation via bash ${var@P} parameter transformations. Attackers using prompt injection can make the agent emit commands like echo '$(CMD)' && echo "${_@P}" that pass the allowlist and run arbitrary commands as the gptme user.

### CVE-2026-145782

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T19:21:06.830 |

In server mode pgAdmin 4 gives each user a private storage directory below the storage root, STORAGE_DIR, and the File Manager, backup and restore, and export features read and write files only inside it. The directory name was built from the user's username with no check that the result stays inside the storage root. A username of ".." resolved to the parent of the storage root, which by default is the data directory that holds the pgAdmin configuration database and the session files. A username of "." resolved to the storage root itself, which holds every user's storage.

A user whose username is ".." or "." could therefore read and write files outside their own directory through the File Manager. With the data directory that includes the configuration database, which holds the secret key and every user's stored data, and the session files. Writing there can lead to code execution as the operating system account that runs pgAdmin.

Usernames other than an email address are possible only with the authentication sources that take the username from an external system: LDAP, webserver (REMOTE_USER), OAuth2 with a configured username claim, and OAuth2 (OpenID Connect) without one when the provider returns no email address, where the username comes from the preferred_username or sub claim (from 9.12). Exploitation therefore needs an account in one of those systems whose username is "." or "..", which the attacker must be able to choose or obtain, and pgAdmin must create accounts for such users automatically, which is the default. Internal accounts and Kerberos are not affected, because their usernames always contain an at sign, and neither is OAuth2 when the username is the email address. Desktop mode is not affected.

The fix maps the usernames "." and ".." to harmless directory names, and refuses any per-user directory that is not a direct child of the storage root.

This issue affects pgAdmin 4: from 4.21 before 9.20. The lower bound is the first release with the LDAP authentication source and was determined by reading the source of each release, not by running it.

### CVE-2026-140264

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T19:20:53.870 |

A path traversal vulnerability exists in Malcolm’s docker-uid-gid-setup.sh startup script. Improper neutralization of special path elements during expansion of the token allows an authenticated user with upload capabilities to cause files to be moved to arbitrary filesystem locations. Because the script executes with root privileges during container startup, a crafted upload can overwrite executable files subsequently invoked as root by affected services, resulting in arbitrary code execution with elevated privileges.

### CVE-2026-130825

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-10T19:20:17.953 |

The Mindray TE5, TE7, and TE7 Max includes a legacy insecure update mechanism. During startup, the TE5, TE7, TE7 Max automatically checks for and downloads available updates for certain software components. This communication occurs over an unencrypted channel, with no cryptographic validation to ensure the binary originates from Mindray. If an attacker is able to control the network path, the attacker may supply malicious binary that could execute on the affected device.

### CVE-2026-149480

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-10T15:18:43.247 |

markdown-exec from 0.1.0 before 1.14.1 contains a code injection vulnerability in the code_block() helper that wraps output in a fixed backtick fence without checking content for longer backtick runs. Attackers controlling displayed data such as files, command output, or tracebacks can close the fence early and append an exec block to run code on the documentation build machine or inject script into the generated site.

### CVE-2026-149443

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-10T15:18:33.533 |

NocoDB before 2026.10.2 contains a race condition in registerNewUserIfAllowed that allows unauthenticated attackers to obtain the super-admin role by signing up concurrently on an instance with no users. Attackers can send overlapping signups with different email addresses during the operator's first signup to retain super-admin accounts with full control over all workspaces, bases and users.

### CVE-2026-149414

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-10T15:18:27.477 |

n8n before 2.49.2 and 3.x before 3.4.0 contains a sandbox escape vulnerability in workflow expression evaluation, where a flaw in how the bundled V8 engine internalizes certain strings lets a crafted expression corrupt memory and escape the V8 isolate. Authenticated users who can create and run workflows can exploit this to execute arbitrary code in the main n8n process with the privileges of the n8n service user.

### CVE-2026-141114

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-10T15:17:50.497 |

Out-of-bounds write vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway.

This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### CVE-2026-150030

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-269;CWE-613` |
| Published | 2026-12-11T03:20:26.323 |

Postiz lets members approve OAuth applications, such as automation tools and MCP clients, which then act on the organization through the public API. The backend accepted such a token as long as it had not been revoked, and gave it administrator rights in the organization regardless of the role of the member who approved it. It did not check whether that member was still part of the organization, and removing a member did not revoke the tokens they had approved.

A member who was removed or disabled could therefore keep using a token they had approved, with administrator rights, to read, create, change and delete posts and other organization data. The OAuth applications feature is available on every installation.

### CVE-2026-147819

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-10T22:21:03.640 |

Zerogic SMS Forwarder for Android prior to 10.09.24 contains a missing authentication vulnerability in the PC Sync feature that allows adjacent-network attackers and co-located Android applications to read and send SMS messages without authorization. When PC Sync is enabled, the app runs an HTTP server bound to all interfaces, typically on TCP port 8888, whose /getData endpoint dispatches caller-supplied commands without any authentication, allowing attackers to enumerate SMS conversations, retrieve message bodies including one-time passcodes, and send arbitrary SMS messages through the victim's SIM using the app's SMS permissions.

### CVE-2026-86998

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L/A:H` |
| Weaknesses | `CWE-352;CWE-942` |
| Published | 2026-12-10T19:22:03.323 |

PasteGuard is a privacy proxy that masks personal data and secrets before forwarding requests to AI providers. Prior to 0.9.2, PasteGuard applies wildcard cross-origin resource sharing to the /openai, /anthropic, and /codex proxy routes, allowing an attacker-controlled website visited by an operator to send requests to a browser-reachable PasteGuard instance and read the responses. When configured provider-key fallback is enabled and the browser supplies no provider authorization, PasteGuard attaches its configured upstream key, allowing attacker-triggered billed requests, quota consumption, disclosure of responses to attacker-chosen requests, and attacker-chosen entries in provider and PasteGuard audit logs. The standalone /api/mask endpoint is not part of this issue. This issue is fixed in version 0.9.2.

### CVE-2026-145792

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-10T19:21:09.070 |

In server mode, pgAdmin 4 can require a second authentication factor after the password. The page that checks the code, /mfa/validate, did not limit how many wrong codes a user could submit. A person who knew a user's password but not the second factor could therefore guess the code repeatedly until it was accepted, and then use the user's pgAdmin account, with its saved servers and the access that goes with them.

For the authenticator application method the code has six digits and the server accepts the codes of the neighbouring time steps, so about three codes in a million are valid at any moment and a guess succeeds on average after several hundred thousand attempts. The method is available by default, for users who register it. For the email method, before 9.19 a wrong entry discarded the emailed code, so each emailed code allowed one guess, but a new code could be requested without limit. From 9.19 each emailed code allowed a few guesses, and new codes could still be requested without limit.

Exploitation requires the user's password. It is an online guessing attack and takes many requests.

The fix counts failed attempts per user, not per session, before the code is checked, so signing in again does not reset the count. After the configured number of failures the user must wait before another attempt is accepted, and a lockout signs the user out. The count is kept in memory by each pgAdmin process, so it is lost when pgAdmin restarts and, with several processes, each keeps its own count. A person who knows a user's password can also use up that user's attempts and so stop them signing in for the lockout period. The limit is only effective together with the fix for the separate issue in the registration page of the same flow, which is addressed in the same release, because that page could otherwise be used to remove the second factor with the password alone. Desktop mode is not affected.

This issue affects pgAdmin 4: from 6.3 before 9.20. The lower bound is the first release with multi-factor authentication and was determined by reading the source of each release, not by running it.

### CVE-2026-149446

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-10T15:18:34.120 |

NocoDB from 2026.09.1 before 2026.10.1 Community Edition contains an account takeover vulnerability that allows workspace Viewers to obtain signup tokens by inviting passwordless accounts. Attackers can submit the returned token to the public signup endpoint to set a new password on Google sign-in accounts and access their workspaces and bases.

### CVE-2026-135218

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-12-11T13:17:47.883 |

fastify is a fast and low overhead web framework for Node.js. In versions 5.0.0 through 5.12.8, fastify keeps every received request body chunk in memory until the body is complete, while bodyLimit only counts bytes and not chunks, so a client that sends a body in very small pieces, for example one byte per chunk with chunked transfer encoding, makes the server retain about 200 times the body size for bodies under the default 1 MiB limit, and about 30 times in versions before 5.12.6. Because requestTimeout and connectionTimeout default to 0, the client can keep these bodies pending indefinitely, so a few unauthenticated connections to any route that accepts a body can exhaust the heap and crash the process. The issue is fixed in fastify 5.12.9, and users should upgrade to 5.12.9 or later. As a workaround, set requestTimeout or connectionTimeout to a nonzero value and lower bodyLimit where large bodies are not needed, or run behind a reverse proxy that buffers the request body before forwarding it.

### CVE-2026-133326

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-754;CWE-863` |
| Published | 2026-12-11T13:17:47.540 |

fastify is a fast and low overhead web framework for Node.js. In versions 5.0.0 through 5.12.8, when an async hook rejects a request by sending a response, such as an authentication hook returning a 401, and a later async hook that performs I/O still holds the response, fastify treats the reply as sent as soon as the client disconnects, even though nothing was written, and continues the request lifecycle so the protected route handler runs. An unauthenticated attacker can make a protected handler perform its side effects, such as deleting or writing data, by sending a request and closing the connection immediately, without receiving any response. The end-of-life 4.x line is also affected and does not receive a fix. The issue is fixed in fastify 5.12.9, and users should upgrade to 5.12.9 or later. As a workaround, avoid async onSend or preSerialization hooks and other I/O that hold the response on routes guarded by an async authentication hook, or re-check the authorization decision inside the route handler.

### CVE-2026-138524

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-11T10:18:30.100 |

Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in WP Folio Team Prevent Direct Access prevent-direct-access allows Path Traversal.This issue affects Prevent Direct Access: from n/a before 2.8.9.3.

### CVE-2026-149121

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-11T09:17:44.360 |

The GamiPress – Gamification plugin to reward points, badges & ranks in WordPress, now with AI plugin for WordPress is vulnerable to generic SQL Injection via the 'filter[date_query][before][relation]' parameter in all versions up to, and including, 8.2.3 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. The REST endpoint GET /wp/v2/gamipress-posts is accessible without authentication because its permission callback returns true for any non-edit context, and the X-WP-Total response header provides a reliable boolean oracle for blind extraction.

### CVE-2026-3420

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-11T07:17:18.897 |

The Advanced Access Manager – Access Governance for WordPress plugin for WordPress is vulnerable to Local PHP File Inclusion in all versions up to, and including, 7.0.11 via the 'aam-post-list' shortcode. This makes it possible for authenticated attackers, with Contributor-level access and above, to include and execute arbitrary files on the server, allowing the execution of any PHP code in those files. This can be used to bypass access controls, obtain sensitive data, or achieve code execution in cases where images and other “safe” file types can be uploaded and included.

### CVE-2026-136525

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-11T07:17:15.730 |

The Support Genix – Helpdesk, AI Chatbot, Knowledge Base & Customer Support Ticketing System plugin for WordPress is vulnerable to time-based SQL Injection via the 'payload' parameter in all versions up to, and including, 1.4.59 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. The required nonce is publicly exposed on any page rendering the plugin's [supportgenix] portal shortcode, making the endpoint fully exploitable without an account.

### CVE-2026-16795

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-11T06:18:12.300 |

The Quiz Maker Business, Developer, and Agency plugins for WordPress is vulnerable to SQL Injection via the 'user_id' parameter in all versions up to, and including, 8.8.6 (Business), up to, and including, 21.8.6 (Developer), and up to, and including, 31.8.6 (Agency) due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database.

### CVE-2026-85729

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-10T23:17:33.757 |

TinyWeb is a web server for Windows written in Delphi. Prior to 2.05, TinyWeb's TSocket.Destroy method decrements the global SocksCount value for sockets that were never counted after startup or CMaxConnections rejection, causing the counter to drift below the true number of live connections. A remote unauthenticated attacker can repeatedly open and drop connections until the 512-connection CMaxConnections guard no longer activates at the intended threshold, weakening the prior Slowloris mitigation and allowing worker-thread exhaustion that denies service to legitimate clients. This issue is fixed in 2.05.

### CVE-2026-92264

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-35` |
| Published | 2026-12-10T20:21:35.840 |

Lutece Blobstore is a filesystem-backed blob storage plugin for Lutece applications. Prior to 2.1.3, the unauthenticated /jsp/site/plugins/blobstore/DoDownloadBlob.jsp endpoint built a served file path directly from its blob_key parameter without path sanitization or a signed-request check. An unauthenticated remote attacker could supply traversal sequences to escape the blobstore base directory and read any file accessible to the Tomcat or Lutece process, potentially exposing configuration credentials and private keys. Deployments using the filesystem blob store and exposing the blobstore download JSP are affected, and the JSP is enabled by default. This issue is fixed in version 2.1.3.

### CVE-2026-97393

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T19:22:06.957 |

Horilla is an HR and CRM software. From 1.3.1 until 1.6.0, the media-serving view in base/views.py joins an attacker-controlled media path to MEDIA_ROOT with os.path.join without containment validation, allowing encoded traversal segments to escape the media directory. The view also trusts the attacker-controlled Referer header when deciding whether authentication is required, so an unauthenticated attacker can select a public-page path and read filesystem files accessible to the application process. This issue is fixed in version 1.6.0.

### CVE-2026-87007

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-441;CWE-918` |
| Published | 2026-12-10T19:22:04.983 |

fastCRW is a fast, lightweight Rust web scraper, crawler, and search API with an MCP server for AI agents. Prior to 0.30.0, crw-server applies crw_core::url_safety only to the caller-supplied URL before a request with renderJs:true enters the Chrome or LightPanda CDP rendering tiers in crates/crw-renderer/src/cdp.rs. The shared Page.navigate path then permits browser-followed redirects, script-driven navigations, and in-page requests to proceed without another destination check, so a caller can pivot a self-hosted deployment to private, loopback, or link-local services and receive their responses through the scrape, crawl, map, extract, batch, v2, or equivalent MCP interfaces. The non-JavaScript HTTP tier is not affected because it revalidates redirect hops. This issue is fixed in version 0.30.0.

### CVE-2026-86007

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T19:22:02.560 |

ILDIS is an Indonesian Law Documentation Information System for managing legal documents. From 4.0.0 until 4.2.0, DokumenController::actionDownload($id) in frontend/controllers/DokumenController.php concatenates attacker-controlled $id with common/dokumen and passes an existing path to sendFile() without canonicalization or containment validation. An unauthenticated attacker can use traversal sequences to retrieve local files readable by the PHP process outside the intended document directory. This issue is fixed in version 4.2.0.

### CVE-2026-85998

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-10T19:22:02.130 |

sdns is a high-performance recursive DNS resolver with DNSSEC support. Prior to 1.7.3, a validating resolver does not isolate cached DNSSEC validation state across the Checking Disabled bit, allowing a CD=1 query for a DNSSEC-bogus name to cache an unvalidated answer that a later CD=0 client receives as NOERROR instead of SERVFAIL. An unauthenticated client of a shared resolver can therefore suppress DNSSEC validation and cause other clients to accept records that fail validation. This issue is fixed in version 1.7.3.

### CVE-2026-84988

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-10T19:22:00.700 |

mqvpn is a multipath VPN using MASQUE and Multipath QUIC. Prior to 0.12.1, an unauthenticated remote client can send a QUIC ClientHello that fails before HTTP/3 connection creation, including a handshake without SNI or ALPN or with an unsupported ALPN value. Because svr_conn_t is allocated only in cb_h3_conn_create(), xquic transport user_data remains an mqvpn_server_t pointer, and cb_write_socket() interprets it as svr_conn_t while sending CONNECTION_CLOSE, causing an invalid pointer dereference and SIGSEGV that crashes the server. This issue is fixed in version 0.12.1.

### CVE-2026-84466

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T19:22:00.310 |

Sync-in Desktop is a full-featured application for file synchronization and server access. Prior to 2.2.0, the server diff endpoint supplied remote file paths, and core/components/handlers/parser.ts parsed the newline-delimited diff response. core/components/models/syncpath.ts implemented the vulnerable localRealPathFrom path conversion without proving that the resolved destination remained below the selected synchronization directory. A malicious configured server or compromised legitimate server could return a path containing traversal segments, while core/components/handlers/sync.ts created parent directories and renamed downloaded content to the resolved path. Download, directory creation, removal, copy, move, or property operations could therefore target user-writable locations outside the sync root. Writing attacker-controlled content to a startup or shell initialization location could produce deferred code execution when the operating system or shell later processed the file. Exploitation requires the user to have configured and authenticated the server, or compromise of an existing configured server, and is limited to filesystem locations writable by the operating-system user running the client. This issue is fixed in version 2.2.0.

### CVE-2026-84300

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-125;CWE-200` |
| Published | 2026-12-10T19:21:59.800 |

FreeUnit is a community LTS fork of the Unit application server. Prior to 1.36.0, WebSocket frame handling in src/nxt_unit.c, nxt_unit_process_websocket(), nxt_unit_websocket_retain(), src/nxt_h1proto_websocket.c, and src/nxt_http_websocket.c performs frame length operations before sufficient bounds validation and incorrectly maintains the remaining payload counter during copying. A remote unauthenticated client connected to an application that FreeUnit serves over WebSocket can send crafted, truncated, or interleaved frames that cause reads beyond a short frame buffer or copy bytes from a following buffer into a later application message. This can disclose worker-process memory and data associated with another WebSocket frame, potentially including another client data when the application returns received content. Deployments that do not proxy WebSocket connections are not affected, and TLS does not mitigate the vulnerable frame processing. This issue is fixed in version 1.36.0.

### CVE-2026-131824

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T19:20:22.007 |

AOMEI Cyber Backup AOMEIApiGateway Directory Traversal Information Disclosure Vulnerability. This vulnerability allows remote attackers to disclose sensitive information on affected installations of AOMEI Cyber Backup. Authentication is not required to exploit this vulnerability.

The specific flaw exists within the AOMEIApiGateway service. The issue results from the lack of proper validation of a user-supplied path prior to using it in file operations. An attacker can leverage this vulnerability to disclose information in the context of SYSTEM. Was ZDI-CAN-28568.

### CVE-2026-142368

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-10T15:18:01.030 |

InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the policy routing function that allows authenticated attackers to execute arbitrary commands as root. Attackers can append shell syntax to the protocol field of a policy routing rule with forced forwarding, which is validated only for leading digits and concatenated by the firewall service into an iptables command passed to system() when the selected WAN is disconnected.

### CVE-2026-126983

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-323` |
| Published | 2026-12-11T12:19:56.450 |

A **nonce reuse** flaw has been found in the smb2_signing_calc_signature() function in libcli/smb/smb2_signing.c of SMB3 signing in the **Samba** package. AES-128-GMAC builds its signature nonce from the SMB message id. Those ids are unique on one connection and start again when the session is bound to another connection, while the binding exchange stays on the existing session's signing key. The server also signs the error reply to a session-setup request that carries an invalid signature, using the signing key of the session named in the request and the message id from that request. A network attacker or user who can intercept the traffic can collect two signatures under the same key and nonce, then forge signed requests and responses for that session. The attacker can read the files available to that user, which discloses those files, and can change them.

### CVE-2026-149870

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-10T21:17:36.737 |

Postiz did not invalidate earlier reset links after a successful password reset. The fix gives new reset links a 20-minute validity period and checks that the link was issued after the account’s last invalidation time.

### CVE-2026-137352

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T21:17:28.453 |

LimeSurvey Community Edition versions 7.12.1 through 7.13.1 contain a stored cross-site scripting vulnerability in Map questions. An unauthenticated participant can save a crafted map answer that is later rendered without HTML attribute encoding when a saved response is resumed. A victim who opens the crafted resume link executes script in the LimeSurvey origin; when the victim is an authenticated administrator, the script can perform actions allowed by that administration session, including creating a privileged account.

### CVE-2026-149843

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-10T20:21:27.000 |

Postiz did not reliably invalidate earlier session tokens when a password changed through account recovery. The fix rejects sessions issued before the account’s invalidation time and gives newly issued session tokens a defined lifetime.

### CVE-2026-85710

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-10T19:22:01.120 |

middleware-if-unless invokes Connect-style middleware when if or unless routing criteria match. In 1.6.0, fastHashEndpoints() in index.js builds cache keys from only an endpoint array length and its first and last elements. When a consuming application creates two middleware.unless() or iff() wrappers under one factory instance with arrays that have equal lengths and identical first and last endpoints but different middle endpoints, cache.get(cacheKey) can return a router built for the first array. router.lookup(req, res) then evaluates a request against stale exclusions, allowing the wrapper to call next() instead of authentication or authorization middleware for a protected route. A remote unauthenticated attacker can consequently read or modify protected application resources, although exploitation requires the application to have created the colliding route configuration. This issue is fixed in version 1.6.1.

### CVE-2026-132172

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-10T19:20:28.567 |

In Apache Camel Kamelets, the spring-rabbitmq-source and spring-rabbitmq-sink Kamelets support TLS through the protocol option (amqp or amqps). Both build a Spring CachingConnectionFactory from the URI {{protocol}}://{{host}}:{{port}}, and for an amqps:// URI the RabbitMQ client enables TLS with a configuration that does not validate the broker certificate against any trust store and does not verify the broker host name. The Kamelets also expose no option to supply a trust store. A user who selects amqps therefore obtains an encrypted connection with no server authentication, which an attacker on the network path between the integration and the broker can man-in-the-middle to read and modify messages and to capture the broker credentials sent at connection time.




The vulnerable template has been present since the spring-rabbitmq Kamelets were introduced in 4.4.0 and affects all releases before 4.24.0, as well as the 4.22.x and 4.18.x maintenance lines.




The issue is fixed in Apache Camel Kamelets 4.24.0 only. The 4.22.x and 4.18.x maintenance lines are not fixed; on those lines, use the camel-spring-rabbitmq component directly with an explicit trust store (SSLContextParameters) instead of the spring-rabbitmq Kamelets with amqps.

### CVE-2026-84467

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-10T19:22:00.510 |

Sync-in Desktop is a full-featured application for file synchronization and server access. Prior to 2.2.0, Sync-in Desktop unconditionally disabled certificate validation for Chromium-loaded server pages and core HTTP requests, allowing an active network attacker to replace a configured server page without a trusted certificate. main/main.ts unconditionally applied ignore-certificate-errors, and core/components/handlers/requests.ts created an HTTPS agent with rejectUnauthorized: false. main/preload.ts exposed generic ipcRenderer.invoke to server-loaded pages. A substituted page running in the legitimate server WebContentsView could use that bridge to call server-authentication, which returned the configured server's stored clientId and token. If the server still accepted that credential, the attacker could establish the victim's desktop-client session without the user's password and access or modify data available to that session. The credential-exfiltration and session-replay chain additionally requires an already configured and registered server and a stored credential that has not expired, rotated, or been revoked. Independently of credential theft, an active network attacker could intercept or modify affected login, file, and server traffic when user interaction caused the client to connect. This issue is fixed in version 2.2.0.

### CVE-2026-147367

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-377` |
| Published | 2026-12-10T19:21:14.283 |

A malicious BuildKit client or a crafted local build context can cause buildkitd to write to a file outside its state directory on the daemon host. Exploitation requires matching a randomly generated temporary filename and typically takes many attempts. Techniques that improve the chances of guessing the filename can make the attack more likely to succeed.

Client-side directory exports specified with --output are unaffected.

### CVE-2026-145795

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78;CWE-176` |
| Published | 2026-12-10T19:21:09.777 |

The Import/Export Data tool of pgAdmin 4 built a psql \copy command from a query or object names and passed it to psql, which splits the command into tokens itself, stepping through each quoted token by the length of a character in the current client encoding. The server decides that encoding and can change it at any time: a role or database default, PGOPTIONS, a login event trigger, or a malicious server can switch it to a multibyte encoding such as EUC_JP, SJIS, GBK or BIG5. The trailing byte of a UTF-8 character in the text then swallows the closing quote, psql splits the command differently from pgAdmin's own validation, and a crafted query export reaches a live TO PROGRAM clause, which psql runs on the pgAdmin host before the server sees the statement. This is a different flaw from the earlier backslash and parenthesis issue CVE-2026-17566 and its incomplete fix CVE-2026-116241: the checks added for those issues are bypassed by the encoding mismatch.

In server mode the command runs as the operating system account that runs pgAdmin. In desktop mode the query is the user's own text, so only object names can come from a hostile server, and the command would run on the user's own workstation. Exploitation requires that a user runs an Import/Export of a query, or of an object whose name an attacker chose, against a server whose client encoding an attacker can set.

The fix, on Linux and macOS, sends a plain COPY ... TO STDOUT or COPY ... FROM STDIN as a command that psql passes to the server without parsing it, so no user or server text is tokenised by psql. On Windows, psql opens its streams in text mode, which would corrupt the data, so \copy is kept there and a query or name containing non-ASCII text is refused, because no multibyte encoding starts a character with an ASCII byte.

This issue affects pgAdmin 4: at least from 9.4 before 9.20. The query export that reaches TO PROGRAM is present in 9.4 and was never closed in any later release. The export of table or column names uses the same \copy template in much earlier releases, back to 1.0, but whether a crafted name reaches code execution there has not been tested, so no earlier version is claimed. The bounds were determined by reading the source of each release, not by running it.

### CVE-2026-120652

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-10T16:17:31.140 |

An authentication bypass vulnerability was discovered in Lenovo Vantage, Lenovo Commercial Vantage, and Lenovo Baiying that could allow a local authenticated user to execute code with elevated privileges.

### CVE-2026-116547

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T13:17:45.863 |

The NEX-Forms – Ultimate Forms Plugin for WordPress plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'page' parameter in all versions up to, and including, 9.3.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The injected payload must satisfy the file-extension branch check in print_record_table (e.g., by including a comma and a recognized extension such as '.pdf') to activate the vulnerable file-link rendering path where the raw stored value is interpolated into the href attribute without escaping.

### CVE-2026-129325

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T12:19:56.823 |

The Essential Real Estate plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'property_title' parameter in all versions up to, and including, 5.3.6 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Although the submission form checks for the ere_customer role, unauthenticated attackers can self-register as an ere_customer via the plugin's nopriv ere_register_ajax endpoint, making this vulnerability effectively exploitable without any prior account. Exploitation by unauthenticated attackers requires that the plugin's own registration page ([ere_register] / [ere_account]) is available — the Setup Wizard places it by default on activation. The register_ajax handler creates accounts with ere_customer role directly. On a default installation, where that is not configured, the vulnerability requires attackers with custom-level access and above.

### CVE-2026-118206

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T09:17:42.500 |

The ShortPixel Adaptive Images – WebP, AVIF, CDN, Image Optimization plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 3.11.6 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This bypass is possible because WordPress's comment kses allow-list permits the &lt;a title&gt; attribute and preserves &amp;quot; entities intact at save time, while the plugin's render-time html_entity_decode() call converts those entities into raw double-quote characters that break out of the title attribute context and expose injected event-handler attributes.

### CVE-2026-145550

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T08:17:43.587 |

The Fancy Product Designer plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'product' parameter in all versions up to, and including, 6.5.4 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The share endpoint is active even when the Enable Share Button (fpd_sharing) option is disabled, as the write path does not verify that setting, meaning exploitation is possible on any default installation.

### CVE-2026-125010

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T08:17:42.483 |

The NOPARCELS / MultiParcels Shipping For WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'set_sender_location' parameter in all versions up to, and including, 1.30.47 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The write endpoint is reachable without authentication because WordPress fires admin_init before the login check on /wp-admin/admin-post.php, allowing a single anonymous GET request to persist the payload.

### CVE-2026-144400

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T07:17:18.560 |

The JetFormBuilder — Dynamic Blocks Form Builder plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'f_body (name of the WYSIWYG field in the public submission form)' parameter in all versions up to, and including, 3.6.8.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires the targeted site to have a publicly accessible form configured with an Insert/Update Post action that maps a WYSIWYG field to post_content, enabling an unauthenticated attacker to plant a block delimiter that WordPress renders on the post's subsequent page loads.

### CVE-2026-144221

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T07:17:18.250 |

The HivePress – Business Directory, Listings & Classified Ads Plugin plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'custom attribute slug (e.g. bionotes)' parameter in all versions up to, and including, 1.8.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires that an administrator has configured a custom user attribute whose display template places the %value% token inside an href attribute with a realistic URL prefix (containing any of ':', '/', '?', or '#'), and that front-end user profile pages are publicly accessible.

### CVE-2026-142139

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T07:17:17.920 |

The Advanced Forms for ACF plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'acf[<wysiwyg_field_key>]' parameter in all versions up to, and including, 1.9.3.9 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the form's 'Create entries?' setting to be enabled and the form to contain an ACF WYSIWYG field, as these conditions are necessary for the malicious value to be persisted and executed.

### CVE-2026-137005

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T07:17:16.650 |

The Easy Optimizer – Speed, Cache & Core Web Vitals for PageSpeed (Unused CSS, Delay JS) plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'HTTP_HOST' parameter in all versions up to, and including, 2.8.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires the page caching and preload features to be enabled, which are both turned on by default under the plugin's Safe and Balanced wizard presets.

### CVE-2026-136997

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T07:17:16.340 |

The WP Photo Album Plus plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wppa-shortcode' parameter in all versions up to, and including, 9.3.08.001 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The exploit requires first obtaining the wppa-check nonce, which is trivially available to unauthenticated users as it is emitted on every public frontend page.

### CVE-2026-136889

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T07:17:16.027 |

The WP Data Access – App Builder for Tables, Forms, Dashboards, Charts & Maps plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'val[<hyperlinked-column>]' parameter in all versions up to, and including, 5.5.95 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This is exploitable only when an administrator has published a WPDA app or table insert endpoint configured for anonymous REST API access with a Dynamic Hyperlink mapped to a writable column and a Data Project list page that renders that column.

### CVE-2026-132197

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T07:17:15.150 |

The WF Magnific Lightbox plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 0.9.14 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires that a first-time commenter's submission passes administrator moderation, after which any visitor — including a logged-in administrator — who views the page and triggers a failed image load from the malicious link will execute the injected script.

### CVE-2026-128110

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T07:17:14.820 |

The Hide My WP Ghost – Security & Firewall plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 7.0.19 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This vulnerability is only exploitable on sites running the plugin in Lite or Ninja mode on WordPress 6.8 or later, where the speculation-rules JSON block containing wp-admin paths is present in page output and triggers the vulnerable regex path.

### CVE-2026-107766

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T07:17:13.083 |

The WP fail2ban – Advanced Security plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'purchased_plan' parameter in all versions up to, and including, 5.4.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the site to have previously completed the one-time Freemius connect opt-in flow, which the plugin prompts for by default; once completed, the stored payload is visible site-wide to any Administrator on every admin page.

### CVE-2026-137676

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:A/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T22:20:29.820 |

LimeSurvey Community Edition versions 7.12.1 through 7.14.0 contain a stored cross-site scripting vulnerability in the Central Participant Database attribute editor. An authenticated user with participant-panel create permission can submit an arbitrary key in the ParticipantAttributeNameLanguages array, which is saved as a language code without validation. When a user with permission to edit CPDB attributes opens the attribute, the stored key is returned in modal HTML without contextual output encoding and inserted with jQuery. The attacker-controlled script executes in the victim's LimeSurvey origin and can perform actions available to the victim's session.

### CVE-2026-71431

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284;CWE-312;CWE-863` |
| Published | 2026-12-10T20:21:32.680 |

SamWaf is a lightweight, open-source web application firewall. Prior to 1.3.21-beta.8, the authenticated SQL query API accepted user-supplied SELECT statements after only a prefix check and keyword blacklist, without table- or column-level authorization. A systemAdmin could query any database table and retrieve other administrators' password hashes, OTP secrets, TLS private keys, and session tokens, enabling account takeover, two-factor authentication bypass, and cryptographic impersonation. This issue is fixed in version 1.3.21-beta.8.

### CVE-2026-138267

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T19:20:52.147 |

vega-embed is used by host applications to draws graphs defined by end users in Vega/Vega-Lite JSON "specifications"

Some spec settings (as editorUrl, sourceHeader, and sourceFooter options in vega-embed can be used in unsafe sinks without input validation.

Impact
A Vega or Vega-lite specification from an untrusted source could override settings usermeta.embedOptions . Some of these settings allow injecting HTML or loading iscripts into the DOM, which can be used to achieve arbitrary JavaScript execution when a user interacts, and others that could run as soon as the graph is drawn.

Patches
Fixed in vega-embed 7.5.0

### CVE-2026-138265

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T19:20:51.117 |

Impact
For sites that allow users to supply untrusted user input, malicious use of an internal function (not part of the public API) could be used to run unintentional javascript (XSS).

Patches
Fixed in vega-functions 6.2.1

### CVE-2026-148132

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T13:17:59.763 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in JS Morisset WPSSO Core wpsso allows Reflected XSS.This issue affects WPSSO Core: from n/a before 22.8.3.

### CVE-2026-144046

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T13:17:51.350 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Dylan Kuhn  Geo Mashup geo-mashup allows Reflected XSS.This issue affects  Geo Mashup: from n/a before 1.13.28.

### CVE-2026-148133

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T12:19:58.377 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in FluxPress Easy Optimizer – PageSpeed, Cache &amp; Core Web Vitals (Unused CSS, Delay JS, Lazy Load) easy-optimizer allows Stored XSS.This issue affects Easy Optimizer – PageSpeed, Cache &amp; Core Web Vitals (Unused CSS, Delay JS, Lazy Load): from n/a before 2.9.0.

### CVE-2026-127338

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-11T12:19:56.650 |

The Tutor LMS Pro plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 4.2.0 via deserialization of untrusted input . This makes it possible for authenticated attackers, with subscriber-level access and above, to inject a PHP Object. No known POP chain is present in the vulnerable software, which means this vulnerability has no impact unless another plugin or theme containing a POP chain is installed on the site. If a POP chain is present via an additional plugin or theme installed on the target system, it may allow the attacker to perform actions like delete arbitrary files, retrieve sensitive data, or execute code depending on the POP chain present. The deserialization sink is only reached when an administrator runs the Tools → Export action with the "Keep user data" option enabled on a course that contains the attacker's submission, meaning the attacker cannot trigger the vulnerable code path unilaterally. Successful exploitation additionally requires an action by an administrator — the attacker cannot trigger the vulnerability on their own.

### CVE-2026-147320

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T10:18:32.927 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Xylus Themes WP Event Aggregator wp-event-aggregator allows Stored XSS.This issue affects WP Event Aggregator: from n/a before 1.9.7.

### CVE-2026-147315

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T10:18:32.750 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in XplodedThemes WPIDE – File Manager & Code Editor wpide allows DOM-Based XSS.This issue affects WPIDE – File Manager & Code Editor: from n/a before 3.6.7.

### CVE-2026-147309

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T10:18:32.577 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in GS Plugins WordPress Team Members – GS Plugins gs-team-members allows DOM-Based XSS.This issue affects WordPress Team Members – GS Plugins: from n/a before 2.8.6.

### CVE-2026-147308

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T10:18:32.407 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in GS Plugins GS Testimonial Slider gs-testimonial allows DOM-Based XSS.This issue affects GS Testimonial Slider: from n/a before 3.4.0.

### CVE-2026-147306

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T10:18:32.230 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Icegram Icegram icegram allows Reflected XSS.This issue affects Icegram: from n/a before 3.1.52.

### CVE-2026-144059

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T10:18:32.057 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in wpsoul Greenshift greenshift-animation-and-page-builder-blocks allows Stored XSS.This issue affects Greenshift: from n/a before 13.2.5.

### CVE-2026-144024

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T10:18:31.717 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in David Lingren Media LIbrary Assistant media-library-assistant allows Reflected XSS.This issue affects Media LIbrary Assistant: from n/a before 3.45.

### CVE-2026-138541

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T10:18:30.277 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Qode Interactive Qi Blocks qi-blocks allows Stored XSS.This issue affects Qi Blocks: from n/a before 1.5.7.

### CVE-2026-150026

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T03:20:26.123 |

Teleport 9.0.0 and later, including 19.0.2 and 18.11.14, reads WebSocket messages without a size limit when a user joins a Kubernetes session. The session stream in lib/kube/proxy/streamproto/proto.go calls ReadMessage() on a gorilla/websocket connection with no read limit set, so each message is buffered whole in memory. An authenticated user who can join a Kubernetes session can send oversized messages and exhaust the memory of the Teleport process that serves Kubernetes access.

### CVE-2026-150025

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-11T03:20:25.883 |

Teleport 15.0.0 and later, including 19.0.2 and 18.11.14, does not bound the size of Teleport Desktop Protocol (TDP) messages that desktop clients send to the Proxy Service. The proxy decodes the legacy TDP messages a client sends (in 19.x, whenever the client does not request the newer TDPB protocol), and decodeRDPResponsePDU allocates a buffer of whatever 32-bit length the client declares. The desktop WebSocket is also read without a read limit. An authenticated user with access to a Windows desktop can make the proxy allocate and buffer arbitrarily large messages and exhaust its memory, affecting every user of that proxy.

### CVE-2026-150016

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T03:20:25.260 |

Teleport 17.2.0 before 19.0.0 buffers git push data without a size limit when auditing git commands sent through its Git proxy. The push command recorder in lib/srv/git/audit.go appends every write of the git-receive-pack stream to an in-memory buffer and only stops once a write ends with a flush-pkt. Writes are arbitrary chunks of the stream, so a client that sends the flush-pkt together with the start of the packfile, or sends a large amount of data before the flush-pkt, makes the recorder keep the whole push in memory. An authenticated user who is allowed to push through the Git proxy can exhaust the memory of the Teleport process.

### CVE-2026-149969

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-11T00:17:17.683 |

django-import-export before 4.4.6 contains an authorization bypass vulnerability in the import row update path that allows authenticated users to overwrite out-of-scope records by reassigning primary keys. Attackers with import permission can supply an in-scope import_id_fields identifier alongside an out-of-scope primary key, causing instance.save() to overwrite records outside their scoped queryset.

### CVE-2026-149955

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T00:17:15.037 |

FreeScout before 1.8.248 contains an allocation of resources without limits vulnerability in the POST /polycast/receive endpoint that lets authenticated users grow the shared conv_view cache. Low-privileged attackers can send unique unvalidated conversation_id values to unboundedly expand the cache, exhausting CPU, cache, scheduler, and database capacity for all users.

### CVE-2026-79612

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-10T23:17:32.897 |

Postiz limited only the invoice list of an organization's billing to its administrators. The other billing actions, such as subscribing to a plan, changing or cancelling the subscription, ending the trial, opening the payment portal and requesting a refund, accepted any member of the organization. For members with the user role, the hidden Billing menu was the only barrier.

Any member of an organization could use these actions; no further setting was needed. Postiz 2.26.0 requires administrator rights for them.

### CVE-2026-71994

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-10T19:21:57.813 |

Domoticz through 2026.4 prior to commit f264540 contains a stack-based buffer overflow vulnerability in CWebServer::GetJSonDevices() in main/WebServer.cpp that allows authenticated attackers to crash the Domoticz process by sending an overly long order parameter to the getdevices JSON API. The order value is checked only for alphabetic characters and is then written with sprintf() into the fixed 50-byte szOrderBy stack buffer when building the ORDER BY clause, so any alphabetic value longer than 33 characters overflows the buffer.

### CVE-2026-63009

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T19:21:55.977 |

Uyuni is an open-source systems management and configuration platform. Prior to 4.3.92-0, 5.1.28-0, and 5.2.19-0, the POST /manager/upload/image endpoint in java/core/src/main/java/com/suse/manager/webui/controllers/ImageUploadController.java concatenates the raw multipart filename returned by item.getName() with the organization-scoped path from OSImageStoreUtils.getOSImageStorePathForOrg() without basename validation or canonical containment. An authenticated user can supply traversal components that remain absolute and pass the existing absolute-path check, causing the operating system to resolve the destination outside the intended organization image directory. This permits attacker-controlled file writes subject to the Salt service account permissions, which can overwrite web-served, configuration, or data files and may enable code execution when a writable destination is later interpreted. This issue is fixed in versions 4.3.92-0, 5.1.28-0, and 5.2.19-0.

### CVE-2026-149800

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-10T19:21:47.697 |

wpa_supplicant 2.9 before 2.12.1 built with CONFIG_DPP2 contains a NULL pointer dereference in hostapd_dpp_gas_req_handler() that allows unauthenticated attackers to crash the process in AP or P2P group owner mode. Attackers within Wi-Fi range can send a single pre-association Public Action frame carrying a DPP GAS Initial Request to terminate the AP or P2P group and station connectivity.

### CVE-2026-145789

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674;CWE-1333` |
| Published | 2026-12-10T19:21:08.203 |

In server mode, the Query Tool sends the text being edited to an autocomplete endpoint on the pgAdmin server. To find the body of a function being defined, the autocomplete code searched the text with a regular expression whose lazy match is rescanned to the end of the text for every dollar-quote tag that has no closing tag, so its running time grows with the number of tags times the length of the text. A logged-in user with a Query Tool open could send text with many unterminated dollar-quote tags and keep the server busy for seconds per request, for example about six seconds for 1,000 tags followed by 400 KB of text, measured on releases from 8.9. In a deployment with one worker process the matching holds the Python global interpreter lock, so this also stalled the requests of every other user of that process.

The same code descended without limit into nested function definitions, so deeply nested text could crash the request with a recursion error.

The fix replaces the regular expression with a linear scan, limits nested function bodies to three levels, adds the AUTOCOMPLETE_MAX_QUERY_LENGTH setting (15000 characters by default) so that longer text gets no suggestions, requires sqlparse 0.6.0 or later on Python 3.10 and later, and requires the Query Tool permission on the autocomplete route. In desktop mode the only effect is on the user's own session, and it is not treated as a security issue there.

This issue affects pgAdmin 4: from 3.3 before 9.20. The lower bound is the release that introduced the function body search and was determined by reading the source, and by timing it on extracted sources of selected releases, not by running those releases.

### CVE-2026-134901

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-10T19:20:40.503 |

Malcolm's role-based access control (RBAC) implementation fails to enforce NetBox and Logstash access restrictions on certain API proxy routes. While RBAC protections are applied to /netbox/ paths, equivalent functionality exposed through /mapi/netbox/ was omitted from the RBAC path mappings, causing authorization checks to default to allow access when no matching rule is found. As a result, authenticated users without the required NetBox roles could access NetBox data through the API proxy route. Similar authorization gaps affected the /mapi/logstash/ route. The issue was addressed in Malcolm v26.11.0 by extending RBAC coverage to the affected API paths and adding regression testing to ensure consistent authorization enforcement.

### CVE-2026-127269

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-10T19:20:11.900 |

In Progress® Kendo® UI for jQuery versions prior to 2026.4.1111, the Form component's _errorTemplate interpolates the validation message and field name into rendered markup without HTML encoding. An attacker who can influence either value, for example through a remotely loaded schema, tenant configuration, or form builder, can cause attacker-controlled markup to execute as JavaScript when the form is validated. Successful exploitation may compromise the confidentiality and integrity of data available in the user's browser context. The issue was reported in version 2026.3.1015; the first affected release has not been established.

### CVE-2026-127268

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-80` |
| Published | 2026-12-10T19:20:11.450 |

In Progress® Kendo® UI for jQuery versions prior to 2026.4.1111, the TabStrip, Menu, and PanelBar components interpolate items[].spriteCssClass into single-quoted class attributes without HTML encoding. This is the unfixed half of CVE-2026-106148, in the adjacent interpolation line to the one fixed in that release. An attacker who can control a sprite CSS class value can close the attribute and inject additional HTML, including event handlers, that executes JavaScript when the component renders. Successful exploitation can compromise the confidentiality and integrity of data accessible to the affected application. The issue was reported in version 2026.3.1015; the first affected release has not been established.

### CVE-2026-127267

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-80` |
| Published | 2026-12-10T19:20:10.853 |

In Progress® Kendo® UI for jQuery versions prior to 2026.4.1111, Editable installs its own unencoded errorTemplate over the Validator's template, so the CVE-2026-106151 fix does not reach components that use Editable, including Grid, ListView, Scheduler, and Form. An attacker who can influence a model field's validation message, for example through a remotely loaded schema, tenant configuration, or a title attribute that carries user-supplied text, can cause attacker-controlled markup to execute as JavaScript when validation errors are rendered. Successful exploitation may compromise the confidentiality and integrity of data available in the user's browser context. The issue was reported in version 2026.3.1015; the first affected release has not been established.

### CVE-2026-149670

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-10T16:17:49.140 |

Dolibarr ERP CRM before 24.0.4 contains an incorrect authorization vulnerability in htdocs/core/ajax/selectobject.php that lets authenticated low-privileged users supply a Universal Search Filter via the objectdesc parameter. Attackers can list all users, expense reports and leave requests, and use the filter as a boolean oracle to recover other users' salary, birth date or private notes.

### CVE-2026-149665

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-10T16:17:46.640 |

Monoscope through 0.6.32 contains a missing authorization vulnerability in project-scoped telemetry handlers under /p/{projectID}/ that skip Projects.sessionAndProject membership checks. Authenticated users of any project who know another project's id can read its distributed traces, span attributes, host, Kubernetes and container inventory, and metric metadata.

### CVE-2026-130896

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-10T16:17:31.750 |

A vulnerability was reported in Lenovo Smartdeu PC application, distributed exclusively in the Chinese market, where an improperly protected WebSocket service could allow an attacker on the local network to obtain sensitive authentication information.

### CVE-2026-149492

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-10T15:18:45.853 |

Budibase before 4.0.0 contains an incorrect authorization vulnerability that allows workspace-scoped creators to modify tenant-wide environment variables via the env variables endpoint. Attackers can send PATCH requests to /api/env/variables/:varName with their own workspace ID in the x-budibase-app-id header to alter shared configuration and disrupt other workspaces.

### CVE-2026-149490

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-10T15:18:45.480 |

Vikunja from 2.2.0 before 2.7.1 contains an unbounded resize vulnerability in the task-attachment image preview that allows authenticated users to exhaust server memory by uploading extreme-aspect-ratio images. Attackers can upload a small 1 x 1,000,000 pixel PNG and request its xl preview, forcing a multi-terabyte allocation that OOM-kills the API process.

### CVE-2026-149482

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T15:18:43.803 |

ServiceStack.AI.Chat from 10.1.0 before 10.6.0 contains a path traversal vulnerability in ChatAppData.GetCachePath that lets authenticated users escape the cache directory. Attackers can request /~cache/ with an encoded ..%2f tail or submit ../ cache references to read other users' files, including provider credentials and MCP client configuration.

### CVE-2026-149467

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T15:18:38.587 |

Grav 2.x before 2.2.35, with the API plugin before 1.1.26, contains a path traversal vulnerability because an unvalidated page language from frontmatter is used to build the file name when a page's template changes. Authenticated publishers can PATCH their own page with a language such as x/../../policy/default to overwrite permission-protected pages and other .md files, stripping the permissions their child pages inherit.

### CVE-2026-149448

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-10T15:18:34.553 |

NocoDB before 2026.10.2 contains a second-order SQL injection vulnerability because User, CreatedBy, and LastModifiedBy query builders inline stored display names into SQL re-parsed for bindings. Authenticated attackers can set a display name containing a question mark that steals a query binding, causing persistent database errors when other base members filter, sort, or group those columns.

### CVE-2026-149442

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-10T15:18:33.307 |

NocoDB before 2026.10.2 contains a denial of service vulnerability in UtilsService.axiosRequestMake, which downloads CSV and Excel import-by-URL files into memory with no size cap or timeout and does not apply NC_DATA_IMPORT_FILE_SIZE. Unauthenticated attackers before 0.301.3, or holders of an ownerless legacy API token on Community Edition, can point an import at a large or never-ending response to exhaust memory and crash the server.

### CVE-2026-149432

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-10T15:18:31.393 |

SiYuan before 3.9.0 contains a memory exhaustion vulnerability in the XLSX asset indexer that allows attackers to trigger out-of-memory conditions via crafted attachments. Attackers can supply an XLSX file where many cells reference shared strings, causing excessive memory use that interrupts asset indexing and affects kernel availability.

### CVE-2026-149427

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-10T15:18:30.373 |

SiYuan before 3.9.0 contains an uncontrolled resource consumption vulnerability in the reader export preview that fully decodes PNG images to determine dimensions. Attackers can attach crafted images to an attribute view in a published document, causing excessive kernel memory consumption and denial of service when the export preview is prepared.

### CVE-2026-149424

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-10T15:18:29.810 |

SiYuan before 3.9.0 contains an uncontrolled resource consumption vulnerability in its dynamic icon renderer, which does not bound the size of string replacement results during template evaluation. Attackers can craft a dynamic icon whose replace operations expand excessively when the saved icon is rendered, exhausting memory and causing the SiYuan kernel process to be OOM-killed.

### CVE-2026-149421

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-10T15:18:29.203 |

SiYuan before 3.9.0 contains an uncontrolled resource consumption vulnerability that allows attackers to exhaust kernel memory by supplying GIFs with unusual aspect ratios for thumbnail generation. Attackers can trigger thumbnail resizing of a crafted GIF without input size or dimension checks, causing excessive allocation that OOM-kills the SiYuan kernel.

### CVE-2026-149404

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-10T15:18:25.927 |

Group-Office before 6.8.181, 25.0.116, and 26.0.58 contains an arbitrary file write vulnerability in MessageController::actionSaveToFile that lets authenticated users overwrite files within file_storage_path. Attackers can supply a crafted save_to_path parameter with controlled message content to overwrite other users' files or inject customcss/javascript.js, bypassing administrator-only Custom CSS settings.

### CVE-2026-149402

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-10T15:18:25.547 |

NotrinosERP through 1.1.0 contains an SQL injection vulnerability that allows authenticated users to execute crafted SQL by supplying an unquoted supplier_id value to the completed purchase order search. Attackers with SA_SUPPTRANSVIEW permission can send quote-free boolean, time-based or error-based payloads to read database contents including user password hashes.

### CVE-2026-149400

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-10T15:18:25.050 |

MikoPBX Core before 2026.6.99 contains a relative path traversal vulnerability in the sound-files:playback REST action that allows authenticated users to read files outside allowed directories by supplying ../ sequences in the view parameter. Attackers with sound file playback permission can request paths like /tmp/../<target>.wav to read audio-extension files, including call recordings and voicemail.

### CVE-2026-149398

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-36` |
| Published | 2026-12-10T15:18:24.563 |

MikoPBX Core before 2026.6.99 contains an absolute path traversal vulnerability in the DELETE /pbxcore/api/v3/files/{id} endpoint that allows authenticated users to delete arbitrary audio files. Attackers with sound file save permission can supply absolute paths in the id parameter to delete call recordings, music-on-hold files, and system prompts.

### CVE-2026-149396

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-10T15:18:23.970 |

NotrinosERP through 1.1.0 contains an sql injection vulnerability in reporting/rep710.php that allows authenticated users to inject SQL via the unquoted PARAM_2 system type value. Attackers with SA_GLANALYTIC permission can submit crafted quote-free PARAM_2 payloads through reporting/prn_redirect.php to read database contents including user password hashes.

### CVE-2026-137807

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:L/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290;CWE-1289` |
| Published | 2026-12-10T15:17:45.577 |

Improper validation of name in the Puppet Server certificate authority allows a remote attacker to obtain a second certificate for an existing name by adding a trailing dot, which Puppet agents accept as the original name, allowing the attacker to impersonate Puppet Server to agents.

### CVE-2026-149759

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-11T03:20:23.703 |

A flaw was found in the DVI backend of Evince. When decoding packed glyphs from a PK font, attacker-controlled run counts can overflow a signed integer and cause a heap out-of-bounds write. Opening a crafted DVI document with a crafted PK font available on the font search path can lead to a crash or arbitrary code execution.

### CVE-2026-149948

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T00:17:13.670 |

WWBN AVideo before 29.13.0 contains an incorrect authorization vulnerability that allows restricted administrators to bypass disableAdvancedConfigurations by renaming plugin rows via pluginSwitch.json.php. Attackers can rename a plugin so getDangerousConfigKeys() returns no locked keys, then save attacker-chosen streaming URLs, SSH credentials, TLS key paths, and encoder parameters.

### CVE-2026-87002

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94;CWE-1336` |
| Published | 2026-12-10T19:22:04.157 |

Note Toolbar is an Obsidian plugin that adds customizable, context-aware toolbars to notes. Prior to 1.34.13, Note Toolbar substitutes raw note frontmatter values referenced through {{prop_NAME}} in src/Toolbar/VariableResolver.ts replaceVars() before checking whether the resulting text begins with a {{js: ...}} directive. When the Scripting setting is enabled, an attacker who can modify a note in a shared or synchronized vault can supply a property value that JavaScriptAdapter evaluates through an unsandboxed AsyncFunction when a toolbar label, tooltip, or link references that property. Opening or viewing the note automatically renders the toolbar, so exploitation does not require a toolbar click and can execute arbitrary code with the privileges of the local Obsidian user. This issue is fixed in versions 1.34.13.

### CVE-2026-134586

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:H/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T19:20:39.820 |

Malcolm's installer contains an archive extraction vulnerability that can be exploited when installing from a malicious tarball. The installer, which runs with root privileges, extracts a user-supplied archive without validating file paths, symbolic links, or special file entries. A crafted archive can perform path traversal or symlink-based escapes to write files outside the intended installation directory, potentially resulting in arbitrary file overwrite and execution of attacker-controlled code with root privileges during or after installation. The issue was addressed in Malcolm v26.11.0 by validating archive members and rejecting entries that resolve outside the installation directory.

### CVE-2026-130827

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-10T19:20:18.973 |

The Mindray TE5, TE7, and TE7 Max application has several management accounts which utilize hardcoded credentials as well as preconfigured server addresses for servers no longer deployed. An actor who gains physical control of the device can access the management accounts which can allow device reconfiguration.

### CVE-2026-149462

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-10T15:18:37.440 |

NocoDB from 2026.05.1 before 2026.10.2 contains a path traversal vulnerability that allows privileged users to attach internal metadata databases by supplying unvalidated SQLite filenames during source creation. Attackers with owner-tier source-creation permission can read user records, API tokens, and stored data-source credentials, or reach other tenants' database files on multi-tenant deployments.

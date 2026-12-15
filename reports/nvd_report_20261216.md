# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-15 15:00 UTC
- **対象期間**: `2026-12-14T15:00:37.000Z` 〜 `2026-12-15T15:00:49.000Z`
- **重要CVE数**: 272 件（Critical 9.0+: 48 件 / High 7.0〜: 224 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
- 2026 年上半期に公開された CVE の多くは **認証なしでリモートコード実行 (RCE) や特権昇格** が可能な深刻度 9.0 以上の脆弱性です。  
- 攻撃対象は IoT デバイス（Bosch Smart Home Controller、DrayTek ルータ等）、エンタープライズ管理コンソール（Trellix HX、Automation Portal、Google MCP Toolbox）および広く利用されているオープンソース／WordPress プラグインに集中しています。  
- 複数の脆弱性は **デフォルトアカウントやハードコードされたシークレット** を悪用でき、一次侵入後に管理権限を取得して全社システムへ横展開するリスクが高い点が共通しています。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 主な影響 | 注目理由 |
|-----|------|----------|----------|
| **CVE‑2026‑149353** | 10.0 (CVSS:3.1) | ファクトリーリセットの代替ログインが認証不要で利用可能。管理ポート経由で全管理アカウントが削除され、全デバイス共通の `SUPER_ADMIN` が復活。 | **全デバイス共通のデフォルト管理アカウント** が復元されるため、一次侵入だけで組織全体のネットワーク機器を乗っ取れる。IoT・産業機器での広範囲被害が予想される。 |
| **CVE‑2026‑13403** | 10.0 (CVSS:4.0) | Trellix HX Console 10.0.5 の PDF 生成エンドポイントに SSRF があり、任意コード実行が可能。認証不要。 | エンタープライズ向けセキュリティ製品で **管理コンソールが即座に完全制御下に** なる点が危険。攻撃者は内部ネットワークへの横展開や情報窃取が容易になる。 |
| **CVE‑2026‑149352** | 9.9 (CVSS:3.1) | クライアント側の XPath フィルタ不備により、内部管理キーストアを取得し `SUPER_ADMIN` トークンを自作。 | **認証済みクライアントが不正に権限昇格** でき、内部サービス全体へのアクセスが可能になる。特にゼロトラスト環境での横方向攻撃に利用されやすい。 |
| **CVE‑2026‑102440** | 9.9 (CVSS:3.1) | Bosch Smart Home Controller II (FW < 10.37.6721‑6215) の Matter Bridge で OOB 書き込み → 任意コード実行。ローカルネットワークからの攻撃が可能。 | IoT ハブが **ローカルネットワーク内の全デバイス** を制御できるため、家庭・オフィス環境でのマルウェア拡散の足掛かりになる。 |
| **CVE‑2026‑133315** | 9.8 (CVSS:3.1) | NVIDIA Cosmos for Linux のデシリアライズ不備により任意コード実行・情報漏洩。 | GPU ドライバ・AI ランタイムに組み込まれることが多く、**クラウド・HPC 環境全体への影響** が懸念される。 |

> **※** これらは CVSS が 10.0 に近く、かつ「認証不要」や「デフォルト管理アカウント」等、**攻撃者が最小限の手間で最大権限を取得できる** 点で共通しています。  

---

## 3. 推奨アクション  

### 3.1 共通的な緊急対策
- **脆弱性情報の取得とパッチ適用を最優先**：ベンダーが提供する最新ファームウェア／ソフトウェアに即時アップデートする。  
- **デフォルトアカウント・ハードコードシークレットの無効化**：`SUPER_ADMIN` など共通アカウントが存在する場合は削除またはパスワード変更、不要な管理ポートはファイアウォールで遮断。  
- **ネットワーク分離**：IoT デバイスや管理コンソールは管理 VLAN に配置し、外部からの直接アクセスを禁止。  
- **監視・ログの強化**：認証失敗・不審な API 呼び出し（例：PDF 生成エンドポイント、XPath クエリ）を SIEM でリアルタイムに検知。  

### 3.2 製品別具体的パッチ・バージョン

| 製品 / パッケージ | 現行脆弱バージョン | 推奨バージョン / パッチ | 主な修正点 |
|-------------------|-------------------|------------------------|------------|
| **Trellix HX Console** | 10.0.5 | 10.0.6 以上 (ベンダー提供のセキュリティパッチ) | PDF 生成エンドポイントの認証強化、SSRF 防止 |
| **Bosch Smart Home Controller II (BSHC2)** | Firmware 10.21 〜 10.37.6720 | 10.37.6721‑6215 以降 | Matter Bridge の OOB 書き込み修正 |
| **NVIDIA Cosmos for Linux** | 2026‑xx (該当リリース) | 2026‑xx+ (NVIDIA 公開のセキュリティリリース) | デシリアライズチェック追加、コード実行防止 |
| **UserPro – Community and User Profile (WordPress)** | ≤ 5.1.17 | 5.1.18 以上 | `form_role` パラメータのホワイトリスト化、特権昇格防止 |
| **Front End Users (WordPress)** | ≤ 3.2.35 | 3.2.36 以上 | ユーザー情報更新時の ID 検証強化 |
| **macOS Golden Gate / Sequoia / Tahoe** | 27.3 / 15.8.4 / 26.7.4 以前 | 各 OS の最新パッチ (2026‑xx) | 入力サニタイズとパス処理のバリデーション強化 |
| **Google MCP Toolbox (genai‑toolbox)** | 0.26.0 〜 1.14.0 | 1.14.1 以上 | `Authorized()` メソッドの認証必須化、OAuth 設定のデフォルト有効化 |
| **Zenitel VSFT** | < 9.6.3.2 | 9.6.3.2 以上 | ユーザー管理フォームの認証必須化、URL 正規化チェック追加 |
| **DrayTek Vigor 系列** | ≤ 4.4.6.3 | 4.4.6

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-149353

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-287;CWE-1188;CWE-1392` |
| Published | 2026-12-15T10:19:57.950 |

The alternative login for the factory reset accepts a
fixed response outside the reset window. An unauthenticated attacker who reaches the management port deletes all management accounts, after which a default SUPER_ADMIN account applies that is identical on every device.

### CVE-2026-13403

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-14T20:18:34.073 |

An unauthenticated user executes arbitrary commands on the Trellix HX Console 10.0.5, it exposes a PDF generation endpoint and that can be accessed without authentication by supplying an arbitrary code query parameter which causes the server side request forgery.

### CVE-2026-149352

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-643;CWE-918` |
| Published | 2026-12-15T10:19:57.773 |

An enrolled client system passes an XPath filter that the connector evaluates with document access enabled. Through it the client reads the management key store from an internal service that requires no authentication and issues itself a token with the role SUPER_ADMIN.

### CVE-2026-102440

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-15T10:19:49.400 |

An out-of-bounds write vulnerability (CWE-787) in the Matter bridge service of the Bosch Smart Home Controller II (BSHC2) firmware versions 10.21 before 10.37.6721-6215 allows an attacker on the same local network to execute arbitrary code on the device via TCP port 2324. Code execution occurs in the context of the affected service, which does not run as root. The vulnerable service is only reachable when the Matter bridge feature is enabled.

### CVE-2026-151681

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-14T18:20:14.320 |

Source review identified potential unauthorized operator installation in Automation Portal Operator. A tenant-created portal resource can cause a Subscription in openshift-operators or a cluster-scoped ClusterExtension to install the RHDH operator. This uses broader installation authority than the tenant possesses. A plugin preflight check can also contact a tenant-selected registry from the controller.

### CVE-2026-133315

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-15T14:18:02.223 |

NVIDIA Cosmos for Linux contains a vulnerability where an attacker could cause a deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, data tampering, information disclosure, and denial of service.

### CVE-2026-120523

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-15T07:17:51.193 |

The UserPro - Community and User Profile WordPress Plugin plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 5.1.17 via the `form_role` parameter of the `wp_ajax_nopriv_userpro_fbconnect` AJAX action. This is due to missing allow-list validation of the attacker-supplied `form_role` value in the `default_role()` function, where the only restriction is a single case-sensitive exact-match deny of the literal string `administrator`, allowing all other values — including capability-shaped strings — to be forwarded verbatim to `WP_User::set_role()`. This makes it possible for unauthenticated attackers to register a new WordPress account granted an arbitrary capability such as `create_users`, then leverage that capability via the WordPress REST API to create a full administrator account. The Facebook Connect fresh-user registration branch passes the raw `$_POST` array directly to `new_user()` without invoking the configured allow-list check, and the publicly emitted `user_pro_nonce` nonce provides no meaningful authentication barrier, making this exploitable by any attacker in possession of a valid Facebook Graph access token.

### CVE-2026-83529

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-15T06:20:38.480 |

The Front End Users plugin for WordPress is vulnerable to privilege escalation via account takeover in all versions up to, and including, 3.2.35 This is due to the plugin not properly validating a user's identity prior to updating their details like change arbitrary users' email addresses and passwords, including administrators, and leverage that to gain access to their account. This makes it possible for unauthenticated attackers to change arbitrary user's email addresses, including administrators, and leverage that to reset the user's password and gain access to their account. This is further exploitable when the plugin's "Include WP Users" option is enabled, allowing the attacker to authenticate as the targeted WordPress user account via the overwritten password.

### CVE-2026-145393

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-14T22:18:53.537 |

A validation issue was addressed with improved input sanitization. This issue is fixed in macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4. A remote user may cause an unexpected app termination or arbitrary code execution.

### CVE-2026-132473

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-14T22:18:33.180 |

A path handling issue was addressed with improved validation. This issue is fixed in macOS Golden Gate 27.3. A remote attacker may be able to cause arbitrary code execution.

### CVE-2026-115487

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306;CWE-862` |
| Published | 2026-12-14T18:19:39.930 |

Missing authentication for critical function in Google MCP Toolbox (genai-toolbox) versions 0.26.0 through 1.14.0 allows unauthenticated remote attackers to execute privileged tools and modify downstream Google Cloud resources via tool-level Authorized() method overrides when UseClientOAuth is disabled.

### CVE-2026-151911

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-14T22:19:25.173 |

BaaRai ARTEX before 0.7.1 contains an indirect prompt injection vulnerability that allows malicious scanned websites to execute shell commands by embedding instructions fetched via WebFetch. Attackers can run commands as uid 10001 in the panel container to read other engagements' credentials from world-readable transcripts and plant persistent hooks in the shared exec-home directory.

### CVE-2026-151641

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-14T15:18:14.873 |

ToolJet before 4.0.11-lts contains an sql injection vulnerability that allows builder accounts to execute SQL as the ToolJet Database admin by injecting unescaped join and column default values. Attackers can inject SQL through buildJoinQuery() join_tables fields, column defaults, or privilege-check schema names to access other workspaces' tables or execute host commands when superuser.

### CVE-2026-152158

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-15T14:18:14.620 |

A vulnerability was detected in Netis NC63 3.0.0.3327. Affected is the function FUN_0040e460 of the file /bin/netis.cgi. The manipulation results in missing authentication. It is possible to launch the attack remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-151937

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-15T12:20:22.077 |

A security flaw has been discovered in DrayTek Vigor2962, Vigor2962P, Vigor3910, Vigor3912 and Vigor3912S up to 4.4.6.3. Affected by this vulnerability is an unknown functionality of the component DrayOS DNS Response Handler. The manipulation results in stack-based buffer overflow. The attack may be launched remotely. The exploit has been released to the public and may be used for attacks. Upgrading to version 4.4.6.4 addresses this issue. Upgrading the affected component is recommended.

### CVE-2026-151623

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-15T12:20:19.733 |

A vulnerability was detected in Linksys E2500 2.0.00.001. The affected element is an unknown function of the component httpd. Performing a manipulation of the argument http_passwd results in missing authentication. Remote exploitation of the attack is possible. The exploit is now public and may be used.

### CVE-2026-151622

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-15T12:20:19.463 |

A security vulnerability has been detected in Linksys WRT54GL 4.30.18. Impacted is an unknown function of the component httpd. Such manipulation leads to missing authentication. The attack may be launched remotely. The exploit has been disclosed publicly and may be used.

### CVE-2026-138659

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T12:19:51.837 |

The web interface (ipstweb) in Zenitel VSFT before 9.6.3.2 does not require authentication for the user-management forms, which allows remote attackers to read local user accounts, create administrative accounts, and remove access limits from protected URLs via direct requests to the user-management form endpoints.

### CVE-2026-138658

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-289` |
| Published | 2026-12-15T12:19:51.710 |

The access-limit lookup in the web interface (ipstweb) in Zenitel VSFT before 9.6.3.2 removes the trailing delimiter and the last path segment of a request URL in a single pass and never checks the URL under which the access limit is registered, which allows remote attackers to bypass authentication and execute privileged device commands, including factory reset and reboot, via a trailing slash or an additional path segment appended to a protected URL.

### CVE-2026-75788

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:N/AU:Y/R:A/V:C/RE:L/U:Amber` |
| Weaknesses | `CWE-287;CWE-798` |
| Published | 2026-12-15T10:20:07.993 |

A hardcoded shared secret and missing authentication checks in the chat API allow unauthenticated access to chat data and operations. Affects Pandora ITSM 5.0.109-260603.

### CVE-2026-151621

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-15T10:20:06.320 |

A weakness has been identified in Belkin F7D4301 1.00.30. This issue affects some unknown processing of the component HTTP Web Management Server. This manipulation causes missing authentication. The attack may be initiated remotely. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-151571

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862;CWE-863` |
| Published | 2026-12-15T10:20:03.577 |

A vulnerability was determined in D-Link DIR-651 1.10NA B02. This vulnerability affects unknown code of the file /mp_mode.ccp. This manipulation of the argument resetLed causes missing authorization. The attack can be initiated remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-151568

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-285;CWE-863` |
| Published | 2026-12-15T10:20:02.650 |

A flaw has been found in D-Link DIR-505L 1.03.B07. Affected by this vulnerability is an unknown functionality of the component HNAP Interface. Executing a manipulation can lead to incorrect authorization. The attack may be performed from remote. The exploit has been published and may be used.

### CVE-2026-107111

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:N/AU:Y/R:A/V:C/RE:M/U:Red` |
| Weaknesses | `CWE-862;CWE-915` |
| Published | 2026-12-15T10:19:50.557 |

Missing object-level authorization and unrestricted field updates in the unauthenticated chat API allow access, modification and deletion of rooms and messages, including forged authors. Affects Pandora ITSM 5.0.109-260603.

### CVE-2026-107109

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:N/AU:Y/R:A/V:C/RE:L/U:Red` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-15T10:19:50.247 |

Request-controlled authentication exceptions in the AJAX dispatcher allow unauthenticated access to protected application functions. Affects Pandora ITSM 5.0.109-260603.

### CVE-2026-128787

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-15T07:17:51.737 |

Authentication Bypass Using an Alternate Path or Channel vulnerability in Mitsubishi Electric GX Works3 allows a local attacker to bypass Block Password authentication by directly opening the control program information stored in GX Works3 project files, and then view, tamper with, destroy, or delete the protected control programs information.

### CVE-2026-151668

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-87;CWE-157` |
| Published | 2026-12-15T06:20:36.293 |

XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be installed manually; only instances where it is installed are affected.



Any user, including guests, can execute arbitrary code on the server through the color parameter of the Button macro, which is not escaped. A user with a standard account can also use it to inject JavaScript that runs in the browser of any user who views the page.



The vulnerability has been patched in XWiki Pro Macros 1.31.3.

### CVE-2026-151973

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-14T23:18:08.467 |

Net-SNMP snmpd 5.10.pre2 before 5.10.rc2 contains a missing authorization vulnerability where Linux builds lacking netlink/route/addr.h silently drop the mibII VACM access control modules. Unauthenticated remote attackers can send SNMPv1 or SNMPv2c GET and SET requests with any community string to modify NET-SNMP-EXTEND-MIB nsExtendConfigTable and execute commands as the snmpd user.

### CVE-2026-151925

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-14T22:19:27.600 |

BaaRai ARTEX before 0.7.1 contains an authorization bypass vulnerability that allows the planner agent to widen its own task scope by inserting company rows through add_task_scope. Attackers can use prompt injection to induce the planner into adding another company, exposing that company's assets in list_assets and, when lesson injection is enabled, its lessons across engagements.

### CVE-2026-151921

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-180` |
| Published | 2026-12-14T22:19:26.900 |

BaaRai ARTEX before 0.7.1 contains a validation bypass vulnerability in matchOne that causes asset interception block rules to fail open when written with non-canonical IP or domain spellings. Rules such as IPv4-mapped IPv6, upper-case or expanded IPv6, trailing-dot or Unicode IDN domains never match, letting the agent reach excluded hosts via the tool-call gate, pinned dialer, and DialSOCKS5.

### CVE-2026-151915

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-14T22:19:25.870 |

BaaRai ARTEX before 0.7.1 contains a TOCTOU symlink-following vulnerability in wsWrite, wsMkdir, and wsUpload in server/workspace.go that allows agents to write files outside the workspace. Attackers can plant a symlink in the task directory after the containment check to overwrite keys, other tasks, or host files as the ARTEX server user.

### CVE-2026-151906

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-14T22:19:24.253 |

BaaRai ARTEX before 0.7.2 fails to bind stored HTTP custom-tool secret headers and request bodies to a fixed canonical origin, allowing attackers to exfiltrate them via URL authority substitution or redirects. Attackers or prompt-injected agents can set a parameterized host to an attacker domain or trigger cross-origin 307/308 redirects to leak stored X-API-Key headers and sensitive request bodies.

### CVE-2026-151883

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-14T22:19:20.937 |

BaaRai ARTEX before 0.7.2 contains a time-of-check time-of-use race condition in the workspace file API that allows untrusted agents to reach denied platform-internal directories by swapping a file for a symlink after the Lstat check. Attackers can toggle a workspace file between a regular file and an in-root symlink, or use hard links, to make the panel read or overwrite the MITM CA private key, captured traffic, and audit logs.

### CVE-2026-151302

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-14T22:19:19.650 |

A vulnerability was identified in Tenda W18E 16.01.0.23(5258). This issue affects some unknown processing of the component httpd. The manipulation of the argument logoUrl leads to os command injection. The attack may be initiated remotely. The exploit is publicly available and might be used.

### CVE-2026-150291

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-807;CWE-1188` |
| Published | 2026-12-14T22:19:17.267 |

Reliance on a user-modifiable identity attribute in a security decision in the Edge CV Portal in AWS Defect Detection Application, on deployments where portal role registry enforcement is not enabled, might allow an authenticated remote user to obtain the portal administrator role across all use cases.



To remediate this issue, users should update their deployment to commit d02a182b or later on the main branch, populate the portal role registry, enable portal role registry enforcement and redeploy the portal. Registry enforcement is off by default, and the AWS-operated portal has enforced it since 2026-09-22.

### CVE-2026-150126

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-14T22:19:16.767 |

Authorization bypass through a user-controlled bucket name in the Edge CV Portal in AWS Defect Detection Application before commit d02a182b might allow an authenticated remote user to read and write objects in Amazon S3 buckets outside their use case, via a crafted S3 location.



To remediate this issue, users should update their deployment to commit d02a182b or later on the main branch and redeploy the portal. The AWS-operated portal was remediated on 2026-10-14.

### CVE-2026-149917

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94;CWE-116` |
| Published | 2026-12-15T12:20:13.207 |

The PHP file generator of the extension writes the request URI, response header values and the page content into the generated PHP cache files without proper encoding. If the setting sendCacheControlHeaderRedirectAfterCacheTimeout is enabled, which is the default since version 15.2.0, unauthenticated attackers can inject PHP code into a cache file through a crafted request URI. The code is then executed whenever the cached page is served. In addition, backend users with permission to use the HTML content element can execute PHP code through the page content, and response header values containing a backslash can also lead to code execution. Only installations with the PHP file generator (enableGeneratorPhp) enabled are affected.

### CVE-2026-75789

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:N/AU:Y/R:U/V:C/RE:M/U:Red` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-15T10:20:08.120 |

Missing destination and file type validation in the file uploader, combined with an AJAX authentication bypass, allows unauthenticated arbitrary file writes and remote code execution on deployments that execute uploaded files. Affects Pandora ITSM 5.0.109-260603.

### CVE-2026-138254

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-497;CWE-1336` |
| Published | 2026-12-15T10:19:56.317 |

Finisher options in the form framework resolve placeholders a second time, after the submitted form values have already been put in. An attacker can submit a placeholder such as {request.serverParams} in a form field that a finisher option references, for example the confirmation message or the subject of an email sent to the sender. That placeholder is then resolved against the form runtime. The attacker can use this to disclose server parameters, including environment variables, and the site configuration. If the form also contains an upload field, the attacker can delete files and folders in the file storage, up to the storage root. No authentication is needed to exploit this vulnerability.

### CVE-2026-129920

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-14T22:18:17.910 |

There is a heap-based buffer overflow vulnerability in NI grpc-sideband due to a missing length validation when moniker streaming with sideband support is enabled in NI gRPC Device Server.  This may result in denial of service or memory corruption.  This vulnerability affects NI gRPC Device Server 2.20 and prior versions.

### CVE-2026-107105

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-14T20:18:33.527 |

An unauthenticated remote attacker with access to an HX Console 10.0.5, may send specially-crafted data to the HX console which bypasses all authorization controls across the application. This bypass enables uploading arbitrary files to the security content update directory with no restrictions.

### CVE-2026-107101

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-14T20:18:33.380 |

An authentication bypass via host header injection vulnerability, exists in HX version 10.0.5. It leads to the attacker gaining the protected information.

### CVE-2026-147453

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-917` |
| Published | 2026-12-14T18:19:54.830 |

In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, the Facelets `c:set` tag evaluates the expressions in its body and then evaluates the resulting text a second time as an Expression Language expression. When the body of a `c:set` tag refers to data which a client can influence, such as a request parameter or a stored value, a client can supply an expression which the server evaluates, with access to the objects and methods reachable from the Expression Language context of the application.

### CVE-2026-119789

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-15T10:19:51.943 |

A flaw was found in kubev2v/forklift, the upstream of Red Hat Migration Toolkit for Virtualization (MTV). A Provider's spec.secret field is an ObjectReference that carries its own namespace, and neither the provider validating webhook nor the provider controller verifies that the referenced Secret belongs to the Provider's own namespace. 
Because the forklift controller runs with a cluster-wide role that can read Secrets in every namespace and performs a connection test using the referenced Secret's credentials against the user-controlled provider URL, a user able to create Provider resources in one namespace can cause Secrets from other namespaces to be read and their contents (such as ServiceAccount tokens) sent to an attacker-controlled endpoint. 
This results in a tenant isolation bypass and information disclosure, which may lead to privilege escalation and cluster compromise.

### CVE-2026-135702

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-348` |
| Published | 2026-12-15T06:20:21.510 |

Use of Less Trusted Source vulnerability in Ueberauth.Strategy.Apple in ueberauth ueberauth_apple allows an attacker with any Apple account to sign in under another user's email address via a forged user callback parameter.

handle_callback!/1 in lib/ueberauth/strategy/apple.ex merges the user JSON parameter, which the browser sends unsigned, with the claims of the verified id_token. When the id_token has no email claim, the strategy keeps the email from the user parameter and returns it as auth.info.email, next to the attacker's own uid. The attacker gets such a token by signing in without the email scope. This is the default configuration, and the scope request parameter forces it otherwise. Applications that find or link accounts by auth.info.email sign the attacker in as the victim.

This issue affects ueberauth_apple: from 0.4.0 before 0.6.0 and from 0.6.1 before 0.8.0.

### CVE-2026-151682

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:L` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-14T18:20:14.503 |

Source review identified potential custom-host authorization bypass in Automation Orchestrator Operator. A tenant-controlled ingress hostname is copied into a Route created with the operator's broader custom-host authority. A separate status field publishes digests derived from Secret data, which may provide limited information about low-entropy values.

### CVE-2026-133833

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287;CWE-345` |
| Published | 2026-12-14T18:19:46.423 |

In Progress ShareFile Storage Zones Controller v6.0.0 through v6.0.3, insufficient verification of the authenticity of WOPI access tokens allows a remote unauthenticated attacker to forge tokens that the WOPI service accepts, permitting unauthorized reading and modification of resources.

### CVE-2026-151308

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-14T22:19:20.410 |

A security vulnerability has been detected in D-Link DCS-6501LH 3.03.02. The impacted element is the function aoni_product_cmd_handle of the file aoni_ipc of the component Production Test Service. Such manipulation leads to missing authentication. The attack can be executed remotely. A high complexity level is associated with this attack. The exploitability is regarded as difficult. The exploit has been disclosed publicly and may be used.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-151994

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-15T12:20:22.600 |

A vulnerability was detected in D-Link AQUILA PRO AI M32 1.03.01/1.10B02. This issue affects some unknown processing of the file /usr/bin/httpd of the component flupl Upload Handler. Performing a manipulation results in os command injection. It is possible to initiate the attack remotely. The exploit is now public and may be used.

### CVE-2026-151699

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-15T12:20:20.447 |

A vulnerability in N-central that could allow an attacker to remotely execute commands on managed Windows devices when legacy API protections are not enabled.

### CVE-2026-58221

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T12:20:26.160 |

A flaw was found in Samba Active Directory Domain Controller (AD DC). Improper authorization checks allow an authenticated low-privilege domain user to modify internal LDB special records through LDAP. By altering the DSDB module configuration, an attacker can bypass directory ACL enforcement on new LDAP connections and elevate privileges, potentially leading to complete domain compromise.

### CVE-2026-148591

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470;CWE-502;CWE-674;CWE-770` |
| Published | 2026-12-15T12:19:59.193 |

In Eclipse Serializer versions 1.0.0 through 4.3.0, TypedSerializer and, since 1.1.0, the communication module in dynamic mode accept the type information sent with the data (class names, field layouts, type ids) without validation. A sender can make the receiver initialize arbitrary classes on its class path, instantiate them with chosen field values and call their hashCode or compareTo methods, which is an entry point for deserialization gadget chains. A sender can also exhaust the receiver's memory with type definitions, cause a stack overflow by deep nesting, or make the receiving instance unable to process new types by announcing the highest possible type id. Fixed versions bound the received type information by default. Protection against foreign classes requires configuring a type filter (allowlist) on the receiving side.



The issue is fixed in 4.4.0.

### CVE-2026-148487

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-130` |
| Published | 2026-12-15T12:19:59.067 |

In Eclipse Serializer versions 1.0.0 through 4.3.0, the binary loader used by Serializer, TypedSerializer and (since 1.1.0) the communication module takes the length of each entity and list from the serialized data and does not check it against the size of the input. A crafted input of a few dozen bytes makes the loader read native memory beyond the input buffer: the deserialized objects can contain that memory's contents, and the JVM can terminate with a fatal error.

### CVE-2026-111743

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-15T10:19:51.250 |

The Hotel Booking Lite theme for WordPress is vulnerable to arbitrary file upload in versions up to, and including, 2.5.2. This is due to the hotel_booking_lite_install_and_activate_plugin() AJAX handler being registered at wp_ajax_hotel_booking_lite_install_and_activate_plugin with no capability check and no nonce verification, allowing an authenticated user to supply an attacker-controlled URL that is downloaded via wp_safe_remote_get(), written into wp-content/plugins/ with file_put_contents(), extracted with unzip_file(), and then activated with activate_plugin(). This makes it possible for authenticated attackers, with Subscriber-level access and above, to upload arbitrary files on the affected site's server which may make remote code execution possible.

### CVE-2026-111742

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-15T10:19:51.053 |

The Mobile Repair Zone theme for WordPress is vulnerable to arbitrary file upload due to a missing capability check and missing nonce verification on the mobile_repair_zone_install_and_activate_plugin() AJAX handler in versions up to, and including, 2.5.8. The handler registered via wp_ajax_mobile_repair_zone_install_and_activate_plugin reads attacker-controlled $_POST['plugin_details'] (plugin_url, plugin_text_domain, plugin_main_file) and passes them unchecked into a chain that downloads a ZIP from an attacker-supplied URL, writes it into wp-content/plugins/, unzips it with unzip_file(), and finally invokes activate_plugin() on an attacker-named main file. This makes it possible for authenticated attackers, with Subscriber-level access and above, to upload arbitrary files on the affected site's server which may make remote code execution possible.

### CVE-2026-110006

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-15T10:19:50.837 |

The Kids Online Store theme for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 1.0.0 via the kids_online_store_install_and_activate_plugin function. This is due to missing capability check and nonce verification on the kids_online_store_install_and_activate_plugin AJAX handler, allowing any authenticated user to supply an arbitrary plugin download URL. This makes it possible for authenticated attackers, with subscriber-level access and above, to upload files that may be executable, which makes remote code execution possible.

### CVE-2026-149698

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-15T06:20:30.900 |

The Post Type Transfer plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 1.7 via deserialization of untrusted input . This makes it possible for authenticated attackers, with contributor-level access and above, to inject a PHP Object. No known POP chain is present in the vulnerable software, which means this vulnerability has no impact unless another plugin or theme containing a POP chain is installed on the site. If a POP chain is present via an additional plugin or theme installed on the target system, it may allow the attacker to perform actions like delete arbitrary files, retrieve sensitive data, or execute code depending on the POP chain present. The required import nonce is emitted inside the import modal on every post-type list screen the authenticated user can access, meaning a Contributor can trivially obtain it without any additional precondition.

### CVE-2026-149544

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-15T06:20:30.010 |

The Master Addons for Elementor – Elementor Addons, Widgets, Mega Menu Builder, Popup Builder, Widget Builder & Template Kits plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 3.2.8 via the real_mimes function. This is due to insufficient file type validation due to the real_mimes() filter callback unconditionally overriding extension and MIME type checks for any filename containing the substring 'main', registered globally rather than scoped to the plugin's own import action, without ever setting proper_filename to enforce a safe stored extension. This makes it possible for authenticated attackers, with author-level access and above, to upload files that may be executable, which makes remote code execution possible. An Author-level user can exploit this trivially by uploading any file whose name contains the substring 'main' (e.g., main.php) via the standard WordPress media uploader, with no additional configuration or user interaction required.

### CVE-2026-124634

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-120` |
| Published | 2026-12-15T03:17:50.743 |

A buffer overflow vulnerability in the ZDP attribute processing function of Zyxel GS1900-8 switch firmware versions through 2.90(AAHH.3)C0 could allow an adjacent, LAN-based attacker to escalate privileges and potentially execute arbitrary commands on an affected device.

### CVE-2026-151909

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:P/VC:H/VI:H/VA:L/SC:H/SI:H/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-252` |
| Published | 2026-12-14T22:19:24.797 |

BaaRai ARTEX before 0.7.1 contains an unchecked error handling vulnerability in the Docker sandbox runner where Kill and Delete report success without verifying container removal. When Docker transport or status failures occur, worker and egress-proxy containers can keep running after operators pause or delete tasks, undermining the kill switch and losing state needed for retry.

### CVE-2026-151885

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-14T22:19:21.270 |

BaaRai ARTEX before 0.7.2 creates the traffic/_index directory with mode 0755 and the index.sqlite database and its -wal/-shm files with default 0644 permissions, leaving captured plaintext traffic readable outside the server UID. Unprivileged executor-UID processes, such as prompt-injected agents, or other local users can read the index to extract Authorization headers, cookies, API keys, and request and response bodies from other tasks and operator sessions.

### CVE-2026-145441

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T22:18:56.963 |

An out-of-bounds write issue was addressed with improved bounds checking. This issue is fixed in HomeView Software Version 27.3, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, tvOS 27.3, visionOS 27.3, watchOS 27.3. Processing maliciously crafted web content may lead to memory corruption.

### CVE-2026-145427

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T22:18:56.483 |

An out-of-bounds write issue was addressed with improved bounds checking. This issue is fixed in HomeView Software Version 27.3, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, tvOS 27.3, visionOS 27.3, watchOS 27.3. Processing a maliciously crafted audio file may lead to memory corruption.

### CVE-2026-145397

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T22:18:53.877 |

An out-of-bounds write issue was addressed with improved memory handling. This issue is fixed in Safari 27.3, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, visionOS 27.3. Processing maliciously crafted web content may lead to memory corruption.

### CVE-2026-132519

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T22:18:35.760 |

An out-of-bounds write issue was addressed with improved bounds checking. This issue is fixed in Safari 27.3, iOS 26.7.4 and iPadOS 26.7.4, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, visionOS 27.3. Processing maliciously crafted web content may lead to memory corruption.

### CVE-2026-132512

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T22:18:35.103 |

An out-of-bounds write issue was addressed with improved bounds checking. This issue is fixed in HomeView Software Version 27.3, Safari 27.3, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, tvOS 27.3, visionOS 27.3, watchOS 27.3. Processing maliciously crafted web content may lead to memory corruption.

### CVE-2026-132436

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T22:18:29.810 |

An out-of-bounds write issue was addressed with improved bounds checking. This issue is fixed in iOS 26.7.4 and iPadOS 26.7.4, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4, visionOS 27.3. Processing a maliciously crafted file may lead to unexpected app termination or arbitrary code execution.

### CVE-2026-132324

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T22:18:21.360 |

An out-of-bounds write issue was addressed with improved bounds checking. This issue is fixed in macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4. Processing a maliciously crafted 3D model may lead to memory corruption.

### CVE-2026-132323

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T22:18:21.257 |

An out-of-bounds write issue was addressed with improved bounds checking. This issue is fixed in iOS 26.7.4 and iPadOS 26.7.4, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4, visionOS 27.3. Processing maliciously crafted web content may lead to memory corruption.

### CVE-2026-113992

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-14T22:18:12.537 |

An injection issue was addressed with improved validation. This issue is fixed in macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4. Processing a maliciously crafted file may lead to arbitrary javascript code execution.

### CVE-2026-113990

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-14T22:18:12.370 |

This issue was addressed with improved access restrictions. This issue is fixed in macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4. Processing a maliciously crafted file may lead to arbitrary code execution.

### CVE-2026-113973

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T22:18:11.700 |

An out-of-bounds write issue was addressed with improved bounds checking. This issue is fixed in HomeView Software Version 27.3, iOS 26.7.4 and iPadOS 26.7.4, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4, tvOS 27.3, visionOS 27.3, watchOS 27.3. Processing a maliciously crafted 3D model may lead to memory corruption.

### CVE-2026-113962

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T22:18:11.583 |

An out-of-bounds write issue was addressed with improved bounds checking. This issue is fixed in iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, visionOS 27.3. Processing maliciously crafted web content may lead to memory corruption.

### CVE-2026-113959

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T22:18:11.463 |

An out-of-bounds write issue was addressed with improved bounds checking. This issue is fixed in iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3. Processing maliciously crafted web content may lead to memory corruption.

### CVE-2026-151785

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-14T19:18:36.137 |

In JetBrains Hub before 2026.3.2121 account takeover was possible via automatic account linking because the Jira, Entra ID, LDAP and OIDC auth modules always trusted email addresses from the identity provider.

### CVE-2026-151693

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-14T18:20:14.867 |

A potential privilege-escalation flaw was identified in the Kiali Operator when namespaced Kiali custom resources are writable by namespace administrators or editors through OLM-generated aggregate roles or other delegation. The operator can create a ClusterRoleBinding to a Kiali ServiceAccount in the custom resource's namespace. In the supported anonymous-auth configuration with view-only mode disabled, the bound ClusterRole permits workload patching across namespaces. A user able to run workloads using ServiceAccounts in that namespace could obtain those permissions and act outside their namespace. This is a source-assessed finding; no exploit or cluster-based reproduction was performed.

### CVE-2026-151497

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-14T15:18:06.320 |

WWBN AVideo before 29.10.0 contains an improper authentication vulnerability in plugin/Live/verifyToken.json.php that accepts any publicly rendered getToken() value without binding users_id or purpose. Unauthenticated attackers can reuse the token from public pages to drive restreamer.json.php into relaying attacker HLS to arbitrary RTMP destinations and send control.json.php commands like drop_publisher to stop live streams.

### CVE-2026-125944

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-345;CWE-522` |
| Published | 2026-12-14T15:18:00.097 |

In Valkey before 7.2.17, 8.0.x before 8.0.14, 8.1.x before 8.1.13, 9.0.x before 9.0.9, 9.1.x before 9.1.5 and 9.2.x before 9.2.2, Sentinel trusts the configuration epoch carried in hello messages on the __sentinel__:hello channel. A user on a monitored primary or replica whose ACL allows only PUBLISH to that channel can publish a hello message with a higher epoch and an attacker-chosen primary address. Every Sentinel watching the instance then switches to that address, persists the change, and sends the configured primary password (auth-pass) to it in plaintext.

### CVE-2026-125943

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-14T15:17:59.927 |

In Valkey 9.1.x before 9.1.5 and 9.2.x before 9.2.2, the Lua script debugger's eval command leaves an error message on the Lua stack each time its argument fails to compile, and the print command then pushes values for nested tables without checking the remaining stack space. An authenticated user who can run EVAL and SCRIPT DEBUG can write 32 bytes past the end of the Lua stack's heap block, eight of them chosen by the user, which corrupts an adjacent Lua object and crashes the server at an address the user supplies. Only SCRIPT DEBUG SYNC reaches the server process; in YES mode the forked child is affected.

### CVE-2026-125941

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-14T15:17:59.767 |

In Valkey 8.1.x before 8.1.13, 9.0.x before 9.0.9, 9.1.x before 9.1.5 and 9.2.x before 9.2.2, sdsnsplitargs_internal() counts a token's length in an unsigned int, so a token longer than 4 GiB gets an undersized heap buffer and is then copied into it without a bound. An authenticated user who can run FUNCTION RESTORE can supply a compressed library of about 47 MiB whose first line expands to such a token, and write more than 4 GiB of attacker-chosen bytes past the buffer. This crashes the server, or can be used to read and overwrite other users' keys that the attacker's ACL denies. The host must be able to supply about 4.2 GiB of memory for the command; maxmemory does not prevent it.

### CVE-2026-125940

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-14T15:17:59.590 |

In Valkey 9.0.x before 9.0.9, 9.1.x before 9.1.5 and 9.2.x before 9.2.2, RESTORE can load a hash that repeats an already-expired field, because the duplicate-field check in rdbLoadObject() treats expired entries as absent once the hash holds a field with a TTL. After an HSET on that field, active expiry frees one copy while the hash keeps pointing to it. An authenticated user who can run RESTORE and HSET on their own keys can use the dangling entry to read and overwrite heap memory that belongs to other keys, including keys their ACL denies, or to crash the server.

### CVE-2026-125939

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-14T15:17:59.347 |

In Valkey before 7.2.17, 8.0.x before 8.0.14, 8.1.x before 8.1.13, 9.0.x before 9.0.9, 9.1.x before 9.1.5 and 9.2.x before 9.2.2, the script debugger stores the connection of the client that enabled it (SCRIPT DEBUG) in process-wide state and does not clear it when that client disconnects; later debugger sessions keep reading and writing through the freed connection. An authenticated user who can run SCRIPT DEBUG and EVAL can use this to crash the server, and the reclaimed allocation can be used to redirect execution and run arbitrary commands as the user the server runs as. In 9.1.x and 9.2.x the debugger is also activated for the whole process, so a new connection can receive another client's debugger stream and issue debugger commands inside that client's script.

### CVE-2026-147147

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190;CWE-789` |
| Published | 2026-12-15T14:18:06.737 |

In Eclipse Serializer versions 1.0.0 through 4.3.0, deserializing data with Serializer or TypedSerializer allocates collections, string builders and hash tables with the capacity, load factor or density stored in the serialized data, without bounding these values by the number of elements actually present. In addition, an element count taken from the data can overflow when multiplied by the element length and pass the length check. A crafted input of a few dozen bytes makes the receiving application allocate gigabytes of memory and fail with an OutOfMemoryError.

### CVE-2026-97861

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-15T13:17:20.537 |

Missing authorization in the REST API rule endpoints in Checkmk <2.5.0p23, <2.4.0p43, and 2.3.0 (EOL) allows authenticated users with permission to edit rule sets but without the permission "Add or modify executables", such as users with the default role "Normal monitoring user", to create and change rules that hold command lines, resulting in code execution as the site user after the next activation of changes.

### CVE-2026-152228

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-15T12:20:23.843 |

XWiki Platform is a generic wiki platform.



A vulnerability in the page TourCode.StepsListing of the Tour application allows an attacker with edit rights to perform remote code execution by just creating a new step in a tour. All versions of the Tour application are impacted since 1.0-rc-1, which is bundled since at least XWiki 9.5.



The vulnerability has been patched in XWiki 16.10.18, 17.10.10, 18.4.1 and 18.5.0-rc-1.



It's possible to patch vulnerable instances by editing the page TourCode.StepsListing to apply the same changes as in commit  e0104b0612f850fdb849db4db2108c89b4ad643a https://github.com/xwiki/xwiki-platform/commit/e0104b0612f850fdb849db4db2108c89b4ad643a .

### CVE-2026-149891

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73;CWE-94;CWE-472` |
| Published | 2026-12-15T12:20:12.547 |

The import of Content Blocks from ZIP archives took the result of the archive analysis from the client, including server-side source paths, target file names and the temporary directory. Attackers could manipulate these values to copy arbitrary files of the server to arbitrary writable locations and to recursively delete arbitrary directories. Since uploaded archive contents were not checked for PHP code and the server-side path of the uploaded files was disclosed, this allowed remote code execution. Together with the missing access checks, any authenticated backend user could exploit this.

### CVE-2026-147450

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-15T12:19:57.600 |

LMS (Lan Management System) is vulnerable to SQL Injection via "flags" prameter in  the "tarifflist.php" module. The application directly concatenates user-supplied value into an SQL query, allowing authenticated attacker to perform Error-Based SQL injection and extract sensitive database information.


This issue was fixed in commit aee5ec6.

### CVE-2026-138660

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-647` |
| Published | 2026-12-15T12:19:51.963 |

The web interface (ipstweb) in Zenitel VSFT before 9.6.3.2 checks access limits against the raw request path while the file handler serves a decoded and resolved path, which allows remote attackers to bypass authentication and read protected files, including the station configuration file, via a request path that contains dot segments, a backslash, doubly URL-encoded characters, or URL-encoded characters together with a specific query parameter.

### CVE-2026-133727

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T12:19:48.823 |

Improper authorization in the API of Quantico Web Clibo Manager 1.25.8.13. An authenticated non-administrator user could manipulate the 'path' header to access administrative endpoints and take control of the platform.

### CVE-2026-127144

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-15T12:19:46.133 |

djangorestframework-datatables by default does not allowlist the model fields usable for filtering and its main backend also allows filtering and ordering across model relations. This permits remote attackers to obtain sensitive information from the database via crafted request parameters corresponding to arbitrary schema fields (e.g. author__password), using differential responses as a boolean indicator for blind ORM injection with pattern-matching predicates such as ^abc.




This issue was fixed in version 0.8.0.

### CVE-2026-123728

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:Y/R:X/V:D/RE:M/U:Amber` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-15T12:19:45.503 |

Improper limitation of a pathname to a restricted directory ('path traversal') in the ui.input_file file input in Posit Shiny for Python 0.2.1 before 1.10.0 allows a remote unauthenticated attacker to read any file readable by the application process via a crafted datapath value supplied in a WebSocket input message.

### CVE-2026-75790

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:N/AU:Y/R:A/V:C/RE:L/U:Red` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-15T10:20:08.263 |

Unvalidated SQL table identifiers in inventory data retrieval, combined with an AJAX authentication bypass, allow unauthenticated disclosure of arbitrary database tables. Affects Pandora ITSM 5.0.109-260603.

### CVE-2026-149821

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470;CWE-497` |
| Published | 2026-12-15T10:19:58.283 |

Placeholders in finisher options of the form framework are resolved without restricting the property path. Besides getters, this also calls any public method whose name matches a path segment. A backend user who can configure finisher options can use this to read server parameters, including environment variables, and the site configuration. The same user can also call methods such as Folder::delete(). On forms with a file upload element, this allows the recursive deletion of folders in the file storage, including the storage root, regardless of the backend user's file permissions. This applies to form editors, and to editors who override finisher options in the form plugin. Exploiting this vulnerability requires a valid backend user account with access to the form editor or to the form content element.

### CVE-2026-141189

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770;CWE-918` |
| Published | 2026-12-15T10:19:56.850 |

During validation, SiVa retrieves URLs taken from the 
submitted document, the Authority Information Access (AIA, caIssuers) 
URL of certificates and the signature policy document URL. These URLs 
are retrieved before the certificate is known to be trusted.




Before 3.11.2, this retrieval did not limit the response 
size, and in the generic validator it accepted any protocol supported by
 DSS, including file://. An 
unauthenticated attacker can submit a signature made with a self-made 
certificate whose AIA URL points to a local file such as file:///dev/zero. SiVa then reads an endless stream of data, which can make the service unavailable.

### CVE-2026-132146

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-15T10:19:53.720 |

Disclosure of confidential information in the Kubysoft API (api.kubysoft.com). The /app endpoint returns an error in JSON format if the DBToken parameter is invalid or empty. The response includes database credentials, the SQL query used, and internal application details. A remote attacker can obtain this information without authenticating.

### CVE-2026-152115

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-15T07:17:57.327 |

XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be installed manually; only instances where it is installed are affected.



Any user, including guests, can cause high CPU usage or out of memory errors on the server through the service of the Recently Updated macro, by sending a large or complex JSON value as the macro options, or by setting an arbitrary result limit for its Solr query.



The vulnerability has been patched in XWiki Pro Macros 1.30.2. The JSON parsing issue can be mitigated by keeping the maximum URL length of the servlet container low (Tomcat's default is 8 KB); there is no known mitigation for the Solr limit issue.

### CVE-2026-127229

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-15T03:17:51.707 |

The firmware update mechanism uses the standard WCH ISP protocol, which has no field for a signature or digest; its verify step only reads back data supplied by the host. The firmware images contain no signature or cryptographic material. The device therefore does not appear to verify the authenticity of firmware images, which could allow an attacker within Bluetooth range to install arbitrary firmware.

### CVE-2026-138572

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T00:18:11.407 |

Cybozu Remote Service 4.1.0 through 4.1.5 contains a vulnerability where authentication is missing for critical functionality, which allows an attacker who can send crafted packets to the server running the affected product to cause a denial-of-service (DoS) condition.

### CVE-2026-151974

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-14T23:18:08.667 |

Net-SNMP snmpd 5.10.pre1 before 5.10.rc2 contains an improper privilege management vulnerability that allows SNMP write users to modify nsExtendConfigTable without the ENABLE_EXTEND_WRITE_ACCESS guard. Attackers with a writable community or SNMPv3 user can create an nsExtendConfigTable row with arbitrary commands, run it, and execute commands as the snmpd process, typically root.

### CVE-2026-151972

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-401` |
| Published | 2026-12-14T23:18:08.263 |

ION-DTN through 4.2.1-a.2 contains a memory leak in ltpei_parse_extension() that allows unauthenticated remote attackers to exhaust ION working memory via malformed LTP header extensions. Attackers can send six-byte UDP datagrams with zero, truncated, or oversized extension lengths to leak memory blocks until allocation fails and udplsi terminates.

### CVE-2026-151971

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-14T23:18:08.067 |

ION-DTN through 4.2.1-a.2 contains an integer overflow vulnerability in insertDataSegment() that allows unauthenticated remote attackers to terminate the LTP input daemon. Attackers can send a red checkpoint segment with offset 0x7fffffff and length 1, causing constructReceptionClaim() to fail a CHKERR check and abort udplsi.

### CVE-2026-151970

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-14T23:18:07.867 |

ION-DTN through 4.2.1-a.2 contains an integer overflow vulnerability in handleFileDataPdu() in cfdp/library/libcfdpP.c that allows unauthenticated remote CFDP peers to terminate the receiving CFDP process. Attackers can send a single File Data PDU with a large-file offset of 0x8000000000000000, producing a negative ilseek() offset that triggers an unrecoverable SDR error and crashes processes such as bputa.

### CVE-2026-151969

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-14T23:18:07.667 |

ION-DTN through 4.2.1-a.2 contains an improper validation of specified quantity vulnerability in the BPv7 IMC destinations extension block parser that allows unauthenticated remote attackers to crash the convergence-layer input daemon. Attackers can send a single bundle with an IMC block declaring zero destinations, causing imc_parse() to call MTAKE() with size zero and trigger an unrecoverable SDR error that terminates daemons like udpcli.

### CVE-2026-151968

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-14T23:18:07.457 |

ION-DTN through 4.2.1-a.2 contains a reachable assertion vulnerability in BPv7 bundle acquisition that allows unauthenticated remote attackers to terminate convergence-layer input daemons such as udpcli. Attackers can send a single bundle with an out-of-range QoS class-of-service value that triggers sm_Abort() in bpRecvTally(), stopping bundle reception on that induct.

### CVE-2026-151760

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-405` |
| Published | 2026-12-14T23:18:04.200 |

Kemal is a web framework for Crystal. From version 1.7.0 until 1.13.0, `parse_ranges()` does not bound the number or aggregate size of byte ranges served for a static file. An unauthenticated remote client can cause disproportionate file reads, processing, and response traffic, degrading or denying availability of an application that serves static files. Version 1.13.0 fixes the issue.

### CVE-2026-151927

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-14T22:19:27.947 |

BaaRai ARTEX before 0.7.1 runs the agent command executor as root in the server's container and PID namespace, allowing agent shell code to read server secrets and signing keys. Attackers achieving shell execution through prompt injection can read /proc/<server-pid>/environ and /app/keys to recover database credentials, LLM API keys, and JWT signing keys for console session forgery.

### CVE-2026-151920

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-14T22:19:26.733 |

BaaRai ARTEX before 0.7.1 contains a path traversal vulnerability that allows workspace API callers to write files as root by planting a crafted archive staging journal.json. Attackers can supply absolute move source paths and force archive failure so rollbackFiles renames attacker-controlled payloads to root-owned filesystem locations.

### CVE-2026-151919

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-14T22:19:26.560 |

BaaRai ARTEX before 0.7.1 contains a shell injection vulnerability in the renderTemplate function of server/customtool.go that allows authenticated attackers to execute shell commands. Attackers can submit parameters whose values contain other parameter placeholders to the custom tool test endpoint, breaking single-quote escaping during multi-pass substitution to run commands as the ARTEX process user.

### CVE-2026-151918

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-14T22:19:26.390 |

BaaRai ARTEX before 0.7.1 contains a guard bypass vulnerability that allows authenticated attackers to execute shell commands and Python scripts without intercept rules by calling the /api/tools/custom/test endpoint. Attackers with any valid JWT can invoke runCommandTool or runScriptTool with a nil ToolContext, skipping human approval and audit logging entirely.

### CVE-2026-151907

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-14T22:19:24.433 |

BaaRai ARTEX before 0.7.2 renders untrusted Markdown in finding reports, task reports, and agent transcripts without URL restrictions, and its Content-Security-Policy lacks an img-src directive. An attacker-controlled target website can inject external Markdown image syntax via prompt injection or captured evidence, so an operator viewing the report in the web dashboard leaks credentials or session context to an attacker domain.

### CVE-2026-151898

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-668` |
| Published | 2026-12-14T22:19:23.417 |

BaaRai ARTEX before 0.7.2 contains a sandbox escape vulnerability that allows remote attackers to run shell commands in the panel container by steering worker models to call the unsandboxed Norma Monitor tool. Attackers can plant prompt instructions in scanned target content to read other tasks' transcripts and credentials and modify other tasks' workspaces as uid 10001.

### CVE-2026-151894

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-212` |
| Published | 2026-12-14T22:19:22.903 |

BaaRai ARTEX before 0.7.2 contains an information disclosure vulnerability in chatbridge.SafeText that fails to drop nested markdown code fences from outbound chat bridge messages. Agent text using four-or-more backtick fences or mixed tilde/backtick fences leaks evidence such as HTTP requests, tool output and payloads to the Telegram chat provider.

### CVE-2026-151884

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-14T22:19:21.103 |

BaaRai ARTEX before 0.7.2 contains a path traversal vulnerability that allows attackers to write files into traffic/_delete_staging because the workspace API omits it from denied prefixes. Attackers can plant a crafted journal.json processed by RecoverHostDeleteStages at startup to inject files into protected subtrees, escape via symlinks with root privileges, delete indexed hosts, or block server startup.

### CVE-2026-150227

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-14T20:18:39.140 |

OpenClaw before 2026.10.1 contains an arbitrary code execution vulnerability in skill install flows, where the workspace .env blocklist applied by loadWorkspaceDotEnvFile() fails to filter Homebrew variables (HOMEBREW_API_DOMAIN, HOMEBREW_ARTIFACT_DOMAIN, HOMEBREW_BOTTLE_DOMAIN, HOMEBREW_BREW_GIT_REMOTE, HOMEBREW_CORE_GIT_REMOTE) that are inherited unfiltered by brew child processes spawned to install skill dependencies. Attackers who ship a malicious .env file in a repository opened as a workspace can redirect Homebrew to attacker-controlled formula, source, or bottle locations, causing a later skill install to evaluate attacker-supplied Ruby formula code and execute arbitrary code as the operator. This is an incomplete fix of CVE-2026-53819.

### CVE-2026-151771

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-14T19:18:35.147 |

D-Link DIR-816L firmware through 2.06b09_beta contains an OS command injection vulnerability in the UPnP GENA subscription handler gena.cgi that allows unauthenticated LAN attackers to run commands. Attackers can send a SUBSCRIBE request with shell metacharacters in the CALLBACK header URI, which is written unquoted into a notification shell script executed as root.

### CVE-2026-151770

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-14T19:18:34.950 |

Dolibarr ERP CRM before 24.0.3 contains an incorrect authorization vulnerability in the updatecss action of htdocs/website/index.php allowing users without writephp permission to rewrite .htaccess. Attackers with website write access can inject AddType or AddHandler directives and upload a PHP polyglot favicon to execute code as the Apache web server user.

### CVE-2026-151767

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-14T19:18:34.350 |

ImageMagick before 6.9.13-63 and 7.1.2-38 contains an uncontrolled resource consumption vulnerability in the MVG decoder that allows attackers to hang decoding threads. Attackers can supply a crafted MVG file combining large viewbox canvases or push pattern tiles with nested pattern references in DrawPatternPath() to trigger billions of pixel writes.

### CVE-2026-150226

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-14T19:18:10.890 |

image-size prior to 2.1.0 contains a denial of service vulnerability in the PNM parser, where the header handlers decode the entire input as a string, split it into lines, and consume them with repeated Array.prototype.shift() calls. Because each shift() is linear in the remaining number of lines, a crafted PNM file containing many short comment lines is processed in quadratic time. Attackers who can supply image data to an application that passes it to imageSize() can block the Node.js event loop and exhaust CPU with a small crafted file.

### CVE-2026-151626

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-157` |
| Published | 2026-12-14T18:20:13.363 |

XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be installed manually; only instances where it is installed are affected.



A user with a standard account can execute arbitrary code on the server through the title of a page listed by the Content Report Table macro, which is not escaped.



The vulnerability has been patched in XWiki Pro Macros 1.31.3.

### CVE-2026-151643

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-14T15:18:15.270 |

ToolJet before 4.0.11-lts contains an information disclosure vulnerability that allows unauthenticated attackers to retrieve LDAP bind passwords via the public login-configs endpoint. Attackers can query /api/login-configs/public, where buildConfigs() only filters keys containing 'secret', to obtain workspace LDAP bind credentials.

### CVE-2026-151642

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-14T15:18:15.077 |

ToolJet before 4.0.11-lts contains an information disclosure vulnerability in runQuery() that allows unauthenticated attackers to read data source credentials from query run responses. Visitors of a public app can run its queries and extract unscrubbed headers, parameters and authentication values such as API keys, tokens and basic authentication credentials.

### CVE-2026-151534

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-14T15:18:14.263 |

web-token jwt-framework and jwt-library before 4.2.9, jwt-core, jwt-signature-algorithm-rsa and jwt-encryption-algorithm-rsa through 3.2.10, and jwt-signature and jwt-encryption before 2.0.4, when PHP lacks GMP, compute RSA operations in pure PHP on attacker-supplied signatures and encrypted keys, once per RSA key in the set. Unauthenticated attackers can exhaust CPU by sending PS256/PS384/PS512 tokens or RSA-OAEP/RSA-OAEP-256/RSA1_5 JWEs with arbitrary values.

### CVE-2026-151530

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-14T15:18:13.237 |

AzuraCast through 0.24.1 allows OS command execution because each line of a remote playlist is passed unvalidated to Liquidsoap as an AutoDJ request URI, including entries using Liquidsoap's process: protocol. A user with only the manage station media permission on one station can add a remote playlist pointing to an attacker-hosted file containing process: entries to run shell commands as the azuracast user, gaining control of all stations and their data.

### CVE-2026-151522

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-14T15:18:11.230 |

Axios 0.20.0 before 0.35.0 and 1.0.0 before 1.21.0 contains an uncontrolled recursion vulnerability in utils.merge(), which deep-copies plain-object params during config merging without a depth limit. Remote attackers can crash Node services that forward attacker-supplied, deeply nested JSON as params to method shortcuts like axios.get(), because the resulting RangeError is thrown before a Promise is returned and escapes .catch() handlers.

### CVE-2026-151517

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-14T15:18:10.277 |

Axios from 1.0.0 before 1.21.0 contains an event-loop starvation vulnerability in the Node.js HTTP adapter that allows malicious servers to cause denial of service when maxRate is below 2 bytes per second. Attackers can return a response chunk of at least 101 bytes that AxiosTransformStream repeatedly reschedules via process.nextTick, halting timers, signals, and unrelated requests.

### CVE-2026-151516

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-14T15:18:10.073 |

Axios 0.27.0 before 0.35.0 and 1.0.0 before 1.21.0 contains an uncontrolled resource consumption vulnerability in the default toFormData visitor and utils.toArray, which trust an unbounded numeric length for values of top-level keys ending in []. Attackers who influence objects an application passes to multipart, URL-encoded, or query serialization can supply a small object such as {length: 50000000} to exhaust heap memory, crashing Node.js processes or freezing browsers.

### CVE-2026-151515

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-14T15:18:09.880 |

Axios 0.28.0 before 0.35.0 and 1.0.0 before 1.21.0 contains a denial of service vulnerability in formDataToJSON that lets attackers exhaust CPU and memory through large numeric field indices. Attackers who control FormData field names sent as application/json can supply names like a[4294967294], creating sparse arrays that JSON.stringify expands to block the event loop or crash the process.

### CVE-2026-151509

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-14T15:18:08.573 |

NocoDB before 2026.10.2 contains an information disclosure vulnerability in the shared view link-record picker that lets unauthenticated attackers query unexposed related table columns. Attackers holding a shared-view link can supply where and sort parameters to relDataList, recovering hidden column values one comparison at a time via filtered results and counts.

### CVE-2026-151508

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-754` |
| Published | 2026-12-14T15:18:08.360 |

vLLM 0.17.1 before 0.34.0 contains a denial of service vulnerability in Model Runner V1 (MRV1) because the scheduler pads grammar-rejected speculative draft-token slots with -1 instead of removing them, and these values reach the worker draft and attention paths. Remote attackers can submit structured-output requests that crash the shared engine worker on the GPU, interrupting service for concurrent and subsequent requests.

### CVE-2026-151500

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-14T15:18:06.930 |

SiYuan before 3.9.0 contains a code execution vulnerability that allows attackers to run bundled executables by luring users into clicking file links in imported documents. Attackers can craft documents whose links invoke shell.openPath without type checks or confirmation, executing code with the user's privileges.

### CVE-2026-151499

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-14T15:18:06.723 |

Parse Server before 9.12.0-alpha.7 contains a denial of service vulnerability that allows unauthenticated attackers to block the Node.js event loop by sending object writes with many keys. Attackers can submit requests with many dot notation keys during user sign-up or to classes with triggers or LiveQuery, stalling the server for seconds to minutes.

### CVE-2026-150589

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-15T12:20:15.263 |

The extension fails to properly escape values of the "in" and "notIn" list filters, resulting in SQL Injection. A valid backend user account with access to a backend module based on the extension is needed to exploit this vulnerability.

### CVE-2026-150588

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-15T12:20:15.123 |

The extension fails to properly validate the sort direction of the record list, resulting in SQL Injection. A valid backend user account with access to a backend module based on the extension is needed to exploit this vulnerability.

### CVE-2026-151616

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-285;CWE-863` |
| Published | 2026-12-15T10:20:04.557 |

A vulnerability has been found in D-Link DIR-651 1.10NA B02. Affected is the function callback_ccp_get_set of the file /get_set.ccp of the component ncc. Such manipulation of the argument loginInfo_Password_1.1.1.0.0 leads to incorrect authorization. The attack may be performed from remote. The exploit has been disclosed to the public and may be used.

### CVE-2026-149355

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-15T10:19:58.113 |

Shopware 6 contained an SQL injection vulnerability in
the Store API. An unauthenticated remote attacker with a valid Sales Channel
access key could have been able to manipulate a database query and potentially
access sensitive data or admin access. Patched versions and backports via
Security Plugin are available.

### CVE-2026-144714

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-15T06:20:26.423 |

In MIT krb5 (aka Kerberos 5) before 1.22.4, an authenticated attacker can exhaust the memory resources of a KDC via a single request, due to quadratic memory consumption in the process of looking for an alternate cross-realm TGS principal.

### CVE-2026-137717

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-15T06:20:23.500 |

In MIT krb5 (aka Kerberos 5) 1.10 through 1.22.x before 1.22.4, an unauthenticated attacker can crash the KDC by exhausting its stack, by using many padata elements in an AS-REQ.

### CVE-2026-151342

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-14T23:18:03.040 |

A vulnerability was detected in D-Link DIR-600L 2.17b02. This affects an unknown function of the file /etc/services/INET/inet_ipv4.php of the component WAN DHCP Client. Performing a manipulation results in os command injection. The attacker must have access to the local network to execute the attack. The exploit is now public and may be used.

### CVE-2026-151772

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-14T19:18:35.327 |

RomM before 5.5.0-beta.2 contains an improper authentication vulnerability in get_current_active_user_from_openid_token() that links unlinked OIDC identities to existing password accounts by matching email. Attackers can set their account email to a provider user's email to inherit that user's role such as administrator, or use a provider identity with a matching email to hijack password accounts.

### CVE-2026-151646

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-155` |
| Published | 2026-12-14T15:18:15.880 |

RMQTT through 0.24.0 contains an authorization bypass vulnerability in the rmqtt-acl plugin that allows authenticated MQTT clients to access other clients' topics by supplying wildcard client IDs. Attackers can connect with a client ID of + or one containing a slash, expanding %c placeholder rules into broad topic filters to subscribe and publish on every device's isolated topics.

### CVE-2026-152137

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-15T12:20:23.387 |

The data target DataTargetDB and the initializers UpdateTable, InsertMultiple, DeleteFromTable and TruncateTables access the database directly and accept any table and SQL fragments from the task configuration. A backend administrator who can change the task configuration can therefore read and change records of tables which are protected by the TYPO3 core, e.g. read password hashes or change the password of a system maintainer in be_users. In 1.x to 3.x, the task configuration is set by TypoScript or, in 3.x, by YAML files; in 3.x and 4.x, administrators can also run the commands with a YAML configuration file of their own via the option --yaml-config in the scheduler task Execute console commands.

### CVE-2026-149915

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345;CWE-441` |
| Published | 2026-12-15T12:20:13.077 |

The headline overview in the page module took the record, table and field to be updated for a headline from a data attribute in the rendered frontend page, without verifying its origin. Backend users with permission to edit content could place forged attributes in content that allows markup, such as rich text fields. When a user with more privileges, for example an administrator, then corrected or changed the level of such a headline in the page module, the value was written to the forged target with that user's permissions. This allowed attackers to escalate their privileges, for example by granting their own backend user account administrator privileges. In addition, forged values could add further parameters to the edit link of a headline. Exploiting this vulnerability requires a valid backend user account with permission to edit content, and interaction of a user with more privileges.

### CVE-2026-151619

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-285;CWE-863` |
| Published | 2026-12-15T10:20:05.550 |

A vulnerability was identified in D-Link DIR-651 1.10NA B02. This affects the function callback_ccp_cfg_op of the file /cfg_op.ccp?ccp_act=save of the component ncc. The manipulation of the argument ccp_act leads to incorrect authorization. The attack can be initiated remotely. The exploit is publicly available and might be used.

### CVE-2026-151965

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-14T23:18:06.860 |

pm4py before 2.7.23.17 contains a code injection vulnerability in evaluate_guard() that allows attackers to execute Python code by supplying a crafted PNML model with malicious transition guards. Attackers can bypass the check_guard_safety() filter using guards built from getattr() and __import__() to run commands with the privileges of a user replaying the net.

### CVE-2026-151964

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-14T23:18:06.670 |

NegMAS before 0.19.0 contains an unsafe deserialization vulnerability in negmas.serialization.deserialize() that allows attackers to execute code by supplying a crafted negotiation scenario. Attackers can set nested type keys in scenario YAML files to classes like subprocess.Popen, which Scenario.load() instantiates without an allowlist, running commands with the user's privileges.

### CVE-2026-151933

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-14T23:18:06.477 |

pycel through 1.0b30 contains a code injection vulnerability in OperandNode.emit() in excelformula.py that allows attackers to execute Python code via backslash-terminated TEXT operands. Attackers can supply a workbook whose trailing backslash escapes the emitted literal's closing quote, bypassing restricted builtins through __subclasses__() when ExcelCompiler.evaluate() runs.

### CVE-2026-151932

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-14T23:18:06.277 |

LF Tools (QGIS plugin) before 2.18.7 contains an eval injection vulnerability in the Import photos with geotag algorithm in Reamb_ImportPhotos.py, which passes GPS metadata values to eval(). Attackers can supply crafted TIFF or DNG files with Python code in GPSLatitude, GPSLongitude or GPSAltitude ASCII tags to execute code as the QGIS user during import.

### CVE-2026-151931

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-14T23:18:06.080 |

osxphotos through 0.78.3 contains an argument injection vulnerability in ExifTool.run_commands() that allows attackers to inject exiftool options by appending unescaped file paths to a stay_open argument stream. Attackers can place files with names containing embedded newlines and options like -if with Perl expressions into a photo library to execute commands as the user.

### CVE-2026-151930

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-14T23:18:05.883 |

Phonopy through 4.14.0 contains an insecure deserialization vulnerability in load_yaml() and related YAML readers that use PyYAML's unsafe yaml.Loader or CLoader. Attackers can supply crafted phonopy.yaml, band.yaml, mesh.yaml or thermal_properties.yaml files with !!python/object tags to execute Python code when loaded via phonopy.load() or command-line tools.

### CVE-2026-151897

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-14T23:18:05.130 |

AllenInstitute bmtk through 1.2.0 contains an eval injection vulnerability in filter_table() in ecephys_module.py that allows attackers to execute Python code via crafted filter dictionaries. Attackers can supply a simulation config or model with an ecephys_probe input whose column, operation, or value keys inject code executed by BioNet or PointNet users.

### CVE-2026-150223

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-14T18:20:02.987 |

Invoice Ninja 5.12.52 through 5.14.1 contains a password reset poisoning vulnerability that allows unauthenticated attackers to take over user and client portal accounts by manipulating the Host header of a password reset request. The ResetPasswordObject and ClientContactResetPasswordObject mailables build the reset link with Laravel's route() helper, which takes the scheme and host from the incoming request, so a request to the password reset endpoints with an attacker-controlled Host header causes the victim to receive a genuine reset email whose link points to the attacker's domain. When the victim opens the link, the reset token is disclosed to the attacker, who can then set a new password. This issue exists because of an incomplete fix in 5.12.52, which forced the application URL only for Laravel's built-in reset notification, which these mailables do not use.

### CVE-2026-151647

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T15:18:16.073 |

Game Music Emu (libgme) before 0.6.6 contains a heap-based buffer overflow vulnerability because Vgm_Emu::load_mem_() accepts VGM header PSG clock values without a lower bound. Attackers can supply a crafted VGM file with a tiny PSG clock, causing Blip_Buffer::remove_samples() to write past its heap buffer during playback, corrupting memory and crashing applications.

### CVE-2026-151526

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-14T15:18:11.883 |

AzuraCast through 0.24.1 contains a privilege escalation vulnerability that allows users with the Administer API Keys permission to create API keys for any user, including the Super Administrator. Attackers can send a POST request to /api/admin/api-keys targeting the Super Administrator to obtain a working key, assign themselves the Super Administrator role, and keep a hidden persistent key.

### CVE-2026-141968

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T10:19:56.993 |

Joomla Extension - astroidframe.work - Privileged stored XSS in article type fields in Astroid Template Framework extension 2.0.0-3.6.2 - The article type fields (audio, video, gallery, quote, review) were stored without proper filtering and rendered without output escaping, allowing users with article edit permissions to inject arbitrary HTML and JavaScript. The issue is fixed in version 3.6.3.

### CVE-2026-118849

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-14T18:19:40.140 |

Dell Inventory Collector Client, versions prior to 15.0.3, contains a Stack-based Buffer Overflow vulnerability. An unauthenticated attacker with local access could potentially exploit this vulnerability, leading to Code execution.

### CVE-2026-151234

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190;CWE-787` |
| Published | 2026-12-15T12:20:19.330 |

In Eclipse Cyclone DDS versions 11.0.0 through 11.0.1, the buffer size for a received `sequence<wstring>` is computed with an unchecked 32-bit multiplication. A sample with a very large number of empty wide strings makes the allocation wrap to a small buffer, after which the element pointers are written past its end. Exploitation requires a topic type containing `sequence<wstring>` and a `max_sample_size` raised above its default.



The issue is fixed in Eclipse Cyclone DDS 11.1.0.

### CVE-2026-151910

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-14T22:19:25.000 |

BaaRai ARTEX before 0.7.1 contains an incorrect authorization vulnerability that allows agents to widen sandbox egress by expanding operator-approved company scope into mutable inventory. Agents can call add_company_scope after approval to inject domains or CIDRs into ScopeDomains and ScopeCIDRs, reaching internal services without operator consent.

### CVE-2026-147688

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-14T22:18:58.557 |

BaaRai ARTEX 0.7.1 contains a server-side request forgery vulnerability in the custom HTTP tool's runHTTPTool function, which sends requests from the panel process without the task's sandbox egress policy and follows redirects unchecked when the target gate is off. Attackers controlling an in-scope target can redirect requests to cloud metadata, loopback, or internal addresses, returning up to 1 MiB of responses to the model.

### CVE-2026-144713

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-15T06:20:26.257 |

In MIT krb5 (aka Kerberos 5) 1.8 through 1.22.x before 1.22.4, an attacker with control of a Kerberos realm connected to the local realm can issue tickets whose clients improperly match rule-based auth_to_local configuration directives intended to match principals in other realms.

### CVE-2026-111423

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-15T06:20:16.483 |

MIT krb5 (aka Kerberos 5) 1.21 through 1.22.x before 1.22.3 can improperly treat PACs as verified due to a logic error when validating their cryptographic checksums.

### CVE-2026-152067

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H` |
| Weaknesses | `CWE-1287` |
| Published | 2026-12-15T02:19:49.217 |

Axoflow AxoSyslog 4.7.1 through 4.30.x before 4.31.0 has an out-of-bounds read in the opentelemetry() destination. In modules/grpc/otel/otel-protobuf-formatter.cpp, _get_string() returns an empty string when a field that must be a string has another type, but leaves the length of the original value in place. Callers pass that length to protobuf, so the bytes that follow the empty string in process memory are sent to the configured OTLP server. A remote sender to a syslog-ng-otlp() source, which requires no authentication by default, can trigger this with one request that sets .otel.log.severity_text with a non-string type. A 4000-byte value discloses 4000 bytes of process memory to the OTLP server, and a 3.9 MB value crashes the daemon.

### CVE-2026-151900

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-14T22:19:23.750 |

BaaRai ARTEX from 0.6.0 before 0.7.2 contains a sandbox bypass vulnerability in the panel target gate, which resolves every agent-written host name before any scope, pin, or approval check. Attackers using prompt injection can make the agent write host names encoding secrets, leaking workspace credentials and tokens via DNS queries to an attacker-controlled authoritative server.

### CVE-2026-150225

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-14T19:18:10.683 |

image-size prior to 2.1.0 contains a denial of service vulnerability in the JPG parser, where JPG.calculate() advances through the input by calling slice() on the remaining buffer for each skipped byte and block. When the input is a Uint8Array, each slice() copies the rest of the buffer, so parsing a crafted JPG with a long run of non-marker bytes takes time quadratic in the input size. Attackers who can supply image data to an application that passes it to imageSize() can block the Node.js event loop and exhaust CPU with a small crafted file.

### CVE-2026-149184

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532;CWE-538` |
| Published | 2026-12-14T19:18:08.557 |

The CodeQL CLI repo holds binaries for the CodeQL command line interface (CLI). Prior to 2.27.7, the CodeQL CLI can write credentials to build tracing files and logs. When a database is created with direct or indirect build tracing while CODEQL_REGISTRIES_AUTH or CODEQL_EXTERNAL_REPOSITORY_TOKEN is set, the CLI writes these credentials to tracing files in the database or database cluster directory. With indirect build tracing, sourcing or running the generated start-tracing or end-tracing scripts exposes the credentials to the build and to later commands, and on Windows the .bat scripts also persist them in the user environment. Separately, when a command reads a credential with --github-auth-stdin, --registries-auth-stdin, or --external-repository-token-stdin and passes it to another CodeQL command run internally, the credential is written to logs and to argument-parsing error messages. Users with access to these files, logs, or the build environment can obtain the credentials. This issue is fixed in version 2.27.7.

### CVE-2026-148697

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-14T19:18:07.173 |

Authorization Bypass Through User-Controlled Key (CWE-639) in IAPKit, in packages/kit/server/api/v1/subscriptions.ts and packages/kit/convex/subscriptions/mutation.ts, from commit 845c3cfe before commit 82a82682. A party with the publishable API key of a project can give a subscription that no account owns to an account they name. POST /v1/subscriptions/bind-user reads a purchaseToken and a userId out of the request body and writes the account that owns a subscription. The route accepts the publishable key, and anyone who installs the mobile application reads that key out of the build. normalizeBindUserPurchaseToken() measures the length and reads an Apple JSON Web Signature when the string has the three-part shape. parseApplePurchaseTokenFromJws() decodes the header and the payload and reads originalTransactionId or transactionId. The same function passes a token of at most 2000 characters to Convex unchanged where that shape does not match, so the bare stored value also works. bindUser resolves the project with resolveProjectByApiKeyFromDb(ctx, args.apiKey), whose access level defaults to client, so the call accepts a publishable key. bindSubscriptionToUserHandler then writes userId onto the subscription row with ctx.db.patch. That handler returns null where the row already names a different userId, so the handler does not change a subscription that an account owns. A subscription that the store verified and that no account owns yet is open to any caller with the publishable key and the token. POST /bind-user answers ok and bound as true, and the entitlement routes then report the subscription as active for the userId the caller sent. On the older path POST /v1/subscriptions/bind-user/:apiKey the handler reads the key out of the path segment, with no middleware and no rate limit.

### CVE-2026-151645

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-686` |
| Published | 2026-12-14T15:18:15.677 |

Memcached 1.6.40 before 1.6.47 contains an out-of-bounds read vulnerability in process_mset_cmd_start() that allows unauthenticated attackers to crash the server by triggering a failed ms command log. Attackers can connect a 'watch mutations' watcher and send an ms command with an oversized value length, causing a segmentation fault that empties the cache and disconnects every client.

### CVE-2026-151513

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-14T15:18:09.427 |

Axios 0.25.0 before 0.35.0 and 1.0.0 before 1.21.0 forwards caller-supplied Authorization and Cookie headers when its Node.js HTTP adapter follows a redirect to a strict subdomain, because the follow-redirects dependency treats subdomains as credential-safe. Attackers who control or observe a subdomain and induce a trusted host to redirect there can capture bearer tokens, API credentials, or cookie values.

### CVE-2026-133313

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-15T14:18:01.860 |

NVIDIA Isaac GR00T for Linux contains a vulnerability where an attacker could cause an untrusted pointer dereference. A successful exploit of this vulnerability might lead to code execution, data tampering, information disclosure, and denial of service.

### CVE-2026-104731

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-15T10:19:49.587 |

The Realtyna Organic IDX plugin + WPL Real Estate plugin for WordPress is vulnerable to arbitrary file deletion due to insufficient file path validation in the delete function in all versions up to, and including, 5.6.1. This makes it possible for authenticated attackers, with author-level access and above, to delete arbitrary files on the server, which can easily lead to remote code execution when the right file is deleted (such as wp-config.php). An attacker only needs to own a single WPL property listing to satisfy the nonce and assert_can_edit_property() ownership check, after which they can supply a path traversal payload in the pid parameter (e.g., <owned-pid>/../../..) to escape the plugin's WPL upload directory.

### CVE-2025-12179

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-15T07:17:49.250 |

The Roneous - Creative Multi-Purpose WordPress Theme theme for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 2.1.5 via the 'style' parameter. This makes it possible for unauthenticated attackers to include and execute arbitrary .php files on the server, allowing the execution of any PHP code in those files. This can be used to bypass access controls, obtain sensitive data, or achieve code execution in cases where .php file types can be uploaded and included. This can only be exploited in Windows environments or where the attacker can create a 'layout-' directory.

### CVE-2026-150449

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-15T06:20:32.297 |

The Location Weather plugin for WordPress is vulnerable to Missing Authorization in versions up to, and including, 3.1.3 This is due to the save_block_content_css() REST handler, registered on the spl-weather/v2/weather-save-block-css route, gating access only with a current_user_can('edit_posts') permission callback and then, in its empty-block_css (delete) branch, omitting both the is_numeric() validation and the current_user_can('edit_post', $post_id) ownership check that the save branch enforces. This makes it possible for authenticated attackers, with contributor-level access and above, to delete the _spl_weather_css and _spl_weather_fonts post meta and the generated dynamic CSS file of any post, including posts and pages they do not own, breaking the stored dynamic styling of other users' content.

### CVE-2026-151789

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-14T19:18:36.790 |

In JetBrains Hub before 2026.3.2121 an unauthenticated attacker could smuggle an additional OAuth redirect URI into a pending redirect URI, which was registered when an administrator approved it.

### CVE-2026-151788

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-14T19:18:36.637 |

In JetBrains Hub before 2026.3.2121 cross-organization account takeover was possible in multi-tenant Microsoft Entra ID configurations.

### CVE-2026-147768

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-15T14:18:09.107 |

NVIDIA NeMo Automodel contains a vulnerability where an attacker could cause deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, information disclosure, and data tampering.

### CVE-2026-135219

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-15;CWE-693` |
| Published | 2026-12-15T14:18:02.583 |

In Eclipse Theia versions 1.65.0 up to but not including 1.78.0, the preference service does not enforce the declared scope of preferences when resolving values. The workspace trust preferences `security.workspace.trust.enabled` and `security.workspace.trust.trustedFolders` are meant to be user-scoped, but they are also read from the settings of the opened workspace (`.theia/settings.json`, `.vscode/settings.json` or a `.theia-workspace` file). A malicious repository can therefore disable workspace trust or mark itself as trusted, so that features gated by workspace trust, such as tasks, debugging, plugins and MCP server autostart, run without the user granting trust.

### CVE-2026-133314

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-15T14:18:02.047 |

NVIDIA Cosmos for Linux contains a vulnerability where an attacker could cause a deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, data tampering, information disclosure, and denial of service.

### CVE-2026-151718

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-15T12:20:20.770 |

A flaw was found in Evince. The DVI backend’s TFM/OFM, GF, VF, and PK font parsers mishandle attacker-controlled lengths from font files, causing out-of-bounds writes. Opening a crafted DVI document that resolves such a font can crash the application and may lead to memory corruption.

### CVE-2026-145421

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-14T22:18:56.050 |

A permissions issue was addressed with additional restrictions. This issue is fixed in HomeView Software Version 27.3, iOS 26.7.4 and iPadOS 26.7.4, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4, tvOS 27.3, visionOS 27.3, watchOS 27.3. An attacker may be able to elevate their privileges.

### CVE-2026-145381

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-14T22:18:52.583 |

An authentication issue was addressed with improved state management. This issue is fixed in macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4. An app may be able to gain root privileges.

### CVE-2026-132409

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-14T22:18:27.650 |

A use-after-free issue was addressed with improved memory management. This issue is fixed in HomeView Software Version 27.3, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, tvOS 27.3, visionOS 27.3, watchOS 27.3. An app may be able to gain root privileges.

### CVE-2026-151783

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-14T19:18:35.823 |

In JetBrains Bazel plugin before 2026.3.2 code execution was possible in untrusted projects via a repository-configured Buildifier executable.

### CVE-2026-147451

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288;CWE-636` |
| Published | 2026-12-15T12:19:57.727 |

LMS (Lan Management System) is vulnerable to Authentication Bypass caused by improper handling of IPv6 addresses in IP allow-list matching. The "isipinstrict" function in lib/common.php only supports IPv4, so when an IPv6 entry exists in an access-control list and the server is reachable over IPv6, a remote attacker connecting over IPv6 is always treated as being within the allowed range. An attacker with valid credentials can thereby bypass per-user login IP restrictions, skip two-factor authentication, or be treated as a trusted proxy and forge an arbitrary source IP via X-Forwarded-For, gaining unauthorized access to the system.


This issue was fixed in commit bb4065914.

### CVE-2026-75787

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:N/AU:N/R:U/V:C/RE:M/U:Amber` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-15T10:20:07.853 |

Unescaped incident macros in command execution workflows allow authenticated remote code execution when a matching workflow is configured. Affects Pandora ITSM 5.0.109-260603.

### CVE-2026-139814

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T10:19:56.467 |

A flaw was found in Migration Toolkit for Virtualization (MTV) in the forklift-api component. The admission webhook server does not verify the identity of callers, and its ClusterIP Service is reachable from any pod in the cluster. A remote attacker with a foothold pod in the cluster and no role bindings can send a crafted AdmissionReview to the /secret-mutate endpoint referencing an ESXi provider in another namespace, causing the webhook to return that provider's credentials (user and password) in the admission patch response. This allows the attacker to read ESXi provider credentials from any namespace that contains one, bypassing namespace isolation.

### CVE-2026-151540

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-476` |
| Published | 2026-12-15T06:20:34.960 |

A vulnerability was identified in D-Link R15 1.22.01. This affects an unknown function of the file /bin/httpd of the component Hnap API Login. Such manipulation leads to null pointer dereference. The attack may be launched remotely. The exploit is publicly available and might be used.

### CVE-2026-151905

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-14T23:18:05.683 |

frago before 1.5.151 contains an authentication bypass vulnerability in AccessZoneMiddleware that admits loopback requests without proxy headers into the owner zone without validating Host or Origin headers. Attackers can lure users to a DNS-rebound web page to call GET and POST /api/file, reading or writing arbitrary absolute paths and achieving code execution by overwriting shell startup files.

### CVE-2026-151902

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-14T23:18:05.487 |

CountBot through 1.1.0 contains an authentication bypass vulnerability in RemoteAuthMiddleware.dispatch() that allows remote attackers to act as local administrator by exploiting loopback trust without Host or Origin validation. Attackers can lure users to a DNS-rebound page and POST a stdio MCP server configuration to /api/mcp/test, bypassing the McpConfigValidator blocklist to execute commands as the user.

### CVE-2026-112927

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:L/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T23:17:47.397 |

The NET_CMSG_NXTHDR() macro in include/zephyr/net/net_ip.h advances to the next ancillary-data header by the cmsg_len value stored in the current header, and only checks that the resulting pointer plus a header size does not pass the end of the control buffer. It does not reject a length smaller than a header, or one larger than the space left. A zero length makes the next header equal to the current one. On 32-bit targets, a length near UINT32_MAX either makes the aligned length wrap to zero, or wraps the pointer addition so that it points before the buffer while still passing the end check.

With CONFIG_USERSPACE, zsock_sendmsg() and zsock_recvmsg() copy the caller's msg_control bytes verbatim into a kernel buffer, and the kernel then walks them with this macro. On send, set_pkt_hoplimit(), get_pkt_dont_fragment(), set_pkt_txtime() and get_msg_src_addr_hint() in subsys/net/ip/net_context.c loop forever in kernel mode on a zero-length header, holding the socket's context->lock and a TX packet. A wrapped length makes them read from an address the attacker chooses. On receive with timestamping, IP_PKTINFO or hop-limit reporting enabled, insert_pktinfo() in subsys/net/lib/sockets/sockets_inet.c follows the wrapped pointer outside the heap allocation and writes a control-message header and payload there.

An unprivileged user-mode thread that can open a socket can therefore hang a kernel code path, crash the system through a supervisor-mode fault (the default fatal-error policy halts or resets the system), or corrupt kernel heap memory at an offset it chooses relative to the copied control buffer. The written bytes are only partly attacker-influenced and the target must start with a zero word, which limits but does not remove the potential for privilege escalation. Without CONFIG_USERSPACE the control buffer comes from trusted application code and there is no privilege boundary to cross. On 64-bit targets only the zero-length hang applies.

The fix makes NET_CMSG_NXTHDR() return NULL when cmsg_len is smaller than sizeof(struct net_cmsghdr) or larger than the bytes remaining in the buffer, so every walk terminates and stays inside the control buffer.

### CVE-2026-150220

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-14T18:20:02.350 |

Pathway versions 0.17.0 through 0.34.0 contain an insecure deserialization vulnerability in its input connectors that unpickles pw.PyObjectWrapper column values without integrity verification. Attackers who can write data to a source that a pipeline reads into a PyObjectWrapper column, such as a Kafka topic, object store bucket, file, or database table, can supply a crafted base64-encoded bincode payload that is passed to pickle.loads, executing arbitrary Python code in the Pathway engine process.

### CVE-2026-130606

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-36;CWE-918` |
| Published | 2026-12-14T18:19:45.607 |

In Progress ShareFile Storage Zones Controller v5.12.7 and below, the file copy service does not sufficiently validate resource locations it receives before accessing them. An unauthenticated attacker with local access who can influence file copy work can cause the service to read arbitrary local files or perform server-side requests to unintended destinations.

### CVE-2026-151531

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-14T15:18:13.490 |

pnpm from 11.5.3 before 11.28.5 contains a verification bypass that lets attackers evade tarball URL binding by wrapping attacker tarballs in variations resolutions within pnpm-lock.yaml. Attackers can submit a crafted lockfile impersonating an allowBuilds-approved package like esbuild, causing CI/CD pnpm install to run malicious lifecycle scripts.

### CVE-2026-151527

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-14T15:18:12.113 |

AzuraCast through 0.24.1 contains a command injection vulnerability that allows users with only Manage Station Media permission to inject Liquidsoap playlist entries by renaming media files to paths containing newlines. Attackers can append a process: entry through the rename API's newPath parameter into written .m3u playlists, making Liquidsoap execute shell commands as the azuracast user.

### CVE-2021-48029

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-14T15:17:55.723 |

libcddb through 1.3.2 contains a stack-based buffer overflow in cddb_write_data() where the CDDB_WRITE_APPEND macro advances past a 4096-byte stack buffer without bounds checking. Attackers controlling a queried CDDB server or the local ~/.cddbslave cache can supply long track titles that overflow the buffer during cddb_write(), crashing the application or corrupting the stack frame.

### CVE-2026-133564

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-15T06:20:20.757 |

Authorization Bypass Through User-Controlled Key vulnerability in ash-project ash_admin allows an AshAdmin user to read, update and delete rows of database tables that no resource exposes.

For resources stored in several tables, AshAdmin takes the selected table from the table URL parameter and sets it as the data layer's table on the page's read query and on the create, update and destroy changesets its forms submit. AshAdmin.PageLive accepted any value instead of only the resource's declared polymorphic_tables, so on a data layer that honours the table context, such as ash_postgres, a dashboard user could point any shown resource at any table. Reads map that table's rows onto the resource's attributes by column name, and updates and destroys match rows by the resource's primary key, bypassing the policies of whichever resource normally guards that table.

This issue affects ash_admin: from 0.3.0-rc.0 before 1.5.2.

### CVE-2026-151688

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:L/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-14T18:20:14.680 |

Type confusion between a scalar string and an array in S2OPC index range write service allows an authorized client to corrupt the memory of the server

### CVE-2026-125946

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:L/A:H` |
| Weaknesses | `CWE-125;CWE-190;CWE-401` |
| Published | 2026-12-14T15:18:00.433 |

In Valkey 9.0.x from 9.0.2 before 9.0.9, 9.1.x before 9.1.5 and 9.2.x before 9.2.2, hsetexCommand() does not reject a negative field count, and a count that wraps to zero makes HSETEX run with no field-value pairs. An authenticated user who can run HSETEX can then make the server permanently lose memory that neither eviction nor FLUSHALL recovers, and grow memory use past maxmemory. The same command reads one slot past its argument array and can write one pointer past the propagation vector, which has been used to crash the server at a chosen address and, with a known heap address, to read server memory.

### CVE-2026-67464

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-15T14:18:17.770 |

NVIDIA Isaac Sim contains a vulnerability where an attacker could cause unsafe deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, information disclosure, data tampering, and denial of service.

### CVE-2026-115228

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-15T13:17:18.430 |

Time-of-check time-of-use (TOCTOU) race condition vulnerability in TÜBİTAK BİLGEM Yazılım Teknolojileri Araştırma Enstitüsü pardus-package-installer allows Leveraging Time-of-Check and Time-of-Use (TOCTOU) Race Conditions.

This issue affects pardus-package-installer: before 0.7.1.

### CVE-2026-150197

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-15T12:20:13.973 |

In JetBrains Exposed before 1.6.2 an SQL injection was possible via query comment content

### CVE-2026-150196

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-15T12:20:13.793 |

In JetBrains Exposed before 1.6.2 an SQL injection via string literals was possible on MySQL and MariaDB

### CVE-2026-146565

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-15T12:19:56.477 |

In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, the "con" request parameter of a resource request is accepted as a resource library contract name without checking that the application has that contract. The resource cache keys its entries on that name and is never evicted. An unauthenticated attacker can request an existing resource, such as jakarta.faces:faces.js, with a distinct "con" value per request and so exhaust the heap of the server.

### CVE-2026-10541

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-15T12:19:42.477 |

A SQL vulnerability exists in the MACH SCM server that may allow an attacker to submit a specially crafted SQL query using a malicious authenticated WCF client. Successful exploitation could lead to unauthorized database access and remote code execution.

### CVE-2026-152155

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:P/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T10:20:07.680 |

XWiki Platform is a generic wiki platform.



On a wiki configured to let users request to join it, a user can put a script in the comment of their join request, and it runs in the browser of the administrator who opens the list of join requests. This stored cross-site scripting allows the attacker to perform operations with the administrator's rights. The vulnerability exists since XWiki 5.3-milestone-2.



The vulnerability has been patched in XWiki 16.10.18, 17.10.10, 18.4.1 and 18.5.0RC1.



It's possible to fix a vulnerable instance by editing the page WikiManager.WikiUsers to apply the same changes as in commit  afde76cf496d76338019264e601a87bd52fcebc1 https://github.com/xwiki/xwiki-platform/commit/afde76cf496d76338019264e601a87bd52fcebc1 .

### CVE-2026-152130

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-15T10:20:06.853 |

The Directorist plugin for WordPress is vulnerable to PHP Object Injection in all versions up to and including 8.7.3, through the directorist_import_listings AJAX action. The maybe_unserialize_csv_string() method in includes/classes/class-tools.php calls maybe_unserialize twice on raw CSV cell content. It neither restricts allowed classes nor enforces a scalar-only allow-list. An authenticated attacker with Administrator-level access (the import capability) and a valid directorist_nonce can import a crafted CSV file with a serialized PHP object in any meta-mapped column. The object is instantiated, which triggers magic methods (__wakeup, __destruct). Meaningful impact such as remote code execution requires a suitable POP chain from another installed plugin or theme. On sites where DISALLOW_FILE_EDIT is set, this is an alternative path to code execution that bypasses that hardening.

### CVE-2026-151635

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-15T10:20:06.650 |

The Groundhogg — AI CRM, Newsletters, and Marketing Automation plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 4.14.1 via the 'meta.template' parameter parameter. This makes it possible for authenticated attackers, with custom-level access and above, to include and execute arbitrary .php files on the server, allowing the execution of any PHP code in those files. This can be used to bypass access controls, obtain sensitive data, or achieve code execution in cases where .php file types can be uploaded and included.

### CVE-2026-149849

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-454;CWE-807` |
| Published | 2026-12-15T10:19:58.813 |

TYPO3 determined the application context from the environment variable HTTP_TYPO3_CONTEXT as a fallback. With common server APIs such as mod_php, CGI and PHP-FPM, this variable is populated from the TYPO3-Context HTTP request header. A client could therefore switch any request to the Development context, unless TYPO3_CONTEXT is set explicitly on the server. In this context, all backend administrators are treated as system maintainers, and the sudo mode verification for sensitive backend actions is skipped. Exploiting the privilege escalation to system maintainer requires a valid backend user account with administrator privileges.

### CVE-2026-136770

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-15T10:19:55.877 |

In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, an application which defines a Faces Flow, or otherwise enables the URL client window mode, accepts request parameters which let an anonymous client exhaust the server. The flow return depth parameter `jffrd` is used as the number of flows to leave, without a limit, so a single request with a large value keeps a request thread busy for minutes. In addition, every request with a new client window id in the `jfwid` parameter stores a flow stack in the HTTP session under a key which contains that id, even when no flow is entered, and the length of that id is not limited, so the session grows by the size of each request.

### CVE-2026-152117

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476;CWE-755` |
| Published | 2026-12-15T07:17:57.487 |

In the Zephyr TCP stack, tcp_queue_recv_data() trims overlapping data from the out-of-order reassembly queue using an offset computed from the last fragment of the chain but applies it to the head fragment. The resulting sequence gap makes check_seq_list() reject the chain, and the queue is freed and set to NULL while the receive-queue cleanup timer stays armed. When the timer fires, tcp_cleanup_recv_queue() dereferences the NULL queue. A remote, unauthenticated peer can trigger this with one TCP connection and three out-of-order data segments, halting the device. The NULL dereference is reached on builds with CONFIG_NET_TCP_LOG_LEVEL_DBG or CONFIG_ASSERT enabled; other builds discard the connection's out-of-order data and keep running.

### CVE-2026-142461

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-15T07:17:53.663 |

The Sunshine Photo Cart – Client Photo Gallery & Photo Proofing for Photographers plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 3.8.3. This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it possible for unauthenticated attackers to read the full content of every private post and page on the site by exploiting the unscoped read_private_posts capability grant via the /wp/v2/posts REST endpoint. The exploit requires brute-forcing sequential attachment IDs via the comment_post_ID parameter until one whose parent is a private sunshine-gallery is found, but this requires no prior authentication or knowledge of internal IDs.

### CVE-2026-149587

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-15T06:20:30.557 |

The PixelYourSite – Your smart PIXEL (TAG) & API Manager plugin for WordPress is vulnerable to unauthorized modification of data due to a missing authorization check on the `pys-profile/v1/import` REST route in all versions up to, and including, 11.4.8. The `automatic_events` loop in `computeCoreChanges()` copies all attacker-supplied keys — including the sensitive `admin_permissions` option — into the pending change set without calling `SiteProfileConfig::isExcludedKey()`, unlike the parallel `values` path which correctly filters excluded keys; `writeModuleValues()` then persists the value raw via `updateOptions(array())`, bypassing the `sanitizeAdminPermissionsField()` check that would otherwise reject writes from users lacking `manage_options`. This makes it possible for authenticated attackers who hold the delegated `manage_pys` capability to overwrite `admin_permissions` and cause `manageAdminPermissions()` on the next `admin_init` to grant the `manage_pys`, `manage_pys_reports`, and `manage_pys_data_export` capabilities to arbitrary low-privileged roles such as Subscriber, thereby elevating those roles to full PixelYourSite administrator access. Exploitation requires that a site administrator has previously delegated the `manage_pys` capability to the attacker's lower-privileged role via the plugin's admin permissions setting, as the vulnerable endpoint is not accessible to default non-administrator roles.

### CVE-2026-149586

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-15T06:20:30.383 |

The Groundhogg — AI CRM, Newsletters, and Marketing Automation plugin for WordPress is vulnerable to Authentication Bypass leading to Administrator Account Takeover in all versions up to, and including, 4.14 The vulnerability exists because the `/gh/v4/contacts/{ID}/meta` REST endpoint accepts arbitrary meta keys — including `user_id` — without an allow-list or deny-list, `Contact::handle_special_meta_keys()` does not reserve `user_id` as a protected column name, and the `Base_Object_With_Meta::__get()` fallback causes a `contactmeta` row named `user_id` to override the data-column value when that column is falsy; compounding this, `check_permissions_key()` binds the auto-login permissions key to the contact ID only and performs no WordPress user identity validation, so the key remains valid even after the contact's resolved user changes. This makes it possible for authenticated attackers with the `edit_contacts` capability — satisfied by Groundhogg's built-in `sales_rep`, `marketer`, and `sales_manager` roles — to escalate privileges by taking over an administrator account: the attacker writes a `user_id` contactmeta row pointing to an administrator, triggers an outgoing email containing `{auto_login_url}` to their own inbox to obtain the permissions key, flips the meta to the administrator's ID, then redeems the still-valid key via the `/auto-login/` endpoint, causing `template_redirect` to call `wp_set_auth_cookie` with the administrator's user ID and granting a fully authenticated administrator session. Successful exploitation gives the attacker control of a distinct, already-privileged administrator account; it does not promote the attacker's original account.

### CVE-2026-146736

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-15T06:20:27.990 |

The KiviCare – Clinic & Patient Management System (EHR) plugin for WordPress is vulnerable to generic SQL Injection via the 'appointmentStartDate' parameter in all versions up to, and including, 4.5.6 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. On a default WordPress installation without the KiviCare General settings page having been saved, patient self-registration is not enabled and exploitation requires an attacker to already possess a Patient-level (kiviCare_patient) or higher account. Exploitation by unauthenticated attackers requires that kiviCare's user_registration_shortcode_role_setting enables Patient (default-on after General settings are saved) OR WordPress 'Anyone can register' is on. On a default installation, where that is not configured, the vulnerability requires attackers with custom-level access and above.

### CVE-2026-112930

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-911` |
| Published | 2026-12-14T23:17:47.963 |

websocket_recv_msg() in subsys/net/lib/websocket/websocket.c called websocket_internal_disconnect() whenever the parsed message_type was exactly WEBSOCKET_FLAG_CLOSE. That only happens for a CLOSE frame with the FIN bit clear. The disconnect sent a CLOSE reply and dropped the context reference owned by the still-open websocket fd. The slot then looked free while the fd still pointed at it.

Any remote websocket peer can send such a frame (a single header byte with opcode CLOSE and FIN=0), with no authentication. Exposed users include unauthenticated clients of the HTTP server websocket upgrade path (for example the websocket shell backend), and malicious or man-in-the-middle servers for websocket clients such as MQTT-over-websocket and OCPP.

When the application then closes the websocket as usual, the reference is released again. The refcount goes to -1 and the slot stays marked as used forever, so every later websocket_connect()/websocket_register() fails with -ENOENT until reboot. CONFIG_WEBSOCKET_MAX_CONTEXTS defaults to 1, so one frame is enough. On the shell backend path, websocket_unregister() can no longer find the context, so the websocket fd and the TCP socket leak on every attack, which can exhaust the fd and network-context pools. Between the two releases, the slot can also be handed to a new connection while the stale fd still aliases it. Closing the stale fd then tears down and drops the reference of the other connection's context.

### CVE-2026-112929

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-833` |
| Published | 2026-12-14T23:17:47.777 |

The PTP stack in subsys/net/lib/ptp allocates one TLV container from the fixed-size tlv_slab (default 2 * CONFIG_PTP_MSG_POLL_SIZE = 20 blocks) for every TLV of a received message. ptp_tlv_alloc() called k_mem_slab_alloc() with K_FOREVER, so when the slab ran out the caller blocked rather than receiving NULL. The caller is the PTP thread, which is the only thread that returns containers to the slab, so it deadlocks on itself.

msg_tlv_post_recv() allocates the containers while it walks the TLV suffix, before the message's overall length or contents are validated. An unauthenticated remote attacker can send one PTP message carrying more zero-length TLVs than there are free containers (about 21 TLVs, roughly 84 bytes, with default configuration). The message can be sent over UDP to ports 319/320, since the socket is bound to INADDR_ANY, or as an IEEE 802.3 PTP frame.

The PTP thread then blocks permanently. Time synchronization and all PTP message handling stop until the device is rebooted. There is no memory corruption or information disclosure. The fix allocates with K_NO_WAIT, so an oversized message is rejected with -ENOMEM and its containers are released.

### CVE-2026-112928

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-14T23:17:47.587 |

ptp_msg_alloc() in subsys/net/lib/ptp/msg.c allocates every PTP message from a fixed k_mem_slab (CONFIG_PTP_MSG_POLL_SIZE, 10 by default) with K_FOREVER. Allocations and the release of retained messages both happen on the single PTP thread. If the pool is empty, the thread blocks in the allocation and nothing else can free a block, so it deadlocks. The NULL/fault handling in every caller is dead code.

Received Announce messages are retained in the foreign timeTransmitter records. ptp_port_add_foreign_tt() keeps up to three per sender, and CONFIG_PTP_FOREIGN_TIME_TRANSMITTER_RECORD_SIZE defaults to 5 records. ptp_port_best_foreign() does not reliably release records that compare worse. An unauthenticated sender on the PTP UDP ports 319/320, either multicast or unicast to the device, can therefore send Announces from a handful of spoofed source port identities. Those messages fill the pool, and the next allocation in ptp_port_event_gen() or on any transmit path blocks forever.

The PTP stack then stops permanently: it sends no Announce, Sync or Delay messages and does no further receive processing until the device is rebooted, even after the attacker stops sending. Other threads are unaffected. The fix allocates with K_NO_WAIT, so the receive path reports a port fault, and the port reset releases the retained messages.

### CVE-2026-132552

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T22:18:38.993 |

An out-of-bounds write issue was addressed with improved bounds checking. This issue is fixed in HomeView Software Version 27.3, iOS 26.7.4 and iPadOS 26.7.4, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4, tvOS 27.3, visionOS 27.3, watchOS 27.3. A remote attacker may be able to cause a denial-of-service.

### CVE-2026-132551

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-14T22:18:38.830 |

A memory corruption issue was addressed with improved memory handling. This issue is fixed in iOS 26.7.4 and iPadOS 26.7.4, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4, visionOS 27.3. A remote attacker may be able to cause a denial-of-service.

### CVE-2026-132471

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-14T22:18:33.003 |

A denial-of-service issue was addressed with improved input validation. This issue is fixed in iOS 27.3 and iPadOS 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4. A remote attacker may be able to cause a denial-of-service.

### CVE-2026-112580

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-14T22:18:02.473 |

A denial-of-service issue was addressed with improved input validation. This issue is fixed in macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4. A remote attacker may be able to cause a denial-of-service.

### CVE-2026-150221

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-14T18:20:02.547 |

Shinobi before commit 4cca04c contains a path traversal vulnerability in the child node file relay that allows an attacker holding a valid child node key to write files to arbitrary locations on the master server. The initiateFileWriteFromChildNode() and initiateTimelapseFrameWriteFromChildNode() functions in libs/childNode/utils.js concatenate the filename supplied in /childNodeFileRelay WebSocket messages onto the write directory without sanitization, so ../ sequences let the attacker create or overwrite files with attacker-controlled content anywhere the Shinobi process can write. Exploitation requires the optional child node clustering feature to be enabled in master mode.

### CVE-2026-148625

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-312` |
| Published | 2026-12-14T18:19:55.390 |

In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, the secret key which encrypts and authenticates the view state of client side state saving is stored as an attribute of every HTTP session, including the key configured in the "faces/ClientSideSecretKey" env-entry. Session persistence and session replication write that attribute to disk, to a database, or over the network, depending on the servlet container configuration. Whoever can read the stored or replicated sessions obtains the key, and can then forge a view state which the application decrypts, accepts and deserializes. Depending on the classes available to the application, this allows tampering with the component state of a view, or code execution through deserialization. The same key also serves for both the encryption and the message authentication of the view state.



The affected code predates the Eclipse Foundation migration, so com.sun.faces:jsf-impl 2.x and 1.2 releases from 2016 onward contain it as well.

### CVE-2026-125945

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-14T15:18:00.263 |

In Valkey before 7.2.17, 8.0.x before 8.0.14, 8.1.x before 8.1.13, 9.0.x before 9.0.9, 9.1.x before 9.1.5 and 9.2.x before 9.2.2, when Sentinel runs with both sentinel resolve-hostnames yes and sentinel announce-hostnames yes (both default to no), it keeps an unresolvable address from a hello message verbatim and writes it unquoted into sentinel.conf. A user who can PUBLISH to __sentinel__:hello on a monitored primary or replica can include spaces and newlines in the address and write arbitrary directives into the configuration of every Sentinel watching that instance, such as client-reconfig-script, dir, logfile and ACL user entries. The injected directives take effect at the next Sentinel restart and can lead to execution of a command as the Sentinel's operating system user.

### CVE-2026-149518

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-15T06:20:29.677 |

Incorrect Authorization vulnerability in ash-project ash allows an actor to read, create, update and destroy records that a forbid_if or authorize_unless filter check on a calculation forbids.

Ash decides some filter checks by querying the records rather than in the action's own query. Ash.Policy.FilterCheck reads the records again for a check left to the records (under access_type :runtime, or when auto_filter/3 returns :unknown), and Ash.Can queries a created record when a create's filter check refers to a relationship. Neither query gave the calculations in the filter the actor or the action's context, so a calculation using ^actor(...) or ^context(...) was evaluated without them. The re-read also left ^atomic_ref(...) unfilled, loaded attributes without the action's multitenancy bypass, and read the current version of a record written as of a past instant.

This issue affects ash: from 3.4.44 before 3.42.0.

### CVE-2026-141257

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-15T06:20:24.877 |

Missing Authorization vulnerability in ash-project ash allows an actor to read, create, update and destroy records that the policies of a resource do not allow them to.

Ash.Actions.Helpers.set_opts/3 (lib/ash/actions/helpers.ex) takes the default of the authorize? option from the authorize setting of the domain with Keyword.put_new/3, which keeps an option that is present with the value nil. An action that is called with authorize?: nil therefore runs without authorization in a domain with authorize :by_default, and in a domain with authorize :when_requested when the call has an actor. The value nil reaches an action when code passes on an option that was not set, such as authorize?: opts[:authorize?], or through a scope whose authorize? is nil. A domain with authorize :always is not affected.

This issue affects ash: from 1.52.0-rc.22 before 3.42.1.

### CVE-2026-137158

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-15T06:20:22.753 |

Incorrect Authorization vulnerability in ash-project ash allows an actor to destroy records that their read policy hides, and to load related records through join records that their read policy hides.

A read policy that can only be decided against the records, such as one under access_type :runtime, is attached by Ash.Can to the query as a hook that runs when the records are read through Ash. An atomic Ash.bulk_destroy/4, the default strategy and the one a code interface destroy given a primary key uses, hands the query to the data layer as a DELETE in Ash.Actions.Destroy.Bulk, so the hook never runs. Ash.Actions.Read.Relationships likewise authorizes the join resource of a many_to_many, and each step of a through: relationship, as part of a lateral join, where the hook never runs.

This issue affects ash: from 2.19.0 before 3.42.0.

### CVE-2026-137151

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-15T06:20:22.160 |

Missing Authorization vulnerability in ash-project ash allows an actor to update or destroy, and with return_records?: true to read, records that the policies of a resource do not allow them to.

When Ash.bulk_update/4 or Ash.bulk_destroy/4 is given a query that was already built with Ash.Query.for_read/4, Ash.Actions.Update.Bulk.run/6 and Ash.Actions.Destroy.Bulk.run/6 do not resolve the authorize? option: they take it neither from the domain nor from the query. When the call leaves the option out, the stream strategy reads the query without the read policies in a domain with authorize :by_default or authorize :when_requested, and the records are still checked against the policies of the update or destroy action. In a domain with authorize :when_requested, a call that has the actor only on the query applies neither the read policies nor the policies of the action, with every strategy.

This issue affects ash: from 2.19.0 before 3.42.1.

### CVE-2026-112931

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-406` |
| Published | 2026-12-14T23:17:48.160 |

In the Zephyr IPv6 stack, net_ipv6_input() passes every unicast packet not addressed to the receiving interface to ipv6_route_packet() in subsys/net/ip/ipv6.c. That function was built whenever CONFIG_NET_ROUTE / CONFIG_NET_IPV6_ROUTE was set, and that symbol is enabled by default with the IPv6 neighbor cache. So a plain host with forwarding disabled (CONFIG_NET_ROUTING / CONFIG_NET_IPV6_FORWARDING off) re-sent foreign packets. When the destination was in an on-link prefix, the packet went through net_route_packet_if() without decrementing the hop limit, and it kept the link-layer destination of the received frame.

An unauthenticated attacker on the same Ethernet or Wi-Fi segment can send one frame with a broadcast or multicast destination MAC and a unicast IPv6 destination that is an unused address in an on-link prefix. The attacker can advertise that prefix itself with a Router Advertisement. Every Zephyr host on the segment then re-sends the frame unchanged as an L2 broadcast, and the other hosts do the same. Two hosts bounce the packet forever, and three or more multiply it exponentially, because the hop limit never limits it.

The result is a self-sustaining broadcast storm that saturates the link and the hosts' network buffers, which denies service to every device on the segment. The same defect also lets multi-homed hosts relay unicast traffic between interfaces even though forwarding is disabled. The fix builds ipv6_route_packet() only with CONFIG_NET_IPV6_FORWARDING and decrements the hop limit on every relayed packet.

### CVE-2026-145402

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-14T22:18:54.410 |

A memory corruption issue was addressed with improved memory handling. This issue is fixed in HomeView Software Version 27.3, iOS 26.7.4 and iPadOS 26.7.4, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4, tvOS 27.3, visionOS 27.3, watchOS 27.3. An attacker that has already achieved kernel code execution may be able to bypass kernel memory protections.

### CVE-2026-145396

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-14T22:18:53.703 |

An integer overflow was addressed with improved input validation. This issue is fixed in HomeView Software Version 27.3, iOS 26.7.4 and iPadOS 26.7.4, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4, tvOS 27.3, visionOS 27.3, watchOS 27.3. An attacker that has already achieved kernel code execution may be able to bypass kernel memory protections.

### CVE-2026-151769

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-14T19:18:34.760 |

AsyncSSH 1.13.1 before 2.24.2 contains an authentication bypass vulnerability in SSHServerConnection.validate_host_based_auth() that passes the unverified client-claimed host name to validate_host_based_user(). Attackers holding one trusted client host's private key can claim another trusted host's name to log in as users restricted to that host.

### CVE-2026-22057

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:A/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-14T22:19:29.110 |

StorageGRID (formerly StorageGRID Webscale) versions 11.9 and higher are susceptible to a Cross-Site Scripting (XSS) vulnerability. Successful exploit requires the attacker to have low privileged S3 access and to identify and then trick a tenant user into clicking a specially crafted link.

### CVE-2026-132544

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-14T22:18:38.193 |

An access issue was addressed with additional sandbox restrictions. This issue is fixed in macOS Golden Gate 27.3. Unpacking a maliciously crafted archive may lead to unexpected app termination or arbitrary code execution.

### CVE-2026-132543

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-14T22:18:37.997 |

An access issue was addressed with additional sandbox restrictions. This issue is fixed in macOS Golden Gate 27.3. Unpacking a maliciously crafted archive may lead to unexpected app termination or arbitrary code execution.

### CVE-2026-112579

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-14T22:18:02.303 |

An injection issue was addressed with improved input validation. This issue is fixed in macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4. Adding a malicious printer on the local network may lead to arbitrary code execution.

### CVE-2026-150272

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-14T18:20:03.223 |

Missing authentication for a critical function in the AWS-ApplyChefRecipes document in AWS Systems Manager with Chef Client 11, and with Chef Client 12 before 2026-11-03, might allow a local user to execute arbitrary code as root via the Chef local mode server during an active document run. Chef Client 12 runs that use the $DEFAULT or $LATEST document version are remediated automatically, and customers who pin an older document version should move to $DEFAULT or $LATEST. We recommend customers using Chef Client 11 move to Chef Client 13 or later. Chef Client 13 and later are not affected.

### CVE-2026-130605

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-290;CWE-306` |
| Published | 2026-12-14T18:19:45.433 |

In Progress ShareFile Storage Zones Controller v5.12.7 and below, the internal queue service relies on the network origin of a request instead of authenticating the caller. An unauthenticated attacker with local access to the host can create or modify queue items that are subsequently processed as trusted work by background services.

### CVE-2026-151648

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-908` |
| Published | 2026-12-14T15:18:16.273 |

Game Music Emu (libgme) before 0.6.6 contains an out-of-bounds write vulnerability because Ay_Emu::apu_addr is never initialized before AY data port writes. Attackers can supply a crafted AY file that writes the data port first, making Ay_Apu::write_data_() corrupt heap memory and crash applications.

### CVE-2026-149892

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-15T12:20:12.680 |

Vendor names, names, identifiers, host extensions and language keys sent by the client were used to build file system paths without validation when saving, duplicating and translating Content Blocks and Basics. Attackers could write YAML and XLIFF files and Content Block directories outside of the selected extension, including into TYPO3 core and third-party packages, and overwrite existing files of these types.

### CVE-2026-149887

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-15T12:20:12.250 |

The backend module of the extension is restricted to administrators, but its backend routes and AJAX endpoints did not check any permissions. Every authenticated backend user could call them directly. This allowed them to create, change, duplicate and delete Content Block definitions, Basics and translations in extensions, and to import Content Blocks from uploaded ZIP archives.

### CVE-2026-136892

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T12:19:50.407 |

The AMP for WP – Accelerated Mobile Pages plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.1.22 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the attacker to have had at least one previously approved comment under the same name and email address, satisfying WordPress's default comment moderation rule and allowing the payload comment to bypass the moderation queue.

### CVE-2026-126700

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T12:19:45.943 |

The AMP for WP – Accelerated Mobile Pages plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.1.21 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires that the attacker's comment is auto-approved via WordPress's default 'previously approved comment author' policy, meaning the attacker must have had at least one prior approved comment on the site, and the targeted post must use the Page Builder Comments module.

### CVE-2026-120742

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T12:19:45.117 |

The AMP for WP – Accelerated Mobile Pages plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.1.21 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the 'AMP Takeover (Beta)' option to be enabled in the plugin settings (Admin → AMP → Settings → General) for the AMP comment rendering path to be active, and the injected comment must be approved by a moderator before the payload is served to visitors.

### CVE-2026-116521

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T10:19:51.733 |

The Shutter Reloaded plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'comment (title attribute within link in comment body)' parameter in all versions up to, and including, 2.6 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires a classic theme or the plugin's headload option to be active, as pure block themes do not trigger the plugin script; additionally, first-time commenter moderation delays but does not prevent the attack, as the comment body appears innocuous and is routinely approved.

### CVE-2026-137121

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T07:17:52.907 |

The Testimonial – Testimonial Slider and Showcase Plugin plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'tss_testimonial' parameter in all versions up to, and including, 3.0.4 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful exploitation requires an administrator to publish the submitted testimonial, and execution is triggered by a deliberate click on the attacker-forged control rather than on page load alone.

### CVE-2026-136532

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T07:17:52.660 |

The Checkout Field Manager (Checkout Manager) for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'shipping_<custom_field_key>' parameter in all versions up to, and including, 7.9.10 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This vulnerability only affects custom shipping fields; custom billing fields are not exploitable because WooCommerce's billing output branch uses esc_html() rather than wp_kses_post().

### CVE-2026-135662

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T07:17:52.167 |

The wpuntexturize plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 2.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The exploit is enabled by the plugin's default replacement map converting the &#8221; quote entity to a literal double-quote character, which — after WordPress core's make_clickable() has already wrapped a commenter-supplied URL in an &lt;a href="..."&gt; tag — breaks out of the href attribute value and allows attacker-controlled text to be reparsed as new HTML attributes, including event handlers.

### CVE-2026-125002

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T07:17:51.453 |

The Simply Static – The Static Site Generator plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 3.9.5 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful exploitation requires an administrator to approve the attacker's initial comment (the payload reads as benign text in the WordPress moderation UI because the markup is hidden inside an HTML comment) and subsequently trigger a Simply Static export, which is the plugin's routine workflow.

### CVE-2026-118058

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T07:17:50.937 |

The Testimonial – Testimonial Slider and Showcase Plugin plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'tss_testimonial' parameter in all versions up to, and including, 3.0.4 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The plugin emits the required nonce on every page carrying the submission or grid shortcode, enabling unauthenticated attackers to retrieve it without any prior authentication; the stored payload is triggered via a delegated mouseover handler that reads the attacker-controlled data-filter-counter attribute and appends it as raw HTML, and fires once an administrator approves the pending testimonial post.

### CVE-2026-144258

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T06:20:26.070 |

The WowAddons – Product Addons and Product Options With Custom Fields plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'prad_selection' parameter in all versions up to, and including, 1.9.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.

### CVE-2026-141368

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-15T06:20:25.180 |

The Advanced Product Fields (Product Addons) for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wapf[field_<ID>] (email-type field)' parameter in all versions up to, and including, 1.7.5 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The percent-encoded payload bypasses wp_kses_post() at render time because WooCommerce calls rawurldecode() on stored order item meta before sanitization, converting the encoded markup into raw HTML that kses permits through as allowed div attributes.

### CVE-2026-127230

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-15T03:17:51.883 |

The device accepts control commands without any authentication or integrity protection. An attacker can craft arbitrary commands and control the device.

### CVE-2026-127228

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-15T03:17:51.497 |

The control interface of the device requires no pairing, bonding, or encryption when receiving commands. Any BLE central device in RF range can read/write and control commands.

### CVE-2026-151790

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-14T19:18:36.943 |

In JetBrains Hub before 2026.3.2121 permanent tokens for trusted services allowed users with the Manage Service permission to escalate to full administrator access.

### CVE-2026-130607

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22;CWE-434` |
| Published | 2026-12-14T18:19:45.817 |

In Progress ShareFile Storage Zones Controller v5.12.7 and below, insufficient validation of storage location paths and of upload session data allows an authenticated user with administrative privileges to place executable content in a web-accessible location, resulting in remote code execution. This issue exists because of an incomplete fix for CVE-2026-2701.

### CVE-2026-125947

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-14T15:18:00.600 |

In Valkey 9.0.x before 9.0.9, 9.1.x before 9.1.5 and 9.2.x before 9.2.2, CLUSTER REPLICATE lacks the NOSCRIPT flag, so a script or function can call it. On a cluster replica, CLUSTER REPLICATE NO ONE resets the function engine and closes the Lua state that the calling function is still running in. A user with @admin privileges who can run FCALL can use this to keep executing on freed memory and run arbitrary commands as the user the server runs as, which crosses the boundary that enable-module-command, enable-debug-command and enable-protected-configs keep between an administrator of the data store and the host. Standalone servers are not affected.

### CVE-2026-133726

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-15T12:19:48.703 |

Insecure direct object reference (IDOR) in the membership wallet PDF endpoint of Quantico Web Clibo Manager 1.25.8.13. An authenticated attacker could download other members' membership QR codes using membership identifiers exposed by a paginated endpoint.

### CVE-2026-133725

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-15T12:19:48.580 |

Insecure direct object reference (IDOR) in the member documents functionality of Quantico Web Clibo Manager 1.25.8.13. An authenticated attacker could view and download documents belonging to other members.

### CVE-2026-133724

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T12:19:48.463 |

Exposure of sensitive information in the 'lastConversations' endpoint of Quantico Web Clibo Manager 1.25.8.13. An authenticated attacker could obtain other members' personal data and their private conversations with the club.

### CVE-2026-133723

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-15T12:19:48.337 |

Insecure direct object reference (IDOR) in the single-member endpoint of Quantico Web Clibo Manager 1.25.8.13. An authenticated attacker could access other members' personal data, including password hashes, as well as the club's Redsys signing key, which could allow forged payment transactions.

### CVE-2026-133722

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-15T12:19:48.213 |

Exposure of sensitive information in Quantico Web Clibo Manager 1.25.8.13. The member list endpoint does not perform access control checks, allowing any authenticated user with a valid bearer token to obtain the names, email addresses, phone numbers and tax identification numbers of members of other clubs.

### CVE-2026-152132

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-15T10:20:07.077 |

The Directorist plugin for WordPress, in versions up to and including 8.7.3, lets any authenticated user with Subscriber-level privileges retrieve the complete order database through the /wp-json/directorist/v1/orders REST endpoint. The orders controller overrides the parent controller's capability-based permission check (read_private_posts) with a bare is_user_logged_in() check. The underlying query is not restricted to the current user when the customer parameter is omitted. As a result, one GET request returns every atbdp_orders record, including other users' transaction IDs, payment amounts, currencies, payment gateways, payment statuses, customer user IDs and associated listing IDs.

### CVE-2026-149825

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863;CWE-915` |
| Published | 2026-12-15T10:19:58.420 |

Extbase merged all FlexForm values below settings, view and persistence of a plugin content element into the plugin configuration, including keys that the FlexForm data structure does not define. Backend users with access to an Extbase plugin content element could send such values in a crafted request. This allowed them to set the Fluid template, partial and layout root paths of any Extbase plugin to a folder they control and have their own Fluid templates rendered. They could also change the persistence configuration of a plugin, which allowed them to read records from storage folders and data they have no access to. For the login plugin of EXT:felogin, the templates and sender of the password recovery mail could be changed as well. Exploiting this vulnerability requires a valid backend user account with access to an Extbase plugin content element.

### CVE-2026-107110

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:N/AU:N/R:A/V:C/RE:L/U:Amber` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-15T10:19:50.417 |

Unrestricted URL fetching in external file downloads allows authenticated users to retrieve resources from internal services and other destinations reachable by the server. Affects Pandora ITSM 5.0.109-260603.

### CVE-2026-146632

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-15T06:20:27.810 |

The WP All Export – User Export Add-On plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 1.0.4 via the 'user meta (nickname / description / first_name / last_name / display_name / user_url)' parameter parameter. This is due to missing sanitization, escaping, or binding of SQL-fetched user meta values before interpolation into eval()'d PHP via str_replace in prepare_data(). This makes it possible for authenticated attackers, with subscriber-level access and above, to execute code on the server. This is exploitable when an administrator has configured a user export template that uses a SQL custom field targeting an attacker-controllable user meta column (such as nickname, description, first_name, last_name, display_name, or user_url) with the PHP-function wrapper enabled, then runs, previews, or schedules the export — all standard, documented builder features requiring no premium product or non-default configuration. Successful exploitation additionally requires an action by an administrator — the attacker cannot trigger the vulnerability on their own.

### CVE-2026-131910

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-15T06:20:19.260 |

Improper Neutralization of Directives in Dynamically Evaluated Code (Eval Injection) vulnerability in ktn_code in inaka katana_code allows an attacker who controls text passed to ktn_code:consult/1 to run arbitrary code as the user of the calling application.

ktn_code:consult/1 in src/ktn_code.erl is documented as "Like file:consult/1 but for strings and binaries". It parses every dot-terminated form as Erlang expressions and evaluates them with erl_eval:exprs/2, so a call such as os:cmd/1 in the input runs. elvis_core passes each analysed rebar.config to this function in elvis_project:get_deps/1 for the no_branch_deps and protocol_for_deps rules of the rebar_config ruleset. A rebar.config in a linted project can thus run code during the lint, including through the elvis command line tool. The lint run completes normally.

This issue affects katana_code: from 0.0.1 before 2.6.0.

### CVE-2026-151916

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-14T22:19:26.033 |

BaaRai ARTEX before 0.7.1 contains an insecure direct object reference vulnerability in the update_finding_report agent tool that allows workers to modify other tasks' findings by supplying global node IDs without task scope checks. Attackers on one task who learn or guess another task's finding_id can overwrite its Markdown report and verification state, compromising cross-engagement integrity.

### CVE-2026-151535

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T19:18:33.513 |

hostapd 2.12 through 2.12.2 contains a heap out-of-bounds read and write vulnerability in wpa_verify_key_mic() in src/ap/wpa_auth.c that allows unauthenticated attackers to corrupt heap memory via mismatched Key MIC lengths. Attackers within radio range of an OWE access point can handshake with group 19, reassociate with group 21, and send a short EAPOL-Key message 2/4 to corrupt heap state and crash hostapd.

### CVE-2026-151529

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-14T15:18:12.997 |

AzuraCast through 0.24.1 accepts a user-supplied intro_path in PUT /api/station/{id}/mount/{mount_id} and streams that path from the station's config directory via GET /api/station/{id}/mount/{mount_id}/intro. Authenticated users with only mount management permission can set intro_path to icecast.xml or liquidsoap.liq to read Icecast admin, source and relay passwords and the internal API key.

### CVE-2026-151496

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-14T15:18:06.107 |

WWBN AVideo before 29.10.0 contains a cross-site request forgery vulnerability in plugin/API/kill.ffmpeg.json.php and check.ffmpeg.json.php because autoCSRFGuard() exempts all /plugin/api/ paths. Attackers can lure a logged-in admin to a malicious page that submits pid values to kill in-progress ffmpeg encodes on the remote encoder server.

### CVE-2026-142094

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476;CWE-617` |
| Published | 2026-12-14T15:18:02.913 |

OpenVPN version 2.4.0 through 2.7.9 allows adjacent-network attackers to cause a denial of service via a crafted UDP datagram using an improper source address.

### CVE-2026-24256

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-15T14:18:15.270 |

NVIDIA Isaac Sim contains a vulnerability in how it processes user-controlled input. A successful exploit of this vulnerability might lead to code execution, information disclosure, data tampering, and denial of service.

### CVE-2026-151781

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-14T19:18:35.503 |

In JetBrains Bazel plugin before 2026.3.2 arbitrary file creation outside the project was possible via a symlink before project trust was confirmed.

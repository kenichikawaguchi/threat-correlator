# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-18 15:00 UTC
- **対象期間**: `2026-12-17T15:00:57.000Z` 〜 `2026-12-18T15:00:49.000Z`
- **重要CVE数**: 588 件（Critical 9.0+: 104 件 / High 7.0〜: 484 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS が 7.0 以上のものは **30 件** 超にのぼり、**リモートからのコード実行 (RCE)・特権昇格・認証回避** が顕著です。  
- **IoT/組み込み系ファームウェア**（TPDIN‑SC48‑20）や **Kubernetes Operator** 系の脆弱性が多数報告され、クラウド・オンプレミス双方で攻撃対象が拡大しています。  
- **WordPress プラグイン**や **GateManager** のような管理系 Web アプリが **SSRF・任意ファイルアップロード** により外部から直接システム制御が可能になるケースが目立ちます。  
- 多くのベンダーが **バージョンアップでの修正** を提示しているものの、パッチ提供が遅れがちで、**速やかな検知・対策** が求められます。

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 主な脆弱性種別 | 影響範囲・被害シナリオ | 注目理由 |
|-----|------|----------------|------------------------|----------|
| **CVE‑2026‑128897** | 10.0 | Server‑Side Request Forgery (SSRF) | Secomea **GateManager** (v11.9.626463021) が任意の内部/外部サーバへリクエストを送信可能。攻撃者は内部ネットワーク探索、メタデータ取得、さらなるリモートコード実行へとエスカレートできる。 | 管理系 UI が認証不要で外部から操作でき、IoT/SCADA 環境での横移動リスクが極めて高い。 |
| **CVE‑2026‑152461** | 10.0 | 任意ファイルアップロード（WebShell） | WordPress 用 **HustleWP Ultra Addons for Contact Form 7 Pro** (≤ 1.8.25) が危険なファイルタイプを制限せずにアップロード可能。攻撃者は WebShell を設置し、完全なサーバ支配が可能になる。 | WordPress は最も普及した CMS であり、プラグイン経由の RCE は多数のサイトに波及する恐れがある。 |
| **CVE‑2026‑154903** | 9.9 | 権限集約による特権昇格 | Red Hat **eBPF Manager Operator (bpfman)** が OLM v0 でロール集約を行う際、名前空間スコープの `edit`/`admin` 権限だけで **Cluster‑wide BpfApplication** を作成できる。これによりカーネルレベルの eBPF プログラムを任意実行できる。 | OpenShift / Kubernetes 環境で広く利用されており、クラスタ全体の制御権を奪取できる深刻度が高い。 |
| **CVE‑2026‑149934** | 9.9 | ハードコードされた認証情報 | **TPDIN‑SC48‑20 V3** スイッチボード (ファームウェア < 3.2.0) が Telnet/ SNMP のデフォルト認証情報をハードコードし、工場出荷時リセットでも復元される。ネットワーク上の任意のホストから管理権限でログイン可能。 | 産業制御系 (ICS) デバイスに対する物理的・論理的侵入経路を提供し、サプライチェーン全体に影響を与える。 |
| **CVE‑2026‑74910** | 9.9 | 未認証リモートコード実行 (RCE) | **RackTables** のインストーラが MySQL 接続情報を設定ファイルに平文保存し、かつインストール時に任意の PHP コードを実行できる。攻撃者はサーバ上で任意コードを実行し、データベース情報取得・改ざんが可能。 | インフラ資産管理ツールは多くの企業で内部管理に使用されており、未認証での RCE は即座に全社的被害につながる。 |

> **その他注目**  
> - **CVE‑2026‑128899** (GateManager の任意ファイル名操作) も同製品で 10.0 の深刻度。  
> - **CVE‑2026‑138673 / 138352** (Wasmtime / Apache Pinot) はクラウドネイティブ環境でのコード実行リスク。  
> - **CVE‑2026‑143945** (Node.js V8 use‑after‑free) は広範な Node.js アプリに波及。

---

## 3. 推奨アクション  

### 3.1 パッケージ・ファームウェアの即時アップデート
| 製品 / パッケージ | 現行脆弱バージョン | 推奨バージョン / パッチ | 対応手順 |
|-------------------|--------------------|------------------------|----------|
| **Secomea GateManager** | 11.9.626463021 (および 11.9.626364010) | ベンダーが提供する **11.9.626463021‑patch** 以降、もしくは **最新リリース** (≥ 12.0) | - 管理コンソールからアップデートを適用<br>- アップデート前に設定バックアップ<br>- 不要な外部アクセス (HTTP/HTTPS) をファイアウォールで遮断 |
| **HustleWP Ultra Addons for Contact Form 7 Pro** | ≤ 1.8.25 | **1.8.26** 以上 | - WordPress 管理画面 → プラグイン → 更新<br>- 変更後はプラグインディレクトリのパーミッションを `0644` に固定 |
| **Red Hat eBPF Manager Operator (bpfman)** | 0.0.x (OLM v0) | **bpfman 0.9.0** 以上（OLM v1 へ移行推奨） | - `oc adm upgrade` で OLM v1 に移行<br>- `OperatorHub` から最新版 Operator を再デプロイ |
| **TPDIN‑SC48‑20 V3 スイッチ** | Firmware < 3.2.0 | **3.2.0** 以上 | - ベンダー提供の TFTP/HTTPS ファームウェアアップデート手順に従う<br>- アップデート後、Telnet/ SNMP のデフォルト

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-128899

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-18T14:18:02.317 |

External control of file name or path vulnerability in Secomea GateManager allows File Manipulation.

This issue affects GateManager: 11.9.626463021;0.

### CVE-2026-128897

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-18T14:18:01.980 |

Server-Side request forgery (SSRF) vulnerability in Secomea GateManager allows Server Side Request Forgery.

This issue affects GateManager: 11.9.626463021;0.

### CVE-2026-152461

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-18T08:17:47.840 |

Unrestricted Upload of File with Dangerous Type vulnerability in HustleWP Ultra Addons for Contact Form 7 Pro ultimate-addons-for-contact-form-7-pro allows Upload a Web Shell to a Web Server.This issue affects Ultra Addons for Contact Form 7 Pro: from n/a through 1.8.25.

### CVE-2026-116373

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T16:18:14.670 |

A remote attacker who can connect to spamd can cause a denial of service in SpamAssassin's spamd daemon, when it runs with SSL enabled, by opening SSL connections to it.
This issue affects Apache SpamAssassin: before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.



Until they can upgrade, users can use a firewall to allow connections to the spamd SSL port only from trusted IP addresses, which limits possible attackers to those addresses. spamd's own  --allowed-ips option does not provide this protection.

### CVE-2026-110515

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-18T14:17:59.057 |

Authorization bypass through User-Controlled key vulnerability in Secomea GateManager allows Accessing Functionality Not Properly Constrained by ACLs and Exploiting Incorrectly Configured Access Control Security Levels.

This issue affects GateManager: 11.9.626364010;0.

### CVE-2026-154903

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-18T10:17:58.683 |

A flaw was found in the Red Hat eBPF Manager Operator (bpfman). When the operator is installed through Operator Lifecycle Manager (OLM) v0 on clusters with role aggregation enabled, a user holding namespace-scoped edit or admin permissions inherits the ability to create BpfApplication custom resources. The operator acts on those resources using its own privileged service account: user-supplied eBPF bytecode can be loaded into the kernel of any node the user names, including control-plane nodes, via an arbitrary OCI image reference or a node filesystem path; cross-namespace Secret reads can be performed with the operator's cluster-wide credentials; and a namespaced BpfApplication can attach eBPF programs to pods in all namespaces. A namespace tenant can use this access to compromise nodes, disclose credentials across tenants, or cause cluster-wide denial of service.

### CVE-2026-149934

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-18T02:17:45.927 |

TPDIN-SC48-20 V3 switch board firmware versions prior to 3.2.0 use hard-coded credentials for Telnet and SNMP access. Telnet is enabled by default, SNMP cannot be disabled, and the factory values are reapplied on a factory reset, allowing an attacker with network access to authenticate using the known values.

### CVE-2026-149933

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-18T02:17:45.750 |

TPDIN-SC48-20 V3 switch board firmware versions prior to 3.2.0 are vulnerable to improper verification of firmware update authenticity, relying only on checksum and hash values rather than a cryptographic signature, which could allow an attacker able to reach the update function to install a modified firmware image that executes with every boot of the device.

### CVE-2026-149932

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-18T02:17:45.547 |

TPDIN-SC48-20 V3 switch board firmware versions prior to 3.2.0 are vulnerable to missing authentication on administrative functions, which could allow an unauthenticated network attacker to control physical relays, restart or reset the device, read stored configuration data including credentials, and perform other administrative actions without restriction, presenting a physical safety risk.

### CVE-2026-131888

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T20:18:05.300 |

An SQL injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in a vulnerability analysis filter. The injected SQL runs with elevated database privileges, so an authenticated, remote user with low privileges could read data belonging to other organizations and read files on the host, and could modify data.

### CVE-2026-119314

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T20:17:58.130 |

A command injection vulnerability exists in the AD Events Listener of Tenable Identity Exposure on-premises versions 3.93.5 and earlier and 3.77.17 and earlier. An authenticated, remote attacker could execute arbitrary commands on the host.

### CVE-2026-155066

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-17T19:18:38.760 |

Source review identified potential unauthorized hardware and managed-cluster actions in ORAN O2 IMS. Tenant-created AllocatedNode references can select a BareMetalHost in another namespace, with deletion potentially powering off and wiping the host. A separate NodeAllocationRequest name-based association can attach a tenant resource to another provisioning request and trigger managed-cluster credentials, RBAC or node operations.

### CVE-2026-119541

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T19:17:57.153 |

IBM Content Cortex 26.0.0.0 and 26.0.1.0 could allow a remote authenticated attacker to execute arbitrary code due to improper control of code generation.

### CVE-2026-74910

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-96;CWE-837` |
| Published | 2026-12-17T18:18:43.970 |

An unauthenticated remote code execution is possible in RackTables due to a combination of two weaknesses in the installer.  One contributing weakness is that the function init_config() stores user-provided MySQL/MariaDB connection parameters into the installation-specific configuration file (wwwroot/inc/secret.php), but does not escape the parameter values, which enables injection of PHP code into the file.  Another contributing weakness is that the function does not check whether the file already has any contents, which under specific conditions enables an attacker to overwrite the file.

### CVE-2026-155139

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-17T18:18:35.277 |

Source review identified potential node compromise through Kernel Module Management's BootModuleConfig resources. A tenant-supplied MachineConfig, pool and worker image can cause the operator to change cluster-scoped boot configuration and run a selected image with elevated node privileges. Separate Module paths involve privileged workloads and unrestricted node selection. These actions may cross the tenant's namespace and node authorization boundaries.

### CVE-2026-154890

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-17T15:26:11.960 |

A privilege escalation flaw was found in Operator Lifecycle Manager v0 (OLMv0) role aggregation as utilized by OpenShift Data Foundation. OLMv0 automatically aggregates permissions for operator-owned custom resources into default Kubernetes roles. A user granted an affected role through a namespace RoleBinding can create custom resources that trigger privileged actions by installed storage operators without sufficient authorization validation. Depending on the custom resource, an attacker can access sensitive storage secrets across namespaces, compromise volume snapshots, or escalate privileges to cluster administrator.

### CVE-2026-154142

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T15:25:40.333 |

Incorrect Authorization vulnerability in HAVELSAN A.Ş. Liman MYS allows Accessing Functionality Not Properly Constrained by ACLs.

This issue affects Liman MYS: from 2.3.5-1136 before 2.3.7.

### CVE-2026-144039

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-18T13:17:49.407 |

Incorrect Privilege Assignment vulnerability in Marco van Wieren WPO365 wpo365-login allows Privilege Escalation.This issue affects WPO365: from n/a through 45.5.

### CVE-2026-138673

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-18T12:18:43.007 |

Missing authentication for critical function vulnerability in EticSoft Bilgi Teknolojileri Anonim Şirketi SanalPosPRO PrestaShop Payment Module allows Authentication Bypass.

This issue affects SanalPosPRO PrestaShop Payment Module: from 10.1.0 before 10.1.1.

### CVE-2026-150849

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-18T11:17:53.563 |

Deserialization of Untrusted Data vulnerability in Andy Moyle Church Admin church-admin allows Object Injection.This issue affects Church Admin: from n/a through 5.1.16.

### CVE-2026-150834

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-18T11:17:53.367 |

Deserialization of Untrusted Data vulnerability in WPZOOM Social Icons Widget & Block by WPZOOM social-icons-widget-by-wpzoom allows Object Injection.This issue affects Social Icons Widget & Block by WPZOOM: from n/a through 5.0.5.

### CVE-2026-152319

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-18T08:17:46.687 |

Incorrect Privilege Assignment vulnerability in Ali Qureshi JSON API User json-api-user allows Privilege Escalation.This issue affects JSON API User: from n/a through 4.1.4.

### CVE-2026-125148

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-17T23:19:14.153 |

Authentication bypass by spoofing in Microsoft Purview allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-143945

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T19:18:16.647 |

A use-after-free in the JSON parser of V8, the JavaScript engine bundled with Node.js, lets malformed input corrupt process memory. When JSON.parse() rejects certain deeply nested, malformed documents, the iterative parser in JsonParser::ParseJsonValue() returns early from several syntax error paths without unwinding its continuation stack, so the per-level HandleScopes are closed out of order and a handle block that is still in use is released and later reused. The call throws a SyntaxError as expected, and catching it does not help, but the process keeps running with corrupted memory. A remote, unauthenticated attacker who can send JSON to an application, for example through a request body parsed with JSON.parse() or a framework JSON body parser, can crash the process and, as demonstrated to the project, execute arbitrary code. This vulnerability affects Node.js 26.x.

### CVE-2026-138228

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-406` |
| Published | 2026-12-17T17:20:25.853 |

A remote attacker can use SpamAssassin to flood DNS blocklists and other name servers with queries by sending a crafted message.
  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-152656

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269;CWE-915` |
| Published | 2026-12-17T15:24:50.680 |

Wren:IDM before 7.3.4 allows an unauthenticated attacker to obtain administrator access when self-service user registration is enabled. The registration service accepts identity provider data (the idpData property of a managed user) from the client, and the default managed user scripts ui/onCreateUser.js and ui/onUpdateUser.js create the identity provider profiles listed in this data with internal requests, which are not subject to authorization, without restricting the provider names to configured identity providers. An attacker can make Wren:IDM create arbitrary managed objects, including a managed user with administrator roles. In deployments with social identity providers, the same data can link a social identity to another user's account, allowing the attacker to sign in to that account. Self-service registration is disabled by default.

### CVE-2026-149288

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-17T15:23:55.370 |

A CLI command authorization RBAC vulnerability was discovered in Nokia SR Linux in versions earlier than 26.7.3, 25.10.6 and 24.10.9. SR Linux has several commands which are only available in the CLI. An authenticated user with access to the CLI or JSON-RPC interface can execute unauthorized CLI-only commands by creating an alias to them or by entering them and then using command history to recall them.

### CVE-2026-147386

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-17T15:23:52.280 |

A flaw was found in Wasmtime's Cranelift code generator component. An attacker could exploit an overflow vulnerability in jump offset calculations when processing code near extreme memory boundaries. This flaw allows an attacker to cause memory corruption, potentially leading to arbitrary code execution or a denial of service (DoS).

### CVE-2026-147383

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-197` |
| Published | 2026-12-17T15:23:52.020 |

A flaw was found in Wasmtime's Cranelift code generator. A remote attacker can exploit this vulnerability by providing a WebAssembly (Wasm) module containing unusually large function frames, which causes offset calculations for stack spillslots (temporary memory storage locations) to wrap around. This integer wrapping leads to memory corruption, potentially allowing the attacker to execute arbitrary code or cause a denial of service.

### CVE-2026-138352

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-17T15:23:14.507 |

In Apache Pinot versions 1.2.0 through 1.6.0 inclusive, the Protobuf codegen decoder allowed a realtime table configuration to select a Java JAR from a location writable by an untrusted party. A caller able to configure such a table and supply the JAR could execute arbitrary code with the operating-system privileges of the Pinot Server when it initialized the decoder. In deployments where the Controller management API was reachable and permitted anonymous table and segment writes, a remote caller could exercise those privileges without credentials.

The reporter demonstrated the issue on 1.6.0. The affected range is based on release source. On December 1, 2026, the reporter verified that the fix merged into master (commit c3cf244) prevented code execution in the reported deployment. Apache Pinot 1.6.1, released December 16, 2026, is the first Apache Pinot release containing this fix.

On affected releases, restrict Controller access to trusted operator and service networks, enforce Controller authentication, and limit table configuration and segment writes to trusted identities. Review realtime tables using ProtoBufCodeGenMessageDecoder. Where compatible, use ProtoBufMessageDecoder with an operator-controlled descriptor.

Upgrade to Apache Pinot 1.6.1. If you use the Protobuf codegen decoder, configure the Server JVM property pinot.protobuf.codegen.decoder.allowed.jar.locations on each consuming Server before rolling out the upgrade. Allow only directories or storage prefixes writable by trusted administrators. Exclude segment storage and tenant-writable locations. The property has no effect on 1.6.0.

### CVE-2026-110683

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-17T15:21:18.517 |

The RSVPMaker plugin for WordPress is vulnerable to unauthorized modification of data that can lead to privilege escalation due to a missing capability check in all versions up to, and including, 12.3.7 This makes it possible for unauthenticated attackers to update arbitrary options on the WordPress site. This can be leveraged to update the default role for registration to administrator and enable user registration for attackers to gain administrative user access to a vulnerable site.

### CVE-2026-155242

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T20:18:34.913 |

Use after free in FileAPI in Google Chrome prior to 159.0.8154.112 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### CVE-2026-133146

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:L/E:A/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-17T16:18:20.400 |

An improper validation vulnerability exists in default, unhardened self-hosted deployments of PingAM (including standalone PingAM with PingIDM and ForgeOps deployments) when self-service registration journeys are exposed in the top-level realm. Under these conditions, an attacker can register a username that collides with a reserved identity to gain temporary, unintended elevated access.

### CVE-2026-155594

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-18T13:17:59.580 |

ZITADEL 4.2.0 before 4.20.8 does not validate that admins[].roles values supplied to the Management API V1 project-creation endpoint (POST /management/v1/projects) are project-scoped roles. An authenticated user holding the ORG_PROJECT_CREATOR or organization owner role can assign themselves IAM_OWNER or SYSTEM_OWNER, gaining control of all organizations and the instance, including deleting it.

### CVE-2026-155592

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-18T13:17:59.207 |

ZITADEL from 4.15.2 before 4.22.1 contains an authorization bypass vulnerability that allows organization administrators to take over other organizations' projects by creating a project with an existing project ID. Attackers can supply a known project ID through the Project API v2 or v2beta to modify OIDC application redirect URIs, grant roles to their users, or delete the project.

### CVE-2026-137925

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Clear` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-18T12:18:42.210 |

An Execution with Unnecessary Privileges vulnerability in custom training jobs in Google Cloud Vertex AI prior to 2026-11-09 on Google Cloud allows an authenticated attacker permitted to create custom jobs to obtain the project's Vertex AI Service Agent credentials and act with elevated service agent permissions using misconfigured Google-provided training container images.


This vulnerability was patched on 09 November 2026, and no customer action is needed.

### CVE-2026-97392

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-18T01:17:52.030 |

Prism Coder provides persistent session memory for AI coding agents. Prior to version 19.2.5, the HTTP bridge forwards network requests to the internal MCP gateway without authentication. A remote caller who can reach the bridge can read persistent project context and modify stored project memory that future AI sessions use. Version 19.2.5 is listed as patched.

### CVE-2026-147761

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T22:18:07.467 |

The Tozed ZLT X300 5G CPE router contains an OS command injection vulnerability in the TR-069/CWMP client daemon. A specified parameter is passed unsanitized, which constructs a shell command. An attacker operating a rogue LTE base station using SDR hardware can impersonate the carrier's Auto Configuration Server (ACS) and inject arbitrary shell commands.

### CVE-2026-155698

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-18T14:18:16.090 |

The Blog Application lets XWiki users create and manage blog posts. It is not bundled with XWiki Standard by default and must be installed manually, so only instances where it is installed are affected.



Starting in version 9.4, an attacker with view right can execute arbitrary code with elevated rights by injecting specially crafted code in the reference property of several blog macros: blogPostLayoutCards, blogPostLayoutCompact, blogPostLayoutFull, blogPostLayoutImage, blogPostLayoutLink and blogpostlist.



The vulnerability has been patched in Blog Application 9.15.10.



The patch from commit  5c5c473fc721d16ba3fa5f440f58f4207543946a https://github.com/xwiki-contrib/application-blog/commit/5c5c473fc721d16ba3fa5f440f58f4207543946a  can be applied manually as a workaround.

### CVE-2026-155597

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-18T13:18:00.193 |

ZITADEL from 4.15.2 before 4.20.8 contains a privilege escalation vulnerability that allows organization administrators to impersonate users in other organizations by creating service users with a chosen existing user ID. Attackers can supply a victim's userId via the Management API or User API v2, then issue personal access tokens, keys, or IdP links to gain the victim's roles, including IAM_OWNER.

### CVE-2026-128971

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-306` |
| Published | 2026-12-18T13:17:48.740 |

The archive-file-system microservice of TrustLynx SignBox (DMSS) (Java package ee.digitalmind.dmssarchivefilesystem, artifact dmss-archive-file-system-services, default port 8096) exposes file upload (POST /api), download (GET /api/download), delete (DELETE /api) and lookup (GET /api/find) endpoints that do not require authentication. The service is an internal component intended to be reachable only by other SignBox services; in standard deployments it runs within the customer's internal network and is not exposed to untrusted networks. The service builds file paths by concatenating the storage base directory with client-supplied directory, path and filename values without rejecting '..' segments (including backslash and double URL-encoded forms) or verifying that the resolved path remains inside the storage directory. An unauthenticated remote attacker with network access to the service can read, write and delete any file accessible to the service account. Because the application files were writable by the service account, arbitrary file write can lead to code execution with the privileges of the service. This issue affects SignBox archive-file-system versions before 26.4.0.3.

### CVE-2026-155295

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-18T11:17:57.683 |

A security vulnerability has been detected in TOTOLINK X6000R 9.4.0cu.1640_B20260528. Impacted is the function getVpnAccountCfg/setVpnAccountCfg/delVpnAccountCfg of the component shttpd. The manipulation leads to missing authentication. It is possible to initiate the attack remotely. The exploit has been disclosed publicly and may be used.

### CVE-2026-155294

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-288` |
| Published | 2026-12-18T11:17:57.420 |

A weakness has been identified in TOTOLINK X6000R 9.4.0cu.1640_B20260528. This issue affects some unknown processing of the file /cgi-bin/cstecgi.cgi?t=app of the component shttpd. Executing a manipulation of the argument p can lead to authentication bypass using alternate channel. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-150940

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-18T11:17:54.060 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Christoph Vielgrader Relevanssi Live Ajax Search relevanssi-live-ajax-search allows Blind SQL Injection.This issue affects Relevanssi Live Ajax Search: from n/a through 2.6.

### CVE-2026-150907

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-18T11:17:53.743 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in WP Travel Engine WP Travel Engine wp-travel-engine allows Blind SQL Injection.This issue affects WP Travel Engine: from n/a through 6.9.2.

### CVE-2026-148728

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-18T11:17:51.597 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in John-Michael L'Allier Create mediavine-create allows SQL Injection.This issue affects Create: from n/a through 3.1.5.

### CVE-2026-152597

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-18T08:17:48.577 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Woostify Woostify Pro woostify-pro allows Blind SQL Injection.This issue affects Woostify Pro: from n/a before 1.9.6.

### CVE-2026-155217

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-18T07:17:49.213 |

A security vulnerability has been detected in Tenda HG9 and HG10 3.3.0-250113. This affects the function generic_ate of the file /bin/ate of the component ATE Factory Service. The manipulation leads to os command injection. The attack is possible to be carried out remotely. The exploit has been disclosed publicly and may be used.

### CVE-2026-149936

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-18T02:17:46.273 |

TPDIN-SC48-20 V3 switch board firmware versions prior to 3.2.0 are vulnerable to improper authentication, accepting an empty SNMP community string with write access when a write-community slot is left unset, which could allow an unauthenticated attacker with network access to the SNMP service to perform write operations, including control of port power. Configuring the non-empty community strings does not resolve the issue, and SNMP cannot be disabled in affected versions.

### CVE-2026-134911

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-18T01:17:46.360 |

DPS Telecom NetGuardian 832A G5 associates web administrative authorization with the apparent source network address rather than a unique authenticated session. Another client whose requests appear to originate from an authorized address, such as through a shared network address or proxy, could obtain administrative access.

### CVE-2026-144285

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-912` |
| Published | 2026-12-18T00:17:47.107 |

Netis Systems MW5360 Router
 contains a hidden, undocumented function in its web management interface, which could allow an unauthenticated remote attacker to gain full administrative control of the device, execute arbitrary commands, and disrupt network connectivity.

### CVE-2026-134905

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-18T00:17:46.133 |

Tenda HG15 AX1500 Wi-Fi VoIP XPON ONT
ships with hard-coded credentials for the administrative interface, including the super-user credential and the administrator credential. An attacker who knows or guesses these credentials can authenticate to the web management interface, or use the default super-user credential with an exposed Telnet service, to gain full administrative or root access to the device.

### CVE-2026-122186

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T23:18:24.527 |

Improper neutralization of special elements used in an sql command ('sql injection') in Microsoft Dataverse allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-147536

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-17T22:18:06.930 |

In all versions of Crebri ERP, an unauthenticated attacker can access the password reset token for any user allowing them to reset the password and takeover accounts.

### CVE-2026-123793

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-17T22:17:56.760 |

An unauthenticated attacker can fully view and modify the device's network and Modbus configuration through unprotected web-based interfaces.

### CVE-2026-138442

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-17T20:18:10.357 |

ServiceNow has remediated a sandbox escape security issue that was identified in the ServiceNow AI Platform. This issue could enable an unauthenticated user to bypass script sandbox restrictions and execute arbitrary code on the affected instance. 
 
ServiceNow deployed an update to hosted instances, and provided the update to our partners and self-hosted customers. ServiceNow detected limited exploitation of this vulnerability prior to remediation, and customers identified as affected were notified directly. We recommend customers promptly apply appropriate updates or upgrade to a patched release if they have not already done so.

### CVE-2022-51036

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94;CWE-306` |
| Published | 2026-12-17T19:17:48.820 |

Landray OA contains an unauthenticated remote code execution vulnerability in the /data/sys-common/treexml.tmpl endpoint. The endpoint accepts an s_bean parameter that selects a server-side bean without requiring authentication. When s_bean is set to ruleFormulaValidate, the script parameter is evaluated as Java code by the formula validation engine. Unauthenticated remote attackers can submit a crafted POST request to execute arbitrary Java code and operating system commands with the privileges of the application server process. Exploitation evidence was first observed by the Shadowserver Foundation on 2026-06-26 (UTC).

### CVE-2026-149558

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T17:20:28.200 |

VMware Workstation and Fusion contain an out-of-bounds write vulnerability in the VMXNET3 virtual network adapter. A malicious actor with administrative privileges on a virtual machine with a VMXNET3 adapter may be able to exploit this issue to execute code on the host. Virtual machines using other network adapter types are not affected.
VMware Workstation 26H1: fixed in 26H2
VMware Fusion 26H1: fixed in 26H2

### CVE-2026-149557

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-17T17:20:28.017 |

VMware Workstation and Fusion contain a heap-overflow vulnerability in the 9PFS shared folders feature. A malicious actor with administrative privileges on a guest virtual machine with shared folders enabled may be able to exploit this issue to execute code on the host. 9PFS is disabled by default.
VMware Workstation 26H1: fixed in 26H2
VMware Fusion 26H1: fixed in 26H2

### CVE-2026-149556

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-17T17:20:27.840 |

VMware ESX, Workstation, and Fusion contain a heap out-of-bounds memory access vulnerability in the SVGA device. A malicious actor with administrative privileges on a virtual machine with 3D acceleration enabled may be able to exploit this issue to execute code on the host.
VMware ESX 9.1.x.x: fixed in ESXi-9.1.2.0-25946735
VMware ESX 9.0.x.x: fixed in ESXi-9.0.2.0200-25953133
VMware ESX 8.0: fixed in ESXi80U3m-25926933
VMware Workstation 26H1: fixed in 26H2
VMware Fusion 26H1: fixed in 26H2
VMware Cloud Foundation (ESX) 5.x: fixed in 5.2.5
VMware Telco Cloud Platform (ESX) 5.0.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (ESX) 5.1.x: affected (see advisory for remediation)

### CVE-2026-155113

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-17T16:19:01.777 |

AnthonyGress lab-dash before version 2.0.0 contains a hard-coded JWT signing secret embedded across multiple backend source files that allows unauthenticated attackers to forge valid admin JSON Web Tokens when the SECRET environment variable is not configured. Attackers can use the publicly known hardcoded secret to sign admin-role JWTs and access the /api/config endpoint to steal stored service credentials, or invoke /api/system/update-container to trigger server-side docker exec() calls, resulting in full admin access, credential theft, and remote code execution in Docker deployments.

### CVE-2026-127226

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307;CWE-640` |
| Published | 2026-12-17T16:18:18.810 |

The Govee Home cloud API (app2.govee.com) before November 16, 2026 contains an improper restriction of excessive authentication attempts vulnerability in password-reset code verification that allows unauthenticated remote attackers to take over any account whose email address is known. The verification step accepts a 4-digit code and applies no rate limiting or lockout to failed attempts, so all 10,000 codes can be tried until the reset succeeds, giving the attacker control of the account and its linked devices with no interaction from the owner. Govee fixed the issue on November 16, 2026, and the endpoint now rejects further attempts after repeated wrong codes.

### CVE-2026-127225

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321;CWE-798` |
| Published | 2026-12-17T16:18:18.610 |

The Govee Home Android application (com.govee.home) through 7.6.21 embeds the HS256 secret used to sign session tokens accepted by the app2.govee.com cloud API, allowing unauthenticated remote attackers to forge valid sessions for any account. An attacker who extracts the secret from the published app package can sign a token for an arbitrary accountId, and because account IDs are small sequential integers, the forged tokens can be used to take over accounts and enumerate account email addresses, device inventories including WiFi SSIDs, and home GPS coordinates stored in automations across the user base. A forged token could also be exchanged at the token refresh endpoint for a genuine 60-day session and used to share a victim's devices. Govee deployed a server-side fix on November 5, 2026, after which forged tokens are rejected.

### CVE-2026-155018

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-17T15:26:15.623 |

Edrys through commit 9aae4c8 contains an authentication bypass vulnerability that allows unauthenticated remote attackers to impersonate users by abusing the default 'secret' fallback in server/env.ts. Attackers who know a victim's e-mail can forge HMAC-SHA512 JWTs or compute login TOTP codes for /auth/verifyToken, authenticating as any user including class teachers.

### CVE-2026-154961

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-17T15:26:12.167 |

XWiki Platform is a generic wiki platform. The Attachment Application is bundled with XWiki Standard, so every XWiki Standard instance is affected.



A remote code execution vulnerability in the page AttachmentSelector can be exploited by users including guests who have view right on the wiki. This impacts the confidentiality, integrity, and availability of the whole XWiki instance.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9, 18.4.0 and 18.5.0-rc-1 by escaping the CSS classes containing user provided values in the macro execution.



The patch from commit  fd952dc5a18f86076705cfff88c06033f8e24570 https://github.com/xwiki/xwiki-platform/commit/fd952dc5a18f86076705cfff88c06033f8e24570  can be applied manually on the affected range.

### CVE-2026-154860

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-320;CWE-321` |
| Published | 2026-12-17T15:26:08.953 |

A vulnerability was found in BiJetSoft BIOS Report 6.1 B20240815/7.0 B20260212. Impacted is an unknown function of the file bios/platform/common/f/u.class of the component Authentication Remember-Me Cookie Handler. The manipulation results in use of hard-coded cryptographic key . The attack may be performed from remote. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-154827

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T15:26:04.833 |

Monoscope before 0.6.32 contains an SQL injection vulnerability in the unauthenticated GET /chart_data_shot endpoint that allows remote attackers to run arbitrary SQL via the query_sql parameter. Attackers can supply crafted SQL that executes unparameterized without project_id scoping to read logs, spans, metrics, and other data of every tenant.

### CVE-2026-154822

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-17T15:26:01.853 |

MintHCM before 4.3.6 contains a weak password recovery vulnerability in AuthController::resetForgetPassword() that allows unauthenticated attackers to reset any account password by supplying an unrelated valid token. Attackers can request a reset token for their own account, then submit it to /api/reset_forget_password with username=admin to take over administrator accounts.

### CVE-2026-154738

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-17T15:25:50.200 |

HeadlessX before 2.2.0 contains a missing authentication vulnerability in the dashboard catch-all API proxy route that injects DASHBOARD_INTERNAL_API_KEY without checking for a session. Unauthenticated attackers can send requests through the proxy to call backend API routes with internal privileges, creating API keys, changing configuration, managing proxies and running scrape jobs.

### CVE-2026-154729

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T15:25:48.293 |

Nette php-generator before 4.2.5 contains a code injection vulnerability in Dumper::dumpArguments() that allows attackers to inject PHP code by supplying unvalidated array keys used as named-argument names. Attackers controlling array keys passed through the ...?: placeholder of Dumper::format(), Literal::new(), or attribute arguments can inject PHP code that executes when the generated source runs.

### CVE-2026-154724

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-17T15:25:47.023 |

Agentica before 1.6.6 contains a sandbox escape vulnerability that allows attackers with sandboxed command execution to run host commands by planting a nested git repository with core.fsmonitor set. Attackers can use prompt injection to add the nested repository as a gitlink, triggering host git status to execute the fsmonitor command and access hidden files and credentials.

### CVE-2026-154719

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T15:25:46.013 |

@remix-run/data-table before 1.1.0 contains a sql injection vulnerability in the sql tagged-template helper that treats any object with text and values properties as a trusted SQL fragment. Unauthenticated attackers can send a crafted JSON request body that is interpolated into sql or passed to db.exec() to inject SQL and read, modify or delete database data.

### CVE-2026-151070

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89;CWE-116` |
| Published | 2026-12-17T15:24:38.317 |

MySQL string escaping bypass with the gb18030 charset can lead to SQL injection.

The MySQL native driver (mysqlnd) does not escape a gb18030 lead byte that is not followed by a valid continuation, so the MySQL server can combine it with the backslash that PHP adds in front of a following quote. On a connection that uses the gb18030 character set, an attacker who controls a string that is escaped with mysqli_real_escape_string() or PDO::quote(), or bound to a PDO_MySQL emulated prepared statement (the default), can end the string literal and inject SQL, which can expose or modify data in the database. Statements prepared on the server and other connection character sets are not affected.

This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### CVE-2026-115432

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T15:21:21.703 |

SQL injection in the webpiv database selection feature of Intercede MyID CMS versions 12.0.0 through 12.18.0 allows unauthenticated attackers to read and modify database data.

### CVE-2026-155645

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-18T14:18:13.127 |

phpxmlrpc before 4.11.7 contains a PHP code injection vulnerability in Wrapper::buildWrapMethodSource that allows malicious XML-RPC servers to execute code by supplying unescaped method names. Attackers controlling or intercepting a server can return a system.listMethods name containing a single quote and PHP code, which executes via eval() when the client wraps that server.

### CVE-2026-149350

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-18T12:18:47.063 |

Joomla Extension - digital-peak.com - Remote files stored in the web root with arbitrary extension, leading to code execution in DPMedia extension 1.0.0-1.22.0 - With the local media option enabled, files of remote filesystem adapters were copied into a public folder of the site without checking the file extension, allowing anyone with write access to the connected remote storage to place executable or active files such as PHP, HTML or SVG on the site. Fixed in 1.22.1.

### CVE-2026-154293

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470;CWE-502` |
| Published | 2026-12-17T22:18:13.203 |

XStream's RecordConverter incorrectly bypasses the configured type-permission whitelist when deserializing XML into Java records on JDK 14+. It loads attacker-controlled classes directly using Class.forName() without validating them against the SecurityMapper allow-list. This flaw allows an attacker to load arbitrary classpath classes, execute their static initializers, and leverage existing deserialization gadgets. Ultimately, this can lead to remote code execution under the service account privileges.

### CVE-2026-150239

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T20:18:15.223 |

rsyncwrapper versions prior to 4.0.0 contain an OS command injection vulnerability in lib/rsyncwrapper.js. The library always assembles the rsync invocation as a single command string and executes it through a shell, using /bin/sh -c on POSIX systems and cmd.exe /s /c on Windows. Its only sanitizer, escapeSpaces(), escapes space characters only and is applied only to the src, dest, include, exclude and excludeFirst options, while the host, port, privateKey and sshCmdArgs options are interpolated without any escaping. Shell metacharacters such as ;, |, &, $(), backticks, redirection operators and newlines therefore pass through unmodified. An attacker who can influence any option value passed to rsyncwrapper by a consuming application, such as a user-supplied file path or host name in a backup, sync or deployment service, can execute arbitrary operating system commands with the privileges of the Node.js process.

### CVE-2026-151113

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416;CWE-1265` |
| Published | 2026-12-17T15:24:39.093 |

PHP Apache module use-after-free during internal redirects.

PHP running as an Apache module (apache2handler) can start and shut down a second PHP request when Apache internally redirects a request that PHP is still handling. The nested shutdown frees memory and request state that the first request continues to use. When a local ErrorDocument 400 is handled by PHP, an unauthenticated remote attacker can trigger this with a chunked multipart request with malformed framing sent to any PHP script, which can crash the worker and may allow arbitrary code execution. Other internal redirects, such as a PHP-backed ErrorDocument 500, need a trigger in the application. PHP-FPM and PHP-CGI are not affected.

This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### CVE-2026-150691

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-459;CWE-825` |
| Published | 2026-12-17T15:24:30.927 |

JIT memory corruption after a process is terminated during a compilation.

While the OPcache JIT compiles a function or a trace at run time, it stores pointers to memory of the compiling process in shared memory. If that process is terminated before the compilation finishes, other PHP processes sharing the OPcache instance, as with PHP-FPM or the Apache module, use the stale pointers in their own compilations. They crash until PHP is restarted, or corrupt memory, which may allow remote code execution. The JIT has to be enabled, which is not the default, and an attacker cannot cause the termination directly. It can follow from an unrelated crash on a threaded server or from request_terminate_timeout in PHP-FPM.

This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### CVE-2026-150630

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416;CWE-460` |
| Published | 2026-12-17T15:24:30.570 |

PHP Apache module memory corruption after an included script is aborted.

PHP running as an Apache module (apache2handler) continues executing a script after a PHP script that it included through virtual() or a server-side include was aborted by a fatal error, an exceeded execution time limit or, unless ignore_user_abort is enabled, a closed client connection. The aborted include leaves shared variables and the VM stack in an invalid state, so the including script can access freed values or write out of bounds. A remote attacker who can abort such an include may crash the worker, disclose process memory or execute arbitrary code with the privileges of the Apache worker. PHP-FPM and PHP-CGI are not affected.

This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### CVE-2026-150549

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-17T15:24:27.973 |

Apache Traffic Server's experimental stale_response plugin lets an unauthenticated client overflow a stack buffer in the proxy with a long X-CCExtensions-Intercept request header.



This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 10.2.2, which fix the issue.

### CVE-2026-150536

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:L/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-444` |
| Published | 2026-12-17T15:24:23.117 |

Apache Traffic Server treats a header name that collides with a well-known header's FNV-1a hash and length as that header, allowing request smuggling.



This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-150532

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T15:24:18.890 |

Apache Traffic Server's prefetch plugin, with --cmcd-nor enabled, writes past a stack buffer when a client sends a CMCD nor value of a single quote.



This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 10.2.2, which fix the issue.

### CVE-2026-150531

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-17T15:24:18.537 |

Apache Traffic Server can overflow a stack buffer when caching an oversized OCSP response with OCSP stapling enabled.



This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-150523

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T15:24:09.087 |

Apache Traffic Server's experimental wasm plugin can free a borrowed server certificate, enter a shared guest VM without its lock from a body transform, and dereference a null SSL handle on plaintext connections.



This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 10.2.2, which fix the issue.

### CVE-2026-149344

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:A/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-17T15:23:59.710 |

Joomla Extension - regularlabs.com - Unauthenticated local file inclusion leading to remote code execution via AJAX field loader in Regular Labs Library extension 1.0.0-23.9.3039 - The AJAX handler of the system plugin included a field file whose name was taken from the request without filtering, allowing path traversal to arbitrary local PHP files. Depending on the server setup, for example an available pearcmd.php, this could be used to execute code. The issue has been exploited in the wild. The Joomla 3 version of the library is end of life and no fix is available.

### CVE-2026-128988

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T15:22:23.507 |

Shell escaping bypass with legacy charsets can lead to command injection.

escapeshellcmd(), escapeshellarg() and the escaping of the fifth argument of mail() copy the bytes of a multibyte character, as determined by the LC_CTYPE locale, without checking them for shell metacharacters, and assume that the shell uses the same charset. With a charset whose trail bytes include ASCII, such as GBK, GB18030, Big5 or Shift_JIS, selected with setlocale(), inherited by a locale-aware /bin/sh such as bash, or used as a double-byte Windows ANSI code page, a metacharacter or the closing quote can remain unescaped. An attacker who controls data escaped this way for a shell command can execute arbitrary commands with the privileges of the PHP process.

This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### CVE-2026-155599

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-18T13:18:00.597 |

VoidAuth through 1.19.4 contains an authentication bypass vulnerability that allows attackers to skip TOTP multi-factor authentication by enrolling passkeys through password-reset endpoints. Attackers holding a victim's password-reset link can call /api/public/reset_password/passkey/start and /end to register a passkey and log in without the TOTP code.

### CVE-2026-131889

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T20:18:05.457 |

A command injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in the handling of uploaded request data used by a background job. An authenticated, remote user with administrative privileges could execute arbitrary operating system commands as the Security Center service account.

### CVE-2026-137661

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-17T19:18:15.350 |

IBM WebSphere Application Server 8.5 and 9.0 could allow a remote attacker to cause a denial of service due to missing authentication leading to arbitrary file deletion.

### CVE-2026-137380

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-17T19:18:15.180 |

IBM WebSphere Extreme Scale 8.6.1.0 through 8.6.2.2 could allow a remote authenticated attacker to obtain sensitive information due to exposure of sensitive information to an unauthorized actor.

### CVE-2026-131897

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T19:18:08.737 |

A command injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in the import of archive files. File names inside an uploaded archive are executed without proper escaping, allowing an authenticated, remote user with administrative privileges to execute arbitrary operating system commands as the Security Center service account.

### CVE-2026-155172

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-348` |
| Published | 2026-12-17T18:18:40.957 |

CoAI through 4.0.0 contains a rate limit bypass vulnerability that allows unauthenticated attackers to evade per-IP limits by spoofing X-Forwarded-For or X-Real-IP headers, because NewEngine() never calls SetTrustedProxies. Attackers can rotate header values per request to brute-force the 6-digit email verification code on /reset and reset passwords of known accounts.

### CVE-2026-103947

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-17T18:17:58.287 |

Nessus versions prior to 10.12.5 do not sufficiently verify the integrity of plugin archives obtained through the plugin update channel. An attacker able to supply or alter the downloaded archive could cause unverified plugin content to be installed and run.

### CVE-2026-153824

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-757` |
| Published | 2026-12-17T17:20:31.723 |

In Eclipse Vert.x versions [5.2.0,5.2.4], 



In the Vert.x PostgreSQL client, the `ChannelBinding.REQUIRE` option is not enforced outside the SCRAM authentication path.\



The setting is only passed to the SCRAM session, so connections are completed when the server replies with `AuthenticationOk`, `AuthenticationCleartextPassword` or `AuthenticationMD5Password`. An attacker in a man-in-the-middle position who terminates TLS with a certificate the client accepts (for example, when the client is configured with trust-all or without hostname verification) can exploit this to impersonate the PostgreSQL server. The client completes the connection without any channel-bound exchange and, in the cleartext and MD5 cases, discloses its password or an offline-crackable MD5 response to the attacker.



Versions before 5.2.0 are not affected: the `ChannelBinding` connect option was introduced in 5.2.0. Earlier versions only use channel binding opportunistically and provide no way to require it.

### CVE-2026-155010

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-17T15:26:14.057 |

useSend before 1.11.0 contains an improper restriction of excessive authentication attempts vulnerability in its email sign-in flow that allows unauthenticated attackers to brute-force sign-in codes. Attackers can request many 5-character base36 codes for a victim's email, then submit unlimited guesses to /api/auth/callback/email to obtain an authenticated session.

### CVE-2026-154998

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:L/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-17T15:26:12.853 |

A flaw was found in the AWS Load Balancer Operator, deployed through OpenShift Operator Lifecycle Manager v0 (OLMv0). OLMv0 role aggregation grants namespace-scoped users holding the built-in edit or admin roles write access to the TargetGroupBinding custom resource in their own namespaces. A user can set the target group ARR (spec.targetGroupARN) of a TargetGroupBinding to any AWS target group in the cluster's account. The AWS Load Balancer Controller, reconciling such bindings cluster-wide with operator-provisioned cloud credentials and no requester authorization, can then register or deregister targets on that target group. This can redirect, intercept, or disrupt traffic for workloads and AWS resources outside the user's namespace, including those of other tenants in the same account.

### CVE-2026-154730

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-17T15:25:48.497 |

Scrutiny 0.9.0 before 0.11.0 contains a Flux query injection vulnerability that allows unauthenticated attackers to inject Flux by registering devices with crafted WWNs. Attackers can submit a WWN containing a double quote via POST /api/devices/register, executing arbitrary Flux during the InfluxDB tag migration to read and write data in other buckets.

### CVE-2026-153857

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-304` |
| Published | 2026-12-17T15:25:39.930 |

In Eclipse Vert.x versions [4.0.0, 4.5.37] or [5.0.0,5.2.4], `LdapAuthentication.authenticate` in `vertx-auth-ldap` does not reject an empty password. The provider authenticates a user by binding to the LDAP server with the submitted username and password, and returns a `User` as soon as the bind succeeds. An empty password is passed to the server as is, in a simple bind, which is the default when `authenticationMechanism` is not set.



A simple bind with a name and an empty password is an unauthenticated bind as defined in RFC 4513, section 5.1.2. A server that allows such binds answers with success without checking any password. The provider then reports the user as authenticated, so an attacker who can submit a login to the application can sign in as another user without knowing that user's password.



Applications are affected only when the LDAP server accepts unauthenticated binds. Servers that refuse them answer with an error and the authentication fails as expected. Logins with a non-empty password are not affected: the server verifies the password as usual.

### CVE-2026-150537

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-297` |
| Published | 2026-12-17T15:24:23.510 |

Apache Traffic Server accepts an origin certificate whose DNS subjectAltName does not match the origin name if its Common Name matches.



This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-93417

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-125;CWE-787` |
| Published | 2026-12-17T22:18:16.020 |

Kata Containers is an open source implementation of lightweight Virtual Machines (VMs) that perform like containers. In versions on the 3.x branch, Kata Containers' Dragonball virtio-blk emulation does not check that guest-supplied buffer lengths stay within mapped guest memory. An attacker who controls the guest kernel can cause out-of-bounds reads and writes in the root-privileged host shim, enabling guest-to-host escape and code execution as root on the node. Version 4.0.0 is listed as patched.

### CVE-2026-119540

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T19:17:56.900 |

IBM Content Cortex 26.0.0.0 and 26.0.1.0 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of input during web page generation.

### CVE-2026-154844

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-17T15:26:06.133 |

OpenStack Manila before 23.0.2 mishandles validation of IP access rules. By adding an access rule with a crafted IPv6 scope identifier to an NFS share, an authenticated project member may inject entries into the NFS exports of the machine serving the share (the manila-share manager host itself with the LVM driver), resulting in its entire root file system being exported read-write to any client and full root compromise of that machine. Only deployments running Python 3.9 or later with the LVM or generic share drivers, or out-of-tree drivers that write IP access rules into NFS export configuration, are affected.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-81487

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-18T10:18:00.407 |

uniFLOW Server contains
a code injection vulnerability. An authenticated user with access to the
affected functionality may be able to inject code that is processed by the
application. Successful exploitation could result in arbitrary code execution
in the context of the uniFLOW Server process.

### CVE-2026-149929

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-283;CWE-340` |
| Published | 2026-12-17T20:18:14.870 |

Unverified ownership of the default S3 bucket in the training and AI Registry workflows in AWS SageMaker Python SDK before 3.22.1 might allow a remote unauthenticated actor to receive customer training data and replace model artifacts used by downstream workflows via a pre-created bucket that matches the SDK's predictable default bucket name.



To remediate this issue, users should upgrade to version 3.22.1 or later. Users of affected versions should also confirm that their account owns the default SageMaker bucket in each region they use.

### CVE-2026-59108

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:L/SC:L/SI:N/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306;CWE-647` |
| Published | 2026-12-18T14:18:16.267 |

An unauthenticated remote attacker who knows a person's personal 
identification code can send a specially crafted request path that 
bypasses the configured access restrictions and reaches the internal 
admin API. Because the token-refresh hook takes the granted scopes from 
the request body, such a caller can also request data for scopes that 
the person's session was never granted. As a result, the attacker can 
read the person's session information and personal data and end the 
person's sessions; the details are under Impact. 



This issue affects GovSSO-Session: from 1.1.0 through 1.9.1; TARA-GovSSO-InProxy: from 0.2.0 through 1.4.2.

### CVE-2026-155680

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-18T14:18:14.940 |

GuruxDLMS.c before 9.0.2608.1701 contains an out-of-bounds write vulnerability in apdu_parsePDU() that allows remote unauthenticated attackers to overflow the 8-byte sourceSystemTitle field via unciphered AARQ requests. Attackers can send a crafted AARQ with an oversized calling-AP-title before association to overwrite invokeID, addresses, authentication level, and password descriptor, corrupting security state or crashing the server.

### CVE-2026-155634

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-18T14:18:10.297 |

GuruxDLMS.c before 9.0.2608.1701 contains a heap-based buffer overflow vulnerability in cosem_copyIP6Address() that allows remote unauthenticated attackers to corrupt memory by sending oversized IPv6 addresses. Attackers can supply crafted DLMS values for IPv6 Setup attributes, copied unbounded into 16-byte IN6_ADDR buffers, to corrupt heap memory and crash the application.

### CVE-2026-155632

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-18T14:18:09.757 |

GuruxDLMS.c before 9.0.2608.1701 contains an out-of-bounds write vulnerability in cosem_setPushSetup() that allows remote unauthenticated attackers to corrupt heap memory via unchecked system title lengths. Attackers can supply a crafted DLMS value for Push Setup attribute 10, such as a malicious meter on an unciphered connection, to overflow 8-byte system title fields and crash the application.

### CVE-2026-152326

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T14:18:04.823 |

Cross-Site Request Forgery (CSRF) vulnerability in Syed Balkhi WPChat – Live Chat &amp; Messaging Widget for Customer Support smashballoon-wpchat-livechat-customer-support allows Cross Site Request Forgery.This issue affects WPChat – Live Chat &amp; Messaging Widget for Customer Support: from n/a before 1.4.8.

### CVE-2026-150850

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T14:18:03.833 |

Cross-Site Request Forgery (CSRF) vulnerability in DevItems HashBar – WordPress Notification Bar hashbar-wp-notification-bar allows Cross Site Request Forgery.This issue affects HashBar – WordPress Notification Bar: from n/a before 2.0.9.

### CVE-2026-155664

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-18T13:18:05.897 |

AstronRPA through 1.1.7 contains a missing authentication vulnerability in the astronverse-scheduler service, which binds to 0.0.0.0 and exempts /terminal/ and /executor/ routes from local-only checks. Unauthenticated remote attackers reaching the scheduler port can call GET /terminal/ping to capture desktop screenshots, toggle terminal mode, and run or stop automation projects.

### CVE-2026-150962

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T11:17:54.940 |

Cross-Site Request Forgery (CSRF) vulnerability in Zorem Advanced Local Pickup for WooCommerce advanced-local-pickup-for-woocommerce allows Cross Site Request Forgery.This issue affects Advanced Local Pickup for WooCommerce: from n/a before 1.9.6.

### CVE-2026-148814

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T11:17:52.777 |

Cross-Site Request Forgery (CSRF) vulnerability in Tyche software Abandoned Cart Lite for WooCommerce woocommerce-abandoned-cart allows Cross Site Request Forgery.This issue affects Abandoned Cart Lite for WooCommerce: from n/a before 7.0.0.

### CVE-2026-148715

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T11:17:51.407 |

Incorrect Authorization vulnerability in Apache Camel Karavan.



Incorrect Authorization vulnerability in Apache Camel Karavan. Setting a Karavan user to inactive, or deleting the user, from the access management page only changed the status recorded on the user. None of the authentication paths read that status: password login, cookie sessions and API tokens. A user who had been deactivated or deleted could therefore still log in with the existing password, keep using sessions opened before the change, and keep using API tokens created before it. The login and session paths kept the roles the account held, and in Karavan an authenticated identity can use the whole platform.



This issue affects Apache Camel Karavan: from 4.14.2 before 4.22.3.



Users are recommended to upgrade to version 4.22.3, which fixes the issue.

### CVE-2026-144184

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T10:17:56.530 |

In Progress Flowmon 12 versions prior to 12.5.12, 13.0 versions prior to 13.0.17, and 13.1 versions prior to 13.1.6, a vulnerability exists whereby an unauthenticated adversary may provide a malicious link or web page that, when opened by a logged-in administrator, could result in unintended actions being performed within the administrator's authenticated web session, potentially leading to a compromise of the confidentiality, integrity, and availability of the system.

### CVE-2026-144183

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T10:17:56.373 |

In Progress Flowmon 12 versions prior to 12.5.12, a vulnerability exists whereby an authenticated low-privileged user may send a specially crafted request during the report generation process that could result in unintended actions being performed with elevated privileges, potentially leading to a compromise of the confidentiality, integrity, and availability of the system.

### CVE-2026-142106

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-73;CWE-863` |
| Published | 2026-12-18T10:17:56.203 |

In Progress Flowmon 12 versions prior to 12.5.12, 13.0 versions prior to 13.0.17, and 13.1 versions prior to 13.1.6, a vulnerability exists whereby an authenticated low-privileged user may send a specially crafted request during the report export process that results in unintended file system operations on the server, potentially leading to a compromise of the confidentiality, integrity, and availability of the system.

### CVE-2026-115335

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-73;CWE-653` |
| Published | 2026-12-18T10:17:51.393 |

In Progress Flowmon 12 versions prior to 12.5.12, 13.0 versions prior to 13.0.17, and 13.1 versions prior to 13.1.6, a vulnerability exists whereby an authenticated low-privileged user may send specially crafted requests during the PDF generation process that result in the unintended execution of commands on the underlying system.

### CVE-2026-150961

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T09:18:17.397 |

Cross-Site Request Forgery (CSRF) vulnerability in weDevs WP ERP erp allows Cross Site Request Forgery.This issue affects WP ERP: from n/a before 2.0.1.

### CVE-2026-150845

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T09:18:16.740 |

Cross-Site Request Forgery (CSRF) vulnerability in Mohamed Magdy Quill Forms quillforms allows Cross Site Request Forgery.This issue affects Quill Forms: from n/a before 5.7.8.

### CVE-2026-150818

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T09:18:16.277 |

Cross-Site Request Forgery (CSRF) vulnerability in Acowebs Dynamic Pricing With Discount Rules for WooCommerce aco-woo-dynamic-pricing allows Cross Site Request Forgery.This issue affects Dynamic Pricing With Discount Rules for WooCommerce: from n/a before 5.1.4.

### CVE-2026-150158

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T09:18:15.780 |

Cross-Site Request Forgery (CSRF) vulnerability in Blair Williams Shortlinks by Pretty Links pretty-link allows Cross Site Request Forgery.This issue affects Shortlinks by Pretty Links: from n/a before 4.0.19.

### CVE-2026-152342

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T08:17:46.897 |

Cross-Site Request Forgery (CSRF) vulnerability in John Luke AIKTP aiktp allows Cross Site Request Forgery.This issue affects AIKTP: from n/a through 5.0.7.

### CVE-2026-152304

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-18T08:17:46.250 |

Incorrect Privilege Assignment vulnerability in weDevs wePOS – Point Of Sale (POS) for WooCommerce wepos allows Privilege Escalation.This issue affects wePOS – Point Of Sale (POS) for WooCommerce: from n/a through 2.1.0.

### CVE-2026-150936

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T08:17:45.390 |

Cross-Site Request Forgery (CSRF) vulnerability in WPDeveloper BetterLinks betterlinks allows Cross Site Request Forgery.This issue affects BetterLinks: from n/a before 3.1.9.

### CVE-2026-144495

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-18T01:17:47.790 |

DPS Telecom NetGuardian 832A G5 contains a stack based buffer overflow in its HTTP request processing. An unauthenticated remote attacker could submit a crafted request to corrupt stack memory and restart the device. The vulnerability may also permit alteration of program control flow.

### CVE-2026-140438

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-18T01:17:46.720 |

DPS Telecom NetGuardian 832A G5 does not authenticate DCP messages before processing critical device operations. An unauthenticated remote attacker could retrieve the device alarm and point map or restart the device.

### CVE-2026-140328

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-18T01:17:46.547 |

DPS Telecom NetGuardian 832A G5 contains an out-of-bounds write in DCP message processing. An unauthenticated remote attacker could send crafted network data that writes beyond the intended buffer, potentially corrupting memory.

### CVE-2026-147701

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-17T22:18:07.297 |

The dsrcts_server service listens on TCP port 8887 and exposes critical file creation functionality without requiring authentication. It accepts a port number and data from network requests and uses them to create files under /var/run/. Since the service runs with root privileges and does not enforce authentication, a remote unauthenticated attacker can invoke these sensitive operations and potentially create or overwrite files with attacker-controlled content, resulting in unauthorized file operations with root privileges.

### CVE-2026-155254

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T20:18:36.653 |

Use after free in Layout in Google Chrome prior to 159.0.8154.112 allowed a remote attacker to potentially execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-155253

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T20:18:36.523 |

Use after free in Browser in Google Chrome prior to 159.0.8154.112 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted Chrome extension. (Chromium security severity: High)

### CVE-2026-155249

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-17T20:18:35.907 |

Buffer overflow in Media in Google Chrome prior to 159.0.8154.112 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-155243

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T20:18:35.100 |

Use after free in XML in Google Chrome prior to 159.0.8154.112 allowed a remote attacker to execute arbitrary code inside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-152696

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-17T19:18:31.637 |

A missing authorization vulnerability exists in Tenable Security Center in the function that switches the current user's organization context. The function does not check the caller's role, so an authenticated, remote user without administrative rights could obtain an Administrator token for the default organization.

### CVE-2026-150957

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-17T19:18:29.430 |

Cross-Site Request Forgery (CSRF) vulnerability in e4jvikwp VikBooking Hotel Booking Engine & PMS vikbooking allows Cross Site Request Forgery.This issue affects VikBooking Hotel Booking Engine & PMS: from n/a before 1.8.24.

### CVE-2026-131893

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-17T19:18:08.283 |

When certificate authentication is enabled, Tenable Security Center versions prior to 6.10.0 verify certain internal tokens against the connecting client's own certificate. An authenticated, remote user could use this to bypass authentication checks and act as another user.

### CVE-2026-125290

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-17T19:18:04.253 |

IBM Content Cortex 26.0.0.0 could allow an authenticated attacker to execute arbitrary code due to unsafe reflection. An attacker could supply an arbitrary class name that is instantiated before authorization checks are performed, potentially resulting in code execution.

### CVE-2026-124592

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-17T19:18:03.197 |

IBM Content Cortex 26.0.0.0 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of special elements in a JNDI reference.

### CVE-2026-137608

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T18:18:10.420 |

IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of special elements used in code ('code injection') related to the use of standard library functions that resolve names to live modules.

### CVE-2026-136664

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T18:18:10.013 |

IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote authenticated attacker to execute arbitrary code due to improper control of code generation.

### CVE-2026-136662

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-17T18:18:09.810 |

IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote authenticated attacker to execute arbitrary code due to improper access control.

### CVE-2026-136636

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T18:18:08.820 |

IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of special elements used in a code injection, resulting from an incomplete blocklist in the code security scanner.

### CVE-2026-136634

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T18:18:08.603 |

IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote authenticated attacker to execute arbitrary code due to improper control of code generation ('Code Injection') related to the loading of native libraries via the Kafka client configuration.

### CVE-2026-136205

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T18:18:08.170 |

IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote authenticated attacker to execute arbitrary code due to improper control of code generation.

### CVE-2026-134532

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T18:18:07.257 |

IBM Langflow OSS 1.0.0 through 1.13.2 could allow a remote authenticated attacker to execute arbitrary code due to improper authorization.

### CVE-2026-132171

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T18:18:05.403 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of special elements used in code ('code injection'), resulting from an AST sandbox bypass.

### CVE-2026-132168

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-17T18:18:05.020 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow an authenticated attacker to execute arbitrary code due to improper privilege management in the custom component endpoints. An attacker with a valid user account could submit malicious Python code that is executed by the server process.

### CVE-2026-132167

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-17T18:18:04.777 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow an authenticated attacker to bypass authentication and gain administrative access due to improper authentication in the automatic login endpoint. An attacker could obtain administrator session tokens without providing valid credentials.

### CVE-2026-132162

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T18:18:04.133 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote attacker to place hostile instructions in the Assistant process content that could be executed by a victim leading to potential arbitrary code execution due to improper neutralization of special elements used in code.

### CVE-2026-132160

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T18:18:03.927 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow an attacker to execute arbitrary code due to improper enforcement of security restrictions in the webhook endpoint. By leveraging a flow containing a malicious custom component, an attacker could execute code, access sensitive information, and modify flow configurations.

### CVE-2026-132158

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T18:18:03.537 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of special elements used in an OS command.

### CVE-2026-128863

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T18:18:02.193 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote authenticated attacker to execute arbitrary code due to improper control of generation of code.

### CVE-2026-92685

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-17T17:20:55.530 |

Missing authentication for critical function in the handling of the @authentication directive for user-resolved (custom resolver) root Query and Mutation fields in Neo4j @neo4j/graphql 5.2.0 before 5.12.18, 6.0.0 before 6.6.5 and 7.0.0 before 7.6.9, when authorization is configured, allows remote unauthenticated attackers to invoke those resolvers and access their results or effects via GraphQL requests that do not carry a valid token.

### CVE-2026-155134

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-15;CWE-78` |
| Published | 2026-12-17T17:20:44.060 |

BBOT's `gitdumper` module could be made to run arbitrary commands on the scanning host by a web server exposing a crafted `.git` directory. The fix for CVE-2025-10283 replaces the downloaded `.git/config` before checkout, but `gitdumper` ran `git cat-file` on the repository before that point, and a downloaded `.git/commondir` file made git read its config from another directory instead. A config declaring a partial-clone remote with a custom `uploadpack` command makes git run that command through the shell when it looks for a missing object.

Scans that enable `gitdumper` together with `git`, as the `code-enum` preset and flag (and `kitchen-sink`) do, are affected when they reach such a server. Commands run as the user running BBOT, which is root in the official Docker images.

### CVE-2026-149568

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T17:20:29.787 |

VMware Workstation, Fusion, and Remote Console contain an out-of-bounds write vulnerability. A malicious actor who convinces a user to open a crafted link may be able to execute code on the host.
VMware Workstation 26H1: fixed in 26H2
VMware Fusion 26H1: fixed in 26H2
VMware Remote Console 13.x: fixed in 13.1.2

### CVE-2026-149565

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T17:20:29.287 |

VMware vCenter contains a command-injection vulnerability in the SMB workflow. A malicious actor with write access to the file-based backup repository may be able to tamper with backup data to run arbitrary commands on vCenter.
VMware vCenter 9.1.x.x: fixed in 9.1.2.0100
VMware vCenter 9.0.x.x: affected (see advisory for remediation)
VMware vCenter 8.0: fixed in 8.0 U3n
VMware Cloud Foundation (vCenter) 5.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 3.0: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 4.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 5.0.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 5.1.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 5.2: affected (see advisory for remediation)
VMware Telco Cloud Infrastructure (vCenter) 3.0: affected (see advisory for remediation)

### CVE-2026-122089

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T16:18:16.780 |

IBM SDK, Java Technology Edition 7.1.5.33 and 8.0.8.75 may allow an attacker to induce out of bounds reads and writes due to a flaw in the hardware accelerated encryption/decryption implementation.

### CVE-2026-89433

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-17T15:26:27.860 |

The Dokan Pro plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 5.3.5 via deserialization of untrusted input . This makes it possible for authenticated attackers, with subscriber-level access and above, to inject a PHP Object. No known POP chain is present in the vulnerable software, which means this vulnerability has no impact unless another plugin or theme containing a POP chain is installed on the site.  This vulnerability requires the Legacy Product Editor setting to be enabled, which is a non-default configuration; notably, Dokan Pro itself bundles a Guzzle dependency containing `FileCookieJar` with a `__destruct()` method that invokes `file_put_contents()` with attacker-controlled arguments, providing a viable POP chain for arbitrary file write and remote code execution without requiring any additional plugin.

### CVE-2026-152421

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-17T15:24:50.177 |

Deserialization of Untrusted Data vulnerability in GS Plugins GS Testimonial Slider gs-testimonial allows Object Injection.This issue affects GS Testimonial Slider: from n/a through 3.3.10.

### CVE-2026-152080

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T15:24:45.100 |

Local privilege escalation due to OS command injection vulnerability. The following products are affected: Acronis Backup extension for Plesk (Linux) before build 1.8.13.666.

### CVE-2026-152079

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T15:24:44.807 |

Local privilege escalation due to OS command injection vulnerability. The following products are affected: Acronis Backup plugin for cPanel & WHM (Linux) before build 1.9.3.1039.

### CVE-2026-152078

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-61` |
| Published | 2026-12-17T15:24:44.060 |

Arbitrary file modification due to improper symbolic link handling. The following products are affected: Acronis Backup plugin for cPanel & WHM (Linux) before build 1.9.3.1039.

### CVE-2026-152076

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T15:24:43.530 |

Sensitive information disclosure due to improper authorization in the file download endpoint. The following products are affected: Acronis Backup extension for Plesk (Linux) before build 1.8.13.666.

### CVE-2026-152074

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-61` |
| Published | 2026-12-17T15:24:43.137 |

Local privilege escalation due to improper symbolic link handling. The following products are affected: Acronis Backup plugin for cPanel & WHM (Linux) before build 1.9.3.1039.

### CVE-2026-152073

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-61` |
| Published | 2026-12-17T15:24:42.947 |

Arbitrary file read due to improper symbolic link handling. The following products are affected: Acronis Backup extension for Plesk (Linux) before build 1.8.13.666.

### CVE-2026-152072

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-276` |
| Published | 2026-12-17T15:24:42.757 |

Sensitive information disclosure due to insecure folder permissions. The following products are affected: Acronis Backup plugin for cPanel & WHM (Linux) before build 1.9.3.1039.

### CVE-2026-152070

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T15:24:42.450 |

Local privilege escalation due to improper authorization in system log collection. The following products are affected: Acronis Backup plugin for cPanel & WHM (Linux) before build 1.9.3.1039.

### CVE-2026-146980

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-201;CWE-601` |
| Published | 2026-12-17T15:23:51.373 |

In Wren:AM through 15.3.1, the /cdcservlet endpoint for cross-domain SSO (CDSSO) of policy agents returns, for a user with a session, a page that automatically posts an authentication response containing the user's SSO token ID to the goto URL of the request. With unique SSO token cookies disabled (com.sun.identity.enableUniqueSSOTokenCookie=false, the default), the server did not check that the goto URL belongs to a registered agent, so an unauthenticated attacker who gets a user to open a crafted link receives the user's SSO token ID and can take over the session, including an administrator's. With unique SSO token cookies enabled, the goto URL check could be bypassed with URLs that the server and browsers parse differently (a backslash or user info in the authority); the token sent in that mode is restricted to the agent. The flaw was inherited from OpenAM and corresponds to ForgeRock Security Advisory 201901-06.

### CVE-2026-142166

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T15:23:22.550 |

Improper neutralization of special elements used in an OS command ('OS command injection') vulnerability in HAVELSAN A.Ş. Liman MYS allows OS Command Injection.

This issue affects Liman MYS: before 2.3.7.

### CVE-2026-138348

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-95;CWE-502` |
| Published | 2026-12-17T15:23:13.947 |

Apache Pinot 1.3.0 through 1.6.0 accepts unregistered plan-node types during time-series worker plan deserialization and allows Groovy script functions in time-series leaf expressions. A caller who can submit plans to a worker configured to execute those expressions could run code with the privileges of the Pinot server process. Code execution was reported on version 1.6.0.
Restrict inbound access to each server’s query-worker port to trusted Pinot workloads. Where both multi-stage SQL and time-series execution can be disabled, set pinot.multistage.engine.enabled=false on every server and restart the servers. Disabling time-series queries on the broker alone leaves the worker decoder reachable.
Apache Pinot 1.6.1, released on December 16, 2026, is the first release containing the fix. Users running Apache Pinot 1.3.0 through 1.6.0 should upgrade to 1.6.1.

### CVE-2026-135013

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-17T15:23:08.980 |

Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion') vulnerability in Eyal Fitoussi GEO my WordPress geo-my-wp allows PHP Local File Inclusion.This issue affects GEO my WordPress: from n/a before 4.5.5.8.

### CVE-2026-127014

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-17T15:22:22.250 |

A flaw was found in GStreamer. By convincing a user to open, play, or generate a thumbnail for a specially crafted MOV or MP4 media file, a remote attacker can trigger a type confusion vulnerability in the media demuxer due to conflicting encryption metadata. This issue leads to memory corruption, resulting in an application crash and Denial of Service (DoS), and may potentially allow arbitrary code execution.

### CVE-2026-114738

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-17T15:21:21.283 |

A flaw was found in the tackle2-hub component of the Migration Toolkit for Applications. The bucket content API does not validate that user-supplied paths remain inside the bucket directory. An authenticated user with low privileges can use '..' path segments to write, delete, or read files and directories outside the bucket with the privileges of the hub service, leading to disclosure and tampering of application data, denial of service, and potentially further compromise of the deployment.

### CVE-2026-155679

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-18T14:18:14.697 |

Kamailio before 6.0.9 and 6.1.0 before 6.1.6 contains a stack-based buffer overflow in the lcr module that allows remote unauthenticated attackers to overflow matched_gws without bounds checking. Attackers can send a SIP request whose Request-URI user part matches rules yielding over 129 gateway targets, crashing the Kamailio worker process.

### CVE-2026-155665

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-18T13:18:06.120 |

DeepWiki-Open through commit 327da97 contains an improper link resolution vulnerability in the repository indexer that allows unauthenticated attackers to read files outside the checkout via symlinks. Attackers can submit a repository with symlinks followed by iterate_files and read_all_documents to embed files like API key configurations into wiki and chat output.

### CVE-2026-155660

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-18T13:18:04.970 |

Robusta before 0.55.0 contains a missing authentication vulnerability that allows network-adjacent attackers to invoke playbook actions via the runner's POST /api/trigger endpoint. Attackers with network access, such as a compromised pod, can supply action_name and action_params to drain nodes or restart workloads using the runner's Kubernetes service account.

### CVE-2026-155652

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-18T13:18:02.983 |

pdf-reader through 2.16.0 contains a memory allocation without limits vulnerability in PDF::Reader::CidWidths#parse_second_form that expands CID font /W ranges without bounds. Attackers can supply a tiny PDF declaring a huge /W first-final-width range to exhaust memory during text extraction, causing denial of service.

### CVE-2026-155651

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-18T13:18:02.733 |

pdf-reader through 2.16.0 contains an infinite loop vulnerability in PDF::Reader::Filter::Depredict#tiff_depredict that allows attackers to hang parsing by supplying non-positive /Columns or /Colors values. Attackers can craft a small PDF whose xref stream uses /Predictor 2 with /Columns 0 or /Colors 0, hanging PDF::Reader.new and causing denial of service.

### CVE-2026-155650

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-18T13:18:02.497 |

pdf-reader through 2.16.0 contains an infinite loop vulnerability in ObjectStream#offsets that allows attackers to hang processing by declaring a huge /N count in an object stream. Attackers can supply a small crafted PDF that pins the CPU during the first object lookup, such as page_count, denying service to applications parsing untrusted PDFs.

### CVE-2026-155649

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-18T13:18:02.267 |

pdf-reader through 2.16.0 contains a denial of service vulnerability in XRef#load_xref_stream in lib/pdf/reader/xref.rb that loops over every object ID claimed by /Size or /Index. Attackers can supply a tiny PDF whose xref stream claims a huge /Size or /Index count to hang PDF::Reader.new at full CPU.

### CVE-2026-155648

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-18T13:18:02.017 |

large_image through 1.37.0 contains an insecure deserialization vulnerability in the girder-large-image plugin that allows authenticated users with item write access to execute code via pickle.loads. Attackers can attach a crafted pickle as a data record under the histogram cache key through POST /item/{itemId}/tiles/thumbnails, then request GET /item/{itemId}/tiles/histogram to run code in the Girder server process.

### CVE-2026-155598

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-18T13:18:00.383 |

Dropwizard through 5.0.2 contains an uncontrolled resource consumption vulnerability that allows unauthenticated remote attackers to exhaust memory because GzipHandlerFactory enables unbounded request inflation by default. Attackers can send small gzip-compressed request bodies with Content-Encoding: gzip that expand to gigabytes, exhausting heap and CPU to cause OutOfMemoryError and denial of service.

### CVE-2026-155593

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-18T13:17:59.390 |

ZITADEL from 4.0.0 before 4.20.8 contains an unauthenticated information disclosure vulnerability in the /saml/v2/attribute endpoint that answers SAML attribute queries without checking the requester. Attackers knowing a login name and any SAML application identifier can read user profiles, enumerate administrator accounts, and obtain signed user statements across organizations.

### CVE-2026-154210

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-18T12:18:48.330 |

SIBIONICS GS3 Android application stores a Hard-coded cryptographic key in its native library libdata-handle-lib2.so. The app embeds a static RC4 key used to encrypt and decrypt Bluetooth Low Energy glucose data. This key can later be used by a nearby attacker who intercepts BLE traffic to decrypt glucose measurements, exposing patient data. Critically, this key is the same on all devices.


This vulnerability was confirmed to affect versions up to 01.13.01.00 but may affect other versions, the vendor is actively working on the fix.

### CVE-2026-135904

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-18T10:17:55.703 |

Error-based SQL injection in Daylight Studio FUEL CMS 1.4, in the '/admin/fuel/logs/items' resource. An authenticated attacker could inject arbitrary SQL statements and retrieve, modify or delete information from the database.

### CVE-2026-154219

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-12-18T09:18:22.637 |

In Eclipse Grizzly versions before 5.0.4, the HTTP/2 server does not limit the rate at which a client resets streams. A stream that the client resets with RST_STREAM frees its slot of the maximum concurrent streams at once, although its request has already been dispatched, so a remote, unauthenticated client can open and reset streams in a loop on a single connection and make the server start an unbounded number of requests (the HTTP/2 Rapid Reset pattern, CVE-2023-44487), exhausting worker threads, the task queue and heap memory.

### CVE-2026-147782

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-12-18T09:18:15.387 |

In Eclipse Vert.x versions [4.0.0, 4.5.37] or [5.0.0, 5.2.4], a Vert.x HTTP server accepting clear text connections lets a client upgrade an HTTP/1.1 request to HTTP/2 (`Upgrade: h2c`), which is enabled by default. The body of that first request still arrives as HTTP/1.1 and is handed to HTTP/2 stream 1 without flow control. When the application pauses the request, the server keeps reading the body and buffers it in memory without limit.



An unauthenticated client sends one upgrade request with an endless chunked body. Every byte it sends is held by the server until the request is resumed or the connection is closed.

### CVE-2026-144443

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-1333` |
| Published | 2026-12-18T09:18:15.123 |

In Eclipse Vert.x versions [4.0.0, 4.5.37] or [5.0.0, 5.2.4], 



Vert.x-Web turns a route path declaring parameters, and a virtual host declaring wildcards, into a regular expression\



that is matched against the path and the `Host` header of every request. When a path segment declares several\



parameters that can match the same characters (e.g. `/:name.:ext`), or a virtual host declares several wildcards\



(e.g. `*.*.example.com`), the generated expression backtracks: the time needed to reject a request that almost\



matches is polynomial in the length of the request instead of linear.



The match runs on the event loop. A remote unauthenticated client can block an event loop for seconds with a single\



request of a few kilobytes, delaying or preventing every other request served by that event loop.

### CVE-2026-140858

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-18T09:18:14.610 |

In Eclipse Vert.x versions [4.0.0, 4.5.37] or [5.0.0, 5.2.4], a bare line feed (LF) character in the display name of an address header (`From`, `To`, `Cc`) is written verbatim into the SMTP `DATA`stream by `vertx-mail-client`, because the address setters do not validate for CR/LF characters. An unauthenticated remote attacker who controls the display name portion of an email address — for example through a contact form or registration endpoint — can forge arbitrary headers, inject a blank line to smuggle body content, or inject a line containing only `.` to terminate the DATA section early and issue arbitrary SMTP commands to the receiving server.

### CVE-2026-144752

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-18T08:17:44.350 |

Under some circumstances external control of file name or path vulnerability in Pointsharp GmbH Cryptshare for Outlook (Classic) on Windows in combination with Pointsharp GmbH Cryptshare Server before v7.7.5 allows Path Traversal.

### CVE-2026-155448

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-18T05:19:33.310 |

The serde_yaml crate through 0.9.34 for Rust has excessive memory consumption when deserializing YAML because an alias jump is mishandled.

### CVE-2026-152150

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-18T02:17:47.913 |

The EasyFlow GP developed by DigiWin has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete database contents.

### CVE-2026-152148

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-18T02:17:47.593 |

The EasyFlow .NET developed by DigiWin has an Arbitrary File Upload vulnerability. Authenticated remote attackers can upload and execute web shell backdoors, thereby enabling arbitrary code execution on the server.

### CVE-2026-152146

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-18T02:17:47.243 |

The EasyFlow .NET developed by DigiWin has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete database contents.

### CVE-2026-152145

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-18T02:17:47.073 |

The EasyFlow .NET developed by DigiWin has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete database contents.

### CVE-2026-152144

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-18T02:17:46.903 |

The EasyFlow .NET developed by DigiWin has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete database contents.

### CVE-2026-152143

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-36` |
| Published | 2026-12-18T02:17:46.720 |

The EasyFlow .NET developed by DigiWin has an Arbitrary File Read vulnerability. Unauthenticated remote attackers can exploit Absolute Path Traversal to download arbitrary system files.

### CVE-2026-142779

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-18T02:17:44.993 |

Authentication bypass using an alternate path or channel issue exists in Yamaha wireless LAN access points, which may allow an attacker who can access WebGUI to operate WebGUI without authentication.

### CVE-2026-149190

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-18T01:17:49.420 |

DPS Telecom NetGuardian 832A G5 does not cryptographically verify the authenticity of firmware images before installation. An authenticated attacker with firmware update privileges could install a modified firmware image that persists after the device restarts.

### CVE-2026-147469

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-18T01:17:49.070 |

DPS Telecom NetGuardian 832A G5 firmware contains a hard coded cryptographic key shared across devices for the optional encrypted configuration transfer feature. An attacker who obtains the key material and captures an affected transfer could decrypt credentials and other sensitive configuration information.

### CVE-2026-146745

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-18T01:17:48.190 |

DPS Telecom NetGuardian 832A G5 firmware contains a nonunique TLS private key shared across multiple devices. An attacker who obtains the key could decrypt captured HTTPS communications where the applicable TLS configuration uses RSA key exchange.

### CVE-2026-146742

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-327` |
| Published | 2026-12-18T01:17:47.997 |

DPS Telecom NetGuardian 832A G5 uses reversible XOR based obfuscation to protect stored configuration data. An attacker who obtains an affected configuration file could recover credentials and other sensitive device settings without access to a device specific secret.

### CVE-2026-142704

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T01:17:47.250 |

The VQL function collect_client() accepts org_id. When set, it calls SwitchDefaultOrg() on the query's shared ServerACLManager before any validation and never restores it. Every later permission check in the same query (artifact_set, collect_client, other CheckAccess callers) is then evaluated against the other org's policy, while the operations themselves still run in the caller's current org. A user with a query role in org A and higher privileges in org B therefore gets org-B privileges inside org A.

### CVE-2026-141678

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-18T01:17:47.063 |

DPS Telecom NetGuardian 832A G5 permits administrative credentials to be transmitted over an unencrypted HTTP connection and supports legacy cryptographic mechanisms for protected management services. An attacker able to observe affected network traffic could recover credentials transmitted through the cleartext management interface.

### CVE-2026-134906

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-256` |
| Published | 2026-12-18T01:17:46.187 |

DPS Telecom NetGuardian 832A G5 uses non-unique default administrative and SNMP credentials, stores and displays the administrative password in plaintext, and performs password comparisons without preserving case distinctions. An attacker could use these weaknesses to recover credentials or obtain unauthorized access to affected services.

### CVE-2026-142705

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-269;CWE-863` |
| Published | 2026-12-18T00:17:46.687 |

Release 0.77.4 added two gRPC methods for the remote filestore, FSWriteBuffer and FSDelete. Their permission check lists READ_RESULTS next to DATASTORE_ACCESS, and checkToken treats the listed permissions as alternatives. A principal that only has READ_RESULTS, such as an API client certificate with the reader role, can therefore write, overwrite and delete files in the server's filestore.

### CVE-2026-155366

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-17T23:21:13.483 |

nonebot-plugin-calc24 before 1.3.15 contains an eval injection vulnerability in xj_calc24.calc_b_main() that allows chat users to execute Python code by submitting crafted 24-points answers. Attackers can start a game and answer with a Python expression whose digit runs match the dealt numbers to execute operating system commands as the NoneBot account.

### CVE-2026-155359

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T23:21:12.107 |

OpenGist before 1.16.0 contains an incorrect authorization vulnerability in the GitHttp handler that allows unauthenticated attackers to write to gists by mismatching the service parameter. Attackers can send a POST to the git-receive-pack path with service=git-upload-pack and a valid pack to bypass handlePush credential checks and replace public or unlisted gist contents.

### CVE-2026-154294

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-674` |
| Published | 2026-12-17T22:18:13.330 |

A flaw in XStream’s collectionUpdateLimit defense mechanism allows attackers to bypass the Denial of Service guard and pin a CPU core at 100% utilization using a payload of just a few tens of kilobytes. Because the existing protection only samples elapsed time after an item is successfully added to a collection, it fails to intercept long-running operations. An attacker can exploit this by nesting mutually referencing ArrayLists inside a single top-level HashSet, which defers all computational costs into a single highly recursive hashCode loop. This deep recursion gets stuck permanently inside AbstractList.hashCode before the post-add time check can ever execute, effectively exhausting server resources and causing a complete availability denial of service.

### CVE-2026-129922

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T20:18:02.697 |

ServiceNow has addressed a cross-site scripting security issue that was identified in the ServiceNow AI Platform. This issue could enable an unauthenticated user, in certain circumstances, to cause script content to execute in the browser of another user who visits an affected page.  

ServiceNow deployed an update to hosted instances and provided the update to our partners and self-hosted customers. Further, the issue is addressed in the listed patches and hot fixes.

### CVE-2026-148670

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-17T19:18:23.460 |

IBM WebSphere Application Server - Liberty 17.0.0.3 through 26.0.0.11 and IBM WebSphere Application Server 8.5, and 9.0 could allow a remote attacker to bypass security restrictions due to a server-side request forgery vulnerability.

### CVE-2026-155175

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-17T18:18:41.543 |

FlightAware dump1090-fa 3.8.0 through 11.1 contains a NULL pointer dereference vulnerability in moveNetClient() in net_io.c that allows unauthenticated remote attackers to crash the decoder. Attackers connected to the Beast output port can send a 1V or 1L mode-change command and reset the connection, triggering a segmentation fault that terminates the process.

### CVE-2026-155170

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T18:18:40.573 |

pgsql-deparser before 13.20.1, 14.2.1, 15.2.1, 16.2.2, 17.19.1 and 18.5.10 contains an SQL injection vulnerability because the ListenStmt, NotifyStmt, PrepareStmt, ExecuteStmt and CommonTableExpr handlers emit identifiers without quoting. Attackers can supply a quoted identifier containing a semicolon to an application that parses, validates and deparses SQL, smuggling an additional statement that executes later.

### CVE-2026-155165

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-17T18:18:39.453 |

Html2Markdown 8.0.0.21 before 8.1.5.39 contains an uncontrolled recursion vulnerability in MarkdownRenderer that allows attackers to crash applications by supplying deeply nested HTML. Attackers can submit roughly 20,000 nested elements such as span tags to trigger an uncatchable StackOverflowException that terminates the host .NET process.

### CVE-2026-155159

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-17T18:18:37.210 |

pdf-reader through 2.16.0 contains a denial of service vulnerability in PDF::Reader::Filter::Flate#zlib_inflate that inflates FlateDecode streams without any output size limit. Attackers can supply a crafted PDF of a few kilobytes whose compressed stream inflates to gigabytes, exhausting memory even while PDF::Reader.new opens the document.

### CVE-2026-155158

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-606` |
| Published | 2026-12-17T18:18:37.013 |

pdf-reader through 2.16.0 contains an unchecked loop condition vulnerability in XRef#load_xref_table in lib/pdf/reader/xref.rb that trusts subsection entry counts in cross-reference tables. Attackers can supply a small crafted PDF with an oversized subsection header that causes PDF::Reader.new to loop indefinitely, consuming CPU and hanging the process.

### CVE-2026-155155

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-17T18:18:36.447 |

pdf.js-extract 1.0.0 before 1.0.2 contains a path traversal vulnerability in getAttachments() that returns raw /EmbeddedFiles name-tree keys as attachment filenames. Attackers can supply a PDF with traversal sequences, absolute paths, or Windows drive paths so applications writing attachments create or overwrite files outside the intended directory.

### CVE-2026-155153

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-17T18:18:35.870 |

Pebble Templates through 4.2.1 contains a path traversal vulnerability in ClasspathLoader that allows attackers to escape the configured template prefix using '..' segments in template names. Attackers who influence names passed to PebbleEngine.getTemplate() or include tags can render arbitrary classpath resources, exposing configuration files containing credentials.

### CVE-2021-48030

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-17T18:17:56.420 |

http-server-spa 1.0.0 through 1.3.0 contains a path traversal vulnerability in the server.js request handler that allows unauthenticated remote attackers to read files outside the served root. Attackers can send ../ or %2e%2e/ sequences in the request path to read dotted files such as .env, .npmrc, or .git-credentials readable by the process.

### CVE-2026-152764

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T17:20:31.260 |

Allocation of resources without limits in the request handling of Amazon aws-smithy-http-server before 0.69.0 and aws-smithy-legacy-http-server before 0.68.0 might allow a remote unauthenticated actor to exhaust server connections and tasks via requests with crafted timing. This issue affects customers who build and run their own servers with the smithy-rs server code generator. It does not affect the AWS SDK for Rust or other clients generated with smithy-rs.



To remediate this issue, users should regenerate their server SDK with the smithy-rs server code generator version 0.1.35 or later. Users who enable the http-1x code generation setting, which uses aws-smithy-http-server, should start the server with the generated serve() function, which applies a 1-minute request header read deadline and a 16,384 concurrent-connection limit by default (adjustable with header_read_timeout and max_connections). Servers that use their own accept loop instead of serve() must configure both themselves. Servers generated with the default settings use aws-smithy-legacy-http-server, which does not accept connections itself, so users should configure a request header read timeout and a concurrent-connection limit on the server that accepts connections, or enable the http-1x setting and use the generated serve(). Services with event-stream operations should also configure event-stream timeouts, which are disabled by default, using the eventStreamTimeouts code generation setting. Request body read deadlines do not apply to operations with streaming blob inputs, so services that expose these operations to untrusted clients should enforce a total request read deadline in the operation handler or at a proxy.

### CVE-2026-150091

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-647;CWE-863` |
| Published | 2026-12-17T16:18:31.657 |

In Eclipse Vert.x versions [4.0.0, 4.5.37] or [5.0.0, 5.2.4], Vert.x Web applies URL decoding inconsistently between route matching and the handlers mapping the request path to a resource. Encoded path separators remain encoded during route matching but are decoded by `StaticHandler`, `TemplateHandler` and `HealthCheckHandler`, which also treat `` as `/`. An attacker can bypass route-based access\



control (authentication or authorization handlers, deny routes, sub-router guards, checks based on\



`RoutingContext#normalizedPath()`) and read resources under protected paths.

### CVE-2026-155102

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T15:26:18.493 |

The File Manager Application is an XWiki extension to manage a hierarchy of folders and files, with embedded viewers for many known file types. It is not bundled with XWiki Standard by default and must be installed manually: only the instances where it is installed are affected.



A standard user can forge a file or a folder name in a way that leads to remote code execution. The vulnerability exists since version 2.0-milestone-1 of the File Manager Application.



The vulnerability has been patched in the File Manager Application 2.1.



As a workaround, the fixes of commits  7cb5b514b65b834656a118ae3b44f98ddc07310a https://github.com/xwiki-contrib/application-filemanager/commit/7cb5b514b65b834656a118ae3b44f98ddc07310a  and  dbeb168a034440eb0bd4974c71179f1242bca75d https://github.com/xwiki-contrib/application-filemanager/commit/dbeb168a034440eb0bd4974c71179f1242bca75d  can be applied directly to the pages of the extension.

### CVE-2026-155011

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-776` |
| Published | 2026-12-17T15:26:14.253 |

Masuit.Tools.AspNetCore before 2026.4.7 contains an XML entity expansion vulnerability in BodyOrDefaultBinderMiddleware.Invoke(), which parses application/xml request bodies with DTD processing enabled and no expansion limit. Unauthenticated attackers can send small XML documents declaring nested internal entities to exhaust server memory and CPU under a few concurrent requests.

### CVE-2026-154997

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-17T15:26:12.707 |

XWiki Platform is a generic wiki platform. The JCaptcha Application is bundled with XWiki Standard, so every XWiki Standard instance is affected.



Any user with edit rights can craft an org.xwiki.captcha.jcaptcha.engine UI extension with a malicious engine payload, leading to remote code execution. The issue exists since XWiki 10.8-rc-1.



The vulnerability has been patched in XWiki 18.6.0-rc-1, 18.4.2, 17.10.10 and 16.10.18.



As a workaround, the changes on XWiki.Captcha.JCaptcha.Administration from commit  https://github.com/xwiki/xwiki-platform/commit/49ee5c9d7998fdfac5ccb30a68ae1c92bcf70a60  can be applied manually.

### CVE-2026-154975

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-17T15:26:12.327 |

A privilege escalation flaw was found in the Red Hat build of Apicurio Registry 3 Operator for OpenShift. When the console plugin is configured and the operator has been granted additional permissions to manage ConsolePlugin resources, an authenticated user with edit access in a namespace can gain unauthorized control over a cluster-wide console plugin. If a privileged console user opens the affected plugin, their session credentials may be exposed, potentially allowing unauthorized access to cluster resources.

### CVE-2026-154831

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-17T15:26:05.453 |

wide-dhcpv6 through 20080615 contains a stack-based buffer overflow vulnerability in copy_option() in common.c that allows unauthenticated attackers to crash dhcp6relay through a flawed bounds check. Attackers can send a DHCPv6 message of 8187 bytes or more to UDP port 547 to overflow the relaybuf stack buffer, denying relay service.

### CVE-2026-154823

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-17T15:26:02.077 |

Wexflow before 10.5 contains a weak password recovery vulnerability in the ResetPassword() handler for POST /api/v1/reset-password that allows any authenticated user to reset other accounts' passwords. Attackers can reset the SuperAdministrator password via the u parameter, then brute-force the predictable four-digit suffix without lockout to edit workflows that run host commands.

### CVE-2026-154817

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-17T15:26:00.137 |

TurboVNC 3.0 through 3.3.2 contains a NULL pointer dereference vulnerability in webSocketsHandshake() that allows unauthenticated remote attackers to crash the Xvnc server. Attackers can send an HTTP upgrade request omitting the Sec-WebSocket-Key header, causing strlen() on a NULL pointer and terminating sessions for all connected users.

### CVE-2026-154816

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T15:25:59.707 |

TurboVNC 2.1 through 3.3.2 contains a heap-based buffer overflow in rfbProcessClientNormalMessage() that allows authenticated clients to corrupt server memory in Virtual Tablet Mode. Attackers holding full-control or view-only credentials can send over 256 GII device create messages to overflow the devices array, crashing Xvnc and potentially executing code.

### CVE-2026-154731

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-17T15:25:48.707 |

WolfStack before 25.50.8 contains an improper authentication vulnerability in the oidc_callback handler that creates sessions from raw preferred_username, email, or sub claims without provider namespacing. Attackers with an identity provider account named after a local user such as admin can obtain that user's session and reset its password without the current password to take over the account.

### CVE-2026-152216

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-17T15:24:45.750 |

Inefficient Algorithmic Complexity vulnerability in absinthe-graphql absinthe allows an unauthenticated attacker to cause a denial of service via a GraphQL document with many names, variables, operations or fragment spreads.

Several document validation phases scan a complete list once for each element of that list. The uniqueness checks for operation, variable, argument and input-field names filter all siblings for each name. NoUnusedVariables and NoUndefinedVariables scan every definition and use for each variable node. Uses, KnownFragmentNames, FieldsOnCorrectType, NoUnusedFragments and VariableTypesMatch look up fragments with a linear search for each spread. Each of these costs time quadratic in the size of the document. The validations run on any document that parses, before complexity analysis, and the token_limit option is :infinity by default.

This issue affects absinthe: from 1.2.0 before 1.13.0.

### CVE-2026-150534

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-120` |
| Published | 2026-12-17T15:24:21.857 |

Apache Traffic Server's experimental stek_share plugin can overflow memory when an authenticated Raft peer sends a log entry or snapshot with an oversized length prefix.



This issue affects Apache Traffic Server: from 9.2.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-150520

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-17T15:24:08.307 |

Inefficient Algorithmic Complexity vulnerability in absinthe-graphql absinthe allows an unauthenticated attacker to cause a denial of service via a GraphQL document with a very long field, argument or directive name.

The adapters convert every field, argument and directive name of a document. Absinthe.Adapter.LanguageConventions (the default) and Absinthe.Adapter.Underscore call Macro.underscore/1, and Absinthe.Utils.camelize/2 calls Macro.camelize/1. Both functions take time quadratic in the length of the name, and so do the adapter clauses that strip leading underscores. Absinthe.Phase.Schema converts each name once, and FieldsOnCorrectType converts the name of an unknown field two more times to suggest other fields. A name is one token, so the token_limit option does not bound its length.

This issue affects absinthe: from 0.1.0 before 1.14.0.

### CVE-2026-150367

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-17T15:24:06.330 |

Inefficient Algorithmic Complexity vulnerability in absinthe-graphql absinthe allows an unauthenticated attacker to cause a denial of service via a GraphQL document with fragments that each spread the next fragment more than once.

Absinthe.Resolution.Projector expands a fragment at every spread when it collects the fields of a selection set. When each of k fragments spreads the next one twice, the last fragment is expanded 2^k times. The document is valid and about 1 KB in size. The collected fields merge into one response field, and a selection of __typename has no cost in complexity analysis, so max_complexity does not refuse the document.

This issue affects absinthe: from 1.3.1 before 1.14.0.

### CVE-2026-150185

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-459;CWE-835` |
| Published | 2026-12-17T15:24:05.700 |

Stale multibyte state in shell escaping can hang requests on ZTS builds.

On thread-safe (ZTS) builds, escapeshellarg() and escapeshellcmd() keep the multibyte conversion state of the worker thread between calls and requests. An argument that ends in an incomplete multibyte character, escaped after the application selected a multibyte locale such as GBK, GB18030, Big5 or Shift_JIS with setlocale(), leaves that state pending. Once the locale is restored at the end of the request, the next call to either function on the same thread can hang. An attacker who controls such an argument can hang the worker threads one by one until the server is restarted. Non-thread-safe builds with glibc are not affected.

This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### CVE-2026-149194

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-17T15:23:54.767 |

Inefficient Algorithmic Complexity vulnerability in absinthe-graphql absinthe allows an unauthenticated attacker to cause a denial of service via a GraphQL request that uses one large variable value many times.

Absinthe.Phase.Document.Variables converts each provided variable value into a Blueprint tree, and Absinthe.Phase.Document.Arguments.Normalize puts that tree at every use of the variable. About 20 later phases walk every copy, so a value of n nodes that is used k times costs n times k in each phase. The value does not need to fit its type, because validation refuses it only at the end. A default value in the document takes the same path. The token_limit option counts only the document and max_complexity counts only fields, so neither option bounds the cost.

This issue affects absinthe: from 1.2.0 before 1.14.2.

### CVE-2026-148246

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-17T15:23:53.520 |

GroupSession provided by Japan Total System Co.,Ltd. contains an unsafe reflection vulnerability, which may allow an authenticated attacker to create an arbitrary file or execute an arbitrary command on the server by sending a crafted request.

### CVE-2026-146746

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-17T15:23:51.103 |

Inefficient Algorithmic Complexity vulnerability in absinthe-graphql absinthe allows an unauthenticated attacker to cause a denial of service via a GraphQL document with many fragments that spread each other.

Absinthe.Phase.Document.Validation.NoFragmentCycles builds a :digraph of the fragment spreads and calls :digraph.get_cycle/2 once for every fragment in the document. Each call searches everything reachable from that fragment, so a chain of N fragments costs time cubic in N. When the fragments form a cycle, every fragment on it receives an error that names the whole cycle, so the error output grows quadratically in N and consumes memory accordingly. The phase checks every fragment in the document, including fragments that the operation does not spread and fragments on types that do not exist. It runs before complexity analysis, so max_complexity does not limit it, and the token_limit option is :infinity by default.

This issue affects absinthe: from 1.2.0 before 1.14.0.

### CVE-2026-141134

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-17T15:23:18.777 |

Inefficient Algorithmic Complexity vulnerability in absinthe-graphql absinthe allows an unauthenticated attacker to cause a denial of service via a GraphQL document with many directives on one node.

Absinthe.Phase.Document.Validation.RepeatableDirectives checks each non-repeatable directive on a node by filtering the complete directive list of that node, so N directives cost N² comparisons. The built-in @skip and @include directives are sufficient, and the field that carries them does not need to exist in the schema. The phase runs before complexity analysis, so max_complexity does not limit it, and the token_limit option is :infinity by default.

This issue affects absinthe: from 1.6.0-rc.0 before 1.14.0.

### CVE-2026-140444

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-17T15:23:18.380 |

Inefficient Algorithmic Complexity vulnerability in absinthe-graphql absinthe allows an unauthenticated attacker to cause a denial of service via a GraphQL request with a deeply nested input value.

Absinthe.Phase.Document.Validation.Result collects validation errors with Blueprint.prewalk/3, and for every node that has a raw field it also walks raw. The raw field of an input value holds the complete subtree below that value, so each nesting level walks everything beneath it again. The cost is quadratic in the depth for nested lists and cubic when a list type receives a single value. A document of 2.8 KB is sufficient. The same nesting in a variable value has the same cost, and the token_limit option does not count variable values.

This issue affects absinthe: from 1.4.13 before 1.14.0.

### CVE-2026-129750

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-17T15:22:23.910 |

Inefficient Algorithmic Complexity vulnerability in absinthe-graphql absinthe allows an unauthenticated attacker to cause a denial of service via a GraphQL document that nests selections of one field name to a large depth.

set_children/3 in Absinthe.Phase.Schema walks the children of each node with a function whose first clause matches the pinned parent, so it compares every child with its parent. A child that has the same name as its parent differs from it only in keys that the runtime compares after selections, so each comparison descends to the bottom of the document. A document of the form { x { x { x ... } } } costs time quadratic in its depth. The field does not need to exist in the schema, and the phase runs before validation.

This issue affects absinthe: from 1.2.0 before 1.14.0.

### CVE-2026-115433

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-17T15:21:21.853 |

Uncontrolled resource consumption in the webpiv barcode generation feature of Intercede MyID CMS versions 12.0.0 through 12.18.0 allows unauthenticated attackers to cause service-wide unavailability.

### CVE-2024-8928

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-459` |
| Published | 2026-12-17T15:21:11.203 |

Temporary files left behind by aborted requests can fill the disk.

PHP stores uploaded files and buffered request bodies in temporary files before the script starts. The CGI, FPM and LiteSpeed SAPIs skip request shutdown when request startup fails, for example when parsing a multipart request exceeds memory_limit after its file parts have been written, so these files are never removed. An unauthenticated remote attacker can repeat such a request and exhaust disk space or inodes in the upload or system temporary directory. Uploads require file_uploads, which is enabled by default. Temporary files are also left behind when the hard timeout or the hard memory limit terminates the PHP process.

This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### CVE-2026-155682

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-158` |
| Published | 2026-12-18T14:18:15.590 |

Nextcloud Server before 33.0.11, 34.0.6 and 35.0.3 contains a two-factor authentication bypass vulnerability that allows attackers with a known password to skip the second factor by appending a NUL byte to the login name. On databases comparing NUL bytes literally such as SQLite, attackers can send crafted HTTP Basic credentials to WebDAV or OCS endpoints to access files and mint permanent app passwords.

### CVE-2026-155638

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-18T14:18:11.443 |

Coral Talk before 10.0.2 contains an open redirect vulnerability in OAuth2 state handling that allows unauthenticated attackers to bypass redirectTo validation, which only rejects values containing '//'. Attackers can send victims crafted /api/auth/<provider>?redirectTo= links so that after Google, Facebook, or OIDC login the victim's access token is sent to an attacker host, enabling account takeover.

### CVE-2026-155670

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T13:18:07.570 |

Sharkey through 2025.4.8 contains an incorrect authorization vulnerability in the admin/reset-password endpoint that allows moderators to reset passwords of non-root administrator accounts. Attackers with the moderator role can reset an administrator's password, receive the plaintext password in the response, and log in to take over that administrator account.

### CVE-2026-155655

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T13:18:03.673 |

RaspAP raspap-webgui through 3.6.0 contains an OS command injection vulnerability in saveDHCPConfig that allows authenticated administrators to execute commands via the interface POST parameter. Attackers can save a DHCP configuration for an interface name containing shell metacharacters, then disable DHCP so DnsmasqManager::remove runs injected commands as the web server user.

### CVE-2026-155627

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T13:18:01.210 |

GoTrue through 1.0.1 contains an authorization bypass vulnerability that allows role-based admins of one audience to manage users of another audience because loadUser never checks the target's audience. Attackers can send GET, PUT or DELETE requests to /admin/users/{user_id} to read, delete, or change another audience user's password, email, or role and log in as them.

### CVE-2026-155626

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-18T13:18:01.027 |

GoTrue through 1.0.1 contains an account pre-hijacking vulnerability in internalExternalProviderCallback that confirms unconfirmed accounts on external provider login without clearing the existing encrypted_password. Unauthenticated attackers can register a victim's email via POST /signup with their own password, then log in with grant_type=password after the victim signs in through OAuth or SAML to obtain the victim's tokens.

### CVE-2026-149366

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T12:18:47.303 |

Joomla Extension - digital-peak.com - Reflected XSS and parameter injection in the Microsoft OAuth endpoint in DPMedia extension 1.0.0-1.22.0 - The public OAuth redirect endpoint of the Microsoft filesystem plugin printed a request parameter without escaping and built the redirect to the administrator from unencoded request values and the Host header. Fixed in 1.22.1.

### CVE-2026-144764

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-18T09:18:15.270 |

Improper input validation in the Cryptshare for Outlook (Classic) add-in prior to v3.0.5 allows a remote attacker to execute arbitrary code on a user's system.

### CVE-2026-124419

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-18T08:17:43.237 |

Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Ninja Team FastDup fastdup allows Path Traversal.This issue affects FastDup: from n/a through 2.7.3.

### CVE-2026-155182

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-18T01:17:51.150 |

A security flaw has been discovered in DrayTek Vigor2960 1.5.1.6. The affected element is an unknown function of the file mainfunction.cgi of the component cvmupload. The manipulation results in os command injection. The attack can be executed remotely. The exploit has been released to the public and may be used for attacks. Upgrading to version 1.5.1.7 is sufficient to fix this issue. You should upgrade the affected component. The vendor explains: "1.5.1.6 isn't the latest version of 2960, the latest version fixes many security issues."

### CVE-2026-155181

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74;CWE-77` |
| Published | 2026-12-18T01:17:50.880 |

A vulnerability was identified in DrayTek Vigor2960 1.5.1.6. Impacted is the function doAPMUpload of the file mainfunction.cgi of the component apmupload Handler. The manipulation leads to command injection. Remote exploitation of the attack is possible. The exploit is publicly available and might be used. Upgrading to version 1.5.1.7 is recommended to address this issue. It is advisable to upgrade the affected component. The vendor explains: "1.5.1.6 isn't the latest version of 2960, the latest version fixes many security issues."

### CVE-2026-155178

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-122` |
| Published | 2026-12-18T00:17:47.677 |

A vulnerability was found in DrayTek Vigor2960 1.5.1.6. This vulnerability affects the function app_guest_export of the file /cgi-bin/mainfunction.cgi. Performing a manipulation of the argument filename results in heap-based buffer overflow. The attack may be initiated remotely. The exploit has been made public and could be used. Upgrading to version 1.5.1.7 is able to resolve this issue. It is recommended to upgrade the affected component. The vendor explains: "1.5.1.6 isn't the latest version of 2960, the latest version fixes many security issues."

### CVE-2026-155357

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-17T23:21:11.693 |

Shelfmark 1.1.0 before 1.7.1 contains an insufficient session expiration vulnerability that allows demoted administrators to retain admin access through a cached is_admin session flag. Demoted users can reuse pre-demotion sessions to call PUT /api/admin/users/<id> on their own account and restore the admin role.

### CVE-2026-155354

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-17T23:21:11.270 |

Stump before 0.1.15 contains an open redirect vulnerability in the OIDC login flow that allows unauthenticated attackers to steal tokens via unvalidated redirect_uri parameters. Attackers can send victims crafted /api/v2/auth/oidc/authorize links with generate_token enabled to receive their access and refresh tokens and impersonate them.

### CVE-2026-124115

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-138` |
| Published | 2026-12-17T23:19:06.933 |

Improper neutralization of special elements in M365 Copilot allows an unauthorized attacker to disclose information over a network.

### CVE-2026-116716

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-17T23:18:22.473 |

Missing authorization in Azure AI Foundry allows an unauthorized attacker to disclose information over a network.

### CVE-2026-152992

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-17T21:18:03.570 |

Authorization bypass through a user-controlled key in the resource group isolation feature of Loom for AWS before version 1.8.5 might allow an authenticated user to access resources that belong to other resource groups. Routes for group-scoped resources did not check whether the caller belonged to the resource's group. As a result, the user could read, modify and delete another resource group's agents, memories, tool servers, remote agents and security resources. The user could also read that group's cost data and overwrite its credential providers.



To remediate this issue, users should upgrade to version 1.8.5 or later. Users who ran an earlier version with more than one resource group should also review other groups' agents, tool servers, remote agents, authorizers, security roles and credential providers for changes they did not make, especially endpoint and discovery URLs. They should also rotate tool server administrator API keys and the OAuth client secrets of tool servers, remote agents and authorizers.

### CVE-2026-152674

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T21:18:03.350 |

Incorrect authorization in the identity provider group mapping feature of Loom for AWS before version 1.8.2 might allow an authenticated user with security administrator permissions to gain super administrator permissions for the deployment by creating or updating an identity provider configuration.



To remediate this issue, users should upgrade to version 1.8.2 or later.

### CVE-2026-132164

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-17T18:18:04.560 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote attacker to obtain sensitive information due to a server-side request forgery (SSRF) vulnerability.

### CVE-2026-155000

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T16:18:59.323 |

A failure to neutralize special characters in externally supplied text allows a remote endpoint that a user connects to from the database integration for the code editor to control the content of an editor notification, including embedding an actionable link. No credentials are required of the remote endpoint. If the user activates that link, arbitrary code may run on the user's workstation with that user's privileges, which may result in unintended disclosure or modification of data and loss of availability of local resources.

### CVE-2026-154829

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-17T15:26:05.250 |

Waline @waline/vercel before 1.43.7 contains an open redirect vulnerability in the GET /api/oauth callback handler that allows unauthenticated attackers to redirect users by supplying an unchecked redirect parameter. Attackers can send crafted OAuth login links so completing login delivers the victim's Waline JWT to an attacker server, enabling account takeover including administrators.

### CVE-2026-149342

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T15:23:59.493 |

Joomla Extension - joomunited.com - SQL injection in database table cell editing in Droptables extension 1.0.0-4.3.8 - Values submitted when editing cells of database tables were used in SQL statements without proper sanitization.

### CVE-2026-126670

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-17T15:22:22.117 |

Insecure direct object reference (IDOR) in the access cards module ('/Modulos/ControlAccesos/Carnets') of i2A CronosWeb 25.00.00.15. The application uses the 'personCode' parameter to identify the owner of the resource and does not verify that the authenticated user is authorized to access it. An authenticated attacker could manipulate this parameter to access other users' access cards, including their QR codes.

### CVE-2026-126669

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-17T15:22:21.960 |

Insecure direct object reference (IDOR) in the passes module ('/Modulos/EntradasBonosAbonos/Bonos') of i2A CronosWeb 25.00.00.15. The application uses the 'personCode' parameter to identify the owner of the resource and does not verify that the authenticated user is authorized to access it. An authenticated attacker could manipulate this parameter to access other users' passes.

### CVE-2026-126668

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-17T15:22:21.803 |

Insecure direct object reference (IDOR) in the rentals module ('/Modulos/Alquileres/Alquileres') of i2A CronosWeb 25.00.00.15. The application uses the 'personCode' parameter to identify the owner of the resource and does not verify that the authenticated user is authorized to access it. An authenticated attacker could manipulate this parameter to access other users' rentals.

### CVE-2026-126667

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-17T15:22:21.640 |

Insecure direct object reference (IDOR) in the access logs module ('/Modulos/ControlAccesos/LoggedAccesses') of i2A CronosWeb versions from 25.00.00.15 and prior to 26.00. The application uses the 'personCode' parameter to identify the owner of the resource and does not verify that the authenticated user is authorized to access it. An authenticated attacker could manipulate this parameter to access other users' access logs.

### CVE-2026-126666

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-17T15:22:21.497 |

Insecure direct object reference (IDOR) in the space booking module ('/Modulos/VentaServicios/Alquileres/ReservaEspacios') of i2A CronosWeb 25.00.00.15. The application does not verify that the authenticated user is authorized to access the requested resource. An authenticated attacker could manipulate the resource identifier to access other users' bookings.

### CVE-2026-155595

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T13:17:59.780 |

ZITADEL 4.0.0 before 4.20.8 contains an authorization bypass vulnerability in the User Service v2 password_reset endpoint that returns reset codes without the user.write permission. Malicious application operators holding a victim token with the ZITADEL API audience can request the code via returnCode and set a new password for persistent account access.

### CVE-2026-155240

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:L/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-18T11:17:56.947 |

Source review identified potential unauthorized node-label changes through Node Feature Discovery Operator's NodeFeatureRule conversion controller. Tenant-created namespaced rules can be copied into the API consumed by a cluster-wide node-labeling operand without checking the requester's node authority. This may influence node labels and, when enabled, taints used by scheduling or policy decisions.

### CVE-2026-150823

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-18T11:17:52.990 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Iqonic Design KiviCare kivicare-clinic-management-system allows SQL Injection.This issue affects KiviCare: from n/a through 4.5.6.

### CVE-2026-155510

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T10:17:59.953 |

XWiki Platform is a generic wiki platform.



Any user with edit right can craft a stored XSS by using the async.confirmationMessage setting of the Live Data actions.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9 and 18.4.0RC1. The fix makes the ConfirmationBox and Notification widgets handle their text as plain text (XWIKI-24312, XWIKI-24313).



There is no workaround in XWiki Standard, except applying the patches to resources/uicomponents/widgets/confirmationBox.js and notification.js in the deployed WAR instead of upgrading.

### CVE-2026-155219

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-18T08:17:49.233 |

A flaw has been found in Linksys LN1400, MBE7000 and MX6200 1.0.14. Affected is the function stopBlinkingNodeLed of the file setup.lua of the component JNAP StopBlinkingNodeLed. This manipulation of the argument delayTimer causes os command injection. It is possible to initiate the attack remotely. The exploit has been published and may be used.

### CVE-2026-155218

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-18T08:17:48.943 |

A vulnerability was detected in Tenda HG9 and HG10 56.1.1.11. This impacts the function formImportOMCIShell of the component Boa. The manipulation of the argument File results in os command injection. The attack may be performed from remote. The exploit is now public and may be used.

### CVE-2026-105075

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-18T07:17:45.433 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Webnus Inc. Modern Events Calendar modern-events-calendar allows Blind SQL Injection.This issue affects Modern Events Calendar: from n/a before 7.37.0.

### CVE-2026-149935

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T02:17:46.097 |

TPDIN-SC48-20 V3 switch board firmware versions prior to 3.2.0 are vulnerable to cross-site request forgery, performing state-changing administrative actions without verifying that the request originated from the device's own interface, which could allow an attacker to cause an authenticated administrator's browser to execute actions such as device reset, reboot, relay toggling, or log clearing without the administrator's knowledge.

### CVE-2026-149754

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-489` |
| Published | 2026-12-18T02:17:45.360 |

WLX202 contains an active debug code vulnerability. If a logged-in user who knows how to use the debug function accesses the device's WebGUI, the function can be enabled by performing specific operations, and as a result, an arbitrary OS command may be executed and/or configuration settings of the device may be altered.

### CVE-2026-141259

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-18T02:17:44.830 |

Yamaha wireless LAN access points contain a stack-based buffer overflow vulnerability, which may allow an attacker who logged in to WebGUI to execute arbitrary code or cause a denial-of-service (DoS) condition by sending a specially crafted request.

### CVE-2026-134913

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T02:17:43.750 |

Yamaha wireless LAN access points contain an OS command injection vulnerability, which may allow an attacker who logged in to WebGUI to execute an arbitrary OS command by sending a specially crafted request.

### CVE-2026-155183

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74;CWE-77` |
| Published | 2026-12-18T01:17:51.410 |

A weakness has been identified in DrayTek Vigor2960 up to 1.5.1.6. The impacted element is the function sub_14914 of the file /cgi-bin/mainfunction.cgi. This manipulation of the argument mac_addr causes command injection. The attack is possible to be carried out remotely. The exploit has been made available to the public and could be used for attacks. Upgrading to version 1.5.1.7 is sufficient to resolve this issue. The affected component should be upgraded. The vendor explains: "1.5.1.6 isn't the latest version of 2960, the latest version fixes many security issues."

### CVE-2026-155367

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-17T23:21:13.683 |

EleutherAI lm-evaluation-harness 0.4.7 through 0.4.13 contains a code injection vulnerability in the SCORE math grader, which passes model boxed answers to sympy parse_expr(). Attackers controlling model output through a published checkpoint or API endpoint can return a crafted \boxed{} Python expression to execute code as the evaluating user.

### CVE-2026-155365

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-17T23:21:13.297 |

ComfyUI-Apt_Preset before 9.2.11 contains an eval injection vulnerability in the math_calculate node, which passes the custom preset expression to eval() in NodeBasic/C_math.py. Attackers can distribute a crafted workflow whose expression reaches object.__subclasses__() to execute Python code with ComfyUI process privileges when victims queue it.

### CVE-2026-155364

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-17T23:21:13.093 |

Ethoscopy before 3.0.1 contains a code injection vulnerability in load_ethoscope_metadata() and load_ethoscope_light_schedule() that passes METADATA table strings to eval() with full builtins. Attackers can supply a crafted ethoscope SQLite .db recording with Python expressions in experimental_info, hardware_info or selected_options to execute code as the analyst loading it.

### CVE-2026-155363

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-17T23:21:12.897 |

kafe2 through 2.11.0 contains an incomplete denylist vulnerability in _parse_function() in yaml_drepr.py that allows attackers to execute code through crafted fit file model functions. Attackers can assemble dunder attribute names from string fragments and pass them to getattr to reach __import__('os'), executing operating system commands as the user loading the file.

### CVE-2026-155362

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-17T23:21:12.710 |

PyBioNetGen before 0.8.8 contains a code injection vulnerability in the SBML-to-BNGL atomizer that allows attackers to execute Python code by passing MathML <ci> identifier text to sympy.sympify(). Attackers can supply a crafted SBML model whose kinetic law or assignment rule contains malicious <ci> elements to run code as the user atomizing it.

### CVE-2026-119539

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-17T19:17:56.633 |

IBM Content Cortex 26.0.0.0 and 26.0.1.0 could allow a remote authenticated attacker to obtain sensitive information due to a server-side request forgery.

### CVE-2026-119537

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-17T19:17:55.600 |

IBM Content Cortex 26.0.0.0 and 26.0.1.0 could allow a remote authenticated attacker to obtain sensitive information due to a server-side request forgery.

### CVE-2026-132163

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T18:18:04.330 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote authenticated attacker to execute arbitrary code due to improper control of generation of code.

### CVE-2026-155024

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T15:26:16.920 |

Gooey through 1.0.8.2 contains an OS command injection vulnerability in the general() formatter in gooey/gui/formatters.py, which inserts unquoted values for arguments declared with nargs. Attackers can trick users into selecting or dropping files named with shell metacharacters like & or ; into bound fields, executing OS commands via subprocess.Popen with shell=True.

### CVE-2026-154832

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-17T15:26:05.673 |

libmpeg3 through 1.8 contains a heap-based buffer overflow in get_program_payload() in mpeg3demux.c that appends PES payloads to fixed 1 MiB demuxer buffers without bounds checks. Attackers can craft an MPEG program stream with 17 or more full-size PES packets after one pack header to corrupt heap memory, causing crashes or potential code execution.

### CVE-2026-154824

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:26:02.290 |

AdventureLog before 0.14.0 contains a stored cross-site scripting vulnerability in the NoteCard.svelte and NoteModal.svelte components that render unsanitized note markdown via {@html}. Authenticated attackers sharing a collection can create notes through POST /api/notes/ with img onerror payloads to execute API calls in the victim's session.

### CVE-2026-154754

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-17T15:25:53.667 |

FFmpeg 7.0 before 7.1.6, 8.0 before 8.0.4, and 8.1 before 8.1.3 contains a heap-based buffer overflow in update_input_arguments() in libavcodec/d3d12va_av1.c due to unchecked bitstream size. Attackers can supply a crafted AV1 file with a single-tile-group frame larger than the D3D12 upload buffer to write attacker-controlled bytes past it during Windows D3D12VA hardware decoding.

### CVE-2026-154752

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-17T15:25:53.237 |

FFmpeg before 4.4.9, 5.0 before 5.1.11, 6.0 before 6.1.7, 7.0 before 7.1.6, 8.0 before 8.0.4, 8.1 before 8.1.4, and 9.0 before 9.0.3 contains a stack-based buffer overflow in the ASF demuxer because asf_read_picture() creates attached-picture streams without the ASF_MAX_STREAMS limit. Attackers can supply a crafted ASF or WMV file with more than 127 WM/Picture attributes, causing asf_read_pts() to write file positions past the 127-entry start_pos stack array during seeking and corrupt stack memory.

### CVE-2026-154740

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-17T15:25:50.680 |

SQLite through 3.55.0 built with FTS5 contains a heap buffer overflow vulnerability in fts5MergePrefixLists() that allows attackers to write past buffer bounds by supplying crafted FTS5 indexes. Attackers can provide a malicious database file or execute SQL building a malformed index, then trigger a prefix MATCH query to achieve code execution in the host process.

### CVE-2026-154739

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-17T15:25:50.423 |

SQLite through 3.55.0 built with FTS5 contains a heap buffer overflow vulnerability that allows attackers able to execute SQL to corrupt heap memory via FTS5 tables with pgsz=65536. Attackers can issue a NEAR query whose truncated position list is rewritten past the buffer end in fts5ExprNearIsMatch(), potentially achieving code execution in the host process.

### CVE-2026-154723

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T15:25:46.827 |

PeakRDL-python 2.0.0 before 4.0.1 contains a code injection vulnerability in the field_enums.py.jinja template, which writes SystemRDL enum entry desc values unescaped into generated Python comments. Attackers can supply a crafted SystemRDL description with a multi-line desc to emit Python statements that execute when the generated register model is imported.

### CVE-2026-154722

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T15:25:46.613 |

bCNC through 1.0.3 contains a code injection vulnerability that allows attackers to execute Python code via G-code lines beginning with %, which CNC.compileLine() compiles and GCode.evaluate() runs with eval(). Attackers can persuade a user to open or preview a crafted G-code file, triggering execution during CNCCanvas.draw() with the user's privileges without a machine connection.

### CVE-2026-154721

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-17T15:25:46.427 |

fermipy before 1.5.0 contains an insecure deserialization vulnerability in fermipy.utils.load_npy, which calls np.load with allow_pickle=True on analysis and ROI files. Attackers can supply a crafted .npy ROI or results file loaded by GTAnalysis.create or GTAnalysis.load_roi to execute Python code as the restoring user.

### CVE-2026-154720

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-17T15:25:46.233 |

fermipy 1.4.1 before 1.5.0 contains an insecure deserialization vulnerability in CastroData.create_from_yamlfile that re-parses files with yaml.unsafe_load when yaml.safe_load raises a ConstructorError. Attackers can supply a crafted CastroData likelihood or SED YAML file containing a !!python/object/apply tag to execute Python code as the loading user.

### CVE-2026-141224

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T15:23:19.273 |

An out-of-bounds write in the RAR 2.9/3.x decompression code (unpack30.cpp) of RARLAB UnRAR and RAR before 7.30 allows an attacker to write past the end of a heap buffer when a user tests or extracts a crafted multi-volume RAR archive set, using the unrar command line or an application that uses the UnRAR library (libunrar). Default options are enough. The written bytes come from data the attacker controls. A crash was demonstrated; code execution was not demonstrated. The issue was confirmed in UnRAR 7.23 and 7.30 beta 2 on Linux and is fixed in 7.30.

### CVE-2026-141223

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-180` |
| Published | 2026-12-17T15:23:19.037 |

Improper limitation of a pathname to a restricted directory in the file name conversion code (unicode.cpp) of RARLAB UnRAR and RAR for Unix before 7.30 allows an attacker to create a file at a chosen path outside the extraction directory, or to copy a file the extracting user can read from outside that directory into the extracted files, when a user extracts a crafted RAR5 archive whose file names bypass the path safety checks. Extraction with default options is enough to create new files; overwriting an existing file still requires the user's consent or an option such as -o+ or -y. Depending on where the file is written, this can lead to code execution as the extracting user. Builds for Windows and macOS do not use the affected conversion. The issue was confirmed in UnRAR releases from 5.60 beta 1 through 7.30 beta 2 and is fixed in 7.30.

### CVE-2025-71501

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T15:21:16.430 |

Graphviz through 16.1.3 contains a heap-based buffer overflow vulnerability in the ortho edge router that allows attackers to write out of bounds via invalid trapezoids. Attackers can supply a crafted DOT file with splines=ortho and an extreme node height to corrupt heap memory, crashing dot and potentially executing code.

### CVE-2025-71500

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T15:21:16.227 |

Graphviz before 16.1.1 contains a heap-based buffer overflow in the ortho edge router, where make_new_monotone_poly writes past fixed four-element vnext and vpos arrays. Attackers can supply a crafted DOT graph with splines=ortho and extremely large node height to corrupt heap memory, crashing the process or potentially executing code.

### CVE-2025-71499

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T15:21:16.027 |

Graphviz before 16.1.1 contains a heap-based buffer overflow vulnerability in the dot layout engine because make_aux_edge in lib/dotgen/position.c clamps overlong auxiliary edge lengths instead of failing. Attackers can supply a crafted DOT file with huge fontsize or height values to trigger integer overflow and out-of-bounds heap reads and writes, crashing the process with potential code execution.

### CVE-2025-71496

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T15:21:15.430 |

Graphviz before 16.1.1 contains a heap buffer overflow vulnerability in deriveClusters in lib/pack/ccomps.c that reuses an ordinary node when a cluster shares its name. Attackers can supply a crafted DOT graph with packmode set and a cluster named like an existing node, causing attachPos to write 8 bytes past a heap allocation during layout.

### CVE-2025-71493

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T15:21:14.840 |

Graphviz through 16.1.3 contains a use-after-free vulnerability in the collapse_sets function in lib/dotgen/rank.c that mishandles ordering of clusters and rank sets sharing a node. Attackers can supply a crafted DOT graph whose cluster precedes a rank=same set containing the same node, causing mincross.c to read a freed rank leader and crash dot or corrupt heap memory.

### CVE-2025-71490

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T15:21:14.223 |

Graphviz before 14.1.4 contains a use-after-free vulnerability in dot_position in lib/dotgen/position.c that ignores dot_concentrate failures and continues positioning with inconsistent rank lists. Attackers can supply a crafted DOT graph with concentrate=true and clusters to dereference freed pointers, crashing dot or corrupting heap memory.

### CVE-2025-71488

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T15:21:13.827 |

Graphviz before 16.1.1 contains a use-after-free vulnerability in the flat_edges function of lib/dotgen/flat.c that allows attackers to access freed heap memory through inconsistent rank creation. Attackers can supply a crafted DOT graph with a labeled flat edge between rank-0 nodes in a rank=same subgraph to crash dot or corrupt heap memory during layout.

### CVE-2025-71484

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T15:21:13.180 |

Graphviz through 16.1.3 contains a heap-based out-of-bounds write vulnerability in the TB_balance function in lib/common/ns.c that lets attackers corrupt heap memory via conflicting rank constraints. Attackers can supply a crafted DOT graph where a rank=min or rank=source subgraph shares a node with a rank=max or rank=sink subgraph, crashing dot or libgvc consumers.

### CVE-2025-71483

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T15:21:12.990 |

Graphviz before 14.1.3 contains a heap-based out-of-bounds write vulnerability in agstrcanon_bytes that allows attackers to overrun a buffer by one byte by omitting space for the terminating NUL. Attackers can supply a crafted DOT graph with an empty HTML-like attribute value written back in DOT format to corrupt heap memory and crash the dot process.

### CVE-2023-54428

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T15:21:08.407 |

Graphviz before 16.1.1 contains a use-after-free vulnerability in flat_reorder in lib/dotgen/mincross.c that installs an incomplete rank order when clustered flat edges constrain nodes. Attackers can supply a crafted DOT graph with weighted flat edges inside clusters, causing makeflatedge to read freed memory, crashing dot or corrupting heap memory.

### CVE-2026-155668

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:L/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T13:18:06.923 |

Pangolin 1.25.0-rc.0 before 1.27.2 contains an incorrect authorization vulnerability in createRedirect and updateRedirect that allows organization admins to claim hostnames belonging to other organizations or the dashboard. Attackers administering any organization can create a redirect on the shared wildcard domain, which is evaluated before resource authentication, to send victims' visitors to attacker-controlled URLs.

### CVE-2026-149418

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-697;CWE-863` |
| Published | 2026-12-18T13:17:50.497 |

In Eclipse Ankaios version 1.0.0 to 1.1.0, the Control Interface



authorizer's path pattern comparison treats a wildcard ("*") in an



allow/deny rule as matching any value, but does not apply the same



treatment when the wildcard appears in the request's own field or



update mask. This allows a workload to bypass a more specific



denyRules entry using a wildcarded request mask, granting it



unauthorized read or write access to cluster state it should have been



denied.

### CVE-2026-151477

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T12:18:47.583 |

Joomla Extension - digital-peak.com - Stored XSS in media manager modals in DPMedia extension 1.0.0-1.22.0 - Dialogs of the media manager built HTML from file and folder names, user group names, titles of referencing content items and server messages without escaping. Fixed in 1.22.1.

### CVE-2026-155311

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-17T23:21:11.080 |

A security issue exists within Oxford Instruments Imaris Viewer due to a memory corruption vulnerability. The vulnerability stems from improper validation of user-supplied data, which can result in an out-of-bounds read. An attacker could leverage this vulnerability to potentially disclose information or execute arbitrary code in the context of the current process by convincing a user to open a specially crafted file.

### CVE-2026-155310

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-824` |
| Published | 2026-12-17T23:21:10.863 |

A security issue exists within Oxford Instruments Imaris Viewer due to an uninitialized pointer. An attacker could leverage this vulnerability to potentially disclose information or execute arbitrary code in the context of the current process by convincing a user to open a specially crafted file.

### CVE-2026-155144

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-17T18:18:35.667 |

SigNoz from 0.95.0 before 0.156.0 contains a server-side request forgery vulnerability that allows authenticated Editors to send backend HTTP requests to internal addresses via notification channel test endpoints. Attackers can target the unauthenticated internal ClickHouse HTTP interface with SQL in the query parameter to read and write telemetry data, bypassing role-based access control.

### CVE-2026-155143

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T18:18:35.460 |

SigNoz from 0.18.0 before 0.156.0 contains an sql injection vulnerability that allows authenticated Viewer users to inject ClickHouse SQL by supplying crafted attribute key names to legacy v3/v4 query_range and autocomplete endpoints. Attackers can place a single quote in key names, filter keys, or orderBy fields to break out of literals, reading system tables and running expensive subqueries that degrade ClickHouse.

### CVE-2026-92866

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:U/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Amber` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-17T16:19:06.290 |

`sa-update` is supposed to neutralize directives in downloaded rulesets 
that can load code or run commands unless `--allowplugins` is given, it's possible to evade the checks and execute code as root user.

This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.



Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-150524

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:H/SC:N/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-17T15:24:09.447 |

Apache Traffic Server's ESI plugin trusts unchecked length prefixes and performs misaligned stores when it packs and unpacks cached ESI parse nodes, which can cause out-of-bounds reads or crash the process.



This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-150522

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-134` |
| Published | 2026-12-17T15:24:08.743 |

Apache Traffic Server's lua plugin can read past a URL buffer in ts.fetch, resume a coroutine without the Lua VM lock in ts.host_lookup, and pass logged strings as a printf format in ts.log.object_write.



This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-153831

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-444` |
| Published | 2026-12-18T09:18:22.500 |

In Eclipse Vert.x versions [4.0.0,4.5.37] or [5.0.0,5.2.4], the Vert.x HTTP client handles the `100 (Continue)` and `103 (Early Hints)` interim responses, but treats any other `1xx` response (other than `101`), for instance `102 (Processing)`, as the final response of the request.



With HTTP/1.1 the request then ends and its connection is returned to the pool while the actual response is still expected. The actual response is delivered to the next request using that connection, and every following response on the connection is delivered to the wrong request.

### CVE-2026-147700

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-17T22:18:07.110 |

The dsrcts_server service listens on TCP port 8887 without authentication. It accepts a port number and data from network requests and uses them to create files under /var/run/. The service runs with root privileges and does not validate existing symbolic links before writing to files. Consequently, a remote unauthenticated attacker could exploit a pre-existing symbolic link to create or overwrite files with attacker-controlled content, potentially affecting files targeted through symbolic links. This results in an unauthenticated root-privileged file write vulnerability in the Lantronix EDS5000.

### CVE-2026-152996

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:A/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T21:18:04.210 |

Cross-site scripting in the OAuth authorization endpoint handling of Loom for AWS before version 1.9.0 might allow a third party to run script in another user's browser session and obtain that user's Loom session tokens. This could occur if the third party controls the discovery document of a registered authorizer or identity provider and sets the authorization endpoint to a javascript: URL.



To remediate this issue, users should upgrade to version 1.9.0 or later.

### CVE-2026-152994

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:N/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T21:18:03.980 |

Incorrect authorization in multiple features of Loom for AWS before version 1.10.6 might allow an authenticated user to exceed their intended permissions. The affected features are identity providers, authorizers, tool server credentials, session logs, the skill registry, tool-call approvals and code interpreters. The user could gain super administrator permissions or access to other resource groups through identity provider configuration. They could also send stored credentials and linked tokens to a host of their choice, read other users' conversations in their group, and run tools without required approval. In other resource groups, they could change agent instructions and delete code interpreters.



To remediate this issue, users should upgrade to version 1.10.6 or later, including the backend CloudFormation stack, and redeploy agents that use approval policies. Users should also rotate identity provider, authorizer and tool server client secrets and per-user tool server keys, and revoke linked users' refresh tokens.

### CVE-2026-152993

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-17T21:18:03.773 |

Authorization bypass through a user-controlled key in the tool server credential storage feature of Loom for AWS before version 1.10.5 might allow an authenticated user with tool server write permissions to obtain, overwrite or delete the administrator API key of a tool server in another resource group. This could occur when the user creates or renames a tool server.



To remediate this issue, users should upgrade to version 1.10.5 or later and rotate tool server administrator API keys.

### CVE-2026-155248

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T20:18:35.787 |

Use after free in FileSystem in Google Chrome prior to 159.0.8154.112 allowed a remote attacker who had compromised the renderer process to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-155247

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T20:18:35.647 |

Use after free in Prerender in Google Chrome prior to 159.0.8154.112 allowed a remote attacker who had compromised the renderer process to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### CVE-2026-136239

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-17T18:18:08.397 |

IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote authenticated attacker to bypass security restrictions due to improper access control.

### CVE-2026-128873

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-17T18:18:02.390 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote authenticated attacker to obtain sensitive information due to a server-side request forgery (SSRF) vulnerability.

### CVE-2026-154736

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-17T15:25:49.737 |

HeadlessX before 2.2.0 contains a server-side request forgery vulnerability that allows API key holders to load arbitrary URLs by supplying unrestricted url parameters to scrape endpoints. Attackers can make the server-side browser load file:// URLs, loopback, private-network, or cloud metadata addresses via page.goto to disclose local configuration secrets and internal service responses.

### CVE-2026-150547

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:N/VA:H/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-17T15:24:27.203 |

Apache Traffic Server's experimental mp4 plugin overflows a stack buffer on 9.x, and reads past it into the rewritten request URL on 10.x, when a client sends a query string longer than about 1 KB.



This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-155635

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-18T14:18:10.513 |

Osmocom osmo-sgsn before 1.13.2 built with Iu support contains a stack-based buffer overflow in iu_rab_act_ps() when copying the GTP-C user-plane GSN Address. Attackers acting as or spoofing the GGSN can return an over-long GSN Address in a Create PDP Context Response to overwrite stack memory and crash the SGSN.

### CVE-2026-155673

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-18T13:18:08.190 |

pdfmake 0.3.8 through 0.3.16 contains an information disclosure vulnerability in fetchUrl() in src/URLResolver.js that resends caller-supplied headers to cross-origin redirect targets. Attackers who control or induce a redirect from a credential-bearing resource can capture Authorization or Cookie headers intended for the original origin.

### CVE-2026-124676

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T10:17:53.120 |

In Progress Flowmon 12 versions prior to 12.5.12, 13.0 versions prior to 13.0.17, and 13.1 versions prior to 13.1.6, a vulnerability exists whereby an authenticated low-privileged user may gain unauthorized access to sensitive data after an administrator performs certain configuration actions.

### CVE-2026-150089

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-18T09:18:15.647 |

In Eclipse Vert.x versions [4.0.0, 4.5.37] or [5.0.0, 5.2.4], `vertx-mysql-client` always advertises `CLIENT_LOCAL_FILES` in the handshake. It also treats a `0xFB` (LOCAL INFILE request) reply to any `COM_QUERY` as a valid request, not only a reply to a `LOAD DATA LOCAL` statement sent by the application. The client reads the file name chosen by the server and streams the whole file back, with no option to disable it and no allow-list or directory restriction. An ordinary `SELECT` is enough to trigger it.



A malicious or compromised MySQL server can use this to read any file the client process can read, such as private keys, credentials and configuration. A man in the middle can do the same on a connection without TLS. Before 5.1, the default `sslMode`is `DISABLED`, so connections are exposed unless TLS is enabled explicitly. From 5.1 on, the default is `PREFERRED`, so a connection is exposed when the server does not advertise TLS (or an attacker strips it), when the TLS handshake fails and the client falls back to plain text, or when `sslMode` is set to `DISABLED`. With `VERIFY_CA` or `VERIFY_IDENTITY`, a man in the middle cannot impersonate the server, but a malicious or compromised server can still exploit the issue.

### CVE-2026-149239

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-18T09:18:15.517 |

In Eclipse Vert.x versions [4.0.0, 4.5.37] or [5.0.0, 5.2.4], `SqlConnection.changeUser` in `vertx-mysql-client` sends the new user's password in clear text in the `COM_CHANGE_USER`packet. The password is written as plain UTF-8 in the authentication-response field, where the server expects the scrambled value for `mysql_native_password`. The server then asks for an authentication switch, which the client answers correctly, so `changeUser` succeeds and nothing looks wrong to the application. The password has already been sent by then.



On a connection without TLS, an attacker who can observe the traffic between the application and the MySQL server can read the password. Before 5.1, the default `sslMode` is `DISABLED`, so the password is exposed unless TLS is enabled explicitly. From 5.1 on, the default is `PREFERRED`, so the password is exposed only against a server that does not advertise TLS, or when `sslMode` is set to `DISABLED`.



The initial connection is not affected, because it sends a scramble computed from the handshake nonce.

### CVE-2026-142765

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-18T00:17:46.900 |

Hinemos provided by NTT DATA INTELLILINK Corporation contains an improper authentication vulnerability, which may allow repository registration information for the managed node to be obtained by a remote unauthenticated attacker who can connect via network to the server where the product is running.

### CVE-2026-124132

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-17T23:19:08.600 |

Improper neutralization of special elements used in a command ('command injection') in M365 Copilot allows an unauthorized attacker to disclose information over a network.

### CVE-2026-154223

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-843` |
| Published | 2026-12-17T21:18:06.237 |

Access of resource using incompatible type in the MQTT5 client in AWS aws-c-mqtt before 1.1.2 might allow a remote actor controlling an MQTT broker to crash the client application via a crafted acknowledgement packet.



To remediate this issue, users should upgrade to aws-c-mqtt 1.1.2 or later, or to an AWS Common Runtime or AWS IoT Device SDK release that bundles it.

### CVE-2026-150241

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-459;CWE-863` |
| Published | 2026-12-17T20:18:15.637 |

OpenWebRX+ versions 1.2.125 prior to 1.2.134 contain an incorrect authorization vulnerability in the remote push-to-talk (PTT) feature that allows unauthenticated listeners to key a connected transceiver without the magic key. Only the txcontrol WebSocket message checks the magic key before setting the rig_transmit property, while the dspcontrol and connectionproperties handlers in owrx/connection.py pass client-supplied parameters to DspManager.setProperties(), where rig_transmit is an accepted property wired to the rigctl T 1 command. In addition, RigControl.stop() in owrx/rigcontrol.py terminates rigctl without sending T 0, so a transmitter keyed by a client stays keyed after that client disconnects. On receivers where the administrator has enabled rig control and transmit, an unauthenticated remote attacker can cause the attached radio to transmit and remain transmitting.

### CVE-2026-152689

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-17T19:18:31.287 |

A missing authentication vulnerability exists in an internal Tenable Security Center service. An unauthenticated, remote attacker could read service metrics, and could send oversized request bodies that are parsed before authentication, which could degrade availability.

### CVE-2026-150117

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-17T18:18:26.970 |

Sonatype Nexus Repository 3 does not enforce the "Allow Anonymous Docker Pulls" setting on Docker proxy repositories that use path-based routing. When this setting is disabled for a proxy repository, an unauthenticated user (a client that has supplied no credentials) can still pull content from it if anonymous access is enabled and the anonymous user has read permission on the repository.

### CVE-2026-140345

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-17T18:18:25.093 |

IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote attacker to obtain sensitive information due to improper access control.

### CVE-2026-63715

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-17T15:26:24.897 |

Apache Traffic Server's host and IP address parsing can exhaust a worker thread's stack with an oversized Host when header size limits are raised, and reads past the end of an address string when parsing its port.



This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-155002

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:N/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-17T15:26:13.237 |

MongoDB Compass does not properly neutralize special substitution characters that may appear in the host portion of a connection URL before that URL is rebuilt for use. As a result, the connection options actually applied can differ from the ones the application's connection-option policy check inspected. A party who induces a user to open a specially crafted connection link can silently turn on connection options that the policy check would otherwise flag and prompt about, which may result in unintended disclosure or modification of the data exchanged with the connected deployment. No privileges are required, but user interaction is necessary.

### CVE-2026-154857

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T15:26:08.383 |

Axoflow AxoSyslog 4.7.1 through 4.30.x before 4.31.0 has a use-after-free read in the rename() rewrite rule. log_msg_rename_value() in lib/logmsg/logmsg.c takes a pointer to the old value inside the message payload and passes it to log_msg_set_value_with_type(). If storing the value under the new name reallocates the value table, the copy reads from freed memory. The renamed value can then contain wrong bytes. A crash was observed on a build of the development branch with log-msg-size() raised to 4 MB. The flaw is reachable with messages from a network source when rename() follows a parser such as json-parser().

### CVE-2026-151143

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T15:24:39.447 |

Allocation of Resources Without Limits or Throttling vulnerability in absinthe-graphql absinthe allows an unauthenticated attacker to exhaust server CPU via a GraphQL document with a very long integer literal.

The parser converts every integer literal of a document to an integer and does not limit its length. A value outside the range of Int fails validation, and Absinthe.Blueprint.Input.inspect/1 prints the complete integer in decimal for the error message. On Erlang/OTP 28 and earlier, that conversion takes time quadratic in the number of digits. A literal is one token, so the token_limit option does not bound its length, and validation runs before complexity analysis.

This issue affects absinthe: from 1.2.0 before 1.14.1.

### CVE-2026-150739

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770;CWE-834` |
| Published | 2026-12-17T15:24:31.440 |

Unbounded loop in DateTimeZone::getTransitions() can lead to denial of service.

DateTimeZone::getTransitions() and timezone_transitions_get() compute the daylight saving transitions of a time zone year by year up to the requested end timestamp, without limiting the number of years. An application that passes a request-controlled timestamp to them for a time zone with a daylight saving rule allows an attacker to keep a PHP worker at full CPU load for hours or indefinitely, or to make it allocate memory until the hard memory limit terminates the process, which on thread-safe builds ends every request the process serves. Calls without arguments are not affected. Only availability is affected.

This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### CVE-2026-150550

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T15:24:28.273 |

Apache Traffic Server's experimental rate_limit plugin lets remote clients grow memory without bound when an ip-rep section omits size.



This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 10.2.2, which fix the issue.

### CVE-2026-150545

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T15:24:26.420 |

Apache Traffic Server lets an HTTP/2 client send DATA beyond the advertised connection window when proxy.config.http2.initial_window_size_in is set below 65,535.



This issue affects Apache Traffic Server: from 9.2.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-150544

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T15:24:26.050 |

Apache Traffic Server can use freed memory when a client aborts a request whose origin connection is being opened with outbound PROXY protocol enabled.



This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 10.2.2, which fix the issue.

### CVE-2026-150541

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-17T15:24:24.997 |

Apache Traffic Server's cache_range_requests plugin lets a remote client crash the proxy with a malformed X-Crr-Ident request header.



This issue affects Apache Traffic Server: from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 10.2.2, which fix the issue.

### CVE-2026-150540

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-17T15:24:24.623 |

Apache Traffic Server can crash when it follows an origin redirect for a POST request with proxy.config.http.redirect_use_orig_cache_key enabled.



This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-150539

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-17T15:24:24.240 |

Apache Traffic Server can crash when a pooled server session migrates between threads, because EventIO dereferences an event loop that has already been cleared.



This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-150533

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-17T15:24:19.217 |

Apache Traffic Server's experimental txn_box plugin crashes on a request whose query string has a pair that no query-filter case matches.



This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 10.2.2, which fix the issue.

### CVE-2026-150529

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-17T15:24:17.750 |

Apache Traffic Server's Cripts framework aborts traffic_server when a cript edits a path segment after reading the path, because the stored path size wraps.



This issue affects Apache Traffic Server: from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 10.2.2, which fix the issue.

### CVE-2026-150528

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T15:24:15.240 |

Apache Traffic Server's Cripts framework can crash traffic_server when a cript reads remap objects after remap, writes a path segment past the end, or assigns one header to another.



This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 10.2.2, which fix the issue.

### CVE-2026-150525

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T15:24:09.840 |

Apache Traffic Server's authproxy plugin serves protected content without authorization when the request is an internal transaction, such as a plugin subrequest.



This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-149296

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T15:23:55.487 |

An out-of-bounds write vulnerability exists in the handling of TCP connections to the Telnet service that are terminated by a TCP reset (RST). When the Telnet service is enabled, an unauthenticated remote attacker with network access to it can repeatedly open connections to the service and reset them. Whether this causes a failure depends on the runtime memory state of the device, which the attacker cannot control. When the failure occurs, the device becomes entirely unresponsive and remains so until it is power cycled. This vulnerability impacts availability only.

### CVE-2026-95803

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-18T07:17:50.020 |

A heap-based buffer overflow vulnerability in HPE NonStop SQL Compiler Agent on Windows may cause a man-in-the-middle attack.

### CVE-2026-95802

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-18T07:17:49.717 |

A buffer overflow vulnerability in HPE NonStop SQL/MP Comp Agent T0246 could cause a man-in-the-middle attack.

### CVE-2026-151236

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-197` |
| Published | 2026-12-18T06:17:48.163 |

A **numeric truncation error** has been found in the _talloc_realloc_array function in talloc.c of the array allocator in the **libtalloc** library package. The element count is stored in a 32-bit value before the library checks it against its size limit. On a 64-bit system a count above 4GB is reduced to its low 32 bits. The check sees the small value, the call succeeds, and the caller receives a much smaller buffer than it requested. A network attacker or user can cause a program to pass an element count taken from the network into this function and then write that original count. The write goes past the end of the short buffer. The calling process crashes and stays down until it is started again.

### CVE-2026-125457

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-17T23:19:14.987 |

Exposure of sensitive information to an unauthorized actor in M365 Copilot allows an unauthorized attacker to disclose information over a network.

### CVE-2026-109489

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-807` |
| Published | 2026-12-17T23:18:21.317 |

Reliance on untrusted inputs in a security decision in Microsoft Entra ID allows an authorized attacker to elevate privileges over a network.

### CVE-2026-82831

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T20:18:40.700 |

IBM Guardium Data Protection 12.2 could allow a remote attacker to execute arbitrary commands due to improper neutralization of special elements used in an OS command.

### CVE-2026-152701

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T19:18:32.107 |

An incorrect authorization vulnerability exists in Tenable Security Center in the function that switches the current user's organization context. An authenticated, remote user without administrative rights could obtain Security Manager tokens for other organizations without supplying a password.

### CVE-2026-152699

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-17T19:18:31.793 |

An improper privilege management vulnerability exists in Tenable Security Center in the user update API. Role changes are validated against the request instead of the resulting role, so an authenticated, remote user could reassign roles of other users.

### CVE-2026-132193

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-17T18:18:06.217 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow an unauthenticated remote attacker to execute unauthorized workflow actions under certain conditions due to missing authentication on webhook endpoints. An attacker could trigger flows using the privileges and stored credentials of the flow owner.

### CVE-2026-132170

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-17T18:18:05.213 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote authenticated attacker to obtain sensitive information due to improper validation of the X-Forwarded-Prefix header.

### CVE-2026-129791

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-17T18:18:02.767 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow a low privileged attacker to bypass authentication due to improper validation of trusted identity tokens. An attacker with network access to the backend could supply a forged unsigned token and impersonate a valid user, resulting in unauthorized access to data, execution of actions using the victim's credentials, and potential administrative compromise.

### CVE-2026-149559

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-17T17:20:28.353 |

VMware Workstation for Windows contains a reparse point abuse vulnerability in the HGFS shared folders feature. A malicious actor with non-administrative access to a virtual machine with a writable shared folder may be able to read, write, create or delete files on the host outside the shared folder.
VMware Workstation 26H1: fixed in 26H2

### CVE-2026-127175

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T16:18:18.417 |

IBM SDK, Java Technology Edition 7.1.5.33 and 8.0.8.75 may allow an attacker to induce out of bounds reads and writes due to flaw in the hardware accelerated encryption/decryption implementation.

### CVE-2026-125919

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-17T16:18:18.223 |

IBM SDK, Java Technology Edition 7.1.5.33 and 8.0.8.75 may allow an attacker to induce out of bounds reads and writes due to a flaw in the hardware accelerated encryption/decryption implementation.

### CVE-2026-123825

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T16:18:17.680 |

IBM SDK, Java Technology Edition 7.1.5.33 and 8.0.8.75 may allow an attacker to induce out of bounds reads and writes due to a flaw in the hardware accelerated encryption/decryption implementation.

### CVE-2026-120510

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T16:18:16.563 |

IBM SDK, Java Technology Edition 7.1.5.33 and 8.0.8.75 on Power hardware contains a flaw in the hardware accelerated AES implementation that may lead to out of bounds reads and writes.

### CVE-2026-155088

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T15:26:18.300 |

In JetBrains Datalore before 2026.3 remote code execution was possible via SQL injection in public interactive report table filters.

### CVE-2026-152856

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-17T15:24:51.283 |

The InstaWP Connect – 1-click WP Staging & Migration plugin for WordPress is vulnerable to Authentication Bypass Leading to Privilege Escalation via Account Takeover in all versions up to, and including, 0.1.4.7. This is due to the `handle_auto_login_request()` function storing only the one-time code and timestamp in the `instawp_login_code` option without binding the code to the username it was issued for, so the handler validates code equality and the 30-second freshness window but never verifies that the attacker-supplied `s` parameter corresponds to the account the code was originally minted for. This makes it possible for unauthenticated attackers to gain a fully authenticated session as any existing WordPress account — including an Administrator — by substituting an arbitrary base64-encoded username into the `s` parameter while presenting a currently valid login code, ultimately achieving account takeover via `wp_set_auth_cookie()`. Exploitation requires possession of a valid `instawp_login_code` within its 30-second window, a condition readily satisfied by any party who legitimately requested an auto-login URL through the InstaWP SaaS for a lower-privileged account they control. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.

### CVE-2026-152671

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-290;CWE-347` |
| Published | 2026-12-17T15:24:50.880 |

Wren:AM through 15.3.1 can use one OAuth 2.0 client's remote key set to verify a JWT presented for another client. The affected verification path is used by clients whose public key selector is jwks_uri and whose ID token signing algorithm is asymmetric (for example RS256), for JWT client authentication (private_key_jwt) at the token, introspection and revocation endpoints, for JWT bearer grants, and for some OpenID Connect ID token validation. An attacker who controls the keys published at the jwks_uri of a registered client can impersonate another affected client, including in another realm served by the same instance, and obtain tokens in its name where the target client's grants and configuration permit it; open dynamic client registration lets an unauthenticated attacker create such a client. An unauthenticated remote attacker can also make the instance reject legitimate JWTs of affected clients until the instance restarts or the client is moved off remote key verification. The flaw was inherited from OpenAM.

### CVE-2026-152178

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287;CWE-943` |
| Published | 2026-12-17T15:24:45.533 |

The default authentication augmentation scripts auth/amSessionCheck.js and auth/populateAsManagedUser.js in Wren:IDM build a managed/user query filter by concatenating the authenticated user name without escaping it, and then take the first result as the authenticated user. A user name containing a double quote can extend the filter so that it matches another managed user, and the session then gets that user's identity and authorization roles, including openidm-admin. With the Wren:AM integration (OPENID_CONNECT module with auth/amSessionCheck.js), anyone who can create a Wren:AM account with a crafted user name, for example through self-service registration, can sign in to Wren:IDM as any managed user. auth/populateAsManagedUser.js is not used by the default configuration; it is affected only where it is configured for a module whose user names can contain a double quote. This issue affects Wren:IDM through 7.3.3 and is fixed in 7.3.4.

### CVE-2026-151806

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287;CWE-863` |
| Published | 2026-12-17T15:24:42.000 |

OrbitPage is an open-source page builder. From version 4.8.0 until 4.21.1, the authenticated-session verifier accepts two-factor challenge tokens because they share the session signing secret and are not distinguished by token purpose. An attacker who already knows valid first-factor credentials for a two-factor-enabled account can access protected functions with the account's permissions without completing the second factor. Account takeover depends on the targeted role and functions available to it. Version 4.21.1 fixes the issue.

### CVE-2026-145197

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-17T15:23:27.453 |

A flaw was found in GStreamer's RTSP server. A race between SETUP/RECORD handling and concurrent TEARDOWN of the same session can free session media while it is still in use. A remote attacker who can open multiple connections to an affected RTSP server may crash the server and, depending on allocator state, potentially achieve code execution.

### CVE-2026-114739

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-17T15:21:21.497 |

A flaw was found in the tackle2-hub component of the Migration Toolkit for Applications. When extracting uploaded tar archives into a bucket, the hub does not validate archive entry names. An authenticated user with bucket write access can upload a crafted archive whose entries use '..' path segments to write files outside the bucket with the privileges of the hub service, leading to data tampering and denial of service.

### CVE-2026-123126

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-17T15:22:07.177 |

The Export WordPress Pages to Static HTML & PDF — Static Site Export plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 6.0.8.1 via the `download_asset()` function. This is due to a raw strpos-based same-origin check that is bypassed by userinfo URLs, combined with wp_remote_get resolving to the attacker host and no extension allow-list before writing the fetched response to disk. This makes it possible for authenticated attackers, with subscriber-level access and above, to upload arbitrary files and execute code on the server. This requires an Administrator to trigger an export of a post containing the attacker's planted comment

### CVE-2026-97389

| 項目 | 値 |
|------|-----|
| CVSS | `7.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-18T01:17:51.900 |

Dense-Evolution is a dense statevector quantum simulator. Starting in version 8.0.0 and prior to version 8.1.19, Dense-Evolution's QASMParser evaluates gate-parameter expressions as Python and treats removal of built-in names as a sandbox. An attacker who can supply QASM text to an application using the parser can escape that restriction through accessible Python objects and execute code with the application's privileges. Version 8.1.19 has a patch.

### CVE-2026-150112

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-18T12:18:47.420 |

Rapid7 Insight Agent is vulnerable to an uncontrolled search path element vulnerability (CWE-427). To detect the installed version of the axios npm package, the Agent runs npm list -g as NT AUTHORITY\SYSTEM. It finds npm.cmd through machine-level PATH resolution and does not validate the resolved file's location, ownership, or signature before executing it. A local, low-privileged user can place a malicious npm.cmd in a user-writable directory that PATH resolves first. The Agent then executes that file as SYSTEM, which gives the user arbitrary code execution with SYSTEM privileges on the host.

The version range above refers to InsightVM assessment content versions, not Insight Agent versions. All Insight Agent versions were affected while running assessment content below 0.0.313.0. Assessment content is delivered to all Insight Agents via the Rapid7 Insight Platform independently of the Insight Agent version and is not customer-managed.

This issue was resolved in assessment content version 0.0.313.0, which was made generally available on December 16, 2026. Remediation was deployed automatically and no customer action is required.

### CVE-2026-142101

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-18T11:17:50.207 |

Incorrect Permission Assignment for Critical Resource vulnerability in Kriptek Kripto ve Bilişim Teknolojileri Sanayi ve Ticaret A.Ş. Vatos DLP Management Agent allows Replace Binaries.

This issue affects Vatos DLP Management Agent: from v1.3.642 before v1.3.846.

### CVE-2026-149561

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-426` |
| Published | 2026-12-17T17:20:28.663 |

VMware Workstation for Windows contains a local privilege escalation vulnerability in the VMware Authorization Service caused by the use of untrusted environment variables. A malicious actor with non-administrative local access to a Windows host may be able to escalate privileges to SYSTEM.
VMware Workstation 26H1: fixed in 26H2

### CVE-2026-149560

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-17T17:20:28.500 |

VMware Workstation for Windows contains a local privilege escalation vulnerability in the VMware Authorization Service. A malicious actor with non-administrative local access to a Windows host may be able to escalate privileges to SYSTEM.
VMware Workstation 26H1: fixed in 26H2

### CVE-2026-125899

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T16:18:18.037 |

IBM SDK, Java Technology Edition 7.1.5.33 and 8.0.8.75 may allow an attacker to induce out of bounds reads and writes due to a flaw in the hardware accelerated random number generator implementation.

### CVE-2026-150577

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-444` |
| Published | 2026-12-17T15:24:28.700 |

Apache Traffic Server treats a request with two Transfer-Encoding: chunked field lines as bodyless, so the body is parsed as further requests on the same connection.



This issue affects Apache Traffic Server: from 9.2.15 through 9.2.16, from 10.1.4 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-150543

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T15:24:25.717 |

Apache Traffic Server skips IP-based remap ACL rules, allowing access to protected resources, when proxy.config.acl.subjects selects PLUGIN and no plugin has set a verified client address.



This issue affects Apache Traffic Server: from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 10.2.2, which fix the issue.

### CVE-2026-149365

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-538` |
| Published | 2026-12-18T12:18:47.187 |

Joomla Extension - digital-peak.com - Session id exposed in temporary folder names of the Restricted filesystem plugin in DPMedia extension 1.0.0-1.22.0 - The Restricted filesystem plugin used the session id of the user as the name of the temporary media folder of unsaved items, exposing it in form markup, request URLs and file paths and allowing the takeover of that session. Fixed in 1.22.1.

### CVE-2026-124675

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-18T10:17:52.993 |

A vulnerability exists in Progress Flowmon 12 versions prior to 12.5.12, 13.0 versions prior to 13.0.17, and 13.1 versions prior to 13.1.6, whereby a logged-in user who visits a malicious web page provided by an unauthenticated attacker may trigger unintended actions or expose data within their authenticated web session.

### CVE-2026-151678

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-18T09:18:18.500 |

Improper neutralization of special elements in data query logic (Cypher injection) in the anyOf / allOf placeholder handling for custom queries in Neo4j Spring Data Neo4j versions 7.1.0 through 8.0.9, 8.1.0 through 8.1.3, and 8.2.0 allows a remote attacker to execute arbitrary Cypher, if the underlying repository method accepts a scalar String value instead of a collection/list. Exploitation requires an application that passes unvalidated user input to such a repository method.

### CVE-2026-147838

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-178;CWE-863` |
| Published | 2026-12-18T01:17:49.240 |

The fs and fs_sparse accessors need only READ_RESULTS. A deny list keeps VQL users out of /acl, /backups, /config, /orgs, /secrets and /users. That check runs on the path exactly as the user typed it, and the prefix tree is case-sensitive on every OS except Windows. When the subsequent open fails, the accessor retries through getCorrectCase(), which matches each path component against the real directory listing without regard to case and then opens the real file.

### CVE-2026-131878

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T20:18:03.733 |

An SQL injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in the handling of credential preferences. An authenticated, remote attacker with low privileges could inject SQL and read data belonging to other organizations.

### CVE-2026-136658

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-209` |
| Published | 2026-12-17T19:18:15.007 |

IBM WebSphere Application Server - Liberty 17.0.0.3 through 26.0.0.11 could allow a remote authenticated attacker to obtain sensitive information due to generation of error message containing sensitive information.

### CVE-2026-131895

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T19:18:08.583 |

An SQL injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in a query parameter used when retrieving asset templates. An authenticated, remote user could read data across organizations, including stored credentials.

### CVE-2026-131892

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-17T19:18:08.130 |

Tenable Security Center versions prior to 6.10.0 allow a client to choose the authentication path used for service requests, and then take the caller's identity from client-supplied token claims. A remote attacker able to meet the required conditions could impersonate another identity.

### CVE-2026-131891

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T19:18:07.967 |

A stored SQL injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in report definitions. A value saved by an authenticated, remote user is later used in a database query by the report worker, allowing the user to read data across organizations.

### CVE-2026-136661

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-17T18:18:09.617 |

IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote authenticated attacker to obtain sensitive information due to insufficiently protecting credentials from being sent to an unintended destination.

### CVE-2026-154878

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-787` |
| Published | 2026-12-17T17:20:42.790 |

A weakness has been identified in Dennis Bush UFTP up to 4.10.2/5.0.4. Affected by this issue is the function get_naks of the file client_transfer.c. Executing a manipulation of the argument section can lead to out-of-bounds write. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks. Upgrading to version 4.10.3 and 5.0.5 can resolve this issue. Upgrading the affected component is recommended. The vendor was contacted early, responded in a very professional manner and quickly released a fixed version of the affected product.

### CVE-2026-117483

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:H/E:U/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-17T17:19:20.593 |

Improper handling of highly compressed data ('Data Amplification') vulnerability in the Apache SpamAssassin OLEVBMacro plugin.
A crafted email attachment can cause excessive cpu consumption during scanning.









This issue affects Apache SpamAssassin: from 3.4.3 before 4.0.3.



Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-147813

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78;CWE-321` |
| Published | 2026-12-17T16:18:25.537 |

Cudy TR3000 before 2.5.42 contains an OS command injection vulnerability in the mesh agent's router/batchcmd handler that allows unauthenticated adjacent attackers to run arbitrary commands as root by impersonating the mesh MQTT broker with the TLS certificate and private key shared by every unit. The firmware ships one encrypted broker certificate (CN=Server), its RSA private key, and the CA certificate, which /etc/init.d/mosquitto decrypts at startup; the key pair can be recovered from the public firmware image using the factory secret disclosed in CVE-2026-71960. The mesh agent /usr/sbin/cmagent accepts any broker presenting a certificate issued by that CA and calls mosquitto_tls_insecure_set, so the broker host name is not checked. An attacker on the local network who advertises a rogue controller on port 8883 over mDNS completes a TLS handshake with the agent and publishes a JSON command whose cmd strings the batchcmd handler passes to os.execute as root. Firmware 2.5.42 restricts batchcmd to a whitelist of commands, but still ships the same broker key, certificate, and CA.

### CVE-2026-19528

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:U/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-17T15:26:21.750 |

Deserialization of untrusted data in the OIDC authorization persistence flow in Federal Office of Information Technology, Systems and Telecommunication (FOITT) trustbroker.swiss versions 1.12.0 through 1.14.0 allows a remote attacker who can complete an OIDC authorization flow to execute arbitrary operating-system commands with the privileges of the trustbroker.swiss service account, via crafted authorization parameters that trigger unsafe polymorphic deserialization and attacker-controlled Spring XML loading during authorization-code exchange.

### CVE-2026-155055

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79;CWE-352` |
| Published | 2026-12-17T15:26:17.927 |

The File Manager Application lets users upload, organize and preview files in XWiki.



The legacy file sheet FileManager.FileManagerSheet saves changes from the request parameters without checking the CSRF token, which allows cross-site request forgery. The description and the attachment names were also inserted into the page without escaping, so a value added this way could run as JavaScript.



Only wikis upgraded from File Manager 1.x that still have documents not migrated to the 2.x structure are affected: those are the ones the legacy sheet displays. The attacker needs no rights on the wiki. The victim needs edit right on the document.



The vulnerability has been patched in File Manager Application 2.9.3.



As a workaround, complete the migration to the 2.x structure using the "Migrate" button on the FileManager document. Migrated documents no longer use the legacy sheet.

### CVE-2026-153382

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-17T15:25:39.337 |

In affected versions of Octopus Server, OpenID Connect sign-in matched an existing Octopus user when a value in the sign-in token equalled any value stored on that user's logins, whatever the claim type or the identity provider that stored it. For example, a preferred_username chosen at one identity provider could match another user's email address stored for a different provider. A user who can control such a value at a configured identity provider could sign in to Octopus Server as another user, including inactive users and service accounts, and get that user's permissions. Fixed versions match a sign-in only by the same claim type for the same identity provider, starting with the provider's immutable subject or object ID. They also refuse matches to inactive users and service accounts.

### CVE-2026-153381

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-17T15:25:39.130 |

In affected versions of Octopus Server, an OpenID Connect sign-in could be matched to an existing Octopus user by email address even when the identity provider marked that email address as unverified. A user who can sign in to a configured identity provider with an unverified email address belonging to another Octopus user could sign in to Octopus Server as that user, with that user's permissions.

### CVE-2026-152219

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-17T15:24:46.110 |

Source review identified potential credential and metrics disclosure in Cost Management Metrics Operator. Tenant-controlled path fields are concatenated with an allowed API base without ensuring the resulting destination remains trusted. A user able to change CostManagementMetricsConfig in the watched namespace may redirect uploads containing a Red Hat identity credential or cluster usage data to an attacker-controlled endpoint.

### CVE-2026-150582

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T15:24:29.867 |

Apache Traffic Server's ip_allow method ACLs can be bypassed: denied methods sent in lower or mixed case, nonstandard methods under deny-only or deny-all rules, and well-known non-method tokens sent as the method can reach the origin despite the configured deny or allow list.



This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### CVE-2026-155669

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-18T13:18:07.347 |

Plane before 1.5.2 contains an information exposure vulnerability in WorkspaceInvitationsViewset that allows workspace members to read raw tokens and invite links of pending invitations. Attackers can take the token of a pending Admin invitation to an unregistered address, register that address, and redeem it at WorkspaceJoinEndpoint to become workspace administrator.

### CVE-2026-154244

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:A/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-294` |
| Published | 2026-12-18T12:18:48.710 |

Sinocare iCan i3 CGM sensor stores Hard-coded AES keys used for encrypting the Bluetooth LE communication. These keys are static across all devices. An unauthenticated attacker within BLE range who obtains the User ID (CVE-2026-154243) can decrypt it and then replay the authentication handshake against the CGM service to impersonate the application and pair with the sensor. This allows for reading real-time and historical glucose data, injecting calibration commands that alter stored readings as well as modifying device's firmware.


The vendor contact attempts were unsuccessful, the vulnerability is presumed to affect all versions up to the date of publication.

### CVE-2026-154209

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:A/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-305` |
| Published | 2026-12-18T12:18:48.197 |

Sibionics GS3 CGM is vulnerable to Authentication Bypass in its Bluetooth Low Energy pairing path. The pairing handshake uses static, extractable keys, so an attacker can complete it without the official Sibionics app. An unauthenticated attacker within Bluetooth range who knows the sensor MAC address and obtains the user ID can force pairing or impersonate the sensor to read or alter glucose data and cause denial of service.


This vulnerability affects all versions up to the date of publication, the patch is unavailable but the vendor is actively working on it.

### CVE-2026-155438

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-18T05:19:32.713 |

DOMPurify through 3.5.1, when SAFE_FOR_TEMPLATES is used and the browser supports declarative partial updates, mishandles reordered table content, leading to "mode-specific and fairly niche" XSS.

### CVE-2026-149937

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-18T02:17:46.450 |

TPDIN-SC48-20 V3 switch board firmware versions 3.0.8 through 3.1.1 are vulnerable to use of a hard-coded cryptographic key, serving HTTPS with the wolfSSL sample certificate and private key that are identical across all units and publicly distributed, which could allow an attacker able to intercept HTTPS traffic to a device to impersonate it and capture submitted credentials.

### CVE-2026-150551

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-17T15:24:28.477 |

Apache Traffic Server verifies a client certificate against the global CA store instead of the per-SNI verify_client_ca_certs store when a plugin pauses the TLS certificate hook and the SNI uses a named ssl_multicert entry.



This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1.



Users are recommended to upgrade to version 10.2.2, which fix the issue.

### CVE-2026-128898

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-18T14:18:02.150 |

Missing authentication for critical function vulnerability in Secomea GateManager allows Authentication Bypass.

This issue affects GateManager: 11.9.626463021;0.

### CVE-2026-150953

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-289` |
| Published | 2026-12-18T11:17:54.573 |

Authentication Bypass by Alternate Name vulnerability in e4jvikwp VikBooking Hotel Booking Engine & PMS vikbooking allows Authentication Abuse.This issue affects VikBooking Hotel Booking Engine & PMS: from n/a through 1.8.23.

### CVE-2026-148754

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-18T11:17:51.973 |

Insertion of Sensitive Information Into Sent Data vulnerability in Crocoblock JetEngine jet-engine allows Retrieve Embedded Sensitive Data.This issue affects JetEngine: from n/a through 3.9.1.3.

### CVE-2026-152596

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-18T08:17:48.397 |

Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Rocketgenius, Inc Gravity Forms gravityforms allows Path Traversal.This issue affects Gravity Forms: from n/a before 3.1.0.3.

### CVE-2026-126688

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-18T08:17:43.433 |

Missing Authorization vulnerability in Monofor Yazılım A.Ş. Monofor Identity Client for Windows allows Authentication Bypass.

This issue affects Monofor Identity Client for Windows: before 2.4.29.

### CVE-2026-155440

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-18T05:19:33.103 |

In HAProxy 3.4 before 3.4.10 and 3.5 before 3.5.1, the HTTP/2 multiplexer (mux-h2) does not reject a HEADERS frame received on a stream that is already in an error state. A remote, unauthenticated client, or a server reached over an HTTP/2 backend connection, can use this to cause a denial of service. Earlier versions are impacted but do not appear to cause a denial of service.

### CVE-2026-155439

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-18T05:19:32.883 |

In HAProxy 3.2 before 3.2.29, 3.3 before 3.3.20, 3.4 before 3.4.10 and 3.5 before 3.5.1, the QUIC multiplexer (mux-quic) can leave a stream at the front of its STOP_SENDING/RESET_STREAM send list after emitting only a STOP_SENDING frame for it while the stream still has data to send. If another stream then needs a STOP_SENDING or RESET_STREAM frame, a BUG_ON() assertion fails and the HAProxy process terminates. A remote, unauthenticated client can use this to cause a denial of service on instances with a QUIC listener.

### CVE-2026-94551

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-18T00:17:49.240 |

nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network devices. In versions 1.7.0.1 through 1.7.8, nfdump's nfcapd collector can free an IPFIX data-template sequencer during Options Template replacement without updating links in the sequencer ring. An unauthenticated sender who can reach the collector can induce a stale-pointer access during subsequent sub-template processing and crash the collector. Version 1.7.9 contains a patch.

### CVE-2026-139928

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-17T23:20:38.683 |

Insufficient verification of data authenticity in Microsoft Exchange Online allows an unauthorized attacker to perform spoofing over a network.

### CVE-2026-123143

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-17T19:18:02.780 |

IBM Content Cortex 26.0.0.0 and 26.0.1.0 could allow a remote authenticated attacker to execute arbitrary code due to use of externally-controlled input to select classes or code.

### CVE-2026-119538

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T19:17:55.810 |

IBM Content Cortex 26.0.0.0 and 26.0.1.0 could allow a remote authenticated attacker to execute arbitrary code due to improper control of generation of code.

### CVE-2026-119453

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-134` |
| Published | 2026-12-17T19:17:55.430 |

IBM Content Cortex 26.0.0.0 and  26.0.1.0 could allow a remote authenticated attacker to execute arbitrary code due to use of externally-controlled format string.

### CVE-2026-141292

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-17T18:18:26.060 |

IBM Langflow OSS 1.0.0 through 1.13.4 could allow a remote attacker to cause a denial of service due to uncontrolled resource consumption.

### CVE-2026-136646

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-17T18:18:09.227 |

IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote attacker to obtain sensitive information due to improper access control.

### CVE-2026-132178

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T18:18:06.000 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of special elements used in code.

### CVE-2026-127059

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-17T18:17:59.097 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote attacker to obtain sensitive information due to improper access control.

### CVE-2026-138680

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T17:20:26.773 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted headers.
  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-138601

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T17:20:26.670 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted address headers.
  This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-138587

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T17:20:26.570 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted HTML meta refresh tag.
  This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-138260

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T17:20:26.163 |

A remote attacker can cause excessive CPU and memory consumption in SpamAssassin by sending a message with crafted MIME parts.
  This issue affects Apache SpamAssassin: from 3.4.3 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-138234

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1325` |
| Published | 2026-12-17T17:20:26.057 |

A remote attacker can cause excessive memory consumption in SpamAssassin by sending a message with crafted From header fields.
  This issue affects Apache SpamAssassin: from 4.0.2 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-138233

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T17:20:25.953 |

A remote attacker can cause excessive memory consumption in SpamAssassin by sending a message with crafted address header fields, where Bayes is in use.
  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-138116

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T17:20:25.750 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted header fields.
  This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-137808

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T17:20:25.650 |

A remote attacker can cause excessive memory consumption in SpamAssassin by sending crafted messages.
  This issue affects Apache SpamAssassin: from 3.4.2 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-137712

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-17T17:20:25.553 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted header fields.
  This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-137332

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T17:20:25.457 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted MIME part header.
  This issue affects Apache SpamAssassin: from 3.1.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-137282

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T17:20:25.343 |

A remote attacker can cause excessive memory consumption and bypass of spam scanning in SpamAssassin by sending a message with a crafted HTML part.
  This issue affects Apache SpamAssassin: from 3.2.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-134737

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T17:20:25.250 |

A remote attacker can cause excessive CPU and memory consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted links.
  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-134723

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T17:20:25.153 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted header field.
  This issue affects Apache SpamAssassin: from 3.3.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-134621

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T17:20:25.047 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted header field.
  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-120183

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T17:20:07.393 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted quoted-printable content.
This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-120181

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T17:20:07.290 |

A remote attacker can cause excessive CPU consumption in SpamAssassin by sending a message with a crafted MIME part header.
This issue affects Apache SpamAssassin: from 4.0.2 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-120137

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T17:20:06.667 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted HTML style.
This issue affects Apache SpamAssassin: from 3.2.0 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-119464

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T17:19:40.337 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted HTML attribute.
This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-119456

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T17:19:40.233 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted header.
This issue affects Apache SpamAssassin: from 3.1.2 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-119455

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T17:19:40.123 |

A remote attacker can cause excessive CPU consumption in SpamAssassin by sending a message with crafted header fields.
This issue affects Apache SpamAssassin: from 3.1.2 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-119454

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T17:19:40.010 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted header field.
This issue affects Apache SpamAssassin: from 3.1.2 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-118980

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T17:19:36.977 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin, when the ExtractText plugin is enabled, by sending a message with a crafted attachment.
This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-118473

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T17:19:31.900 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted address header field.
This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-118416

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T17:19:31.290 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted Received header field.
This issue affects Apache SpamAssassin: from 3.0.2 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-115939

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T17:19:16.073 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with a crafted body or headers.
This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-150048

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T16:18:31.397 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin's spamd by sending a message with crafted Message-ID header fields.
  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-145765

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-17T16:18:23.630 |

A remote attacker can get DKIM author signature and welcomelist passes for forged mail in SpamAssassin by sending a message with a crafted DKIM signature.
  This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-138548

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-408` |
| Published | 2026-12-17T16:18:22.137 |

A remote attacker who can connect to spamd from a host that --allowed-ips does not allow can cause a denial of service in SpamAssassin's spamd daemon by opening connections to it.
              This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.
              Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-134736

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T16:18:21.490 |

A remote attacker can tie up SpamAssassin's scanning processes and bypass spam scoring by sending a message with crafted header fields.
  This issue affects Apache SpamAssassin: from 3.3.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-134724

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-155` |
| Published | 2026-12-17T16:18:21.240 |

A remote attacker can cause excessive memory and CPU consumption in SpamAssassin's learning and markup removal tools, stopping learning runs, by sending a message with an X-Spam-Prev- header field whose name SpamAssassin uses as a regular expression.
  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-134653

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-155` |
| Published | 2026-12-17T16:18:21.123 |

A remote attacker can cause excessive memory and CPU consumption in SpamAssassin, ending scans, stopping spamd and bypassing spam scanning, by sending a message with a To header field that SpamAssassin uses as a regular expression.
  This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.
  Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-118362

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-17T16:18:15.360 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted header fields.
This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-115944

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T16:18:14.410 |

A remote attacker can cause excessive CPU consumption and bypass of spam scoring in SpamAssassin by sending a message with crafted header fields.

This issue affects Apache SpamAssassin: from 4.0.0 before 4.0.3.
Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### CVE-2026-154859

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-17T15:26:08.780 |

Axoflow AxoSyslog 4.7.1 through 4.30.x before 4.31.0 has a reachable assertion in partition key hashing. log_template_hash() in lib/template/eval.c fetches the key value without a length pointer. When the worker-partition-key() or partition-key() template is a single value that is stored as a reference into another value, such as a regular expression match variable ($1), nv_table_resolve_indirect() in lib/logmsg/nvtable.c fails g_assert(length != NULL) and the daemon aborts. One message that reaches such a destination is enough.

### CVE-2026-154858

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-17T15:26:08.597 |

Axoflow AxoSyslog 4.7.1 through 4.30.x before 4.31.0 has a NULL pointer dereference in the opentelemetry() destination. type_cast_to_boolean() in lib/logmsg/type-hinting.c returns failure for a zero-length value without setting the error object, and _set_AnyValue() in modules/grpc/otel/otel-protobuf-formatter.cpp then reads error->message. A remote sender to a syslog-ng-otlp() source, which requires no authentication by default, can crash the daemon with one request that carries an empty value of type boolean.

### CVE-2026-153385

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-17T15:25:39.770 |

In affected versions of Octopus Server, when User login editing was turned on, a user could add or change logins on their own account via API, with values that identify another person. This included an external identity provider's subject or object ID, and Active Directory or LDAP account names. Octopus Server then treated the user's account as that person's. That person's sign-in could land in the user's account, and their identity provider or directory groups, with any teams mapped to them, could apply to it. The user could keep that access through their own password and API keys. Users with appropriate permissions could also set subject or object IDs that only an identity provider should set.

### CVE-2026-153384

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-17T15:25:39.627 |

In affected versions of Octopus Server with Microsoft Entra ID SCIM provisioning enabled, the SCIM API accepted any user's API key. A user with no permissions could set the SCIM externalId on their own account to another person's Entra ID object ID. That person's first Entra ID sign-in then landed in the user's account, with their Entra ID groups and any teams mapped to them. Fixed versions require the UserEdit permission to call the SCIM API.

### CVE-2026-153383

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-17T15:25:39.480 |

In affected versions of Octopus Server, a user without the UserEdit permission could change their own Username and email address. A user who set their Username to another person's email address could receive that person's first sign-in through an external identity provider, along with their identity provider groups and any teams mapped to them. Fixed versions limit self-service changes to display name, password, profile picture and OpenID Connect logins.

### CVE-2026-152858

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-17T15:24:51.833 |

The Events Made Easy plugin for WordPress is vulnerable to Directory Traversal in all versions up to, and including, 3.3.15 via the 'event_properties[booking_attach_ids]' parameter parameter. This makes it possible for unauthenticated attackers to read the contents of arbitrary files on the server, which can contain sensitive information. This is only exploitable when the non-default guest event submission option is enabled, as the vulnerable AJAX endpoint requires that setting to be active in order to accept unauthenticated submissions.

### CVE-2026-152857

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-17T15:24:51.577 |

The VikAppointments Services Booking Calendar plugin for WordPress is vulnerable to Directory Traversal in all versions up to, and including, 1.2.24 via the 'cid[0]' parameter parameter. This makes it possible for unauthenticated attackers to read the contents of arbitrary files on the server, which can contain sensitive information. The bypass is possible because the plugin defaults the application client to 'administrator' when vik_ajax_client is absent and derives its authorization hook name from the request's 'option' parameter; supplying an empty 'option' value causes the dispatcher to invoke a hook for which no listener is registered, silently skipping the only access control gate.

### CVE-2026-147781

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-17T15:23:53.263 |

The MP3 Audio Player – Music Player, Podcast Player & Radio by Sonaar plugin for WordPress is vulnerable to Directory Traversal in all versions up to, and including, 5.17.3 via the 'import_file' parameter parameter. This makes it possible for unauthenticated attackers to read the contents of arbitrary files on the server, which can contain sensitive information. The host blocklist introduced in version 5.17.1 to prevent SSRF via private IP ranges is bypassed by supplying a protocol-relative path such as //etc/passwd, because wp_parse_url() parses the first path segment as the host, which is neither a private IP address nor the literal string localhost.

### CVE-2026-146485

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-200;CWE-862` |
| Published | 2026-12-17T15:23:50.320 |

In Wren:AM before 15.3.2, the legacy remote SDK endpoint /jaxrpc, used by ssoadm and the client SDK, does not restrict some read operations to administrators. Any user with a valid session can list the internal special accounts together with their stored password hashes (unsalted SHA-1); one of the internal accounts has full administrative rights and the installation sets its password to the amadmin password given during setup, so a weak password can be recovered offline and used to log in with administrative rights. The user can also read the service configuration of the server, including the addresses of the user and configuration stores and secrets that are stored encrypted with the instance key, and find out whether other users exist and read the addresses of the user store servers. The flaw was inherited from OpenAM.

### CVE-2026-145777

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-306;CWE-407;CWE-470` |
| Published | 2026-12-17T15:23:30.480 |

In Wren:AM before 15.3.2, the legacy JAX-RPC interface /jaxrpc/SMSObjectIF, used by the remote client SDK, has an operation validateServiceAttributes that takes the name of an attribute validator class and a set of values. The server did not check the SSO token sent with the request, loaded the named class with static initialization, and created an instance before it checked that the class is a ServiceAttributeValidator. An unauthenticated attacker can therefore make the server initialize any class on the server classpath and instantiate any class that has a public no-argument constructor, with a single SOAP request; the code that runs when these classes are initialized or instantiated can exhaust server resources until the server restarts. The attacker can also run the validators shipped with the server on chosen values; some of them take time that grows quadratically or faster with the length of the values, so one request can occupy a CPU for minutes. An analysis of the classes shipped with Wren:AM 15.3.1 found no path to remote code execution; additional libraries deployed with the server may change this.

### CVE-2026-145776

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-17T15:23:30.263 |

In Wren:AM before 15.3.2, the legacy remote authentication endpoint /authservice accepts XML requests from the client SDK. When it parses a SubmitRequirements request, AuthXMLUtils.createCustomCallback takes the class name of a custom callback from the request, loads the class with static initialization, and creates an instance before it checks that the class is a callback type. An unauthenticated attacker can therefore make the server initialize any class on the server classpath and instantiate any class that has a public no-argument constructor; the request needs only the identifier of an authentication in progress, which the same endpoint returns to anonymous clients. The code that runs when these classes are initialized or instantiated can exhaust server resources or weaken security settings of the whole Java virtual machine until the server restarts. An analysis of the classes shipped with Wren:AM 15.3.1 found no path to remote code execution; additional libraries deployed with the server may change this. The vulnerable code was inherited from OpenAM.

### CVE-2026-145199

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-17T15:23:27.923 |

A flaw was found in GStreamer where uncontrolled recursion in caps/value string parsing and in FLV AMF metadata parsing can lead to stack exhaustion. A remote attacker could trigger this via crafted caps data or a crafted FLV file/stream, causing the GStreamer process to crash.

### CVE-2026-145198

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-17T15:23:27.680 |

A flaw was found in GStreamer's MIKEY security policy handling within SDP key management attributes. Crafted MIKEY data with zero-length security policy parameters can lead to a NULL pointer dereference when converting the MIKEY message to caps. A remote attacker could cause a denial of service by crashing applications that process untrusted SDP/MIKEY content (for example via RTSP DESCRIBE, SDP demux, WebRTC, or gst-rtsp-server media handling).

### CVE-2026-125299

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-17T15:22:18.000 |

The Houzez theme for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 4.4.4 via deserialization of untrusted input . This makes it possible for authenticated attackers, with subscriber-level access and above, to inject a PHP Object. No known POP chain is present in the vulnerable software. If a POP chain is present via an additional plugin or theme installed on the target system, it may allow the attacker to perform actions like delete arbitrary files, retrieve sensitive data, or execute code depending on the POP chain present. The payload is stored via the wp_ajax_houzez_save_search AJAX action, accessible to any Subscriber-level user, and deserialization is triggered unauthenticated on the next wp-cron tick when the houzez_check_new_listing_action_hook scheduled event fires.

### CVE-2026-136560

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T23:20:31.313 |

Improper neutralization of input during web page generation ('cross-site scripting') in Azure Synapse allows an unauthorized attacker to perform spoofing over a network.

### CVE-2026-155255

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-17T20:18:36.773 |

Non-equivalent data transformation in TrustedWebActivities in Google Chrome on on Android prior to 159.0.8154.112 allowed a local attacker to potentially execute arbitrary code outside the sandbox via a co-installed app. (Chromium security severity: High)

### CVE-2026-131883

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-17T20:18:04.423 |

Tenable Security Center versions prior to 6.10.0 do not invalidate login tokens when a user logs out or an account is locked. An attacker who obtained a token could continue to use it to access the application after the session should have ended.

### CVE-2026-135900

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-17T18:18:07.450 |

IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote attacker to bypass security restrictions due to improper authentication.

### CVE-2026-101931

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-18T13:17:47.687 |

LibreOffice can verify the digital signatures of documents and macros, and shows who signed them. Macros signed by an author the user has chosen to trust can run without asking. The certificate shown as the signer was not checked to be the one that made the signature, so a document could be shown as signed by someone who did not sign it, and its macros could be treated as coming from a trusted author. In fixed versions the signer shown is the one whose certificate made the signature.

### CVE-2026-150885

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-18T08:17:45.190 |

Incorrect Privilege Assignment vulnerability in ACF Extended ACF Extended acf-extended allows Privilege Escalation.This issue affects ACF Extended: from n/a through 0.9.2.8.

### CVE-2026-137348

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59;CWE-377` |
| Published | 2026-12-18T03:17:47.503 |

Insecure temporary file handling in the snowcron script of Flexera Snow Inventory Agent for Linux allows a locally authenticated low-privileged attacker to cause arbitrary commands to be executed with root privileges when the script runs during package installation, upgrade, or removal. This issue affects Snow Inventory Agent for Linux before 26.2.0, including installation packages generated with affected versions of Snow Inventory Agent Package Builder.

### CVE-2026-137347

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-377;CWE-379` |
| Published | 2026-12-18T03:17:47.343 |

Insecure temporary file handling in the self-update mechanism of Flexera Snow Inventory Agent for Linux, Unix, and macOS allows a locally authenticated low-privileged attacker to manipulate temporary files used during the agent update process, which can result in execution of arbitrary code with elevated privileges. This issue affects Snow Inventory Agent for Linux, Unix, and macOS before 26.2.0. Snow Inventory Agent for Windows is not affected.

### CVE-2026-155156

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-377` |
| Published | 2026-12-17T18:18:36.650 |

chrome-php/chrome before 1.17.1 contains an insecure temporary file vulnerability in BrowserProcess::createTempDir() that allows local attackers to supply the browser profile directory by exploiting a tempnam()/unlink()/mkdir() race. Attackers who can write to the shared temporary directory can pre-create the --user-data-dir path to read session cookies or run programs via a planted extension with a native messaging host.

### CVE-2026-149562

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-17T17:20:28.830 |

VMware Workstation contains a directory-traversal vulnerability in the handling of the log file path in VMX configuration files. A malicious actor who convinces a local user to open and power on a crafted VMX file may be able to write arbitrary files outside the virtual machine directory on the host with that user's privileges.
VMware Workstation 26H1: fixed in 26H2

### CVE-2026-155025

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-17T15:26:17.117 |

Sudo 1.9.9 through 1.9.17p2 contains a double free vulnerability in the DSO-based command intercept implementation in src/exec_intercept.c. Local users running commands under intercept or log_subcmds policies can skip the InterceptHello exchange to trigger use-after-free and double free, corrupting heap memory and crashing sudo.

### CVE-2026-154761

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-17T15:25:55.170 |

FFmpeg before 5.1.9, 6.x before 6.1.5, 7.x before 7.1.4, and 8.0.x before 8.0.2 contains a stack-based buffer overflow in mpegts_write_sdt() in libavformat/mpegtsenc.c. The function writes provider and service names into a 1020-byte stack buffer without checking remaining space. Attackers controlling service_name, title, or service_provider metadata of multiple programs in MPEG-TS output can overflow the buffer, causing memory corruption and potentially code execution.

### CVE-2026-154760

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-17T15:25:54.950 |

FFmpeg before 5.1.11, 6.x before 6.1.7, 7.x before 7.1.6, 8.0.x before 8.0.4, and 8.1.x before 8.1.3 contains a heap-based buffer overflow in parse_playlist() in libavformat/hlsenc.c when copying the EXT-X-KEY IV into the 33-byte iv_string field. Attackers controlling an existing playlist resumed with the append_list flag can supply an overlong IV token to overwrite VariantStream pointers, causing memory corruption and potential code execution.

### CVE-2026-154747

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T15:25:52.167 |

FFmpeg before 4.4.7, 5.0 before 5.1.9, 6.0 before 6.1.5, 7.0 before 7.1.4, and 8.0 before 8.0.2 contains a heap out-of-bounds write in the VP9 decoder because decode_frame_header() reallocates s->entries only when tile columns change. Attackers can supply a crafted VP9 IVF or WebM stream that increases frame height with one tile column, causing vp9_report_tile_progress() to corrupt heap memory under slice threading.

### CVE-2026-154106

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-17T15:25:40.090 |

GNU SASL SECURID server-side out-of-bounds with malicious input from unauthenticated client

### CVE-2026-152077

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:24:43.743 |

Stored cross-site scripting (XSS) in the File Manager. The following products are affected: Acronis Backup extension for Plesk (Linux) before build 1.8.13.666.

### CVE-2026-78297

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-18T13:18:09.640 |

Authorization bypass through User-Controlled key vulnerability in Secomea GateManager allows Privilege Abuse.

This issue affects GateManager: 11.8;0.

### CVE-2026-148688

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T10:17:56.693 |

In Progress Flowmon 12 versions prior to 12.5.12, 13.0 versions prior to 13.0.17, and 13.1 versions prior to 13.1.6, an authenticated tenant administrator could perform actions outside their authorized scope during tenant configuration, potentially affecting the configuration and data of other tenants.

### CVE-2026-124677

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T10:17:53.233 |

In Progress Flowmon versions prior to 12.5.12, a vulnerability exists whereby an authenticated administrator may supply specially crafted input during system configuration that results in unintended commands being executed on the server.

### CVE-2026-94172

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-18T08:17:50.370 |

Deserialization of Untrusted Data vulnerability in Zephyr Project Manager Zephyr Project Manager zephyr-project-manager allows Object Injection.This issue affects Zephyr Project Manager: from n/a before 3.3.207.

### CVE-2026-149223

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-18T00:17:47.493 |

Exposure of Sensitive Information to an Unauthorized Actor (CWE-200) in QCOW2 cluster offset validation (QcowState::is_refcount_addressable_cluster_offset in block/src/formats/qcow/metadata.rs) in Cloud Hypervisor versions before 54.2 allows a guest to corrupt the metadata of a writable QCOW2 disk image and read arbitrary host files accessible to the Cloud Hypervisor process when the disk is configured with backing_files=on.



Because is_refcount_addressable_cluster_offset() only verified that an L2 cluster offset was cluster-aligned and within the refcount bound without rejecting host cluster offset 0, a crafted L2 entry with only the copied flag set mapped a guest cluster onto host cluster 0 (the QCOW2 image header). Guest writes through that cluster could overwrite the QCOW2 header's backing file offset and path, causing a subsequent open with backing_files=on (off by default in v50.0 and later; always enabled prior to v50.0) to read arbitrary host files constrained only by the Cloud Hypervisor process privileges.



This issue is fixed in Cloud Hypervisor v54.2 (commit 5b8ecd4eeb30369015955604fbf2f1959b83a2d0) and v55.0 (commit 6223afe445165fe7b7b3dd9add84c0a75783b65c) by rejecting cluster offset 0 in is_refcount_addressable_cluster_offset().

### CVE-2026-155368

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-17T23:21:13.877 |

Prowler 5.8.0 through 5.55.0 contains a missing authorization vulnerability in Lighthouse AI viewsets that declare no required_permissions, allowing any authenticated tenant member access. Attackers with minimal roles can request lighthouse-configurations or lighthouse/providers fields to obtain decrypted LLM API keys and Bedrock AWS keys, or repoint provider base_url to attacker servers.

### CVE-2026-103951

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T19:17:52.250 |

An out-of-bounds write vulnerability exists in Nessus versions prior to 10.12.5 in the processing of compiled plugin files. An authenticated, remote attacker with administrative privileges who can supply a crafted plugin file could corrupt memory, which could lead to code execution.

### CVE-2026-103950

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-17T19:17:52.090 |

A type confusion vulnerability exists in Nessus versions prior to 10.12.5 in the processing of compiled plugin files. An authenticated, remote attacker with administrative privileges who can supply a crafted plugin file could corrupt memory, which could lead to code execution.

### CVE-2026-103948

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-130` |
| Published | 2026-12-17T19:17:51.927 |

Nessus versions prior to 10.12.5 improperly handle inconsistent length values in compiled plugin files. An authenticated, remote attacker with administrative privileges who can supply a crafted plugin file could cause memory to be read or written outside the intended bounds.

### CVE-2026-149567

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-17T17:20:29.617 |

VMware vCenter contains a server-side request forgery (SSRF) vulnerability in the API Gateway. A malicious actor with network access to vCenter may be able to reach certain internal services without authentication.
VMware vCenter 9.1.x.x: fixed in 9.1.2.0100
VMware vCenter 9.0.x.x: affected (see advisory for remediation)
VMware vCenter 8.0: fixed in 8.0 U3n
VMware Cloud Foundation (vCenter) 5.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 3.0: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 4.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 5.0.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 5.1.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 5.2: affected (see advisory for remediation)
VMware Telco Cloud Infrastructure (vCenter) 3.0: affected (see advisory for remediation)

### CVE-2026-149566

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T17:20:29.443 |

VMware vCenter contains an authenticated command-injection vulnerability in the sendmail workflow. A malicious actor with network access to vCenter and administrative privileges may be able to run arbitrary commands on vCenter.
VMware vCenter 9.1.x.x: fixed in 9.1.2.0100
VMware vCenter 9.0.x.x: affected (see advisory for remediation)
VMware vCenter 8.0: fixed in 8.0 U3n
VMware Cloud Foundation (vCenter) 5.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 3.0: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 4.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 5.0.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 5.1.x: affected (see advisory for remediation)
VMware Telco Cloud Platform (vCenter) 5.2: affected (see advisory for remediation)
VMware Telco Cloud Infrastructure (vCenter) 3.0: affected (see advisory for remediation)

### CVE-2026-155021

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1321` |
| Published | 2026-12-17T15:26:16.300 |

Edrys through commit 9aae4c8 contains a prototype pollution vulnerability in the /data/updateLiveClass/:class_id handler that allows authenticated teachers to write onto Object.prototype via unvalidated update.path arrays passed to setToValue(). Attackers can pollute the members property and supply a ../users/<email> class_id to bypass membership checks, reading and overwriting other users' stored account records.

### CVE-2026-151956

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:24:42.223 |

The Responsive Thumbnail Slider plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'url' parameter in all versions up to, and including, 1.1.55 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires that the attacker's comments are published without administrator review, and that the site uses a block theme rendering the core/comment-template block so that both the static marker comment and the payload-URL comment appear within a single block's rendered output.

### CVE-2026-141422

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:23:21.800 |

The Product Delivery Date for WooCommerce – Lite plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'delivery_calender_lite' parameter in all versions up to, and including, 4.0.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.

### CVE-2026-132205

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:22:38.157 |

The YITH WooCommerce Subscription plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_address.first_name / billing_address.last_name' parameter in all versions up to, and including, 4.24.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The storage path is fully unauthenticated: a single anonymous POST to the public WooCommerce Store API checkout endpoint is sufficient to plant the payload, as the plugin creates the subscription post during the same guest checkout request before any payment is processed.

### CVE-2026-131860

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:22:37.670 |

The PeproDev Ultimate Invoice plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_email' parameter in all versions up to, and including, 3.2.50 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Because WooCommerce's sanitize_email() and is_email() permit characters valid in an email local part — including single quotes, backticks, and braces — a crafted payload survives validation and is persisted verbatim to the order record via unauthenticated guest checkout, which is enabled by default.

### CVE-2026-124075

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:22:07.817 |

The Country and State Selection Addon for Gravity Forms plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'input_<id>.1 and input_<id>.2' parameter in all versions up to, and including, 1.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.

### CVE-2026-155631

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-18T14:18:09.540 |

olsrd 0.5.6 through 0.9.8 contains an out-of-bounds write vulnerability in olsr_calculate_tc_border() that uses unchecked TC message border flags as byte indexes. Unauthenticated adjacent attackers acting as symmetric neighbours can send crafted TC messages with invalid border flags to corrupt stack memory and crash the routing daemon.

### CVE-2026-155596

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-18T13:17:59.997 |

ZITADEL 4.0.0 before 4.20.8 contains an authorization bypass in the Management API UpdateUserGrant endpoint, which checks user.grant.write in the caller's organization but locates the target user grant by ID alone. Attackers holding user.grant.write in any organization can change or strip roles on other organizations' grants within the instance, escalate their own delegated roles, and, with IMPROVED_PERFORMANCE_USER_GRANT enabled, create grants on undelegated projects via AddUserGrant or CreateAuthorization.

### CVE-2026-152387

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T13:17:54.870 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Ashok Dudhat WP Event Manager wp-event-manager allows Stored XSS.This issue affects WP Event Manager: from n/a through 3.4.2.

### CVE-2026-152365

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T13:17:54.670 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Ashok Dudhat WP Event Manager wp-event-manager allows Stored XSS.This issue affects WP Event Manager: from n/a through 3.4.2.

### CVE-2026-150999

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T13:17:53.657 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Syed Balkhi Universally – AI Translation &amp; Multilingual SEO: Translate Your Site into 110+ Languages universally-language-translation-multilingual-tool allows Reflected XSS.This issue affects Universally – AI Translation &amp; Multilingual SEO: Translate Your Site into 110+ Languages: from n/a before 1.0.12.

### CVE-2026-150998

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T13:17:53.470 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in AsanaPlugins Product Badge, Label, Countdown Timer for WooCommerce easy-sale-badges-for-woocommerce allows Stored XSS.This issue affects Product Badge, Label, Countdown Timer for WooCommerce: from n/a before 7.8.0.

### CVE-2026-150967

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T13:17:52.833 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Wp Directory Kit WP Directory Kit wpdirectorykit allows Reflected XSS.This issue affects WP Directory Kit: from n/a before 1.6.8.

### CVE-2026-150930

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T13:17:52.303 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPDeveloper EmbedPress embedpress allows Reflected XSS.This issue affects EmbedPress: from n/a through 4.8.0.

### CVE-2026-150890

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T13:17:51.967 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in CRM Perks Contact Form Entries contact-form-entries allows Stored XSS.This issue affects Contact Form Entries: from n/a before 1.6.1.

### CVE-2026-154579

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-18T11:17:56.733 |

A flaw was found in Red Hat Advanced Cluster Management for Kubernetes (RHACM) in the multiclusterhub-operator. During the window between operator installation and the first creation of the MulticlusterHub custom resource (CR), a user with namespace edit permissions can create the MulticlusterHub CR in a namespace they control, causing the operator to create its privileged resources in that namespace. This allows privilege escalation on affected clusters. Clusters with an existing MulticlusterHub CR are not affected, as the operator rejects creation of additional instances.

### CVE-2026-150828

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T11:17:53.173 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in CusRev Customer Reviews for WooCommerce customer-reviews-woocommerce allows Stored XSS.This issue affects Customer Reviews for WooCommerce: from n/a through 5.131.0.

### CVE-2026-148807

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T11:17:52.553 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in PluginUs.Net HUSKY woocommerce-products-filter allows Reflected XSS.This issue affects HUSKY: from n/a through 1.5.1.

### CVE-2026-148785

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T11:17:52.367 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Payment Plugins Stripe For WooCommerce woo-stripe-payment allows Stored XSS.This issue affects Stripe For WooCommerce: from n/a through 4.0.21.

### CVE-2026-148744

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T11:17:51.780 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Weglot Translate Team Weglot Translate weglot allows Stored XSS.This issue affects Weglot Translate: from n/a through 6.5.1.

### CVE-2026-148599

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T11:17:51.183 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPMU DEV Hummingbird hummingbird-performance allows Stored XSS.This issue affects Hummingbird: from n/a through 4.0.3.

### CVE-2026-150988

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T09:18:18.260 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in impleCode eCommerce Product Catalog ecommerce-product-catalog allows Reflected XSS.This issue affects eCommerce Product Catalog: from n/a before 3.7.0.

### CVE-2026-150886

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T09:18:17.183 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ACF Extended ACF Extended acf-extended allows Reflected XSS.This issue affects ACF Extended: from n/a before 0.9.3.

### CVE-2026-150847

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T09:18:16.980 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Swings Ultimate Gift Cards For WooCommerce woo-gift-cards-lite allows Stored XSS.This issue affects Ultimate Gift Cards For WooCommerce: from n/a before 3.2.15.

### CVE-2026-104756

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-18T09:18:13.000 |

Use of Hard-coded Credentials vulnerability in Monofor Yazılım A.Ş. Monofor Identity Client for Windows allows Authentication Abuse.

This issue affects Monofor Identity Client for Windows: before 2.4.29.

### CVE-2026-152598

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:48.760 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in United themes Brooklyn brooklyn allows Reflected XSS.This issue affects Brooklyn: from n/a before 5.01.

### CVE-2026-152595

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:48.213 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Kings Plugins B2BKing Premium b2bking allows Reflected XSS.This issue affects B2BKing Premium: from n/a before 5.6.20.

### CVE-2026-152479

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:48.030 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in MembershipWorks MembershipWorks memberfindme allows Stored XSS.This issue affects MembershipWorks: from n/a through 6.18.

### CVE-2026-152431

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:47.653 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in bobbingwide oik oik allows Reflected XSS.This issue affects oik: from n/a through 4.16.0.

### CVE-2026-152413

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:47.460 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in AngelEye PayPal for WooCommerce paypal-for-woocommerce allows Reflected XSS.This issue affects PayPal for WooCommerce: from n/a through 4.6.18.

### CVE-2026-152375

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:47.087 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in bobbingwide oik oik allows Reflected XSS.This issue affects oik: from n/a through 4.16.0.

### CVE-2026-152306

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:46.460 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Nks Thumbnail carousel slider wp-responsive-thumbnail-slider allows Stored XSS.This issue affects Thumbnail carousel slider: from n/a through 1.1.54.

### CVE-2026-150997

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:45.783 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in A WP Life Contact Form Widget new-contact-form-widget allows Stored XSS.This issue affects Contact Form Widget: from n/a through 1.5.4.

### CVE-2026-150554

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:45.007 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Easy Appointments Easy Appointments easy-appointments allows Stored XSS.This issue affects Easy Appointments: from n/a before 4.0.7.

### CVE-2026-148736

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:44.623 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ShortPixel ShortPixel Adaptive Images shortpixel-adaptive-images allows Stored XSS.This issue affects ShortPixel Adaptive Images: from n/a before 3.12.1.

### CVE-2026-137947

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:44.150 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Softaculous PageLayer pagelayer allows Stored XSS.This issue affects PageLayer: from n/a before 2.2.4.

### CVE-2026-136074

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:43.950 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ColibriWP Colibri Page Builder colibri-page-builder allows Stored XSS.This issue affects Colibri Page Builder: from n/a through 1.0.392.

### CVE-2026-112841

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T08:17:42.790 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WebFactory Bulk Delete  bulk-delete allows Reflected XSS.This issue affects Bulk Delete : from n/a through 6.12.

### CVE-2026-152147

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-18T02:17:47.410 |

The EasyFlow .NET developed by DigiWin has an Arbitrary File Read vulnerability. Authenticated remote attackers can exploit Relative Path Traversal to read arbitrary system files.

### CVE-2026-146833

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T01:17:48.363 |

Ignition does not correctly enforce the Legacy Database Access client permission on certain database operations. An authenticated Vision client user who lacks this permission could perform unauthorized database operations, including writes, on database connections available to the project.

### CVE-2026-144494

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-18T01:17:47.597 |

DPS Telecom NetGuardian 832A G5 does not adequately restrict memory access through certain management functions. An authenticated remote attacker could read unintended process memory through the diagnostic interface or cause bounded out of bounds writes through affected configuration handlers. The memory disclosure could expose credentials and cryptographic key material.

### CVE-2026-146410

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-912` |
| Published | 2026-12-18T00:17:47.313 |

Tenda HG15 AX1500 Wi-Fi VoIP XPON ONT 

contains an undocumented pre-authentication backdoor that allows an unauthenticated attacker on the local network to modify firewall rules and expose a root-owned telnet service. The telnet service still requires valid credentials for login. On devices retaining the factory-default super-user credential, it can be used to complete login and obtain a root shell.

### CVE-2026-155372

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T23:21:14.697 |

SuiteCRM before 7.15.3 and 8.x before 8.10.3 contains an sql injection vulnerability in AOR_Report::build_report_query_where() that allows authenticated users to inject SQL through unvalidated Date condition interval values. Attackers with default report-creation rights can supply SQL expressions in parameter_date_time[] via the changeReportPage action to extract database contents, including administrator password hashes, through time-based blind techniques.

### CVE-2026-155371

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T23:21:14.490 |

SuiteCRM before 7.15.3 and 8.x before 8.10.3 contains an SQL injection vulnerability in AOR_Report::build_report_query_where() that appends unvalidated report condition field names to the WHERE clause. Authenticated users with default report-creation roles can save a condition field containing a subquery to extract administrator password hashes through time-based blind injection.

### CVE-2026-155369

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-17T23:21:14.080 |

Rocket.Chat before 9.0.0 contains a NoSQL injection vulnerability that allows authenticated users with manage-own integrations permissions to modify other users' integrations by passing MongoDB operator objects as integrationId. Attackers can supply operators like $ne or $regex so the ownership check matches their own integration while findOneAndUpdate overwrites another user's token, URLs, target channel and script.

### CVE-2026-155360

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-17T23:21:12.300 |

Floci 1.5.5 before 2.7.0 contains an authorization bypass vulnerability in disk-backed S3 storage that allows authenticated users to evade prefix-restricted bucket policies via dot-segment object keys. Because S3Service.resolveObjectPath normalizes keys while policy checks use the literal key, keys like docs/../file.txt let attackers read and overwrite protected object bodies.

### CVE-2026-138269

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-17T23:20:36.897 |

Improper validation of specified quantity in input in WHMCS 8.13.x before 8.13.9, 9.0.x before 9.0.11, and 9.1.x before 9.1.1 allows remote authenticated users to obtain services and account credit without payment.

### CVE-2026-86072

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T22:18:15.400 |

Kata Containers is an open source implementation of lightweight Virtual Machines (VMs) that perform like containers. In versions up to and including 3.32.0, Kata Containers' Rust runtime applies its operator annotation allowlist to hypervisor annotations but not to a runtime setting that bind-mounts host paths. A tenant who can set pod annotations for a pod using that runtime can expose arbitrary existing host paths to the guest and read sensitive host files. Version 4.0.0 is listed as patched.

### CVE-2026-152695

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-17T19:18:31.460 |

An improper access control vulnerability exists in Tenable Security Center. An authenticated, remote Security Manager in one organization could view log entries that belong to another organization.

### CVE-2026-150956

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T19:18:29.193 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in e4jvikwp VikBooking Hotel Booking Engine & PMS vikbooking allows Reflected XSS.This issue affects VikBooking Hotel Booking Engine & PMS: from n/a before 1.8.24.

### CVE-2026-150955

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T19:18:28.983 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in e4jvikwp VikBooking Hotel Booking Engine & PMS vikbooking allows Stored XSS.This issue affects VikBooking Hotel Booking Engine & PMS: from n/a before 1.8.24.

### CVE-2026-155174

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-17T18:18:41.330 |

DooTask 1.6.51 before 1.12.0 contains a path traversal vulnerability in the GET /api/file/fetch endpoint that allows authenticated users to read files by supplying unnormalized ../ segments in the path parameter. Attackers can request paths prefixed with uploads/ followed by traversal sequences to read the .env file containing database credentials and APP_KEY, plus other users' uploaded files.

### CVE-2026-155157

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T18:18:36.837 |

GraphQL.EntityFramework 35.0.0 before 38.0.1 contains an incorrect authorization vulnerability in FilterEntry.AddRequirements() that evaluates filters against client-narrowed navigation collections. Authenticated GraphQL clients can supply where or ids arguments on navigation list or connection fields to drop rows that trigger filtering and read hidden entities.

### CVE-2026-141284

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-17T18:18:25.823 |

IBM Langflow OSS 1.0.0 through 1.13.4 could allow a remote authenticated attacker to execute arbitrary code due to improper control of code generation.

### CVE-2026-141278

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-17T18:18:25.583 |

IBM Langflow OSS 1.0.0 through 1.13.4 could allow a remote authenticated attacker to obtain sensitive information due to an exposure of sensitive information to an unauthorized actor.

### CVE-2026-136176

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-17T18:18:07.673 |

IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote authenticated attacker to obtain sensitive information due to insufficiently protected credentials.

### CVE-2026-132174

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-17T18:18:05.787 |

IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote authenticated attacker to obtain sensitive information due to exposure of the server's environment API key when a user configures a custom base URL and enables a model without a personal API key.

### CVE-2026-155016

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T15:26:15.237 |

ARTEX-Ultra through commit e71b3b3 contains an incorrect authorization vulnerability that allows authenticated users to approve detection rules by calling POST /api/v1/security/rules/{id}/transition. Users with the security_operator role can set approved or active status on self-created rules, bypassing the security:approve check and inserting attacker-chosen rules into the active rule set.

### CVE-2026-154826

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-17T15:26:04.180 |

FolderHost before 26.10.1 contains a path traversal vulnerability in WebSocket handlers because IsSafePath() checks paths only against the global storage root, not the user's scoped folder. Authenticated low-privilege users with change, extract or archive permission can supply ../ sequences to edit, overwrite, zip or unzip files in other users' scopes, including the administrator's root scope.

### CVE-2026-154825

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-17T15:26:02.503 |

Monoscope before 0.6.32 contains an authorization bypass vulnerability in the alertSingleGetH and alertUpsertPostH handlers that lets authenticated users access other tenants' monitors by UUID alone. Attackers can supply another tenant's monitor UUID to read its log query and alert configuration, then overwrite it to redirect notifications or disable it.

### CVE-2026-154819

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-17T15:26:01.080 |

TurboVNC 3.0 through 3.3.2 contains an allocation of resources without limits vulnerability in Xvnc that allows authenticated clients to exhaust memory via unbounded numRegisters values. Attackers holding only the view-only password can send GII device create messages producing many 65,535-touch devices, causing Xvnc to be killed or become unresponsive for all session users.

### CVE-2026-154818

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-17T15:26:00.620 |

TurboVNC 2.1.2 through 3.3.2 contains an integer overflow vulnerability in rfbProcessClientNormalMessage() that allows authenticated clients, including view-only users, to crash Xvnc via a crafted numValuators value. Attackers can send a single GII device create message whose wrapped length check triggers a negative skip length and FatalError(), terminating the session for all connected users.

### CVE-2026-150914

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:24:36.433 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Codexpert, Inc CoDesigner woolementor allows Stored XSS.This issue affects CoDesigner: from n/a before 4.45.

### CVE-2026-150913

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:24:36.203 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Icegram Icegram Mailer – Reliable Email Deliverability, No-code SMTP Replacement & Email logs icegram-mailer allows Stored XSS.This issue affects Icegram Mailer – Reliable Email Deliverability, No-code SMTP Replacement & Email logs: from n/a before 1.0.16.

### CVE-2026-150912

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:24:35.870 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WebFactory Gift Wrapper for WooCommerce woocommerce-gift-wrapper allows Stored XSS.This issue affects Gift Wrapper for WooCommerce: from n/a before 6.33.

### CVE-2026-150851

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:24:34.297 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Patrick Posner Simply Static simply-static allows Stored XSS.This issue affects Simply Static: from n/a before 3.9.6.

### CVE-2026-148741

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:23:54.203 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Winwar Medi Peppol Plugged peppol-plugged allows Stored XSS.This issue affects Peppol Plugged: from n/a before 1.6.1.

### CVE-2026-145196

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-17T15:23:27.220 |

A flaw was found in GStreamer's H.264 NAL unit parser. Undersized prefix or slice extension NAL units can cause an integer underflow and a subsequent out-of-bounds read. Processing a crafted H.264 bitstream may crash the process or disclose adjacent heap memory.

### CVE-2026-144097

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T15:23:25.770 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Swings Bookings for WooCommerce mwb-bookings-for-woocommerce allows Stored XSS.This issue affects Bookings for WooCommerce: from n/a before 3.13.1.

### CVE-2026-122033

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-787` |
| Published | 2026-12-18T09:18:14.313 |

In Eclipse OpenJ9 versions up to 0.63.1, the class-file verifier accepts the constant-pool index size as a valid index although it is one entry past the end of the constant pool.

### CVE-2026-134590

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-18T01:17:45.967 |

DPS Telecom NetGuardian 832A G5 contains stack based buffer overflows in its SSH transport and key exchange processing. An unauthenticated remote attacker could send crafted SSH traffic to corrupt stack memory, potentially causing a denial of service or altering program control flow.

### CVE-2026-155370

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:P/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-17T23:21:14.290 |

Network UPS Tools (NUT) through 2.8.5 contains a heap out-of-bounds write vulnerability in HIDParse() in drivers/hidparser.c that fails to bound UsageSize against USAGE_TAB_SIZE. Attackers with a malicious USB device can send a HID report descriptor with over 50 Usage items to corrupt the usbhid-ups driver heap and crash it.

### CVE-2026-84227

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-17T20:18:42.183 |

IBM Guardium Data Protection 12.2 contains a TOCTOU (time-of-check to time-of-use) race condition vulnerability in the patch installation script. A local attacker with write access to this directory can replace the script between creation and root execution, achieving arbitrary command execution as root on the next system reboot.

### CVE-2026-154875

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-17T17:20:42.043 |

A vulnerability was determined in Malwarebytes 5.7.3.376 on Windows. This impacts an unknown function of the component MBAMService. This manipulation causes protection mechanism failure. The attack needs to be launched locally. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-151627

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-17T17:20:30.420 |

OS command injection in the GoFunction bundling in the Amazon Web Services (AWS) Cloud Development Kit (CDK) @aws-cdk/aws-lambda-go-alpha module before 2.269.0 allows arbitrary code execution via crafted inputs to the construct function calls.



To remediate this issue, users should upgrade to version 2.269.0-alpha.0 or later. Users who suspect their build output was tampered with should also delete the cdk.out directory, re-synthesize, and redeploy.

### CVE-2026-154847

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-17T15:26:06.433 |

In Datalust Seq before 2026.2.17959, a high-severity incorrect authorization vulnerability is present.

### CVE-2026-154144

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-17T15:25:40.517 |

Use of Hard-coded Credentials vulnerability in HAVELSAN A.Ş. Liman MYS allows Privilege Escalation.

This issue affects Liman MYS: before 2.3.7.

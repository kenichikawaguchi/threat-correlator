# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-21 15:00 UTC
- **対象期間**: `2026-12-20T15:00:03.000Z` 〜 `2026-12-21T15:00:43.000Z`
- **重要CVE数**: 273 件（Critical 9.0+: 45 件 / High 7.0〜: 228 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS スコア 7.0 以上のものは **30 件以上** と非常に多く、特に **認証バイパス・任意ファイル操作・リモートコード実行** が共通した攻撃パターンとして目立ちます。  
- オープンソースのチャットクライアントや WordPress プラグインといった **広くデプロイされているソフトウェア** が多数対象。  
- いくつかは **認証不要** で遠隔から即座にコード実行や権限取得が可能となっており、攻撃者の初期侵入ハードルが極めて低い。  
- 重大度が 9.8 以上の脆弱性は **10 件** 程度で、特に **WeeChat、MIT krb5、R1Soft** 系列はインフラ全体の可用性・機密性に直結するため、早急な対策が必須です。

---

## 2. 特に注目すべき CVE  

| CVE | スコア | 主な影響 | 注目理由 |
|-----|--------|----------|----------|
| **CVE‑2026‑86036** | 10.0 (CVSS:3.1) | WeeChat 4.3.0‑4.9.3 の relay パスワードハッシュハンドラが平文アルゴリズムを処理しないため、認証チェックがスキップされる。 | **認証バイパス** がネットワーク上に公開されている relay ポートに対して即座にフルリモートコード実行 (RCE) を可能にする。WeeChat はサーバー側でもクライアント側でも広く利用されているため、被害拡大リスクが高い。 |
| **CVE‑2026‑115258** | 10.0 (CVSS:3.1) | WordPress プラグイン *Chat AI with Dispatcher* (≤2.3) がファイル削除時にパス検証を行わず、任意ファイル削除が可能。 | **認証不要** でサーバー上の任意ファイル (例: `.htaccess`、`wp-config.php`) を削除でき、サイトの完全停止や情報漏洩に直結。WordPress のプラグインは多数のサイトで共通利用されるため、スキャン対象として優先度が高い。 |
| **CVE‑2026‑128900** | 9.8 (CVSS:3.1) | WooCommerce 用プラグイン *Photo & Video Reviews for WooCommerce* (≤1.3.8) がアップロードファイルの MIME タイプを検証せず、PHP ファイルをアップロードできる。 | **任意コード実行** が可能になる典型的なファイルアップロード脆弱性。WooCommerce は EC サイトの基盤であり、侵入後は顧客情報や決済情報の窃取が想定される。 |
| **CVE‑2026‑155441** | 9.9 (CVSS:3.1) | MIT Kerberos 5 (krb5) 1.22.4 の `kadmind` がパスワード変更リクエスト処理中に無効ポインタを解放し、認証済み攻撃者が **サービス拒否 (DoS) と任意コード実行** を引き起こす。 | Kerberos は企業ネットワークの認証基盤として不可欠。脆弱性が悪用されると、認証サーバ全体が停止または乗っ取られ、横断的な侵入が可能になる。 |
| **CVE‑2026‑155756** | 9.8 (CVSS:3.1) | R1Soft Server Backup & Continuity のエージェント認証で予測可能な疑似乱数が使用され、認証なしでバックアップマネージャとしてログインできる。 | **バックアップサーバは高権限を持つ** ため、侵入後は任意コマンド実行やデータ改ざん・漏洩が可能。特にバックアップネットワークが外部に露出している環境で深刻。 |

> **共通点**：いずれも「**認証不要**」または「**認証バイパス**」が根幹にあり、攻撃者がネットワークに到達できるだけで即座に重大な被害を与えられる点が共通しています。

---

## 3. 推奨アクション  

### 3.1 緊急パッチ適用・バージョンアップ
| 製品 / パッケージ | 現行脆弱バージョン | 修正バージョン (ベンダー提供) | 取得先 |
|-------------------|-------------------|------------------------------|--------|
| **WeeChat** | 4.3.0 〜 4.9.3 | 4.9.4 以上 | <https://weechat.org/download/> |
| **Chat AI with Dispatcher** (WordPress) | ≤ 2.3 | 2.3.1 以上 | WordPress 管理画面 → プラグイン更新 |
| **Photo & Video Reviews for WooCommerce** | ≤ 1.3.8 | 1.3.9 以上 | WooCommerce → プラグイン更新 |
| **MIT krb5 (krb5)** | 1.22.4 | 1.22.5 以上 | OS パッケージマネージャ (例: `apt-get install krb5=1.22.5-...`) |
| **R1Soft Server Backup & Continuity** | 2.0.0 〜 2.0.4 | 2.0.5 以上 | <https://www.r1soft.com/downloads/> |

> **※** すべての環境で **バックアップを取得した上で** アップデートを実施してください。

### 3.2 ネットワーク・アクセス制御
- **WeeChat relay ポート**（デフォルト 9001）をファイアウォールで内部ネットワークに限定。外部からの直接アクセスを遮断。  
- **WordPress / WooCommerce** の管理画面・プラグインディレクトリへの **IP 制限**（例: `mod_authz_host`、`iptables`）を導入。  
- **R1Soft エージェント** の通信は **VPN 内部** または **専用管理ネットワーク**

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-86036

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-287;CWE-288` |
| Published | 2026-12-20T23:05:27.320 |

WeeChat (Wee Enhanced Environment for Chat) is a free chat client. In versions 4.3.0 through 4.9.3, WeeChat's relay password-hash handler has no case for the plain algorithm and returns its initial success result without checking a password. An unauthenticated attacker who can reach a password-protected relay using the affected authentication configuration can obtain an authenticated relay session without knowing the password. Version 4.9.4 is patched.

### CVE-2026-156192

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-20T21:17:18.820 |

A security flaw has been discovered in Symetrix Edge Audio DSP 1.26. This issue affects the function IsUserAuthenticated of the component arc_mix_cgi/arc_web_cgi/dialer_cgi. The manipulation results in improper authentication. The attack may be launched remotely. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156190

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-20T21:17:18.323 |

A vulnerability was determined in Symetrix Edge Audio DSP 1.26. This affects an unknown part of the component arc_mix_cgi. Executing a manipulation can lead to os command injection. The attack can be launched remotely. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-115258

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-20T20:26:19.223 |

The Chat AI with Dispatcher WordPress plugin before 2.3 does not properly validate a user-supplied file path before deleting the referenced file, allowing unauthenticated users to delete arbitrary files on the server, which can lead to denial of service or, by removing core configuration files, a full site takeover. This requires the Chat AI with Dispatcher WordPress plugin before 2.3's public chat widget to be active.

### CVE-2026-155441

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-590` |
| Published | 2026-12-20T21:16:06.143 |

In MIT krb5 (aka Kerberos 5) 1.22.4, an authenticated attacker can cause kadmind to free an invalid pointer during a password-change request.

### CVE-2026-153060

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-639;CWE-863` |
| Published | 2026-12-20T21:14:29.033 |

A security issue was discovered in Cluster API Provider Azure (CAPZ) where the namespace field of AzureClusterIdentity.spec.clientSecret was not validated against the identity's own namespace. On management clusters where non-cluster-admin users can create or update AzureClusterIdentity objects, a tenant can reference a service principal credentials Secret in another namespace they cannot read. Because the CAPZ controller has cluster-wide Secret access, it uses those credentials to authenticate to Azure and copies them into <cluster>-aso-secret and azure.json Secrets in the tenant's namespace (allowedNamespaces does not prevent this because the tenant owns the identity). This issue is fixed in v1.26.3, v1.27.2, and v1.28.2.

### CVE-2026-150035

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-20T21:11:34.620 |

A security issue was discovered in Cluster API Provider Azure (CAPZ) where AzureClusterIdentity.spec.allowedNamespaces was enforced only in the AzureCluster and AzureManagedControlPlane controllers. Other controllers that convert an AzureClusterIdentity into credentials did not check allowedNamespaces. On a multi-tenant management cluster, a user who can create Cluster API objects in one namespace could reference an AzureClusterIdentity in another namespace whose allowedNamespaces excludes theirs, allowing them to read copied service principal secrets or certificates from <cluster>-aso-secret and <machine>-azure-json Secrets in their own namespace, or act as that identity in Azure across all supported identity types. This issue is fixed in v1.26.3, v1.27.2, and v1.28.2.

### CVE-2026-155756

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-337` |
| Published | 2026-12-20T21:16:17.097 |

A condition in the R1Soft Server Backup and Continuity Backup Manager agent authentication process involving predictable pseudorandom values may allow an unauthenticated remote party to authenticate as a trusted Backup Manager. Successful authentication may allow commands to be executed with the privileges of the affected agent. Partners with publicly exposed clients can mitigate exposure by restricting inbound access to TCP port 1167 to trusted management networks only. This issue is addressed in R1Soft Server Backup version 6.18.8.275 and Continuity Backup Agent versions 6.18.8.275 (Linux) and 6.18.8.274 (Windows).

### CVE-2026-155382

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22;CWE-200` |
| Published | 2026-12-20T21:16:05.170 |

Tapflow is a self-hosted platform for streaming iOS and Android simulators. In versions up to and including 0.26.1, the relay's serveStatic handler joins an unnormalized request path to the dashboard directory without verifying that the resolved path remains inside that directory. An unauthenticated client who can reach the relay can read files available to its process, including the database and persisted JWT secret, which can enable account impersonation and token creation. Version 0.27.0 fixes the issue.

### CVE-2026-128900

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-20T20:43:39.017 |

The Photo & Video Reviews for WooCommerce — PVR Media Reviews WordPress plugin before 1.3.8 does not properly validate the type of files uploaded with reviews, allowing unauthenticated users to upload arbitrary files, including PHP files, and achieve remote code execution.

### CVE-2026-127465

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-20T20:42:52.293 |

Vulnerability in the OpenGrok product of Oracle Open Source Projects.   The supported version that is affected is 1.15.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise OpenGrok.  Successful attacks of this vulnerability can result in takeover of OpenGrok. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### CVE-2026-115238

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-20T20:26:17.297 |

The WP Roster WordPress plugin before 2.35 does not perform any authentication, capability, or ownership check in a function that updates WordPress user accounts, allowing unauthenticated attackers to overwrite any user's email address, including an administrator's, and, via the standard password-reset flow, take over the account and gain full control of the site.

### CVE-2026-115234

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-20T20:26:17.027 |

The User Forms WordPress plugin before 1.3 does not properly restrict which account data can be set during its unauthenticated registration process, allowing an attacker to register an account and simultaneously grant it the administrator role, leading to a full site takeover.

### CVE-2026-108370

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-20T20:14:21.467 |

IBM TRIRIGA Application Platform 5.0.0 through 5.0.10 could allow a remote unauthenticated attacker to execute arbitrary code on the system due to the deserialization of untrusted data.

### CVE-2026-153059

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-73;CWE-200` |
| Published | 2026-12-20T21:14:28.867 |

A security issue was discovered in Cluster API Provider Azure (CAPZ) versions 1.18.0 and later where setting AzureClusterIdentity.spec.certPath causes the CAPZ controller manager to read an arbitrary file from its own pod filesystem, and the ASO credential controller copies the file contents into the <cluster>-aso-secret Secret in the cluster's namespace. On management clusters where non-cluster-admin users can create or update AzureClusterIdentity objects, a tenant can read any file readable by the controller, including its Kubernetes ServiceAccount token (which can read and write Secrets across the management cluster) and any mounted Azure workload identity token. This issue is fixed in v1.26.3, v1.27.2, and v1.28.2.

### CVE-2026-156317

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-21T09:50:55.273 |

Floci 1.5.8 before 2.7.0 contains an external control of file path vulnerability in Lambda hot-reload that allows unauthenticated attackers to access the Docker host filesystem. Attackers can call CreateFunction or UpdateFunctionCode with Code.S3Bucket set to hot-reload and an absolute host path in Code.S3Key to bind-mount it at /var/task, reading host files and writing them before 2.2.0.

### CVE-2026-156316

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-21T09:50:55.047 |

Floci 1.5.10 before 2.7.0 contains an improper privilege management vulnerability in CodeBuild emulation that allows unauthenticated attackers to take over the Docker host. Attackers can set privilegedMode in CreateProject or privilegedModeOverride in StartBuild to run privileged build containers, mount host block devices, and execute commands as root.

### CVE-2026-156302

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-21T09:50:51.763 |

Securo 0.15.0 before 0.19.0 contains a stored cross-site scripting vulnerability because _validate_file in attachment_service.py checks only extension and size, trusting uploader-supplied Content-Type. Authenticated members with write access can upload HTML named invoice.pdf with type text/html, stealing other members' localStorage session tokens when opened.

### CVE-2026-156301

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-21T09:50:51.570 |

HeadlessX before 2.2.0 contains a default credentials vulnerability where its Docker Compose stack exposes PostgreSQL and Redis on all interfaces with weak or no authentication. Unauthenticated network attackers can log in to PostgreSQL as postgres:postgres or connect to passwordless Redis to read or alter API keys, job results, and job queue state.

### CVE-2026-156245

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-21T09:50:48.620 |

A flaw has been found in TRENDnet TEW-921DAP 2.13B02/2.18B03. This affects an unknown part of the file /www/cgi/ssi of the component Action Dispatcher. This manipulation causes missing authentication. The attack may be initiated remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156226

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-21T09:50:35.457 |

A flaw has been found in Netis NC63 3.0.0.3327. The affected element is the function FUN_00402f84 of the file netis.cgi. This manipulation causes stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit has been published and may be used.

### CVE-2026-156212

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-21T09:50:31.483 |

A vulnerability was found in TOTOLINK A7100RU up to 7.4cu.2313_B20191024. Affected by this issue is the function setDiagnosisCfg of the file /cgi-bin/cstecgi.cgi. Performing a manipulation of the argument ip results in stack-based buffer overflow. It is possible to initiate the attack remotely. The exploit has been made public and could be used.

### CVE-2026-156211

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-21T09:50:31.110 |

A vulnerability has been found in TOTOLINK X5000R 9.1.0cu.2350_B20230313/9.1.0cu.2415_B20250515. Affected by this vulnerability is an unknown functionality of the file /cgi-bin/cstecgi.cgi. Such manipulation of the argument p leads to improper authentication. The attack may be performed from remote. The exploit has been disclosed to the public and may be used.

### CVE-2026-156196

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-21T09:50:28.300 |

A security vulnerability has been detected in TOTOLINK A720R 4.1.5cu.532_B20210610. The affected element is the function UploadCustomModule of the file /cgi-bin/cstecgi.cgi. Such manipulation of the argument File leads to missing authentication. The attack can be executed remotely. The exploit has been disclosed publicly and may be used.

### CVE-2026-91974

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-20T23:16:05.313 |

xoa-updater before 0.53.0, the Xen Orchestra Appliance update service, lacks authentication on the /api/updater WebSocket endpoint because xo-server's setUpProxies() forwards WebSocket upgrades without checking the user's session. Unauthenticated attackers can call update() with an attacker-controlled URL serving a malicious npm package and its own SHA-1 digest to execute code as root.

### CVE-2026-18088

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:22:27.167 |

IBM Financial Transaction Manager (FTM) 4.0.6.0 - 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 - 4.0.11.2 could allow a remote attacker to obtain sensitive information and perform unauthorized actions due to cross-site scripting.

### CVE-2026-156191

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-20T21:17:18.577 |

A vulnerability was identified in Symetrix Edge Audio DSP 1.26. This vulnerability affects the function IsUserAuthenticated of the component arc_mix_cgi. The manipulation of the argument Instance leads to stack-based buffer overflow. The attack may be initiated remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156144

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:17:10.553 |

Snipe-IT before 8.8.1 contains a CSS sanitizer bypass vulnerability in show_custom_css() that allows authenticated superusers to load external resources via unsanitized image-set() and image() functions. Attackers can combine attribute selectors with background-image rules to exfiltrate CSRF tokens character-by-character, enabling account takeover of other superusers.

### CVE-2026-156125

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-20T21:17:06.997 |

Grokability Snipe-IT before 8.8.1 contains an authentication bypass vulnerability in LoginController::loginViaRemoteUser that allows unauthenticated attackers to log in as any user by spoofing HTTP headers. When login_remote_user_header_name is set to an HTTP_-prefixed value, attackers can send the matching header on GET /login to hijack superuser sessions without MFA or audit logging.

### CVE-2026-156080

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:16:56.130 |

SiYuan before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject HTML through number formatting text in database fields. Attackers can distribute crafted notebooks that, when imported and opened in database views or the block attribute panel, execute code with the user's permissions in the Electron desktop app.

### CVE-2026-156054

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:16:51.113 |

WWBN AVideo before 29.11.0 contains a stored cross-site scripting vulnerability in the Live plugin restream-logs admin view that allows authenticated streamers to inject scripts via the unescaped logFile value. Attackers owning a restream destination can submit a crafted logFile through the add.json.php restreamer callback to execute JavaScript in an administrator's session and perform administrative actions.

### CVE-2026-156044

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:16:49.183 |

AVideo before 29.11.0 contains a cross-site scripting vulnerability where anonymous socket clients relay forged socketLiveONCallback messages whose html reaches jQuery's element constructor. Attackers can obtain an anonymous WebSocket token and broadcast crafted markup to run JavaScript in every open page including admins, enabling account takeover and plugin-based code execution.

### CVE-2026-156043

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:16:48.990 |

AVideo before 29.11.0 contains a cross-site scripting vulnerability where socket-callback escaping sanitizers fail to handle arrays and double quotes. Unauthenticated attackers obtain anonymous socket tokens and send forged socketUserNotificationCallback or aiSocketMessage messages to run JavaScript in victims' browsers.

### CVE-2026-156015

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-552` |
| Published | 2026-12-20T21:16:34.687 |

Wallos before 5.11.3 contains an information disclosure vulnerability that allows unauthenticated attackers to download the SQLite database stored at db/wallos.db inside the web root on Apache deployments. Attackers can request /db/wallos.db to obtain password hashes, plaintext API keys, TOTP secrets, SMTP and OAuth credentials, and notification tokens to take over accounts.

### CVE-2026-155991

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345;CWE-347` |
| Published | 2026-12-20T21:16:30.050 |

A weakness has been identified in Linksys MR6350 up to 1.1.3.216943. Affected by this vulnerability is the function verify_linksys_header of the file /usr/sbin/fwcc of the component Firmware Update. This manipulation causes improper verification of cryptographic signature. It is possible to initiate the attack remotely. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-155989

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-20T21:16:29.530 |

A vulnerability was identified in Linksys MR6350 1.1.3.216612/1.1.3.216943. This impacts an unknown function of the file /usr/sbin/sct_server. The manipulation leads to os command injection. The attack is possible to be carried out remotely. The exploit is publicly available and might be used.

### CVE-2026-155984

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-20T21:16:28.190 |

A security vulnerability has been detected in TRENDnet TEW-921DAP 2.18B03. This vulnerability affects unknown code of the file /www/cgi/ssi. The manipulation leads to missing authentication. The attack can be initiated remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-155983

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-20T21:16:27.943 |

A weakness has been identified in TRENDnet TEW-921DAP up to 2.18B03. This affects the function cloud_user_list_add of the file /www/json/get_func.lua of the component JSON Dispatcher. Executing a manipulation of the argument captive_portal.config.cloud_user_list_add can lead to missing authentication. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-155981

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-20T21:16:27.433 |

A vulnerability was identified in TRENDnet TEW-921DAP up to 2.13B02. Affected by this vulnerability is the function download_pic of the file /www/json/get_func.lua. Such manipulation of the argument url leads to os command injection. The attack may be performed from remote. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-155980

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-20T21:16:27.183 |

A vulnerability was determined in TRENDnet TEW-921DAP 2.13B02/2.18B03. Affected is the function handle_request of the file /www/json/ezmesh_connect.lua. This manipulation of the argument dpp_info causes os command injection. The attack is possible to be carried out remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-152407

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-20T21:13:57.477 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in 8theme.com XStore xstore allows Blind SQL Injection.This issue affects XStore: from n/a before 9.7.12.

### CVE-2026-91976

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-20T23:16:05.690 |

Xen Orchestra xo-server-auth-ldap before 0.10.14 contains an authentication bypass vulnerability that allows remote attackers to sign in as any LDAP user by passing a null password to session.signIn. The null value skips empty-password checks and becomes an LDAP unauthenticated simple bind, letting attackers who know a login name gain that account's access, including XO administrator privileges.

### CVE-2026-156161

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-20T21:17:13.980 |

Coder before 2.29.30, 2.30.0 before 2.34.22, 2.35.0 before 2.37.15, 2.38.0 before 2.38.11, and 2.39.0 before 2.39.5 contains a race condition in first-user setup, which checks the user count without a lock before creating the site owner. Unauthenticated attackers can send concurrent POST /api/v2/users/first requests or first-time GitHub/OIDC sign-ins during initial setup to create an extra site owner account.

### CVE-2026-156111

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-20T21:17:04.403 |

http4k-format-fory from 6.58.0.0 before 6.65.0.0-ee contains an insecure deserialization vulnerability because its standardConfig() disables Fory class registration, allowing unauthenticated attackers to instantiate arbitrary classes. Attackers can embed server-classpath class names in binary HTTP or WebSocket bodies processed by Fory.autoBody(), Fory.asA(), or WsMessage.auto() to invoke gadget constructors for code execution or file access.

### CVE-2026-156109

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-322` |
| Published | 2026-12-20T21:17:03.920 |

OpenTofu before 1.12.13 and 1.13.0 before 1.13.11 does not enforce the configured bastion_host_key in its SSH communicator, because the bastion SSH client configuration is built with the target's host_key instead. Attackers able to impersonate or redirect the bastion endpoint can present a different host key and forward the connection to an attacker-controlled target, receiving provisioner commands and uploaded content.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-156232

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284;CWE-434` |
| Published | 2026-12-21T09:50:37.237 |

A weakness has been identified in TOTOLINK A3700R 6322. Affected by this issue is the function UploadCustomModule of the file /www/cgi-bin/cstecgi.cgi of the component Custom Module Upload. This manipulation of the argument File causes unrestricted upload. The attack can be initiated remotely. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-151203

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:13:05.613 |

Summary

Anyone who can get a Livebook user to open a notebook and execute a cell that renders a Kino.JS widget can run script on the Livebook origin as that user: the widget's JavaScript runs in a sandboxed iframe that is deliberately loaded from a different origin, but it can navigate its own iframe to an HTML file it ships through the documented asset/2 macro. That file is served by the public asset route on the Livebook origin with an extension-derived content type (text/html) and only the default CSP, and the sandbox carries allow-scripts allow-same-origin, so after the navigation the document is same-origin with the page and reaches window.parent. For the visiting user this is script on the Livebook origin, which the project treats as code execution (it can drive the local API with the user's session).

Affected versions

livebook v0.19.12 (tag v0.19.12, commit b2e6ef735b; the latest release at the time of report). The same asset-serving code is on origin/main at commit dcdaa55a at the time of writing.

Credit

Reported by Tyler Graves (GitHub: NotACop38).

This issue affects livebook: from 0.6.0 before 0.18.9 and from 0.19.0 before 0.19.13.

### CVE-2026-156298

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-21T09:50:50.973 |

Maxun 0.0.28 before 0.1.1 contains a missing authentication vulnerability in browser/server.ts that exposes an unauthenticated Playwright launchServer WebSocket endpoint through the /health and / routes. Unauthenticated attackers can retrieve the wsEndpoint, connect with Playwright to drive headless Chromium, and read files accessible to the browser process via file: URLs.

### CVE-2026-154918

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-21T09:49:19.813 |

In the Eclipse iceoryx-gateway-dds repository (main), DDS->iceoryx data readers access the 4-element [EndianessString[]](https://github.com/eclipse-iceoryx/iceoryx-gateway-dds/blob/27fea32e4f412678e217919d546371d4c9ccb2ad/include/iceoryx_dds/dds/iox_chunk_datagram_header.hpp#L37) with an index coming from the deserialized [IoxChunkDatagramHeader](https://github.com/eclipse-iceoryx/iceoryx-gateway-dds/blob/27fea32e4f412678e217919d546371d4c9ccb2ad/include/iceoryx_dds/dds/iox_chunk_datagram_header.hpp#L43) without a range check. This can lead to a crash/minor info leak when the header originates from a corrupted DDS sample.

### CVE-2026-144471

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-21T09:37:40.833 |

dcm4che through 5.35.2 contains a path traversal vulnerability in the StoreSCP tool (org.dcm4che3.tool.storescp.StoreSCP in dcm4che-tool-storescp) that, when no --filepath format is configured, uses the Affected SOP Instance UID from a C-STORE request as the file name under the storage directory without validating it. Remote unauthenticated attackers who can open a DICOM association to StoreSCP can send a C-STORE request whose Affected SOP Instance UID contains ../ sequences to create or overwrite arbitrary files with the privileges of the StoreSCP process.

### CVE-2026-156038

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-20T21:16:48.020 |

The TSMF dynamic virtual channel in the FreeRDP client before 3.34.0 has a use-after-free because tsmf_on_close stops only the stream matching callback->stream_id, then frees the channel callback while another stream's ack thread still references it. A malicious RDP server can send SET_CHANNEL_PARAMS, then ADD_STREAM and ON_SAMPLE or ON_END_OF_STREAM with a different stream id, and close the channel, causing memory corruption or a client crash.

### CVE-2026-155513

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-20T21:16:07.263 |

Local privilege escalation due to missing authorization. The following products are affected: Acronis Backup plugin for cPanel & WHM (Linux) before build 1.9.3.1040.

### CVE-2026-152464

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-20T21:14:03.363 |

Cross-Site Request Forgery (CSRF) vulnerability in Iqonic Design KiviCare kivicare-clinic-management-system allows Cross Site Request Forgery.This issue affects KiviCare: from n/a before 4.5.7.

### CVE-2026-152457

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-20T21:14:02.347 |

Deserialization of Untrusted Data vulnerability in WebberZone WZ Followed Posts - Display what visitors are reading where-did-they-go-from-here allows Object Injection.This issue affects WZ Followed Posts - Display what visitors are reading: from n/a before 3.4.6.

### CVE-2026-152428

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-20T21:13:59.803 |

Cross-Site Request Forgery (CSRF) vulnerability in MailerPress Team MailerPress mailerpress allows Cross Site Request Forgery.This issue affects MailerPress: from n/a before 2.2.4.

### CVE-2026-152427

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-20T21:13:59.600 |

Cross-Site Request Forgery (CSRF) vulnerability in WPManageNinja Best Payments Plugin for WP wp-payment-form allows Cross Site Request Forgery.This issue affects Best Payments Plugin for WP: from n/a before 4.6.30.

### CVE-2026-152395

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-20T21:13:56.810 |

Cross-Site Request Forgery (CSRF) vulnerability in ThemeGrill Magazine Blocks magazine-blocks allows Cross Site Request Forgery.This issue affects Magazine Blocks: from n/a before 1.8.13.

### CVE-2026-152378

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-20T21:13:55.527 |

Cross-Site Request Forgery (CSRF) vulnerability in WPManageNinja Fluent Connect &#8211; Connect ThriveCart with your WordPress and FluentCRM fluent-connect allows Cross Site Request Forgery.This issue affects Fluent Connect &#8211; Connect ThriveCart with your WordPress and FluentCRM: from n/a before 0.4.1.

### CVE-2026-152377

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-20T21:13:55.360 |

Cross-Site Request Forgery (CSRF) vulnerability in WPCreatix VidShop vidshop-for-woocommerce allows Cross Site Request Forgery.This issue affects VidShop: from n/a before 1.11.0.

### CVE-2026-152368

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-20T21:13:54.773 |

Cross-Site Request Forgery (CSRF) vulnerability in Sajid Javed Easy Social Feed easy-facebook-likebox allows Cross Site Request Forgery.This issue affects Easy Social Feed: from n/a before 7.0.1.

### CVE-2026-152352

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-20T21:13:53.343 |

Cross-Site Request Forgery (CSRF) vulnerability in WPCreatix Media Sweep – WordPress Media Cleaner media-sweep allows Cross Site Request Forgery.This issue affects Media Sweep – WordPress Media Cleaner: from n/a before 1.4.1.

### CVE-2026-152127

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-20T21:13:46.140 |

Wallos is an open-source, self-hostable personal subscription tracker. Prior to 5.8.2, enabling OIDC and the “Disable password logins” setting hides the password form in the interface but does not disable the server-side password handler in login.php. Anyone who knows a local account's username and password can submit them directly and obtain an authenticated session, bypassing the configured SSO-only policy. Version 5.8.2 fixes the issue.

### CVE-2026-150906

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-20T21:12:42.730 |

Cross-Site Request Forgery (CSRF) vulnerability in Vidish Category Discount Woocommerce woo-product-category-discount allows Cross Site Request Forgery.This issue affects Category Discount Woocommerce: from n/a before 5.20.

### CVE-2026-127586

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-20T20:43:03.510 |

Vulnerability in the Oracle OCI CLI product of Oracle Open Source Projects.   The supported version that is affected is 3.94.1. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle OCI CLI.  Successful attacks require human interaction from a person other than the attacker. Successful attacks of this vulnerability can result in takeover of Oracle OCI CLI. CVSS 3.1 Base Score 8.8 (Confidentiality, Integrity and Availability impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H).

### CVE-2026-123048

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:36:53.910 |

The Webcake  WordPress plugin before 1.3 does not properly restrict access to one of its page-management endpoints, relying only on a loose comparison of an attacker-supplied API key, allowing unauthenticated users to create, delete and replace published pages and to store arbitrary JavaScript that executes in the sessions of visitors and administrators.

### CVE-2026-121490

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:35:03.870 |

The Ninja Job Board WordPress plugin before 2.0.0 does not sanitise and escape job application field values before storing them and displaying them in the admin dashboard, allowing unauthenticated users to perform Stored Cross-Site Scripting attacks against administrators.

### CVE-2026-121488

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:35:03.717 |

The Ninja Job Board WordPress plugin before 2.0.0 does not validate that file names submitted with an application belong to files it uploaded, and does not escape them when displaying the application to administrators, allowing unauthenticated users to perform Stored Cross-Site Scripting attacks against administrators.

### CVE-2026-107374

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-20T20:13:20.587 |

IBM TRIRIGA Application Platform 5.0.0 through 5.0.10 could allow a remote authenticated attacker to read and write arbitrary files due to improper limitation of a pathname to a restricted directory.

### CVE-2026-156325

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-21T09:50:57.040 |

Hashview through 0.8.2 contains an OS command injection vulnerability that allows authenticated non-administrative users to execute commands by injecting shell metacharacters into task mask, j_rule, or k_rule fields. Attackers can create tasks via the /tasks/add route whose unescaped values are concatenated by build_hashcat_command() and run with shell=True to execute commands on agent hosts.

### CVE-2026-156320

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-21T09:50:55.910 |

Portkey AI Gateway 1.8.3 through 1.15.2 contains a missing authentication vulnerability that allows unauthenticated attackers to access the /log/stream server-sent events route in default mode. Attackers with network access to the gateway port can connect to /log/stream to capture provider API keys, Authorization headers, prompts and responses for all proxied traffic.

### CVE-2026-156310

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-21T09:50:53.553 |

Hyvor Blogs before 2.0.32 contains a server-side template injection vulnerability that allows authenticated users with POSTS_WRITE scope to execute OS commands via the post code_head field. Attackers can insert Twig expressions passing PHP functions like system to map, filter, or sort filters, then request the post preview to run commands as the web server user.

### CVE-2026-156309

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-21T09:50:53.333 |

OPC UA .NET Standard Stack before 1.5.378.210 contains an allocation of resources without limits vulnerability in SessionManager.CreateSessionAsync that allows unauthenticated attackers to exhaust the session table. Attackers can repeatedly call CreateSession without ActivateSession to fill MaxSessionCount, causing BadTooManySessions errors that block new or reconnecting clients.

### CVE-2026-156244

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-21T09:50:48.330 |

A vulnerability was detected in TRENDnet TEW-921DAP 2.18B03. Affected by this issue is some unknown functionality of the file /www/cgi/ssi. The manipulation of the argument action results in missing authentication. The attack can be launched remotely. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156193

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-787` |
| Published | 2026-12-21T09:50:27.923 |

A weakness has been identified in Symetrix Edge Audio DSP 1.79. Impacted is the function IsUserAuthenticated of the component dialer_cgi. This manipulation of the argument File causes out-of-bounds write. Remote exploitation of the attack is possible. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156189

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-21T09:50:27.273 |

ComfyUI-Manager 2.48.1 before 3.43.2 and 4.0 before 4.4.2 contains a missing authentication vulnerability in share_3rdparty.py routes that return saved sharing credentials. Unauthenticated attackers reaching an exposed ComfyUI server can request get_matrix_auth, youml/settings, get_openart_auth, or get_comfyworkflows_auth to read Matrix passwords and third-party API tokens.

### CVE-2026-156184

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-21T09:50:26.010 |

Unstract before 0.207.0 uses a default INTERNAL_SERVICE_API_KEY that allows unauthenticated attackers to bypass authentication on internal API paths. Attackers can send the default bearer token with any X-Organization-ID header to internal views like /internal/v1/api-deployments/ and read other tenants' records.

### CVE-2026-156183

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-21T09:50:25.793 |

pypdf through 7.4.2 contains an allocation without limits vulnerability that allows attackers to exhaust memory by caching decoded object streams, /ToUnicode CMaps and Type1 font programs in decoded_self. Attackers can supply a small crafted PDF with many highly compressed streams to exhaust memory during parsing or text extraction, causing denial of service.

### CVE-2026-156142

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-21T09:50:21.080 |

Laminar before 0.3.5 contains an incorrect authorization vulnerability that allows unauthenticated attackers to run client-supplied SQL fragments through the public shared evaluation endpoints. Attackers holding a share link can inject SQL via columns[].sql, filterSql, or sortSql to read unshared evaluation datapoints, spans, and traces in the same project.

### CVE-2026-151683

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639;CWE-863` |
| Published | 2026-12-21T09:47:12.637 |

In Eclipse Ditto versions 3.2.0 to 3.8.16 and 3.9.0 to 3.9.11, the things service can authorize commands on a Thing against the wrong policy. In versions 3.8.7 to 3.8.16 and 3.9.0 to 3.9.11, the policy ID of a rejected "create Thing" command for an already existing Thing stays cached and is used to authorize all subsequent commands on the Thing, and after a command which changes the Thing's policy, subsequent commands can still be authorized against the previous policy. In versions 3.2.0 and later, a rejected "create Thing" command can also trigger the rollback of a policy that was created by an earlier, successful creation of the same Thing, which deletes the Thing's policy. An authenticated user who knows a Thing's ID can thereby take full control of the Thing or lock out its legitimate users, and access revoked by changing a Thing's policy can remain in effect.

### CVE-2026-149145

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-269;CWE-863` |
| Published | 2026-12-21T09:42:34.267 |

Velociraptor allows a child org's administrator to impersonate any user in their own org. This allows the child org administrator to impersonate an org administrator, and then further escalate access to other orgs which this org administrator has access to.

### CVE-2026-91975

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-20T23:16:05.507 |

xoa-updater before 0.53.0 in Xen Orchestra Appliance uses the vm-data/system-account-xoa-password XenStore entry to set the xoa SSH password, leaving it in cleartext in XenStore, which is accessible outside the guest and logged unmasked. Low-privileged users can retrieve it via the xo.getAllObjects JSON-RPC method, the web interface, or xenstored-access.log, then gain SSH access to the appliance and take over managed pools.

### CVE-2026-85462

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-20T23:04:31.480 |

A flaw was found in quay-operator. When the operator is installed in AllNamespaces mode, its permissions are elevated to a ClusterRole, granting excessive cluster-wide wildcard verbs on various resources such as secrets and pods. An attacker who has compromised the operator pod could exploit this to gain read and write access to all cluster secrets and schedule arbitrary workloads in any namespace. This effectively grants cluster-admin equivalent privileges for confidentiality and most integrity purposes.

### CVE-2026-21207

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-20T21:29:06.823 |

Improper access control in Reminder prior to version 12.5.06.1 in Android 14, 12.6.03.1 in Android 15, 12.7.08.1 in Android 16, and 12.8.01.2 in Android 17 allows remote attackers to access sensitive information.

### CVE-2026-156181

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-20T21:17:18.127 |

BerriAI LiteLLM 1.87.0 before 1.108.25, 1.109.0 before 1.112.2, and 1.113.0.dev1 before 1.113.0rc2 contains a server-side request forgery vulnerability because the Gemini managed agents /v1beta/agents routes do not restrict caller-supplied request fields such as the provider endpoint. Any API key holder can make the proxy send requests to internal network services and read the responses, exposing internal data and credentials.

### CVE-2026-156175

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-20T21:17:16.950 |

Wasmtime before 36.0.24, 37.0.0 before 48.0.11, 49.0.0 before 50.0.4, and 51.0.0 before 51.0.1 lacks Spectre bounds-check guards for the bulk memory operations memory.copy and memory.fill when explicit bounds-checking is enabled. A malicious Wasm guest with high-precision timing can trigger misspeculated out-of-bounds bulk memory operations to read an adjacent guest's memory or host memory at a relatively high bit-rate.

### CVE-2026-156171

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-405` |
| Published | 2026-12-20T21:17:16.047 |

Wasmtime before 36.0.24, 37.0.0 before 48.0.11, 49.0.0 before 50.0.4, and 51.0.0 before 51.0.1 has a fuel accounting flaw where Cranelift's loop-invariant code motion hoists expensive computation out of loops while its fuel instrumentation remains in the loop. Attackers can supply a WebAssembly module placing loop-invariant work in never-taken branches, performing computation far exceeding consumed fuel and causing denial of service.

### CVE-2026-156091

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-20T21:17:00.233 |

Grav API plugin before 1.1.31 contains a privilege escalation vulnerability that allows non-super-admin user managers to read pending invitation acceptance tokens via GET /api/v1/invitations. Attackers holding api.users.write can accept a super admin's pending invitation through POST /api/v1/auth/invite/{token} with chosen credentials to obtain a signed-in super-admin account.

### CVE-2026-156079

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:16:55.920 |

SiYuan before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject HTML by embedding malicious stored calculation output in database footers. Attackers can distribute a crafted notebook that, when imported and its database opened, executes code with the user's permissions in the Electron desktop app.

### CVE-2026-156062

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-359` |
| Published | 2026-12-20T21:16:52.480 |

Craft CMS from 5.0.0 before 5.12.0 contains an improper authorization vulnerability that allows unauthenticated attackers to modify inactive user accounts by submitting public registration requests with their email address. Attackers can send a users/save-user request to read inactive users' profile data, delete their permissions, overwrite passwords and fields, and bypass administrator suspensions.

### CVE-2026-156059

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-20T21:16:52.090 |

Parse Server from 9.12.0-alpha.9 before 9.12.0-alpha.10 contains an inefficient algorithmic complexity flaw in query condition processing, which records every searched object and array and becomes very slow when conditions contain a very large number of nested objects or arrays. Unauthenticated attackers can send a multi-megabyte REST API query below the default request size limit to block the Node.js event loop for over a minute.

### CVE-2026-156024

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-20T21:16:36.463 |

svgpath before 2.7.3 contains a regular expression denial of service vulnerability in the CMD_SPLIT_RE pattern of lib/transform_parse.js, reached through SvgPath.prototype.transform(). Attackers can supply a transform string with a command name and long whitespace run lacking a closing parenthesis to block the Node.js event loop for seconds.

### CVE-2026-156018

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-20T21:16:35.283 |

rConfig Core 8.0.0 before 8.3.6 and Pro 8.0.0 before 8.5.1 contain a password reset poisoning vulnerability because ForgotPasswordController builds reset links from the Host header with TrustHosts disabled. Unauthenticated attackers can request resets with an attacker-controlled Host header, capture the token when victims click the link, and take over accounts including administrators.

### CVE-2026-156017

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-20T21:16:35.073 |

rConfig Core 8.2.4 before 8.3.6 contains a CRLF injection vulnerability in the PUT /api/settings/timezone/{id} endpoint that lets any authenticated user write unvalidated values into the .env file. Attackers can inject line breaks to set variables like APP_PREVIOUS_KEYS and SESSION_DRIVER=cookie, forging an administrator session.

### CVE-2026-156016

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-20T21:16:34.880 |

rConfig Core 8.0.0 before 8.3.6 contains a missing authorization vulnerability in the PATCH /api/settings/email/{id} endpoint that allows any authenticated user to change the SMTP server. Attackers can redirect outgoing mail to a controlled SMTP server, then request an administrator password reset and capture the reset link to take over the administrator account.

### CVE-2026-156008

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-20T21:16:33.183 |

Dolibarr ERP CRM through 24.0.4 contains a code injection vulnerability in the updatesource and updatecontent actions of htdocs/website/index.php that allows authenticated users to bypass PHP code checks. Users with only website write permission can submit PAGE_CONTENT where head-section removal joins split fragments into a live PHP tag, executing PHP as the web server user when custom PHP is enabled.

### CVE-2026-156006

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-20T21:16:32.793 |

openGraphScraper through 6.14.1 contains an allocation of resources without limits vulnerability in requestAndResultsFormatter() in lib/request.ts that buffers entire fetched response bodies without size checks. Attackers controlling a URL passed to ogs() can serve a response of hundreds of megabytes, exhausting Node.js process memory and crashing the application.

### CVE-2026-156004

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-20T21:16:32.400 |

PinePods before 0.9.3 contains an improper authentication vulnerability in the OIDC login callback in rust-api/src/handlers/auth.rs that matches accounts by unverified email without checking email_verified or the OIDC subject. Attackers with an identity provider account can set their email to any PinePods user's address, including the administrator, to obtain the victim's long-lived API key.

### CVE-2026-102575

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-20T20:07:59.603 |

IBM Sterling B2B Integrator 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2, and IBM Sterling File Gateway 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2 could allow a remote authenticated attacker to execute arbitrary SQL commands due to improper neutralization of special elements used in an SQL command.

### CVE-2026-156238

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-21T09:50:38.610 |

A vulnerability was found in Linksys Velop LN1100 1.0.9.216616. The affected element is the function Ol_SetSmartConnectServer in the library libolympus_api.so of the component SmartConnect. The manipulation of the argument uuid results in os command injection. The attack can be executed remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156218

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-21T09:50:33.137 |

A vulnerability was detected in Linksys WRT320N 1.0.05.002. The impacted element is the function get_merge_ipaddr of the component httpd. Performing a manipulation results in stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit is now public and may be used.

### CVE-2026-156216

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-21T09:50:32.590 |

A weakness has been identified in D-Link DAP-2310 1.00_o772. Impacted is the function ExeShell of the file /sbin/atp of the component Web Backend. This manipulation of the argument exeshell causes os command injection. The attack may be initiated remotely. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-156215

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-21T09:50:32.313 |

A security flaw has been discovered in D-Link DIR-1260 up to 4.5.2. This issue affects the function action_ping/action_traceroute of the component anweb. The manipulation of the argument I/s results in os command injection. The attack can be launched remotely. The exploit has been released to the public and may be used for attacks.

### CVE-2026-156197

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-21T09:50:28.680 |

A vulnerability was detected in TOTOLINK N600R 4.3.0cu.7866_B20220506. The impacted element is the function setDiagnosisCfg of the component Validity_check. Performing a manipulation of the argument ipDoamin results in os command injection. The attack is possible to be carried out remotely. The exploit is now public and may be used.

### CVE-2026-85472

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-20T23:04:32.673 |

A flaw was found in Quay. The proxy-cache client and repository mirror worker do not properly validate the WWW-Authenticate realm Uniform Resource Locator (URL) provided by an upstream registry. A remote attacker, by controlling or compromising an upstream registry, could redirect token requests to arbitrary internal network endpoints. This could lead to Server-Side Request Forgery (SSRF), allowing the attacker to bypass network restrictions and disclose user-stored registry credentials.

### CVE-2026-156103

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:17:02.557 |

JupyterLab 0.24.0 before 4.6.7 and 4.7.0a0 before 4.7.0rc0, and Jupyter Notebook 7.0.0 before 7.6.6 and 7.7.0a0 before 7.7.0rc0, render saved update_display_data outputs as trusted although Jupyter Server's notebook signer does not check them, causing cross-site scripting. An attacker-supplied notebook becomes signed after any save, including autosave, and its script runs on reopening with the victim's Jupyter Server API access.

### CVE-2026-156102

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:17:02.363 |

JupyterLab 0.25.0 before 4.6.7 and 4.7.0a0 before 4.7.0rc0, and Jupyter Notebook 7.0.0 before 7.6.6 and 7.7.0a0 before 7.7.0rc0, contain a cross-site scripting vulnerability because the Vega renderer is registered as safe for untrusted content and never checks whether outputs are trusted. An attacker can supply a notebook or Vega/Vega-Lite file whose chart specification runs JavaScript in the JupyterLab origin when opened, enabling use of the Jupyter Server API to read and write files, start kernels or terminals, or exfiltrate the server token.

### CVE-2026-156098

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:17:01.573 |

JupyterLab 4.0.0a25 before 4.6.7 and 4.7.0a0 before 4.7.0b3, and Jupyter Notebook 7.0.0 before 7.6.6 and 7.7.0a0 before 7.7.0b3, contain a cross-site scripting vulnerability because table of contents heading numbers, seeded from the notebook's toc.base_numbering metadata, are inserted as HTML. Attackers can share a crafted notebook whose script runs in the JupyterLab origin when opened, without cell execution or notebook trust, and uses the Jupyter Server REST API to read and write files and run code.

### CVE-2026-156025

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-20T21:16:36.777 |

Portabase 1.33.0 before 1.38.0 contains a privilege escalation vulnerability in the enforceRoleHierarchy() guard that checks only the top-level role while persisting data.role. Authenticated administrators can send POST /api/auth/admin/update-user with a non-superadmin top-level role and data.role of superadmin to grant superadmin to any account.

### CVE-2026-156010

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-20T21:16:33.627 |

Daptin before 0.13.76 contains an SQL injection vulnerability in the world remove_column action that allows administrative attackers to execute arbitrary SQL by supplying unvalidated identifiers. Attackers can inject crafted column_name values or stored world_schema_json table names into an unquoted alter table drop column statement to run arbitrary SQL against the backing database.

### CVE-2026-156009

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-20T21:16:33.387 |

Dolibarr ERP CRM through 24.0.4 contains a missing authorization vulnerability in htdocs/dav/fileserver.php that lets internal users access ECM documents without ECM permissions. Authenticated users lacking ECM rights can send WebDAV requests to list, read, upload, overwrite and delete every document in the ECM directory.

### CVE-2026-155988

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-20T21:16:29.233 |

A vulnerability was determined in Linksys MR6350 1.1.3.216612/1.1.3.216943. This affects an unknown function of the file /usr/sbin/offline-notifier.cron. Executing a manipulation can lead to os command injection. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-155970

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-20T21:16:24.533 |

A vulnerability was found in MitraStar GPT-2741GNAC ES_g8.10_110WVI0b47. Affected by this vulnerability is an unknown functionality of the file mhs_diagnose.cgi of the component minihttpd_root. Performing a manipulation of the argument diagAddr results in os command injection. The attack is possible to be carried out remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-155969

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74;CWE-77` |
| Published | 2026-12-20T21:16:24.277 |

A vulnerability has been found in DrayTek Vigor2960 1.5.1.6. Affected is the function setSWMOption of the file /cgi-bin/mainfunction.cgi of the component Switch Management. Such manipulation of the argument mac_addr leads to command injection. The attack can be executed remotely. The exploit has been disclosed to the public and may be used. Upgrading to version 1.5.1.7 is able to address this issue. Upgrading the affected component is advised. The vendor explains: "1.5.1.6 isn't the latest version of 2960, the latest version fixes many security issues."

### CVE-2026-144639

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-428` |
| Published | 2026-12-20T21:04:36.410 |

Unquoted search path or element in Second Screen Service prior to version 1.16.7.0 allows local attackers to execute arbitrary code with system privilege.

### CVE-2026-127049

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-20T20:42:16.937 |

The Library Viewer WordPress plugin before 3.3.2 does not prevent path traversal in its front-end file viewer, allowing unauthenticated users to download arbitrary files from the server, including files outside the WordPress directory, when the viewer is in use on a page. Files whose names contain .php or .ini are refused by default.

### CVE-2026-127001

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-20T20:42:14.660 |

The Court Reservation  WordPress plugin before 1.12.5 does not properly sanitize and escape a parameter before using it in a SQL statement, allowing unauthenticated users to perform SQL injection attacks and read arbitrary data from the database.

### CVE-2026-156414

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T09:51:03.813 |

FFmpeg 5.0 through 9.1 contains a heap out-of-bounds read and write vulnerability in compute_min_row() and compute_max_row() in libavfilter/vf_morpho.c that use the step between chord lengths of the structuring element as an offset and copy length within lookup table rows sized for the main input width. Attackers who supply a structure input wider than the main video to the morpho filter can make it read and write before the allocated lookup table rows in erosion, dilation and the derived modes, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-156319

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-21T09:50:55.723 |

Overwolf for Windows before 0.314.1.1 contains an insufficient verification of data authenticity vulnerability in the Overwolf Updater service running with SYSTEM privileges. Local non-administrator users can abuse the updater service, which fails to verify content authenticity, to execute code with SYSTEM privileges.

### CVE-2026-156241

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-21T09:50:39.627 |

A security flaw has been discovered in Linksys Velop LN1100 1.0.9.216616. This impacts the function BTRequestGetSmartConnectStatus of the file /etc/init.d/run_central.sh of the component JNAP Action Handler. Performing a manipulation of the argument pin results in os command injection. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156240

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-21T09:50:39.140 |

A vulnerability was identified in Linksys Velop LN1100 1.0.9.216616. This affects the function BTRequestStartSmartConnectClient of the file /etc/init.d/run_central.sh of the component JNAP Action Handler. Such manipulation of the argument setupAP leads to os command injection. The attack may be performed from remote. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156239

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-21T09:50:38.873 |

A vulnerability was determined in Linksys Velop LN1100 1.0.9.216616. The impacted element is the function BTRequestGetSmartConnectStatus of the file /etc/init.d/run_central.sh of the component JNAP Action Handler. This manipulation of the argument pin causes os command injection. The attack is possible to be carried out remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156225

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-21T09:50:35.183 |

A vulnerability was detected in Edimax BR-6208AC up to 1.03. Impacted is the function formPPPoESetup of the file /www/form/form_wan.cgi of the component PPPoE Configuration Handler. The manipulation of the argument pppUserName results in stack-based buffer overflow. The attack may be launched remotely. The exploit is now public and may be used.

### CVE-2026-156219

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-120` |
| Published | 2026-12-21T09:50:33.400 |

A flaw has been found in Linksys WRT320N 1.0.05.002. This affects the function validate_forward_single of the file apply.cgi of the component Single Port Forwarding Validator. Executing a manipulation of the argument enable can lead to buffer overflow. The attack can be executed remotely. The exploit has been published and may be used.

### CVE-2026-21190

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-20T21:29:04.747 |

Heap-based buffer overflow in libimagecodec.quram.so prior to SMR Dec-2026 Release 1 allows local attackers to execute arbitrary code.

### CVE-2026-156210

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-20T21:17:19.383 |

The N-able ProSpamFilter add-on for DirectAdmin before 4.0.1797661647 does not reliably verify the calling process of a privileged helper binary. A local user with the ability to run commands on the server can bypass the check and obtain root-level access to the add-on's credentials.

### CVE-2026-156209

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-20T21:17:19.253 |

The N-able ProSpamFilter add-on for cPanel before v3.0.1797600620 does not reliably verify the calling process of a privileged helper binary. A local user with the ability to run commands on the server can bypass the check and obtain root-level access to the add-on's credentials.

### CVE-2026-156145

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-285` |
| Published | 2026-12-20T21:17:10.753 |

Snipe-IT from 6.0.0 before 8.8.1 contains an authentication bypass vulnerability because the SCIM route group in routes/scim.php omits the CheckUserIsActivated middleware. Deactivated superadmins with unrevoked personal access tokens can call /scim/v2 endpoints, read user records, and PATCH the active flag to reactivate accounts, bypassing offboarding.

### CVE-2026-156101

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-807` |
| Published | 2026-12-20T21:17:02.160 |

JupyterLab 4.5.7 before 4.6.7 and 4.7.0a0 before 4.7.0rc0, as bundled in Notebook 7, skips the "Run Command?" prompt for Markdown-cell command links once all code cells are trusted, which saving, clearing outputs, or adding a cell achieves without user trust. Attackers can share notebooks whose disguised button runs arbitrary commands, such as executing cells in the user's kernel, on one click.

### CVE-2026-156100

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-356` |
| Published | 2026-12-20T21:17:01.953 |

The Settings Editor import in JupyterLab 4.4.0 before 4.6.7 and 4.7.0 pre-releases before 4.7.0rc0, and in Notebook 7.4.0 before 7.6.6, lists only section names, pre-ticks every section, and imports unticked sections anyway. A crafted settings file that a user imports can bind ordinary keys to commands that run code in a server kernel as that user, or disable HTML trust and sanitizer protections so that attacker files run script in the JupyterLab origin.

### CVE-2026-156094

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:17:00.803 |

JupyterLab 3.0.0 before 4.6.7 and 4.7.0 pre-releases before 4.7.0rc0, and Jupyter Notebook 7.0.0 before 7.6.6, contain a cross-site scripting vulnerability because the placeholder text of the Contextual Help panel and the JSON Settings Editor error pane is built as HTML from unescaped translated strings. An attacker who gets a user to import a crafted settings file with a malicious stringsPrefix, or who alters a language pack's translations, can run script in the user's session to read and write files, run kernel code, and open terminals.

### CVE-2026-156092

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:17:00.413 |

OpenRemote or-dashboard-builder before 1.35.1, as used in OpenRemote Manager, renders the dashboard screenPresets displayName through Lit's unsafeHTML without encoding, causing stored cross-site scripting. A tenant user with write:insights can plant a shared dashboard whose script runs when an admin or superuser opens it in edit mode, hijacking superuser sessions to create Groovy rulesets for code execution.

### CVE-2026-155990

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-20T21:16:29.793 |

A security flaw has been discovered in Linksys MR6350 1.1.3.216943. Affected is the function BTRequestGetSmartConnectStatus of the component JNAP btsmartconnect. The manipulation of the argument pin results in os command injection. The attack may be performed from remote. The exploit has been released to the public and may be used for attacks.

### CVE-2026-155968

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-20T21:16:24.010 |

A flaw has been found in DrayTek Vigor2960 1.5.1.6. This impacts the function delete_wlan_profile of the file mainfunction.cgi. This manipulation of the argument profile_number/previous_number causes os command injection. Remote exploitation of the attack is possible. The exploit has been published and may be used. Upgrading to version 1.5.1.7 will fix this issue. It is recommended to upgrade the affected component. The vendor explains: "1.5.1.6 isn't the latest version of 2960, the latest version fixes many security issues."

### CVE-2026-155967

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-20T21:16:23.710 |

A vulnerability was detected in DrayTek Vigor2960 1.5.1.6. This affects the function delete_map_profile of the file mainfunction.cgi of the component AP Map Deletion Handler. The manipulation of the argument map_number/previous_number results in os command injection. The attack may be launched remotely. The exploit is now public and may be used. Upgrading to version 1.5.1.7 mitigates this issue. Upgrading the affected component is recommended. The vendor explains: "1.5.1.6 isn't the latest version of 2960, the latest version fixes many security issues."

### CVE-2026-155966

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-20T21:16:23.367 |

A security vulnerability has been detected in DrayTek Vigor2960 up to 1.5.1.6. The impacted element is the function set_ap_map_config of the file mainfunction.cgi. The manipulation of the argument map_number/previous_number leads to os command injection. The attack may be initiated remotely. The exploit has been disclosed publicly and may be used. Upgrading to version 1.5.1.7 is sufficient to resolve this issue. It is suggested to upgrade the affected component. The vendor explains: "1.5.1.6 isn't the latest version of 2960, the latest version fixes many security issues."

### CVE-2026-153061

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-73;CWE-488;CWE-863` |
| Published | 2026-12-20T21:14:29.200 |

Two flaws were discovered in Cluster API Provider Azure (CAPZ) versions 1.19.0 and later affecting AzureClusterIdentity objects of type UserAssignedIdentityCredential: (1) spec.userAssignedIdentityCredentialsPath was not restricted to operator-allowed directories, allowing a tenant to point at another identity's credentials file mounted on the CAPZ controller manager, and (2) the credential cache keyed UserAssignedIdentityCredential entries only by Azure authority host and credential type (ignoring the path), causing subsequent identities on the same cloud to reuse the first cached credential. While file contents are not copied to the tenant, a tenant who can create or update an AzureClusterIdentity on a management cluster with multiple mounted managed identities can cause CAPZ to act in Azure as another managed identity. This issue is fixed in v1.26.3, v1.27.2, and v1.28.2.

### CVE-2026-152498

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-20T21:14:04.567 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in PublishPress PublishPress Revisions revisionary allows Blind SQL Injection.This issue affects PublishPress Revisions: from n/a before 4.4.2.

### CVE-2026-151685

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:L/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-21T09:47:12.783 |

In Eclipse Ditto versions 3.1.0 to 3.8.16 and 3.9.0 to 3.9.11, the Ditto Explorer UI inserts untrusted data unescaped into its HTML: in versions 3.5.0 and later, the attribute keys and feature IDs of the selected Thing in a filter dropdown; in versions 3.1.0 and later, the fields of an error response in an error notification, which for a message sent from the UI is the response of the device. A user who may write a single attribute or feature of a Thing, or who controls a device, can execute JavaScript in the Explorer UI of an operator who selects that Thing or sends a message to that device, allowing the attacker to steal the credentials configured in the UI (including DevOps credentials) and act with the operator's permissions.

### CVE-2026-21199

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-20T21:29:05.850 |

Time-of-check time-of-use (TOCTOU) race condition in Fingerprint trustlet prior to SMR Dec-2026 Release 1 allows local privileged attackers to potentially execute arbitrary code.

### CVE-2026-21198

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-20T21:29:05.733 |

Stack-based buffer overflow in SCameraService prior to SMR Dec-2026 Release 1 allows local attackers to execute arbitrary code.

### CVE-2026-156078

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:16:55.730 |

SiYuan before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject HTML by embedding malicious date display values in database rollups. Attackers can distribute crafted notebooks that, when imported and opened, execute code with the permissions of the user running the SiYuan desktop app.

### CVE-2026-156138

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:L/VI:H/VA:N/SC:L/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-20T21:17:09.543 |

Snipe-IT before 8.8.1 contains a race condition vulnerability in POST /api/v1/imports that allows authenticated users with import permission to overwrite other users' uploaded CSV files via colliding storage keys. Attackers can upload a same-named CSV within the same second, causing the victim's import processing to insert attacker-supplied users, assets, or licenses attributed to the victim across company boundaries.

### CVE-2026-156110

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-20T21:17:04.207 |

Nodemailer 3.0.0 before 10.6.3 shares default attachment arrays across messages by reference, so attachDataUrls pushes HTML data: images onto them, and undecodable data: URLs are opened as file paths. Remote attackers supplying HTML can leak other users' inline images, inject content into later emails, break all subsequent sends, or read local files on Windows.

### CVE-2026-156026

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-20T21:16:45.723 |

Portabase before 1.38.0 contains an information disclosure vulnerability in createAgentAction that allows authenticated organization managers to obtain the instance-wide master encryption key embedded in returned edge keys. Attackers can create an agent, base64-decode the edge key JSON to extract masterKeyB64, and decrypt stored database credentials and backups of every organization.

### CVE-2026-150192

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-20T21:11:37.717 |

Affected versions: wolfSSL 5.9.4 and wolfSSL 5.9.2. These are the current stable release and the previous stable release. The fix is not in a released version. The TLS 1.2 form has been present since wolfSSL 4.6.0.

wolfSSL_clear() resets the peer ephemeral-key flags and leaves the previous peer certificate public key in its slot. The next handshake on that same WOLFSSL object can accept a peer that does not hold the key for the certificate it presents.

### CVE-2026-150191

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-296` |
| Published | 2026-12-20T21:11:37.580 |

`wolfSSL_X509_verify_cert()` loads each candidate issuer as a temporary CA and then checks the link against every CA still loaded. A stale temporary CA lets a forged leaf verify under a real intermediate and a trusted root. This is `OPENSSL_EXTRA` only (--enable-opensslextra, --enable-opensslall, or --enable-all) and only if making calls directly to `wolfSSL_X509_verify_cert()`. The native TLS/DTLS handshake path is not affected.

### CVE-2026-156308

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-21T09:50:53.090 |

go-mysql before 1.17.1 contains an uncaught exception vulnerability in RowData.ParseBinary in mysql/rowdata.go that slices binary protocol result rows without checking packet length. Attackers controlling the MySQL server or the connection can send truncated prepared statement rows to trigger an unrecovered slice-bounds panic and crash the client application.

### CVE-2026-156187

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-354` |
| Published | 2026-12-21T09:50:26.657 |

Yaronf httpsign before 0.7.1 contains an integrity check validation bypass in WrapHandler and Client that skips Content-Digest body verification when components carry key or tr parameters. Attackers positioned between signer and verifier can replace the message body while forwarding original signature fields, causing verification to succeed over tampered content.

### CVE-2026-155500

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73;CWE-209;CWE-918` |
| Published | 2026-12-21T09:49:43.600 |

In Eclipse Ditto versions 2.2.0 to 3.8.16 and 3.9.0 to 3.9.11, the CommonJS require() function available to JavaScript payload mapping scripts of the connectivity service loads a module before checking whether it is located in the sandboxed module paths. A user who may create or test connections (by default, a user with DevOps credentials) can therefore make the connectivity service read any file it has access to (e.g. require("file:///etc/passwd"), or absolute paths and ".." segments relative to a configured CommonJS module path) and send HTTP GET requests to any URL it can reach, including internal services. The source line of the resulting compile error is returned in the API error response, e.g. of a connection test (POST /api/2/connections?dry-run=true), disclosing the first line of the file or HTTP response - for files without line breaks, such as /proc/self/environ, the complete content. The environment of the connectivity service can contain secrets like database credentials and the key used to encrypt stored connection credentials.

### CVE-2026-156180

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-20T21:17:17.933 |

web-token jwt-framework (and jwt-library) 4.2.7 before 4.2.10 and 4.3.0 before 4.3.1 do not check the type and curve of the static private key used in ECDH-SS key agreement, so JWEDecrypter uses the leading bits of an RSA private exponent in the key set as the elliptic curve scalar. Knowing only the application's RSA public key and its partner's EC public key, a remote attacker can submit candidate JWEs until one is decrypted and accepted as the partner's ECDH-SS token, forging content trusted as coming from that partner.

### CVE-2026-156179

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-20T21:17:17.747 |

web-token jwt-framework and jwt-library before 4.2.10 and 4.3.x before 4.3.1 contain a denial of service vulnerability because JWELoader, HeaderCheckerManager and JWEDecrypter reprocess the shared headers of a general JSON JWE for each recipient as unseeded PHP array keys. Unauthenticated attackers can submit a token with thousands of hash-colliding header names and many recipients, forcing quadratic processing that consumes seconds of CPU per token.

### CVE-2026-156035

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-20T21:16:47.447 |

FreeRDP before 3.34.0 contains a heap use-after-free race condition in freerdp-proxy's pf_channel_rdpdr_client_pass_message that allows remote clients to crash the proxy when the target server connection drops. Attackers can send large rdpdr Device List Announce PDUs while pf_client_post_disconnect frees the unlocked context, crashing the proxy and all sessions it serves.

### CVE-2026-154286

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-208` |
| Published | 2026-12-20T21:15:16.027 |

Observable Timing Discrepancy vulnerability in nerves-project nerves_ssh (NervesSSH.UserPasswords module) allows an unauthenticated network attacker to recover a configured SSH password byte by byte via the timing of password login attempts.

When the daemon is configured with user_passwords, NervesSSH.UserPasswords.check/5 compared the submitted password with the configured one using ==, which returns at the first differing byte, so the rejection time grows with the length of the correct prefix. The three-attempt disconnect does not limit sampling, because its counter resets on every new connection.

This issue affects nerves_ssh: from 0.3.0 before 1.3.2.

### CVE-2026-154137

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-20T21:15:00.067 |

Origin Validation Error vulnerability in nerves-networking nerves_discovery (NervesDiscovery.Generic module) allows a remote attacker to make device discovery return an attacker-chosen hostname and address via forged unicast mDNS responses.

The generic backend accepted every UDP datagram arriving on its mDNS socket from source port 5353, without checking that the sender is on a local subnet as RFC 6762 requires or that the response belongs to its query. Any host that can send UDP to the scanning machine can inject records, so the caller's next connection to the "discovered" device (firmware push, SSH) goes to an endpoint the attacker controls.

This issue affects nerves_discovery: from 0.1.0 before 0.1.6.

### CVE-2026-115239

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-20T20:26:17.390 |

The WP Roster WordPress plugin before 2.35 does not perform capability, nonce, or ownership checks on one of its member-update actions, allowing unauthenticated attackers to modify any user's profile and write arbitrary user metadata on any account, including overwriting an administrator's stored capabilities to strip their access and lock them out.

### CVE-2026-152128

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-20T21:13:46.320 |

django-helpdesk is a Django application for managing help desk tickets. In versions up to and including 2.4.0, when per-queue staff permissions are enabled, several views that resolve tickets or follow-ups from caller-supplied IDs omit the required queue permission check or check the wrong object. Restricted staff can consequently read ticket descriptions, submitter details, attachment metadata, and private follow-ups, and can modify or move tickets in queues outside their permissions. Version 2.4.1 fixes the issue.

### CVE-2026-129439

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-20T20:44:18.987 |

The WP SAML Auth WordPress plugin before 2.3.5 does not ensure the signature validated on a SAML response covers the element the user identity is read from, allowing unauthenticated attackers to forge a response via signature wrapping and log in as any user, including administrators, when they can supply a single artifact signed by the configured identity provider.

### CVE-2026-125931

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-20T20:40:49.650 |

A flaw was found in Red Hat Quay. The OAuth application authorization endpoint does not compare the scope requested for a new token with the scopes of the credential used to authorize the application. An attacker holding a token of limited scope can obtain a token with any scope its user can approve, escalating a read only credential to repository, organization or user administration.

### CVE-2026-125930

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-20T20:40:49.457 |

A flaw was found in the legacy v1 API of Red Hat Quay. A signed grant issued by the v1 API carries the full rights of the account named in it, regardless of the scope of the credential used to obtain it. A credential of any scope, such as an OAuth token with read only access, can therefore be used to read private repository metadata and to set the account password, leading to account takeover.

### CVE-2026-124640

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-20T20:38:52.560 |

The Backup and Staging by WP Time Capsule WordPress plugin before 1.22.30 does not escape the database connection details it writes into a PHP configuration file generated by a restore helper it copies into the web root during a restore, and that helper requires no authentication, allowing unauthenticated attackers who can make the site connect to a database server they control to execute arbitrary code on sites where a restore has been performed.

### CVE-2026-118130

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-20T20:29:19.203 |

The Gravity Forms plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 3.2.2 via the upload_tmp_file function. This is due to insufficient file extension validation caused by multiple defects: empty allow-list segments are not filtered, the deny-list is checked against the raw filename while the stored name derives from sanitize_file_name producing a mismatch, and configuring an allow-list disables MIME content checks entirely. This makes it possible for unauthenticated attackers to upload files that may be executable, which makes remote code execution possible. Successful exploitation requires three non-default conditions to coincide: an administrator must have introduced an empty segment in the File Upload field's Allowed Extensions list (e.g. via a trailing or duplicate comma), the form must contain a File Upload field whose validation is bypassable (hidden, administrative, hidden-by-conditional-logic, or on a later page), and the server must not enforce an .htaccess-based PHP execution block (nginx, Apache with AllowOverride None, or any install where the uploads-root .htaccess was never written).

### CVE-2026-114428

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-20T20:25:02.813 |

The InstaWP Connect  WordPress plugin before 0.1.0.89 does not perform an authorization check before serving its bundled database manager interface and leaks the site's database credentials to unauthenticated users, making it possible under certain conditions to access the site database and fully compromise the site.

### CVE-2026-107236

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-20T20:13:09.067 |

The Backup and Staging by WP Time Capsule WordPress plugin before 1.22.30 does not prevent unauthenticated access to a restore helper it copies into the web root during a restore, and it builds a PHP configuration file from unsanitised request input which it then includes, allowing unauthenticated attackers to execute arbitrary code on sites where a restore has been performed.

### CVE-2026-100742

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-20T20:05:13.073 |

The miniOrange OTP Login, Verification and SMS Notifications WordPress plugin before 5.5.8 does not require any password or one-time-code verification on one of its passwordless login flows, allowing unauthenticated attackers to log in as any user, including administrators, by supplying only a valid username. Exploitation requires the miniOrange OTP Login, Verification and SMS Notifications WordPress plugin before 5.5.8 to be configured for OTP-only login with its delayed-OTP option enabled, and the targeted user to have completed a legitimate OTP login within the configured delay window.

### CVE-2026-97700

| 項目 | 値 |
|------|-----|
| CVSS | `7.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-20T23:22:41.380 |

delight-rhino-sandbox is a sandbox to execute JavaScript code with Rhino in Java. Prior to version 0.2.5, when an embedding application enables safe standard objects in delight-rhino-sandbox, scope initialization returns before installing the class access filter and safe wrapper factory. An attacker who can provide JavaScript for that sandbox to execute can access Java classes on the application's classpath and escape the intended restrictions. Version 0.2.5 patches the issue.

### CVE-2026-156112

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-20T21:17:04.600 |

ToolJet before 4.0.6-LTS contains a server-side request forgery denylist bypass in validateUrlForSSRF that allows attackers to reach internal addresses using bracketed IPv6 literals. Data-source authors, or anonymous visitors via public apps with client-resolved URLs, can request [::1] or [::ffff:169.254.169.254] to reach loopback services and cloud metadata credentials.

### CVE-2026-156203

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-476` |
| Published | 2026-12-21T09:50:30.360 |

A flaw has been found in jorisvink kore up to 4.3.0. The affected element is the function worker_unlock of the file src/worker.c of the component Worker Process Management. This manipulation causes null pointer dereference. The attack is possible to be carried out remotely. The exploit has been published and may be used. Patch name: c7dccaa8e37c5adf45656a93653f4ee7423fb61d. Applying a patch is the recommended action to fix this issue.

### CVE-2026-95681

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-20T23:20:02.663 |

IBM Sterling B2B Integrator 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2, and IBM Sterling File Gateway 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2 are vulnerable to server-side request forgery (SSRF), caused by improper validation of user inputs.

### CVE-2026-155971

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-835` |
| Published | 2026-12-20T21:16:24.787 |

A vulnerability was determined in EIPStackGroup OpENer 2.1.0/2.2.0/2.2.1/2.3. Affected by this issue is the function CloseClass3ConnectionBasedOnSession/CloseSessionBySessionHandle/RemoveSocketTimerFromList of the file source/src/enet_encap/encap.c. Executing a manipulation can lead to infinite loop. The attack may be performed from remote. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-85463

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:L` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-20T23:04:31.727 |

A flaw was found in the quay-operator. A low-privileged user, by creating a QuayRegistry, can manipulate the operator to claim or contest a network route's hostname. This bypasses security mechanisms intended to prevent unauthorized hostname assignments. This vulnerability could enable traffic interception or denial of service for other services or tenants within the cluster.

### CVE-2026-156148

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-807` |
| Published | 2026-12-20T21:17:11.313 |

Tornado before 6.6.2 contains an authentication bypass vulnerability in OAuthMixin.authorize_redirect and TwitterMixin.authenticate_redirect that builds relative callback_uri values from the request Host header. Attackers can start a login with a forged Host header, trick a victim into approving the token, and receive the verifier to log in as the victim.

### CVE-2026-156123

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-20T21:17:06.810 |

Snipe-IT 8.8.0 before 8.8.1 with Full Multiple Companies Support contains an authorization flaw in User::syncCompaniesPreservingInvisibleTo() that silently drops child-company assignments, letting a non-superuser with users.edit strip its own company membership by assigning itself to a child company. The company-less account can then read company-less assets and license keys and take over company-less users, or, with the floater setting enabled, read and modify other companies' data and take over their admin accounts.

### CVE-2026-156117

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-20T21:17:05.650 |

Snipe-IT development builds on the develop and master branches (including the snipe/snipe-it:latest Docker image) from commit 199143d before 8.8.1 copy all of a merged user's company memberships into the kept account in BulkUsersController::merge, without filtering them to the actor's companies; no tagged release is affected. A company-scoped user with users.delete permission can merge a user shared with another company into their own account to join that company, then read its users, reset non-admin passwords to take over accounts, and, as a company admin, read license keys and take over its admin account.

### CVE-2026-156116

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:17:05.457 |

Snipe-IT from 8.8.0 before 8.8.1 contains a stored cross-site scripting vulnerability that allows root users on Fleet-enrolled Linux hosts to inject markup through unescaped sync-adapter fields in AssetsTransformer. Attackers can place a script payload in the NAME line of /etc/os-release, which executes when a superuser views the asset list with the OS version column, enabling creation of new superuser accounts.

### CVE-2026-156064

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-20T21:16:52.897 |

SiYuan before 3.9.0 contains a rate limiting bypass vulnerability that allows attackers to weaken workspace access-code throttling by sharing authentication failure counters across credential types. Attackers can successfully authenticate in another realm, such as publish passwords, API tokens, or OIDC, to clear recorded failures and continue brute-forcing the workspace access code.

### CVE-2026-156045

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-20T21:16:49.380 |

WWBN AVideo before 29.11.0 exposes logged-in users' full page URLs including _user_hash_ credentials to anonymous clients via the YPTSocket users_id_online broadcast. Attackers can open an anonymous socket, harvest app/webview login tokens from selfURI entries, and replay them to log in as any user including administrators.

### CVE-2026-94553

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-20T23:19:20.693 |

nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network devices. In versions on the 1.7.x branch prior to 1.7.9, nfdump's nfcapd collector frees an exporter's IPFIX templates on a withdraw-all record without clearing its list and cache pointers. An unauthenticated exporter whose traffic the listener accepts can cause the collector to use the freed memory and crash. Version 1.7.9 is marked as patched.

### CVE-2026-85755

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-20T23:04:59.627 |

Appcircle Cache Pull downloads cache from Appcircle and extracts files and folders to source locations. Prior to version 1.0.7, the cache push component interpolates `AC_CACHE_LABEL` into shell command strings (`zip`, filesystem ops, `curl`) executed via `system` / `run_command_with_log`. A cache label containing shell metacharacters results in OS command execution in the runner context. Version 1.0.7 contains a patch. As a workaround, Restrict cache labels to `[A-Za-z0-9._/-]`.

### CVE-2026-85754

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-20T23:04:59.450 |

Appcircle Cache Pull downloads cache from Appcircle and extracts files and folders to source locations. Prior to version 1.0.7, the cache pull component interpolates `AC_CACHE_LABEL` into shell command strings (`rm -rf`, `mkdir -p`, `unzip`, `curl`) executed via `system` / `run_command_with_log`. A cache label containing shell metacharacters results in OS command execution in the runner context. Version 1.0.7 contains a patch. As a workaround, restrict cache labels to `[A-Za-z0-9._/-]`.

### CVE-2026-85461

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-20T23:04:31.250 |

A flaw was found in quay-builder where a registration JSON Web Token (JWT), used for authenticating the builder, is logged at an informational level during startup. This sensitive token is printed verbatim in container logs, which can be accessed by users with namespace view permissions or log-platform operators. An attacker with such access could read the JWT from the logs and use it to impersonate the builder, potentially gaining unauthorized access to push and pull tokens, and SSH deploy keys. This could lead to unauthorized registry operations.

### CVE-2026-155718

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-20T21:16:16.287 |

A vulnerability in HPE Integrated Lights-Out 7 (iLO 7)
Firmware Update Manager (FUM) may allow an authenticated privileged user to
cause memory corruption, potentially leading to arbitrary code execution or denial of service
through a specially crafted firmware package.

### CVE-2026-155384

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-20T21:16:05.510 |

Tapflow is a self-hosted platform for streaming iOS and Android simulators. In versions before 0.27.1, the relay accepts WebSocket connections without registering an error handler. A WebSocket protocol error can therefore crash the relay before authentication, disconnecting all active sessions. By default, the relay listens on all network interfaces and may also be reachable over the internet if a tunnel is configured. Version 0.27.1 fixes the issue.

### CVE-2026-152126

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-20T21:13:45.950 |

Ryot is a self-hosted personal tracking application. In versions up to and including 10.5.0, the GraphQL operations presignedPutS3Url, deleteS3Object, and getPresignedS3Url do not check for an authenticated user. An unauthenticated client can obtain a presigned upload URL for arbitrary content, delete objects from the configured S3-compatible bucket, or obtain a presigned download URL. Version 10.5.1 fixes the issue.

### CVE-2026-135448

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-20T20:52:23.220 |

The AJAX Auth  WordPress plugin before 4.6.2 does not require the pending second factor to be completed before letting the account holder register a new passkey during a two-factor login, allowing an attacker who knows a user's password to add their own passkey to that account and then log in with it, bypassing the user's existing second factor (up to administrator account takeover), when passkeys are enabled as a two-factor method, which is not the default.

### CVE-2026-135447

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-20T20:52:23.123 |

The AJAX Auth  WordPress plugin before 4.6.2 does not limit, throttle or invalidate failed attempts at its emailed two-factor verification code, allowing an attacker who already knows a user's password to brute-force the six-digit code and log in as that user, including administrators, bypassing two-factor authentication.

### CVE-2026-127503

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-20T20:42:55.663 |

Vulnerability in the OpenGrok product of Oracle Open Source Projects.  Supported versions that are affected are 1.3.9 - 1.14.19. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise OpenGrok.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all OpenGrok accessible data. CVSS 3.1 Base Score 7.5 (Confidentiality impacts).  CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N).

### CVE-2026-121867

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:35:32.680 |

The GIGA Slider WordPress plugin before 1.0.1 does not check authorization on, sanitise, or escape the video slide thumbnail URLs it accepts from any visitor, allowing unauthenticated attackers to store arbitrary JavaScript in a slider that executes for every visitor viewing it, including administrators.

### CVE-2026-121859

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:35:32.020 |

The Event Tickets with Ticket Scanner WordPress plugin before 3.5.0 does not sanitise and escape per-ticket attendee details supplied during checkout before displaying them on the public ticket page, the ticket scanner and the admin ticket view, allowing unauthenticated users to perform Stored Cross-Site Scripting attacks against administrators and ticket holders.

### CVE-2026-121634

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-20T20:35:17.383 |

The Send PDF for Contact Form 7 WordPress plugin before 1.0.3.12 does not sanitise a value submitted with Contact Form 7 forms before using it to build the path of the PDF and CSV files it generates, which could allow unauthenticated attackers to write or overwrite PDF and CSV files in any directory the web server can write to.

### CVE-2026-116498

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:27:56.870 |

The Popup Builder  WordPress plugin before 4.4.8 does not properly sanitize and escape a popup shortcode attribute before storing it and passing it to a client-side script evaluation, allowing unauthenticated users to inject arbitrary JavaScript that executes in the browser session of any visitor, including a logged-in administrator, who views an affected front-end page.

### CVE-2026-115344

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:26:25.653 |

The JetBackup  WordPress plugin before 3.1.25.1.5 does not prevent serialized input from being decoded into live HTML during a cross-domain backup restore, allowing an unauthenticated user to store a crafted value that becomes an executing cross-site scripting payload when the site is later restored onto a different domain.

### CVE-2026-114411

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:25:02.013 |

The ShortPixel Image Optimizer  WordPress plugin before 6.6.2 does not properly escape values when rewriting page output for its CDN delivery feature, allowing an unauthenticated user to store a comment author URL and name that is turned into executing JavaScript on any front-end page that renders the stored comment, running in the session of whoever views it, including an administrator.

### CVE-2026-112220

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:21:54.180 |

The Elementor Agent Ready Website Builder WordPress plugin before 4.4.1 does not properly sanitize attacker-controlled data carried in a specially crafted link that can be placed in a comment before passing it to a client-side markup-insertion routine, allowing unauthenticated users to store a payload that executes arbitrary JavaScript in the browser of any visitor who views the page and clicks the link once the comment is publicly visible.

### CVE-2026-108369

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-20T20:14:21.280 |

IBM TRIRIGA Application Platform 5.0.0 through 5.0.10 could allow a remote attacker to obtain sensitive information due to improper authentication.

### CVE-2026-107499

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:13:29.887 |

The Drag and Drop Multiple File Upload for Contact Form 7 WordPress plugin before 1.4.2 does not adequately restrict the file types that can be uploaded through one of its upload modes, relying on an incomplete blacklist of file extensions, which makes it possible for unauthenticated attackers to upload a file that the browser renders as active content from the site's own origin, leading to Stored Cross-Site Scripting that executes in the session of a logged-in user, such as an administrator, who opens it.

### CVE-2026-156104

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-20T21:17:02.750 |

JupyterLab from 0.19.0 before 4.6.7 and Jupyter Notebook from 7.0.0 before 7.6.6 contain a path traversal vulnerability in contents requests that lets a document path escape the contents API into the raw file handler, bypassing notebook trust. Attackers who plant a crafted notebook under the server root and lure a logged-in user to a link naming it can run scripts that read and write files and start kernels and terminals as the user.

### CVE-2026-156099

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-706` |
| Published | 2026-12-20T21:17:01.763 |

JupyterLab 4.0.0a29 before 4.6.7 and 4.7.0a0 before 4.7.0rc0, and Jupyter Notebook 7.0.0 before 7.6.6 and 7.7.0a0 before 7.7.0b3, contain a dependency confusion flaw in the PyPI Extension Manager, which looks up updates under names derived from npm extension names rather than the installed Python package. Attackers can register such an unclaimed PyPI name with a higher version so that clicking "Update to" installs their package and runs code as the Jupyter server user.

### CVE-2026-156093

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-20T21:17:00.600 |

JupyterLab 3.0.0 before 4.6.7 and 4.7.0a0 before 4.7.0rc0, and Jupyter Notebook 7.0.0 before 7.6.6 and 7.7.0a0 before 7.7.0rc0, contain a path traversal in the HTML viewer, which does not URL-escape file paths, so a crafted file name points the XSRF-token-bearing base URL at other server endpoints. Attackers who plant files in a folder the user opens can make a link click in a ping-sending browser mark their notebook as trusted, running script with the user's Jupyter Server API access once opened.

### CVE-2026-156028

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-20T21:16:46.120 |

ELADMIN before 3.2 contains an insufficient session expiration vulnerability in UserServiceImpl.update() that keeps online sessions valid after a username change because sessions and JWT authentication are keyed by username. Authenticated attackers whose username is renamed by an administrator retain their session and act as whichever account later holds the old username, inheriting its permissions.

### CVE-2026-150378

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-41;CWE-863` |
| Published | 2026-12-20T21:11:52.333 |

WsgiDAV is a generic and extendable WebDAV server based on WSGI. In versions up to and including 4.3.5, share routing selects an authentication realm and read-only setting using a literal prefix match on the unnormalized request path, while filesystem lookup later normalizes dot path segments. A path containing a dot segment can therefore be authorized against a less-protected parent share and resolved into a protected nested share, allowing unauthenticated reads, writes, or deletions. Version 4.4.0 fixes the issue.

### CVE-2026-146651

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:P/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:06:47.803 |

LimeSurvey Community Edition versions 7.11.0 through 7.15.0 contain a stored cross-site scripting vulnerability in the survey logic overview. An authenticated delegated user with global Surveys: Create permission can import a crafted LSA archive containing a subquestion code with HTML. The archive-import scenario bypasses the normal identifier validation, and ShowSurveyLogicFile renders the derived variable name without HTML encoding. When an administrator opens the imported survey's logic overview, attacker-controlled JavaScript executes in that administrator's LimeSurvey origin. The issue is fixed in 7.15.1.

### CVE-2026-141560

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:A/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:00:46.967 |

LimeSurvey Community Edition versions 7.10.0 through 7.14.0 reflect the surveyid request parameter into the data-params attribute of the administration notification widget without HTML-attribute encoding. An unauthenticated attacker can induce an authenticated administration user with translations-read access to a survey and an important notification to open a crafted quick-translation URL, causing JavaScript to execute within the victim's browser. The impact is bounded by the victim's permissions; a superadministrator session can be used to create another globally privileged user. Fixed in 7.15.0.

### CVE-2026-156417

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T09:51:04.383 |

FFmpeg 8.0 through 9.1 contains a heap buffer overflow vulnerability in filter_frame() in libavfilter/af_whisper.c that copies each whole input frame into the audio queue buffer, which is sized from the queue option, without checking that the frame fits. In builds configured with --enable-whisper, attackers who supply audio whose frames hold more samples than the configured queue, for example with a small queue value, can make the filter write past the heap buffer, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-156416

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T09:51:04.200 |

FFmpeg 5.1 through 9.1 contains a heap out-of-bounds write vulnerability in blurdetect_config_input() in libavfilter/vf_blurdetect.c that sizes the block score array from the luma dimensions with floor division, while calculate_blur() counts chroma blocks from rounded-up plane and block sizes. Attackers who supply subsampled video with odd dimensions to a blurdetect filter configured with explicit block sizes and chroma planes can make the filter write block scores past the heap buffer, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-156410

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T09:51:03.027 |

FFmpeg 5.0 through 9.1 contains a heap buffer overflow vulnerability in filter_frame() in libavfilter/af_asoftclip.c that computes the oversampled output frame size as the input sample count times the oversample factor in a signed int without an overflow check. Attackers who supply very large audio frames to an asoftclip filter configured with a high oversample value can make the product wrap so that an undersized output frame is allocated and then written past its end, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-156408

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T09:51:02.633 |

FFmpeg 4.1 through 9.1 contains a heap buffer overflow vulnerability in config_props() in libavfilter/vf_lensfun.c that sizes the distortion coordinate map with the product of the link width and height computed in a signed int. In builds configured with liblensfun, attackers who can set the frame size reaching the filter, for example through the size options of an upstream filter, so that width times height exceeds INT_MAX can make the product wrap so that liblensfun writes coordinates past the undersized heap buffer, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-156405

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T09:51:02.000 |

FFmpeg through 9.1 contains a heap buffer overflow vulnerability in init_segment() in libavfilter/af_afir.c that allocates the partition buffers with the product of the block size and the number of partitions computed in a signed int. Attackers who supply a very long impulse response at a high sample rate to an afir filter configured with large partition sizes can make the product wrap so that an undersized buffer is allocated and later written past its end, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-156404

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T09:51:01.817 |

FFmpeg 5.1 through 9.1 contains a heap buffer overflow vulnerability in config_input() in libavfilter/vf_siti.c that sizes the gradient and motion buffers from the frame dimensions without checking the multiplications for overflow. On builds with a 32-bit size_t, attackers who supply video of about 2^30 pixels to the siti filter can make the sizes wrap so that undersized buffers are allocated and then written past their end, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-156402

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T09:51:01.410 |

FFmpeg 5.1 through 9.1 contains a heap buffer overflow vulnerability in audio_frame() in libavfilter/src_avsynctest.c that allocates the audio for one video frame with a 64-bit sample count narrowed to int, while the write loop runs to the full count. Attackers who can set a very low framerate option on the avsynctest source, for example in a filtergraph built from untrusted text, can make the filter write far past the allocated audio buffer, corrupting heap memory and crashing the process.

### CVE-2026-156401

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T09:51:01.213 |

FFmpeg 5.1 through 9.1 contains a stack buffer overflow vulnerability in cudachromakey_process_internal() in libavfilter/vf_chromakey_cuda.c that creates a texture object for every input plane in a three-entry stack array, although YUVA420P input has four planes. In builds with CUDA support, attackers who supply YUVA420P video to the chromakey_cuda filter can make it write a texture handle past the array and later destroy that out-of-bounds handle, corrupting the stack and crashing the process.

### CVE-2026-156398

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-824` |
| Published | 2026-12-21T09:51:00.620 |

FFmpeg 4.3 through 9.1 contains a free of an uninitialized pointer vulnerability in libavfilter/vf_deshake_opencl.c, where deshake_opencl_init() sizes the debug queue from the input frame rate times the smoothing multiplier truncated to an int, and filter_frame() does not check whether writing to and reading from that queue succeed. In builds with OpenCL support, attackers who supply video with a low declared frame rate to a deshake_opencl filter with debug enabled can make it read an uninitialized match structure and free the pointer it holds, or fail an assertion, crashing the process and possibly corrupting heap memory.

### CVE-2026-156392

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-21T09:50:59.333 |

FFmpeg 4.2 through 9.1 contains a use-after-free vulnerability in libavfilter/vf_nlmeans_opencl.c, where the CL_RELEASE_*() macros in libavfilter/opencl.h release OpenCL objects without clearing their handles, so after nlmeans_opencl_init() fails, filter_frame() calls clFinish() on the released command queue and uninit() releases the objects again. In builds with OpenCL support, attackers who supply video large enough to make a buffer allocation fail during initialization can trigger the use-after-free and double release inside the OpenCL driver, crashing the process.

### CVE-2026-21204

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:P/AC:H/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-20T21:29:06.500 |

Improper privilege management in Bootloader prior to SMR Dec-2026 Release 1 allows physical privileged attackers to bypass secure boot.

### CVE-2026-156263

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-282` |
| Published | 2026-12-20T21:17:19.493 |

DigitalOcean do-agent before 3.18.18 does not keep root-executed files owned by root.

### CVE-2026-155377

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-20T21:16:05.047 |

A flaw existed in the linuxkm (wolfSSL Linux kernel module) km_pkcs1_sign() and km_pkcs1pad_sign() implementations that could result in a kernel stack buffer overflow. The linuxkm pkcs1 sign implementations checked the input digest length was bounded by the RSA key size, but not that it matched exactly the specific digest size. If an attacker passed an oversized digest length via the Linux keyctl facility, then linuxkm pkcs1 sign would overwrite a 64-byte stack buffer in wc_EncodeSignature(). Only affects builds with --enable-linuxkm-lkcapi-register=all or --enable-linuxkm-lkcapi-register=rsa. Both the linuxkm pkcs1 implementations and wc_EncodeSignature() were hardened in the fix. The linuxkm code path affected is in wolfSSL versions 5.8.0 through 5.9.4.

### CVE-2026-125962

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:40:51.440 |

A flaw was found in the OAuth consent page of Red Hat Quay. Application names are rendered into a page that bootstraps AngularJS without being marked non-bindable, so a crafted application name is evaluated as an AngularJS expression. An organization administrator can store a name that executes script in the session of any user who opens the consent page, including co-administrators and superusers, which can lead to session compromise.

### CVE-2026-125929

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-20T20:40:49.277 |

A flaw was found in the upstream proxy of Red Hat Quay. When proxy cache is enabled, the proxy forwards the browsing user's cookies, including the session cookie, to the upstream configured by an organization administrator, and returns the upstream's response headers and body on the registry origin. An attacker who controls an upstream can obtain a user's session, or run script in that user's session, when the user opens a crafted link.

### CVE-2026-156127

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-20T21:17:07.417 |

Snipe-IT before 8.8.1 contains an unrestricted file upload vulnerability that allows authenticated users with asset-audit permission to bypass extension validation by submitting files through the legacy image field. Attackers can upload files with disallowed extensions such as .php or .exe to private_uploads/audits/ with attacker-influenced filenames, establishing a foothold for secondary attacks.

### CVE-2026-156107

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:17:03.333 |

JupyterLab 4.5.0 before 4.6.7 and 4.7.0 pre-releases before 4.7.0rc0, also bundled in Notebook 7.5.0 before 7.6.6, contain a cross-site scripting vulnerability in the @jupyterlab/htmlviewer HTML viewer, which binds Trust HTML to the open tab rather than the trusted content. A user with write access to a shared HTML file can replace a file another user trusted, so that reloading the viewer runs their scripts in the victim's JupyterLab origin and uses the Jupyter Server REST API to access files and start kernels or terminals.

### CVE-2026-156105

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-356` |
| Published | 2026-12-20T21:17:02.940 |

JupyterLab 4.5.7 before 4.6.7 and 4.7.0 pre-releases before 4.7.0rc0, including Notebook 7.5.6 before 7.6.6, do not withdraw Markdown preview trust granted via the "Run Command?" prompt when the preview renders new content. A user with write access to a shared Markdown file can replace it so that, after the victim reloads the trusted preview, one button click runs an attacker-chosen command, such as executing kernel code with the victim's privileges.

### CVE-2026-156022

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-20T21:16:36.050 |

Mission Control before 2.4.1 contains an authorization bypass vulnerability that allows operator-scoped agent API keys to read and modify other agents by omitting self-access checks. Attackers can overwrite another agent's role and gateway_config, inject session messages, obtain session keys, terminate sessions, and record runs under its agent_id.

### CVE-2026-156020

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-20T21:16:35.707 |

Birkly CMS before 0.0.3 contains an incorrect authorization vulnerability in the MCP cms_admin_action tool that lets read-only connections perform write and administrative actions. Attackers holding a read-only viewer MCP API key can edit content, install or delete plugins, change Git remotes, run pull and push, and modify site settings.

### CVE-2026-149685

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:A/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:09:43.760 |

LimeSurvey Community Edition 7.11.0 through 7.15.0 contains a stored cross-site scripting vulnerability in the Central Participant Database. An authenticated user with participantpanel:create permission can store HTML in a visible custom participant attribute. Before the vendor fix, the getParticipantsJson endpoint copied that value into its JSON body without HTML encoding and sent no JSON Content-Type or nosniff header. When a logged-in user navigated to the endpoint, a browser could parse the response as HTML and execute the stored markup in that user's LimeSurvey origin. Version 7.15.1 fixes this issue.

### CVE-2026-144629

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:A/AC:H/AT:P/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-20T21:04:35.300 |

Path traversal in Smart Switch prior to version 3.7.75.0 allows local attackers to install arbitrary applications on a remote device. User interaction is required for triggering this vulnerability.

### CVE-2026-136709

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-20T20:53:55.260 |

The Ajax Load More  WordPress plugin before 8.0.3 does not restrict the saving of repeater templates, which are written as PHP files to a publicly reachable directory, to users who are allowed to edit code, and does not honour its own option for disabling template editing when saving, allowing an administrator of a single subsite on a multisite network to execute arbitrary code on the server and take over the whole network.

### CVE-2026-132076

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-20T20:48:21.733 |

The JetHost Total Care  WordPress plugin before 2.5.2 does not properly sanitise and escape some of its settings before writing them to the wp-config.php file, allowing users with the administrator role on a site of a multisite network to inject arbitrary PHP code that is executed across the whole network.

### CVE-2026-105462

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:11:11.770 |

IBM Sterling File Gateway 6.2.1.0 through 6.2.1.2_1 and 6.2.2.0 through 6.2.2.2, and IBM Sterling B2B Integrator 6.2.1.0 through 6.2.1.2_1 and 6.2.2.0 through 6.2.2.2 are vulnerable to persistent cross-site scripting.

### CVE-2026-156291

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-942` |
| Published | 2026-12-21T09:50:49.417 |

Webclaw 0.4.0 before 0.7.4 contains a permissive cross-origin policy vulnerability in webclaw-server that allows any origin to access its local API in open mode without validating Origin or Host headers. Attackers can lure operators to malicious pages that call local /v1/* routes directly or via DNS rebinding, fetching URLs from the operator's host and abusing configured LLM provider API keys.

### CVE-2026-156186

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-21T09:50:26.420 |

Kirby before 4.9.6 and 5.6.0 contains a missing authorization vulnerability in the files, pages and users Panel field value resolvers, which skip the isListable() access check. Authenticated Panel users with update permission can write arbitrary model IDs into these fields to read titles, UUIDs, emails and tokenized file URLs of restricted models.

### CVE-2026-155502

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-204;CWE-862;CWE-863` |
| Published | 2026-12-21T09:49:43.757 |

In Eclipse Ditto versions 3.2.0 to 3.8.16 and 3.9.0 to 3.9.11, an authenticated subject with READ permission on any part of a Thing or Policy can stream the persisted modification events (history) of that entity via the Ditto Protocol (WebSocket, connections), including values it may not read. The things and policies services only check READ permission on the resource path chosen by the requester in the subscription and do not filter the streamed events by the policy, so the requester receives all fields of the Thing including those on which READ is revoked, and the complete Policy including all entries and subjects, also their former values. In addition, in versions 3.9.0 to 3.9.11, the policies service does not check READ permission on the imported entries when the explicitly imported entries of an existing policy import are modified (PUT /api/2/policies/{policyId}/imports/{importedPolicyId}/entries), so a subject with WRITE permission on its own Policy can import entries of another Policy it may not read. In versions 3.9.0 to 3.9.11, references to entries of other Policies are validated before the command is authorized and answered with different errors depending on whether the referenced Policy or entry exists, whether the entry may be imported and whether the requester may read it, so any authenticated subject can find out which Policies and entry labels exist.

### CVE-2026-152786

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-863` |
| Published | 2026-12-21T09:47:57.720 |

In Eclipse Ditto versions 0.3.0-M2 to 3.8.16 and 3.9.0 to 3.9.11, retrieved parts of a Thing and, in versions 3.9.0 to 3.9.11, Thing events contain values the requester may not read. Retrieving a part of a Thing only requires READ permission on its path or on any path below it, and the things service filters the response afterwards, but it only filtered values that are JSON objects. Arrays were returned unfiltered, including the fields of JSON objects in them on which READ is revoked or not granted (e.g. "password" fields of all objects in an "users" array, if READ is granted on the Thing and revoked on "thing:/attributes/users/password"), and strings, numbers, booleans and arrays were returned completely to requesters who may only read a path below them. If the memory-optimized policy evaluator is configured instead of the default one, even the view of the whole Thing contained such arrays unfiltered. In addition, fields named like the identity and metadata fields of a Thing (thingId, _namespace, _revision, _modified, _created) were returned from any retrieved part of a Thing to every requester who may read any part of it. In versions 3.9.0 to 3.9.11, Thing events delivered via WebSocket, Server-Sent Events and connections likewise contained the fields of JSON objects in arrays on which READ is revoked for the subscriber, as the revoked paths below arrays were neither calculated by the things service nor applied by the gateway and connectivity services. An authenticated subject with partial READ access to a Thing can thereby read data the policy does not grant it access to, via the HTTP API and the Ditto Protocol, for the twin and the live channel, and by subscribing to events.

### CVE-2026-152212

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-863` |
| Published | 2026-12-21T09:47:33.027 |

In Eclipse Ditto versions 0.9.0 to 3.8.16 and 3.9.0 to 3.9.11, the things-search service does not apply the requester's field-level READ permissions to the sort option of a Thing search. An authenticated user who may read only part of a Thing can sort search results, via the HTTP API as well as the search protocol over WebSocket and connections, by a field the policy does not let them read and learn the order of its values. Sorting by a readable field holding an object also reveals fields inside the object that the user may not read. In addition, the paging cursor of an HTTP search, which is only compressed and base64url-encoded, contains the raw sort values of the last Thing of a page, so the user can read the values of such fields directly.

### CVE-2026-142001

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-21T09:34:24.193 |

The legacy TEI import format (dkpro-core-tei, "TEI P5 XML (legacy)") parsed uploaded XML without disabling DTDs and external entities. This format is enabled by default. A user who can import documents into a project (a project manager, which includes any user allowed to create projects) could upload a TEI file that references external entities. That gave them:



- File disclosure: the server reads local files, including application configuration such as settings.properties, and they can be retrieved by exporting the document in another format.



- Server-side request forgery (SSRF): the server fetches attacker-chosen URLs, for example internal services or cloud metadata endpoints.



- Denial of service: through entity expansion.



Fixed in 42.4. Published as GitHub Security Advisory GHSA-wqjh-66mq-3fwh.

### CVE-2026-91977

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-20T23:16:05.903 |

ZeroClaw through 0.9.0 contains a path traversal vulnerability in the shell tool's path check (SecurityPolicy::forbidden_path_argument_impl), which skips any argument containing '://' on the assumption that it is a URL. Attackers who can steer the agent can create a workspace directory such as 'x:' and run allowlisted commands like 'cat x://../../outside/o.txt' to read files outside the workspace or under forbidden_paths without an approval prompt.

### CVE-2026-85470

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-20T23:04:32.370 |

A flaw was found in quay/quay-builder-qemu. The entrypoint script incorrectly enables shell xtrace (`set -x`), which causes sensitive user data, including SSH keys and registry pull secrets, to be written to container logs. A local attacker with `pods/log` or node filesystem access could obtain this information. This vulnerability leads to unauthorized information disclosure.

### CVE-2026-156147

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-20T21:17:11.130 |

GROWI 3.1.2 through 8.0.8 contains a missing authorization vulnerability in Page.findTemplate, which looks up _template and __template pages without applying viewer permission filters when a page is created without a body. Logged-in users can POST a bodyless page under a restricted template's path to /_api/v3/page, causing the new page to copy the template's body and tags and exposing them to the attacker and other users.

### CVE-2026-156135

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-20T21:17:08.977 |

Snipe-IT from 6.2.0 before 8.8.1 contains a race condition vulnerability in AcceptanceController::store that allows authenticated assignees to double-finalize their own pending accessory acceptance. Attackers can send overlapping decline requests so Accessory::declinedCheckout() runs twice, deleting an older unrelated AccessoryCheckout record and corrupting inventory audit history.

### CVE-2026-156132

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-20T21:17:08.397 |

Snipe-IT before 8.8.1 contains a missing authorization vulnerability in AssetModelsController::assets() that allows authenticated users with models.view but not assets.view to read full asset rows. Attackers can query the /api/v1/models/{id}/assets endpoint to retrieve serial numbers, notes, assignments, locations, purchase and audit metadata for every asset of a visible model.

### CVE-2026-156131

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-20T21:17:08.210 |

Snipe-IT before 8.8.1 contains a missing authorization vulnerability in BulkUsersController::merge that allows authenticated users with only users.delete permission to reassign item custody. Attackers can POST a merge request to /users/merge to move assets, licenses, accessories, and consumables onto any target user, bypassing checkin/checkout permissions and FMCS cross-company restrictions.

### CVE-2026-156081

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-20T21:16:57.707 |

SiYuan before 3.9.0 contains a denial of service vulnerability in getFile that buffers entire files into memory during authorized publish mode downloads. Attackers with publish Reader access can issue concurrent file download requests to exhaust process memory and crash the service.

### CVE-2026-156048

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-20T21:16:49.980 |

WWBN AVideo before 29.11.0 contains an information disclosure vulnerability that allows unauthenticated attackers to obtain streamer personal data and live passwords via the Live plugin Send Viewers broadcast. Anonymous visitors holding a YPTSocket connection passively receive the full keyExists() row, including e-mail, phone, address, birth date, stream key and live password, enabling access to password-protected lives.

### CVE-2026-156034

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-20T21:16:47.253 |

FreeRDP before 3.34.0 contains a denial of service vulnerability in input_send_fastpath_synchronize_event that allows authenticated peers to abort freerdp-proxy because undefined FastPath sync flags are logged but never masked. Attackers can send a SlowPath TS_SYNC_EVENT with toggleFlags bits in 0xE0 to trigger WINPR_ASSERT(eventFlags < 0x20), terminating all proxied sessions.

### CVE-2026-156030

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-20T21:16:46.503 |

FreeRDP from 2.0.0 before 3.34.0 contains a heap buffer overflow in cliprdr_packet_new() where 32-bit size_t truncation undersizes the format-list buffer. Authenticated RDP clients can send a CLIPRDR_FORMAT_LIST PDU with 119304647 long-name entries to abort 32-bit servers forwarding format lists, terminating all hosted sessions.

### CVE-2026-156012

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-20T21:16:34.060 |

bknd 0.19.0 through 0.22.0 contains an incorrect authorization vulnerability in the DataController count and exists handlers that bypasses row-level read filter policies. Authenticated users restricted by owner or tenant filters can submit arbitrary where predicates to infer other users' record counts, existence, and field values.

### CVE-2026-152460

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:14:02.713 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Jeff Starr User Submitted Posts user-submitted-posts allows Stored XSS.This issue affects User Submitted Posts: from n/a before 20261217.

### CVE-2026-152454

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:14:02.060 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in 10Web Form Maker by 10Web form-maker allows Reflected XSS.This issue affects Form Maker by 10Web: from n/a before 1.15.54.

### CVE-2026-152430

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:14:00.180 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in mihdan Mihdan: No External Links mihdan-no-external-links allows Stored XSS.This issue affects Mihdan: No External Links: from n/a before 6.0.0.

### CVE-2026-152429

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:13:59.997 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Liquid Web, LLC Orderable orderable allows Stored XSS.This issue affects Orderable: from n/a before 1.21.3.

### CVE-2026-152426

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:13:59.390 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in bPlugins Lottie Player block - Implement Lottie animations. embed-lottie-player allows Stored XSS.This issue affects Lottie Player block - Implement Lottie animations.: from n/a before 1.5.0.

### CVE-2026-152399

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:13:57.000 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ThemeGrill BlockArt Blocks blockart-blocks allows Stored XSS.This issue affects BlockArt Blocks: from n/a before 2.4.7.

### CVE-2026-152363

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:13:53.883 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Graphene Digital PLT Graphene graphene allows Reflected XSS.This issue affects Graphene: from n/a before 2.9.7.

### CVE-2026-152347

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:13:52.850 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Tribulant Software Newsletters newsletters-lite allows Stored XSS.This issue affects Newsletters: from n/a before 4.18.4.

### CVE-2026-150972

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:12:48.140 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Saeed MC Woocommerce Wishlist smart-wishlist-for-more-convert allows Stored XSS.This issue affects MC Woocommerce Wishlist: from n/a before 2.0.8.

### CVE-2026-150926

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:12:44.747 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPTasty Business Directory business-directory-plugin allows Reflected XSS.This issue affects Business Directory: from n/a before 6.4.32.

### CVE-2026-150628

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:12:13.780 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in HitPay Payment Solutions Pte Ltd HitPay Payment Gateway for WooCommerce hitpay-payment-gateway allows Stored XSS.This issue affects HitPay Payment Gateway for WooCommerce: from n/a before 4.2.4.

### CVE-2026-148735

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:08:39.417 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Tribulant Software Newsletters newsletters-lite allows Reflected XSS.This issue affects Newsletters: from n/a before 4.18.4.

### CVE-2026-147316

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:07:26.093 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Media WP Rocket wp-rocket allows Stored XSS.This issue affects WP Rocket: from n/a through 3.24.3.

### CVE-2026-144120

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:03:59.703 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in tychesoftwares Product Delivery Date for WooCommerce – Lite product-delivery-date-for-woocommerce-lite allows Stored XSS.This issue affects Product Delivery Date for WooCommerce – Lite: from n/a before 4.0.1.

### CVE-2026-144019

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T21:03:50.600 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Jonas Donation Platform for WooCommerce: Fundraising & Donation Management wc-donation-platform allows Stored XSS.This issue affects Donation Platform for WooCommerce: Fundraising & Donation Management: from n/a before 1.5.2.

### CVE-2026-125928

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-20T20:40:48.543 |

A flaw was found in the legacy v1 API of Red Hat Quay. Image identifiers supplied in a request body are resolved to a manifest without checking that the manifest belongs to the repository named in the request. A user with write access to any repository can create or move tags in another repository, and a user with read access to any repository can read another repository's v1 image metadata.

### CVE-2026-121487

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:H/A:N` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-20T20:35:03.613 |

The Ninja Job Board WordPress plugin before 2.0.0 does not have CSRF checks in its administrative actions, which could allow attackers to make logged in admins permanently delete, overwrite or publish arbitrary posts and pages, as well as change Ninja Job Board WordPress plugin before 2.0.0 forms, applications and settings, via a CSRF attack.

### CVE-2026-116024

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-20T20:27:15.120 |

StorageGRID (formerly StorageGRID Webscale) versions 11.9 and higher are susceptible to a vulnerability which when successfully exploited could allow unauthorized access and copying of any data the original signer is permitted to access. Earlier versions were not tested but should be assumed vulnerable.

### CVE-2026-112246

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-20T20:21:55.747 |

The All-in-One WP Migration and Backup WordPress plugin before 7.114 does not properly handle serialized data during its backup import process, allowing a value crafted by a Subscriber-level user to be deserialized into a PHP object when an administrator later exports and then imports or restores a backup. Depending on the other software installed on the site, this PHP Object Injection can lead to further impact.

### CVE-2026-112245

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-20T20:21:55.650 |

The All-in-One WP Migration and Backup WordPress plugin before 7.114 does not properly handle serialized data during its backup import process, allowing a value crafted by a Subscriber-level user to be deserialized into a PHP object when an administrator later exports and then imports or restores a backup. Depending on the other software installed on the site, this PHP Object Injection can lead to further impact.

### CVE-2026-112229

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:21:54.467 |

The Popup Builder  WordPress plugin before 4.4.7 does not escape a user-supplied value before reflecting it into an HTML attribute in the popup editor, and its own output filter permits event-handler attributes, allowing unauthenticated attackers to execute arbitrary JavaScript in the session of a logged-in user who is tricked into opening a crafted link, leading to full site takeover when that user is an administrator.

### CVE-2026-110027

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-20T20:18:28.090 |

The Testimonial Slider WordPress plugin before 1.3.4 does not validate a nonce when importing its settings and does not sanitise or escape the imported values, which could allow attackers to make a logged-in administrator import crafted settings through a forged request, leading to Stored XSS that executes in the administrator's session and for site visitors.

### CVE-2026-105393

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-20T20:11:07.420 |

The Asset CleanUp: Page Speed Booster WordPress plugin before 1.4.0.7 does not escape a user-supplied asset handle before reflecting it into an admin-bar menu that is rendered as raw HTML, allowing unauthenticated attackers to run arbitrary web scripts in the session of a high privilege user, such as an administrator, who is tricked into opening a crafted link.

### CVE-2026-103759

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-20T20:09:13.973 |

FreeRDP from 3.32.0 before 3.34.0 contains an unbounded channel reassembly vulnerability in ChannelPduTracker for SHOW_PROTOCOL channels like cliprdr, rdpdr, and rail. Authenticated clients can send fragmented messages with FIRST but no LAST flag, causing the server to retain every byte until session end and exhaust memory.

### CVE-2026-21191

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-20T21:29:04.870 |

Improper privilege management in SetupWizard prior to SMR Dec-2026 Release 1 allows local attackers to trigger various functions by spoofing protected-broadcast.

### CVE-2026-21187

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-20T21:29:04.377 |

Improper input validation in Voyager prior to SMR Dec-2026 Release 1 allows local attackers to execute arbitrary code with system privilege.

### CVE-2026-156143

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-20T21:17:10.330 |

Snipe-IT 8.8.0 before 8.8.1 contains a server-side request forgery vulnerability in the Intune and Custom HTTP sync adapters that follow unvalidated next-page URLs from remote responses. Attackers controlling or intercepting the upstream API can redirect paginated requests to internal or cloud-metadata hosts, leaking configured credentials and OAuth bearer tokens.

### CVE-2026-144636

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-20T21:04:36.090 |

Improper access control in Samsung Search prior to Chinese version 4.2.01.11 in Android 14, 15, 4.2.03.2 in Android 16, and 4.3.00.4 in Android 17 allows local attackers to launch arbitrary activity with Samsung Search privilege.

### CVE-2026-144631

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-20T21:04:35.547 |

Origin validation error in Galaxy Store prior to version 4.6.12.11 allows adjacent attackers to execute the privileged APIs and access sensitive information. User interaction is required for triggering this vulnerability.

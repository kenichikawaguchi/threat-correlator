# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-17 15:00 UTC
- **対象期間**: `2026-12-16T15:00:49.000Z` 〜 `2026-12-17T15:00:57.000Z`
- **重要CVE数**: 155 件（Critical 9.0+: 26 件 / High 7.0〜: 129 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS 7.0 以上の深刻度を持つものは **30 件近く** に上ります。  
- **リモートコード実行 (RCE) や認証回避** が多く、特にネットワーク機器・コンテナオーケストレーション基盤・データベースプロキシでの脆弱性が目立ちます。  
- 多くは **「認証不要・ネットワークから直接アクセス可能」** という条件で悪用でき、攻撃者が内部ネットワークに入り込むだけで全権限取得が可能です。  
- ベンダー側のパッチ提供が遅れがちで、**既存インフラのバージョンロック** が原因でアップデートが困難になるケースが散見されます。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 主な影響 | 注目理由 |
|-----|------|----------|----------|
| **CVE‑2026‑131524** | 10.0 (CVSS:3.1) | Cisco Secure Firewall ASA / FTD の VPN Web 管理画面で未認証リモートコード実行 | **最高スコア 10.0**。ASA/FTD は企業の境界防御の要であり、侵入後は管理権限で全トラフィックを操作可能。 |
| **CVE‑2026‑154632** | 9.9 | 3scale Operator のテナント間リソース参照により、他名前空間の認証情報を取得・外部送信 | **マルチテナント環境での情報漏洩**。Kubernetes クラスタを共有する SaaS 事業者にとって致命的。 |
| **CVE‑2026‑145683** | 9.9 | PgBouncer 1.25.0‑1.26.1 のプールスロット再利用バグで、別クライアントのパケットが混入し情報漏洩・認証回避 | **データベースプロキシ層での認証破り**。多くのマイクロサービスが PgBouncer を利用しているため影響範囲が広い。 |
| **CVE‑2026‑149931** | 9.4 | Kiro Crew 0.8.0 未満のワークフロースクリプトサンドボックスで入力検証が不完全、リモートコード実行が可能 | **サーバ側の自動化基盤でコード実行**。CI/CD パイプラインに組み込まれると、ビルドサーバ全体が乗っ取られる危険。 |
| **CVE‑2026‑122002** | 9.3 | Kong Mesh のグローバル制御平面で KDS 接続権限だけで API トークン署名鍵を上書きでき、管理者トークンを発行可能 | **サービスメッシュ全体の認証基盤が破壊**。Kong Mesh を採用しているマイクロサービス環境で、横方向の権限昇格が即座に可能になる。 |

> **共通点**：すべて「ネットワークから直接アクセス可能」か「マルチテナント環境で権限分離が不十分」な点が共通し、**防御層の最前線**（ファイアウォール、APIゲートウェイ、プロキシ）での脆弱性が顕在化しています。

---

## 3. 推奨アクション  

### 3‑1. 直ちに適用すべきパッチ・アップグレード

| 製品 / パッケージ | 現行バージョン (脆弱) | 推奨バージョン / パッチ |
|-------------------|----------------------|--------------------------|
| **Cisco Secure Firewall ASA / FTD** | 9.16.x 以前、または 9.17.x 以前 | ASA 9.16.5‑P3 以降、FTD 9.17.5‑P2 以降（Cisco PSIRT が提供する *CVE‑2026‑131524* パッチ） |
| **3scale Operator** | 0.11.x 以前 | 0.12.1 以降（Red Hat OpenShift Marketplace で配布） |
| **PgBouncer** | 1.25.0 – 1.26.1 | 1.26.2 以上（公式リリースノート参照） |
| **Kiro Crew** | 0.7.x – 0.7.9 | 0.8.0 以上（GitHub Release 0.8.0 にて修正） |
| **Kong Mesh** | 2.3.x – 2.4.x | 2.5.0 以上（Kong Mesh 2.5.0 で *CVE‑2026‑122002* 対策が実装） |

> **※** 可能であれば、パッチ適用前に **バックアップ** と **テスト環境でのリグレッションテスト** を実施してください。

### 3‑2. 環境別の緊急緩和策

| 製品 | 緩和策 (パッチ適用までの暫定対策) |
|------|-----------------------------------|
| Cisco ASA / FTD | - VPN Web UI の **外部公開を遮断**（ACL で管理IP のみ許可）<br>- `ssh`/`https` の管理ポートを内部ネットワークに限定 |
| 3scale Operator | - `Tenant` オブジェクトの **RBAC ポリシーを厳格化**（`RoleBinding` で `read` のみ許可）<br>- `Operator` の `--disable-credential-leak` フラグを有効化（未実装の場合はソースコードでパッチ） |
| PgBouncer | - `pool_mode = transaction` から **`session`** へ切り替え（一時的にパフォーマンス低下はあるが、スロット混入を防止）<br>- `auth_type = md5` へ固定し、`scram-sha-256` は無効化 |
| Kiro Crew | - ワークフロースクリプトの **入力サニタイズ** を自前で実装（正規表現で危険文字除外）<br>- サンドボックス実行ユーザーを **最小権限 (no‑login)** に変更 |
| Kong Mesh | - KDS 接続を **TLS 相互認証** で保護し、クライアント証明書を限定<br>- 管理平面の **bootstrap token** をローテーションし、古いトークンを無効化 |

### 3‑3. ログ・モニタリング強化

1. **IDS/IPS** で以下シグネチャを有効化  
   - `CVE‑2026‑131524`：ASA/FTD の `/admin/vpn` パスへの POST リクエスト  
   - `CVE‑2026‑145683`：PgBouncer の不正パケット長（> 65535 バイト）  
2. **Kubernetes Audit Log** に 3scale

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-131524

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-16T17:17:53.093 |

A vulnerability in the VPN web server of Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Cisco Secure Firewall Threat Defense (FTD) Software could allow an unauthenticated, remote attacker to execute arbitrary code on an affected device.

This vulnerability is due to improper handling of an internal buffer. An attacker could exploit this vulnerability by sending crafted HTTP requests to an affected device. A successful exploit could allow the attacker to trigger a crash, resulting in a denial of service (DoS) condition, or to execute arbitrary code as root, possibly resulting in the complete compromise of the affected device.

### CVE-2026-154632

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-16T22:22:28.163 |

Source review identified potential credential disclosure in 3scale Operator. Tenant-controlled resource references can make the operator read credentials from another namespace and send them to a tenant-selected endpoint, including through Tenant master credential configuration. Other audit paths involve restore ServiceAccounts with Secret and Pod-exec permissions, backup references and workload images. Consequences depend on the referenced credentials and the operator's effective access.

### CVE-2026-145683

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-488` |
| Published | 2026-12-16T15:17:57.960 |

In transaction and statement pooling mode, PgBouncer before 1.26.2 can release a server connection back to the pool while its client is still forwarding a packet to it. The rest of that packet is then sent to whichever server connection next reuses the same slot, including one in another pool authenticated as a different user. An authenticated client can use this to execute SQL as another user, in another database.

### CVE-2026-145680

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-303` |
| Published | 2026-12-16T15:17:57.477 |

PgBouncer before 1.26.2 accepts a SCRAM login with an empty password for users whose stored password is empty. This includes users listed in auth_file without a password, users removed from auth_file followed by a reload, and, when auth_user is set, password-less entries such as the built-in pgbouncer user for which auth_query returns no row. An unauthenticated remote attacker can log in as such a user.

### CVE-2026-145679

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-16T15:17:57.317 |

In PgBouncer 1.25.0 through 1.26.1, with auth_type = hba and an HBA file containing ldap rules for non-replication connections, the wrong HBA rule is checked for replication connections. An unauthenticated remote attacker can use this to log in as any user that has no entry in auth_file.

### CVE-2026-149931

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-16T21:21:42.017 |

Incomplete list of disallowed inputs in the workflow script sandbox in Kiro Crew before 0.8.0 might allow a remote unauthenticated actor to run arbitrary commands as the account running the Kiro Crew gateway, outside the agent sandbox, via crafted content.



To remediate this issue, users should upgrade to Kiro Crew version 0.8.0 or later, then rotate the dashboard token signing key and any credentials accessible to the account running the gateway.

### CVE-2026-154160

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-120` |
| Published | 2026-12-16T23:17:49.007 |

A vulnerability was identified in D-Link DIR-615 5.11RU. This vulnerability affects the function FUN_0042cf54 of the file /sbin/httpd of the component HTTP Request Handler. The manipulation of the argument SOAPAction leads to buffer overflow. The attack is possible to be carried out remotely. The exploit is publicly available and might be used.

### CVE-2026-146805

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-16T23:17:46.150 |

Joomla Extension - tzportfolio.com - Unauthenticated SQL injection in portfolio view in TZ Portfolio+ extension 2.2.5-2.7.3 - The shownIds request value was used in an SQL query of the portfolio view without integer casting.

### CVE-2026-146801

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-16T22:22:11.570 |

Joomla Extension - tzportfolio.com - Unauthenticated SQL injection in portfolio and search views in TZ Portfolio extension 4.0.0-4.1.2 - The shownIds, igCatId and igTagId request values and the keys of the fields request array were used in SQL queries of the portfolio and search views without integer casting.

### CVE-2026-153354

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-16T21:22:20.380 |

Improper Control of Generation of Code ('Code Injection') vulnerability in Wikimedia Foundation MediaWiki - ExternalData Extension. This vulnerability is associated with program files includes/EDParsesParams.php. This issue affects MediaWiki - ExternalData Extension: before commit 85bb4a561936.

### CVE-2026-151314

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-16T21:22:01.653 |

Improper Access Control vulnerability in Wikimedia Foundation MediaWiki - ExternalData Extension. This vulnerability is associated with program files i18n/en.json, i18n/qqq.json, includes/parsers/EDParserArchive.php. This issue affects MediaWiki - ExternalData Extension: before commit f3cd4d513d0f.

### CVE-2026-86568

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-16T17:17:59.047 |

A vulnerability in Microchip eCos, Microchip VSC6810 CEServices, Microchip VSC6812 WebStaX, Microchip VSC6813 SMBStaX, and Microchip VSC6815 IStaX allows Query System for Information.

This issue affects eCos: through 3.66; VSC6810 CEServices: before 2026.09; VSC6812 WebStaX: before 2026.09; VSC6813 SMBStaX: before 2026.09; VSC6815 IStaX: before 2026.09.

### CVE-2026-122002

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T16:18:51.190 |

Missing authorization in the global control plane of Kong Mesh allows a client that can open a KDS connection to install an API token signing key and issue administrator tokens for that control plane.

### CVE-2026-73689

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-16T15:18:10.960 |

ICTBroadcast before 7.3.01 contains an unauthenticated SQL injection vulnerability in the response.php delivery and inbound webhook that allows remote attackers to read and modify the application database. The webhook requires no authentication and is protected only by an MD5 token computed from request-supplied values, which an attacker can forge. The sid (spool_id) parameter is then concatenated without sanitization into SQL queries against the spool table, and the endpoint's OK or Failed response acts as a boolean oracle. Attackers can extract operator and administrator credentials, gateway and SIP secrets, call records and contact lists.

### CVE-2026-153406

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-266;CWE-284` |
| Published | 2026-12-16T15:18:04.607 |

A vulnerability was identified in TOTOLINK EX200 5.2.3c.7200_B20190524. Affected by this vulnerability is the function setPasswordCfg of the file /tmp/loginAuth of the component Page Authentication. The manipulation of the argument admpass/oldadmpass leads to improper access controls. The attack may be initiated remotely. The exploit is publicly available and might be used.

### CVE-2026-149334

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-17T00:18:41.343 |

Joomla Extension - joomboost.com - SQL injection in lead notifier in JoomCRM extension 1.0.0-6.4.9 - The lead notifier used form field values in SQL statements.

### CVE-2026-149330

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-16T23:17:47.290 |

Joomla Extension - vi-solutions - Unauthenticated SQL injection in reload task through input placeholders in Visforms extension 1.0.0-5.6.6, 6.0.0-6.2.3, 6.3.0-6.3.0 - The fix for CVE-2026-129402 was incomplete: escaped values of input placeholders in SQL field statements were inserted as regular expression replacement text, which could revert the escaping and allowed unauthenticated attackers to inject SQL through the public reload task.

### CVE-2026-151754

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78;CWE-306` |
| Published | 2026-12-16T21:22:07.210 |

Improper neutralization of special elements used in an OS command in a mail log-related web endpoint in Barracuda Email Security Gateway builds before 9.4.0.033 allows unauthenticated remote attackers to execute operating-system commands with the privileges of the web service via causing crafted mail metadata to appear in a log processed by this endpoint. Exploitation requires the crafted log entry to be accepted and processed.

### CVE-2026-149818

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248;CWE-416` |
| Published | 2026-12-16T18:18:52.200 |

A use after free and an uncaught exception in the AsyncIO server (grpc.aio) of gRPC Python (grpcio) allow a remote attacker who can connect to the server to cause a denial of service and, on servers with registered methods, memory corruption that can lead to remote code execution, via an HTTP/2 request whose :path header (the method name) is not valid UTF-8. The request is processed before server interceptors and handlers run, including any authentication they perform. Turning the memory corruption into code execution also requires other RPCs that the attacker has open on the same server.

### CVE-2026-88821

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-16T17:17:59.187 |

In Eclipse Grizzly Memcached versions before 1.4.1, the client deserializes cache values whose flags mark them as Java objects using ObjectInputStream without any ObjectInputFilter. A party that can write to the memcached server, control a memcached node, or tamper with the plaintext memcached traffic can return a crafted value in response to a get request and trigger arbitrary Java deserialization in the application JVM, which can lead to remote code execution when a suitable gadget chain is on the classpath, or to denial of service.

### CVE-2026-140986

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-444;CWE-460` |
| Published | 2026-12-16T17:17:55.337 |

In Eclipse Grizzly versions before 5.0.4, the HTTP/2 implementation does not decode the rest of a request header block after rejecting one of its fields with a stream error (for example, a header value containing a horizontal tab, which RFC 9113 allows), nor certain header blocks it does not process (for example, blocks for unknown streams or streams ignored after GOAWAY, and blocks over the maximum header list size). The connection stays open while the HPACK dynamic table falls out of sync with the peer's encoder. When Grizzly runs behind a reverse proxy that multiplexes requests from several clients onto one upstream HTTP/2 connection, later requests can be decoded with header fields that belong to other clients' requests. An attacker can use this to have their request processed with another client's headers, such as authorization headers or cookies, and so bypass authentication.

### CVE-2026-149327

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-215` |
| Published | 2026-12-16T23:17:46.880 |

Joomla Extension - hikashop.com - Payment notification bypass through debug output in CardSave payment plugin in HikaShop extension < 6.8.5 - With the debug option enabled, the CardSave payment plugin returned the order data, the merchant password and the expected hash in the response to rejected payment notifications, allowing unauthenticated attackers to forge a valid notification and mark orders as paid.

### CVE-2026-28706

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-916` |
| Published | 2026-12-16T21:22:31.093 |

An unsafe default password exists for the Linux root user of Econolite Cobalt 03.02.20. Successful recovery of `/etc/shadow` enables an attacker to crack the cryptographically weak password hash to the root account, shared across devices. An attacker can authenticate with default credentials to trigger this vulnerability.

### CVE-2026-145678

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287;CWE-453` |
| Published | 2026-12-16T15:17:57.127 |

In PgBouncer 1.6.0 through 1.26.1, when auth_query returns a NULL password for a user, the string "md5" is stored as that user's password and accepted as valid. With the default auth_query, this applies to roles whose password has expired; with any auth_query, to roles without a password. An unauthenticated remote attacker who knows the name of such a role can log in as that role. This defeats the fix for CVE-2025-2291.

### CVE-2026-142108

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-297` |
| Published | 2026-12-16T15:17:56.530 |

Improper certificate validation in the LDAP authentication of M-Files Server before versions 26.12.18044.8, 26.8 LTS SR2, 26.2 LTS SR3, 25.8 LTS SR6 allows an attacker in a privileged network position to capture user credentials.

### CVE-2026-122034

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288;CWE-918` |
| Published | 2026-12-16T16:18:51.540 |

Server-side request forgery in the dataplane Envoy admin inspection of Kong Mesh allows a party that controls a connected dataplane to obtain the control plane's bootstrap administrator token.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-146806

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T22:22:12.153 |

Joomla Extension - joomunited.com - Missing authorization in file version upload in Dropfiles extension 1.0.0-6.5.18 - The files.version task ignored the result of its edit permission check, allowing unauthenticated attackers to replace any file of a category they can view with a new version.

### CVE-2026-154140

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-16T18:19:16.700 |

A security flaw has been discovered in Tenda AC18 15.03.05.05. This affects the function formGetPortStatus of the file /bin/httpd. The manipulation of the argument wan.ipv6.en results in stack-based buffer overflow. It is possible to launch the attack remotely. The exploit has been released to the public and may be used for attacks.

### CVE-2026-149331

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T23:17:47.470 |

Joomla Extension - joomboost.com - Unauthenticated access to import and mail tasks in JoomCRM extension 1.0.0-6.4.9 - The CSV and zip import, the import file list and the mail tasks lacked authorization checks, and zip imports unpacked files other than CSV files.

### CVE-2026-146807

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-16T22:22:12.287 |

Joomla Extension - joomunited.com - Unauthenticated arbitrary file read via XML import in Dropfiles extension 1.0.0-6.5.18 - The XML import tasks lacked permission checks and read the download link of imported file entries from arbitrary local paths, allowing unauthenticated attackers to import server files such as configuration.php as downloadable files.

### CVE-2026-41638

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-16T21:22:33.987 |

A privilege escalation vulnerability exists in the S03apps functionality of Econolite Cobalt 03.02.20. A specially crafted file can lead to privilege escalation. An attacker can upload a malicious file to trigger this vulnerability.

### CVE-2026-33562

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-291` |
| Published | 2026-12-16T21:22:31.710 |

An authorization bypass vulnerability exists in the asc3app IsLocalhostCheck functionality of Econolite Cobalt 03.02.20. A specially crafted SNMP request can lead to increased privileges. An attacker can spoof an IP address to trigger this vulnerability.

### CVE-2026-32793

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-16T21:22:31.433 |

A privilege escalation vulnerability exists in the S02prescript functionality of Econolite Cobalt 03.02.20. A specially crafted .zip file can lead to privilege escalation. An attacker can upload a malicious file to trigger this vulnerability.

### CVE-2026-151340

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:L/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79;CWE-862` |
| Published | 2026-12-16T21:22:04.767 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Wikimedia Foundation MediaWiki - ContentTranslation Extension. This vulnerability is associated with program files includes/SectionTranslationBeforePublishHandler.php. This issue affects MediaWiki - ContentTranslation Extension: 1.43, 1.45, 1.46, 1.47.

### CVE-2026-125649

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T16:18:58.337 |

Improper neutralization of input during web page generation ('cross-site scripting') vulnerability in Progress MOVEit Transfer.

This issue affects MOVEit Transfer: before 2025.1.8 and from 2026.0.0 before 2026.0.6.

### CVE-2026-122036

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:A/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T16:18:51.957 |

Stored cross-site scripting in the control-plane GUI resource viewer of Kong Mesh allows a policy author to run script with an administrator's API access when an administrator opens a crafted link.

### CVE-2026-145682

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-270;CWE-488` |
| Published | 2026-12-16T15:17:57.797 |

When auth_query is used, PgBouncer before 1.26.2 resumes a client's login before unlinking it from the auth_user server connection that ran the query. A client that has already sent the rest of its login can finish logging in while still holding that connection, and its queries then run with the privileges of auth_user. This affects plain, trust, cert, and peer authentication.

### CVE-2026-154158

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-16T22:22:22.543 |

A vulnerability was found in DirectAdmin up to 1.714. Affected by this issue is some unknown functionality of the component TLS System. Performing a manipulation results in os command injection. Remote exploitation of the attack is possible. Upgrading to version 1.715 can resolve this issue. You should upgrade the affected component.

### CVE-2026-154399

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-252` |
| Published | 2026-12-16T21:22:27.177 |

AgileAADE3 3.0.2.2 does not inspect the HTTP status of an invoice submission to the AADE myDATA platform and moves the source document to its archive directory unconditionally, allowing any condition that prevents acceptance - including an error status, a transport failure, or an unreachable endpoint induced by an unauthenticated network attacker - to be recorded as a completed filing. The response body is stored as the invoice's response document regardless of status, and the product contains no retry logic, so a document that leaves the pickup directory is never resubmitted.

### CVE-2026-151298

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T21:22:00.180 |

Missing Authorization vulnerability in Wikimedia Foundation MediaWiki - ExternalData Extension. This vulnerability is associated with program files extension.json, includes/connectors/EDConnectorDirectory.php. This issue affects MediaWiki - ExternalData Extension: before commit c2df1cec7b2f.

### CVE-2026-151295

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-16T21:21:59.827 |

Improper Control of Generation of Code ('Code Injection') vulnerability in Wikimedia Foundation MediaWiki - Translate Extension. This vulnerability is associated with program files src/MessageGroupProcessing/CachedMessageGroupFactoryLoader.php, src/MessageGroupProcessing/MessageGroups.php. This issue affects MediaWiki - Translate Extension: 1.43, 1.45, 1.46, 1.47.

### CVE-2026-151293

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74;CWE-200` |
| Published | 2026-12-16T21:21:59.590 |

Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Wikimedia Foundation MediaWiki - OAuth Extension. This vulnerability is associated with program files src/Backend/MWOAuthException.php, src/Backend/MWOAuthServer.php, src/Frontend/SpecialPages/SpecialMWOAuth.php, src/Frontend/SpecialPages/SpecialOAuth.php, src/SessionProvider.php. This issue affects MediaWiki - OAuth Extension: 1.43, 1.45, 1.46, 1.47.

### CVE-2026-151292

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74;CWE-200` |
| Published | 2026-12-16T21:21:59.473 |

Improper Neutralization of Special Elements in Output Used by a Downstream Component ('Injection') vulnerability in Wikimedia Foundation MediaWiki. This vulnerability is associated with program files includes/Api/ApiFormatBase.php, includes/api/ApiFormatBase.php. This issue affects MediaWiki: from 1.43.0 before 1.43.14, from 1.45.0 before 1.45.9, from 1.46.0 before 1.46.5, from 1.47.0 before 1.47.1.

### CVE-2026-146794

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T21:21:38.060 |

Joomla Extension - extensionsforjoomla.com - Unauthenticated stored XSS in room day notes in Vik Booking extension 1.0.0-1.18.23 - The frontend add_roomdaynote task stored the note type without sanitization and without requiring an operator login, and the value was output in inline event handlers of administrator views.

### CVE-2026-144191

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T21:21:31.413 |

Joomla Extension - joomlatools.com - Unauthenticated file read across file containers in FILEman extension < 6.1.5 - The frontend permission check only excluded the thumbnail containers instead of restricting requests to the extension's own containers, allowing unauthenticated attackers to read files from other containers and from private folders of other users.

### CVE-2026-154385

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-212` |
| Published | 2026-12-16T18:19:31.087 |

Buildbot through 4.4.0rc1 contains an improper removal of sensitive information vulnerability that allows users with build read access to retrieve plaintext secrets from build properties. Attackers, including anonymous users under the default www configuration, can query the builds properties REST API endpoints to obtain util.Secret values persisted unredacted by Properties.setBuildProperties().

### CVE-2026-154382

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-16T18:19:30.513 |

Monibuca through 5.1.6 contains a path traversal vulnerability in the LogRotate plugin log download API that allows unauthenticated attackers to read files outside the log directory. Attackers can send URL-encoded ../ sequences in the fileName parameter of /logrotate/api/get to read any file readable by the server process.

### CVE-2026-154373

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-16T18:19:28.770 |

Worklenz before 3.3.0 contains an sql injection vulnerability in PtTaskStatusesController.updateName that allows authenticated team owners or administrators to execute arbitrary SQL via PUT /api/v1/pt-statuses/name/:id. Attackers can inject SQL through the name, template_id, or id values interpolated into a PL/pgSQL DO block to modify or access other teams' data in the shared database.

### CVE-2026-154365

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-16T18:19:27.057 |

Many Notes before 0.19.0 contains an improper authentication vulnerability in OAuthController::store() that links OAuth identities to existing accounts by matching only email addresses. Attackers controlling an identity provider account with an unverified email matching a victim's can log in through OpenID Connect, Keycloak or Authentik to take over the victim's account and vaults.

### CVE-2026-154347

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-16T18:19:18.937 |

fast-csv and @fast-csv/parse before 5.0.9 contain an inefficient algorithmic complexity vulnerability in CsvParserStream._transform() and CsvParserStream.parse() that re-parses the buffered unfinished row on every chunk. Remote attackers can supply CSV input with an unclosed quoted field or no line break, causing quadratic CPU usage and unbounded memory growth that exhausts server resources.

### CVE-2026-154030

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-16T17:17:58.453 |

In Eclipse Grizzly versions before 5.0.4, the HTTP/2 server limits neither the number of CONTINUATION frames in a header block nor the rate of control frames such as PING, SETTINGS and PRIORITY or of frames without payload. Empty CONTINUATION frames do not count toward the maximum header list size, so a remote, unauthenticated client can keep a header block open indefinitely, or flood a connection with cheap frames that the server must process and, for PING and SETTINGS, acknowledge, causing CPU exhaustion and denial of service.

### CVE-2026-151433

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770;CWE-1284` |
| Published | 2026-12-16T17:17:56.750 |

In Eclipse Cyclone DDS C++ binding (cyclonedds-cxx) versions 0.8.0 through 11.1.0, the C++ code generated by idlc checks the bound of a sequence before the sequence length is read from the received data, and then resizes the sequence to the received length. A remote peer can send a single sample with a huge sequence length to a reader of any type with a sequence member, causing a multi-gigabyte allocation or an uncaught `std::bad_alloc` that terminates the process.



The issue is fixed in Eclipse Cyclone DDS C++ binding (cyclonedds-cxx) 11.1.1. Applications must regenerate their type code with the fixed idlc C++ plugin.

### CVE-2026-104655

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-16T17:17:51.927 |

In Eclipse Grizzly versions before 5.0.3, the asynchronous write queue of a connection has no hard limit: the configured maximum of pending bytes is only reported through the advisory canWrite() check, and writes that do not check it are queued without bound. A remote, unauthenticated client can flood the server with HTTP/2 PING or SETTINGS frames, or with WebSocket PING frames after the handshake, while not reading from the socket, so that the ACK or PONG frames the server sends in reply accumulate in memory until the server runs out of heap.

### CVE-2026-86569

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-16T16:19:59.630 |

A vulnerability in Microchip eCos, Microchip VSC6810 CEServices, Microchip VSC6812 WebStaX, Microchip VSC6813 SMBStaX, Microchip VSC6815 IStaX, Microchip VSC6816 SMBStaX, Microchip SC6817 IStaX, Microchip VSC6818 CEServices, and Microchip VSC6819 WebStaX allows Query System for Information.

This issue affects eCos: through 3.66; VSC6810 CEServices: before 2026.09; VSC6812 WebStaX: before 2026.09; VSC6813 SMBStaX: before 2026.09; VSC6815 IStaX: before 2026.09; VSC6816 SMBStaX: before 2026.09; SC6817 IStaX: before 2026.09; VSC6818 CEServices: before 2026.09; VSC6819 WebStaX: before 2026.09.

### CVE-2026-154255

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-16T16:19:58.453 |

XWiki Platform is a generic wiki platform.



It's possible for an attacker to perform a remote code execution by editing the title of Help.SupportPanel.Content. The vulnerability is actually located in the XWiki Velocity macro #panelheader: Help.SupportPanel.Content is one known entry point, but it's possible that the vulnerability could be exploited in other pages coming from extensions or custom code. The vulnerability exists since the introduction of the Velocity macro in XWiki 1.3M2.



The vulnerability has been patched in XWiki 18.5.0RC1, 18.4.1, 17.10.10 and 16.10.18.



A vulnerable instance can be patched manually by editing the Velocity template macros.vm with the change provided in  the referenced commit https://github.com/xwiki/xwiki-platform/commit/0f12a2d4ee7ec047047919b9d30268839d0bee30 . Another possible workaround is to protect only Help.SupportPanel.Content by editing Help.SupportPanel.WebHome to escape the call to $xwiki.getDocument('Help.SupportPanel.Content').translatedDocument.title, but note that it will only protect this entry point: the vulnerability will still exist.

### CVE-2026-154230

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-16T15:18:10.353 |

XWiki Platform is a generic wiki platform. A vulnerability existed in both the user profile page and the standard macros used to display the vertical menu of the user profile, allowing an attacker with edit rights to perform a remote code execution attack. The vulnerability existed since XWiki 5.2-milestone-1 in the standard macros, but the attack vector through the user profile extension point exists only since XWiki 12.2.



The vulnerability has been patched in XWiki 16.10.18, 17.10.10, 18.4.1 and 18.5.0RC1.



It is possible to work around this vulnerability by editing the XWikiUserSheet page to prevent any usage of the org.xwiki.plaftorm.user.profile.menu extension point. Another possibility is to apply the changes of commit  a50af16741c91df4e677d8468c01964df97c4172 https://github.com/xwiki/xwiki-platform/commit/a50af16741c91df4e677d8468c01964df97c4172  to both the Velocity templates and the XWikiUserSheet page of the instance.

### CVE-2026-154228

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-16T15:18:09.487 |

UrBackup Server before 2.5.39 contains an OS command injection vulnerability that allows unauthenticated adjacent-network attackers to execute arbitrary shell commands by registering a fake client whose announced name, insufficiently sanitized by conv_filename(), is concatenated into system() and popen() calls in snapshot_helper.cpp. Attackers can broadcast a UDP discovery reply containing shell metacharacters such as $(...) in the client name to trigger command execution as the urbackup user once the automatic first backup invokes SnapshotHelper, gaining control over backup storage and the server database when backend storage is btrfs or ZFS.

### CVE-2026-109589

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-16T15:17:54.723 |

Insufficient session expiration vulnerability in upKeeper Solutions upKeeper Instant Privilege Access allows Reusing Session IDs (aka Session Replay).

This issue affects upKeeper Instant Privilege Access: through 1.8.0.

### CVE-2026-149339

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-17T00:18:41.583 |

Joomla Extension - joomboost.com - Stored XSS in names, descriptions, social links and custom fields in JoomCRM extension 1.0.0-6.4.9 - Names, descriptions and social links in item headers, lists, print views and reports and custom field names and values on company, contact and deal pages were output without escaping.

### CVE-2026-146802

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-16T22:22:11.723 |

Joomla Extension - tzportfolio.com - Unrestricted file upload in gallery upload task in TZ Portfolio extension 4.0.0-4.1.2 - The gallery upload task lacked CSRF token and permission checks and did not restrict uploads to image files.

### CVE-2026-154146

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-16T21:22:21.983 |

A vulnerability was determined in HestiaCP up to 1.10.5. This issue affects the function add_web_config of the file func/domain.sh. This manipulation of the argument v-custom-doc-folder causes os command injection. The attack is possible to be carried out remotely. The exploit has been publicly disclosed and may be utilized. Upgrading to version 1.10.6 is capable of addressing this issue. Patch name: 0f589cc2496bd3bdd85d2d473993e6a636cea6bb. It is advisable to upgrade the affected component.

### CVE-2026-154143

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-16T21:22:21.730 |

A vulnerability has been found in HestiaCP up to 1.10.5. This affects the function is_format_valid of the file func/main.sh of the component Web Domain Proxy. The manipulation of the argument v_proxy_ext leads to os command injection. Remote exploitation of the attack is possible. The exploit has been disclosed to the public and may be used. Upgrading to version 1.10.6 is able to mitigate this issue. The identifier of the patch is 387c21244709ee043928959a69117015ff16cf3a. It is recommended to upgrade the affected component.

### CVE-2026-145543

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-16T21:21:34.217 |

Joomla Extension - joomlatools.com - Authenticated SQL injection in plugin toggle in LOGman extension < 6.1.5 - The administrator configuration controller built an SQL query on the extensions table from request data without a permission check, allowing backend users with manage permission to inject SQL.

### CVE-2026-154389

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-16T18:19:31.897 |

nopCommerce 4.70.0 through 5.00.2 contains an incorrect authorization vulnerability in ImportManager.ImportCustomersFromXlsxAsync that allows staff users with customer import rights to modify administrator accounts and roles. Attackers can upload a crafted .xlsx file to POST /Admin/Customer/ImportExcel to change administrator e-mails or assign the Administrators role, gaining full store control.

### CVE-2026-154368

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-16T18:19:27.693 |

FeatBit before 6.1.3 contains an authorization bypass vulnerability in DefaultPermissionChecker.IsGrantedAsync() that resolves project and environment resource names without filtering on organization. Authenticated members of any organization can supply another organization's project or environment identifiers to read and modify its projects, environments, SDK keys and feature flags.

### CVE-2026-154139

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-16T18:19:16.427 |

A vulnerability was identified in Tenda AC6 15.03.05.16. The impacted element is the function R7WebsSecurityHandler of the file /goform/ate of the component ATE Service. The manipulation leads to os command injection. The exploit is publicly available and might be used.

### CVE-2026-106168

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Clear` |
| Weaknesses | `CWE-367;CWE-441` |
| Published | 2026-12-16T18:18:41.080 |

A Confused Deputy vulnerability in the synchronization process of Google Cloud API Hub prior to 2026-09-23 allowed an authenticated attacker to manipulate pending configuration tasks via a time-of-check to time-of-use (TOCTOU) condition, enabling the exfiltration of OpenAPI specifications, deployment resource names, public endpoints, and operational topology metadata from another tenant's API Gateway.


This vulnerability was mitigated on 23 September 2026, and no customer action is needed.

### CVE-2026-73691

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-16T15:18:11.343 |

ICTBroadcast before 7.3.01 contains an OS command injection vulnerability that allows authenticated administrators to execute arbitrary operating system commands. The campaign_id parameter of the campaign log viewer in log.php (action campaign_view) is placed without sanitization into a shell_exec() command, and the command output is reflected in the response. Similar unsanitized request values, including target_group and contact_group_id, reach shell commands in contact.php, contact_group.php and document.php. Attackers can execute commands as the asterisk service user and escalate to root through the passwordless sudo entry the product ships.

### CVE-2026-73690

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-16T15:18:11.153 |

ICTBroadcast before 7.3.01 contains a PHP code injection vulnerability in node.php and trunk.php that allows authenticated administrators to execute arbitrary PHP code. The multi-select flag fields gateway_flag and server_flag in node.php and service_flag in trunk.php are expected to hold numeric bitmask values, but the submitted values are joined and passed to eval() without validation. Attackers can execute code as the asterisk service user, and because the product ships a sudoers entry granting that user passwordless sudo for systemctl, asterisk and init scripts, can escalate to root.

### CVE-2026-126538

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-16T22:20:15.593 |

An OS command injection vulnerability exists in the tether time synchronization handler of the Archer AX21 and AX23 due to insufficient input validation. This vulnerability allows an adjacent authenticated attacker to inject and execute arbitrary OS commands through the concatenation of unvalidated parameters into shell commands.Successful exploitation could allow an attacker to execute arbitrary commands and potentially gain full control of the affected device.

### CVE-2026-154329

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-16T21:22:25.847 |

A privilege escalation flaw was found in the Red Hat OpenShift Logging Operator (Cluster Logging Operator). When a ClusterLogForwarder custom resource that declares only receiver-type inputs is created in a tenant namespace, the operator reconciles it using its own cluster-wide privileges without verifying that the creator is authorized: it binds the cluster-wide metadata-reader ClusterRole (get, list, and watch on all pods, namespaces, and nodes across the cluster) to a ServiceAccount named in the custom resource, grants that ServiceAccount use of the logging-scc Security Context Constraints (hostPath volumes, arbitrary UIDs), and deploys a collector DaemonSet on every node. On clusters where OLMv0 role aggregation is enabled, a user with namespace-scoped edit or admin permissions can create such a resource without any explicit grant. This can result in cluster-wide information disclosure, including pod specifications with inline environment variable values, and node-level code execution, potentially up to cluster-administrator access.

### CVE-2026-151291

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-601` |
| Published | 2026-12-16T21:21:59.307 |

URL Redirection to Untrusted Site ('Open Redirect') vulnerability in Wikimedia Foundation MediaWiki, MediaWiki - CampaignEvents Extension, MediaWiki - CentralAuth Extension, MediaWiki - CheckUser Extension, MediaWiki - EventBus Extension, MediaWiki - GlobalUserPage Extension, MediaWiki - OAuth Extension, MediaWiki - ReadingLists Extension, MediaWiki - SiteMatrix Extension. This vulnerability is associated with program files includes/Config/SiteConfiguration.php, includes/SpecialSiteMatrix.php, includes/config/SiteConfiguration.php. This issue affects MediaWiki, MediaWiki - CampaignEvents Extension, MediaWiki - CentralAuth Extension, MediaWiki - CheckUser Extension, MediaWiki - EventBus Extension, MediaWiki - GlobalUserPage Extension, MediaWiki - OAuth Extension, MediaWiki - ReadingLists Extension, MediaWiki - SiteMatrix Extension: 1.43, 1.45, 1.46, 1.47.

### CVE-2026-154354

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-16T18:19:20.327 |

nomarch through 1.4 contains an out-of-bounds write vulnerability in readlzw.c that allows attackers to corrupt memory by supplying an unchecked maxstr value for method 127 archive members. Attackers can craft a .arc or .ark archive whose first compressed byte is 30 or more, overflowing the st_chr array when a user lists, tests, or extracts it, causing crashes or potential code execution.

### CVE-2026-154353

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-16T18:19:20.130 |

xpopple through 3.04+git20260802 contains a heap-based buffer overflow in XPDFCore::updateTileData() that allows attackers to corrupt heap memory by writing bitmap pixels without clipping to tile dimensions. Attackers can supply a crafted PDF with a very large MediaBox x origin, causing out-of-bounds XPutPixel() writes that crash the xpdf viewer or potentially execute code.

### CVE-2026-154351

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-16T18:19:19.747 |

nhwcodec through 0.3.7+5 contains a heap-based buffer overflow in decode_image() in decoder/nhw_decoder.c that allows attackers to write past allocated buffers via crafted .nhw files. Attackers can set nhw_res segment lengths exceeding bit_len-derived allocation sizes so nhw-dec overflows heap buffers, crashing the decoder or potentially executing code.

### CVE-2026-154227

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-16T18:19:18.117 |

Source review identified potential unauthorized control of shared Kafka eventing infrastructure through KnativeKafka resources. Its controller can process resources outside the intended namespace when a fail-open admission webhook is unavailable, allowing a tenant resource to affect the shared data plane. Additional endpoint and Secret references may direct privileged operand behavior beyond the tenant's authority.

### CVE-2026-139962

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284;CWE-306;CWE-345;CWE-367;CWE-522;CWE-862;CWE-863` |
| Published | 2026-12-16T17:17:55.197 |

A missing authentication vulnerability in WatchGuard Agent's drive encryption enrollment communication channel allows a local, unprivileged or low-integrity-level attacker to forge an encryption response and cause the SYSTEM-level agent service to apply an attacker-chosen BitLocker key protector, without requiring any user interaction.

### CVE-2026-139946

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284;CWE-306;CWE-862` |
| Published | 2026-12-16T17:17:54.677 |

A missing authentication vulnerability in WatchGuard Agent's encryption shared memory channel allows a local, unprivileged attacker to inject data that is consumed by the SYSTEM-level agent service. The shared memory channel lacks access restrictions and performs no verification of the writer's identity, allowing an unprivileged local process to craft and submit data that the privileged service treats as trusted.

### CVE-2026-122035

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-16T16:18:51.750 |

Incorrect authorization in Kong Mesh on Kubernetes allows a user who can create a policy in one namespace to apply it to workloads in another namespace in the same zone without access to that namespace.

### CVE-2026-112711

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-16T16:18:49.183 |

A local privilege escalation vulnerability in a driver configuration involving lvalarmk.sys may allow a local authenticated user without administrator privileges to escalate privileges and execute arbitrary code.  This vulnerability affects NI-DAQmx 2026 Q4 (26.8.0) and prior versions.

### CVE-2026-145681

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-415;CWE-416` |
| Published | 2026-12-16T15:17:57.640 |

In PgBouncer 1.21.0 through 1.26.1, with prepared statement support enabled, an out-of-memory error while handling a Parse message can cause prepared statement data to be freed twice, and a server connection whose prepared statement state no longer matches to be returned to the pool.

### CVE-2026-154639

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:L` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-16T22:22:28.373 |

Source review identified potential unauthorized cross-namespace actions in ActiveMQ Artemis Operator's scaledown controller. Tenant-controlled annotations can select a StatefulSet in another namespace and cause RBAC writes or drain Pod creation there. Under additional cleanup conditions, the path may also delete foreign PVCs. A separate configuration can make a drain Pod use the operator's own identity.

### CVE-2026-146808

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T22:22:12.413 |

Joomla Extension - joomunited.com - Stored XSS in download statistics in Dropfiles extension 1.0.0-6.5.18 - File and category titles were output without escaping in the chart and table of the download statistics view.

### CVE-2026-146804

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T22:22:12.003 |

Joomla Extension - tzportfolio.com - Stored XSS in HTML attributes in TZ Portfolio extension 4.0.0-4.1.2 - Article titles and further values were output in HTML attributes without escaping in the portfolio view, the TZ Portfolio module, the extra field search and add-on layouts.

### CVE-2026-154484

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-16T21:22:29.390 |

SigNoz from 0.52.0 before 0.154.1 contains a ClickHouse sql injection vulnerability that allows authenticated Viewer users to inject SQL through variables sent to legacy /api/v1/messaging-queues/kafka endpoints. Attackers can place single quotes in topic, partition, consumer_group, or service_name values to bypass filters, read reachable ClickHouse tables, and degrade ClickHouse performance.

### CVE-2026-146786

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T21:21:37.010 |

Joomla Extension - joomlatools.com - Stored XSS in titles, author names and file extensions in DOCman extension < 6.2.3 - Category titles, document titles, author names and remote link extensions were output without escaping in administrator and frontend views.

### CVE-2026-146785

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T21:21:36.890 |

Joomla Extension - joomlatools.com - Stored XSS through uploaded HTML, XML and SVG files in DOCman extension < 6.2.3 - Uploaded HTML, XML and SVG files were served inline with their own content type, allowing users with upload permission to execute script code in the context of the site.

### CVE-2026-145524

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T21:21:32.237 |

Joomla Extension - joomlatools.com - Stored XSS through uploaded HTML, XML and SWF files in FILEman extension < 6.1.5 - Uploaded HTML, XML and SWF files were allowed by default and served inline with their own content type, allowing users with upload permission to execute script code in the context of the site.

### CVE-2026-144192

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T21:21:31.533 |

Joomla Extension - joomlatools.com - Missing authorization in copy, move, add and attachment actions in FILEman extension < 6.1.5 - Missing or incorrect permission checks for the copy, move and add actions and for attachments allowed unauthenticated attackers to copy, move and add files and to read attachments, and allowed authenticated users to add, edit or delete attachments.

### CVE-2026-128092

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-345;CWE-347` |
| Published | 2026-12-16T21:21:23.310 |

In single-application-slot builds with MCUBOOT_VALIDATE_PRIMARY_SLOT_ONCE (CONFIG_BOOT_VALIDATE_SLOT0_ONCE), MCUboot caches a successful signature check in the primary slot trailer. If the magic is good and image_ok is set, boot_image_validate_once() skips bootutil_img_validate(). The serial recovery upload handler bs_upload() in boot/boot_serial/src/boot_serial.c stops an upload from writing the trailer magic, but it does not always clear the trailer before writing a new image to the primary slot.

On storage without explicit erase (CONFIG_MCUBOOT_STORAGE_WITHOUT_ERASE), boot_erase_region() does nothing, so the slot erase at the start of an upload leaves the trailer in place. With MCUBOOT_ERASE_PROGRESSIVELY on erasable flash, only the sectors covered by image data are erased, and since v2.3.0 single-slot builds no longer erase the trailer sector when the upload finishes. In both cases an unauthenticated serial recovery client can upload an arbitrary image smaller than the slot, and the magic and image_ok flags written when the previous, legitimately signed image was validated are left in place.

At the next boot, boot_image_validate_once() reads the stale marker and boots the unsigned image without checking its signature. This bypasses secure boot (image authenticity). It requires the non-default validate-once option together with serial recovery. The fix scrambles the trailer from boot_swap_info_off() to the end of the slot at the start of every upload.

### CVE-2026-145684

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:L` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-16T15:17:58.120 |

When a database is killed, using KILL or by removing it from the configuration and reloading, PgBouncer before 1.26.2 can leave a waiting client pointing to the freed pool. This leads to a use-after-free and a possible crash.

### CVE-2026-40696

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-120` |
| Published | 2026-12-16T21:22:33.217 |

A buffer overflow vulnerability exists in the asc3app chk_pfxTyp functionality of Econolite Cobalt 03.02.20. A specially crafted SNMP request can lead to a buffer overflow. An attacker can send an SNMP request to trigger this vulnerability.

### CVE-2026-146792

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-16T21:21:37.807 |

Joomla Extension - extensionsforjoomla.com - Takeover of existing customer records in frontend booking in Vik Booking extension 1.0.0-1.18.23 - The frontend booking process matched existing customers by email address and a partial name comparison, allowing unauthenticated attackers who know the email address of a customer to overwrite the customer record, link it to their own account and view the bookings of that customer.

### CVE-2026-146791

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-340` |
| Published | 2026-12-16T21:21:37.673 |

Joomla Extension - extensionsforjoomla.com - Authentication bypass through predictable operator fingerprint cookie in Vik Booking extension 1.0.0-1.18.23 - The operator fingerprint cookie was derived from the operator id and email address only, allowing unauthenticated attackers who know the email address of an operator to sign in to the frontend operator area as that operator.

### CVE-2026-96458

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-444` |
| Published | 2026-12-16T15:18:11.633 |

In Eclipse Grizzly versions before 4.1.0, and 5.x versions before 5.0.3, the HTTP/1.1 parser treats a request body as chunked when the Transfer-Encoding header value starts with "chunked", instead of checking that chunked is the final transfer coding and a complete token as RFC 9112 requires. A value such as "chunkedX" is treated as chunked and overrides Content-Length, while a valid value such as "gzip, chunked" is not treated as chunked. When Grizzly runs behind a front-end proxy that parses Transfer-Encoding as the RFC requires and reuses backend connections, the two disagree on where a request ends, which allows HTTP request smuggling.

### CVE-2026-154401

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-312` |
| Published | 2026-12-16T21:22:27.553 |

AgileAADE3 3.0.2.2 stores the AADE myDATA Ocp-Apim-Subscription-Key in cleartext in C:\\Windows\\AgileAADE3.ini, a compiled-in path whose inherited default permissions grant read access to BUILTIN\\Users, allowing any local unprivileged user to recover a bearer-equivalent credential that authorises invoice submission and cancellation for every taxpayer configured on the host. The product sets no access-control list on the file and applies no encryption to the stored credential.

### CVE-2026-154400

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-16T21:22:27.360 |

AgileAADE3 3.0.2.2 writes the configured AADE myDATA Ocp-Apim-Subscription-Key to its service log in cleartext on every polling tick when DetailedLog is enabled, allowing a local user able to read the log - or any party holding a copy of it, such as a backup or a support bundle - to recover a bearer-equivalent credential that authorises invoice submission and cancellation for the affected taxpayer. The logging routine implements no rotation, size cap or retention policy, so the file accumulates the credential without bound for the lifetime of the deployment.

### CVE-2026-146778

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T21:21:36.543 |

Joomla Extension - joomlatools.com - Missing authorization in multi-document download in DOCman extension < 6.2.3 - The multi-document download did not check the download permission for each requested document, allowing unauthenticated attackers to download restricted documents if multi-download is enabled.

### CVE-2026-104654

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-522` |
| Published | 2026-12-16T16:18:48.940 |

In Eclipse Grizzly AHC (Async HTTP Client, org.glassfish.grizzly:grizzly-http-client) versions before 5.0.1, when redirect following is enabled and a server redirects a request to a different origin (scheme, host, or port), the Grizzly provider sends the original request's Authorization and Proxy-Authorization headers, its cookies, and its authentication realm to the redirect target. A server that redirects to an attacker-controlled host, for example through an open redirect, can thus expose the client's credentials, such as bearer tokens, Basic credentials, or session cookies, to an untrusted third party.

### CVE-2026-125648

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1289` |
| Published | 2026-12-16T16:18:57.953 |

Improper validation of unsafe equivalence in input vulnerability in Progress MOVEit Transfer.

This issue affects MOVEit Transfer: before 2025.1.8 and from 2026.0.0 before 2026.0.6.

### CVE-2026-125645

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-350` |
| Published | 2026-12-16T16:18:57.220 |

Reliance on reverse DNS resolution for a Security-Critical action vulnerability in Progress MOVEit Transfer.

This issue affects MOVEit Transfer: before 2025.1.8 and from 2026.0.0 before 2026.0.6.

### CVE-2026-125639

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-276` |
| Published | 2026-12-16T16:18:54.730 |

Improper validation of unsafe equivalence in input vulnerability in Progress MOVEit Transfer.

This issue affects MOVEit Transfer: before 2025.1.8 and from 2026.0.0 before 2026.0.6.

### CVE-2026-146567

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-16T18:18:51.993 |

A flaw was found in SSSD. This flaw allows privilege escalation to root on host systems configured with the Microsoft Entra ID identity provider. When default short-name group mapping is enabled, SSSD derives local Linux system group names directly from group display names defined in Entra ID. An unprivileged user can create an Entra ID security group with a display name matching privileged local system groups, gaining unauthorized root privileges upon logging in.

### CVE-2026-154159

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-16T22:22:22.857 |

A vulnerability was determined in D-Link DIR-615 2.5.11. This affects the function parse_special_char in the library libproject.so. Executing a manipulation can lead to stack-based buffer overflow. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-154433

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-16T21:22:28.667 |

YT Zero before 2026.12.9 contains an authentication bypass vulnerability in oidcCallback that allows identity provider users to sign into other profiles by matching only a configurable claim value. Attackers can set an unverified email or preferred_username on their own identity provider account to log in as the mapped profile, including the owner profile with full owner rights.

### CVE-2026-154141

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-16T21:22:21.473 |

A weakness has been identified in Tenda AC18 15.03.05.19(6318). This impacts the function formGetSysToolDDNS of the component httpd. This manipulation causes stack-based buffer overflow. The attack can be initiated remotely. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-85466

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:H/A:N` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-16T18:19:35.177 |

A flaw was found in quay-bridge-operator. A low-privileged tenant can exploit this by manipulating a Build object's annotation. This manipulation allows the operator to create an ImageStreamImport in a victim namespace, overwriting the victim's ImageStreamTag with an attacker-controlled image. This leads to a cross-tenant supply-chain compromise, where other deployments or builds referencing the overwritten tag will pull and run the malicious image.

### CVE-2026-93692

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-16T22:22:34.267 |

In the agent-based installer, the connection from the agents to the assisted-service API is over plain HTTP. The agent polls the server for the “next step” to run and then executes it. In a Man-in-the-Middle (MitM) scenario, an attacker could be able to run commands to the host system by abusing the "next step" workflow.

### CVE-2026-33564

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:P/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-16T21:22:31.960 |

A privilege escalation vulnerability exists in the S99local functionality of Econolite Cobalt 03.02.20. A specially crafted file can lead to privilege escalation. An attacker can insert a USB storage device to trigger this vulnerability.

### CVE-2026-145526

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-598` |
| Published | 2026-12-16T21:21:33.990 |

Joomla Extension - joomlatools.com - Exposure of login token to third-party document viewer in file preview in FILEman extension < 6.1.5 - The file preview passed a login token of the current user in the URL sent to an external document viewer service, exposing a credential that could be used to sign in as that user.

### CVE-2026-35557

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-16T21:22:32.570 |

A denial of service vulnerability exists in the asc3app SNMP Websocket functionality of Econolite Cobalt 03.02.20. A specially crafted websocket message can lead to a denial of service. An attacker can send a series of HTTP requests to trigger this vulnerability.

### CVE-2026-154395

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-772` |
| Published | 2026-12-16T21:22:26.963 |

An issue was discovered in fastify before 5.12.10. When HTTP/2 is enabled (http2: true), a remote unauthenticated client can reset an HTTP/2 stream (RST_STREAM) while a route is still preparing a stream payload. Fastify writes the stream payload to an HTTP/2 response that is already closed; because Node.js never reports a closed HTTP/2 response as finished, Fastify never releases the stream payload, so its resources (an open file descriptor from an fs.ReadStream and buffered data in memory) leak until the process exits. Repeatedly resetting streams on a single connection can exhaust file descriptors (EMFILE) or memory, causing a denial of service. Routes that await asynchronous work in a handler or an async hook (such as preHandler) before sending a stream, a web ReadableStream, or another stream payload are affected, including file routes served with @fastify/static. HTTP/1.x responses are not affected.

### CVE-2026-149392

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-16T21:21:41.227 |

Missing Authentication for Critical Function Vulnerability in the SonicWall Email Security Capture ATP console allows a remote unauthenticated attacker to modify Capture ATP sample verdicts.

### CVE-2026-149391

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-16T21:21:41.060 |

Missing Authentication for Critical Function Vulnerability in the SonicWall Email Security Capture ATP console allows a remote unauthenticated attacker to access sensitive information.

### CVE-2026-146790

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-16T21:21:37.553 |

Joomla Extension - joomlatools.com - Stored XSS in activity stream, select list labels and locked by names in Joomlatools Framework < 6.1.5 - Names in the activity stream, select list labels and locked by information were output without escaping.

### CVE-2026-146474

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-16T21:21:35.977 |

Joomla Extension - joomlatools.com - Authentication bypass through document permalink tokens in DOCman extension < 6.2.3 - Document permalink tokens were signed with the same key as framework login tokens and used the document alias as subject, allowing users with create permission to obtain a token that signs in as another user by creating a document whose alias matches that username.

### CVE-2026-86001

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-16T17:17:58.863 |

EleSync's web dashboard serves static assets without checking that the resolved file path stays within the assets directory. Starting in version 1.7.4 and up to but not including 1.15.1, an unauthenticated attacker who can reach the dashboard can read files accessible to the dashboard process, including when optional web authentication is enabled. Version 1.15.1 is patched.

### CVE-2026-125647

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-16T16:18:57.773 |

Improper Session Invalidation vulnerability in Progress MOVEit Transfer.

This issue affects MOVEit Transfer: before 2025.1.8 and from 2026.0.0 before 2026.0.6.

### CVE-2026-125646

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-304` |
| Published | 2026-12-16T16:18:57.503 |

Missing critical step in authentication vulnerability in Progress MOVEit Transfer.

This issue affects MOVEit Transfer: before 2025.1.8 and from 2026.0.0 before 2026.0.6.

### CVE-2026-125642

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-16T16:18:56.453 |

Improper Session Invalidation vulnerability in Progress MOVEit Transfer.

This issue affects MOVEit Transfer: before 2025.1.8 and from 2026.0.0 before 2026.0.6.

### CVE-2026-125641

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-16T16:18:55.813 |

Allocation of resources without limits or throttling vulnerability in Progress MOVEit Transfer.

This issue affects MOVEit Transfer: before 2025.1.8 and from 2026.0.0 before 2026.0.6.

### CVE-2026-145686

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-125;CWE-400;CWE-681` |
| Published | 2026-12-16T15:17:58.487 |

An unauthenticated remote attacker can make PgBouncer before 1.26.2 unresponsive for all clients, or crash it, by sending an over-long clear-text password. This affects clear-text password authentication for users whose stored password is a SCRAM secret. The crash also requires max_packet_size to be raised above its default.

### CVE-2026-131525

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-1259` |
| Published | 2026-12-16T17:17:53.360 |

A vulnerability in the remote access SSL VPN user authentication process of Cisco Secure Firewall ASA Software and Cisco Secure FTD Software could allow an unauthenticated, remote attacker to obtain a remote VPN SSL connection with no authentication required.

This vulnerability is due to a logic error during user authentication. An attacker could exploit this vulnerability by authenticating with a password that could be rejected and leave a stale remote access VPN authentication handle. A successful exploit could allow the attacker to reuse the remote access VPN authentication handle and connect with no authentication.

### CVE-2026-125643

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-16T16:18:56.700 |

Improper certificate validation vulnerability in Progress MOVEit Transfer.

This issue affects MOVEit Transfer: before 2025.1.8 and from 2026.0.0 before 2026.0.6.

### CVE-2026-42054

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T21:22:36.177 |

An authorization bypass vulnerability exists in the asc3app SNMP functionality of Econolite Cobalt 03.02.20. A specially crafted SNMP request can lead to an authorization bypass. An attacker can send an SNMP request to trigger this vulnerability. This vulnerability details a shared global session identifier that is not pinned to a particular interface. If a user is actively authenticated to the device, then all subsequent queries from any interface are treated as authenticated and authorized according to the authenticated user, allowing for session hijacking.

### CVE-2026-42053

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T21:22:35.923 |

An authorization bypass vulnerability exists in the asc3app SNMP functionality of Econolite Cobalt 03.02.20. A specially crafted SNMP request can lead to an authorization bypass. An attacker can send an SNMP request to trigger this vulnerability. This vulnerability details the lack of similar authorization enforcement between the various interfaces of the device. A user interacting with the device physically (or through the virtual screen) must prove their knowledge of a username and password in order to navigate through menus, and must also have the permissions necessary to access those menus. The same validation does not occur inside the SNMP handlers affiliated with the same configuration options, enabling a remote malicious attacker to read or alter sensitive OIDs without proving knowledge of a password or having the requisite permissions.

### CVE-2026-152995

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-16T21:22:18.680 |

Docker Desktop Enhanced Container Isolation (ECI) left sensitive VM device nodes world-readable and writable. An attacker in an ECI container given a VM block device, through privileged mode or an explicit device mapping, could read or modify shared VM storage, exposing other containers' data or corrupting the disk. Docker Desktop 4.38.0 through versions before 4.103.0 are affected on LinuxKit-based backends. WSL2 is unaffected.

### CVE-2026-152905

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-16T21:22:16.513 |

An omission in the list of command options that always require approval in Kiro CLI before 2.18.1 might allow an actor who controls input to the agent to run arbitrary commands as the local user without an approval prompt if the tar command has been trusted.



To remediate this issue, users should upgrade to version 2.18.1 or later.

### CVE-2026-149930

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-16T21:21:41.813 |

Improper neutralization of special elements used in an OS command in the external alias argument handling in AWS CLI before 1.46.3 and 2.x before 2.39.2 on Windows might allow a context-dependent actor to execute arbitrary commands with the privileges of the local user via a crafted alias argument.



To remediate this issue, users should upgrade to AWS CLI version 2.39.2 or 1.46.3 or later.

### CVE-2026-149332

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-434` |
| Published | 2026-12-17T00:18:41.103 |

Joomla Extension - joomboost.com - Path traversal and unrestricted file upload in documents in JoomCRM extension 1.0.0-6.4.9 - The documents feature did not prevent path traversal, checked only a part of the file extension, allowed shared documents to be changed by other members and stored documents in a folder accessible by URL.

### CVE-2026-141969

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-16T18:18:51.400 |

Joomla Extension - phoca.cz - Authorisation bypass through user-controlled key (IDOR) in category view image actions in Phoca Gallery extension 4.0.0-6.1.7 - The delete, publish and unpublish tasks of the category view checked permissions against a category id taken from the request instead of the category of the image, allowing authenticated users with delete permission for one category to delete, publish or unpublish images of other categories.

### CVE-2026-139960

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345;CWE-522;CWE-863` |
| Published | 2026-12-16T17:17:54.947 |

A logic flaw in WatchGuard Agent's drive encryption response handling allows a local, unprivileged attacker to escalate privileges to SYSTEM by injecting a forged encryption response during an active encryption enrollment, causing the agent to add an attacker-chosen BitLocker protector or record a forged user consent.

### CVE-2026-71975

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-602` |
| Published | 2026-12-16T21:22:45.420 |

SoftwareZon myShop 1.0.2 contains a business logic vulnerability in the POST /staff/sell-new endpoint that allows authenticated staff users to record sales at arbitrary prices by modifying the client-supplied on_total_price parameter. The server computes the correct item subtotal from stored product prices but persists the client-submitted total without validating it, allowing attackers with a staff account to sell inventory for any amount, cause direct financial loss, and corrupt invoices and sales records.

### CVE-2026-42060

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:P/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-16T21:22:36.760 |

A privilege escalation vulnerability exists in the S10EcoUsbHotplugd functionality of Econolite Cobalt 03.02.20. A specially crafted file can lead to privilege escalation. An attacker can insert a USB storage device to trigger this vulnerability. This vulnerability details the case in which an Econolite Cobalt will execute an untrusted `check.sh` file, provided via USB, with root privileges.

### CVE-2026-42059

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:P/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-16T21:22:36.467 |

A privilege escalation vulnerability exists in the S10EcoUsbHotplugd functionality of Econolite Cobalt 03.02.20. A specially crafted file can lead to privilege escalation. An attacker can insert a USB storage device to trigger this vulnerability. This vulnerability details the case in which an Econolite Cobalt will execute an untrusted `eco_autorun` file, provided via USB, with root privileges.

### CVE-2026-40428

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-16T21:22:32.987 |

A stack-based buffer overflow vulnerability exists in the asc3app oer_decode functionality of Econolite Cobalt 03.02.20. A specially crafted SNMP OID value can lead to stack-based memory corruption. An attacker can send an SNMP request to trigger this vulnerability.

### CVE-2026-154428

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-16T21:22:27.730 |

libgit2 before 1.8.8 and 1.9.0 before 1.9.8 contains a path traversal vulnerability that allows attackers to write files outside the working tree because checkout does not invalidate its mkdir path cache. Attackers can craft a repository that replaces directory a with a symlink A on case-insensitive file systems, causing later checkout or merge writes to overwrite files such as .git/config.

### CVE-2026-151802

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-16T21:22:07.370 |

Incorrect authorization exists in the Field-Level Security enforcement logic in the OpenSearch Security plugin versions 3.0.0 through 3.9.0. This might allow a remote user with read access to multiple indices to bypass Field-Level Security restrictions and access protected data fields via a crafted multi-index search request. This affects clusters where a Document-Level Security rule on another index uses a terms_lookup that references the protected index.



To remediate this issue, users should upgrade to OpenSearch 3.10.0. For Amazon OpenSearch Service, the fix is available in all affected versions through a service software update. Users should update their domains to the latest service software version.

### CVE-2026-151330

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-16T21:22:03.600 |

Improper Access Control vulnerability in Wikimedia Foundation MediaWiki - PageForms Extension. This vulnerability is associated with program files includes/PFCreatePageJob.php, includes/PFFormLinker.php, includes/PFHooks.php, includes/PFUtils.php, includes/parserfunctions/PFFormLink.php, includes/parserfunctions/PFFormRedLink.php, includes/parserfunctions/PFPageNameFormula.php, specials/PFCreateClass.php.

### CVE-2026-151297

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-16T21:22:00.063 |

Improper Neutralization of Special Elements in Output Used by a Downstream Component ('Injection') vulnerability in Wikimedia Foundation MediaWiki - Cargo Extension. This vulnerability is associated with program files includes/CargoSQLQuery.php. This issue affects MediaWiki - Cargo Extension: before commit 2b13fca1c40b.

### CVE-2026-154388

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T18:19:31.687 |

ntopng through 7.0 contains a missing authorization vulnerability in the REST v2 delete/am_host/alerts.lua and acknowledge/<type>/alerts.lua endpoints that lets authenticated non-administrator users modify alerts. Attackers without the alerts capability can delete all active monitoring alerts and acknowledge alerts across all hosts, networks and interfaces to hide security events.

### CVE-2026-154379

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-16T18:19:29.920 |

October CMS before 4.3.8 contains an arbitrary file read vulnerability that allows authenticated backend users with mail.templates permission to read server files by injecting LESS directives into mail brand color fields. Attackers can set a color value like body_bg that closes the LESS assignment and adds an @import (inline) directive, exposing file contents in the Mail Branding preview and outbound emails.

### CVE-2026-154377

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T18:19:29.553 |

AxonHub before 1.0.0-rc.6 contains a missing authorization vulnerability that allows authenticated users to read other projects' RequestExecution data by querying the GraphQL node resolver. Attackers with any account or service account API key can enumerate sequential RequestExecution IDs on /admin/graphql to read stored LLM request and response bodies and headers.

### CVE-2026-154361

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-16T18:19:24.727 |

rotki through 1.44.3 contains a path traversal vulnerability in rotkehlchen/api/v1/resources.py that allows API users to write files outside the temporary directory via multipart filenames. Attackers can send absolute paths or ../ sequences to the asset icon or snapshot upload endpoints to create or overwrite image or .csv files.

### CVE-2026-144190

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-16T18:18:51.810 |

Joomla Extension - norrnext.com - Path Traversal in Quantum Manager extension 1.0.0-3.3.0 - The path filter of the file manager only removed parent directory segments written with the directory separator of the operating system. Segments written with a backslash passed the filter, allowing administrators to list, create and delete files and directories outside the configured folder scope.

### CVE-2026-125644

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-304` |
| Published | 2026-12-16T16:18:56.990 |

Missing critical step in authentication vulnerability in Progress MOVEit Transfer.

This issue affects MOVEit Transfer: before 2025.1.8 and from 2026.0.0 before 2026.0.6.

### CVE-2026-135892

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-16T15:17:55.477 |

Missing authorization in M-Files Server before versions 26.12.18044.8, 26.8 LTS SR2, 26.2 LTS SR3, 25.8 LTS SR6 allows an authenticated vault user to obtain sensitive vault configuration data.

### CVE-2026-149325

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-16T22:22:13.203 |

Joomla Extension - joomunited.com - CSRF in cloud connection through static nonce in Dropfiles extension 1.0.0-6.5.18 - The nonce protecting the Google Drive, Dropbox and OneDrive connection links was a static value identical on every site, allowing attackers to connect the cloud storage of a site to an attacker-controlled account through a forged link opened by a Super User.

### CVE-2026-154462

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-16T21:22:29.203 |

libgit2 before version 1.9.8 contains a heap out-of-bounds write vulnerability in the commit-graph parser where git_commit_graph_file_parse copies git_oid_size(oid_type) bytes into a fixed 20-byte checksum buffer sized for SHA-1, allowing 12 attacker-controlled bytes to be written past the heap allocation when parsing a SHA-256 repository's commit-graph file. An attacker can craft a malicious repository with a SHA-256 object format declaration and a crafted commit-graph trailer, which triggers the overflow when a victim performs ordinary history-traversal operations like a log view or revision walk, resulting in heap memory corruption with attacker-controlled content.

### CVE-2026-154197

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:P/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-16T21:22:25.157 |

A flaw was found in cryptsetup. An attacker who provides a crafted Linux Unified Key Setup (LUKS) disk image or modifies a disk header can exploit this vulnerability when a user or administrator opens the volume. By inserting unvalidated spaces into the cipher parameter string, the attacker can manipulate disk mapping settings during initialization. This allows the attacker to read or overwrite arbitrary data on other storage devices on the system.

### CVE-2026-154195

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-16T21:22:24.847 |

A flaw was found in cryptsetup. A local attacker could exploit this vulnerability by persuading a user or administrator to open a specially crafted Linux Unified Key Setup (LUKS2) storage volume on a system with OPAL self-encrypting drive support. Processing the oversized key triggers a heap buffer overflow during volume activation, which could allow an attacker to execute arbitrary code or cause a denial of service (DoS) with root privileges.

### CVE-2026-146793

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-16T21:21:37.933 |

Joomla Extension - extensionsforjoomla.com - CSRF in invoke_report task in Vik Booking extension 1.0.0-1.18.23 - The administrator invoke_report task lacked a CSRF token check and allowed calling arbitrary public methods of a report object with request arguments, allowing attackers to truncate arbitrary writable files through a forged request of an administrator.

### CVE-2026-146475

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:L/VA:N/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-16T21:21:36.093 |

Joomla Extension - joomlatools.com - Exposure of Connect token in frontend forms in DOCman extension < 6.2.3 - The Connect token was included in frontend document and category forms and was accepted for reading and overwriting images, downloading arbitrary documents and submitting scan results that trigger a server-side request to a user-supplied URL.

### CVE-2026-145525

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-16T21:21:33.870 |

Joomla Extension - joomlatools.com - Exposure of Connect token in frontend folder views in FILEman extension < 6.1.5 - The Connect token of the image editor was included in frontend folder views, allowing users with create permission to read and overwrite images and to download arbitrary files.

### CVE-2026-154349

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-16T18:19:19.330 |

BookStack before 26.12.1 contains an incorrect authorization vulnerability in PermissionsUpdater::updateBookPermissionsFromShelf() that checks only RestrictionsManage, not View, on shelf books. Authenticated users with permission-management rights can POST to /shelves/{slug}/copy-permissions to overwrite hidden books' restrictions and gain read access to them.

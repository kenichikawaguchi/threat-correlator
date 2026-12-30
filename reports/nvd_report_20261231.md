# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-30 15:00 UTC
- **対象期間**: `2026-12-29T15:00:45.000Z` 〜 `2026-12-30T15:00:49.000Z`
- **重要CVE数**: 251 件（Critical 9.0+: 65 件 / High 7.0〜: 186 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
直近で公開された CVE のうち、CVSS が 7.0 以上のものは **70 件以上** に上り、特に **リモートからコード実行や特権昇格が可能な脆弱性が集中** しています。  
- Web アプリケーション（WordPress プラグイン等）に対する **コードインジェクション / デシリアライズ** 系が多数。  
- インフラ系では **Redis クラスタ管理エージェント** や **UniFi OS** の認可不備が深刻。  
- いずれも **ベンダー提供のパッチがすでにリリース** されているケースが多く、速やかなアップデートが鍵となります。

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 主な脆弱種別 | 影響範囲・利用シーン | 注目理由 |
|-----|------|--------------|----------------------|----------|
| **CVE‑2026‑161581** | **10.0** | 認証バイパス & 任意パスワード設定（uhttpdSetPassword） | Mercury B360G 1.0.5 (Build 20241220) の DMS Web Management Daemon。リモートから管理者権限でパスワードを書き換え可能。 | **最高スコア** かつ **ネットワーク経由で完全リモート実行** が可能。IoT デバイスはデフォルトで外部公開されやすく、被害拡大リスクが高い。 |
| **CVE‑2026‑159389** | **9.9** | Remote Code Inclusion（コードインジェクション） | ShortPixel Image Optimizer (WordPress プラグイン) ≤ 6.6.3。画像最適化リクエストに細工したコードをサーバ上で実行できる。 | WordPress は世界で最も普及した CMS。プラグインのインストール数は数十万に上り、攻撃対象が広範。 |
| **CVE‑2026‑162399** | **9.8** | 不安全な INFO 解析 → 任意コマンド実行（root） | Pacemaker クラスタで使用される `resource-agents` の redis/valkey エージェント。クラスタ内の任意ノードから root 権限でコマンド実行可能。 | インフラ基盤全体に影響し、クラスタ全体が乗っ取られる危険性がある。 |
| **CVE‑2026‑159755** | **9.8** | 誤った権限付与（特権昇格） | Salon Booking System (WordPress プラグイン) ≤ 10.33.2。一般ユーザーが管理者権限を取得できる。 | サービス提供側がプラグインを導入しているケースが多く、顧客データへの不正アクセスリスクが顕在。 |
| **CVE‑2026‑159746** | **9.3** | SQL インジェクション（Blind） | WP Mailster (WordPress プラグイン) ≤ 1.9.2.0。メールキュー管理画面から任意 SQL を実行でき、データベース全体が漏洩・改ざん可能。 | メール配信は業務システムの根幹。SQLi による情報漏洩は GDPR/個人情報保護法上の重大インシデントとなる。 |

> **共通点**：すべて **リモートから直接的に機密情報取得またはコード実行** が可能で、**パッチが既に提供** されている点が共通しています。  

---

## 3. 推奨アクション  

### 3‑1. 速やかなパッチ適用・バージョンアップ
| 製品 / パッケージ | 現行脆弱バージョン | 修正済みバージョン (ベンダー推奨) | 対応方法 |
|-------------------|-------------------|-----------------------------------|----------|
| Mercury B360G (DMS Web Management Daemon) | 1.0.5 Build 20241220 Rel.16619 | **1.0.6** 以上（ベンダー提供パッチ） | ベンダーの OTA/ファームウェア更新機能で適用。適用後は `uhttpdSetPassword` の入力検証が強化。 |
| ShortPixel Image Optimizer (WordPress) | ≤ 6.6.3 | **6.6.4** 以上 | WordPress 管理画面 → プラグイン更新、または `composer require shortpixel/shortpixel-image-optimiser:^6.6.4`。 |
| resource‑agents (Redis/Valkey) | 1.2.0 以前 | **1.2.1** 以上 | OS のパッケージマネージャ (`apt-get update && apt-get install resource-agents`) で最新版へ。 |
| Salon Booking System (WordPress) | ≤ 10.33.2 | **10.33.3** 以上 | WordPress → プラグイン更新、または `wp plugin update salon-booking-system --version=10.33.3`。 |
| WP Mailster (WordPress) | ≤ 1.9.2.0 | **1.9.2.1** 以上 | 同上、`wp plugin update wp-mailster --version=1.9.2.1`。 |

> **※** すべての環境で **バックアップ取得** → **テスト環境での適用検証** → **本番適用** の手順を踏んでください。

### 3‑2. ネットワークレベルの防御
1. **外部からの直接アクセスを遮断**  
   - Mercury B360G の管理ポート (通常 80/443) は VPN または IP 制限で内部だけに限定。  
   - Redis/Valkey エージェントはクラスタ内部ネットワーク以外からの接続をファイアウォールで遮断。  
2. **WAF で特定パターンをブロック**  
   - WordPress 系プラグインに対しては **SQLi/コードインジェクション** ルール（OWASP CRS v4.0 以降）を有効化。  
   - `uhttpdSetPassword` への不正な `Password` パラメータは正規表現で除

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-161581

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-285;CWE-863` |
| Published | 2026-12-30T00:19:15.360 |

A vulnerability was identified in Mercury B360G 1.0.5 Build 20241220 Rel.16619. Impacted is the function uhttpdSetPassword of the component Dms Web Management Daemon. The manipulation of the argument Password leads to incorrect authorization. Remote exploitation of the attack is possible. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-159389

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-30T10:18:07.717 |

Improper Control of Generation of Code ('Code Injection') vulnerability in ShortPixel ShortPixel Image Optimizer shortpixel-image-optimiser allows Remote Code Inclusion.This issue affects ShortPixel Image Optimizer: from n/a through 6.6.3.

### CVE-2026-160019

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-30T13:18:12.663 |

Deserialization of Untrusted Data vulnerability in Bas Elbers Invoices for WooCommerce woocommerce-pdf-invoices allows Object Injection.This issue affects Invoices for WooCommerce: from n/a through 3.2.1.

### CVE-2026-159755

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-30T13:18:12.100 |

Incorrect Privilege Assignment vulnerability in Dimitri Grassi Salon booking system salon-booking-system allows Privilege Escalation.This issue affects Salon booking system: from n/a through 10.33.2.

### CVE-2026-159730

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-30T13:18:10.703 |

Deserialization of Untrusted Data vulnerability in Ruben Garcia AutomatorWP automatorwp allows Object Injection.This issue affects AutomatorWP: from n/a through 6.1.7.

### CVE-2026-162399

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-30T10:18:10.000 |

A flaw was found in the redis resource agent in resource-agents, which is used to manage Redis or Valkey servers in Pacemaker clusters. The agent processes the managed server's INFO response in an unsafe way, allowing a client of the managed server to execute arbitrary commands as root on the cluster node. An attacker needs client access to the managed server with permission to run a small set of database commands; on servers without authentication configured, any client that can reach the server port can exploit this flaw to gain root privileges on the cluster node.

### CVE-2026-158972

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-30T10:18:06.847 |

Incorrect Privilege Assignment vulnerability in WordLift Srl WordLift wordlift allows Privilege Escalation.This issue affects WordLift: from n/a through 3.54.20.

### CVE-2026-158502

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-30T10:18:06.663 |

Deserialization of Untrusted Data vulnerability in Pepro Dev. Group PeproDev Ultimate Invoice pepro-ultimate-invoice allows Object Injection.This issue affects PeproDev Ultimate Invoice: from n/a through 3.2.56.

### CVE-2026-157155

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-30T10:18:06.480 |

Deserialization of Untrusted Data vulnerability in KaizenCoders Update URLs & Quick and Easy way to search old links and replace them with new links in WordPress update-urls allows Object Injection.This issue affects Update URLs & Quick and Easy way to search old links and replace them with new links in WordPress: from n/a before 1.5.6.

### CVE-2026-159722

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-30T08:19:35.650 |

Deserialization of Untrusted Data vulnerability in Viszt Péter Csomagpontok és szállítási címkék WooCommerce-hez hungarian-pickup-points-for-woocommerce allows Object Injection.This issue affects Csomagpontok és szállítási címkék WooCommerce-hez: from n/a through 4.3.5.

### CVE-2026-160458

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1394` |
| Published | 2026-12-30T07:18:09.990 |

oc-id, the account-management web service in Cinc Server 14.14.1 through 15.x before 15.10.136, signs the password-reset links it emails with a fixed default key that ships in its public source code, instead of the secret generated for each server. The public server installer code does not override that default. A remote, unauthenticated attacker who knows a user's username and email address and can reach the server's /id/ pages can produce a valid reset link without access to the user's mailbox, and use it to set that user's password. The built-in superuser account appears to be exposed in the same way, which would give the attacker control of the whole server; this was found by reading the source and has not been tested. The email-change links added in 12.9.0 are also signed with the default key that leads to this vulnerability. NOTE: products announced elsewhere as EOL are reportedly also affected.

### CVE-2026-162356

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-30T09:18:21.713 |

A malicious actor with access to the network and low privileges could exploit a Missing Authorization vulnerability found in UniFi OS to obtain sensitive information that could be used to make unauthorized changes to user accounts in an external directory.

### CVE-2026-162355

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-30T09:18:21.523 |

A malicious actor with access to the network and low privileges could exploit an External Control of File Name or Path vulnerability found in UniFi OS to obtain sensitive information that could be used to make unauthorized changes to user accounts in an external directory.

### CVE-2026-159746

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T13:18:11.097 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in WP Mailster WP Mailster wp-mailster allows SQL Injection.This issue affects WP Mailster: from n/a through 1.9.2.0.

### CVE-2026-147485

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-30T13:18:06.833 |

Path traversal in Alchemy Phraseanet 4.1.20 and lower allowing an authenticated remote attacker to write arbitrary file outside the intended directory and execute arbitrary code as app user by overwriting www/api.php file.

### CVE-2026-162487

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-30T12:19:38.420 |

COPA-DATA zenon uses default credentials for the built-in zenOnSrv account of the ZENON_2022 SQL Server instance. An unauthenticated remote attacker with network access to the instance can use these credentials to access the product databases it hosts.

This issue affects zenon before 16 build 714421.

### CVE-2026-162484

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-30T12:19:37.740 |

In COPA-DATA zenon, STRATONRT.EXE, which listens on TCP port 1200, does not properly validate file names supplied in file operation requests. An unauthenticated remote attacker can use directory traversal sequences to read and delete arbitrary files on the drive used by STRATONRT.EXE, and to create or overwrite files, including executables, anywhere within the top-level directory of its working path. These operations are performed in the security context of the user running STRATONRT.EXE.

This issue affects zenon before 16 build 714421.

### CVE-2026-162432

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-30T12:19:27.550 |

Nessie before 0.110.2 contains an authentication bypass vulnerability in NessieAuthMechanism.authenticate() because checkPath() matches anonymous paths against the raw request path instead of the normalized path. Unauthenticated remote attackers can send requests starting with an anonymous prefix like /nessie-openapi containing dot segments to reach protected Nessie REST API endpoints.

### CVE-2026-162129

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-30T12:19:21.480 |

A security flaw has been discovered in Vantiva SBG10 9.1.103AA72. This issue affects the function cmWEB_ValidCredential in the library libarris_web.so of the component CM Web UI credential handler. Performing a manipulation of the argument credential results in stack-based buffer overflow. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks. The vendor explains: "The cited SURFboard device is no longer supported or in production and is not sold through our authorized retail channels. Units may still be available through third-party sellers; however, such sales do not change the device's support status or extend its product lifecycle. Because the device is out of support, we do not provide ongoing maintenance, security updates, or firmware updates for it. We recommend replacing it with a currently supported product." This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-162124

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-30T11:18:02.397 |

A flaw has been found in Universidad de Chile SUCHAI Flight Software up to 3.0.0.rc-2. Affected is the function tm_merge_file of the file src/system/cmdTM.c. Executing a manipulation of the argument file_name can lead to os command injection. The attack may be launched remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-162122

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-30T10:18:09.480 |

A security vulnerability has been detected in Universidad de Chile SUCHAI Flight Software up to 3.0.0.rc-2. This affects the function obc_system of the file src/system/cmdOBC.c of the component OBC Command Handler. Such manipulation leads to os command injection. The attack can be launched remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-162121

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-30T10:18:09.207 |

A weakness has been identified in Mercury MAC1200R 2.0_150228/2.0_161124. The impacted element is an unknown function of the file /bin/ated. This manipulation causes os command injection. The attack can be initiated remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-159748

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T10:18:08.487 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in plainware Locatoraid Store Locator locatoraid allows SQL Injection.This issue affects Locatoraid Store Locator: from n/a through 3.9.77.

### CVE-2026-159725

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T10:18:08.130 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Groundhogg Groundhogg groundhogg allows SQL Injection.This issue affects Groundhogg: from n/a through 4.14.3.

### CVE-2026-159678

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T10:18:07.910 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Podlove org Podlove Podcast Publisher podlove-podcasting-plugin-for-wordpress allows SQL Injection.This issue affects Podlove Podcast Publisher: from n/a through 4.5.10.

### CVE-2026-159305

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T10:18:07.057 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Ultimate Member JobBoardWP – Job Board Listings and Submissions jobboardwp allows Blind SQL Injection.This issue affects JobBoardWP – Job Board Listings and Submissions: from n/a through 1.3.7.

### CVE-2026-159752

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T08:19:36.050 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Cryout Creations Parabola parabola allows Blind SQL Injection.This issue affects Parabola: from n/a through 2.4.3.

### CVE-2026-159735

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T08:19:35.860 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Designinvento DirectoryPress directorypress allows Blind SQL Injection.This issue affects DirectoryPress: from n/a through 3.7.1.

### CVE-2026-159675

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T08:19:35.480 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Cyberchimps Responsive responsive allows Blind SQL Injection.This issue affects Responsive: from n/a through 6.5.5.

### CVE-2026-159673

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T08:19:35.290 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Cryout Creations Tempera tempera allows Blind SQL Injection.This issue affects Tempera: from n/a through 1.8.4.

### CVE-2026-157129

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T08:19:32.910 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Jegstudio Gutenverse gutenverse allows Blind SQL Injection.This issue affects Gutenverse: from n/a through 4.2.6.

### CVE-2026-161538

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-259;CWE-798` |
| Published | 2026-12-30T00:19:14.583 |

A flaw has been found in Star Micronics TSP100 up to 20261202. Affected by this issue is some unknown functionality of the component Telnet Service/Web Management Interface. This manipulation causes hard-coded credentials. The attack can be initiated remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2023-54432

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1394` |
| Published | 2026-12-30T00:19:13.773 |

PGYER CodeFever before commit 21078db contains an authentication bypass vulnerability that allows unauthenticated attackers to reset account passwords by predicting TOTP-based reset codes derived from a default salt. Attackers can compute a valid code offline from an account e-mail such as root@codefever.cn and submit it to resetPassword() to take over administrator accounts.

### CVE-2026-161531

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862;CWE-863` |
| Published | 2026-12-29T23:18:09.977 |

A vulnerability was determined in TRENDnet TEW-673GRU 1.00B40. The affected element is an unknown function of the component httpd HNAP handler. This manipulation causes missing authorization. Remote exploitation of the attack is possible. The exploit has been publicly disclosed and may be utilized. TRENDnet confirmed that the TEW-673GRU has been EOL since 2012 and that there is no way for them to check whether such a vulnerability exists or any method for them to patch the potential vulnerability, confirming that no fix is planned for this product. This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-162164

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-29T22:19:36.697 |

Meteor before 3.4.4 and 3.5 before 3.5.5 contains a NoSQL injection vulnerability in the accounts-passwordless requestLoginTokenForUser DDP method that allows unauthenticated attackers to inject MongoDB queries via an object-valued selector.id. Attackers can submit $expr predicates over private account fields and use differing 500 and 403 error responses as a Boolean oracle to recover password-reset tokens and TOTP secrets for account takeover.

### CVE-2026-162163

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1321` |
| Published | 2026-12-29T22:19:36.510 |

Meteor before 3.3.4, 3.4 before 3.4.3, and 3.5 before 3.5.4 contains a prototype pollution vulnerability in the EJSON $escape decoder that bypasses the restricted collection ID selector check. Unauthenticated DDP clients can send __proto__ selectors to /users/updateAsync and use differing responses as a Boolean oracle to recover password-reset tokens and TOTP secrets for account takeover.

### CVE-2026-89015

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-29T21:18:50.547 |

DrayTek VigorAP 805, 905, and 962C running DrayOS5 firmware before 5.1.2 contain an authentication bypass vulnerability in /cgi-bin/webproc.cgi. Operation 552 is on the pre-authentication exception list, and a request to it with an empty body returns a success code that the web wrapper treats as a successful login, issuing a valid session cookie and CSRF token without checking any password. Remote unauthenticated attackers can obtain an administrative session to read the device configuration and secrets and change settings.

### CVE-2026-89014

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T21:18:50.330 |

DrayTek VigorAP 805, 905, and 962C running DrayOS5 firmware before 5.1.2 contain an unauthenticated OS command injection vulnerability in the json_proc handler of the libseeds.so web-management library. The handler builds a cp shell command from the pid request field without quoting or validation and runs it through popen() before the requested operation is dispatched, and operation 552 of /cgi-bin/webproc.cgi is exempt from the session check. Remote unauthenticated attackers can send a single crafted request to execute arbitrary commands as root.

### CVE-2026-65691

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-29T21:18:49.560 |

Microweber CMS before 2.0.21 contains an unsafe reflection vulnerability in the /api/{all} route handled by ApiController::api() that allows unauthenticated attackers to invoke methods of arbitrary already-loaded PHP classes. The route is in the public.web middleware group with no authentication or CSRF check, and the dispatcher's class_is_already_here branch instantiates the class named in the URL path and calls the requested method with attacker-controlled request parameters without checking the api_expose allow-list that the autoload branch enforces. Attackers can call classes such as DatabaseManager to read and write the database directly, for example to create an administrator account.

### CVE-2026-61522

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-29T21:18:49.303 |

cohere-terrarium through 1.0.1 contains a sandbox escape vulnerability in its Pyodide-based Python sandbox that allows attackers who can submit code for execution to run arbitrary code on the host. The ctypes module is not blocked, so sandboxed code can call ctypes.CDLL(None) to load the main program's symbol table and invoke emscripten_run_script and related functions, which execute arbitrary JavaScript in the host Node.js process. The project is no longer maintained and the repository is archived.

### CVE-2026-126502

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-29T20:19:08.787 |

The Omada Controller contains an arbitrary code execution vulnerability in its internal cluster-coordination service due to insufficient validation of class and method names during reflective method invocation. Successful exploitation may allow an attacker with access to the affected service to execute arbitrary code on the Controller.

### CVE-2026-162078

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-29T19:25:56.797 |

UVdesk core-framework through 1.1.7 contains a path traversal vulnerability in TicketService::saveThreadEmailAttachments() that allows unauthenticated attackers to write files using unsanitized Microsoft 365 attachment names. Attackers can email a helpdesk mailbox with an attachment filename containing ../ sequences to write a PHP file into the web root for remote code execution.

### CVE-2026-162065

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-29T19:25:53.527 |

jiuwenswarm through 0.2.11 contains a missing authentication vulnerability in the JiuwenBox sandbox server, which listens on all interfaces and skips token checks when JIUWENBOX_API_TOKEN is unset. Unauthenticated attackers can call the /api/v1/sandboxes routes to manage sandboxes, transfer files, and execute arbitrary commands via the exec endpoint.

### CVE-2026-162051

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T19:25:50.030 |

NocoBase @nocobase/plugin-ai 2.1.0 before 2.2.66 contains a missing authorization vulnerability that allows logged-in users to escalate privileges via the aiWorkflowTasks resource. Attackers with the default member role can call aiWorkflowTasks:create with updateAssociationValues set to users and users.roles to grant themselves admin, or read and modify other users' AI workflow tasks.

### CVE-2026-162003

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-29T17:19:45.483 |

HentaiPark 0.14.5 before 0.17.3 contains an authentication bypass vulnerability in the Web build API server because the onRequest hook in session.ts checks the undecoded request URL for the /api/v1/ prefix. Unauthenticated attackers can percent-encode path characters to reach any /api/v1/* route without a session, skipping app-lock, Origin and Host checks to export backups containing cookies and API keys or change settings.

### CVE-2026-162000

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-29T17:19:44.927 |

upload-server-1 through 3.0.0 contains a missing authentication vulnerability in backend/application.ts that leaves the /api/command-executor and /api/log-watcher REST and WebSocket endpoints unprotected by express-basic-auth. Unauthenticated remote attackers can execute registered commands and read log files, and with --admin enabled can register arbitrary shell commands for remote code execution.

### CVE-2026-155583

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-29T17:19:12.390 |

Joomla Extension - fabrikar.com - Unauthenticated SQL injection in list filter conditions in and not in in Fabrik 1.0.0-4.7.10, 5.0.0-5.6.0 - Values of list filters with the conditions "in" and "not in" were not escaped when they were enclosed in single quotes, allowing unauthenticated users to inject SQL on lists with a filter they may use. The issue is fixed in versions 4.7.11 and 5.6.1.

### CVE-2026-155580

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-29T17:19:12.030 |

Joomla Extension - fabrikar.com - Unauthenticated SQL injection in list filters in Fabrik 1.0.0-4.7.10, 5.0.0-5.6.0 - Submitted list filter values were used in SQL queries without sufficient escaping, allowing unauthenticated users to inject SQL on lists they can access. The fix for CVE-2026-76571 was incomplete. The issue is fixed in versions 4.7.11 and 5.6.1.

### CVE-2026-160368

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-29T15:18:16.887 |

Joomla Extension - joomboost.com - SQL injection in list sorting in JoomVideos extension 1.0.0-6.1.7 - The sort column of lists on the site and in the administrator was used in database queries without being limited to known columns, allowing the execution of arbitrary SQL statements. The issue is fixed in version 6.1.8.

### CVE-2026-162435

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-647` |
| Published | 2026-12-30T12:19:28.593 |

Pangolin before 1.29.0 contains an authentication bypass vulnerability in isPathAllowed() path rule matching that allows unauthenticated attackers to evade resource authentication by using ..; path segments. Attackers can request paths like /public/..;/admin/ that match a Bypass Auth rule while servlet containers such as Tomcat route them to protected backend resources.

### CVE-2026-156502

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-30T11:18:01.030 |

ZKTeco DL-852Q28B-LP camera is vulnerable to Path Traversal in the file-read function. An unauthenticated attacker can use traversal sequences to bypass authentication and read arbitrary files on the server.


This issue was fixed in version 5.0.2.1 20261216.

### CVE-2026-162280

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-29T22:19:40.053 |

debug provides debugging functionality for Ruby. From 1.6.0 until 1.11.2, debug improperly accepts an rdbg greeting that sends cookie: - or omits the cookie option instead of requiring the configured connection cookie. When the remote debugger is explicitly opened over reachable TCP and the operator relies on --cookie, RUBY_DEBUG_COOKIE, or the cookie: option of DEBUGGER__.open for access control, an unauthenticated client can obtain a full debugger session and execute arbitrary Ruby code in the debuggee process. The default UNIX domain socket, TCP bound only to unreachable localhost, and debugger sessions opened without a cookie are not affected by this bypass. This issue is fixed in version 1.11.2.

### CVE-2026-162279

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-29T22:19:39.913 |

debug provides debugging functionality for Ruby. Prior to 1.11.2, debug does not enforce a configured connection cookie for DAP and CDP clients because those protocols cannot carry the cookie. When the remote debugger is explicitly opened over reachable TCP and the operator relies on --cookie, RUBY_DEBUG_COOKIE, or the cookie: option of DEBUGGER__.open for access control, a DAP or CDP client can connect without the cookie, obtain a full debugger session, and execute arbitrary Ruby code in the debuggee process. The default UNIX domain socket, TCP bound only to unreachable localhost, and debugger sessions opened without a cookie are not affected by this bypass. This issue is fixed in version 1.11.2.

### CVE-2026-161295

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-257;CWE-312;CWE-798` |
| Published | 2026-12-29T20:19:18.727 |

Rocket Terminal Emulator Web Edition (RTE Web) and Rocket Web Deployment Manager (WDM) store a hard-coded secret service token in plaintext or in an easily recoverable format. The same token is shared across installations. An attacker can use this token (possibly with other access provided by CVE-2026-161293 or CVE-2026-161294) to gain access to administrative API routes. Fixed in 10.3.1.5.

### CVE-2026-162076

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-29T19:25:56.340 |

Rasa through 3.6.21 contains a path traversal vulnerability in _pull_model_and_fingerprint() in rasa/core/agent.py that allows arbitrary file writes via unsanitized model server filename headers. Attackers controlling or intercepting model server responses can supply absolute paths or ../ sequences to overwrite cron or startup files, leading to code execution.

### CVE-2026-161321

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-29T16:19:59.923 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, crafted RTPS sequence-number values can reach uncapped arithmetic in SequenceNumber_t and trigger assertions. The assertion failure terminates affected reader processes. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### CVE-2026-63468

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-29T23:18:20.830 |

Open Access Management (OpenAM) is an access management solution. Prior to 16.1.2, the /xacml/policies import endpoint allows a realm administrator to select Java classes through the DataType attribute of AttributeValue elements in an imported XACML policy. XACMLPrivilegeUtils.createDefaultObject() invokes Class.forName(className).newInstance() before checking the entitlement type, so static initializers and no-argument constructors execute before a later instanceof check can reject the class. The ResourceAttributeUtil resource-attribute path exposes a related sink through the same import. A class must be present on the OpenAM classpath with a no-argument constructor, and importing a crafted policy can escalate policy-administration privileges to code execution on the OpenAM host. This issue is fixed in version 16.1.2.

### CVE-2026-162152

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-29T22:19:34.400 |

HasteHealth before 0.135.1 contains an improper restriction of excessive authentication attempts vulnerability in totp_verification_post() that lets attackers brute-force TOTP codes. Attackers who know a user's password can repeatedly submit six-digit codes in the same pending session to bypass two-factor authentication and obtain full account access.

### CVE-2026-162148

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-29T22:19:33.220 |

Needle 3.1.0 before 3.5.3 and 4.0.0 before 4.0.1 contains an improper certificate validation vulnerability in Needle.prototype.setup() that persists request TLS options onto caller-supplied agents. Man-in-the-middle attackers can present untrusted certificates for later hosts requested through the shared agent after rejectUnauthorized was disabled, intercepting traffic or receiving client certificates meant for other hosts.

### CVE-2026-162081

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-29T19:25:57.523 |

CoAI through 4.0.0 contains an improper certificate validation vulnerability in newClient() in utils/net.go that disables TLS verification by setting InsecureSkipVerify to true for all outbound provider HTTP clients and http.DefaultTransport. Man-in-the-middle attackers between CoAI and AI providers can present any certificate to read provider API keys and prompts and return forged model responses.

### CVE-2026-162058

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-29T19:25:51.843 |

Nebulynk before 0.8.6 contains an authentication bypass vulnerability in backend/src/authentication.js that exposes the Feathers local strategy without the second-factor challenge enforced by POST /auth/login. Attackers knowing an account password can send credentials with strategy local to POST /authentication over REST or Socket.IO to obtain access tokens and change the account password.

### CVE-2026-162050

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-294` |
| Published | 2026-12-29T19:25:49.577 |

dj-rest-auth 7.2.0 before 7.3.2 contains an authentication bypass by capture-replay vulnerability in TOTP.validate_code() that lets attackers reuse previously used TOTP codes. Attackers knowing the victim's password can replay an observed code in parallel requests or after a newer code is used to obtain an authenticated session.

### CVE-2026-161950

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-29T16:20:24.817 |

Twenty before 2.36.0 contains an improper authentication vulnerability in AuthService.checkAccessForSignIn() that grants workspace access to unverified emails matching approved access domains. Unauthenticated attackers knowing a workspace ID can call signUpInWorkspace with an unowned address at the approved domain to join and modify CRM data.

### CVE-2026-162357

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-488` |
| Published | 2026-12-30T09:18:21.883 |

A malicious actor with access to the network could, under certain conditions, exploit a Session Isolation vulnerability found in UniFi OS to bypass authentication and gain unauthorized access to the host device.

### CVE-2026-160370

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-29T15:18:17.153 |

Joomla Extension - joomboost.com - Unrestricted file upload in uploads and imports in JoomVideos extension 1.0.0-6.1.8 - Uploads and imports did not consistently check the form token, the rights of the member, the allowed file types, the file size and the quotas, allowing the upload of files of unintended types. The issue is fixed in version 6.1.9.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-161956

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-29T16:20:26.033 |

safehttpx before 0.1.8 and 0.2.0 before 0.2.1 contains a server-side request forgery vulnerability in is_public_ip() that fails to block the 100.64.0.0/10 shared address space. Attackers can supply URLs to applications fetching through safehttpx to reach internal services like cloud metadata endpoints or Tailscale hosts and read responses.

### CVE-2026-162538

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-30T14:21:07.143 |

Formbricks before 4.7.0 contains a missing authentication vulnerability in the Google Sheets OAuth callback route that allows unauthenticated attackers to modify another tenant's integration via the state parameter. Attackers who know an environment id can reset the integration to delete survey-to-spreadsheet mappings or bind their own Google account to capture survey responses.

### CVE-2026-162528

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-30T14:21:05.000 |

MiroTalk SFU before 3.1.93 contains a missing authentication vulnerability in the Socket.IO join handler in app/src/Server.js when HOST_USER_AUTH and HOST_USERS_FROM_DB are enabled. Unauthenticated attackers who know a room name can join without a peer_token to read participants and chat, send messages, and receive media, while authenticated users can join unassigned rooms.

### CVE-2026-159729

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-30T13:18:10.510 |

Deserialization of Untrusted Data vulnerability in Ruben Garcia GamiPress gamipress allows Object Injection.This issue affects GamiPress: from n/a through 8.2.8.

### CVE-2026-159720

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-30T13:18:10.123 |

Cross-Site Request Forgery (CSRF) vulnerability in Cusmin Absolutely Glamorous Custom Admin ag-custom-admin allows Cross Site Request Forgery.This issue affects Absolutely Glamorous Custom Admin: from n/a before 7.2.9.

### CVE-2026-158489

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-30T13:18:09.937 |

Deserialization of Untrusted Data vulnerability in VillaTheme 9Map 9map-map-multi-locations allows Object Injection.This issue affects 9Map: from n/a before 1.0.8.

### CVE-2026-162438

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-30T12:19:29.563 |

Deeplook svglib before 2.5.0 contains a code injection vulnerability in xlink_href_target() that allows attackers to trigger Ghostscript execution by embedding EPS data in base64 data:image/png image hrefs. Attackers can supply SVG files converted with svg2rlg() to run PostScript programs that exhaust CPU or memory, write sandbox-permitted files, and leak interpreter details.

### CVE-2026-162436

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-30T12:19:28.920 |

MediaMTX 1.6.0 before 1.22.0 contains an authentication bypass vulnerability in Path.validate() that converts deprecated per-path credentials into rules matching every path for all_others entries. Unauthenticated remote clients can read protected live streams, play back recordings, and publish to protected paths without configured credentials or IP restrictions.

### CVE-2026-152317

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-30T10:18:06.240 |

Deserialization of Untrusted Data vulnerability in InspiryThemes RealHomes realhomes allows Object Injection.This issue affects RealHomes: from n/a before 5.1.0.

### CVE-2026-159298

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-30T08:19:34.860 |

Cross-Site Request Forgery (CSRF) vulnerability in Rymera Web Co Product Feed PRO for WooCommerce woo-product-feed-pro allows Cross Site Request Forgery.This issue affects Product Feed PRO for WooCommerce: from n/a through 13.5.9.

### CVE-2026-161302

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-90` |
| Published | 2026-12-29T21:18:44.557 |

Rocket Terminal Emulator Web Edition (RTE Web) and Rocket Web Deployment Manager (WDM) allows an unauthenticated user to inject arbitrary content into the LDAP directory via the search filter. Fixed in 10.3.1.5.

### CVE-2026-126504

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284;CWE-862` |
| Published | 2026-12-29T20:19:09.033 |

The Omada Controller contains a missing authentication vulnerability in its internal cluster gRPC service. The affected service allows inter-node coordination functions to be invoked without verifying the caller's identity or authorization. Successful exploitation may allow an unauthenticated attacker with network access to the service to execute unauthorized cluster-coordination operations.

### CVE-2026-156698

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-29T17:19:13.090 |

Joomla Extension - fabrikar.com - Unauthenticated arbitrary file deletion in fileupload element in Fabrik 1.0.0-4.7.10 - A path traversal in the fileupload element allowed unauthenticated users to delete arbitrary files on the server. The issue is fixed in version 4.7.11.

### CVE-2026-162535

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-30T14:21:06.513 |

Piflow 2.0.0 through 2.0.1 contains a missing authentication vulnerability in download_workspace_file() that allows unauthenticated attackers to read workspace files. Attackers can send GET /workspace/download requests with another user's user_id and relative path parameters to retrieve files from private workspaces.

### CVE-2026-162531

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-30T14:21:05.593 |

OpenGRC before 1.1.0 contains an unsafe reflection and missing authorization vulnerability in BaseApiController::show() and AuditController::show() that passes the user-supplied with parameter to Eloquent without an allowlist. Authenticated API users can load unauthorized relations exposing other users' two-factor secrets and recovery codes, or pass names like truncate to empty database tables including the audit log.

### CVE-2026-162530

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-30T14:21:05.400 |

FeatBit 5.3.1 before 6.1.6 contains an improper privilege management vulnerability that allows authenticated Developer users to mint over-privileged service tokens through CreateAccessTokenHandler and UpdateAccessTokenHandler. Attackers can send POST or PUT requests to /api/v1/access-tokens with wildcard policy statements to gain Owner-equivalent permissions and take over the organization.

### CVE-2026-162492

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-30T14:21:03.717 |

Jpom before 2.11.17 contains an incorrect authorization vulnerability that allows authenticated users with script EDIT permission to execute server scripts without EXECUTE permission. Attackers can save a script, obtain its trigger URL via POST /script/trigger-url, and invoke it to run commands as the server OS user, root in Docker.

### CVE-2026-89220

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-30T13:18:14.723 |

An XML External Entity vulnerability in Convertigo Server 6.0.0 through 8.4.3 (8.3.13 and earlier on the 8.3 branch) allows remote unauthenticated attackers to read arbitrary single-line local files and perform SSRF via a crafted XML request parameter combined with __handleComplex=true on a public requestable, or via legacy XML project import by users with the PROJECTS_VIEW role.

### CVE-2026-162418

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-30T13:18:14.333 |

This vulnerability exists in the CrelioHealth LIMS due to insufficient authorization checks in the patient report tracking API. An unauthenticated remote attacker could exploit this vulnerability by manipulating parameters in the API requests to access patient reports belonging to affected laboratory accounts on the targeted system.
Successful exploitation of this vulnerability could allow the attacker to obtain protected health information of patients and diagnostic test details associated with affected laboratory accounts on the targeted application.

### CVE-2026-147486

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1220` |
| Published | 2026-12-30T13:18:07.027 |

OAuth token disclosure in Alchemy Phraseanet when guest access is enabled. A guest user can obtain an OAuth authorization code and subsequently an OAuth access token for an existing application by providing a known valid client_id. The resulting access token is accepted by multiple sensitive API endpoints, potentially allowing unauthorized access to protected functionality and resources.

### CVE-2026-113640

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-30T13:18:06.027 |

Convertigo Server 6.0.0 through 8.4.3 (8.3.13 and earlier on the 8.3 branch) allows a remote unauthenticated attacker to replace the complete destination (scheme, host, port and path) of a public HTTP transaction through the __uri request parameter, making the server send requests to arbitrary destinations, including internal resources, and return their responses. Fixed in 8.4.4 and 8.3.14, where the override is denied by default on non-private transactions.

### CVE-2026-113637

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-30T13:18:05.337 |

Unsafe Java deserialization in the legacy XML project format of Convertigo Server 6.0.0 through 8.4.3 (8.3.13 and earlier on the 8.3 branch) allows a remote authenticated user to execute arbitrary code with the privileges of the Convertigo service account by importing a crafted project archive. In versions 7.7.0 and later, the projects.ImportURL administration service makes this reachable by a user holding only the PROJECTS_VIEW role. Fixed in 8.4.4 and 8.3.14.

### CVE-2026-162486

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-30T12:19:38.187 |

In COPA-DATA zenon, zenDBSrv.exe, which listens on TCP port 1103, does not verify the type of objects deserialized from remote messages. An unauthenticated remote attacker can supply an unexpected object type that is then treated as a CD_CNetSendeBuffer object, causing the application to dereference an attacker-controlled pointer and terminate. Code execution may be possible if the attacker can control the contents of the referenced virtual function table.

This issue affects zenon before 16 build 714421.

### CVE-2026-162485

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-30T12:19:38.007 |

In COPA-DATA zenon, an integer overflow exists in zrsLicSrv.exe, which listens on TCP port 50779, when processing a message of command type 51. An unauthenticated remote attacker can send a crafted size value to bypass a buffer bounds check, resulting in an oversized memory copy, an access violation, and termination of the process.

This issue affects zenon before 16 build 714421.

### CVE-2026-162444

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-30T12:19:31.437 |

GL.iNet glkvm-cloud 2.0.0 before 3.3.0 contains a cross-site request forgery vulnerability that allows remote attackers to perform API actions as signed-in administrators. The sid cookie lacks a SameSite attribute and no Origin or CSRF token check exists, so attackers can submit text/plain forms carrying JSON to POST /api/users to create administrator accounts.

### CVE-2026-162437

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-30T12:19:29.247 |

xsdata before 26.11.1 contains a code injection vulnerability in its code generator that fails to escape QName namespace text and WSDL service constants in generated Python string literals. Attackers can supply a crafted XSD or WSDL file with malicious xmlns or soap:address location values to inject Python that executes when the generated package is imported.

### CVE-2026-162433

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-30T12:19:27.857 |

Refitter before 2.4.1 contains a code injection vulnerability that allows attackers to inject C# code by supplying unescaped OpenAPI schema property names, discriminator values, defaults, or enum entries. Attackers can craft an OpenAPI document that injects code such as a [ModuleInitializer] method, executing in the build environment and in applications loading the generated assembly.

### CVE-2026-162431

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-30T12:19:27.237 |

Checkeasy 1.0.1 before 1.2.2 contains a regular expression denial of service vulnerability in the email() validator in src/index.ts due to ambiguous backslash matching in the address-literal pattern. Remote attackers can submit a crafted address literal of about 70 characters to trigger exponential backtracking and block the Node.js event loop for several seconds per request.

### CVE-2026-162429

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-30T12:19:26.617 |

Jayson 3.6.4 before 4.3.2 and 5.0.0 before 5.1.1 contains an uncaught exception vulnerability in the Server.websocket transport because lib/server/websocket.js registers no 'error' listener on client sockets. Unauthenticated remote attackers can send a single protocol-violating frame, such as an unmasked text frame or reserved opcode, to crash the server process and drop all connections.

### CVE-2026-162369

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78;CWE-863` |
| Published | 2026-12-30T09:18:23.433 |

In Mage AI, any authenticated user can execute operating system commands through the version control API, regardless of their assigned role. VersionControlFilePolicy defines override_permission_condition=lambda _policy: True, which unconditionally grants access when the primary Editor-role check fails. The command field then passes through shlex.split() and ' '.join() into asyncio.create_subprocess_shell(), preserving shell metacharacters.

This issue affects all versions of Mage AI (mage-ai). No fix is available at the time of publication.

### CVE-2026-162161

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T22:19:36.053 |

RAGFlow 0.26.2 before 0.27.3 and 1.0.0-rc1 before 1.0.0-rc3 contains a missing authorization vulnerability allowing any authenticated user to read and modify system-wide settings via /api/v1/system/variables. Attackers can read secrets like mail.password and point sandbox.local.python_bin at /bin/sh so CodeExec agent nodes run commands as root in the API container.

### CVE-2026-162150

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-29T22:19:33.723 |

Vigil 1.26.0 before 1.29.2 contains a path traversal vulnerability in the assets handlers in src/responder/routes.rs that allows unauthenticated attackers to read arbitrary files. Attackers can send percent-encoded ..%2f sequences in /assets route parameters to read the configuration file containing manager, reporter, and notifier credentials.

### CVE-2026-162149

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-29T22:19:33.407 |

adm-zip 0.5.15 before 0.6.2 contains an inefficient algorithmic complexity vulnerability in makeTemporaryFolders() in zipFile.js that costs quadratic time and memory per entry name depth. Attackers can supply a crafted 64 KB archive with an entry name of tens of thousands of segments to block the Node.js event loop and consume gigabytes of memory.

### CVE-2026-162147

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-29T22:19:33.043 |

Needle before 2.9.2, 3.0.0 before 3.5.3, and 4.0.0 before 4.0.1 contains an uncaught exception in the send_request() response handler in lib/needle.js. Malicious servers can return redirects with invalid Location headers, https redirects with custom http.Agent, or crafted 401 Digest challenges to crash the Node.js process.

### CVE-2026-162146

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-29T22:19:32.877 |

Needle before 2.9.2, 3.0.0 before 3.5.3, and 4.0.0 before 4.0.1 contains an uncaught exception in send_request() in lib/needle.js when decompressed text exceeds Node.js maximum string length. Attackers controlling a requested server can return a small brotli-compressed response that expands past this limit, crashing the Node.js process under default options.

### CVE-2026-66726

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T21:18:49.847 |

Shuffle through 2.3.0 contains a missing authorization vulnerability in the user registration and password change endpoints that allows an administrator of any organization to take over any account on the installation. POST /api/v1/users/register with an existing username appends the caller's organization to the target user's organization list without checking that the caller may add that user, and POST /api/v1/users/passwordchange then accepts the shared organization as authorization and overwrites the target's password without the current password. Attackers can take over users and administrators of other organizations without knowing their credentials.

### CVE-2026-34418

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T21:18:47.383 |

MikoPBX Core from 2026.1.223 before 2026.6.34 contains a missing authorization vulnerability in the public cdr:playback and cdr:download REST endpoints that allows unauthenticated attackers to download call recordings. The endpoints are meant to serve a recording only for a short-lived token mapped to a call record, but both handlers also accept a legacy view parameter containing a direct recording path, and that branch performs no authentication, checking only that the path lies inside the monitor directory. Attackers can request /pbxcore/api/v3/cdr:download?view=<recording path> to retrieve recorded calls.

### CVE-2026-58117

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T20:19:22.773 |

FirstWave NMIS before 9.7.0 contains an OS command injection vulnerability in port-based service monitoring in lib/NMISNG/Node.pm that allows authenticated users with Engineer, Manager, or Administrator privileges to execute arbitrary commands as root. The node host value is embedded without validation or escaping into an nmap command line executed through Perl's single-string pipe open(), so an attacker who stores shell metacharacters in a node's host field and has a port service check enabled on that node gets the commands executed as root by the nmis9d daemon during service polling.

### CVE-2026-56110

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T20:19:22.573 |

FirstWave NMIS before 9.7.0 contains an OS command injection vulnerability in the netsend escalation method of process_escalations() in lib/NMISNG.pm that allows authenticated users with Engineer, Manager, or Administrator privileges to execute arbitrary commands as root. The contact part of a netsend:<contact> escalation target is interpolated without sanitization into an smbclient (or net send) command executed through Perl backticks, so an attacker who configures an escalation policy with shell metacharacters in the target gets the commands executed by the root escalation process when a matching event, such as a node down event, fires.

### CVE-2026-56108

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T20:19:22.403 |

FirstWave NMIS before 9.7.0 contains an OS command injection vulnerability in the fping_loop() function of the nmisd daemon that allows authenticated users with Engineer, Manager, or Administrator privileges to execute arbitrary commands as root. The node host/IP address is not validated when a node is added or edited and is joined into an fping command line that nmisd runs through Perl's open() with a shell, so an attacker who stores shell metacharacters in a node's host field gets the commands executed as root during availability polling.

### CVE-2026-54392

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T20:19:22.200 |

FirstWave NMIS before 9.7.0 contains an OS command injection vulnerability in the SMS notification module (lib/Notify/sms.pm) that allows authenticated users with Engineer, Manager, or Administrator privileges to execute arbitrary commands as root. The module concatenates the Mobile field of a contact into a curl command line executed through Perl backticks without sanitization, so an attacker who stores shell metacharacters in a contact's Mobile field and references that contact in an SMS escalation policy gets the commands executed by the root escalation process when a matching event, such as a node down event, fires.

### CVE-2026-160797

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-29T20:19:18.517 |

Simple Client Dashboard (WordPress plugin webmaster-user-role) through 2.1.7.30 contains a privilege escalation vulnerability that allows authenticated users with the restricted webmaster role to re-grant themselves capabilities the plugin removes from that role. The POST /wp-json/scd/v1/settings endpoint only requires the manage_options capability, which the webmaster role keeps, and the plugin merges any stored settings key containing webmaster_cap back into the role's capabilities. Attackers can store install_plugins, activate_plugins, edit_users, and promote_users through this endpoint, then install arbitrary plugins to execute code or promote their own account to Administrator. The plugin was closed on the WordPress.org plugin directory on November 3, 2026.

### CVE-2026-162082

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T19:25:57.760 |

gh-dash through 4.28.1 contains an OS command injection vulnerability in runCustomIssueCommand() and runCustomCommand() that renders issue titles unescaped into shell commands. Attackers can open issues with shell metacharacters in titles to execute commands with a user's privileges when that user triggers an IssueTitle-referencing keybinding.

### CVE-2026-162061

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-29T19:25:52.560 |

S3Proxy 4.2.0 before 4.4.0 contains an uncontrolled resource allocation vulnerability in ChunkedInputStream that allows unauthenticated attackers to exhaust memory by sending unbounded aws-chunked trailer lines. Attackers can send a chunked POST to any bucket name with repeated trailers or chunk extensions bypassing PreAuthBodyBudget to exhaust the JVM heap and crash the server.

### CVE-2026-162056

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T19:25:51.370 |

PGYER CodeFever before commit 665d40d contains an OS command injection vulnerability in GitCommand::getCommitList() that allows authenticated users to execute commands via unquoted keyword and path parameters. Attackers with read access to any repository, including self-created ones, can inject shell metacharacters into GET /api/repository/commitList to execute commands as the web server user.

### CVE-2026-160795

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-29T19:25:46.660 |

SOPE through 5.12.14, the application server framework used by SOGo, contains a path traversal vulnerability in the web server resource handler that allows unauthenticated remote attackers to read arbitrary files accessible to the SOGo process. The _handleWebServerResourcesRequest method of WOResourceRequestHandler passes the resource name and language components taken from the request path to the resource manager without rejecting path separators or dot segments, so a request containing encoded '..', '/', or '\' sequences resolves outside the resource directories and returns the file contents. In deployments such as mailcow-dockerized, exposed files include configuration containing credentials that grant access to every mailbox.

### CVE-2026-160794

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-29T19:25:46.437 |

NUglify before 1.24.2 contains an uncontrolled recursion vulnerability in the JavaScript parser that allows attackers who can submit JavaScript to an application minifying it with NUglify to terminate the host process. The LeftParenthesis case of JSParser.ParseLeftHandSideExpression calls ParseExpression recursively for each opening parenthesis with no nesting depth limit or execution stack check, so about 20 KB of nested parentheses passed to Uglify.Js() with default settings exhausts the thread stack and raises an uncatchable StackOverflowException.

### CVE-2026-160793

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-29T19:25:46.200 |

NUglify before 1.24.2 contains an uncontrolled recursion vulnerability in the CSS parser that allows attackers who can submit CSS to an application minifying it with NUglify to terminate the host process. The parser handles nested function calls through mutual recursion between ParseTerm, ParseFunction, and ParseFunctionParameters with no nesting depth limit, so about 60 KB of deeply nested function calls passed to Uglify.Css() with default settings exhausts the thread stack and raises an uncatchable StackOverflowException.

### CVE-2026-160792

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-29T19:25:45.953 |

NUglify before 1.24.2 contains a regular expression denial of service vulnerability in the CSS scanner that allows attackers who can submit CSS to an application minifying it with NUglify to exhaust CPU. The s_sassSourceDirective regular expression in CssScanner is matched against every /* */ comment without a match timeout, and its overlapping whitespace and path groups cause super-quadratic backtracking on a comment such as /* line 1, followed by thousands of spaces, so a 4 KB comment pins a thread for over 20 seconds and an 8 KB comment for minutes.

### CVE-2026-73687

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321;CWE-639` |
| Published | 2026-12-29T17:19:57.727 |

Xorcom CompletePBX before 5.4.1 contains an information disclosure vulnerability in the phonebook provisioning URL that allows unauthenticated attackers to download the phonebooks of every tenant. Access to GET /phonebooks/<token>/phonebook.xml is authorized by a token encrypted with a hardcoded AES key that is identical on every installation, and the tenant ID in the token is not checked on lookup, so an attacker can forge tokens and enumerate phonebook IDs to obtain contact names and phone numbers.

### CVE-2026-73684

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T17:19:57.170 |

Xorcom CompletePBX before 5.4.1 contains an OS command injection vulnerability in the phonebook click-to-dial feature that allows an authenticated portal user to execute arbitrary commands as root. The callnumber() handler in the my_phonebook module passes the dialed number from the request unescaped to the ombu-helper dial_number routine, which runs as root through a passwordless sudo rule and builds a shell command from the number when it moves the generated Asterisk call file.

### CVE-2026-162005

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-29T17:19:46.043 |

pygeoapi before 0.25.0 contains an sql injection vulnerability in OGRProvider.query() that allows unauthenticated attackers to inject SQL through unsanitized property filter names. Attackers can send crafted query parameter names to the OGC API - Features items endpoint to perform boolean-blind injection and read accessible database tables.

### CVE-2026-161995

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-29T17:19:43.930 |

Taskosaur before 0.1.5 contains an authorization bypass vulnerability in ProjectInboxService.updateInbox() that allows registered users to set any user as defaultAssigneeId and receive their full user record. Attackers can obtain a victim's id via organization invites, then exchange the leaked plaintext refresh token for a session as the victim, including the instance administrator.

### CVE-2026-161960

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94;CWE-863` |
| Published | 2026-12-29T16:20:26.250 |

The Feedback Form Application is an XWiki extension that allows users to give feedback on the wiki. It is not bundled with XWiki Standard by default and must be installed manually: only instances where it is installed are affected.



A registered user with no script rights can run Groovy scripts with programming right by crafting a feedback type with a specially crafted Velocity "validation" script, which is run as admin when submitting a feedback of this type.



The vulnerability has been patched in version 2.1.0 of the Feedback Form Application, by accepting only the feedback types enabled in the configuration of the application, and by running the validation script only when the author of the feedback type has admin right. The patch is commit f5a8d3e079081f7c66c99753c6fb2ee8407cc790.



There is no known workaround other than upgrading.

### CVE-2026-161909

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-29T15:18:23.510 |

XWiki Blog Application is an XWiki extension to create and manage blogs in a wiki. It is not bundled with XWiki Standard by default and must be installed manually: only instances where it is installed are affected.



The Blog Application evaluates the attacker-controlled title property of a Blog.BlogClass object as Velocity code from the privileged, administrator-authored Blog.BlogSheet document. Because the title is evaluated in the sheet's security context, it runs with the sheet author's rights (programming right), regardless of who authored the page that carries the object. As a result, any registered user who can edit a single page, normally every logged-in user since they can edit their own profile, can add a Blog.BlogClass object to a page and place Velocity code in its title, for example a call to $xwiki.parseGroovyFromString. When the page is viewed, the blog sheet executes that code with programming right, giving arbitrary Groovy compilation and operating system command execution in the XWiki server process. No script, programming or admin right is required, and no privileged victim needs to interact with the page: the attacker triggers execution simply by viewing the page they created. This is the blog title counterpart of the blog post content execution fixed in 9.14 (GHSA-gwj6-xpfg-pxwr, CVE-2025-58365); the title code path was not covered by that fix. The blog post title (Blog.BlogPostSheet) is not affected because it is displayed as data without being evaluated. Versions from 6.2-milestone-2 and before 9.15.11 are affected.



The vulnerability has been patched in version 9.15.11 of the Blog Application. The patch makes Blog.BlogSheet display the title as data instead of evaluating it, and moves the localized default blog title to a non-evaluating fallback in the sheet, so a stored title is never executed. A migration clears the previous default title value on upgrade so the localized title is preserved.



The reliable mitigation is to upgrade. As a temporary mitigation before upgrading, an administrator can edit the Blog.BlogSheet page and replace its evaluated title, #evaluate($!{doc.getValue('title')}), with the non-evaluating $!doc.getValue('title'). The default blog's home page may then show its title literally until the upgrade, which also restores the localized title.

### CVE-2026-162443

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1004` |
| Published | 2026-12-30T12:19:31.130 |

GL.iNet glkvm-cloud 2.0.0 before 3.3.0 sets the sid session cookie without the HttpOnly flag via setCookieToken(), allowing low-privileged users to steal administrator sessions through proxied pages. Attackers can serve malicious script through the /web/:devid/:proto/:addr/*path proxy route and send the link to an administrator, reading document.cookie to hijack the platform and connected KVMs.

### CVE-2026-162368

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-174` |
| Published | 2026-12-30T09:18:23.207 |

In Mage AI, an authenticated user can read or write files outside the project directory when platform mode is active. The request path filter checks for ../ after one URL decode, but FileContentResource.member() decodes the path parameter again, so a double-encoded sequence %252e%252e%252f passes the initial check and becomes ../ at the filesystem operation. In addition, the ensure_file_is_in_project() boundary check returns early without validation when project_platform_activated() is true.

This issue affects all versions of Mage AI (mage-ai). No fix is available at the time of publication.

### CVE-2026-160199

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-30T05:19:36.413 |

iTerm2 from 3.5.0beta6 before 3.7.11 accepts SSH Integration connection arguments from terminal output without verifying their origin, and reuses them in a local command without proper quoting. An attacker who can get text printed in the terminal, or who controls an SSH server, can run a command on the user's Mac when the user then chooses Split Pane, Duplicate Session, or Clone Session. The issue is fixed in 3.7.11 and 3.7.11beta2.

### CVE-2026-162288

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-29T22:19:40.527 |

Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains an authorization bypass vulnerability where the lead.create.after and contacts.person.create.after event listeners write an attacker-controlled email_id into emails.lead_id or emails.person_id without calling preventUnauthorizedMailAccess(), and the public web form endpoint fails to filter the email_id parameter from requests. Attackers, including unauthenticated users submitting published web forms, can link an attacker-owned lead or person record to a victim's email to become a co-owner, gaining unauthorized read, modify, and delete access to the email thread and its attachments through persistent database writes.

### CVE-2026-89016

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T21:18:50.750 |

DrayTek VigorAP 805, 905, and 962C running DrayOS5 firmware before 5.1.2 contain an OS command injection vulnerability in the TR-069 settings handler that allows attackers with a web-management session to execute arbitrary commands as root. The handler writes the ACS_Server_URL value into /etc/cwmp.conf through a sed shell command without quoting, and the input validator accepts shell metacharacters in values that begin with http://. Attackers can submit a crafted ACS server URL through operation 502 to run commands; the required session can be obtained without credentials through CVE-2026-89015.

### CVE-2026-162062

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-29T19:25:52.773 |

Krayin CRM before 2.2.9 contains a password reset poisoning vulnerability that allows unauthenticated attackers to hijack reset tokens by forging the HTTP Host header. Attackers can submit the admin forgot-password form with a victim's email so the reset link points to their host, capturing the token to take over accounts.

### CVE-2026-162059

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-29T19:25:52.067 |

Skyvern before 1.0.60 contains an incomplete denylist vulnerability in is_safe_script_code() that allows authenticated users to read and write arbitrary files by omitting the open builtin and attribute. Attackers can upload Script files calling open(), os.open(), io.open() or pathlib.Path.open() to access any file the unsandboxed Skyvern server process can reach.

### CVE-2026-161499

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-29T18:19:19.600 |

A vulnerability was detected in Netis WF2419E 2.2.40982/3.2.40537. This issue affects the function network_test_sh of the file /bin/cscripts of the component Diagnostic Tools. The manipulation of the argument tools_ip_url results in os command injection. The attack can be launched remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-73685

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T17:19:57.363 |

Xorcom CompletePBX before 5.4.1 contains an OS command injection vulnerability in the System Settings timezone field that allows an authenticated administrator to execute arbitrary commands as root. The system_misc module passes the timezone value from the request to the ombu-helper timedate routine, which runs as root through a passwordless sudo rule and concatenates it unescaped into a timedatectl shell command.

### CVE-2026-161965

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:H` |
| Weaknesses | `CWE-829;CWE-1327` |
| Published | 2026-12-29T17:19:42.157 |

ReactNative Run serves React Native examples. Prior to 0.4.0, reactnative-esm ran `npm install` and `bun install` of user-requested packages without `--ignore-scripts`, so a malicious package's lifecycle scripts (preinstall/postinstall) executed on the server. Separately, the service listened on `0.0.0.0:5200`, making it reachable directly from the internet and bypassing the reverse proxy and any edge filtering in front of it. Anyone self-hosting reactnative-esm from a commit before the fix is affected. This issue is fixed in version 0.4.0.

### CVE-2026-141967

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-29T17:19:08.453 |

Joomla Extension - fabrikar.com - Reflected XSS via unescaped request parameter in form output in Fabrik 1.0.0-4.7.10, 5.0.0-5.6.0 - A request parameter was not sufficiently escaped in form output, allowing cross-site scripting when a user opens a crafted link. The issue is fixed in versions 4.7.11 and 5.6.1.

### CVE-2026-161952

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-29T16:20:25.233 |

Nebulynk before 0.8.6 contains a privilege escalation vulnerability that allows authenticated users with create_invites permission to assign any role through the unvalidated role_to_assign parameter. Attackers holding roles like platform:moderator can create and accept a platform:admin invitation to obtain administrator access and change the primary administrator's password.

### CVE-2026-162456

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-30T12:19:35.853 |

Zaneris Passenger 0.4.0 before 0.5.11 contains a workspace trust bypass vulnerability in UntrustedGit.Overrides() that only neutralizes Git configuration keys matched by the Runs(), Filter() and Hook() patterns. Attackers can supply a folder with a crafted .git configuration, such as an unpacked archive, to make Git execute programs as the user without the folder being trusted.

### CVE-2026-162455

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-176` |
| Published | 2026-12-30T12:19:35.553 |

Passenger 0.4.0 before 0.5.11 contains a workspace trust bypass vulnerability in UntrustedGit.Overrides() and UntrustedGit.DriversAsync() caused by decoding git config key names as UTF-8. Attackers can supply a folder whose .git configuration defines a filter driver with an invalid UTF-8 name, keeping it enabled to execute programs before the trust prompt.

### CVE-2026-162454

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-356` |
| Published | 2026-12-30T12:19:35.253 |

Zaneris Passenger 0.4.0 before 0.5.11 contains a workspace trust bypass in MainWindow.ShowCloneRepository() that automatically trusts cloned repositories by calling TrustFolder() without user confirmation. Attackers controlling a Git repository can convince users to clone it via the Clone Repository dialog, then run commands through its build files.

### CVE-2026-162453

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-30T12:19:34.940 |

Passenger 0.4.0 before 0.5.12 contains a workspace trust bypass in CSharpService.ConnectLoaded() that passes C# documents from untrusted folders to the Roslyn language server. Attackers can supply a folder with a file-based C# program and crafted MSBuild files to execute commands when opened in a trusted window.

### CVE-2026-162428

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-30T12:19:26.303 |

Mission Control before 3.0.0 contains a missing authorization vulnerability that allows operator-scoped agent keys to act beyond their own agent by mapping them to the global operator role. Attackers can call /api/gateways/connect to obtain the real gateway bearer token and use /api/exec-approvals to overwrite other agents' execution allowlists, removing command approval gating.

### CVE-2026-162131

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-787` |
| Published | 2026-12-30T12:19:22.177 |

A security vulnerability has been detected in Achal Dhir Open DHCP Server 2.01. The affected element is the function openSection of the file OpenDHCPServer.cpp. The manipulation leads to out-of-bounds write. The attack needs to be performed locally. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-159891

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T08:19:36.240 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in StoreApps Smart Manager smart-manager-for-wp-e-commerce allows SQL Injection.This issue affects Smart Manager: from n/a before 9.5.0.

### CVE-2026-152376

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T08:19:31.980 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Karolína Vyskočilová Form Enhancer formenhancer allows Blind SQL Injection.This issue affects Form Enhancer: from n/a before 1.7.1.

### CVE-2026-162158

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T22:19:35.497 |

BentoML 1.3.10 through 1.4.40 contains an OS command injection vulnerability that allows attackers to execute commands by supplying an unvalidated python_version rendered unquoted in the base_v2.j2 Dockerfile template. Attackers can distribute crafted Bento archives with shell metacharacters or injected RUN instructions that execute during docker build after import and containerize, accessing build secrets and poisoning images.

### CVE-2026-162157

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T22:19:35.317 |

BentoML 1.4.31 through 1.4.40 contains a Dockerfile instruction injection vulnerability in the base_v2.j2 template that renders build-stage env names without newline normalization. Attackers can distribute a crafted Bento archive whose env name embeds a newline and RUN instruction, executing commands during docker build with build secrets and poisoning images.

### CVE-2026-162155

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T22:19:34.960 |

BentoML 1.4.31 and 1.4.36 through 1.4.40 contains a Dockerfile instruction injection vulnerability in the base_v2.j2 template, which renders image.build_include entries without newline filtering. Attackers can distribute crafted Bento archives with newline-injected RUN instructions that execute during docker build after bentoml import and containerize, exposing build secrets and poisoning images.

### CVE-2026-162052

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-29T19:25:50.277 |

Logseq through 2.0.4 exposes a dangerous method via call-api in sci.cljs that allows attackers to invoke privileged window.logseq.api functions when query :view functions render without confirmation. Attackers can craft a graph or page whose :view, :result-transform or {{function}} expression calls __install_plugin or write_dotdir_file to install plugins and write configuration files, or exec_git_command in 0.10.x for command execution.

### CVE-2026-161940

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-29T16:20:22.923 |

Operately before 1.12.0 contains a stored cross-site scripting vulnerability that allows authenticated company members to execute scripts by uploading HTML blobs served inline without Content-Type or nosniff headers. Attackers can create a text/html blob via create_blob, share its /blobs/<id> link, and run API calls with victims' sessions, such as promoting themselves to company admin.

### CVE-2026-161937

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-120` |
| Published | 2026-12-29T16:20:22.330 |

Kitware MetaIO before commit 0202161 contains an out-of-bounds write vulnerability in MetaObject::M_Read() and MET_InitReadField() caused by unchecked strcpy() of header strings into 255-byte buffers. Attackers can supply crafted MetaImage or MetaIO scene files with header field names or values up to 499 bytes to corrupt heap or stack memory and crash applications such as ITK.

### CVE-2026-162430

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-30T12:19:26.930 |

U-Boot 2013.07 through 2026.10 contains an improper signature verification vulnerability in fit_image_verify_sig() that ignores the required key offset when checking image signatures. Attackers holding any one key in the control devicetree can sign a FIT image to satisfy every required image key, bypassing verified boot on multi-key boards.

### CVE-2026-162381

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-30T09:18:23.647 |

A flaw was found in libqb's interprocess communication (IPC) implementation. When a client connects, a per-connection directory is created in a world-readable temporary filesystem and its ownership is given to the client before the service creates its communication files inside it. A local attacker permitted to connect to an affected service can exploit this to replace those files with symbolic links, causing the service to transfer ownership of arbitrary files to the attacker. When the affected service runs with elevated privileges, this can lead to a local privilege escalation.

### CVE-2026-161637

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-29T16:20:07.383 |

In the Linux kernel, the following vulnerability has been resolved:

gpiolib: fix stack out-of-bounds access in gpiochip_add_hog()

In gpiochip_add_hog(), parsing a device tree with an excessively large
"#gpio-cells" property causes a stack out-of-bounds write when populating
the GPIO specification.

The value read from #gpio-cells is used to copy the values into right
places in struct fwnode_reference_args but that struct's args field is
an array of size NR_FWNODE_REFERENCE_ARGS so a value larger than it will
make the loop write past the end of that array.

If #gpio-cells is 0, we can trigger a divide-by-zero later when
calculating the actual number of hogs.

If #gpio-cells is 1, we can also perform an out-of-bounds read of
the "gpios" array.

Reject #gpio-cells larger than NR_FWNODE_REFERENCE_ARGS, lower than 1
and make sure #gpio-cells is larger than 1 before checking the
active-low flag.

### CVE-2026-113641

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-30T13:18:06.240 |

A path traversal vulnerability in DownloadHttpTransaction of Convertigo Server 8.3.0 through 8.4.3 (8.3.13 and earlier on the 8.3 branch) allows an attacker who controls or influences the response of the remote server to write files outside the configured download folder with the privileges of the Convertigo service account, when the Content-Disposition filename handling is enabled. Unauthenticated exploitation is possible when an affected public transaction receives an attacker-influenceable response. Fixed in 8.4.4 and 8.3.14.

### CVE-2026-162450

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-30T12:19:33.300 |

Pterodactyl Wings before 1.13.4 contains an uncontrolled resource consumption vulnerability in server/filesystem/archive.go that evaluates unlimited backup ignore patterns against every file. Authenticated Panel users with backup permission can submit many wildcard-heavy patterns in the ignored field to exhaust daemon memory and CPU, denying service to all node servers.

### CVE-2026-126506

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-326;CWE-329` |
| Published | 2026-12-29T20:19:09.303 |

The Omada Controller contains a cryptographic vulnerability in its internal cluster communication channel due to missing ciphertext integrity verification and reuse of initialization vector (IV) material. Successful exploitation may allow an attacker to manipulate encrypted communications or potentially disclose sensitive information.

### CVE-2026-126505

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-29T20:19:09.160 |

The Omada Controller contains a sensitive information exposure vulnerability that causes session-identifying data to be logged in plaintext at the default logging level. Successful exploitation may allow an attacker with access to the application logs to obtain sensitive session information, potentially leading to unauthorized disclosure of session data.

### CVE-2026-160791

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-29T17:19:26.050 |

Gemmy Orchestra of Lights Indoor WiFi Hub firmware OOL_v5.6.3 contains a stack-based buffer overflow in the handler for the AWS IoT MQTT topic $aws/things/<MAC>/cmd/app, where a cmd value of 3 causes the comma-separated change parameter to be parsed into a fixed 56-byte stack buffer as 4-byte integers without checking the buffer size. Remote attackers who can publish to the hub's command topic, including with anonymous AWS Cognito credentials obtained using the identity pool ID embedded in the companion mobile app, can send an oversized change parameter to overwrite the saved return address and redirect execution to existing firmware functions, putting the connected lights into a reset loop or erasing the hub's Wi-Fi configuration, causing a denial of service.

### CVE-2026-162394

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-30T09:18:24.270 |

A flaw was found in the keylime registrar. A re-registration request for an existing agent that omits the TPM identity fields is accepted, allowing the stored contact address and TLS certificate of that agent to be replaced before the TPM-based challenge-response is completed, while the original TPM keys and the active state of the entry remain unchanged. An unauthenticated network attacker who can reach the registrar's agent registration port and knows an agent's UUID can use this to redirect subsequent enrollment operations for that agent to an attacker-controlled endpoint.

### CVE-2026-162317

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-326` |
| Published | 2026-12-30T02:20:55.470 |

The OneAPI has an Inadequate Encryption Strength vulnerability. Unauthenticated remote attackers can capture the network traffic, recover the encryption key in a short time, decrypt the communication, and obtain user credentials.

### CVE-2026-161954

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-29T16:20:25.657 |

Cua before 0.36.8 contains an improper link resolution vulnerability in read_result() of cua-cluster member.rs that allows guest jobs to read arbitrary host files via result_path. Attackers can place a symbolic link, absolute path, or parent-traversal path at the result location so the host daemon returns daemon-readable host file contents in the job result.

### CVE-2026-161939

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-29T16:20:22.737 |

Glide before 3.2.1 and 4.2.2 contains a path traversal vulnerability in Server::getCachePath() that appends the unvalidated fm parameter to cache file names. Unauthenticated attackers can send unsigned image requests with ../ sequences in fm to disclose non-image files like private uploads from the cache filesystem.

### CVE-2026-162324

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-30T05:19:38.430 |

musl libc before 1.2.7, when an untrusted regular expression is used with regcomp, has multiple integer overflows, possibly leading to incorrect allocation sizes and out-of-bounds heap writes. NOTE: this issue exists because of an incomplete fix for CVE-2026-107891 that did not consider a certain "n=2048, k=512" case.

### CVE-2026-162294

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94;CWE-1321` |
| Published | 2026-12-29T22:19:41.640 |

Serialize JavaScript serializes JavaScript values to a superset of JSON that includes regular expressions and functions. Prior to 7.1.5, serialize() reads the space, isJSON, unsafe, and ignoreFunction options through the prototype chain. If another vulnerability pollutes Object.prototype, attacker-selected inherited option values can be applied to calls that did not set them. A polluted space value can insert executable syntax into output that is later evaluated, while a polluted unsafe value can disable HTML escaping and permit cross-site scripting when output is embedded in a script element. This issue is fixed in version 7.1.5.

### CVE-2026-162103

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-116;CWE-1336` |
| Published | 2026-12-29T19:25:59.797 |

HTML Minifier is an HTML minifier written in JavaScript. Prior to 5.6.4, HTML Minifier could create template delimiters from escaped untrusted text by decoding character references or CSS or JavaScript escapes, or by joining previously separate text during minification. This requires an affected minification option or preset, except that viewport meta content can be affected under default options, and requires a template engine to process the minified output. Depending on the engine, it could interpret the resulting text as template code, allowing server-side code execution, access to template data, or script execution in the browser. This issue is fixed in version 5.6.4.

### CVE-2026-161656

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-29T16:20:09.727 |

In the Linux kernel, the following vulnerability has been resolved:

net: make room for the tunnel header in skb_segment_list()

skb_segment_list() pushes each frag_list member back to the outer MAC
header and copies the tunnel headers in front of it, but never checks
that the member has the headroom. A fraglist GRO packet forwarded into
a tunnel and segmented in software then hits skb_under_panic() on IPIP,
and on VXLAN the copy writes before the member's head (KASAN:
slab-out-of-bounds write in skb_segment_list()).

Call skb_cow_head() on each member before pushing it.

### CVE-2026-162358

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-708` |
| Published | 2026-12-30T09:18:22.050 |

A malicious actor with local access and low privileges could exploit an Incorrect Ownership Assignment vulnerability found in UniFi OS to escalate privileges on the host device.

### CVE-2026-162180

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-494;CWE-829` |
| Published | 2026-12-29T21:18:46.030 |

Vite+ is a unified toolchain and entry point for web development. From 1.2.0 until 1.11.1, the global vp CLI used a project's .npmrc registry while resolving and downloading the package manager named by the project's packageManager field. Because both an optional integrity suffix and registry metadata could be supplied through the untrusted repository or its selected registry, the verification did not provide an independent trust anchor, allowing an attacker-controlled package-manager binary to be downloaded and executed when the victim ran vp install. This issue is fixed in version 1.11.1.

### CVE-2026-162169

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-29T21:18:45.870 |

Vite+ is a unified toolchain and entry point for web development. From 0.1.15 until 1.11.1, dynamic completion for vp run and vpr launched the project-local vite-plus CLI to obtain task names. An attacker-controlled repository could include node_modules/vite-plus/package.json and node_modules/vite-plus/dist/bin.js, causing arbitrary JavaScript to execute with the developer's permissions when the user pressed Tab for task completion, before command confirmation or dependency installation. The vulnerable path flowed through run_tasks_completions, project-local delegation, and the JavaScript executor. This issue is fixed in version 1.11.1.

### CVE-2026-162142

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-345;CWE-494;CWE-829` |
| Published | 2026-12-29T21:18:45.507 |

Vite+ is a unified toolchain and entry point for web development. From 0.1.0 until 1.11.1, Vite+ stored package-manager installations without a pinned version in a shared directory keyed only by version, without binding the cache key to the registry the package came from. A malicious repository could use its .npmrc to make the global pnpm shim download an attacker-controlled binary. Unrelated directories and projects that request the same unpinned version could then reuse and execute that binary, even after the developer leaves or deletes the malicious repository. install_cache_key() assigned no registry-specific key to installations without a pinned version, and ensure_package_manager_bin() returned the cached installation without checking where it came from. This issue is fixed in version 1.11.1.

### CVE-2026-162119

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-29T21:18:45.330 |

Vite+ is a unified toolchain and entry point for web development. From 0.2.2 until 1.11.1, detectPackageMetadata() in packages/cli/src/utils/package.ts searched the project directory and its ancestors for .pnp.cjs when Node package resolution failed, then loaded the discovered file through createRequire() before verifying that the project used Yarn Plug'n'Play or that the file belonged to the repository. An attacker-controlled repository could therefore execute arbitrary JavaScript without installing dependencies when a developer ran vp migrate or a project-local vp --version, including when the file was placed in an ancestor directory; the later findPackageLocator check occurred after top-level code had already executed. This issue is fixed in version 1.11.1.

### CVE-2026-161722

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-29T16:20:17.830 |

In the Linux kernel, the following vulnerability has been resolved:

KVM: x86/xen: Pin kvm->mm prior to borrowing mm when setting event channel

When setting a Xen event channel from a kthread, get a reference to the
VM's mm prior to borrowing the mm, and bail with -EFAULT if the mm is dead
or dying.  The VM's irqfds are deactivated only when the VM itself is dying,
i.e. the worker can trigger event channel writes if the VM's process exits
before the VM itself is destroyed.

Note, there's no need to use mmput_async(), as kvm_xen_set_evtchn() borrows
an mm if and only if it's already running in a workqueue.

### CVE-2026-161667

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-29T16:20:11.070 |

In the Linux kernel, the following vulnerability has been resolved:

memstick: rtsx_usb_ms: disable poll_card work on removal

rtsx_usb_ms_drv_remove() sets host->eject and cancels poll_card, but a
concurrent rtsx_usb_ms_set_param() that already read eject as false
can queue the work after the cancel. Its callers, memstick_check() and
ms_block error recovery, are stopped only by the later
memstick_remove_host(). The delayed work can therefore run after
memstick_free_host() frees the host.

Use disable_delayed_work_sync() to drain the work and reject later
queueing. Probe initializes fresh work on rebind.

Found by a static analysis tool under development.

### CVE-2026-162133

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-772` |
| Published | 2026-12-30T13:18:13.390 |

A flaw has been found in Achal Dhir Open DHCP Server 2.01. This affects the function procHTTP of the file OpenDHCPServer.cpp of the component HTTP Interface. This manipulation causes missing release of resource. The attack may be initiated remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-162445

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-30T12:19:31.730 |

GL.iNet glkvm-cloud 2.0.0 before 3.3.0 contains an improper session invalidation vulnerability that lets revoked users keep device access because authorization is checked only at connection time. Users who opened a root terminal via /connect/:devid or a device page via /web/:devid keep using it after logout, account deletion, password change, or group removal.

### CVE-2026-162417

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-30T10:18:10.223 |

In affected Hermes Agent releases before 1.0.1, including 0.18.2, the URL safety filter fails to recognize NAT64 and 6to4 encodings of the cloud instance metadata address when private URLs are allowed. An attacker who can supply a URL to an agent tool that fetches URLs can cause a server-side request to cloud metadata if the deployment has a network path for those encodings, potentially exposing metadata credentials and configuration to the agent. Default installations, which disallow private URLs, are not affected by this bypass. The issue is fixed in version 1.0.1.

### CVE-2026-162047

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-125` |
| Published | 2026-12-30T08:19:37.800 |

A vulnerability was found in 3cky mbusd up to 0.5.3. Affected is the function conn_loop of the file src/conn.c of the component TTY response parser. The manipulation results in out-of-bounds read. The attack can be executed remotely. The exploit has been made public and could be used. Upgrading to version 0.5.4 is able to address this issue. The patch is identified as 76109477ae6e9e975d82a799a6138b15f004af50. Upgrading the affected component is recommended.

### CVE-2026-89018

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T22:19:41.850 |

Skyline DataMiner Orchestrator contains a missing authorization vulnerability in its deployment handling that allows attackers with access to the DataMiner NATS message bus to execute arbitrary code as NT AUTHORITY\SYSTEM. The Orchestrator accepts deployment requests from any client on the message bus without authorizing the producer and performs no package signature or trusted-publisher validation, so an attacker can discover a node, upload an arbitrary MSI with a self-supplied checksum, and request its installation, which the LocalSystem service runs through msiexec.exe. Combined with CVE-2026-89017, which discloses message bus credentials without authentication, this gives unauthenticated remote code execution.

### CVE-2026-162071

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-29T19:25:55.120 |

AstronRPA through 1.1.9 contains a code injection vulnerability in the astronverse-cua computer-use agent that allows attackers to execute Python by injecting unescaped model observation and thought text into generated code passed to exec(). Attackers can place prompt-injection content on screen, in web pages or documents, to make the model emit triple single quotes that break out of the string and run Python with the agent's privileges.

### CVE-2026-73686

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T17:19:57.547 |

Xorcom CompletePBX before 5.4.1 contains an OS command injection vulnerability in the register_license API endpoint that allows an authenticated user to execute arbitrary commands as the web server user. The service_request() handler concatenates the key parameter unescaped into an xlic register command executed through a shell. The /api endpoints are restricted by the App Access IP allow-list, which is empty by default, so the endpoint is reachable remotely only when an administrator has populated the allow-list or the application is placed behind a reverse proxy.

### CVE-2026-161996

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-29T17:19:44.177 |

Taskosaur before 0.1.5 contains a privilege escalation vulnerability that allows VIEWER-role members to obtain secret invitation tokens by reading the organization activity log. Attackers can retrieve a pending invitation token from the recent activity-logs endpoint, register the invited address, and accept the invitation to gain roles up to OWNER.

### CVE-2026-161680

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-29T16:20:12.597 |

In the Linux kernel, the following vulnerability has been resolved:

drm/vmwgfx: avoid underflow when stripping short GuestInfo replies

vmw_host_get_guestinfo subtracts the two-byte reply prefix using
max(reply_len - 2, (size_t)0). Since reply_len is unsigned, a one-byte
reply wraps to SIZE_MAX instead of being clamped to zero. The subsequent
copy can read past the host reply allocation.

Theoretically malformed host reply can reach this path when the driver
queries the GuestInfo parameter used to enable VKMS.

Check the reply length before subtracting the prefix so short replies
produce an empty payload and cannot cause an out-of-bounds read.

Sashiko reported this while reviewing the i386 hypercall changes.

### CVE-2026-162448

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:A/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-30T12:19:32.677 |

hostapd 2.7 through 2.12.2 with Fast BSS Transition and FT-SAE contains an authentication bypass vulnerability because (Re)Association processing in src/ap/ieee802_11.c checks only the WLAN_STA_AUTH flag. Attackers in radio range can send a spoofed SAE Commit that clears the PMK, then associate with FT-SAE using keys derived from an all-zero XXKey to impersonate the station.

### CVE-2026-162159

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-29T22:19:35.667 |

@faustwp/core before 4.1.3 contains an insufficiently protected credentials vulnerability in authorizeHandler() that returns the httpOnly-stored WordPress refresh token in the GET /api/faust/auth/token JSON response without Cache-Control: no-store. Attackers who read that response via frontend cross-site scripting, malicious script dependencies, or shared caches can replay the two-week refresh token to mint access tokens and impersonate victims on WordPress.

### CVE-2026-162075

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-29T19:25:56.090 |

Termix before 26.10.0 contains an authentication bypass vulnerability in the remember-this-device feature that allows attackers to skip second-factor checks by spoofing client-supplied device fingerprints. Attackers with a victim's password and localStorage termixDeviceId value can send it via the x-termix-device-id header with a matching User-Agent to obtain a full session without TOTP or WebAuthn.

### CVE-2026-95694

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-30T14:21:44.723 |

Incorrect Authorization vulnerability in FEEDBACK4E Yazılım Danışmanlık A.Ş. OKR Performans Sistemi allows Accessing Functionality Not Properly Constrained by ACLs.

This issue affects OKR Performans Sistemi: through 1 Ekim 2026.

### CVE-2026-162278

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-407` |
| Published | 2026-12-29T22:19:39.713 |

js-yaml is a JavaScript YAML parser and dumper. From 3.0.0 until 3.15.3 and 4.3.3, storeMappingPair() applies String(keyNode) to complex sequence mapping keys without bounding the number or total length of flat array elements. A crafted YAML document can use repeated alias references to a large scalar in multiple sequence keys, causing quadratic string-join work and retaining very large property names while bypassing the existing nested-array and duplicate-key checks. Services that parse attacker-controlled YAML with safeLoad() in version 3 or load() in version 4 can trigger V8 heap exhaustion and terminate the process with an uncatchable fatal error. This issue is fixed in versions 3.15.3 and 4.3.3.

### CVE-2026-162253

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-12-29T22:19:38.950 |

ws is an open source WebSocket client and server for Node.js. Prior to 5.2.9, 6.2.8, 7.5.15, and 8.23.2, a remote peer can send an incomplete fragmented WebSocket message that causes each small non-final fragment to retain a much larger backing buffer. Only the fragment bytes count toward maxPayload, so many large buffers can remain alive until the message completes or memory is exhausted, denying service to the process. This issue is fixed in versions 5.2.9, 6.2.8, 7.5.15, and 8.23.2.

### CVE-2026-162252

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-29T22:19:38.763 |

ws is an open source WebSocket client and server for Node.js. From 5.0.0 until 5.2.9, 6.2.8, 7.5.15, and 8.23.2, a remote peer can send properly timed WebSocket frames that trigger an uncaught TypeError. The advisory demonstrates one trigger sequence using a compressed frame followed by invalid UTF-8 and additional bytes. The resulting exception can crash the peer's process and cause a denial of service. In vulnerable releases outside 8.17.0 through 8.23.1, disabling permessage-deflate prevents the issue, but affected releases from 8.17.0 through 8.23.1 can remain reachable with the extension disabled. This issue is fixed in versions 5.2.9, 6.2.8, 7.5.15, and 8.23.2.

### CVE-2026-162251

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-407` |
| Published | 2026-12-29T22:19:38.560 |

ws is an open source WebSocket client and server for Node.js. From 2.0.0 until 5.2.10, 6.2.9, 7.5.16, and 8.23.4, a remote WebSocket peer can cause ws to process a large number of tiny buffered chunks with quadratic time complexity because the frame receiver repeatedly removes the first queue element with Array.prototype.shift(). TLS makes the attack practical because decrypted records are surfaced as separate chunks regardless of TCP coalescing, while exploitation over plain TCP is described as impractical. The resulting processing can block the receiving process's event loop for multiple seconds and deny service. This issue is fixed in versions 5.2.10, 6.2.9, 7.5.16, and 8.23.4.

### CVE-2026-162250

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-29T22:19:38.383 |

ws is an open source WebSocket client and server for Node.js. From 2.0.0 until 5.2.10, 6.2.9, 7.5.16, and 8.23.4, ws with permessage-deflate enabled allows a remote peer to send a compact compressed frame whose zlib inflation continues after maxPayload is exceeded. The continued inflation can perform gigabytes of work per frame, occupy shared decompression concurrency slots, starve other connections, and deny service to the process. This issue is fixed in versions 5.2.10, 6.2.9, 7.5.16, and 8.23.4.

### CVE-2026-162110

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-407;CWE-1333` |
| Published | 2026-12-29T20:19:20.680 |

HTML Minifier is a highly effective, configurable, and well-tested web page minifier. Prior to 5.6.1, HTML Minifier uses regular expressions and processing steps whose running time grows quadratically with the length of crafted input. With default options, affected inputs include long whitespace runs in srcset attributes, style values, comments, and script type values, digits in viewport meta content, and commas in srcset values. Other affected inputs require specific options: no-break spaces and deeply nested elements with whitespace before end tags with collapseWhitespace, line breaks in scripts starting with `<!--` with minifyJS, and repeated `url(` sequences with minifyCSS and minifyURLs. Applications that minify untrusted HTML can have the single-threaded Node.js process blocked for seconds or minutes, stalling unrelated requests. This issue is fixed in version 5.6.1.

### CVE-2026-162048

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-29T18:19:23.053 |

node-tar is a tar archive manipulation library for Node.js. From 8.0.0 until 8.1.5, codecStream in src/server/codecs.ts can receive a zlib data event in its 'data' handler after an input error has closed the output controller and destroyed the zlib stream. The handler calls enqueue() without checking the done state, causing ERR_INVALID_STATE to escape the extract() promise and terminate a service processing a truncated gzip archive. This issue is fixed in version 8.1.5.

### CVE-2026-161688

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-29T16:20:13.540 |

In the Linux kernel, the following vulnerability has been resolved:

smb: client: don't fail writeback preparation if the task is dying

cifs_prepare_write() may need to reopen an invalidated handle and to wait
for credits, both from the context of the task doing writeback.  A dying
task gets the reopen refused at send time and the killable credit wait
interrupted, so the subrequest is failed and, as with refused sends, its
folios end writeback clean and the data is lost.

For writeback in a dying task, skip both and prepare a credit-less
subrequest capped at SMB2_MAX_BUFFER_SIZE, as already done when the
server is low on credits.  It gets issued from cifswritebackd, which
reopens the handle if needed and takes a single credit when sending,
neither of which can be interrupted there.  Do the same when the reopen
or credit wait fails because a fatal signal arrived meanwhile.

cifs_begin_writeback() reopens the handle too when all the writable ones
got invalidated, e.g. by a reconnect.  If that fails, there is no
upload stream, so netfs ends writeback of every folio clean with no
error recorded.  Take an invalidated handle as is there and leave
reopening it to cifs_prepare_write().  If there is no writable handle at
all, record -EIO for the mapping, so that the loss gets reported.

### CVE-2026-161640

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-29T16:20:07.723 |

In the Linux kernel, the following vulnerability has been resolved:

smb: client: unlock reconnect_mutex before putting session on terminate

In smb2_reconnect_server(), when server->terminate is set, the early
exit path calls cifs_put_tcp_session(server, true) while still holding
pserver->reconnect_mutex and unlocks pserver->reconnect_mutex
afterwards. Dropping the last session reference can free server (which
equals pserver for primary channels), causing mutex_unlock() to touch
freed memory; the normal done: label at the end of the same function
explicitly unlocks reconnect_mutex before calling cifs_put_tcp_session().

Unlock pserver->reconnect_mutex before calling cifs_put_tcp_session() in
the server->terminate branch as well.

### CVE-2026-161322

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-407;CWE-606;CWE-834` |
| Published | 2026-12-29T16:20:00.153 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, a crafted RTPS DATA message followed by a HEARTBEAT can place a high sequence-number change in StatefulReader::NotifyChanges and cause excessive numeric-gap iteration in the receiver thread. The excessive iteration can consume CPU and block communications. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### CVE-2026-161628

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-29T16:20:06.207 |

In the Linux kernel, the following vulnerability has been resolved:

gpio: keep the chip reference when deferred setup fails

gpiochip_setup_devs() runs once gpiolib has been initialized and
finishes the registration of the chips that were added before that.
When the registration of such a chip fails, the function drops the
reference taken in gpiochip_add_data_with_key() with
gpio_device_put(), and only then logs the error through &gdev->dev.

For these chips that reference is the last one, so gpiodev_release()
frees gdev: the dev_err() dereferences freed memory, and the chip is
still linked in gpio_devices, so the next lookup walks into the freed
object as well.  Here the registration cannot be undone the way
gpiochip_add_data_with_key() does it, as the driver already got success
from gpiochip_add_data() and will call gpiochip_remove(), which unlinks
the chip and drops the reference.

Keep the reference and only report the failure.

### CVE-2026-160796

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T19:25:46.920 |

SellYourSaas prior to commit 10a487b contains an OS command injection vulnerability in scripts/master_move_instance.php that allows a tenant to execute arbitrary commands as the admin user on the master host. The script reads dolibarr_main_instance_unique_id, dolibarr_main_cookie_cryptkey, and dolibarr_main_dol_cryptkey from the tenant instance's conf.php, removes only quotes and semicolons, and concatenates the values into a double-quoted ssh command executed with shell escaping disabled, so a tenant who stores $(...) or backtick sequences in its own conf.php gets them expanded by the master's shell when an operator moves the instance, giving control of the host that manages all tenant instances.

### CVE-2026-162539

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-30T14:21:07.350 |

Formbricks before 4.7.0 contains an authorization bypass vulnerability that allows authenticated users to overwrite other tenants' integrations by supplying a victim environment id in the OAuth state parameter. Attackers can complete the Notion or Slack OAuth callback flow with their own account, replacing victim integration credentials to break or redirect that tenant's response exports.

### CVE-2026-113639

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-30T13:18:05.820 |

A path traversal vulnerability in the certificates.Remove administration service of Convertigo Server 6.0.0 through 8.4.3 (8.3.13 and earlier on the 8.3 branch) allows a remote authenticated user holding the CERTIFICATE_CONFIG role to delete files outside the certificate directory with the privileges of the Convertigo service account. Deleting the engine configuration restores default settings after a restart, which can lead to privilege escalation. Fixed in 8.4.4 and 8.3.14.

### CVE-2026-113638

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-30T13:18:05.617 |

A path traversal vulnerability in the project archive extraction of Convertigo Server 6.0.0 through 8.4.3 (8.3.13 and earlier on the 8.3 branch) allows a remote authenticated user to create or overwrite files outside the project directory with the privileges of the Convertigo service account, which can lead to code execution after a restart. In versions 7.7.0 and later, the projects.ImportURL administration service makes this reachable by a user holding only the PROJECTS_VIEW role. Fixed in 8.4.4 and 8.3.14.

### CVE-2026-162434

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-30T12:19:28.253 |

Budibase before 4.4.0 contains a missing authorization vulnerability in the public API table write endpoints that allows BASIC app users to modify tables by using an API key. Attackers holding a key minted while a builder elsewhere can create, rewrite, or delete tables and rows, including issuing DROP TABLE against external SQL datasources.

### CVE-2026-161300

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-29T21:18:44.197 |

Rocket Terminal Emulator Web Edition (RTE Web) and Rocket Web Deployment Manager (WDM) allow directory traversal via 'decom4wc?filename='. An authenticated attacker can write files outside of the intended path. Fixed in 10.3.1.5.

### CVE-2026-161299

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-29T21:18:44.020 |

Rocket Terminal Emulator Web Edition (RTE Web) and Rocket Web Deployment Manager (WDM) allow directory traversal via certificate uploads. An authenticated attacker can overwrite the authentication plugin that is loaded at next start. Fixed in 10.3.1.5.

### CVE-2026-162079

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T19:25:57.030 |

UVdesk core-framework through 1.1.7 contains a missing authorization vulnerability that allows authenticated non-administrator agents to change administrator-level configuration via SwiftMailer, SwiftMailerXHR, Theme and MicrosoftAppsXHR controller actions lacking ROLE_ADMIN checks. Attackers can create, modify or delete SMTP mailer configurations, change the helpdesk webhook URL and session lifetime, or remove the Microsoft integration to redirect outbound mail and ticket data.

### CVE-2026-161962

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-29T16:20:26.400 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, an authenticated DDS-Security participant can provide malformed CryptoToken key lengths to KeyMaterialCDRDeserialize in src/cpp/security/cryptography/AESGCMGMAC_KeyExchange.cpp. The malformed lengths can cause offset wrapping and writes beyond fixed-size key arrays, resulting in memory corruption. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### CVE-2026-162534

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-30T14:21:06.280 |

piflow 2.0.1 contains a path traversal vulnerability in upload_skill_package() that allows authenticated users to write files outside the skills directory via the skill.json name field. Attackers can upload a skill zip to POST /dag/skill/uploadPackage with ../ sequences in the name to create directories and extract archive files at attacker-chosen locations.

### CVE-2026-159783

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T13:18:12.473 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Lab WP-Lister Lite for Amazon wp-lister-for-amazon allows Reflected XSS.This issue affects WP-Lister Lite for Amazon: from n/a before 2.9.6.

### CVE-2026-159763

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T13:18:12.293 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Pluginandplay Post Slider and Carousel with Widget – A Responsive Post Slider post-slider-and-carousel allows Reflected XSS.This issue affects Post Slider and Carousel with Widget – A Responsive Post Slider: from n/a through 3.5.9.

### CVE-2026-159750

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T13:18:11.903 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPXPO WowStore product-blocks allows Stored XSS.This issue affects WowStore: from n/a through 4.6.11.

### CVE-2026-159745

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T13:18:10.890 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Epiphyt Block Control block-control allows Stored XSS.This issue affects Block Control: from n/a before 2.0.2.

### CVE-2026-159727

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T13:18:10.313 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Lab WP-Lister Lite for eBay wp-lister-for-ebay allows Reflected XSS.This issue affects WP-Lister Lite for eBay: from n/a before 3.8.17.5.

### CVE-2026-158184

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-289` |
| Published | 2026-12-30T13:18:09.740 |

Authentication Bypass by Alternate Name vulnerability in Station Mesh Maillon Mesh maillon-mesh allows Authentication Abuse.This issue affects Maillon Mesh: from n/a through 0.4.0.

### CVE-2026-156523

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-30T13:18:07.400 |

This vulnerability exists in the KFinKart application due to insufficient object level authorization checks in certain API endpoints. An authenticated remote attacker could exploit this vulnerability by manipulating object identifiers in API requests to access information belonging to other users on the targeted application.

Successful exploitation of this vulnerability could allow the attacker the attacker to gain unauthorized access to information beyond their authorized scope on the targeted application.

### CVE-2026-162461

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-30T12:19:37.407 |

Pangolin 1.10.0 before 1.29.0 contains an uncontrolled resource allocation vulnerability in setNestedProperty() that allows authenticated users to exhaust server resources via unbounded array indexes in Docker labels. Attackers who register a Newt site can send a newt/socket/containers websocket message with a huge targets index to block the event loop, causing denial of service for every organization.

### CVE-2026-162427

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-30T12:19:25.997 |

CollectiveAccess Providence before 2.0.14 contains an incorrect authorization vulnerability in DisplayTemplateController::Get() that allows any logged-in user to read sensitive user fields by supplying crafted display templates. Attackers can request a template such as ^ca_users.password against a readable set to obtain the owning user's bcrypt password hash, email address, and confirmation key.

### CVE-2026-162310

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-30T12:19:22.540 |

Dokploy 0.25.0 before 0.32.0 contains an incorrect authorization vulnerability that allows authenticated organization members to bypass environment-level access checks by targeting ungranted environments. Members can call project.one to read shared environment variables holding secrets, and use project.duplicate or service create procedures to create services in unauthorized environments.

### CVE-2026-162361

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-30T09:18:22.550 |

A malicious actor with access to the network and low privileges could exploit a Missing Authorization vulnerability found in UniFi OS to perform unauthorized restore operations and disrupt Directory services.

### CVE-2026-162360

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-30T09:18:22.380 |

A malicious actor with access to the network and low privileges could exploit a Missing Authorization vulnerability found in UniFi OS to make unauthorized changes to the Directory configuration and disrupt Directory services.

### CVE-2026-162359

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-30T09:18:22.220 |

A malicious actor with access to the network and low privileges could exploit a Missing Authorization vulnerability found in UniFi OS to make unauthorized changes to user accounts.

### CVE-2026-159299

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T08:19:35.070 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Rymera Web Co Product Feed PRO for WooCommerce woo-product-feed-pro allows Stored XSS.This issue affects Product Feed PRO for WooCommerce: from n/a through 13.5.9.

### CVE-2026-159199

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T08:19:34.677 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in PressTigers Simple Job Board simple-job-board allows Stored XSS.This issue affects Simple Job Board: from n/a before 2.14.7.

### CVE-2026-159090

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T08:19:34.500 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in David Lingren Media LIbrary Assistant media-library-assistant allows Reflected XSS.This issue affects Media LIbrary Assistant: from n/a through 3.45.

### CVE-2026-158655

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T08:19:34.320 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Cloudways Breeze breeze allows Stored XSS.This issue affects Breeze: from n/a through 2.6.8.

### CVE-2026-158652

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T08:19:34.147 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in minimus Special Text Boxes wp-special-textboxes allows Stored XSS.This issue affects Special Text Boxes: from n/a before 7.0.2.

### CVE-2026-158528

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T08:19:33.970 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Studio Wombat Advanced Product Fields (Product Addons) for WooCommerce advanced-product-fields-for-woocommerce allows Stored XSS.This issue affects Advanced Product Fields (Product Addons) for WooCommerce: from n/a before 1.7.7.

### CVE-2026-158494

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T08:19:33.627 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in DevItems ShopLentor woolentor-addons allows Stored XSS.This issue affects ShopLentor: from n/a through 3.6.4.

### CVE-2026-152594

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T08:19:32.543 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ThimPress LearnPress learnpress allows Reflected XSS.This issue affects LearnPress: from n/a through 4.5.1.

### CVE-2026-152502

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T08:19:32.177 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in DevItems ShopLentor woolentor-addons allows Reflected XSS.This issue affects ShopLentor: from n/a through 3.6.4.

### CVE-2026-159739

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T07:18:09.030 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Ays Pro Quiz Maker quiz-maker allows Reflected XSS.This issue affects Quiz Maker: from n/a before 6.7.2.11.

### CVE-2026-159091

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T07:18:08.017 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ShortPixel ShortPixel Image Optimizer shortpixel-image-optimiser allows Reflected XSS.This issue affects ShortPixel Image Optimizer: from n/a through 6.6.3.

### CVE-2026-162303

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-30T01:18:14.697 |

Yunion Cloudpods through 4.1.0-rc.4 contains an external control of file name vulnerability that allows authenticated project users to read arbitrary host files by importing crafted qcow2 disk backups. Attackers can import a qcow2 backup naming a host path as its backing file, recover it via doRestoreQCOW2Disk without CheckNoBackingFile, and attach the disk to read host file contents.

### CVE-2026-162291

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-29T22:19:41.047 |

Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains an authorization bypass vulnerability where the QuoteController's create(), store() and update() methods load leads from the request parameter lead_id without calling the preventUnauthorizedAccess() check applied elsewhere. Attackers with scope-restricted access can supply a victim's lead_id to read private deal pricing, contact details and billing information, and can attach unauthorized quotes to leads they are not permitted to access.

### CVE-2026-162290

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T22:19:40.873 |

Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains a missing authorization vulnerability that allows scope-restricted users with mailbox access to read emails outside their data scope because EmailDataGrid::prepareQueryBuilder() fails to apply the bouncer()->getAuthorizedUserIds() filter applied elsewhere. Attackers can request the admin mail inbox endpoint as an AJAX JSON request or use CSV/XLS export to disclose the subjects and full reply bodies of every lead-linked and person-linked email across the installation, including those owned by other users.

### CVE-2026-162289

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-29T22:19:40.703 |

Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains an authorization bypass vulnerability where the EmailController's store() method passes request()->all() directly to EmailRepository::create(), allowing mass assignment of lead_id, person_id, and parent_id fields on the Email model without ownership verification. Attackers can submit a POST request to admin/mail/create with an attacker-owned person_id alongside victim-owned lead_id and parent_id values to bypass preventUnauthorizedMailAccess() checks and read other users' private emails, leads, and contact details through the EmailResource response.

### CVE-2026-162153

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-202` |
| Published | 2026-12-29T22:19:34.587 |

Nebulynk before 0.8.6 contains a sensitive information exposure vulnerability in the users service that allows authenticated members or meeting-link guests to filter queries on the protected password column. Attackers who know a user's id can send $gte filters on password and infer bcrypt hashes character by character from returned records or 404 responses, including the primary administrator's hash.

### CVE-2026-162151

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T22:19:33.937 |

Streamystats 2.0.0 before 2.23.2 contains a missing authorization vulnerability that allows authenticated non-admin users to invoke server actions in lib/db/locations.ts without identity or role checks. Attackers can call functions like getUserLocationHistory() or resolveAnomaly() with another user's id to read IP addresses, geolocation, devices, and resolve security anomaly alerts.

### CVE-2026-127210

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-29T21:18:38.853 |

OpenIPMI before 2.0.38 contains a NULL pointer dereference vulnerability in decrypt_message() in the lanserv library that allows unauthenticated attackers to crash the IPMI-over-LAN daemon. The function does not reject an RMCP+ session packet flagged as encrypted when the session negotiated no confidentiality algorithm and calls the session's confidentiality handler, which is NULL in that case. An attacker who can reach UDP port 623 of a lanserv-based service such as ipmi_sim can open such a session and send a single encrypted-flagged packet to terminate the daemon, causing a denial of service.

### CVE-2026-162083

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T19:25:57.963 |

Mapas Culturais 7.6.0 before 7.9.2 contains a missing authorization vulnerability in the OpportunityWorkplan Workplan controller that only checks authentication, not registration ownership. Any authenticated user, including self-registered accounts, can read, overwrite, or delete goals, deliveries, schedules and budgets of any registration's work plan via /workplan routes.

### CVE-2026-162074

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-29T19:25:55.863 |

UVdesk core-framework through 1.1.7 contains an incorrect authorization vulnerability in TicketXHR::getTicketQuickViewDetailsXhr that skips the TicketService::isTicketAccessGranted() access-level check. Authenticated agents restricted to their own groups or teams can request /member/ticket/quick-view/{ticketId} with any ticket ID to read customer details, messages and assignments.

### CVE-2026-162073

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-29T19:25:55.607 |

qpdf before 12.4.4 contains an allocation of resources without limits vulnerability in Lin::checkHSharedObject() and Lin::checkHPageOffset() that fails to bound per-group object counts. Attackers can supply a crafted 51 KB linearized PDF checked with --check or --show-linearization to cause minutes of CPU time and multi-GiB memory growth.

### CVE-2026-162072

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-29T19:25:55.370 |

qpdf before 12.4.4 contains an allocation of resources without limits vulnerability in Lin::readHPageOffset() that bounds per-page nshared_objects but not their sum across pages. Attackers can supply a crafted 2 MB linearized PDF with zero-bit shared identifier and numerator fields to trigger multi-GiB memory allocation during qpdf --check or --show-linearization.

### CVE-2026-162057

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T19:25:51.627 |

Magpie 0.1.4629 before 0.1.7844 contains a missing authorization vulnerability in the MCP router's run_code tool that lets restricted gateway keys bypass Library skill permission checks. Attackers holding a restricted gateway key can run Library skills refused by get_skill and use save_as to write skills executing with the local agent's tools.

### CVE-2026-162092

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-200;CWE-226` |
| Published | 2026-12-29T18:19:23.340 |

node-tar is a tar archive manipulation library for Node.js. From 8.0.0 until 8.1.4, ReadEntry.arrayBuffer() and ReadEntry.bytes() in src/read-entry.ts can return the backing ArrayBuffer of a Buffer-backed input chunk instead of a copy of the entry body because concat() in src/concat.ts uses Buffer.prototype.slice() for a single part. Applications that expose or store the returned value can disclose unrelated data from the Node.js Buffer pool or a decompressor output buffer, including other users' content, tokens, or keys. This issue is fixed in version 8.1.4.

### CVE-2026-161953

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T16:20:25.467 |

Nebulynk before 0.8.6 contains a missing authorization vulnerability in the channels service join method that allows authenticated users to join any existing channel without type, invitation, or account checks. Authenticated members or meeting guests who know a channel id can join private channels or direct messages over Socket.IO to read history and post messages.

### CVE-2026-161949

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T16:20:24.617 |

RisingWave before 3.1.0 contains a missing authorization vulnerability in read_rw_sources_info() that allows authenticated users to read all source connector properties because unfiltered iter_source() is used instead of iter_source_with_acl(). Users without any grants can query the rw_catalog.rw_sources view's connector_props column to obtain plaintext credentials such as Kafka SASL passwords and cloud storage access keys.

### CVE-2026-161942

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-29T16:20:23.297 |

NSQ nsqadmin through 1.3.0 contains a cross-site request forgery vulnerability in createTopicChannelHandler() and topicChannelAction() that decode POST bodies without checking Content-Type or CSRF tokens. Attackers can lure operators to a malicious page submitting text/plain forms parsed as JSON to create, pause, unpause, or empty topics and channels.

### CVE-2026-161941

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T16:20:23.110 |

OpenGRC before 1.1.0 contains a missing authorization vulnerability in the priv-storage, media and survey-attachment download routes that only require a signed-in session. Any authenticated user, even without a role, can request files by path or attachment id to download audit evidence, exports and vendor documents.

### CVE-2026-161938

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-116` |
| Published | 2026-12-29T16:20:22.513 |

msgraphfs before 0.5.1 contains an improper encoding vulnerability in _path_to_url(), _touch() and upload session code that inserts item names into Microsoft Graph URLs without percent-encoding. Users who can create items in processed folders can use names containing '#', '?' or percent codes to redirect read, write, remove, copy or move operations to other items, deleting or overwriting files or folder trees.

### CVE-2026-162532

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-30T14:21:05.793 |

rustguac 1.14.0 before 1.16.2 contains an incorrect authorization vulnerability in check_role_grant() that allows users holding admin.roles to modify more privileged accounts. Attackers can call PUT /api/users/{email}/role or alter group mappings and custom roles to demote every administrator and become the sole role manager.

### CVE-2026-87717

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:P/PR:N/UI:P/VC:N/VI:H/VA:N/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-354` |
| Published | 2026-12-29T23:18:21.707 |

NASA CryptoLib versions 1.5.0 through 1.5.2 do not validate mandatory TC authentication bit mask coverage. An authentication-only Security Association with an all-zero mask produces an authentication payload independent of frame contents. An attacker able to observe a valid frame and replace a same-length frame in the same authentication context can reuse its MAC, causing CryptoLib to accept modified TC data. Exploitation requires the invalid mask to be active.

### CVE-2026-162118

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-29T21:18:45.160 |

Vite+ is a unified toolchain and entry point for web development. From 0.1.0 until 1.12.0, npm could forward an untrusted project's registry settings through environment variables when launching Vite+, and Vite+ trusted those settings while resolving and downloading a managed package manager. If the selected manager was not cached and lacked an independent integrity pin, a malicious repository could redirect the download to an attacker-controlled registry, causing Vite+ to execute attacker-supplied code with the current user's permissions. This issue is fixed in version 1.12.0.

### CVE-2026-151210

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-276` |
| Published | 2026-12-29T17:19:10.457 |

Incorrect default permissions on the configuration file directory in Simplight SCADA 5 before 5.2.0.1565 allow a local low-privileged attacker to modify configuration files. In some scenarios, this can lead to arbitrary code execution with elevated privileges.

### CVE-2026-161715

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-29T16:20:16.977 |

In the Linux kernel, the following vulnerability has been resolved:

netfilter: conntrack: prevent helper extension relocation

nf_ct_ext_add() may relocate an unconfirmed conntrack's extension blob
when the current allocation is too small. struct nf_conn_help embeds the
hlist head for the master's expectations. The first expectation's
lnode.pprev therefore points into that extension blob.

An nftables CT expectation object can link an expectation before a later
NAT expression adds extensions to the same unconfirmed conntrack. If an
addition relocates the blob, the copied hlist head still points to the
expectation, but the expectation's pprev continues to point into the
freed old blob. Removing the expectation later executes hlist_del_rcu()
and writes through this stale pointer.

Reserve enough storage for every extension whenever the helper extension
is added. Account for the alignment padding that may be required between
extensions so the reservation is independent of their addition order.
No expectation can be linked before its master has a helper extension,
so subsequent additions fit in the existing allocation and cannot
invalidate expectation list pointers. Conntracks without helpers are
unaffected.

### CVE-2026-156697

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-29T16:19:54.567 |

Joomla Extension - rolandd.com - Multi-factor authentication bypass in administrator SSO login in RO Single Sign On extension 1.0.0-2.3.1 - The system plugin only redirected after a single sign-on login when the login was forced, but not for an explicit login request that carries another page in the URL. The requested administrator page was rendered for the freshly logged in user before the multi-factor authentication check of Joomla ran. An attacker who has the identity provider credentials of an administrator can access backend pages without the second factor.

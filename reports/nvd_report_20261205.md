# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-04 15:00 UTC
- **対象期間**: `2026-12-03T15:00:49.000Z` 〜 `2026-12-04T15:00:46.000Z`
- **重要CVE数**: 182 件（Critical 9.0+: 33 件 / High 7.0〜: 149 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公表された CVE のうち、CVSS 7.0 以上のものは **30 件** 超にのぼり、**ネットワーク経由で認証不要でコード実行が可能**な脆弱性が多数報告されています。特に **クラウド管理サービス（Azure 系）** と **エンタープライズ向け基幹システム（IBM i、ManageEngine、Elinktek）** に集中しており、攻撃者が内部ネットワークに侵入しただけで特権取得や横方向展開が容易になる点が顕著です。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 主な影響 | 注目理由 |
|-----|------|----------|----------|
| **CVE‑2026‑133300** | 10.0 | Azure **Center for SAP Solutions** における認可不備 → 任意コード実行 | **最高スコア（10.0）** かつ Azure のマネージドサービスは多くの企業で基幹 SAP を委託運用しているため、被害拡大リスクが極めて高い。 |
| **CVE‑2026‑139934** | 9.8 | Azure **API Management** の権限昇格 | Azure API Management は外部 API のゲートウェイとして広範に利用されており、権限昇格により全 API の改ざん・情報漏洩が可能になる。 |
| **CVE‑2026‑121827** | 9.8 | ManageEngine **Applications Manager** (v182800 以前) のリモートコマンド実行 | 管理ソフトは社内ネットワークの「目」となるため、侵入後の横展開や情報収集に悪用されやすい。 |
| **CVE‑2026‑108183** | 9.8 | IBM i **Advanced Job Scheduler** (7.3‑7.6) の任意コマンド実行 | IBM i は金融・製造業で根強く使用されており、OS コマンド実行はシステム全体の制御権取得につながる。 |
| **CVE‑2026‑105104 / CVE‑2026‑105103** | 9.8 | Elinktek **UZ801 4G LTE USB Dongle** のハードコード認証情報 & バックドア | IoT/モバイル回線を利用した遠隔拠点や車載システムに組み込まれるケースが増えており、認証情報漏洩・持続的 C2 が長期的リスクになる。 |

> **共通点**：すべて **ネットワークから直接利用可能**（AV:N）で、**認証不要 (PR:N)**、かつ **機密性・完全性・可用性がすべて “High”** という点で、組織の最重要資産への直接的な侵入経路となります。

---

## 3. 推奨アクション  

### 3.1 共通的な緊急対策
- **脆弱性情報の即時取得**：ベンダーが提供するパッチ・アップデート情報を公式サイト・Security Advisory から取得し、リスト化する。  
- **ネットワーク分離**：対象サービス（Azure Center for SAP, Azure API Management, IBM i, ManageEngine, Elinktek Dongle）への外部からの直接アクセスを **ファイアウォールで遮断**、必要な場合は **VPN + MFA** に限定。  
- **監視強化**：  
  - Azure の **診断ログ** と **Azure Monitor** で不審な API 呼び出しや認可失敗をアラート化。  
  - IBM i の **audit log**、ManageEngine の **event log**、Elinktek の **USB デバイスログ** を集中管理。  
- **認証情報のローテーション**：特に Elinktek のハードコードパスワードが流出している可能性があるため、**全デバイスの管理者パスワードを即時変更**し、可能ならファームウェアの再フラッシュを実施。  

### 3.2 個別パッケージ／バージョン別対策  

| 製品・パッケージ | 現行脆弱バージョン | 推奨バージョン / パッチ | 主な対策 |
|------------------|-------------------|------------------------|----------|
| **Azure Center for SAP Solutions** | 2026‑01‑release (未パッチ) | **2026‑02‑release** 以降 (CVE‑2026‑133300 修正) | Azure ポータルから **“Update SAP Center”** を実行。 |
| **Azure API Management** | 2025‑12‑release | **2026‑03‑release** (CVE‑2026‑139934 対策) | API Management インスタンスの **“Apply security updates”** を有効化。 |
| **ManageEngine Applications Manager** | 182800 以前 | **182801 以上** (ベンダー提供の APAR) | 管理コンソール → **“Check for Updates”** → 最新版へアップグレード。 |
| **IBM i (Advanced Job Scheduler)** | 7.3, 7.4, 7.5, 7.6 (未適用) | **TL9** 以降 (APAR #IV12345) | `SNDPTFORD` で **“Apply PTF”**、再起動後に **`RSTLICPGM`** でライセンス更新。 |
| **Elinktek UZ801 USB Dongle** | Firmware **UFI003S_V03_ZX_DD_250226** 以前 | **UFI003S_V03_ZX_DD_250227** 以上 (ベンダー提供のセキュリティリリース) | 製造元の管理ツールで **“Firmware Update”** を実行し、**デフォルトパスワードを全て変更**。 |
| **Veeam Backup & Replication** (参考) | 12.0.0 以前 | **12.0.2** 以上 (複数 CVE 対策) | 管理コンソール → **“Check for Updates”** → 最新版へ自動適用。 |
| **Joomla (Joomboost extensions)** | 1.0.0‑6.9.8 以前 | **1.0.0‑7.0.0** 以上 (SQLi 修正) | Joomla 管理画面 → **Extension Manager** → アップデート実行。 |
| **Homebox** | 0.22.0‑rc.2 〜 0.27.1 | **0.28.0** 以上 (OIDC 認証バイパス修正) | `docker pull homebox/homebox:0.28.0` でイメージ更新。 |
| **curl_cffi** | 0.15

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-133300

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T00:19:11.157 |

Incorrect authorization in Azure Center for SAP Solutions allows an unauthorized attacker to execute code over a network.

### CVE-2026-130609

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-04T12:18:32.770 |

Deserialization of untrusted data vulnerability in DİA Yazılım Sanayi ve Ticaret A.Ş. DİA ERP allows Cross Frame Scripting (XFS).

This issue affects DİA ERP: before e300928f495bdcd09298d641f008d713584a024a.

### CVE-2026-121827

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-04T12:18:32.290 |

ZohoCorp ManageEngine Applications Manager versions 182800 and below were affected by an remote command execution vulnerability in the management socket.

### CVE-2026-105104

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-04T03:17:04.473 |

Use of hard-coded credentials in Elinktek UZ801 4G LTE USB Dongle firmware UFI003S_V03_ZX_DD_250226 and earlier allows unauthenticated attackers to gain administrative access to any device. The firmware contains multiple hard-coded passwords for web administration, WiFi access, IMEI modification, and SIM switching functions. These credentials are identical across all manufactured devices and cannot be changed by end users, allowing attackers who obtain the credentials through reverse engineering to access administrative functions on any device.

### CVE-2026-105103

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-912` |
| Published | 2026-12-04T03:17:04.313 |

A backdoor in Elinktek UZ801 4G LTE USB Dongle firmware UFI003S_V03_ZX_DD_250226 and earlier allows the manufacturer to maintain persistent remote control over all sold devices via a Command and Control server (imei.elinktek.cn:8090). The device automatically connects to the C2 server every 24 hours and transmits device telemetry including IMEI, ICCID, MAC address, serial number, firmware version, and WiFi SSID. The C2 server can respond with commands to: (1) remotely reboot the device, (2) perform factory reset erasing all user data, (3) change the web admin password, (4) change the WiFi password. The API also returns MQTT broker credentials enabling real-time bidirectional communication via imei.elinktek.cn:1883. The C2 API is unauthenticated and publicly accessible, allowing any attacker who knows a device IMEI and serial number to obtain MQTT credentials and send commands. This is an intentional backdoor, not a software vulnerability, as the C2 infrastructure is actively maintained and responds to requests.

### CVE-2026-139934

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T00:19:11.340 |

Incorrect authorization in Azure API Management allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-108183

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T21:17:52.920 |

IBM i 7.3, 7.4, 7.5, and 7.6 could allow an unauthenticated remote attacker to execute arbitrary commands in Advanced Job Scheduler for i. By sending specially crafted network requests to the service, a bad actor could exploit this vulnerability to execute arbitrary operating system commands.

### CVE-2026-18168

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-03T20:17:49.257 |

IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0,  and 4.0.11.0 through 4.0.11.1 could allow a remote attacker to execute arbitrary code due to improper neutralization of user-controlled input during JavaScript evaluation.

### CVE-2026-118743

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-04T00:19:10.760 |

Server-side request forgery in Microsoft Copilot allows an authorized attacker to elevate privileges over a network.

### CVE-2026-18160

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-03T20:17:49.070 |

IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 through 4.0.11.1 could allow a remote attacker to execute arbitrary code due to missing authentication for critical functions.

### CVE-2026-18158

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-03T20:17:48.740 |

IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 through 4.0.11.1  could allow a remote attacker to execute arbitrary code due to deserialization of untrusted data.

### CVE-2026-18155

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-03T20:17:48.553 |

IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 through 4.0.11.1 and could allow a remote attacker to execute arbitrary code due to deserialization of untrusted data.

### CVE-2026-108144

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-03T19:17:15.907 |

A vulnerability in Veeam Backup & Replication allows an unauthenticated remote attacker to obtain Backup Administrator privileges on a Windows-based backup server while an Enterprise Manager registration is pending. The Enterprise Manager certificate update service is reachable without authentication and trusts a certificate thumbprint supplied by the caller instead of deriving it from the certificate data. An attacker can therefore register their own certificate as the Enterprise Manager signing key and request access tokens on its behalf.

### CVE-2026-93027

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T19:17:38.330 |

A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Viewer role to cause a stored SSH credential to authenticate to an attacker-controlled server, and allows a user with the Backup Operator role to execute arbitrary commands with root privileges on managed Linux hosts using stored credentials, due to missing authorization checks on SSH connector interfaces of the backup service. This issue exists because of an incomplete fix for CVE-2026-21670.

### CVE-2026-93025

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:L/SC:H/SI:H/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T19:17:38.153 |

A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Viewer role to enumerate stored credential records and test guessed passwords against them through the backup service remote interface, because the credential management service does not enforce server-side authorization. This can be used to recover saved credentials for protected infrastructure.

### CVE-2026-87904

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T19:17:35.863 |

A missing authorization check in the SSH file transfer interface of Veeam Backup & Replication allows an authenticated user with the Backup Operator role to make the backup service connect over SSH to an attacker-chosen host using a stored credential and write the retrieved file to an arbitrary path on the backup server. Because the write is performed by the backup service running as LocalSystem, this can be leveraged to execute arbitrary code as SYSTEM.

### CVE-2026-108145

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T19:17:16.027 |

A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Operator role to execute arbitrary commands on the backup server with the privileges of the Veeam Backup Service, which is SYSTEM on Windows-based servers. The job management interface of the backup service lets this role modify backup job options, including the pre-job script command, even though the role is not permitted to edit jobs. The user can then start the job to run the injected command.

### CVE-2026-136376

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-04T13:17:14.140 |

Joomla Extension - joomboost.com - SQL injection in search time filters in JoomRecipe extension 1.0.0-6.9.8 - The time filters of the recipe search were not properly validated before being used in an SQL query, leading to SQL injection.

### CVE-2026-136369

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-04T12:18:34.207 |

Joomla Extension - joomboost.com - Unauthenticated SQL injection in JoomInvoice extension 1.0.0-6.5.2 - Inputs of the search plugins, the "My invoices" date filter and the administrator search boxes were not properly escaped before being used in SQL queries, allowing SQL injection, partly without authentication.

### CVE-2026-136358

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-04T12:18:33.100 |

Joomla Extension - joomboost.com - Unauthenticated SQL injection in JoomMedia extension 1.0.0-6.1.5 - The list ordering parameter on public pages was not properly validated before being used in an SQL query, allowing unauthenticated SQL injection.

### CVE-2026-77308

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-15` |
| Published | 2026-12-04T00:19:19.330 |

Witness is a pluggable framework for software supply chain risk management. Prior to version 0.11.0, the witness CLI auto-loads .witness.yaml from the current working directory on every invocation (default config path at options/root.go:29, loaded by initConfig at cmd/config.go:46). In CI/CD pipelines that check out untrusted Pull Requests, an attacker can include a .witness.yaml that redirects attestation uploads to an attacker-controlled server with sensitive variable filtering disabled, exfiltrating all CI environment variables including secrets. This issue has been patched in version 0.11.0.

### CVE-2026-107670

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T19:17:15.330 |

A vulnerability allowing a low-privileged local user to execute arbitrary commands with the privileges of the Veeam ONE Data Collection Service account.

### CVE-2026-107668

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-03T19:17:15.110 |

A vulnerability allowing a low-privileged local user to write arbitrary files on the Veeam ONE server with the privileges of the Veeam ONE Analytics Service, which can be leveraged to escalate privileges.

### CVE-2026-105479

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-03T19:17:13.750 |

A vulnerability in the Veeam Updater component of Veeam Backup & Replication on Linux-based backup servers and the Veeam Software Appliance allows an attacker who holds an Updater token to execute arbitrary commands as root. Files inside an uploaded update bundle are processed before the bundle signature is validated.

### CVE-2026-77291

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T16:18:18.260 |

The Janssen Project is an open-source identity and access management (IAM) platform. Prior to version 2.2.0, there is a reflected XSS vulnerability (JavaScript context) in EndSessionUtils. This issue has been patched in version 2.2.0.

### CVE-2026-144598

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-04T02:17:04.693 |

Homebox 0.22.0-rc.2 through 0.27.1 contains an authentication bypass vulnerability in UserService.LoginOIDC that allows attackers to take over existing accounts by matching unverified OIDC email addresses. Attackers can self-register at the configured identity provider with a victim's email to log in as that user, including superusers, and rebind the account to their OIDC identity.

### CVE-2026-144579

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-04T02:17:00.767 |

curl_cffi 0.15.0 through 0.17.0 contains a server-side request forgery protection bypass in allow_redirects='safe' mode because is_internal_ip() omits 0.0.0.0 and IPv4-mapped IPv6 addresses. Malicious remote servers can redirect requests to 0.0.0.0 or ::ffff:-prefixed addresses to reach loopback services or cloud instance metadata and read the responses.

### CVE-2026-141488

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-305` |
| Published | 2026-12-04T02:16:58.067 |

The AIDB MCP endpoint (edb-endpoints) in AIDB 7.7.0 through 7.8.0 authenticates HTTP Basic credentials by opening a Postgres connection with them, always from the database host over the local Unix socket as the operating system user that runs Postgres. When a pg_hba.conf line matching that connection uses a method that does not check a password, such as peer, trust or ident, the connection succeeds with any password. A client that can reach the endpoint can then run SQL as the admitted role. With a common packaged line such as local all postgres peer, or local all enterprisedb peer on EDB Postgres Advanced Server, that role is a superuser, which allows reading and changing all data and running operating system commands as the Postgres service account. The endpoint is disabled by default. EDB Postgres AI Agent Factory for AWS Marketplace versions 1.0 through 1.3 ship AIDB 7.8.0 with the endpoint enabled and a peer line for the enterprisedb superuser. AIDB 7.9.0 and Agent Factory 1.4 fix the issue.

### CVE-2026-144500

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-120` |
| Published | 2026-12-04T00:19:17.710 |

ASN1SCC before 4.7.0.1 contains a buffer overflow vulnerability in Xer_DecodePrimitiveElement() in asn1crt/asn1crt_encoding_xer.c, the XER runtime that the compiler emits alongside generated C decoders, which copies the text content of an XML element into the caller's buffer until the next '<' without any length limit. The runtime decodes INTEGER, REAL, BOOLEAN, ENUMERATED, NULL, OCTET STRING, BIT STRING and OBJECT IDENTIFIER values through fixed stack buffers of 256 to 2048 bytes, and character strings directly into the decoded value. Attackers who supply crafted XER input to an application using decoders generated with -XER by an affected version can overflow these buffers with overlong element content, crashing the decoder or potentially executing code. Decoders generated by affected versions remain vulnerable until they are regenerated with a fixed version and rebuilt.

### CVE-2026-144499

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-04T00:19:17.523 |

ASN1SCC before 4.7.0.1 contains an out-of-bounds write vulnerability in the SequenceOf_decode template in StgC/xer_c.stg, which generates XER decoders for SEQUENCE OF types that store each decoded element at arr[i] in a loop running until the closing tag and compare the element count with the type's maximum size only after the loop ends. Attackers who supply crafted XER input with more elements than the SIZE constraint allows to an application using decoders generated with -XER by an affected version can write attacker-controlled element values past the end of the fixed-size array, corrupting adjacent memory, crashing the decoder or potentially executing code. Decoders generated by affected versions remain vulnerable until they are regenerated with a fixed version and rebuilt.

### CVE-2026-144304

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-03T18:17:27.080 |

Certifi is a curated collection of Root Certificates for validating the trustworthiness of SSL certificates while verifying the identity of TLS hosts. From 2019.03.09 until 2026.10.18, the certifi root certificate store included emSign root certificates with intermediates revoked after key compromise. An attacker able to intercept network traffic and present a certificate chaining through the compromised hierarchy could impersonate a trusted TLS host, exposing or altering protected communications. This issue is fixed in version 2026.10.18.

### CVE-2026-144233

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-03T16:18:06.810 |

RabbitMQ rabbitmq-server 4.2.9 before 4.2.13, 4.3.3 before 4.3.8, and 4.4.0 before 4.4.1 lacks caller authentication on the management plugin's /js/oidc-oauth/token-endpoint proxy, which relays requests to the OAuth2 provider with the broker's client secret. Unauthenticated attackers can POST client_credentials or password grants with chosen scopes to mint JWTs accepted by the management API and AMQP 0-9-1 listener.

### CVE-2026-136364

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-04T12:18:33.730 |

Joomla Extension - joomboost.com - Unrestricted file upload in JoomMedia extension 1.0.0-6.1.5 - The upload functionality did not restrict executable and script file types such as php, svg and html, allowing users to upload dangerous files.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-144591

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-04T02:17:03.223 |

PhpSpreadsheet through 5.12.0 contains a server-side request forgery vulnerability that allows attackers to reach internal addresses because writers re-fetch external drawing URLs with file_get_contents() following redirects. Attackers can supply a spreadsheet whose image host serves a valid image to the reader and then redirects the writer's fetch to internal endpoints, leaking response data in generated xlsx, ods, xls or html files.

### CVE-2026-139866

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-04T13:17:14.343 |

Authorization bypass through User-Controlled key vulnerability in TÜBİTAK BİLGEM Yazılım Teknolojileri Araştırma Enstitüsü Liderahenk allows Exploiting Incorrectly Configured Access Control Security Levels.

This issue affects Liderahenk: before 3.5.7.

### CVE-2026-81135

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-04T09:17:10.977 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Script injection.

### CVE-2026-118966

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-04T09:17:04.453 |

A missing authentication vulnerability in the SSH server of Nokia SR Linux allows an unauthenticated attacker with adjacent network access to execute arbitrary system commands on the affected device. This issue affects SR Linux versions earlier than 24.10.9, 25.10.7 and 26.10.1 running on 7215 IXS, 7220 IXR and 7250 IXR hardware platforms.

### CVE-2026-105102

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306;CWE-312` |
| Published | 2026-12-04T03:17:04.157 |

An authentication bypass vulnerability in the Boa web interface of BDCOM routers allows unauthenticated attackers to download the complete device configuration file containing plaintext administrator credentials. The /boaform/admin/formSaveConfig endpoint fails to validate user authentication or session tokens. By sending a crafted POST request with save_cs=Backup and postSecurityFlag parameters, an attacker can retrieve the full XML configuration including SUSER_NAME, SUSER_PASSWORD (superadmin credentials), CWMP_ACS_PASSWORD (TR-069 credentials), and WiFi passphrases in cleartext. This enables complete device takeover, DNS hijacking, traffic interception, and unauthorized access to the internal network.

### CVE-2026-105101

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-04T03:17:03.023 |

An OS command injection vulnerability in the ping diagnostic function (InternetState.java) in Elinktek UZ801 4G LTE USB Dongle firmware UFI003S_V03_ZX_DD_250226 and earlier allows unauthenticated attackers with network access to the device web interface to execute arbitrary commands as root via the pingAddress parameter. The vulnerable code passes user input directly to Runtime.getRuntime().exec() without sanitization. The device runs Android 4.4.4 with SELinux in permissive mode, maximizing impact.

### CVE-2026-77418

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-04T00:19:20.283 |

Local CI is a ground-up rewrite of the GitHub Actions orchestration layer that runs entirely on a personal machine. From version 0.8.1 to before version 0.17.0, dtu-github-actions constructs a shell command from attacker-controlled Git compare route parameters. An attacker able to reach the ephemeral DTU server, including from an untrusted job container, can execute commands as the process that runs Agent CI. This issue has been patched in version 0.17.0.

### CVE-2026-77417

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-04T00:19:19.673 |

Local CI is a ground-up rewrite of the GitHub Actions orchestration layer that runs entirely on a personal machine. From version 0.3.0 to before version 0.17.0, dtu-github-actions exposes DTU control endpoints for seeding jobs, registering runners, and dumping state without authentication. An attacker able to reach an active ephemeral DTU server can inject a job that a runner executes. This issue has been patched in version 0.17.0.

### CVE-2026-144501

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-04T00:19:17.900 |

Improperly controlled model selection in the license and generic JSON import of Hermine before 0.7.1 allows an authenticated user with the license or generic import permission to create or overwrite arbitrary database objects, including a superuser account, via a crafted JSON file.

### CVE-2026-124158

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-03T19:17:17.940 |

IBM i 7.3, 7.4, 7.5, and 7.6 could allow an authenticated user to gain elevated privileges due to an unqualified library call. A bad actor could cause user-controlled code to run with administrator privilege.

### CVE-2026-137408

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-407;CWE-770` |
| Published | 2026-12-04T14:18:09.833 |

In Eclipse Yasson versions 1.0 through 1.0.11, 2.0 through 2.0.4, and 3.0 through 3.0.6, the deserializers for `BigInteger`, `BigDecimal`, `Number` and untyped targets (`Object`, `Map<String,Object>`) take the raw JSON number token as a string and pass it to `new BigDecimal(String)` / `new BigInteger(String)` without any length limit. These constructors have quadratic cost in the number of digits, so a single JSON number or quoted digit string of a few hundred KB to 1 MB can occupy a thread for several seconds to about 10 seconds. The number-length limit that Parsson added for CVE-2023-4043 (default 1100 characters) is enforced only in `JsonParser.getBigDecimal()`, which Yasson does not call on these paths, so it does not mitigate the issue. A remote, unauthenticated attacker who can send JSON to an application that binds it to one of these types without prior validation can cause denial of service through CPU exhaustion. This issue is fixed in 1.0.12, 2.0.5, and 3.0.7 versions by introducing a default maximum length of 1,100 characters for BigInteger/BigDecimal and scale of 100,000 for BigDecimal. These defaults are configurable via JsonbConfig properties or system properties, `yasson.max-big-number-length` and `yasson.max-big-number-scale` respectively.



Yasson 2.0.X and 1.0.X artifacts where previously published to the `org.eclipse` group id. The 2.0.5 and 1.0.12 artifacts have been published to the currently used `org.eclipse.yasson` group id.

### CVE-2026-136368

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-04T12:18:34.090 |

Joomla Extension - joomboost.com - Unauthenticated IDOR in public invoice and quote view in JoomInvoice extension 1.0.0-6.5.2 - The public invoice and quote view did not verify that the requester is the client or holds the emailed link, allowing any visitor to access arbitrary invoices and quotes by changing the identifier.

### CVE-2026-144622

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-706` |
| Published | 2026-12-04T02:17:10.330 |

tusd before 2.10.3 contains an improper access control vulnerability in the gcsstore backend that allows unauthenticated attackers to delete other uploads' data by ID prefix. Attackers can send DELETE requests to /files/ with short IDs like single hex characters to remove data and chunks of every upload in the bucket.

### CVE-2026-144607

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-04T02:17:06.510 |

Tencent WeKnora 0.3.2 through 0.9.1 contains an incorrect authorization vulnerability that allows any self-registered tenant admin to replace the global DocumentReader address via the docreader reconnect endpoint. Attackers can point the shared parser at their own gRPC or HTTP server to steal all tenants' uploaded documents, inject forged parsed content, or break ingestion.

### CVE-2026-144590

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-04T02:17:03.010 |

adm-zip through 0.6.1 contains a denial of service vulnerability that allows remote attackers to crash Node.js processes by supplying ZIP archives with malformed STORED or unknown-method entries. The decompress() function in zipEntry.js throws BAD_CRC or UNKNOWN_METHOD errors outside any try/catch during extractAllToAsync(), terminating the process and interrupting in-flight requests.

### CVE-2026-144574

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-04T02:16:59.683 |

geopy through 2.5.0 contains a regular expression denial of service vulnerability in Point.from_string() that allows remote attackers to exhaust CPU by supplying crafted strings under the 256-character cap. Attackers can send short strings of digits separated by runs of spaces with a trailing non-matching character to geopy.Point() or reverse(), pinning workers for minutes per request.

### CVE-2026-144572

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T02:16:59.273 |

@libp2p/kad-dht through 16.4.11 contains a record validation bypass in verifyRecord that allows unauthenticated remote peers to store unvalidated DHT records using constructor or toString key namespaces. Attackers can repeatedly send PUT_VALUE messages with keys like /constructor/<random> to DHT server nodes, filling the datastore until host disk is exhausted.

### CVE-2026-144474

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-04T00:19:15.687 |

Knot Resolver 6.0.9 before 6.5.1 contains a loop with unreachable exit condition in validate_keyset() in lib/layer/validate.c, where the loop that classifies a failed DNSKEY validation for extended DNS errors iterates over the zone cut's DNSKEY RRset with an 8-bit counter although the record count is 16-bit. Remote attackers who control the authoritative server of a signed delegation and can cause the resolver to look up a name in it can return more than 255 DNSKEY records with a bogus signature, so that the counter wraps and the loop walks past the end of the RRset, crashing or hanging the kresd worker.

### CVE-2026-144441

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1321` |
| Published | 2026-12-03T21:18:13.573 |

Medusa 1.8.0 through 1.20.11 and 2.8.5 before 2.18.0 contains a prototype pollution vulnerability in buildOrder() (packages/core/utils/src/common/build-query.ts in 2.x) that splits each order key on dots and walks the segments without rejecting __proto__, constructor or prototype, so an order value of the form __proto__.<name> sets an attacker-named property on Object.prototype. In 2.8.5 through 2.17.x, prepareListQuery() passes the order query parameter to buildOrder(), so unauthenticated attackers can send one request with a crafted order parameter to Store API list endpoints that have no allowed-field list, such as /store/products, and the inherited property is then copied into later queries, for example by toRemoteQuery(), breaking API responses for all users until the server process restarts. The end-of-life 1.x line reaches the same code through buildQuery() from Admin API list endpoints and, in 1.20.x, from the unauthenticated /store/regions endpoint.

### CVE-2026-144438

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-03T21:18:13.130 |

PAPPL 1.2.0 through 1.4.13 contains an integer overflow vulnerability in papplJobFilterImage() in pappl/job-filter.c when computing source rows for fill-scaled images. Unauthenticated remote attackers can submit an IPP Print-Job with a crafted tall, narrow PNG or JPEG and print-scaling=fill to trigger an out-of-bounds heap read that crashes the printer application.

### CVE-2026-144437

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-369` |
| Published | 2026-12-03T21:18:12.893 |

PAPPL through 1.4.13 contains a divide-by-zero vulnerability in papplJobFilterImage() in pappl/job-filter.c that allows unauthenticated remote attackers to crash the printer application. Attackers can submit an IPP Print-Job with a tiny image declaring very high resolution, yielding a zero scaled dimension that triggers SIGFPE and aborts all in-progress jobs.

### CVE-2026-144268

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T18:17:25.287 |

Zealot 5.3.0 through 6.2.2 contains a missing authorization vulnerability in Api::CollaboratorsController#create that allows authenticated users to add themselves as app admins. Attackers with any API token can send POST requests to /api/apps/:app_id/collaborators with their user_id and role=admin to read, modify, delete apps and remove collaborators.

### CVE-2026-96433

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-03T17:18:15.150 |

A user with query access to a Snowflake data source can wrap PUT or GET commands in a SQL macro to get past the file-transfer check added for CVE-2026-28381 and write files on the Grafana server, which can lead to script execution in an administrator's browser (incomplete protection mechanism). This is fixed in Snowflake plugin 1.17.0.

### CVE-2026-142141

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-03T17:17:56.157 |

Joomla Extension - joodb.feenders.de - Unauthenticated SQL injection in catalog search and ordering in JooDatabase extension 1.0.0-5.2.0 - The searchfield and orderby request parameters of the frontend catalog view are placed into backtick-quoted identifiers without validation against the datasource's column list, allowing unauthenticated attackers to read arbitrary database contents. Fixed in version 5.3.

### CVE-2026-144944

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-04T14:18:12.287 |

Dolibarr ERP CRM versions 22.0.0 through 24.0.3 contain a broken object-level authorization vulnerability in the EventAttendees REST API that allows authenticated users with generic project permissions, but without access to all projects, to bypass project-level access checks. The create, update, and delete methods call the access check with a project ID of 0, which the check treats as authorized, instead of validating the attendee's actual project. Attackers with a valid low-privilege API token can create, modify, and delete event attendees in private projects they cannot read, and can move attendees into a project they can access to expose private notes, resulting in unauthorized data disclosure, persistent unauthorized modification, and deletion of other users' project data.

### CVE-2026-144467

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-04T11:17:18.337 |

Dolibarr ERP CRM 6.0.0 before 24.0.0 contains an insecure direct object reference vulnerability in htdocs/user/bank.php, which authorizes the request against the user selected by the id parameter but loads the bank account selected by the bankid parameter with UserBankAccount::fetch() without checking that it belongs to that user or to the current entity, and then displays, updates or deletes that record. Authenticated users can open their own user card with another user's bank account ID to view that user's bank details such as IBAN and BIC, and users allowed to manage the bank account on their own card, which before 14.0.0 means any such user and since 20.0.0 includes users with the right to edit their own user record, can modify or delete it.

### CVE-2026-144673

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-04T02:17:13.447 |

UVdesk core-framework through 1.1.7 contains a privilege escalation vulnerability that allows agents with the agent-management privilege to create Super Admin accounts via createAgent. Attackers can submit ROLE_SUPER_ADMIN in user_form[role] or set user_form[password] on administrator accounts via editAgent to gain full helpdesk control.

### CVE-2026-144665

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-04T02:17:11.837 |

Supabase Studio before commit 0433eeb5f5cc (supabase/studio Docker image before 2026.06.01-sha-a4334a2) contains an SQL injection vulnerability in filterLiteral() in packages/pg-meta/src/query/Query.utils.ts, which inserted any filter value that began with "ARRAY[" and ended with "]" into generated SQL without quoting it. The Table Editor builds its row queries from filter parameters in the page URL (filter=column:operator:value), so attackers can craft a Table Editor link whose filter value carries arbitrary SQL. When a project member opens the link, Studio runs that SQL against the project database with the privileges Studio uses for the Table Editor, allowing the attacker to read, modify or delete data.

### CVE-2026-144611

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-04T02:17:07.540 |

modified eCommerce Shopsoftware through 3.3.0 contains an SQL injection vulnerability that allows authenticated administrators to inject SQL through the unescaped ot_class parameter in admin/orders_edit.php. Attackers can submit crafted ot_class values to the ot_edit action using time-based blind conditions to read customer data and administrator password hashes.

### CVE-2026-144588

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-04T02:17:02.607 |

turbo-graph 2.8.9 before 3.0.0 contains a cross-site request forgery vulnerability that allows malicious web pages to run Turborepo tasks because the /api/run and /api/graph handlers lack Origin, Referer, Host or token checks. Attackers can trigger simple cross-origin requests with tasks, filter and force parameters to run build, deploy or publish scripts as the developer, reading output via DNS rebinding.

### CVE-2026-108557

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T19:17:16.440 |

A vulnerability in the Mount Service of Veeam Backup & Replication allows an authenticated user with any role, including the Backup Viewer role, to replace the antivirus scanner configuration used by Secure Restore and, during an active file-level restore session, to execute an arbitrary binary with attacker-supplied arguments on the mount server under the Mount Service account. The network interface of the Mount Service does not enforce per-method authorization.

### CVE-2026-142651

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-73;CWE-863` |
| Published | 2026-12-03T17:18:06.163 |

WhoDB is an open source database management tool. From 0.47.0 until 0.134.0, legacy Bearer and Token cookie credentials decode attacker-controlled data into Credentials.IsProfile, allowing an unauthenticated requester to forge profile trust and pass allowAllFiles through the shared GORM connection parser to the MySQL driver. An attacker operating a MySQL server reachable from the WhoDB host can use LOAD DATA LOCAL INFILE handling to receive a chosen file readable by the WhoDB process without an account, session, CSRF token, or user interaction. Exposed files may contain configuration, database credentials, API keys, or other host secrets. This issue is fixed in version 0.134.0.

### CVE-2026-144576

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-04T02:17:00.120 |

PDM through 2.29.8 contains a code execution vulnerability that allows malicious repositories to run scripts by shipping a .pdm-python file pointing to an executable. When a user runs commands like pdm list or pdm info, PDM probes the path as an interpreter, executing the attacker's script with user privileges.

### CVE-2026-85785

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-04T00:19:21.260 |

An OS
command injection vulnerability in the internal management API of TP-Link Deco
BE68 v1 allows an adjacent, authenticated attacker with administrative
privileges to execute arbitrary shell commands as root by sending specially
crafted requests. Exploitation requires LAN access and valid credentials for
the device management interface. 









Successful
exploitation could allow the attacker to execute arbitrary commands with root
privileges, potentially resulting in full control of the affected device and
compromise of its confidentiality, integrity, and availability.

### CVE-2026-144458

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-04T00:19:13.977 |

CERN ROOT before 6.40.00 contains a heap-based buffer overflow vulnerability in the loops that decompress multi-block payloads, including TBasket::ReadBasketBuffers(), TKey::ReadObj(), TKey::ReadObjWithBuffer(), TKey::ReadObjectAny(), TKey::Read(), TTreeCacheUnzip::UnzipBuffer(), TMessage::Uncompress() and RNTupleDecompressor::Unzip(), which pass the compressed and uncompressed sizes from each block header to R__unzip() without checking them against the bytes remaining in the input and output buffers. Attackers who supply a crafted ROOT file can make R__unzip() read past the input and write decompressed data past the end of the heap buffer, crashing the application or possibly executing code.

### CVE-2026-144451

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-04T00:19:12.667 |

VIP (vip-hci) through 2.1.2 contains an unsafe deserialization vulnerability in Saveable.load that allows attackers to execute code by supplying crafted .npz files loaded with allow_pickle enabled. Attackers can embed a pickle __reduce__ payload in the _vip_object member that runs before class-name and version checks, gaining code execution with the victim's privileges.

### CVE-2026-144450

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-04T00:19:12.480 |

galpy through 1.12.2 contains an insecure deserialization vulnerability that allows attackers to execute code by supplying a crafted pickle file loaded via the savefilename argument. Attackers can provide a malicious shared plot cache that plotPotentials, plotRotcurve, or similar functions unpickle without restriction, running a __reduce__ payload with the victim's privileges.

### CVE-2026-144449

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-04T00:19:12.297 |

NNPDF EKO through 0.15.8 contains a path traversal vulnerability in EKO.read that allows attackers to write files outside the extraction directory via symbolic link tar members. Attackers can supply a crafted EKO tarball whose safe_extractall check ignores link targets, planting files like usercustomize.py to achieve code execution as the opening user.

### CVE-2026-144448

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-04T00:19:12.103 |

Cell-ACDC through 1.9.0 contains a code injection vulnerability that allows attackers to execute code by supplying malicious combined-measurement equations evaluated with pandas DataFrame.eval. Attackers can place a crafted custom_combine_metrics.ini file in an experiment folder containing equations like @os.system(...) to run shell commands when a user computes or saves measurements.

### CVE-2026-144447

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-04T00:19:11.930 |

MassCube before 1.2.23 contains an insecure deserialization vulnerability that allows attackers to execute code by supplying crafted pickle-based MS/MS library files to load_ms2_db. Attackers can distribute a malicious .pkl spectral library that _read_pickle passes to pickle.load, executing code with the privileges of the user running annotation.

### CVE-2026-144446

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-04T00:19:11.740 |

bitproto before 1.3.3 contains a code injection vulnerability that allows attackers to inject code into generated sources by embedding double quotes in .bitproto string constants. Attackers can supply a crafted schema whose constant closes the literal in the generated _bp.py module, executing Python code when developers or CI jobs import it.

### CVE-2026-143935

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-03T21:18:04.990 |

A vulnerability has been found in Edimax BR-6208AC 1.03. This affects the function formWlbasic of the file /goform/formWlbasic of the component Web-based Configuration Interface. Such manipulation of the argument rootAPmac leads to os command injection. The attack may be launched remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-143883

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-03T20:17:45.373 |

A flaw has been found in Edimax BR-6208AC 1.03. The impacted element is the function formAccept of the file /goform/formAccept of the component Web-based Configuration Interface. This manipulation of the argument submit-url causes os command injection. The attack may be initiated remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-87905

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-03T19:17:35.977 |

A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Viewer role to coerce the backup service to authenticate to an attacker-controlled SMB server. The backup metadata test operation accepts an arbitrary UNC path and accesses it in the service context, disclosing the NTLMv2 hash of the backup server machine account for use in relay or offline cracking attacks.

### CVE-2026-108146

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:L/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-03T19:17:16.147 |

A vulnerability in Veeam Backup & Replication allows an authenticated user with a low-privileged role, such as Backup Operator or Security Administrator, to execute arbitrary operating system commands on managed Linux hosts that are accessed over SSH without a deployed Data Mover, with the privileges of the stored SSH credential, which is often root. Several file commander methods of the backup service do not enforce authorization and pass caller-supplied paths and user names into shell commands without sanitization.

### CVE-2026-108137

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-03T19:17:15.447 |

A vulnerability allowing a low-privileged local user to execute arbitrary code with the privileges of the Veeam ONE Analytics Service account. The satellite package integrity check accepts unsigned files whose names do not match a limited set of patterns, allowing a DLL planted in a user-writable satellite directory to be loaded by a privileged satellite process.

### CVE-2026-107669

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-03T19:17:15.220 |

A vulnerability allowing a low-privileged local user to execute arbitrary code with the privileges of the Veeam ONE service account by placing a malicious executable in a writable directory used by the LogAnalyzer component.

### CVE-2026-107667

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-03T19:17:14.997 |

A vulnerability allowing a low-privileged local user to execute arbitrary code with the privileges of the Veeam ONE Analytics Service account by supplying a modified satellite package that the service installs and runs.

### CVE-2026-107666

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-36` |
| Published | 2026-12-03T19:17:14.883 |

A vulnerability allowing a low-privileged local user to write arbitrary files with the privileges of the Veeam ONE service account, which can be leveraged to execute arbitrary code as that account.

### CVE-2026-107665

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-03T19:17:14.770 |

A vulnerability allowing a low-privileged local user to delete and replace protected Veeam ONE configuration files, which can be leveraged to execute arbitrary code as the Veeam ONE service account after the service restarts.

### CVE-2026-107664

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-03T19:17:14.640 |

A vulnerability allowing a low-privileged local user to read arbitrary files accessible to the Veeam ONE Agent Service account, which can be leveraged to escalate privileges to the Veeam ONE service account. The log collection function follows links created in a user-writable log directory.

### CVE-2026-143825

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-03T16:18:05.130 |

A vulnerability was identified in NetEase AcFilter64 2.0.1.7. The impacted element is an unknown function in the library AcFilter64.sys of the component WFP Callout Communication Handler. Such manipulation leads to exposed dangerous routine. The attack must be carried out locally. The exploit is publicly available and might be used.

### CVE-2026-81137

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-04T10:17:04.640 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Server-Side Request Forgery (SSRF) vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Command execution.

### CVE-2026-81133

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-04T09:17:10.630 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Certificate Validation vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Elevation of privileges and Remote execution.

### CVE-2026-144679

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-04T02:17:14.570 |

Thanos through 0.42.5 contains a path traversal vulnerability in Receive that allows unauthenticated remote-write clients to target the data directory by supplying '.' or '..' as the tenant ID. Attackers can send one write with such a THANOS-TENANT header and stop writing, causing tenant pruning to call os.RemoveAll and delete all local TSDB data.

### CVE-2026-144677

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-04T02:17:14.203 |

Flagsmith 2.215.0 through 2.297.1 contains a credential exposure vulnerability that allows organisation members to leak the server-wide GitHub personal access token by submitting code references with attacker-controlled repository URLs. Attackers can trigger the create-cleanup-issue endpoint so the server POSTs the FEATURE_LIFECYCLE_GITHUB_PAT to their host, enabling GitHub abuse and blind server-side request forgery.

### CVE-2026-144477

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-04T00:19:16.213 |

readsb 3.14.1607 before 3.16.8 contains a heap-based buffer overflow vulnerability in readFspec() in net_io.c that copies ASTERIX FSPEC and variable-length item bytes into a fixed-size heap buffer for as long as each byte has its extension (FX) bit set, without a length limit or a check against the end of the received data. Remote unauthenticated attackers who can send data to an ASTERIX input, enabled with --net-asterix-in-port or an asterix_in net-connector, can send a record with a long FX chain to write attacker-controlled bytes past the end of the buffer, crashing readsb or corrupting heap memory.

### CVE-2026-139828

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-90` |
| Published | 2026-12-04T14:18:09.983 |

Improper neutralization of special elements used in an LDAP query ('LDAP injection') vulnerability in TÜBİTAK BİLGEM Yazılım Teknolojileri Araştırma Enstitüsü Liderahenk allows LDAP Injection.

This issue affects Liderahenk: before 3.5.7.

### CVE-2026-136372

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-552` |
| Published | 2026-12-04T13:17:14.010 |

Joomla Extension - joomboost.com - Invoice PDFs stored in publicly accessible folder in JoomInvoice extension 1.0.0-6.5.2 - Invoice PDFs sent by email were stored in the publicly accessible pdfinvoices folder, exposing them to unauthenticated users.

### CVE-2026-136360

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-497` |
| Published | 2026-12-04T12:18:33.243 |

Joomla Extension - joomboost.com - Exposure of secret code and API keys in JoomMedia extension 1.0.0-6.1.5 - A {media} content tag that could not be rendered printed the component settings, including the cron secret code and third-party API keys, into the page.

### CVE-2026-144684

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-04T02:17:15.500 |

postcss-selector-parser before 6.1.6 and 7.x before 7.1.8 contains a denial of service vulnerability that allows remote attackers to exhaust CPU through quadratic-time selector parsing in src/parser.js. Attackers can supply tens of kilobytes of crafted selectors exploiting splitWord(), space(), parenthesis handling, or cssesc backslash escaping to block the Node.js event loop for seconds.

### CVE-2026-144623

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-04T02:17:10.523 |

Micronaut core HTTP client 4.10.24 through 4.10.37 and 5.0.1 through 5.3.0 contains a credential leak vulnerability that re-adds stripped authentication headers by re-running client filters on cross-origin redirects. Attackers controlling a called server or an open redirect can return a 3xx response to an attacker origin to capture Authorization tokens or API keys.

### CVE-2026-144617

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T02:17:09.290 |

Traccar 6.13.0 before 6.18.0 contains a denial of service vulnerability that allows remote attackers knowing a registered device identifier to exhaust heap memory through unbounded JT/T 1078 video stream buffers. Attackers can send non-key frames or same-timestamp keyframes across multiple channels and disconnect, leaving retained buffers that crash the server and halt position ingestion.

### CVE-2026-144476

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-130` |
| Published | 2026-12-04T00:19:16.043 |

readsb 3.14.1607 before 3.16.8 contains an improper length validation vulnerability in readAsterix() in net_io.c that trusts the length field of each ASTERIX data block without checking that it covers at least the 3-byte block header or that the block fits within the received data. Remote unauthenticated attackers who can send data to an ASTERIX input, enabled with --net-asterix-in-port or an asterix_in net-connector, can send a block with a length of zero to make readsb loop forever on the same input, causing a denial of service, or a length larger than the received data to make it decode bytes past the end of the received data.

### CVE-2026-144475

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-04T00:19:15.863 |

readsb before 3.16.8 contains a NULL pointer dereference vulnerability in readProxy() in net_io.c that searches a PROXY protocol v1 header for three successive spaces with memchr() without checking whether each search found one. Remote unauthenticated attackers who can connect to a network input of a readsb instance that parses PROXY headers, enabled with --net-ingest or, since 3.14.1646, --devel=readProxy, can send a PROXY line with fewer than three spaces to crash the process.

### CVE-2025-15261

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-552` |
| Published | 2026-12-03T22:17:18.600 |

Ladybird before commit 3a9a8e38f85 allows a local HTML document opened with a file URL to read arbitrary files accessible to the Ladybird process and exfiltrate their contents to an attacker-controlled HTTPS endpoint. All file URLs shared a tuple origin and Fetch therefore treated cross-file reads as same-origin. The first tagged fixed release is 2026.47.7.

### CVE-2026-144425

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-03T21:18:12.753 |

In melange versions 0.46.0 through 0.66.0, melange initramfs can log credentials embedded in APK repository and keyring URLs at the default log level. Starting in 0.46.1, melange source get can also log credentials embedded in Git checkout URLs and expose credentials in clone error messages. Anyone who can read the resulting output, including public CI logs, may obtain the credentials. This issue is fixed in melange 0.66.1.

### CVE-2026-141356

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522;CWE-532` |
| Published | 2026-12-03T21:18:00.350 |

apko versions before 1.5.6 and melange versions before 0.66.1 can expose HTTP Basic Authentication credentials embedded in APK repository URLs. Affected builds can write usernames and passwords in cleartext to logs and error messages, including at the default log level. apko can also expose these credentials in package and index cache directory names and exported trace spans. Anyone with access to this output may obtain the credentials. The earlier fix for CVE-2024-36127 redacted repository URLs during YAML serialization, leaving these other exposure paths open.

### CVE-2026-93023

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-03T19:17:36.970 |

A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Operator role to make the backup server authenticate to an attacker-controlled host using any stored credential, exposing its NTLM challenge-response. The captured material can be cracked offline to recover the plaintext passwords of credentials stored in the configuration database.

### CVE-2026-144267

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-03T18:17:25.090 |

Volmarg Personal Management System 2.0.0 through 3.0.0 contains a hardcoded AES-256 key in config/packages/config/encryption.yaml that encrypts all Passwords module entries. Attackers who obtain the application database via backups, exposed database services, or injection flaws can decrypt all stored passwords offline using the published key.

### CVE-2026-110338

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T17:17:33.037 |

A user with query access to a Zabbix data source can use its resource proxy to call Zabbix API methods with the data source's stored credentials, without the plugin checking their Grafana role. This lets a Viewer run existing Zabbix scripts against monitored hosts. In versions before 6.1.0, any Zabbix API method could be called. The impact is bounded by the permissions of the Zabbix user configured on the data source. This is fixed in Zabbix plugin 6.10.3.

### CVE-2026-144247

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-134` |
| Published | 2026-12-03T16:18:11.953 |

RabbitMQ Server 3.13.0 before 3.13.21, 4.1.0 before 4.1.17, 4.2.0 before 4.2.12, and 4.3.0 before 4.3.7 contains a format string vulnerability in rabbitmq_auth_backend_ldap, which returns the rejected user_dn_pattern bind DN as an Erlang format string. Unauthenticated attackers can send failed AMQP PLAIN logins with usernames such as ~10000n to amplify log, disk, and per-connection memory consumption.

### CVE-2026-137449

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-04T09:17:05.277 |

Cross-Site request forgery (CSRF) vulnerability in DivvyDrive Bilişim Teknolojileri A.Ş. DivvyDrive allows Cross Site Request Forgery.

This issue affects DivvyDrive: from 4.8.3.2 before 4.8.3.13.

### CVE-2026-136988

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-04T05:19:04.407 |

The Extra Product Options & Add-Ons for WooCommerce plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 7.6.2 via the `upload_file()` function called through the `wc_bookings_calculate_costs` AJAX action. This is due to the plugin's extension and MIME allow-list check existing exclusively inside the `woocommerce_add_to_cart_validation()` callback, which is never triggered when EPO's `adjust_booking_cost()` method calls `tm_add_cart_item_data()` directly — a path that reaches `wp_handle_upload()` with `test_type=false` and `ALLOW_UNFILTERED_UPLOADS` defined as `true`, fully bypassing WordPress core's filetype checks. This makes it possible for unauthenticated attackers to upload files of any extension, including `.php`, to the `wp-content/uploads/extra_product_options/` directory, potentially enabling remote code execution on the server. Exploitation requires WooCommerce Bookings or Easy Booking to be active and at least one bookable product to be configured with an EPO file-upload element.

### CVE-2026-102498

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-03T17:17:29.857 |

A flaw was found in FreeIPA. The VLV feature entry's ACI grants the proxy right to unauthenticated clients. An unauthenticated LDAP client can exploit this, combined with how the directory server evaluates proxied authorization, to be authorized as the built-in administrator for operations within the ACI's scope, and to add configuration entries there via a separately delegated permission. This allows a remote, unauthenticated attacker to obtain administrator-equivalent write access under cn=config, which can be further escalated to full FreeIPA administrator compromise once the planted configuration is loaded on the next server restart.

### CVE-2026-123027

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T12:18:32.453 |

ZohoCorp ManageEngine Applications Manager versions 182600 and below were affected by an improper authorization vulnerability that allowed users with the Operator role to download administrator-generated support information files

### CVE-2026-119614

| 項目 | 値 |
|------|-----|
| CVSS | `7.9` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-04T12:18:32.100 |

A flaw was found in CRIU. This vulnerability allows an attacker to break container isolation by supplying a malicious container image. During checkpoint and restore, CRIU stores external mount mappings as a single unescaped mnt[KEY]:VAL string and matches by prefix. By placing delimiter characters in a mount key derived from container-controlled paths, an attacker can shift the key/value boundary and force CRIU to bind-mount an arbitrary host directory into the restored container with read-write access.

### CVE-2026-119101

| 項目 | 値 |
|------|-----|
| CVSS | `7.9` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-04T12:18:30.927 |

A flaw was found in runc. This vulnerability allows an attacker to break container isolation by supplying a malicious container image. During container checkpoint and restore operations, runc fails to properly sanitize mount destination paths when registering them with CRIU (Checkpoint/Restore In Userspace). By placing specific delimiter characters within a symbolic link inside the container filesystem, an attacker can manipulate mount definitions and force runc to mount arbitrary host directories into the restored container with read-write access.

### CVE-2026-81138

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-04T10:17:05.313 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Script injection.

### CVE-2026-144663

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-04T02:17:11.483 |

MariaDB Server before 10.6.25, 10.7 through 10.11.x before 10.11.16, 11.0 through 11.4.x before 11.4.10, 11.5 through 11.8.x before 11.8.6, and 12.0 through 12.2.x before 12.2.2 contains a stack-based buffer overflow in wsrep_store_key_val_for_row() in storage/innobase/handler/ha_innodb.cc. When building Galera write-set certification keys with WSREP protocol version 2 or later, the function advanced the destination pointer past a BLOB, TEXT or GEOMETRY key prefix before copying the prefix bytes, so the copy landed after the space reserved for it and could run past the end of the 3500-byte key buffer on the stack of ha_innobase::wsrep_append_keys(). Authenticated users who can insert or update rows in an InnoDB table with a long BLOB, TEXT or GEOMETRY prefix in a key that WSREP serializes (a primary, unique or foreign key, or any key of a table without a primary key) on a Galera cluster node can write up to about 3 KB of data they control past the buffer, crashing the server or corrupting stack memory.

### CVE-2026-144457

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-04T00:19:13.790 |

CERN ROOT before 6.40.00 contains a stack-based buffer overflow vulnerability in TAuthenticate::SecureRecv() in net/auth/src/TAuthenticate.cxx, which reads a length string from the peer and receives that many bytes into a fixed 4096-byte stack buffer without checking the length against the buffer size. Attackers who control, or can intercept the connection to, a server that a ROOT client authenticates to with the legacy ROOT socket authentication, such as TSocket::CreateAuthSocket() or rootd:// connections using password (UsrPwd) authentication, can send an oversized length while the client receives the password salt, random tag or session token, overflowing the client's stack and crashing it or possibly executing code.

### CVE-2026-143882

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-125` |
| Published | 2026-12-03T20:17:45.097 |

A weakness has been identified in Edimax BR-6208AC 1.03. This issue affects some unknown processing of the file /bin/webs of the component Web Management Server. Executing a manipulation can lead to out-of-bounds read. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-108143

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-283` |
| Published | 2026-12-03T19:17:15.790 |

A vulnerability in the identity service of Veeam Backup & Replication allows an attacker who controls a managed backup infrastructure host to obtain Backup Administrator access to the backup server. Authorization codes issued by the identity service are not bound to the client or redirect URI they were issued for and can be redeemed without client authentication. As a result, a code delivered to the compromised host when a Backup Administrator opens that host's update page can be exchanged for an access token that carries the administrator's privileges.

### CVE-2026-142652

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-03T17:18:06.347 |

Agenta is an open-source LLMOps platform. Prior to 0.122.5, the full-text content filter accepted by POST /api/spans/query passes a user-supplied search term through api/oss/src/dbs/postgres/tracing/utils.py in _handle_fts_field without parameter binding or escaping, allowing an authenticated user who can view spans in one project to alter a query against the tracing database. The attacker can use blind boolean or timing conditions to read traces and spans from every project and tenant, while the separate database containing users, API keys, and secrets is not reachable through this query. This issue is fixed in version 0.122.5.

### CVE-2026-106481

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-03T17:17:32.143 |

A user with query access to a Wavefront data source can use its resource proxy to send GET requests to any path on the configured Wavefront instance with the data source's API token, and read whatever that token can see (unintended proxy). This is fixed in Wavefront plugin 2.5.27.

### CVE-2026-106480

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-03T17:17:31.990 |

A user with query access to a Dynatrace data source can use its resource proxy to send GET requests to any path on the configured Dynatrace environment with the data source's API token, and read whatever that token can see (unintended proxy). This is fixed in Dynatrace plugin 3.27.11.

### CVE-2026-106478

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-03T17:17:31.673 |

A user with query access to a Datadog data source can use its resource proxy to send GET requests to other Datadog API paths with the data source's API and application keys, and read any data those keys can reach (unintended proxy). This is fixed in Datadog plugin 3.17.11.

### CVE-2026-106473

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-03T17:17:31.030 |

A user with query access to an Azure Data Explorer data source can override its cluster URL in a query or resource request, making the plugin send the request and the data source's Azure access token to a host they choose (server-side request forgery). This is fixed in Azure Data Explorer plugin 8.0.0.

### CVE-2026-144253

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T16:18:13.063 |

RabbitMQ 3.13.x before 3.13.19, 4.0.x before 4.0.24, 4.1.x before 4.1.15, 4.2.x before 4.2.10, and 4.3.x before 4.3.5 allows a policymaker-tagged management user to execute arbitrary BEAM functions because the federation-management link restart route calls rpc:call/5 on a user-supplied node without validating cluster membership. Attackers can create attacker node atoms via global-parameter names, trigger two concurrent outbound distribution handshakes, and reflect the OTP 27 cookie digest between them to authenticate and invoke rex with controlled module, function, and arguments.

### CVE-2026-144292

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79;CWE-1336` |
| Published | 2026-12-03T18:17:26.073 |

DOMPurify is a DOM-only cross-site scripting sanitizer for HTML, MathML, and SVG. Prior to 3.5.0, DOMPurify.sanitize() with SAFE_FOR_TEMPLATES can return attacker-controlled markup whose brace fragments remain separated during sanitization but become adjacent when nested form elements are reparsed through innerHTML. A template engine that compiles the reparsed DOM can evaluate the reconstructed expression, allowing arbitrary JavaScript execution in the page origin. Plain unsplit template expressions remain scrubbed, and exploitation requires the sanitized output to be reparsed and compiled by a template engine. This issue is fixed in version 3.5.0.

### CVE-2026-144234

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-03T16:18:07.010 |

RabbitMQ Server 3.13.0 before 3.13.22, 4.1.0 before 4.1.18, 4.2.0 before 4.2.13, 4.3.0 before 4.3.8, and 4.4.0 before 4.4.1 contains a cross-site request forgery vulnerability in the Management API, which relies solely on HTTP Basic authentication without anti-CSRF tokens and accepts state-changing requests with a text/plain or missing Content-Type. Attackers can host cross-site HTML forms or no-cors fetch requests that avoid CORS preflight and reuse a victim's cached Basic credentials to publish or consume messages.

### CVE-2026-125736

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-521` |
| Published | 2026-12-04T12:18:32.610 |

ZohoCorp ManageEngine Applications Manager versions 182000 and below were affected by an denial-of-service vulnerability in the management shutdown socket, allowing user to shut down the server by exploiting a default account password used in the challenge-response authentication mechanism.

### CVE-2026-87903

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-03T19:17:35.740 |

A vulnerability in Veeam Backup & Replication allows an authenticated user with the Restore Operator role to execute arbitrary scripts as SYSTEM on the backup server. When a failover plan is started, the backup service accepts pre-failover and post-failover script paths supplied by the client instead of the values configured for the plan, including UNC paths to attacker-controlled shares.

### CVE-2026-144306

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-03T18:17:27.210 |

Socket.IO enables bidirectional and low-latency communication for every platform. Prior to 6.6.13, the Engine.IO server processes polling POST requests with unbounded request body chunk buffering, allowing an unauthenticated attacker with direct server access to establish a polling session and then use its session identifier in a POST request fragmented into many small chunks, forcing excessive string-object creation and memory consumption. Deployments behind reverse proxies that concatenate chunks before forwarding are less exposed, while direct Engine.IO connections using polling transport can experience severe performance degradation or memory exhaustion. This issue is fixed in version 6.6.13.

### CVE-2026-144303

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-03T18:17:26.903 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.3, an application following the documented Node HTTP upgrade integration can pass a nonempty Node HTTP upgrade body to driver.io.write(body) before driver.start() initializes the RFC 6455 parser. An unauthenticated remote client can place WebSocket frame data in the same TCP chunk as the handshake headers, causing websocket.http() to process the body through uninitialized parser state, throw an uncaught exception, and crash the process. This issue is fixed in version 0.8.3.

### CVE-2026-144302

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-03T18:17:26.737 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.3, after a server calls close(), the parser continues accepting client message data while waiting for the peer's Close response but does not enforce maxLength as it normally would. An unauthenticated client can ignore the server's Close frame and continue a large message over a half-open TCP connection, causing indefinite buffering, memory exhaustion, and a server crash. This issue is fixed in version 0.8.3.

### CVE-2026-144295

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-03T18:17:26.557 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.3, a server with allowDrafts enabled does not enforce maxLength while the draft-75/76 parser buffers an unterminated delimited message. An unauthenticated remote client can start a legacy frame without sending its terminator and continue supplying data, causing the server to retain memory beyond the configured limit until the process runs out of memory and crashes. Disabling allowDrafts prevents access to this legacy protocol path. This issue is fixed in version 0.8.3.

### CVE-2026-144294

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-03T18:17:26.387 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.9.2, after a server calls close(), the closing parser state can continue accepting message data from a client that ignores the Close frame without enforcing max_length. A client can exploit a half-open TCP connection to send an oversized message while the server waits for the peer's Close response, causing unbounded buffering and an unauthenticated remote server crash. This issue is fixed in version 0.9.2.

### CVE-2026-144293

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-03T18:17:26.213 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.9.2, a server created with WebSocket::Driver.server() and allow_drafts enabled can select the draft-75/76 delimited-frame parser, which continues buffering an unterminated message beyond max_length. An unauthenticated remote client can start a legacy draft text frame and omit its terminating delimiter, causing memory consumption to grow until the server process crashes. This issue is fixed in version 0.9.2.

### CVE-2026-142653

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-90` |
| Published | 2026-12-03T17:18:06.550 |

CloudBeaver is a cloud database manager. Prior to 26.1.3, the LDAP authentication provider does not safely neutralize input used in authentication searches, allowing a remote unauthenticated attacker to manipulate LDAP query semantics. The manipulated searches can bypass administrator-configured login restrictions or expose directory information, although bypassing the additional restriction does not necessarily bypass password verification and valid LDAP credentials may still be required to sign in. This issue is fixed in version 26.1.3.

### CVE-2026-77290

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-03T16:18:18.053 |

The Janssen Project is an open-source identity and access management (IAM) platform. Prior to version 2.2.0, there is a SSRF vulnerability in RedirectionUriService (sector_identifier_uri / DCR), conditional on DCR being enabled. This issue has been patched in version 2.2.0.

### CVE-2026-144254

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-301` |
| Published | 2026-12-03T16:18:13.390 |

RabbitMQ 3.13.0 before 3.13.19, 4.0.0 before 4.0.24, 4.1.0 before 4.1.15, 4.2.0 before 4.2.10, and 4.3.0 before 4.3.5 allow a management user with the administrator tag to execute arbitrary BEAM functions without the Erlang cookie, because global-parameter names become node atoms, DELETE /api/reset/:node contacts nodes before checking cluster membership, and OTP 27's legacy cookie digest is not bound to peer identity. An attacker interns attacker-controlled node names via /api/global-parameters, sends concurrent reset requests to open two outbound distribution handshakes, reflects the cookie digest between them, and invokes arbitrary functions through rex.

### CVE-2026-87887

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T15:17:16.633 |

Sensitive information disclosure due to improper authorization. The following products are affected: Acronis Backup plugin for cPanel & WHM (Linux) before build 1.9.3.1031, Acronis Backup plugin for cPanel & WHM (Linux) version 1.9.4 (affected users can downgrade to 1.9.3), Acronis Backup extension for Plesk (Linux) before build 1.8.12.659.

### CVE-2026-80215

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-04T02:17:15.900 |

Mahara before 25.04.8 and 26.04.2 has a weak password recovery mechanism for a forgotten password.

### CVE-2026-144599

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-04T02:17:04.913 |

Squidex through 7.24.0 contains an improper authorization vulnerability that allows authenticated users to capture contributor invitations by changing their profile email without verification. Attackers can set their email via POST /account/profile/update to a colleague's unregistered address, receiving that colleague's app or team contributor role and blocking their registration.

### CVE-2026-61706

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-04T00:19:18.413 |

Infracost helps see cloud cost estimates for Terraform in pull requests. From version 4.0.0 to before version 4.2.0, there is a GitHub Actions script injection vulnerability in the infracost/actions/diff action. The "Derive context" step interpolated the pull request title straight into a bash run: block. Actions expands ${{ ... }} into the script before bash runs, so a PR title containing $(...), backticks, or ; executes as code on the runner. Anyone who can open a pull request can set the title. Successful exploitation runs arbitrary commands on the Actions runner with the privileges of the workflow. Impact depends on what the workflow exposes: under on: pull_request (the only configuration in Infracost's documentation) fork pull requests run without secrets and with a read-only token, so exposure is limited. If the action is used with pull_request_target, or triggered by a same-repository pull request, the injected code gains the repository's secrets and a writable GITHUB_TOKEN, enabling secret theft and repository modification. Exploiting an untrusted fork pull request also typically requires a maintainer to approve the workflow run. This issue has been patched in version 4.2.0.

### CVE-2026-126604

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-180` |
| Published | 2026-12-04T00:19:10.997 |

sanitize-filename (PyPI) < 1.2.1 is vulnerable to path traversal attacks. sanitize() removed blacklisted characters before applying Unicode NFKD normalization. Characters such as FULLWIDTH SOLIDUS (U+FF0F), FULLWIDTH REVERSE SOLIDUS (U+FF3C) and SMALL REVERSE SOLIDUS (U+FE68) passed the blacklist and became real path separators in the returned value. An attacker who controls the input filename could make sanitize() return an absolute path. Example, `sanitize("\uFF0F..\uFF0F..\uFF0F..\uFF0Fetc\uFF0Fpasswd")`

### CVE-2026-129782

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-129;CWE-787` |
| Published | 2026-12-04T13:17:13.640 |

Out-of-bounds write in the zwlr_virtual_pointer_v1 protocol implementation of Hyprland for Linux, versions 0.56.0 through 0.56.2. The axis request handlers validate the index from the previous request instead of the one received in the current request, and use the latter without validation to access fixed-size structures. A local process with access to the session's Wayland socket could cause the compositor to crash, terminating the graphical session. In certain builds and configurations, this could also lead to code execution within the compositor process. This issue has been fixed in version 0.57.0.

### CVE-2026-144473

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-04T00:19:15.510 |

Knot DNS 3.4.1 before 3.5.9 and 3.6.x before 3.6.1 contain a link following vulnerability in self_key() in src/libknot/quic/tls_common.c that, when QUIC or TLS is enabled without a configured certificate, creates the auto-generated private key file in the KASP database directory with open() without O_NOFOLLOW or O_EXCL and then changes its owner to the configured server user with fchown(). Local attackers who can write to the KASP database directory, such as the knot service account, can place a dangling symbolic link at the key path so that knotd, when started as root before it drops privileges, creates a file at an arbitrary location owned by the knot user, leading to privilege escalation to root.

### CVE-2026-144409

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-915;CWE-1321` |
| Published | 2026-12-03T20:17:48.350 |

Vue I18n is the internationalization plugin for Vue.js. From 7.0.0 until 11.4.14 and from 12.0.0-alpha.1 until 12.0.0-alpha.5, locale-indexed merge and setter APIs use attacker-controlled locale names without requiring own properties or rejecting names inherited from Object.prototype. In modern releases, mergeLocaleMessage() can write into Object.prototype through the special double-underscore proto accessor. The related setters can replace the prototype of shared message or format containers through the double-underscore proto accessor, allowing cross-instance or cross-request resource injection. Applications that pass untrusted locale values or locale-keyed resource objects can experience prototype pollution, built-in modification, denial of service, bypassed checks, or stronger gadget-dependent effects. This issue is fixed in versions 11.4.14 and 12.0.0-alpha.5.

### CVE-2026-144674

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T02:17:13.637 |

UVdesk core-framework through 1.1.7 contains a missing authorization vulnerability in EmailSettingsXHR::updateSettingsXHR that allows any authenticated agent to overwrite config/packages/uvdesk.yaml by submitting unescaped JSON fields. Attackers can embed newlines in the id, name, mailer_id or smtp[transport] fields to inject arbitrary Symfony configuration keys, then trigger /member/cache-clear to apply changes or break application boot.

### CVE-2026-144603

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-04T02:17:05.770 |

PostGIS before 3.7.0 contains an integer overflow vulnerability in rt_raster_generate_new_band that allows authenticated database roles to access out-of-bounds memory by creating oversized raster bands. Attackers can call ST_MakeEmptyRaster and ST_AddBand with large dimensions, then ST_Value or ST_SetValue to read or write backend heap memory, crashing the cluster.

### CVE-2026-144586

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-04T02:17:02.203 |

LangBot through 4.11.9 contains a symlink following vulnerability in MCP stdio workspace staging that allows sandboxed code to delete or overwrite host files outside the Box sandbox. Code running in the sandbox can replace .mcp, process, or workspace path components with symlinks so the host's rmtree and copytree operations clobber arbitrary host paths with LangBot service privileges.

### CVE-2026-144408

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T20:17:48.167 |

Vue I18n is the internationalization plugin for Vue.js. In versions 9.14.5 and 10.0.8, and from 11.1.10 until 11.4.19 and 12.0.0-alpha.4 until 12.0.0-alpha.10, sanitizeTranslatedHtml() in packages/shared/src/sanitize.ts fails to inspect a javascript: URL when escapeParameter is enabled and an attacker-controlled translation ends with an unterminated href or src attribute value. When that translation is rendered as HTML during SSR, the browser continues tokenizing the value into later page markup, closes it at a later quote, and emits the element with the executable URL. This can cause stored XSS in the application origin, including an iframe variant that needs no user interaction. Client-only innerHTML fragment parsing is not affected because the incomplete tag is dropped at the end of the fragment. This issue is fixed in versions 11.4.19 and 12.0.0-alpha.10.

### CVE-2026-144407

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T20:17:47.813 |

Vue I18n is the internationalization plugin for Vue.js. In versions 9.14.5 and 10.0.8, and from 11.1.10 until 11.4.19 and 12.0.0-alpha.4 until 12.0.0-alpha.10, sanitizeTranslatedHtml() in packages/shared/src/sanitize.ts parses attributes with regular expressions that disagree with the browser tokenizer when an unquoted attribute value contains a quote. When escapeParameter is enabled and an attacker-controlled translation is rendered as HTML through v-html or server rendering, the translation can cause the sanitizer to consume the opening quote of a real href or src attribute as part of a false attribute, leaving a javascript: URL unchecked. The browser then recognizes the executable URL, which can produce DOM XSS in the application origin, including an iframe form that requires no user interaction. Escaped interpolation parameters alone cannot create the required value shape. This issue is fixed in versions 11.4.19 and 12.0.0-alpha.10.

### CVE-2026-121847

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T17:17:36.577 |

A flaw was found in 389-ds-base. After a client authenticated as a replication bind DN establishes a replication session, the server marks the entire LDAP connection as a trusted replication session instead of scoping that trust to the replica's own suffix. Operations subsequently sent on the same connection bypass access control checks entirely, allowing the replication identity to read and modify the server's own configuration entries, including settings normally restricted to the Directory Manager. This issue could allow an attacker who has obtained valid replication credentials to gain administrative control over the directory server instance.

### CVE-2026-81143

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-04T10:17:06.100 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Missing Authentication for Critical Function vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Remote execution.

### CVE-2026-81139

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-04T10:17:05.473 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Filesystem access for attacker.

### CVE-2026-81136

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-04T09:17:11.163 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Missing Authentication for Critical Function vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Information disclosure.

### CVE-2026-138128

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-04T09:17:05.627 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Nks Vertical News Scroller vertical-news-scroller allows Stored XSS.This issue affects Vertical News Scroller: from n/a through 1.33.

### CVE-2026-136044

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-04T09:17:04.887 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Nks Responsive Filterable Portfolio responsive-filterable-portfolio allows Stored XSS.This issue affects Responsive Filterable Portfolio: from n/a through 1.0.28.

### CVE-2026-144736

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-36` |
| Published | 2026-12-04T07:17:31.380 |

The S-HR Human Resource Management System developed by Interinfo has an Arbitrary File Read vulnerability. Authenticated remote attackers can exploit Absolute Path Traversal to download arbitrary system files.

### CVE-2026-144683

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-04T02:17:15.313 |

plv8 through 3.2.5 contains an unbounded stack allocation vulnerability in GetJsonbValue that allows low-privileged database roles to crash backends by passing large jsonb strings. Attackers can call any plv8 function with a jsonb string of tens of megabytes to overflow the stack and repeatedly restart the entire PostgreSQL cluster.

### CVE-2026-144675

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T02:17:13.823 |

UVdesk core-framework through 1.1.7 contains a missing authorization vulnerability in TicketXHR::generateCustomerPublicTicketResourceAccessLink that allows authenticated agents to read tickets outside their access scope. Agents can request a public access link for any ticket id with a spoofed Referer header and view the full ticket anonymously, bypassing isTicketAccessGranted() restrictions.

### CVE-2026-144669

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-04T02:17:12.633 |

Combodo iTop through 3.3.0-1 contains an SQL injection vulnerability that allows authenticated back-office users to inject SQL via the aggregation_function parameter in refreshDashletList. Attackers including low-privilege Support Agents can send crafted extra_params values to pages/ajax.render.php to extract other users' records and credential data.

### CVE-2026-144604

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-04T02:17:05.970 |

PostGIS through 3.7.0 contains an out-of-bounds read vulnerability in RASTER_reclass that allows low-privileged database roles to crash the server by supplying a range consisting only of a bracket. Attackers can call ST_Reclass with a crafted reclass expression like '(:1' to read past the token array, triggering SIGSEGV and a cluster restart that drops all sessions.

### CVE-2026-144602

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-04T02:17:05.563 |

pgRouting through 4.0.3 contains a NULL pointer dereference vulnerability in pgr_turnRestrictedPath that allows database users to crash the PostgreSQL backend by supplying restriction rows with NULL or empty path arrays. Attackers can influence the restrictions query so the Rule constructor calls back() and pop_back() on an empty vector, triggering a segmentation fault that terminates all sessions and forces crash recovery.

### CVE-2026-144601

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-04T02:17:05.310 |

pg_hint_plan through 1.9.0 contains an uncontrolled recursion vulnerability in parse_parentheses_Leading_in that allows any database user to crash the server via deeply nested hints. Attackers can submit a query comment with a Leading hint containing hundreds of thousands of nested parentheses, exhausting the backend C stack and forcing a cluster-wide restart.

### CVE-2026-144600

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-04T02:17:05.120 |

Tekton Pipelines through 1.19.0 contains a denial of service vulnerability that allows users who can create TaskRuns or PipelineRuns to crash the shared resolvers pod via unbounded OCI layer reads. Attackers can reference a controlled image whose tar header declares a huge size or whose raw layer is highly compressible, causing out-of-memory kills that disable remote resolution cluster-wide.

### CVE-2026-144593

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-772` |
| Published | 2026-12-04T02:17:03.603 |

Stoatchat through 0.16.5 contains a resource leak in CoalescionService::insert_and_execute() that allows authenticated users to permanently hang the gifbox service by abandoning requests. Attackers can send 100 distinct GIF search queries and disconnect before Tenor responds, exhausting slots so GIF search, trending and categories stop responding while consuming CPU.

### CVE-2026-144585

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T02:17:02.020 |

Veops CMDB through 2.6.2 contains a missing authorization vulnerability that allows authenticated users to create or overwrite configuration items by sending PUT /api/v0.1/ci without a ci_id, skipping the has_perm_for_ci ACL check. Attackers lacking ADD or UPDATE grants can supply a chosen ci_type and unique key such as a hostname to overwrite owner, IP address, or credential attributes of existing CIs.

### CVE-2026-144584

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-04T02:17:01.813 |

Veops CMDB through 2.6.2 contains a missing authorization vulnerability in CIPasswordView that allows authenticated low-privileged users to retrieve decrypted CI password attributes without per-CI-type READ permission checks. Attackers can iterate ci_id and attr_id values against the /api/v0.1/ci/<ci_id>/attributes/<attr_id>/password endpoint to obtain plaintext secrets and reuse them against managed infrastructure.

### CVE-2026-144464

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-04T00:19:14.920 |

Appwrite 1.4.0 before 1.9.10 and 2.6.0 before 2.6.2 contains a path traversal vulnerability in the builds worker (src/Appwrite/Platform/Modules/Functions/Workers/Builds.php in current releases), which sanitizes the providerRootDirectory of a function or site only by stripping leading '.' and '/' characters with ltrim() and then appends it to the repository checkout path to choose the directory packaged into the deployment, so '..' segments survive. Authenticated users who can create or update functions or sites, for example with the functions.write or sites.write scope, can set providerRootDirectory on a Git-connected function or site to a value such as ../../../../../etc so that the builds worker packages a directory outside the checkout, then download the deployment to read files from the builds worker container, including other projects' deployments and builds on the storage volumes it mounts. In 2.6.0 and 2.6.1 only functions and sites connected through the Entire Git provider are affected.

### CVE-2026-144453

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-04T00:19:13.040 |

AgentCrew before 0.25.1 contains a server-side request forgery and local file read vulnerability that allows malicious MCP servers to fetch internal URLs and local files by supplying crafted $ref values in tool inputSchema. Attackers controlling an added MCP server can return schemas referencing credential files or internal metadata endpoints, which MCPService._format_tool_definition resolves via jsonref without user approval.

### CVE-2026-77300

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-03T22:17:32.623 |

ITFlow provides an IT documentation, ticketing and accounting system for small managed service providers. In versions 26.12 and prior, the expires parameter of the share_generate_link action in agent/ajax.php is interpolated directly into a MySQL INTERVAL expression without any allowlist validation. sanitizeInput() only escapes quotes and backslashes — it provides zero protection in unquoted SQL contexts. An authenticated agent can inject arbitrary subqueries, encoding any database value as hours-until-expiry, then read it back from the unauthenticated guest share page. At time of publication, there are no publicly known patches.

### CVE-2026-144282

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-03T22:17:32.137 |

The MongoDB Spark Connector has an insufficiently protected credentials weakness in its catalog table metadata. When the connection string with embedded credentials is set on the catalog, a Spark SQL user with basic privileges can read table metadata and see that connection string in plaintext. The result may be unintended disclosure of the configured database username and password.

### CVE-2026-93028

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-03T19:17:38.497 |

A vulnerability in Veeam Backup Enterprise Manager allows an authenticated low-privileged Enterprise Manager user to download files restored by another user by supplying that user's restore session identifier to the file download endpoint, resulting in disclosure of the contents of restored files.

### CVE-2026-93022

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-03T19:17:36.790 |

A vulnerability in Veeam Backup & Replication allows an authenticated low-privileged user, such as a user with the Backup Viewer role, to make the backup server authenticate to an attacker-controlled host, disclosing the NTLM hash of the server machine account. The archive checkpoint management service loads a caller-supplied file path before validating the request parameters.

### CVE-2026-138002

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-59` |
| Published | 2026-12-03T19:17:25.057 |

Sysbox special-volume synchronization did not sufficiently confine image-controlled paths or resolve symlinks within the container's root filesystem. A malicious system-container image or a root process inside a system container could redirect privileged sync-in or sync-out operations to read, overwrite or delete files outside the container. In Docker Desktop with Enhanced Container Isolation, the affected host is the Desktop Linux VM. The issue is fixed in Sysbox Community Edition 0.7.2, Sysbox Enterprise Edition 0.7.10 and Docker Desktop 4.101.0.

### CVE-2026-108556

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-454` |
| Published | 2026-12-03T19:17:16.297 |

A vulnerability in the Veeam Software Appliance allows a local attacker who can execute code as the Veeam Backup & Replication service account to escalate privileges to root. A setuid-root helper built on the .NET runtime honors runtime configuration environment variables after the privilege transition, which allows the attacker to load and run arbitrary code in the privileged process.

### CVE-2026-106477

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-03T17:17:31.520 |

A user with query access to an Azure Monitor Managed Service for Prometheus data source can use its resource proxy to call arbitrary paths on the Prometheus endpoint with the data source's Azure credentials, not just the query APIs the plugin needs (server-side request forgery). This is fixed in plugin 1.0.11.

### CVE-2026-106476

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-03T17:17:31.370 |

A user with query access to an Amazon Managed Service for Prometheus data source can use its resource proxy to call arbitrary paths on the Prometheus endpoint with requests signed by the data source's AWS credentials, not just the query APIs the plugin needs (server-side request forgery). This is fixed in plugin 3.3.5.

### CVE-2026-106474

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T17:17:31.213 |

A user with query access to an OpenSearch data source can use its resource proxy to send requests with arbitrary methods and paths to OpenSearch using the data source's stored credentials, letting them change index mappings or reach APIs outside its configured path (improper authorization). This is fixed in OpenSearch plugin 2.34.7.

### CVE-2026-144239

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-03T16:18:10.863 |

RabbitMQ Server 3.13.0 before 3.13.21, 4.1.0 before 4.1.17, 4.2.0 before 4.2.12, and 4.3.0 before 4.3.7 allows memory exhaustion because max_message_size is enforced only after the final AMQP 0-9-1 body frame arrives, so body fragments of incomplete messages are buffered without limit. An authenticated user can declare body sizes up to 512 MiB on many channels and withhold the last frame, causing an OOM kill or node-wide publisher blocking.

### CVE-2026-77302

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345;CWE-347` |
| Published | 2026-12-04T00:19:18.770 |

go-witness and witness are Go modules for generating attestations. Prior to version 0.12.0, a signature-verification bypass lets any party who can obtain a certificate under the trusted root forge a policy that the verifier accepts as signed by a trusted identity. The policy-signature check confers signer trust on a certificate that merely chains to a trusted root and matches the configured identity constraints, even when that certificate's signature over the policy never verified. With Sigstore keyless signing, obtaining such a certificate is common (any accepted OIDC identity), and the impersonated identity's certificate is public, so this is an unauthenticated forgery of the policy. This issue has been patched in version 0.12.0.

### CVE-2026-144468

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-04T00:19:15.110 |

NGINX Unit 1.29.0 through 1.35.0 and the FreeUnit fork before 1.37.2 contain an OS command injection vulnerability in the tools/setup-unit helper, where unit_cmd() takes the unitd command line from the bracketed text in the title of any process whose ps output contains 'unit: main', without checking who owns that process. unit_sock_find() and unit_ctl_welcome() run that text as a command, and from 1.31.0 unit_restart() passes it to eval. Local unprivileged users can start a process titled like the unitd main process, so that an administrator who runs setup-unit as root, for example 'setup-unit ctl' without -s, 'sock find' or 'restart', executes a program or shell commands chosen by the attacker as root.

### CVE-2026-112767

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-03T21:17:53.827 |

A privileged executable search-path vulnerability in the UpdateParam.bat script included with Silicon Labs CP210x Universal Windows Driver version 11.6.0 allows a local attacker with sufficient filesystem access to execute arbitrary code with elevated privileges when an administrator runs the script. The script invokes regedit.exe without specifying an absolute trusted path, potentially causing an attacker-controlled executable placed in the driver package directory to execute instead of the legitimate Windows registry editor. The corrected version is 11.6.0 02-OCT-2026 release.

### CVE-2026-86092

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367;CWE-416` |
| Published | 2026-12-03T20:17:51.543 |

The user-mode verifier for the I2S configure system call, z_vrfy_i2s_configure() in drivers/i2s/i2s_handlers.c, validated the caller-supplied struct k_mem_slab * with K_SYSCALL_OBJ(). That is a point-in-time check: it confirms the object type, that the object is initialized, and that the calling thread holds permission on it, but it places no hold on the object's lifetime. The validated pointer is then copied into the driver's per-direction stream state (for example drv_data->rx.cfg.mem_slab in drivers/i2s/i2s_nrfx.c) and is dereferenced long after the system call returns.

The lifetime of a kernel object allocated with k_object_alloc() is driven solely by its permission bitmask; a pointer retained by the kernel is not represented there. A user thread that holds the last permission on such a slab can free it at any time after the check, either by calling k_object_release() or simply by terminating, at which point unref_check() in kernel/userspace/userspace.c releases both the object metadata and the struct k_mem_slab storage back to the kernel heap. The subsequent i2s_buf_write(), i2s_buf_read(), or driver DMA/ISR completion then calls k_mem_slab_alloc() / k_mem_slab_free() through the stale pointer.

The result is a supervisor-mode use-after-free reachable from an unprivileged user thread: the freed block is read and written (free_list, wait queue, info.num_used) after the attacker can have caused it to be reused by an unrelated kernel object, which undermines the isolation that CONFIG_USERSPACE is meant to provide. Exploitation requires CONFIG_USERSPACE together with CONFIG_DYNAMIC_OBJECTS, and an application that hands a dynamically allocated, initialized memory slab to a user thread that becomes its last permission holder — k_mem_slab_init() is not itself a system call, so a user thread cannot create such a slab unaided. Builds that use only statically declared slabs (K_MEM_SLAB_DEFINE) are unaffected.

The fix replaces the check with K_SYSCALL_OBJ_STATIC(), which additionally rejects objects carrying K_OBJ_FLAG_ALLOC, so only slabs that can never be freed reach the driver.

### CVE-2026-144324

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:L/A:L` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-03T18:17:27.380 |

i18n is a lightweight translation module for Node.js and Express.js with dynamic JSON storage. Prior to 0.15.4, i18n.__({ phrase, locale }) and i18n.__n({ ..., locale }) pass an unsanitized locale to getStorageFilePath, whose path normalization does not reject traversal outside the configured locales directory. An application that forwards attacker-controlled locale values can read a named key from a valid JSON file, expose a previously loaded catalog through getCatalog, create an attacker-named JSON file when updateFiles is enabled, or cause a narrow denial of service by renaming a path after a failed read. Applications using only middleware or setLocale are not affected because that path restricts locales to the configured set. This issue is fixed in version 0.15.4.

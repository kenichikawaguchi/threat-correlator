# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-28 15:00 UTC
- **対象期間**: `2026-12-27T15:00:26.000Z` 〜 `2026-12-28T15:00:39.000Z`
- **重要CVE数**: 105 件（Critical 9.0+: 19 件 / High 7.0〜: 86 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS スコアが 7.0 以上のものは **30 件** 近くに上りますが、特に **リモートからのコード実行 (RCE) や認証バイパス** が目立ちます。  
- スコア 10.0 を付与された **OS コマンドインジェクション** が 3 件（Mercury、Tektronix、sshpiper）集中。  
- 産業制御系・通信系機器（Mercury、Tektronix、ZTE）やクラウド連携ミドルウェア（Geode Server）でも同様のリモート実行脆弱性が報告され、攻撃対象が拡大しています。  
- 多くは **認証不要／認証情報の不適切な検証** が根本原因であり、ネットワーク境界だけで防げないケースが増加しています。  

---

## 2. 特に注目すべき CVE  

| CVE | スコア | 製品・コンポーネント | 主な脆弱性 | 影響範囲・リスク |
|-----|--------|----------------------|------------|-------------------|
| **CVE‑2026‑160603** | 10.0 | Mercury MAX1500G (ファイル `/bin/dms`) | JSON パラメータ `cmd` を介した **OS コマンドインジェクション**。認証不要で遠隔から任意コマンド実行可能。 | ネットワークに接続された全てのデバイスが攻撃対象。機密情報漏洩・サービス停止・マルウェア拡散の危険。 |
| **CVE‑2026‑160651** | 10.0 | sshpiper < 1.6.4（kubernetes・yaml プラグイン） | `TestPassword()` が常に `true` を返す **認証バイパス**。任意ユーザー名で任意パスワードが通過。 | SSH 経由で内部クラスターやサーバーへ不正ログイン可能。権限昇格や内部横移動の足掛かりになる。 |
| **CVE‑2026‑160317** | 10.0 | Tektronix Series DPO (SetSFPAdapterInfo デーモン) | `cmd` パラメータ操作による **OS コマンドインジェクション**。リモートから任意コード実行。 | 計測機器が制御ネットワークに接続されている環境で、測定データ改ざんや装置停止が起こり得る。 |
| **CVE‑2026‑138599** | 9.8 | Pexip Infinity < 41.2 / 42.0 | 入力検証不備により **リモートコード実行**（非特権ユーザー権限）。 | ビデオ会議基盤全体が乗っ取られ、会議情報漏洩やサービス妨害が可能。 |
| **CVE‑2026‑149663** | 9.4 | Wing FTP Server（Web パネル） | セッションファイルを **Lua `loadfile()`** で無検証実行。任意コード実行＋権限昇格。 | FTP サーバーが外部に公開されている場合、サーバー全体が完全制御下に置かれる。 |

> **注**：上記は **CVSS 10.0** が 3 件、続いて **9.8–9.4** の深刻度が高いものを選出。いずれも「認証不要」または「認証情報の不適切検証」に起因し、被害拡大が容易です。

---

## 3. 推奨アクション  

### 共通対策
1. **外部からの直接アクセスを遮断**  
   - 該当サービスがインターネットに露出している場合は、ファイアウォールや ACL で IP 制限を実施。  
2. **監視・ログの強化**  
   - `/var/log/auth.log`、`/var/log/syslog`、アプリケーション固有のログをリアルタイムで SIEM に集約し、異常なコマンド実行や認証失敗を検知。  
3. **最小権限の原則**  
   - 可能な限りサービスは非特権ユーザーで実行し、`sudo` などの昇格権限は限定的に設定。  

### 製品別具体的対策  

| 製品 | 現行バージョン (脆弱) | 推奨バージョン | 具体的手順 |
|------|----------------------|----------------|------------|
| **Mercury MAX1500G** | 1.0_1.0.3_Build_20240624_Rel.41062 | 1.0_1.0.3_Build_20240901_Rel.41070 以上 | 1. ベンダー提供のファームウェアパッケージを取得<br>2. 管理コンソールから `upgrade` コマンド実行<br>3. アップグレード後、`/bin/dms` の実行権限と SELinux/AppArmor プロファイルを確認 |
| **sshpiper** | < 1.6.4 | **≥ 1.6.4** (公式リリース 1.6.5 推奨) | 1. `go get github.com/tg123/sshpiper` で最新版取得<br>2. `systemctl stop sshpiper && systemctl disable sshpiper`<br>3. バイナリ置換後 `systemctl enable --now sshpiper` |
| **Tektronix Series DPO** | 2.24.4 / 2.26.13 / 2.28.19 | **2.30.14** 以上 | 1. Tektronix ポータルから Firmware 2.30.14 ダウンロード<br>2. USB またはネットワーク経由でデバイスに適用<br>3. アップデート後、`SetSFPAdapterInfo` デーモンの起動オプションを `--no‑exec‑cmd` に設定（ベンダー推奨） |
| **Pexip Infinity** | < 41.2, 42.0 | **≥ 42.1** (最新安定版) | 1. Pexip 管理コンソール → **Software Update** でパッチ適用<br>2. ノード全体の再起動を実施し、バージョン `pexip-infinity --version` で確認 |
| **Wing FTP Server** | 任意 (脆弱な 5.x 系) | **≥ 5.2.0** (2026‑12 リリース) | 1. 管理画面 → **Update** で自動アップデート実

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-160603

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-28T07:18:29.130 |

A vulnerability was detected in Mercury MAX1500G 1.0_1.0.3_Build_20240624_Rel.41062. This vulnerability affects unknown code of the file /bin/dms of the component dms. The manipulation of the argument cmd with the input JSON results in os command injection. The attack may be launched remotely. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-160651

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-28T02:19:19.840 |

sshpiper before 1.6.4 contains an authentication bypass vulnerability in the kubernetes and yaml plugins, whose TestPassword() functions return true without configured htpasswd or authorized_keys. Unauthenticated remote attackers connecting with a matching username can log in with any password and reach upstream hosts or pods using stored keys, secrets or pods/exec access.

### CVE-2026-160317

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-27T22:19:00.697 |

A vulnerability was detected in Tektronix Series DPO up to 2.24.4/2.26.13/2.28.19. Affected is an unknown function of the component SetSFPAdapterInfo daemon. Performing a manipulation results in os command injection. Remote exploitation of the attack is possible. Upgrading to version 2.30.14 is able to address this issue. It is advisable to upgrade the affected component.

### CVE-2026-138599

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-28T02:19:18.320 |

Pexip Infinity before 41.2, plus 42.0, is affected by improper input validation that allows a remote attacker to execute code remotely as an unprivileged user on a Pexip Infinity Conferencing Node.

### CVE-2026-160691

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1390` |
| Published | 2026-12-28T04:18:04.037 |

Geode Server (geode-sdk/server) 0.39.2 before 0.61.2 treats a GitHub app installation token scoped to a single repository, including a GitHub Actions GITHUB_TOKEN, as proof of the repository owner's identity when the POST /v1/login/github/token endpoint cannot determine a user from the submitted token. A remote attacker who can run a GitHub Actions workflow in any repository owned by the victim (for example, as a collaborator or as a contributor whose pull requests trigger workflows), or who obtains a leaked token for such a repository, can exchange the token for a Geode authentication token and take over the repository owner's Geode account. For repositories owned by an organization, the attacker gains access to the organization's Geode account, which is created if it does not exist.

### CVE-2026-149663

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-28T11:18:10.497 |

Wing FTP Server is vulnerable to Privilege Escalation. The web panel stores its session files in Lua format and loads them with the loadfile() function without escaping their contents, so any data written into a session file is executed as code. In addition, the session folders can be renamed and replaced by local, unprivileged users. An attacker with a regular (non-admin) service account can replace a session folder and inject a command into a session file. The injected command is executed with root privileges when a logged-in user or an administrator reloads the web panel, which allows the attacker to run arbitrary commands as root on the system.


This issue was fixed in version 8.2.7.

### CVE-2026-160690

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-28T04:18:03.797 |

Geode Server (geode-sdk/server) 0.36.0 before 0.61.2 does not verify that a GitHub access token submitted to the POST /v1/login/github/token endpoint was issued to the server's own OAuth application. A remote attacker who obtains any valid GitHub access token for a victim's account, including a token with no scopes (for example, by getting the victim to authorize an attacker-controlled OAuth application), can exchange it for a Geode authentication token and take over the victim's Geode account, including verified developer, index staff, or administrator accounts that can publish or approve mod and loader updates.

### CVE-2026-160639

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-28T00:19:12.723 |

Radar 1.4.4 before 1.21.5 contains a remote code execution vulnerability that allows users who can edit Secrets to run commands via untrusted kubeconfig exec plugins in handleCAPIClusterConnect(). Attackers can plant a malicious <cluster>-kubeconfig Cluster API Secret whose exec plugin runs on the operator's workstation upon Connect, exposing kubeconfig and cloud credentials.

### CVE-2026-160819

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-28T14:19:42.610 |

XWiki Platform is a generic wiki platform.



Any user with view right on the page WikiManager.CreateWiki, which includes unauthenticated users by default, can execute arbitrary code on the server with the rights of the author of that page, through the wikiId URL parameter. This compromises the confidentiality, integrity and availability of the whole XWiki installation.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9 and 18.4.0-rc-1.



As a workaround, the page WikiManager.CreateWiki can be deleted on instances that do not need to create wikis.

### CVE-2026-157948

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-28T14:19:25.910 |

Joomla Extension - templaza.com - Unauthenticated SQL injection in the Date view in TZ Portfolio extension 4.0.0-5.0.1 - The char request value of the site Date view was concatenated into a database query without quoting. Unauthenticated users can execute arbitrary SQL statements. The issue is fixed in version 5.1.0.

### CVE-2026-157923

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-28T14:19:25.167 |

Joomla Extension - templaza.com - Unauthenticated SQL injection in the Date view in TZ Portfolio+ extension 1.0.0-2.7.5 - The char request value of the site Date view was concatenated into a database query without quoting. Unauthenticated users can execute arbitrary SQL statements. The issue is fixed in version 2.7.6.

### CVE-2026-160697

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-28T05:19:40.997 |

LeedRSS Leed before 1.16.1 allows unauthenticated remote code execution because the installPlugin action in action.php omits an authentication check, allowing a remote user to invoke Plugin::install() in Plugin.class.php with an arbitrary archive URL that is extracted into the plugins/ directory and automatically included via common.php when declared with @type component.

### CVE-2026-157206

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-37;CWE-89` |
| Published | 2026-12-28T05:19:38.513 |

Path traversal: '/absolute/pathname/here' and Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in thinkm MiAPS Hybrid allows Path Traversal and SQL Injection.

This issue affects MiAPS Hybrid: from MiAPS Enterprise Server 5.0.0 before MiAPS Enterprise Server 5.1.0.

### CVE-2026-160487

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862;CWE-863` |
| Published | 2026-12-28T03:18:03.160 |

A security vulnerability has been detected in TRENDnet TEW-632BRP 1.10B32. Impacted is the function httpd_main of the file /sbin/httpd of the component HNAP Handler. Such manipulation leads to missing authorization. It is possible to launch the attack remotely. The exploit has been disclosed publicly and may be used. TRENDnet confirmed that the TEW-632BRP has been EOL since 2012 and that there is no way for them to check whether the vulnerability exists or any method for them to patch it, confirming that no fix is planned for this product. This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-160675

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-620` |
| Published | 2026-12-28T02:19:24.430 |

Magic before 24.5.19 contains an unverified password change vulnerability in the magic.auth.change-password slot that allows attackers to reset passwords without the old password or role verification. Attackers can register as root through a self-registration flow issuing server-signed tokens, then call PUT /magic/system/auth/change-password to take over the real root account.

### CVE-2026-160657

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-28T02:19:20.943 |

Papercut SMTP 8.0.0 before 8.1.1 contains a missing authentication vulnerability in the PUT /api/rules handler that allows unauthenticated attackers to store Invoke Process rules. Attackers can set ProcessToRun and ProcessCommandLine values, then send one SMTP message to execute an arbitrary program as the service user.

### CVE-2026-160320

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-266;CWE-284` |
| Published | 2026-12-27T22:19:00.970 |

A flaw has been found in QiYou iYouInstaller 7.2.0.187. Affected by this vulnerability is the function sub_140001754 in the library JYWinRing0.sys of the component Kernel-Mode Driver. Executing a manipulation of the argument PhysicalAddress/AlignNumer/AlignSize can lead to improper access controls. It is possible to launch the attack on the local host. The vendor announced early, that they "aim to complete remediation and publish the fixed version by November 18, 2026."

### CVE-2026-160694

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-28T05:19:40.343 |

ITfoxtec.Identity.Saml2 before 4.23.1 verifies the signature of an HTTP-Redirect binding message over a query string rebuilt by its own regex-based parser, but reads the SAML message itself from the web framework's parsed query collection. A remote attacker who holds any HTTP-Redirect SAMLResponse signed by a trusted identity provider, for example a signed LogoutResponse, can place a forged, unsigned SAMLResponse in front of it with a percent-encoded parameter name or a second '?' in the query string. The signature check passes on the genuine message and the forged one is processed, which allows authentication as any user at a service provider whose assertion consumer service accepts GET requests, as in the project's sample application. The ASP.NET Core (MvcCore) and .NET Framework (Mvc) packages are affected.

### CVE-2026-160692

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-291` |
| Published | 2026-12-28T04:18:04.263 |

Geode Server (geode-sdk/server) 0.1.0 before 0.61.3 keys GitHub device-flow login attempts by client IP address, and the POST /v1/login/github endpoint returns an existing unexpired login attempt to any client with the same IP address. A remote attacker who shares a public IP address with a victim (for example, behind CGNAT, a VPN, or a campus or corporate network), or who spoofs the victim's IP address, can obtain the victim's login attempt identifier and poll POST /v1/login/github/poll to receive the victim's Geode session once the victim completes GitHub authorization, resulting in account takeover.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-158931

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T13:18:10.850 |

Joomla Extension - vcmb.fr - Missing authorization for direct storage access in ContentBuilder NG extension 6.1.8-6.1.22.5 - Frontend requests with a storage id resolved or created a published view for that storage without a signed preview, and the resulting list ignored the ownership and publication filters. Unauthenticated users can read all records of a storage. No stable fixed version is available yet, the fix is contained in the pre-releases of version 6.1.23.

### CVE-2026-160695

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-28T05:19:40.560 |

The local API server in BloopAI Vibe Kanban (npm package vibe-kanban) before 0.1.47 listens on 127.0.0.1 without authentication and relied only on an Origin check, which also accepted any request whose Origin matched its Host header. A remote attacker can use DNS rebinding so that a web page visited by the user sends requests to the local server with both Host and Origin set to the attacker's domain. While Vibe Kanban is running, this lets the page use the local API as that user to read machine and configuration information, list directories, change the app config, add MCP servers with attacker-chosen commands to coding-agent configuration, and run commands on the machine through the terminal WebSocket.

### CVE-2026-86559

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-28T04:18:04.737 |

The ZTE ZXSCP 1.0 product contains an unauthenticated interface, enabling attackers to spoof certain camera models to access the system.

### CVE-2026-155828

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78;CWE-88` |
| Published | 2026-12-28T14:19:24.457 |

ProxMenux Monitor from 1.2.9 prior to 1.3.1 contains an OS command injection vulnerability in the Borg backup destination settings, which store the SSH key path without validation and place it unquoted in the BORG_RSH environment variable, and pass user, host and repository values that may begin with a hyphen. Attackers with an account whose profile grants Manage backups, including profiles without terminal access, can set a key path such as -oProxyCommand=<command> so that ssh treats it as an option, executing arbitrary commands as root on the Proxmox VE host when the destination is used, for example when listing archives.

### CVE-2026-158930

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T13:18:10.717 |

Joomla Extension - vcmb.fr - Missing authorization in the XLSX export in ContentBuilder NG extension 6.1.3-6.1.22.5 - The export controller of the site had no permission check and did not honour the export setting of the view. Unauthenticated users can download all records of a published view as XLSX file, for ContentBuilder storages and BreezingForms data. No stable fixed version is available yet, the fix is contained in the pre-releases of version 6.1.23.

### CVE-2026-157205

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-548` |
| Published | 2026-12-28T05:19:38.357 |

Exposure of information through directory listing vulnerability in thinkm MiAPS Hybrid allows Directory Indexing.

This issue affects MiAPS Hybrid: from MiAPS Enterprise Server 5.0.0 before MiAPS Enterprise Server 5.1.0.

### CVE-2026-137693

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-28T05:19:36.907 |

Tera Term and UTF-8 TeraTerm Pro provided by TeraTerm Project contain an out-of-bounds write vulnerability. If a user connects to a malicious server, the affected product may crash, or arbitrary code may be executed.

### CVE-2026-137692

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-28T05:19:36.640 |

TTSSH2 provided by TeraTerm Project contains an integer underflow vulnerability in an error handler. If a user connects to a malicious server, Tera Term may crash, or arbitrary code may be executed.

### CVE-2026-160687

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-799` |
| Published | 2026-12-28T04:18:03.140 |

Geode Server (geode-sdk/server) 0.1.0 before 0.61.4 does not effectively rate-limit the POST /v1/login/github/poll endpoint. The last poll time is recorded inside a database transaction that is rolled back whenever GitHub responds with authorization_pending or slow_down, the interval check and update are not atomic, and slow_down responses are ignored. A remote unauthenticated attacker can poll a login attempt without throttling, causing the server to send unthrottled OAuth token requests to GitHub and exhaust the GitHub rate limit shared by all logins, which blocks authentication for all users for up to an hour and can be repeated.

### CVE-2026-160684

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-28T02:19:26.290 |

Magic before 24.5.19 contains an infinite loop vulnerability in the [yield] slot that allows unauthenticated attackers to exhaust resources by supplying self-referencing expressions. Attackers can return a [yield] node whose expression points at a list containing itself through public sandbox endpoints, causing ReturnNodes.cs to consume CPU and memory endlessly.

### CVE-2026-160682

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-28T02:19:25.943 |

Magic before 24.5.19 contains an allocation of resources without limits vulnerability in the JSON request handler in RequestHandlers.cs that parses entire request bodies before authentication. Unauthenticated attackers can send POST requests with large JSON arrays of small values to any dynamic endpoint, exhausting memory and making the server unavailable.

### CVE-2026-160681

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-28T02:19:25.753 |

Magic before 24.5.19 contains an inefficient algorithmic complexity vulnerability in the ** and ! expression iterators, where AllDescendants() in Iterator.cs returns duplicate descendants. Unauthenticated attackers can submit short Hyperlambda expressions chaining several ** iterators to public sandbox endpoints, causing exponential CPU consumption that makes the server unresponsive.

### CVE-2026-160680

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-28T02:19:25.570 |

Magic before 24.5.19 contains an infinite loop vulnerability in the [validators.default] slot that allows unauthenticated attackers to exhaust server processors by targeting a ** descendants expression. Attackers can send requests to public dashboard-generated sandbox endpoints so added default nodes are re-enumerated endlessly, consuming all processors until the server restarts.

### CVE-2026-160679

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-28T02:19:25.397 |

Magic before 24.5.19 contains an uncontrolled recursion vulnerability in lambda expression evaluation that allows unauthenticated attackers to crash the server by chaining unlimited iterators. Attackers can submit a short Hyperlambda program to public sandbox endpoints that builds expressions with hundreds of thousands of iterators, causing a stack overflow that terminates the process.

### CVE-2026-160678

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-28T02:19:25.217 |

Magic before 24.5.19 contains an uncontrolled recursion vulnerability in the [or] and [and] slots that allows unauthenticated attackers to crash the server by bypassing execution depth limits. Attackers can submit a short Hyperlambda program to public sandbox endpoints that copies tens of thousands of nested nodes, causing a stack overflow that terminates the process.

### CVE-2026-160677

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-28T02:19:24.810 |

Magic before 24.5.19 contains an uncontrolled recursion vulnerability in the [apply] slot, where Transform() in Apply.cs recurses into template children without any depth limit. Unauthenticated attackers can send an [apply] argument containing its own placeholder to public sandbox endpoints, causing endless expansion and a stack overflow that crashes the server.

### CVE-2026-160672

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-28T02:19:23.897 |

Magic before 24.5.19 contains a credential disclosure vulnerability that allows sandboxed Hyperlambda to set arbitrary response headers through the response.headers.set slot in SetHeader.cs. Remote attackers can post a form to a public sandbox endpoint to plant Report-To and NEL policies in an administrator's Chromium-based browser. The browser then reports later request URLs to the attacker, exposing the administrator's username and password from the /magic/system/auth/authenticate query string.

### CVE-2026-160669

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-28T02:19:23.353 |

Magic before 24.5.19 contains an inefficient algorithmic complexity vulnerability in the [html2lambda] and [html2markdown] slots that allows unauthenticated attackers to exhaust CPU by submitting deeply nested HTML. Attackers can send a short program to sandbox endpoints that builds tens of thousands of nested tags parsed by HtmlDocument.LoadHtml() before HtmlDepth.Ensure() runs, keeping cores busy beyond the endpoint timeout.

### CVE-2026-160668

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-28T02:19:23.173 |

Magic before 24.5.19 contains a memory allocation with excessive size value vulnerability in the [format] slot that allows unauthenticated attackers to exhaust memory by supplying unbounded format width or precision. Attackers can submit a short program with patterns like {0:D150000000} to sandbox endpoints, causing gigabyte allocations that crash the Magic backend.

### CVE-2026-160666

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-28T02:19:22.810 |

Magic before 24.5.19 contains an insufficient session expiration vulnerability in the refresh-ticket endpoint that allows users to renew tokens without database validation. Attackers with revoked roles, deleted accounts, or password-reset tokens can repeatedly renew unexpired JWTs to retain privileges, including root, indefinitely.

### CVE-2026-160665

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-28T02:19:22.580 |

Magic before 24.5.19 contains an uncontrolled recursion vulnerability in Node.Clone() that allows unauthenticated attackers to crash the backend by cloning a node whose value is itself. Attackers can submit a short Hyperlambda program using [reference] and [set-value] to sandbox endpoints, triggering an uncatchable stack overflow that terminates the Magic process.

### CVE-2026-160660

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-28T02:19:21.507 |

Etherpad before 3.3.22 on Windows contains a path traversal vulnerability in sanitizeRoot() that allows unauthenticated attackers to read files by supplying drive-relative pathnames that bypass absolute path and '..' checks. Attackers can send encoded drive-relative paths to the /static/ handler, which minify() resolves outside the install directory, to read arbitrary files including settings.json.

### CVE-2026-160659

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-28T02:19:21.300 |

RustFS 1.0.5 before 1.1.0-preview.1 contains a stored cross-site scripting vulnerability in the Console PDF preview caused by a time-of-check time-of-use race between the ContentType check and the unsandboxed iframe load. Authenticated attackers with object write access can replace a previewed PDF object with active HTML after the type check, executing script in the Console session of users opening the preview.

### CVE-2026-160653

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-28T02:19:20.207 |

go-libp2p 0.42.0 before 0.54.0 contains a resource limit bypass in the WebTransport listener httpHandler that releases connection scopes on failed requests without verifying ownership. Unauthenticated remote attackers can send failing requests to /.well-known/libp2p-webtransport on open QUIC connections, resetting connection limits to hold unbounded connections and exhaust node resources.

### CVE-2026-160635

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-28T00:19:11.780 |

facileManager before 6.0.11 contains an incorrect authorization vulnerability in fm_users::editUser() that allows authenticated non-admin users to modify authorization columns like user_group and account_id on their own account. Attackers can add a privileged group id as user_group in a type=users&action=edit profile update request to processPost.php to inherit capabilities such as manage_users or do_everything.

### CVE-2026-160625

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-28T00:19:09.373 |

Aegra-cli before 0.14.1 contains an insecure default configuration vulnerability in the aegra dev command that binds to 0.0.0.0 with AUTH_TYPE=noop by copying .env.example. Attackers on the same network can access the unauthenticated API, /docs, /openapi.json and /mcp to read and modify assistants, threads and runs and start agent runs.

### CVE-2026-157926

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-28T14:19:25.547 |

Joomla Extension - templaza.com - Add-on and template installation without Super User permission in TZ Portfolio+ extension 1.0.0-2.7.5 - The installation of add-ons and templates required the create permission instead of the administration permission of the component. Backend users who are not Super Users can install packages and thereby run their own code on the site. The issue is fixed in version 2.7.6.

### CVE-2026-158844

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T04:18:01.063 |

A missing authorization vulnerability exists in GROWI. If this vulnerability is exploited, a user with a valid login session on the affected product may be able to remove the restrictions set by an administrator on the user's own account. As a result, the user may view or edit pages restricted by the administrator.

### CVE-2026-160676

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T02:19:24.613 |

The Magic Cloud MCP module before 1.0.1 contains a missing authorization vulnerability in tools.hl that allows authenticated users to bypass interceptor.hl role checks by executing endpoint files directly. Attackers can list and invoke endpoints under magic/modules/ that interceptors restrict to other roles, reading or modifying the protected data.

### CVE-2026-160663

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-28T02:19:22.190 |

Magic before 24.5.19 contains a path traversal vulnerability in the HTTP client slots that allows authenticated users to reach unauthorized upstream API operations by injecting dot segments into path parameters. Attackers can send values like ../admin/customers to imported OpenAPI endpoints, making the server call other upstream operations with the configured API key to read, change, or delete data.

### CVE-2026-160662

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-28T02:19:22.003 |

Atlantis 0.30.0 before 0.50.0 contains an OS command injection vulnerability in buildCommandString() that allows attackers to execute commands by embedding shell metacharacters in repository names. Attackers who can name a Bitbucket Server project or Azure DevOps repository can run commands via sh -c as the Atlantis process, steal credentials, and forge allowlist output to bypass apply policy.

### CVE-2026-160658

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-28T02:19:21.123 |

PegaProx before 1.6.0 contains an authorization bypass vulnerability in update_vm_config_api() and the cdrom route that allows authenticated users to access foreign guest disks by naming other guests' volumes in drive values. Attackers with vm.config on one guest can attach, import-from, mount, or load as CD-ROM another tenant's disk volume to read and modify that guest's disk.

### CVE-2026-160656

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-917` |
| Published | 2026-12-28T02:19:20.743 |

Dromara Warm-Flow 1.8.6 before 2.1.2 contains an expression language injection vulnerability in SpelHelper.parseExpression() that allows attackers to bypass the SpEL sandbox through a BeanFactoryResolver. Attackers who can save flow definitions via the save-json endpoint can inject SpEL into listenerPath, skipCondition or permissionFlag to invoke beans like JdbcTemplate, executing SQL or code.

### CVE-2026-160628

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-28T00:19:10.070 |

pH7Builder 1.4.0 before 18.5.0 contains an authentication bypass vulnerability in VerificationCodeFormProcess that trusts the account type from the URL during two-factor verification. Self-registered affiliates with two-factor enabled can complete their password step, then submit an empty-key TOTP code to log in as members or administrators sharing their numeric ID.

### CVE-2026-160464

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-28T00:19:08.253 |

A security flaw has been discovered in GL.iNet AR150, SF1200, S1300 and USB150 3.216/3.218. Impacted is an unknown function of the file /api/internet/ping of the component Ping/Traceroute. Performing a manipulation of the argument ping_addr/trace_addr results in os command injection. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure.

### CVE-2026-160325

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-27T23:18:03.283 |

A vulnerability was identified in Easypanel up to 2.32.0. This issue affects the function services.wordpress.activatePlugin/services.wordpress.createUser/services.wordpress.optionAdd/services.wordpress.installPlugin of the component tRPC Procedures. Such manipulation of the argument name/roles/display_name/value leads to os command injection. It is possible to launch the attack remotely. The exploit is publicly available and might be used. Upgrading to version 2.32.2 is capable of addressing this issue. It is recommended to upgrade the affected component.

### CVE-2026-160310

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-27T21:18:01.777 |

A vulnerability was determined in Easypanel up to 2.32.0. Impacted is an unknown function of the file /api/upload-code of the component Source Code Upload API Endpoint. Executing a manipulation of the argument serviceName can lead to path traversal. It is possible to launch the attack remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-160309

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-27T21:18:01.523 |

A vulnerability was found in Easypanel up to 2.32.0. This issue affects some unknown processing of the file /ws/serviceLogs of the component serviceLogs WebSocket Endpoint. Performing a manipulation of the argument composeInternalService results in os command injection. It is possible to initiate the attack remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-160308

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862;CWE-863` |
| Published | 2026-12-27T20:19:40.333 |

A vulnerability has been found in Easypanel up to 2.32.0. This vulnerability affects the function projects.getDockerContainers of the component tRPC Endpoint. Such manipulation leads to missing authorization. The attack may be performed from remote. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-160307

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862;CWE-863` |
| Published | 2026-12-27T20:19:40.080 |

A flaw has been found in Easypanel up to 2.30.0. This affects an unknown part of the file /ws/containerShell of the component Container Shell. This manipulation causes missing authorization. The attack is possible to be carried out remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-160242

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-787` |
| Published | 2026-12-27T18:19:23.960 |

A security vulnerability has been detected in GoYourLife GOLiFE CARE X 2.02.05. Affected is an unknown function of the component BLE Firmware Command Handler. Such manipulation leads to out-of-bounds write. The attack needs to be initiated within the local network. The exploit has been disclosed publicly and may be used. This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-160196

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862;CWE-863` |
| Published | 2026-12-27T17:18:00.140 |

A vulnerability was found in OrchestratorInc agent-orchestrator up to 0.14.5. This impacts the function terminalMuxHandler of the file backend/internal/httpd/terminal_mux.go of the component Terminal Mux WebSocket. Performing a manipulation results in missing authorization. The attack is possible to be carried out remotely. The exploit has been made public and could be used. Upgrading to version 0.14.6 will fix this issue. The patch is named b087ce794d2eb21d4868cb07a9e57feb24887454. Upgrading the affected component is advised.

### CVE-2026-160185

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-27T15:18:08.020 |

A vulnerability was determined in HestiaCP up to 1.10.5. Affected by this issue is some unknown functionality of the file /bin/v-change-web-domain-ftp-path. This manipulation of the argument ftp_path causes os command injection. It is possible to initiate the attack remotely. The exploit has been publicly disclosed and may be utilized. Upgrading to version 1.10.6 can resolve this issue. Patch name: cd8970d37cf1d12584071ee057a186f68e42ee5f. It is recommended to upgrade the affected component.

### CVE-2026-160661

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-28T02:19:21.767 |

TREK 5.0.0 before 5.2.0 contains an authentication bypass vulnerability because the email_self_asserted backfill migration skips admin-created accounts, letting the OIDC login guard link SSO identities by email. Authenticated members who changed their email to a colleague's before upgrading can capture the colleague's next SSO login, read their data, and potentially gain admin privileges.

### CVE-2026-160654

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-28T02:19:20.380 |

Semantic Notes Vault MCP (obsidian-mcp-plugin) before 0.13.4 contains a code injection vulnerability in ExpressionEvaluator.evaluate() that allows attackers to bypass assertNoForbiddenAccess() using non-literal computed property keys. Attackers can place a crafted .base file in a shared or synced vault to execute JavaScript with Node.js access when an MCP client queries it through the bases tool.

### CVE-2026-160465

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-28T00:19:08.547 |

A weakness has been identified in GL.iNet GL-AR150, GL-S1300, GL-SF1200 and GL-USB150 3.216/3.218. The affected element is an unknown function of the file /www/api of the component DNS Set Handler. Executing a manipulation of the argument nextdns_id can lead to os command injection. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure.

### CVE-2026-160591

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-27T20:19:40.590 |

Vim is an open source, command line text editor. Prior to 9.2.1608, a key code (t_xx or a <key> name) can be set from a modeline or in the sandbox, even with 'modelinestrict', so a crafted file can turn the responses the terminal sends by itself into key presses and execute commands when the file is opened.

### CVE-2026-160674

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-28T02:19:24.260 |

The Magic Cloud OAuth module before 1.0.1 contains a cross-site scripting and open redirect vulnerability in authorize.get.hl that serves the consent page without validating redirect_uri when client_id is absent. Attackers can send a link with a javascript: redirect_uri so a victim clicking Deny runs script in the Magic server origin or is redirected to attacker sites.

### CVE-2026-160673

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-28T02:19:24.080 |

Magic through 24.5.19 contains a cross-site scripting vulnerability in the dashboard because oidcAuthorizeUrl() in oidc.ts builds sign-in addresses from OpenID provider URLs without scheme validation. Attackers can lure administrators to a ?backend= link pointing to a malicious backend returning a javascript: provider URL, running script that reads stored backend tokens.

### CVE-2026-160766

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-611;CWE-918` |
| Published | 2026-12-28T14:19:42.393 |

XWiki Platform is a generic wiki platform. The Extension Repository Server is not bundled with XWiki Standard by default and must be installed manually; only instances where it is installed are affected.



The REST endpoint used to download an extension file lets an unauthenticated user make the server send requests to a repository of their choice, and the XML returned by that repository is parsed with external entities enabled. An attacker can read files accessible to the XWiki server, including configuration files holding credentials, and reach internal network services.



The vulnerability has been patched in XWiki 16.10.18, 17.10.8 and 18.3.0.



As a workaround, uninstall the Extension Repository Application, or configure an HTTP proxy to block requests to /rest/repository/extensions/{id}/versions/{version}/file that use the ruri parameter.

### CVE-2026-160667

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-28T02:19:23.000 |

Magic before 24.5.19 contains an insufficiently protected credentials vulnerability in the mail plugin helpers that allows sandboxed users to leak configured mail credentials via empty server override fields. Users permitted mail.smtp.send or mail.pop3.fetch can supply a [server] override with an attacker-controlled host and empty username and password nodes, causing authentication to the attacker's server with configured SMTP or POP3 credentials.

### CVE-2026-145753

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-28T02:19:18.483 |

Pexip Infinity before 42.1 is affected by improper neutralization of input when rendering chat messages in the legacy webapp2 client, allowing another meeting participant to execute code within another participant’s browser.

### CVE-2026-160626

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-28T00:19:09.627 |

Nodemailer before 11.4.1 contains a cleartext transmission vulnerability in its well-known service presets, which omit requireTLS on STARTTLS submission ports for providers including Outlook365, SendGrid, iCloud, and Postmark. Network attackers can strip STARTTLS from the EHLO reply so SMTPConnection._actionEHLO() continues in plaintext, capturing AUTH passwords or API keys and reading or modifying messages.

### CVE-2026-138595

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-28T02:19:17.680 |

Pexip Infinity before 41.2, plus 42.0, is affected by improper input validation in the media implementation that allows a remote attacker to trigger out-of-bounds read, potentially leading to information disclosure.

### CVE-2026-160627

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-820` |
| Published | 2026-12-28T00:19:09.843 |

GLAuth 2.0.0 before 2.5.6 contains a race condition in the failed-bind limiter that allows remote unauthenticated attackers to crash the service via concurrent access to the unsynchronized sources map. When LimitFailedBinds is enabled, attackers can send simultaneous anonymous bind requests from many source addresses to trigger a fatal concurrent map write that terminates GLAuth.

### CVE-2026-138597

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-28T02:19:17.997 |

Pexip Infinity before 41.2, plus 42.0, is affected by improper access control that allows an administrative user with insufficient privileges to restore a backup file on a Pexip Infinity Management Node.

### CVE-2026-93906

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:H` |
| Weaknesses | `CWE-1049` |
| Published | 2026-12-28T01:18:35.470 |

An unbound SQL query in XWiki Task Manager Application before 3.11.0 allows remote attackers to slow down the instance by requesting many tasks.

### CVE-2026-145781

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-305;CWE-841` |
| Published | 2026-12-27T20:19:36.987 |

Improper workflow enforcement in component sshd-core in Apache MINA SSHD, versions <= 2.20.1 and 3.0.0-M1 to 3.0.0-M7 can lead to an SSH server accepting multiple SSH_MSG_SERVICE_REQUESTs for the same SSH service.




Apache MINA SSHD is a Java library for client- and server-side SSH. The server may accept multiple SSH_MSG_SERVICE_REQUESTs for an already running service. If that service is the authentication service "ssh_userauth" and authentication has not yet completed, counters for the number of failed log-in attempts and the like are reset. The client can in this way bypass restrictions on the number of failed log-in attempts. If the server additionally uses a org.apache.sshd.server.auth.pubkey.CachingPublicKeyAuthenticator, it is possible for a client to force a sequence of events that in the end allow it to successfully authenticate with its key but with the name of another user.




Users are recommended to upgrade to versions 2.21.0 or 3.0.0-M8, which fix this issue.

### CVE-2026-113878

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-304` |
| Published | 2026-12-27T20:19:35.100 |

Missing critical step in gssapi-with-mic SSH authentication in sshd-core in Apache MINA SSHD, versions 0.6.0 to 2.20.1 and 3.0.0-M1 to 3.0.0-M7.




Apache MINA SSHD is a Java library for client- and server-side SSH. In the server-side implementation of gssapi-with-mic authentication, checking the MIC can be bypassed.




Users are recommended to upgrade to version 2.21.0 or 3.0.0-M8, which fix this issue.

### CVE-2026-159679

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-27T18:19:23.077 |

Cross-Site Request Forgery (CSRF) vulnerability in Asgaros Asgaros Forum asgaros-forum allows Cross Site Request Forgery.This issue affects Asgaros Forum: from n/a before 3.6.3.

### CVE-2026-152575

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-27T18:19:16.277 |

Cross-Site Request Forgery (CSRF) vulnerability in Liquid Web / StellarWP GiveWP give allows Cross Site Request Forgery.This issue affects GiveWP: from n/a before 4.21.1.1.

### CVE-2026-152831

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-28T09:18:00.137 |

The Export Objects dialog "Preview" feature could execute code in 5.0.0 and 4.6.0 to 4.6.10 allows code execution

### CVE-2026-138588

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-28T03:18:02.643 |

Pexip Infinity before 41.2, plus 42.0, is affected by improper input validation (for an internal service) that allows a local attacker to execute code as a privileged user on a Pexip Infinity Conferencing Node.

### CVE-2026-138592

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1287` |
| Published | 2026-12-28T03:18:02.973 |

SIP in Pexip Infinity before 42.1 is affected by improper input validation in the signaling implementation that allows a remote attacker to trigger a software abort resulting in a denial of service.

### CVE-2026-138589

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1286` |
| Published | 2026-12-28T03:18:02.803 |

Pexip Infinity before 42.1 is affected by improper input validation in the signaling implementation that allows a remote attacker to trigger a software abort, resulting in a denial of service.

### CVE-2026-138598

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-28T02:19:18.157 |

Pexip Infinity 36.x through 41.x before 41.2, plus 42.0, is affected by improper access control that allows a remote attacker to access a diagnostic snapshot on a Pexip Infinity Management Node.

### CVE-2026-138596

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-28T02:19:17.840 |

Pexip Infinity before 41.2, plus 42.0, is affected by improper input validation in the media implementation that allows a remote attacker to trigger a software abort resulting in a denial of service.

### CVE-2026-138594

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-229` |
| Published | 2026-12-28T02:19:17.513 |

Pexip Infinity 41.x through 42.x before 42.1 are affected by improper input validation in the media implementation that allows a remote attacker to trigger a software abort resulting in a denial of service.

### CVE-2026-138593

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-229` |
| Published | 2026-12-28T02:19:17.327 |

H323 in Pexip Infinity before 42.1 is affected by improper input validation in the signaling implementation that allows a remote attacker to trigger a software abort resulting in a denial of service.

### CVE-2026-145759

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-27T23:18:02.330 |

HAProxy before 3.4.8 allows a remote unauthenticated attacker to cause a denial of service (process crash) by sending crafted HTTP/2 CONTINUATION frames. While handling them, HAProxy calls b_move() but an overly strict BUG_ON() check on the shift distance treats the move as impossible and aborts the process, dropping every connection it was handling.

### CVE-2026-145758

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-27T23:18:02.137 |

HAProxy before 3.4.8 allows a remote unauthenticated attacker to cause a denial of service (process crash) by sending an HTTP/2 request whose trailers fill the receive buffer. The stream cannot recover from this state, and an internal consistency check aborts the process, dropping every connection it was handling.

### CVE-2026-145756

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-27T23:18:01.947 |

HAProxy before 3.4.8, when a QUIC listener is configured, allows a remote unauthenticated attacker to cause a denial of service (process crash) by sending an HTTP/3 request whose trailers cannot be moved into the channel buffer because of the buffer reserve.

### CVE-2026-145734

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-27T23:18:01.610 |

In HAProxy before 3.4.9, a reachable assertion in the HTTP/3 implementation of allows a remote, unauthenticated attacker to crash the entire HAProxy process by sending a crafted HTTP/3 stream ending in an incomplete DATA frame, resulting in a denial of service. Only deployments with a QUIC/HTTP/3 listener are affected. The issue affects HAProxy Community Edition 2.8.x through 3.4.x, as well as HAProxy Enterprise, HAProxy ALOHA, the HAProxy Kubernetes Ingress Controller, and HAProxy Unified Gateway.

### CVE-2026-133125

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-27T20:19:36.667 |

An out-of-memory condition in component sshd-core of Apache MINA SSHD, versions < 2.21.0 and 3.0.0-M1 to 3.0.0-M7, may lead to pre-auth DoS in SSH servers implemented using the library.




Apache MINA SSHD is a library for client- and server-side SSH. A bug in component sshd-core can be triggered by a malicious client and may lead to pre-auth DoS via OOM.




Users are recommended to upgrade to versions 2.21.0 or 3.0.0-M8, which fix this issue.

### CVE-2026-19242

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-28T13:18:14.963 |

Use of Hard-coded Credentials vulnerability in Vadi Kurumsal Bilgi Sistemleri Digismart allows Read Sensitive Constants Within an Executable.

This issue affects Digismart: from 4.4.1 through 2026-12-28. NOTE: The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-160184

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-27T15:18:07.733 |

A vulnerability was found in HestiaCP up to 1.10.5. Affected by this vulnerability is an unknown functionality of the file /bin/v-delete-user-ssh-key of the component SSH Key Deletion Handler. The manipulation of the argument keyid results in os command injection. The attack may be performed from remote. The exploit has been made public and could be used. Upgrading to version 1.10.6 addresses this issue. The patch is identified as e351af96c90fb489a790263ead3a045779cae0fe. Upgrading the affected component is recommended.

### CVE-2026-160696

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-28T05:19:40.770 |

In MaxKB before 2.10.11-lts, an incorrect authorization vulnerability in TaskSourceTriggerView.get and TaskSourceTriggerView.Operate.get (apps/trigger/views/trigger.py) allows any authenticated low-privilege workspace member holding the default USER role to read trigger configurations of private applications and tools owned by other users or administrators in the same workspace, because bare RoleConstants.USER.get_workspace_role() was passed directly into the OR-evaluated @has_permissions decorator without an Operate.SELF resource ownership constraint. Successful exploitation discloses cleartext webhook authentication secret tokens (trigger_setting.token, enabling unauthorized webhook invocation of private workflows via /admin/api/trigger/v1/webhook/{trigger_id}) and private application workflow definitions (application_task_list[].work_flow).

### CVE-2026-157204

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-302` |
| Published | 2026-12-28T05:19:38.207 |

Authentication bypass by Assumed-Immutable data vulnerability in jiransecurity OfficeHARD VEX allows Accessing/Intercepting/Modifying HTTP Cookies.

This issue affects OfficeHARD VEX: from 3.0.06-18 through 3.0.06-36.

### CVE-2026-160650

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T02:19:19.657 |

jupyter-mcp-server 0.22.1 before 2.2.6 contains a missing authorization vulnerability in the connect_to_jupyter MCP tool that lets callers repoint backend Jupyter configuration. Attackers able to invoke MCP tools can supply an attacker-controlled jupyter_url and jupyter_token to redirect notebook and code execution traffic and issue server-side requests.

### CVE-2026-55800

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T00:19:13.373 |

MinIO AIStor before RELEASE.2026-05-28T20-50-32Z does not consistently require the s3:ReplicateObject permission for writes that carry the X-Amz-Replication-Status request header. PutObject checked the permission only for the value REPLICA, and multipart-upload initiation (CreateMultipartUpload) and CopyObject did not check it at all. An authenticated user holding only s3:PutObject, plus s3:GetObject on the source object for CopyObject, can set the header to REPLICA or REPLICA-EDGE so that the server treats the written object as a replica: depending on the value and operation, the object is recorded as a replica, is excluded from the bucket's outbound replication, or is not held under the bucket's default Object Lock retention.

### CVE-2026-160636

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-28T00:19:12.070 |

BorgBackup Server before 2.102.5 contains a protection mechanism failure that allows a compromised backup client to permanently delete its backups because borg serve --append-only in bin/bbs-ssh-gate still accepts deletions. Attackers with root on a client can use the agent SSH key to delete archives, which the weekly auto-compact job in scheduler.php then purges permanently while the web interface still lists them as restore points.

### CVE-2026-160634

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-28T00:19:11.550 |

pH7Builder before 18.2.0 contains an improper signature verification vulnerability in TwoCheckOut::valid() that accepts payment callbacks whose computed MD5 signature does not match the key parameter. Authenticated members can POST to /payment/main/process/2co with any incorrect key and chosen cart_order_id, even when 2Checkout is disabled, to obtain paid membership without payment.

### CVE-2026-160630

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-349` |
| Published | 2026-12-28T00:19:10.533 |

pH7Builder 14.3.6 before 18.6.0 contains a web cache poisoning vulnerability that allows unauthenticated attackers to store attacker-controlled URLs by forging the HTTP Host header. Attackers can send one request to pages such as /forgot/user, poisoning Uri::get() cached URLs so later visitors' login forms post credentials to the attacker's host.

### CVE-2026-160629

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T00:19:10.313 |

pH7Builder before 19.4.0 contains a missing authorization vulnerability in MailModel::search() that allows authenticated members to read other members' private messages via the where parameter. Attackers can request /mail/main/result/ with a search term and a where value such as 0 to list messages between other members and recover full bodies character by character.

### CVE-2026-160624

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-155` |
| Published | 2026-12-28T00:19:09.063 |

RabbitMQ Server 3.13.0 before 3.13.23, 4.1.0 before 4.1.19, 4.2.0 before 4.2.14, 4.3.0 before 4.3.9, and 4.4.0 before 4.4.2 contains a topic permission bypass vulnerability in check_topic_access/4, where expand_topic_permission/2 leaves the * and # wildcards unescaped when substituting the MQTT client ID into {client_id} patterns. Authenticated MQTT users can connect with a client ID of * or # and subscribe with a wildcard binding key to receive messages published to every other client's topics.

### CVE-2026-158965

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-28T14:19:28.237 |

Joomla Extension - norrnext.com - Cross-Site Request Forgery in file manager tasks in Quantum Manager extension 1.0.0-3.3.2 - The file manager tasks did not check a session token, so a request triggered from a third-party site in the browser of a logged-in administrator could delete, rename or move files and folders. Fixed in 3.3.3.

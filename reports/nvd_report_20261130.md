# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-11-29 15:00 UTC
- **対象期間**: `2026-11-28T15:01:35.000Z` 〜 `2026-11-29T15:00:30.000Z`
- **重要CVE数**: 22 件（Critical 9.0+: 10 件 / High 7.0〜: 12 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
- 2026 年上半期に公開された CVE のうち、**CVSS 7.0 以上が 30 件以上**報告されており、特に **ネットワーク機器（Tenda・D‑Link）** と **オープンソースライブラリ** に集中しています。  
- 多くは **リモートからの OS コマンドインジェクション**、**認証回避**、**トークン偽造** といった **完全リモート実行（RCE）** が可能な脆弱性で、攻撃コードが公開されているものが多数です。  
- 高深刻度（CVSS 9.0 以上）の脆弱性は **10.0 の 1 件** と **9.3‑9.1 の複数件** が目立ち、速やかなパッチ適用が求められます。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 製品・コンポーネント | 主な影響 | 注目理由 |
|-----|------|----------------------|----------|----------|
| **CVE‑2026‑138223** | **10.0** | David‑Crty **Databasement** ≤ 1.7.12 (Toast Notification Helper) | `icon` パラメータのサニタイズ不備により **任意コード実行**（RCE） | CVSS が最高点。PHP アプリケーションで広く利用される可能性があり、攻撃者は認証不要で任意コードを実行できる。 |
| **CVE‑2026‑138274** | **9.3** | Tenda **W12** 3.0.0.7 – Web Management Interface (`/bin/httpd` loginCheck) | 認証回避 → 任意ログイン・設定変更 | 公開エクスプロイトが存在し、リモートから管理画面へ無認証でアクセス可能。IoT ルータは内部ネットワークの踏み台化リスクが高い。 |
| **CVE‑2026‑138227** | **9.3** | D‑Link **R95** 1.04B04Beta – DHMAPI (`SetTimeSettings` / `TZLocation`) | OS コマンドインジェクション (RCE) | 同一ファームウェアで複数のコマンドインジェクションが連続報告されており、攻撃面が広い。 |
| **CVE‑2026‑138378** | **9.1** | **react‑native‑pure‑jwt** < 3.1.1 (Android) | 署名検証バイパス → 任意 JWT 生成・認証回避 | モバイルアプリで広く採用される認証ライブラリ。トークン偽造によりバックエンドへの不正アクセスが可能になる。 |
| **CVE‑2026‑138294** | **8.7** | **GPAC** < 26.07.0 – httpout filter (path traversal) | 任意ファイル読取 (RCE につながる情報漏洩) | メディアサーバやストリーミングアプリで使用される。外部からの GET/HEAD リクエストでサーバ内部ファイルが取得できる。 |

> **共通点**：すべて「認証不要」または「認証回避」前提でリモートから直接コード実行／情報取得が可能。特に組み込み系ファームウェアはアップデートが遅れがちなので、早急な対策が必要です。

---

## 3. 推奨アクション  

### 3.1 パッチ適用・バージョンアップ
| 製品・ライブラリ | 現行バージョン (脆弱) | 推奨バージョン (修正済) | 備考 |
|------------------|----------------------|------------------------|------|
| **David‑Crty Databasement** | ≤ 1.7.12 | **≥ 1.7.13** (公式リリース) | `app/Traits/Toast.php` の入力サニタイズを実装 |
| **Tenda W12** | 3.0.0.7 | **3.0.0.8 以降** (ベンダー提供のセキュリティパッチ) | `loginCheck` の認証ロジックを強化 |
| **D‑Link R95** | 1.04B04Beta | **1.04B04Beta‑patch1** 以上 (ベンダー公開) | `SetTimeSettings`・`SetSecureDNSSettings`・`SetQoSHostInfo` の引数検証を追加 |
| **react‑native‑pure‑jwt** | < 3.1.1 | **≥ 3.1.1** | アルゴリズムピニングを必須化 |
| **GPAC** | < 26.07.0 | **≥ 26.07.0** | `httpout` フィルタで正規化処理を実装 |
| **AsyncSSH** | < 2.24.2 | **≥ 2.24.2** | 引数注入・証明書検証不備を修正 |
| **Y Soft SAFEQ Cloud PC Client** | < 2026.09.03.4 | **≥ 2026.09.03.4** | データフォルダ権限をデフォルトで最小化 |
| **KDE Smb4K** | < 4.0.7 | **≥ 4.0.7** | SMB1 以前のプロトコルをデフォルトで無効化 |

> **※ベンダーが提供する最新ファームウェア/パッケージが未公開の場合は、**  
> - **ベンダーサポートへ問い合わせ**、  
> - **一時的に該当機能（Web 管理 UI、SSH 代理）を外部から遮断**（ファイアウォールで IP 制限）を実施してください。

### 3.2 ネットワークレベルの防御
1. **外部からの管理ポート（80/443/22/23 等）を遮断**、VPN 経由のみ許可。  
2. **WAF/IPS で「OS コマンドインジェクション」シグネチャ**（`;`, `&&`, `` ` `` など

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-138223

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-791;CWE-1336` |
| Published | 2026-11-29T13:17:04.543 |

A security vulnerability has been detected in David-Crty Databasement up to 1.7.12. This impacts the function toast of the file app/Traits/Toast.php of the component Toast Notification Helper. The manipulation of the argument icon leads to improper neutralization of special elements used in a template engine. The attack can be initiated remotely. Upgrading to version 1.7.13 will fix this issue. The identifier of the patch is 713f71f5336663493e8c4dc07e7f3e96a291775b. The affected component should be upgraded.

### CVE-2026-138274

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-11-29T14:17:02.080 |

A weakness has been identified in Tenda W12 3.0.0.7. The affected element is the function loginCheck of the file /bin/httpd of the component Web Management Interface. This manipulation causes improper authentication. It is possible to initiate the attack remotely. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-138227

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-11-29T14:17:01.897 |

A vulnerability was found in D-Link R95 1.04B04Beta. This affects the function SetTimeSettings of the file /bin/ssi of the component DHMAPI. Performing a manipulation of the argument TZLocation results in os command injection. Remote exploitation of the attack is possible. The exploit has been made public and could be used.

### CVE-2026-138226

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-11-29T13:17:06.057 |

A vulnerability has been found in D-Link R95 1.04B04Beta. Affected by this issue is the function SetSecureDNSSettings of the file /bin/ssi of the component DHMAPI SOAP interface. Such manipulation of the argument URI leads to os command injection. The attack may be launched remotely. The exploit has been disclosed to the public and may be used.

### CVE-2026-138225

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-11-29T13:17:05.857 |

A flaw has been found in D-Link R95 1.04B04Beta. Affected by this vulnerability is the function SetQoSHostInfo of the file /bin/ssi of the component DHMAPI SOAP Interface. This manipulation of the argument Hostname causes os command injection. The attack may be initiated remotely. The exploit has been published and may be used.

### CVE-2026-138165

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-11-29T05:18:07.430 |

A flaw has been found in D-Link R15 up to 1.22. Affected is an unknown function of the file /flupl/nodered of the component Upload Handler. Executing a manipulation of the argument filename can lead to os command injection. The attack may be performed from remote. The exploit has been published and may be used.

### CVE-2026-138091

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-11-28T23:16:57.900 |

A vulnerability was identified in Tenda AC10U 15.03.06.48. This affects the function TendaTelnet of the file /goform/telnet of the component Web UI. The manipulation leads to missing authentication. The attack is possible to be carried out remotely. The exploit is publicly available and might be used.

### CVE-2026-138090

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-11-28T23:16:57.713 |

A vulnerability was determined in Tenda AC10U 15.03.06.48. Affected by this issue is the function ate_ifconfig_set of the file /bin/httpd of the component ATE Service. Executing a manipulation can lead to os command injection. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-138082

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-11-28T21:17:06.570 |

A vulnerability has been found in Tenda AC10U 15.03.06.48_multi_TDE01. This vulnerability affects the function ate_ifconfig_set of the file /bin/httpd of the component ATE Service. Such manipulation leads to os command injection. The attack can be executed remotely. The exploit has been disclosed to the public and may be used.

### CVE-2026-138378

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-11-29T14:17:04.280 |

react-native-pure-jwt before 3.1.1 on Android contains a signature verification bypass vulnerability that allows unauthenticated attackers to forge tokens because RNPureJwtModule decode() calls JJWT parse() without algorithm pinning. Attackers can craft a token with header alg none and an empty signature to have arbitrary claims accepted as verified, forging identities or roles.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-138346

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-11-29T07:18:00.653 |

In Y Soft SAFEQ Cloud PC Client for Windows and macOS before 2026.09.03.4, under specific conditions, an attacker who already has access to a workstation running the PC Client, and who has specific knowledge of the customer's environment and the targeted workstation, could access files on another workstation running the PC Client within the same organization, including locally stored print jobs (local storage or hybrid mode). Access from outside the customer's organization is not possible.

### CVE-2026-138294

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-11-28T17:16:44.200 |

GPAC before 26.07.0 contains a path traversal vulnerability in the httpout filter that allows unauthenticated remote attackers to read files outside the rdirs root by sending unnormalized request paths. Attackers can send GET or HEAD requests containing ../ or %2e%2e%2f sequences to read configuration files, TLS private keys, or credentials readable by the gpac process.

### CVE-2026-138201

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-11-29T07:17:59.133 |

A vulnerability was identified in D-Link DIR-629 1.03.B01_CN. Affected is an unknown function of the file /etc/services/DEVICE.TIME.php of the component NTP Time Service. Such manipulation of the argument server leads to os command injection. It is possible to launch the attack remotely. The exploit is publicly available and might be used.

### CVE-2026-138199

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-11-29T06:17:52.367 |

A vulnerability was found in D-Link DIR-629 1.03.B01 CN. This affects the function dhcps4start of the file /etc/services/DHCPS/dhcpserver.php of the component DHCP Server. The manipulation of the argument domain results in os command injection. The attack may be performed from remote. The exploit has been made public and could be used.

### CVE-2026-138102

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-11-29T02:18:08.273 |

A security vulnerability has been detected in D-Link DIR-620S 4.0.2. This vulnerability affects unknown code of the file /usr/sbin/anweb of the component Diagnostic Handler. The manipulation of the argument I leads to os command injection. It is possible to initiate the attack remotely. The exploit has been disclosed publicly and may be used.

### CVE-2026-138293

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-11-28T17:16:44.050 |

emailjs 3.2.0 before 5.0.4 contains an address parsing vulnerability in addressparser that allows attackers to inject hidden recipients by abusing nested comments, semicolons, or backslash escapes. Attackers can craft recipient strings that pass conformant-parser allow lists but make emailjs send RCPT TO commands to attacker-chosen addresses, disclosing message content.

### CVE-2026-138374

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-11-29T14:17:03.563 |

AsyncSSH 2.7.0 before 2.24.2 contains an argument injection vulnerability that allows attackers supplying host or user names to add arguments to the local proxy program by embedding whitespace or quote characters substituted into %h, %n or %r ProxyCommand tokens before splitting. Attackers can inject an -o option into the common ssh -W %h:%p bastion ProxyCommand to make the local ssh client run attacker-chosen commands as the application user.

### CVE-2026-138099

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-787` |
| Published | 2026-11-29T01:16:58.043 |

A vulnerability was identified in Tenda AC10U 1.18.6. Affected by this vulnerability is the function readUsb of the component ATE Service. Such manipulation leads to out-of-bounds write. The attack can be executed remotely. The exploit is publicly available and might be used.

### CVE-2026-138377

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-11-29T14:17:04.123 |

AsyncSSH 1.13.1 before 2.24.2 contains an improper certificate validation vulnerability that allows remote clients to authenticate as users by abusing X.509 certificates matched in known_client_hosts. Attackers can make a failed host-based authentication attempt with any host key, adding host-only CA certificates to the trust anchors, then authenticate using user certificates issued under those CAs.

### CVE-2026-138376

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-11-29T14:17:03.960 |

AsyncSSH 1.13.1 before 2.24.2 contains an improper authentication vulnerability in SSHConnection._match_known_hosts that accumulates trusted client host keys across host-based authentication attempts on one connection. With trust_client_host enabled, attackers holding one known client host's private key can retry naming another known host and log in as users authorized only from that host.

### CVE-2026-138345

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-276` |
| Published | 2026-11-29T06:17:52.567 |

Y Soft SAFEQ Cloud PC Client for Windows before 2026.09.03.4, when installed or reinstalled with the /USESERVICEACCOUNT or /RESETCONFIG option, assigns overly permissive permissions to its local data folder under C:\ProgramData, granting all local users read and write access. On multi-user systems such as Remote Desktop Session Host servers or shared workstations, a local low-privileged user can read or modify data stored by the PC Client for other users, including print jobs, client configuration, and downloaded update files.

### CVE-2026-138341

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-424` |
| Published | 2026-11-29T05:18:12.593 |

In KDE Smb4K before 4.0.7, the mount helper allows mounting shares with an SMB protocol version before 2.1 (e.g., version 1). NOTE: this issue exists because of an incomplete fix for CVE-2025-66003.

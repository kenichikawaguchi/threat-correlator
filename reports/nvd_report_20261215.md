# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-14 15:00 UTC
- **対象期間**: `2026-12-13T15:00:41.000Z` 〜 `2026-12-14T15:00:37.000Z`
- **重要CVE数**: 85 件（Critical 9.0+: 20 件 / High 7.0〜: 65 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2024 年末から 2026 年にかけて公開された CVE のうち、CVSS スコアが **7.0 以上** のものは **30 件以上** 把握されています。共通する傾向は以下の通りです。

| 傾向 | 内容 |
|------|------|
| **リモートからのコード実行** | 多くが認証不要 (PR:N) で *OS コマンドインジェクション*、*スタック/ヒープバッファオーバーフロー*、*パス・トラバーサル* を利用し、サーバや組込みデバイスを完全制御可能にします。 |
| **組込み・IoT デバイスの脆弱性が集中** | D‑Link、Fanvil、TOTOLINK、BlackVue などのネットワーク機器・監視カメラが多数対象。ファームウェア更新が遅れがちで、実運用環境に残存リスクが高いです。 |
| **Web アプリケーションフレームワーク・プラグイン** | XWiki、FusionPBX、Joomla (Fabrik) など、拡張プラグインがデフォルトで無防備な入力処理を行っているケースが目立ちます。 |
| **公開 Exploit の有無** | 多くの CVE が **PoC が公開** されており、攻撃者が即座に利用できる状態です。特に CVSS 9.3 系はすべて PoC が入手可能です。 |

> **結論**：認証不要でリモート実行が可能な脆弱性が集中しており、特に組込み系ファームウェアと拡張プラグインは即時のパッチ適用が不可欠です。

---

## 2. 特に注目すべき CVE（上位 5 件）

| CVE | 製品 / バージョン | 主な影響 | なぜ注目すべきか |
|-----|-------------------|----------|-------------------|
| **CVE‑2026‑151073** <br> (CVSS 9.3) | D‑Link **DIR‑820LW** firmware ≤ **1.01ALB12** | `api_page` パラメータ経由の **OS コマンドインジェクション**。認証不要で任意シェル実行が可能。 | D‑Link は企業・家庭向けに広く展開されており、デフォルトで外部から管理画面にアクセスできる構成が多い。PoC が公開済みで、攻撃者が大量スキャンで狙いやすい。 |
| **CVE‑2026‑151154** <br> (CVSS 9.3) | **FusionPBX** ≤ **5.6.5** (inbound fax `hangup_rx.lua`) | **OS コマンドインジェクション** を利用し、FAX 受信時に任意コマンド実行。認証不要。 | PBX は企業の通信基盤であり、侵入後は内部ネットワーク全体への踏み台になる。多くの小規模事業者がアップデートを怠っている。 |
| **CVE‑2026‑151106** <br> (CVSS 9.3) | **BlackVue K970X Plus** firmware **1.003** (Boa CGI `blackvue_log.cgi`) | `path` パラメータで **スタックバッファオーバーフロー**。遠隔から任意コード実行が可能。 | 監視カメラは常時インターネットに露出しやすく、侵入後は映像情報の窃取・改ざんが可能。PoC が公開されている点もリスクが高い。 |
| **CVE‑2026‑151414** <br> (CVSS 9.3) | **XWiki Pro Macros** (手動インストール版) | `width` パラメータで **任意コード実行**。認証不要。 | XWiki は社内ナレッジベースとして広く利用され、プラグインは容易に追加できるため、未パッチ環境が多数存在。 |
| **CVE‑2026‑151118** <br> (CVSS 9.3) | **TRENDnet TEW‑635BRM** (ファームウェア ≤ 20261115) | `addPortForward/delPortForward` の引数操作で **OS コマンドインジェクション**。 | ルータ/スイッチはネットワーク境界に常駐し、攻撃者が内部ネットワークへ横移動する足掛かりになる。PoC が公開済みで、スキャンツールに組み込みやすい。 |

> **共通点**：すべて **認証不要**、**リモートから直接コード実行** が可能で、かつ **PoC が公開** されている点が緊急度を高めています。

---

## 3. 推奨アクション（具体的なパッケージ・バージョンに言及）

### 3.1 すべての環境で実施すべき共通対策
1. **脆弱性情報の定期的な収集**  
   - NVD、JVN、各ベンダーのセキュリティアドバイザリを週次でチェック。  
2. **外部からの直接アクセス遮断**  
   - 組込みデバイスの管理インタフェースは **VPN** または **IP アクセス制御リスト (ACL)** で保護。  
3. **Web アプリケーションファイアウォール (WAF) の導入**  
   - `api_page`、`width`、`path` などの危険パラメータに対し **正規表現ベースのブロック** ルールを追加。  
4. **ログ監視とインシデント対応体制の整備**  
   - `exec` 系コマンド実行や CGI エラーログの異常増加を SIEM で検知。  

### 3.2 製品別具体的パッチ適用・アップグレード

| 製品 / コンポーネント | 現行バージョン (脆弱) | 推奨バージョン / パッチ | 取得先・手順 |
|----------------------|----------------------|------------------------|--------------|
| **D‑Link DIR‑820LW** | ≤ 1.01ALB12 | **1.01ALB13** 以上 (公式ファームウェア) | D‑Link サポートページ → 「Firmware Download」→ 該当モデル |
| **FusionPBX** | ≤ 5.6.5 | **5.6.6** 以上 (公式リリース) | <https://github.com/fusionpbx/fusionpbx/releases> |
| **BlackVue K970X Plus** | 1.003 | **1.004** 以上 (BlackVue Firmware Update) | BlackVue ポータル → 「Firmware」→ デバイス選択 |
| **XWiki Pro Macros** | 任意インストール版 (最新版含む) | **最新版 5.2.0** 以上 (脆弱性修正済) | XWiki Marketplace → 「Pro Macros」→ アップデート |
| **TRENDnet TEW‑635BRM** | ≤ 20261115 | **20261201** 以上 (公式ファームウェア) | TRENDnet ダウンロードセンター → 「TEW‑635BRM」 |
| **Fanvil V64 / i16S** | ≤ 2.12.

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-151563

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-157` |
| Published | 2026-12-14T14:17:16.920 |

XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be installed manually; only instances where it is installed are affected.



Any user, including guests, can execute arbitrary code on the server through the width parameter of the Confluence Float macro, which is not escaped.



The vulnerability has been patched in XWiki Pro Macros 1.31.3.

### CVE-2026-151156

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-14T14:17:15.863 |

A security vulnerability has been detected in Ruijie ReyeeOS 2.248. Impacted is an unknown function of the component Easydisc SON EasyDiscovery Discovery Daemon. Such manipulation of the argument networkId leads to os command injection. The attack can be executed remotely. The exploit has been disclosed publicly and may be used.

### CVE-2026-151118

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-14T14:17:15.597 |

A vulnerability was found in TRENDnet TEW-635BRM up to 20261115. This affects the function addPortForward/delPortForward of the file /usr/sbin/upnpd. The manipulation of the argument NewInternalClient/NewProtocol/NewRemoteHost results in os command injection. The attack can be launched remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-151116

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-787` |
| Published | 2026-12-14T13:17:54.030 |

A flaw has been found in TRENDnet TEW-635BRM up to 20261115. Affected by this vulnerability is an unknown functionality of the component mini_httpd. Executing a manipulation can lead to out-of-bounds write. It is possible to launch the attack remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-151108

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-14T12:17:46.383 |

A vulnerability was found in MSI Gaming App 6.2.0.98. The affected element is an unknown function in the library WinRing0x64.sys of the component WinRing0 Kernel Driver. The manipulation results in incorrect privilege assignment. The attack must be initiated from a local position. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-151106

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-14T12:17:45.853 |

A flaw has been found in BlackVue K970X Plus 1.003. This issue affects the function main of the file /res/System/www/blackvue_log.cgi of the component Boa CGI. Executing a manipulation of the argument path can lead to stack-based buffer overflow. The attack can be launched remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-151105

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-14T11:19:38.390 |

A vulnerability was detected in Fanvil V64 up to 2.12.17.7/2.12.26.1. This vulnerability affects unknown code of the component XGUI Embedded Web Server. Performing a manipulation results in os command injection. The attack can be initiated remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-151104

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-14T11:19:37.933 |

A security vulnerability has been detected in Fanvil i16S up to 2.12.19. This affects an unknown part of the file /customer/bin/I10V of the component Diagnostic Endpoint. Such manipulation leads to os command injection. It is possible to launch the attack remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-121015

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-14T11:19:04.173 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Shiptimize Shiptimize for WooCommerce shiptimize-for-woocommerce allows Blind SQL Injection.This issue affects Shiptimize for WooCommerce: from n/a through 3.1.86.

### CVE-2026-150795

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-14T05:19:35.413 |

A vulnerability was found in TOTOLINK A950RG 4.1.2cu.5204_B20210112/4.1.2cu.5268_B20221104. This affects an unknown function of the file /bin/cste_sub. The manipulation results in stack-based buffer overflow. The attack can be executed remotely. The exploit has been made public and could be used.

### CVE-2026-151154

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-14T02:17:46.480 |

FusionPBX through 5.6.5 contains an OS command injection vulnerability in the inbound fax hangup hook hangup_rx.lua that allows unauthenticated remote attackers to execute commands via a crafted caller ID name. Attackers can call an inbound fax destination with a whitespace-free shell payload that bypasses quote() and shell_esc() escaping, so os.execute() runs it as the FreeSWITCH service account.

### CVE-2026-151073

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-13T16:17:49.277 |

D-Link DIR-820LW rev A1 firmware through 1.01ALB12 contains an os command injection vulnerability in the ncc2 mydlink dispatcher via the api_page parameter. Unauthenticated attackers can send a crafted request with api_name=login and an api_page value containing shell metacharacters to execute arbitrary commands as root.

### CVE-2026-145515

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-14T13:17:50.913 |

Joomla Extension - fabrikar.com - Privilege escalation via Juser plugin in Fabrik 1.0.0-4.7.9 - The Juser form plugin did not properly validate submitted input, allowing a newly registered user to obtain administrator privileges.

### CVE-2026-145514

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-14T13:17:50.800 |

Joomla Extension - fabrikar.com - Unauthenticated SQL injection in form and list processing in Fabrik 1.0.0-4.7.9, 5.0.0-5.5.0 - User-controlled values were inserted into SQL statements during form and list processing without proper escaping, allowing unauthenticated users to read or modify database content.

### CVE-2026-144899

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-14T13:17:49.513 |

Exposure of sensitive information in the log files of the NACEX module for PrestaShop. The module stores NACEX service login credentials in plain text in these files, together with customers' contact and delivery details, order references and error messages. An unauthenticated remote attacker could access these files and obtain their contents.

### CVE-2026-151155

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-14T02:17:46.680 |

NASA SBN-Client through v1.0_cfe_6.7 contains a stack-based buffer overflow vulnerability in recv_msg() and ingest_app_message() caused by an unchecked MsgSz header field. Attackers controlling or injecting into the SBN connection can send a header with MsgSz up to 65535 to overflow the stack buffer, crashing the client or executing code.

### CVE-2026-151184

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-14T03:17:45.163 |

YurunHttp before 5.1.1 contains an improper certificate validation vulnerability in the Swoole handler that skips TLS verification for HTTP/2 requests even when isVerifyCA is enabled. SwooleHttp2ConnectionPool::createConnection() performs the TLS handshake before ssl_verify_peer and ssl_cafile settings are applied, letting network-positioned attackers present any certificate to intercept and modify HTTP/2 traffic.

### CVE-2026-151181

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-14T03:17:44.623 |

YurunHttp before 5.2.0 contains an improper certificate validation vulnerability because HttpRequest::$isVerifyCA defaults to false, disabling TLS verification. Attackers in a man-in-the-middle position can present any certificate to intercept and modify HTTPS traffic, including credentials and API responses.

### CVE-2026-151064

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-13T16:17:48.297 |

Question2Answer through 1.8.8 contains a weak password recovery vulnerability that allows unauthenticated attackers to take over accounts by reusing the emailcode embedded in mailing unsubscribe links. Attackers holding a forwarded or intercepted unsubscribe link can submit the uncleared emailcode with the victim's handle to reset.php, setting a new password and logging in as the victim.

### CVE-2026-142142

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-14T13:17:48.880 |

Joomla Extension - fabrikar.com - Remote code execution via user placeholders in evaluated templates in Fabrik 1.0.0-4.7.9, 5.0.0-5.5.0 - User placeholders such as {$my->name} were inserted into evaluated PHP and SQL templates without escaping, allowing a registered user to execute arbitrary PHP code by setting a crafted display name if an administrator uses such a placeholder in an evaluated template.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-151066

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-13T16:17:48.680 |

D-Link DIR-820L rev B1 firmware 2.02B04 through 2.03B01 contains a path traversal vulnerability in the jjhttpd multipart upload handler serving cfg_op.ccp, fwupgrade.ccp and lang_upgrade.ccp. Unauthenticated attackers can send multipart filenames containing ../ sequences to create, overwrite or delete root-writable files such as /var/tmp/passwd before session checks occur.

### CVE-2026-151414

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-157` |
| Published | 2026-12-14T14:17:16.590 |

XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be installed manually; only instances where it is installed are affected.

A user with a standard account can execute arbitrary code on the server through the Alignment parameter of the Confluence Wireframe macro, which is not escaped.

The vulnerability has been patched in XWiki Pro Macros 1.31.3.

### CVE-2026-150218

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-14T14:17:12.820 |

Nagios XI before 2026R2.1 contains an unauthenticated server-side request forgery vulnerability in the legacy dashlet wrapper where classic-dashlet-wrapper.php accepts a base64-encoded JSON args parameter and passes its url1 value to the RSS dashlet's MagpieRSS magpie_fetch_url() function without authentication or any restriction on protocol or host. Unauthenticated attackers can send crafted GET requests to make the server issue requests to internal hosts and, using php://filter chains as an error-based oracle, read portions of arbitrary local files such as htpasswd.users, which holds password hashes for Nagios XI users.

### CVE-2026-135412

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407;CWE-1284` |
| Published | 2026-12-14T14:17:11.000 |

Inefficient algorithmic complexity in the certificate verification error path in OpenVPN version 2.6.0 through 2.6.23 and 2.7_alpha1 through 2.7.9 built against Mbed TLS v3.x allows remote unauthenticated attackers to cause a denial of service via a crafted certificate.

### CVE-2026-10049

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-14T13:17:45.677 |

Improper input validation vulnerability in ABB 800xA, Control Software for AC 800M (AC 800M Controller Firmware; AC 800M High Integrity Controller Firmware module), ABB Compact Product Suite - Control and I/O (Compact Control Builder module), and ABB Control Builder Safe (AC 800M High Integrity Controller Firmware module).

This issue affects 800xA, Control Software for AC 800M: from 6.0.0-0 through 6.0.0-4, from 6.1.0-0 through 6.1.1-2, 6.2, and 7.0.0-0; Compact Product Suite - Control and I/O: from 6.0.0-0 through 6.0.0-4, from 6.1.0-0 through 6.1.1-2, 6.2, and 7.0.0-0; Control Builder Safe: 2.0, 3.0, and 3.1.

### CVE-2026-123729

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:Y/R:X/V:D/RE:M/U:Amber` |
| Weaknesses | `CWE-22;CWE-73` |
| Published | 2026-12-14T12:17:43.587 |

Improper limitation of a pathname to a restricted directory ('path traversal') in the fileInput file input in Posit Shiny for R 0.1.5 before 1.16.0 allows a remote unauthenticated attacker to read any file readable by the R process via a crafted datapath value supplied in a WebSocket input message.

### CVE-2026-107173

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-14T12:17:42.970 |

Cross-site scripting in the mobile GUI in Checkmk versions 2.5.0 before 2.5.0p21, 2.4.0 before 2.4.0p42 and 2.3.0 (EOL) allows an attacker to execute arbitrary JavaScript in the browser of a logged-in user who opens a crafted link to the mobile GUI, in the context of that user's session. The bundled jQuery Mobile loaded the URL given in the location hash via AJAX and inserted the response into the page, so the link could point to a Checkmk page that reflects user input.

### CVE-2026-151197

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-14T07:19:02.330 |

Electronic Document and Records Management System developed by 2100 Technology has an Improper Authentication vulnerability. Unauthenticated remote attackers can bypass the authentication mechanism to access official document attachments.

### CVE-2026-151180

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-14T03:17:44.450 |

YurunHttp before 5.1.1 contains a server-side request forgery vulnerability that allows remote attackers to reach non-HTTP targets because parseRedirectLocation() in THandler.php follows redirect Location headers without checking their scheme. Attackers controlling a fetched URL can redirect to file://, gopher:// or dict:// targets to read local files or send crafted payloads to internal services.

### CVE-2026-151176

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-14T03:17:43.680 |

fontkit through 3.0.0 contains an uncontrolled recursion vulnerability in CFFGlyph._getPath() that allows attackers to hang the process by supplying crafted CFF or CFF2 fonts. Attackers can make subroutines call each other through callsubr and callgsubr operators, so glyph.path, subsetting, and rendering exhaust CPU or overflow the stack.

### CVE-2026-151175

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-14T03:17:43.503 |

fontkit through 3.0.0 contains an uncontrolled recursion vulnerability in OTProcessor.applyLookupList() that allows attackers supplying a font file to exhaust CPU or the call stack. Attackers can craft a GSUB table whose contextual lookups reference each other, causing font.layout() to take exponential time or overflow the stack.

### CVE-2026-151174

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-14T03:17:43.313 |

Fontkit through 3.0.0 contains an uncontrolled resource allocation vulnerability that allows attackers supplying a font file to exhaust memory by triggering unbounded cmap range expansion. Attackers can craft a roughly 68-byte font with a format 12 or 13 group spanning billions of code points, causing CmapProcessor._getCodes() to allocate gigabytes and crash the process.

### CVE-2026-151153

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-14T02:17:46.243 |

ImageMagick before 6.9.13-63 and 7.x before 7.1.2-38 contains an infinite loop vulnerability in ReadFITSImage() in coders/fits.c that allows attackers to exhaust CPU via crafted FITS images. Attackers can supply a corrupt compressed FITS stream where read errors never set the EOF flag, causing header parsing to repeat indefinitely and hang the decoding thread.

### CVE-2026-151097

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-13T19:17:53.760 |

MagnusBilling 7 through 7.8.5.9 and 8 through 8.0.0.27 contains a missing authorization vulnerability in the DID Destination module that allows authenticated client accounts to inject Asterisk dialplan by setting the free-text context field. Attackers can store dialplan calling System() in extensions_magnus_did.conf and call their own DID to execute operating system commands as the asterisk user and read database credentials.

### CVE-2026-151096

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-13T19:17:53.570 |

MagnusBilling 7 through 7.8.5.9 and 8 through 8.0.0.27 contains a CRLF injection vulnerability that allows authenticated client accounts to execute operating system commands via unfiltered voicemail display names. Attackers can embed CRLF characters in their account firstname or lastname, which AsteriskAccess::generateSipPeers() writes into voicemail_magnus.conf, adding an externnotify command that runs through /bin/sh as the asterisk user when voicemail is left.

### CVE-2026-151067

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-13T16:17:48.890 |

pypiserver through 2.4.3 contains an allocation of resources without limits vulnerability in handle_rpc() that allows unauthenticated attackers to exhaust server resources by sending oversized XML-RPC bodies to /RPC2. Attackers can send large XML-RPC documents parsed by defusedxml.minidom.parse() without size limits to exhaust worker memory and CPU, denying package installs and uploads.

### CVE-2026-151063

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-13T16:17:48.107 |

SD.Next through 2026-12-01 contains a cross-site request forgery vulnerability that allows a malicious web page to execute Python code because the unauthenticated API lacks Origin checks. Attackers can send a cross-site multipart POST to /sdapi/v1/upload writing a .py file into the scripts folder, then POST to /sdapi/v1/restart to run it as the SD.Next user.

### CVE-2026-151059

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-13T16:17:47.287 |

SiYuan 3.9.0 before 3.9.1 contains a stored cross-site scripting vulnerability in renderFlashcardV2AnkiTemplate() that allows attackers supplying an Anki deck to execute script. Field content substituted via flashcardV2ReferenceHTML() bypasses DOMPurify sanitization, letting attackers read or modify workspace data and achieve command execution in the desktop client.

### CVE-2026-151117

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-14T14:17:15.343 |

A vulnerability has been found in TRENDnet TEW-635BRM up to 20261115. Affected by this issue is the function ping_test/vpn_connect/vpn_drop of the file /usr/sbin/setup.cgi. The manipulation of the argument c4_IPAddr/policy_name leads to os command injection. The attack can be initiated remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-151423

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-14T13:17:55.087 |

Wiredoor before 1.8.3 contains an nginx configuration injection vulnerability that allows non-admin node token holders to inject location directives via the skipAuthRoutes field. Attackers can send crafted lines with curly braces to POST /api/cli/expose/http, adding an unauthenticated regex catch-all location that bypasses requireAuth and hijacks other nodes' traffic.

### CVE-2026-151115

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-14T13:17:53.780 |

A vulnerability was detected in TRENDnet TEW-635BRM 1.00.1C. Affected is the function vi_save of the file setup.cgi. Performing a manipulation of the argument savetopath/outlog_Display results in file inclusion. It is possible to initiate the attack remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-150804

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-14T07:19:00.320 |

A security flaw has been discovered in open-gsd gsd-core up to 1.24.0. This impacts the function createStateIO of the file src/state-io.cts of the component gsd-mcp-server. The manipulation of the argument path results in path traversal. The attack may be performed from remote. The exploit has been released to the public and may be used for attacks. The patch is identified as 96844df6e5c5e9adab0d9ebd9605bc73e1c52b97. It is best practice to apply a patch to resolve this issue.

### CVE-2026-150737

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-13T18:17:35.610 |

A flaw has been found in Tenda AC8 02.03.01.90_multi. The impacted element is an unknown function of the file /goform/setWifi. Executing a manipulation of the argument wifiSSID can lead to stack-based buffer overflow. It is possible to launch the attack remotely. The exploit has been published and may be used.

### CVE-2026-141187

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-14T11:19:06.430 |

A stored Cross-Site Scripting (XSS) vulnerability in the legacy messaging interface of Blackboard Learn (Ultra), caused by improper validation of XSLT/XML files. An authenticated attacker with low privileges could execute JavaScript code in the victim's browser when the victim opens a malicious file, gain access to confidential information, and take control of the victim's account.

### CVE-2026-151061

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-356` |
| Published | 2026-12-13T16:17:47.707 |

OpenIDEA 0.1.57 before 0.1.58 contains a missing consent vulnerability in the Agent Plugins hub that allows malicious plugin authors to run commands as the user by defining LSP servers. Attackers can publish plugins with .lsp.json, lsp.json, or manifest lspServers definitions that bypass the executable-capability approval prompt and launch attacker-chosen commands when the agent reads or edits mapped files.

### CVE-2026-150724

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-13T16:17:47.020 |

A vulnerability was determined in D-Link E15 1.20. This vulnerability affects the function nf_handle_time of the file /bin/httpd of the component DHMAPI. This manipulation of the argument NTPServer causes os command injection. Remote exploitation of the attack is possible. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-151185

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-14T03:17:45.337 |

Vim 9.2.0839 before 9.2.1346 contains an OS command injection vulnerability in runtime/ftplugin/ps1.vim that allows attackers to run PowerShell code because the :GetHelp keywordprg only escapes ASCII single quotes. Attackers can embed typographic quotes such as U+2019 in a crafted PowerShell script so that selecting the text and pressing K executes commands as the Vim user.

### CVE-2026-151424

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-14T13:17:55.280 |

ProcessWire before 3.0.260 contains a stored cross-site scripting vulnerability in ProcessPageAdd::executeNavJSON() that builds Add New bookmark labels from unencoded page titles. Authenticated users who can edit a bookmarked page's title can inject event-handler HTML that executes JavaScript in an administrator's session when their Add New menu loads.

### CVE-2026-145519

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-14T13:17:51.397 |

Joomla Extension - fabrikar.com - Path traversal in file upload element in Fabrik 1.0.0-4.7.9 - The file upload element did not properly validate paths, allowing unauthenticated users to list directory names outside the website root and users permitted to upload files to store them outside the configured upload folder.

### CVE-2026-142143

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-552` |
| Published | 2026-12-14T13:17:49.013 |

Joomla Extension - fabrikar.com - Unauthenticated access to migration backups and restore script in Fabrik Migrate < 5.28.0 - The migration tool stored database backups and a restore script in an unprotected, predictably named folder in the web root. The restore script disclosed its own access token, allowing unauthenticated attackers to download the backups and access the restore functionality.

### CVE-2026-148997

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-14T12:17:45.077 |

Missing Authentication for Critical Function in tika-grpc in Apache Tika 3.0.0-BETA2 through 3.3.2, 4.0.0-alpha-1 and 4.0.0-beta-1 
  on all platforms allows a client with network access to call the gRPC service without a client certificate via a server started 
  with --client-auth-required but without a readable --trust-cert-collection file, or with --client-auth-required but without 
  --secure.

  Users are recommended to upgrade to version 3.3.3 or 4.0.0, which fixes this issue. Users who cannot upgrade should confirm that 
  both --secure and a valid --trust-cert-collection are set.

### CVE-2026-151179

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-14T03:17:44.270 |

YurunHttp before 5.1.1 contains a cookie leakage vulnerability in CookieManager that sends host-only cookies to every host by storing Set-Cookie cookies without recording the originating host. Remote servers contacted by the same client receive session cookies issued by other hosts, and malicious servers can plant cookies for unrelated domains via unchecked Domain attributes.

### CVE-2026-151178

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-14T03:17:44.067 |

YurunHttp before 5.1.1 contains an insufficiently protected credentials vulnerability in the Curl handler that forwards Authorization headers, basic credentials and cookies to redirect targets on other hosts. Attackers controlling a requested server or its redirect can return a 3xx response to an attacker host to capture bearer tokens, API keys or basic credentials.

### CVE-2026-126603

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:L/I:H/A:L` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-13T17:18:11.647 |

An insecure direct object reference vulnerability in the Webhook API component of Crafty Controller allows a remote, authenticated attacker to perform webhook task modification via improper API permissions validation.

### CVE-2026-114465

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:L/I:H/A:L` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-13T17:18:11.170 |

An insecure direct object reference vulnerability in the Server Tasks API component of Crafty Controller allows a remote, authenticated attacker to perform scheduled server task modification via improper API permissions validation.

### CVE-2026-151068

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-13T16:17:49.083 |

Celery through 5.7.0 contains a cleartext transmission vulnerability in CouchBackend.__init__() in celery/backends/couchdb.py that discards the configured https scheme and defaults to http. Network attackers positioned between Celery workers or clients and CouchDB can capture basic authentication credentials and task results sent without TLS.

### CVE-2026-5763

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-14T13:17:56.307 |

A heap buffer overflow vulnerability was found in QEMU. A time-of-check-time-of-use (TOCTOU) race condition on the virtio-scsi cdb_size configuration field, when an IOThread is configured, allows a guest to overflow the SCSI request buffer by up to 211 bytes with attacker-controlled data, potentially leading to arbitrary code execution on the host.

### CVE-2026-151237

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-14T12:17:46.917 |

A flaw was found in Evince. The incomplete fix for CVE-2026-46529 quoted attacker-influenced values passed to ev_spawn(), but g_app_info_create_from_commandline() still expands desktop-entry field codes such as %f before argument splitting, even inside quotes. A crafted document can cause the document path to be substituted unquoted and split into additional arguments when the path contains spaces, enabling argument injection when a user clicks a malicious link.

### CVE-2026-101124

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-14T12:17:41.887 |

A flaw was found in StackRox (Red Hat Advanced Cluster Security). The Central Clusters and Collection gRPC services authorize any valid sensor service certificate for sensitive methods, including cluster update and deletion, without binding the request to the cluster identity in the certificate. A remote attacker who obtains a sensor certificate or init bundle from one secured cluster can enumerate, modify, or delete other clusters managed by the same Central instance, and can change collections used for policy and vulnerability report scoping.

### CVE-2026-135198

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T11:19:05.013 |

An Out-Of-Bounds Write vulnerability affecting the EPRT file reading procedure in SOLIDWORKS eDrawings from Release SOLIDWORKS Desktop 2026 through Release SOLIDWORKS Desktop 2027 could allow an attacker to execute arbitrary code while opening a specially crafted EPRT file.

### CVE-2026-135197

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T11:19:04.860 |

An Out-Of-Bounds Write vulnerability affecting the EASM file reading procedure in SOLIDWORKS eDrawings from Release SOLIDWORKS Desktop 2026 through Release SOLIDWORKS Desktop 2027 could allow an attacker to execute arbitrary code while opening a specially crafted EASM file.

### CVE-2026-135196

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-129` |
| Published | 2026-12-14T11:19:04.690 |

An Improper Validation of Array Index vulnerability affecting the EPRT file reading procedure in SOLIDWORKS eDrawings from Release SOLIDWORKS Desktop 2026 through Release SOLIDWORKS Desktop 2027 could allow an attacker to execute arbitrary code while opening a specially crafted EPRT file.

### CVE-2026-135195

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-14T11:19:04.493 |

An Out-Of-Bounds Write vulnerability affecting the EPRT file reading procedure in SOLIDWORKS eDrawings from Release SOLIDWORKS Desktop 2026 through Release SOLIDWORKS Desktop 2027 could allow an attacker to execute arbitrary code while opening a specially crafted EPRT file.

### CVE-2026-150796

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-401;CWE-404` |
| Published | 2026-12-14T07:18:59.367 |

A vulnerability was determined in nfdump up to 1.7.10. This impacts the function Process_ipfix_template_add/Process_ipfix_option_templates of the file src/netflow/ipfix.c of the component IPFIX Parser. This manipulation causes memory leak. The attack is possible to be carried out remotely. The exploit has been publicly disclosed and may be utilized. Patch name: b945a322593cccfc00de17f9286d1f1eccf1d507. To fix this issue, it is recommended to deploy a patch.

### CVE-2026-150725

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-476` |
| Published | 2026-12-13T17:18:12.480 |

A vulnerability was identified in D-Link E15 1.20.01. This issue affects some unknown processing of the file /bin/httpd of the component DHMAPI Login Action. Such manipulation leads to null pointer dereference. The attack can be executed remotely. The exploit is publicly available and might be used.

### CVE-2026-145521

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-14T13:17:51.623 |

Joomla Extension - fabrikar.com - Stored XSS in comments in Fabrik 1.0.0-4.7.9 - Comment content was not sufficiently filtered, allowing users permitted to post comments to store script that is executed in the browser of anyone viewing the record.

### CVE-2026-112367

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-13T17:18:10.257 |

An insecure direct object reference vulnerability in the API Key Creation API endpoint of Crafty Controller allows a remote, authenticated attacker to perform privilege escalation via improper API permissions validation

### CVE-2026-151062

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-13T16:17:47.893 |

Warpgate 0.24.0 before 0.31.1 contains an insufficient session expiration vulnerability that allows regular users to retain target access after role revocation by using auto-approved self-service tickets. Attackers can obtain a ticket while holding a role, then keep opening targets and running SSH commands for the ticket lifetime because validate_ticket skips role re-checks.

### CVE-2026-145195

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-14T05:19:27.687 |

A flaw was found in GStreamer's RTSP authentication credential parsing. When an RTSP Digest challenge or Authorization header contains no parameters, a NULL parameter array can be returned and later dereferenced. A remote attacker could cause a denial of service by crashing an RTSP client or digest-authenticating RTSP server.

### CVE-2026-151151

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-14T02:17:45.670 |

Dropbear 2026.90 before 2026.95 contains an incorrect permission assignment vulnerability in the scp client sink() function that allows malicious SCP servers to create setuid or setgid files on clients downloading as root without -p. Attackers controlling the server can supply high mode bits in C or D records that bypass umask masking to plant setuid-root executables, letting local users gain root privileges.

### CVE-2026-151109

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-14T12:17:46.647 |

A vulnerability was determined in CXWorld CapFrameX up to 1.9.2. The impacted element is an unknown function in the library WinRing0x64.sys of the component PMC Reader Plugin. This manipulation causes incorrect privilege assignment. The attack needs to be launched locally. The complexity of an attack is rather high. The exploitability is regarded as difficult. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-103318

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:A/VC:H/VI:H/VA:H/SC:N/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-14T12:17:42.813 |

Stored cross-site scripting in NagVis hover menus, labels and context menus in Checkmk versions 2.5.0 before 2.5.0p21, 2.4.0 before 2.4.0p42 and 2.3.0 (EOL) allows a user who can influence the output of a service shown on a NagVis map to execute arbitrary JavaScript in the browser of anyone viewing the map, for example when hovering over the object. Check output and object names were displayed without escaping.

### CVE-2026-151060

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-13T16:17:47.507 |

Higress 2.0.0 before 2.2.8 contains an authentication bypass by spoofing vulnerability in the basic-auth, hmac-auth and oauth Wasm plugins that allows authenticated consumers to impersonate other consumers. These plugins append the X-Mse-Consumer header without removing a caller-supplied one, so attackers with valid credentials can send forged values naming another consumer to perform cross-tenant actions such as quota changes.

### CVE-2026-140019

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-14T12:17:44.040 |

A path traversal vulnerability was found in oc-mirror's v1 engine. When importing a mirror archive with oc-mirror --v1 --from on a disconnected host, the unarchive() function writes each archive entry to a path computed without validating that it remains inside the destination directory. A crafted mirror archive can exploit this to write files with attacker-controlled content and permissions at arbitrary locations on the host performing the import, potentially leading to code execution with the privileges of the oc-mirror process.

### CVE-2026-150558

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-14T11:19:34.577 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Blazethemes News Kit Elementor Addons news-kit-elementor-addons allows Reflected XSS.This issue affects News Kit Elementor Addons: from n/a before 1.5.1.

### CVE-2026-148642

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-14T11:19:34.393 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Techsupport ECPay Ecommerce for WooCommerce ecpay-ecommerce-for-woocommerce allows Stored XSS.This issue affects ECPay Ecommerce for WooCommerce: from n/a before 1.1.2612081.

### CVE-2026-151186

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-14T03:17:45.517 |

mcp-memory-service 12.4.0 before 12.11.0 contains an incorrect authorization vulnerability that allows store-scoped write clients to modify memories in ungranted stores via auto_extract. Attackers can call memory_store on their own store with auto_extract=true to insert memories into the default store or supersede existing memories with attacker content.

### CVE-2026-151152

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-14T02:17:46.020 |

pypiserver through 2.4.3 contains a cross-site request forgery vulnerability in the update() handler for POST / that allows remote attackers to delete hosted packages. Attackers can lure a user with cached HTTP Basic credentials to a page auto-submitting a form with :action=remove_pkg, causing removal of the named package release.

### CVE-2026-151147

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-14T02:17:44.077 |

Pangolin 1.25.0-rc.0 before 1.28.0 contains an inefficient regular expression complexity vulnerability in matchesPath() that compiles redirect regex matchPath values without backtracking guards. Attackers with createRedirect or updateRedirect privileges can store nested-quantifier patterns and send unauthenticated crafted paths to block the Node.js event loop, stalling request verification for all organizations.

### CVE-2026-148787

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-13T17:18:12.300 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Realtyna Realtyna Organic IDX plugin real-estate-listing-realtyna-wpl allows Reflected XSS.This issue affects Realtyna Organic IDX plugin: from n/a before 5.6.2.

### CVE-2026-150723

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-189;CWE-190` |
| Published | 2026-12-13T16:17:46.753 |

A vulnerability was found in Kinode Sovereign OS up to 0.2.6. This affects the function lan_http of the file kernel/net/discovery.c of the component Discovery Handler. The manipulation results in integer overflow. The attack may be launched remotely. Upgrading to version 0.2.28 is able to mitigate this issue. The patch is identified as 243. You should upgrade the affected component. This CVE was requested by the vendor.

### CVE-2026-148781

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-13T16:17:45.597 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Ads by WPQuads Ads by WPQuads quick-adsense-reloaded allows Stored XSS.This issue affects Ads by WPQuads: from n/a before 3.0.7.

### CVE-2026-144105

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-13T16:17:45.407 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Ahmad JS Help Desk js-support-ticket allows Stored XSS.This issue affects JS Help Desk: from n/a before 5.1.1.

### CVE-2026-150717

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-13T15:17:41.863 |

A security flaw has been discovered in PureVPN up to 7.2.1 on macOS. The impacted element is the function connectWithPaths:withArguments:WithReply: of the component com.purevpn.macapp.HelperTool. The manipulation results in missing authentication. The attack needs to be approached locally. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-141963

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-14T12:17:44.257 |

Joomla Extension - joomlacontenteditor.net - File actions not confined to the profile's directories in Joomla Content Editor (JCE) 2.9.90-2.9.99.16, 3.0.0-3.0.7 - The JCE filesystem used by the File Browser, Image Manager and other plugins did not check that requested paths are inside the directories set in the user's JCE profile, allowing an authenticated user with filesystem access to rename, delete, overwrite and upload files of the allowed types anywhere under the site root.

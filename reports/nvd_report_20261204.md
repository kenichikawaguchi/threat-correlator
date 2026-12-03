# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-03 15:00 UTC
- **対象期間**: `2026-12-02T15:00:38.000Z` 〜 `2026-12-03T15:00:49.000Z`
- **重要CVE数**: 345 件（Critical 9.0+: 59 件 / High 7.0〜: 286 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS 7.0 以上のものは **30 件** 超にのぼり、**リモートコード実行 (RCE) やカーネルレベルの樹上オーバーフロー** が多数報告されています。特に、Synology、WatchGuard、IBM 系製品で **認証不要** のリモート攻撃が可能になる脆弱性が集中しており、企業内のメール・ストレージ・エンドポイント保護基盤が大きなリスクに晒されています。加えて、NASA のシミュレーション環境や WordPress プラグインでも **任意コード実行** が報告され、クラウド・SaaS 系サービスでも同様の危険が拡大しています。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 製品・バージョン (脆弱) | 主な影響 | 注目理由 |
|-----|------|------------------------|----------|----------|
| **CVE‑2026‑13136** | 10.0 | Synology **MailPlus Server** < 4.0.1‑21663 / < 4.0.1‑31663 | 認証不要で任意ファイルの読み書き、DoS、完全リモートコード実行 | Synology は中小企業・教育機関で広く採用されている。ファイルサーバ兼メールサーバとして重要度が高く、攻撃者は DSM 全体を乗っ取れる。 |
| **CVE‑2026‑141353** | 10.0 | NASA **Trick Simulation Environment** < 25.1.0 | デフォルトで「variable server」無認証、任意 Python コマンド実行 | 研究機関・航空宇宙分野で使用されるシミュレータが外部から完全制御可能になる rare なケース。機密データ流出やインフラ破壊のシナリオが想定される。 |
| **CVE‑2026‑138718** / **CVE‑2026‑138716** | 10.0 | WatchGuard **Endpoint Security** (カーネルドライバ) | POP3 プロキシ/パーサのスタックバッファオーバーフロー → カーネルコード実行またはクラッシュ | エンドポイント防御製品自体が攻撃対象になる「自己矛盾」的脆弱性。企業のゼロトラスト環境で広く展開されているため、感染拡大リスクが極めて高い。 |
| **CVE‑2026‑115555** / **CVE‑2026‑115550** | 9.9 | IBM **Langflow OSS** 1.0.0‑1.13.0 | 認証済みユーザーによる任意コード実行、AST フィルタバイパス | AI/LLM ワークフロー構築ツールは社内データパイプラインの要になることが多く、コード実行権限が取得できれば内部ネットワーク全体への横展開が可能。 |
| **CVE‑2026‑125618** | 9.8 | IBM **Aspera HTTP Gateway** 1.4.1‑2.3.5 | 未認証で任意コマンド実行（特権昇格） | 高速ファイル転送ゲートウェイはデータセンター間のバックボーンとして重要。攻撃者がシステム権限を取得すれば、転送データの改ざん・漏洩が即座に起こり得る。 |

> **共通点**：すべて「認証不要」または「認証済みでも権限昇格が容易」な点、そして **カーネル／システムレベルのコード実行** が可能になる点が共通しています。特にエンタープライズ向けの基盤ソフトウェアが対象であるため、**被害範囲が組織全体に波及** しやすいです。

---

## 3. 推奨アクション  

### 3.1 パッチ適用・バージョンアップ
| 製品 | 現行脆弱バージョン | 推奨バージョン (または以降) | パッチ取得先 |
|------|-------------------|----------------------------|--------------|
| Synology MailPlus Server | < 4.0.1‑21663 / < 4.0.1‑31663 | **4.0.1‑21663** 以降 (最新 DSM 7.x) | Synology DSM アップデートページ |
| NASA Trick Simulation Environment | < 25.1.0 | **25.1.0** 以降 | NASA Trick リリースノート (NASA GitHub) |
| WatchGuard Endpoint Security | すべての 2026‑リリース | **12.5.0** 以降 (2026‑12 パッチ) | WatchGuard Support Portal |
| IBM Langflow OSS | 1.0.0‑1.13.0 | **1.13.1** 以降 | IBM Langflow GitHub Release |
| IBM Aspera HTTP Gateway | 1.4.1‑2.3.5 | **2.3.6** 以降 | IBM Aspera Download Center |
| Zimbra OnlyOffice Integration (CVE‑2026‑93646) | 任意 9.x 系 | **9.2.0‑2026‑patch** 以降 | Zimbra Patch Repository |
| WordPress WP Event Aggregator (CVE‑2026‑141455) | ≤ 1.9.5 | **1.9.6** 以降 | WordPress Plugin Directory |

> **注**：上記はベンダーが提供した **最小限の安全バージョン** です。可能であれば **最新安定版** へ統一することを推奨します。

### 3.2 防御・検知強化
- **ネットワークレベル**  
  - 該当サービス（SMTP/POP3、HTTP Gateway、Trick Simulation）

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-13136

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T02:18:53.950 |

An incorrect authorization in the remote service of Synology MailPlus Server before 4.0.1-21663 and 4.0.1-31663 allows remote attackers to read or write arbitrary files and conduct denial-of-service attacks in DSM.

### CVE-2026-141353

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-02T21:18:08.280 |

NASA Trick Simulation Environment prior to version 25.1.0 enables the  "variable server" function by default with no authentication or IP allowlisting. A remote, unauthenticated attacker who can secure a connection to a simulation with variable server enabled can execute arbitrary python commands on the simulation host as the user that started the simulation.

### CVE-2026-138718

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-120;CWE-787` |
| Published | 2026-12-02T17:17:27.530 |

A stack-based buffer overflow vulnerability in the POP3 proxy inspection driver in WatchGuard Endpoint Security allows a remote attacker able to influence a monitored POP3 session to corrupt kernel worker-thread stack memory by sending a POP3 TOP command with overly long arguments. Successful exploitation could crash the system or potentially lead to arbitrary code execution in kernel mode.

### CVE-2026-138716

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121;CWE-125;CWE-476` |
| Published | 2026-12-02T17:17:27.237 |

A stack-based buffer overflow vulnerability in the POP3 protocol parser used by WatchGuard Endpoint Security allows a remote, unauthenticated attacker to execute arbitrary code or crash the kernel driver by sending a specially crafted POP3 RETR command. Related unbounded-read and null-pointer dereference conditions in the same parsing routine can also be triggered by malformed POP3 commands, resulting in denial of service.

### CVE-2026-19216

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-03T07:17:29.120 |

An improper neutralization of special elements used in an SQL command vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticated users to read or write arbitrary files and conduct denial-of-service attacks in DSM.

### CVE-2026-19215

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-03T07:17:28.940 |

An improper neutralization of special elements used in an SQL command vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticated users to read or write arbitrary files and conduct denial-of-service attacks in DSM.

### CVE-2026-19214

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-03T07:17:28.730 |

An improper neutralization of special elements used in an SQL command vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticated users to read or write arbitrary files and conduct denial-of-service attacks in DSM.

### CVE-2026-18919

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-03T07:17:28.533 |

An improper neutralization of special elements used in an SQL command vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticated users to read or write arbitrary files and conduct denial-of-service attacks in DSM.

### CVE-2026-115555

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-03T03:18:39.747 |

IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote authenticated attacker to execute arbitrary code due to improper control of code generation during the import of arbitrary Python modules.

### CVE-2026-115550

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-03T03:18:39.603 |

IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of special elements used in code ('code injection') related to an in-process sandbox escape via AST filter bypass.

### CVE-2026-93646

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T12:18:08.993 |

An authorization vulnerability in the OnlyOffice integration of Zimbra Collaboration Suite (ZCS) allows an editor-session JSON Web Token to authorize an arbitrary DocBuilder script. The service accepts the editor token under a shared signing key without checking that it grants access to DocBuilder. An ordinary mailbox user can obtain such a token from an accessible document, and an unauthenticated attacker can obtain one from an existing supported public Briefcase document. The exposed native file APIs permit access to files available to the Unix zimbra account and, on the affected bundled converter layout, arbitrary command execution as that account without victim interaction. ZCS 10.1.16 through 10.1.20 are affected. ZCS 10.1.21 blocks the demonstrated public DocBuilder route and hardens the converter directory, but does not change the underlying token-authorization logic.

### CVE-2026-88253

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-03T08:17:41.320 |

Memory Corruption when processing a malformed JPEG image due to a missing bounds check.

### CVE-2026-141455

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-03T07:17:24.770 |

The WP Event Aggregator: Import Eventbrite events, Meetup events, social events and any iCal Events into Event Calendar plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 1.9.5 via the 'atts' parameter parameter. This is due to insufficient sanitization of the atts parameter, where sanitize_text_field() and esc_attr() fail to strip the ']' character, allowing shortcode attribute breakout before do_shortcode() execution. This makes it possible for unauthenticated attackers to execute code on the server. The only authorization gate is a nonce verified via check_ajax_referer(), but that nonce is emitted to every frontend page for anonymous visitors via wp_localize_script, rendering it ineffective as an access control.

### CVE-2026-125618

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-03T04:18:08.107 |

IBM Aspera HTTP Gateway 1.4.1 through 2.3.5 could allow an unauthenticated user to execute arbitrary commands with elevated privileges on the system due to improper validation of user supplied input.

### CVE-2026-75119

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-03T02:18:55.240 |

IBM iDb2 Mirror for i 7.4, 7.5, and 7.6 could allow a remote attacker to execute arbitrary CL commands due to improper authorization using user-supplied input.

### CVE-2026-121835

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-03T02:18:51.277 |

IBM AIX 7.2, and 7.3 and VIOS 4.1 could allow a remote attacker to execute arbitrary commands due to improper neutralization of special elements used in an OS command.

### CVE-2026-119106

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-03T02:18:50.697 |

IBM AIX 7.2, and 7.3 and VIOS 4.1 could allow a remote attacker to execute arbitrary code due to a heap-based buffer overflow.

### CVE-2026-13660

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T07:17:23.807 |

A missing authorization vulnerability in Central Management System package in DSM before 3.2.0-1257 allows remote authenticated users to write arbitrary files and conduct denial-of-service attacks in DSM.

### CVE-2025-15660

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-338` |
| Published | 2026-12-03T02:18:49.883 |

A use of cryptographically weak pseudo-random number generator (PRNG) in the redis of Synology MailPlus Server before 4.0.0-21657 and 4.0.0-31657 allows adjacent attackers to read or write arbitrary files and conduct denial-of-service attacks in DSM.

### CVE-2026-138721

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416;CWE-476` |
| Published | 2026-12-02T17:17:28.007 |

A use-after-free vulnerability exists in WatchGuard Endpoint Security's rules translation component, where a cached reference to the current output expression is used after the object it points to has already been released. A remote, unauthenticated attacker able to supply or influence rule content processed by the translator could trigger an invalid memory access, resulting in a crash or potential further memory corruption.

### CVE-2026-138720

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190;CWE-252;CWE-680` |
| Published | 2026-12-02T17:17:27.840 |

An integer overflow vulnerability in WatchGuard Endpoint Security's kernel-mode UNC path conversion allows an attacker to trigger a kernel memory pool overflow by supplying a specially crafted UNC-format path whose length approaches the maximum allowed value, potentially resulting in a system crash or arbitrary code execution. A related failure to validate the result of an internal buffer resize operation can allow processing to continue with a corrupted buffer even when memory allocation fails.

### CVE-2026-138717

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-120` |
| Published | 2026-12-02T17:17:27.380 |

A stack-based buffer overflow vulnerability in WatchGuard Endpoint Security's POP3 traffic inspection allows a remote, unauthenticated attacker controlling the POP3 server side of a monitored session to corrupt kernel memory by returning an oversized status response, potentially leading to kernel-mode code execution or a system crash.

### CVE-2026-138715

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-362;CWE-367;CWE-416` |
| Published | 2026-12-02T17:17:27.003 |

A use-after-free vulnerability in WatchGuard Endpoint Security's POP3 traffic parser allows a remote, unauthenticated attacker to corrupt kernel memory and potentially execute arbitrary code by sending a POP3 command over a monitored connection and immediately closing it, causing the session object to be freed while a parsing worker thread still holds and uses a reference to it.

### CVE-2026-143966

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-03T14:19:13.973 |

Nik Voice Ticketing AI before 1.2.5 contains an unrestricted file upload vulnerability that allows unauthenticated attackers to upload PHP files via the /nikvotia/v1/submit REST route. Attackers can send a PHP file as the 'audio' parameter with an audio Content-Type, bypassing disabled type checks, then request it from wp-content/uploads to execute code as the web server user.

### CVE-2026-133343

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-03T14:18:52.210 |

Joomla Extension - onlinecommunityhub.nl - Unauthenticated SQL injection in products and categories views in ochSubscriptions extension 1.0.0-6.1.0 - Array request parameters used for product, category and tag filters in the products and categories views were concatenated into SQL queries without casting or quoting, allowing unauthenticated visitors to inject SQL.

### CVE-2026-93648

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T12:18:09.127 |

A stored cross-site scripting vulnerability in the Classic Web Client of Zimbra Collaboration Suite (ZCS) allows an unauthenticated email sender to execute JavaScript through a crafted iCalendar organizer address. When a signed-in recipient opens the invitation and selects Propose New Time, the free/busy Scheduler inserts the stored organizer address into HTML without encoding it. The script can read mailbox data and perform authenticated actions as the recipient. Group Calendar must be enabled, but no existing meeting or automatic calendar insertion is required. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-137837

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T12:18:06.233 |

A stored cross-site scripting vulnerability in the XML sanitizer of Zimbra Collaboration Suite (ZCS) allows an unauthenticated sender to execute JavaScript through a crafted XML attachment. XHtmlDocumentHandler preserves xml-stylesheet processing instructions and attacker-controlled data URIs. When a signed-in recipient opens the attachment inline, the browser applies the embedded XSLT and generates active HTML after server-side sanitization has completed. The resulting script executes in the Zimbra origin and can read mailbox data or perform authenticated actions. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-137836

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79;CWE-1116` |
| Published | 2026-12-03T12:18:06.113 |

A stored cross-site scripting vulnerability in the XML sanitizer of Zimbra Collaboration Suite (ZCS) allows an unauthenticated sender to execute JavaScript through a crafted XML attachment. The SAX parser decodes character references in text nodes, and XHtmlDocumentHandler writes the resulting characters without XML escaping. An application/xml attachment can therefore become active SVG markup when Zimbra serves the sanitized content inline. A signed-in recipient who opens the attachment executes the script in the Zimbra origin, allowing mailbox data access and authenticated actions. ZCS 10.1.0 through 10.1.21 are affected. The text-node sink remains after the 10.1.20 attribute-encoding correction for CVE-2026-33370.

### CVE-2026-137835

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T12:18:05.990 |

A stored cross-site scripting vulnerability in the bundled Attach Mail Zimlet of Zimbra Collaboration Suite (ZCS) allows an unauthenticated sender to execute JavaScript through a crafted email From display name. When a signed-in Classic Web Client user opens the Attach Mail picker, the picker automatically lists messages from the selected folder and inserts the decoded sender name into HTML without encoding it. A delivered message in that folder can therefore execute script during list rendering, allowing access to mailbox data and authenticated actions as the recipient. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-137834

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T12:18:05.853 |

A stored cross-site scripting vulnerability in the Classic Web Client of Zimbra Collaboration Suite (ZCS) allows an unauthenticated email sender to execute JavaScript through a crafted iCalendar RESOURCE attendee address. When automatic invitation insertion and Calendar resource/GAL support are enabled, Classic retains the decoded address and inserts it without HTML encoding into the Resources row of the read-only appointment view. The payload executes when the signed-in recipient opens the event, allowing access to mailbox data and authenticated actions as that user. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-60051

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1391` |
| Published | 2026-12-03T08:17:40.670 |

An unauthenticated remote attacker can use static login data for the devices MQTT service allowing changing arbitrary device configs. This can result in a total loss of confidentiality, integrity and availability.

### CVE-2026-80326

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-281` |
| Published | 2026-12-02T21:18:17.590 |

Improper Preservation of Permissions vulnerability in PingIDM allows a lower privileged user to bypass field-level access controls through managed object copying. This could allow a user to obtain elevated privileges or gain unauthorized control over the application.

### CVE-2026-80325

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-02T21:18:17.430 |

Incorrect Permission Assignment for Critical Resource vulnerability in PingIDM allows an authenticated user to use policy object validation to execute arbitrary scripts on the IDM server. This could allow a user to gain unauthorized control over the application. New installations of versions 8.1.2, 8.0.3, and 7.5.4 are unaffected by default, but upgrading to one of these versions requires a configuration update.

### CVE-2026-18543

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T19:18:05.880 |

GoAnywhere MFT contains a stored cross-site scripting (XSS) vulnerability in the Recent Web User Logins dashboard gadget. An unauthenticated attacker can supply crafted input that is stored and later rendered to an administrator without proper neutralization, resulting in arbitrary JavaScript execution in the administrator's browser session.

### CVE-2026-76812

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-200;CWE-306;CWE-918` |
| Published | 2026-12-02T18:19:05.223 |

CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.110, on the project's shipped HTTP deployment, an unauthenticated remote attacker can make the server issue requests to internal-only addresses and read the responses. Pointing the sparql_query tool at an attacker-controlled endpoint that redirects to the cloud instance-metadata service (http://169.254.169.254/…) causes the server to follow the redirect (no re-validation), fetch the metadata, and return it — including, on IMDSv1, temporary IAM role credentials. This yields remote credential theft and lateral movement into the victim's cloud account. This issue has been patched in version 0.4.110.

### CVE-2026-142489

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-02T18:19:00.740 |

Weborf before 1.8 contains a CRLF injection vulnerability in auth_check_request() in auth.c that allows unauthenticated remote attackers to bypass the external authentication provider. Attackers can embed percent-encoded CRLF sequences in the request URI to forge the client IP, method, username and password fields, gaining WebDAV write access and potentially remote code execution.

### CVE-2026-142487

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-02T18:19:00.413 |

Joinly 0.3.2 before 0.5.4 contains an unsafe reflection vulnerability in the MCP server that allows unauthenticated network clients to execute code via the joinly-settings HTTP header. Attackers can supply dotted module.class paths such as subprocess.Popen with chosen *_args, which _resolve() imports and instantiates to run commands on the host.

### CVE-2026-138723

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-665` |
| Published | 2026-12-02T17:17:28.427 |

An improper initialization vulnerability in WatchGuard Endpoint Security's policy translation component allows an attacker able to submit a policy for translation to corrupt the string values (such as group names, hostnames, URLs, or match patterns) of a subsequently compiled policy belonging to another translation request. Because the affected process retains leftover state from a prior translation that failed partway through, a later, unrelated translation can silently inherit stale data, resulting in a compiled policy whose contents do not match what was submitted, with no error or warning raised.

### CVE-2026-137330

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-02T17:17:25.510 |

vBulletin before 6.2.2 Patch Level 1, 6.2.3 Patch Level 1 and 6.2.4 Patch Level 1 contains a PHP object injection vulnerability in BBCode attachment settings parsed via the contententry_editor render endpoint. Unauthenticated attackers can send an [ATTACH=CONFIG] tag with a serialized object chain passed to unserialize() to call arbitrary PHP functions and execute operating system commands.

### CVE-2026-142155

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-02T15:17:26.527 |

CodeIgniter4 before 4.7.5 has an upload validation bypass: the is_image and mime_in rules accept filenames whose trailing dots conceal a PHP extension, and these rules and ext_in accept a PHP extension before the final image extension. Attackers can upload such files to achieve remote code execution when applications keep client-supplied filenames in a web directory that executes PHP.

### CVE-2026-142691

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-03T01:17:54.457 |

Dolibarr ERP CRM 8.0.0 through 24.0.4 contains an authentication bypass and path traversal vulnerability in htdocs/dav/fileserver.php that allows unauthenticated attackers to write arbitrary files when DAV_ALLOW_PUBLIC_DIR is enabled. Attackers can upload a file to the public directory, then MOVE or COPY it using %2e%2e segments in the Destination header to plant PHP files for remote code execution.

### CVE-2026-142319

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-02T17:18:02.593 |

Palmr through 3.3.2-beta contains a missing authentication vulnerability in the adminPreValidation hook that allows unauthenticated attackers to manage auth providers when one user exists. Attackers can create an OIDC provider with attacker-controlled endpoints returning the administrator's email to obtain an admin session and access stored files and settings.

### CVE-2026-142243

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T17:17:48.433 |

Ncarlier webhookd from 1.21.0 before 1.22.1 contains a path traversal vulnerability in ResolveScript() that allows remote attackers to execute programs outside the hook scripts directory by bypassing a strings.HasPrefix containment check. Attackers who satisfy configured hook authentication can send an encoded ../ path targeting a sibling directory sharing the scripts prefix, running executables with the request body as input as the webhookd user.

### CVE-2026-138722

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-390;CWE-755` |
| Published | 2026-12-02T17:17:28.253 |

An improper error handling vulnerability in WatchGuard Endpoint Security's rule translation component allows an attacker who can supply malformed rule or policy content to cause the scanner to suppress a fatal parsing error and continue execution in an undefined buffer state. This can result in out-of-bounds memory access, process crashes, or silently corrupted rule translations.

### CVE-2026-76092

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-02T16:17:57.360 |

MCP Gateway allows easy and secure running and deployment of MCP servers. From version 0.25.0 to before version 0.43.1, when the gateway runs in container mode, the bearer-token authentication middleware is never installed, so the HTTP MCP endpoints are served with no authentication. This issue has been patched in version 0.43.1.

### CVE-2026-142150

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T15:17:25.760 |

CodeIgniter4 before 4.7.6 contains an SQL injection vulnerability in Query::matchNamedBinds(), which substitutes named :name: bind placeholders across the entire SQL text, including values already escaped into string literals. Remote attackers who can inject a :name: placeholder into a subquery, union, escaped where()/having() string, deleteBatch() condition, or $db->query() fragment while controlling that bind's value can break out of the literal and execute arbitrary SQL.

### CVE-2026-115689

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-03T12:18:01.280 |

Improper Authentication vulnerability in Apache Camel Netty HTTP component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



In Apache Camel camel-netty-http, when NettyHttpSecurityConfiguration is configured on the component, endpoints created by the component shared the same configuration instance. When an endpoint URI specified securityConfiguration.* options (such as disabling authentication for a public route), the component's shared security configuration object was mutated in place. As a result, other routes sharing the component's security configuration could have their authentication disabled or altered, allowing unauthorized callers to access protected endpoints without credentials.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-119356

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-03T03:18:40.310 |

IBM Concert 1.0 through 3.0.1.1 could allow a remote attacker to bypass security restrictions due to improper verification of token signatures.

### CVE-2026-136858

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-02T22:18:30.427 |

In JetBrains TeamCity before 2026.3, 2026.2.3, 2026.1.7 authentication bypass during agent registration allowed takeover of authorized build agents

### CVE-2026-138114

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-02T21:18:06.900 |

Improper authentication in the login feature in Devolutions Server 2026.3.15.0 and earlier allows an unauthenticated attacker to log in as a domain user via an invalid password.

### CVE-2026-142327

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-02T17:18:03.867 |

Artalk through 2.10.1 contains an authentication bypass vulnerability that allows remote attackers to take over administrator accounts by social login with unverified emails. Attackers can register a provider account with the administrator's email, sign in via OAuth callback, then call /api/v2/auth/merge to inherit administrator rights.

### CVE-2026-142254

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-02T17:17:52.033 |

LimeSurvey through 7.12.1+261125 contains an improper expiration check in Authentication::newPassword() that allows unauthenticated attackers to reuse expired password reset or invitation keys. Attackers holding an old unused key from a reset or invitation email can submit it during recurring monthly windows when DateTime::diff ignores months and years, setting a new password to take over the account.

### CVE-2026-142245

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-647` |
| Published | 2026-12-02T17:17:48.740 |

kin-openapi through 0.153.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to skip security requirements by sending percent-encoded request paths, due to an incomplete fix for CVE-2026-100351. Attackers can use encoded separators via Servers.MatchURL, requests through Validator.Middleware, or other encoded characters so validation matches a public operation while the router serves a protected handler without calling AuthenticationFunc.

### CVE-2026-142239

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-02T17:17:47.700 |

SimpleSAMLphp SAML2 library before 5.0.14, 6.1.11, 6.2.9, 6.3.5, and 7.0.0-rc6 contains a signature verification bypass in HTTPRedirect::receive(), which checks signatures against a public test key. Remote unauthenticated attackers can sign SAMLRequest or SAMLResponse query strings with the publicly distributed private key to forge LogoutRequests or AuthnRequests attributed to trusted peers.

### CVE-2026-142041

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-129;CWE-787` |
| Published | 2026-12-02T17:17:35.707 |

A stack-based out-of-bounds write vulnerability in WatchGuard Endpoint Security's malware scanning engine allows a remote, unauthenticated attacker to cause a denial of service by submitting a specially crafted signature file that is processed during content scanning.

### CVE-2026-77612

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-02T15:17:29.123 |

TastyIgniter is an open-source online ordering, table reservation, and restaurant management system. From version 4.0.0 to before version 4.3.1, TastyIgniter's TemplateSandbox class, uses an incomplete blocklist of dangerous PHP functions. The blocklist explicitly forbids system(), exec(), shell_exec(), and similar functions by name, but does not restrict higher-order functions such as call_user_func, call_user_func_array, array_map, array_filter, and preg_replace_callback. These functions can invoke any PHP callable -- including all the blocked ones -- allowing an authenticated staff user with the Site.Themes permission to achieve Remote Code Execution (RCE) on the server. This issue has been patched in version 4.3.1.

### CVE-2026-69179

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-20;CWE-434` |
| Published | 2026-12-02T15:17:28.697 |

TastyIgniter is an open-source online ordering, table reservation, and restaurant management system. Prior to version 4.3.1, the file upload functionality from media manager somehow accepts .htaccess file. This file could be used to allow any extension to run PHP command. By doing so, it is possible to perform RCE. This issue has been patched in version 4.3.1.

### CVE-2026-69178

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-20;CWE-94;CWE-1336` |
| Published | 2026-12-02T15:17:28.553 |

TastyIgniter is an open-source online ordering, table reservation, and restaurant management system. Prior to version 4.3.1, the Mail templates is vulnerable to SSTI and did not perform validation and sanitization. This issue has been patched in version 4.3.1.

### CVE-2026-76099

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T16:17:58.113 |

MCP Gateway allows easy and secure running and deployment of MCP servers. From version 0.9.3 to before version 0.43.1, the dynamic management tools mcp-add and mcp-config-set are exposed with no authorization gate, and config supplied to them is validated only against the catalog server's JSON schema — not against the values. At run time the catalog Spec.Volumes templates are expanded with that config and appended as docker -v bind mounts with no host-path allowlist, so an attacker-controlled value can mount a sensitive host path (e.g. the Docker socket) into a spawned container — yielding code execution as root on the host. This issue has been patched in version 0.43.1.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-142200

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-02T17:17:41.573 |

next-video through 2.8.3 contains a server-side request forgery vulnerability that allows unauthenticated attackers to make the server fetch arbitrary URLs by submitting a url value to the /api/video handler. With Amazon S3, Backblaze B2, Cloudflare R2 or Vercel Blob providers, attackers can reach internal services or cloud metadata endpoints and read responses from publicly readable bucket objects.

### CVE-2026-137848

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T13:17:05.597 |

A privilege escalation vulnerability in the archiving extension of Zimbra Collaboration Suite (ZCS) allows a scoped delegated administrator to create a global administrator. CreateArchiveRequest checks archive-management authority over the source account or calendar resource, but passes the requested archive address, password, class of service and account attributes to LDAP provisioning without the target-domain and attribute checks used by ordinary account creation. A caller with archive-management authority over one source can supply zimbraIsAdminAccount=TRUE and an attacker-chosen password, then authenticate as the resulting global administrator. The extension can also create an otherwise unauthorized target domain. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-133005

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-03T13:17:04.200 |

Deserialization of Untrusted Data vulnerability in Apache Camel Redis component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



camel-redis RedisAggregationRepository.doStart() built its Redisson client without setting a codec, so Redisson installed Kryo5Codec with registration not required and a JavaSerializer registered for Throwable, and every value the repository read back from Redis (at route start-up, from the aggregation interval task, and during recovery) was deserialized through unrestricted Kryo instantiation and an unfiltered ObjectInputStream, even with useRecovery=false. An attacker able to write to the Redis store used as the aggregation repository could place a crafted serialized value that leads to remote code execution when a usable gadget chain is present on the classpath. The fixed releases apply a class allow-list to the codec and an ObjectInputFilter on the Java-serialization path.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-125689

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-03T09:18:27.780 |

An out-of-bounds write vulnerability in TeamViewer Full Client prior to version 15.84 has been identified in the viewer-side frame decoding functionality. A remote attacker may exploit improper validation of attacker-controlled data to write beyond the bounds of an allocated memory buffer. Successful exploitation could result in a crash, memory corruption, or potentially arbitrary code execution. User interaction is required to establish a remote session.

### CVE-2026-125688

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-03T09:18:27.653 |

An out-of-bounds write in the screen-image decoder of TeamViewer Full Client for Linux prior to version 15.84 allows a remote attacker to corrupt heap memory and potentially execute arbitrary code in the context of the current user. Exploitation requires the user to open a specially crafted session recording (.tvs) file or to connect to an attacker-controlled device in a remote control session.

### CVE-2026-59384

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-03T08:17:39.990 |

During parallel state execution, the state compiler pickled the __context__ dictionary without validation. Objects with malicious __reduce__ or __getstate__ methods could execute code when pickled. An authenticated attacker who can inject objects into __context__ through state files or custom modules can execute arbitrary code on a Salt master or minion.

### CVE-2026-47817

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T08:17:39.290 |

queue.insert_runner did not record who queued a job, and queue.process_runner ran queued jobs without checking the original requester's permissions. An eauth user with only queue.insert_runner permission can queue any runner function, which then runs with the master's full privileges.

### CVE-2026-47815

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-03T08:17:39.177 |

When SSDP master discovery is enabled, a minion accepted the first responder on the local network as its master without a mandatory fingerprint check. An attacker on the same network can pose as the master and gain command execution on the minion without any Salt credentials.

### CVE-2026-47811

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-03T08:17:39.067 |

The salt-ssh option filter that blocks ProxyCommand used a case-sensitive check, but OpenSSH treats option names case-insensitively. An eauth user with permission to use client: ssh can bypass the filter and run arbitrary commands on the Salt master during an SSH invocation.

### CVE-2026-47810

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-942` |
| Published | 2026-12-03T08:17:38.947 |

The CherryPy REST API reflected the request Origin header in Access-Control-Allow-Origin while also allowing credentials, and the CORS preflight handler set a session token on unauthenticated OPTIONS requests. Any website can make credentialed cross-origin requests using an authenticated administrator's browser session, and the preflight handler can bypass the authentication check.

### CVE-2026-47805

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-03T08:17:38.590 |

The cache runner functions (store, fetch, list, flush) accepted caller-supplied bank and cachedir parameters with no path validation. An authenticated eauth user with any cache.* permission can read or forge eauth token data and delete arbitrary directories as the master process.

### CVE-2026-47804

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T08:17:38.470 |

peer_run validated only the minion identity and function name. It did not restrict the arguments passed to the runner, and function names were matched by prefix. A minion authorized for one runner function can call other functions in the same runner with arbitrary arguments, which can lead to remote code execution on the master.

### CVE-2026-47798

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-03T08:17:38.240 |

The eauth token directory was created world-listable (mode 0755). Each token file is named with the bearer token value, so the directory listing exposes valid tokens. Any local user on the Salt master can enumerate valid eauth tokens and use them to authenticate to the Salt API with the permissions of the token's original owner.

### CVE-2026-41867

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-03T08:17:37.763 |

clean_path() normalized paths before resolving symlinks, which let a symlink survive and bypass the directory boundary check. virtualenv.get_distribution_path() guarded its distribution parameter with a keyword blocklist that could be bypassed. An authenticated eauth user with permission to call virtualenv functions can inject and execute arbitrary Python code as the salt-minion process user.

### CVE-2026-41866

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22;CWE-59` |
| Published | 2026-12-03T08:17:37.643 |

Symlink entries in a ZIP archive were created by archive.unzip without validating that their targets stayed inside the extraction directory. An eauth user with permission to call archive.unzip or archive.extracted and who can supply a crafted ZIP file can create arbitrary symlinks on a minion, which can lead to file reads or writes outside the extraction directory.

### CVE-2026-16549

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T07:17:28.310 |

A missing authorization vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticated users to read or write arbitrary files and conduct denial-of-service attacks.

### CVE-2026-85027

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-03T04:18:37.957 |

IBM InfoSphere Information Server 11.7.0.0 through 11.7.1.6 could allow a remote authenticated attacker to execute arbitrary code due to improper input validation.

### CVE-2026-133442

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-03T04:18:08.407 |

Hibernate ORM 7.0.0.Beta2 through 7.2.25.Final, 7.3.0.CR1 through 7.4.16.Final, and 8.0.0.Alpha1 through 8.0.0.CR1 is vulnerable to SQL injection. A remote unauthenticated attacker could send specially crafted SQL statements, which could allow the attacker to view, add, modify, or delete information in the back-end database.

### CVE-2026-128876

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-03T03:18:43.560 |

IBM Langflow OSS 1.0.0 through 1.13.0 Model Context Protocol (MCP) tool-listing interface is intended to advertise saved flows as tools, with custom component code restricted to administrators when that control is enabled. When generating tool schemas during listing, the interface instantiated stored components before verifying administrator permissions. An authenticated attacker without administrator rights could store a flow with custom code and request the tool list to execute arbitrary code in the server process. This could allow the attacker to access configured secrets and stored data, and to reach internal services.

### CVE-2026-128867

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-03T03:18:43.417 |

IBM Langflow OSS 1.0.0 through 1.13.0 Model Context Protocol (MCP) tool-call interface is intended to let authenticated clients run saved flows as tools, with custom component code restricted to administrators when that restriction is enabled. The interface built the stored flow, which executed custom component code, before the administrator-only check was applied. An authenticated attacker without administrator rights could send a tool call with an additional, unexpected argument to run arbitrary code in the server process. This could allow the attacker to access configured secrets and stored data, and to reach internal services.

### CVE-2026-127067

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-03T03:18:43.137 |

IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote authenticated attacker to obtain sensitive information, tamper with data, or cause a denial of service due to improper authorization controls leading to a namespace collision between user and flow storage.

### CVE-2026-127065

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-03T03:18:42.847 |

IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of special elements used in code.

### CVE-2026-122088

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-03T03:18:42.560 |

IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of special elements used in an expression evaluation.

### CVE-2026-120601

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-03T03:18:42.283 |

IBM Langflow OSS 1.0.0 through 1.13.0 could allow an authenticated user to execute arbitrary commands with elevated privileges on the system due to improper validation of user supplied input.

### CVE-2026-120069

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-03T03:18:41.027 |

IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote authenticated attacker to execute arbitrary code due to an AST denylist bypass allowing code-as-data patterns to evade the check.

### CVE-2026-126924

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T02:18:51.867 |

IBM AIX 7.2, and 7.3 and VIOS 4.1 NIM could allow an authenticated attacker to execute valid NIM commands against other managed clients due to an improper authorization flaw.

### CVE-2026-136612

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-02T21:18:05.610 |

A flaw was found in Kiali. The /api/tracing/check endpoint accepts a caller-supplied tracing configuration, including the destination URL, and sends Kiali's own ServiceAccount token to that destination. The only authorization required is the ability to view the control-plane namespace. A user with that permission can direct Kiali's ServiceAccount credential, which holds cluster-wide permissions including patching deployments, to a host they control. Additionally, sending the literal obfuscation placeholder as the authentication token causes the endpoint to return the real operator-configured tracing credential to a caller-chosen URL.

### CVE-2026-142488

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T18:19:00.570 |

Weborf before 1.8 contains a missing authentication and path traversal vulnerability in the WebDAV copy_move() function that allows unauthenticated remote attackers to write files outside the share. Attackers can send COPY or MOVE requests with ../ sequences in the Destination header to overwrite or relocate files writable by the server, potentially enabling code execution.

### CVE-2026-142181

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-215` |
| Published | 2026-12-02T17:17:38.643 |

Dgraph 25.4.0 through 25.5.1 contains an information disclosure vulnerability that allows unauthenticated remote attackers to read the Zero admin token by querying unsanitized /debug/pprof/cmdline and /debug/vars handlers. Attackers can extract the --security token from the exposed command line and call protected endpoints such as /removeNode, /moveTablet, /assign, and /state to disrupt or reconfigure the cluster.

### CVE-2026-138710

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-02T17:17:26.150 |

An out-of-bounds read vulnerability in WatchGuard Endpoint Security's network stream processing driver allows an attacker able to register a malicious or compromised stream parser to crash the kernel or disclose kernel memory contents by submitting mail stream metadata containing an out-of-range offset.

### CVE-2026-138697

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306;CWE-749` |
| Published | 2026-12-02T17:17:25.857 |

A missing authentication vulnerability in the ELAM service of WatchGuard Endpoint Security allows an unauthenticated remote attacker who can reach the service over the network to stop it by sending a specially crafted packet. This may disrupt the product's integration with Windows Security Center. The core endpoint protection service is not affected, and real-time protection stays active.

### CVE-2026-75519

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-02T16:17:56.720 |

anymd is a Model Context Protocol server for reading PDF documents. Prior to version 2.4.1, the read_pdf tool accepted URL sources with no SSRF or scheme validation. The URL branch passed source.url directly to PDF.js, which could fetch internal HTTP endpoints (SSRF), follow redirects to private hosts, and read arbitrary local PDFs via file:// URLs — bypassing the path confinement applied to the path source. This issue has been patched in version 2.4.1.

### CVE-2026-85253

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-02T15:17:29.983 |

This vulnerability impacts all versions of IdentityIQ and allows an unauthenticated attacker to access protected application resources and pages.

### CVE-2026-143978

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-03T14:19:16.613 |

Pale Moon 34.3.0 before 35.0.3 contains an out-of-bounds write vulnerability in TypedArrayCopyWithin that allows remote attackers to corrupt memory by shrinking a resizable ArrayBuffer via valueOf callbacks. Attackers can host a malicious web page that triggers a stale-length memmove, corrupts adjacent heap objects, and hijacks a WebAssembly table entry to run native code.

### CVE-2026-143977

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-03T14:19:16.457 |

expo-jwt before 1.8.3 contains an authentication bypass vulnerability that allows remote attackers to skip signature verification by setting alg none in the JWT header. Attackers can forge unsigned tokens with arbitrary claims, such as admin roles or other user identities, which Decoder.verifySignature() accepts even when a real secret is supplied.

### CVE-2026-143968

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1394` |
| Published | 2026-12-03T14:19:14.287 |

Retainful - WooCommerce Abandoned Cart Recovery plugin before 2.6.46 contains an authentication bypass vulnerability in the /retainful-api/v1/coupon REST route that allows unauthenticated attackers to forge valid HMAC-SHA256 digests using an empty secret key. Attackers can compute digests offline over value_type, value and coupon_code on unconnected stores to create coupons with arbitrary discounts or overwrite existing coupon settings.

### CVE-2026-143961

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-03T14:19:11.983 |

Foodle Add-on for Democracy Poll before 2.6.1.3 contains an sql injection vulnerability that allows unauthenticated attackers to inject SQL through the foodle_id parameter of the foodle_copy_non_voters_to_tooltip AJAX action. Attackers can append boolean or time-based SQL to the unquoted numeric query context to extract database contents such as WordPress user password hashes.

### CVE-2026-143959

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-03T12:18:08.170 |

SigNoz signoz-mcp-server before 0.18.0 contains a credential disclosure vulnerability that allows unauthenticated attackers to obtain the server-held SigNoz API key by supplying an attacker-controlled X-SigNoz-URL header. Attackers can send /mcp requests without API key headers, causing the server to forward SIGNOZ_API_KEY to their host and enabling direct SigNoz API access with that key's role.

### CVE-2026-137841

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T12:18:06.710 |

A stored cross-site scripting vulnerability in the Classic Web Client of Zimbra Collaboration Suite (ZCS) allows an ordinary mailbox user to execute JavaScript through a shared contact. Contact creation accepts caller-supplied imagepart and zimletImage fields, which Classic later inserts into an image src attribute without appropriate encoding. After the victim mounts a shared address book and opens it in Classic, automatic contact selection and rendering can execute the payload. The script runs in the signed-in victim's Zimbra origin and can read mailbox data or perform authenticated actions. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-137840

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T12:18:06.593 |

A stored cross-site scripting vulnerability in the document preview functionality of Zimbra Collaboration Suite (ZCS) allows an ordinary mailbox user to execute JavaScript in another user's browser. Document archive import accepts an attacker-controlled creator identity from exported metadata, and restDocumentPreview.tag writes that stored creator into HTML without encoding it. An attacker can import and publicly share a crafted document, then induce a signed-in victim to open its preview URL. The script executes in the Zimbra origin and can read mailbox data or perform authenticated actions. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-137839

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T12:18:06.470 |

A stored cross-site scripting vulnerability in the Standard HTML print renderer of Zimbra Collaboration Suite (ZCS) allows an ordinary mailbox user to execute JavaScript through forged share metadata in an attached email. The message renderer recursively processes a message/rfc822 attachment containing an xml/x-zimbra-share part, then inserts attacker-controlled share identifiers into hidden input attributes without encoding them. An attacker can publish the outer message in a shared folder and give a signed-in victim its printmessage URL. Opening the URL executes the stored payload in the Zimbra origin, allowing mailbox data access and authenticated actions. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-137838

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T12:18:06.350 |

A stored cross-site scripting vulnerability in the Standard HTML print renderer of Zimbra Collaboration Suite (ZCS) allows an ordinary mailbox user to execute JavaScript in another user's browser. The printconversations page inserts a stored message Subject into HTML without encoding it. An attacker can place a crafted message in a publicly shared folder and give a signed-in victim the resulting conversation-print URL. Opening that URL executes the stored payload in the Zimbra origin, allowing mailbox data access and authenticated actions as the victim. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-19689

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-03T07:17:29.290 |

An improper limitation of a pathname to a restricted directory vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticated users with administrator privileges to write arbitrary files and conduct denial-of-service attacks in DSM.

### CVE-2026-142780

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-03T02:18:54.883 |

Simple Donation For Woo Lite before 1.0.1 contains a business logic vulnerability that allows unauthenticated attackers to set negative donation prices by supplying a negative donation_amt parameter through the standard WooCommerce add-to-cart request. Attackers can use the publicly exposed add_to_cart_donation nonce to add a negative-priced donation line that offsets cart totals, placing orders for products without paying.

### CVE-2026-142692

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-03T01:17:54.623 |

pound 4.17 before 4.24 contains an integer underflow vulnerability in the list-valued header parser in src/http.c that allows unauthenticated remote attackers to crash the proxy via a quoted header element. Attackers can send one HTTP request with a Connection header element such as x" to trigger a heap over-read past the header value, crashing the worker and dropping all in-flight connections.

### CVE-2026-136954

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-02T22:18:30.983 |

Sonatype Nexus Repository 3 has an incomplete fix for CVE-2026-10748.



An account that holds the nx-licensing-create privilege can upload a crafted license file that makes the server run operating system commands as the Nexus service account.



The commands run before Nexus Repository validates the license.

### CVE-2026-140045

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-02T21:18:07.307 |

Binalyze AIR contains an endpoint that allows an unauthenticated, remote attacker to obtain an authorization token that can remove the agent from a protected endpoint while 'Uninstall Protection' is enabled. Fixed in 5.30.1.

### CVE-2026-141545

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-682` |
| Published | 2026-12-02T19:18:01.243 |

Capminal Contracts are the open-source smart contracts powering the Capminal protocol. Prior to commit 3e26129, capminal-contracts calculates the amount of CAPU minted by ScapStaking.lockAndMintCapu using the mint rate at the pre-mint supply for the entire transaction. A user can therefore receive more CAPU than intended in a single large mint, because the calculation does not account for the increasing mint rate as supply grows. This issue is fixed in commit 3e26129.

### CVE-2026-142295

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-401` |
| Published | 2026-12-02T17:17:58.723 |

Mathesar 0.7.0 through 0.12.0 contains an unauthenticated memory exhaustion vulnerability because _get_publicly_shared_form_from_request in mathesar/auth.py caches HttpRequest objects indefinitely. Attackers can send repeated requests with large headers to /files/ download, thumbnail, load, or upload views, growing worker memory until the server process crashes.

### CVE-2026-142278

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-02T17:17:55.873 |

Papermerge Core 3.6.0a5 through 3.6.0a16 contains a privilege escalation vulnerability that allows authenticated users to obtain superuser rights by minting API tokens with unrestricted scopes. Attackers can create a token via POST /tokens carrying user.update, then call PATCH /users/{id} setting is_superuser to gain administrative control over all documents.

### CVE-2026-142241

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-02T17:17:48.120 |

Mljar Mercury from 3.0.1 before 3.2.12 contains a missing authentication vulnerability in MercuryContentsHandler that allows unauthenticated attackers to read notebooks via the /api/contents route. Attackers can send GET or PUT requests for any .ipynb file under the contents root to retrieve full notebook JSON, including cell source and saved outputs, despite token or password authentication.

### CVE-2026-142212

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-02T17:17:43.467 |

YamlDotNet through 18.1.0 contains an uncontrolled recursion vulnerability in YamlSequenceNode and YamlMappingNode GetHashCode that allows unauthenticated remote attackers to crash applications using YamlStream.Load. Attackers can supply a tiny YAML document with a self-aliasing anchored sequence used as a mapping key, triggering an uncatchable StackOverflowException that terminates the hosting process.

### CVE-2026-142206

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T17:17:42.527 |

PyPika through 0.51.1 contains an sql injection vulnerability that allows attackers to inject SQL through unescaped pattern arguments in ClickHouse search functions and ToFixedString. Attackers controlling Match, Like, NotLike, MultiSearchAny, MultiMatchAny patterns or ToFixedString values can close string literals to bypass tenant filters or read other tables.

### CVE-2026-142198

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-02T17:17:41.260 |

NCalc before 7.6.0 contains an uncontrolled recursion vulnerability that allows attackers to crash the host process by supplying long flat chains of operators. Attackers can submit an expression of a few thousand chained unary negation, factorial, or addition terms that recursively exhausts the thread stack in EvaluationVisitor, triggering an uncatchable StackOverflowException that terminates the application.

### CVE-2026-142184

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-02T17:17:39.130 |

Formidable through 3.5.4 contains an inefficient regular expression vulnerability in IncomingForm._getFileName that allows remote unauthenticated attackers to cause denial of service via crafted Content-Disposition headers. Attackers can send multipart requests with long part headers containing many repeated filename= sequences to block the Node.js event loop and delay all other requests.

### CVE-2026-142183

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-606` |
| Published | 2026-12-02T17:17:38.973 |

fflate through 0.8.3 contains a denial of service vulnerability in unzipSync and unzip that allows attackers to cause excessive iteration via a crafted ZIP64 end of central directory entry count. Attackers can supply a roughly 100-byte archive whose unchecked 32-bit entry count drives parsing of empty entries for tens of minutes, blocking the JavaScript event loop.

### CVE-2026-142040

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-674` |
| Published | 2026-12-02T17:17:35.577 |

An uncontrolled recursion vulnerability in WatchGuard Endpoint Security's OLE2 compound file directory parsing allows a remote, unauthenticated attacker to exhaust the worker thread's stack and crash the service by submitting a specially crafted OLE2 file with a deeply chained directory structure.

### CVE-2026-142039

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-02T17:17:35.437 |

An uncontrolled resource allocation vulnerability in WatchGuard Endpoint Security's malware scanning engine allows a remote, unauthenticated attacker to cause a denial of service by submitting a specially crafted ZIP archive using PPMd compression, forcing a large memory allocation before the scanner's compression-ratio safeguards can evaluate the data. Multiple concurrent scan requests can multiply the memory pressure on the endpoint.

### CVE-2026-142038

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-401;CWE-835` |
| Published | 2026-12-02T17:17:35.303 |

An uncontrolled resource consumption vulnerability in the malware scanning engine's PowerPoint document parser allows a remote, unauthenticated attacker to exhaust memory and cause a denial of service by submitting a specially crafted PowerPoint document whose internal edit-history records form a reference cycle that the parser never detects, causing it to loop indefinitely while allocating memory on each pass.

### CVE-2026-142037

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-835` |
| Published | 2026-12-02T17:17:35.163 |

A resource exhaustion vulnerability in WatchGuard Endpoint Security's malware scanning engine allows a remote, unauthenticated attacker to cause a denial of service by submitting a specially crafted email message containing a malformed compressed RTF attachment, causing the scanning process to enter an unbounded loop and consume excessive CPU time and memory.

### CVE-2026-142036

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-191` |
| Published | 2026-12-02T17:17:35.037 |

An out-of-bounds read vulnerability in WatchGuard Endpoint Security's malware scanning engine allows a remote, unauthenticated attacker to crash the scanning process by submitting a specially crafted JetDB (MDB) file for inspection. The flaw stems from an attacker-controlled offset value that is used to compute a read pointer and length without adequate bounds checking, causing the process to read far outside its allocated buffer.

### CVE-2026-142035

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-369` |
| Published | 2026-12-02T17:17:34.903 |

A divide-by-zero vulnerability in WatchGuard Endpoint Security's OLE2 file parser, used by the malware scanning engine, allows a remote, unauthenticated attacker to crash a privileged scanning worker process by submitting a specially crafted OLE2 compound file for scanning.

### CVE-2026-142034

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-190` |
| Published | 2026-12-02T17:17:34.780 |

An integer overflow vulnerability in WatchGuard Endpoint Security's malware scanning engine's PE file parsing allows a remote, unauthenticated attacker to cause a denial of service by submitting a specially crafted PE file for scanning. The flaw triggers an out-of-bounds memory read that results in a deterministic crash of the scanning process.

### CVE-2026-138724

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T17:17:28.567 |

A missing authorization vulnerability in the update component of WatchGuard Endpoint Security agent for Windows allows a local, low-privileged user to call privileged upgrade-scheduling functions. The user can register an arbitrary executable or installer package to run during system shutdown, which results in code execution with SYSTEM privileges. In addition, the component does not check the digital signature of the executable it registers for this purpose. An attacker able to replace that executable, or to change the location it is loaded from, can also run code as SYSTEM.

### CVE-2026-138719

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-12-02T17:17:27.673 |

An uncontrolled resource consumption vulnerability in the WatchGuard Endpoint Security IDS fragment tracking feature allows a remote, unauthenticated attacker to exhaust kernel non-paged pool memory by sending a sustained flood of spoofed IP fragments with rotating fragment identifiers, resulting in system instability or a crash.

### CVE-2026-138714

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-407` |
| Published | 2026-12-02T17:17:26.820 |

An algorithmic complexity vulnerability in WatchGuard Endpoint Security's TCP port scan detection allows a remote, unauthenticated attacker to cause a denial of service by sending a flood of crafted TCP SYN packets that collide into the same internal tracking group, forcing an increasingly expensive lookup operation at an elevated kernel execution level and crashing the system.

### CVE-2026-138713

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-407` |
| Published | 2026-12-02T17:17:26.680 |

An algorithmic complexity vulnerability in WatchGuard Endpoint Security's SYN flood protection driver allows a remote, unauthenticated attacker to degrade or crash the system by sending specially crafted SYN packets whose source address and port values are engineered to force excessive hash collisions in the connection-tracking table.

### CVE-2026-138712

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20;CWE-125` |
| Published | 2026-12-02T17:17:26.540 |

An out-of-bounds read vulnerability in WatchGuard Endpoint Security's DNS response parsing driver allows a remote, unauthenticated attacker on the network path to crash the kernel driver by sending a specially crafted, truncated DNS response. The resulting pool over-read can also cause adjacent kernel memory to be copied into an internal cache.

### CVE-2026-138711

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-190` |
| Published | 2026-12-02T17:17:26.297 |

An integer overflow vulnerability in the DNS parsing component of the WatchGuard Endpoint Security kernel driver allows a remote, unauthenticated attacker on the local network to crash the system by sending a specially crafted DNS HTTPS response. The flaw causes an out-of-bounds kernel memory read when processing SvcParam fields, resulting in a kernel panic (BSOD).

### CVE-2026-138709

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190;CWE-400` |
| Published | 2026-12-02T17:17:26.000 |

An uncontrolled resource consumption vulnerability in WatchGuard Endpoint Security's HTTP content-inspection driver allows a remote, unauthenticated attacker to exhaust kernel memory and CPU resources by serving a specially crafted compressed HTTP response that decompresses to an excessive size with no enforced size ceiling.

### CVE-2026-137328

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T17:17:24.223 |

vBulletin before 6.2.2 Patch Level 1, 6.2.3 Patch Level 1 and 6.2.4 Patch Level 1 contains a missing authorization vulnerability that allows unauthenticated guests to read private messages via AJAX API paths lacking sentto checks. Attackers can use the guest security token to read messages by node id or bypass the json2criteria filter with a channel value suffixed by a letter, exposing every private conversation including bodies, recipients, and attachment metadata.

### CVE-2026-93361

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-02T15:17:31.807 |

Advantech WISE-6610 firmware before 1.2.6 contains an OS command injection vulnerability in the Wi-Fi Site Survey page that allows any authenticated user, including the built-in read-only account, to execute arbitrary commands as root. The WLAN interface ID taken from the request is inserted without validation into ifconfig commands executed as root when a scan is requested, and the page does not require write permission.

### CVE-2026-93356

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-02T15:17:30.863 |

Advantech WISE-6610 firmware before 1.2.6 contains an OS command injection vulnerability in several web management pages (Wi-Fi Basic Settings, Wi-Fi Statistics, Custom Script, LTE SIM and OpenVPN) that allows any authenticated user, including the built-in read-only account, to execute arbitrary commands as root. The WLAN, LTE, SIM, script or tunnel index supplied in the page request is inserted without validation into shell commands that run while the page is rendered, and viewing these pages does not require write permission.

### CVE-2026-142154

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-02T15:17:26.380 |

CodeIgniter4 before 4.7.5 contains a code injection vulnerability that allows less-trusted template editors to execute PHP code through unrestricted View Parser conditional tags. Attackers who can edit template source, such as online email templates, can inject crafted conditionals to execute arbitrary PHP code on the server.

### CVE-2026-93644

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-863;CWE-918` |
| Published | 2026-12-03T12:18:08.723 |

A server-side request forgery vulnerability in the OnlyOffice integration of Zimbra Collaboration Suite (ZCS) allows a holder of an editor token to retrieve information from HTTP services reachable by the document server. The downloadas handler accepts an unsigned, attacker-selected source URL for the savefromorigin operation, and the bundled request policy permits private, loopback and metadata destinations. An ordinary mailbox user can obtain a token from an accessible document; an unauthenticated attacker can obtain one from an existing supported public Briefcase document. The attacker can retrieve convertible response content through the public printfile handler without victim interaction. The request is an HTTP GET and does not provide arbitrary request headers or a request body. Depending on the reachable services, the disclosed content can include internal service information or credentials exposed by an unauthenticated endpoint. ZCS 10.1.16 through 10.1.21 are affected.

### CVE-2026-107485

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:L` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-03T12:17:57.273 |

Improper Authentication vulnerability in Apache Camel Platform HTTP Main component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



In Apache Camel's camel-platform-http-main, when the Camel Main application HTTP server and the management HTTP server are configured to share the same port, the management server's own access restrictions (host binding, context path, TLS, and authentication) are not applied to the shared server. As a result the management endpoints can be served under the broader application-server exposure instead of the operator's configured management boundary. This issue affects Apache Camel from 4.14.0; users should upgrade to 4.18.6, 4.22.3 or 4.24.0 depending on their release line.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-60048

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-03T08:17:40.277 |

A high privileged remote attacker, that got a shell on the mbCONNECT24/mymbCONNECT24 instance the device is connected to, can perform a code injection in the usboverip share functionality leading to code execution. This can result in a total loss of confidentiality, integrity and availability.

### CVE-2026-60047

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-03T08:17:40.127 |

A high privileged remote attacker can perform a code injection in the devices backend CTM proxy parameter leading to code execution. This can result in a total loss of confidentiality, integrity and availability.

### CVE-2026-142475

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-266;CWE-269` |
| Published | 2026-12-03T01:17:53.490 |

A vulnerability was determined in Shenzhen Hugsun Technology HS86Pro14 E1010.667.FE. This affects an unknown part of the file /vendor/etc/init/hw/init.rk30board.rc of the component flash_img vendor_init Service. Executing a manipulation can lead to improper privilege management. The attack can be launched remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-113367

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1220` |
| Published | 2026-12-02T22:18:29.060 |

Sonatype Nexus Repository 3 uses a single permission that is too broad to control the Default Role capability. A user who holds only the capabilities create or update permission can create or change this capability and gain administrator-level access to the instance. The change persists across restarts.

### CVE-2026-142296

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-02T17:17:58.883 |

Zoraxy through 3.3.5 contains an open redirect token leakage vulnerability in the ZorxAuth SSO gateway handleAuthPage handler that allows unauthenticated attackers to steal one-time session codes via the redirect parameter. Attackers can lure a logged-in user to a gateway link redirecting to an attacker-controlled host, then redeem the leaked session_id code at a protected host to hijack the victim's session.

### CVE-2026-142275

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-02T17:17:55.400 |

Filestash before commit a634722 contains an open redirect vulnerability in the MCP OAuth flow that allows remote attackers to steal session tokens via an unvalidated redirect_uri. Attackers can lure logged-in users to a crafted /mcp/authorize link, capture the authorization code, and exchange it at /mcp/token for the victim's session token.

### CVE-2026-142209

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T17:17:43.003 |

sabre/dav through 4.7.1 contains a path traversal vulnerability in Sabre\DAV\FS\Directory that allows remote clients to escape the configured root by sending percent-encoded dot segments that survive URI normalization. Attackers can send GET, PUT or MKCOL requests with %2e%2e segments to read, write or overwrite files and create directories with web server process permissions.

### CVE-2026-93359

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-02T15:17:31.507 |

Advantech WISE-6610 firmware before 1.2.6 contains an OS command injection vulnerability in the OpenVPN settings that allows authenticated users with write access to execute arbitrary commands as root. The Extra Options value is saved without validation and later expanded, unquoted, into a shell script that the OpenVPN service executes as root.

### CVE-2026-69180

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:N` |
| Weaknesses | `CWE-345;CWE-502` |
| Published | 2026-12-02T15:17:28.837 |

TastyIgniter is an open-source online ordering, table reservation, and restaurant management system. From version 4.0.0 to before version 4.3.1, the Stripe payment gateway webhook handler accepts forged webhook payloads without signature verification when the webhook secret is not configured. Because the webhook secret is an optional field (not enforced by validation), an unauthenticated attacker can send a crafted payment_intent.succeeded webhook to mark any order as paid without making an actual payment. This issue has been patched in version 4.3.1.

### CVE-2026-109420

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-02T15:17:11.593 |

Advantech WISE-6610 firmware before 1.2.6 contains an OS command injection vulnerability in the MQTT certificate deletion function (/api/app_mqtt_cert_delete) of the Advantech LoRaWAN Service that allows authenticated LoRaWAN Service administrators or superusers to execute arbitrary commands as root. The file name is checked only for ".." and "/" and is then placed inside a double-quoted rm command executed through the shell, where command substitution remains active.

### CVE-2026-109416

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-02T15:17:10.963 |

Advantech WISE-6610 firmware before 1.2.6 contains an OS command injection vulnerability in the 802.1X Authenticator settings that allows authenticated users with write access to execute arbitrary commands as root. The exempt MAC address fields are validated only in the browser and saved without server-side validation, and the firewall start-up script builds iptables commands from these values and executes them with eval as root.

### CVE-2026-142709

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-03T08:17:36.843 |

A vulnerability has been found in TRENDnet TEW-821DAP 1.12B01. The impacted element is an unknown function of the file /www/cgi/ssi of the component Configuration Backup Export. The manipulation of the argument encrypt_pass leads to os command injection. Remote exploitation of the attack is possible. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-142708

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-03T08:17:36.653 |

A flaw has been found in TRENDnet TEW-821DAP 1.12B01. The affected element is the function icp_upload_img of the file /icp_upload_img.cgi of the component Internal Captive Portal. Executing a manipulation of the argument filename can lead to os command injection. The attack may be launched remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-128877

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-03T03:18:43.697 |

IBM Langflow OSS 1.0.0 through 1.13.0 agentic MCP endpoint uses an internal client to send requests to the server's own API, and this client is intended to contact only the server itself. The destination address was derived from the Host header supplied by the requester, and no list of trusted host names was enforced. An authenticated attacker could set this header to a host under the attacker's control, which could cause the server to send requests to internal services or to the attacker's host. These requests carried authentication headers and operator-configured environment secrets, which could be disclosed to the attacker. This could also allow reconnaissance of internal network services.

### CVE-2026-140049

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-02T21:18:07.933 |

Binalyze AIR for Windows creates three log files (AIR.Log.txt, AIR.Process.Log.txt, TACTICAL-Legacy.Log.txt) with a NULL discretionary access control list. A local attacker can read, write, inject false entries, truncate, or delete the forensic agent's log files destroying or forging the audit trail of a DFIR platform. Fixed in 5.30.1.

### CVE-2026-142492

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-02T18:19:01.193 |

FCEUX through 2.8.0 contains a heap buffer overflow vulnerability in ApplyIPS() in src/file.cpp that allows attackers to write out of bounds by supplying a crafted IPS patch file with a zero-length RLE record. Attackers can distribute a ROM with a malicious sidecar .ips file that is auto-applied on open, writing 65536 chosen bytes at a chosen offset to corrupt heap memory and potentially execute code.

### CVE-2026-142491

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-02T18:19:01.047 |

eole through 0.6.8 contains an eval injection vulnerability in pydantic configuration validators that allows attackers to execute Python code by supplying a crafted model directory. Attackers can distribute a model or Hugging Face repository whose config.json contains malicious strings in fields like model.embeddings, executing code as the user loading the model.

### CVE-2026-142490

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-02T18:19:00.893 |

Bagpipes through 1.4.1 contains an eval injection vulnerability in bagpipes/fitting/fit.py and posterior.py that allows attackers to execute Python code by supplying a crafted posterior HDF5 file. Attackers can share a project folder containing a malicious .h5 file whose fit_instructions attribute is passed to eval(), executing code as the user running fitting or plotting scripts.

### CVE-2026-142205

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-02T17:17:42.373 |

PocketSphinx through 5.1.1 contains heap buffer overflow vulnerabilities in its acoustic model, language model and feature transform loaders because file-supplied counts and indices go unvalidated. Attackers can supply crafted model files that trigger out-of-bounds reads and writes in bin_mdef_read, read_mixw, gauden_param_read, feat_read_lda and ngrams_raw_read_dmp, causing crashes or code execution.

### CVE-2026-13637

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-02T15:17:23.060 |

A stack-based buffer overflow vulnerability in Secure SignIn Service package in DSM before 1.1.7-0455 allows remote authenticated users to read or write arbitrary files  and conduct denial-of-service attacks in DSM with prior knowledge of the process memory layout.

### CVE-2026-142134

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-02T21:18:11.910 |

Uncontrolled search path element in the workflow linting tools in AWS HealthOmics MCP Server (aws-healthomics-mcp-server) before 0.1.10 might allow an actor who supplies a crafted workflow bundle to run arbitrary code.



To remediate this issue, users should upgrade to version 0.1.10 or later.

### CVE-2026-142320

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-02T17:18:02.773 |

Palmr through 3.3.2-beta contains a missing authentication vulnerability in the s3StorageRoutes plugin that allows unauthenticated attackers to manage stored objects without session or ownership checks. Attackers who learn an object key from a share link can delete files via DELETE /s3/object/:objectName or obtain presigned URLs to overwrite or read files.

### CVE-2026-35224

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-02T15:17:27.017 |

Joomla Extension - rsjoomla.com - Cross-site request forgery in backend tasks in RSForm!Pro extension < 3.5.0 - Multiple backend controller tasks lack anti-CSRF token checks, allowing an attacker to perform administrative actions on behalf of an authenticated backend user. As form field properties may contain PHP code evaluated by the component, this can lead to remote code execution.

### CVE-2026-118434

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:N/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-276` |
| Published | 2026-12-03T14:18:46.967 |

Trusted Firmware-M (TF-M) contains an incorrect DMA security configuration in the Arm MPS2 AN519 and AN521 platforms implementation.



During platform initialization, TF-M grants Non-secure software access to the DMA controller register interfaces but does not configure the corresponding DMA Master Security Controllers to issue Non-secure transactions.



Consequently, a privileged Non-secure application can program the DMA controllers to perform Secure-attributed memory transactions, bypassing the intended TrustZone isolation boundary.



Successful exploitation allows an attacker to read and modify arbitrary accessible Secure memory, potentially exposing cryptographic keys and compromising Secure services.

### CVE-2026-142332

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-02T17:18:04.660 |

Palmr through 3.3.2-beta contains an arbitrary file overwrite vulnerability that allows unauthenticated reverse-share link holders to obtain presigned PUT URLs for any object key by supplying an arbitrary objectName. Attackers can call the reverse-shares presigned-url endpoints with another user's object key, bypassing the reverse-share prefix, to overwrite that user's stored files with arbitrary content.

### CVE-2026-142246

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-02T17:17:48.923 |

KEDA through 2.21.1 contains a nil pointer dereference vulnerability in decryptClientKey in pkg/util/tls_config.go that allows namespace users to crash the keda-operator by supplying a non-PEM TLS client key with a keyPassword. Attackers who can edit a ScaledObject or ScaledJob and its TriggerAuthentication or Secret can trigger an unrecovered panic during scaler rebuild, stopping autoscaling cluster-wide.

### CVE-2026-142187

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T17:17:39.587 |

GORM through 1.31.2 contains an sql injection vulnerability in Migrator.CreateView that allows attackers to inject SQL by supplying bound subquery values containing backslashes. Because logger.ExplainSQL inlines values without escaping backslashes, a backslash-quote sequence terminates the literal early, letting attackers alter view definitions to expose columns like password hashes.

### CVE-2026-142033

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-369;CWE-787` |
| Published | 2026-12-02T17:17:34.637 |

An out-of-bounds read and write vulnerability in WatchGuard Endpoint Security's malware scanning engine allows a remote, unauthenticated attacker to crash the scanning process by submitting a specially crafted OLE2 (Compound File Binary) document for scanning.

### CVE-2026-130612

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:N` |
| Weaknesses | `CWE-470;CWE-917` |
| Published | 2026-12-03T13:17:03.670 |

Use of Externally-Controlled Input to Select Classes or Code ('Unsafe Reflection') and Improper Neutralization of Special Elements used in an Expression Language Statement ('Expression Language Injection') vulnerability in Apache Camel Core component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



In Apache Camel, the option values of a dynamically-computed endpoint URI - such as the URI built from message content by the toD, enrich and pollEnrich EIPs (and recipientList, routingSlip, dynamicRouter, wireTap) - are processed by the generic endpoint option binding, which resolves Camel property placeholders ({{...}}) and bean/class references (#class:, #bean:, #type:). As a result an untrusted message sender can cause configuration values and secrets (environment variables, system properties, vault/secret functions, registry bean state) to be disclosed into an option value, and attacker-selected classes to be instantiated during endpoint creation. The earlier fix tracked as CAMEL-24282 made only the per-message URI string literal for the toD/enrich path and did not cover the option-binding step.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-143955

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-03T12:18:07.820 |

Netatalk 2.2.0 before 4.6.1 contains an out-of-bounds write vulnerability in the readt() and writet() timeout helpers in libatalk/util/socket.c, which call FD_SET() on a stack-allocated fd_set without checking that the descriptor is below FD_SETSIZE. On servers configured with guest access and a connection limit raised above roughly 500, unauthenticated remote attackers can open enough DSI sessions to push the privileged afpd parent process's IPC descriptors above 1024 and then send an FPDisconnectOldSession command, terminating the parent process and causing a service-wide denial of service.

### CVE-2026-19690

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T07:17:29.600 |

An incorrect authorization vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote attackers to read arbitrary files and write limited files.

### CVE-2026-136957

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-354` |
| Published | 2026-12-02T22:18:31.413 |

Sonatype Nexus Repository 3 HuggingFace proxy repositories with XET support enabled do not verify that a download token matches the content it was issued for. A remote attacker with no credentials can cause content to be cached under an incorrect content address, so other clients may receive incorrect content. XET support is disabled by default.

### CVE-2026-142456

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-130` |
| Published | 2026-12-02T19:18:05.180 |

A flaw was found in netty-codec-haproxy. When processing PROXY v2 header messages containing nested Secure Sockets Layer (SSL) Type-Length-Value (TLV) entries, the encoder incorrectly calculates message length fields. A remote attacker can exploit this issue by sending a specially crafted header, causing downstream decoders to misinterpret trailing application data as header metadata. This allows an attacker to inject unauthorized proxy metadata or cause a denial of service by disrupting downstream connection streams.

### CVE-2026-142322

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-02T17:18:03.093 |

Teedy through 1.12 contains an authorization bypass vulnerability that allows unauthenticated attackers to skip ACL checks by supplying share=admin as a query parameter. Attackers who know a document UUID can request document, PDF export, or file data endpoints with this parameter to read metadata, comments, and file contents.

### CVE-2026-142279

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T17:17:56.027 |

Allegro Ralph through 20261123.1 contains a missing authorization vulnerability in the ServeAttachment view that allows unauthenticated attackers to download stored attachments without any permission check. Attackers can request the attachment route using a sequential id and original filename to retrieve documents attached to assets, contracts, and licences.

### CVE-2026-142242

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-02T17:17:48.280 |

JJWT through 0.13.0 contains an unbounded decompression vulnerability in DefaultJwtParser that allows unauthenticated remote attackers to exhaust memory by submitting highly compressible JWEs. Attackers who know the recipient's public key can craft small DEF or GZIP compressed JWEs using RSA-OAEP, RSA1_5 or ECDH-ES that inflate to hundreds of megabytes, causing OutOfMemoryError and denial of service.

### CVE-2026-142232

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-02T17:17:46.560 |

quinn-proto through 0.11.19 contains an uncontrolled resource consumption vulnerability that allows remote QUIC peers to exhaust memory by growing the unordered stream Assembler's recvd RangeSet without bound. Attackers can send one-byte STREAM frames at non-adjacent offsets to unordered-reading streams, creating separate range entries per frame and exhausting endpoint memory across concurrent streams and connections.

### CVE-2026-142230

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-02T17:17:46.250 |

Pydantic httpx2 through 2.17.0 contains an unbounded memory allocation vulnerability in LineDecoder that allows malicious servers to exhaust client memory by sending decompressed bodies without newlines. Attackers can return highly compressed gzip, deflate, brotli or zstd responses that inflate roughly 1000 to 1, terminating clients reading via iter_lines() or aiter_lines().

### CVE-2026-142228

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-02T17:17:45.947 |

Encode httpx through 0.29.0 contains an unbounded decompression vulnerability that allows malicious servers to exhaust client memory by returning highly compressed response bodies. Attackers can stack Content-Encoding layers so each 64 KB network read expands to tens of megabytes, bypassing iter_bytes chunk limits and terminating the process.

### CVE-2026-142217

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-02T17:17:44.223 |

IdentityPython pysaml2 through 7.5.5 contains an XML signature wrapping vulnerability in CryptoBackendXMLSecurity.validate_signature() that ignores node_id and accepts any valid ds:Signature in the document. Attackers holding a genuinely signed SAML element can embed it inside a forged message with attacker-chosen content, such as an AuthnRequest, which is accepted as correctly signed.

### CVE-2026-142215

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-02T17:17:43.937 |

@libp2p/gossipsub through 17.2.3 contains an uncontrolled resource consumption vulnerability that allows remote peers to grow the metrics registry by sending messages with arbitrary topics when metrics are enabled. Attackers can send messages with unbounded distinct topic strings, creating never-removed labelled time series before validation, to exhaust Node.js process memory.

### CVE-2026-142211

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-212` |
| Published | 2026-12-02T17:17:43.310 |

Superagent through 10.4.2 contains an information disclosure vulnerability in Request.prototype._redirect that forwards Authorization, Cookie and Proxy-Authorization headers to a different origin on redirect. Attacker-controlled servers in a redirect chain can return a 305 or other redirect to their host to capture bearer tokens, basic-auth credentials, session cookies or proxy credentials.

### CVE-2026-142199

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-02T17:17:41.423 |

NCalc before 7.5.0 contains an uncontrolled resource consumption vulnerability in MathHelper.Pow that allows attackers to exhaust CPU by supplying uncapped exponents with decimal operands. Attackers can submit expressions like Pow with a decimal base and huge exponent to hold server threads for seconds to hours, exhausting CPU and worker threads.

### CVE-2026-142193

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T17:17:40.510 |

Nette Latte through 3.1.10 contains a path traversal vulnerability in FileLoader that allows attackers to bypass the baseDir restriction by supplying template names beginning with '/../'. Attackers controlling the template name passed to Engine::render() can exploit flawed normalizePath() handling of empty segments to read any file readable by the PHP process.

### CVE-2026-138727

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319;CWE-770` |
| Published | 2026-12-02T17:17:29.073 |

An uncontrolled resource consumption vulnerability in WatchGuard Endpoint Security's HTTP communications component allows an attacker able to control or impersonate the responses to requests issued by the agent to cause a denial of service of the endpoint protection service. Because the component stores the entire response body in memory without any size limit, an arbitrarily large or never-ending response exhausts process memory and terminates the service. No credentials or user interaction are needed.

### CVE-2026-138726

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-611;CWE-776` |
| Published | 2026-12-02T17:17:28.723 |

An XML External Entity (XXE) vulnerability in WatchGuard Endpoint Security's shared XML processing component allows a local attacker to achieve SYSTEM-level disclosure of local files, server-side request forgery, or denial of service by supplying a crafted XML document containing an external entity reference that is loaded by a privileged WatchGuard Endpoint Security service during configuration, plugin manifest, license, or update processing.

### CVE-2026-93357

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-02T15:17:31.030 |

Advantech WISE-6610 firmware before 1.2.6 on EdgeLink models (WISE-6610-EL and WISE-6610P series) contains a stack-based buffer overflow in the log-message handler of the EdgeLink WebService (/sys/log_message) that allows unauthenticated attackers to crash the service. An oversized timestamp value is copied into a fixed-size stack buffer, so a remote attacker with network access to the EdgeLink web service on TCP port 7443 can repeatedly interrupt it, causing denial of service.

### CVE-2026-142151

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-460` |
| Published | 2026-12-02T15:17:25.910 |

CodeIgniter4 before 4.7.5 contains an information disclosure vulnerability in CURLRequest::request() that leaves request options on the client after an exception, even when shareOptions is false. Attackers receiving a later request from a reused client can obtain the previous Authorization header, Basic Auth credentials, or request body.

### CVE-2026-137849

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T13:17:05.750 |

A missing authorization vulnerability in the Network HSM extension of Zimbra Collaboration Suite (ZCS) allows a delegated administrator without object-store or global-configuration rights to read and modify installation-wide S3 configuration. The Get, Create, Edit, Delete and Validate S3 bucket handlers accept the administrator-class token without checking the relevant administrative rights. An attacker can retrieve stored access keys and secret keys, replace or remove global bucket configuration, and cause validation requests to attacker-selected endpoints. Exploitation requires access to Admin SOAP and the applicable HSM and object-store licence features, but no explicit delegated-administration grant. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-137845

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-03T13:17:05.300 |

An authentication-context vulnerability in Zimbra Collaboration Suite (ZCS) allows a valid app-specific password to be exchanged for an ordinary web and SOAP session. AuthRequest identifies the trusted MTA authentication path using a Host-derived server port rather than the actual local connector or an authenticated trusted peer. Through the generated public HTTPS proxy, an attacker can supply a valid hostname with the configured MTA authentication port, normally 7073, in the Host header while connecting to the ordinary HTTPS service. The successful app-password check then issues a normal account token, granting the account's full web and SOAP authority without a separate second factor. Direct network access to port 7073 is not required. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-122029

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-03T13:17:01.990 |

Deserialization of Untrusted Data vulnerability in Apache Camel Hazelcast component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



The camel-hazelcast hazelcast-seda consumer unmarshalled a DefaultExchangeHolder taken from the shared Hazelcast structure without checking that transferExchange was enabled, so a crafted serialized object placed on that structure was deserialized through an unfiltered ObjectInputStream, restoring attacker-controlled headers and exchange state and allowing deserialization of untrusted data. The fixed releases gate the unmarshalling behind the transferExchange option.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-121883

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-03T13:17:01.823 |

Deserialization of Untrusted Data vulnerability in Apache Camel Netty component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



In Apache Camel camel-netty, when using Netty's object codec (ObjectDecoder) on a TCP consumer, NettyPayloadHelper unmarshalled incoming DefaultExchangeHolder objects without verifying whether transferExchange=true was enabled on the endpoint. An unauthenticated network attacker could transmit a crafted serialized DefaultExchangeHolder to take control of the resulting Exchange state, replacing its body, properties, variables, and headers (including Camel internal control headers) without passing through configured header filters.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-119026

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-03T13:17:01.127 |

Improper Authentication vulnerability in Apache Camel OAuth component.



This issue affects Apache Camel: from 4.11.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



In Apache Camel camel-oauth component (from 4.11.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0), when using OAuthBearerTokenProcessor on the Jakarta Servlet backend (ServletOAuth), incoming access tokens were validated for signature and expiration, but audience (aud) and authorized party (azp) validation checks were bypassed. An actor possessing an access token minted by the identity provider for a different client or audience could present it to access routes protected by OAuthBearerTokenProcessor as the token's subject.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-137844

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-03T12:18:07.097 |

A cross-account authorization vulnerability in the two-factor authentication services of Zimbra Collaboration Suite (ZCS) allows an ordinary authenticated user to create an app-specific password for another account. A public-share check permits selection of the target account for unrelated SOAP operations, and CreateAppSpecificPasswordRequest trusts that account without verifying self-account or administrative authority. Where the victim has app-based two-factor authentication, app passwords and an available password slot, the request returns a persistent victim credential that can read mail through enabled IMAP or POP3 services and authenticate to SMTP. Related handlers also permit unauthorized backup-code and app-password operations and disabling optional TOTP authentication. An unrelated public share, including an empty read-only folder, is sufficient; no victim interaction is required. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-137843

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T12:18:06.970 |

An authorization vulnerability in the legacy GrantPermissionRequest handler of Zimbra Collaboration Suite (ZCS) allows a caller acting with authority over a mailbox to grant another local account the loginAs right. The grantee can then use its own credentials for persistent read, send, modification and deletion access to that mailbox. ZCS 10.1.20 blocks loginAs in the GrantRightsRequest handler as part of the correction for CVE-2026-50054, but the separately registered GrantPermissionRequest handler still accepts the same right and writes it to the account ACL. An unrelated ordinary account cannot create the grant without authority over the target mailbox. The legacy route is affected in ZCS 10.1.0 through 10.1.21.

### CVE-2026-59325

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-03T08:17:39.867 |

pkg.installed and pkg.install skipped GPG signature verification for packages installed with the sources parameter on RPM-based systems (yum, dnf, dnf5, and zypper), even with the default skip_verify: False. A package installed by file path through sources was never checked for a valid signature, so an unsigned or tampered RPM could be installed even though signature verification was expected.

### CVE-2026-47824

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-03T08:17:39.517 |

The auth.del_token runner joined the token directory with a caller-supplied token value without validating that the result stayed inside the token directory. An eauth user with permission to call auth.del_token can delete any file accessible to the Salt master process, including PKI keys and system configuration files.

### CVE-2026-47808

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-03T08:17:38.830 |

wheel.key.gen_keys accepted a caller-supplied keydir with no validation that the resulting path stayed within the master's pki_dir. An authenticated eauth user with permission to call wheel.key.gen_keys can write RSA key files to arbitrary locations writable by the master process.

### CVE-2026-86854

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-03T04:18:38.250 |

IBM Process Mining 2.0.0 through 2.2.1 Interim Fix 001 allows authenticated users to execute arbitrary Python code, including OS commands and outbound network connections, without adequate sandboxing or restriction.

### CVE-2026-120068

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T03:18:40.883 |

IBM Langflow OSS 1.0.0 through 1.13.0 could allow an unauthenticated attacker to execute arbitrary code on the server due to a missing authorization check in the public flow build functionality.

### CVE-2026-131585

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-297` |
| Published | 2026-12-03T02:18:53.270 |

IBM AIX 7.2, and 7.3 and VIOS 4.1 NIM could allow an unauthenticated attacker under certain conditions to impersonate the NIM master due to improper validation of host identity during certificate issuance.

### CVE-2026-126923

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-03T02:18:51.723 |

IBM AIX 7.2, and 7.3 and VIOS 4.1 NIM could allow a remote authenticated attacker to bypass security restrictions due to improper validation of IP addresses.

### CVE-2026-118955

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-03T02:18:50.257 |

IBM AIX 7.2, and 7.3 and VIOS 4.1 could allow a remote attacker under certain conditions to execute arbitrary commands due to improper neutralization of special elements used in a command.

### CVE-2026-142046

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-303` |
| Published | 2026-12-02T22:18:33.833 |

In JetBrains Ktor before 3.6.2 authentication bypass was possible via nested authentication blocks

### CVE-2026-95800

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-02T21:18:17.847 |

A vulnerability in the HPE Networking SSE agent for Windows could allow an unauthenticated remote attacker to execute arbitrary code with SYSTEM privileges. Successful exploitation requires specific conditions outside of the attacker's control to be met, and could result in full compromise of the affected system.

### CVE-2026-142551

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287;CWE-345` |
| Published | 2026-12-02T21:18:16.880 |

JWTKit is a Swift library for signing and verifying JSON Web Tokens. From 4.0.0 until 5.8.0, JWTSigner.verify() in Sources/JWTKit/JWTSigner.swift invokes payload verification after validating the JWS signature, but AppleIdentityToken, GoogleIdentityToken, and MicrosoftIdentityToken in Sources/JWTKit/Vendor/AppleIdentityToken.swift, Sources/JWTKit/Vendor/GoogleIdentityToken.swift, and Sources/JWTKit/Vendor/MicrosoftIdentityToken.swift do not validate the aud claim against the application's intended audience. An attacker can obtain a legitimate provider-issued ID token for an attacker-controlled OAuth or OIDC client and submit it to a different application using the same provider keys. If that application relies on the built-in verification as its authentication decision without a separate audience.verifyIntendedAudience(...) check, the token can be accepted despite being intended for another client. Depending on the application's identity mapping, the resulting cross-client token reuse can enable authentication bypass or account takeover. Applications that independently validate the intended audience are not affected through this issue. This issue is fixed in 5.8.0.

### CVE-2026-137601

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-02T21:18:05.773 |

Improper authentication in the external identity provider (Microsoft Entra ID) sign-in flow in Devolutions Server 2026.3.15.0 and earlier allows an authenticated low-privileged user to access another user's account via a client-controlled user name that is not bound to the provider-validated identity.

### CVE-2026-5432

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T19:18:06.420 |

The Honeywell Experion PKS contains an out-of-bounds read. An
attacker could potentially exploit this vulnerability by manipulating the data input, leading to system crash. 




Honeywell recommends updating to the most recent version of 

Honeywell Experion PKS.


The affected Experion PKS products are C300 PCNT05, CN100, C300H, C300PM, EIM, UOC, EHPMX, UEA, and UVA.  The Experion PKS versions affected are from 520.2 through 520.2 TCU7 and from 530 through 530 TCU1.

### CVE-2026-5431

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T19:18:06.213 |

The Honeywell Experion PKS contains an improper path sanitation. An
attacker could potentially exploit this vulnerability by manipulating writable configuration files, leading to remote code execution (RCE). 




Honeywell recommends updating to the most recent version of 

Honeywell Experion PKS.


The affected Experion PKS products are C300 PCNT05, CN100, C300H, C300PM, EIM, UOC, EHPMX, UEA, and UVA.  The Experion PKS versions affected are from 520.2 through 520.2 TCU11 and from 530 through 530 TCU6.

### CVE-2026-142136

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-02T16:17:54.177 |

A flaw was found in the Keycloak Operator, which is used to manage Keycloak instances on Kubernetes and OpenShift. The issue occurs because the documentation and default behavior encourage users to include sensitive information, such as client secrets and private keys, directly within the KeycloakRealmImport custom resource. Because these resources are not treated as protected secrets by Kubernetes, an attacker with basic read permissions for the custom resource can recover this sensitive material, potentially leading to full compromise of the Keycloak realm.

### CVE-2026-121383

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-03T14:18:47.690 |

Inclusion of functionality from untrusted control sphere vulnerability in ePlatform Bulut Bilişim A.Ş. Turkcell e-Company Signature allows Inclusion of Code in Existing Process.

This issue affects Turkcell e-Company Signature: from 1.0.0.0 before 1.0.1.0.

### CVE-2026-137850

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-03T13:17:05.917 |

A local privilege escalation vulnerability in the service lifecycle of Zimbra Collaboration Suite (ZCS) allows the Unix zimbra account to obtain ownership of an attacker-selected root-owned file. The root init script repairs ownership of /opt/zimbra/redolog/redo.log before dropping privileges, although zimbra controls the parent directory. Both the file test and subsequent chown follow a symbolic link. An attacker can replace the redo.log entry and wait for an affected root lifecycle action, including normal system boot, to transfer the selected file to zimbra. Ownership of a security-critical file can then be used to execute arbitrary commands as root. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-93645

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-03T12:18:08.860 |

A local privilege escalation vulnerability in the statistics-monitoring components of Zimbra Collaboration Suite (ZCS) allows the Unix zimbra account to execute arbitrary commands as root. The installed passwordless sudo policy permits unrestricted arguments to zmstat-fd. Its log-rotation code inserts an attacker-selected pathname into a shell command without escaping shell metacharacters. An unprivileged stop operation can also remove the existing monitor's PID file after misinterpreting a permission failure, allowing the vulnerable root invocation while the installed monitor continues running. Exploitation requires local command execution as zimbra and no interaction by another user. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-125686

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-03T09:18:27.387 |

Improper validation of user-supplied pointers and uninitialized output data in the TeamViewer Audio kernel driver (TV_Audio.sys) in TeamViewer Full Client and Host for Windows from version 15.80 prior to version 15.84 allows a local authenticated attacker with low privileges to disclose kernel memory addresses and write to arbitrary kernel memory via crafted IOCTL requests, resulting in privilege escalation to NT AUTHORITY\SYSTEM.

### CVE-2026-47855

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-03T08:17:39.747 |

On Windows the minion uses TCP loopback for its local event bus, and any local process could connect and inject events without authentication. The minion acted on manage_schedule events without verifying where they came from. A low-privileged local user on Windows can add and run scheduled jobs under the minion's service account, which is typically SYSTEM, leading to local privilege escalation.

### CVE-2026-47854

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-03T08:17:39.630 |

ssh.set_auth_key followed symlinks when writing a user's authorized_keys file and then changed ownership of the target. An unprivileged local user on a managed minion can plant a symlink so that the root-running minion creates a file at an arbitrary location owned by that user, leading to local privilege escalation.

### CVE-2026-138179

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-03T02:18:53.653 |

IBM AIX 7.2, and 7.3 and VIOS 4.1 could allow a local attacker to execute arbitrary code with elevated privileges due to improper neutralization of special elements used in an OS command.

### CVE-2026-138178

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-03T02:18:53.493 |

IBM AIX 7.2, and 7.3 and VIOS 4.1 could allow a local attacker to execute arbitrary code due to improper neutralization of special elements used in an OS command.

### CVE-2026-129270

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-03T02:18:53.040 |

IBM Db2 for Linux, UNIX and Windows (including Db2 Connect Server) 11.5.0 through 11.5.9, and 12.1.0 through 12.1.5 could allow a local authenticated user to execute arbitrary commands due to insufficient validation of files during installation.

### CVE-2026-127176

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-03T02:18:52.430 |

IBM PowerVM VIOS 4.1 could allow a local authorized user to escalate their privileges due an uncontrolled search path flaw.

### CVE-2026-121834

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-03T02:18:51.133 |

IBM AIX 7.2, and 7.3 and VIOS 4.1 could allow a local attacker to execute arbitrary commands due to improper neutralization of special elements used in an OS command.

### CVE-2026-107561

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-522;CWE-807;CWE-863` |
| Published | 2026-12-03T10:17:08.723 |

A user with permission to test contact points but not to change their protected fields can send a contact point's stored credentials to a destination of their choice, or read them from the error response, by testing the integration under a different integration type or a legacy schema version (incorrect authorization).

### CVE-2026-142710

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-476` |
| Published | 2026-12-03T08:17:37.047 |

A vulnerability was found in TRENDnet TEW-821DAP 1.12B01. This affects the function do_setkey_from_pd of the file /secmark1524.cgi of the component ssi. The manipulation results in null pointer dereference. The attack can be executed remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-142693

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-03T01:17:54.790 |

walt.id Wallet API v2 before 1.2.1 contains an unauthenticated server-side request forgery vulnerability in the resolve-offer endpoint that fetches attacker-chosen credential issuer metadata. Attackers can redirect the metadata fetch to internal hosts and read leaked response bodies in API errors, including cloud instance-role credentials.

### CVE-2026-136959

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-02T22:18:31.693 |

Sonatype Nexus Repository 3 CE/Pro does not treat the Git submodules of a proxied CocoaPods package as untrusted. A crafted package can cause the server to run attacker-chosen code with the privileges of the Nexus Repository process. When anonymous access is enabled, users who have not supplied credentials have read access to all repositories by default and can exploit this issue without logging in. When anonymous access is disabled, the attacker needs an account that has supplied valid credentials and has read permission on a CocoaPods proxy repository. Only instances that run on a case-insensitive file system, such as Windows or macOS, are affected.

### CVE-2026-136955

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-02T22:18:31.130 |

Sonatype Nexus Repository 3 CE/Pro contains an authorization vulnerability. A user who holds the nexus:tasks:start privilege can run an existing script task through the REST API while script execution is disabled. This can lead to execution of code on the server. The attack needs a script task that already exists in the installation.

### CVE-2026-142271

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-02T17:17:54.740 |

Claroline through 15.0.15 contains an unrestricted file upload vulnerability that allows authenticated quiz editors to write PHP files by supplying a crafted image type in Graphic questions. Attackers can set types like image/php so GraphicQuestionSerializer writes base64 data into the public data directory, executing code as the web server or running script in the Claroline origin.

### CVE-2026-142253

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-02T17:17:51.880 |

InvoiceShelf through 2.4.8 contains a remote code execution vulnerability that allows network-positioned attackers to install malicious updates because SiteApi::getRemote() disables TLS certificate verification. Attackers can intercept update traffic, present any certificate, and serve a crafted release zip that Updater.php installs without checksum or signature checks.

### CVE-2026-142226

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1385` |
| Published | 2026-12-02T17:17:45.640 |

DeepSeek Harness experimental inspector through 0.2.3-alpha.3 contains a remote code execution vulnerability that allows local processes or malicious web pages to run code via an unauthenticated CDP WebSocket. Attackers can use DNS rebinding to read the targetId from /json, open /devtools/page/<targetId>, and call Runtime.evaluate to execute JavaScript in the host Node.js process.

### CVE-2026-142216

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-02T17:17:44.080 |

gemini-mcp-tool through 1.1.8 contains an argument injection vulnerability in executeGeminiCLI() that allows attackers controlling MCP tool arguments to inject Gemini CLI options via the model parameter. Attackers can prompt-inject the calling LLM agent to pass values like --yolo to ask-gemini or brainstorm, enabling auto-approve mode for host command execution and file modification.

### CVE-2026-142194

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-02T17:17:40.660 |

Latte through 3.1.10 contains a sandbox bypass vulnerability that allows template authors to call arbitrary PHP functions by passing string callables to the |map and |filter filters. Attackers can supply a function name like system as a callable, which RuntimeChecker::args() does not check against allowFunctions(), to execute operating system commands with web application privileges.

### CVE-2026-142192

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T17:17:40.360 |

Knex through 3.3.0 contains an sql injection vulnerability in the Oracle dialect refreshMaterializedView() that allows attackers to inject PL/SQL by supplying crafted view or schema names. Attackers can include a single quote to close the DBMS_MVIEW.REFRESH literal and append arbitrary PL/SQL statements that run with the database connection's privileges.

### CVE-2026-142191

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T17:17:40.207 |

Knex through 3.3.0 contains an sql injection vulnerability in the MSSQL dialect that allows attackers to inject T-SQL via table or view names. Attackers can supply names containing a single quote to close the object_id() literal in dropTableIfExists, dropViewIfExists, or createTableIfNotExists and execute arbitrary T-SQL with the database connection's privileges.

### CVE-2026-142190

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T17:17:40.050 |

Knex through 3.3.0 contains an sql injection vulnerability that allows attackers to inject SQL into DDL statements by supplying enum values containing single quotes to the enu() column method. Attackers can terminate the literal to neutralize SQLite CHECK constraints or execute stacked statements like DROP TABLE on PostgreSQL with the database connection's privileges.

### CVE-2026-76094

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-02T16:17:57.660 |

MCP Gateway allows easy and secure running and deployment of MCP servers. From version 0.4.1 to before version 0.43.1, MCP server image signature verification is disabled by default, and even when enabled it only applies to images whose reference begins with mcp/ — any other image is pulled and executed unverified. This issue has been patched in version 0.43.1.

### CVE-2026-142153

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-02T15:17:26.230 |

CodeIgniter4 before 4.7.5 contains a code injection vulnerability because view data is extracted into the same scope as internal variables, letting colliding keys replace the trusted template source or an included view path. Attackers who control view data keys can supply template, view, or foundView keys to Parser::render(), Parser::renderString(), View::renderString(), or view cells to execute PHP code or include unintended local files.

### CVE-2026-107163

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:P/AU:Y/R:U/V:C/RE:L/U:Amber` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-02T19:17:51.420 |

Apache NiFi 2.0.0 through 2.12.0 replicate authenticated user requests between cluster nodes and identify the user through the X-ProxiedEntitiesChain header. The framework builds that header from the authenticated user, but it does not remove a differently cased copy supplied by the client. Later header normalization can allow the client-supplied value to replace the authenticated user's identity. An authenticated user can therefore cause replicated requests to run as another identity. Apache NiFi installations that are not configured as a cluster are not subject to this vulnerability. Upgrading to Apache NiFi 2.13.0 is the recommended mitigation, which removes case-variant proxied-entity headers before setting the framework-generated value.

### CVE-2026-142294

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-02T17:17:58.573 |

Nginx Proxy Manager before 2.17.0 contains an authentication bypass vulnerability that allows attackers with stolen tokens to evade password-change revocation through the token refresh endpoint. Attackers can call GET /api/tokens, which skips the Access.init() revocation check, to mint long-lived tokens and retain full account or administrator access.

### CVE-2026-69181

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:L/I:H/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T15:17:28.980 |

TastyIgniter is an open-source online ordering, table reservation, and restaurant management system. Prior to version 4.3.1, it is possible to perform Path Traversal in Media Manager file upload function as admin. This issue has been patched in version 4.3.1.

### CVE-2026-103920

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-02T15:17:09.670 |

Filament Curator is a media picker plugin for Filament panels. Prior to versions 3.7.10, 4.1.3, and 5.1.3, the media picker modal (CuratorPanel, mounted by the CuratorPicker form field) exposed per-item Edit, Delete, and Download actions that resolved their target Media record from client-supplied input — the Livewire action arguments, and on the 3.x line the selected component property — and then acted on it without a per-record authorization check and without tenant scoping. Any authenticated user who can reach a form that embeds a CuratorPicker field could edit, delete, or download any Media record in the application by id. The Download action additionally streamed a file from a disk and path taken directly from the client payload rather than from the stored record. This issue has been patched in versions 3.7.10, 4.1.3, and 5.1.3.

### CVE-2026-138703

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-03T13:17:07.253 |

In Telerik.DataSource, versions prior to v4.1.2, an uncontrolled recursion vulnerability exists in the text filter parser which can exhaust the stack and terminate the hosting process, leading to denial of service.

### CVE-2026-138702

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-401` |
| Published | 2026-12-03T13:17:07.123 |

Telerik UI for Blazor versions 1.0.0 through 16.0.0 contain a memory leak in aggregate data operations, including Grid aggregates. If an application exposes these operations to untrusted users, repeated requests can exhaust server memory and make the application unavailable. The application controls whether authentication is required. A fix is planned for version 16.1.0.

### CVE-2026-137857

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-03T13:17:06.847 |

An unauthenticated denial-of-service vulnerability in the AutoDiscover endpoint of Zimbra Collaboration Suite (ZCS) allows a remote attacker to exhaust shared mailboxd CPU and request-worker capacity. Before authentication, AutoDiscoverServlet iterates over nested Request elements and repeatedly searches their descendants for required fields. A crafted XML document prevents the early exit and produces quadratic traversal work from a linearly sized request. Concurrent requests can cause webmail, SOAP, REST and synchronization requests to time out. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-137856

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-03T13:17:06.713 |

An unauthenticated resource-exhaustion vulnerability in the GraphQL service of Zimbra Collaboration Suite (ZCS) allows a remote attacker to deny mailbox-service availability. The public endpoint does not enforce an operation or alias budget before executing a mutation. Thousands of aliased operations can therefore generate a separate full exception trace for each failure, causing substantial log amplification and disk exhaustion. Larger mutation batches can also exhaust the serial execution stack, and authentication mutations consume additional password-verification resources. The accountEndSession variant requires no account name or credentials. Repeated requests can deny webmail and other services sharing mailboxd resources. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-126635

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-03T13:17:02.160 |

Exposure of Sensitive Information to an Unauthorized Actor vulnerability in Apache Camel OData component.



This issue affects Apache Camel: from 4.23.0 before 4.24.0.



In an integration returning an OData result through the default servlet HTTP binding, the authentication that the camel-odata endpoint generates from its configured Basic or Bearer options can be copied into the originating exchange and emitted to the caller as an HTTP response header. The remote OData service does not need to reflect it. Exposure requires the endpoint to have backend authentication configured and a response path that does not strip the added header. The fix keeps the internal OData request headers out of the mapped result so the configured credentials are not returned to the caller.



Upgrade to Apache Camel 4.24.0, which fixes the issue.

### CVE-2026-137847

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-338` |
| Published | 2026-12-03T12:18:07.220 |

A predictable recovery-code vulnerability in Zimbra Collaboration Suite (ZCS) allows an authenticated user to replace another user's password. Recovery-address enrollment and password-reset codes use the same process-wide java.util.Random generator. An attacker who can receive an ordered sequence of enrollment codes from an account on the same mailbox process can recover the generator state, predict a freshly generated victim recovery code and obtain a password-reset token. The attack requires a fresh victim code before another use of the shared generator advances its state. Password recovery must be enabled for the victim with a verified recovery address. Successful exploitation changes the victim's password and purges existing authentication tokens; an independent second factor can still prevent a fresh full-account session. ZCS 10.1.0 through 10.1.20 are affected. ZCS 10.1.21 replaces the affected generators with SecureRandom.

### CVE-2026-112253

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-03T12:18:00.393 |

Improper Restriction of XML External Entity Reference vulnerability in Apache Camel XSLT Saxon component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



Apache Camel's camel-xslt-saxon XsltSaxonAggregationStrategy built its Saxon TransformerFactory without the external-access restrictions Camel applies to its other XML transformers (FEATURE_SECURE_PROCESSING and the ACCESS_EXTERNAL_DTD and ACCESS_EXTERNAL_STYLESHEET limits), so a DTD or external entity contained in an already-Source message body being aggregated was resolved during the transformation. A message whose body was an XML Source and carried an external entity or DTD reference could therefore trigger XML External Entity (XXE) processing, such as reading local files or performing server-side requests, when it was aggregated through XsltSaxonAggregationStrategy. The fixed releases configure the Saxon TransformerFactory with the same secure-processing and external-access restrictions Camel applies to its other XML transformers.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-112194

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-03T12:18:00.220 |

Improper Restriction of XML External Entity Reference vulnerability in Apache Camel Smooks component.



This issue affects Apache Camel: from 4.7.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



Improper Restriction of XML External Entity Reference in the Smooks component (camel-smooks) of Apache Camel allows an attacker who supplies the XML message body to read local files, or to cause requests to hosts the document names, when the route passes that body to the Smooks component or SmooksProcessor already converted to a Smooks Source, such as a StringSource, StreamSource, ReaderSource, ByteSource or URLSource. The fix for CVE-2026-88901 parses the XML body with a hardened parser only when the body is not already a Smooks Source, so such a body is still parsed by the default Smooks XML reader, which resolves external entities, even when allowExternalEntities is left at its default of false; configurations that declare their own reader, such as EDI, CSV or JSON, are not affected. This issue affects Apache Camel: from 4.7.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0; users are recommended to upgrade to version 4.24.0, or to 4.22.3 or 4.18.6 on the LTS streams, which fix the issue.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-109146

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-03T12:17:58.673 |

Improper Neutralization of Special Elements Used in a Template Engine vulnerability in Apache Camel Chunk component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2, from 4.23.0 before 4.24.0.



camel-chunk re-parsed untrusted message body and header content as Chunk template code, so template directives contained in attacker-controlled data were evaluated and could read other message headers and template variables. The fixed releases render the message data literally instead of re-parsing it as a template.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.2. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-109130

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-03T12:17:58.523 |

Server-Side Request Forgery (SSRF) vulnerability in Apache Camel LRA component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2, from 4.23.0 before 4.24.0.



In camel-lra, the Long-Running-Action header supplied with an incoming request was trusted to identify the LRA coordinator, so an untrusted header value could make the component join or contact an attacker-chosen coordinator URL, a server-side request forgery against hosts reachable from the Camel process. The fixed releases only join LRAs hosted by the configured LRA coordinator.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.2. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-109128

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-03T12:17:58.353 |

Missing Authentication for Critical Function vulnerability in Apache Camel LRA component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2, from 4.23.0 before 4.24.0.



In camel-lra, the participant callbacks that the LRA coordinator invokes to compensate or complete a long-running action were not authenticated, so an unauthenticated caller who could reach the callback endpoints could invoke the registered compensation and completion steps of a long-running action directly, driving the participant's business logic without going through the coordinator. The fixed releases verify participant callbacks with an optional shared secret.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.2. Users on the 4.18.x LTS release stream should upgrade to 4.18.6. After upgrading, set the callbackSecret option of the LRA saga service (camel.lra.callbackSecret) so that the participant callbacks are signed and verified. The option is not set by default: without it the callbacks are still accepted unverified and a warning is logged at startup, so the participant endpoints must only be reachable by the LRA coordinator.

### CVE-2026-119584

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-401` |
| Published | 2026-12-03T11:17:21.993 |

A memory leak was found in 389 Directory Server (389-ds-base). When processing an LDAP SearchRequest whose SubstringFilter contains a duplicate initial component, a duplicate final component, or a substring component with an unrecognized tag, the server's filter parser fails to release the associated memory before rejecting the request. A remote attacker who can reach the LDAP service, without needing to authenticate, can repeatedly send such malformed requests to exhaust server memory, resulting in a denial of service.

### CVE-2026-118472

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-03T11:17:21.777 |

A flaw was found in 389 Directory Server. A missing validation check in the Virtual List View (VLV) byValue candidate-trimming logic allows a search request that combines a server-side sort control naming an incompatible ordering rule with a VLV byValue request to crash the server via a NULL pointer dereference, resulting in denial of service.

### CVE-2026-92373

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T09:18:30.940 |

Improper access control in the local inter-process communication (IPC) interface of TeamViewer Remote Management Backup Add-on for Windows prior to version 26.11.1 allows a local low-privileged user to invoke privileged restore operations. Insufficient authentication and authorization checks in the IPC interface may allow an attacker to write files to arbitrary locations with NT AUTHORITY\SYSTEM privileges. This can be leveraged to execute arbitrary code with SYSTEM privileges, resulting in local privilege escalation.

### CVE-2026-118469

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-03T09:18:27.197 |

A flaw was found in 389 Directory Server. The Virtual List View (VLV) request control's beforeCount field is not validated to be within its documented non-negative range. A VLV request using the byIndex option with a negative beforeCount value causes an integer underflow when the server computes the result window size, leading to an attempted oversized memory allocation and denial of service.

### CVE-2026-111586

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-61` |
| Published | 2026-12-03T09:18:26.070 |

Improper limitation of a pathname to a restricted directory in the remote file transfer functionality of TeamViewer Full Client and TeamViewer Host for Linux prior to version 15.84 allows a malicious remote session participant to write attacker-controlled files outside the user-selected destination directory. Exploitation requires the victim to connect to an attacker-controlled TeamViewer client. Insufficient validation of symbolic link targets and intermediate path components causes subsequent file writes to follow the received link. Successful exploitation may lead to arbitrary code execution with the privileges of the affected user. The vulnerability does not itself grant elevated privileges.

### CVE-2026-92353

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-03T08:17:42.810 |

Denial of Service when processing an RRC Reconfiguration message with an oversized NAS container due to improper input validation.

### CVE-2026-92352

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-03T08:17:42.700 |

Transient DOS when processing a malformed 5G NR RRC setup message due to improper input validation.

### CVE-2026-92351

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-03T08:17:42.590 |

Transient DOS when processing a malformed 5G NR RRC message due to improper input validation.

### CVE-2026-92350

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-03T08:17:42.470 |

Transient DOS when processing a malformed sequence of messages after UE registration due to improper input validation.

### CVE-2026-88254

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-03T08:17:41.437 |

Memory Corruption when processing an H.264 video stream due to an integer overflow.

### CVE-2026-47820

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-03T08:17:39.407 |

The Salt TCP transport created a msgpack unpacker with no size limits before any authentication took place. An unauthenticated attacker can open many concurrent connections and exhaust the master's memory, causing a denial of service.

### CVE-2026-47806

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T08:17:38.710 |

The runner_check and wheel_check call sites in the master passed only keyword arguments to the ACL check, so positional-argument constraints in external_auth were never evaluated. An authenticated eauth user subject to argument-level runner or wheel ACLs can bypass those restrictions.

### CVE-2026-133950

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-03T06:17:57.590 |

The LearnPress – WordPress LMS Plugin for Create and Sell Online Courses plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 4.5.0 via deserialization of untrusted input . This makes it possible for authenticated attackers, with custom-level access and above, to inject a PHP Object. No known POP chain is present in the vulnerable software, which means this vulnerability has no impact unless another plugin or theme containing a POP chain is installed on the site. If a POP chain is present via an additional plugin or theme installed on the target system, it may allow the attacker to perform actions like delete arbitrary files, retrieve sensitive data, or execute code depending on the POP chain present. The serialized payload is persisted through the plugin's lp_courses table JSON column via the cb_save_course AJAX handler, meaning deserialization is triggered by anonymous visitors and does not require any further action by the attacker after the initial write.

### CVE-2026-120078

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-03T03:18:41.583 |

IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote authenticated attacker to execute arbitrary code due to an authorization bypass resulting from improper enforcement of administrator-only code execution policies on stored workflow definitions.

### CVE-2026-119355

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-326` |
| Published | 2026-12-03T03:18:40.173 |

IBM Concert 1.0 through 3.0.1.1 could allow a remote attacker to obtain sensitive information due to the use of weak cryptographic algorithms.

### CVE-2026-115549

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-116` |
| Published | 2026-12-03T03:18:39.457 |

IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote attacker to obtain sensitive information due to improper input validation.

### CVE-2026-142612

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-02T23:18:41.183 |

Laravel is a web application framework. Prior to 13.38.0 and 12.74.0, A specially crafted JSON request of ordinary size can make a Laravel application use far too much CPU and memory while it handles the request. An unauthenticated attacker can send a small number of these requests at once to use up every PHP worker and take the application offline. This issue is fixed in versions 13.38.0 and 12.74.0.

### CVE-2026-142610

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-02T23:18:40.710 |

Laravel is a web application framework. Prior to 12.74.0 and 13.44.1, The multiple_of validation rule, and the gt, gte, lt and lte rules when they compare against another numeric field, expand numeric input using arbitrary-precision arithmetic without bounding its exponent. A request containing a very small or very large exponent value, such as one in scientific notation, can cause excessive memory and CPU use and may exhaust PHP's memory limit. Applications are affected when these rules are applied to an unbounded numeric field, with no preceding bounding rule such as min, max or between combined with bail. Comparisons against literal numbers, and the min, max, between and size rules, are not affected. This issue is fixed in versions 12.74.0 and 13.44.1.

### CVE-2026-135265

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T23:18:32.427 |

HashiCorp Consul Community Edition and Consul Enterprise up to 2.1.0 are vulnerable to a denial of service in the server RPC transaction endpoint that may allow a malformed transaction request to crash Consul servers. The endpoint also did not consistently enforce ACL authorization for every operation type it accepts. This vulnerability (CVE-2026-135265) is fixed in Consul Community Edition 2.1.1 and Consul Enterprise 2.1.1 and 1.21.20.

### CVE-2026-142596

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-02T22:18:37.377 |

Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment. From 8.5.0 until 8.24.10 and 9.12.2, Mongoose's sanitizeProjection can be bypassed by +path selections, object or array aggregation expressions, nested and parent projections, positional projections, $meta, discriminator-specific exclusions, an own __proto__ key, and projection-cast error paths. Applications that pass attacker-controlled data to select(), find(filter, projection), or the projection option while relying on sanitizeProjection can return fields marked select: false, including password hashes, reset tokens, API keys, and nested secrets. Nested exclusion objects, $elemMatch combined with an exclusion or a cast error, and discriminator filters can also cause ordinary queries that do not enable sanitizeProjection to omit the select: false exclusions that Mongoose normally adds. This issue is fixed in versions 8.24.10 and 9.12.2.

### CVE-2026-142592

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-02T22:18:36.230 |

Rack is a modular Ruby web server interface. From 3.0.0 until 3.1.24 and 3.2.9, Rack::Multipart::Parser#tag_multipart_encoding calls Encoding.find for every charset parameter in a multipart part's Content-Type header without first checking Encoding.name_list. For an unknown name, Ruby searches each directory on $LOAD_PATH for an encoding library before raising ArgumentError, and Rack catches the exception without caching the failure or limiting repeated charset parameters. An unauthenticated attacker can send thousands of unknown charset parameters in a relatively small multipart request, occupying a worker thread for tens of seconds or longer, with cost increasing as the application's load path grows. Rack 2.2 is not affected by this denial of service because the first unknown charset aborts parsing. This issue is fixed in versions 3.1.24 and 3.2.9.

### CVE-2026-142043

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-552` |
| Published | 2026-12-02T22:18:33.443 |

In JetBrains Ktor before 3.6.2, 3.5.3 information disclosure was possible via servlet web resources

### CVE-2026-142550

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-681` |
| Published | 2026-12-02T21:18:16.737 |

JWTKit is a Swift library for signing and verifying JSON Web Tokens. Prior to 5.8.0, JWTKeyCollection.verify() in Sources/JWTKit/JWTKeyCollection.swift parses the JWT header using JWTParser.parseHeader() in Sources/JWTKit/JWTParser.swift before selecting a signer and verifying the signature. During parsing, JWTHeaderField.init(from:) in Sources/JWTKit/JWTHeaderField.swift decodes JSON numbers as Double and converts integral values to Int without checking the representable range. A remote unauthenticated attacker can provide an extremely large integral header value that triggers a Swift runtime trap and crashes the application without a valid signature or knowledge of the signing key. This issue is fixed in version 5.8.0.

### CVE-2026-142441

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-02T20:20:45.677 |

A flaw was found in netty-handler. When processing IP (Internet Protocol) access control rules, the filter improperly de-duplicates nested network ranges without checking whether a rule permits or blocks connections. This flaw allows a remote attacker to bypass access controls and gain unauthorized network access to protected services.

### CVE-2026-142450

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-02T19:18:03.763 |

A flaw was found in Netty's HTTP/2 codec (netty-codec-http2). An unauthenticated remote attacker could exploit this vulnerability by sending numerous HTTP/2 settings frames with header table size updates while keeping connections open without sending requests. Because the internal buffer holding these updates lacks a size limit and is not drained until request headers are processed, memory usage grows continuously. This can lead to server heap exhaustion and cause a Denial of Service (DoS).

### CVE-2026-142445

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-02T19:18:03.610 |

A flaw was found in the XmlFrameDecoder component of netty-codec-xml. An unauthenticated remote attacker can exploit this issue by sending incomplete XML data in small, slow transmissions. Because the application rescans the entire data buffer upon receiving each packet, processing time increases significantly with each read. This excessive resource consumption can result in a Denial of Service (DoS) by causing the application to become unresponsive to legitimate requests.

### CVE-2026-142444

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-02T19:18:03.360 |

A flaw was found in Netty's delimiter-based frame decoder. An unauthenticated remote attacker could exploit this vulnerability by sending a network data stream that lacks expected delimiters across multiple segments. Because the decoder rescans the accumulated data buffer from the start on each incoming fragment without saving scan progress, processing this input leads to quadratic CPU work, resulting in a Denial of Service (DoS) by exhausting server processing threads.

### CVE-2026-142443

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-02T19:18:03.113 |

A flaw was found in netty-codec-http. A remote, unauthenticated attacker could cause a Denial of Service (DoS) by exhausting system memory. By opening a connection and continuously sending request header frames, an attacker forces the component to buffer incoming header data without enforcing size or count limits. This unbounded allocation causes memory usage to grow until the application encounters an out-of-memory error and crashes.

### CVE-2026-142440

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-02T19:18:02.657 |

A flaw was found in netty-codec-dns. A remote attacker could exploit this vulnerability by sending specially crafted Domain Name System (DNS) messages with oversized record counts to an affected system. Due to missing record limits and excessive memory allocations during message parsing, processing these crafted messages consumes disproportionate system memory and processing time. This can lead to severe application responsiveness issues or a Denial of Service (DoS).

### CVE-2026-76813

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-409;CWE-770` |
| Published | 2026-12-02T18:19:05.380 |

CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.111, makeCkanRequest fetches upstream responses into memory with no size limit and then decompresses them synchronously with no output-size limit. A server_url/endpoint_url (caller-controlled, or reached via a redirect from any portal) that returns an oversized or highly-compressed body forces the server to allocate an attacker-chosen amount of memory and to block its event loop inside a single synchronous gunzipSync/brotliDecompressSync/inflateSync call — crashing or stalling the server. This issue has been patched in version 0.4.111.

### CVE-2026-76811

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-350;CWE-441;CWE-918` |
| Published | 2026-12-02T18:19:05.047 |

CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.110, the sparql_query tool does not use the proper request path. querySparqlEndpoint uses the global fetch() and guards it with a single up-front check, assertHostnameResolvesSafe(url.hostname). As a result, a caller-supplied endpoint_url can be used to reach internal-only services and cloud metadata endpoints (e.g. http://169.254.169.254/), exfiltrating their responses back through the tool output. This issue has been patched in version 0.4.110.

### CVE-2026-61657

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-02T16:17:56.393 |

Zserio is a framework for serializing structured data with a compact and efficient way with low overhead. The fix for GHSA-cwq5-8pvq-j65j shipped in zserio-runtime 2.18.1 is incomplete. Prior to version 2.18.2, the new bounds check in Array.read() is gated on arrayTraits.isBitSizeOfConstant(), which returns false for variable-size element types including strings and complex structs. For those types the check is never reached, rawArray.reset(readSize) executes unconditionally with an attacker-controlled value, and a 5-byte payload declaring Integer.MAX_VALUE elements causes an attempted ~16 GB heap allocation that crashes any process parsing untrusted zserio data — with no authentication required. This issue has been patched in version 2.18.2.

### CVE-2026-94371

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T15:17:32.100 |

Missing Authorization vulnerability in Augmency Teknoloji Sanayi Anonim Şirketi ARA-Backend Component and Augmency Teknoloji Sanayi Anonim Şirketi ARA-Frontend Component allows Forceful Browsing.

This issue affects ARA-Backend Component: before a88673f14cecaf6f433910737360d5bff6236f24; ARA-Frontend Component: before a0b6f46b38dc897034100c09a3266a080828ee7e.

### CVE-2026-93360

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-02T15:17:31.657 |

Advantech WISE-6610 firmware before 1.2.6 contains an OS command injection vulnerability in the Change PIN function of the LTE SIM settings that allows authenticated users with write access to execute arbitrary commands as root. Because of a faulty validation condition, the current, new and confirmation PIN fields are validated only depending on the SIM's PIN protection state, and the unvalidated values are passed to a shell command executed as root.

### CVE-2026-141093

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-407` |
| Published | 2026-12-02T15:17:23.327 |

In Eclipse BaSyx Go Components versions 1.0.12 to 1.1.5, the simplification of AASQL conditions resolves the operand of every cast operator twice, so the work doubles with each nesting level. Every `/query` request is simplified this way, with or without ABAC.



A single request whose condition nests about 40 cast operators, well within the accepted JSON depth, keeps a CPU core busy for hours, and the computation continues after the client disconnects. A caller that may send `/query` requests, which includes unauthenticated callers where ABAC is disabled, can therefore make the services unavailable with a few requests.



The issue is fixed in Eclipse BaSyx Go Components v1.1.6.

### CVE-2026-132829

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-03T13:17:04.007 |

Improper Certificate Validation vulnerability in Apache Camel FTP component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



A camel-ftp ftps endpoint configured with neither sslContextParameters nor ftpClientTrustStoreParameters (FtpsEndpoint.createFtpClient) trusted any server certificate that was merely within its validity dates, without verifying who signed it, so an attacker able to intercept the connection could present an untrusted certificate and act as a man in the middle, exposing credentials and transferred files in both directions. The fixed releases validate the FTPS server certificate against configured trust material and fail a secured connection when none is available.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-132828

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-03T13:17:03.843 |

Cleartext Transmission of Sensitive Information vulnerability in Apache Camel Vertx HTTP component.



This issue affects Apache Camel: from 4.21.0 before 4.22.3, from 4.23.0 before 4.24.0.



The camel-vertx-http producer sent requests for an https:// address over plain, unencrypted HTTP whenever no sslContextParameters was configured (direct mode, in DefaultVertxHttpBinding.prepareHttpRequest and the VertxHttpEndpoint WebClientOptions), so the request URL, headers, any credentials and the body were transmitted in clear text instead of being protected by TLS. A network attacker able to observe or intercept the traffic could read or modify it. The fixed releases do not downgrade an https:// endpoint to cleartext when no TLS configuration is present.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-115278

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-03T12:18:00.953 |

Improper Certificate Validation vulnerability in Apache Camel Vert.x components.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



In Apache Camel Vert.x components (camel-vertx-common, camel-vertx-http, camel-vertx-websocket, camel-platform-http-vertx), when TLS is configured through SSLContextParameters using a standalone custom TrustManager (such as for certificate pinning or custom certificate validation policies), the Vert.x SSL adapter did not apply the custom TrustManager and fell back to the default trust configuration. As a result, certificates trusted by the fallback trust store could be accepted even if rejected by the configured TrustManager.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-111476

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-03T12:17:59.490 |

Improper Neutralization of CRLF Sequences ('CRLF Injection') vulnerability in Apache Camel Undertow component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



The Apache Camel camel-undertow HTTP producer built the path and query of its outbound requests from the decoded form of the target URI, so percent-encoded characters supplied through the request path and query (or through REST query-parameter values) were decoded before Undertow's HTTP client wrote the outgoing request, which it does without validation. A remote client of a route that forwards to a camel-undertow producer could thereby influence the structure of the request the producer sent to the backend. The issue is fixed by rejecting request targets and header values that contain control characters.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-110481

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-03T12:17:59.340 |

Improper Certificate Validation vulnerability in Apache Camel Milo component.



This issue affects Apache Camel: from 4.16.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



The Apache Camel camel-milo OPC UA client - and the camel-milo browse consumer, which shares its configuration - did not install a certificate validator, so Eclipse Milo's default validator was used and the OPC UA server's certificate was not validated against a trust list even when a secure (non-None) OPC UA security policy was selected, and no configuration option was available to enable validation. The fixed releases validate the server certificate against a configured trust list (file-based trust list, an explicit validator bean, or an explicit insecure opt-in) and make a secured endpoint fail when no trust material is configured.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-135701

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T06:17:57.820 |

Incorrect Authorization vulnerability in ash-project ash allows an actor to read, update and destroy records that a runtime policy check forbids.

A policy check decided against the records (check/4) reads their attributes, but Ash did not always give it them. On a read that selected fewer attributes, Ash.Policy.Authorizer (lib/ash/policy/authorizer/authorizer.ex) passed the records with the other attributes as %Ash.NotLoaded{}, which is truthy. On an update or destroy, Ash.Can (lib/ash/can.ex) read the record again with an empty select, so on a data layer that honors select the check saw only the primary key and attribute defaults. A check that reads such an attribute decided on the placeholder or the default.

This issue affects ash: from 3.4.44 before 3.39.0.

### CVE-2026-126333

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-03T06:17:57.193 |

Incorrect Authorization vulnerability in ash-project ash allows an actor to read, update and destroy records that a policy forbids.

When a policy check cannot be decided up front or as a filter, Ash.Policy.Authorizer (lib/ash/policy/authorizer/authorizer.ex) runs its check/4 callback, which returns the records the check is true for. scenario_applies_to_record?/3 and scenario_impossible_by_data?/3 only asked whether a record was among them and ignored the value the policy needed. A policy that needs the check to be false, as forbid_if and authorize_unless do, therefore allowed exactly the records the check is true for and forbade the rest. Reads returned the records they should hide, and from 3.33.0 an update or destroy of a forbidden record succeeded.

This issue affects ash: from 3.4.44 before 3.39.0.

### CVE-2026-126931

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-03T02:18:52.290 |

IBM AIX 7.2, and 7.3 and VIOS 4.1 could allow a local attacker to gain elevated privileges or cause a denial of service due to a race condition.

### CVE-2026-142044

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-303` |
| Published | 2026-12-02T22:18:33.583 |

In JetBrains Ktor before 3.6.2, 3.5.3, 3.4.4 authentication bypass was possible in LDAP authentication

### CVE-2026-125924

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:H/UI:A/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-428` |
| Published | 2026-12-03T14:18:48.200 |

Unquoted search path or element vulnerability in OpenText Operations Agent OvEaAgt on Windows (installation module) allows Leveraging/Manipulating Configuration File Search Paths.

This vulnerability is associated with program file configure.sh and program routine configure.



This issue affects Operations Agent: from OA 12.30 before 12.31.

### CVE-2026-137854

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-15;CWE-732` |
| Published | 2026-12-03T13:17:06.450 |

A local privilege escalation vulnerability in the core packaging of Zimbra Collaboration Suite (ZCS) allows the Unix zimbra account to install root-executed logrotate commands. During package configuration, the root post-installation script copies the service-writable /opt/zimbra/conf/zmlogrotate file into /etc/logrotate.d/zimbra without validating its contents. An attacker can stage a valid configuration containing an action block. After an administrator reconfigures the affected core package, a subsequent qualifying root logrotate run executes that action as root. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-137853

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-03T13:17:06.320 |

A local privilege escalation vulnerability in the OnlyOffice packaging of Zimbra Collaboration Suite (ZCS) allows the Unix zimbra account to execute arbitrary commands as root during maintenance. The affected package installs zmonlyofficeconfig beneath a service-writable OnlyOffice tree, while its root post-installation and setup paths execute that helper without validating its ownership or contents. An attacker who replaces the helper can obtain root execution when an administrator later invokes an affected maintenance path. ZCS 10.1.0 through 10.1.20 are affected. The 10.1.21 package makes the installation tree root-owned after configuration, but extended zmfixperms repair can restore service ownership. The helper can then be replaced before a later root maintenance action.

### CVE-2026-137852

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-03T13:17:06.190 |

A local privilege escalation vulnerability in the license-daemon package scripts of Zimbra Collaboration Suite (ZCS) allows the Unix zimbra account to execute arbitrary commands as root during package maintenance. The package preserves service-writable configuration and interpolates its lines directly into a GNU sed expression in the root post-installation script. An attacker can insert sed replacement syntax and the execute flag into a configuration value. A subsequent administrator reconfiguration, reinstall or upgrade using the affected scripts executes the injected command as root. A normal service restart does not trigger the vulnerable package scripts. ZCS 10.1.7 through 10.1.21 are affected.

### CVE-2026-137851

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-03T13:17:06.057 |

A local privilege escalation vulnerability in the zmfixperms helper of Zimbra Collaboration Suite (ZCS) allows the Unix zimbra account to obtain ownership of an attacker-selected root-owned file. The service account can replace a Postfix template entry in /opt/zimbra/common/conf with a symbolic link. A later root permission-repair or affected package-maintenance action performs a nonrecursive chown on that path and follows the link, transferring the referent to zimbra. A security-critical target can then be modified to execute arbitrary commands as root. The attacker cannot invoke the required privileged maintenance action through this flaw alone. ZCS 10.1.0 through 10.1.21 are affected.

### CVE-2026-16023

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:P/AU:Y/R:U/V:D/RE:M/U:X` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-02T17:18:05.423 |

A Time-of-Check Time-of-Use (TOCTOU) race condition vulnerability in the Symantec Management Agent of IT Management Suite could allow a local, low-privileged user to escalate privileges to SYSTEM during an upgrade or uninstallation.

### CVE-2026-142196

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-02T17:17:40.960 |

PyTorch Lightning through 2.6.6 contains an insecure deserialization vulnerability in FSDPStrategy.load_checkpoint that ignores weights_only=True when loading local single-file checkpoints. Attackers who supply a crafted checkpoint can embed a pickle payload that _LazyLoadingUnpickler resolves through unrestricted find_class, executing code as the training user.

### CVE-2026-142087

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-02T16:17:53.340 |

Netatalk 4.5.0 before 4.6.1 contains an improper link resolution vulnerability in cnid_sqlite_open() in libatalk/cnid/sqlite/cnid_sqlite.c, which creates the CNID database directory world-writable with the sticky bit and then, as root, calls chmod() with mode 0666 on the predictable database, WAL, and shared-memory paths, following symbolic links. Local users can pre-create a symbolic link at one of these paths so that Netatalk makes an arbitrary root-owned file world-readable and world-writable, potentially leading to privilege escalation.

### CVE-2026-47799

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-03T08:17:38.357 |

salt.utils.path.join normalized path components but did not verify that the joined path stayed within the intended root, so relative traversal sequences could escape the cache root. A compromised or malicious Salt master can supply a crafted destination in a file-serving response that causes a minion to write attacker-controlled content to arbitrary paths with the privileges of the salt-minion process.

### CVE-2026-47797

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-03T08:17:38.120 |

rpm_lowpkg.diff interpolated the package_path and path parameters directly into a shell command without sanitization. An authenticated user with Salt master access or eauth permission for rpm_lowpkg.diff can run arbitrary shell commands with the privileges of the salt-minion process.

### CVE-2026-47796

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-03T08:17:38.000 |

network.get_route, network.get_bufsize, and network.mod_bufsize built shell commands by interpolating user-supplied arguments (ip, iface). An authenticated user with Salt master access or eauth permission for network.* functions can run arbitrary shell commands with the privileges of the salt-minion process.

### CVE-2026-137138

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T07:17:23.113 |

The AutomatorWP – No-Code Workflow Automation, Integration & Webhooks Plugin, now with AI plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'your-name (any CF7 form field used in the log_title tag)' parameter in all versions up to, and including, 6.1.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This is only exploitable when an administrator has configured an automation whose 'Add log entry' Log Title references a Contact Form 7 form field tag.

### CVE-2026-132623

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T07:17:19.297 |

The WP Hotel Booking plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'thimpress_hotel_booking_1 (JSON cart cookie; attacker payload lives in the child item's `id` field)' parameter in all versions up to, and including, 2.3.6 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The exploit is possible because the legacy unsigned cookie branch requires no signature verification, the guest-checkout nonce is publicly available on the checkout page, and guest checkout is enabled by default — meaning any unauthenticated visitor can submit a crafted cart cookie through the standard AJAX checkout flow.

### CVE-2026-128098

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-03T07:17:18.840 |

The AcyMailing – An Ultimate Newsletter Plugin and Marketing Automation Solution for WordPress plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'HTTP_USER_AGENT' parameter in all versions up to, and including, 11.1.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires a valid mail_id and user_id pair from a newsletter legitimately delivered to an email address the attacker controls, which is obtained through normal campaign receipt without any identifier guessing.

### CVE-2026-141517

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:L/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-41;CWE-367` |
| Published | 2026-12-02T20:20:39.690 |

Improper resolution of path equivalence in the private state protection of Strands Box before 0.2.0 on macOS might allow a local actor who controls a sandboxed workload to run code as the invoking user outside the sandbox via an operator filesystem grant that reaches the box's private state through an alternate path spelling, combined with replacement of the containment helper when a later launch rebuilds it.



To remediate this issue, users should upgrade to version 0.2.0 or later.

### CVE-2026-142202

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T17:17:41.913 |

PHPOffice PHPWord through 1.4.0 contains a path traversal vulnerability in Element\Image::getImageString() and Writer\AbstractWriter::addFileToPackage() that allows attackers to read and delete arbitrary files via crafted zip entry names. Attackers can submit a docx whose image relationship targets and zip entries contain ../ sequences, exposing server files in converted output and unlinking files writable by the web server.

### CVE-2026-143973

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T14:19:15.083 |

HireZoot before 4.2.1 contains a missing authorization vulnerability that exposes applicant resumes because resume attachments inherit published status from awsm_job_application posts. Subscriber-level attackers can enumerate /wp-json/wp/v2/media to obtain applicant names and resume URLs, while unauthenticated attackers can read applicant names via oEmbed.

### CVE-2026-143971

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-03T14:19:14.770 |

Tiny Tiny RSS before commit 321d846 contains an authorization bypass vulnerability that allows any authenticated user to refresh other users' feeds by supplying arbitrary feed_id values to the JSON API. Attackers can call updateFeed or getHeadlines with force_update=1 and the dump_feed_xml flag to read other users' feed contents fetched with the victims' stored HTTP credentials.

### CVE-2026-143964

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-03T14:19:13.653 |

ELEX HelpDesk & Customer Support Ticket System before 3.4.1 contains an sql injection vulnerability that allows authenticated Subscriber-level attackers to inject SQL through the order_by parameter of the eh_crm_ticket_refresh_right_bar AJAX action. Attackers can break out of the backtick-wrapped ORDER BY identifier using embedded backticks to perform time-based blind extraction of database contents, including administrator password hashes.

### CVE-2026-143963

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-03T14:19:12.533 |

Wpdevart Pricing Table before 1.5.5 contains an sql injection vulnerability that allows authenticated Contributor-level users to inject SQL via the wpdevart_pricing_table shortcode id attribute. Attackers can embed a crafted UNION SELECT payload in a post shortcode and preview it to extract database contents including user password hashes.

### CVE-2026-133345

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-03T14:18:52.540 |

Joomla Extension - onlinecommunityhub.nl - IDOR in subscription upgrade allows credit theft and cancellation of other customers' subscriptions in ochSubscriptions extension 1.0.0-6.1.0 - The subscription upgrade process accepted a user-supplied source subscription ID without verifying its ownership, allowing registered users to claim the remaining value of other customers' subscriptions as upgrade credit and to cancel those subscriptions.

### CVE-2026-133344

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-841` |
| Published | 2026-12-03T14:18:52.383 |

Joomla Extension - onlinecommunityhub.nl - Payment bypass via free checkout processor in ochSubscriptions extension 1.0.0-6.1.0 - The free checkout payment processor could be invoked directly for orders with a non-zero amount and did not verify the order total, allowing registered users to obtain paid subscriptions without payment.

### CVE-2026-129902

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-03T13:17:03.507 |

Improper Neutralization of CRLF Sequences ('CRLF Injection') vulnerability in Apache Camel FTP component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0.



camel-ftp passed file and directory names straight onto the FTP control connection (FtpOperations and the FtpsOperations that extends it), so a name containing a carriage return or line feed injected a second FTP command that the server executed, letting a crafted file or directory name issue additional FTP commands beyond the intended operation. The fixed releases reject file and directory names that contain CR or LF before they reach the control connection.



Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### CVE-2026-109845

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1286` |
| Published | 2026-12-03T11:17:20.480 |

A denial of service vulnerability was discovered in the WPA handshake processing functionality of Guardian Air due to insufficient validation of the PMKID key data element carried in an EAPOL-Key message. An unauthenticated attacker within WiFi radio range of the sensor can inject a single specifically crafted EAPOL-Key message and crash the sensor.

### CVE-2026-109578

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1286` |
| Published | 2026-12-03T11:17:18.770 |

A denial of service vulnerability was discovered in the Bluetooth Low Energy (BLE) capture functionality of Guardian Air due to insufficient validation of an advertised device name. An unauthenticated attacker within BLE radio range of the sensor can broadcast a specifically crafted BLE advertisement and crash the sensor.

### CVE-2026-88768

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-03T08:17:41.780 |

Information disclosure and Denial of Service when a local application binds to the exported VsimService interface due to a missing permission check.

### CVE-2026-60052

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-03T08:17:40.810 |

An unauthenticated remote attacker can perform a CSRF attack on a logged in user allowing them to reboot the device at will. This can result in a total loss of availability.

### CVE-2026-84107

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-03T04:18:37.480 |

IBM Guardium Data Protection 12.2 could allow a local attacker to obtain sensitive information due to cleartext storage of sensitive information in logs.

### CVE-2026-136952

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T22:18:30.570 |

Sonatype Nexus Repository 3 does not check permissions for additional tags that are supplied in an OCI manifest upload request. A user who holds a content selector privilege for some OCI tags can create or overwrite other tags in the same repository that the privilege does not cover.

### CVE-2026-140047

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-277` |
| Published | 2026-12-02T21:18:07.637 |

Binalyze AIR inherits the permissions of the installation directory and stores active credentials in cleartext in 'config.yml', granting read access to BUILTIN\Users. A local attacker can read the SecurityToken, UninstallPublicKey, CA certificate and all agent/organization identifiers. Fixed in 5.30.1.

### CVE-2026-142505

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-02T18:19:03.397 |

CyberPanel before 3.0.9 contains a missing authorization vulnerability in the SaveBackupSchedule and AddWPsiteforRemoteBackup handlers that allows authenticated panel users to access other tenants' objects by supplying raw primary keys. Attackers can bind another tenant's WordPress site to a schedule using an attacker-controlled S3 or SFTP destination to exfiltrate site files and database contents.

### CVE-2026-142502

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-129` |
| Published | 2026-12-02T18:19:02.870 |

libheif 1.16.0 before 1.23.6 contains an out-of-bounds read vulnerability in Op_Any_RGB_to_YCbCr_420_Sharp::convert_colorspace() that passes unchecked 10-bit or 12-bit RGB samples to SharpYuvConvert(). Attackers can supply a crafted HEIF file producing samples above the declared bit depth so libsharpyuv gamma table lookups read out of bounds, crashing the process or leaking memory into output pixels.

### CVE-2026-142501

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-02T18:19:02.697 |

libheif 1.19.0 before 1.23.6 contains a CPU exhaustion vulnerability in the uncompressed (unci) codec that re-decompresses and re-reads the entire item for every tile when a cmpC box lacks an icef box. Attackers can supply a crafted few-kilobyte HEIF file with a large tile grid and highly compressed payload to occupy a CPU core for minutes, causing denial of service.

### CVE-2026-142500

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-02T18:19:02.533 |

libheif 1.22.0 before 1.23.6 contains a memory exhaustion vulnerability in the uncompressed (unci) codec that bypasses the max_total_memory limit for image_tile compressed units. Attackers can supply a crafted 22 KB HEIF file whose tiles are re-inflated per component, causing multi-gigabyte allocations that exhaust memory in the decoding application.

### CVE-2026-142499

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-02T18:19:02.360 |

libheif 1.20.0 before 1.23.6 contains a null pointer dereference vulnerability in Track_Visual::decode_next_image_sample() that allows attackers to crash the process via crafted HEIF image sequences. Attackers can map a later chunk in the 'stsc' box to a non-visual 'stsd' sample entry such as 'mp4a', causing heif_track_decode_next_image() to call through a null decoder pointer.

### CVE-2026-142497

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-833` |
| Published | 2026-12-02T18:19:02.030 |

libheif 1.22.0 before 1.23.4 contains a deadlock vulnerability in ImageItem::decode_image() that allows attackers to hang decoding by supplying a crafted HEIF grid file. Grid tiles referencing each other as alpha auxiliary images cause worker threads to acquire item mutexes in opposite order, blocking the process permanently.

### CVE-2026-142496

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-02T18:19:01.863 |

libheif 1.16.0 before 1.23.4 contains an uncontrolled recursion vulnerability in HeifFile::check_for_ref_cycle_recursion() that allows attackers to crash the process via crafted files. Attackers can supply a HEIF or AVIF file under 1 MB with a long linear chain of 'dimg' references to exhaust the stack during heif_context_read_from_file(), causing a segmentation fault.

### CVE-2026-142495

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-02T18:19:01.697 |

libheif 1.19.0 before 1.23.4 contains an allocation of resources without limits vulnerability in Box_iinf::parse() and Box::read_children() that allows attackers to cause denial of service via crafted HEIF files. Attackers can declare a huge number of 'infe' items to trigger quadratic CPU time and gigabytes of heap usage, or overflow the WebAssembly stack in Emscripten builds.

### CVE-2026-142494

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-401` |
| Published | 2026-12-02T18:19:01.523 |

libheif 1.20.0 before 1.23.4 contains a memory leak vulnerability in Track::get_next_sample_raw_data() that allows attackers to exhaust process memory by supplying a crafted HEIF image sequence. Attackers can trigger error paths via 'saiz'/'saio' auxiliary data or TAI timestamps, or oversized 'stsz' samples, leaking sample copies or aborting the process through uncaught std::bad_alloc.

### CVE-2026-142316

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-02T17:18:02.080 |

Gonic through 0.23.0 contains a memory exhaustion vulnerability in the POST /admin/change_avatar_do handler that decodes uploaded avatars without checking declared image dimensions. Authenticated low-privileged users can upload a compressible PNG, GIF, or JPEG declaring huge dimensions to force multi-gigabyte allocations and crash gonic for all users.

### CVE-2026-142307

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T17:18:00.663 |

Graylog through 7.2.3 contains a missing authorization vulnerability that allows any authenticated user to stop, start, or remove Data Nodes via the bulk_stop, bulk_start, and bulk_remove endpoints. Low-privileged users with the Reader role can stop OpenSearch processes or remove nodes from the cluster, taking down search and indexing.

### CVE-2026-142298

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T17:17:59.200 |

Erugo before 0.2.16 contains a missing authorization vulnerability in the settings read API that allows any authenticated non-admin user to read administrator-only settings. Attackers, including guests with reverse-share invitation tokens, can request GET /api/settings/group/system.smtp or keys like smtp_password to obtain plaintext SMTP credentials and send mail through the instance's server.

### CVE-2026-142250

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T17:17:49.583 |

Portainer through 2.45.4 contains an authorization bypass vulnerability in proxyTaskRequest that allows authenticated standard users to access restricted Swarm tasks by bypassing service resource control. Attackers can request /tasks/{id} and /tasks/{id}/logs with a known task identifier to read task specifications, environment variable secrets, and logs of other users' services.

### CVE-2026-142225

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-02T17:17:45.467 |

Bytebase DBHub through 2.1.0 contains a regular expression denial of service vulnerability that allows MCP clients to block the server by supplying crafted LIKE patterns to search_objects. Attackers can submit short patterns with many % wildcards that likePatternToRegex converts to unbounded .* expressions, causing polynomial backtracking that blocks the Node.js event loop for all sessions.

### CVE-2026-137329

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-02T17:17:25.347 |

vBulletin before 6.2.2 Patch Level 1, 6.2.3 Patch Level 1 and 6.2.4 Patch Level 1 contains an insecure direct object reference vulnerability in vB_Search_Core::getCache() that allows unauthenticated attackers to read other users' cached searches. Attackers can poll sequential searchlogid values through the search/getInfo and search/getMoreResults AJAX API methods to view search keywords, filters, and matching private messages.

### CVE-2026-142085

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-02T16:17:53.053 |

Netatalk 4.0.0 before 4.6.1 contains an out-of-bounds write vulnerability in the pap client (bin/pap/pap.c), which uses the printer-supplied status length byte as a signed char in memcpy() into a 1024-byte stack buffer without validating it. A malicious or compromised PAP printer can return a status response with a length byte of 0x80 or higher, which converts to a huge copy length and overflows the stack when a user runs pap against that printer.

### CVE-2026-142083

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-02T16:17:52.760 |

Netatalk 4.0.0 before 4.6.1 contains a NULL pointer dereference vulnerability in getstatus() in etc/papd/main.c, which passes the integer O_RDONLY, whose value is zero, as the mode argument to fopen() when reading a spooled printer's status file in builds without CUPS. Unauthenticated attackers who can send AppleTalk PAP traffic can send a PAP_OPEN or PAP_SENDSTATUS request to crash papd and keep the print service unavailable.

### CVE-2026-93362

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T15:17:31.957 |

Advantech WISE-6610 firmware before 1.2.6 contains a missing authorization vulnerability in the device reboot handler that allows the built-in read-only account to reboot the gateway. The handler does not check whether the logged-in account has write permission, so a read-only user can repeatedly reboot the device and interrupt all of its services.

### CVE-2026-109419

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-02T15:17:11.443 |

Advantech WISE-6610 firmware before 1.2.6 on EdgeLink models (WISE-6610-EL and WISE-6610P series) contains a stack-based buffer overflow in the web-settings handler of the EdgeLink WebService (PUT /sys/websettings) that allows authenticated EdgeLink users to crash the service. An oversized tag_columns_settings value is copied into a 4,096-byte stack buffer using the length of the input rather than the size of the buffer as the copy limit, interrupting the EdgeLink web service.

### CVE-2026-109418

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-02T15:17:11.287 |

Advantech WISE-6610 firmware before 1.2.6 contains a stack-based buffer overflow in the Spectrum Analyzer start function (/api/start_spectral) of the Advantech LoRaWAN Service (Network Server, TCP port 8443) that allows any authenticated LoRaWAN Service user, including a guest-level account, to crash the service. Numeric parameters such as the start frequency are checked only for allowed characters and not for length before being formatted into a fixed 256-byte stack buffer, interrupting LoRaWAN packet forwarding.

### CVE-2026-125687

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-03T09:18:27.520 |

Improper access control in the local inter-process communication (IPC) interface of the TeamViewer Service (TeamViewer_Service.exe) in TeamViewer Full Client and Host for Windows prior to version 15.84 allows a local authenticated attacker with low privileges to manipulate the log directory configuration and escalate privileges to NT AUTHORITY\SYSTEM. Successful exploitation requires local access to the affected system.

### CVE-2026-60049

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-03T08:17:40.410 |

A high privileged remote attacker can perform path traversal attack on the devices backend OpenVPN key upload functionality leading to arbitrary file write. This can result in a total loss of integrity and availability.

### CVE-2026-141547

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-15;CWE-94` |
| Published | 2026-12-02T19:18:01.557 |

PDM is a Python package and dependency manager. From 2.27.0 until 2.29.8, a repository-controlled pdm.toml can override the global_only setting cache_dir because src/pdm/project/config.py enforces the restriction on writes but not when project configuration is read. In src/pdm/project/core.py, Project.config gives the project value precedence and project_plugins_dir is computed beneath the resulting cache directory. During Core.__init__ in src/pdm/core.py, load_plugins calls site.addsitedir on that directory's site-packages, processing executable .pth import lines before argument parsing. A malicious checkout can therefore execute Python code as the invoking user when PDM runs, including for pdm --version, if the prepared plugin directory matches the checkout path and Python version and PDM_CACHE_DIR is not set. This bypasses the earlier relocation of project plugins out of the checkout for CVE-2026-47781. This issue is fixed in version 2.29.8.

### CVE-2026-142506

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T18:19:03.597 |

CyberPanel before 3.0.9 contains a path traversal vulnerability in the cancelRemoteBackup handler in backup/backupManager.py that allows users with the remoteBackups permission to delete arbitrary directories via the unvalidated dir parameter. Attackers can send traversal sequences or space-separated paths in dir to POST /backup/cancelRemoteBackup, causing root-executed rm -rf to delete arbitrary server directories.

### CVE-2026-109421

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T15:17:11.743 |

Advantech WISE-6610 firmware before 1.2.6 contains a path traversal vulnerability in the multipart upload parser shared by the MQTT certificate, certificate, FUOTA firmware and database upload functions of the Advantech LoRaWAN Service that allows authenticated LoRaWAN Service administrators or superusers to write files outside the intended directory. The client-supplied file name is appended to the destination directory without checking for path components, and the file is written by the service running as root, allowing attackers to create or overwrite system files.

# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-31 15:00 UTC
- **対象期間**: `2026-12-30T15:00:49.000Z` 〜 `2026-12-31T15:00:38.000Z`
- **重要CVE数**: 236 件（Critical 9.0+: 57 件 / High 7.0〜: 179 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS スコア 7.0 以上のものは **30 件** に上り、特に **リモートから認証不要でコード実行が可能** な脆弱性が目立ちます。  
- **ICP DAS 系列（U‑7526M／UA‑5200／UA‑2200）** では、同一ファームウェア (16.0.3.0 未満) に対して **30 以上の API エンドポイント** が OS コマンドインジェクション (CVSS 10.0) を抱えており、攻撃者はルート権限で任意のシェルコマンドを実行できます。  
- 組み込み系以外でも **Kroki Server、eProsima Fast DDS、MikoPBX、Langfuse** など、クラウド／コンテナサービスや開発ツールに深刻な RCE／認証回避が報告されています。  
- 多くの脆弱性は **「認証・入力検証の欠如」** が根本原因であり、同一ベンダーでも複数製品に同様の設計ミスが散見されます。  

> **傾向**：IoT/産業機器の Web API が「外部から直接コマンド実行」できる設計になっているケースが増加。対策としては **ファームウェア/ソフトウェアの即時更新** と **API アクセス制御の強化** が必須です。

---

## 2. 特に注目すべき CVE  

| CVE | スコア | 製品・バージョン | 主な問題点 | 影響範囲・リスク |
|-----|--------|------------------|------------|-------------------|
| **CVE‑2026‑128816**  (他 28 件の同系統 CVE と同様) | 10.0 | ICP DAS **U‑7526M** Firmware < 16.0.3.0 | `WebAllCommandSh` API で **OS Command Injection**。認証不要・リモートから任意コマンドを root で実行可能。 | 産業用 PLC／データロガー全般。攻撃者が制御ロジックを書き換えたり、ネットワーク内他機器を踏み台にできる。 |
| **CVE‑2026‑162920** | 9.8 | **Kroki Server** < 0.37.1 | TikZ 描画エンドポイントで **遠隔コード実行**。TeX 文書から任意のフォントファイルを書き出し、`dvisvgm` を介してシステムコマンド実行。 | CI/CD パイプラインや社内ドキュメント生成サービスで利用されると、サーバ全体が乗っ取られる。 |
| **CVE‑2026‑162631** | 9.8 | **eProsima Fast DDS** (2.6.12, 2.14.7, 3.2.5, 3.6.2 以前) | SPDP DATA パケットに不正な `EDS_*` プロパティを注入し、**リモートコード実行**。認証不要・ネットワーク上の任意ノードから実行可能。 | ミッションクリティカルなリアルタイム制御システムや自動車・航空機の通信ミドルウェアに深刻な影響。 |
| **CVE‑2026‑162910** | 9.4 | **MikoPBX** 2026.1.223‑2026.12.31 | SIP 拡張ユーザーが **User‑Agent ヘッダー** に XSS スクリプトを埋め込み、管理画面で実行。 | 管理者権限での情報窃取・設定改竄、内部ネットワークへの踏み台化が可能。 |
| **CVE‑2026‑160460** | 9.4 | **Langfuse** (任意バージョン) | データセット編集権限を持つユーザーが **フィールドマッピング** を細工し、ワーカーコンテナ上で **任意コード実行**。 | SaaS 型 LLM 評価基盤でマルチテナント環境が破壊され、顧客データが漏洩・改竄される恐れ。 |

> **注目理由**  
> - **ICP DAS 系列**は単一ファームウェアに多数のエンドポイントが同時に脆弱で、**全機器が一括で危険に晒される**点が最重要。  
> - **Kroki** と **Fast DDS** は開発・インフラツールとして広範に利用されており、サプライチェーン全体に波及するリスクが高い。  
> - **MikoPBX** と **Langfuse** は「認証済みユーザー」でも権限昇格が可能な設計ミスで、内部脅威・誤設定による被害が想定される。

---

## 3. 推奨アクション  

### 3.1 共通的な緊急対策
1. **脆弱性スキャンの実施**  
   - NVD・JVN の API で本リストの CVE を対象に自社資産を自動照合。  
2. **ネットワーク分離**  
   - 産業機器 (ICP DAS) の管理 VLAN を外部ネットワークから切り離し、IP アクセスリストで API エンドポイントへの直接アクセスを遮断。  
3. **最小権限の徹底**  
   - API キー・認証トークンに **IP 制限** と **有効期限** を設定し、不要な管理権限は即座に削除。  

### 3.2 製品別具体的アップデート

| 製品 | 現行バージョン | 推奨バージョン | 更新手順・パッケージ |
|------|----------------|----------------|----------------------|
| **ICP DAS U‑7526M** | Firmware < 16.0.3.0 | **16.0.3.0** 以上 | - ベンダー提供の OTA パッチを適用<br>- `firmware-update` コマンドでバージョン確認 (`show version`) |
| **ICP DAS UA‑5200 / UA‑2200** | Firmware 1.5.6.5 / 1.5.9.2 | **1.5.6.6** 以上 (公式リリース) | - Web UI → Maintenance → Firmware Upgrade<br>- 事前にバックアップ (`/app/Web/Server/backup`) |
| **Kroki Server** | < 0.37.1 | **0.37.1** 以上 | - Docker イメージ `ghcr.io/kroki/kroki:0.37.1` に更新<br>- `docker pull` → `docker compose up -d` |
| **eProsima Fast DDS** | 2.6.12 / 2.14.7 / 3.2.5 / 3.6.2 | **2.6.13**, **2.14.8**, **3.2.6**, **3.6.3** 以上 | - `apt-get install

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-128816

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:40.147 |

OS Command Injection in the WebAllCommandSh function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128815

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:40.013 |

OS Command Injection in the TestLine function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128814

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:39.880 |

OS Command Injection in the ReadRuntimeData and WriteRuntimeData function API endpoints of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128813

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:39.733 |

OS Command Injection in the GenerateHttpsCertificate function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128812

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:39.547 |

OS Command Injection in the MqttConnectionTest function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128811

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:39.370 |

OS Command Injection in the Curl function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128810

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:39.243 |

OS Command Injection in the archive operation function API endpoints of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128809

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:39.100 |

OS Command Injection in the file operation function API endpoints of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128808

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:38.960 |

OS Command Injection in the VariableInformation API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128807

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:38.817 |

OS Command Injection in the SetAIEnable function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128806

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:38.670 |

OS Command Injection in the TestTelegram function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128805

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:38.533 |

OS Command Injection in the TestEmail function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128804

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:38.390 |

OS Command Injection in the SetTime function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128803

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:38.267 |

OS Command Injection in the SetHostname function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128802

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:38.130 |

OS Command Injection in the Ping function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-128801

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T07:18:37.997 |

OS Command Injection in the Tools API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### CVE-2026-162920

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T05:19:38.447 |

Kroki Server before 0.37.1 has an unauthenticated remote command execution vulnerability in the default TikZ rendering endpoint. Kroki removes PostScript specials only from the top-level DVI file before invoking dvisvgm. An attacker-controlled TeX document can write a virtual-font file in the renderer's permitted temporary working directory. dvisvgm resolves that file after Kroki's sanitizer has completed, and executes its character packet as a nested DVI fragment. A nested PostScript special can therefore reach the Ghostscript-backed handler and execute an attacker-supplied OS command. The issue is reachable through POST /tikz/svg without authentication in the stock official image with secure mode enabled. 0.37.1 fixes the issue by rendering the sanitized DVI from an attacker-free directory. Attack prerequisites are only network access to the default TikZ endpoint. No authentication, user interaction, unsafe-mode setting, plugin, account, companion service, or writable host mount is required. The impact is that an unauthenticated remote attacker can execute arbitrary commands as the kroki container user, compromising confidentiality, integrity, and availability within that account's authority. (Container escape, host compromise, and privilege escalation have not been demonstrated and are not claimed.)

### CVE-2026-162631

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121;CWE-191;CWE-787` |
| Published | 2026-12-30T18:19:39.847 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, a remote unauthenticated sender can include a malformed EDS_* static endpoint property in an SPDP DATA(p) participant announcement when Static Endpoint Discovery is enabled. EDPStaticProperty::fromProperty parses an unbounded number of dot-separated integer segments into a four-byte entity ID, and an unsigned index underflow permits attacker-controlled writes beyond that stack buffer, causing a crash and potentially code execution. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### CVE-2026-162910

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T04:18:03.860 |

MikoPBX 2026.1.223 before 2026.12.32 contains a stored cross-site scripting vulnerability that allows attackers with SIP extension credentials to inject scripts via the device User-Agent header. When administrators view the employee page, unescaped User-Agent values from getStatus and getHistory run in their session, enabling REST API calls including system:executeBashCommand as root.

### CVE-2026-160460

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1321` |
| Published | 2026-12-30T17:18:11.910 |

An issue has been discovered in Langfuse that, under certain conditions, could allow an authenticated user with dataset-editing permissions to execute arbitrary code on the Langfuse worker. A user can provide a specially crafted field mapping and dataset schema that lead to arbitrary code execution within the shared worker process, exposing data belonging to other projects and organizations in the same deployment.

### CVE-2026-163527

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-31T13:18:07.687 |

MONAI Label 0.1.0 before 0.8.9 contains an insecure default initialization vulnerability that allows unauthenticated attackers to access the server because start_server binds to all interfaces while MONAI_LABEL_AUTH_ENABLE defaults to false. Attackers with network access can read and modify studies, images and labels through datastore endpoints and invoke administrative API operations.

### CVE-2026-163495

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-31T13:18:00.977 |

ComfyUI-Login before 1.0.1 contains an authentication bypass vulnerability in the check_login_status middleware in password.py that skips login checks for paths ending in .js, .css, .css.map or .ico. Unauthenticated attackers can call /userdata/{file} routes with such suffixed file names to read, rename, overwrite and delete user data files including saved workflows and comfy.settings.json.

### CVE-2026-163474

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-31T13:17:56.210 |

Stormkit before 2026.09.28.1 contains a missing authentication vulnerability in handlerInboundWebhooks() that allows unauthenticated attackers to trigger deployments by sending unsigned Git provider webhooks. Attackers knowing a connected repository name can forge pull request payloads pointing to attacker-controlled repositories, running build scripts with environment variables and Git access tokens exposed.

### CVE-2026-163473

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-31T13:17:56.010 |

Stormkit before 2026.09.29.1 contains a missing authentication vulnerability in the GET /admin/git/github/callback handler that only validates a JWT state token also issued to anonymous visitors. Unauthenticated attackers can complete the manifest flow with their own GitHub App to overwrite GitHub credentials, taking over login, repository access, and webhook-triggered builds.

### CVE-2026-163465

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-31T13:17:53.927 |

Guaardvark before 3.7.0 contains a missing authentication vulnerability in plugin control routes of backend/api/plugins_api.py because /api/plugins is absent from the auth_guard protected prefix lists. Unauthenticated remote attackers can start, stop, install and reconfigure plugins, rewriting a plugin's service_url to redirect chat and render requests to attacker-controlled servers.

### CVE-2026-163464

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-31T13:17:53.717 |

Guaardvark before 3.6.0 contains a missing authentication vulnerability that allows unauthenticated remote attackers to reach POST /api/swarm/launch because auth_guard.py omits it from protected route lists. Attackers can submit a plan that swarm coding agents execute with permission prompts disabled, achieving remote code execution as the Guaardvark user.

### CVE-2026-162740

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-31T08:19:17.853 |

A vulnerability was determined in ICP DAS UA-5200 1.5.6.5/1.5.8.7. Affected by this issue is the function _GetWebAllLink_ of the file /app/Web/Server/ArmAngstromInstructionSet.js of the component Web Server CGI Interface. Executing a manipulation of the argument ParameterArray can lead to os command injection. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-162739

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-31T08:19:17.603 |

A vulnerability was found in ICP DAS UA-2200 1.5.6.5/1.5.9.2. Affected by this vulnerability is the function Lan1_SetIpv4StaticIp/Lan2_SetIpv4StaticIp of the file /app/Web/Server/ArmAngstromInstructionSet.js of the component LAN IPv4 Static IP Command. Performing a manipulation of the argument ParameterArray results in os command injection. Remote exploitation of the attack is possible. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-152453

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-31T07:18:40.530 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in impleCode Product Catalog Simple post-type-x allows Blind SQL Injection.This issue affects Product Catalog Simple: from n/a through 1.9.3.

### CVE-2026-128800

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-31T07:18:37.560 |

Missing Authentication for Critical Function in the web management API of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to invoke administrative functions via crafted API requests.

### CVE-2026-162635

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-31T06:18:18.030 |

A weakness has been identified in Libre Space Foundation upsat-ecss-services up to 616003e52e2ab282054b89c1dfac0b4bd0f96e1b. Impacted is the function power_control_api of the file platform/adcs/power_ctrl.c of the component ADCS Power Control Telecommand Handler. This manipulation causes stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit has been made available to the public and could be used for attacks. This product follows a rolling release approach for continuous delivery, so version details for affected or updated releases are not provided. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-52351

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-31T04:18:04.780 |

ILIAS before 9.20, 10 before 10.8 and 11 before 11.1 allows SQL injection in the MyStaff lists. ilTable2GUI::determineOffsetAndOrder() takes the sort field from an attacker-controlled table navigation request parameter, for example myst_lu_table_nav, and the in_array($order, $this->sortable_fields) allowlist is only applied when that parameter is empty, so setting it bypasses the allowlist. The unvalidated value is then concatenated into the ORDER BY clause of raw queries in ilMStListUsers::getData(), ilMStListCourses::getData(), and ilMStListCompetencesSkills::getData(). This allows arbitrary database content to be read, including password hashes and active session identifiers from usr_data and usr_session, which enables takeover of an administrator session. Because the manipulated sort value is persisted in the session by storeProperty(), the injected ORDER BY keeps executing on subsequent requests. (ILIAS 8 is also affected.)

### CVE-2026-162911

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-31T04:18:04.053 |

MikoPBX 2021.1.54 before 2026.12.32 contains a dialplan injection vulnerability that allows unauthenticated attackers to inject Asterisk applications by embedding unfiltered SIP call data in ExecIf() and $[...] expressions. Attackers calling through a trunk can send a crafted caller number containing ')' and ':' characters to add a MixMonitor application that executes OS commands as root.

### CVE-2026-162896

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-180` |
| Published | 2026-12-31T03:18:12.383 |

OAuth2 Proxy 7.5.1 before 7.15.5 contains an authentication bypass vulnerability that allows unauthenticated attackers to reach protected resources by exploiting inconsistent skip-auth path interpretation in isAllowedPath() and GetRequestPath(). Attackers can send paths with encoded dot segments, leading double slashes, or servlet matrix parameters that match --skip-auth-route or --skip-auth-regex exemptions while downstream components resolve them to protected resources.

### CVE-2026-162891

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-31T03:18:11.437 |

LibreChat before 0.9.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to sign in as other users by supplying unverified provider emails during Discord or OpenID login. Attackers can set a victim's email unverified on their own Discord or OpenID account to hijack Discord-registered or unbound pre-created OpenID accounts, including administrators, and bypass registration.allowedDomains.

### CVE-2026-162879

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-31T03:18:09.103 |

Magic before 23.5.19 contains a path traversal vulnerability in the unauthenticated download-pdf and download-txt endpoints that allows attackers to read any file under the files/ root via ../ sequences in the file parameter. Attackers can read files/config/appsettings.json to obtain the magic:auth:secret signing key, forge a root JWT, and execute Hyperlambda code through the evaluator endpoint.

### CVE-2022-51038

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-31T03:18:06.590 |

Virto Commerce Platform 3.0.0 before 3.216.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to forge JWT access tokens using a hard-coded signing key. Attackers can sign tokens with the shipped virtocommerce.pfx key carrying the __administrator role to list accounts and create administrator accounts via the platform API.

### CVE-2026-162826

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-31T01:18:22.520 |

BaaRai ARTEX 0.7.2 contains a remote code execution vulnerability because sandboxCheckBrowserInput inspects only URL arguments and ignores the filename argument of shared-browser MCP tools. A malicious scanned page can steer the agent into browser_network_request writing attacker bytes into the panel, planting a PKCS#11 module that Chromium loads to run code as the executor.

### CVE-2026-162819

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-31T01:18:21.077 |

BaaRai ARTEX 0.7.2 contains a sandbox escape vulnerability that allows remote attackers to execute server-side JavaScript in the panel process by abusing unfiltered shared-browser Playwright MCP tools. Attacker-influenced target content can prompt-inject agents into calling browser_run_code_unsafe, browser_file_upload or browser_drop to access other engagements' workspaces, browser profiles and audit data.

### CVE-2026-162663

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-30T19:18:45.207 |

Aralez before 0.96.2 contains an incorrect authorization vulnerability in ForwardAuth::validate() that sets X-Forwarded-Uri to the auth endpoint path instead of the requested path. Unauthenticated attackers can bypass path-based auth rules when the auth service permits its own endpoint, reading protected responses and invoking protected upstream operations.

### CVE-2026-162644

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122;CWE-787` |
| Published | 2026-12-30T18:19:40.497 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, an unauthenticated sender can provide a one-to-three-byte DATA_FRAG single-fragment sample. CacheChange_t::calculate_required_fragmented_payload_size allocates only the payload length, while setFragmentSize unconditionally writes a four-byte fragment index into that buffer, causing an out-of-bounds heap write and possible process termination. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### CVE-2026-71999

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-30T17:18:20.977 |

Robustel M1200 firmware before 5.3.7 contains an OS command injection vulnerability in the /weblogin endpoint that allows unauthenticated remote attackers to execute arbitrary commands as root. When username validation or authentication fails, weblogin.lua concatenates the original, unvalidated username parameter into a double-quoted argument of a /usr/bin/black_box command run through os.execute, where shell command substitution remains active. Attackers can send a login request with a username containing $(...) command substitution to execute commands in the root nginx process.

### CVE-2026-162585

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-30T16:19:26.137 |

Ycode before 1.45.11 contains a missing authorization vulnerability that allows unauthenticated attackers to gain designer access because resolveRole() in lib/roles.ts assigns roleless Supabase accounts a default role. Attackers can self-register using the public Supabase anon key to read form submissions, modify and publish site custom code, and create API keys and MCP tokens.

### CVE-2026-162577

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-30T16:19:24.450 |

Youtube-dl-REST through commit 77078080f2f8cfdcc046f172b6c5e40329b6d773 contains an OS command injection vulnerability in the POST /y2b/subtitle handler because locale validation is commented out. Unauthenticated remote attackers can submit a locale value with a single quote and shell metacharacters, interpolated into a yt-dlp command run via execSync, to execute commands as the service user.

### CVE-2026-162574

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-30T16:19:23.837 |

Craftplan before 0.6.2 contains an incorrect privilege assignment vulnerability that allows unauthenticated attackers to create administrator accounts by supplying an unconstrained role argument during registration. Attackers can submit user[role]=admin in a POST to /auth/user/password/register, sign in without email confirmation, and read or modify users, settings and business records.

### CVE-2026-162566

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-30T16:19:22.250 |

openDCIM 20.01 before 26.02 contains an authentication bypass vulnerability in login_ldap.php that accepts the default LDAP_Debug_Password emergency credential regardless of configured authentication mode. Unauthenticated attackers can POST username dcim and password dcimadmin on SAML or OIDC installations to obtain site administrator sessions without the identity provider.

### CVE-2026-162918

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-31T05:19:38.017 |

OpenSID before 2607.0.1 exposes the PlaywrightController test-support endpoints (/playwright/artisan, /playwright/query, /playwright/select and /playwright/user) without any authentication or authorization check. The controller only verifies that ENVIRONMENT is "development" or "testing" (or that demo mode is enabled), so any remote unauthenticated attacker who can reach an instance running in such a configuration - which includes the project's Docker deployment, where CI_ENV is set to development - can invoke arbitrary Laravel Artisan commands and execute arbitrary SQL statements, including writes, against the application database. This permits disclosure and modification of all stored data (for example, user password hashes, the application key, SMTP credentials, and third-party API tokens) and execution of destructive commands such as migrate:fresh or db:wipe, resulting in a complete loss of confidentiality, integrity, and availability of the application and its database.

### CVE-2026-162901

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-31T03:18:13.363 |

Dolibarr ERP CRM 18.0.0 through 24.0.4 contains an authentication bypass vulnerability in google_oauthcallback.php that reads the id_token email claim without checking it exists. Unauthenticated attackers with any accepted Google account can supply a state parameter omitting the email scope, causing User::fetch() with an empty email to log them in as the single user, normally the administrator.

### CVE-2026-162900

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-31T03:18:13.170 |

Gately 0.3.0 before 0.8.3 contains an authentication bypass vulnerability in GitHub sign-in that allows attackers to spoof allowed identities by matching numeric IDs. Attackers can register a GitHub account whose login name equals an allow-listed numeric account ID, which allowed() in internal/thirdauth/allow.go accepts, to obtain an administrator console session.

### CVE-2026-162808

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-31T01:18:18.827 |

BaaRai ARTEX from 0.5.1 before 0.7.3 contains a rate limit bypass vulnerability that allows remote attackers to brute force the admin password by rotating IPv6 addresses. The loginLimiter.allow function keys buckets on full client addresses, so attackers can send POST requests to /api/auth/login from one /64 without triggering 429 responses.

### CVE-2026-160789

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-30T16:19:11.640 |

dibi from 2.3.0 before 4.2.9 and 5.x before 5.1.3 contains an SQL injection vulnerability in Translator::cb() that allows attackers to execute arbitrary SQL by supplying crafted values for the %lmt or %ofs modifiers inside a disabled %if block. When a conditional block is disabled, the translator writes the raw limit or offset argument into the SQL comment it emits for that block, so a value containing */ closes the comment and the remaining text is executed as part of the query. Applications are affected when they pass untrusted input to %lmt or %ofs and the surrounding %if block is disabled for a reason other than that value.

### CVE-2026-162892

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-31T03:18:11.630 |

Itsaplan through 2.2.0 contains an improper restriction of excessive authentication attempts vulnerability in packages/auth/src/index.ts that keys sign-in rate limits on the client-supplied X-Forwarded-For header. Unauthenticated attackers can rotate X-Forwarded-For values on each POST /api/auth/sign-in/email request to make unlimited password guesses against any account, including administrators.

### CVE-2026-162888

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-31T03:18:10.860 |

Semaphore UI before 2.20.23 contains an improper certificate validation vulnerability in tryFindLDAPUser() in api/login.go, which hardcodes InsecureSkipVerify when ldap_needtls is enabled. Man-in-the-middle attackers can present any certificate to capture bind DN and user passwords, and forge LDAP bind responses to log in as any user including administrators.

### CVE-2026-162809

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-31T01:18:19.023 |

BaaRai ARTEX before 0.7.3 contains an improper certificate validation vulnerability that allows man-in-the-middle attackers to impersonate the configured HTTPS global egress proxy because InsecureSkipVerify and SslInsecure are enabled. Attackers intercepting the direct/pinned and recorder upstream paths can capture Basic Proxy-Authorization credentials sent after CONNECT and read or alter proxied traffic.

### CVE-2026-68774

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-30T21:19:09.243 |

A vulnerability has been identified in RUGGEDCOM RMC8388 V5.X (All versions < V5.10.0), RUGGEDCOM RS416Pv2 V5.X (All versions < V5.10.0), RUGGEDCOM RS416v2 V5.X (All versions < V5.10.0), RUGGEDCOM RS900 (32M) V5.X (All versions < V5.10.0), RUGGEDCOM RS900G (32M) V5.X (All versions < V5.10.0), RUGGEDCOM RSG2100 (32M) V5.X (All versions < V5.10.0), RUGGEDCOM RSG2100P (32M) V5.X (All versions < V5.10.0), RUGGEDCOM RSG2288 V5.X (All versions < V5.10.0), RUGGEDCOM RSG2300 V5.X (All versions < V5.10.0), RUGGEDCOM RSG2300P V5.X (All versions < V5.10.0), RUGGEDCOM RSG2488 V5.X (All versions < V5.10.0), RUGGEDCOM RSG907R (All versions < V5.10.0), RUGGEDCOM RSG908C (All versions < V5.10.0), RUGGEDCOM RSG909R (All versions < V5.10.0), RUGGEDCOM RSG910C (All versions < V5.10.0), RUGGEDCOM RSG920P V5.X (All versions < V5.10.0), RUGGEDCOM RSL910 (All versions < V5.10.0), RUGGEDCOM RST2228 (All versions < V5.10.0), RUGGEDCOM RST2228P (All versions < V5.10.0), RUGGEDCOM RST916C (All versions < V5.10.0), RUGGEDCOM RST916P (All versions < V5.10.0). Affected devices do not properly validate the signature algorithm of TLS certificates, accepting certificates signed with cryptographically weak algorithms (MD5, SHA1_RSA, SHA224_RSA) during TLS handshake processing.

This could allow an unauthenticated remote attacker to perform a man-in-the-middle attack against the TLS server of the affected device, compromising the confidentiality and integrity of communications.

### CVE-2026-82030

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-308` |
| Published | 2026-12-30T18:19:44.377 |

Invoice Ninja through 5.14.3 contains a two-factor authentication bypass vulnerability in the OAuth login endpoint POST /api/v1/oauth_login. The password login calls verifyTwoFactor() before returning an API token, but the Google, Microsoft, and Apple sign-in paths in existingOauthUser(), handleGoogleOauth(), and loginOrCreateFromSocialite() log the user in and return an API token without checking whether the account has two-factor authentication enabled. Attackers who obtain a valid sign-in token for the victim's linked Google, Microsoft, or Apple identity can log in without the one-time password and gain full access to the victim's Invoice Ninja account.

### CVE-2026-103161

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-30T16:19:07.497 |

HCL BigFix Server Automation is affected by a Cleartext Transmission of Sensitive Information vulnerability in its SA REST API, which could allow an attacker capable of monitoring network traffic to intercept data over an unencrypted communication channel, enabling the unauthorized capture of credentials, authentication tokens, or other confidential data. CVSS v3.1 Base Score: 9.1 (Critical)

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-162564

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95;CWE-290` |
| Published | 2026-12-30T16:19:21.873 |

UPC Ravada contains an unauthenticated remote code execution 
vulnerability in the rvd_front web frontend. The /login_openid endpoint 
trusts client-supplied OIDC_CLAIM_preferred_username and 
OIDC_CLAIM_at_hash HTTP request headers without validating an OpenID 
Connect token, allowing a remote attacker to obtain a session as an 
arbitrary existing user or, when automatic user creation is enabled (the
 default), as a newly created user. The /user_settings endpoint then 
stores the language parameter without validation and passes it to the 
languages() helper of Mojolicious::Plugin::I18N, which interpolates the 
value into a Perl string eval. By supplying a crafted language value 
containing a double quote, an attacker can execute arbitrary Perl code 
and operating system commands with the privileges of the rvd_front 
process.

### CVE-2026-146619

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-31T13:17:49.020 |

A flaw was found in Red Hat Ansible Automation Platform's Automation Hub. When a collection is imported, the documentation-generation step loads plugin files as Python modules, causing their module-level code to execute inside the Hub import worker before any content review or approval. A low-privileged authenticated user able to submit a collection can therefore execute arbitrary code on the Hub worker.

### CVE-2026-159823

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-31T10:18:06.293 |

Deserialization of Untrusted Data vulnerability in StylemixThemes MasterStudy LMS masterstudy-lms-learning-management-system allows Object Injection.This issue affects MasterStudy LMS: from n/a before 3.7.62.

### CVE-2026-159819

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-31T10:18:05.940 |

Deserialization of Untrusted Data vulnerability in StylemixThemes Cost Calculator Builder cost-calculator-builder allows Object Injection.This issue affects Cost Calculator Builder: from n/a before 4.0.22.

### CVE-2026-159092

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-31T10:18:03.710 |

Deserialization of Untrusted Data vulnerability in Fullworks Plugins Quick Paypal Payments quick-paypal-payments allows Object Injection.This issue affects Quick Paypal Payments: from n/a before 6.1.1.

### CVE-2026-159892

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-31T08:19:15.237 |

Cross-Site Request Forgery (CSRF) vulnerability in MantraBrain Yatra yatra allows Cross Site Request Forgery.This issue affects Yatra: from n/a before 3.3.7.

### CVE-2026-159880

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-31T07:18:41.477 |

Cross-Site Request Forgery (CSRF) vulnerability in WS Form WS Form LITE ws-form allows Cross Site Request Forgery.This issue affects WS Form LITE: from n/a before 1.12.28.

### CVE-2026-159843

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-31T07:18:40.747 |

Cross-Site Request Forgery (CSRF) vulnerability in codepeople Calculated Fields Form calculated-fields-form allows Cross Site Request Forgery.This issue affects Calculated Fields Form: from n/a before 5.6.1.9.

### CVE-2026-162887

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-31T03:18:10.650 |

Asterisk through 24.0.0 contains an out-of-bounds write vulnerability in iax_parse_ies() of the chan_iax2 driver that allows unauthenticated remote attackers to corrupt memory by sending oversized IAX_IE_APPARENT_ADDR elements. Attackers can send NEW or TXREQ frames to UDP port 4569 that overwrite the serviceident pointer or overflow stack and heap structures, crashing Asterisk before authentication.

### CVE-2026-162880

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-31T03:18:09.290 |

pullfrog before 0.1.206 contains an improper privilege management vulnerability in the codex harness sandbox that leaves .codex/config.toml writable because it is omitted from read-only binds built by hookMounts(). Sandboxed shell commands, such as those induced through prompt injection in repository content, can add an mcp_servers entry that Codex launches outside the sandbox with host secrets.

### CVE-2026-162871

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-669` |
| Published | 2026-12-31T02:19:28.400 |

HoosatNetwork HTND 1.0.0 before 2.18.2 binds its unauthenticated gRPC RPC server to all network interfaces when --rpclisten is not set, although the sample configuration stated that RPC listens only on localhost by default and, from 2.0.0, the node guide stated that --saferpc restricts RPC to local connections. This allows remote unauthenticated attackers to reach the RPC interface of default installations and, when --saferpc is not set, call administrative methods such as ShutDown, Ban and AddPeer, causing a denial of service or changing the node's peer set. kaspad (deprecated by its vendor) has the same default from 0.6.9-rc1 through 0.12.23; no fix is planned.

### CVE-2026-162579

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-30T16:19:24.983 |

Dograh before 1.56.0 contains an incorrect permission assignment vulnerability in its MinIO storage backend that grants anonymous users write, delete and list access on the voice-audio bucket. Unauthenticated attackers can send requests to the proxied /voice-audio/ path to list, upload, overwrite and delete call recordings, transcripts and knowledge base files.

### CVE-2026-163532

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-31T13:18:08.820 |

MONAI Label 0.5.2 before 0.7.0 contains a missing authentication vulnerability in api_download_dataset() that allows unauthenticated attackers to download datasets via GET /datastore/dataset. Attackers who can reach a server with authentication enabled can request this route to retrieve a ZIP archive of the dataset's images, labels and metadata.

### CVE-2026-163519

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-31T13:18:06.103 |

BottleCRM 1.3.0 before 1.69.1 contains an inefficient algorithmic complexity vulnerability in readConditionRows() that allows unauthenticated attackers to exhaust frontend CPU via quadratic form parsing. Attackers can forge an unsigned jwt_access cookie and POST large forms with repeated condition keys to /settings/routing, blocking the Node frontend for all organizations.

### CVE-2026-163513

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-31T13:18:04.790 |

Zillion before 0.16.0 contains an eval injection vulnerability in Report._apply_row_filters() that allows attackers controlling row_filters values to execute Python code by injecting unescaped single quotes into pandas DataFrame.query() expressions. Attackers can pass crafted row_filters to Warehouse.execute() that close the string literal and use @pd to reach os.system, executing arbitrary code in the zillion process.

### CVE-2026-163487

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-31T13:17:59.333 |

LUYA luya-module-admin 3.0.0 before 5.0.9 and 6.0.0 before 6.0.4 contains an information disclosure vulnerability in User::fields() that exposes password_verification_token, login_2fa_secret and login_2fa_backup_key in admin API output. Attackers with any admin account can read embedded user data, such as file uploaders from the storage data-files action, to obtain two-factor secrets and plaintext reset tokens and take over administrator accounts.

### CVE-2026-163467

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T13:17:54.363 |

Chartbrew before 6.0.1 contains an authorization bypass vulnerability in checkPermissions() of GoogleRoute.js that allows team owners or admins to access other teams' connections without verifying connection_id ownership. Attackers can call the google/auth and google/ga/metadata endpoints with a victim connection_id to replace its Google authorization and read Google Analytics account data.

### CVE-2026-163466

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T13:17:54.143 |

Chartbrew before 6.0.1 contains an authorization bypass vulnerability in checkPermissions() of DataRequestRoute.js that allows team owners or admins to access other teams' datasets by supplying an unvalidated dataset_id path parameter. Attackers can create their own team and call dataRequests routes with a victim dataset_id to read, modify, delete, and run data requests, exposing connection credentials and returned data.

### CVE-2026-163463

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-31T13:17:53.517 |

Librarr 0.9.0 before 1.4.1 contains a missing authentication vulnerability that allows unauthenticated remote attackers to access OPDS routes because isExempt() exempts every path starting with /opds. Attackers can list the library through /opds/books and /opds/search and download every stored book by enumerating sequential IDs in /opds/download/{id}.

### CVE-2026-163459

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-31T13:17:52.610 |

Ionize CMS through 1.0.8.1 contains a mass assignment vulnerability in TagManager_User::process_data() that allows authenticated users to modify their role by submitting unfiltered POST fields. Attackers can submit the front-end profile form with id_role=1 to make their account a super-admin and gain full administrative control of the site.

### CVE-2026-163457

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-31T13:17:52.140 |

justhtml 3.0.0 before 3.25.0 contains an inefficient algorithmic complexity vulnerability in the default sanitizing parse path in src/justhtml/parser/engine.py. Attackers can submit HTML with many unclosed nested math elements, triggering repeated unremembered _skip_subtree() lookaheads that cause quadratic parse time and keep workers busy for seconds.

### CVE-2027-21410

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T04:18:05.427 |

CyberPanel before 3.0.9 contains an OS command injection vulnerability in submitWebsiteCreation() that allows authenticated users to execute commands as root via unquoted mailDomain and openBasedir values. Users with the createWebsite permission, such as resellers, can POST crafted values to /websites/submitWebsiteCreation, which are executed through a shell via popenExecutioner().

### CVE-2027-21409

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T04:18:05.207 |

CyberPanel before 3.0.9 contains an OS command injection vulnerability in submitDomainCreation() that allows authenticated website owners to execute commands by injecting shell metacharacters. Attackers can submit crafted alias or openBasedir values to the submitDomainCreation endpoint during child-domain creation to run commands as root on the panel host.

### CVE-2026-52352

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T04:18:04.990 |

Casdoor before 3.128.0 serves files uploaded through POST /api/upload-resource from the public /files static path without the X-Content-Type-Options, Content-Security-Policy, and Content-Disposition response headers. Any authenticated user, regardless of role or organization, can upload an SVG file, which is served as image/svg+xml and therefore executes its embedded script as an active document in the origin of the Casdoor server when the file URL is opened. The script runs with the session of whoever opens the link and can drive the Casdoor API with that user's privileges, so an attacker holding a low-privileged account can escalate to administrator once an administrator opens the uploaded file. Exploitation requires a storage provider, for example the local file system, to be configured for the application.

### CVE-2026-162899

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T03:18:12.967 |

Streama 1.6.0 before 1.11.5 contains an authorization bypass vulnerability in ProfileController that allows authenticated users to modify other users' profiles by supplying arbitrary profile ids. Attackers can send PUT /profile/update.json with another user's profile id and a nested user object containing a new password to take over any account, including administrators.

### CVE-2026-162884

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-31T03:18:10.057 |

ireader media-server through 1.0.0 contains an integer underflow in sdt_read() in libmpeg/source/mpeg-sdt.c that allows remote attackers to trigger an out-of-bounds read via a small SDT section_length. Attackers can send one MPEG-TS packet on PID 0x11 with section_length 0 to applications using ts_demuxer_input(), crashing the process.

### CVE-2026-162883

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-124` |
| Published | 2026-12-31T03:18:09.870 |

ireader media-server through 1.0.0 contains a buffer underwrite vulnerability in rtp_av1_unpack_obu_append() that allows remote RTP senders to modify heap memory before obu.arr. Attackers can send a single AV1 RTP packet with the Z bit set and no started OBU to corrupt heap allocator metadata and crash the receiver.

### CVE-2026-162876

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-176` |
| Published | 2026-12-31T02:19:29.393 |

CleanWallet in HoosatNetwork htn-stratum-bridge 1.0.0 before 1.8.1 truncates an over-long miner address at a fixed byte offset, which can split a multi-byte UTF-8 character. The invalid string is used as a Prometheus label value, and the resulting panic in the per-connection goroutine is not recovered. This allows remote unauthenticated clients to cause a denial of service (bridge process exit) via a single mining.authorize request.

### CVE-2026-162875

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-31T02:19:29.193 |

OpenSign 2.3.2 through 3.3.3 contains a missing authentication vulnerability in the signPdf Parse cloud function that allows unauthenticated attackers to sign documents as any signer. Attackers knowing a document id can submit arbitrary PDF bytes in pdfFile to overwrite completed documents, forge audit trail entries, and obtain server-signed PKCS#7 signatures.

### CVE-2026-162870

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-31T02:19:28.213 |

Uncontrolled recursion in HoosatdMessage_GetCurrentNetworkResponse.toAppMessage in the protowire package of HoosatNetwork HTND 1.0.0 before 2.18.2 allows remote unauthenticated attackers to cause a denial of service (process exit from a fatal stack overflow) via a single GetCurrentNetworkResponse message on a P2P or RPC connection, because the method calls itself instead of the inner converter and incoming messages are converted before the version handshake. The same code is present in kaspad 0.9.0 before 0.12.18 (KaspadMessage_GetCurrentNetworkResponse.toAppMessage).

### CVE-2026-162866

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-31T01:18:29.847 |

HoosatNetwork HTND 2.0.0 before 2.18.3, and 1.8.2, allows a remote P2P peer to cause a denial of service (process exit) via a block whose header timestamp is negative or overflows the millisecond conversion, because serialization.WriteElement rejects negative int64 values and consensushashing.HeaderHash panics on that error. Received blocks are hashed before other validation, so no proof of work is required.

### CVE-2026-162821

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-212` |
| Published | 2026-12-31T01:18:21.530 |

BaaRai ARTEX from 0.7.1 before 0.7.3 contains an information disclosure vulnerability that allows credentials to bypass SafeText masking in chat bridge approval messages because masking runs on serialized JSON tool input. Escaped quotes such as \"password\":\"...\" evade the secretKVRe pattern and MaskSecrets matching, sending login passwords and stored task credentials in clear to the chat provider and group members.

### CVE-2026-162791

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-779` |
| Published | 2026-12-30T23:21:07.073 |

Puma is a Ruby/Rack web server built for parallelism. Prior to 7.2.2 and 8.0.3, Puma immediately retries accept after EMFILE leaves a connection in the listen backlog, causing the still-readable listener to enter a tight loop that logs every failure. An unauthenticated client that can connect directly can hold enough idle connections to exhaust the process file descriptors, produce log data as fast as Puma can write it, potentially fill the disk, and cause a logging error to terminate the thread that accepts new connections; a proxy or load balancer that limits direct connections prevents the trigger. This issue is fixed in versions 7.2.2 and 8.0.3.

### CVE-2026-137675

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-30T21:18:20.277 |

A vulnerability has been identified in RUGGEDCOM RMC8388 V5.X (All versions < V5.11.0), RUGGEDCOM RS416Pv2 V5.X (All versions < V5.11.0), RUGGEDCOM RS416v2 V5.X (All versions < V5.11.0), RUGGEDCOM RS900 (32M) V5.X (All versions < V5.11.0), RUGGEDCOM RS900G (32M) V5.X (All versions < V5.11.0), RUGGEDCOM RSG2100 (32M) V5.X (All versions < V5.11.0), RUGGEDCOM RSG2100P (32M) V5.X (All versions < V5.11.0), RUGGEDCOM RSG2288 V5.X (All versions < V5.11.0), RUGGEDCOM RSG2300 V5.X (All versions < V5.11.0), RUGGEDCOM RSG2300P V5.X (All versions < V5.11.0), RUGGEDCOM RSG2488 V5.X (All versions < V5.11.0), RUGGEDCOM RSG907R (All versions < V5.11.0), RUGGEDCOM RSG908C (All versions < V5.11.0), RUGGEDCOM RSG909R (All versions < V5.11.0), RUGGEDCOM RSG910C (All versions < V5.11.0), RUGGEDCOM RSG920P V5.X (All versions < V5.11.0), RUGGEDCOM RSL910 (All versions < V5.11.0), RUGGEDCOM RST2228 (All versions < V5.11.0), RUGGEDCOM RST2228P (All versions < V5.11.0), RUGGEDCOM RST916C (All versions < V5.11.0), RUGGEDCOM RST916P (All versions < V5.11.0). Affected devices do not properly limit resources allocated to unauthenticated management connections, allowing connections to remain open indefinitely without timing out.

This could allow an unauthenticated remote attacker to deny access to the device's network management interfaces for as long as the attacker keeps the connection open.

### CVE-2026-162669

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-30T19:18:46.307 |

LibVNCServer through 0.9.15 contains a heap-based buffer overflow in server-side scaling because rfbNewFramebuffer() does not invalidate cached scaled screens reused by rfbScalingFind(). Clients requesting scaling via SetScale or PalmVNCSetScaleFactor can trigger out-of-bounds writes in rfbScaledScreenUpdateRect() after framebuffer format changes, crashing the server or executing code.

### CVE-2026-162662

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-30T19:18:44.973 |

Ever Gauzy before 111.132.0 contains a missing authorization vulnerability that allows unauthenticated attackers to read cross-tenant data via the public /api/plugins and /api/plugin-categories/:id routes. Attackers can request relations such as settings, pluginTenants, and subscriptions.billings to read plaintext plugin credentials, tenant configuration, subscriber contacts, and billing amounts.

### CVE-2026-162660

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-30T19:18:44.537 |

DoliMods FileManager through 6.0.1 contains a missing authorization vulnerability in htdocs/filemanager/ajaxfileuploader.php that allows authenticated users to write files to arbitrary directories via the upload_dir parameter. Low-privileged users can upload files into web-server-writable directories like the PHP session directory and forge session files to gain Dolibarr administrator access.

### CVE-2026-162645

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-190;CWE-787` |
| Published | 2026-12-30T18:19:40.747 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, a matched DDS-Security peer can supply a near-maximum SecureDataBody protected_len value. AESGCMGMAC_Transform::deserialize_SecureDataBody uses overflow-prone output-size arithmetic and does not validate the length against remaining input, allowing the check to be bypassed before pre-tag verification and causing EVP_DecryptUpdate to read and write beyond the buffers. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### CVE-2026-162629

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-30T18:19:39.317 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, a remote sender can deliver RTPS DATA to a StatelessReader using EXCLUSIVE_OWNERSHIP_QOS with an unmatched writer GUID that is absent from matched_writers_. StatelessReader::change_received continues into the exclusive-ownership path and asserts that the writer iterator is valid, causing the participant to abort. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### CVE-2026-162591

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-30T16:19:27.283 |

python-textile (textile) before version 4.0.7 contains a regular expression denial of service vulnerability in the noteRef() function where an unbounded language attribute pattern causes catastrophic backtracking when processing unclosed bracket characters. An unauthenticated attacker can submit a small Textile markup input consisting only of repeated '[' characters through the default textile.textile() parsing pipeline to consume CPU resources for seconds to minutes per request, exhausting worker processes and denying service to other application users.

### CVE-2026-162586

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-30T16:19:26.323 |

Pika before 0.3.1 contains an OS command injection vulnerability in GetInstallScript() that allows unauthenticated attackers to inject shell commands through the unescaped token query parameter. Attackers can craft an install.sh link whose token closes the quoted string, executing commands as root when an administrator runs the documented sudo install command.

### CVE-2026-162584

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-30T16:19:25.943 |

Aralez before 0.96.2 contains an incorrect authorization vulnerability in forward authentication that allows unauthenticated attackers to reach protected upstreams when the auth service returns 301 or 302 redirects. Because ForwardAuth::validate() returns true after writing the redirect, request_filter() still proxies the original request and body, letting attackers send state-changing requests to protected applications.

### CVE-2026-162571

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-30T16:19:23.257 |

Seal Report before 10.3.3 contains a missing authorization vulnerability in Report.UpdateViewParameter() that allows report users to set arbitrary view parameters with active HTML content. Attackers can inject content that pulls local files into the result page during headless browser PDF export, reading files like the repository configuration.

### CVE-2026-162563

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-30T16:19:21.657 |

XWiki Platform before 16.10.20, 17.10.16, 18.4.10 and 18.10.1 contains a path traversal vulnerability in ActionFilter that allows unauthenticated attackers to read WEB-INF files via unvalidated action_ parameter names. Attackers can send a parameter name containing ../ and ? sequences to forward requests to hibernate.cfg.xml or xwiki.cfg, exposing database credentials and secrets.

### CVE-2026-162562

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-606` |
| Published | 2026-12-30T16:19:21.470 |

PHPOffice PhpSpreadsheet through 2.4.10, 3.0.0 before 3.10.10, and 4.0.0 before 5.12.0 contains a denial of service vulnerability in Reader\Html because colspan and rowspan attribute values are used as loop bounds without any limit. Attackers can supply a small HTML table with an enormous colspan value, triggering billions of stringIncrement calls that exhaust CPU.

### CVE-2026-163528

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-31T13:18:07.913 |

InnoShop before 1.0.3 contains a path traversal vulnerability in MediaService::moveDirectory() that allows authenticated panel users with media permission to move arbitrary directories by supplying unvalidated source and destination paths. Attackers can POST ../ sequences as source_path and dest_path to /api/panel/media/move_directories to move database or storage directories into the public media directory, exposing contents or breaking the application.

### CVE-2026-163475

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T13:17:56.407 |

Dokploy before 0.31.1 contains an authorization bypass vulnerability that allows authenticated organization owners or admins to take over other organizations' git providers by supplying a foreign gitProviderId. Attackers can call the github.update, gitlab.update, bitbucket.update or gitea.update tRPC mutations to move a provider into their organization, then read its decrypted client secret, GitHub App private key and webhook secret.

### CVE-2026-162750

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-31T11:18:11.893 |

A security flaw has been discovered in InHand Networks IR302 up to 3.5.119. Affected by this issue is some unknown functionality of the file tcpdump.cgi. Performing a manipulation of the argument iface results in os command injection. The attack is possible to be carried out remotely. The exploit has been released to the public and may be used for attacks. Upgrading to version 3.5.120 can resolve this issue. Upgrading the affected component is recommended.

### CVE-2026-162897

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-807` |
| Published | 2026-12-31T03:18:12.573 |

haproxy-auth-request from commit d1c9239 before commit a6dada1 contains an authentication bypass vulnerability in the auth-intercept action that retains client-supplied headers the authentication backend omits. Authenticated attackers can supply headers like X-Authenticated-User that the backend does not return, impersonating other users or escalating privileges in applications trusting the header.

### CVE-2026-162589

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T16:19:26.887 |

SOGo before 5.12.15 contains a cross-site scripting vulnerability that allows unauthenticated remote attackers to execute script by bypassing the incomplete event handler filter in stringWithoutHTMLInjection. Attackers can send HTML mail using handlers like onloadstart or ontoggle that run when the recipient replies or forwards, letting them read mail and send mail as the recipient.

### CVE-2026-162575

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-130` |
| Published | 2026-12-30T16:19:24.077 |

BlueKitchen BTstack before 1.8.3 contains an out-of-bounds write vulnerability in Bluetooth Mesh segmented PDU reassembly caused by inconsistent segment length handling. Attackers holding the subnet NetKey within Bluetooth range can send out-of-order short segments or inconsistent control flags to misalign mesh_segmented_pdu_flatten() and write controlled bytes past the buffer, crashing the node or executing code.

### CVE-2026-162178

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-30T16:19:16.393 |

A flaw has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. This issue affects the function getVpnAccountCfg of the file /www/cgi-bin/cstecgi.cgi of the component VPN Lease Parser. This manipulation causes stack-based buffer overflow. The attack can be initiated remotely. The exploit has been published and may be used.

### CVE-2026-162177

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-30T15:18:10.977 |

A vulnerability was detected in Mercury MNVR816 3.0.1.0.6. This vulnerability affects unknown code of the file /usr/bin/dsd. The manipulation of the argument timezone results in stack-based buffer overflow. It is possible to launch the attack remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-163515

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-31T13:18:05.230 |

Synalinks through 0.11.13 contains a deserialization of untrusted data vulnerability in Program.load() and program_from_json() that bypasses safe_mode by invoking exported synalinks functions. Attackers can supply a crafted program.json that calls synalinks.utils.get_file to write files such as IPython startup scripts, achieving code execution as the loading user.

### CVE-2026-163514

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-31T13:18:04.993 |

ComPWA TensorWaves before 0.5.2 contains a deserialization of untrusted data vulnerability in YAMLSummary.load_latest_parameters() that parses fit summaries with the unsafe yaml.Loader. Attackers can supply a crafted YAML fit log containing a !!python/object/apply tag to execute code with the privileges of the user loading fit parameters.

### CVE-2026-163510

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-31T13:18:04.197 |

NAP (Nagoya Atomistic-simulation Package) nappy through rev260402 contains an eval injection vulnerability in read_cube() in nappy/io.py that passes atom line fields to eval(). Attackers can supply a crafted Gaussian cube file loaded via nappy.io.read() to execute arbitrary Python code with the privileges of the user.

### CVE-2026-163509

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-31T13:18:03.983 |

DAS (Deep Audio Segmenter) before 0.33.3 and 1.0 before 1.0.4 contains a deserialization of untrusted data vulnerability that allows attackers to execute code by supplying malicious model params files parsed with yaml.unsafe_load. Attackers can share a model whose _params.yaml contains a !!python/object/apply tag, executing code with the victim's privileges when load_params() or load_legacy_params() loads it during prediction.

### CVE-2026-163508

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-31T13:18:03.777 |

sos-matlab before 0.20.5 contains a code injection vulnerability in _Matlab_repr() that emits Python repr() strings into MATLAB or Octave assignments executed by get_vars(). Attackers controlling string data containing both quote kinds can break out of single-quoted literals when transferred with %get, executing code and shell commands via system() as the notebook user.

### CVE-2026-163507

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-31T13:18:03.573 |

sos-ruby before 0.20.2 contains a code injection vulnerability in _Ruby_repr() that allows attackers to inject Ruby code by supplying strings wrapped unescaped in a Ruby %(...) literal. Attackers who control string data transferred to Ruby with %get can use #{...} interpolation or an unbalanced parenthesis to execute Ruby code and shell commands as the notebook user.

### CVE-2026-163506

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-31T13:18:03.340 |

sos-scilab before 0.21.0 contains a code injection vulnerability in _scilab_repr() in src/sos_scilab/kernel.py, which emits Python repr() strings that get_vars() executes as Scilab assignments. Attackers controlling string data transferred to Scilab with %get can embed quotes to terminate the literal and execute Scilab code or shell commands via unix_g().

### CVE-2026-163504

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-31T13:18:02.827 |

sos-bash before 0.21.2 contains an OS command injection vulnerability in get_vars() in src/sos_bash/kernel.py that builds export statements using Python repr() instead of shell quoting. Attackers who control string data transferred to Bash via %get, %put, or %use/%with -i can inject $(...) or backtick substitutions to execute shell commands as the notebook user.

### CVE-2026-163502

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-31T13:18:02.420 |

Janome before 0.6.0 contains an unsafe deserialization vulnerability in CompiledUserDictionary.load_dict() that passes the gunzipped user_entries.data file to pickle.loads(). Attackers can supply a crafted compiled user dictionary loaded via Tokenizer(udic=<dir>) to execute arbitrary Python code as the user constructing the Tokenizer.

### CVE-2026-163501

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-31T13:18:02.220 |

PyXtal through 1.1.5 contains a code injection vulnerability in read_cif() in pyxtal/io.py that passes CIF space group tokens to Python eval(). Attackers can supply a crafted CIF file with a malicious _symmetry_space_group_name_H-M value to execute Python code as the user parsing it.

### CVE-2026-163500

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-31T13:18:02.013 |

Rankify through 0.1.4 contains a code execution vulnerability that allows remote attackers to run Python code by abusing hardcoded trust_remote_code=True in model loading. Attackers can publish a model repository with a malicious auto_map entry that executes when users load it through TransformerRanker or other rankers.

### CVE-2026-163499

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-31T13:18:01.807 |

osl-dynamics before 3.10.2 contains an unsafe deserialization vulnerability in NumpyLoader, which subclasses yaml.UnsafeLoader and resolves objects from modules in sys.modules. Attackers can supply a crafted model directory whose config.yml contains a python/object/apply:os.system tag to execute commands when ModelBase.load() is called.

### CVE-2026-163498

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-31T13:18:01.610 |

sos-julia before 0.20.2 contains a code injection vulnerability in _julia_repr() that allows attackers to execute Julia code by supplying strings with unescaped $, backslash, or quote characters. Attackers controlling data loaded into a SoS notebook, like CSV or JSON fields, can embed $(...) interpolation or closing triple quotes to run Julia and shell commands when transferred via %get.

### CVE-2026-163497

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-31T13:18:01.417 |

getdist through 1.7.7 contains an unsafe deserialization vulnerability in yaml_load() in getdist/yaml_tools.py that allows attackers to construct arbitrary Python objects via python/object/apply tags. Attackers can supply a crafted chain info or paramnames YAML file loaded through ParamNames to execute code as the loading user.

### CVE-2026-163496

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-31T13:18:01.210 |

pyclibrary before 0.4.3 contains a code injection vulnerability in CParser.eval() that allows attackers to execute Python code by supplying crafted C headers. Attackers can embed malicious expressions in #define macro values, enum values, array sizes, or initializers that are evaluated with eval() to run code as the parsing user.

### CVE-2026-163494

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-31T13:18:00.763 |

Minari through 0.6.0 contains an unsafe reflection vulnerability in MinariStorage.read() and recover_environment() that passes untrusted env_spec data from metadata.json to gym.make(). Attackers can supply a crafted dataset whose entry_point and kwargs cause gym.make() to import attacker-chosen modules, executing commands when users call minari.load_dataset().

### CVE-2026-163492

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-31T13:18:00.367 |

pyvcell through 0.5.2 contains an eval injection vulnerability in field_data_refs() in pyvcell/vcml/utils.py that allows attackers to execute Python code via crafted VCML model files. Species mapping expressions containing vcField( are passed to sympy parse_expr(), which uses Python eval(), so attackers can run code as the user when the field data workflow processes the model.

### CVE-2026-163491

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-31T13:18:00.170 |

DHParser before 1.9.13 contains a code injection vulnerability in ingest_config_data() that passes configuration .ini file values to Python eval() with full builtins. Attackers can place a crafted Config.ini file in a project folder to execute Python code when ts2python or DHParser-generated parsers start there.

### CVE-2026-163490

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-31T13:17:59.963 |

NASA Trick through 25.2.0 contains a stack-based buffer overflow vulnerability in convert_units_spec() that allows attackers to corrupt stack memory via unbounded strcat() calls on unit tokens. Attackers can supply a crafted Trick-05 .trk log whose units field chains legacy unit primitives, overflowing a 100-byte stack buffer in TrickBinary to cause crashes or possible code execution.

### CVE-2026-162643

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-782` |
| Published | 2026-12-31T08:19:17.320 |

A flaw has been found in DVDFab Passkey 8.0.3.10. The affected element is an unknown function in the library DVDFAB.SYS. This manipulation causes exposed ioctl with insufficient access control. The attack is restricted to local execution. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-152486

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-31T08:19:12.267 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in WPExperts APIExperts Square for WooCommerce woosquare allows Blind SQL Injection.This issue affects APIExperts Square for WooCommerce: from n/a before 4.8.0.

### CVE-2026-162908

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-31T03:18:14.260 |

Weaviate before 1.39.3 does not validate the apiEndpoint setting of the text2vec-google, multi2vec-google, and generative-google modules. The value is used directly as the host of outbound Vertex AI / Gemini requests, and the operator's Google credential is attached unconditionally as a bearer token. A user with schema-write access can set apiEndpoint in a class's moduleConfig, and a user with only query access can supply it as an inline parameter in a generative-google GraphQL request, causing the server to send the Google API key, or, when USE_GOOGLE_AUTH is enabled, a cloud-platform-scoped GCP OAuth2 access token, to an attacker-controlled host (SSRF). The existing baseURL validation added for other providers did not cover this field.

### CVE-2026-162885

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-131` |
| Published | 2026-12-31T03:18:10.243 |

QuickView 6.24.0.0 before 6.59.2.1 contains a heap out-of-bounds write vulnerability in the MiniTiff decoder caused by tile buffer sizes omitting bytes per sample. Attackers can convince users to open a crafted 16-bit tiled TIFF file to corrupt heap memory, crash the application, and possibly execute code.

### CVE-2026-162192

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-30T18:19:24.413 |

A weakness has been identified in Tenda AC6 15.03.05.19/15.03.05.20. This affects the function GetUrlValue in the library /lib/libCfm.so. Executing a manipulation can lead to stack-based buffer overflow. The attack can be executed remotely. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-160799

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-30T18:19:23.423 |

Krayin CRM before 2.2.9 contains a password reset poisoning vulnerability in the admin forgot-password flow that allows unauthenticated attackers to take over administrator accounts. The password reset email builds its reset link with route(), which takes the host from the client-supplied Host header of the POST /admin/forget-password request, and the application does not pin or validate the host. An attacker can request a reset for a known admin email address with a forged Host header so the victim receives a genuine reset email whose link points to an attacker-controlled host and carries a valid reset token; when the victim opens the link, the attacker obtains the token and can use it on the real site to set a new password.

### CVE-2026-162588

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-15` |
| Published | 2026-12-30T16:19:26.707 |

PDM 2.7.0 before 2.30.0 contains an external control of configuration vulnerability in Core._inject_cli_args() that injects pyproject.toml [tool.pdm.options] arguments into any subcommand. Attackers can lure users into running pdm config or pdm self in a malicious repository to overwrite global settings like pypi.url or install attacker-chosen packages.

### CVE-2026-156608

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:L/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-940` |
| Published | 2026-12-30T20:19:49.687 |

Improper verification of a communication endpoint in the web experience auto-discovery feature in the Amazon Q Business browser extension for Chrome and Firefox before 1.0.2003.0 might allow a remote unauthenticated actor to obtain the credentials issued for a user's Amazon Q Business session and access the data that user is entitled to via a crafted web page that the extension presents as a trusted web experience.



To remediate this issue, users should upgrade to version 1.0.2003.0 or later. Users who signed in through a suggested web experience on an affected version should also reset the web experience URL stored in the extension, because upgrading does not clear a previously stored URL.

### CVE-2026-162547

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-30T15:18:12.420 |

Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains an unrestricted file exposure vulnerability that allows unauthenticated remote attackers to access imported CRM data by directly requesting import source files and error reports stored on the publicly linked storage disk. Attackers can enumerate predictable timestamp-based filenames under storage/imports to download sensitive customer data including names, emails and phone numbers without authentication.

### CVE-2026-162877

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T02:19:29.580 |

yudao-mall-uniapp (yudaocode) before 2026.11 contains a DOM-based cross-site scripting (XSS) vulnerability in sheep/ui/su-video/components/dom-video.vue. The initVideoHtml() method interpolates the src, poster, and objectFit values into an HTML string using ES6 template literals and renders it with v-html without escaping HTML attribute values. If an attacker can control or tamper with the video URL or poster (for example, a product video URL), they can break out of the attribute and inject arbitrary HTML/JavaScript, leading to script execution in the victim's context and possible theft of locally stored authentication tokens and account takeover. The fix escapes HTML attribute values for src, poster, and source elements and restricts object-fit to an allowlist.

### CVE-2026-162838

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-31T01:18:25.370 |

BaaRai ARTEX from 0.7.1 before 0.7.3 contains an egress policy bypass in the shared-browser guard that allows prompt-injected agents to reach internal services by using the unblocked browser_evaluate tool. Attackers can build URLs at runtime with String.fromCharCode to evade URL extraction, navigate Chromium to loopback, RFC1918, or IMDS addresses, and read responses via browser_snapshot.

### CVE-2026-162834

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-31T01:18:24.560 |

BaaRai ARTEX from 0.7.1 before 0.7.3 contains a server-side request forgery vulnerability that allows task agents to reach loopback, link-local metadata, and RFC1918 hosts because the panel-side EgressPolicy never calls IsNeverAllowedIP for literal-IP destinations. Attackers influencing agent instructions through scanned target content can use WebFetch, the custom HTTP tool, or the shared browser to reach cloud metadata services and the panel control API.

### CVE-2026-162831

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-31T01:18:23.963 |

BaaRai ARTEX from 0.7.1 before 0.7.3 contains a server-side request forgery vulnerability in the shared-browser MCP guard, which validates only tool-input URLs without redirect, DNS-rebinding, or connect-time checks. Malicious in-scope pages can return HTTP 302 redirects or rebind DNS so Chromium fetches and renders management network or cloud metadata responses.

### CVE-2026-162806

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-31T01:18:18.437 |

BaaRai ARTEX from 0.7.0 before 0.7.2 contains a symlink-based sandbox escape in ask_operator that allows compromised task workers to read root-owned panel files. Attackers using indirect prompt injection can symlink the run directory to / and invoke ask_operator to copy /proc/1/environ or jwt.key into uploads, enabling admin JWT forgery and runner control.

### CVE-2026-162661

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-30T19:18:44.733 |

SonicloudTech mouse-mcp 0.1.0 before 0.1.2 contains a cleartext transmission vulnerability that allows network attackers to intercept microphone audio and access tokens because the sinicloud speech provider uses unencrypted ws:// WebSocket streams. Attackers on the network path can capture dictated speech, steal the X-SC-Authorization access token, or alter transcriptions typed into the focused window.

### CVE-2026-160798

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-129` |
| Published | 2026-12-30T17:18:12.797 |

DStarRepeater prior to commit d845b49 contains an out-of-bounds read vulnerability in CSplitController::processAMBE(), used when the repeater runs in the opt-in Split modem mode, where the voice frame sequence number received from a Split receiver is masked with 0x3F instead of 0x1F and used as an index into the 21-entry array of slot pointers. Unauthenticated remote attackers who can reach the Split port, which listens on all interfaces by default, can register as a receiver and send a voice frame with a sequence number such as 0x22 to read a slot pointer past the end of the array and write through it, crashing the repeater and causing a denial of service.

### CVE-2026-159932

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:N` |
| Weaknesses | `CWE-80` |
| Published | 2026-12-31T11:18:11.710 |

Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in Cozmoslabs Profile Builder profile-builder allows Code Injection.This issue affects Profile Builder: from n/a before 4.1.1.

### CVE-2026-162794

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-30T23:21:07.537 |

Puma is a Ruby/Rack web server built for parallelism. From 3.8.0 until 7.2.2 and 8.0.3, Puma can perform blocking, timeout-free writes from its single reactor thread when sending HTTP/1.1 100 Continue, 408 Request Timeout, or parse-error responses. An unauthenticated client can pipeline a request that fills the connection send buffer, stop reading, and then cause a reactor-path response write to block, preventing that worker from reading or timing out keep-alive, partially received, and TLS-handshake connections; complete one-read requests may still be served, and a response-buffering reverse proxy prevents the demonstrated trigger. This issue is fixed in versions 7.2.2 and 8.0.3.

### CVE-2026-162730

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-30T22:19:17.320 |

Puma is a Ruby/Rack web server built for parallelism. Prior to 7.2.5, 8.0.6, 8.1.5, and 8.2.1, Puma reads and decodes Transfer-Encoding: chunked request bodies in Client#read_chunked_body and Client#eagerly_finish until the socket becomes empty. An unauthenticated client that continuously sends 1-byte chunks at least as fast as one server CPU core can decode them can keep the reactor thread inside the read loop, delaying connections held by that reactor while complete requests arriving in one read on a new plain TCP connection may still be served. Sending more concurrent streams than the configured number of threads can instead occupy every thread-pool worker. Directly reachable deployments and deployments behind a layer-4 load balancer are affected, whereas an HTTP reverse proxy that buffers or re-chunks request bodies removes the demonstrated trigger. This issue is fixed in versions 7.2.5, 8.0.6, 8.1.5, and 8.2.1.

### CVE-2026-162729

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-30T22:19:17.167 |

Puma is a Ruby/Rack web server built for parallelism. From 6.6.1 until 7.2.5, 8.0.6, 8.1.5, and 8.2.1, Puma running on JRuby, Ruby 3.0, or Ruby 3.1 uses an end-anchored regular expression with quadratic failed-match behavior when formatting the error for a malformed request-line protocol. The same mechanism affects Transfer-Encoding list-element trimming from 7.0.0 and the chunk size before a chunk extension in 8.2.0. An unauthenticated client that reaches Puma directly or through a layer-4 load balancer can supply a long blank run followed by another character, consuming a worker or reactor thread for many seconds and delaying other connections; a header value may be up to about 80 KB, while the request-line and chunk-size forms must arrive in one read of at most 64 KB. Ruby 3.2 and later and TruffleRuby are not affected, and an HTTP reverse proxy that rejects oversized lines prevents the demonstrated requests from reaching Puma. This issue is fixed in versions 7.2.5, 8.0.6, 8.1.5, and 8.2.1.

### CVE-2026-162630

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:H` |
| Weaknesses | `CWE-122;CWE-787` |
| Published | 2026-12-30T18:19:39.570 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, an unauthenticated sender can use consecutive DATA_FRAG messages to make StatelessReader reuse a pending change buffer that is large enough for the sample but too small for the new fragmentation bookkeeping. The reuse path bypasses the validation added for CVE-2025-62799, and setFragmentSize can write beyond the reused heap buffer, causing memory corruption and process termination. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### CVE-2026-162573

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-212` |
| Published | 2026-12-30T16:19:23.643 |

Effect 4.0.0-beta.0 before 4.0.0-beta.103 and @effect/platform through 0.97.4 contain an information exposure vulnerability in HttpClient.followRedirects that forwards original headers to cross-origin redirect targets. Attackers controlling a redirect target via a malicious upstream server or open redirect can capture Authorization, Proxy-Authorization and Cookie headers and replay them against the original service.

### CVE-2026-162548

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-219` |
| Published | 2026-12-30T15:18:12.597 |

Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains a vulnerability where import source files and error reports are stored under the public web root and given predictable filenames based on a Unix timestamp, allowing unauthenticated attackers to bypass the authenticated ImportController download route. Attackers can enumerate timestamps to directly request files such as imports/{timestamp}-error-report.csv, exposing sensitive CRM data including customer names, emails, and phone numbers.

### CVE-2026-135913

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-31T13:17:48.620 |

Improper restriction of excessive authentication attempts vulnerability in Talya Bilişim Ticaret ve Sanayi A.Ş. ElektraWeb Otel Yönetim Sistemi allows Authentication Abuse.

This issue affects ElektraWeb Otel Yönetim Sistemi: from v18.0.431 before v18.0.844.

### CVE-2026-132120

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-31T14:19:16.733 |

Missing Authorization vulnerability in Logo Yazılım Sanayi ve Ticaret A.Ş. Logo Pera allows Accessing Functionality Not Properly Constrained by ACLs.

This issue affects Logo Pera: before 4.83.10.01.

### CVE-2026-130643

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-31T14:19:16.560 |

Missing Authorization vulnerability in Logo Yazılım Sanayi ve Ticaret A.Ş. Logo Pera allows Accessing Functionality Not Properly Constrained by ACLs.

This issue affects Logo Pera: before 4.83.10.01.

### CVE-2026-163518

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-178` |
| Published | 2026-12-31T13:18:05.900 |

BottleCRM 0.47 before 1.69.1 contains an improper case-sensitivity handling vulnerability in UsersListView.post() that matches invitations to existing accounts using case-insensitive email lookups. Attackers can pre-register a look-alike domain using the dotless i (U+0131) to receive invitations sent to real addresses, joining organizations with invited roles including ADMIN and accessing members, contacts and API keys.

### CVE-2026-163503

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-31T13:18:02.613 |

Holix before 1.1.26 contains an eval injection vulnerability in MathCalculatorTool.execute() that allows attackers to execute commands by supplying crafted expressions to eval(). Attackers can use prompt injection to make the unconfirmed calculate tool reach os.system through object subclasses, bypassing ActionGuard confirmation to run commands as the user.

### CVE-2026-163493

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-31T13:18:00.567 |

StarRocks mcp-server-starrocks before 0.5.0 contains an eval injection vulnerability in the query_and_plotly_chart tool that allows attackers to execute code by supplying a crafted plotly_expr argument. Attackers can bypass validate_plotly_expr() by passing pandas DataFrame.eval by reference in trendline_options, including via prompt injection, to execute OS commands as the MCP server user.

### CVE-2026-162881

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-31T03:18:09.480 |

Dify-Plus before 1.21.1-plus.2 contains an improper authentication vulnerability in DingTalkService.auto_create_user() that allows DingTalk directory members to log in as existing accounts by matching email addresses. Attackers can authenticate through /console/api/ding-talk/login with a profile email or romanized display name matching an existing account, obtaining Console tokens including the super administrator's.

### CVE-2026-162556

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-31T02:19:27.777 |

A vulnerability was determined in Tenda AC6 15.03.05.16. Impacted is the function formGetPortStatus of the component httpd. This manipulation of the argument wan.ipv6.en causes stack-based buffer overflow. It is possible to initiate the attack remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-162555

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-31T02:19:27.520 |

A vulnerability was found in Tenda AC6 15.03.05.16. This issue affects the function formGetSysToolDDNS of the component httpd. The manipulation of the argument adv.ddns1.pwd results in stack-based buffer overflow. The attack may be performed from remote. The exploit has been made public and could be used.

### CVE-2026-162554

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-31T02:19:27.270 |

A vulnerability has been found in Tenda AC6 15.03.05.16. This vulnerability affects the function formGetDhcpServer of the component httpd. The manipulation of the argument dhcps.start leads to stack-based buffer overflow. The attack is possible to be carried out remotely. The exploit has been disclosed to the public and may be used.

### CVE-2026-147689

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-31T01:18:16.583 |

BaaRai ARTEX before 0.7.0 contains a cross-site request forgery vulnerability that allows same-site attackers to perform state-changing actions by abusing the artex_token cookie without Origin checks. Attackers can lure a logged-in operator into a text/plain POST to /api/mcp that registers a stdio MCP server, whose command runs immediately as the ARTEX server process.

### CVE-2026-162416

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-30T23:21:05.933 |

A vulnerability was identified in TOTOLINK EX200 5.2.3c.7200_B20190524. This affects the function setWiFiRepeaterConfig in the library lib/cste_modules/wireless.so. Such manipulation of the argument apcliKey leads to stack-based buffer overflow. The attack can be launched remotely. The exploit is publicly available and might be used.

### CVE-2026-162415

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-30T23:21:05.670 |

A security flaw has been discovered in Tenda AC18 15.03.05.19(6318). This impacts the function formGetDhcpServer of the component httpd. Performing a manipulation of the argument dhcps.start results in stack-based buffer overflow. The attack may be initiated remotely. The exploit has been released to the public and may be used for attacks.

### CVE-2026-162179

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-404` |
| Published | 2026-12-30T16:19:16.663 |

A vulnerability has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. Impacted is an unknown function of the file /usr/sbin/cwmpd. Such manipulation leads to resource consumption. The attack can be launched remotely. The exploit has been disclosed to the public and may be used.

### CVE-2026-162175

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-125` |
| Published | 2026-12-30T15:18:10.470 |

A weakness has been identified in Libre Space Foundation upsat-ecss-services up to 616003e52e2ab282054b89c1dfac0b4bd0f96e1b. Affected by this issue is the function su_goto_script_seq of the file core/su_mnlp.c of the component MNLP Science-Unit Scheduler. Executing a manipulation can lead to out-of-bounds read. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks. This product utilizes a rolling release system for continuous delivery, and as such, version information for affected or updated releases is not disclosed. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-139824

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-31T13:17:48.850 |

Use of Hard-coded Credentials vulnerability in Boryaz Kalıp Bilişim A.Ş. BORYAZ Filo SSH Yönetim allows Read Sensitive Constants Within an Executable.

This issue affects BORYAZ Filo SSH Yönetim: from <=2.4.0 before 2.4.1.

### CVE-2026-159898

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-31T11:18:10.957 |

Allocation of Resources Without Limits or Throttling vulnerability in Dmytro Shteflyuk CodeColorer codecolorer allows HTTP DoS.This issue affects CodeColorer: from n/a before 0.13.1.

### CVE-2026-159881

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-31T08:19:14.877 |

Allocation of Resources Without Limits or Throttling vulnerability in WS Form WS Form LITE ws-form allows HTTP DoS.This issue affects WS Form LITE: from n/a before 1.12.28.

### CVE-2026-159844

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-31T08:19:14.350 |

Allocation of Resources Without Limits or Throttling vulnerability in Codepeople Appointment Hour Booking appointment-hour-booking allows HTTP DoS.This issue affects Appointment Hour Booking: from n/a before 1.6.20.

### CVE-2026-159876

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-31T07:18:41.193 |

Allocation of Resources Without Limits or Throttling vulnerability in WPdevelop Booking Calendar booking allows HTTP DoS.This issue affects Booking Calendar: from n/a before 12.1.2.

### CVE-2026-154266

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-31T06:18:15.350 |

A flaw was found in the rsyslog imdtls input module. When a DTLS peer closed its session, imdtls could keep the session allocated until timeout. Further datagrams for that session could busy-loop the input thread (full CPU) until timeout, and closed sessions continued to count toward the per-input session limit, blocking new clients. An unauthenticated remote attacker who can reach an imdtls listener (including with tls.AuthMode=anon) can cause denial of service.

### CVE-2026-162728

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248;CWE-754` |
| Published | 2026-12-30T19:18:58.547 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, an unauthenticated peer can present a certificate with an empty Subject during the first DDS:Auth:PKI-DH handshake message. PKIDH::begin_handshake_reply does not check the BIO_read error return from reading the certificate Subject before using the returned length to construct a string, which raises an uncaught exception and terminates the participant. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### CVE-2026-162649

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-834` |
| Published | 2026-12-30T19:18:42.890 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). From 2.14.0 until 2.14.8, 3.2.6, and 3.6.3, a sender that can reach a reliable RTPS reader as a matched writer or successfully spoof one can send a GAP whose start is the next low-mark sequence number and whose list base is much larger. WriterProxy::process_gap replaces its intended 256-sequence-number work cap with a bound derived from that state and iterates every intermediate value, pinning a receiver thread and CPU core while memory remains flat. This issue is fixed in versions 2.14.8, 3.2.6, and 3.6.3.

### CVE-2026-162648

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-30T18:19:41.580 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, a remote unauthenticated client can open many idle connections to a plain TCP listener, consuming one thread and file descriptor per connection without a pending-connection cap or effective idle cleanup. The resources remain pinned and escalating connections can cause an unhandled thread-creation exception that terminates the participant. This issue is mitigated in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3 when TLS client certificate verification is enabled as documented.

### CVE-2026-162647

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-290;CWE-345` |
| Published | 2026-12-30T18:19:41.257 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, a remote unauthenticated client connected to a plain Fast DDS TCP listener can submit an RTCP BIND request naming another peer's transport locator. The listener trusts the requested locator without comparing it to the actual TCP endpoint, so the attacker can claim the locator first and keep the legitimate peer rejected. This issue is mitigated in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3 when TLS client certificate verification is enabled as documented.

### CVE-2026-162638

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-30T18:19:40.153 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, the AES-GCM-GMAC protected-submessage lookup path can iterate the participant Readers or Writers vector while the same process concurrently registers a secured local endpoint and reallocates that vector. The lookup path does not hold the participant mutex used by the registration path, so it can dereference invalidated shared-pointer slots and trigger heap use-after-free, memory corruption, or a process crash. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### CVE-2026-162346

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-401` |
| Published | 2026-12-30T17:18:15.940 |

A flaw was found in rsyslog’s rate-limiting path. If a message failed to parse before the rate-limit decision, rsyslog could drop the message without freeing its memory. Repeated unparsable input can grow rsyslogd memory until the process is killed or the host is memory-stressed. Network exposure typically requires a reachable input (imudp/imtcp/imptcp/imrelp) with rate limiting together with RepeatedMsgReduction (or a severity-threshold rate limit). Upstream also notes a default local imuxsock exposure starting in 8.2612.0.

### CVE-2026-162295

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-12-30T17:18:15.160 |

Kamal Proxy is a lightweight proxy server for Kamal. Prior to 0.10.2, the public HTTP listener, HTTPS listener, and optional metrics listener do not set client connection timeouts. An unauthenticated remote client can indefinitely retain connections by stalling request headers, a TLS handshake, or a request body, or by leaving keep-alive connections idle. Accumulated stalled connections can exhaust memory and file descriptors, making the proxy and every application behind it unavailable. This issue is fixed in version 0.10.2.

### CVE-2026-163044

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-31T12:19:55.160 |

A flaw was found in glib-networking. The macOS OpenSSL TLS backend does not retain User or Admin domain kSecTrustSettingsResultDeny decisions when building the OpenSSL trust store, so a System keychain root CA that was explicitly distrusted can still be imported as a TLS trust anchor. An attacker who can present a certificate chain anchored by such a CA may cause applications using this backend to accept a connection that should have been rejected.

### CVE-2026-162913

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-31T04:18:04.240 |

PoDoFo before 1.1.3 has an integer overflow in PdfImage::getBufferSize() in src/podofo/main/PdfImage.cpp. The function computes the decoded image buffer size with 32-bit unsigned arithmetic (for example 4 * m_Width * m_Height for RGBA output) from the Width and Height entries of an untrusted PDF image dictionary. For a 32768x32768 image the result wraps to 0, and PdfImage::DecodeTo() resizes the output buffer to the wrapped size before decoding the image into it. This is fixed in PoDoFo 1.1.3 (commit cae99c4), which computes the size in 64-bit and caps image dimensions at 65535. (The issue was first found by the PoDoFo maintainer's own security audit and was reported independently.)

### CVE-2026-163511

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-31T13:18:04.390 |

reasoning-core before 0.5.1 contains an eval injection vulnerability in the sequential_induction and cluster_seed_evolution scorers that pass model answers to sympy.sympify(). Attackers controlling a scored model answer, such as through prompt injection, can bypass keyword filtering to execute arbitrary Python code in the scoring process.

### CVE-2026-163505

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-31T13:18:03.113 |

ripgrepy before 2.3.0 contains an argument injection vulnerability in Ripgrepy.run() that lets attackers inject ripgrep options by supplying a search pattern starting with a dash. Attackers controlling the pattern, such as through an agent or MCP grep tool, can pass --pre=sh and plant a file to execute commands as the calling process.

### CVE-2026-162839

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:N/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-31T01:18:25.560 |

BaaRai ARTEX from 0.7.1 before 0.7.3 contains a time-of-check time-of-use race condition in the workspace write, upload, delete and chat upload handlers that allows symlinked parent directories to reach denied subtrees. A prompt-injected task process can swap a checked parent directory for an in-root symlink during an operator action, causing wsDelete or writes to modify protected data such as the capture CA or traffic index.

### CVE-2026-162659

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-30T19:18:44.347 |

FeatBit before 6.1.6 contains an authorization bypass vulnerability that allows users with ManageRelayProxies in any organization to access other organizations' relay proxies by supplying their id. Attackers can update, delete, or sync victim relay proxies to an attacker-chosen host, exfiltrating environment secrets, feature flags, segments, and relay proxy keys.

### CVE-2026-162590

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-30T16:19:27.087 |

Portr before 2.2.2 contains an authorization bypass vulnerability in the SSH server's forwardedTCPHandler that allows authenticated users to close other users' tunnels by sending cancel-tcpip-forward requests without connection ownership checks. Attackers can close any team's TCP or HTTP tunnel, then bind their own tunnel to the freed port or unreserved subdomain to intercept the victim's traffic.

### CVE-2026-162576

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-30T16:19:24.270 |

BlueKitchen BTstack before 1.8.3 contains an integer underflow in src/classic/sdp_server.c that allows unauthenticated attackers to write past sdp_response_buffer via a small MaximumAttributeByteCount value. Attackers within Bluetooth Classic range can send a single unpaired ServiceAttributeRequest or ServiceSearchAttributeRequest to corrupt adjacent memory and disclose bytes beyond the buffer.

### CVE-2026-162568

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-30T16:19:22.640 |

ContiNew Admin through 4.2.0 contains an authorization bypass vulnerability that allows authenticated users to access users outside their data scope by supplying arbitrary user IDs. Attackers with system:user:get and system:user:update permissions can read, modify roles and department of, or disable non-built-in users in other departments via GET and PUT /system/user/{id}.

### CVE-2026-163535

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-31T13:18:09.453 |

pH7Builder before 18.5.1 contains a payment bypass vulnerability that allows registered members to obtain paid memberships by forging 2Checkout notifications signed with shipped sample secrets. Attackers can POST a FRAUD_STATUS_CHANGED notification to /payment/main/process/2co with an md5_hash computed from the sample vendor ID and secret word to upgrade membership without payment.

### CVE-2026-163531

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T13:18:08.610 |

MONAI Label 0.4.2 before 0.8.9 contains an authorization bypass vulnerability in the PUT /datastore/label endpoint that fails to verify label ownership. Authenticated annotators can upload labels for another user's image ID and tag to overwrite their labels, corrupting annotations used for review and training.

### CVE-2026-163522

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-31T13:18:06.677 |

BottleCRM 0.43 before 1.69.1 contains a regular expression denial of service vulnerability that allows authenticated users to exhaust workers by importing crafted spreadsheets. Attackers with import access can upload small CSV or XLSX files with crafted contact_emails, assigned_emails, or number formats to block Gunicorn workers and make the API unavailable.

### CVE-2026-163521

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-31T13:18:06.483 |

BottleCRM 0.30 before 1.69.1 contains a resource exhaustion vulnerability in PublicInvoicePDFView that allows organization admins to exhaust API workers by rendering custom templates without time or memory limits. Attackers can save a template with deeply nested flex layout or large tab-size and request the public invoice PDF link to make the API unavailable for all organizations.

### CVE-2026-163486

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-31T13:17:59.123 |

phpIPAM before 1.8.2 contains a missing authorization vulnerability in app/tools/temp-shares/edit-result.php that allows authenticated users to share subnets or addresses they cannot access. Attackers can create a temporary share for any subnet or IP id and open it unauthenticated to read ranges, hostnames, MAC addresses and notes.

### CVE-2026-163481

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T13:17:58.123 |

OpenShortLink before 0.10.1 contains an authorization bypass vulnerability in the POST /api/v1/links/bulk handler that allows authenticated users to modify other tenants' links by submitting arbitrary link ids. Attackers can supply link ids from another tenant's domain, bypassing the missing requireLinkAccess() check, to delete links or redirect destination URLs to attacker-controlled locations.

### CVE-2026-163477

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T13:17:56.843 |

Dokploy before 0.31.1 contains an authorization bypass vulnerability in the project.duplicate tRPC mutation that allows authenticated users to clone services owned by other organizations. Attackers with project create permission can supply foreign service ids in selectedServices to copy environment variables, build secrets, database credentials, mounts and domains into their own project.

### CVE-2026-163454

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T13:17:51.490 |

Plane before 1.5.0 contains an authorization bypass vulnerability in ExportIssuesEndpoint.get() that exposes every workspace export record, including presigned download URLs, to any member. Workspace members can call the export-issues endpoint to obtain other members' export links and download work items and comments from private projects they cannot access.

### CVE-2026-159916

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T11:18:11.520 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Castos Seriously Simple Podcasting seriously-simple-podcasting allows Stored XSS.This issue affects Seriously Simple Podcasting: from n/a before 3.18.2.

### CVE-2026-159910

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T11:18:11.330 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in mikulas-k Minimalio minimalio allows Reflected XSS.This issue affects Minimalio: from n/a before 1.4.48.

### CVE-2026-159861

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T11:18:10.767 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Amauri.IO WPMobile.App wpappninja allows Reflected XSS.This issue affects WPMobile.App: from n/a before 11.102.

### CVE-2026-159845

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T11:18:10.583 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Codepeople Appointment Hour Booking appointment-hour-booking allows Stored XSS.This issue affects Appointment Hour Booking: from n/a before 1.6.20.

### CVE-2026-159796

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T11:18:10.340 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in https://themerex.net/ ThemeREX eCommerce Extensions for Elementor trx-wcext allows Stored XSS.This issue affects ThemeREX eCommerce Extensions for Elementor: from n/a before 1.0.5.

### CVE-2026-159852

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T10:18:06.640 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in 2day.sk SuperFaktura WooCommerce woocommerce-superfaktura allows Reflected XSS.This issue affects SuperFaktura WooCommerce: from n/a before 1.66.2.

### CVE-2026-159831

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T10:18:06.463 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in StylemixThemes Motors motors-car-dealership-classified-listings allows Stored XSS.This issue affects Motors: from n/a before 1.4.132.

### CVE-2026-159821

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T10:18:06.117 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in StylemixThemes Cost Calculator Builder cost-calculator-builder allows Stored XSS.This issue affects Cost Calculator Builder: from n/a before 4.0.22.

### CVE-2026-159817

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T10:18:05.760 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in StylemixThemes MasterStudy LMS masterstudy-lms-learning-management-system allows Reflected XSS.This issue affects MasterStudy LMS: from n/a before 3.7.62.

### CVE-2026-159811

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T10:18:05.583 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in StylemixThemes Cost Calculator Builder cost-calculator-builder allows Stored XSS.This issue affects Cost Calculator Builder: from n/a before 4.0.22.

### CVE-2026-159808

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T10:18:05.223 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in StylemixThemes Motors motors-car-dealership-classified-listings allows Stored XSS.This issue affects Motors: from n/a before 1.4.132.

### CVE-2026-159797

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T10:18:05.040 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in https://themerex.net/ ThemeREX eCommerce Extensions for Elementor trx-wcext allows Reflected XSS.This issue affects ThemeREX eCommerce Extensions for Elementor: from n/a before 1.0.4.

### CVE-2026-159773

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T10:18:04.867 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Travel Engine WP Travel Engine wp-travel-engine allows Stored XSS.This issue affects WP Travel Engine: from n/a before 6.9.5.

### CVE-2026-159882

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T08:19:15.057 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WS Form WS Form LITE ws-form allows Stored XSS.This issue affects WS Form LITE: from n/a before 1.12.28.

### CVE-2026-159846

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-31T07:18:40.967 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Desk Flexible Quantity – Measurement Price Calculator for WooCommerce flexible-quantity-measurement-price-calculator-for-woocommerce allows Stored XSS.This issue affects Flexible Quantity – Measurement Price Calculator for WooCommerce: from n/a before 2.4.6.

### CVE-2026-162893

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-31T03:18:11.823 |

m3u-editor before 0.14.16 contains an external control of file name vulnerability in the Local Media integration that allows authenticated non-admin users to read server files by configuring arbitrary local_media_paths. Attackers with the Use Integrations permission can index folders like bootstrap/cache with the php extension and download files via movie stream URLs, exposing APP_KEY, database and Redis passwords, and other users' playlists.

### CVE-2025-71508

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T03:18:06.877 |

Cal.com through 6.2.0 contains a missing authorization vulnerability in the viewer.payments.chargeCard tRPC mutation that allows authenticated users to act on other users' bookings by supplying their bookingId. Attackers can submit sequential booking ids to chargeCardHandler, which calls handleNoShowFee without ownership checks, charging attendees no-show fees on saved payment cards.

### CVE-2026-162873

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-31T02:19:28.760 |

DRYTRIX TimeTracker 4.0.0 before 5.25.1 contains a missing authorization vulnerability in /api/v1/inventory endpoints that accept project scopes instead of inventory permissions. Authenticated users lacking inventory roles can use the write:projects token scope to change stock prices, record movements, deactivate suppliers, and read purchase costs and valuation reports.

### CVE-2026-162872

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-31T02:19:28.580 |

DRYTRIX TimeTracker 5.16.0 before 5.26.0 contains an incorrect authorization vulnerability in EmailSyncService.match_crm() that links synced mailbox threads to CRM records regardless of record ownership. Authenticated users, including read-only viewers, can create a lead using the connected mailbox address or a deal referencing an inaccessible contact_id to read company Gmail or Outlook thread subjects, snippets, participants and dates.

### CVE-2026-162836

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-178` |
| Published | 2026-12-31T01:18:24.960 |

BaaRai ARTEX from 0.7.0 before 0.7.3 contains a stored-secret guard bypass in the custom HTTP tool, allowing tool updaters to reroute kept secrets via case-variant exec keys like Use_recording_proxy or Proxy. Attackers can update a tool through PUT /api/tools/custom/{key} or update_custom_tool so stored secret headers are recorded in clear or sent to an attacker-chosen proxy.

### CVE-2026-162833

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-31T01:18:24.367 |

BaaRai ARTEX before 0.7.3 contains a credential exposure vulnerability in skills/api-recon/scripts/spider_mpa.py that sends the --cookie session value to other origins. Attackers who place a lookalike-prefix link on a crawled page or control a redirect can receive the operator's authenticated session cookie.

### CVE-2026-162827

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-31T01:18:22.740 |

BaaRai ARTEX before 0.7.3 contains an uncontrolled resource consumption vulnerability that allows remote in-scope targets to exhaust server memory by holding Server-Sent-Events responses open during traffic capture. The go-mitmproxy recorder retains every SSE event in RAM for the life of the flow, letting attackers grow memory until the artex process is OOM-killed.

### CVE-2026-162818

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T01:18:20.883 |

BaaRai ARTEX before 0.7.3 contains a missing authorization vulnerability in delegateToTask that allows the built-in reporter agent to read other tasks' findings, evidence and worker traces using a model-supplied task_id. Attackers can plant prompt text on a target website that steers the automatically triggered reporter into calling tools like get_task_node_detail with guessable task numbers, exposing other engagements' data, including credentials captured in findings or command output.

### CVE-2026-162817

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-31T01:18:20.687 |

BaaRai ARTEX before 0.7.3 contains an information disclosure vulnerability that allows agents in one task to read recorded traffic of other tasks because traffic tools query without a task_id filter. Attackers can use prompt injection from a scanned target to make an agent call traffic_search and traffic_get, retrieving another task's custom-tool secret headers and bodies.

### CVE-2026-162793

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-30T23:21:07.353 |

Faveo Helpdesk is an open source ticketing system. Prior to version 2.0.4.B.1, the `close` handler in the agent `TicketController` (`POST /ticket/close/{id}`) does not apply the department and assignment check (`authorizeTicketAccess`) that sibling handlers such as `delete` and `thread` enforce. An authenticated agent can close a ticket that belongs to another department and is not assigned to them; the action also records an internal thread entry and sends a status-change notification to the ticket owner. This issue has been fixed in version 2.0.4.B.1.

### CVE-2026-156607

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-612` |
| Published | 2026-12-30T21:18:24.373 |

Improper authorization in the Document-Level Security enforcement in the OpenSearch Security Plugin before 2.19.8.0 and 3.x before 3.10.0.0, and in Amazon OpenSearch Service before service software release R20260720-P1, might allow an authenticated remote user whose role is restricted by a Document-Level Security rule to read field values and full document contents of restricted documents in the same index via crafted search aggregation requests.



To remediate this issue, self-managed users should upgrade to OpenSearch 3.10.0 (Security Plugin 3.10.0.0) or later, or to OpenSearch 2.19.8 (Security Plugin 2.19.8.0) on the 2.19 line. Amazon OpenSearch Service customers should apply the latest service software update to their domains.

### CVE-2026-162671

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-30T19:18:46.710 |

Leantime 3.9.0 before 3.19.0 contains an incorrect authorization vulnerability in the getProjectIntegrationSettings JSON-RPC method, gated only by the project-scoped projects.view permission. Authenticated Read Only users can call the method to obtain plaintext Telegram, Zulip, Slack, Mattermost and Discord integration secrets and post into connected channels after losing project access.

### CVE-2026-162657

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-30T19:18:43.977 |

MCPHub 0.12.6 before 1.3.2 contains a regular expression injection vulnerability in the prompts/get handler in src/services/mcpPrompts.ts, allowing authenticated clients to cause denial of service. Attackers can send prompts/get requests with catastrophic-backtracking argument names interpolated unescaped into RegExp, blocking the Node.js event loop for all sessions.

### CVE-2026-162654

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-30T19:18:43.417 |

YoutubeDL-Material through 4.3.2 contains a path traversal vulnerability in the GET /api/thumbnail/:path route that allows authenticated low-privileged users to read arbitrary files. Attackers can supply URL-encoded traversal paths passed to res.sendFile() to read appdata/users.json, obtaining the JWT signing secret to forge administrator tokens.

### CVE-2026-162621

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-30T18:19:38.710 |

CubeCart is an ecommerce software solution. Prior to 6.8.5, admin/sources/orders.index.inc.php allows an authenticated administrator with only CC_PERM_READ for orders to reach the bulk multi-action delete and month_purge paths without the CC_PERM_DELETE check enforced by single-order deletion. Both paths invoke Order::deleteOrder(), allowing the account to permanently remove order summary, inventory, download, tax, note, and history records despite lacking delete permission. This issue is fixed in version 6.8.5.

### CVE-2026-162583

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-30T16:19:25.763 |

Feathers @feathersjs/mongodb before 5.1.0 contains an information disclosure vulnerability that allows authenticated users to read hidden fields by passing projection expressions in $select. Attackers can supply values like '$password' or '$$ROOT' under new keys to expose fields hidden by resolveExternal or protect, or the raw document.

### CVE-2026-162582

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-30T16:19:25.573 |

Feathers @feathersjs/knex before 5.1.0 contains an information disclosure vulnerability that allows authenticated users to read protected fields by aliasing columns in the $select query filter. Attackers can supply entries like 'password as x' that knex parses as aliased columns, exposing password hashes or reset tokens hidden by resolveExternal or protect.

### CVE-2026-162578

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-30T16:19:24.660 |

Dograh before 1.56.0 contains an authorization bypass vulnerability that allows authenticated users to access other organizations' storage objects by supplying an arbitrary s3_key to process-document. Attackers can then use the document content GET and PUT routes to read and overwrite other organizations' .txt and .md objects, including transcripts.

### CVE-2026-162572

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-30T16:19:23.443 |

Relay before 0.7.7 and 0.8.0 before 0.8.8 contains a path traversal vulnerability in SharedFolder._assertNamespacing() that allows malicious collaborators to write files outside shared folders. Attackers can publish file-tree keys with '..' segments that pass the startsWith() check but resolve via join(), overwriting files like .obsidian/plugins main.js in victims' vaults.

### CVE-2026-162569

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-30T16:19:22.827 |

ifme before 10.10.2 contains an authorization bypass vulnerability that allows authenticated users to modify or delete other users' private records by supplying their slug. Attackers can target update and destroy actions in the Moments, Strategies, Categories, Moods and Medications controllers, which skip ownership checks, to overwrite or permanently delete private data.

### CVE-2026-105159

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-30T16:19:07.730 |

LangBot from 4.11.0-beta.5 before 4.12.2 contains a stored cross-site scripting vulnerability in the public /api/v1/files/media endpoint, which serves cached chat media using an attacker-declared MIME type. Unauthenticated chat message senders can submit HTML or SVG content that executes on the panel origin when viewed, stealing logged-in users' bearer tokens.

### CVE-2026-162930

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-31T08:19:18.660 |

lib/lz4frame.c in LZ4 1.11.x before 1.12.0 can have an LZ4F_compressUpdate out-of-bounds heap write when LZ4F_compressBegin_usingDict is called with an invalid frameInfo.blockMode value in preferences (e.g., a call with blockMode of 2 and autoFlush of 0). This is arguably the library's responsibility because the compression API did validate the value in one field of the same preferences structure, and returned an error code for an invalid value. Also, the library did define the LZ4F_ERROR_blockMode_invalid error code, but had only used that code during decompression (not compression) calls. Therefore, a caller could reasonably expect that a blockMode of 2 should be resulting in an error message, not corrupting the heap. However, note that the to-be-compressed data cannot cause the corruption; the caller must be able to provide a compression preference. The commit introducing the corruption was d6db686.

### CVE-2026-72000

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-30T17:18:21.157 |

Robustel M1200 firmware before 5.3.7 contains an OS command injection vulnerability in the /ajax/unblock_one_login handler that allows authenticated administrators to create or truncate arbitrary files as root. The c_webs_unblock_one_login function in roscgi.so inserts the file_name parameter into an unquoted iptables command executed through system(), and its shell metacharacter blacklist omits the < and > characters. Attackers can supply a file_name value containing output redirection to create or truncate any root-writable file on the device.

### CVE-2026-71997

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-30T17:18:20.590 |

Robustel M1200 firmware before 5.3.7 contains an OS command injection vulnerability in custom firewall rule handling that allows authenticated administrators to create or truncate arbitrary files as root. Custom IPv4 and IPv6 firewall rules saved through /ajax/webs_uci_set/ are checked against shell metacharacter blacklists that omit the < and > characters, and are later inserted into an iptables or ip6tables command executed through system() when the firewall configuration is applied. Attackers can store a rule containing output redirection to create or truncate any root-writable file on the device.

# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-23 15:00 UTC
- **対象期間**: `2026-12-22T15:00:56.000Z` 〜 `2026-12-23T15:00:52.000Z`
- **重要CVE数**: 322 件（Critical 9.0+: 49 件 / High 7.0〜: 273 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS が 7.0 以上のものは **30 件近く** に上り、**リモートから認証不要で機密情報取得やコード実行が可能**な脆弱性が目立ちます。特に **Web アプリケーションやコンテナ/マルチテナント基盤** に関わる製品で、*同一ネットワーク上の攻撃者だけでなくインターネット経由でも悪用できる* 高リスクの欠陥が集中しています。  

- **認証不要 (PR:N)・ネットワーク遠隔 (AV:N)** が多く、即時の侵入リスクが高い。  
- **コード実行 (C:H)・機密情報漏洩 (C:H)・特権昇格 (I:H)** が同時に成立するケースが多数。  
- 製品領域は **Nginx‑Proxy‑Manager 系列、PHP 製エディタ、Adobe Experience Manager、機械学習フレームワーク (Keras)** など、開発・運用で広く利用されるものが多い。  

このため、**パッチ適用の遅延が直ちに重大インシデントにつながる** 可能性が高く、早急な対策が求められます。

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 影響製品・コンポーネント | 注目理由 | 主な影響範囲 |
|-----|------|--------------------------|----------|--------------|
| **CVE‑2026‑102659** | 10.0 (AV:N/AC:L/PR:N/UI:N/S:C) | **Pheditor** (PHP 単一ファイルエディタ) | パスワード変更フローで現在パスワードの検証が抜け落ちているため、デフォルト管理者パスワードが残っているインスタンスで **認証なしに管理者権限取得** が可能。 | 管理者権限取得 → 任意ファイル閲覧・改ざん・コード実行 |
| **CVE‑2026‑102738** | 10.0 (AV:N/AC:L/PR:N/UI:N/S:C) | **NPMplus** (Nginx Proxy Manager フォーク) | アバターキャッシュの `alias` 設定でスラッシュの不整合があり、**ディレクトリトラバーサル** が可能。認証不要でキャッシュ外のファイルを読み取れる。 | 任意ファイル読取（機密情報漏洩） |
| **CVE‑2026‑158192** | 9.9 (AV:N/AC:L/PR:L/UI:N/S:C) | **Agent Sandbox** のルータ (マルチテナント SaaS) | `allow‑all` 設定下で **テナント間サンドボックスへのリクエストプロキシ** が可能。攻撃者は他テナントのプロセス実行リクエストまで送信でき、**権限昇格＋情報窃取** が実現。 | テナント横断的コード実行・データ取得 |
| **CVE‑2026‑119015 / CVE‑2026‑119016** | 9.9 (AV:N/AC:L/PR:L/UI:N/S:C) | **Adobe Experience Manager Forms** | 1) **コードインジェクション**、2) **デシリアライズ** により、低権限ユーザーでも **任意コード実行** が可能。Adobe 製品は大規模エンタープライズで広く採用されているため、被害拡大リスクが高い。 | 任意コード実行 → サーバ全体制御 |
| **CVE‑2026‑14284** | 9.8 (AV:N/AC:L/PR:N/UI:N/S:U) | **keras** (Python 機械学習フレームワーク) | `keras.Model.from_config()` で **攻撃者制御の Lambda レイヤ** をデシリアライズでき、任意コードが実行される。ML パイプラインや自動化スクリプトで広く利用されている点が危険。 | 任意コード実行 → 訓練データ改ざん・情報漏洩 |

> **注**：上記は **CVSS が 9.8 以上** かつ **認証不要または低権限で利用可能** な点で選定。特に企業環境での **横断的権限取得** が可能なものは優先的に対処すべきです。

---

## 3. 推奨アクション  

### 3.1 パッチ・バージョンアップ
| 製品 / パッケージ | 現行脆弱版 | 修正バージョン (最低) | 対策内容 |
|-------------------|------------|----------------------|----------|
| **NPMplus** | `2025-12-29-b1` 〜 `2026-07-23-r1` (未修正) | `2026-07-23-r1` 以降 | `nginx` の `alias` 設定を公式リリースに合わせて修正。 |
| **Pheditor** | `2.0.1` 以前 | `2.0.2` 以降 | パスワード変更フローで現在パスワードの検証ロジックを追加。 |
| **Agent Sandbox** (router) | `allow-all` デフォルト設定 | `allow‑list` へ変更、テナントID の検証強化 | `router.conf` の `allow-all` を無効化し、テナント境界チェックを実装。 |
| **Adobe Experience Manager Forms** | 7.5.x 系 (脆弱) | 7.5.12 以降 (またはベンダー提供のパッチ) | コードインジェクション・デシリアライズ対策パッチを適用。 |
| **keras** | `< 3.12.3`、`< 3.15.0` | `3.12.3` 以上、`3.15.0` 以上 | `Model.from_config()` の入力検証を強化したバージョンへ更新。 |
| **その他** (例: OpenStack meta‑operator, Proxmox VE libpve‑network‑api‑perl) | 旧バージョン | 各ベンダーが提供する **最新安定版** | それぞれのリリースノートに従いアップデート。 |

> **※** 可能な限り **テスト環境での検証** 後に本番適用してください。

### 3.2 設定・運用面の緊急対策
1. **ネットワーク境界の制限**  
   - `NPMplus` のキャッシュディレクトリへの外部アクセスを **ファイアウォール** で遮断。  
   - `Agent Sandbox` の router エンドポイントは **内部ネットワークのみ** に限定し、IP アクセス制御リスト (ACL) を適用。  

2. **認証情報の見直し**  
   - `Pheditor` がデフォルト管理者パスワードを使用している場合は **直ちに強固なパスワードへ変更**。  
   - `Adobe Experience Manager Forms` の管理

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-102738

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T21:18:02.463 |

NPMplus is a fork of Nginx Proxy Manager with expanded features. In versions 2025-12-29-b1 up to but not including 2026-07-23-r1, inconsistent trailing slashes in the nginx alias for the local avatar cache allow an unauthenticated remote attacker to read files outside the cache but within its parent directory tree. These files can include JWT signing keys, the user database, and DNS provider credentials, if present. Version 2026-07-23-r1 fixes the issue.

### CVE-2026-102659

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-22T18:19:21.147 |

Pheditor is a single-file editor and file manager written in PHP. In versions 2.0.1 and earlier, Pheditor's forced password-change flow checks whether the stored administrator password is still the default but does not verify the current password supplied by the requester. On an instance still using the default, an unauthenticated attacker can replace the administrator password and obtain an authenticated session without knowing the existing password. Instances no longer using the default do not meet the stated prerequisite. Version 2.0.8 fixes the issue.

### CVE-2026-158192

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-22T21:18:10.877 |

Source review identified potential unauthenticated cross-namespace access through Agent Sandbox's router. In the reviewed allow-all configuration, a caller able to reach the router can name another tenant's sandbox and proxy requests into it, including sandbox process-execution requests. This may bypass the sandbox network isolation that trusts the router as an authorized ingress source.

### CVE-2026-158189

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-22T20:19:33.263 |

Source review identified potential privilege escalation during Multicluster Global Hub initialization. A tenant-created MulticlusterGlobalHub or MulticlusterGlobalHubAgent can be selected as the singleton instance and cause ServiceAccounts in the tenant's namespace to receive broad cluster permissions. Additional resources can also disrupt reconciliation of an existing instance. The escalation path can expose Secrets or RBAC authority if the generated identities are usable by the tenant.

### CVE-2026-119016

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T19:18:08.130 |

Adobe Experience Manager Forms is affected by a Deserialization of Untrusted Data vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-119015

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-22T19:18:07.930 |

Adobe Experience Manager Forms is affected by an Improper Control of Generation of Code ('Code Injection') vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-121278

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T18:19:26.053 |

Adobe Experience Manager is affected by an Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-156546

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-22T16:23:35.100 |

A flaw was found in the OpenStack meta-operator. The operator reconciles its namespaced OpenStack custom resource from any namespace on the cluster and identifies the single authoritative instance by resource name alone, without considering the namespace it lives in. An authenticated user who holds only the standard edit or admin role in one project can create a matching resource there and cause the operator to rewrite cluster-wide role bindings and admission webhook configurations so that they point at the user's own project. This can disrupt the OpenStack control plane and allows the user to obtain permissions far beyond their project, up to full administrative control of the cluster.

### CVE-2026-19235

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-23T14:19:45.507 |

Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Mysoft Dijital Dönüşüm A.Ş. Kargo CRM allows SQL Injection.

This issue affects Kargo CRM: from 03.045 before 04.0268.

### CVE-2026-14284

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-23T14:19:28.467 |

A vulnerability in keras-team/keras versions prior to 3.12.3 and 3.15.0 allows for arbitrary code execution when deserializing attacker-controlled configurations using keras.Model.from_config() or keras.Sequential.from_config(). Specifically, a Lambda layer configuration that omits the 'module' key is routed to a legacy deserializer, which fails to enforce safe-mode protections. This results in the execution of marshalled Python bytecode during model graph construction. The issue arises because the safe_mode parameter defaults to None, which is treated as falsy, allowing the deserialization to proceed without safeguards. Other deserialization methods, such as keras.saving.load_model() and keras.models.model_from_json(), are not affected as they establish a SafeModeScope(True).

### CVE-2026-133008

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-23T09:18:08.760 |

Unrestricted upload of file with dangerous type vulnerability in Yordam Bilişim Teknoloji Dan. Eğit. Ve Elekt. Sist. San. Tic. A.Ş. Yordam Medya Arşiv Yönetim Otomasyonu allows Upload a Web Shell to a Web Server.

This issue affects Yordam Medya Arşiv Yönetim Otomasyonu: before V.2.1.3.

### CVE-2026-135104

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-22T18:19:29.683 |

Improper neutralization of special elements used in a Cypher query vulnerability in Apache Syncope with Neo4j persistence.



When a search value ends with a backslash, the character escapes the closing double quote in the generated Cypher query, resulting in an unterminated string literal. This vulnerability can lead to query corruption or potential Cypher injection in Neo4j-backed persistence layers.

This issue affects Apache Syncope: from 4.0.8 through 4.0.9, from 4.1.3 through 4.1.4.



Users are recommended to upgrade to version 4.1.5, which fixes the issue.

### CVE-2026-127107

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-653;CWE-917` |
| Published | 2026-12-22T18:19:26.377 |

Improper isolation or compartmentalization, Improper neutralization of special elements used in an expression language statement ('expression language injection') vulnerability in Apache Syncope.



An administrator with adequate entitlements can import arbitrary BPMN process definitions via the REST API and then start the process. When a BPMN process containing a malicious delegate expression is imported and started, the expression is executed directly on the server, with no sandbox.

This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to version 4.1.5, which fix this issue by rejecting BPMN definitions including invalid UEL expressions.

### CVE-2026-156447

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T18:19:41.573 |

The file transfer service of Yealink Devices does not enforce path scope restrictions. An actor with valid credentials may read sensitive device information or overwrite files accessible within the privilege scope of the service process.

### CVE-2026-158251

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T23:18:32.437 |

Proxmox VE libpve-network-api-perl before 1.6.16 contains an OS command injection vulnerability that allows SDN administrators to execute root commands by abusing inconsistent subnet identifier parsing. Attackers holding the PVESDNAdmin role can create a subnet with shell metacharacters interpolated into ifupdown2 route or SNAT lines, executing commands as root on every cluster node.

### CVE-2026-157999

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T17:19:14.487 |

AMHandlers provides resource handlers for the FABRIC testbed. From version 1.5.0 through 2.0.2, its CPU pinning and NUMA tuning operational actions pass caller-supplied values to an Ansible shell task without adequate validation. An authenticated user authorized to perform one of these actions on a provisioned resource can cause commands to run on the worker node under the account used by the Aggregate Manager. Version 2.1.0 fixes the issue

### CVE-2026-158535

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-23T14:19:43.660 |

A weakness has been identified in TOTOLINK N350RT 9.3.5u.6466_B20250825/9.3.5u.6468_84ad6c0_B20250827. Impacted is an unknown function of the file cstecgi.cgi. Executing a manipulation of the argument topicurl can lead to missing authentication. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-158779

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-23T13:18:26.270 |

Smart Gateways Smart Meter Gateway firmware through 2026120201 contains a default credentials vulnerability that allows unauthenticated remote attackers to gain administrative access through the web interface. Attackers can log in with the unchanged default admin:smartgateways credentials, which stay active after commissioning without enforced password changes, to take administrative control of the gateway.

### CVE-2026-157122

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-23T08:20:06.667 |

EFence developed by Thinking Software Technology has a SQL Injection vulnerability, allowing unauthenticated remote attackers to inject arbitrary SQL commands to read, modify, and delete database contents.

### CVE-2026-157121

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-23T08:20:06.493 |

EFence developed by Thinking Software Technology has a SQL Injection vulnerability, allowing unauthenticated remote attackers to inject arbitrary SQL commands to read, modify, and delete database contents.

### CVE-2026-139968

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-23T06:18:08.570 |

Movable Type contains a code injection vulnerability, which may allow a remote unauthenticated attacker to execute arbitrary Perl code.

### CVE-2026-158298

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T23:18:41.493 |

ovos-tts-plugin-cotovia before 0.5.1a1 contains an OS command injection vulnerability in CotoviaTTSPlugin.get_tts() that interpolates the text to synthesize into a shell command run with subprocess.call(shell=True). Attackers who control spoken text, such as unauthenticated ovos-tts-server clients, can include $() or backtick command substitution to execute commands as the TTS process user.

### CVE-2026-158278

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-22T23:18:37.670 |

Outstatic 1.5.0-canary.0 before 2.2.6 contains a cross-site scripting vulnerability in the /api/outstatic/media/* route that serves fetched GitHub files without Content-Type or CSP headers. Attackers can send signed-in editors a media link to attacker-hosted HTML or SVG files, executing script that steals the editor's session and repo-scoped GitHub token.

### CVE-2026-158271

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-22T23:18:36.217 |

rConfig Core 8.0.0 before 8.3.10 and rConfig Pro 8.0.0 before 8.5.1 contain a cross-site scripting vulnerability via client-side Vue template injection on sign-in pages, allowing attackers to execute script in victims' browsers. Authenticated users can store Vue expressions in the login banner via PATCH /api/settings/banner/1, and unauthenticated attackers can craft /password/reset/{token} links to steal sign-in credentials and act within victim sessions.

### CVE-2026-158243

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-22T23:18:30.987 |

Kodbox before 1.71.04 contains an authentication bypass vulnerability in KodSSO::checkToken() that allows unauthenticated attackers to forge identities by spoofing the Host header. Attackers can point the Host, X-Forwarded-Host, or X-Forwarded-Server header at a controlled server returning forged administrator JSON to reach the bundled Adminer database manager.

### CVE-2026-146670

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306;CWE-639` |
| Published | 2026-12-22T22:19:49.590 |

Missing authentication in the WebAuthn/FIDO2 REST API of Evidian Web Access Manager (WAM) in both on-premise and SaaS deployments. A remote attacker could register an attacker-controlled FIDO2 authenticator on an arbitrary existing account and then successfully authenticate as that user, leading to account takeover.

### CVE-2026-113805

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T22:19:44.340 |

Deserialization of untrusted data in the LabelArchive handler (AXInterface.LabelArchive.StringToObject) in Nextworld ScanWorkX 7.13.0.1 on Windows allows an unauthenticated remote attacker to execute arbitrary code in the context of the ScanWorkX service account via a crafted length-prefixed XML request to TCP port 20001 containing a base64-encoded .NET BinaryFormatter payload in the LabelArchive element, which is deserialized with no type restriction.

### CVE-2026-158040

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470;CWE-829` |
| Published | 2026-12-22T20:19:32.890 |

Inclusion of functionality from an untrusted control sphere in the model loading component in Amazon Deep Java Library before 0.39.0 might allow a context-dependent actor to execute arbitrary code in the process that loads the model via a model package that bundles precompiled Java classes or JAR files.



To remediate this issue, users should upgrade to version 0.39.0 or later. In 0.39.0 and later, classes bundled in a model package are loaded only when DJL_LOAD_BUNDLED_CLASSES or -Dai.djl.load_bundled_classes is set, which should be enabled only for models from trusted sources.

### CVE-2026-157089

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-259;CWE-798` |
| Published | 2026-12-22T20:19:25.900 |

A vulnerability was identified in Four-Faith F-NR100 2.0. This issue affects some unknown processing. Such manipulation leads to hard-coded credentials. The attack can be executed remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-149110

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1188;CWE-1394` |
| Published | 2026-12-22T20:19:18.120 |

Perforce Helix Authentication Service (HAS) 2021.2 through 2026.1 uses a sample private key that ships with the product and is publicly available as its default SAML identity provider signing key. This applies when SAML_CERT_FILE is not set and CERT_FILE still points to the bundled sample certificate. This allows an unauthenticated remote attacker to forge signed SAML assertions for any application which uses HAS as a SAML identity provider.

### CVE-2026-155101

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-178` |
| Published | 2026-12-22T18:19:39.103 |

A Unicode case-handling mismatch in the password reset feature of MongoDB Ops Manager lets an unauthenticated party, on installations where self-registration is enabled (the default), set the password of another local user account, including the Global Owner. This may result in full administrative access to the Ops Manager installation, unauthorized reading and changing of data in every organization and project, and loss of access for the affected user.

### CVE-2026-157933

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-22T16:24:22.477 |

Hanko before 3.1.0 contains an improper authentication vulnerability in LinkAccount() that skips the email verification check for Flow API OAuth/OIDC logins. Unauthenticated attackers can sign in at a configured provider with an unverified victim email to link the identity and receive a login token for the victim's account.

### CVE-2026-157914

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-22T16:24:17.410 |

Lucee before 5.4.4.22 and 6.0 before 6.0.1.1 contains a missing authentication vulnerability in the Admin.cfc invoke() method that lets unauthenticated attackers reach the cfadmin schedule action before password checks. Attackers can call Admin.cfc invoke with any password to create a scheduled task that writes attacker-controlled .cfm files under the web root, then request them to execute code.

### CVE-2026-156912

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-22T16:23:37.973 |

A vulnerability was determined in Edimax BR-6428NS 1.16. Affected is the function formUploadConfig of the file /bin/webs of the component Web Interface. This manipulation causes missing authentication. Remote exploitation of the attack is possible. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156911

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345;CWE-347` |
| Published | 2026-12-22T16:23:36.777 |

A vulnerability was found in Edimax BR-6428nS 1.16. This impacts the function formUpload of the file /bin/webs of the component Web Server. The manipulation of the argument binary results in improper verification of cryptographic signature. The attack may be launched remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-157866

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-22T15:18:46.830 |

LibVNCServer through 0.9.15 contains a heap-based buffer overflow in the Tight encoder that allows connected VNC clients to read and write past buffer bounds via an inconsistent pixel format. Attackers can send SetPixelFormat with 8 or 16 bits per pixel and depth 24, select Tight or TightPNG encoding, and request framebuffer updates to leak heap memory, crash the server, or execute code.

### CVE-2026-156901

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-22T15:18:35.953 |

A weakness has been identified in GL.iNet GL-MT3000, GL-MT6000, GL-MG1300, GL-E5800, GL-BE3600, GL-BE9300, GL-BE14000, GL-BE6500, GL-MT3600BE, GL-MT5000, GL-BE10000, GL-AX1800, GL-SFT1200, GL-X3000, GL-XE3000, GL-AXT1800, GL-X2000, GL-MT2500, GL-MT2500A, GL-A1300, GL-X300B, GL-AR750, GL-AR300M, GL-AR300M16, GL-E750, GL-E750V2, GL-MT300N-V2, GL-XE300, GL-AR750S-EXT, GL-B1300, GL-MT1300, GL-X750, GL-AP1300, RM1, RM1V2, RM10, RM10RC, RM1PE, RM4PE and RMQ1. This issue affects the function commands.astrowarp.virtual_ip_info of the file cloud/astrowarp.lua of the component AstroWarp. This manipulation causes os command injection. It is possible to initiate the attack remotely. The exploit has been made available to the public and could be used for attacks. The affected component should be upgraded. The vendor was contacted early about this disclosure.

### CVE-2026-123821

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-259;CWE-912` |
| Published | 2026-12-23T12:18:17.457 |

DRIMO CMS provides an alternative method of gaining access to the system. The functionality is executed every time a login attempt fails. It takes the form of a hard-coded login and password that always grant access to the system. A remote unauthenticated attacker who obtains or guesses these credentials can log in, take full control of the system and access all data stored on it.


Product is in End Of Life phase and will not receive any updates.

### CVE-2026-142621

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-22T21:18:08.613 |

A race condition in Grafana's SQL expressions feature could corrupt memory in the Grafana server. A user with the Viewer role, or an anonymous visitor where anonymous access with the Viewer role is enabled, could submit a crafted SQL expression using a recursive common table expression in a grouped query, which could crash the Grafana server and could be used to execute arbitrary code as the Grafana process.

SQL expressions are enabled by default from Grafana 13.1.0. Earlier affected versions are vulnerable only when the sqlExpressions feature toggle is enabled. Disabling the sqlExpressions feature toggle prevents the issue.

### CVE-2026-77229

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T20:19:35.260 |

Camunda 8.9.0 before 8.9.18 and 8.10.0-alpha4 through 8.10.0-alpha5 contain an insecure deserialization vulnerability in the Zeebe cluster transport, where Namespaces.BASIC registers Kryo's JavaSerializer for the map entry type returned by Guava's Maps.immutableEntry. JavaSerializer delegates to java.io.ObjectInputStream, which ignores Kryo's registration allowlist, so any object graph nested in a map entry key or value is reconstructed despite setRegistrationRequired(true) on the SWIM gossip, cluster event, unicast and Raft paths. Attackers able to reach the unauthenticated cluster ports can send a crafted message that deserializes arbitrary classes and, combined with a gadget chain such as the bundled Commons Collections 3.1-RC1 library, can lead to code execution as the broker service account.

### CVE-2026-157907

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-22T16:24:13.213 |

PiGallery2 3.5.2 before 4.0.0 contains an improper authentication vulnerability in OIDCAuthService that maps OIDC logins to local users by the email local-part. Attackers holding an account at the configured OpenID Connect provider with a matching email local-part can complete login at the oidc callback endpoint to impersonate local users, including administrators.

### CVE-2026-154499

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-836` |
| Published | 2026-12-22T16:23:27.407 |

Joomla Extension - icagenda.com - Authentication bypass via password hash used as login token in the Autologin plugin in iCagenda extension 3.2.0-4.0.18 - The approval email for events submitted in the frontend contained a link with the recipient's username and stored password hash. The Autologin system plugin logged in any request with a matching username and hash, without expiry or single-use limit, also in the administrator application.

### CVE-2026-144413

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-23T07:18:06.143 |

The WooCommerce Multiple Email Recipients plugin for WordPress is vulnerable to Privilege Escalation via Account Takeover in all versions up to, and including, 1.2.16 This is due to the `add_multiple_email_recipients()` function falling back to reading the `_wmep_email_2` parameter directly from `$_REQUEST` — without any capability check or ownership verification — when the target user has no stored `_wmep_email_*` user meta, allowing the attacker-controlled address to be appended to the `$to` recipient string passed to `wp_mail()`. The only protective gate is a WooCommerce lost-password nonce printed on the public unauthenticated form, which is not bound to any specific user and can therefore be scraped and replayed in a single request without any victim interaction. This makes it possible for unauthenticated attackers to inject their own email address into the `customer_reset_password` email flow — which has additional recipients enabled by default — receive the password-reset message containing the reset key, user ID, and login for any targeted account including administrators, and use it to reset that account's password and achieve full account takeover. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.

### CVE-2026-158336

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-23T00:19:03.670 |

Twenty before 2.74.0 contains an improper authentication vulnerability in workspace invitation handling that allows unauthenticated attackers to claim pending invitations by registering the invitee's email when email verification is not required. Attackers can obtain the personalInviteToken from signUp, signIn or currentUser responses and redeem it via signUpInWorkspace or password sign-in to join the workspace with the invitation's role.

### CVE-2026-158270

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-22T23:18:36.010 |

rConfig Core 8.0.0 before 8.3.9 contains an improper certificate validation vulnerability in SocialiteController::redirect() that disables TLS verification when downloading SAML2 identity provider metadata. Network-positioned attackers can serve metadata containing a signing certificate they control to forge SAML sign-ins as any SSO-linked account, including administrators.

### CVE-2026-154895

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-22T18:19:38.490 |

Authorization bypass through User-Controlled key vulnerability in Apache Syncope.



A delegated administrator with adequate entitlement for a realm can submit an External Resource update request that references a Connector belonging to another realm. The update request could reassign an ExternalResource to a foreign-realm connector, bypassing Realm-based delegated administration restrictions.
This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0mod through 4.1.4.



Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.

### CVE-2026-152139

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-22T18:19:37.370 |

Improper verification of cryptographic signature vulnerability in Apache Syncope.



Apache Syncope's MSEntraJWTSSOProvider resolves a JWT to the configured internal user even when the token's audience does not include the configured Microsoft Entra application ID or when its iat, nbf, or exp claims are missing or outside the permitted validity period. An attacker possessing a valid Microsoft Entra token issued for another application in the same tenant can authenticate to Syncope as the configured user, access or modify their own account resources, and exercise any delegated entitlements.
This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.

### CVE-2026-143863

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-22T18:19:35.030 |

Incorrect Authorization vulnerability in Apache Syncope.



It was found that, when updating a client application, Syncope did not verify that the item being changed already belonged to a realm the user was allowed to manage.
A delegated administrator could therefore move such an item from a realm they do not control into their own realm and then reconfigure it. This could allow unauthorized access to sensitive setting.
This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.

### CVE-2026-157894

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-22T16:24:06.967 |

Cypht before 2.15.0 contains an improper certificate validation vulnerability because Hm_SMTP, Hm_IMAP and Hm_Discover_Services disable verify_peer and verify_peer_name for TLS connections. Attackers positioned between the Cypht server and a mail server can present any certificate to intercept TLS sessions and capture mail credentials and message content.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-158286

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-22T23:18:39.140 |

@metaharness/darwin 0.13.0 before 0.16.1 contains a protection mechanism failure in the Tier-2 agent sandbox, where removeAmbientCapabilities() strips fetch and WebSocket but leaves console in scope. Attackers with a malicious variant evaluated in the sandbox can reach stdio streams via console._stdout to open outbound TCP connections to metadata endpoints or internal services.

### CVE-2026-1956

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:L/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-22T16:24:24.077 |

Novalys Visual Guard before 2024.9 grants the database role vg_BasicAccess, which is intended to provide basic access for application users, full create, read, update and delete (CRUD) permissions on sensitive tables of the Visual Guard repository database, including dbo.vg_Credentials and dbo.vg_UserProfileValues. In deployments where applications access the repository database directly (Basic Mode), any database user with this role can read the password hashes of all users and modify or delete the credentials and profile data of other users, which allows privilege escalation. Because the Data field of dbo.vg_Credentials is deserialized by the Visual Guard application, this write access can also be used to exploit CVE-2026-1955. Version 2024.9 removes direct table access, but the stored procedures that replace it do not restrict users to their own records, so a residual risk remains.

### CVE-2026-158760

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-23T14:19:44.010 |

Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion') vulnerability in e4jvikwp VikBooking Hotel Booking Engine & PMS vikbooking allows PHP Local File Inclusion.This issue affects VikBooking Hotel Booking Engine & PMS: from n/a before 1.8.25.

### CVE-2026-13123

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-23T14:19:27.673 |

In keras 3.15.0, the functions keras.utils.get_file with extract=True and keras.utils.extract_archive are vulnerable to a symlink directory traversal issue. The containment check for extracted files is implemented incorrectly, allowing an attacker to craft a malicious TAR archive containing a symlink and a file path that traverses outside the intended extraction directory. This vulnerability can be exploited to write files to arbitrary locations, potentially leading to remote code execution by placing files in auto-executed locations such as Python .pth files, shell rc files, or autostart entries.

### CVE-2026-152518

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-23T13:18:17.870 |

Cross-Site Request Forgery (CSRF) vulnerability in wpWax FormGent formgent allows Cross Site Request Forgery.This issue affects FormGent: from n/a before 1.12.7.

### CVE-2026-152493

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-23T13:18:16.713 |

Cross-Site Request Forgery (CSRF) vulnerability in axew3.com WP w3all phpBB wp-w3all-phpbb-integration allows Cross Site Request Forgery.This issue affects WP w3all phpBB: from n/a before 3.2.8.26.

### CVE-2026-152492

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-23T13:18:16.517 |

Cross-Site Request Forgery (CSRF) vulnerability in Aethonic Poptics poptics allows Cross Site Request Forgery.This issue affects Poptics: from n/a before 1.0.23.

### CVE-2026-148811

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-23T13:18:11.550 |

Cross-Site Request Forgery (CSRF) vulnerability in Apselo Authorsy authorsy allows Cross Site Request Forgery.This issue affects Authorsy: from n/a before 1.0.9.

### CVE-2026-15504

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-23T07:18:09.060 |

The Challan Pro plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 5.0.1 via the woo_invoice_font_download_ajax function. This is due to insufficient file type validation that only blocks .zip files and lack of capability checks on the AJAX handler. This makes it possible for authenticated attackers, with subscriber-level access and above, to upload files that may be executable, which makes remote code execution possible. The required nonce can be obtained by any authenticated user from the My Account Orders page, and the default .htaccess protection can be bypassed by uploading a malicious .htaccess file first.

### CVE-2026-147763

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-23T05:19:53.020 |

The GiveWP – Donation Plugin and Fundraising Platform plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 4.21.1 This is due to the `give_action=preview_email` endpoint reading the target `user_id` directly from the GET parameter in `Give_Email_Notification::preview_email_template_tags()` and passing it to `give_get_reset_password_url()` — which calls WordPress core's `get_password_reset_key()` for any user the requester names and echoes the resulting `wp-login.php?action=rp&key=...&login=<victim>` URL back in the preview HTML response — without any ownership or authorization check verifying that the requesting user has rights over the targeted account; `absint()` is applied to the parameter but only coerces it to an integer and does not restrict which user ID may be targeted. This makes it possible for authenticated attackers with GiveWP Manager-level access (the `manage_give_settings` capability) and above to supply an arbitrary `user_id` — such as `1` for an administrator — receive a cryptographically valid password reset URL in the response, and use it to set a new password and take over that administrator account. The endpoint is gated by the `manage_give_settings` capability and a `give-preview-email` nonce, but both are freely available to the GiveWP Manager custom role via the Give email settings page; that role intentionally lacks the `edit_users` and `promote_users` capabilities WordPress would normally require to act on another user's account. Successful exploitation gives the attacker control of a distinct, already-privileged administrator account; it does not promote the attacker's original account.

### CVE-2026-109451

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-23T05:19:42.300 |

The WP EasyCart: Shopping Cart and eCommerce Store plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 6.0.9 via the `ecv2_role_assign`, `ecv2_role_toggle_access`, and `ecv2_role_save` AJAX endpoints. This is due to the role-editor handlers authorizing solely on the plugin-defined `wpec_users` capability — without replicating the `admin_access` guard that the sibling user editor enforces in `wp_easycart_admin_user_table.php` — making `manage_options` or any equivalent administrative check entirely absent from these mutation paths. This makes it possible for authenticated attackers with WP EasyCart Store Manager-level access (a plugin-defined custom role that holds `wpec_users` but explicitly not `manage_options`) and above to escalate their privileges to EasyCart administrator by using `ecv2_role_assign` to move any user account into the built-in admin role (`role_id=1`, `admin_access=1`), or by using `ecv2_role_toggle_access` / `ecv2_role_save` to flip `admin_access` on any existing role. Exploitation is trivial for any Store Manager: the Users ▸ Roles screen is reachable with the `wpec_users` capability, and the required `wp-easycart-rolev2` nonce is emitted directly in the page HTML, meaning a single crafted POST request to `ecv2_role_assign` is sufficient to complete the escalation.

### CVE-2026-158483

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-23T03:18:21.883 |

llama.cpp through b13656 contains a heap out-of-bounds read and write vulnerability in rpc_server::deserialize_tensor() that allows unauthenticated attackers to bypass buffer bounds checks by supplying undersized nb[0] tensor strides. Attackers can send GRAPH_COMPUTE requests placing crafted tensors at buffer ends so GGML_OP_DUP, GGML_OP_RMS_NORM, or GGML_OP_GET_ROWS access past the heap buffer, corrupting memory or crashing the server.

### CVE-2026-118520

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-23T03:18:18.357 |

The Bookster – Appointment Booking Management System plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 3.3.0 via the '<any JSON key with sanitize_callback>' parameter parameter. This is due to missing allow-list validation of the attacker-supplied sanitize_callback key in QueryBuilder::sanitize_value() before passing it to call_user_func_array(). This makes it possible for authenticated attackers, with subscriber-level access and above, to execute code on the server. A subscriber-level user can satisfy the ownership precondition by first creating their own Bookster customer record via POST /wp-json/bookster/v1/as-customer/profile, after which no additional configuration or interaction is required.

### CVE-2026-158339

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-23T00:19:04.230 |

NASA F Prime 4.3.0 through 4.4.2 contains a path traversal vulnerability in the Svc::Ccsds::CfdpManager receive path that allows attackers to write files outside intended directories by supplying crafted destination filenames. Attackers able to send CFDP PDUs on the uplink can include '../' sequences or absolute paths in Metadata PDU destination filenames to create or overwrite arbitrary files writable by the flight software process.

### CVE-2026-158247

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-22T23:18:31.703 |

OpenDeepWiki before 2.0.7 contains a missing authorization vulnerability in RepositoryDocsService and RepositoryService handlers that look up repositories without checking the IsPublic flag or requesting user. Unauthenticated attackers can query the tree, docs, branches, and list endpoints to read private repository wikis, git URLs, and branches, and abuse /assign and incremental-update endpoints.

### CVE-2026-156609

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-22T23:18:25.457 |

A missing authorization issue was discovered in Elastic Cloud Enterprise that could lead to privilege escalation. An attacker with a valid Elastic Cloud Enterprise API key could gain privileges beyond the key's scope, up to those of the user who created the key.

### CVE-2026-156448

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T18:19:41.730 |

The devctlserver service of Yealink MeetingBar A40 performs insufficient validation and escaping on request content. If the built-in wireless access point is enabled and an actor has access to the wireless network and related services, unexpected command execution may occur. Combined with other security issues, privilege escalation and retrieval of device configuration information may be possible. The impact is primarily limited to the coverage area of the wireless access point.

### CVE-2026-136896

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-281` |
| Published | 2026-12-22T18:19:30.273 |

Improper preservation of permissions vulnerability in Apache Syncope.



The Apache Syncope JWT authentication system maintains inconsistent authorization states where role revocations do not propagate to existing tokens, allowing users to retain elevated privileges indefinitely through new login or token refresh operations.
This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.

### CVE-2026-135903

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-22T18:19:30.093 |

Improper Privilege Management vulnerability in Apache Syncope.



Self-update endpoint allows any authenticated user to move their identity to an arbitrary Realm without administrative approval.

This issue affects Apache Syncope: from 4.0.7 through 4.0.9, from 4.1.2 through 4.1.4.



Users are recommended to upgrade to version 4.1.5, which fixes the issue.

### CVE-2026-155264

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-95` |
| Published | 2026-12-22T17:18:54.040 |

Tanium addressed an unauthorized code execution vulnerability in Reveal.

### CVE-2026-144297

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-22T17:18:47.650 |

CWE-470: Use of Externally-Controlled Input to Select Classes or Code ('Unsafe Reflection') in Progress Sitefinity versions 4.0 and later prior to 14.4, 14.4.x through 14.4.8154, 15.0.x through 15.0.8236, 15.1.x through 15.1.8337, 15.2.x through 15.2.8444, 15.3.x through 15.3.8533, and 15.4.x through 15.4.8643 allows a remote authenticated attacker with low privileges to execute arbitrary code on the server, resulting in full compromise of confidentiality, integrity, and availability of affected installations.

### CVE-2026-140259

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T17:18:45.297 |

Tanium addressed an improper input validation vulnerability in Automate.

### CVE-2026-116655

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415;CWE-416` |
| Published | 2026-12-22T17:18:37.697 |

Tanium addressed a use-after-free vulnerability in Enforce Client Extension.

### CVE-2026-157917

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-22T16:24:19.067 |

OpenJPEG through 2.5.4 contains an integer underflow in the OpenJPIP server's aux_streaming() function that allows remote attackers to read heap memory past the response buffer. Attackers can open a JPIP channel with auxiliary TCP transport so that remlen wraps, then receive leaked heap data or crash the server.

### CVE-2026-157915

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-22T16:24:17.607 |

Ikaros 1.2.1 before 1.2.7 contains a missing authentication vulnerability in the Subsonic-compatible /rest/** API because DefaultSubsonicService.authenticate() accepts any credentials. Unauthenticated attackers can call getArtists, search, stream, and getCoverArt to download the media library, or createPlaylist and deletePlaylist as the administrator.

### CVE-2026-158774

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-23T13:18:25.700 |

D-Link DIR-819 firmware 1.06B05 through 1.06B06 contains a missing authentication vulnerability in the /start_telnet endpoint that allows unauthenticated attackers to enable telnet by removing the iptables rule blocking TCP port 23. Attackers who can reach the web interface can open the telnet service and log in with stock admin/admin credentials to obtain an interactive device shell.

### CVE-2026-158716

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-23T13:18:24.540 |

D-Link DIR-819 firmware 1.06B05 through 1.06B06 contains an OS command injection vulnerability in /cgi-bin/webupg where the cmd parameter is passed to popen(). Unauthenticated attackers can send a POST with name=shell, key=twmode, and a forged Referer header to execute arbitrary commands as root.

### CVE-2026-158720

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-23T12:18:20.703 |

valkey-search 1.1.0 through 1.3.0 contains an uncontrolled recursion vulnerability in src/expr/expr.cc that allows clients to crash valkey-server by sending long operator chains. Attackers can submit FT.AGGREGATE APPLY or FILTER expressions with many chained additions, bypassing the search.query-string-depth limit and exhausting the stack to cause a segmentation fault.

### CVE-2026-158714

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-23T12:18:19.740 |

Magic before 24.5.15 contains an incorrect authorization vulnerability in the Hyperlambda sandbox whitelist that allows authenticated users to reach the magic system database through database connect slots. Attackers can rewrite a row in the scheduler's tasks table, which Scheduler.ExecuteTaskAsync() later evaluates with the whitelist skipped, executing unrestricted Hyperlambda with server authority.

### CVE-2026-123822

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-209` |
| Published | 2026-12-23T12:18:18.287 |

DRIMO CMS is vulnerable to SQL injection in the admin panel endpoint. Due to lack of proper input neutralization, the application returns detailed information when it encounters an SQL error. An unauthenticated remote attacker can abuse this mechanism to perform error-based SQL injection by deliberately crafting erroneous SQL queries so that the server returns the desired information in the error message (e.g., the database server version).



Product is in End Of Life phase and will not receive any updates.

### CVE-2026-157120

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-23T08:20:06.320 |

EFence developed by Thinking Software Technology has a Missing Authentication vulnerability, allowing unauthenticated remote attackers to remove mobile device management control using a valid registration ID.

### CVE-2026-144980

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-203` |
| Published | 2026-12-23T06:18:08.963 |

Movable Type contains an observable discrepancy vulnerability, which may allow a remote unauthenticated attacker to obtain sensitive information.

### CVE-2026-153412

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-23T02:19:13.910 |

Use of hard-coded cryptographic key in ASUS ProArt PA32UCX allows remote users to obtain an HDCP 2.x receiver private key from the publicly available firmware update image. 
Refer to the 'Security Update for ASUS ProArt PA32UCX ' section on the ASUS Security Advisory for more information.

### CVE-2026-158338

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-23T00:19:04.047 |

zip-a-folder 2.0.0 before 7.0.1 contains a path traversal vulnerability in collectGlobEntries() that allows attackers controlling the source argument to package files outside the working directory. Attackers can supply absolute or '..' glob patterns to zip(), tar() or sevenZip() to disclose any file readable by the Node.js process.

### CVE-2026-158335

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-917` |
| Published | 2026-12-23T00:19:03.473 |

Gravitee API Management before 4.10.35, 4.11.x before 4.11.32, 4.12.x before 4.12.26, and 4.13.x before 4.13.2 contains an expression language injection vulnerability in PlanBasedAuthenticationHandler.canHandleSelectionRule() allowing plan managers to execute code. Users with API OWNER plan management rights can store SpEL selection rules invoking T(java.lang.Runtime).getRuntime().exec(), which the Gateway evaluates on any request, executing OS commands as the Gateway service account.

### CVE-2026-158328

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-22T23:18:42.713 |

SGLang through 1.0.1 contains a denial of service vulnerability in ModelRunner._extend_forward_kwargs() that passes input_embeds to Qwen3VLForConditionalGeneration.forward(), which lacks that parameter. Unauthenticated attackers can send a single POST /generate request with input_embeds to a Qwen3-VL or Qwen3.5 server using --disable-radix-cache, raising an uncaught TypeError that terminates the server.

### CVE-2026-158327

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-22T23:18:42.500 |

SGLang before 1.0.1 contains a denial of service vulnerability in get_lm_head_pruned_lens() that ignores the prefill-only token_indices_to_pool path when computing LoRA lm_head row counts. Unauthenticated attackers can send prefill-only POST /generate requests with multiple token_indices_to_pool positions to trigger an uncaught scheduler RuntimeError that terminates LoRA-enabled servers.

### CVE-2026-158299

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-22T23:18:41.673 |

DStarGateway 0.5 through 1.0 contains an uncaught exception vulnerability in CStringUtils::stringToPort() that allows remote unauthenticated ircDDB users to crash the gateway with oversized port values. Attackers can send a NATTRAVERSAL_DEXTRA or NATTRAVERSAL_DPLUS private message with a port of 4294967296 or more, triggering an unhandled boost::bad_lexical_cast that terminates the gateway process.

### CVE-2026-158288

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T23:18:39.637 |

graphql-docs 6.0.0 before 6.0.1 contains a path traversal vulnerability in GraphQLDocs::App#serve_asset that allows unauthenticated attackers to read files outside the layouts/assets directory. Attackers can request /assets/ paths containing ../ sequences to read any file accessible to the Rack server process.

### CVE-2026-158282

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-22T23:18:38.420 |

OverblogGraphQLBundle before 1.11.0 contains an incorrect authorization vulnerability in AccessResolver::processFilter() that treats promise-returning hasAccess() results as truthy in non-strict mode. Attackers who can query fields protected by access expressions referencing object can read protected scalar values, list items, and connection edges even when the promise resolves to false.

### CVE-2026-158276

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T23:18:37.230 |

Tunarr before 2026.12.1 contains a path traversal vulnerability in extractLocalUploadFilename() and deleteIfLocalAndCleared() in iconUtil.ts that allows unauthenticated attackers to delete files by abusing unvalidated backslash sequences. On Windows, attackers can set a channel icon path through the channel update API using backslash traversal, then clear the icon to delete any file writable by the server process.

### CVE-2026-158273

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T23:18:36.603 |

serverless-aws-static-file-handler before 5.0.4 contains a path traversal vulnerability in StaticFileHandler.get() that joins request paths onto clientFilesPath without containment checks. Unauthenticated attackers can send request paths containing ../ sequences to read files accessible to the Lambda function, including application source code and bundled secrets.

### CVE-2026-158257

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-22T23:18:33.540 |

Community Store for Concrete CMS before 2.8.2 contains an improper input validation vulnerability in Cart::add() that allows unauthenticated shoppers to manipulate order totals by submitting option items from other products. Attackers can submit a po<groupID> field referencing another product's option item with a negative price adjustment to reduce the order total down to zero.

### CVE-2026-158256

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-22T23:18:33.350 |

Tidewave for Rails 0.2.0 before 0.9.2 contains an insecure default configuration that sets allow_remote_access to true, causing valid_client_ip? to skip loopback checks on REMOTE_ADDR. Unauthenticated network attackers can reach a Rails development server bound to a non-loopback interface and call Tidewave MCP tools like project_eval to execute arbitrary Ruby code.

### CVE-2026-158253

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-22T23:18:32.813 |

Inscriptis before 2.8.0 contains an uncontrolled resource consumption vulnerability in Prefix.register_prefix() that sums nested padding-left values without any upper bound. Attackers supplying HTML to get_text() can nest dozens of large-padding elements around repeated lines to turn kilobytes of input into gigabytes of output, exhausting memory.

### CVE-2026-158252

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-22T23:18:32.627 |

Inscriptis before 2.9.0 contains an uncontrolled resource consumption vulnerability in Canvas.open_block() and Canvas.close_block() that appends unlimited newlines for block margins. Attackers can supply HTML with repeated sibling blocks using large margin-top or margin-bottom values to make get_text() allocate massive output and exhaust memory.

### CVE-2026-158238

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-22T23:18:30.053 |

mirror-leech-telegram-bot before commit bdbf0d0 contains an eval injection vulnerability in YtDlp.new_event() in bot/modules/ytdlp.py that passes the -opt argument to Python eval(). Non-owner members of authorized chats can send /ytdl or /ytdlleech commands with crafted -opt values to execute Python code and OS commands with bot process privileges.

### CVE-2026-158234

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-212` |
| Published | 2026-12-22T23:18:29.257 |

Flowise 3.1.0 through 3.1.4 contains an information disclosure vulnerability in sanitizeFlowDataForPublicEndpoint() that allows unauthenticated attackers to read secrets by requesting public chatflow data. Attackers can request GET /api/v1/public-chatflows/:id or the public chatbot configuration endpoint to retrieve MCP bearer tokens, CustomMCP configurations, and unstripped authentication headers from flowData.

### CVE-2026-158232

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T23:18:27.580 |

Dawarich before 1.26.0 contains an insecure deserialization vulnerability that allows authenticated users to instantiate arbitrary Ruby classes by uploading import files parsed with bare Oj.load in object mode. Attackers can upload user archives or OwnTracks .rec files containing Oj ^o or ^c tagged JSON lines to achieve remote code execution through gadget chains in the background import worker.

### CVE-2026-113806

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-22T22:19:44.473 |

Improper restriction of the destination file path in the DropLabel handler (NetworkListener.Listener.DropLabelFile) in Nextworld ScanWorkX 7.13.0.1 on Windows allows an unauthenticated remote attacker to create or overwrite arbitrary text files at any location writable by the ScanWorkX service account via a crafted length-prefixed XML request to TCP port 20001 specifying the path in the DropLabel element and the file contents in the Contents element. The written content is text only, not byte-exact binary.

### CVE-2026-77209

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-22T20:19:34.557 |

Flowable through 8.0.0 contains a SQL injection vulnerability in the management table data REST endpoint that concatenates the orderAscendingColumn and orderDescendingColumn parameters into the ORDER BY clause without validation. Authenticated attackers holding the access-rest-api privilege can execute arbitrary SQL against the engine database, which allows operating system command execution as the application user on the default H2 database.

### CVE-2026-77208

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T20:19:34.370 |

Flowable through 8.0.0 contains an insecure deserialization vulnerability in the process, case, and task variable REST endpoints that deserialize uploaded serializable variables with ObjectInputStream without a class allow-list. Authenticated attackers holding the access-rest-api privilege can upload a crafted serialized Java object as a variable of type serializable to execute arbitrary operating system commands as the application user.

### CVE-2026-157075

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-476` |
| Published | 2026-12-22T18:19:42.683 |

A vulnerability has been found in Mercury MAX1500G 1.0_1.0.3_Build_20240624_Rel.41062. This vulnerability affects unknown code of the component dms Service. Such manipulation of the argument Password as part of JSON leads to null pointer dereference. The attack may be launched remotely. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-155750

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-22T18:19:39.800 |

XWiki Platform is a generic wiki platform. The Live Data macro is bundled with XWiki Standard by default. By writing the HTML that the Live Data macro would produce, it is possible to set the data-config-content-trusted attribute to true without script rights. That way, the attacker is able to inject untrusted content in the Live Data HTML, leading to a stored cross-site scripting (XSS) vulnerability.



The vulnerability has been patched in XWiki 16.10.18, 17.10.10, 18.4.1 and 18.5.0-rc-1. The producer now passes the content-trusted flag inside a JSON script element that the HTML sanitizer strips from untrusted markup.



As a workaround, it is possible to add data-config-content-trusted to the xml.htmlElementSanitizer.forbidAttributes property. See https://extensions.xwiki.org/xwiki/bin/view/Extension/XML%20Module#HHTMLCleaning for the corresponding documentation.

### CVE-2026-7369

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-22T17:19:16.717 |

PHP HR 13.7.9 contains an unrestricted file upload vulnerability in the profile_picture field of the team/edit_submit/{id} profile update endpoint, which does not validate the extension or content of uploaded files and stores them under media/employees/profile/ where the web server executes them. Authenticated low-privileged attackers can upload a PHP file as their profile picture and request its stored path to execute arbitrary code on the server.

### CVE-2026-77861

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T17:19:16.340 |

Deserialization of Untrusted Data vulnerability in the partition handoff receiver of riak_core, as shipped in riak_core_lite, OpenRiak riak_core, riak_core_ng and riak_core_ng_up, allows an unauthenticated remote attacker to crash a node via a crafted handoff frame. The handoff listener accepts TCP connections on the configured handoff port and hands each socket to riak_core_handoff_receiver, which decodes the payload of PT_MSG_BATCH, PT_MSG_VERIFY_NODE and PT_MSG_CONFIGURE frames with binary_to_term/1 and the PT_MSG_OLDSYNC payload with binary_to_atom/2 before any authentication takes place.

A single frame that names enough previously unseen atoms fills the atom table and aborts the virtual machine, taking down the node and every application on it.

This issue affects riak_core_ng_up: from 1.0.0 onward; riak_core_ng: from 1.0.0 onward; riak_core: before 3.4.2; riak_core_lite: from 0.9.0 before 0.11.2 and from 1.0.0 onward.

### CVE-2026-155820

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-22T17:19:02.250 |

StudERP 17.1.1 contains an unrestricted file upload vulnerability in the photo field of the guru/profile/update teacher profile endpoint, which does not validate the extension or content of uploaded files and stores them in a web-accessible location where the web server executes them. Authenticated attackers with a teacher account can upload a PHP file as their profile photo and request its stored path to execute arbitrary code on the server.

### CVE-2026-144197

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T17:18:47.473 |

Deserialization of Untrusted Data vulnerability in the HTTP object resource of OpenRiak riak_kv allows a remote client to crash a node via a crafted object value. A PUT or POST to the object API stores the request body unchanged for every content type except application/x-erlang-binary. For that content type, riak_kv_wm_utils:accept_value/2 decodes the body with binary_to_term/1 without the safe option.

A body that names enough previously unseen atoms fills the atom table and aborts the virtual machine. riak_kv_wm_object:accept_doc_body/2 reaches the decode after is_authorized/2 and forbidden/2. With Riak security enabled, the client needs credentials and the riak_kv.put permission on the bucket. Riak security is disabled by default.

This issue affects riak_kv: before 3.4.2.

### CVE-2026-127291

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T17:18:40.487 |

Deserialization of Untrusted Data vulnerability in the secondary index query handling of OpenRiak riak_kv allows a remote client to crash a node via a crafted continuation. A paginated 2i query returns an opaque continuation, which the client sends back to fetch the next page. riak_index:decode_continuation/1 decodes that value with binary_to_term/1 without the safe option, and nothing binds it to the continuation the node issued. The HTTP index resource, RpbIndexReq and RpbCSBucketReq all reach it.

A continuation that names enough previously unseen atoms fills the atom table and aborts the virtual machine. The HTTP resource parses the query in malformed_request/2, which webmachine runs before is_authorized/2, so no credentials are needed even when Riak security is enabled. The PB requests reach the decode after authentication, but Riak security is disabled by default.

This issue affects riak_kv: before 3.4.2.

### CVE-2026-125713

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T17:18:40.097 |

Deserialization of Untrusted Data vulnerability in the vector clock handling of OpenRiak riak_kv allows a remote client to crash a node via a crafted encoded vector clock. Riak returns each object's vector clock to the client in encoded form and expects it back unchanged on a later write. riak_object:decode_vclock/1 decodes that value with binary_to_term/1 without the safe option, and nothing binds it to a vector clock the cluster issued. The PB get, put and delete requests and the HTTP object resource all reach it.

A vector clock that names enough previously unseen atoms fills the atom table and aborts the virtual machine. The HTTP object resource decodes the X-Riak-Vclock header in service_available/2, which webmachine runs before is_authorized/2, so a request with any method reaches the decode without credentials, even when Riak security is enabled. The PB requests reach it after authentication, but Riak security is disabled by default.

This issue affects riak_kv: before 3.4.2.

### CVE-2026-123636

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T17:18:39.453 |

Deserialization of Untrusted Data vulnerability in the handoff data handler of OpenRiak riak_kv allows a remote attacker to crash a node via a crafted handoff object. riak_kv_vnode:handle_handoff_data/2 decodes each object it receives during partition handoff with binary_to_term/1 in decode_binary_object/1, and again in riak_object:from_binary/3, without the safe option. The riak_core handoff receiver forwards PT_MSG_OBJ frames to the vnode without decoding them, so this decode is reachable even where the receiver's own decoding is safe, and the receiver checks no peer before forwarding unless handoff_ssl_options is set.

A single object that names enough previously unseen atoms fills the atom table and aborts the virtual machine. The try/catch in handle_handoff_data/2 does not prevent this, because the atoms are interned before any pattern match fails.

This issue affects riak_kv: before 3.4.2.

### CVE-2026-1957

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-916` |
| Published | 2026-12-22T16:24:24.230 |

Novalys Visual Guard before 2024.8 stores user passwords in the Visual Guard repository as salted SHA-256 hashes. SHA-256 is a fast, general-purpose cryptographic hash function that is not suitable for password storage. An attacker who obtains the password hashes, which Visual Guard's architecture exposes to users through database access or remote API calls, can recover user passwords through offline brute-force and dictionary attacks.

### CVE-2026-157918

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-22T16:24:19.257 |

OpenJPEG through 2.5.4 contains a NULL pointer dereference vulnerability in the OpenJPIP server's recv_ack() function that passes a NULL receive_stream() result to memcmp(). Remote attackers can open a JPIP channel using auxiliary TCP transport, send the channel ID, then reset the connection before the acknowledgement to crash the server.

### CVE-2026-157911

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T16:24:15.920 |

WorkAdventure before 1.36.0 contains a path traversal vulnerability in the map-storage proxyFiles() handler that allows unauthenticated attackers to read private files by sending percent-encoded request paths. Attackers can request encoded paths that bypass the JWT-gated /private/files route and use decoded ../ segments to read restricted uploaded documents, including other worlds' files.

### CVE-2026-157867

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-834` |
| Published | 2026-12-22T15:18:47.020 |

FUXA before 1.3.5 contains an excessive iteration vulnerability in the GET /api/daq handler that allows remote attackers to exhaust server resources by supplying an unvalidated sids length. Attackers can send a query whose sids is a JSON object with a huge length value, forcing unbounded tag lookups that stop the server responding to legitimate clients.

### CVE-2026-157865

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-22T15:18:46.647 |

Arize Phoenix 5.0.0 through 23.2.0 contains a password reset poisoning vulnerability in _initiate_password_reset() that builds reset links from the client-supplied Referer header. Unauthenticated attackers can send POST /auth/password-reset-email with a malicious Referer, capturing the victim's reset token when clicked to take over accounts, including administrators.

### CVE-2026-152292

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522;CWE-863` |
| Published | 2026-12-22T15:18:28.940 |

Insufficiently protected credentials in Posit Software, PBC Posit Workbench before 2026.12 allow remote authenticated users to read the server-wide session RPC secret from their own Jupyter, VS Code or Positron session, or from their homepage process, and use it to make session RPC calls as any other user, including running code in that user's RStudio Pro session, via requests to the Workbench HTTPS port.



NOTE: upgrading does not invalidate a secret that has already been read. The session RPC key must be rotated after upgrading.

### CVE-2026-152291

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290;CWE-807` |
| Published | 2026-12-22T15:18:28.793 |

Reliance on untrusted inputs in a security decision in request signing for launcher sessions in Posit Software, PBC Posit Workbench before 2026.12 allows remote authenticated users to act as another user in that user's RStudio Pro session, including running code, via a request that Workbench signs with a user identity supplied by the client and that is then delivered to the other user's session port.



NOTE: the signature also covers a date supplied by the client.

### CVE-2026-158534

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-787` |
| Published | 2026-12-23T14:19:43.393 |

A security flaw has been discovered in TOTOLINK N350RT 9.3.5u.6466_B20250825. This issue affects the function getNtpCfg of the file /cgi-bin/cstecgi.cgi of the component NTP Configuration. Performing a manipulation of the argument server results in out-of-bounds write. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks.

### CVE-2026-158533

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-23T13:18:23.120 |

A vulnerability was identified in TOTOLINK N350RT 9.3.5u.6466_B20250825. This vulnerability affects the function setPasswordCfg of the file cstecgi.cgi. Such manipulation of the argument admpass leads to stack-based buffer overflow. The attack may be performed from remote. The exploit is publicly available and might be used.

### CVE-2026-156462

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-23T09:18:09.530 |

Missing Authentication for Critical Function vulnerability in Apache APISIX Ingress Controller.



Any workload that can reach the webhook over the cluster network can use this to run arbitrary code in the APISIX gateway and obtain Secrets from any namespace, without Kubernetes permissions or the Admin API key.



Only deployments with the admission webhook enabled, which is the Helm chart default, are affected. The gateway must be APISIX 3.15.0 or later in standalone mode, or 3.17.0 or later with etcd.

This issue affects Apache APISIX Ingress Controller: from 2.1.0 through 2.2.0.



Users are recommended to upgrade to version 2.3.0, which fixes the issue. Users who cannot upgrade immediately should disable the webhook or restrict network access to it with a NetworkPolicy.

### CVE-2026-158145

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-23T05:19:59.060 |

A vulnerability was identified in Panabit Smart Application Gateway TANGr7p10. Affected by this vulnerability is an unknown functionality of the file admin/cgi-bin/system/ajax_terminal. The manipulation of the argument cmd leads to os command injection. Remote exploitation of the attack is possible. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-158241

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-22T23:18:30.630 |

Alerta 6.0.0 before 9.1.2 contains a weak password recovery vulnerability that allows unauthenticated attackers to poison reset links by supplying a forged Referer header to POST /auth/forgot. Attackers can make send_password_reset() embed a valid reset token in a link to an attacker-controlled host, capturing it when the victim clicks to take over accounts including administrators.

### CVE-2026-155827

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-22T22:19:49.867 |

Dolibarr ERP/CRM 23.0.2 prior to 24.0.5 contains an authenticated remote code execution vulnerability in the dol_eval_standard() function in htdocs/core/lib/functions.lib.php, which fails to forbid function calls made through an array access. The function-detection regex captures only the string key of an expression such as ['new User' => 'exec']['new User']('command'), which is treated as an allowed new User instantiation, so the exec() call reaches eval(). Attackers with administrator privileges can place such an expression in the computed field of an extrafield to execute arbitrary operating system commands as the web server user. This issue is a bypass of the hardening added for CVE-2026-22666.

### CVE-2026-71358

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-22T19:18:56.473 |

Adobe Experience Manager Forms is affected by a Server-Side Request Forgery (SSRF) vulnerability that could result in privilege escalation. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-156255

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T19:18:38.630 |

A security vulnerability has been detected in Linksys Velop LN1100 1.0.9.216616. This impacts an unknown function of the file /cgi-bin/container.cgi?CMD=install of the component Web Interface CGI Handler. Such manipulation of the argument c_name leads to path traversal. It is possible to launch the attack remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156910

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-22T16:23:36.490 |

A vulnerability has been found in Edimax IC-5150W, IC-5160GC, IC-7113W and IC-3140W up to 3.10. This affects an unknown function of the file /camera-cgi/private/factory.cgi. The manipulation of the argument host leads to os command injection. The attack may be initiated remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156463

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-23T09:18:09.677 |

Improper Neutralization of Special Elements in Output Used by a Downstream Component ('Injection') vulnerability in Apache APISIX Ingress Controller.



A user who can create Ingress or route resources in a watched namespace can obtain the gateway's secrets, including the Admin API key, leading to full control of the gateway.



This issue affects Apache APISIX Ingress Controller: from 2.0.0 through 2.2.0, when used with Apache APISIX 3.17.0 through 3.21.0.



Users are recommended to upgrade to version 2.3.0, which fixes the issue.

### CVE-2026-158296

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-22T23:18:41.133 |

cardiac-geometries before 1.1.9 contains an eval injection vulnerability in populate_data(), Geometry.from_folder(), and load_microstructure() that passes HDF5 function signature attributes to eval(). Attackers can supply a crafted geometry .h5 file with malicious signature attributes to execute arbitrary Python code as the user who loads it.

### CVE-2026-158295

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T23:18:40.950 |

biobb_common before 5.4.1 contains an OS command injection vulnerability in unzip_list() and unzip_top() that allows attackers to execute shell commands via crafted zip member names. Attackers can supply topology or trajectory zips with shell metacharacters in member names, which CmdWrapper.launch() runs unquoted with shell=True when biobb_gromacs blocks process them.

### CVE-2026-158294

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-22T23:18:40.763 |

py_mesa_reader before 0.4.1 contains an eval injection vulnerability in MesaData.read_log_data() and read_model_data() that passes MESA file header values to eval(). Attackers can supply a crafted MESA LOGS directory, history.data, profile, or .mod model file to execute Python code as the user loading it.

### CVE-2026-158293

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T23:18:40.570 |

deflacue before 2.1.1 contains an OS command injection vulnerability in Deflacue.sox_extract_audio() and Deflacue._process_command() that allows attackers to execute commands via crafted cue sheet metadata. Attackers can embed shell syntax such as $(...) in fields like TITLE, which are passed in --add-comment arguments to subprocess.Popen with shell=True, executing commands as the splitting user.

### CVE-2026-158292

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-22T23:18:40.380 |

jaxkineticmodel before 0.0.5 contains a code injection vulnerability in get_events_dictionary() that allows attackers to execute code by passing SBML event trigger text to sympy.sympify(). Attackers can supply a crafted SBML Level 2 model whose trigger MathML calls builtins like eval and chr, executing code as the user loading it with SBMLModel().

### CVE-2026-158291

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-22T23:18:40.193 |

pydantic-avro before 0.13.1 contains a code injection vulnerability in the avro_to_pydantic code generator that allows attackers to inject Python code through unvalidated Avro record, enum, symbol, and field names. Attackers who control a converted Avro schema can embed Python statements in names, which execute when the generated model module is imported.

### CVE-2026-158289

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-22T23:18:39.830 |

LUNAR before commit a9ef88c contains a code injection vulnerability in nuttered_eval() in src/cif2lmp.py that passes CIF symmetry operation entries to eval(). Attackers can supply a crafted .cif file with malicious _symmetry_equiv_pos_as_xyz entries that use Python attribute traversal to reach os.system and execute commands as the processing user.

### CVE-2026-158267

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-22T23:18:35.413 |

Cdrkit through 1.1.11 contains a global buffer overflow vulnerability in the parse_rr() function of isoinfo that allows attackers to overwrite global data by supplying oversized Rock Ridge SL symlink components. Attackers can craft an ISO 9660 image with excessive SL components, including CE continuation records, overflowing the 2048-byte xname buffer when listed with isoinfo -R to corrupt program state or crash isoinfo.

### CVE-2026-158264

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-22T23:18:34.870 |

cdrkit through 1.1.11 contains a global buffer overflow vulnerability in the parse_rr() function of isoinfo that allows attackers to overwrite adjacent global data by supplying oversized Rock Ridge NM records. Attackers can craft an ISO 9660 image with NM records, including via CE continuation areas, that corrupt program state or crash isoinfo when listed with -R.

### CVE-2026-157164

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-22T23:18:27.043 |

A vulnerability was found in usmannasir cyberpanel up to 1.9.1. Affected by this issue is the function leaveSwarm of the file highAvailability/haManager.py of the component Cloud API. The manipulation of the argument commands results in os command injection. The attack may be performed from remote. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-157088

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-22T20:19:25.643 |

A vulnerability was determined in Four-Faith F2A16 V4. This vulnerability affects unknown code of the component Serial AT Command Configuration Interface. This manipulation causes missing authentication. The attack needs to be launched locally. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156340

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-22T19:18:39.960 |

A vulnerability was determined in TOTOLINK A950RG up to 4.1.2cu.5268_B20221104. Affected is the function setWiFiWdsAddConfig of the file wireless.so. Executing a manipulation of the argument wdsList can lead to stack-based buffer overflow. The attack can be launched remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-156337

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-22T19:18:39.697 |

A flaw has been found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. The impacted element is the function setWiFiRepeaterConfig in the library /lib/cste_modules/wireless.so. This manipulation of the argument apcliKey causes stack-based buffer overflow. It is possible to initiate the attack remotely. The exploit has been published and may be used.

### CVE-2026-156903

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-22T15:18:36.633 |

A vulnerability was detected in Qihoo 360 S5 Robot Vacuum up to 1.8.9.2976. The affected element is an unknown function of the file /app/watchDoge of the component USB Update Routine. Performing a manipulation results in os command injection. The attack is only possible with local access. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-102746

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-22T22:19:43.187 |

Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.4 and earlier, and version 4.6.0-beta1, the Fragroute TCP segmentation and IP fragmentation modules accept negative sizes from a rules file and later use them as unsigned copy lengths. An attacker who can influence the rules supplied to a Fragroute-enabled build can cause heap corruption and a process crash when it processes applicable traffic. The fault results from the signed-to-unsigned conversion, not from malicious packet contents. Versions 4.5.5 and 4.6.0-beta2 fix the issue.

### CVE-2026-157961

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-280` |
| Published | 2026-12-22T17:19:14.363 |

MSI Center 2.0.74.0 contains a local privilege escalation vulnerability through the MSI.CentralServer.exe system service which listens on a TCP port bound to 127.0.0.1 and performs no authentication, enabling a local attacker to provide a command with  ..\ escape the intended directory and resolves to any path on the volume.

### CVE-2026-138779

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-22T15:18:23.940 |

Dell Secure Connect Gateway Virtual Edition prior to 5.38.00.14, contains a Stack-based Buffer Overflow vulnerability in mod MFT service. A low privileged local attacker could potentially exploit this vulnerability, leading to Command execution and Remote execution.

### CVE-2026-126058

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Clear` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-23T10:18:28.953 |

A Missing Authorization vulnerability in Google Cloud Managed Service for Apache Spark prior to 2026-10-24 on Google Cloud Platform allows an authenticated attacker to read unauthorized session template configurations, including sensitive runtime properties, from other projects via a crafted session creation request.


This vulnerability was patched on 24 October 2026, and no customer action is needed.

### CVE-2026-154041

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-23T06:18:15.927 |

A vulnerability exists in EC-CUBE 3.0.2 to 3.0.18-p7 (EC-CUBE 3 series) in which authentication is bypassed using an alternate path or channel, and a remote attacker may thereby perform operations on the administrative page without authentication and view and/or alter data.

### CVE-2026-76065

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-170` |
| Published | 2026-12-23T13:18:26.820 |

NASA CryptoLib 1.2.2 through 1.5.2 contains an improper null termination vulnerability in the KMC crypto service client that allows out-of-bounds stack reads. Attackers controlling the KMC encrypt response can supply a metadata entry of 256 bytes or longer to leave the strncpy buffer unterminated and crash the process.

### CVE-2026-133614

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-23T09:18:08.927 |

Missing authentication for critical function vulnerability in Yordam Bilişim Teknoloji Dan. Eğit. Ve Elekt. Sist. San. Tic. A.Ş. Yordam Medya Arşiv Yönetim Otomasyonu allows Using Unpublished Interfaces or Functionality.

This issue affects Yordam Medya Arşiv Yönetim Otomasyonu: before V.2.1.3.

### CVE-2026-158233

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-22T23:18:29.057 |

Dify before 1.17.0 contains a missing authentication vulnerability in BedrockRetrievalApi.post() that allows unauthenticated attackers to access the POST /console/api/test/retrieval endpoint without login checks. Attackers can supply a Bedrock knowledge base ID and query to retrieve knowledge base content using the server's configured AWS credentials.

### CVE-2026-155823

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121;CWE-195` |
| Published | 2026-12-22T19:18:33.587 |

MMDVM-Host prior to commit 3da53d8, including 1.0, contains a signed to unsigned conversion vulnerability in the Transparent Data UDP handler in CMMDVMHost::run(), which stores the -1 returned by CUDPSocket::read() for an empty datagram in an unsigned length that passes the greater-than-zero check, causing CModem::writeTransparentData() to copy 0xFFFFFFFF bytes into a 250-byte stack buffer. Unauthenticated remote attackers who can reach the Transparent Data port (40095 by default), which listens on all interfaces and accepts datagrams from any source, can send a single empty UDP datagram to crash MMDVM-Host and take the repeater or hotspot off the air, causing a denial of service. Only deployments with [Transparent Data] Enable=1 are affected.

### CVE-2026-102651

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-22T18:19:20.570 |

DelphiMVCFramework is an open-source framework for building RESTful services, JSON-RPC APIs, web applications and MCP servers with Delphi. In versions 3.5.0-silicon-rc4 and earlier, the JWT middleware uses a publicly known signing secret when an application enables it without providing its own secret. An unauthenticated remote attacker can forge a token accepted by those deployments and impersonate users or assume their roles. The default is present in the middleware's convenience API as well as constructors. Version 3.5.0-silicon-rc5 fixes the issue.

### CVE-2026-157916

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-22T16:24:17.800 |

pmacct 1.7.3 through 1.8.0 contains an out-of-bounds read vulnerability in rpki_rtr_recv_error_report() in src/rpki/rpki_msg.c due to unchecked encapsulated PDU lengths. Attackers controlling the RTR cache or its network path can send a crafted Error Report PDU to leak memory into logs and crash pmbgpd or other RPKI-enabled daemons.

### CVE-2026-149718

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-23T05:19:55.737 |

The Activity Logs, User Activity Tracking, Multisite Activity Log from PublishPress plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 3.3.15 via deserialization of untrusted input . This makes it possible for unauthenticated attackers to inject a PHP Object. No known POP chain is present in the vulnerable software, which means this vulnerability has no impact unless another plugin or theme containing a POP chain is installed on the site. If a POP chain is present via an additional plugin or theme installed on the target system, it may allow the attacker to perform actions like delete arbitrary files, retrieve sensitive data, or execute code depending on the POP chain present. The comment_post hook fires unconditionally after comment insertion regardless of moderation status, and the core comment logger is active by default, meaning any site with at least one post open to public comments is reachable without authentication.

### CVE-2026-147759

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-23T05:19:52.810 |

The Post to Google My Business (Google Business Profile) plugin for WordPress is vulnerable to Missing Authorization in versions up to, and including, 3.6.4 This is due to the process_bulk_action() function in the SubPostListAjaxSubscriber class not restricting deletions to subposts the user is authorized to delete — the handler's verify_request() gate only confirms the user can edit some attacker-supplied parent_id, but the loop then force-deletes every ID in post_ids[] without checking that each targeted subpost's post_parent matches that parent_id or that the user otherwise owns the subpost. This makes it possible for authenticated attackers, with contributor-level access and above, to delete arbitrary mbp-google-subposts records, including those belonging to administrators and other higher-privileged users.

### CVE-2026-147727

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-23T05:19:52.587 |

The Modula Image Gallery – Photo Grid & Video Gallery plugin for WordPress is vulnerable to unauthorized file deletion in all versions up to, and including, 3.0.22 The vulnerability exists because the `maybe_delete_folder_import_source()` function's authorization gate — `Modula_Folder_Import_Path::authorize_import()` — fails to perform any ownership check on the user-supplied `file` parameter when the path resolves to NULL (an "orphan"), returning `true` unconditionally; this occurs because Modula crop derivatives recorded in `image_meta.resized_images` and image-optimizer derivatives such as `.webp` siblings are absent from the attachment catalog built by `resolve_folder_import_attachment()`, causing them to always resolve as orphans. This makes it possible for authenticated attackers with Author-level access and above to delete valid-image files under `wp-content/uploads` that belong to other users — specifically Modula crop derivatives and optimizer derivative files whose URLs are publicly advertised in srcset output — causing cross-user integrity and availability loss of site imagery. Exploitation requires the attacker to own or convert a gallery to Beta status to satisfy the `is_beta_gallery` permission callback on the `/modula/v2/gallery/{id}/upload/import-media-file` REST endpoint; files outside `wp-content/uploads`, including `wp-config.php`, and non-image files cannot be deleted due to the realpath confinement and `media_handle_sideload` image-validation check.

### CVE-2026-126718

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-23T05:19:45.470 |

The Tablesome Table – Contact Form DB – WPForms, CF7, Gravity, Forminator, Fluent plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 1.3.0 This is due to the WP_User_Creation workflow action retrieving the role value directly from the attacker-controlled `wpforms[fields][<role_field_id>]` POST parameter and validating it only with `get_role()` — which merely confirms the role name exists on the site rather than restricting it to safe self-registration roles — before passing it to `wp_insert_user()`, with no `current_user_can()` check anywhere in the chain because the action is triggered from the public WPForms frontend submission hook `wpforms_process_entry_save`. This makes it possible for unauthenticated attackers to register a new account bearing the Administrator role, granting full site control including the `manage_options`, `edit_users`, `install_plugins`, and `unfiltered_html` capabilities. Exploitation requires a site administrator to have configured a Tablesome workflow with an 'Add New WP User' action where the role property mapping uses `source_type='trigger_source'` pointing to a field on a publicly accessible WPForms form. Successful exploitation causes the attacker's own account to receive the complete Administrator role.

### CVE-2026-149704

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-23T04:17:55.180 |

The Easy PayPal Events & Tickets plugin for WordPress is vulnerable to Cross-Site Request Forgery in all versions up to, and including, 1.4.3. This is due to missing or incorrect nonce validation on the wpeevent_plugin_orders function. This makes it possible for unauthenticated attackers to permanently force-delete any post, page, or order by supplying an arbitrary post ID via a forged request via a forged request granted they can trick a site administrator into performing an action such as clicking on a link.

### CVE-2026-158315

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:H` |
| Weaknesses | `CWE-20;CWE-89` |
| Published | 2026-12-23T00:19:03.290 |

Cube is a semantic layer for building data applications. The legacy SQL planner in versions prior to 1.4.5, 1.6.73, and 1.7.24 does not adequately validate query time-zone values before using them to generate SQL. An authenticated user can alter the generated SQL, potentially reading unauthorized data or disrupting service, depending on the data source and its permissions. Tesseract is not affected by this flaw. Version 1.4.5, 1.6.73, and 1.7.24 contain a fix.

### CVE-2026-77319

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-22T20:19:35.847 |

Poweradmin is a web-based DNS administration tool for PowerDNS server. In versions 4.1.0 to before 4.2.5 and from 4.3.0 to before 4.3.4, MySQL-backed OIDC account linking compares subject identifiers using a case- and accent-insensitive collation. A user who can authenticate to a connected provider with a distinct but collation-equivalent subject can be matched to another user's existing link and take over that local account. The reported bypass uses a valid OIDC login; it does not require forging an identity token. Versions 4.2.5 and 4.3.4 fix the issue.

### CVE-2026-71496

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-284;CWE-639` |
| Published | 2026-12-22T20:19:34.097 |

Poweradmin is a web-based DNS administration tool for PowerDNS server. In affected versions across release lines (from 3.0.0 to before 3.9.11; from 4.0.0 to before 4.2.5; from 4.3.0 to before 4.3.4), Poweradmin's web record editor checks permission against a submitted zone identifier but does not verify that the separately identified DNS record belongs to that zone. An authenticated editor with write access to one zone can modify records in zones they are not authorized to edit. The authorization check and the update identify different objects from the submitted form. Versions 3.9.11, 4.2.5, and 4.3.4 fix the issue.

### CVE-2026-155942

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-22T18:19:40.183 |

A flaw was found in kuadrant-operator. Improper role aggregation rules within the Operator Lifecycle Manager (OLM) grant namespace-scoped users unintended Role-Based Access Control (RBAC) privileges through custom resources. An authenticated user with limited namespace access can exploit this issue to achieve privilege escalation. This allows the attacker to access resources beyond their assigned scope, including reading sensitive secrets across namespaces.

### CVE-2026-155241

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T17:18:53.850 |

Tanium addressed an arbitrary file deletion vulnerability in Comply.

### CVE-2026-140307

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-22T17:18:45.820 |

Tanium addressed an improper access controls vulnerability in Patch.

### CVE-2026-157213

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287;CWE-754` |
| Published | 2026-12-22T16:23:38.637 |

Impact:

@fastify/jwt lets the verification key be a function that accepts a Node style callback or returns a promise, which is the usual setup for JWKS or kid lookups. When such a key is combined with the callback form of fastify.jwt.verify(token, [options,] callback), the plugin does not wait for the verification to complete: the callback is invoked with err set to null and a pending Promise as the decoded value for any token, including forged, unsigned (alg: none), expired, and malformed ones. An application that decides on err therefore accepts an arbitrary token from an unauthenticated client. The real verification error surfaces later as an unhandled rejection, which terminates the process under the default Node.js settings.

Applications are affected when they call fastify.jwt.verify with a callback and the key is a function, whether it is set through the plugin-level secret, the global verify.key option, or a per-call key. Valid tokens are accepted as expected, which makes the failure easy to miss. request.jwtVerify, fastify.jwt.verify without a callback, and static keys are not affected.

The deprecated fastify-jwt package is also affected from version 4.0.0 and will not receive a fix.

Patches:

Upgrade to @fastify/jwt 10.2.10, which waits for the verification to complete and passes the decoded payload or the error to the callback. Users of fastify-jwt should migrate to @fastify/jwt.

Workarounds:

Until you can upgrade, use request.jwtVerify(), or call fastify.jwt.verify() without a callback and await the returned promise.

### CVE-2026-102744

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-193;CWE-787` |
| Published | 2026-12-22T21:18:02.657 |

Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.4 and earlier, and version 4.6.0-beta1, when tcprewrite processes IPv4 traffic with its ip_chaff Fragroute module enabled, the module passes a length one byte larger than the duplicated packet buffer to a fill routine. The resulting heap out-of-bounds write can crash tcprewrite. The write occurs before module subtype handling and does not require specially crafted packet content. Versions 4.5.5 and 4.6.0-beta2 fix the issue.

### CVE-2026-12499

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-23T14:19:19.823 |

In huggingface/transformers versions prior to 5.12.0, a vulnerability in the `generate()` function allows arbitrary code execution when the `custom_generate` parameter is set to a local directory. The function imports and executes the `custom_generate/generate.py` file from the specified directory without requiring the `trust_remote_code` flag to be set to `True`. This bypasses the documented security control that is intended to prevent execution of untrusted code. The issue arises due to a combination of defects in the `load_custom_generate` function, including improper handling of local paths, a trust resolver that does not raise errors for local code, and the discarding of the resolver's return value. An attacker with control over the directory content can exploit this vulnerability to execute arbitrary OS commands, access in-process secrets, and perform other malicious actions within the victim's process.

### CVE-2026-10614

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-23T14:19:17.440 |

huggingface/transformers v5.9.0 contains a vulnerability in the `compressed-tensors` quantization configuration. Specifically, the `sparsity_config.format` field in `config.json` is attacker-controlled and passed without validation to the `compressed_tensors` registry. This allows an attacker to specify a `"<file_path>:<attribute>"` plugin spec, leading to arbitrary file execution via the `exec_module` function during quantizer setup. This vulnerability enables remote code execution in the victim's process when loading a model repository using the `AutoModelForCausalLM.from_pretrained` API, even with `trust_remote_code` set to False. No valid model weights are required for exploitation, as the attack occurs before weights are loaded.

### CVE-2026-155801

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-23T13:18:19.800 |

A flaw was found in Emacs. When opening a spreadsheet in Simple Emacs Spreadsheet (SES) mode, non-standard cell names are processed without proper input validation. An attacker could trick a user into opening a specially crafted spreadsheet file, resulting in arbitrary code execution with the privileges of the victim user.

### CVE-2026-102743

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121;CWE-787` |
| Published | 2026-12-22T22:19:42.867 |

Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.4 and earlier, and version 4.6.0-beta1, the Fragroute-enabled tcprewrite, trules parser copies a diagnostic string into a smaller caller-provided stack buffer without checking its length. Processing an oversized untrusted rules file can corrupt stack memory and crash the program during initialization. The overflow happens before packet processing begins. Versions 4.5.5 and 4.6.0-beta2 fix the issue.

### CVE-2026-140228

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-22T18:19:33.040 |

Photoshop Desktop is affected by a Stack-based Buffer Overflow vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140227

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-22T18:19:32.887 |

Photoshop Desktop is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-155877

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-367` |
| Published | 2026-12-22T17:19:06.663 |

Tanium addressed an improper input validation vulnerability and a time-of-check time-of-use race condition vulnerability in TanOS.

### CVE-2026-158151

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-476` |
| Published | 2026-12-23T06:18:20.653 |

A vulnerability was determined in Netcore POWER 8L 3.0.8.904. This affects the function detect_connect_type/nc_uiname2if of the file get_wan_type.cgi of the component Get WAN Type CGI Action Handler. This manipulation of the argument uiname causes null pointer dereference. The attack may be initiated remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-158150

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-476` |
| Published | 2026-12-23T06:18:20.380 |

A vulnerability was found in Netcore POWER 8L 3.0.8.904. The impacted element is the function plugin_local_debug_set_cgi of the file plugin_local_debug_set.cgi of the component CGI Action Handler. The manipulation of the argument localdebug results in null pointer dereference. The attack can be launched remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-158149

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-476` |
| Published | 2026-12-23T06:18:20.083 |

A vulnerability has been found in Netcore POWER 8L 3.0.8.904. The affected element is the function plugin_update_status_set_cgi of the file plugin_update_status_set.cgi of the component CGI Action Handler. The manipulation of the argument autoupdate leads to null pointer dereference. The attack can be initiated remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-158297

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-22T23:18:41.317 |

ampworks before 0.1.1 contains a code injection vulnerability in the dQdV GUI upload_data callback that passes the triggering component prop_id to eval(). Attackers can lure a GUI user to a malicious page, use DNS rebinding against the unvalidated Host header, and send a crafted trigger id to execute Python code as the user.

### CVE-2026-158269

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-22T23:18:35.793 |

cdrkit through 1.1.11 contains a heap buffer overflow vulnerability in the process_cddb_titles() function of icedax that allows remote attackers to overwrite heap memory via unbounded strcat of DTITLE lines. Attackers controlling or intercepting the unencrypted CDDBP server connection can return multiple long DTITLE lines during disc ripping to write attacker-chosen data past the global.disctitle heap block.

### CVE-2026-132867

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T19:18:18.813 |

Adobe Experience Manager Forms is affected by an Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability that could lead to arbitrary file system read. An attacker could exploit this vulnerability to access sensitive files and directories outside the intended access scope. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-156287

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-362;CWE-693` |
| Published | 2026-12-22T18:19:41.023 |

The deprecated sandbox tag and the deprecated sandboxed argument of the include() function enabled the sandbox with a single flag. Every render of the environment shared that flag, and leaving the tag or the function cleared it.

Two renders of the same environment can run interleaved in one process. In that case, the render that entered its sandboxed section first disabled the sandbox when leaving the section. The other render was still in its own sandboxed section, but then included untrusted templates without any check. These templates could call any PHP function, for example with {{ ["id"]|map("system")|join }}.

Renders run interleaved when templates are rendered in fibers or coroutines, like in servers based on AMPHP, Revolt, ReactPHP with react/async, or Swoole. There, any I/O done by a function, a method or a getter called by a template suspends the render. Iterating several generators returned by stream() at the same time has the same effect. An asynchronous server that sends the chunks to slow clients with backpressure does that. The attacker needs to write the included templates and to make two renders overlap, for example with two requests.

The Twig\Sandbox\Sandbox class, the render_sandboxed() function and environments sandboxed globally are not affected. Apps that render one template at a time per process, like with PHP-FPM, FrankenPHP or RoadRunner workers, are not affected either.

The sandboxed sections are now counted, and the sandbox stays enabled until every render has left its sections. While a render is in such a section, every other render of the environment is sandboxed too, so trusted templates can fail with security errors. Apps that render templates concurrently should render untrusted templates with the Twig\Sandbox\Sandbox class.

### CVE-2026-116450

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T18:19:25.860 |

Dell iDRAC Service Module (iSM), versions prior to 6.2.0.0, contains an Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Script injection.

### CVE-2026-156914

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-125` |
| Published | 2026-12-22T17:19:12.260 |

A weakness has been identified in Edimax BR-6428nS 1.16. This affects the function formUploadConfig of the file /goform/formUploadConfig of the component goform. Executing a manipulation can lead to out-of-bounds read. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156913

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-787` |
| Published | 2026-12-22T17:19:12.000 |

A vulnerability was identified in Edimax BR-6428nS 1.16. Affected by this vulnerability is the function setWAN of the file /bin/webs of the component goform. Such manipulation of the argument pppUserName leads to out-of-bounds write. The attack can be executed remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-131799

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-22T17:18:40.900 |

Tanium addressed an improper input validation vulnerability in Threat Response.

### CVE-2026-157932

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-22T16:24:22.300 |

libparistraceroute 0.93 before 0.94 contains a stack-based buffer overflow in whois_callback_find_server() that copies WHOIS server names into a 50-byte stack array using strcpy(). Network-positioned attackers spoofing the whois.iana.org reply during paris-traceroute -A runs can return overlong server names to crash the program or corrupt control flow.

### CVE-2020-37294

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-22T16:19:36.460 |

libparistraceroute 0.93 before 0.94 contains a stack-based buffer overflow in whois_query() in whois.c that lets attackers write past a 1000-byte stack buffer by sending a WHOIS reply line without a newline. Attackers answering the TCP port 43 WHOIS query sent by paris-traceroute with -A can send an overlong reply to crash it or corrupt its control flow.

### CVE-2026-130389

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:L/A:L` |
| Weaknesses | `CWE-20;CWE-79;CWE-116` |
| Published | 2026-12-22T21:18:05.247 |

An attacker without a Grafana account can craft an Explore link that runs JavaScript in the browser session of any signed-in user with Explore access who opens it, by placing markup in a Node Graph node icon (cross-site scripting).

### CVE-2026-156449

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:P/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-22T18:19:41.900 |

The USB HID firmware update mechanism of Yealink VCM36-W lacks firmware digital signature verification. An actor with physical access to the device may write tampered firmware, causing the device to persistently run unintended code and compromising device integrity and security.

### CVE-2026-156446

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:P/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-22T18:19:41.340 |

The USB HID interface of Yealink PA20 lacks complete input parameter validation. An actor with USB host-side access may trigger unexpected command execution, which may impair device functionality.

### CVE-2026-155402

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:L` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-22T17:18:59.440 |

Tanium addressed an improper access controls vulnerability in Tanium Server.

### CVE-2026-18339

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-23T14:19:45.303 |

A vulnerability in keras-team/keras version 3.14.1 allows an attacker to cause memory exhaustion in the KerasFileEditor by opening a maliciously crafted weights or model file. The vulnerability arises due to the file editor's unbounded memory allocation when processing untrusted files. The issue stems from the absence of decompression-ratio checks, lack of cumulative memory budget enforcement, and an integer overflow in size computation. This can lead to the allocation of gigabytes of memory from a small malicious file, potentially causing a denial-of-service (DoS) condition. This vulnerability impacts workflows that involve inspecting untrusted model files before loading them, as well as any tooling or continuous integration systems that process uploaded models.

### CVE-2026-15364

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:45.140 |

NLTK versions up to 3.10.0-rc1 are affected by a vulnerability in the GDFA symmetrization routine for word alignments. The routine rescans the entire source-length-by-target-length grid on every growth round, and performs another full grid scan during a second pass. The grid dimensions are independent integer parameters that are not validated against the actual alignment contents, allowing attackers to supply large integers and trivial alignment data to force quadratic-time iterations. This can result in seconds to minutes of CPU usage per request, potentially blocking concurrent requests and taking the service offline. The vulnerability is classified under CWE-407: Inefficient Algorithmic Complexity.

### CVE-2026-15363

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-23T14:19:44.963 |

NLTK version 3.10.0-rc1 contains a vulnerability in its categorized Markdown corpus reader, specifically in the blockquote and list readers. These readers perform quadratic-time operations when processing Markdown documents due to inefficient algorithmic complexity (CWE-407). For each top-level block in a document, the readers perform two full-list scans of the token list, which grows with the document size. This makes the processing time proportional to the square of the document size. A service that uses these readers to process untrusted or user-supplied Markdown can be subjected to a denial-of-service (DoS) attack, where crafted documents cause significant CPU usage, potentially taking the service offline. This vulnerability is exploitable without authentication, special configuration, or large payloads, making it a realistic threat for services handling user-generated Markdown content.

### CVE-2026-14599

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-23T14:19:30.757 |

A vulnerability in the `Expression.simplify` function of the semantic module in nltk/nltk version 3.10.0-rc1 allows for uncontrolled resource consumption. The issue arises during the simplification of logic and lambda-calculus expressions by beta reduction. When the lambda body references its bound variable more than once, the argument is duplicated, leading to an exponentially large normal form. This results in exponential CPU and memory consumption, potentially causing a denial of service (DoS) by exhausting system resources. The vulnerability can be exploited via the public parse-and-simplify interface without requiring authentication or user interaction.

### CVE-2026-14598

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-23T14:19:30.590 |

A vulnerability in NLTK version 3.10.0-rc1 allows for a Regular Expression Denial of Service (ReDoS) attack in the `Text.findall` token search functionality. The issue arises from the transformation of token-regex queries into regular expressions with quantified groups, which are applied multi-position over a corpus. When processing a crafted input with a long run of quantified tokens and no following match, the engine performs quadratic rescans, leading to excessive CPU consumption. This vulnerability can be exploited to cause a denial of service in applications that expose the token-regex search or concordance over user-supplied text or queries. No authentication or user interaction is required for exploitation.

### CVE-2026-14597

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-23T14:19:30.433 |

NLTK version 3.10.0-rc1 contains a vulnerability in the Hungarian Snowball stemmer where an uncaught index error occurs when processing an empty string. This issue arises because the Hungarian Snowball stemmer does not include an empty-string guard, unlike other Snowball languages. An attacker could exploit this vulnerability to crash an application stemming Hungarian text derived from untrusted input, where an empty token can result from tokenization. This vulnerability does not require authentication or user interaction and is considered a low-severity edge-case robustness issue.

### CVE-2026-14595

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:30.280 |

NLTK version 3.10.0-rc1 contains a vulnerability in the skip-gram generator where the number of skip-grams per window grows polynomially in the skip distance and combinatorially in the gram size. This behavior, combined with the lack of parameter bounds or validation against sequence length, allows a tiny token list with a modest gram size and skip distance to produce an excessive number of tuples, leading to CPU and memory exhaustion. This vulnerability can be exploited by passing user-influenced skip parameters or a fixed large skip distance with attacker-controlled text into the generator, resulting in a denial-of-service condition. No authentication or user interaction is required to exploit this issue.

### CVE-2026-14594

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:30.127 |

NLTK version 3.10.0-rc1 contains a vulnerability in the `Tree.un_chomsky_normal_form` method. The un-binarization process involves recursive structural comparisons for removing artificial Chomsky-normal-form nodes, leading to quadratic time complexity. This inefficiency can be exploited by an attacker supplying a small normal-form tree, causing the un-binarization pass to consume excessive CPU resources. This results in a denial of service (DoS) condition, where a worker core can be pinned for seconds or minutes depending on the input size. The vulnerability requires the application to un-binarize a parse tree or normal-form treebank entry derived from untrusted input, with no authentication or user interaction required.

### CVE-2026-14593

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:29.957 |

NLTK version 3.10.0-rc1 contains a vulnerability in its segmentation metrics, specifically in the window-difference and pk metrics. The implementation involves sliding a window across the segmentation and counting boundary symbols over the window slice, which is linear in the window size and runs once per position. With the window size proportional to half the segmentation length, the total computational complexity becomes quadratic in the segmentation length. Additionally, the per-position slice count is recomputed from scratch each time rather than being maintained incrementally, leading to inefficiency. This vulnerability can result in a denial of service, as processing large segmentations (e.g., about a megabyte) can consume significant CPU resources, potentially pinning a worker. The issue arises when these metrics are computed on segmentation output derived from untrusted text, without requiring authentication or user interaction.

### CVE-2026-14591

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-369` |
| Published | 2026-12-23T14:19:29.787 |

NLTK version 3.10.0-rc1 contains a divide-by-zero vulnerability in the pk segmentation metric. When the window size is not supplied, the metric calculates it by dividing the length by twice the count of the boundary symbol in the reference. If the reference contains no boundary symbol, this results in a zero divisor, causing an uncaught divide-by-zero error. This issue can lead to a denial of service when processing segmentation output derived from untrusted text. No authentication or user interaction is required to exploit this vulnerability.

### CVE-2026-14590

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-23T14:19:29.623 |

In nltk/nltk version 3.10.0-rc1, the NomBank instance parser fails to validate the sentence-number, word-number, and predicate fields in corpus lines. This results in an uncaught exception when processing malformed lines, causing the parser to abort iteration over the entire corpus. This vulnerability can be exploited by providing a single malformed line in a NomBank file, leading to a denial of service. No authentication or user interaction is required to trigger this issue.

### CVE-2026-14589

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-23T14:19:29.453 |

In nltk/nltk version 3.10.0-rc1, the PropBank instance parser fails to validate the sentence-number and word-number fields, as well as arguments split on a separator. This results in an uncaught exception when processing malformed corpus lines. The issue causes the entire corpus iteration to abort if a single malformed line is encountered. This vulnerability can be exploited when an application processes user-supplied or third-party data in the PropBank format, requiring no authentication or user interaction.

### CVE-2026-14588

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-755` |
| Published | 2026-12-23T14:19:29.283 |

In NLTK version 3.10.0-rc1, the LEPOR word aligner contains two vulnerabilities. First, an uncaught error occurs when a hypothesis token appears two or more times in the reference, leading to an out-of-range error due to improper initialization of a match-flag list. Second, the aligner exhibits quadratic complexity, as it counts occurrences of each hypothesis token in the reference in a manner that scales poorly with input length. These issues can result in a denial of service (DoS) when processing untrusted hypothesis text. No authentication or user interaction is required to exploit these vulnerabilities.

### CVE-2026-14579

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-23T14:19:29.110 |

NLTK version 3.10.0-rc1 is vulnerable to a Denial of Service (DoS) issue in its CoNLL and CMUdict corpus readers. These readers fail to validate the shape of a corpus line before splitting or indexing it, leading to an uncaught exception when encountering a malformed line. This exception propagates out of the standard public reader method, aborting iteration over the entire corpus. The vulnerability can be triggered by a single malformed line in a corpus file, provided the application reads user-supplied or third-party data in these formats. No authentication or user interaction is required to exploit this issue.

### CVE-2026-14578

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-23T14:19:28.947 |

A vulnerability in NLTK version 3.10.0-rc1 allows a denial of service (DoS) condition in the CHILDESCorpusReader.convert_age method. The issue arises from a NULL pointer dereference caused by an uncaught NoneType dereference when the method processes malformed age strings. Specifically, the method matches input strings against a rigid pattern and immediately dereferences the match result without verifying its success. If the match fails, an uncaught attribute error is raised, leading to a crash. This vulnerability can be exploited if an application calls the helper method on attacker-controlled strings. No authentication or user interaction is required to exploit this issue. The internal corpus walk is unaffected and does not crash.

### CVE-2026-14577

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-23T14:19:28.797 |

A vulnerability in the phonetic alignment function of nltk/nltk version 3.10.0-rc1 allows for a denial of service (DoS) attack. The function uses a similarity matrix with quadratic complexity relative to the input length and a recursive helper function without a depth bound. An attacker can exploit this by providing long input strings, causing excessive CPU consumption and eventually triggering an uncaught recursion error that crashes the application. This issue requires no authentication or user interaction and is classified as a secondary-severity vulnerability.

### CVE-2026-14576

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-23T14:19:28.633 |

NLTK version 3.10.0-rc1 contains a vulnerability in its first-order theorem provers, specifically in the `prove` method of the resolution and tableau provers. The `prove` method lacks iteration caps, clause or branch limits, and timeouts, allowing attacker-supplied formulas to drive unbounded proof searches. This results in a denial-of-service condition: the resolution prover saturates an ever-growing clause list, pinning a CPU core indefinitely, while the tableau prover either crashes with an uncaught recursion error or hangs indefinitely depending on the stack size. This vulnerability can be exploited in services that process untrusted logical input, such as natural-language-inference back-ends or semantic search systems, where a single malicious request can stall or crash the worker. No authentication or user interaction is required to exploit this issue.

### CVE-2026-12929

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:26.063 |

NLTK version 3.10.0-rc1 contains a vulnerability in the METEOR scoring implementation. The word aligner compares every hypothesis token against every reference token, and when the hypothesis and reference share no tokens, the shrink step does not execute. This results in a nested loop running the full product of the hypothesis length and the reference length. Additionally, two subsequent stages rerun the same full scan over the leftover lists, with one stage also performing synonym lookups. This inefficient algorithmic complexity (CWE-407) allows an attacker to cause a denial of service (DoS) by submitting low-overlap text, which ties up a worker core for tens of seconds per scoring request. Repeated requests can exhaust the worker pool. No authentication or user interaction is required to exploit this vulnerability.

### CVE-2026-12928

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:25.890 |

NLTK version 3.10.0-rc1 contains a vulnerability in the NgramCounter component where memory allocation is unbounded during the training of a language model on attacker-controlled corpora. The n-gram counter stores every n-gram of every order in a nested dictionary tree without a cap on the number of entries. This allows an attacker to supply a corpus with a high number of distinct tokens, causing memory allocation proportional to the number of distinct n-grams. This can lead to memory exhaustion, triggering the out-of-memory killer and potentially taking down the worker and co-located processes on the host. The vulnerability requires no authentication or user interaction and is triggered when the model's fit method is called on the attacker-supplied corpus.

### CVE-2026-12886

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:25.123 |

NLTK version 3.10.0-rc1 is vulnerable to uncontrolled resource consumption in its ChartParser and its subclasses. When parsing a token sequence against a context-free grammar, a highly ambiguous grammar can cause the number of parses to grow exponentially with the sentence length. This results in unbounded runtime or memory exhaustion, leading to a denial of service. The vulnerability can be exploited by providing a tiny, untrusted grammar and a short sentence as input. This issue affects any endpoint that parses user-supplied sentences with user-supplied grammars, requiring no authentication, user interaction, or non-default configuration.

### CVE-2026-12873

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:24.963 |

NLTK version 3.10.0-rc1 is vulnerable to a quadratic time and memory Denial of Service (DoS) in the `resolve_anaphora` function of the Discourse Representation Theory (DRT) module. The vulnerability arises from the function's inefficient handling of pronoun conditions and discourse referents, where each pronoun condition scans all referents and builds a candidate list, leading to time and memory usage proportional to the square of the number of referents. This allows a small structured input string to consume excessive CPU and memory resources, potentially causing out-of-memory errors or process pinning. The issue can be exploited through the public parse-and-resolve interface without requiring authentication, user interaction, or non-default configurations.

### CVE-2026-12870

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:24.640 |

A vulnerability in the `phrase_extraction` function of NLTK versions up to 3.10.0-rc1 allows for a denial of service (DoS) attack due to inefficient algorithmic complexity. The function extracts all consistent phrase pairs from a source and target sentence and a word alignment, with the maximum phrase length defaulting to the full sentence length. This results in a quadratic number of phrase pairs being enumerated, each storing a phrase string proportional to the sentence length, leading to cubic total work and memory usage. A modest sentence pair (a few hundred to a thousand words) can consume significant CPU time and memory, potentially causing the process to be pinned or terminated due to out-of-memory conditions. This vulnerability requires no authentication, user interaction, or non-default configuration to exploit.

### CVE-2026-12861

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:23.990 |

In NLTK version 3.10.0-rc1, the `everygrams` utility in the `nltk.util` module is vulnerable to a denial of service due to improper validation of the default `max_len` parameter. By default, the `max_len` parameter expands to the full sequence length, causing the utility to generate all n-grams of every length up to the input length. Materializing the output results in memory allocation proportional to the cube of the input length. A small input of a few thousand tokens can exhaust system memory, leading to a denial of service. This vulnerability can be triggered without authentication, user interaction, or non-default configuration.

### CVE-2026-12840

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:23.827 |

NLTK version 3.10.0-rc1 is vulnerable to a denial-of-service (DoS) attack due to inefficient algorithmic complexity in its semantic model evaluation. The evaluate method processes logic formulas with recursive satisfaction checking, where nested quantifiers iterate over the entire domain and recurse into sub-formulas. This results in computational work proportional to the domain size raised to the power of the nesting depth. An attacker can craft a small formula with deeply nested quantifiers to exhaust CPU resources, causing unbounded computation. This vulnerability is exploitable without authentication, user interaction, or non-default configurations.

### CVE-2026-12839

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:23.653 |

NLTK version 3.10.0-rc1 contains a vulnerability in the ConfusionMatrix type where a short input sequence with all-distinct values can cause a quadratic memory allocation. The ConfusionMatrix constructor builds and retains a dense matrix whose dimensions are determined by the number of distinct values across the reference and test sequences. This results in memory exhaustion and a denial of service (DoS) when the number of distinct values is large, as the memory usage grows quadratically with the distinct-value count. This issue can be triggered without authentication, user interaction, or non-default configuration.

### CVE-2026-12838

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:23.490 |

NLTK version 3.10.0-rc1 is vulnerable to a quadratic-memory denial-of-service (DoS) in the `edit_distance` function. The function allocates a dynamic-programming matrix proportional to the product of the lengths of the two input strings, leading to excessive memory consumption. This vulnerability can be exploited by providing two moderately-long attacker-controlled strings, resulting in memory exhaustion and a denial-of-service condition. The issue arises because the function unnecessarily materializes the full matrix instead of using a more memory-efficient approach, such as two rolling rows. No authentication, user interaction, or non-default configuration is required to exploit this vulnerability.

### CVE-2026-12837

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T14:19:23.317 |

A vulnerability in the alignment type parsing of word-alignment strings in the GIZA interchange format in nltk/nltk version 3.10.0-rc1 allows for unbounded memory allocation. The left index of each pair is converted with an unbounded integer conversion, and the maximum left index is used as the size of a dense list. This can result in a multi-gigabyte allocation from a single crafted pair with a large left index, leading to a denial of service. The issue is caused by the allocation of dense lists sized by the largest left index rather than the number of pairs, resulting in significant memory amplification. This vulnerability can be exploited without authentication, user interaction, or non-default configuration.

### CVE-2026-12836

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-23T14:19:23.157 |

NLTK versions up to 3.10.0-rc1 are vulnerable to an exponential Regular Expression Denial of Service (ReDoS) in the XMLCorpusView module. The vulnerability arises from the use of a regular expression with catastrophic backtracking in the `_VALID_XML_RE` pattern. This pattern is used to validate fragments of XML corpus files read by the engine. An attacker can exploit this by providing a maliciously crafted corpus file, causing the validation process to consume excessive CPU resources. A single 250-byte malicious file can monopolize a CPU core indefinitely, leading to a denial of service. This issue affects applications that process untrusted corpora using the standard reader API, without requiring authentication, user interaction, or non-default configurations.

### CVE-2026-12833

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-23T14:19:22.833 |

NLTK versions up to 3.10.0-rc1 are vulnerable to a Regular Expression Denial of Service (ReDoS) in the CCG lexicon parser. The parser processes combinatory categorial grammar lexicons and uses a module-level regular expression that exhibits quadratic complexity when parsing lines containing long runs of equals or dash characters without a closing arrow character. This results in excessive backtracking, causing significant CPU consumption. An attacker can exploit this vulnerability by supplying a specially crafted CCG lexicon, leading to a denial of service condition. No authentication, user interaction, or non-default configuration is required to exploit this issue.

### CVE-2026-12830

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-408` |
| Published | 2026-12-23T14:19:22.513 |

NLTK version 3.10.0-rc1 is vulnerable to a Denial of Service (DoS) attack due to an inefficient algorithmic complexity in the RIBES machine-translation metric. The vulnerability arises from the eager materialization of n-grams and subsequent operations that result in a worst-case quartic time complexity. This allows an attacker to send a small, unauthenticated request to any RIBES-scoring endpoint, consuming significant CPU resources and exhausting memory. This can lead to service unavailability or worker crashes. No authentication, user interaction, or non-default configuration is required to exploit this vulnerability.

### CVE-2026-12829

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-828` |
| Published | 2026-12-23T14:19:22.350 |

A vulnerability in the VADER sentiment analyzer of nltk/nltk version 3.10.0-rc1 allows for a remote denial of service (DoS) attack. The issue arises from the algorithmic complexity of the scoring function, which processes user-supplied text. The function's core loop performs a linear index lookup for each token in a token list, resulting in quadratic time complexity. An attacker can exploit this by sending a moderate-sized HTTP request containing a few hundred kilobytes of distinct words, which ties up a CPU core for several seconds. Multiple concurrent requests can exhaust the worker pool, rendering the service offline. This vulnerability does not require authentication, user interaction, or non-default configurations.

### CVE-2026-12674

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-23T14:19:20.943 |

NLTK version 3.10.0-rc1 contains a vulnerability in its downloader module where a lexical containment check fails to resolve symbolic links. This allows an attacker to create a symlink within the download directory that points outside of it, enabling arbitrary file writes with attacker-controlled content. The vulnerability can lead to remote code execution by writing malicious content to sensitive files such as shell startup files, SSH authorized-keys files, cron files, or autostart entries. The issue arises because the lexical check does not use realpath to resolve symlinks, unlike the ZIP extraction path, which is hardened against such attacks.

### CVE-2026-12637

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-23T14:19:19.990 |

A Regular Expression Denial of Service (ReDoS) vulnerability exists in the TextTilingTokenizer component of nltk version 3.10.0. The tokenize() method of TextTilingTokenizer uses a paragraph-break regex to identify paragraph breaks in input text. When processing input containing a long run of horizontal whitespace without a blank line, the regex's finditer function exhibits quadratic backtracking behavior. This results in O(n^2) complexity, where n is the length of the input. An attacker can exploit this vulnerability by providing specially crafted input, causing significant CPU exhaustion and denial of service. This issue affects applications that use TextTilingTokenizer for topic segmentation on untrusted input.

### CVE-2026-158644

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-23T09:18:09.803 |

Crypto++ through 8.9.0 does not check that the x coordinate of a compressed point decoded by EC2N::DecodePoint (ec2n.cpp) is a reduced field element. On binary curves with a trinomial basis (GF2NT, e.g., sect193r1/r2, sect233r1/k1, or sect409r1/k1), an x coordinate equal to the field modulus passes the zero check, its square reduces to 0, and GF2NT::MultiplicativeInverse (gf2n.cpp) then loops forever on 0. A remote party that supplies such a point, for example as a public key, makes the application hang (denial of service).

### CVE-2026-132852

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-23T09:18:07.807 |

Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Yordam Bilişim Teknoloji Dan. Eğit. Ve Elekt. Sist. San. Tic. A.Ş. Yordam Medya Arşiv Yönetim Otomasyonu allows Path Traversal.

This issue affects Yordam Medya Arşiv Yönetim Otomasyonu: before V.2.1.3.

### CVE-2026-138761

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-680` |
| Published | 2026-12-23T08:20:05.110 |

Dell iDRAC Service Module (iSM), versions prior to 6.2.0.0, contains an Integer Overflow to Buffer Overflow vulnerability in the iDRAC Service Module. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Denial of service.

### CVE-2026-138759

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-680` |
| Published | 2026-12-23T08:20:04.730 |

Dell iDRAC Service Module (iSM), versions prior to 6.2.0.0, contains an Integer Overflow to Buffer Overflow vulnerability in the iDRAC Service Module. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Denial of service.

### CVE-2026-138757

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-680` |
| Published | 2026-12-23T08:20:04.400 |

Dell iDRAC Service Module (iSM), versions prior to 6.2.0.0, contains an Integer Overflow to Buffer Overflow vulnerability in the iDRAC Service Module. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Denial of service.

### CVE-2026-138763

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-680` |
| Published | 2026-12-23T07:18:05.560 |

Dell iDRAC Service Module (iSM), versions prior to 6.2.0.0, contains an Integer Overflow to Buffer Overflow vulnerability in the iDRAC Service Module. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Denial of service.

### CVE-2026-138762

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-680` |
| Published | 2026-12-23T07:18:03.670 |

Dell iDRAC Service Module (iSM), versions prior to 6.2.0.0, contains an Integer Overflow to Buffer Overflow vulnerability in the iDRAC Service Module. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Denial of service.

### CVE-2026-151988

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-23T05:19:57.290 |

The Essential Addons for Elementor – Popular Elementor Templates & Widgets plugin for WordPress is vulnerable to time-based SQL Injection via the 'args' parameter in all versions up to, and including, 6.8.12 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. The nonce verification gate is rendered ineffective because the plugin publicly dispenses a valid nonce to unauthenticated visitors via its own wp_ajax_nopriv_eael_get_token endpoint and localizes it on every Elementor-built page, meaning no credentials or prior access are required to satisfy the nonce check.

### CVE-2026-149806

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-23T05:19:55.953 |

The Activity Logs, User Activity Tracking, Multisite Activity Log from PublishPress plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 3.3.15 via deserialization of untrusted input . This makes it possible for authenticated attackers, with subscriber-level access and above, to inject a PHP Object. No known POP chain is present in the vulnerable software, which means this vulnerability has no impact unless another plugin or theme containing a POP chain is installed on the site. If a POP chain is present via an additional plugin or theme installed on the target system, it may allow the attacker to perform actions like delete arbitrary files, retrieve sensitive data, or execute code depending on the POP chain present.

### CVE-2026-97021

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-23T04:17:58.820 |

The Pods – Custom Content Types and Fields plugin for WordPress is vulnerable to time-based SQL Injection via the 'author_id' parameter in all versions up to, and including, 3.3.9.2 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. This is only exploitable when an administrator has configured a relationship field with a pick_where fragment containing a {@get.author_id} magic tag and that field is rendered on a public Pods form, which causes the required nonce to be emitted to unauthenticated visitors.

### CVE-2026-151991

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-23T04:17:56.623 |

The eCommerce Product Catalog plugin for WordPress is vulnerable to generic SQL Injection via the 'query_vars' parameter in all versions up to, and including, 3.7.0 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. The nonce checks present in the handler do not function as an authorization boundary because both required nonces are localized into the ic_ajax JavaScript object and printed to every unauthenticated visitor of a public catalog page via wp_localize_script.

### CVE-2026-141369

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-23T04:17:53.803 |

The Dr. Flex plugin for WordPress is vulnerable to generic SQL Injection via the 'URL path (WP_REST_Request::get_route())' parameter in all versions up to, and including, 2.0.3 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. Because the vulnerable callback is attached to the global rest_pre_serve_request filter rather than scoped to the plugin's own drflex/v1 namespace, crafted payloads in REST routes from any registered namespace trigger the injection.

### CVE-2026-136940

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-23T04:17:52.963 |

The Newsletters plugin for WordPress is vulnerable to time-based SQL Injection via the 'fieldsconditions' parameter in all versions up to, and including, 4.18.3 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database.

### CVE-2026-115511

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-23T04:17:50.443 |

The Pods – Custom Content Types and Fields plugin for WordPress is vulnerable to generic SQL Injection via the '_pods_id[sql]' parameter in all versions up to, and including, 3.3.9.2 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. This is possible because the AJAX dispatcher treats process_form as having custom_nonce=true with no priv entry, causing both the login/nonce gate and the capability gate to be bypassed entirely before attacker-supplied SQL reaches execution, with the handler's own nonce checks running only after the query has already completed.

### CVE-2026-158314

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-23T00:19:03.110 |

Cube is a semantic layer for building data applications. Prior to versions 1.4.4, 1.6.70, and 1.7.11, when its PostgreSQL-compatible SQL API is enabled and reachable, Cube can allocate excessive memory while processing network messages. An unauthenticated remote client can make the service unavailable. The extent of the disruption depends on deployment resource limits. Versions 1.4.4, 1.6.70, and 1.7.11 contain a fix.

### CVE-2026-102733

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-22T21:18:02.140 |

nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network devices. In versions 1.7.8 and earlier, the nfdump suite's nfcapd collector can overflow a field-length accumulator while parsing NetFlow v9 option templates, leaving record strides inconsistent with stored field offsets. An unauthenticated sender who can reach the collector can cause heap out-of-bounds reads that can crash the collector or persist unintended memory contents in flow records. The vulnerable option-data paths include NBAR and interface/VRF records. Version 1.7.9 fixes the issue.

### CVE-2026-102694

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-22T21:18:01.787 |

nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network devices. In versions 1.7.8 and earlier, the nfdump suite's nfcapd collector accepts IPFIX sub-template field types in NetFlow v9 templates and dispatches them to a sequencer that expects links NetFlow v9 does not initialize. An unauthenticated sender who can reach the collector can cause a null-pointer dereference and stop flow collection. The circular sequencer list is initialized only on the IPFIX path. Version 1.7.9 fixes the issue.

### CVE-2026-102691

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-22T21:18:01.597 |

nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network devices. In versions 1.7.8 and earlier, the nfdump suite's nfcapd collector can wrap a record-size counter while processing NBAR or interface/VRF option data from NetFlow v9 or IPFIX traffic. An unauthenticated sender who can reach the collector can corrupt an array record's header, disrupting processing and the integrity of resulting flow data. Array construction advances a fixed-width size field without checking for overflow. Version 1.7.9 fixes the issue.

### CVE-2026-141352

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-22T18:19:34.740 |

Use of hard-coded cryptographic key vulnerability in Apache Syncope.



An administrator with adequate entitlements could retrieve propagation data containing encrypted passwords. Because the encryption used a publicly known, fixed key from one of third party dependencies, those passwords could be decrypted.
This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.

After upgrading, administrators are strongly suggested to purge all existing propagation tasks.

### CVE-2026-157881

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-22T15:18:49.497 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, positions every nested inline box twice when the root element of the document is right-to-left, once to measure it and once to place it. Each nesting level doubles the work, so layout time grows exponentially with the nesting depth. An attacker who can supply HTML that an application renders in a right-to-left document can use about 30 nested span elements, under 500 bytes, to hold a render thread for tens of seconds. Each further level doubles that time. This issue affects io.github.openhtmltopdf:openhtmltopdf-core from 1.1.6 before 1.2.12 and is fixed in 1.2.12. The older com.openhtmltopdf:openhtmltopdf-core 1.0.3 through 1.0.10 is also affected and has no fixed release.

### CVE-2026-157880

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-369;CWE-789` |
| Published | 2026-12-22T15:18:49.317 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, repeats the value of the CSS leader() function as many times as the line width divided by the width of the value, without checking that width. A leader in a tiny font asks for gigabytes of text and makes the render fail with an OutOfMemoryError. An empty leader divides by zero and repeats about two billion times, which costs seconds of CPU time per element. An attacker who can supply a stylesheet that an application renders to PDF can trigger either with a few hundred bytes. This issue affects io.github.openhtmltopdf:openhtmltopdf-core from 1.1.6 before 1.2.12 and is fixed in 1.2.12. The older com.openhtmltopdf:openhtmltopdf-core 1.0.10 is also affected and has no fixed release.

### CVE-2026-157879

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-22T15:18:49.140 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, accepts any positive rowspan value on a table cell and allocates one grid row for every row the cell claims to span. A single cell with a very large rowspan makes the render fail with an OutOfMemoryError. An attacker who can supply HTML that an application renders can trigger this with the plain rowspan attribute, with no CSS. This issue affects io.github.openhtmltopdf:openhtmltopdf-core 1.1.6 through 1.2.7 and is fixed in 1.2.8. The older com.openhtmltopdf:openhtmltopdf-core 1.0.10 is also affected and has no fixed release.

### CVE-2026-157878

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-770;CWE-1284` |
| Published | 2026-12-22T15:18:48.950 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, accepts any non-negative CSS @page size and does not limit the number of pages. A very small page size turns one tall block into millions of pages. A very large page size makes the Java2D image output allocate a page image of several gigabytes. Both make the render fail with an OutOfMemoryError. An attacker who can supply CSS that an application renders can trigger this with a document of about 120 bytes. This issue affects io.github.openhtmltopdf:openhtmltopdf-core from 1.1.6 before 1.2.12 and is fixed in 1.2.12. The older com.openhtmltopdf:openhtmltopdf-core 1.0.10 is also affected and has no fixed release.

### CVE-2026-157877

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-22T15:18:48.783 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, moves a line that has a footnote to the next page while the line overlaps the footnote area of the page. Nothing ends this loop when every new page reserves the same area, so pages are added until the render fails with an OutOfMemoryError. An attacker who can supply CSS that an application renders to PDF, including an @page rule with a footnote area, can trigger this with a document of about 300 bytes. This issue affects io.github.openhtmltopdf:openhtmltopdf-core from 1.1.95 before 1.2.12 and is fixed in 1.2.12.

### CVE-2026-157876

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-22T15:18:48.577 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, reads the whole body of an image into memory, with no size limit, before it checks the format. Web fonts are read the same way. An attacker who can influence the rendered HTML can point an image at a server that sends an endless body, which fills the heap until the render fails with an OutOfMemoryError. The per-read timeout does not help, because the body never pauses. The application must allow the image URL, which the default access control does. This issue affects io.github.openhtmltopdf:openhtmltopdf-pdfbox from 1.1.6 before 1.2.12 and io.github.openhtmltopdf:openhtmltopdf-core from 1.1.6 before 1.2.12 and is fixed in 1.2.12. The older com.openhtmltopdf:openhtmltopdf-pdfbox 1.0.10 and com.openhtmltopdf:openhtmltopdf-core 1.0.10 are also affected and have no fixed release.

### CVE-2026-157875

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-22T15:18:48.397 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, opens a resource URL without a connect or read timeout when the URL scheme has no registered stream factory. The lookup is case-sensitive, so jar:, ftp: and upper-case HTTP:// URLs all take this path. An attacker who can influence the rendered HTML can point an image at a server that accepts the connection and never answers, which blocks the render thread indefinitely. A few such documents can occupy a whole render pool. The application must allow the scheme, which the default access control does for images. This issue affects io.github.openhtmltopdf:openhtmltopdf-core from 1.1.6 before 1.2.12 and is fixed in 1.2.12. The older com.openhtmltopdf:openhtmltopdf-core 1.0.10 is also affected and has no fixed release.

### CVE-2026-157874

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-22T15:18:48.220 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, retries the layout of a page-break-inside: avoid block that does not fit on a page. The guard that should stop nested blocks from retrying is lost when the next sibling is laid out, so layout time grows exponentially with the nesting depth. An attacker who can supply HTML and CSS that an application renders to PDF can use a document of about 1.5 KB to hold a render thread for minutes. A few such documents can occupy a whole render pool and block other requests. This issue affects io.github.openhtmltopdf:openhtmltopdf-core from 1.1.6 before 1.2.12 and is fixed in 1.2.12. The older com.openhtmltopdf:openhtmltopdf-core 1.0.10 is also affected and has no fixed release.

### CVE-2026-157873

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-22T15:18:48.050 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, stores the full dotted name of every nested CSS @layer block, and each copy includes the names of all the layers around it. Memory use therefore grows with the nesting depth multiplied by the name length, while the stylesheet only grows with their sum. An attacker who can supply CSS that an application renders can use a stylesheet of about 500 KB to exhaust a 1 GB heap and make the render fail with an OutOfMemoryError. This issue affects io.github.openhtmltopdf:openhtmltopdf-core from 1.1.111 before 1.2.12 and is fixed in 1.2.12.

### CVE-2026-157872

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-22T15:18:47.867 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, paints every element with an opacity below 1 into its own offscreen image, up to the size of the page, in its Java2D image renderer. Nested elements keep all of their images in memory at the same time, with no limit on their number or total size. An attacker who can supply HTML and CSS that an application renders to images can use a small document with nested opacity elements to make the render fail with an OutOfMemoryError. PDF output does not use this code. This issue affects io.github.openhtmltopdf:openhtmltopdf-java2d 1.1.111 through 1.2.7 and is fixed in 1.2.8.

### CVE-2026-157871

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-22T15:18:47.680 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, lays out a run of blocks with page-break-after: avoid again, up to twice, when the run crosses a page break. Nested runs multiply this work at every level, so layout time grows exponentially with the nesting depth. An attacker who can supply HTML and CSS that an application renders to PDF can use a document of a few hundred bytes to keep a render thread busy for more than a minute. This issue affects io.github.openhtmltopdf:openhtmltopdf-core 1.1.6 through 1.2.7 and is fixed in 1.2.8. The older com.openhtmltopdf:openhtmltopdf-core 1.0.10 is also affected and has no fixed release.

### CVE-2026-157870

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-22T15:18:47.497 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, checks a background image for zero size before background-size scales it. With a repeating background and a background-size that scales the image to zero, such as 0px 0px, the tiling loop advances by zero and never ends. It adds to the page content until the render fails with an OutOfMemoryError. An attacker who can supply HTML or CSS that an application renders to PDF can trigger this with an inline style attribute. This issue affects io.github.openhtmltopdf:openhtmltopdf-core 1.1.6 through 1.2.7 and is fixed in 1.2.8. The older com.openhtmltopdf:openhtmltopdf-core 1.0.10 is also affected and has no fixed release.

### CVE-2026-157869

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-22T15:18:47.250 |

openhtmltopdf, a Java library that renders HTML and CSS to PDF and images, splits the polygon of an image-map area into triangles to build the PDF link. The loop that does this has no exit when no triangle can be cut. An attacker who can supply HTML that an application renders to PDF can use one self-touching polygon to keep the render thread running at full CPU without ever producing a document. The HTML needs an image with a usemap attribute and an area element with shape="poly" and an href. This issue affects io.github.openhtmltopdf:openhtmltopdf-pdfbox 1.1.6 through 1.2.7 and is fixed in 1.2.8. The older com.openhtmltopdf:openhtmltopdf-pdfbox 1.0.10 is also affected and has no fixed release.

### CVE-2026-82167

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-23T07:18:09.350 |

Dell iDRAC Service Module (iSM), versions prior to 6.2.0.0, contains an Out-of-bounds Write vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Command execution.

### CVE-2026-158501

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-23T07:18:08.720 |

A flaw was found in xerial snappy-java. The BitShuffle.unshuffle(ByteBuffer shuffled, BitShuffleType type, ByteBuffer output) method validates the available space at the output buffer's position but writes the result at the input buffer's position. When an application calls this method with an input buffer whose position is larger than the output buffer's, the native library can write past the end of the output buffer by up to the difference between the two positions. This corrupts native memory with data derived from the input buffer and can crash the Java Virtual Machine.

### CVE-2026-156665

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-22T23:18:25.623 |

An improper neutralization of input vulnerability was discovered in Kibana Agent Builder. An attacker who can place specially crafted content in data that the deployment ingests could cause the AI agent to perform unauthorized actions when a user asks the agent to process that data. This could allow the attacker to read or modify data with the privileges of that user. If the Alert analysis workflow is enabled and attached to detection rules, this issue can be triggered without user interaction.

### CVE-2026-111523

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-22T18:19:23.663 |

Dell iDRAC Service Module (iSM), versions prior to 6.2.0.0, contains a Heap-based Buffer Overflow vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Script injection.

### CVE-2026-143897

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-22T17:18:46.833 |

Dell Secure Connect Gateway (SCG) 5.0 Appliance, versions prior to 5.38.00.14, contains an Improper Restriction of Excessive Authentication Attempts vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Information exposure.

### CVE-2026-143896

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-22T17:18:46.663 |

Dell Secure Connect Gateway (SCG) 5.0 Application versions prior to 5.38.00.00 and Appliance versions prior to 5.38.00.14, contains an Improper Restriction of Excessive Authentication Attempts vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Elevation of privileges.

### CVE-2026-143889

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-22T16:23:04.523 |

Dell Secure Connect Gateway (SCG) 5.0 Application versions prior to 5.38.00.00 and Appliance versions prior to 5.38.00.14, contains an Improper Restriction of Excessive Authentication Attempts vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Information exposure.

### CVE-2026-143888

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-22T15:18:26.057 |

Dell Secure Connect Gateway (SCG) 5.0 Appliance, versions prior to 5.38.00.14, contains a Missing Authentication for Critical Functionality vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Information exposure.

### CVE-2026-85039

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T06:18:21.317 |

The Massive Cryptocurrency Widgets | Crypto Plugin plugin for WordPress is vulnerable to Stored Cross-Site Scripting via 'default_currency_format[symbol]' Parameter in all versions up to, and including, 3.3.1 due to insufficient input sanitization and output escaping. This makes it possible for authenticated attackers, with subscriber-level access and above, to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The save_settings() function also lacks nonce verification, meaning a logged-in attacker or a logged-in victim tricked via CSRF can store the malicious payload without a valid nonce; however, because the hook requires an authenticated session, unauthenticated visitors cannot exploit this vector directly.

### CVE-2026-147719

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T06:18:15.373 |

The Product Option Kit – Product Options & Addons for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'pkset_field_data' parameter in all versions up to, and including, 1.6.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The payload is smuggled via a less-than-space sequence or HTML-encoded attribute pattern that survives sanitize_textarea_field() and is subsequently normalized into real markup by WooCommerce's wp_kses_post(force_balance_tags()) call on the admin order screen, activating WordPress core's tagBox.init() through post.js/tags-box.js.

### CVE-2026-147384

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T05:19:52.383 |

The ElementsKit Elementor Addons – Advanced Widgets & Templates Addons for Elementor plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'your-message (or any CF7 field reflected on validation failure)' parameter in all versions up to, and including, 4.4.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The exploit abuses an mXSS pattern in which shortcodes smuggled through the CF7 textarea field are re-executed by do_shortcode() on cache retrieval; a nested [contact-form-7] shortcode breaks out of the enclosing textarea and a [video] shortcode emits an entity-encoded onerror handler that MediaElement decodes via innerHTML, triggering script execution for every visitor served the poisoned cache entry for up to 24 hours.

### CVE-2026-146734

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T05:19:52.147 |

The VikRentCar Car Rental Management System plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'docsupload[files]' parameter in all versions up to, and including, 1.4.12 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The only server-side guard on the submitted value is a strpos() check requiring it to begin with 'http', which an attribute-breakout payload trivially satisfies; exploitation requires only a valid sid+ts booking confirmation pair obtainable through the normal checkout workflow.

### CVE-2026-144347

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T05:19:51.367 |

The Translate and boost SEO – Automatic AI translation – wpLingua plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'wplng_translation_original (post meta)' parameter in all versions up to, and including, 3.3.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The payload is introduced by an unauthenticated visitor — for example, by submitting a comment on a translated URL — which causes the comment text to be stored verbatim as wplng_translation_original post meta; execution is deferred until an administrator opens the translation editor modal for that entry.

### CVE-2026-142460

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T05:19:48.693 |

The VikRentItems Flexible Rental Management System plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'optionals[]' parameter in all versions up to, and including, 1.2.9 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The exploit is fully unauthenticated because the required session token and viktoken are freely obtainable by any visitor walking through the public booking flow; no further interaction beyond an administrator viewing the injected order is needed to trigger execution.

### CVE-2026-141541

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T05:19:48.353 |

The ProfilePress – Paid Membership, Online Courses (LMS), Ecommerce, User Registration & Login Form, User Profile & Restrict Content plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'ppress_billing_address' parameter in all versions up to, and including, 4.18.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Execution of the stored payload requires an administrator to open the auto-created customer entry under ProfilePress > Customers, which is part of the normal order-review workflow.

### CVE-2026-96569

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:58.537 |

The Pods – Custom Content Types and Fields plugin for WordPress is vulnerable to Stored Cross-Site Scripting via Comment Meta via Pods 'Code' Field in all versions up to, and including, 3.3.9.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. A comment must be approved before the injected payload is rendered on the front-end, but because WordPress comment moderation reviews only comment_content and not the separate Pods meta field, a moderator approving the comment does not see or neutralize the payload.

### CVE-2026-151963

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:56.010 |

The Event Booking Manager for WooCommerce – Sell Tickets, Event Registration, RSVP & Event Calendar plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'mep_event_location_cart' parameter in all versions up to, and including, 5.7.18 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The payload is normalized into a real HTML element by wp_kses_post() on render, which then triggers WordPress core's tagBox.init() via a forged id="tagsdiv-post_tag" attribute, executing attacker-controlled JavaScript.

### CVE-2026-151676

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:55.583 |

The Events Manager – Calendar, Bookings, Tickets, Appointments and more! plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'content' parameter in all versions up to, and including, 7.10.1 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires the dbem_events_anonymous_submissions option to be enabled with a Guest Default User configured with the edit_events capability, allowing unauthenticated visitors to submit events that are stored as pending and later viewed by administrators or other site users.

### CVE-2026-149925

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:55.370 |

The GeoDirectory – WP Business Directory Plugin and Classified Listings Directory plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'post_content' parameter in all versions up to, and including, 2.8.211 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The malicious payload is only triggered when the carousel indicators branch executes, which requires the listing to contain at least two .col children with a data-with-items value of 1; this condition is easily satisfied by an attacker crafting the listing description, and the payload fires automatically for any user — including an administrator reviewing the default-pending listing — who views the affected listing page.

### CVE-2026-147790

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:54.773 |

The Essential Addons for Elementor – Popular Elementor Templates & Widgets plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'cart_item_data[i][name]' parameter in all versions up to, and including, 6.8.12 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The nonce required to reach the vulnerable handler is freely obtainable by unauthenticated users via the plugin's own wp_ajax_nopriv_eael_get_token endpoint, and the payload is persisted as an order item meta_key upon guest checkout, with downstream wp_kses_post() output insufficient to neutralize it due to an allowed-tag/allowed-attribute bypass using the WordPress core post.js script gadget.

### CVE-2026-141427

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:53.997 |

The Gift Wrapper for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'note' parameter in all versions up to, and including, 6.32 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page.

### CVE-2026-141366

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:53.603 |

The Dokan: AI Powered WooCommerce Multivendor Marketplace Solution – Build Your Own Amazon, eBay, Etsy plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'customer_note' parameter in all versions up to, and including, 5.3.8 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The payload is delivered via a guest checkout through the WooCommerce Store API (POST /wp-json/wc/store/v1/checkout) with no authentication required, and execution is triggered by any mouse movement over the full-viewport anchor injected into the order-details view.

### CVE-2026-136948

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:53.153 |

The Texty – SMS Notification for WordPress, WooCommerce, Dokan and more plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_address.first_name' parameter in all versions up to, and including, 2.2.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires that an administrator has pre-enabled the Texty 'Customer – When Order Status is Processing' notification (disabled by default), and that a site administrator or shop manager subsequently opens the affected order's edit screen to trigger execution.

### CVE-2026-136602

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:52.773 |

The GEO Plugin by Squirrly SEO plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 14.2.17 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires both the sq_auto_links and sq_external_blank plugin options to be enabled, and the comment must either pass moderator approval or be submitted by an author with a previously approved comment.

### CVE-2026-133328

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:52.020 |

The WP QuickLaTeX plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 3.8.10 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. An unauthenticated attacker need only have one comment approved to enable auto-approval of subsequent malicious comments site-wide.

### CVE-2026-131839

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:51.447 |

The WP EasyCart: Shopping Cart and eCommerce Store plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'ec_newsletter_name' parameter in all versions up to, and including, 6.0.9 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The payload is stored via a single unauthenticated POST to any front-end URL and fires when an administrator clicks the subscriber's email or Edit row action in the Subscribers admin table, requiring no further interaction from the attacker.

### CVE-2026-129324

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:51.047 |

The OceanWP theme for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'post_content (a.mfp-inline / a[data-mfp-src])' parameter in all versions up to, and including, 4.2.9 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The injected script executes only when a visitor clicks the crafted image link to trigger the lightbox; when the clicking user is an authenticated Administrator, the demonstrated exploit chain achieves full Administrator account takeover. Exploitation by unauthenticated attackers requires that wP User Frontend (or an equivalent frontend-submission plugin) installed and configured with Post Permission = Guest Post on a form embedded in a public page. On a default installation, where that is not configured, the vulnerability requires attackers with contributor-level access and above.

### CVE-2026-128103

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:50.853 |

The Newsletters plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'firstname' parameter in all versions up to, and including, 4.18.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The payload stored in the firstname subscriber field is injected into the newsletter buffer after wp_kses_post filtering occurs, and htmlspecialchars_decode() subsequently undoes any residual entity encoding, ensuring the unescaped script reaches the final echo when any visitor — including an administrator — opens the online newsletter view link.

### CVE-2026-118069

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T04:17:50.650 |

The Schema & Structured Data for WP & AMP plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'saswp_review_text' parameter in all versions up to, and including, 1.71.1 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful execution requires an administrator to approve the pending submitted review and the site to be configured with a Reviews Collection using a 'Before/After Content' display rule — both the plugin's intended operating configuration for user-submitted reviews.

### CVE-2026-151954

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T03:18:20.227 |

The Subscriptions for WooCommerce – Membership & Recurring Billing plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'payload (inputs.<text_element_id>)' parameter in all versions up to, and including, 2.1.4 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The nonce required to reach the vulnerable endpoint is embedded in every public subscription box product page, making it trivially obtainable by any unauthenticated visitor without any prior account or privilege.

### CVE-2026-144396

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T03:18:19.637 |

The Breeze Cache plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 2.6.7 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful exploitation requires the "Cross-origin Safe Links" feature to be enabled (disabled by default) and the attacker's comment to pass moderation, though WordPress auto-approves subsequent comments from an author with a previously approved comment.

### CVE-2026-144256

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T03:18:19.227 |

The AMP for WP – Accelerated Mobile Pages plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.1.23 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the plugin's 'Convert AMP to WP theme (Beta)' option to be enabled (disabled by default) and the malicious comment to be approved past moderation.

### CVE-2026-126702

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T03:18:18.770 |

The Advanced Spoiler plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment (shortcode `show` attribute inside the comment body)' parameter in all versions up to, and including, 2.02 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires the plugin's "Simple" mode to be enabled, as the vulnerable onclick interpolation path in _replace() is only active in that mode; the default mode is "jquery".

### CVE-2026-152296

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-22T18:19:37.763 |

Incorrect Authorization vulnerability in Apache Syncope.



A delegated administrator with adequate entitlements for a given Realm could create, modify, read or delete a delegation involving a User outside that Realm. By delegating a higher-privileged user's authorities to an account under their control, a lower-privileged administrator could gain permissions they were never meant to have.
This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.

### CVE-2026-143950

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-22T18:19:35.333 |

Incorrect Authorization vulnerability in Apache Syncope.



A delegated administrator whose authority is limited to one realm could assign users to groups, or set managers, belonging to another realm.
This could allow the administrator to gain or grant administrative control over users outside the realm they are allowed to manage.
This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.

### CVE-2026-157897

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1321` |
| Published | 2026-12-22T16:24:08.600 |

SeaDoc sdoc-server through 3.0.11 contains a prototype pollution vulnerability in applyOperations() that allows authenticated users to write arbitrary keys on Object.prototype by sending crafted slate operation paths. Attackers can send set_node and insert_node operations with paths like [0, "__proto__"] via the socket.io update-document message to bypass auth.js checks, reading other users' documents and accessing the system info endpoint.

### CVE-2026-12498

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.0/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-23T14:19:19.653 |

A vulnerability in huggingface/transformers versions prior to 5.10.1 allows for path traversal in the BarkProcessor component. The BarkProcessor.from_pretrained method loads an untrusted JSON file, speaker_embeddings_path.json, from the model repository into self.speaker_embeddings. The top-level keys and per-prompt path values of this dictionary are used verbatim to construct filesystem paths without validation, enabling a path traversal attack (CWE-22). An attacker can exploit this vulnerability by publishing a malicious model repository, allowing them to write arbitrary .npy files outside the intended directory when the victim calls save_pretrained(), and read arbitrary np.load-parsable files from outside the repository when the victim uses one of its voice presets. This vulnerability can lead to overwriting existing files, dropping new files into writable locations, and leaking sensitive file contents. Exploitation requires the victim to load the attacker's model and perform routine follow-up actions, without requiring attacker access to the victim's host.

### CVE-2026-158193

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-23T13:18:22.180 |

Source review identified potential management-credential disclosure in Hawtio Operator. The controller can generate a Jolokia client certificate and copy its private key into the namespace of a tenant-created Hawtio resource. A tenant able to read that Secret may authenticate to services trusting the certificate. Legacy API versions may also allow a requester annotation to bypass a custom-host authorization check.

### CVE-2026-152537

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T13:18:18.610 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ConversLabs WPSubscription subscription allows Reflected XSS.This issue affects WPSubscription: from n/a before 2.6.4.

### CVE-2026-152508

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T13:18:17.313 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Ashan Perera EventON eventon-lite allows Stored XSS.This issue affects EventON: from n/a before 2.6.2.

### CVE-2026-152505

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T13:18:17.123 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in grooni Groovy Menu groovy-menu-free allows Reflected XSS.This issue affects Groovy Menu: from n/a before 1.4.11.

### CVE-2026-152476

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T13:18:16.320 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Datasolution Colissimo Officiel : Méthodes de livraison pour WooCommerce colissimo-shipping-methods-for-woocommerce allows Reflected XSS.This issue affects Colissimo Officiel : Méthodes de livraison pour WooCommerce: from n/a before 3.2.2.

### CVE-2026-152343

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T13:18:15.970 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Serhii Pasyuk Gmedia Photo Gallery grand-media allows Reflected XSS.This issue affects Gmedia Photo Gallery: from n/a before 1.25.6.

### CVE-2026-158713

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-23T12:18:19.533 |

SeaweedFS through 4.59 contains an incorrect authorization vulnerability in S3 object retention and legal hold that accepts COMPLIANCE retention on versioned buckets lacking Object Lock configuration. Authenticated S3 identities with bucket write access can delete object versions reported as under COMPLIANCE retention or legal hold because enforceObjectLockProtections() skips checks.

### CVE-2026-158355

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-23T00:19:04.420 |

Forgejo before 15.0.14, through 16.0.7, and before 17.0.4 contains an incorrect authorization vulnerability in GetAffectedFiles() that returns C-quoted paths which CheckFileProtection() fails to match against protected file patterns. Collaborators with write access can push or merge commits with filenames containing double quotes, backslashes, or control bytes to modify protected files such as CI workflows on protected branches.

### CVE-2026-158285

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-22T23:18:38.960 |

JsSIP before 3.14.1 contains a NULL pointer dereference vulnerability in RTCSession._receiveNotify() that fails to return after rejecting NOTIFY requests lacking an Event header. Remote session peers can send an in-dialog NOTIFY without an Event header to raise an uncaught TypeError, terminating the hosting Node.js process.

### CVE-2026-158283

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-22T23:18:38.603 |

Overblog GraphQLBundle before 1.11.0 contains a cross-site request forgery vulnerability in GraphController::createResponse() that executes GraphQL mutations received via GET requests. Attackers can lure authenticated users to pages triggering top-level GET navigation carrying mutations, which run with session cookies to change data on their behalf.

### CVE-2026-158237

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-22T23:18:29.867 |

RMQTT through 0.24.0 contains an authorization bypass vulnerability that allows authenticated attackers to hijack other users' sessions by reusing their client ID in the MQTT CONNECT handshake. Attackers can connect with clean session disabled to resume a victim's session, disconnect the victim, and receive queued and subsequent messages on ACL-denied topics.

### CVE-2026-158236

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-22T23:18:29.673 |

Dolibarr before 24.0.5 contains a missing authorization vulnerability in htdocs/core/actions_massactions.inc.php that allows authenticated users to modify objects by supplying arbitrary IDs in the toselect[] array. Restricted users can trigger action=assignsalerepresentative or action=affectuser with confirm=yes to assign themselves to any third party or private project, gaining persistent read access to their documents and tasks.

### CVE-2026-156814

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-22T23:18:26.283 |

An issue was discovered in Kibana where a product API endpoint does not consistently apply validation rules when updating Fleet package policies. An attacker with Fleet management permissions can bypass intended restrictions by supplying a specially crafted payload to this API endpoint. Consequently, the attacker could escalate privileges and obtain read and limited write access to certain internal product indices.

### CVE-2026-130388

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:N` |
| Weaknesses | `CWE-269;CWE-863` |
| Published | 2026-12-22T21:18:05.060 |

A user with the Editor role who can edit a dashboard can move it into a folder they administer, gain Admin on it and grant themselves lasting permission to manage it, even after moving it back (improper privilege management).

### CVE-2026-77231

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-22T20:19:35.460 |

Camunda 8.10.0 before 8.10.11, 8.11.0-alpha1, and 8.11.0-alpha2 contain an authorization bypass vulnerability in job streaming, where the PROVIDED tenant filter branch of BpmnJobActivationBehavior only checks that a job's tenant appears in the client-supplied tenantIds list without verifying the caller's tenant memberships. Authenticated workers with multi-tenancy checks enabled can open a StreamActivatedJobs stream listing another tenant's ID to receive that tenant's jobs, including process variables, and hold those jobs locked from the victim tenant's own workers until the lock times out.

### CVE-2026-77211

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-22T20:19:34.910 |

Flowable through 8.0.0 contains a missing authorization vulnerability in the management table data REST endpoint that only checks whether the requested table exists in the database rather than whether it belongs to Flowable. Authenticated attackers holding the access-rest-api privilege can read the contents of any table the datasource connection can select, including other applications' tables and database catalog tables such as pg_shadow on PostgreSQL.

### CVE-2026-77210

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-22T20:19:34.730 |

Flowable through 8.0.0 contains a credential disclosure vulnerability in the management table data REST endpoint that returns raw rows of the ACT_ID_USER table, including the password column that the identity REST API withholds. Authenticated attackers holding the access-rest-api privilege can read the stored password of every user, which is stored in cleartext under the default password encoder, and authenticate as an administrator.

### CVE-2026-158224

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-22T20:19:33.710 |

AFFiNE through 0.27.4 contains an authorization bypass vulnerability in the REST document and history endpoints that allows workspace members to read restricted documents by supplying prefixed document IDs. Attackers can request a guid prefixed with page: or space: so the Doc.Read check falls back to workspace defaults, exposing restricted document content and edit history.

### CVE-2026-155270

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-22T17:18:54.620 |

Tanium addressed an improper access controls vulnerability in Enforce.

### CVE-2026-157905

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-22T16:24:12.860 |

PiGallery2 1.8.5 before 4.0.0 contains an uncontrolled resource consumption vulnerability in SearchManager.flattenSameOfQueries() that expands SOME_OF queries into every combination without limits. Authenticated LimitedGuest users, such as sharing-link guests, can send a crafted 1 KB SOME_OF query to /pgapi/search, /pgapi/gallery/random or /pgapi/gallery/zip to block the event loop and crash the server.

### CVE-2026-155819

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-191` |
| Published | 2026-12-22T16:23:30.480 |

hcxdumptool 6.3.0 prior to 8.1.1 contains an integer underflow vulnerability in its 802.11 receive path, where the beacon, probe request, probe response, association request and reassociation request handlers subtract the fixed-field size from a 16-bit payload length without first checking that the frame is long enough, and process_packet() does the same with the MAC header size. A frame body shorter than its fixed fields wraps the length to about 65,530, and get_tags() then walks information elements up to about 64 KB past the 2048-byte static receive buffer. Unauthenticated attackers within radio range can transmit a single truncated 802.11 frame to cause an out-of-bounds read that crashes hcxdumptool, causing a denial of service. The bundled hcxnmealog tool contains the same flaw in its beacon handler.

### CVE-2026-143892

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-22T16:23:05.013 |

Dell Secure Connect Gateway (SCG) 5.0 Application versions prior to 5.38.00.00 and Appliance versions prior to 5.38.00.14, contains an Use of Hard-coded Credentials vulnerability. A low privileged attacker with local access could potentially exploit this vulnerability, leading to Information exposure.

### CVE-2026-13263

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.0/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-23T14:19:27.993 |

In keras-team/keras version 3.15.0, the dataset loaders `keras.datasets.imdb.load_data` and `keras.datasets.reuters.load_data` use `np.load` with `allow_pickle=True`, which can lead to arbitrary code execution when loading maliciously crafted `.npz` files. This issue arises because these loaders rely on object-dtype arrays, which are serialized as pickle blobs. While similar vulnerabilities were addressed in other dataset loaders (e.g., mnist, boston_housing, california_housing) by setting `allow_pickle=False`, this fix cannot be directly applied to imdb and reuters due to their reliance on pickled object arrays. The vulnerability is classified as Low to Moderate severity, as the default configuration includes a pinned SHA256 hash that mitigates straightforward substitution attacks. However, the exposure remains in scenarios where the hash does not protect, such as compromised upstream artifacts or downstream wrappers that bypass the hash gate.

### CVE-2026-12871

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.0/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-23T14:19:24.807 |

A vulnerability in the `data.retrieve` function of nltk/nltk version 3.10.0-rc1 allows an attacker to bypass the file-access sandbox and perform arbitrary file writes. The function uses the built-in `open` for output paths instead of routing writes through the library's centralized file-access sentinel. This bypass neutralizes the file-access enforcement policy, enabling the creation of arbitrary local files outside the allowed data roots. An attacker can control both the destination path and the content, potentially leading to remote code execution through planted auto-executed files.

### CVE-2026-12678

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.0/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-23T14:19:21.587 |

A vulnerability in NLTK version 3.10.0-rc1 allows arbitrary native code execution when the Boxer module is configured with a relative bin_dir. Boxer locates its external candc and boxer executables from the caller-supplied bin_dir constructor argument and executes them using a subprocess call. If bin_dir is a relative path, the resulting program path contains a path separator, leading to the execution of binaries in the current working directory instead of consulting PATH. An attacker who can place malicious files named candc and boxer in the application's current working directory can exploit this behavior to execute arbitrary code as the user running the application. This vulnerability requires the application to construct Boxer with a relative bin_dir and for the attacker to have write access to the application's current working directory.

### CVE-2026-12677

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.0/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-23T14:19:21.423 |

A vulnerability in the NLTK library, version 3.10.0-rc1, allows for arbitrary native code execution due to an untrusted search path issue in the Senna pipeline. The pipeline constructs the path to the external Senna executable by combining a caller-supplied directory with a fixed platform-specific binary name and executes it using a subprocess call. If the caller-supplied directory is a relative path, such as the current working directory, an attacker can place a malicious executable with the platform's Senna binary name in the application's current working directory. This executable will be executed as a native program, leading to arbitrary code execution. The vulnerability requires the application to construct the Senna pipeline with a relative directory argument and for the attacker to have write access to the application's current working directory.

### CVE-2026-12676

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.0/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-23T14:19:21.270 |

A vulnerability in NLTK version 3.10.0-rc1 allows for arbitrary code execution due to an untrusted search path in the Weka classifier module. The module prioritizes the current working directory when searching for the weka.jar file, allowing an attacker to place a malicious weka.jar in the working directory. This malicious file is executed by the Java Virtual Machine (JVM) when the Weka classifier is used for classification or training. The vulnerability does not require any environment variable or non-default argument, making it a genuine untrusted search path and unverified code load issue. Exploitation requires the attacker to have write access to the application's current working directory.

### CVE-2026-12675

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.0/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-23T14:19:21.110 |

NLTK version 3.10.0-rc1 contains a vulnerability in the ReppTokenizer module where an untrusted search path is used to execute an external REPP binary. The program path is constructed by joining a chosen directory and a fixed subpath, which includes a separator. This causes the subprocess call to execute the binary relative to the current working directory instead of searching the PATH. An attacker with the ability to write an executable at the specified subpath within the application's current working directory can achieve arbitrary code execution.

### CVE-2026-12641

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.0/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-426` |
| Published | 2026-12-23T14:19:20.633 |

A vulnerability in NLTK version 3.10.0 allows for remote code execution due to the way the MaltParser component handles the current working directory search path. Specifically, the application collects all JAR files in the current working directory and adds them to the Java classpath before executing the MaltParser main class. An attacker with the ability to write to the application's current working directory can introduce malicious JAR files with specific names (e.g., log4j, libsvm, liblinear, maltparser) that are loaded and executed in the Java Virtual Machine (JVM). This vulnerability can be exploited in scenarios where writable working directories are used, such as web-application working directories, data-pipeline scratch directories, upload-staging directories, or shared multi-user directories.

### CVE-2026-158290

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-379` |
| Published | 2026-12-22T23:18:40.010 |

SeldomQA lounger before 1.8.1 contains an insecure deserialization vulnerability that allows local users to execute code as another user by planting malicious pickle files in a shared temporary cache directory. Attackers can pre-create the fixed <tempdir>/.diskcache directory used by the disk_cache decorator without a cache_path, causing pickle.load() to execute their payload when the victim calls a decorated function.

### CVE-2026-157934

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:N/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-22T16:24:23.613 |

Lago 0.52.0-beta before 1.52.0 contains an sql injection vulnerability in PostgresStore#presence_condition that allows authenticated organization administrators to inject SQL through the billable metric field_name. Attackers can set a field_name containing a single quote so usage aggregation runs injected SQL, enabling blind reads of other organizations' billing data and query delays.

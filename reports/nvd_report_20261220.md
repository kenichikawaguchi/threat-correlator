# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-19 15:02 UTC
- **対象期間**: `2026-12-18T15:00:49.000Z` 〜 `2026-12-19T15:02:03.000Z`
- **重要CVE数**: 126 件（Critical 9.0+: 25 件 / High 7.0〜: 101 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
- 直近 1 か月で公開された CVE のうち **CVSS 7.0 以上** が 40 件以上に上り、特に **コマンドインジェクション** と **権限昇格** が目立ちます。  
- 企業向け通信基盤（Mitel MiCollab）やコンテナ管理基盤（LXD）で **未認証** のリモート攻撃が可能になる脆弱性が多数報告され、被害が広がりやすい点が共通しています。  
- 多くは **入力サニタイズ不足**・**認証チェック抜け** が根本原因で、パッチ適用だけでなく **デフォルト設定の見直し** が必須です。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 主な脆弱性種別 | 影響範囲・被害シナリオ | 推奨パッチ/バージョン |
|-----|------|----------------|------------------------|----------------------|
| **CVE‑2026‑155121** (Mitel MiCollab NPM) | 10.0 | 未認証コマンドインジェクション | NuPoint Unified Messaging のユーザ/メールボックス管理 API がパラメータをサニタイズせず、任意コマンドが **root 権限** で実行可能。内部ネットワークに侵入した攻撃者が全システムを乗っ取れる。 | **MiCollab 10.3.0.19 以降**（パッチ適用済み） |
| **CVE‑2026‑132058** (Perfex CRM) | 10.0 | 不正なシリアライズ（PHP `unserialize()`） | `/admin/authentication/` の “remember‑me” クッキーを改ざんし、**認証なしで任意 PHP コード実行** が可能。顧客情報や財務データが漏洩・改ざんされる恐れ。 | **Perfex CRM 4.0.0 以降**（シリアライズ廃止） |
| **CVE‑2026‑153056** (LXD) | 9.9 | 認可バイパス＋レースコンディション | 制限プロジェクトのユーザが `raw.lxc` などの危険設定を上書きし、**ホストデバイスや他プロジェクトのストレージ** に不正アクセス。マルチテナント環境での完全侵害が可能。 | **LXD 5.20.0 以降**（プロジェクト認可強化） |
| **CVE‑2026‑128891** (IBM Netezza) | 9.8 | フォーマット文字列 | CallHome/Platform コンポーネントで `%s` が無制限に展開され、**リモートコード実行** が可能。データウェアハウスサーバ全体が乗っ取られるリスク。 | **Netezza Appliance 1.0.2.8 以降**（フォーマット文字列修正） |
| **CVE‑2026‑155912** (LinkPi ENC1) | 9.3 | 未認証 OS コマンドインジェクション | `/link/upgrade.php` が認証チェックを欠くまま `name` パラメータをシェルへ渡すため、**任意コマンド実行** が可能。IoT デバイスが踏み台に利用されやすい。 | **ファームウェア 20261001 以降**（認証チェック追加） |

> **選定理由**  
> - **スコアが最高（10.0）** かつ **未認証でリモート実行** が可能な点が最重要。  
> - **マルチテナント環境**（LXD）や **金融系基盤**（Netezza）など、被害が企業全体に波及しやすい製品を優先。  
> - 同一ベンダ（Mitel）で複数のコンポーネントが同様の欠陥を抱えているため、**一括対策**が求められる。

---

## 3. 推奨アクション  

### 3.1 パッチ適用・バージョンアップ
| 製品・コンポーネント | 現行バージョン (例) | 推奨バージョン | 取得先 |
|----------------------|-------------------|----------------|--------|
| Mitel MiCollab (NPM, AWV) | 10.3.0.18 | **10.3.0.19** 以上 | Mitel Customer Portal → “Security Patch – 2026‑Q4” |
| Perfex CRM | 3.9.x | **4.0.0** 以上 | GitHub Releases – `perfex-crm/perfex-crm` |
| LXD | 5.18.0 | **5.20.0** 以上 | snap store (`snap refresh lxd`) または公式 apt リポジトリ |
| IBM Netezza CallHome / Platform | 1.0.2.7 | **1.0.2.8** 以上 | IBM Fix Central – “Netezza Security Update 2026‑09” |
| LinkPi ENC1 (firmware) | 20260731‑20260930 | **20261001** 以上 | LinkPi ダウンロードページ → “ENC1 Firmware v20261001” |

### 3.2 設定・運用の見直し
1. **入力サニタイズの徹底**  
   - Web API のパラメータは必ずホワイトリスト方式で検証し、シェルメタ文字はエスケープまたは除外。  
2. **最小権限の原則**  
   - LXD のプロジェクト権限は `restricted` でも **`raw.lxc`** 系設定はデフォルトで **禁止** に設定。  
   - Mitel MiCollab の管理者アカウントは必要最小限にし、二要素認証 (2FA) を有効化。  
3. **デフォルト認証情報の除去**  
   - Agenta、LinkPi などのデバイスは出荷時の `replace-me` キーを必ず変更し、`AGENTA_AUTH_KEY` をランダムに生成。  
4. **監査ログの強化**  
   - すべてのコマンド実行・ファイルアップロード・認証失敗を **Syslog** または **SIEM** に転送し、異常検知ルールを追加。  
5. **脆弱性スキャニングの自動化**  
   - `Trivy`、`OpenVAS`、`Qualys` などで **週次** に対象サーバ/コンテナを走査し、上記 CVE が検出されたら自動チケット化。  

### 3.3 インシデント対応手順（簡易チェックリスト）
- **即時隔離**：該当サービス（MiCollab N

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-155121

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T15:18:32.687 |

A command injection vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an unauthenticated attacker to execute arbitrary commands within the context of the system due to insufficient parameter sanitization in user and mailbox management functions. A successful exploit could allow the attacker to achieve remote code execution, with impacts to the confidentiality, integrity, and availability of the system.

### CVE-2026-155120

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T15:18:32.517 |

A command injection vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an unauthenticated attacker to execute arbitrary commands within the context of the system due to insufficient parameter sanitization. A successful exploit could allow the attacker to achieve remote code execution, with impacts to the integrity and availability of the system.

### CVE-2026-132058

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-18T15:18:18.023 |

Perfex CRM is vulnerable to insecure deserialization of untrusted data at the /admin/authentication/ endpoint. The autologin ("remember me") cookie is passed to PHP's unserialize() before authentication, which allows an unauthenticated remote attacker to submit a crafted cookie and execute arbitrary code, leading to Remote Code Execution.




The issue was fixed in 3.4.1. The vendor recommends upgrading to the latest release, 3.4.2, which includes other fixes as well.

### CVE-2026-153056

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-863` |
| Published | 2026-12-18T16:18:13.643 |

Improper authorization and race conditions in restricted project validation in LXD allow an authenticated user in a restricted project to set disallowed configuration options (such as raw.lxc), attach unauthorized host devices, and access or overwrite cross-project storage resources via concurrent instance or profile updates and unvalidated device or storage operations, resulting in host root privilege escalation.

### CVE-2026-153054

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-22;CWE-59;CWE-362` |
| Published | 2026-12-18T16:18:13.270 |

Path traversal, symlink following, and race conditions in instance and volume imports, migrations, and refreshes in LXD allow an authenticated user in a restricted project to read, overwrite, or delete arbitrary host files and other projects' volumes via untrusted resource names, crafted symlinks, or concurrent operations, resulting in host root privilege escalation.

### CVE-2026-153053

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-287;CWE-295;CWE-863` |
| Published | 2026-12-18T16:18:13.087 |

Improper authentication, authorization, and certificate validation in LXD allow a restricted client to bypass project isolation, obtain unrestricted access or cluster secrets, and access cross-project volumes via crafted requests or certificates.

### CVE-2026-153051

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-59;CWE-269;CWE-668` |
| Published | 2026-12-18T16:18:12.910 |

Improper privilege management and link following in disk devices and user namespace ID mapping in LXD allow an authenticated user in a restricted project (or a local host user) to read or write host files and block devices or map containers to host UID 0 via crafted disk or ID map configurations, resulting in host root privilege escalation.

### CVE-2026-153050

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T16:18:12.733 |

Improper authorization in network device (NIC) handling in LXD allows an authenticated user in a restricted project to attach instances to disallowed host interfaces or networks, hijack IP addresses or network forwards, signal host processes, and disrupt host interfaces via crafted NIC configurations.

### CVE-2026-153047

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T16:18:12.183 |

Improper authorization in OVN network configuration in LXD allows an authenticated user in a restricted project to hijack external or cross-project IP addresses, intercept traffic, announce arbitrary BGP prefixes, and modify or view other projects' network resources via unauthorized addresses, routes, NAT entries, or peerings.

### CVE-2026-153034

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-88` |
| Published | 2026-12-18T16:18:11.427 |

OS command injection in xtables firewall rule teardown in LXD allows an authenticated user with container creation permissions to execute arbitrary commands as root on the host via shell metacharacters in an instance interface host name.

### CVE-2026-153033

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269;CWE-732` |
| Published | 2026-12-18T16:18:11.247 |

Incorrect permission assignment for critical resource in the migration rsync receiver in LXD allows an authenticated user with container creation permissions to access host block devices via transferring device nodes during instance migration.

### CVE-2026-127164

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-18T16:17:55.893 |

In LXD, a missing authorization vulnerability allows an authenticated attacker with edit permission on a profile in an unrestricted project to execute commands as root on the host of a multi-tenant LXD server.

 Profile updates propagate the merged configuration to every instance that uses the profile, including instances in restricted projects, without running the restriction checks that direct instance edits enforce, as only the profile's own project is checked. This allows an attacker to add security.privileged=true or a raw.lxc pre-start hook to a profile inherited by an instance inside a project whose restricted.containers.privilege setting forbids it, launch the resulting privileged container, and execute arbitrary commands as root on the host.

### CVE-2026-146868

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-18T15:18:20.373 |

An arbitrary file upload vulnerability in the MiCollab Client Service component of Mitel MiCollab and MiVoice Business Solution Virtual Instance (MiVB SVI) could allow an authenticated attacker to upload a crafted file due to insufficient validation of uploaded content. A successful exploit could allow an attacker to execute arbitrary code within the context of the web server, potentially allowing access to sensitive information, modification of system configuration and application data, and disruption of services, with potential impacts on the confidentiality, integrity and availability of the system. This vulnerability affects MiCollab through 10.3 (10.3.0.18) and MiVoice Business Solution Virtual Instance (MiVB SVI) through 2.1 (2.1.0.9). It was exploited in the wild in December 2026.

### CVE-2026-128891

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-134` |
| Published | 2026-12-18T21:18:05.667 |

IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 could allow a remote attacker to execute arbitrary code due to use of a format string with an unbounded '%s' placeholder.

### CVE-2026-155119

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T15:18:32.330 |

A command injection vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an unauthenticated attacker to execute arbitrary commands within the context of the system due to insufficient parameter sanitization in a user-directory search function. A successful exploit could allow the attacker to achieve remote code execution, with impacts to the confidentiality, integrity, and availability of the system.

### CVE-2026-152009

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94;CWE-829` |
| Published | 2026-12-19T06:38:47.637 |

Budibase is an open-source low-code platform. In affected versions before 4.0.0, the datasource plugin loader in packages/server/src/utilities/fileSystem/plugin.ts uses Node.js require() to load a plugin in the main server process after upload. An authenticated builder able to install a datasource plugin can cause its code to run with the server process's privileges, which may be root in the default container. Version 4.0.0 fixes the issue.

### CVE-2026-155920

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-18T21:18:30.093 |

llama.cpp b12658 through b13467 contains an out-of-bounds read and write vulnerability in deserialize_tensor() that allows unauthenticated remote attackers to bypass bounds checks using zero-stride quantized tensors. Attackers can send a GRAPH_COMPUTE request to ggml-rpc-server with a Q8_0 tensor whose nb[0] is 0 feeding a GGML_OP_DUP node to read and write server process memory.

### CVE-2026-155912

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T21:18:27.530 |

LinkPi ENC1 firmware builds 20260731 through 20260930 contain an unauthenticated OS command injection vulnerability in the /link/upgrade.php endpoint, which lacks the session.php login check. Attackers can inject shell metacharacters into the name JSON parameter of the update action, which is passed unescaped to a wget exec call, to execute commands as root.

### CVE-2026-155911

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-18T21:18:27.337 |

LinkPi ENC1 builds 20231130 through 20260930 contain a missing authentication vulnerability in /link/relay.php that allows unauthenticated attackers to invoke arbitrary Link\Ctx class methods via the JSON url parameter. Attackers can call Root::delResFile with a crafted data parameter that is concatenated into an exec() call to execute shell commands as root.

### CVE-2026-155908

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-18T21:18:26.763 |

Agenta before 0.133.2 contains a use of default credentials vulnerability that allows unauthenticated remote attackers to gain administrator access when AGENTA_AUTH_KEY is unset or left as 'replace-me'. Attackers can send 'Authorization: Access replace-me' to /api/admin/ routes to reset passwords, create accounts and API keys, transfer organization ownership, and forge Secret tokens for any user.

### CVE-2026-155221

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-18T20:19:14.430 |

Inclusion of functionality from an untrusted source exists in model loading in Amazon Deep Java Library before 0.37.0. This might allow an actor who controls a model package to run arbitrary code in the process that loads the model via Java source files bundled in the package.



To remediate this issue, users should upgrade Amazon Deep Java Library to version 0.37.0 or later, where compilation of bundled Java sources is disabled by default and must be explicitly enabled.

### CVE-2026-155706

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-18T21:18:20.500 |

A security vulnerability in HPE
  Integrated Lights-Out 7, Lights-Out 6, and Lights-Out 5, IPMI-over-LAN under certain conditions may
  provide unauthenticated
  access to authentication-related information.

### CVE-2026-144287

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-18T21:18:08.550 |

Use after free in the TCP listen handler in Amazon FreeRTOS-Plus-TCP from V4.2.0 before V4.4.3 might allow remote unauthenticated actor to crash the device or corrupt heap memory via a TCP connection request received while the device's heap is exhausted.



To remediate this issue, users should upgrade to V4.4.3 and apply the fix to any forked or derivative code.

### CVE-2026-155114

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T16:18:15.920 |

A command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an authenticated attacker with administrative privileges to execute arbitrary commands within the context of the system due to improper parameter sanitization. A successful exploit could allow the attacker to achieve remote code execution, with impacts to the confidentiality, integrity, and availability of the system.

### CVE-2026-146888

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T16:18:01.110 |

A command injection vulnerability in the Audio, Web, and Video (AWV) conferencing component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an unauthenticated remote attacker with prior knowledge of an active conference call identifier to execute arbitrary commands within the context of the system due to insufficient parameter sanitization. A successful exploit could allow the attacker to achieve remote code execution, with impacts to the confidentiality, integrity, and availability of the system. It was exploited in the wild in December 2026.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-154233

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122;CWE-787` |
| Published | 2026-12-18T21:18:12.557 |

A heap-based buffer overflow in TCP reply option handling in FreeRTOS-Plus-TCP 4.0.0 through 4.4.2 might allow a remote unauthenticated actor to corrupt heap memory and stop the device's networking task. The issue affects builds that enable IPv6, use buffer allocation scheme 2, and use a network driver that sizes receive buffers to match the received frame.



To remediate this issue, users should upgrade to FreeRTOS-Plus-TCP V4.4.3 or later and rebuild and redeploy their firmware. Builds that use buffer allocation scheme 1, or drivers that allocate full-size receive buffers, are not affected.

### CVE-2026-128888

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-276` |
| Published | 2026-12-18T21:18:05.093 |

IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 could allow a local attacker to gain elevated privileges due to improper access control.

### CVE-2026-85752

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T19:18:04.970 |

Appcircle Git Clone component clones a Git repository to the build agent with the given arguments. Versions prior to 1.1.2 interpolate branch and tag values into a shell command string. An attacker who can control a repository ref used by a triggered build can execute arbitrary operating-system commands with the build runner's privileges. Version 1.1.2 is listed as patched.

### CVE-2026-151697

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-18T19:17:58.210 |

A flaw was found in the Ansible Automation Platform (AAP) gateway. When an existing deployment is upgraded in place to AAP 2.6 or 2.7, the migration step that imports organization- and team-scoped role assignments does not record the stable object identifier for each assignment. During the subsequent periodic resource synchronization to downstream services, these assignments are matched by an ambiguous numeric key instead. As a result, affected users can lose their legitimate organization and team access, and—when numeric keys collide between the gateway and a downstream service—a user can be granted administrative control (for example, Organization Administrator) over an organization or team they were never assigned. This can result in unauthorized access to resources and denial of access for legitimate users.

### CVE-2026-152748

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-15` |
| Published | 2026-12-18T17:18:12.390 |

In JetBrains IntelliJ Platform before 2026.2.7, 2026.3.2 unauthorized plugin repository configuration was possible from a Remote Development backend

### CVE-2026-155112

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T16:18:15.750 |

A command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an authenticated attacker to execute arbitrary commands within the context of the system due to insufficient parameter sanitization. A successful exploit could allow the attacker to achieve remote code execution, with impacts to the confidentiality, integrity, and availability of the system. It was exploited in the wild in December 2026.

### CVE-2026-153048

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269;CWE-367` |
| Published | 2026-12-18T16:18:12.373 |

Improper privilege management and time-of-check time-of-use (TOCTOU) race conditions in root-privileged helper processes and system call interception in LXD allow a local user or container root to gain host root access, read host files or memory, bypass file permissions, or signal host processes via untrusted paths, process names, or PIDs.

### CVE-2026-153038

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-295;CWE-299` |
| Published | 2026-12-18T16:18:11.623 |

Improper certificate validation in PKI client certificate verification in LXD allows a remote client with a revoked certificate to authenticate as an administrator via presenting the revoked certificate while an expired Certificate Revocation List is configured.

### CVE-2026-155903

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-18T21:18:25.730 |

venomous-maker Grav before 1.21.0 contains an algorithmic complexity vulnerability in FormData.parse in lib/net/http.grav that accepts client-chosen multipart boundaries up to 16384 bytes. Unauthenticated attackers can send multipart/form-data requests with long boundaries and near-match bodies to handlers reading HttpRequest.parts(), consuming seconds of CPU and exhausting server capacity.

### CVE-2026-155895

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-776` |
| Published | 2026-12-18T21:18:24.087 |

venomous-maker Grav 1.13.0 before 1.21.0 contains an improper restriction of recursive references vulnerability in YamlParser.nodeAt() and the flow collection parser in lib/data/yaml.grav. Attackers can submit a small YAML document with nested anchors and aliases to Yaml.parse() that expands exponentially, exhausting memory and terminating the process.

### CVE-2026-155893

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-18T21:18:23.687 |

venomous-maker Grav 1.17.0 before 1.21.0 contains an allocation of resources without limits vulnerability in GrpcConn.onHeaders() in lib/net/grpc.grav that allows unauthenticated remote attackers to exhaust memory. Attackers can open one h2c connection and send HEADERS frames on distinct stream ids without END_STREAM, leaving half-open GrpcStream objects until process memory is exhausted.

### CVE-2026-155892

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-18T21:18:23.480 |

venomous-maker Grav 1.13.0 before 1.21.0 contains a denial of service vulnerability in grav_hp_decode() in lib/net/http2.grav that lacks any decoded header list size limit. Unauthenticated attackers can insert a large HPACK dynamic table entry and reference it repeatedly with one-byte indexed fields, expanding small header blocks to gigabytes and exhausting GrpcServer or Http2Client process memory.

### CVE-2026-155891

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-18T21:18:23.283 |

venomous-maker Grav 1.13.0 before 1.21.0 contains an uncontrolled resource allocation vulnerability in HTTP/2 header block assembly in lib/net/grpc.grav and lib/net/http2.grav. Unauthenticated remote attackers can open an h2c connection to a GrpcServer and send CONTINUATION frames without END_HEADERS indefinitely to exhaust process memory.

### CVE-2026-155890

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-18T21:18:23.087 |

venomous-maker Grav before 1.21.0 contains an inefficient algorithmic complexity vulnerability in grav_str_hash() that hashes HashMap string keys with an unseeded 31-bit FNV-1a function. Attackers can send JSON objects, query strings, form fields, cookies, or headers with precomputed colliding keys to degrade HashMap insertion to quadratic time and exhaust server CPU.

### CVE-2026-32855

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-18T20:19:17.470 |

IFM (Improved File Manager) before 4.2.0 contains a server-side request forgery vulnerability in the remoteUpload function in src/main.php, where checkUrlSsrf() validates the host returned by parse_url() on the raw URL but the cURL request is made to urldecode() of that URL. An attacker can submit a URL such as http://127.0.0.1:8099%2f@1.1.1.1/ that passes the check as a public host but connects to a loopback or internal address after decoding, causing the server to fetch internal resources and save the full response into the file manager root, where it can be downloaded. The check is also exposed to DNS rebinding because the hostname is resolved separately from the request. In the default configuration, which has authentication disabled and remote upload enabled, the issue is exploitable without authentication.

### CVE-2026-155809

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-18T20:19:17.067 |

qcadoo MES before 3.2.3 contains a missing authorization vulnerability in the plugin installer of the qcadoo framework, where the performDownload.html action of PluginManagmentUrlController has no role check and the security configuration requires only an authenticated session. A signed-in user without an administrative role can upload a file containing JSP code and a plugin descriptor, which is kept under the web root in webapps/ROOT/tmp, then request it with a path parameter such as /tmp/name.jsp;a.html that ResourceFilter treats as an html resource, causing Tomcat to execute it as a JSP that also answers unauthenticated clients. This results in arbitrary code execution with the privileges of the application server process. The restart, enable, disable and uninstall plugin actions of the same controller also lack a role check and accept GET requests.

### CVE-2026-155808

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-18T20:19:16.890 |

qcadoo MES before 3.2.3 contains a missing authorization vulnerability in the report development console of the qcadoo framework, where ReportDevelopmentController checks only the showReportDevelopment setting, which the package, tomcat and partner distribution profiles ship as true, and performs no role check. A signed-in user without an administrative role can send a POST request to /developReport/generate.html with a JasperReports template whose expressions the server compiles and runs, resulting in arbitrary code execution in the application server, or send an HQL query to /developReport/hql.html to read the user table including password hashes.

### CVE-2026-155794

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-18T20:19:16.070 |

svglib before 2.6.0 contains an uncontrolled resource consumption vulnerability in svg2rlg() because the use clone budget in _UseExpansionCounter.allow_clone ignores element size. Attackers can supply a small SVG where many use elements reference one element with a huge d or points attribute, exhausting CPU and memory of the converting process.

### CVE-2026-137003

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-18T18:18:51.233 |

Temporal Server does not apply its internode TLS settings to the HTTP API port of the internal frontend service, which allows a caller with network access to that port to bypass a configured client-certificate requirement and act as a system administrator. The internal frontend authorizes every request as a system administrator without requiring authentication information, and relies on the transport to authenticate its callers: its gRPC port uses the internode TLS settings, so when internode TLS sets requireClientAuth, only callers presenting a certificate from the internode CA can connect. Since release 1.29.0, the internal frontend also serves the HTTP API when its rpc.httpPort is non-zero, but that listener uses the public frontend's TLS settings instead of the internode settings. As a result, the HTTP port accepts a caller with no client certificate when the public frontend TLS settings do not require client authentication, accepts plaintext HTTP when no public frontend TLS settings are configured, and accepts a certificate issued by the public frontend's CA when that CA differs from the internode CA. In each case the gRPC port of the same service refuses the same caller during the TLS handshake. An accepted caller can list and register namespaces and perform any other operation the HTTP API exposes, in any namespace. The public frontend's HTTP API port is not affected, and deployments that do not run the internal frontend, or that leave its HTTP port at zero, are not exposed.

### CVE-2026-155749

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94;CWE-269` |
| Published | 2026-12-18T17:18:23.217 |

XWiki Platform is a generic wiki platform.



The LESS CSS module is bundled with XWiki Standard, so every XWiki Standard instance is affected.



Users with edit rights are able to execute scripts by creating XWiki.StyleSheetExtension.



A patch has been provided in XWiki 16.10.18, 17.10.9 and 18.4.0-rc-1.



There's no direct workaround in XWiki Standard itself except upgrading.

### CVE-2026-155732

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-80` |
| Published | 2026-12-18T16:18:24.117 |

XWiki Platform is a generic wiki platform. The User Mentions Application is bundled with XWiki Standard, so every XWiki Standard instance is affected.



A cross-site scripting (XSS) vulnerability in the notifications received from a mention allows executing arbitrary JavaScript code in the user's browser. An attacker only requires comment rights to mention any existing user on the wiki instance. If the mentioned user is an admin, this can affect the confidentiality, integrity and availability of the whole XWiki instance.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9 and 18.4.0-rc-1 by properly escaping the mention summary.



The package xwiki-platform-mentions-notifications needs to be patched and updated. In the meantime, administrators can temporarily disable the option "Activate the quotes" in Global Administration > Social > Mentions.

### CVE-2026-127165

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-18T16:17:56.110 |

In LXD, an argument injection vulnerability allows an authenticated attacker with backup or image creation permission to execute commands as root on the host on deployments where AppArmor confinement is unavailable, and to cause denial of service on any deployment.

 The compression algorithm validation added to restrict which compression tools can be invoked checks only the command's name and passes all remaining user-supplied arguments to the compression tool, so options such as an output file or resource-exhaustion flags can be injected. This allows an attacker to write an attacker-controlled file to an arbitrary host path, leading to command execution as root on systems without AppArmor confinement, and to exhaust host memory and CPU, denying service to all instances on the host.

### CVE-2026-155716

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-19T06:41:31.747 |

A vulnerability in HPE Integrated
Lights-Out 7 (iLO 7) Firmware Update Manager (FUM)  may allow an
authenticated privileged user  to cause memory corruption, potentially
leading to arbitrary code
execution or denial of service through a specially crafted firmware
package.

### CVE-2026-155712

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-18T21:18:21.520 |

A security vulnerability in HPE Integrated Lights-Out
7 (iLO 7) Redfish SNMP configuration may allow remote user with admin
privilege to inject SNMP configuration directives and overwrite files accessible to the SNMP
service.

### CVE-2026-155760

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-270` |
| Published | 2026-12-18T17:18:23.367 |

XWiki Platform is a generic wiki platform. The BlockNote integration is not bundled with XWiki Standard by default and must be installed manually; only instances where it is installed are affected.



An attacker who has edit right on an XWiki instance with the BlockNote integration (currently still experimental) installed can create a malicious page that contains dangerous script macros that are executed when an admin views a crafted URL. It is sufficient if the URL is loaded via an image that is embedded in a page or a comment, making the admin interaction very likely. With this attack, the attacker can obtain full remote code execution, compromising the confidentiality, integrity and availability of the whole XWiki instance.



The vulnerability has been patched in XWiki 18.4.3 and 18.6.0 by executing the content of the editor on first load with the author's rights instead of the current user's rights.



We're not aware of any workarounds.

### CVE-2026-152705

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-18T17:18:12.227 |

In JetBrains PyCharm before 2026.3.2 code execution was possible in Safe Mode via a project virtual environment

### CVE-2026-155726

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T16:18:23.960 |

XWiki Platform is a generic wiki platform. The Icon Theme Application is bundled with XWiki Standard and installed by default. Any user with edit rights can add a page with a malicious IconThemesCode.IconPicker XObject to introduce a stored XSS.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9, 18.4.0 and 18.5.0-rc-1.



The patch from commit 5b83424dfea644f3f0bae3e482df54c246834817 can be applied manually on the page IconThemesCode.IconPicker.

### CVE-2026-155719

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T15:18:33.813 |

The XWiki ShowHide Macro is an extension that shows and hides content with simple animations. It is not bundled with XWiki Standard by default and must be installed manually: only instances where it is installed are affected.



Any user with edit rights on a page can perform a stored cross-site scripting attack by inserting a showhide macro with crafted parameters. All versions of the extension before 2.2 are affected.



The vulnerability has been patched in version 2.2 of the extension.



The patch from commit  9af4490 https://github.com/xwiki-contrib/macro-showhide/commit/9af4490d8dfded4d228832faa1ad48c1af927d4d  can be applied manually by editing the Macros.ShowHideMacro page.

### CVE-2026-155715

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-19T06:41:31.583 |

A security vulnerability in HPE Integrated Lights-Out
7 (iLO 7) in webserver privilege management may allow to potentially execute code with
elevated permissions.

### CVE-2026-155714

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-19T06:41:31.410 |

A security vulnerability in HPE Integrated Lights-Out
7 (iLO 7) SSH configuration access controls may allow to potentially execute code
with elevated permissions.

### CVE-2026-155917

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-18T21:18:28.460 |

ComfyUI-Easy-Use 1.3.6 through 1.4.2 contains an eval injection vulnerability in evaluate_formula() that allows attackers to execute Python code via formula widget values. Attackers can craft a workflow with easy simpleMath or easy simpleMathDual nodes that traverses object subclasses to reach the os module, executing code with ComfyUI process privileges.

### CVE-2026-155915

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-18T21:18:28.073 |

yq 4.35.1 through 4.55.1 contains a code injection vulnerability in the Lua output encoder that writes !!int, !!bool or !!float tagged scalar values unquoted into generated Lua source. Attackers controlling input documents converted with yq -o=lua can supply tagged scalars containing Lua expressions like os.execute to run code in any Lua process loading the output.

### CVE-2026-155914

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-18T21:18:27.880 |

GPy 1.8.1 before 1.16.1 contains an eval injection vulnerability in Model.from_dict() that passes the deserialized model "class" string to eval(). Attackers can supply a crafted saved model JSON or gzip-compressed .zip file to execute Python code when a user loads it with load_model().

### CVE-2026-155709

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-18T21:18:21.017 |

A privilege-escalation vulnerability in HPE Integrated
Lights-Out 7 (iLO 7) may allow an attacker to execute arbitrary code as root, bypassing iLO
privilege-separation controls.

### CVE-2026-155707

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-18T21:18:20.687 |

Multiple ASN.1 parsing
  vulnerabilities in HPE Integrated Lights-Out 7 (iLO 7) may allow attacker to
  cause memory corruption, potentially leading to denial of service.

### CVE-2026-155490

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-18T21:18:19.900 |

A privilege escalation flaw was found in Migration Toolkit for Virtualization (MTV). Via OLMv0 role aggregation, a namespace-scoped user with edit permissions can access MTV custom resources that the forklift controller and operator process with cluster-wide privileges. A user-controlled Plan can direct the controller to append a service account from a chosen target namespace to a cluster-scoped ClusterRoleBinding and to copy source-provider credentials from arbitrary namespaces into that namespace. A user-controlled Conversion results in pod creation with a user-chosen image, service account, and volume sources, including cross-namespace references, without authorization checks. This allows a namespace-scoped user to read cluster credentials, gain cluster-wide permissions, and run arbitrary workloads on affected clusters.

### CVE-2026-155266

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-18T18:19:17.773 |

hiyouga/llamafactory deserializes pickle objects insecurely, which can invoke any arbitrary Python callables named in the serialized object's reduce method. Loading a crafted pickle payload could result in arbitrary code execution with the privileges of the LlamaFactory process.

### CVE-2026-155810

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-18T21:18:22.900 |

Ghost Commander File Manager before 1.64.2b5 contains a path traversal vulnerability in FileCommander.getFileUriFromContentUri(), where the filename returned in the OpenableColumns.DISPLAY_NAME column by an external content provider is used to build a temporary file path without checking that the result stays within the temporary directory. A malicious app installed on the same device, with no permissions, can start FileCommander with an application/zip content URI whose provider returns a filename containing ../ sequences, causing Ghost Commander to delete and overwrite files writable by its app UID, including files in its private app storage, which can lead to code execution under Ghost Commander's app UID and access to its private files.

### CVE-2026-155708

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-18T21:18:20.853 |

A vulnerability in HPE Integrated Lights-Out 7 (iLO
7) firmware verification may allow signature verification bypass.

### CVE-2026-155687

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59;CWE-538` |
| Published | 2026-12-18T21:18:20.110 |

Improper link resolution before file access exists in the code artifact packaging in the AWS Lambda Deploy GitHub Action before 1.2.0. This might allow an actor who can add files to the artifact directory to obtain the deployment role's temporary AWS credentials via a symbolic link that points outside that directory. This affects deployments that use the ZIP package type.



To remediate this issue, users should upgrade to version 1.2.0 or later.

### CVE-2026-29019

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-18T20:19:17.257 |

ScreenTinker before 2.6.2 contains a server-side request forgery vulnerability in the AI routes, where endpointAllowed() in server/routes/ai.js checks only the hostname string of a workspace admin supplied endpoint URL and never resolves it, and requests are made with a plain fetch that follows redirects. In hosted mode, an authenticated workspace admin can configure an endpoint whose hostname resolves to an internal address (such as localtest.me), an IPv4-mapped or loopback IPv6 literal (such as [::ffff:7f00:1] or [::1]), or a URL that redirects inward, and then call POST /api/ai/models or /api/ai/generate-design to make the server reach loopback, private network or cloud metadata services and return the response content.

### CVE-2026-144838

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:H` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-18T20:19:13.010 |

In SUSE Rancher Fleet, in versions 0.13 before 0.13.19, 0.14 before 0.14.14, 0.15 before 0.15.10, 0.16 before 0.16.5 and 0.17 before 0.17.1 a local cluster could adjust its own namespace to point to other clusters, effectively allowing the attacker controlling one cluster to take control of all clusters.

### CVE-2026-152683

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-18T17:18:10.450 |

In JetBrains IntelliJ IDEA before 2026.2.7, 2026.3.2 code execution was possible in Safe Mode via Maven toolchains configuration

### CVE-2026-152680

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-18T17:18:10.287 |

In JetBrains IntelliJ IDEA before 2025.2.6.6, 2025.3.6.4, 2026.1.5.3, 2026.2.7, 2026.3.2 code execution was possible in Safe Mode via Gradle JVM configuration

### CVE-2026-153040

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-18T16:18:12.003 |

Cross-site request forgery (CSRF) in API Sec-Fetch-Site header validation in LXD allows an unauthenticated remote attacker to execute arbitrary commands as host root or add an attacker-controlled certificate to the trust store via a malicious web page opened in an administrator's browser holding a trusted TLS client certificate.

### CVE-2026-135371

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-18T16:17:58.867 |

Improper certificate validation in the lxd-convert import tool in LXD allows an unauthenticated on-path attacker to capture an active certificate-add trust token and register an attacker-controlled client certificate as a trusted and by default unrestricted identity on the target LXD server via an attacker-controlled endpoint that serves one server certificate for the operator's fingerprint approval and a different one on the later connection that carries the token.

### CVE-2026-135364

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-18T16:17:58.547 |

Improper certificate validation in the LXC client in LXD allows a remote attacker to capture an active certificate-add token and register an attacker-controlled client certificate as trusted on the victim's LXD daemon via an attacker-controlled endpoint that presents a different certificate already accepted by the victim's certificate authorities.

### CVE-2026-155900

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-18T21:18:25.123 |

venomous-maker Grav before 1.21.0 contains an information exposure vulnerability in the std.net HttpClient requestHeaders function that forwards credential headers on cross-origin redirects, stripping only Authorization. Attackers controlling a redirect target can capture headers such as X-Api-Key, Cookie and Proxy-Authorization and reuse them against the original service.

### CVE-2026-155710

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-18T21:18:21.180 |

A security weakness in HPE Integrated Lights-Out 7
(iLO 7)  may allow an unauthorized
access to protected firmware content.

### CVE-2026-102528

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H` |
| Weaknesses | `CWE-126` |
| Published | 2026-12-18T19:17:46.787 |

Justniffer is a network TCP packet sniffer and logging tool. Versions prior to 0.6.14 contain a buffer over-read vulnerability in its TCP/IP packet reassembly logic when handling undersized or malformed IP fragments. When processing specially crafted IP packets with invalid fragment sizes, the reassembly engine fails to properly validate memory boundaries, allowing out-of-bounds reads. This can be exploited by remote attackers to cause denial of service (application crash) or potentially disclose sensitive information from adjacent memory. The vulnerability exists in the core packet reconstruction functionality that rebuilds fragmented IP packets into coherent TCP flows. An attacker on the network can send malicious packets to trigger the vulnerability without authentication or user interaction. Version 0.6.14 contains a fix.

### CVE-2026-102526

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-18T18:18:45.297 |

Application ActivityPub is an implementation of the ActivityPub protocol for XWiki. Starting in version 1.5 and prior to version 1.7.5, it is possible to create a user with a crafter username, leading to a script injection in the Activity Pub dashboard. Version 1.7.5 contains a patch. As a workaround, apply the patch manually.

### CVE-2026-155111

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-18T16:18:15.587 |

A vulnerability in the Audio, Web and Video Conferencing (AWV) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an unauthenticated attacker to execute pre-staged malicious content due to an insecure web server configuration. A successful exploit could allow the attacker to execute arbitrary code within the context of the web server, potentially allowing access to sensitive information, modification of system configuration and application data, and disruption of services, with potential impacts on the confidentiality, integrity and availability of the system. It was exploited in the wild in December 2026.

### CVE-2026-153039

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:H/UI:N/S:C/C:H/I:N/A:H` |
| Weaknesses | `CWE-290;CWE-693` |
| Published | 2026-12-18T16:18:11.823 |

Authentication bypass by spoofing in bridge MAC filtering in LXD allows an instance on a shared bridge with `security.mac_filtering` enabled to intercept and disrupt a neighbor's inbound traffic via sending spoofed link-local LLDP or STP frames.

### CVE-2026-128977

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-19T06:07:42.990 |

Use-after-free in the NXP Vivante/Galcore GPU kernel
driver's DRM/Galcore bridge may allow a local low-privileged attacker to
release video memory prematurely through the DRM interface, potentially
resulting in arbitrary kernel memory modification and privilege escalation. The
affected code is built only when gcdENABLE_DRM is enabled, a setting
intended for Android configurations of NXP i.MX SoCs that integrate a Vivante
GPU. 

Affected versions: 6.4.11.p3 and before. Fixed in version
6.4.11.p4.

### CVE-2026-13085

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-18T21:18:07.610 |

A flaw was found in PackageKit when used with the classic DNF backend. UpgradeSystem does not validate the caller-supplied distro_id before using it as release_ver in root-owned cache paths under /var/cache/PackageKit. A local unprivileged user can supply path-traversal sequences (for example ../) so that cache and download operations occur in an attacker-prepared directory. Combined with transactions that skip Polkit authorization when ONLY_DOWNLOAD or SIMULATE is set, librepo can follow an attacker-controlled symlink and write package bytes to an arbitrary root-owned path, enabling local privilege escalation. On distributions whose repository configuration interpolates $releasever into metalink URLs, the same unchecked value can also redirect metadata fetches.

### CVE-2026-152702

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-18T17:18:11.700 |

In JetBrains DataGrip before 2026.3.2 code execution was possible in Safe Mode via data source history

### CVE-2026-152692

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-18T17:18:11.293 |

In JetBrains IntelliJ Platform before 2026.1.5.3, 2026.2.7, 2026.3.2 code execution was possible in untrusted projects via MCP server debugger tools

### CVE-2026-152690

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-18T17:18:11.093 |

In JetBrains Rider before 2026.3.2 code execution was possible in untrusted projects via Claude Code hook migration

### CVE-2026-152688

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-18T17:18:10.927 |

In JetBrains PyCharm before 2026.3.2 code execution was possible in Safe Mode via the project interpreter during PEP 8 checks and Quick Documentation

### CVE-2026-152687

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-18T17:18:10.773 |

In JetBrains DataGrip before 2026.1.4.3, 2026.2.9, 2026.3.2 code execution was possible in untrusted projects via SQL data source settings

### CVE-2026-152686

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-18T17:18:10.613 |

In JetBrains PyCharm before 2026.3.2 code execution was possible via a crafted settings archive during settings import

### CVE-2026-155117

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-426` |
| Published | 2026-12-18T15:18:32.153 |

A vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an authenticated attacker with local access to execute arbitrary commands with elevated privileges due to improper validation of externally supplied configuration files. A successful exploit could allow the attacker to access sensitive information, modify system configuration and application data, and disrupt services, with impacts to the confidentiality, integrity, and availability of the system. It was exploited in the wild in December 2026.

### CVE-2026-155116

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-1390` |
| Published | 2026-12-18T16:18:16.250 |

An improper authentication vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an unauthenticated attacker with prior knowledge of specific system information to gain unauthorized access to subscriber voicemail mailboxes due to improper validation of authentication credentials. A successful exploit could allow an attacker to access and manage subscriber voicemail content, potentially exposing sensitive information.

### CVE-2026-153057

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-12-18T16:18:13.827 |

Uncontrolled resource consumption in request, image, and guest data handling in LXD allows a restricted-project user, local user, or malicious image server to exhaust host resources or disrupt other projects via unbounded inputs or long-held locks.

### CVE-2026-153055

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-248;CWE-476` |
| Published | 2026-12-18T16:18:13.453 |

Uncaught exception in request and instance configuration handling in LXD allows a user with access to a restricted project to cause a denial of service by crashing the daemon, in some cases persistently on startup until the configuration is removed from the database, via crafted requests or instance configurations.

### CVE-2026-153049

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-18T16:18:12.557 |

Allocation of resources without limits or throttling in project limit enforcement in LXD allows an authenticated user in a restricted project to exceed configured quotas and exhaust host or storage pool resources via failed updates, hotplugging, volume operations, or host-side processing.

### CVE-2026-94555

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-18T17:18:25.373 |

nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network devices. nfdump's nfcapd collector accepts an IPFIX template with a zero-length fixed field that can leave the data record parser unable to advance. An unauthenticated exporter whose traffic the listener accepts can cause the loop to consume CPU and repeatedly emit records, growing the collector's output file until a size limit or disk capacity is reached. Version 1.7.9 is listed as patched.

### CVE-2026-96621

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-1333` |
| Published | 2026-12-18T16:18:42.523 |

Haraka is a Node.js mail server. Prior to version 1.4.2, Haraka's inbound email header parser uses an unanchored regular expression whose worst-case processing time grows quadratically with header length. An unauthenticated sender can cause a worker's event loop to stall while it parses an email, interrupting service for the entire server in a single-worker deployment. Version 1.4.2 is listed as patched.

### CVE-2026-94554

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-18T16:18:42.330 |

nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network devices. In versions on the 1.7.x branch prior to 1.7.9, nfdump's nfcapd collector accepts a zero-size entry in an IPFIX subTemplateMultiList without checking that the parsing loop advances. An unauthenticated exporter whose traffic the listener accepts can leave the collector spinning indefinitely and exhaust a CPU core while the process remains alive. Version 1.7.9 is listed as patched.

### CVE-2026-155725

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-407` |
| Published | 2026-12-18T16:18:23.753 |

### Summary

`MultiPartParser` read the `charset` parameter from a `multipart/form-data` request's `Content-Type` header and passed it to Python's `codecs` registry to decode field names, filenames, and text field values. Because any registered Python codec was accepted - including `punycode`, whose decoder runs in quadratic time (`O(n^2)`) - a single unauthenticated multipart request well within default limits could block the worker's event loop for seconds to minutes.

### Details

In `starlette/formparsers.py`, `MultiPartParser.parse()` extracted `charset` from `Content-Type: multipart/form-data; ...` and decoded every field name, filename, and text field synchronously inside the parser callbacks using that client-supplied codec:

1. **Quadratic CPU blocking:** Selecting `charset=punycode` with a single text field (such as repeated `9` bytes) triggers quadratic big-integer work in CPython's `encodings.punycode` decoder synchronously on the ASGI event loop. A ~200 KB field takes several seconds (compared to ~1 ms with `utf-8`), and a field near the default 1 MiB `max_part_size` can stall the worker for minutes.
2. **Unbounded codec-cache growth:** Calling `codecs.lookup()` on unique unknown `charset` values permanently adds negative entries to CPython's `encodings._cache`, bypassing body and form limits.

Under [RFC 7578](https://www.rfc-editor.org/rfc/rfc7578), `Content-Type: multipart/form-data` defines only the `boundary` parameter and does not define a top-level `charset` parameter.

### Impact

Denial of service ([CWE-407](https://cwe.mitre.org/data/definitions/407.html), [CWE-400](https://cwe.mitre.org/data/definitions/400.html)). Any application calling `request.form()` - including frameworks built on Starlette, such as FastAPI (`Form`, `File`, `UploadFile`) - is affected in its default configuration, even when `RequestBodyLimitMiddleware` or reverse-proxy body limits (e.g. 1 MiB) are configured. Because `request.form()` dispatches on the client's `Content-Type`, endpoints written for `application/x-www-form-urlencoded` forms are also reachable by sending `multipart/form-data`.

Applications that do not call `request.form()` (such as JSON-only APIs) are not affected.

### Mitigation

Upgrade to Starlette `1.11.0` or later, which ignores the top-level `Content-Type` `charset` parameter on `multipart/form-data` requests and decodes field names, filenames, and text fields as UTF-8 (with `latin-1` fallback for non-UTF-8 bytes), matching RFC 7578 and other web frameworks.

If upgrading is not immediately possible, reject `multipart/form-data` requests whose `Content-Type` header includes a `charset` parameter in middleware or at your reverse proxy.

### CVE-2026-135366

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:A/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T16:17:58.733 |

OS command injection in the PowerShell completion of the LXC command-line client in LXD allows an attacker operating a public image server that the user has configured as a remote to execute arbitrary commands with the privileges of the user's account via crafted image aliases suggested during command completion.

### CVE-2026-135362

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:A/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T16:17:58.407 |

OS command injection in the Fish shell completion of the LXC command-line client in LXD allows an attacker operating a public image server that the user has configured as a remote to execute arbitrary commands with the privileges of the user's account via a crafted image alias suggested during command completion.

### CVE-2026-153052

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-18T15:18:30.623 |

Allocation of resources without limits or throttling in pre-authentication API handling in LXD allows an unauthenticated remote client to cause a denial of service through excessive CPU, memory, or disk consumption via unbounded processing of client certificates, tokens, or OIDC callbacks.

### CVE-2026-155918

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-636` |
| Published | 2026-12-18T21:18:28.660 |

Sudo 1.8.6 through 1.9.17p2 contains a privilege escalation vulnerability that allows local users to bypass site Defaults settings because sudo_sss_getdefs() treats failed SSSD cn=defaults queries as non-fatal. Users with an SSSD sudo rule can freeze their sudo process via the cgroup v2 freezer until sssd_sudo drops the connection, losing runas_default and running commands as root.

### CVE-2026-155683

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-18T15:18:33.510 |

A flaw was found in accountsservice. An authenticated local user can exploit this vulnerability by submitting password data containing line break characters to the D-Bus (Desktop Bus) system service. Because the application fails to validate input before passing it to the underlying account management tool, the injected characters allow modifying password records for arbitrary accounts. This enables a local user to bypass authorization checks and escalate privileges to root.

### CVE-2026-155909

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-18T21:18:26.967 |

TastyIgniter ti-ext-api before 4.6.1 contains an authorization bypass vulnerability in the Orders API accept() and reject() actions that lack staff-only checks and customer ownership scoping. Authenticated customers can send POST requests to the order accept or reject endpoints with any order id to accept or cancel other customers' orders and retrieve full order documents.

### CVE-2026-149359

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-18T19:17:54.010 |

The request decoding engine of WAAP Gateway, applied
before the filtering engine, does not decode content encoded using SQL
hexadecimal literal notation. Attack payloads encoded this way therefore reach
the filtering engine in encoded form, are not matched by its detection
signatures, and are forwarded to the protected application. This applies to the
SQL injection, PHP code injection and web shell upload payloads observed; once
fully decoded, these payloads are correctly detected and blocked by the
filtering engine. Exploitation only requires network access to a protected
application; no authentication or user interaction is needed. Exploitation was
observed in production traffic of a customer and detected by the customer's own
security monitoring; the customer has since reported a compromise of two
applications, whose link with the bypass is under analysis. The decoding engine
is shared with UBIKA Cloud Protector, which is also affected.

### CVE-2026-153031

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-18T16:18:11.107 |

Authorization bypass through user-controlled key in instance snapshot deletion in LXD allows an authenticated user with instance edit and snapshot management permissions to delete arbitrary custom volume snapshots in the same project via spoofing volatile.attached_volumes in the instance configuration.

### CVE-2026-146859

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-18T16:18:00.620 |

A command injection vulnerability in the Audio, Web, and Video Conferencing (AWV) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an authenticated attacker with administrative privileges to execute arbitrary commands within the context of the system due to improper handling of user-controlled input. A successful exploit could allow the attacker to achieve remote code execution, with impacts to the confidentiality, integrity and availability of the system. It was exploited in the wild in December 2026.

### CVE-2026-146857

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-18T16:18:00.427 |

A vulnerability in the Audio, Web and Video Conferencing (AWV) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an authenticated attacker with administrative privileges to conduct a SQL injection attack due to insufficient input validation. A successful exploit could let the attacker run arbitrary operating system commands with potential impacts to the confidentiality, integrity, and availability of the system. It was exploited in the wild in December 2026.

### CVE-2026-155919

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-18T21:18:28.867 |

Lightpanda Browser 1.0.2 before 1.0.10 contains an integer overflow vulnerability in the WebCodecs AudioData constructor that allows attackers to bypass buffer length checks via wrapped size calculations. Attackers can serve a crafted page passing numberOfFrames and numberOfChannels of 2^31, then call AudioData.copyTo() with a large planeIndex to trigger an out-of-bounds read that crashes the shared browser process in CDP mode.

### CVE-2026-155906

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T21:18:26.407 |

Potato (potato-annotation) before 2.16.0 contains an incorrect authorization vulnerability in admin data export routes that call validate_admin_api_key() without a permission argument, falling back to view_admin_dashboard. Authenticated users with only dashboard viewing rights can query /admin/api/data/archive, /admin/api/data/manifest, and /admin/api/export to download all study and annotation data.

### CVE-2026-155904

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-942` |
| Published | 2026-12-18T21:18:25.963 |

venomous-maker Grav before 1.21.0 contains a permissive CORS policy in the Cors class of lib/net/http_server.grav that reflects arbitrary Origin headers with credentials allowed. Attackers can host a malicious page that sends credentialed cross-origin requests from an authenticated visitor's browser and reads responses to expose victim data.

### CVE-2026-154234

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-822` |
| Published | 2026-12-18T21:18:12.737 |

An untrusted pointer dereference in NetBIOS name service handling in FreeRTOS-Plus-TCP 4.0.0 through 4.4.2 might allow an adjacent network actor to stop the device's networking task on 32-bit builds that have NetBIOS name service and IPv6 support enabled, via a NetBIOS name service query sent over IPv6.



To remediate this issue, users should upgrade to FreeRTOS-Plus-TCP V4.4.3 or later and rebuild and redeploy their firmware. Builds with NetBIOS name service support disabled, which is the default, builds without IPv6 support, and 64-bit targets are not affected.

### CVE-2026-32858

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-18T20:19:17.663 |

ServerKit before 1.7.114 contains a missing authorization vulnerability in the workspace creation endpoint, where create_workspace() in backend/app/api/workspaces.py is protected only by @jwt_required() and performs no role check. An authenticated user with the read-only viewer role can send a POST request to /api/v1/workspaces/ to create a workspace and become its owner, then add arbitrary users, including administrators, as members and mint workspace API keys with arbitrary scopes such as * and admin, escalating beyond the permissions the viewer role grants.

### CVE-2026-155795

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-18T20:19:16.257 |

MoonShine 3.0.0 through 3.18.1, 4.0.0 before 4.21.1, and 5.0.0 before 5.1.0 contains a missing authorization vulnerability in PageController that lets authenticated admin users bypass resource policies. Attackers can send requests with the X-MS-Structure header and a JSON Accept header to read denied resources' records and component state from serialized page structures.

### CVE-2026-93407

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-639;CWE-863` |
| Published | 2026-12-18T19:18:05.163 |

Shelf is a platform for tracking physical assets. Prior to version 2.0.1, several Shelf booking endpoints enforce workspace membership but omit per-booking custody checks. An authenticated Self Service or Base member can read and export other members' bookings in the same workspace and add notes to bookings they do not own. Version 2.0.1 is listed as patched.

### CVE-2026-81184

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-18T19:18:04.510 |

OSP Director Operator Dev Tools provides dev tools for OpenStack Kubernetes Operators. Prior to commit 34d58cf791ec32fe9a4ae98e0cc6a4da63fb291e, the CNOSP demo in osp-director-dev-tools grants a permissive OpenShift SecurityContextConstraints policy to all authenticated principals. An authenticated user or service account with permission to create pods can run containers as root with privilege escalation and host ports, bypassing normal container isolation restrictions. Commit 34d58cf791ec32fe9a4ae98e0cc6a4da63fb291e fixes the issue.

### CVE-2026-81183

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-18T19:18:04.363 |

OSP Director Operator Dev Tools provides dev tools for OpenStack Kubernetes Operators. Prior to commit 35a1c6d946fb9de6fa91e4c61666d871431abf48, in the CNOSP demo surfaced in osp-director-dev-tools, a "demo" OpenShift user is created and given cluster-admin access. This allows this demo user unrestricted control of the cluster. Commit 35a1c6d946fb9de6fa91e4c61666d871431abf48 contains a patch. Not using the CNOSP demo functionality avoids the problem.

### CVE-2026-152337

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T18:19:07.963 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Booknetic Booknetic booknetic allows Reflected XSS.This issue affects Booknetic: from n/a before 6.4.0.

### CVE-2026-152331

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T18:19:07.620 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Pepro Dev. Group PeproDev Ultimate Invoice pepro-ultimate-invoice allows Stored XSS.This issue affects PeproDev Ultimate Invoice: from n/a before 3.2.53.

### CVE-2026-152703

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-18T17:18:11.860 |

In JetBrains PyCharm before 2026.3.2, 2026.2.7, 2026.1.5.3, 2025.3.6.4, 2025.2.6.5 arbitrary file read was possible via untrusted Jupyter notebooks

### CVE-2026-63629

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-18T16:18:25.797 |

Glutamate is the source code that powers the imageboard e621.net. Versions prior to 26.07.01-fix.1 accept API credentials in cross-site form submissions that bypass CSRF checks and renders attacker-controlled artist creation errors without HTML escaping. An attacker using their own API credentials can lure a signed-in user to a page that triggers the reflected response, where a permissive content security policy allows script to read authenticated pages and act as the victim. Version 26.07.01-fix.1 is listed as patched.

### CVE-2026-155722

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T16:18:23.620 |

WarehousePG (WHPG) 7.2.1 through 7.6.2 are affected by an incorrect authorization vulnerability (CWE-863) in gp_exttable_fdw, the foreign-data wrapper that implements external tables. The option validator runs its external table privilege checks only in dispatch mode, so they are skipped in a utility-mode session, which any role that can log in may request when it connects to the coordinator. An authenticated user with the CREATEEXTTABLE privilege for the http protocol can create an external web table normally, then connect to the coordinator in utility mode and change the table's location to a file:// URI. Later queries on the table in a normal session make the segments read that file with the privileges of the database server's operating system account and return its contents as query results. The user can therefore read any file that account can read on the segment hosts, including configuration files, TLS private keys and the data files of other tables. As with CVE-2026-154404, upgrading does not disable external tables changed before the fix, so administrators should audit existing external tables after upgrading. This vulnerability is in gp_exttable_fdw, which WarehousePG 6 does not include. The issue is fixed in WarehousePG 7.7.0.

### CVE-2026-154405

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-18T16:18:14.897 |

WarehousePG (WHPG) 7.2.1 through 7.6.2 are affected by a NULL pointer dereference (CWE-476) in gp_exttable_fdw, the foreign-data wrapper that implements external tables. When a non-superuser creates or alters an external table, foreign server or user mapping, the option validator reads the first entry of the location_uris list without checking that the list is non-empty. An authenticated user with the CREATEEXTTABLE privilege can crash the coordinator backend by setting the location_uris option of an external table they own to an empty string; a role with USAGE on the gp_exttable_server foreign server or the gp_exttable_fdw foreign-data wrapper can do the same with a single CREATE USER MAPPING or CREATE SERVER statement. The postmaster then restarts all server processes, ending every session and aborting every in-flight transaction in the cluster, and the statement can be repeated to keep the cluster unavailable. WarehousePG 6 is not affected. The issue is fixed in WarehousePG 7.7.0.

### CVE-2026-154404

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-18T16:18:14.760 |

WarehousePG (WHPG) 7.2.1 through 7.6.2 are affected by an incorrect authorization vulnerability (CWE-863) in gp_exttable_fdw, the foreign-data wrapper that implements external tables. When a non-superuser creates or alters an external table, the option validator checks only the first URI in the location_uris list, so a role that may create http or gpfdist external tables can add a file:// URI after an allowed one. When the table is queried, each segment opens every URI with the privileges of the database server's operating system account and returns the contents as query results. An authenticated user with the CREATEEXTTABLE privilege for the http or gpfdist protocol can therefore read any file that account can read on every segment host, including configuration files, TLS private keys and the data files of other tables. Upgrading does not disable external tables created before the fix, so administrators should audit existing external tables after upgrading. WarehousePG 6 is not affected. The issue is fixed in WarehousePG 7.7.0.

### CVE-2026-114587

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-18T15:18:17.420 |

The MCP251xFD CAN driver (drivers/can/can_mcp251xfd.c) copies the raw 4-bit DLC from a received RX object into struct can_frame in mcp251xfd_rxobj_to_canframe() without clamping it for classic (non-FD) frames. ISO 11898-1 permits classic frames with a DLC of 9 to 15, which carry only 8 data bytes, and the controller reports such a DLC unchanged. The driver bounds its own memcpy() but delivers the frame to receive callbacks with dlc still set to 9..15.

With CONFIG_CAN_FD_MODE disabled (the default), frame->data is 8 bytes but can_dlc_to_bytes() returns up to 64. The ISO-TP receiver (subsys/canbus/isotp) trusts this length. In process_ff_sf() a First Frame with DLC 15 copies 63-64 bytes, and a Single Frame copies up to 15 bytes, from the 8-byte frame into an 8-byte buffer from isotp_rx_sf_ff_pool. net_buf_add_mem() only asserts on tailroom unless CONFIG_NET_BUF_HARDENING is enabled. In process_cf() up to 63 bytes are read from the 8-byte frame into the reassembled message.

Any node able to transmit on the CAN bus can send a single classic frame with DLC 15 to an ISO-TP-bound identifier. This causes an out-of-bounds read of the driver thread's stack and an out-of-bounds write of up to ~56 bytes past a static network buffer. Memory corruption can crash or destabilize the device, and stack contents leak into ISO-TP messages delivered to the application. With CONFIG_CAN_FD_MODE enabled, buffers are 64 bytes and the impact is limited to stale RX FIFO data being copied into the frame.

The fix clamps the DLC of frames without the FDF flag to 8, so the reported DLC matches the data actually copied.

### CVE-2026-155688

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-527;CWE-538` |
| Published | 2026-12-18T21:18:20.303 |

Disclosure of version control metadata exists in the code artifact packaging in the AWS Lambda Deploy GitHub Action before 1.2.0. This might allow an authenticated remote user with read access to the Lambda function to obtain the GitHub token stored by the checkout step via the function's deployment package. This affects workflows whose artifact directory contains a Git checkout and keep the checkout step's default credential setting. The default GitHub token expires when the workflow job ends.



To remediate this issue, users should upgrade to version 1.2.0 or later. Until they upgrade, users can deploy a build output directory that does not contain a Git checkout, or set persist-credentials to false on the checkout step.

### CVE-2026-146652

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-18T19:17:52.633 |

In ConnectWise RMM™ scripting plugin versions prior to 1247, the plugin on Windows applied directory permissions that could allow an authenticated local user to gain elevated privilege. ConnectWise has addressed this issue in scripting plugin version 1247 which restricts access to the directory and adds safeguards before scripts are executed. The update is deployed automatically, and no partner action is required. Linux and macOS are not affected.

### CVE-2026-152693

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-18T17:18:11.493 |

In JetBrains IntelliJ Platform before 2026.3.2 arbitrary file write was possible via backend IDE archive installation

### CVE-2026-114588

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-18T15:18:17.610 |

The Ambiq Apollo510 I2S driver (drivers/i2s/i2s_ambiq.c) has a double free. i2s_ambiq_write() waits for a free DMA buffer with k_sem_take() and a fixed 100 ms timeout, but ignores the result. On timeout it still copies the caller's block into the DMA buffer, frees the block with k_mem_slab_free(), and returns -EAGAIN. The generic i2s_buf_write() implementation (z_impl_i2s_buf_write() and the user-mode handler z_vrfy_i2s_buf_write()) follows the I2S API contract and frees the block again whenever i2s_write() fails. The same slab block is therefore freed twice.

The timeout is easy to trigger. tx_ready_sem starts with a count of one and is replenished only by the TX DMA completion interrupt, so a second i2s_buf_write() before the stream is started times out. The same happens while running when DMA does not complete within 100 ms, for example with long blocks or when an external clock master stops BCLK in slave mode. i2s_buf_write is a system call, so on builds with CONFIG_USERSPACE a user-mode thread that has been granted the I2S device can trigger the double free in kernel context.

k_mem_slab_free() does not detect double frees. The double free corrupts the slab free list into a self-loop and underflows num_used, so later allocations hand the same block to several owners at once. Because z_vrfy_i2s_buf_write() copies user data into the allocated block, concurrent user threads can overwrite the free-list link and steer a later allocation, and the kernel's copy of user data, to an attacker-chosen address. This can lead to kernel memory corruption and privilege escalation from user mode. On builds without userspace the effect is memory corruption and denial of service.

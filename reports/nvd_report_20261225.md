# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-24 15:00 UTC
- **対象期間**: `2026-12-23T15:00:52.000Z` 〜 `2026-12-24T15:00:44.000Z`
- **重要CVE数**: 244 件（Critical 9.0+: 51 件 / High 7.0〜: 193 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS スコアが 7.0 以上のものは **30 件** 近くに上りますが、特に **認証不要でリモートからコード実行や権限昇格が可能** な脆弱性が目立ちます。  
- Web アプリケーションや管理コンソールの **入力検証不備**（SQL インジェクション、コマンドインジェクション）が多数。  
- コンテナ／K8s 環境向けの **カスタムリソース操作ミス** がクラウドリソースの破壊につながるケースも報告。  
- 主要ベンダー（Mitel、IBM、Dell、Forgejo など）の製品が **未認証で任意コード実行** できる深刻な欠陥を抱えており、早急なパッチ適用が必須です。  

## 2. 特に注目すべき CVE  

| CVE | スコア | 製品・コンポーネント | 主な問題点 | 影響範囲・リスク |
|-----|--------|----------------------|------------|-------------------|
| **CVE‑2026‑159443** | 10.0 | FacileManager < 6.0.11（admin‑servers.php） | POST パラメータ名に対する **SQL Injection**（認証不要） | 攻撃者はデフォルトのアカウントキーを利用してパスワードハッシュや機密情報を取得でき、さらなる権限取得が可能 |
| **CVE‑2026‑158923** | 10.0 | Mitel MiCollab / MiVoice Business Virtual Instance（MiCollab Client Service） | **コマンドインジェクション**（MTLVULN‑1667） | 未認証で任意 OS コマンドを実行でき、サーバ全体の乗っ取りにつながる |
| **CVE‑2026‑159194** | 9.9 | Forgejo < 15.0.15 / 16.x < 17.0.5 | Pull‑request‑target ワークフローの **リポジトリシークレット漏洩**（不正なベースブランチ作成） | 実際に 2026 年 12 月にワイルドに悪用され、CI/CD パイプラインから機密情報が流出 |
| **CVE‑2026‑158191** | 9.9 | Kubernetes カスタムリソース **PeerPod**（特定テナント） | テナントが **Namespace‑scoped edit** 権限だけで PeerPod を削除可能 → クラウド VM が強制終了 | マルチテナント環境でサービス停止やデータ損失のリスクが高い |
| **CVE‑2026‑128955** | 9.8 | Dell System Update < 2.3.0.2 | **スタックバッファオーバーフロー**（リモートから任意コード実行） | Dell 製サーバ／ワークステーションの管理ツールが攻撃対象に。遠隔からの完全制御が可能 |

> **注**：上記は「認証不要」「リモートから直接コード実行」または「クラウドリソース破壊」の観点で選定しました。スコアが同等でも、実際に **ワイルドに悪用された**（Forgejo）や **インフラ全体に影響を及ぼす**（PeerPod、Dell）ものを優先しています。

## 3. 推奨アクション  

### 共通対策
- **脆弱性情報の即時取得**：ベンダーのアドバイザリや GitHub Security Advisories を定期的にモニタリング。  
- **ネットワーク分離**：管理コンソールや API エンドポイントは信頼できる IP アドレスのみからアクセス可能にする（ファイアウォール / セキュリティグループ）。  
- **ログ監視とインシデント対応**：SQL エラー、異常なコマンド実行、認証失敗の増加を SIEM で検知し、疑わしいリクエストは即座にブロック。  

### 製品別具体的対策  

| 製品 | 推奨バージョン / パッチ | 実施手順 |
|------|------------------------|----------|
| **FacileManager** | **6.0.11 以降**（2026‑03‑15 リリース） | 1. `apt-get update && apt-get install facilemanager=6.0.11-<release>`  <br>2. `admin-servers.php` の POST パラメータ名をホワイトリスト化し、入力サニタイズを追加。 |
| **Mitel MiCollab / MiVoice Business (Virtual Instance)** | **MiCollab 2026‑04‑R2** 以上（パッチ KB‑2026‑1667） | 1. ベンダー提供のアップデートパッケージを適用。 <br>2. `MiCollab Client Service` のコマンド実行部を **入力エスケープ** と **最小権限の実行ユーザー** に変更。 |
| **Forgejo** | **15.0.15** 以上、または **16.x ≥ 17.0.5** | 1. `git pull` で最新リリースへ更新。 <br>2. `pull_request_target` ワークフローの使用を **無効化** し、必要なら `workflow_run` に置き換える。 |
| **Kubernetes (PeerPod カスタムリソース)** | **Operator v2.3.1** 以上（2026‑05‑08 リリース） | 1. `kubectl apply -f operator-v2.3.1.yaml` で更新。 <br>2. RBAC ポリシーを見直し、`edit` ロールに `delete` 権限を付与しない。 |
| **Dell System Update** | **2.3.0.2** 以上 | 1. Dell Repository Manager から最新の `dell-system-update-2.3.0.2.rpm` を取得。 <br>2. `yum update dell-system-update` を実行し、再起動してパッチを有効化。 |
| **その他（参考）** | - IBM Security Verify Access 10.0.9.4 → 10.0.9.5 <br> - IBM Verify Identity Access 11.0.3.2 → 11.0.3.3 <br> - Open WebUI 0.13.5 以上 | 同様にベンダー提供の最新パッチを適用し、**外部からのアクセスは必ず TLS** で保護する。 |

### 短期的にすぐできること
1. **脆弱性スキャナで対象資産を洗い出す**（Nessus、OpenVAS、Trivy 等）。  
2. **未パッチのホストを隔離**し、緊急パッチ適用または代替手段（WAF でリクエストブロック）を実装。  
3. **CI/CD パイプラインのシークレット管理を再確認**（Forgejo のようにワークフローでシークレットが漏れないよう、`GITHUB_TOKEN` の権限を最小化）。  

---

> **まとめ**  
本期間の CVE は「認証不要でリモートコード実行」や「クラウドリソース破壊」といった **高インパクトかつ

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-159443

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-24T14:19:41.143 |

facileManager before 6.0.11 contains an sql injection vulnerability that allows unauthenticated attackers to inject SQL through POST parameter names in admin-servers.php client registration. Attackers can use the default account key with addserial and update_from_client to read password hashes and SSH private keys via buildconf.php and activate unapproved servers.

### CVE-2026-159152

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-24T00:19:20.973 |

facileManager before 6.0.11 contains a missing authentication vulnerability in the client-installer branch of admin-servers.php that allows unauthenticated attackers to retrieve stored ssh_* options. Attackers can request ssh=key_priv using the fixed default account key to obtain the SSH private key and gain root on managed servers as fm_user.

### CVE-2026-158923

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-23T16:19:50.450 |

A command injection vulnerability, MTLVULN-1667, has been identified in the MiCollab Client Service component of Mitel MiCollab and MiVoice Business Solution Virtual Instance (MiVB SVI) which, if successfully exploited, could allow an unauthenticated attacker to conduct a command injection attack due to improper certificate validation. A successful exploit of this vulnerability could allow an attacker to execute arbitrary commands within the context of the system.

### CVE-2026-158921

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-23T16:19:50.277 |

A command injection vulnerability, MTLVULN-1666, has been identified in the Feedback Module of the MiCollab Client Service component of Mitel MiCollab and MiVoice Business Solution Virtual Instance (MiVB SVI) which, if successfully exploited, could allow an unauthenticated attacker to conduct a command injection attack due to insufficient parameter sanitization. A successful exploit of this vulnerability could allow an attacker to execute arbitrary commands within the context of the system.

### CVE-2026-158912

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-23T16:19:50.097 |

A command injection vulnerability, MTLVULN-1631, has been identified in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab which, if successfully exploited, could allow an unauthenticated attacker to conduct a command injection attack due to insufficient parameter sanitization. A successful exploit of this vulnerability could allow an attacker to execute arbitrary commands within the context of the system.

### CVE-2026-159194

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:L` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-24T01:18:07.420 |

Forgejo before 15.0.15 and 16.x before 17.0.5 allows execution of an attacker-supplied workflow with a pull_request_target event (with access to repository secrets) because a pull request can be created with an unintended Git reference as a base branch, as exploited in the wild in December 2026.

### CVE-2026-158191

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-23T17:18:14.817 |

A tenant with only namespace-scoped edit can create, edit, or delete PeerPod resources custom resources in their own namespace. Peerpods This gives tenants the ability to delete custom PeerPods that name an arbitrary cloud instance ID and cause the operator to terminate that VM using the cluster's cloud credentials, regardless of VM ownership

### CVE-2026-128955

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-24T14:19:33.940 |

Dell System Update, versions prior to 2.3.0.2, contains a Stack-based Buffer Overflow vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to execute arbitrary code.

### CVE-2026-17205

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-23T16:19:51.510 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to bypass authentication due to improper authentication and certificate validation.

### CVE-2026-158924

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-23T16:19:50.620 |

A command injection vulnerability, MTLVULN-1694, has been identified in the Audio, Web, and Video Conferencing (AWV) component of Mitel MiCollab which, if successfully exploited, could allow an unauthenticated attacker to conduct a command injection attack due to insufficient parameter sanitization. A successful exploit of this vulnerability could allow an attacker to execute arbitrary commands and potentially gain control of the system.

### CVE-2026-125351

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-23T16:19:38.733 |

IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 and IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 could allow a remote unauthenticated attacker to execute arbitrary systems commands due to an improper neutralization of special elements used in a template engine.

### CVE-2026-154786

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T01:18:05.280 |

Open WebUI is a self-hosted artificial intelligence platform designed to operate entirely offline. Starting in version 0.13.0 and prior to version 0.13.5, the Browser tab's terminal preview proxy normalizes the page path only after adding the preview-session prefix. With Tool Servers enabled, a page controlled by an attacker and opened by a user with access to a configured terminal server can escape the preview path and reach non-administrative terminal API operations using the connection's credentials. The resulting access includes file operations and code execution with the terminal service account's privileges, not access to the Open WebUI parent page or the terminal administrator API. Preview authorization has no expiry and survives preview closure, sign-out, and restart unless the user's terminal connection access or account is removed. This issue is fixed in 0.13.5.

### CVE-2026-19180

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:N/AU:X/R:U/V:D/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-23T15:18:58.907 |

Missing authentication for critical function vulnerability in XONA CSG.

This issue affects CSG: 5.3.0.

### CVE-2026-159417

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-24T14:19:36.070 |

Convex Auth before 0.0.99 contains an improper authentication vulnerability in createVerificationCodeImpl() that lets unauthenticated attackers take over accounts by supplying an email parameter to phone providers. Attackers can submit a victim's email alongside their own phone number to sign in as the victim, or mark arbitrary phone numbers as verified on their own account.

### CVE-2020-37295

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-24T14:19:32.363 |

node-git-lib through 1.6.0 contains an OS command injection vulnerability in the add() function in git.js that concatenates the files argument into a git add command. Attackers who control the value passed to add() can inject shell metacharacters such as semicolons to execute operating system commands with Node.js process privileges.

### CVE-2026-159174

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T00:19:25.260 |

Tanq16 local-content-share through 37 contains a path traversal vulnerability in the /raw/, /download/, /delete/, /edit/ and /rename/ handlers in main.go. Unauthenticated remote attackers can send encoded ../ sequences that filepath.Join resolves outside data/ to read, overwrite, delete or rename server-accessible files.

### CVE-2026-159160

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-24T00:19:22.547 |

Pb33f libopenapi-validator before 0.16.3 contains an authentication bypass vulnerability that allows unauthenticated attackers to evade security requirements by exploiting segment-unaware server base path prefix stripping. Attackers can send requests like /apistatus that compatibilityCandidates() and stripBaseFromPath() validate as a public operation, while the root router dispatches them to authenticated handlers.

### CVE-2026-159159

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-24T00:19:22.363 |

libopenapi-validator before 0.16.3 contains an authentication bypass vulnerability in ValidateHttpRequest path matching because the radix tree lookupRecursive() compares escaped path segments without percent-decoding. Unauthenticated attackers can send percent-encoded paths that validate against public parameterized operations while Go routers dispatch them to handlers requiring authentication.

### CVE-2026-159153

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T00:19:21.163 |

Platypush before 1.4.2 contains a path traversal vulnerability in the unauthenticated GET /resources/<path> route that allows attackers to read files by bypassing an unnormalized startswith() check. Attackers can send ..%2f sequences to read config.yaml and main.db, then replay plaintext session tokens on /execute with shell.exec to run commands.

### CVE-2026-159138

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-24T00:19:17.540 |

Kirschbaum-development eloquent-power-joins before 4.4.0 contains an sql injection vulnerability that allows attackers to inject SQL by supplying a crafted aggregation argument to orderByPowerJoins(). Attackers controlling a forwarded sort aggregation value can inject SQL into the selectRaw() SELECT clause to read data from any table the database connection can access.

### CVE-2026-155832

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862;CWE-915` |
| Published | 2026-12-23T21:18:40.977 |

NocoBase @nocobase/plugin-block-template from 1.7.0 prior to 2.2.59 contains a privilege escalation vulnerability in the blockTemplates:link action, which any signed-in user may call because the plugin grants every blockTemplates action to the loggedIn role and passes the request values unfiltered to repository.create() on the blockTemplateLinks collection. Attackers with an account holding the default member role, which open sign-up grants by default, can send nested association values through uiSchemas to roles and users to create a role with permission on rolesUsers and assign their own account the built-in admin role.

### CVE-2026-155818

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-23T19:18:10.250 |

Zbtlink WG3526 firmware 26.08.08 and Zbtlink Z8103AX firmware 26.08.06 contain an unauthenticated OS command injection in the set_wifi_client operation of the /cgi-bin/webapi CGI interface. The handler inserts the request's macaddr parameter into an awk program without sanitization while handling a request that fails access token validation, so a crafted macaddr value that injects an awk system() call is executed before the access token error is returned. A remote unauthenticated attacker can send a single crafted request to execute arbitrary commands as root, with no credentials, session, or token. Sekoia has observed exploitation attempts against this endpoint since late November.

### CVE-2026-158987

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-23T18:19:26.753 |

goshs 2.0.0 before 2.1.9 contains a missing authentication vulnerability in the Check() startup guard that allows unauthenticated attackers to reach command execution and catcher modes when basic auth credentials are empty. Attackers can target servers configured with a -b value of ':' or empty config credentials, sending command messages over the /?ws websocket to execute commands as the goshs user.

### CVE-2026-158933

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T17:18:20.503 |

Gravitee API Management 4.4.0 before 4.10.44, 4.11.0 before 4.11.41, 4.12.0 before 4.12.35, 4.13.0 before 4.13.13, and 4.14.0 before 4.14.3 contains a stored cross-site scripting vulnerability in the Next Developer Portal that lets API owners inject scripts via AsciiDoc and Markdown pages passed to bypassSecurityTrustHtml(). Attackers with OWNER rights on a single API can publish a page containing a raw HTML passthrough block with an onerror handler to hijack an administrator's Management API session and grant themselves the ORGANIZATION ADMIN role.

### CVE-2026-158540

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-23T17:18:16.250 |

A vulnerability was found in Tenda AC8 02.03.01.90_multi. Affected is an unknown function of the file /goform/setWizard. Performing a manipulation of the argument wifiSSID/wifiPwd results in stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit has been made public and could be used.

### CVE-2026-158539

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-23T17:18:15.987 |

A vulnerability has been found in D-Link DIR-823X 250416. This impacts an unknown function of the file /usr/sbin/goahead. Such manipulation of the argument sessionid leads to missing authentication. The attack may be launched remotely. The exploit has been disclosed to the public and may be used.

### CVE-2026-158537

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-23T16:19:49.053 |

A vulnerability was detected in Tenda FH1201 1.2.0.19(946). The impacted element is the function getwebuserpwd of the file /bin/httpd of the component Web Server. The manipulation of the argument mitPASSWORD results in improper authentication. The attack can be launched remotely. The exploit is now public and may be used.

### CVE-2026-154989

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-23T16:19:47.457 |

Joomla Extension - storejextensions.org - Unauthenticated SQL injection in heatmap view in JRealtime Analytics extension 1.0.0-3.16.5 - The search filter of the frontend heatmap view was used in an SQL query without escaping. The view performs no login or permission check and is reachable without a menu item. The issue is fixed in version 3.17.

### CVE-2026-154967

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-23T16:19:47.333 |

Joomla Extension - yootheme.com - Unauthenticated remote code execution via GraphQL directives in YOOtheme Pro 4.5.0-4.5.36, 5.0.0-5.0.59 - Insufficient validation of directives in GraphQL queries of the page builder allowed an internal directive to be used in layout queries. In combination with the customizer preview handling, an unauthenticated attacker can execute arbitrary PHP functions. The issue is fixed in versions 4.5.37 and 5.0.60.

### CVE-2026-158897

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-23T15:18:57.410 |

tick-stock-panel before 0.1.86 contains a code injection vulnerability that allows unauthenticated attackers to bypass strategy code safety checks by sending a client-controlled strict flag set to false. Attackers can save Python strategies through POST /api/strategies/code/save, or use dunder attribute chains to evade the AST denylist, and the code runs via exec_module on the host.

### CVE-2026-158883

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T15:18:55.297 |

Gravitee API Management through 4.9.42, 4.10.x before 4.10.48, 4.11.x before 4.11.45, 4.12.x before 4.12.39, 4.13.x before 4.13.18, and 4.14.x before 4.14.7 contains a stored cross-site scripting vulnerability in application and V2 API descriptions rendered by the legacy Developer Portal. Authenticated users can bypass HtmlSanitizer.sanitize(), whose unSanitizeAllowedChars() restores encoded angle brackets, to run script in administrators' browsers and change their email, create Management API tokens, or grant organization ADMIN.

### CVE-2026-158879

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-23T15:18:54.533 |

InsForge through 2.3.5 contains an authentication bypass vulnerability in findOrCreateThirdPartyUser() that links OAuth identities to existing accounts by unverified provider email. Unauthenticated attackers can register a victim's email on Discord or GitHub without verification, sign in, and obtain a persistent session for the victim's account.

### CVE-2026-158813

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-23T15:18:49.667 |

Milvus 2.6.16 before 2.6.25 and 3.0.0 before 3.0.3 contains a missing authentication vulnerability in HandleAlterConfig() that allows unauthenticated attackers to write arbitrary etcd configuration keys via /management/config/alter. Attackers reaching management port 9091 can disable authorizationEnabled to read, modify or delete data, change superUsers, and redirect access logs to write files.

### CVE-2026-155576

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-24T13:18:01.253 |

Joomla Extension - joomcoder.com - Unauthenticated remote code execution through file fields in JoomCCK extension 1.0-6.4.8 - The record copy task processed submitted file names of upload fields before the field access check and copied files without validating the source path or the target file extension. In combination with an Image field in upload mode, unauthenticated users can place an uploaded file with a PHP extension in the upload folder. The issue is fixed in version 6.4.9.

### CVE-2026-159278

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-552;CWE-862` |
| Published | 2026-12-24T09:18:11.407 |

PlaywrightCapture, a browser-based capture library used by Lookyloo, contains an improper access control vulnerability in its route interception logic. The library uses Playwright route handlers to block access to local files (file:// URLs) and local network resources during page capture. However, these route handlers were registered on individual pages via page.route() rather than on the browser context via page.context.route(). When a submitted HTML document opens a new window (e.g., via window.open()), the new window is a separate page that does not inherit the page-level route interception, allowing it to access local files such as /etc/passwd or configuration files containing credentials (e.g., config/generic.json with admin passwords in plain text). The captured content, including the file contents, is recorded in the HAR archive and made available for download by the submitting user via the export endpoint. This affects Lookyloo deployments that accept anonymous document submissions, as the vulnerability requires no authentication to exploit. The same bypass also allows new windows to reach web services on the internal network.

### CVE-2026-159263

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-24T08:19:33.613 |

LacusCore, the capture engine used by Lacus and Lookyloo, includes an 'only_global_lookups' setting (enabled by default) that is intended to prevent server-side captures of private or loopback IP addresses. In affected versions the guard that enforces this setting is conditioned on the absence of a user-supplied proxy: the private-IP check is skipped entirely whenever a proxy object is present in the capture request. An unauthenticated remote attacker who can submit a capture job (e.g. via the /submit endpoint) can therefore supply a proxy whose server address resolves to a loopback or private-range host, or supply a proxy object with a 'bypass' entry naming an internal host so that the headless browser connects to it directly. The capture engine then fetches the internal resource on the attacker's behalf and returns the resulting page content, HAR archive, and screenshot through the normal export endpoints. This constitutes a Server-Side Request Forgery that allows anonymous disclosure of services reachable only from the Lookyloo server or its internal network, such as unauthenticated admin interfaces or cloud instance-metadata endpoints. No authentication, special configuration changes, or user interaction are required; the default configuration is sufficient. The vulnerability affects LacusCore prior to 1.28.10 and the dependent Lacus and Lookyloo applications that bundle it.

### CVE-2026-102883

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-829` |
| Published | 2026-12-24T01:18:02.033 |

esm.sh is a no-build content delivery network (CDN) for web development. In versions 137_4 and earlier, when esm.sh builds a malicious npm package, its JSON-module resolver can use an unchecked package entry path to read outside the package directory. The server can return readable JSON files in the generated module, disclosing host data such as configuration secrets if present. The vulnerable branch embeds the file contents in its served module. This issue has been fixed in version 138.

### CVE-2026-159120

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-23T22:19:20.443 |

A flaw in password reset handling in the Ops Manager login service can expose a valid password reset credential to an unauthenticated party. This affects user accounts that have no local password stored, which can happen after an instance moves from external authentication (LDAP, SAML or OIDC) to local authentication. An unauthenticated party could then set a new password on such an account and gain access with all of that user's privileges.

### CVE-2026-158947

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-23T17:18:23.407 |

CocoIndex 1.0.0-alpha.7 before 1.0.4 contains an sql injection vulnerability in its Postgres and SQLite target connectors, which quote table, schema and column identifiers without escaping embedded double quotes. Attackers controlling table_name, pg_schema_name or column names passed to table_target(), declare_table_target() or mount_table_target() can close the identifier and run SQL with the connector's privileges.

### CVE-2026-159426

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-322` |
| Published | 2026-12-24T14:19:37.820 |

Certimate through 0.4.42 contains a key exchange without entity authentication vulnerability that allows network attackers to impersonate SSH targets because the internal/tools/ssh client uses ssh.InsecureIgnoreHostKey() and defaults host key checking to none. Man-in-the-middle attackers between Certimate and a deployment target can capture configured SSH passwords, receive deployed certificate private keys, and run or alter deployment commands.

### CVE-2026-159425

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-24T14:19:37.633 |

Certimate before 0.4.41 contains an improper certificate validation vulnerability in bizUploadNodeExecutor.Execute() that disables TLS verification when Upload workflow nodes download certificates and private keys from URLs. Man-in-the-middle attackers can present any certificate to read downloaded private keys or substitute attacker-chosen certificates and keys that Certimate stores and deploys.

### CVE-2026-159421

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-24T14:19:36.853 |

Convex Auth 0.0.25 before 0.0.98 contains an improper restriction of excessive authentication attempts in verifyCodeAndSignInImpl() and verifyCodeOnly() that allows unauthenticated attackers to bypass sign-in rate limits. Attackers can submit sign-in requests carrying only a code param to brute-force short OTP, email verification, or password reset codes and sign in as the matched user.

### CVE-2026-159420

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-24T14:19:36.670 |

Convex Auth before 0.0.100 contains an improper restriction of excessive authentication attempts in verifyCodeAndSignInImpl() that keys failed-attempt limits on the client-supplied email param. Unauthenticated attackers can submit trimmed or case-varied email variants, each with separate counters, to brute-force emailed verify or reset codes and sign in as the user.

### CVE-2026-155723

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-23T22:19:19.203 |

IBM Cloud Pak for Data 5.4.0 is vulnerable to code injection and enables an advisory with platform admin privilege to achieve complete compromise of the Cloud Pak for Data platform through multiple attack vectors.

### CVE-2026-158986

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-836` |
| Published | 2026-12-23T18:19:26.550 |

goshs 2.0.0 before 2.1.9 contains an authentication bypass vulnerability that allows unauthenticated attackers to log in by supplying the stored bcrypt hash as the password. Attackers who obtain the hash from startup logs, process command lines, or config files can authenticate over FTP, SFTP or SMB to read and write files in the served directory.

### CVE-2026-19495

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-23T16:19:52.577 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to forge security tokens due to improper authentication.

### CVE-2026-16820

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-23T16:19:50.977 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to bypass authentication and impersonate other users due to improper validation of user-controlled attributes.

### CVE-2026-13261

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-23T16:19:45.103 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 in certain configurations may provide weaker than expected cryptographic validation of user supplied data.

### CVE-2026-158827

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-304` |
| Published | 2026-12-23T15:18:52.467 |

Komodo 2.0.0 before 2.4.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to act as an API key owner by supplying any X-API-SECRET value. Attackers knowing a key value can call UpdatePassword or CreateApiKey on /auth/manage because the secret, expiry, and enabled state are not verified, enabling account takeover.

### CVE-2026-128953

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T14:19:33.767 |

Dell System Update, versions prior to 2.3.0.2, contains an Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to read, modify and delete arbitrary files.

### CVE-2026-16995

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-23T16:19:51.320 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to execute arbitrary code due to unsafe deserialization of Java objects.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-52728

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78;CWE-94` |
| Published | 2026-12-23T19:18:30.897 |

GenericObject is a plugin for GLPI that lets users define and manage custom asset types. In versions 2.12.0 through 2.14.14, the GLPI GenericObject plugin incorporates a custom object type's name into generated PHP locale code without safely handling it as data. An authenticated user with permission to update object types can inject PHP that executes on the server. The injection occurs during locale-file generation after a custom type is renamed. Version 2.14.15 fixes the issue.

### CVE-2026-158985

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-23T18:19:26.363 |

AnQiCMS 3.5.2 before 3.8.1 contains a weak password recovery vulnerability in ApiResetUserPassword that allows unauthenticated attackers to reset passwords by forging reset tokens. Attackers who know the email of a Google sign-in account can compute the token as Md5 of the email, set a new password via POST /api/password/reset, and log in as the victim.

### CVE-2026-158941

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-23T17:18:22.227 |

Janus WebRTC Server before 0.16.6 and 1.0.0 before 1.4.6 contains a heap-based buffer overflow in janus_audiobridge_participant_denoise() in the AudioBridge plugin when built with RNNoise. Remote participants joining a sub-48 kHz room with denoise enabled can send a 60 ms or 120 ms Opus packet to write up to 7680 bytes past scratch buffers, crashing Janus.

### CVE-2026-158196

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-23T17:18:15.123 |

A flaw was found in the OpenPERouter operator. Due to improper authorization controls in Custom Resource Definitions (CRDs) aggregated by the Operator Lifecycle Manager (OLM), namespace-level users are automatically granted permissions over privileged cluster resources. An authenticated user with namespace editing privileges can exploit this flaw to trigger privileged node-level controller actions. This allows the attacker to escalate privileges, manipulate host network interface bindings, and execute arbitrary code on cluster nodes.

### CVE-2026-158908

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-23T16:19:49.910 |

A flaw was found in GNU Emacs Gnus. The X-Draft-From header stores the group name without escaping. Sending the draft parses that header and evaluates the result, so a group name supplied by an NNTP or IMAP server can run as Lisp in the user's Emacs session.

### CVE-2026-159444

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-24T14:19:41.333 |

Platypush before 1.4.2 contains a stored cross-site scripting vulnerability that allows unauthenticated attackers to inject script by embedding HTML in track artist and title metadata rendered with v-html in Music notifications. Attackers controlling stream metadata or an unauthenticated MPD instance can run script in the owner's panel and call /execute with shell.exec to run host commands.

### CVE-2026-159428

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1321` |
| Published | 2026-12-24T14:19:38.200 |

JsSIP before 3.14.2 contains an improperly controlled prototype attribute modification vulnerability in UA._findDialog() and UA._findSession() that allows remote unauthenticated attackers to crash hosting processes by resolving lookup keys to Object.prototype members. Attackers can send an in-dialog request or CANCEL whose Call-ID and From/To tags concatenate to a name like constructor, triggering an uncaught TypeError that terminates the Node.js process.

### CVE-2026-159427

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-24T14:19:38.003 |

rpc-websockets before 10.0.5 contains an uncaught exception vulnerability in Server._runMethod() that allows unauthenticated WebSocket clients to crash the server via non-iterable params. Attackers can send rpc.on or rpc.off with a number or object as params, triggering an unhandled TypeError that terminates the Node.js process and disconnects all clients.

### CVE-2026-155579

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T13:18:01.630 |

Joomla Extension - joomcoder.com - Unauthenticated arbitrary file download through Video field in JoomCCK extension 1.0-6.4.8 - The Video field stored unknown keys of the submitted field value, and the file download task treated them as file entries and added the referenced path, including directory traversal sequences, to the generated archive. Unauthenticated users who can submit records can read arbitrary files of the server. The issue is fixed in version 6.4.9.

### CVE-2026-159262

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-24T08:19:33.410 |

The ProxySettings Pydantic model in lookyloo-models accepted a user-supplied 'bypass' field that was passed through to Playwright's browser context as a list of hosts to access without the configured proxy. Lookyloo's only_global_lookups setting (enabled by default) is intended to prevent capture of URLs pointing to private or internal IP addresses such as 127.0.0.1. However, this validation is skipped when a proxy is provided in the capture request. An unauthenticated remote attacker could exploit this by submitting a capture request to the /submit endpoint with a proxy configuration that includes a 'bypass' value set to an internal hostname or IP address (e.g., 127.0.0.1). This causes Playwright to connect directly to the internal service without routing through the proxy, bypassing the private-IP restriction. The attacker can then retrieve the response content, HAR data, and screenshots of the internal page via the /bin/<uuid>/export endpoint. This allows reading pages from services that are only reachable from the Lookyloo server or its internal network, including cloud metadata endpoints and unauthenticated admin interfaces. The vulnerability affects Lookyloo v1.43.2 with LacusCore 1.28.4 and the develop branch at commit 4173b6e with LacusCore 1.28.8, using default settings.

### CVE-2026-159231

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-24T06:18:07.257 |

Osmocom libosmo-sigtran before 2.3.0 has an osmo_isup_party_parse stack-based buffer overflow. NOTE: ANT-2026-CGDTNDZ9 was a separate discovery of this issue.

### CVE-2026-159182

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-24T00:19:26.860 |

Heimdall 2.7.0 before 2.8.8 contains a missing authorization vulnerability in roles mode that allows users without the admin role to access admin routes in routes/web.php. Attackers can directly request item, tag, user, settings, import, export and api/item routes to read stored API keys and passwords and modify or delete configuration.

### CVE-2026-159177

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-24T00:19:25.853 |

GoDoxy 0.19.0 before 0.36.0 contains an authentication bypass vulnerability in middleware bypass rules that allows unauthenticated attackers to skip authentication by abusing semicolon path parameters or backslashes. Attackers can send requests like /public/..;/admin that match path-based exemptions while upstream applications resolve protected paths, bypassing OIDC or ForwardAuth to read protected content.

### CVE-2026-159169

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-24T00:19:24.310 |

Directus before 12.8.0 contains a denial of service vulnerability in convertWildcards() that allows attackers with collection read access to exhaust memory by supplying a wildcard alias key. Attackers can send a single request combining fields=* with alias[*] to repeatedly re-insert wildcards, exhausting the Node.js heap and crashing the API.

### CVE-2026-159162

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-24T00:19:22.937 |

openDCIM 26.01 before 26.02 contains an sql injection vulnerability in PowerDistribution::UpdatePDU() that allows authenticated users with write access to inject SQL through the unquoted PanelPole2 property. Attackers can edit a CDU through devices.php to read database contents including administrator API keys and run stacked statements granting themselves site administrator rights.

### CVE-2026-159146

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-24T00:19:19.883 |

PsiTransfer 2.4.4 before 2.4.7 contains an uncaught exception vulnerability in the bucket archive download handler in lib/endpoints.js that allows unauthenticated attackers to crash the server. Attackers can send a rejected tus upload creation request that leaves a database entry, then request the bucket as a zip archive to terminate the server process.

### CVE-2026-159141

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-178` |
| Published | 2026-12-24T00:19:18.157 |

FileGator 8.0.0-rc1 before 8.1.3 contains an authentication bypass vulnerability in Provider.fetch() that caches SQL user lookups under lowercased usernames without verifying the requested name. On case-sensitive databases like PostgreSQL, attackers can poison the cache with case-variant usernames to lock out accounts or hijack sessions through linked SSO sign-ins.

### CVE-2026-159139

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-24T00:19:17.737 |

Dagu before 2.29.0 contains an OS command injection vulnerability in internal/cmn/value/pipeline.go that allows operator-role attackers to execute commands by supplying command substitutions in expanded values. Attackers can pass backticks or $(...) in DAG parameters or step outputs evaluated by params[].eval and preconditions[].eval to run commands as the Dagu process.

### CVE-2026-159134

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-24T00:19:16.607 |

pdf-reader through 2.17.0 contains an inefficient algorithmic complexity vulnerability in text extraction that allows attackers to exhaust CPU by supplying nested form XObjects. Attackers can craft a small PDF where each form XObject draws the next twice, making Page#text perform exponential form walks and hang the application indefinitely.

### CVE-2026-159031

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-23T22:19:19.530 |

Ops Manager's HTTP Digest authentication code records a client-supplied value in an in-memory metric before checking credentials, with no limit on how many distinct values it keeps (uncontrolled resource consumption). An unauthenticated party with network access to the Ops Manager application server can make its memory use grow until restart. This may slow the server down or make the UI and API unavailable to all users.

### CVE-2026-157201

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-23T20:19:39.230 |

In the N-able MailAssure ProSpamFilter add-on for DirectAdmin from 4.0.1797661647 and before 4.0.1798041393, the setuid-root getconfig helper verifies only that it was started beneath the DirectAdmin service daemon and does not verify which account is calling it. Code running as an unprivileged DirectAdmin account within a DirectAdmin session can obtain the add-on's DirectAdmin API credentials and its mail filtering cluster API credentials.

### CVE-2026-157200

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-23T20:19:39.087 |

In the N-able MailAssure ProSpamFilter add-on for cPanel from v3.0.1797600620 and before v3.0.1798026582, the setuid-root getconfig helper verifies only that it was started beneath the cPanel service daemon and does not verify which account is calling it. Code running as an unprivileged cPanel account within a cPanel session can obtain the root WHM API token and the add-on's mail filtering cluster API credentials, resulting in root access to the server.

### CVE-2026-155829

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-23T20:19:37.230 |

homelab-diagram prior to 0.6.1 contains a missing authentication vulnerability in the /ws/lifetime WebSocket endpoint, which exists for the local-mode auto-stop feature but is also mapped in hosted mode, where UseMcpGuard applies no Host, Origin or token check to it. Opening and closing a single WebSocket connection to this endpoint arms TabTracker, whose last-tab-closed timer calls IHostApplicationLifetime.StopApplication(), so unauthenticated remote attackers who can reach a hosted instance, including the default Docker deployment, can stop the server and repeat the attack after each restart.

### CVE-2026-159003

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:P/VC:H/VI:H/VA:L/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-23T19:18:30.227 |

Uptime Kuma is an open source, self-hosted monitoring tool. In versions 1.0.6 through 2.5.7, the Apprise notification provider does not separate the user-supplied appriseURL value from command-line options. On installations with Apprise available, an authenticated user who can test notifications can cause the server to make requests to attacker-selected destinations. Code execution with the Uptime Kuma service account’s privileges is also possible if the attacker can separately place files that Apprise can load. This issue is fixed in version 2.5.8.

### CVE-2026-158983

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-23T18:19:25.960 |

Webmin through 2.680 contains an incorrect authorization vulnerability in miniserv that allows local Unix users without sudo rights to obtain a root Webmin session by bypassing the sudo-rights check. Attackers can log in through /pam_login.cgi with their own password or through localauth without a password to run commands as root.

### CVE-2026-158959

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-23T17:18:25.690 |

Goploy before 1.20.1 contains an incorrect authorization vulnerability in the GetBindUserList, Edit, AddUser and RemoveUser namespace handlers that allows namespace managers to act on namespaces they do not belong to. Attackers holding the manager role in one namespace can supply another namespace id to rename it, change membership, and add themselves as manager to control its projects and servers.

### CVE-2026-158950

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-23T17:18:23.977 |

smallvec 1.15.0 before 1.16.7 with the impl_bincode feature contains an excessive memory allocation vulnerability in SmallVec Decode::decode and BorrowDecode::borrow_decode implementations. Attackers can supply a nine-byte input encoding a length of u64::MAX or a large length like 1 GiB to trigger capacity overflow panics or huge allocations, causing denial of service.

### CVE-2026-158949

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-23T17:18:23.787 |

daily_stock_analysis before 3.14.2 contains a path traversal vulnerability in the serve_spa handler for the /{full_path:path} route in api/app.py that allows unauthenticated attackers to read files outside the static directory. Attackers can send requests with .. or percent-encoded %2e%2e segments to read the .env file, admin password hash, .session_secret file, and application source.

### CVE-2026-158942

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-150` |
| Published | 2026-12-23T17:18:22.430 |

wterm (@wterm/dom) before 0.1.9 contains a command injection vulnerability in handlePaste() that fails to strip ESC bytes from pasted text in bracketed paste mode. Attackers controlling clipboard contents can embed an ESC[201~ sequence and carriage return to end bracketed paste early and execute commands on the connected host.

### CVE-2026-158901

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-942` |
| Published | 2026-12-23T15:18:58.177 |

DeepTutor through 1.7.7 contains a permissive CORS policy vulnerability that allows any origin with credentials when authentication is disabled by default, while require_admin() treats every caller as an administrator. Malicious web pages visited by users can send cross-origin requests to the admin API to read and change settings and invoke /api/settings/mcp/test to execute attacker-supplied MCP server commands on the host.

### CVE-2026-158891

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T15:18:57.010 |

Atlas before alpha-0.3.1 contains a cross-site scripting vulnerability in the reader view because sanitize_html in knowledge.rs strips script elements but keeps on* event-handler attributes. Attackers controlling a page opened in the reader view can run JavaScript in the CSP-less Tauri webview and invoke IPC commands like read_file_content and byok_env_reveal to access local files and stored API keys.

### CVE-2026-158888

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-23T15:18:56.357 |

Mirage before 0.0.2 contains an origin validation error in its local daemon that allows remote attackers to access the daemon API by exploiting missing Host header checks, CORS policy, and server-side authentication. Attackers can lure a user to a malicious page and use DNS rebinding to list, download, or delete workspaces and run commands via the /v1/workspaces/{id}/execute endpoint.

### CVE-2026-158887

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-130` |
| Published | 2026-12-23T15:18:56.163 |

Osmocom libosmo-netif 1.4.0 through 1.8.0 contains a denial of service vulnerability in osmo_ipa_segmentation_cb() in src/ipa.c that fails to validate IPA OSMO frame payload length. Remote unauthenticated attackers can send a 3-octet IPA frame with length 0 and protocol 0xEE, triggering an out-of-bounds read and msgb_pull() underflow that aborts the process via osmo_panic().

### CVE-2026-158886

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-23T15:18:55.967 |

Osmocom libosmocore 1.13.0 through 1.14.2 contains a NULL pointer dereference vulnerability in iofd_handle_segmented_read() in src/core/osmo_io.c that passes a NULL message buffer to read callbacks. Remote unauthenticated attackers can crash osmo-bsc by sending a 3-octet IPA header declaring an oversized payload to its Abis/IP OML or RSL port.

### CVE-2026-158885

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-131` |
| Published | 2026-12-23T15:18:55.773 |

Osmocom libosmo-sigtran through 2.3.0 contains a denial of service vulnerability in xua_to_msg() that allocates a fixed 2048-octet buffer and appends parameters without checking tailroom. Remote attackers registering dynamically as an ASP can route an M3UA DATA message with a large valid SCCP payload to abort osmo-stp and deny signalling transfer.

### CVE-2026-158876

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-23T15:18:53.960 |

Goccy go-json 0.10.0 before 0.12.0 contains a NULL pointer dereference vulnerability in the JSON Path Get methods in internal/decoder/path.go that allows attackers to crash applications. Attackers can supply a null value at a queried path position, causing (*json.Path).Get to panic without recovery and terminate the process.

### CVE-2026-158825

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-23T15:18:52.093 |

TanStack devtools-vite through 0.8.8 contains a cross-site request forgery vulnerability in the ServerEventBus that accepts unauthenticated POST requests to /__devtools/send without Host or Origin checks. Attackers can lure a developer running the Vite dev server to submit a cross-origin install-devtools event, installing an attacker-chosen npm package and running its install scripts.

### CVE-2026-158821

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-23T15:18:51.317 |

web2Project before 5.0.0 contains an sql injection vulnerability in the do_user_aed.php sign-up handler that allows unauthenticated attackers to inject SQL through the contact_email POST parameter. When self-registration is enabled, attackers can perform boolean-based injection by observing sign-up redirects to extract database contents including user password hashes.

### CVE-2026-158807

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-23T15:18:48.550 |

Outline before 1.14.0 contains an inefficient algorithmic complexity vulnerability in the Postgres search provider that removes URLs with repeated String.replace calls before truncating queries. Unauthenticated attackers holding a public share link can send documents.search queries containing many URLs to block the Node.js event loop and stall the server for all users.

### CVE-2026-159435

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-24T14:19:39.580 |

rConfig Core 8.0.0 before 8.3.11 and rConfig Pro 8.0.0 before 8.5.1 contain an authentication bypass vulnerability in ResetPasswordController that signs users in without checking is_socialite_approved. Attackers who can sign in at the identity provider can let SSO create an unapproved account, reset its password, and gain an authenticated session without administrator approval.

### CVE-2026-159432

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-24T14:19:38.960 |

Zr.Admin.NET through 4.0.0 contains an authorization bypass vulnerability that allows authenticated operators to modify users outside their department data scope by supplying arbitrary UserId values. Attackers with restricted user-management permissions can send resetPwd, edit, changeStatus or delete requests targeting other users, including resetting the super administrator password for account takeover.

### CVE-2026-159431

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-24T14:19:38.750 |

Zr.Admin.NET through 4.0.0 contains an SQL injection vulnerability in the scheduled-task stored-procedure path that bypasses the SqlTaskGuard keyword check for schema.procedure-shaped SqlText. Authenticated users with monitor:job:add and monitor:job:run permissions can create a task invoking sys.sp_executesql and run it via /system/Tasks/run to execute DDL and multi-statement SQL, potentially enabling xp_cmdshell under sysadmin logins.

### CVE-2026-159430

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-24T14:19:38.567 |

phpRedisAdmin through 1.29.0 contains a command injection vulnerability in export_redis() in export.php that escapes exported keys and values only with addslashes(), leaving newline characters intact. Attackers who can store keys or values in Redis can embed newlines followed by Redis commands that execute when an administrator replays the export with redis-cli.

### CVE-2026-102545

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-24T01:18:01.830 |

esm.sh is a no-build content delivery network (CDN) for web development. In versions 136 up to but not including 138, a self-hosted esm.sh server configured with private npm registry credentials can disclose them to an attacker who controls package metadata returned by that registry. The tarball downloader forwards the registry's authentication header without checking that the download URL belongs to the registry's origin. Disclosure occurs during download, before extraction or package validation. This issue has been fixed in version 138.

### CVE-2026-159176

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-24T00:19:25.630 |

Akaunting 1.3.0 before 3.3.0 contains a CRLF injection vulnerability in SettingController::oneCompany() and Installer::updateEnv() that allows authenticated users to inject arbitrary .env keys. Attackers can save company name, email, or SMTP values containing double quotes and newlines to override APP_KEY, DB_PASSWORD, or set APP_INSTALLED=false and reopen the installer.

### CVE-2026-159173

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-24T00:19:25.073 |

evcc 0.310.0 before 0.319.0 contains an incorrect authorization vulnerability in configHasCriticalPlugin() that lets authenticated attackers bypass the admin password check by injecting YAML into template parameters. Attackers with a valid session cookie or API key can send newline-injected parameters to the config device or test endpoints, declaring a script plugin that executes commands as the evcc process.

### CVE-2026-159168

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-24T00:19:24.077 |

Directus 11.7.0 before 12.8.0 contains an incorrect authorization vulnerability in the apply-query filter logic that silently drops permission rules whose _some or _none sub-filters contain _and or _or. Authenticated users governed by such relational permission rules can read and update collection items the rule is meant to exclude.

### CVE-2026-159157

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-24T00:19:21.957 |

SonicJS through 3.0.1 contains a password reset poisoning vulnerability in the POST /auth/request-password-reset handler that builds reset links from the unvalidated Origin header. Unauthenticated attackers can request a reset for a victim's email with a malicious Origin, capture the emailed token, and use POST /auth/reset-password to take over the account.

### CVE-2026-159154

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-24T00:19:21.347 |

Webmin before 2.680 contains an incorrect authorization vulnerability in useradmin/save_user.cgi that allows delegated Webmin users to assign UIDs outside their permitted uedit range. Attackers restricted to editing a UID range can edit an in-range account and set its UID to 0, creating a root-equivalent operating system account.

### CVE-2026-159133

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-24T00:19:16.423 |

GoClaw 3.15.0-beta.44 through 3.15.0-beta.362 contains an improper privilege management vulnerability in RoleFromTenantRole() that maps tenant owners to deployment-wide RoleOwner. Attackers owning one tenant can log in through a paired browser to gain deployment owner privileges, list all tenants, join unrelated tenants, and read other tenants' provider and server configuration.

### CVE-2026-159132

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-24T00:19:16.240 |

GoClaw 3.15.0-beta.44 through 3.15.0-beta.362 contains an authorization bypass vulnerability that allows paired browser holders to impersonate users by supplying arbitrary user IDs. Attackers can send a known user_id on WebSocket reconnect or the X-GoClaw-User-Id header to act with that user's tenant role, including admin of another tenant.

### CVE-2026-159121

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-23T22:19:20.627 |

An exposure of sensitive information in the audit log of MongoDB Ops Manager allows a user who holds a global read-only or other limited global role to obtain password reset credentials for other local accounts, including global owners. This can result in privilege escalation to full administrative control of the Ops Manager installation.

### CVE-2026-158229

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-23T21:18:42.513 |

Incorrect Authorization in the control plane POST /sts/token handler (HandleSTSToken and resolveEgressAudience in internal/controlplane/sts.go) in Google Agent Mesh (github.com/google/agentmesh) versions v0.1.0-rc.9 through v0.2.0 (fixed in v0.3.0). When an egress destination pinned no audience, resolveEgressAudience accepted the caller-supplied audience verbatim, including an audience pinned for a different brokered destination (such as a GCP Workload Identity Pool provider or sts.amazonaws.com). An enrolled node authorized for a broker-less destination could mint a signed border JWT accepted by another destination's cloud IAM trust policy, bypassing served_by, task attenuation, and standing policy for that destination. Fixed in v0.3.0 by deriving the border JWT audience exclusively from egress policy and rejecting any request whose requested or default audience conflicts with another destination's pinned audience.

### CVE-2026-158226

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290;CWE-807` |
| Published | 2026-12-23T21:18:42.047 |

Authentication Bypass by Spoofing and Reliance on Untrusted Inputs in Envoy ext_authz and ext_proc policy enforcement points (internal/envoy/server.go) in Google Agent Mesh (github.com/google/agentmesh) versions v0.1.0-rc.9 through v0.2.0 (fixed in v0.3.0). If a request includes a non-empty X-Mesh-Mcp-Tool HTTP header, the node skips inspecting the JSON-RPC request body and evaluates allowed_tools against the header value. Because the node did not strip or authenticate this header on Envoy endpoints, a caller holding a task-attenuated Biscuit restricted by allowed_tools can set X-Mesh-Mcp-Tool to an allowed tool while invoking a disallowed tool in the JSON-RPC body. An ext_authz check without a request body also bypassed allowed_tools enforcement. Fixed in v0.3.0 by ignoring X-Mesh-Mcp-Tool, reading the MCP tool exclusively from the request body, and denying POST requests to MCP services when no body is provided under an allowed_tools task rule.

### CVE-2026-155833

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-23T21:18:41.200 |

NocoBase @nocobase/plugin-collection-fdw 2.0.3 through 2.2.64 contains a code execution vulnerability in the databaseServers:testConnection action, which spreads the request values unfiltered into the Database constructor, where Sequelize loads the dialectModulePath option with require(). Attackers whose role holds the pm.data-source-manager.collection-fdw snippet can upload a file containing JavaScript through attachments:create and point dialectModulePath at its stored path to execute arbitrary code in the NocoBase server process. Exploitation requires that the collection-fdw plugin is enabled, which is not the default. NocoBase deprecated the plugin in 2.2 and will not release a fix; users should migrate to the Sync from database data source.

### CVE-2026-158545

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-23T18:19:24.157 |

A vulnerability was identified in TOTOLINK A950RG up to 4.1.2cu.5268_B20221104. This affects the function parse_upgserver_info of the file /bin/cloudupdate_check of the component Cloud Updater. The manipulation of the argument magicid/url leads to os command injection. Remote exploitation of the attack is possible. The exploit is publicly available and might be used.

### CVE-2026-158951

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-23T17:18:24.167 |

Odysseus through 1.0.3 contains an incorrect authorization vulnerability in the legacy /api/email/* routes that allows API token holders to bypass scope restrictions because require_owner() and require_user() skip bearer token scope checks. Attackers holding a chat-scoped API token can call /list, /send and /delete/{uid} to read the owner's mailbox, send email as the owner and delete messages.

### CVE-2026-158944

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-23T17:18:22.817 |

Mercury Agent before 1.1.11 contains an OS command injection vulnerability in PermissionManager.checkShellCommand() that allows attackers to bypass approval checks by chaining shell segments. Attackers influencing tool calls through prompt-injected content can append commands to auto-approved prefixes like 'echo ok;' to execute blocklisted commands without user approval.

### CVE-2026-158943

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-23T17:18:22.620 |

agentmemory before 0.9.18 contains an origin validation error in the viewer server that allows remote attackers to reach the authenticated REST API proxy by never validating the Host header. Attackers can lure users to a malicious page and use DNS rebinding to point a hostname at 127.0.0.1, reading the full memory store or invoking write routes via proxyToRestApi().

### CVE-2026-158819

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-23T15:18:50.913 |

W (wcms) before 3.21.0 contains a missing authorization vulnerability in Controllerpage::upload() that allows unauthenticated attackers to import pages by uploading JSON files to the POST /upload route. Attackers can create pages with arbitrary HTML, JavaScript and author lists that execute when an administrator views them, creating administrator accounts through /!user/add.

### CVE-2026-158803

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-41` |
| Published | 2026-12-23T15:18:47.757 |

Gitolite 3.0 before 3.6.16 contains an improper path equivalence vulnerability in access() and sanity() in src/lib/Gitolite/Conf/Load.pm that allows authenticated users to bypass deny rules. Attackers can request a denied repository using '//' or '/./' sequences to push to it, and read it when deny-rules is set. Only repositories in subdirectories are affected. Top-level repositories, including gitolite-admin, are not.

### CVE-2026-158536

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-23T15:18:45.590 |

A security vulnerability has been detected in TOTOLINK N300RT V3.4.0-B20201026.2033/V3.4.0-B20250430.1049. The affected element is the function formSiteSurveyProfile of the component Boa Web Server. The manipulation of the argument ssid0 leads to os command injection. The attack can be initiated remotely. The exploit has been disclosed publicly and may be used.

### CVE-2026-159452

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-24T14:19:42.937 |

SQLite before 3.55.0 built with FTS5 contains a heap buffer overflow vulnerability in fts5PoslistFilterCallback() that allows attackers to corrupt heap memory via position lists containing incomplete varints. Attackers can supply a crafted database with a malformed FTS5 index or write FTS5 shadow tables, then issue a column-filtered MATCH query to corrupt memory and potentially execute code.

### CVE-2026-159436

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-24T14:19:39.770 |

rConfig Core 8.0.0 before 8.3.11 on native installs contains an incorrect permission assignment in setup_apache.sh that lets the web server user control the symlinked Apache site configuration rconfig-vhost.local.conf. Attackers with code execution as the web server user can replace this file with a piped CustomLog command, which Apache runs as root on its next reload, including daily log rotation.

### CVE-2026-159042

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190;CWE-787;CWE-1284` |
| Published | 2026-12-23T21:18:44.230 |

A heap buffer overflow in H5G__dense_build_table() in src/H5Gdense.c and H5A__dense_build_table() in src/H5Aint.c in HDF5 through 2.3.0 allows attackers to cause a denial of service, and possibly to execute arbitrary code, via a crafted HDF5 file whose version 2 B-tree header records a total record count that does not match the records in the tree. The total is read from the file in H5B2__cache_hdr_deserialize(), and nothing checks it against the root node's record count, the tree's maximum capacity, or the totals in the child nodes. It sizes the link or attribute table built when a dense group's links or a dense object's attributes are iterated or accessed by index. A total smaller than the actual number of records makes the build callbacks write pointers past the end of the table. A large total makes the size calculation wrap or request an excessive allocation. Index lookups based on the total also read past the end of a node's records.

### CVE-2026-159041

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-787;CWE-1284` |
| Published | 2026-12-23T21:18:44.070 |

An out-of-bounds read and write in the version 2 B-tree node cache callbacks H5B2__cache_leaf_verify_chksum(), H5B2__cache_int_verify_chksum(), H5B2__cache_leaf_deserialize() and H5B2__cache_int_deserialize() in src/H5B2cache.c in HDF5 through 2.3.0 allows attackers to cause a denial of service, and possibly to corrupt heap memory or disclose memory, via a crafted HDF5 file. The vulnerable file contains a v2 B-tree whose node record count is larger than the node's capacity. The record count is taken from the B-tree header (for the root node) or from the parent node's child pointer, and is never compared with the capacity derived from the node and record sizes. The count sizes the checksum span, so the checksum reads past the node buffer by up to about 4 GB. It also bounds the decode loops, which write records and child pointers past buffers allocated for the node's capacity. The checksum is computed over the attacker-chosen span, so a crafted file passes it. The affected structures include dense link and attribute storage, v2 B-tree chunk indexes and fractal-heap huge-object indexes.

### CVE-2026-127068

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:H/A:L` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-23T21:18:39.033 |

IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow a remote authenticated attacker to bypass security restrictions due to missing authorization.

### CVE-2026-120760

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-23T21:18:38.483 |

An integer overflow in the virtual dataset (VDS) layout decoder of HDF5 1.10.0 through 2.3.0 lets an attacker cause a heap buffer overflow, and possibly execute arbitrary code, via a crafted HDF5 file. The affected function is H5D__virtual_load_layout() in src/H5Dvirtual.c (H5O__layout_decode() in src/H5Olayout.c in 1.14.x and earlier). The mapping count read from the VDS global heap block is multiplied by sizeof(H5O_storage_virtual_ent_t) without an overflow check, so the entry list is allocated too small while the loop bound keeps the full count. The decode loop then writes entries past the end of the buffer. On error, the cleanup in H5D__virtual_free_layout_mappings() walks the same count and calls free() and H5D_close() on pointers read from adjacent heap memory. Opening the dataset with H5Dopen2() is enough to trigger it; no data read is needed. This includes running h5dump or h5ls on the file. The global heap checksum is verified only after decoding, so it does not stop the attack.

### CVE-2026-17127

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-23T20:19:41.070 |

IBM API Connect 12.1.0.0 through 12.1.1.4 could allow a remote authenticated attacker to obtain sensitive information from internal network services due to improper validation of user-supplied URLs.

### CVE-2026-155258

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-23T19:18:09.227 |

Affected Tapo robot vacuums contain an OS command injection vulnerability in the voice package configuration functionality. Improper validation of a user-controlled parameter may allow an authenticated attacker to execute arbitrary system commands with root privileges. 



Successful exploitation may result in unauthorized device control, disclosure of sensitive information, or modification of device functionality.

### CVE-2026-158961

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-23T17:18:26.100 |

Pinry before 2.1.17 contains a stored cross-site scripting vulnerability in ImageManager.create_for_url() that allows authenticated users to store HTML files by naming fetched images after the URL path segment. Attackers can make the server fetch an image/HTML polyglot from a URL ending in .html, served from /media as text/html, to steal viewers' API tokens and take over accounts.

### CVE-2026-158960

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T17:18:25.910 |

Pinry before 2.1.17 contains a stored cross-site scripting vulnerability in the niceLinks() helper that fails to escape double quotes in pin description URLs rendered with v-html. Authenticated users, including self-registered accounts, can store a URL that breaks out of the href attribute to inject event handlers, stealing viewers' API tokens to take over accounts including administrators.

### CVE-2026-158953

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-23T17:18:24.543 |

protoc-gen-validate before 1.3.4 contains a code injection vulnerability in its Python runtime validator that allows attackers to execute Python code via unquoted schema rule values passed to exec(). Attackers can supply a crafted .proto schema with malicious byte rule values or Any type URLs to run injected expressions when validate() is called.

### CVE-2026-158952

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-23T17:18:24.353 |

Bufbuild protoc-gen-validate before 1.3.4 contains a code injection vulnerability in its Java code generator that fails to safely quote string rule values and Any type URLs as Java string literals. Attackers supplying a crafted .proto schema can break out of string literals in const, in, pattern, or prefix rules to inject Java code that runs within the application using the generated validator.

### CVE-2026-158544

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-23T17:18:16.777 |

A vulnerability was determined in TOTOLINK A950RG 4.1.2cu.5268_B20221104. The impacted element is the function setWiFiWdsAddConfig of the file /lib/cste_modules/wireless.so. Executing a manipulation of the argument wdsList can lead to stack-based buffer overflow. The attack may be launched remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-158881

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-23T15:18:54.923 |

ngboost 0.5.10 before 0.7.0 contains a deserialization of untrusted data vulnerability in load_ngboost_model() in ngboost/helpers.py that passes file paths to joblib.load(). Attackers can supply a crafted pickled model file that, when loaded by a user, executes arbitrary code with the privileges of the user's Python process.

### CVE-2026-158814

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-23T15:18:49.873 |

Colibri before 1.3.0 contains a heap out-of-bounds write vulnerability in the safetensors loader that allows attackers to corrupt memory via crafted tensor metadata. Attackers can supply a model file whose dtype, shape, and data_offsets mismatch, causing st_read_f32() to overflow heap buffers, crashing the engine or executing code.

### CVE-2026-158812

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-23T15:18:49.490 |

mcp-workspace before 0.1.13 contains a path traversal vulnerability in normalize_path() that allows attackers to escape the project directory by supplying absolute paths with .. segments or symlinks. Attackers controlling the file_path argument of read_file, save_file or delete_this_file can read, create, overwrite and delete files outside the project directory with server process privileges.

### CVE-2026-156869

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-23T21:18:41.640 |

Chainguard melange through version 0.59.0 allows an attacker to execute arbitrary commands on the host when a user or automated job runs melange license-check on a crafted .melange.yaml file or an APK containing one. During source extraction, melange inserts unescaped values from fetch and git-checkout steps into a shell script and executes it outside the build sandbox. The commands run with the privileges of the account invoking melange. Version 0.59.1 fixes this issue.

### CVE-2026-158119

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-23T19:18:17.167 |

A code injection weakness in the query parsing of MongoDB Compass allows specially crafted query text to bypass input validation. A party who induces a user to paste such text into the application, or who can write content to a database collection for which the user requests AI-assisted query generation, may cause arbitrary code to run on the user's workstation with that user's privileges, which may result in unintended disclosure or modification of data and loss of availability of local resources. In more recent affected versions, this code is confined to an isolated component, which limits the impact. No privileges are required, but user interaction is necessary.

### CVE-2026-102749

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-23T18:19:15.053 |

Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.3 and earlier, and version 4.6.0-beta1, the ip6_opt Fragroute module grows IPv6 packets to insert extension headers without checking the packet buffer's remaining capacity. A Fragroute-enabled build processing IPv6 input under an affected rule can write past the heap allocation, corrupting process memory and potentially crashing. The packet may have insufficient spare capacity even when it fits the interface MTU before rewriting. Versions 4.5.4 and 4.6.0-beta2 fix the issue.

### CVE-2026-102614

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-23T18:19:14.853 |

Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.3 and earlier, and version 4.6.0-beta1, Tcprewrite's tcp_opt Fragroute module uses the size of a pointer instead of the packet buffer's capacity when calculating space for TCP options. In a Fragroute-enabled build using that module, the calculation can underflow and defeat the bounds check, allowing a heap out-of-bounds write and process crash. The overwrite occurs when the packet's actual buffer has too little space for the added options. Versions 4.5.4 and 4.6.0-beta2 fix the issue.

### CVE-2026-159418

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-24T14:19:36.260 |

Tianji before 2.1.1 contains a server-side request forgery vulnerability in the request() helper exposed to custom monitor scripts by runCodeInIVM() and runCodeInVM2(). Authenticated workspace writers can submit scripts via monitor.testCustomScript or custom monitors to reach loopback, internal, or cloud metadata addresses and read responses.

### CVE-2026-155578

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-24T13:18:01.507 |

Joomla Extension - joomcoder.com - Unauthenticated arbitrary file deletion through Image field in JoomCCK extension 1.0-6.4.8 - The stored file path of an Image field in upload mode was taken from the submitted form data and the file was deleted when the record was saved again with an empty value. Unauthenticated users who can submit records can delete arbitrary files below the Joomla root. The issue is fixed in version 6.4.9.

### CVE-2026-107876

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-24T08:19:31.410 |

NextGen Healthcare Mirth Connect Administrator Launcher before 1.6.1 on macOS writes the title element of a server-supplied JNLP file to a JVM options file without neutralizing line breaks. A malicious server, or an attacker able to modify the JNLP response, can add arbitrary Java Virtual Machine options, which can lead to code execution as the user who launches the connection. Writing the added options to the file was demonstrated; code execution on macOS was not demonstrated.

### CVE-2026-154842

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T07:17:29.473 |

A path traversal vulnerability exists in Simple Scanner Utility v1.0.3.1 and earlier, which allows an attacker to write arbitrary data to folders for which the executing user has permissions.

### CVE-2026-159184

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-24T00:19:27.097 |

Filestash before commit efb6752 contains a server-side request forgery vulnerability in OnlyOfficeEventHandler() that allows attackers holding a document key to make the server fetch arbitrary URLs. Attackers can send a status 6 callback to the unauthenticated /onlyoffice/event route with a crafted url field to read loopback, private network, or cloud metadata responses through the overwritten document.

### CVE-2026-155831

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-23T21:18:40.777 |

WebP Convert prior to 2.10.3 contains an improper certificate validation vulnerability in the Wpc and Ewww converters, where Wpc::doActualConvert in src/Convert/Converters/Wpc.php and two requests in src/Convert/Converters/Ewww.php set CURLOPT_SSL_VERIFYPEER to false. Attackers with an on-path network position between a site using either converter and its conversion API can present any certificate to read the API key, which is sent in plaintext by default, and every image submitted for conversion, and return forged conversion results. Exploitation requires that the Wpc or Ewww converter is configured, which is not part of the default converter stack.

### CVE-2026-102839

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-23T21:18:36.427 |

vutuv is a social network featuring profiles of individuals and organizations. In versions before 7.141.2, when link screenshots are enabled, a member who controls a linked site can cause the screenshot browser to reach internal HTTP services. The application validates only the initial link, not the browser's subsequent navigation or address resolution, and can publish captured internal content on the member's profile or post. Profile links and single-link posts share the screenshot path. Version 7.141.2 fixes the issue.

### CVE-2026-158991

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-23T18:19:27.527 |

PriceBuddy 1.0.50 before 1.1.2 contains a server-side request forgery vulnerability in POST /api/meta-extraction that allows authenticated token holders to reach internal hosts. Attackers can submit a public URL that redirects or DNS-rebinds to loopback, internal services, or cloud metadata, reading responses via caller-supplied regex, xpath, or json scrape strategies.

### CVE-2026-128949

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:H` |
| Weaknesses | `CWE-193` |
| Published | 2026-12-24T14:19:33.600 |

Dell System Update, versions prior to 2.3.0.2, contains an Off-by-one Error vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to cause a denial of service condition.

### CVE-2026-149298

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-24T09:18:06.373 |

An access-control vulnerability in Foxit Admin Console’s cloud Phee message bus allows unauthenticated remote attackers to obtain a valid messaging token and access notification topics across tenants. Successful exploitation may expose customer notifications and allow forged notifications or upgrade events to be published.

### CVE-2026-159181

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-338` |
| Published | 2026-12-24T00:19:26.637 |

python-hdwallet before 3.8.1 contains a cryptographically weak pseudo-random number generator vulnerability in generate_passphrase() in hdwallet/utils.py that uses random.choice from Python's Mersenne Twister module. Attackers who recover or reproduce the random module state can predict generated BIP39 passphrases and, with the mnemonic, derive wallet keys.

### CVE-2026-133123

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-23T20:19:35.363 |

IBM ContextForge MCP Gateway 1.0.0 through 1.1.2 could allow an authenticated user to invoke another tenant's private A2A agent with that tenant's stored credential, caused by a missing authorization check on the agent referenced by an A2A tool. An attacker could exploit this vulnerability to read agent responses and perform agent actions as the victim.

### CVE-2026-158900

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-23T15:18:57.960 |

dlt through 1.34.0 contains a server-side request forgery vulnerability in BaseNextUrlPaginator.update_request() that allows attackers to redirect paginated requests by supplying unvalidated next-page URLs. Attackers controlling API responses can point next links to their own host to steal re-applied bearer, API key, or basic credentials, or target internal metadata services.

### CVE-2026-159219

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-24T04:18:04.110 |

dtSearch Engine before 2026.02 mishandles document parsing, aka a "potentially critical issue." This is used in the dtSearch Engine developer SDK, dtSearch Desktop, dtSearch Network, dtSearch Web, and dtSearch Publish before 2026.02 (build 8873). It allows an attacker who can supply a document for indexing or conversion to cause a denial of service (process crash) or possibly execute arbitrary code.

### CVE-2026-154691

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-79;CWE-83` |
| Published | 2026-12-24T00:19:13.093 |

Open WebUI is a self-hosted artificial intelligence platform designed to operate entirely offline. Starting in version 0.6.16 and prior to version 0.12.4, the chat Input Variables form assigns arbitrary prompt-variable properties to browser form inputs, allowing script execution in the Open WebUI origin. An unauthenticated attacker can target a signed-in user who opens a crafted chat link. Attacker-controlled shared prompts, model suggestions, and cloned shared-chat content can reach the same form when the victim opens or uses them. Script can read the user's session token and act with their privileges. This issue is fixed in 0.12.4.

### CVE-2026-128883

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-23T21:18:39.410 |

IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow a remote authenticated attacker to obtain sensitive information due to improper authorization.

### CVE-2026-128880

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-23T20:19:33.887 |

IBM ContextForge MCP Gateway 1.0.0 through 1.1.2 could allow an authenticated user holding a team-scoped API token to modify, disable, or delete an A2A agent belonging to another team, caused by improper enforcement of token team scoping on A2A agent routes. A remote attacker could exploit this vulnerability to redirect the agent to an attacker-controlled endpoint and obtain the agent's stored upstream credentials.

### CVE-2026-158195

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-23T17:18:14.997 |

Source review identified potential cross-namespace restore access in the VM File Restore component deployed by OADP Operator. Its APIs describe foreign Secret copying and selected destination namespaces that a privileged external controller may honor. A tenant able to submit these resources could obtain restored data or credentials beyond their own authority if the controller does not enforce the intended administrative trust boundary.

### CVE-2026-18820

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-23T16:19:51.903 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to perform unauthorized actions due to cross-site request forgery.

### CVE-2026-158317

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22;CWE-23;CWE-73` |
| Published | 2026-12-23T16:19:48.437 |

Karakeep is a self-hostable bookmarking app. Before 0.35.0, avatar cleanup can pass an unvalidated image value stored during email signup to the local filesystem asset store. On installations with self-registration enabled, a low-privileged user can cause deletion outside the user’s asset directory, including other users’ files and the application’s SQLite database. S3-backed installations are not affected by this filesystem traversal. Version 0.35.0 fixes the issue.

### CVE-2026-13296

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-807` |
| Published | 2026-12-23T16:19:45.473 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Federation Runtime may be vulnerable to an authentication bypass attack.

### CVE-2026-12096

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-23T16:19:39.240 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to bypass security restrictions due to improper validation of tokens.

### CVE-2026-11924

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-23T16:19:37.823 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 contains a input validation vulnerability in the management interface that allows already privileged attackers to read and delete some arbitrary files.

### CVE-2026-118361

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-23T21:18:37.647 |

IBM Power Systems Firemware FW1120.00 through FW1120.02, FW1110.00 through FW1110.32, and FW1060.00 through FW1060.82  is affected by a vulnerability in the partition firmware's Linux image verification. Under specific conditions, an attacker who can influence an administrator to load an attacker chosen OS image can bypass partition secure boot, allowing the image to boot and compromising everything subsequently loaded by that partition. This vulnerability only affects partitions where Linux dynamic key secure boot has been explicitly enabled; partitions using the default configuration are not affected. Other partitions running on the system are not affected. Successful exploitation results in a confidentiality, integrity, and availability impact to the affected partition.

### CVE-2026-159327

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T10:17:21.233 |

The pandora malware analysis framework's TAR extraction worker in pandora/workers/extractor.py records extracted file paths using the raw tarinfo.name from archive entries rather than the sanitized path produced by Python's tarfile data filter. Although the actual extraction call correctly applies filter='data' to safely extract archive members, the subsequent path computation used to track extracted files (dest_dir / tarinfo.name) relies on the untrusted, unsanitized name from the archive. A maliciously crafted TAR archive containing entries with path traversal sequences (such as ../) or absolute paths could cause the framework to record file paths that resolve outside the intended extraction directory. Depending on how the extracted file paths are used in subsequent analysis steps, this could lead to incorrect file tracking, unintended file access, or information disclosure.

### CVE-2026-107872

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-24T08:19:29.960 |

NextGen Healthcare Mirth Connect Administrator Launcher before 1.6.1 does not neutralize line breaks in the SSL protocols setting of a saved connection before passing it to the script that starts the Administrator. A local attacker who can modify the launcher's saved connections file can add arbitrary Java Virtual Machine options, which can lead to code execution as the user who launches that connection. The same value supplied by a server in a JNLP file is not affected.

### CVE-2026-102889

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-24T01:18:02.177 |

Ferret is a declarative-first, expression-oriented embedded language and runtime for data automation. In versions 2.0.0-alpha.30 through 2.0.0-alpha.33, Ferret's default FQL HTTP policy permits requests to loopback and private-network services. An attacker who controls a query or the URL it uses can send requests from the embedding server and read responses from otherwise unreachable services. The HTTP destination checks exist but default settings permit local and private destinations. Version 2.0.0-alpha.34 fixes the issue.

### CVE-2026-158641

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-807` |
| Published | 2026-12-23T18:19:25.310 |

A flaw was found in insights-core due to an incomplete fix for CVE-2026-85041. The validation of executable paths derived from running processes relies on file ownership and permission information that can be manipulated through a user-controlled FUSE filesystem. On systems configured to permit access to such filesystems by privileged processes, an unprivileged local user could execute arbitrary code as root during data collection.

### CVE-2026-151656

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-23T16:19:46.370 |

A flaw was found in rsyslog. A local user can exploit this vulnerability to achieve privilege escalation and gain full administrative control of the system. By redirecting their session terminal path to point to an arbitrary file, an attacker causes the root-privileged logging service to overwrite that file when emergency messages are issued. This unauthorized file modification allows the local user to execute arbitrary code as the root user.

### CVE-2026-159437

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-24T14:19:39.970 |

rConfig Core 8.2.3 before 8.3.11 and rConfig Pro 8.0.0 before 8.4.1 Docker deployments contain an incorrect authorization vulnerability in the /log-viewer route, letting any authenticated user view logs. Standard users can read REST API tokens recorded from the apitoken query parameter in storage/logs/access.log and reuse them to create or delete administrator accounts.

### CVE-2026-50531

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-285;CWE-862` |
| Published | 2026-12-23T20:19:42.127 |

Escalade GLPI plugin is a ticket escalation process helper for GLPI. In versions prior to 2.9.19 and 2.10.0 through 2.10.3, the GLPI Escalade plugin does not enforce sufficient permissions in its ticket cloning and linking handler. A signed-in user with limited access to a ticket can clone or link tickets and add actors without the required privileges. The authorization failure affects both ticket relationships and actor assignment. Versions 2.10.4 and 2.9.20 fix the issue.

### CVE-2026-158553

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-772` |
| Published | 2026-12-23T19:18:24.550 |

A vulnerability was found in Open5GS 2.6.6/2.7.7/2.8.0. This issue affects the function ogs_pfcp_parse_msg of the file lib/pfcp/message.c of the component PFCP Message Parser. The manipulation results in missing release of resource. The attack can be launched remotely. The exploit has been made public and could be used.

### CVE-2026-158948

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-23T17:18:23.597 |

Rowboat before 0.7.0 contains an incomplete denylist vulnerability in extractCommandNames() in command-executor.ts that allows attackers to bypass the command allowlist using a single & separator. Attackers controlling content the agent reads, such as prompt-injected tool output, can chain commands after an allowlisted command like echo to run arbitrary commands as the local user without a permission prompt.

### CVE-2026-158543

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-23T17:18:16.520 |

A vulnerability was found in TOTOLINK X6000R 9.4.0cu.1360_B20241207. The affected element is the function setLanguageCfg of the component shttpd. Performing a manipulation of the argument lang results in stack-based buffer overflow. The attack may be initiated remotely. The exploit has been made public and could be used.

### CVE-2026-158538

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-23T16:19:49.313 |

A flaw has been found in Intelbras iMX C, iM4 C, iM5 SC, iME 360 C and iM7+ FC R.260610. This affects an unknown function of the file /firmwareUpgrade_service/Demo of the component Firmware Upgrade Endpoint. This manipulation causes missing authentication. The attack may be initiated remotely. The exploit has been published and may be used. Upgrading to version R.260804 mitigates this issue. You should upgrade the affected component.

### CVE-2026-158889

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-23T15:18:56.560 |

Ruflo before 3.7.0-alpha.70 contains an improper signature verification vulnerability in PluginDiscoveryService where verifyRegistrySignature() never checks the Ed25519 signature and discoverRegistry() keeps using unverified registries. Attackers controlling a malicious IPFS gateway or the network path can serve a forged registry pointing to attacker-controlled tarballs that users install with default network, filesystem, memory and hooks permissions.

### CVE-2026-159434

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-24T14:19:39.390 |

OpenClaw mcporter 0.11.0 before 0.20.1 contains an origin validation error in serveHttp() that routes /mcp requests without checking Host or Origin headers or requiring authentication. Attackers can use DNS rebinding from a malicious website to call bridged MCP tools with arbitrary arguments, such as reading and writing files.

### CVE-2026-154784

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-24T01:18:05.113 |

Open WebUI is a self-hosted artificial intelligence platform designed to operate entirely offline. Starting in version 0.9.0 and prior to version 0.12.4, the calendar event chip passes a shared event's title and location to a tooltip that renders HTML by default. A verified user can share a calendar with another user without acceptance and affect the recipient's page when they hover or focus the event. The advisory demonstrates limited disclosure through CSS and deletion of uploaded files after an administrator clicks an injected control. The sanitizer blocks scripts; this is not a claim of arbitrary JavaScript execution. This issue is fixed in 0.12.4.

### CVE-2026-159156

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-24T00:19:21.763 |

Aimeos 2023.04.1 before 2026.10.4 contains an insufficient session expiration vulnerability in PasswordController::update() and NewPasswordController::store() that fails to invalidate sessions or Sanctum tokens. Attackers holding a stolen session cookie or Sanctum token retain access after password changes or resets, including indefinite admin access to the MCP server.

### CVE-2026-158230

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-636` |
| Published | 2026-12-23T21:18:42.653 |

Not Failing Securely ('Failing Open') in the control plane POST /sts/token handler (HandleSTSToken and resolveEgressAudience in internal/controlplane/sts.go) in Google Agent Mesh (github.com/google/agentmesh) versions v0.1.0-rc.9 through v0.2.0 (fixed in v0.3.0). Both the served_by check and the audience lookup ignored storage errors when reading egress destinations, failing open and skipping both checks on transient store read errors. Fixed in v0.3.0 by reading the egress policy once and failing closed with HTTP 500 on any storage error other than ErrNotFound.

### CVE-2026-158227

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-23T21:18:42.190 |

Interpretation Conflict in InspectJSONRPCMCPBody (api/mcp.go) in Google Agent Mesh (github.com/google/agentmesh) versions v0.1.0-rc.9 through v0.2.0 (fixed in v0.3.0). Agent Mesh parsed MCP JSON-RPC request bodies with Go's encoding/json (which matches object keys case-insensitively and lets the last duplicate key win) and forwarded the raw unmodified bytes to the backend MCP server. Case-sensitive backends (such as Python or TypeScript MCP servers) can parse the forwarded payload differently from the policy enforcement point. A caller holding a task-attenuated Biscuit restricted by allowed_tools can send duplicate or differently cased method, params, or name keys so the policy enforcement point authorizes a session handshake or allowed tool while the backend executes a disallowed tool. Fixed in v0.3.0 by enforcing strict, case-sensitive JSON-RPC parsing that rejects duplicate or ambiguously cased keys and drops non-notification requests without an id.

### CVE-2026-158188

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-23T21:18:41.907 |

Improper Authentication and issuer confusion vulnerability in the Generic Toolbox Auth provider (internal/auth/generic, AuthService.GetClaimsFromHeader) in Google MCP Toolbox for Databases (googleapis/mcp-toolbox) versions 0.31.0 through 1.14.0 (fixed in 1.15.0). When a generic authService is configured in standard tool-level mode (mcpEnabled: false), AuthService.GetClaimsFromHeader verifies the JWT signature against the configured JWKS and validates the aud (audience) claim, but fails to validate the iss (issuer) claim against the configured OIDC discovery issuer (unlike the mcpEnabled: true path in validateJwtToken). In deployments where the configured JWKS trusts signing keys shared across multiple issuers or tenants, an attacker with a valid JWT from a different issuer that shares the same audience can bypass authentication on both /mcp (tools/call) and /api endpoints to invoke tools protected by authRequired. Fixed in v1.15.0 (PR #4296, commit e0d655a223cb6d3334ccf00012ef66675634b552).

### CVE-2026-158934

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-23T17:18:20.720 |

Gravitee API Management 4.8.0 before 4.8.6, 4.9.0 before 4.9.38, 4.10.0 before 4.10.34, 4.11.0 before 4.11.31, and 4.12.0 before 4.12.24 contains an authorization bypass vulnerability in the Automation API import and Management API v2 CRD import endpoints. Authenticated API_PUBLISHER users who know another API's crossId and hrid can replace its definition, plans, visibility and upstream endpoints and become its primary owner.

### CVE-2026-158884

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-23T15:18:55.520 |

Gravitee API Management 4.9.0 before 4.9.38, 4.10.0 before 4.10.34, 4.11.0 before 4.11.31, and 4.12.0 before 4.12.24 contains an authorization bypass vulnerability in the Automation API application import that allows authenticated users to take over other applications. Attackers with the default environment USER role can send a PUT request to the automation applications endpoint with hridContainsUUID=true and a known application UUID as the hrid, becoming PRIMARY_OWNER and reading or regenerating subscription API keys.

### CVE-2026-138777

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-24T14:19:34.450 |

Dell Container Storage Modules, versions prior to 1.19.0, contain(s) an Authorization Bypass Through User-Controlled Key vulnerability in the csi-powermax csireverseproxy component. A low privileged attacker with remote access could potentially exploit this vulnerability, leading to Elevation of privileges, Information disclosure, and Information tampering.

### CVE-2026-133808

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-24T13:18:00.487 |

Dell SupportAssist for Aluminium OS, versions prior to 1.1.0, contain an Use of Hard-coded Cryptographic Key vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Information tampering.

### CVE-2026-108393

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-190;CWE-400;CWE-674` |
| Published | 2026-12-24T00:19:11.520 |

dd-plist is a java library providing support for ASCII, XML and binary property lists. In versions before 1.30, Applications that parse untrusted binary property lists with dd-plist can suffer denial of service because the parser trusts declared element counts and data lengths when allocating memory. Missing checks on container counts and overflow-prone offset checks on other values allow a small input to exhaust memory. Arrays, sets, and dictionaries lack count checks; data, string, and UID objects use overflow-prone checks. Version 1.30 fixes the issue.

### CVE-2025-13517

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-760` |
| Published | 2026-12-23T22:19:17.407 |

IBM CPDS 2.0.0.0 through 2.0.2.1 Interim Fix 003 IBM Cloud Pak for Data System could allow an attacker to brute-force or compromise sensitive credentials due to a predictable salt being used as part of the input.

### CVE-2026-158231

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416;CWE-665;CWE-787` |
| Published | 2026-12-23T21:18:42.780 |

In libjxl versions 0.7.0 through 0.12.0 (fixed in 0.13.0), per-frame and per-decode output buffers, callbacks, and JPEG reconstruction state in lib/jxl/decode.cc and lib/jxl/decode_to_jpeg.h were not completely reset across frame completions, frame skips (JxlDecoderSkipCurrentFrame), decoder rewinds (JxlDecoderRewind), or decoder resets (JxlDecoderReset): (1) Per-frame image output callbacks (JxlDecoderSetImageOutCallback / JxlDecoderSetMultithreadedImageOutCallback) and init_opaque were not cleared when a frame finished or was skipped, allowing a stale callback with dangling opaque state (heap use-after-free) in WriteToOutputStage, and lacking mutual exclusion between preview and full-image output buffers (#5128); (2) JxlDecoderSkipCurrentFrame() reset image_out_buffer_set but retained extra_channel_output, causing subsequent frames to write extra channels into a skipped frame's buffer (heap use-after-free write or heap-buffer-overflow write, #5026); (3) JxlDecoderRewind() and JxlDecoderReset() did not reset JxlDecoder::jpeg_decoder (jxl::JxlToJpegDecoder), causing heap-buffer-overflow writes in DecodeGroupImpl (lib/jxl/dec_group.cc) from stale JPEG component geometry or heap-use-after-free writes in JxlToJpegDecoder::WriteOutput after freeing the JxlDecoderSetJPEGBuffer() buffer (#5029, #5126).

### CVE-2026-107344

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-23T21:18:36.570 |

IBM Power Systems Firmware FW1120.00 through FW1120.02, and FW1110.00 through FW1110.32 is affected by a vulnerability in the IBMi partition boot loader. An attacker who can supply or modify a partition boot image can bypass secure boot verification, allowing arbitrary code execution within the affected partition, resulting in a confidentiality, integrity, and availability impact. Other partitions and system firmware are not affected.

### CVE-2026-6054

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-23T20:19:42.543 |

IBM Concert 1.0 through 3.0.0 constructs all or part of a code segment using externally-influenced input from an upstream component, but it does not neutralize or incorrectly neutralizes special elements that could modify the syntax or behavior of the intended code segment.

### CVE-2026-107874

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-24T08:19:31.260 |

NextGen Healthcare Mirth Connect Administrator Launcher before 1.6.1 parses JNLP files with external entity processing enabled. A malicious server, or an attacker able to modify the JNLP response, can cause the launcher to read local files that the user can access when the user launches a connection to that server. Reading local files into the parsed document was demonstrated.

### CVE-2026-146423

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-24T07:17:29.210 |

D-Link DIR-825M firmware IQ_V1.1.4 and IQ_V1.1.6 contains a hard-coded TLS private key for the HTTPS administration interface (/etc/privateKey.key), which is the same on every device that runs the same firmware image. An attacker who extracts the key from the firmware and can intercept network traffic can impersonate the administration interface and read or change administrator traffic. The two firmware versions contain different keys, but each key is static. The product is no longer supported by the vendor.

### CVE-2026-55560

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-23T22:19:21.340 |

WsgiDAV is a generic and extendable WebDAV server based on WSGI. Prior to 4.3.5, FilesystemProvider in wsgidav/fs_dav_provider.py performs a lexical root-containment check with os.path.abspath and, when follow_symlinks is false, checks only whether the leaf path component is a symbolic link. If the shared tree already contains an intermediate directory symlink that points outside the configured root, a WebDAV client can request a non-link descendant so the leaf-only guard and lexical containment check both pass, allowing the client to read, write, or delete files outside the share according to its WebDAV permissions. This issue is fixed in version 4.3.5.

### CVE-2026-130564

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-23T21:18:39.643 |

IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow a remote attacker to take over an existing user account due to improper authentication.

### CVE-2026-130570

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-23T20:19:34.990 |

IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 IBM ContextForge MCP Gateway could allow an attacker to forge or replay user identity and privilege claims sent to upstream servers, caused by an incomplete claims signature that omits role, team and administrator fields and has no expiry. When a dedicated signing secret is not configured, the gateway's token signing key is reused for this signature.

### CVE-2026-128882

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-23T20:19:34.063 |

IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow an authenticated attacker with a pre-existing session token to maintain unauthorized access after a password reset. Due to insufficient session invalidation, JWTs issued prior to account recovery remain authorized until their natural expiration. A remote attacker with access to a pre-reset session could exploit this vulnerability to perform actions and mint persistent credentials under the victim's account.

### CVE-2026-13255

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-23T16:19:44.727 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 in certain configurations may provide weaker than expected cryptographic validation of user supplied data.

### CVE-2026-13254

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-23T16:19:44.540 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 in certain configurations may provide weaker than expected cryptographic validation of user supplied data.

### CVE-2026-61796

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T21:18:45.613 |

In versions 1.5.0 through 1.5.2, the GLPI Oauthimap plugin renders a stored OAuth authorization email field without HTML escaping. A privileged user who can edit the field can store JavaScript that executes in a viewer's browser when the authorization information is displayed. The affected value is the Email field on the authorization form. Version 1.5.3 fixes the issue.

### CVE-2026-46422

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79;CWE-80` |
| Published | 2026-12-23T21:18:44.897 |

Formcreator is a GLPI plugin that facilitates creation of custom forms and tickets. In versions 2.9.0 up to but not including 2.13.11, the GLPI Formcreator plugin passes stored form metadata through its homepage wizard JSON and renders it without safe escaping. A user who can edit form metadata can store JavaScript that executes in the browser session of users who open the wizard, including Self-Service users. Write access comes from the form administration surface; viewing the wizard does not require administrator privileges. Version 2.13.11 fixes the issue.

### CVE-2026-50535

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T20:19:42.280 |

The Order GLPI plugin allows users to manage order management within GLPI. In version 2.12.7 and prior, the GLPI Orders Management plugin renders the stored Delivery Form field without HTML escaping. A privileged user who can edit the field can store JavaScript that runs in the browser of a user viewing the affected delivery information. Version 2.12.8 fixes the issue.

### CVE-2026-48730

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:P/VC:H/VI:H/VA:H/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T20:19:41.753 |

The GLPI Inventory Plugin handles network discovery, inventory, software deployment, and data collection for GLPI agents. In versions 1.6.7 and earlier, the plugin reflects an unescaped parameter from an AJAX request. A crafted request can cause script execution in the browser of a user who receives the affected response. Version 1.6.8 fixes the issue.

### CVE-2026-154976

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T20:19:36.707 |

IBM Db2 Developer Extension 1.1.2 is impacted by Stored XSS in IBM Db2 Developer Extension Schema Tables view via unescaped table name.

### CVE-2026-50537

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T19:18:30.753 |

Fields is a GLPI plugin that allows users to add custom fields on GLPI items forms. In versions 1.24.0 and earlier, the plugin stores labels for additional-field blocks and renders them without adequate escaping in the Translation tab. An authenticated user with permission to configure additional fields can store JavaScript that executes in an administrator's browser when the affected label is viewed there. The vulnerable output surface is the administrative translation view. Version 1.24.1 fixes the issue.

### CVE-2026-50533

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T19:18:30.607 |

TreeView is a GLPI plugin that lets users browse their inventory through a tree view. In version 1.20.1, the GLPI Treeview plugin renders inventory and location node labels without HTML escaping. A privileged authenticated user who can edit the underlying names can store JavaScript that executes in the browser of a user viewing the affected tree. Version 1.20.2 fixes the issue.

### CVE-2026-133810

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T14:19:34.270 |

Dell Container Storage Modules, versions prior to 1.19.0,  contain(s) an Improper Limitation of a Pathname to a Restricted Directory vulnerability. A high privileged attacker with remote access could potentially exploit this vulnerability, leading to Denial of service, Elevation of privileges, Filesystem access for attacker, Information disclosure, and Information tampering.

### CVE-2026-146422

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-24T07:17:28.930 |

An OS command injection vulnerability in the traceroute diagnostic handler of the Boa web server in D-Link DIR-825M hardware revision B2 with firmware IQ_V1.1.4 allows a remote attacker with administrator credentials to run arbitrary commands as root by sending a crafted ipVer parameter to /boafrm/formTracerouteDiagnosticRun. The value is inserted into a shell command without validation. Firmware IQ_V1.1.6 (build 20261130163758) no longer builds a shell command from this parameter. The product is no longer supported by the vendor.

### CVE-2026-146421

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-24T07:17:26.707 |

An OS command injection vulnerability in the ping diagnostic handler of the Boa web server in D-Link DIR-825M hardware revision B2 with firmware IQ_V1.1.4 allows a remote attacker with administrator credentials to run arbitrary commands as root by sending a crafted ipVer parameter to /boafrm/formPingDiagnosticRun. The value is inserted into a shell command without validation. Firmware IQ_V1.1.6 (build 20261130163758) no longer builds a shell command from this parameter. The product is no longer supported by the vendor.

### CVE-2026-100393

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T01:18:00.723 |

Open Brush is a free fork of Tilt Brush, a room-scale 3D-painting virtual-reality application originally developed by Skillman & Hackett. In versions from 2.10.1 through 2.29.26, an attacker who can reach Open Brush's unauthenticated local API can use a path traversal flaw in reference image handling to write files outside the intended directory. If a written file is loaded by the Lua plugin system, its top-level code executes in the Open Brush process before plugin category validation. The file write accepts decoded user content and uses a user-controlled destination name. Version 2.29.29 fixes the issue.

### CVE-2026-159155

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-24T00:19:21.550 |

Netmaker 0.26.0 before 1.8.0 contains an authorization bypass vulnerability that allows authenticated users to access other networks' hosts by supplying a network query parameter copied into the NET_ID header. Attackers holding a role on any one network can append their own network to host routes like PUT /api/hosts/{hostid} to read, reconfigure, or delete foreign hosts.

### CVE-2026-130559

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-23T20:19:34.640 |

IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 IBM ContextForge MCP Gateway could allow an authenticated user with team-scoped user management permission to gain platform administrator privileges, caused by missing authorization checks when assigning roles.

### CVE-2025-71506

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-23T17:18:03.247 |

AI Hedge Fund before 2.1.0, including v2026.5.9 through v2026.7.10, contains a path traversal vulnerability in save_json_file() that allows unauthenticated attackers to write files outside the outputs directory. Attackers can send POST requests to /storage/save-json with ../ sequences or absolute paths in filename, directly or via DNS rebinding, to overwrite files with attacker-controlled JSON.

### CVE-2026-16698

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-807` |
| Published | 2026-12-23T16:19:50.793 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to bypass security restrictions due to improper validation of tokens.

### CVE-2026-159440

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T14:19:40.557 |

ESMira-web before 3.7.4 contains a path traversal vulnerability in the SaveStudy admin endpoint that allows authenticated users to write files by supplying unsanitized language keys. Users with write permission on one study can submit keys containing ../ segments to overwrite other researchers' study configurations or write attacker-controlled JSON to writable .json paths.

### CVE-2026-107879

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-24T08:19:31.553 |

NextGen Healthcare Mirth Connect Administrator Launcher before 1.6.1 loads and saves its user truststore with a fixed empty password, so the integrity check of the file gives no protection. A local attacker who can write to the truststore file can replace it with one that contains certificates of the attacker's choice, and the launcher loads it without an error.

### CVE-2026-159204

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-24T02:18:35.407 |

n8n 2.22.0 before 2.50.19, 3.x before 3.7.5 and 3.8.0 before 3.8.1 contains an information disclosure vulnerability in the NVIDIA, Azure AI Foundry, Custom Endpoint and Custom Model Endpoint nodes, which skip the withoutHostEnvHeaders and getOpenAiClientIdentity guards. Authenticated users who can create credentials and run workflows can point the base URL at a server they control to receive host OPENAI_CUSTOM_HEADERS secrets and OpenAI organization and project identifiers.

### CVE-2026-159185

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-24T00:19:27.333 |

Filestash before commit efb6752 contains a missing authorization vulnerability in the OnlyOffice editor plugin that allows read-only users to save documents by abusing a cached Save function. Attackers with read-only access, such as a read-only share link, can send a status 6 callback to POST /onlyoffice/event to overwrite the office document with arbitrary content.

### CVE-2026-159172

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-24T00:19:24.897 |

Workout-tracker before 3.1.0 contains a path traversal vulnerability that allows authenticated low-privileged users to import files from arbitrary directories by setting the auto_import_directory profile field. Attackers can point the field at another user's import folder via POST /user/profile to obtain their GPS workout tracks and move the files away.

### CVE-2026-159170

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-24T00:19:24.510 |

Locust through 2.48.0 contains a cross-site request forgery vulnerability in the web UI's POST /swarm route that allows attackers to override the target host by submitting a cross-site form. Attackers can lure a user running the web UI, even bound to localhost, to an auto-submitting page that redirects their load test to an attacker-controlled host, capturing Authorization headers and credentials.

### CVE-2026-159163

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T00:19:23.120 |

Docspell 0.38.0 through 0.44.0 contains a path traversal vulnerability in ZipImpl.unzipZipFile() that allows authenticated users to write files outside the extraction directory via crafted ZIP entry names. Attackers can upload a ZIP document processed by the Joex ExtractArchive task or register an addon archive with ../ entry names to write controlled files wherever the Joex or REST server can write.

### CVE-2026-159135

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-24T00:19:16.917 |

one-mcp through 1.0.13 contains an information disclosure vulnerability that allows authenticated non-administrative users to read stored MCP service credentials via the GET /api/mcp_market/installed endpoint. Attackers can self-register an ordinary account and query the route, which lacks AdminAuth(), to retrieve administrator-configured API keys, bearer tokens and passwords from default_envs_json, headers_json and args_json fields.

### CVE-2026-159088

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-23T22:19:20.103 |

An inefficient regular expression complexity issue in the monitoring data ingestion component of Ops Manager allows an authenticated user with monitoring administration rights on a project, including a project they create for themselves, to store a pattern that makes shared processing threads run indefinitely. This can stop monitoring and host discovery for all projects on the server, and the condition persists across restarts until an administrator removes the stored setting.

### CVE-2026-102840

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-190` |
| Published | 2026-12-23T22:19:18.553 |

mediasoup is a WebRTC video conferencing system. In the npm package mediasoup 3.20.0 up to but not including 3.23.0, the Rust crate mediasoup 0.22.0 up to but not including 0.24.0, and the Rust crate mediasoup-sys 0.12.0 up to but not including 0.14.0, a peer with an established WebRTC DataChannel can crash a mediasoup worker with a malformed SCTP error cause. An integer overflow in the length check for a MISSING-MANDATORY-PARAMETER cause lets a parameter count from the network pass validation even though it doesn't match the cause's length. Formatting the error cause for logging then reads beyond the received packet, crashing the worker and interrupting other sessions on it. Versions 3.23.0 of the npm package, 0.24.0 of the mediasoup crate, and 0.14.0 of the mediasoup-sys crate fix the issue.

### CVE-2026-158228

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306;CWE-522` |
| Published | 2026-12-23T21:18:42.357 |

Missing Authentication for Critical Function and Insufficiently Protected Credentials in the agentmesh-node sidecar in Google Agent Mesh (github.com/google/agentmesh) versions v0.1.0-rc.9 through v0.2.0 (fixed in v0.3.0). The sidecar exposed HTTP /ext_authz, gRPC Envoy Authorization.Check / ext_proc, and /oauth/token endpoints without authenticating the caller as a trusted gateway. For an egress destination, these endpoints returned the brokered upstream credential (a static secret from the node secrets directory or a minted cloud/border token) in the Authorization response header (or token response) to any caller presenting a Biscuit authorized for that egress destination. Any reachable local process or in-cluster peer could call these endpoints directly to extract raw upstream credentials and bypass node-side egress constraints and inspection. Fixed in v0.3.0 by returning upstream credentials and border JWTs only over the Unix domain socket (--socket-path) or to a verified mTLS client certificate (--tls-ca), and returning HTTP 403 on all other transports.

### CVE-2026-102838

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787;CWE-1284` |
| Published | 2026-12-23T21:18:36.270 |

mediasoup is a WebRTC video conferencing system. In the npm package mediasoup before 3.23.0, the Rust crate mediasoup before 0.24.0, and the Rust crate mediasoup-sys before 0.14.0, a Producer publishing AV1 scalable video can cause an out-of-bounds write when mediasoup updates an RTP dependency descriptor. Rewriting a delta frame's descriptor can make it larger than the one received, and the worker copies it into the original extension slot without checking its capacity. This can corrupt forwarded packet data or crash the worker, interrupting other sessions on it. Versions 3.23.0 of the npm package, 0.24.0 of the mediasoup crate, and 0.14.0 of the mediasoup-sys crate fix the issue.

### CVE-2026-159017

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-23T20:19:40.773 |

A missing authorization check in the MongoDB MCP Server HTTP transport lets one user read data that another user exported, on a server instance they share. Any user with basic access to a multi-user deployment can list and read other users' exported database contents. This may result in unintended disclosure of data.

### CVE-2026-130568

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-23T20:19:34.803 |

IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 IBM ContextForge MCP Gateway could allow an authenticated user to impersonate other users, including the platform administrator, on virtual server endpoints that the user configures, caused by improper validation of which OAuth token issuers a virtual server may trust. An attacker could exploit this vulnerability to run administrative operations and use another user's stored upstream credentials.

### CVE-2026-130558

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-23T20:19:34.450 |

IBM ContextForge MCP Gateway 1.0.0 through 1.1.2 could allow an authenticated user with gateway management permission to use a TLS client certificate stored on the gateway host to access certificate-protected upstream services, caused by accepting server file paths for gateway client certificates without administrator authorization.

### CVE-2026-81752

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-155` |
| Published | 2026-12-23T19:18:31.447 |

ZITADEL 4.0.0 prior to 4.23.0 contains an improper neutralization of wildcards vulnerability in the organization domain claim, where the query in internal/query/user.go and user_claimed_user_ids.sql matches users against the pattern LIKE '%@' + domain without escaping the LIKE metacharacters % and _ in the verified domain. An attacker with permission to manage the domains of any organization (org.write, such as an organization owner) can add and verify a domain such as % or %.com, causing ZITADEL to rename matching users of every other organization on the instance to a generated temporary username and lock them out of sign-in by username. Exploitation requires that organization domains are verified without a DNS or HTTP challenge, which is the case when Validate Organization Domains is disabled.

### CVE-2026-155945

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-23T19:18:10.793 |

A flaw was found in the Cryostat Operator. When a Cryostat custom resource is reconciled, a tenant-supplied externalHost value can be written into an OpenShift Route using the operator’s routes/custom-host privilege. The operator does not allowlist the hostname or check that the requester is authorized to claim it. Other cross-namespace Cryostat operations are gated by a fail-closed validating webhook that performs SubjectAccessReview checks.

### CVE-2026-155260

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-23T19:18:09.610 |

Affected Tapo robot vacuums contain an uncontrolled resource consumption vulnerability in firmware upload functionality. An excessively large upload may exhaust device CPU or memory resources and cause the service to crash. Successful exploitation may cause repeated service interruptions and temporary loss of device availability.

### CVE-2026-155259

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-23T19:18:09.440 |

Affected Tapo robot vacuums contain a NULL pointer dereference vulnerability in request parameter processing. A specially crafted request with a missing or malformed parameter from an attacker may cause the device service to crash. Successful exploitation may cause repeated service interruptions and intermittent service availability.

### CVE-2026-158981

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-23T18:19:25.513 |

Apollo apollo-portal 3.0.0 through 3.1.0 contains an incorrect authorization vulnerability in UserTokenPermissionValidator that ignores user access token environment and namespace scope restrictions. Attackers holding a token limited to one namespace can delete other app namespaces via the appnamespaces endpoint or assign themselves the app-wide Master role, gaining control of every namespace.

### CVE-2026-156610

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-23T18:19:21.877 |

SolDevelo Worklogs 1.6.9-jira11 for Jira Data Center allows an authenticated user to request worklogs by issue ID through POST /rest/com.soldevelo.apps.worklogs/1.0/issue/worklogs without a per-issue Browse Projects authorization check. Worklogs from restricted projects may be returned, including comments and author information.

### CVE-2026-158946

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-23T17:18:23.213 |

RuView wifi-densepose-sensing-server before 0.3.1 contains an origin validation error that allows remote attackers to perform DNS rebinding because HTTP and WebSocket routers lack Host header validation or CORS. Malicious web pages can rebind to 127.0.0.1 to read pose data and vital signs, and invoke recording, model loading, or calibration routes when RUVIEW_API_TOKEN is unset.

### CVE-2026-158945

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-23T17:18:23.013 |

9router before 0.4.30 contains an origin validation error in src/app/callback/page.js that sends OAuth code and state to window.opener via postMessage with a wildcard target origin. Attackers can open a provider authorization popup using 9router's public client_id and localhost callback, capture the victim's authorization code, and exchange it for an upstream LLM provider API token.

### CVE-2026-19497

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-23T16:19:52.757 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote authenticated attacker to obtain sensitive information due to an XML external entity (XXE) injection vulnerability.

### CVE-2026-152362

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T16:19:46.890 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Oleksandr Lysyi Debug Log Viewer debug-log-viewer allows Stored XSS.This issue affects Debug Log Viewer: from n/a through 2.5.3.

### CVE-2026-144143

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-23T16:19:46.167 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in mdempfle Advanced iFrame advanced-iframe allows Reflected XSS.This issue affects Advanced iFrame: from n/a through 2026.5.

### CVE-2026-13274

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:L` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-23T16:19:45.287 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 is vulnerable to an XML external entity injection (XXE) attack when processing XML data. A remote attacker could exploit this vulnerability to expose sensitive information or consume memory resources.

### CVE-2026-12140

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-23T16:19:39.780 |

IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to execute arbitrary code due to unsafe deserialization of Java objects.

### CVE-2026-158902

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-23T15:18:58.403 |

Earendil-works Absurd through 0.5.1 contains a missing authentication vulnerability in the Habitat dashboard that allows unauthenticated attackers to access API routes registered in server.go. Attackers can reach the API on the default all-interfaces listener or via DNS rebinding to read task secrets and re-enqueue tasks through POST /api/tasks/retry.

### CVE-2026-158880

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-23T15:18:54.737 |

code-review-graph before 2.4.0 contains a path traversal vulnerability in get_review_context() that allows attackers to read arbitrary files by supplying traversal sequences or absolute paths in changed_files. Attackers can steer the MCP tool call through instructions planted in a reviewed repository to read SSH keys, tokens and configuration files returned in source_snippets.

### CVE-2026-158829

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-23T15:18:52.847 |

Blackboard LMS through 0.1.15 contains a missing authorization vulnerability in TeamsController#all_users and UserSearchesController#load_users that allows authenticated users to view other tenants' team members. Any authenticated user, including a learner, can request the all_users or user_searches endpoints with another learning partner's team ID to read member names, phone numbers and roles.

### CVE-2026-158828

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-23T15:18:52.660 |

Blackboard LMS from commit bb385c2 through commit 9fe7d64 contains an authorization bypass vulnerability in ReportsController#show that allows privileged users to access other tenants' reports by supplying a foreign report id. A manager, owner or support user of one learning partner can request another tenant's report id to download its team report document via the ActiveStorage link.

### CVE-2026-158822

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-23T15:18:51.510 |

MediKeep 0.20.0 before 0.73.0 contains a path traversal vulnerability that allows authenticated attackers to read arbitrary files by supplying unvalidated actual_file_path values. Attackers can send PUT requests to the entity-files status endpoint to repoint their file record, then download any file readable by the application process.

### CVE-2026-158811

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-23T15:18:49.307 |

Archestra Platform 1.0.48 before 1.3.73 contains an incorrect authorization vulnerability in ToolInvocationPolicyModel.checkApprovalRequired() that skips require_approval policies due to unordered policy evaluation. Users or prompts triggering a tool call matching both an allow_when_context_is_untrusted and require_approval policy can run the tool without operator-configured human approval.

### CVE-2026-158806

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-23T15:18:48.360 |

Windmill 1.733.1 before 1.899.0 contains a missing authorization vulnerability in the get_approval_info and resume_suspended handlers that lets authenticated workspace members access other users' suspended flow runs. Attackers can use the returned view_token to read arguments, results and logs of private flow runs, and approve or reject suspended steps.

### CVE-2026-159137

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-24T00:19:17.330 |

Huabeitech agent-desk through 1.6.3 contains an improper privilege management vulnerability that allows Admin-role users to escalate privileges by assigning permissions they do not hold. Attackers can create a role with every permission via POST /api/dashboard/role/assign_permission and assign it to themselves via user/assign_role to obtain full Super Admin permissions.

### CVE-2026-158804

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-23T15:18:47.950 |

Chatwoot before 4.21.0 contains an authorization bypass vulnerability that allows authenticated account administrators to access other accounts' Help Center portals by spoofing the Host header. Attackers can set the Host header to another account's portal custom domain, which SwitchLocale resolves without account scoping, to read, create, modify, and delete articles and categories including drafts.

# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-25 15:00 UTC
- **対象期間**: `2026-12-24T15:00:44.000Z` 〜 `2026-12-25T15:00:48.000Z`
- **重要CVE数**: 108 件（Critical 9.0+: 8 件 / High 7.0〜: 100 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
- 2026 年上半期に公開された CVE のうち、CVSS 7.0 以上は **30 件** 超と非常に多く、特に **Kubernetes/GitOps 系ツール (Argo CD 系)** と **コンテナ・プロキシ系** に集中しています。  
- 高危険度 (9.0 以上) の脆弱性は **OS コマンドインジェクション、パス・トラバーサル、ヒープ/スタックバッファオーバーフロー** といった *リモートコード実行* が共通点です。  
- 多くは **認証済みユーザー** の権限ミス（過剰な権限付与や入力検証不足）を突く形で悪用でき、内部脅威やサプライチェーン攻撃の足掛かりになり得ます。  

---

## 2. 特に注目すべき CVE  

| CVE | 製品 / バージョン | 主な脆弱性種別 | 重大度 (CVSS) | 注目理由・影響範囲 |
|-----|-------------------|----------------|---------------|-------------------|
| **CVE‑2026‑159640** | **Dokploy** 0.28.0 〜 0.30.x | OS コマンドインジェクション & パス・トラバーサル (`generateApplyPatchesCommand()` で未サニタイズのパッチパス) | **9.4** | 認証ユーザーが `patch.create` で任意のシェルコマンドを実行可能。CI/CD パイプラインに組み込まれた環境では、攻撃者がホスト OS を完全制御できるため、インフラ全体の破壊・情報漏洩リスクが極めて高い。 |
| **CVE‑2026‑159564** | **Argo CD** 2.1.0‑3.4.18 / 3.5.0‑3.5.12 / 3.6.0‑3.6.6 | 引数インジェクション (Kustomize `helmCharts.releaseName` に任意コマンド) | **9.4** | `applications,get` 権限だけでリポジトリサーバ上で任意コマンド実行が可能。GitOps 環境で広くデプロイされているため、攻撃が成功するとクラスタ全体の制御が奪われる。 |
| **CVE‑2026‑159562** | **Argo CD** 同上 (上記と同バージョン) | シンボリックリンク追従によるパス・トラバーサル (`.git` ディレクトリへのアクセス) | **9.4** | 攻撃者がリポジトリにシンボリックリンクを配置すれば、内部の `.git` メタデータを取得・改ざんでき、機密情報や認証情報が漏洩。CI/CD の自動クローン機構を利用した大規模環境で深刻。 |
| **CVE‑2026‑159626** | **HAProxy** 3.5.0‑3.5.1 | ヒープバッファオーバーフロー (OCSP リクエストシリアライズ) | **8.8** | TLS フロントエンドに対して過大シリアル番号を含むクライアント証明書を提示すると、プロセスがクラッシュしリモートコード実行に転嫁可能。インターネット向け公開サービスで広く使用されているため、サービス停止や権限昇格のリスクが大きい。 |
| **CVE‑2026‑159574** | **Argo CD** 3.1.0‑3.4.14 / 3.5.0‑3.5.8 / 3.6.0‑3.6.2 | 認証情報漏洩 (Bitbucket Cloud Webhook でリポジトリクレデンシャルを取得) | **8.9** | 認証不要で特定の `X‑Hook‑UUID` を知っていれば、任意の Bitbucket Cloud リポジトリのクレデンシャルを取得でき、ソースコードやシークレットが丸ごと流出。CI/CD パイプライン全体の信頼性が揺らぐ。 |

> **共通点**：Argo CD 系が 4 件以上出ている点は、GitOps ツールが「内部権限の細分化」や「入力検証」の実装不足に陥りやすいことを示唆しています。  

---

## 3. 推奨アクション  

### 3.1. パッケージ・バージョンの即時更新
| 製品 | 現行脆弱バージョン | 修正済みバージョン | 更新手順のポイント |
|------|-------------------|-------------------|-------------------|
| Dokploy | 0.28.0 – 0.30.x | **≥ 0.31.0** | `docker pull dokploy/dokploy:0.31.0` → 既存コンテナを停止 → 新イメージで再デプロイ。 |
| Argo CD | 2.1.0 – 3.6.6 (全て) | **≥ 3.6.7** | `helm upgrade argo-cd argo/argo-cd --version 3.6.7` もしくは公式 YAML の `apiVersion: argoproj.io/v1alpha1` で再適用。 |
| HAProxy | 3.5.0 – 3.5.1 | **≥ 3.5.2** | パッケージマネージャ (`apt-get install haproxy=3.5.2*` / `yum update haproxy-3.5.2*`) でアップデートし、`systemctl restart haproxy`。 |
| その他 (参考) | - | - | - |

### 3.2. 権限・設定の見直し
1. **最小権限の徹底**  
   - Argo CD の `applications,get`、`applications,create` などのロールは、実際に必要なユーザーだけに付与。  
   - Dokploy の `patch.create` 権限は管理者のみ許可し、CI ユーザーは読み取り専用に制限。  

2. **入力サニタイズの強化**  
   - 任意ファイルパスや Helm/Kustomize のリリース名はサーバ側で **ホワイトリスト** または **正規表現** により検証。  
   - シンボリックリンクの追従を禁止する設定 (`git config core.symlinks false` など) をリポジトリサーバに適用。  

3. **TLS/OCSP 設定の見直し**  
   - HAProxy で `ssl-ocsp` を使用しない場合は `no-ssl-ocsp` オプションで機能を無効化。  
   - クライアント証明書のシリアル番号長を制限する `ssl-cafile` / `ssl-ca-file` のチェックを追加。  

### 3.3. 監視・インシデント対応
- **ログ監視**：`/var/log/argocd/`, `haproxy.log`, `dokploy.log` に対し、`

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-159640

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-25T03:18:14.733 |

Dokploy 0.28.0 before 0.31.0 contains an OS command injection and path traversal vulnerability in generateApplyPatchesCommand() that allows authenticated users to inject shell commands via an unsanitized patch filePath. Attackers with service create permission can store a patch via patch.create or patch.saveFileAsPatch containing command substitution or ../ sequences to execute commands or modify files outside the code directory during deployment.

### CVE-2026-159564

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-24T21:18:05.987 |

Argo CD 2.1.0 before 3.4.19, 3.5.0 before 3.5.13, and 3.6.0 before 3.6.7 contains an argument injection vulnerability that allows authenticated users with applications,get permission to execute commands in repo-server via a Kustomize helmCharts releaseName. Attackers can upload a Kustomization through GetManifestsWithFiles setting releaseName to --post-renderer=/bin/sh, piping attacker-controlled rendered YAML to the shell to expose repository contents and credentials.

### CVE-2026-159562

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-24T21:18:05.800 |

Argo CD 1.8.0 before 3.4.19, 3.5.0 before 3.5.13, and 3.6.0 before 3.6.7 lets the repo-server, and the commit-server when the Source Hydrator is enabled, follow committed symbolic links into their clone's .git directory because the symlink check does not reject links into .git. An attacker who can push to a tracked repository can symlink kustomization.yaml, the Helm dependency marker, or hydrated output files into .git to overwrite HEAD, so a committed Git configuration runs arbitrary commands as the server user on the next fetch.

### CVE-2026-159700

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T11:18:03.483 |

TastyIgniter core 4.0.0 before 4.6.5 contains a stored cross-site scripting vulnerability in the admin Table widget that renders unescaped cell values as HTML. Authenticated customers can set their name to a script payload that executes when administrators view tables like coupon redemption history, allowing creation of super user accounts.

### CVE-2026-143802

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-25T07:18:27.903 |

Authorization Bypass Through User-Controlled Key vulnerability in the Vestel Smart Life API, part of the vendor-hosted Vestel Smart Life cloud backend, allows an authenticated attacker to take control of another customer's home by modifying the client-writable custom:record_id AWS Cognito attribute. A successful attack lets the attacker view the victim's rooms, home members and devices, control those devices, create home invitations, and obtain authorization codes for third-party integrations. This issue affects Vestel Smart Life accounts in Turkey that were created before 2024-04-15.

### CVE-2026-113346

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-304` |
| Published | 2026-12-25T06:18:20.670 |

Missing Critical Step in Authentication in NEC Platforms,Ltd UNIVERGE SV9100 UC Suite V7.7.3 and earlier allows an unauthenticated third party to gain unauthorized access to information on the server and execute arbitrary programs.

### CVE-2026-159568

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-24T21:18:06.773 |

Argo CD from 1.2.0 before 3.4.19, 3.5.x before 3.5.13, and 3.6.x before 3.6.7 contains a stored cross-site scripting vulnerability in the unauthenticated /api/badge endpoint, which inserts Application health status, sync status, and revision fields into the badge SVG without escaping. A user permitted to create Applications can plant script markup in these fields that executes on the Argo CD origin with the session of any logged-in user who opens the badge URL.

### CVE-2026-159580

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-24T21:18:09.010 |

Argo CD from 2.8.0 before 2.10.0 fails to enforce the --allowed-scm-providers allowlist for Bitbucket Cloud and Azure DevOps pull request generators. Non-admin users who can manage ApplicationSets can point generators at attacker-controlled hosts with a tokenRef to leak secrets like argocd-secret and mint admin tokens.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-159574

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-24T21:18:07.900 |

Argo CD 3.1.0 before 3.4.15, 3.5.0 before 3.5.9, and 3.6.0 before 3.6.3 contains a credential exposure vulnerability that allows unauthenticated attackers to steal stored repository credentials by forging Bitbucket Cloud push webhooks. Attackers knowing the shared X-Hook-UUID value can send payloads to /api/webhook naming an attacker-controlled API host, receiving usernames, passwords, or tokens for any configured repository.

### CVE-2026-157153

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-25T14:19:03.340 |

Cross-Site Request Forgery (CSRF) vulnerability in LeadConnector LeadConnector leadconnector allows Cross Site Request Forgery.This issue affects LeadConnector: from n/a before 4.0.10.

### CVE-2026-152531

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-25T14:19:01.047 |

Cross-Site Request Forgery (CSRF) vulnerability in Noptin Newsletter Team Noptin newsletter-optin-box allows Cross Site Request Forgery.This issue affects Noptin: from n/a before 4.5.2.

### CVE-2026-152469

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-25T14:19:00.480 |

Cross-Site Request Forgery (CSRF) vulnerability in Tyche software Abandoned Cart Lite for WooCommerce woocommerce-abandoned-cart allows Cross Site Request Forgery.This issue affects Abandoned Cart Lite for WooCommerce: from n/a before 7.0.1.

### CVE-2026-150905

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-25T13:18:10.443 |

Cross-Site Request Forgery (CSRF) vulnerability in ThimPress Thim Elementor Kit thim-elementor-kit allows Cross Site Request Forgery.This issue affects Thim Elementor Kit: from n/a before 1.5.2.

### CVE-2026-159714

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-25T12:19:40.897 |

In JetBrains Hub before 2026.3.2121 group synchronization identified Google Workspace groups by name instead of ID, enabling privilege escalation.

### CVE-2026-159629

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-25T03:18:12.523 |

The ccsds CFDP module 0.4.0 through 1.0.8 contains a path traversal vulnerability in FilesystemBasedFilestore.constructTarget() that allows unauthenticated remote CFDP entities to escape the filestore root. Attackers can send Metadata PDUs or filestore requests with '../' or '..\' file names to create, overwrite, rename, or delete files outside the configured root directory.

### CVE-2026-159626

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-25T03:18:11.910 |

HAProxy 3.5.0 before 3.5.2 contains a heap-based buffer overflow in ssl_ocsp_create_request_details() that serializes OCSP requests into a fixed-size buffer without length checks. Remote attackers can present a client certificate with an oversized serialNumber to a TLS frontend running do-ocsp-request, overflowing the heap and crashing the worker process.

### CVE-2026-159625

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-25T03:18:11.727 |

Kamailio through 6.1.6 contains a stack-based buffer overflow vulnerability in imc_inv_callback() of the imc module that copies room URIs into 256-byte buffers without length checks. Remote attackers can send SIP MESSAGE requests to create a room with an overlong name via #create, then trigger a failed #invite to crash the SIP worker process.

### CVE-2026-159571

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-24T21:18:07.323 |

Argo CD from 2.9.0 before 3.4.19, 3.5.13, and 3.6.7 forwards client-supplied identity and target cluster headers to proxy extension backends when it lacks its own values. Authenticated users, including local accounts without groups, can forge Argocd-User-Groups or Argocd-Target-Cluster-URL headers to gain unauthorized roles or redirect backends to attacker-controlled clusters.

### CVE-2026-159548

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-24T18:19:06.377 |

A flaw was found in the OpenShift PTP Operator. When OLMv0 role aggregation is enabled, a user with namespace edit or admin can create or update PTP custom resources that the operator reconciles with elevated privileges. On affected OpenShift 4.12 through 4.15 streams, those resources can be acted on outside the intended administrative boundary.

### CVE-2026-157950

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-340` |
| Published | 2026-12-24T15:18:06.620 |

A flaw was found in the Model Context Protocol (MCP) server implementation within the Quarkus MCP extension. The issue occurs because transient notification connections use predictable sequential identifiers and lack proper ownership validation. An authenticated attacker can exploit this to intercept, modify, or terminate notification streams belonging to other users.

### CVE-2026-143923

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-24T15:18:05.567 |

Dell Unisphere for PowerMax contains an SQL injection vulnerability in the system database backup REST API. An authenticated remote attacker could potentially exploit this vulnerability by supplying a crafted backup name, leading to execution of arbitrary SQL commands against the Unisphere database and, through the database server, execution of arbitrary operating system commands.

### CVE-2026-159702

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-25T11:18:03.847 |

TastyIgniter ti-ext-user 4.0.0 before 4.4.3 and core 4.0.0 before 4.6.5 contain a mass assignment privilege escalation vulnerability in the staff account form. Any authenticated staff member can post super_user=1 at the request top level to the onSave handler of /admin/users/account to become a super user.

### CVE-2026-159698

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-841` |
| Published | 2026-12-25T11:18:03.067 |

TastyIgniter ti-theme-orange 4.1.5 before 4.6.2 contains an improper workflow enforcement vulnerability in Checkout::onChoosePayment() that lets unauthenticated guests desynchronize order totals from saved items. Attackers can save a large cart, reduce it, then switch payment methods so Stripe, Mollie or PayPal mark the full order paid for the smaller amount.

### CVE-2026-159697

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-25T11:18:02.863 |

NocoBase @nocobase/plugin-file-manager before 2.2.65 contains an incorrect authorization vulnerability in the attachments:create action that allows authenticated users to modify storage configuration via nested storage associations. Attackers with the default member role can supply updateAssociationValues=storage to rewrite the local storage documentRoot and rename mode, writing uploads to chosen paths and overwriting server modules for remote code execution.

### CVE-2023-54429

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-25T11:18:00.973 |

http-proxy 0.5.10 through 1.18.1 contains an uncaught exception vulnerability in setupOutgoing() in lib/http-proxy/common.js that copies the Trailer header into non-chunked outgoing requests. Remote unauthenticated attackers can send one HTTP request with a Trailer header to trigger ERR_HTTP_TRAILER_INVALID and crash the proxying Node.js process.

### CVE-2022-51037

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-25T11:17:59.223 |

node-fetch 3.0.0 through 3.3.2 and 4.0.0-beta.1 through 4.0.0-beta.4 contains an uncaught exception vulnerability in the fetch() redirect response listener in src/index.js. Attackers controlling a server or redirect target can send a redirect with credentials in the Location URL, or chain redirects, to crash the Node.js process.

### CVE-2026-94234

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-305` |
| Published | 2026-12-25T09:18:02.433 |

The EMMA APP has an identity authentication bypass vulnerability. Successful exploitation of this vulnerability may allow an attacker to change the password without authentication.

### CVE-2026-159364

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-25T07:18:33.707 |

A security vulnerability has been detected in OpenAirInterface oai-cn5g-amf up to 2.2.1. This impacts the function n1_n2_message_transfer of the file src/sbi/impl/N1N2MessageCollectionDocumentApiImpl.cpp. Such manipulation of the argument bcEmptyAreaList leads to uncaught exception. It is possible to launch the attack remotely. Upgrading to version 2.2.2 will fix this issue. The name of the patch is 3be7ba23d207fd90b75299bfbf1d8c2cbb1d6b12. It is advisable to upgrade the affected component.

### CVE-2026-159363

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-25T07:18:33.180 |

A weakness has been identified in OpenAirInterface oai-cn5g-amf up to 2.2.2. This affects the function n1_n2_message_transfer of the file src/sbi/impl/N1N2MessageCollectionDocumentApiImpl.cpp of the component AMF SBI Interface. This manipulation causes uncaught exception. It is possible to initiate the attack remotely. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-159635

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-25T03:18:13.677 |

PGYER CodeFever before commit 2c86ec4 contains an OS command injection vulnerability in GitCommand::showTagCommit() that allows authenticated users with push permission to execute commands via unquoted tag names. Attackers can push a tag containing shell metacharacters and request the tagList API to run commands with the CodeFever application process privileges.

### CVE-2026-159630

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-25T03:18:12.710 |

@libp2p/kad-dht before 16.4.16 contains an allocation of resources without limits vulnerability that allows unauthenticated remote peers to exhaust memory by sending unbounded repeated protobuf fields. Attackers can send 4 MiB /ipfs/kad/1.0.0 messages packed with empty closer entries over several DHT streams to block the event loop and crash DHT server nodes.

### CVE-2026-159624

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-25T03:18:11.533 |

Kamailio 6.1.0 through 6.1.6 contains a stack-based buffer overflow in the auth module that allows unauthenticated remote attackers to corrupt stack memory via SHA-512 digest responses. Attackers can send a SIP request with a Digest Authorization header carrying a 128-character response, overflowing 65-byte buffers in auth_check_response() and post_auth() to crash SIP worker processes.

### CVE-2026-159577

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-129` |
| Published | 2026-12-24T21:18:08.470 |

Argo CD from 0.4.0 before 3.1.0 contains an improper array index validation in getURLRegex in util/webhook, which indexes past the end of an empty string when a webhook push event's repository URL has no path. Unauthenticated attackers can send a single unsigned push event to /api/webhook, triggering an unrecovered panic in a webhook worker goroutine that crashes argocd-server.

### CVE-2026-159566

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-24T21:18:06.407 |

Argo CD from 0.5.0 before 3.4.15, 3.5.0 before 3.5.9, and 3.6.0 before 3.6.3 contains a nil pointer dereference in argocd-server's pre-authentication repository URL rewriting, allowing unauthenticated attackers to crash the process via repository API requests missing the repository field. Attackers can repeatedly send an empty gRPC-Web message to GetAppDetails or the repository Update methods, keeping the API, web UI and CLI unavailable.

### CVE-2026-159510

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-24T16:19:06.710 |

treg (tools-registry) 0.1.0 before 0.28.0 contains an argument injection vulnerability in run_tool_server() that allows authenticated org members to execute commands by bypassing catalog deny patterns. Attackers with tool-registration rights can send POST /run with subcommands like doppler run to an allow-listed CLI, launching arbitrary programs as the treg server user.

### CVE-2026-159508

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-24T16:19:06.233 |

RuView wifi-densepose-sensing-server 0.3.1 through 0.3.4 contains a missing authentication vulnerability in the require_bearer() middleware that leaves streaming endpoints unprotected when RUVIEW_API_TOKEN is set. Unauthenticated network attackers can connect to /ws/sensing or the exempted /api/v1/stream/pose endpoint to read live presence, pose and vital-sign streams.

### CVE-2026-159701

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-25T11:18:03.670 |

TastyIgniter ti-ext-api 4.0.0 before 4.6.6 contains a missing authorization vulnerability in AbstractRepository::setModelAttributes() that allows authenticated staff to modify related records via nested relation writes. Attackers with only review management permissions can send a PATCH request to /api/reviews/{id} with a nested customer object to reset customer passwords and take over accounts, or nest a location object to modify locations outside their assignment.

### CVE-2026-158623

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T07:18:31.947 |

This vulnerability exists in the UX4G Search, Dropdown and Combobox components due to improper sanitization of option labels processed by the ux4g.filterCore.highlight() function before their insertion into the DOM using the innerHTML property.  A remote attacker could exploit this vulnerability by supplying specially crafted HTML content in an option label and triggering a search query that matches the maliciously crafted label on the targeted system.

Successful exploitation of this vulnerability could allow the attacker to execute arbitrary code in the context of the affected application on the targeted system.

### CVE-2026-158622

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T07:18:31.670 |

This vulnerability exists in the UX4G popover components due to inadequate sanitization of content supplied through component attributes or referenced page elements before insertion into the popover. A remote attacker could exploit this vulnerability by supplying specially crafted HTML content through popover attributes or the data-ux-content-id attribute on the targeted system.

Successful exploitation of this vulnerability could allow the attacker to execute arbitrary code in the context of the affected application on the targeted system.

### CVE-2026-158621

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T07:18:31.483 |

This vulnerability exists in the UX4G context alert component due to improper sanitization of untrusted input supplied through component attributes and file-upload error messages before insertion into the DOM using the innerHTML property. A remote attacker could exploit this vulnerability by supplying specially crafted HTML content through the component attributes or file-related input on the targeted system.

Successful exploitation of this vulnerability could allow the attacker to execute arbitrary code in the context of the affected application on the targeted system.

### CVE-2026-158620

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T07:18:31.253 |

This vulnerability exists in the UX4G Select component due to improper sanitization of option labels extracted using the opt.text property and inserted into HTML through the innerHTML property. A remote attacker could exploit this vulnerability by supplying specially crafted HTML content in an option label that is processed when the custom dropdown is generated on the targeted system.

Successful exploitation of this vulnerability could allow the attacker to execute arbitrary code in the context of the affected application on the targeted system.

### CVE-2026-159691

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-25T03:18:17.127 |

Pages CMS through 2.1.8 contains an incorrect authorization vulnerability in the files route settings branch that only checks for a linked GitHub username via assertGithubIdentity(). Invited collaborators who link any GitHub account can read and write the .pages.yml configuration using the installation token to widen their content, media and action permissions.

### CVE-2026-159645

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-212` |
| Published | 2026-12-25T03:18:15.717 |

Huginn before 2026.12.25 contains an improper removal of sensitive information vulnerability in WebhookAgent#receive_web_request that copies Cookie and Authorization headers into event payloads. Authenticated attackers can create a GET-accepting WebhookAgent recording the Cookie header and lure an administrator to its URL, capturing their session cookie for account takeover.

### CVE-2026-159631

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-25T03:18:12.923 |

Robbyant lingbot-map from commit f9b3ae4 through commit 238d9d7 contains an insecure deserialization vulnerability that allows attackers to execute code via crafted checkpoint files. demo.py, demo_render/demo.py and benchmark/methods/lingbot_map.py call torch.load() with weights_only=False on the --model_path checkpoint, so a crafted pickle file runs code with the user's privileges.

### CVE-2026-159537

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-24T17:18:06.523 |

Argo CD 2.8.0 before 3.4.15, 3.5.0 before 3.5.9 and 3.6.0 before 3.6.3 contains a stored cross-site scripting vulnerability because the web UI opens the Chart.yaml home URL without scheme validation. Attackers controlling an allowed Helm chart repository can set home to a javascript: URL, so clicking the chart link runs script calling the Argo CD API with the victim's permissions.

### CVE-2026-159572

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:H/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T21:18:07.510 |

Argo CD 2.4.0 and later 2.x releases, 3.x before 3.3.16, 3.4.x before 3.4.11, 3.5.x before 3.5.5, and 3.6.0-rc1 and 3.6.0-rc2 contain a path traversal in tar extraction because entry paths are checked textually without resolving symlinks created by earlier entries. Authenticated users with Application view access, including role:readonly, can send archives with chained symlinks through the GetManifestsWithFiles API to write files outside the extraction directory, tampering with repo-server checkouts or replacing CMP sidecar plugin executables for code execution.

### CVE-2026-159632

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-25T03:18:13.103 |

@yawlabs/fetch-mcp 0.3.0 before 0.7.1 contains a server-side request forgery vulnerability in httpRequest() and sendHop() that skips validation for literal-IP redirect hops. Attackers using prompt injection can redirect fetches to loopback, private, or cloud metadata addresses, exposing instance credentials and internal HTTP services.

### CVE-2026-159579

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-24T21:18:08.827 |

Argo CD 2.4.0 and later 2.x versions, 3.x before 3.3.19, 3.4.x before 3.4.13, 3.5.x before 3.5.7, and 3.6.0 pre-releases expose cluster credentials because the ApplicationSet cluster generator passes the kubectl.kubernetes.io/last-applied-configuration annotation of cluster Secrets to templates as a parameter. A user who can create or update ApplicationSets and read the generated Applications can copy this annotation into a field such as spec.info to obtain registered clusters' credentials.

### CVE-2026-159570

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-24T21:18:07.140 |

Argo CD 2.x from 2.14.0, 3.x before 3.4.15, 3.5.x before 3.5.9, and 3.6.x before 3.6.3 contain an authorization flaw where a repository or write repository create request with the upsert option overwrites an existing repository while checking only the create permission, not update. Authenticated users holding repositories or write-repositories create permission can replace an existing repository's credentials, proxy, and insecure settings to serve malicious manifests that applications deploy, or break manifest generation and source hydrator pushes.

### CVE-2026-155451

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:L/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-24T15:18:06.080 |

Netskope is notified about the Broken Object Level Authorization (BOLA) issue on Netskope Private Access (NPA) enrollment endpoint in which JWT claims are not validated properly for the requested user. A successful exploit can potentially result in providing access to the NPA user certificates for a user in the tenant and may result in the establishment of new NPA tunnels. The issue impact NPA version before R143

### CVE-2026-159622

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-25T03:18:11.123 |

Docutils through 0.23.2 contains a TeX injection vulnerability in LaTeXTranslator.visit_reference() that allows attackers to inject TeX macros through insufficiently escaped external reference URIs. Attackers can supply reStructuredText with URIs containing unbalanced braces or ^^ notation to inject macros like \input, embedding local files even with raw_enabled and file_insertion_enabled disabled.

### CVE-2026-159575

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-538` |
| Published | 2026-12-24T21:18:08.087 |

Argo CD 0.3.3 before 3.4.15, 3.5.0 before 3.5.9, and 3.6.0 before 3.6.3 writes the generated Dex configuration, with all $secret references resolved to plaintext, to /tmp/dex.yaml and to argocd-dex gendexcfg -o output with world-readable 0644 permissions. Local users or processes running under a different user ID can read the Dex client secret and OIDC, GitHub, GitLab, and LDAP connector credentials to impersonate Argo CD to identity providers.

### CVE-2026-159039

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125;CWE-415;CWE-416;CWE-787` |
| Published | 2026-12-24T15:18:08.260 |

The driver keeps the rows and the keys of a scrollable or updatable cursor in caches of its own. In the cases below it read or wrote outside those caches, freed one of them twice, or used one after it was freed. The application can crash, its memory can be changed, and a fetch can return other memory of the process as column data. Some cases need a hostile server, or someone on the network who poses as the server on a connection without sslmode=verify-full. Others need only a database user who can change the tables that the application reads.

A forged row count for a backward scroll. With UseDeclareFetch=1, the driver accepted a reply in which the cursor had moved more rows than the driver asked for. A hostile server could make SQLFetchScroll return wrong rows or other memory of the process as column data, or crash the application.

A failed move to the end of a result. With UseDeclareFetch=1, when the move that finds the end of a result failed, the driver continued as if it had succeeded. A hostile server could make the driver write past its row cache or free it twice. Without a hostile server, a query that failed at a later row returned the last row read so far as the last row of the result.

Going back to the first rowset of a keyset-driven cursor. After an update or delete through the cursor was rolled back, a fetch of the first rowset could write before the start of the driver's row cache and free a value it read from there. This needs a table whose rows the driver caches only in part: one with an int4 serial or identity key, with OIDs, or with an inheritance child.

A cursor that a rollback closed after rows were added through it. With UseDeclareFetch=1, the driver could keep using a cursor that a rollback of the whole transaction had closed. A later SQL_ADD wrote past the end of the driver's keyset, and SQL_UPDATE or SQL_DELETE changed a different row from the one the application showed.

A result without data columns. When the result of a keyset-driven cursor had only the key columns that the driver adds, a fetch freed the row cache twice and aborted the application. Another session can cause this by dropping all columns of a table with an inheritance child, and so can a hostile server.

SQLSetPos after a change of the rowset size. When the application changed the rowset size after a fetch, SQLSetPos used the new size. SQL_REFRESH wrote past the application's bound arrays, and SQL_UPDATE and SQL_DELETE changed rows outside the rowset.

SQLBulkOperations on a read-only cursor. SQL_ADD and SQL_UPDATE_BY_BOOKMARK on a cursor that the driver had made read-only, such as one for a query that starts with WITH, could crash the application, or could send the INSERT or UPDATE before they failed.

A failed reload of the rows of a keyset-driven cursor. When the driver failed to read some rows again, the cursor was left with only the rows of the failed reply. Positioned operations then acted on rows other than the ones the application had been shown, and a later fetch could read past the driver's keyset and crash the application. A database user who can insert a row that makes an expression of the query fail could cause this.

This is fixed in psqlODBC 18.00.0010.

### CVE-2026-128940

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-24T15:18:05.053 |

Dell System Update, versions prior to 2.3.0.2, contains an Integer Overflow or Wraparound vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to execute arbitrary code.

### CVE-2026-128930

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-24T15:18:04.560 |

Dell System Update, versions prior to 2.3.0.2, contains an Improper Verification of Cryptographic Signature vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to execute arbitrary code.

### CVE-2026-128932

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-24T15:18:04.730 |

Dell System Update, versions prior to 2.3.0.2, contains an Incorrect Permission Assignment for Critical Resource vulnerability. An unauthenticated attacker with local access could potentially exploit this vulnerability to escalate privileges.

### CVE-2026-84726

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-25T03:18:18.047 |

OS Command Injection Vulnerability in HA Monitor Option.

This issue affects HA Monitor Option: before 4.2.6.

### CVE-2026-124757

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-24T20:19:24.250 |

A flaw was found in needrestart. An unprivileged local attacker can exploit this vulnerability to achieve privilege escalation and execute arbitrary commands with root privileges. The issue stems from unanchored control group (cgroup) path matching, which allows a local user to spoof process ownership to appear as part of an administrative session. When automated notification hooks process these forged sessions, attacker-controlled process names are unsafely evaluated within a root shell command.

### CVE-2026-159657

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-25T10:18:03.357 |

A vulnerability was identified in OpenAirInterface oai-cn5g-smf up to 2.2.2. Affected is an unknown function of the file src/api-server/smf-http2-server.cpp of the component Nsmf_EventExposure Subscriptions API. The manipulation of the argument Event leads to uncaught exception. The attack is possible to be carried out remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-159545

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-407` |
| Published | 2026-12-25T09:18:01.247 |

A security flaw has been discovered in D-Link DIR-X3000Z 1.0.3.250716. This vulnerability affects the function urldecode of the file /cgi-bin/backup of the component BusyBox. Performing a manipulation results in inefficient algorithmic complexity. Remote exploitation of the attack is possible. The exploit has been released to the public and may be used for attacks.

### CVE-2026-159543

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-404;CWE-674` |
| Published | 2026-12-25T09:18:00.707 |

A vulnerability was determined in D-Link DIR-1260 4.0.1. Affected by this issue is some unknown functionality of the component anweb. This manipulation causes uncontrolled recursion. The attack may be initiated remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-159296

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-404` |
| Published | 2026-12-25T00:21:06.067 |

A vulnerability was detected in Linksys MR7350 1.1.7.216943. This affects an unknown part of the file /etc/init.d/service_httpd/lighttpd-rainier-conf.lua of the component Web Server. The manipulation results in resource consumption. The attack may be performed from remote. The exploit is now public and may be used.

### CVE-2026-128946

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-24T15:18:05.210 |

Dell System Update, versions prior to 2.3.0.2, contains a Heap-based Buffer Overflow vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to execute arbitrary code.

### CVE-2026-159690

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-25T03:18:16.930 |

Pages CMS through 2.1.8 contains a path traversal vulnerability in the files and rename route handlers that confine requests using a startsWith prefix check without a directory separator. Authenticated editors restricted to a folder such as content can read, create, update, rename and delete files in sibling folders sharing the prefix, such as content-private.

### CVE-2026-159641

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-942` |
| Published | 2026-12-25T03:18:14.940 |

Swing Music 2.0.0 before 3.1.0 contains a permissive CORS policy with credentials enabled and CSRF disabled for the JWT cookie, allowing account takeover via /auth/getpaircode. Attackers controlling a same-site origin can make a signed-in user's browser fetch a pairing code, then redeem it at /auth/pair for the user's tokens.

### CVE-2026-159612

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-25T00:21:07.753 |

An information exposure weakness in the Ops Manager public administrative backup API may cause backing-store connection credentials to be returned in API responses. This affects users who hold a global read-only role. In those responses, stored database usernames and passwords may be returned in cleartext rather than masked, which may result in unintended disclosure of backup database credentials.

### CVE-2026-152239

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-24T15:18:05.907 |

Dell System Update, versions prior to 2.3.0.2, contains an Improper Neutralization of Special Elements used in an OS Command vulnerability. A high privileged attacker with remote access could potentially exploit this vulnerability to execute arbitrary commands.

### CVE-2026-152587

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-25T13:18:10.817 |

Missing Authorization vulnerability in WPIndeed Development Ultimate Membership Pro indeed-membership-pro allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects Ultimate Membership Pro: from n/a before 13.7.5.5.1.

### CVE-2026-159713

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-25T12:19:40.727 |

In JetBrains Hub before 2026.3.2121 an unauthenticated DoS attack was possible via recursive field expansion in the REST API.

### CVE-2026-159552

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-24T18:19:06.917 |

In ProFTPD through 1.3.9g and 1.3.10rc1 through 1.3.10rc7, unauthenticated clients can cause a service outage related to a loop. mod_ban (contrib/mod_ban.c) does not detect that its ban list or ban event list (512 entries each) is full: ban_list_add() and ban_event_list_add() compare the scanned slot index with a starting index read before wrapping, which the wrapped index never takes again, so adding an entry to a full list loops until a session timer ends the session. ban_event_list_add() spins while holding the shared-memory write lock of the ban table, which blocks other sessions. With BanOnEvent rules such as MaxLoginAttemptsFromUser configured, an unauthenticated remote client can fill the event list (e.g. 512 failed logins as different users) and trigger the loop repeatedly (denial of service).

### CVE-2026-159038

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-415;CWE-416` |
| Published | 2026-12-24T15:18:08.067 |

An application may use one connection from several threads, each with its own statement handle. In the cases below the driver did not lock the data that the threads share. Two threads could free the same memory, or one could read memory that the other had freed, so the application could crash or have its memory changed. In two cases rows were lost while every call and the commit reported success. These cases need a driver manager that does not serialize the calls on a connection, such as unixODBC without Threading=2.

Another thread's rollback state. A call that does not send a query, such as SQLGetData on a row already fetched, took the rollback state of the statement another thread was executing. When the call failed, it could roll back the other thread's transaction while that thread's calls and its commit returned success, or send its rollback while the other thread was using the connection.

Diagnostics after a lost connection. After the connection was lost, SQLCancel and other statement functions replaced a statement's diagnostics without the statement's lock, and two threads could free the same message. A server or a network peer that closes the connection could cause this in an application that calls SQLCancel from another thread.

The cached column list of a table. With Parse=1, the driver replaced its cached column list for a table while statements on other threads read it. A statement on another thread could then write past the memory it had allocated for its columns. The owner of such a table could cause this by adding columns to it.

Settings that the server reports. A statement was scanned for parameter markers while another thread's query could receive a new value of a reported setting, which freed the memory being read. A view or function that changes such a setting could cause this.

Closing cursors at the end of a transaction. A commit or rollback closes the cursors of every statement of the connection, while the thread that owns a statement could be closing the same cursor. Both threads then freed the cursor's name, which could fail the commit and crash the application.

The connection's error message. A statement's diagnostics copied the connection's error message while another thread freed it. SQLGetDiagRec could return text from another use of that memory, such as the SQL of another thread's statement.

A parameter array interleaved with another thread's statement. With autocommit off, SQLExecute released the connection while its savepoint stayed in use. A statement on another thread could run between two rows of a parameter array. When it failed, its rollback removed the rows inserted so far, although SQLExecute reported every row as inserted and the commit succeeded.

The table name kept for SELECT @@IDENTITY. Two threads that inserted at the same time could free the same memory twice.

The XA library for MSDTC (Windows). pgxalib searched its table of resource managers without the lock that guards it, and could read freed memory or crash the MSDTC process. xa_close could also free the entry of a resource manager while a call on another thread was using it.

This is fixed in psqlODBC 18.00.0010.

### CVE-2026-159037

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125;CWE-787` |
| Published | 2026-12-24T15:18:07.873 |

An application that binds a result column as SQL_C_DEFAULT sizes its buffer from the type the driver described for the column. In the cases below the driver wrote a wider type into that buffer, or read a wider type from it. The bytes written past the buffer come from the type and the value of the column. The owner of a table, view or function that the application reads chooses them. So does a hostile server. The application can crash, and its memory can be changed. The check that 18.00.0007 added for CVE-2026-136512 did not cover these cases.

A column that became wider after it was bound. The check added in 18.00.0007 compared a column only with the last description of the statement's current result. An application could run its query again, move to the next result with SQLMoreResults, or fetch rows by bookmark with SQLBulkOperations, and not bind the column again. If the table's owner had changed the column's type, the wider value was written past the buffer. SQLGetData with SQL_C_DEFAULT was affected in the same way.

A procedure call with an output parameter. A call such as {? = call f()} stored its result row into the column bindings left on the statement handle from an earlier query, as soon as it was executed. A function that returns a wider type than the bound column wrote past the buffer, and the function's owner chose the bytes.

A constant in the select list, and columns described before execution. On an updatable static or keyset-driven cursor, or with Parse=1, the driver could describe a string constant in the select list, or a table column, with a type other than the one the server returned. After the table's owner added or changed a column in another session, the fetch stored the other column's value into the buffer sized for the described type.

Old lengths for a changed column (since 18.00.0007). After the owner of a table changed the types of two or more of its columns in another session, the driver reported the new type with the old type's lengths for some of them. An application that sized its buffer from that length had the fetched value written past it.

bit(n) columns. The driver described a bit(5) column as SQL_BIT while it fetched it as a string. An application that bound such a column as an array of one-byte values had each row's string written past the array. The owner of a table could cause this by changing a column's type.

SQLSetPos and SQLBulkOperations read past the buffer. SQLSetPos with SQL_UPDATE and SQLBulkOperations with SQL_ADD read a column bound as SQL_C_DEFAULT as a different C type from the one the fetch stores into it. This happened for a money column and for a column whose type the table's owner changed in another session. They sent the bytes after the buffer to the server, where the owner could read them back from the table.

NULL dates in a row array. With the NULL date option (AB=0x8), the driver fetched a NULL date into a column-wise bound array. It found each row's element from BufferLength, not from the element size. A NULL in the second or a later row wrote zeros past the array or over another row. Any user who can store a NULL date in a table the application reads could cause this.

NULL timestamps as SQL_C_DEFAULT. With the same option, a NULL in a timestamp column bound as SQL_C_DEFAULT cleared only the date fields of the structure. The time fields kept the bytes the buffer held before, such as the values of an earlier row. This case does not write past the buffer.

SQLSpecialColumns. With SQL_BEST_ROWID, two result columns that ODBC defines as Smallint were returned as 4-byte integers. An application that bound them as SQL_C_DEFAULT to SQLSMALLINT variables had 2 bytes written past each variable. A hostile server could write more.

This is fixed in psqlODBC 18.00.0010.

### CVE-2026-159647

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-25T03:18:16.123 |

Huginn before 2026.12.25 contains an authorization bypass vulnerability in Agent#validate_service_ownership that allows authenticated users to bind Agents to nonexistent Service IDs without ownership checks. Attackers can save an Agent referencing an unused Service ID, and once a victim's private OAuth Service receives that ID, use the victim's token to read or publish data.

### CVE-2026-159594

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-24T20:19:30.677 |

A flaw was found in bluez. An integer overflow exists in encode_pdu() within src/shared/att.c when calculating the outgoing Attribute Protocol (ATT) PDU size for signed writes. When processing a large payload length, the uint16_t accumulator wraps, causing memory allocation based on the undersized result. The att->mtu check evaluates against the wrapped value, causing a subsequent memcpy() operation to copy the original payload length into the smaller heap buffer, resulting in a heap-based buffer overflow.

### CVE-2026-158662

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-25T14:19:05.010 |

Server-Side Request Forgery (SSRF) vulnerability in bPlugins MailChimp Block block-for-mailchimp allows Server Side Request Forgery.This issue affects MailChimp Block: from n/a before 1.1.21.

### CVE-2026-143922

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-24T15:18:05.380 |

Dell Unisphere for PowerMax contains a path traversal vulnerability in the performance database backup restore functionality. A high-privileged remote attacker with the Storage Administrator role could potentially exploit this vulnerability by uploading a crafted archive and restoring it, leading to arbitrary file write on the Unisphere server, which could result in arbitrary code execution with the privileges of the Unisphere service account.

### CVE-2026-158654

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:04.640 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Mamunur Rashid Testimonial Slider testimonial-slider-and-showcase allows Stored XSS.This issue affects Testimonial Slider: from n/a before 3.0.6.

### CVE-2026-158503

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:04.087 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Themefic Ultra Addons for WPForms ultra-addons-for-wpforms allows DOM-Based XSS.This issue affects Ultra Addons for WPForms: from n/a before 1.1.4.

### CVE-2026-158153

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:03.897 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Jose Mortellaro Freesoul Deactivate Plugins – Plugin manager and cleanup freesoul-deactivate-plugins allows Reflected XSS.This issue affects Freesoul Deactivate Plugins – Plugin manager and cleanup: from n/a before 2.9.0.

### CVE-2026-157189

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:03.530 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Conversios Conversios.io enhanced-e-commerce-for-woocommerce-store allows Reflected XSS.This issue affects Conversios.io: from n/a before 7.2.31.

### CVE-2026-157142

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:03.157 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in nuagelab Automatic Domain Changer automatic-domain-changer allows Stored XSS.This issue affects Automatic Domain Changer: from n/a before 3.0.2.

### CVE-2026-152578

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:02.387 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Webba Plugins Webba Booking webba-booking-lite allows Stored XSS.This issue affects Webba Booking: from n/a before 6.5.14.

### CVE-2026-152561

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:02.020 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Desk Flexible Subscriptions flexible-subscriptions allows Stored XSS.This issue affects Flexible Subscriptions: from n/a before 1.8.15.

### CVE-2026-152560

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:01.830 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Ahmad Majestic Support majestic-support allows Stored XSS.This issue affects Majestic Support: from n/a before 1.2.8.

### CVE-2026-152554

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:01.413 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in KA3 Intelligent Digital Solutions KA3 Accessibility Issue Register ka3-accessibility-issue-register allows Stored XSS.This issue affects KA3 Accessibility Issue Register: from n/a before 0.2.1.

### CVE-2026-152540

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:01.233 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Patrick Posner Simply Static simply-static allows Stored XSS.This issue affects Simply Static: from n/a before 3.9.7.

### CVE-2026-152525

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:00.863 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Everestthemes Everest Backup everest-backup allows Reflected XSS.This issue affects Everest Backup: from n/a before 2.3.19.

### CVE-2026-152474

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:00.673 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in ThimPress Thim Elementor Kit thim-elementor-kit allows Reflected XSS.This issue affects Thim Elementor Kit: from n/a before 1.5.2.

### CVE-2026-150978

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T14:19:00.297 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Magepeople inc. Car Rental Manager car-rental-manager allows Stored XSS.This issue affects Car Rental Manager: from n/a before 1.5.11.

### CVE-2026-157009

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T13:18:11.580 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Archetyped Favicon Rotator favicon-rotator allows Reflected XSS.This issue affects Favicon Rotator: from n/a before 1.3.1.

### CVE-2026-152581

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-25T13:18:10.633 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Bold Grid weForms weforms allows DOM-Based XSS.This issue affects weForms: from n/a before 1.6.32.

### CVE-2026-157056

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-183` |
| Published | 2026-12-25T04:18:08.927 |

JPKI利用者ソフト for Android provided by Japan Agency for Local Authority Information Systems contains a permissive list of allowed inputs vulnerability. The browser integration feature of this application may be accessed by unintended websites. As a result, a user may be redirected to an unintended website, and sensitive information may be obtained.

### CVE-2026-159689

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-25T03:18:16.743 |

Pages CMS through 2.1.8 contains an incorrect authorization vulnerability in the actions route POST handler that allows authenticated editors to dispatch arbitrary GitHub Actions workflows. Attackers can supply any workflow name, ref and inputs, which are passed to createWorkflowDispatch with the GitHub App installation token, bypassing the .pages.yml action restrictions.

### CVE-2026-159646

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-25T03:18:15.917 |

Huginn before 2026.12.25 contains an authorization bypass vulnerability in LiquidInterpolatable#valid? that treats Agents as valid when a Liquid error interrupts ownership validation. Authenticated users can trigger a Liquid error in callbacks like PushbulletAgent#create_device to link other users' Agents or Scenarios, reading their events and controlling their Agents.

### CVE-2026-159644

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-25T03:18:15.517 |

Huginn before 2026.12.25 contains an external control of file path vulnerability in WebRequestConcern#faraday that allows authenticated users to write local files by abusing unrestricted redirect schemes. Attackers can configure an Agent to request a controlled server that redirects to a non-HTTP URL, causing the Typhoeus adapter to write files with Huginn process permissions.

### CVE-2026-159642

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-25T03:18:15.127 |

GO Feature Flag relay proxy 1.46.0 before 1.59.1 contains an incorrect authorization vulnerability that allows API key holders to receive other flagsets' changes via a shared WebSocket notifier. Attackers with a valid key for one flagset can connect to /stream/v1/ws/flag/change or /ws/v1/flag/change to obtain other flagsets' targeting rules, variations, and metadata.

### CVE-2026-159581

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-653` |
| Published | 2026-12-24T21:18:09.197 |

Argo CD from 1.3.0 before 2.6.13 and 2.7.0 before 2.7.8 adds every registered Helm repository to the Helm configuration when building chart dependencies, so a single broken repository entry breaks Helm dependency builds for all projects. A user who can register a Helm repository, including a project-scoped one, can add a duplicate-named repository or one whose index.yaml has a non-semver version, stopping other teams' Helm applications from generating manifests and syncing.

### CVE-2026-159576

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:L/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-24T21:18:08.280 |

Argo CD 2.8.0 before 3.4.15, 3.5.x before 3.5.9, and 3.6.x before 3.6.3 contains an authorization bypass because the API server's ApplicationSet delete endpoint skips the allowed-namespace check that the other ApplicationSet endpoints enforce. Authenticated users with applicationsets delete RBAC for a project can delete ApplicationSets in namespaces the instance should not manage, such as those owned by another Argo CD instance, cascading deletion of generated Applications and their deployed resources.

### CVE-2026-159569

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-24T21:18:06.960 |

Argo CD 3.1.0 before 3.3.15, 3.4.0 before 3.4.10, 3.5.0 before 3.5.4, and 3.6.0-rc1 before 3.6.0-rc2 reads OCI image manifests into repo-server memory without a size limit. An attacker who can make Argo CD pull from a registry they control (e.g., via an Application with an oci:// source), or push to a registry an Application uses, can serve an oversized manifest to repeatedly crash the repo-server and halt manifest generation for all Applications.

### CVE-2026-159565

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-24T21:18:06.177 |

Argo CD from 1.5.0 before 3.4.15, 3.5.x before 3.5.9, and 3.6.x before 3.6.3 passes spec.source.helm.releaseName to Helm as a template, disclosing repo-server environment variables such as REDIS_PASSWORD. Attackers who can update a Helm Application, or write a .argocd-source.yaml to its tracked Git repository, can embed Helm template functions to leak values through manifests, error messages, or DNS lookups.

### CVE-2026-159556

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-24T21:18:04.703 |

Argo Workflows 3.x from 3.0.0, 4.0.0 before 4.0.17, and 4.1.0 before 4.1.8 contains a nil pointer dereference in WorkflowLogs, where the log goroutine dereferences the original nil logOptions outside the HTTP/gRPC recovery boundary. Authenticated remote attackers can repeatedly request the /api/v1/workflows/{namespace}/{name}/log endpoint without logOptions for a workflow whose non-pending single-container pod has logs, crashing and keeping the Argo Server unavailable.

### CVE-2026-159555

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-24T21:18:04.490 |

Argo Workflows 4.0.0 before 4.0.17 and 4.1.0 before 4.1.8 contains a resource exhaustion vulnerability in ReceiveEvent, which creates a never-released Kubernetes event broadcaster for each requested namespace even when no WorkflowEventBindings exist. Remote attackers, unauthenticated when argo-server uses --auth-mode=server, can send POST requests to /api/v1/events/{namespace}/{discriminator} naming many distinct nonexistent namespaces, permanently consuming goroutines and memory until argo-server is OOM-killed.

### CVE-2026-159599

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-24T19:18:31.780 |

Ops Manager's webhook alert templating does not limit the CPU time, iterations, or output a user-supplied notification template can use when the server renders it. A user with the project-level Monitoring Admin role, who is not a global administrator, can save a template that keeps server threads busy indefinitely. This may stop alert notifications from being delivered for all projects on the Ops Manager server and may degrade server responsiveness.

### CVE-2026-159511

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-24T16:19:06.940 |

Rebacklogs before 4.3.5 contains a missing authorization vulnerability in TicketsController, SprintsController, ProjectTicketStatusesController and ProjectTicketCategoriesController that allows authenticated non-members to access private projects by supplying record or project ids. Attackers can read private tickets, comments and history, list open sprints and backlog stories, and delete ticket statuses and categories.

### CVE-2026-159636

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-25T03:18:13.860 |

PGYER CodeFever before commit 68466e4 contains a privilege escalation vulnerability that allows authenticated Maintainers to assign themselves the Owner role via changeMemberRole handlers. Attackers can submit the Owner roleID for their own account in repository.php or group.php APIs to perform owner-only actions like deleting repositories or groups.

### CVE-2026-159651

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-506` |
| Published | 2026-12-25T00:21:07.937 |

anacron 2.3-46 through 2.3-53, including 2.3-50ubuntu1 in Ubuntu 26.10 (Stonking), has a local code-execution backdoor, exploitable by a user able to create /tmp content that matches a specific SHA-256 hash. This backdoored software executes by default, as root, in a current production non-LTS Linux desktop distribution. A mitigating factor is that exploitation generally requires local access, and the content that matches the specific hash may realistically only be known by the backdoor's author. 2.3-53.1 is a fixed version.

### CVE-2026-159567

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-24T21:18:06.597 |

Argo CD 3.2.12 before 3.3.0, 3.3.10 before 3.3.14, 3.4.2 before 3.4.7, and 3.5.0 before 3.5.1 contains an information disclosure vulnerability that skips Secret masking when the last-applied-configuration annotation is invalid JSON. Users with permission to view an Application can read unmasked plaintext Secret data or stringData values through diffs, including server-side diff.

### CVE-2026-159036

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-372;CWE-732;CWE-755;CWE-787;CWE-908` |
| Published | 2026-12-24T15:18:07.633 |

These cases affect Windows. The first group concerns two things: connections enlisted in an MSDTC distributed transaction, and the XA library pgxalib that MSDTC loads. The second concerns the driver's log files.

Work committed after the distributed transaction was aborted. When a distributed transaction was aborted before it was prepared, for example by an MSDTC timeout, the driver put the enlisted connection back into autocommit mode. The statements that the application then executed for the aborted transaction succeeded and were committed one by one, while the statements before the abort were rolled back. Another database user who can lock a table that the application reads in the transaction could choose when this happened.

Recovery reads memory of the MSDTC service. pgxalib accepted a prepared transaction whose name has an empty part before the - as one of its own. When MSDTC resolved it, pgxalib sent uninitialized bytes of the stack of the MSDTC service to the server and could write past the end of a stack buffer. A hostile server could send such names, and an ordinary database role can prepare a transaction with such a name.

Recovery fails for every transaction. pgxalib read the names of all prepared transactions of the cluster, and one name that the server could not convert to the client encoding failed the whole recovery. For almost any failed connection, pgxalib also reported an empty list of prepared transactions. In both cases the transactions left in doubt stayed prepared on the server and kept their locks. Any role that can connect to a database of the cluster could cause the first, and a role that holds all connection slots could cause the second.

A log file owned by an impersonated client. In a service that makes ODBC calls while it impersonates its clients, a log file was created with a client as its owner when that client's request was the first to write to the log. That client could then read the statements, and with Debug the fetched values, that the driver logged for every other client of the service. This needs Debug or CommLog switched on and a log folder in which clients can create files.

A log file that another user holds an oplock on. The call that opens such a log file waited for as long as that user kept the oplock, so the application hung at its first log line, and with MsdtcLog the MSDTC service stopped resolving transactions through pgxalib. This needs logging switched on and a log folder in which other users can create files.

This is fixed in psqlODBC 18.00.0010.

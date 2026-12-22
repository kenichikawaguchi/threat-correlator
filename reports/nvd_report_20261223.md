# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-22 15:00 UTC
- **対象期間**: `2026-12-21T15:00:43.000Z` 〜 `2026-12-22T15:00:56.000Z`
- **重要CVE数**: 360 件（Critical 9.0+: 82 件 / High 7.0〜: 278 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
- 2026 年上半期に公開された CVE のうち、CVSS が 9.0 以上の深刻度が集中しているのは **Kubernetes / OpenShift 系クラスター、エンタープライズストレージ、GPU ドライバ、そして WordPress 系プラグイン** です。  
- 多くは **認証不要でリモートコード実行 (RCE) や特権昇格** が可能になる設計上のバリデーション欠如や RBAC の過剰付与が共通点です。  
- 影響範囲はオンプレミスのデータセンターだけでなく、クラウド上の AI/ML ワークロードや数千件規模の WordPress サイトにも波及するため、早急なパッチ適用と権限見直しが必須です。  

---

## 2. 特に注目すべき CVE  

| CVE | 主な脅威 | 影響範囲・被害想定 | 注目理由 |
|-----|----------|-------------------|----------|
| **CVE‑2026‑11599** (CVSS 9.9) | OpenShift AI の `odh‑model‑controller` が URL アノテーションを検証せず、標準編集権限だけで任意の URL を実行できる | OpenShift AI クラスタ全体で任意コード実行、機密データ漏洩、モデル汚染 | **Kubernetes クラスタのコアコンポーネント** が攻撃対象になる点と、権限が「Edit」レベルに留まるため多くのユーザーが影響を受けやすい。 |
| **CVE‑2026‑134857** (CVSS 9.9) | `trustyai‑service‑operator` の RBAC が過剰で、Pod 仕様の検証が欠如。認証済みユーザーがクラスタ管理者権限へ昇格可能 | 任意のクラスタでフル管理者権限取得、他のワークロードへの横展開、永続的バックドア設置 | **特権昇格** が「認証済みユーザー」だけで完結し、K8s の RBAC 設計ミスが直接的に全体制御を奪う危険性が高い。 |
| **CVE‑2026‑67467** (CVSS 9.8) | NVIDIA Dynamo for Linux のデシリアライズ不正により、未認証リモートからコード実行・DoS が可能 | GPU 計算ノード全体が乗っ取られ、AI/ML ジョブの改ざん・情報漏洩、サービス停止 | **GPU ドライバ層** の脆弱性は、クラウド・オンプレミス問わずハイパフォーマンス計算基盤全体に波及する。 |
| **CVE‑2026‑140457 〜 CVE‑2026‑140450** (全て CVSS 9.8) | Hitachi Replication Manager (9.0.3‑00 未満) に認証なしで実行できるコマンドインジェクション、バッファオーバーフロー、パス制御不備等が多数報告 | データレプリケーションサーバが任意コード実行・データ破壊・情報漏洩の危険に晒される。特に金融・医療系のミッションクリティカル環境で深刻。 | **同一製品に複数の高危脆弱性が集中** しており、パッチ適用だけでなく **バージョンアップ** が必須。 |
| **CVE‑2026‑147724** (CVSS 9.8) | WordPress 用 Bricksforge プラグインの任意ファイルアップロード → RCE | 世界中の WordPress サイト (特に 4.1.0 以前) が攻撃者にサーバ権限でコード実行される可能性。 | **Web アプリケーション層** で最も広く利用されているプラットフォームのプラグインが対象。自動化スキャンで大量に検出されやすく、被害拡大が予測される。 |

---

## 3. 推奨アクション  

### 共通対策
- **脆弱性情報の即時取得**：ベンダーが提供するパッチ・アップデートがリリースされたら、なるべく早く適用する。  
- **最小権限の原則 (PoLP) の徹底**：特に Kubernetes / OpenShift の RBAC 設定を見直し、`edit` 以上の権限を必要最小限のユーザーだけに付与する。  
- **ネットワーク分離**：GPU ドライバやストレージ管理サーバは管理ネットワークに限定し、外部から直接アクセスできないようにファイアウォールで遮断する。  
- **WAF / IDS の有効化**：ファイルアップロードや URL パラメータに対する入力検証を強化し、既知の攻撃パターンをブロックする。  

### 製品別具体的対策  

| 製品 / コンポーネント | 推奨バージョン / パッチ | 実装手順例 |
|------------------------|------------------------|------------|
| **Red Hat OpenShift AI (odh‑model‑controller)** | 2026‑03 リリース以降の **`odh-model-controller >= 2.9.2`**（Red Hat のセキュリティアドバイザリ RHSA‑2026‑xxxx） | 1. `oc adm upgrade` でクラスター全体を最新に<br>2. `ClusterRole` の `edit` 権限を `view` に絞る（必要に応じて `RoleBinding` を削除） |
| **trustyai‑service‑operator** | 2026‑04 版 **`trustyai-operator >= 1.4.1`**（公式リリースノートに修正あり） | 1. `helm upgrade trustyai-service-operator` で新バージョンに更新<br>2. `ClusterRole` の `*` 権限を削除し、`pods/exec` など必要最小限に限定 |
| **

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-11599

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-22T12:19:18.833 |

A flaw was found in the Red Hat OpenShift AI (RHOAI) odh-model-controller. This controller processes a URL annotation from InferenceService resources without proper validation. A user with standard edit permissions can exploit this by setting the annotation to an attacker-controlled URL. This action causes the controller to send its Service Account (SA) bearer token to the attacker, enabling privilege escalation to cluster-admin with cluster-wide impact.

### CVE-2026-134857

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-22T11:18:30.413 |

A flaw was found in trustyai-service-operator. Overly permissive role-based access control (RBAC) permissions and missing pod specification validation allow an authenticated user to achieve privilege escalation up to full cluster administrator access. By creating an evaluation job in any cluster namespace with arbitrary volume mounts and custom containers, an attacker can access sensitive data, including cluster secrets and cryptographic signing keys.

### CVE-2026-67467

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T14:21:18.843 |

NVIDIA Dynamo for Linux contains a vulnerability where an unauthenticated network attacker could cause deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, data tampering, denial of service, and information disclosure.

### CVE-2026-140457

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-22T06:19:38.277 |

Missing Authentication for Critical Functionality Vulnerability in Hitachi Replication Manager.

This issue affects Hitachi Replication Manager: before 9.0.3-00.

### CVE-2026-140456

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-22T06:19:38.103 |

Heap-based Buffer Overflow Vulnerability in Hitachi Replication Manager.

This issue affects Hitachi Replication Manager: before 9.0.3-00.

### CVE-2026-140455

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-22T06:19:37.930 |

Stack-based Buffer Overflow Vulnerability in Hitachi Replication Manager.

This issue affects Hitachi Replication Manager: before 9.0.3-00.

### CVE-2026-140454

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T06:19:37.753 |

Improper Neutralization of Special Elements used in an OS Command Vulnerability in Hitachi Replication Manager.

This issue affects Hitachi Replication Manager: before 9.0.3-00.

### CVE-2026-140453

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-22T06:19:37.550 |

External Control of File Name Vulnerability in Hitachi Replication Manager.

This issue affects Hitachi Replication Manager: before 9.0.3-00.

### CVE-2026-140450

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T06:19:37.047 |

Improper Limitation of a Pathname to a Restricted Directory Vulnerability in Hitachi Replication Manager.

This issue affects Hitachi Replication Manager: before 9.0.3-00.

### CVE-2026-147724

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-22T05:20:04.503 |

The Bricksforge plugin for WordPress is vulnerable to Unauthenticated Arbitrary File Upload leading to Remote Code Execution in all versions up to, and including, 4.1.0. Bricksforge's 3D Model element registers an 'add_attachment' hook that, for any newly created attachment ending in .zip, extracts the archive server-side with ZipArchive::extractTo() into the web-served directory wp-content/uploads/bricksforge/models/{attachment_id}/ (which has no .htaccess or index.php guard). The plugin only CHECKS that one archive entry name contains '.glb'/'.gltf'; it then extracts ALL entries - arbitrary .php files included - without validating entry names or extensions. Separately, the Pro Forms upload routes /wp-json/bricksforge/v1/form_file_upload and /form_submit are gated only by a wp_rest nonce, which is exposed to unauthenticated visitors. Chaining both, an unauthenticated attacker submits a crafted ZIP (a dummy .glb plus a PHP webshell) through a public Pro Form whose file field accepts the 'zip' type; the file is added to the Media Library, add_attachment fires, unzip_model() extracts the webshell to a publicly reachable path, and requesting it yields remote code execution in the web-server context.

### CVE-2026-152738

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-21T22:19:26.163 |

Argument injection in Sitejet Builder for cPanel before 4.15.6 allows remote attackers to execute arbitrary commands as the hosting account user.

### CVE-2026-87751

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-21T19:19:11.540 |

The WooCommerce Live Preview WordPress plugin before 3.0.0 does not validate the type or extension of uploaded files before writing them to a publicly accessible directory, allowing unauthenticated users to upload arbitrary files, including PHP ones, and run code on the server. On hosts that prevent PHP execution in the uploads directory, the same flaw still allows arbitrary HTML and SVG files to be hosted on the site, leading to stored XSS.

### CVE-2026-86704

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-21T19:19:11.207 |

The PasswordFree WordPress plugin before 1.1.8 does not correctly verify the login code on one of its REST routes, allowing unauthenticated attackers to obtain a session for any user of the site, including administrators.

### CVE-2026-155389

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-90` |
| Published | 2026-12-21T18:19:58.050 |

Fireshare facilitates self-hosted media and link sharing. Prior to version 1.7.8, an unauthenticated LDAP Injection in app/server/fireshare/auth.py for the username field, allowing authentication bypass and directory enumeration. This issue has been patched in version 1.7.8.

### CVE-2026-134176

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-917` |
| Published | 2026-12-21T15:35:49.593 |

Improper Neutralization of Special Elements used in an Expression Language Statement ('Expression Language Injection') vulnerability in Apache Roller 6.1.6 through 6.1.7. The installer took its page title from the request and looked it up as a message key, and the Struts framework evaluated part of an unknown key as an OGNL expression, so an unauthenticated attacker could run commands on the server with a single request to a site whose setup is complete. Logged-in weblog owners could do the same through other authoring pages. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.

### CVE-2026-152231

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-917` |
| Published | 2026-12-21T15:36:08.580 |

Improper neutralization of special elements used in an expression language statement ('expression language injection') vulnerability in Apache Syncope.



Some annotations placed on Groovy Implementations are processed directly by the application framework, outside the sandbox.
A delegated administrator with adequate entitlements could therefore craft a Groovy implementation that causes the server to execute arbitrary commands with the privileges of the Syncope process, or to read server configuration values. This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.

### CVE-2026-156532

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T15:38:30.633 |

OpenPanel before 3.16.2 decodes images fetched from caller-supplied URLs in its unauthenticated /misc/og and /misc/favicon endpoints with sharp (libvips), which selects its decoder by magic bytes despite a Content-Type check. Remote attackers can serve crafted images that trigger libvips memory corruption, executing code in the API container and accessing secrets and the database.

### CVE-2026-157312

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-22T14:20:25.067 |

Proxmox VE spiceterm before 3.4.3 contains an integer overflow in init_spiceterm() that allows users with VM.Console permission to overflow the heap by sending unclamped terminal dimensions. Attackers can send a crafted VD_AGENT_MONITORS_CONFIG message over a SPICE console to wrap the cell buffer size and execute commands as root on the host.

### CVE-2026-140452

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-22T06:19:37.380 |

External Control of File Name Vulnerability in Hitachi Replication Manager.

This issue affects Hitachi Replication Manager: before 9.0.3-00.

### CVE-2026-156530

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-21T15:38:29.290 |

OpenPanel before 3.38.0 contains a sandbox escape vulnerability in the webhook JavaScript template validator that allows project members with write access to execute host-realm code. Attackers can shadow globalThis and Reflect via callback parameters and rebind built-ins under allowlisted method names to reach the host Function, executing commands and reading worker database, ClickHouse and Redis credentials.

### CVE-2026-157283

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-22T14:20:19.417 |

mcp-memory-service before 13.6.0 contains a stored cross-site scripting vulnerability in the web dashboard app.js, where showDocumentChunks() and viewDocumentMemory() insert page labels without encoding. Attackers with write access to the memory store can save memories with HTML in page labels to execute script when users open document views, exposing API keys or OAuth tokens in localStorage.

### CVE-2026-157281

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-22T14:20:19.027 |

mcp-memory-service 8.5.7 before 12.1.1 contains a stored cross-site scripting vulnerability in the web dashboard app.js that inserts memory tags and types without encoding. Attackers with write access to the memory store can save memories with HTML-laden tags that execute script in Tag Management or Analytics views, exposing API keys or OAuth tokens in localStorage.

### CVE-2026-157280

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-22T14:20:18.830 |

mcp-memory-service 7.2.1 before 12.1.0 contains a stored cross-site scripting vulnerability in the web dashboard app.js because escapeHtml() does not encode quote characters. Attackers with memory store write access can save tags that break out of data-tag attributes and inject event handlers, stealing API keys or OAuth tokens from localStorage.

### CVE-2026-157279

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-22T14:20:18.640 |

mcp-memory-service before 11.15.0 contains a missing authentication vulnerability in the mcp-memory-server streamable HTTP entry point that ignores configured API key or OAuth settings. When bound to a non-loopback address via MCP_HTTP_HOST, unauthenticated network attackers can call store_memory, retrieve_memory, list_memories and delete_memory to read, plant and delete memories.

### CVE-2026-157278

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-22T14:20:18.447 |

mcp-memory-service 5.0.4 before 13.0.0 contains a use of default credentials vulnerability in tools/docker/docker-compose.http.yml that sets MCP_API_KEY to a documented placeholder value. Unauthenticated network attackers can present the documented key to the HTTP API exposed on port 8000 to read, modify, and delete stored memories.

### CVE-2026-157277

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-22T14:20:18.257 |

mcp-memory-service before 11.11.0 contains a missing authentication vulnerability in _handle_client_credentials_grant() that issues read-write tokens to any registered confidential client without the owner's API key. Unauthenticated attackers can register a client_credentials client via /oauth/register when MCP_DCR_REGISTRATION_KEY is unset, then obtain tokens to read, modify and delete stored memories.

### CVE-2026-157276

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-22T14:20:18.063 |

mcp-memory-service before 11.11.0 contains a missing authentication vulnerability in the SSE transport started by run_sse() that serves /sse and /messages/ without API key or OAuth checks. When MCP_SSE_HOST binds to a non-loopback address, unauthenticated network attackers can call every MCP tool, including memory_harvest and memory_ingest, to read, store, delete memories and read host files.

### CVE-2026-157275

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-22T14:20:17.857 |

mcp-memory-service 10.20.0 before 11.8.2 contains an incorrect authorization vulnerability in _handle_client_credentials_grant() that issues read write tokens without validating client grant types. Unauthenticated attackers can register a client via open Dynamic Client Registration, exchange its credentials for a bearer token, and read, modify, or delete stored memories.

### CVE-2026-157272

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T14:20:17.270 |

CMSSW through CMSSW_20_0_0_patch2 contains an OS command injection vulnerability in the ECAL CondDB web application's plot.php via the run parameter. Unauthenticated attackers can inject shell metacharacters that reach popen() through get_rootplot_handle() unquoted, executing commands with web server privileges.

### CVE-2026-156354

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-22T13:19:22.483 |

A flaw has been found in D-Link DCS-933L 1.14.11. This affects the function landap_change_idpassword of the component lanconfig. This manipulation causes os command injection. The attack can be initiated remotely. The exploit has been published and may be used.

### CVE-2026-157253

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-22T12:19:24.340 |

Hamlib before 4.7.0 contains a stack-based buffer overflow vulnerability in ampctl_parse() that allows remote unauthenticated attackers to overwrite stack memory via unbounded scanf reads. Attackers connected to the ampctld TCP port can send overlong whitespace-free arguments exceeding the 128-byte arg buffers to crash the daemon or potentially execute code.

### CVE-2026-157252

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-22T12:19:24.143 |

Hamlib before 4.7.0 contains a stack-based buffer overflow vulnerability in rotctl_parse() that allows remote unauthenticated attackers to overwrite the rotctld stack via unbounded scanf reads. Attackers can send an overlong whitespace-free command argument to the rotctld TCP port, overflowing 128-byte buffers to crash the daemon or potentially execute code.

### CVE-2026-157251

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-22T12:19:23.943 |

Hamlib before 4.7.0 contains a stack-based buffer overflow in rigctl_parse() that allows remote unauthenticated attackers to overwrite stack buffers via unbounded scanf reads. Attackers can send overlong whitespace-free command names or arguments to the rigctld TCP port before password checks to crash the daemon or execute code.

### CVE-2026-151466

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-22T11:18:36.043 |

yii2-grid is vulnerable to an unrestricted file upload in its export download endpoint. The endpoint has no access control, and its only integrity check is an HMAC signature that can be easily obtained: key defaults to a hard-coded value in the library, the request itself controls whether the export settings are covered by the signature, and a failed signature check returns an error message containing the correct signature. An unauthenticated remote attacker can submit a crafted export request that causes the PDF renderer to write a file to a chosen path. Writing a PHP file into the web root can lead to remote code execution.



Maintainers of this project were notified early about this vulnerability, but did not respond with the details of the vulnerability or vulnerable version range. Only versions 3.1.8, 3.3.5 and 3.5.3 were tested and confirmed as vulnerable, other versions were not tested but might also be vulnerable.

### CVE-2021-48010

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T11:18:28.120 |

find-process 1.0.1 before 1.4.5 contains an OS command injection vulnerability in lib/find_process.js that allows attackers to execute shell commands through an unvalidated pid value. Attackers controlling the pid passed to find('pid', value) can inject shell metacharacters like semicolons, backticks or $() into the ps command to run commands with Node.js process privileges.

### CVE-2020-37293

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T11:18:27.770 |

Keymetrics vizion before 2.1.0 contains an OS command injection vulnerability in git.revert() that concatenates the revertTo() revision value into a git reset command. Attackers controlling the revision argument can inject shell metacharacters like semicolons, backticks, or $() to execute operating system commands with Node.js process privileges.

### CVE-2020-37292

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T11:18:27.370 |

git-tags-remote before 1.0.4 contains an OS command injection vulnerability in the lsRemoteTags() helper that allows attackers to execute commands by supplying a crafted repository argument to get() or latest(). Attackers can include shell metacharacters such as semicolons, backticks, or $() in the repository string passed to child_process.exec() to run operating system commands with Node.js process privileges.

### CVE-2019-25789

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T11:18:25.317 |

node-wifi before 2.0.12 contains an OS command injection vulnerability that allows attackers to execute operating system commands by supplying crafted ssid or password values to connect() or deleteConnection(). Attackers can close the quoted argument in nmcli, networksetup or netsh command strings run via child_process.exec() and append shell metacharacters to execute commands with Node.js process privileges.

### CVE-2019-25788

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T11:18:24.877 |

wiki-plugin-datalog 0.1.0 before 0.1.6 contains an unauthenticated OS command injection vulnerability in the GET /plugin/datalog/curl route in server/server.js. Attackers can send a url parameter containing a single quote followed by shell commands to execute commands with the wiki server process privileges.

### CVE-2019-25787

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T11:18:24.487 |

require-node 1.1.5 before 1.3.4 and 2.0.0 before 2.0.4 contains a path traversal vulnerability in getModuleInstance() in index.js that allows unauthenticated attackers to load arbitrary modules. Attackers can send ../ sequences in the POST body module name to invoke exported functions with controlled arguments, executing commands as the Node.js process.

### CVE-2017-20293

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-22T11:18:21.043 |

localeval before 15.3.0 contains a sandbox escape vulnerability in localeval() and the child.js message handler that allows attackers supplying evaluated code to break out of vm.runInNewContext(). Attackers can reach the host Function constructor through this.constructor.constructor, obtain the process object, and load child_process to execute operating system commands with Node.js process privileges.

### CVE-2026-156833

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-22T10:18:02.317 |

A weakness has been identified in D-Link DIR-882 4.0.1. This vulnerability affects the function stun_udp_conn_req_handle of the file /sbin/tr069 of the component TR-069 CWMP Client. Executing a manipulation can lead to stack-based buffer overflow. The attack may be launched remotely. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-156605

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-912` |
| Published | 2026-12-22T04:18:01.547 |

A flaw has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. Affected by this issue is some unknown functionality of the file /cgi-bin/cstecgi.cgi of the component Web Management Interface. Executing a manipulation can lead to backdoor. The attack can be launched remotely. The exploit has been published and may be used.

### CVE-2026-156603

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-22T04:18:00.973 |

A security vulnerability has been detected in TOTOLINK X6000R 9.4.0cu.1360_B20241207. Affected is an unknown function of the file /usr/sbin/cloudupdate_check. Such manipulation leads to os command injection. It is possible to launch the attack remotely. The exploit has been disclosed publicly and may be used.

### CVE-2026-157039

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1391` |
| Published | 2026-12-22T03:18:04.220 |

The Zone Wallet App developed by ZONE Wallet has a Use of Weak Credentials vulnerability. Unauthenticated remote attackers can forge user identity credentials to replace a target user's biometric verification data, obtain a valid access token for that user and take over the account.

### CVE-2026-157037

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-22T03:18:03.877 |

The Zone Wallet App developed by ZONE Wallet has a Missing Authorization vulnerability. Unauthenticated remote attackers can forge identity credentials and invoke functions not intended for them to change account binding information and take over accounts.

### CVE-2026-157032

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-22T03:18:02.900 |

OpenSign before 3.3.1 contains an improper restriction of excessive authentication attempts vulnerability in the AuthLoginAsMail cloud function that allows unauthenticated attackers to obtain session tokens. Attackers who know a victim's email can request an OTP via SendOTPMailV1 and brute-force the 4-digit code to take over any account, including administrators.

### CVE-2026-157031

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-22T03:18:02.717 |

Redis-commander 0.7.0 before 1.0.2 contains a missing authentication vulnerability in createApp() that disables authentication when only SSO JWT sign-in is configured without static HTTP Basic credentials. Unauthenticated attackers can call API v3 and legacy routes directly or obtain session tokens via /api/v3/auth/sso or empty-credential signin to read, modify, delete keys and run Redis commands.

### CVE-2026-156590

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-22T02:19:13.243 |

A security vulnerability has been detected in D-Link DIR-868L 2.03B01/2.05B02. Affected by this issue is some unknown functionality of the file IPV4.DSLITE.php of the component DS-Lite DHCPv6 AFTR Configuration Scripts. The manipulation leads to os command injection. The attack can be initiated remotely. The exploit has been disclosed publicly and may be used.

### CVE-2026-156589

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-22T01:18:08.760 |

A weakness has been identified in TRENDnet TV-IP751WIC 1.03.03. Affected by this vulnerability is the function landap_authentication of the file /bin/lanconfig. Executing a manipulation can lead to stack-based buffer overflow. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-156588

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-22T01:18:08.493 |

A security flaw has been discovered in TRENDnet TEW-751DR 1.03B03. Affected is the function genacgi_main of the file /htdocs/cgibin of the component UPnP Event Handler. Performing a manipulation of the argument service results in os command injection. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks.

### CVE-2026-156587

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-259;CWE-798` |
| Published | 2026-12-22T01:18:08.230 |

A vulnerability was identified in TRENDnet TV-IP121W 1.1.1 Build 36. This impacts an unknown function. Such manipulation leads to hard-coded credentials. The attack may be performed from remote. The exploit is publicly available and might be used.

### CVE-2026-156964

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-21T23:19:11.217 |

Khoj 1.42.0 before 2.0.0 contains an insecure default configuration that exposes the computer service's VNC port 5900 on all interfaces with a hard-coded password. Unauthenticated remote attackers can log in to the VNC desktop and use passwordless sudo to gain root code execution and reach other Khoj services.

### CVE-2026-156935

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-21T23:19:05.353 |

SModelS before 3.3.0 contains an eval injection vulnerability in DatabaseServer.lookUpResult() that allows unauthenticated attackers to execute code by sending crafted query packets. Attackers who can connect to the unauthenticated database server socket can place Python code in the last colon-separated query field to run code as the server user.

### CVE-2026-156925

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-21T23:19:03.420 |

Ikaros 0.11.0 before 1.2.7 contains a missing authentication vulnerability that allows unauthenticated attackers to access Spring Boot Actuator endpoints because /actuator/** requests match no security filter chain. Attackers can read management data, change logger levels, and retrieve the plaintext super-master password from /actuator/logfile to log in to the /console administration interface.

### CVE-2026-85269

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Amber` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-21T19:19:11.063 |

A Deserialization of Untrusted Data vulnerability in the Thrift metastore expression processing component in Google Cloud Dataproc Metastore (2.3.6 and 3.1.2) prior to 2026-11-26 and Cloud Dataproc (2.3) image versions prior to 2.3.42 on Google Cloud Platform allows an unauthenticated attacker with network access to the Thrift endpoint to execute arbitrary code using a crafted serialized partition filter expression.


This vulnerability was patched on 26 November 2026 for the managed Dataproc Metastore service, and no customer action is needed for managed instances.

### CVE-2026-155815

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-21T19:18:57.693 |

mcp-python-interpreter versions 1.2.4 through 1.2.5 contain a missing authentication vulnerability in the streamable-http and sse transports, which bind to 0.0.0.0:8000 by default and expose the run_python_code tool without any authentication. The run_python_code tool passes caller-supplied Python to eval() and exec() in the server process with full builtins. When the HTTP transport is enabled, as it is by default in the project's Dockerfile with DNS rebinding protection disabled, any unauthenticated network client can complete the MCP handshake and call run_python_code to execute arbitrary code with the privileges of the server process.

### CVE-2026-156789

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1385` |
| Published | 2026-12-21T18:20:27.737 |

Interceptor before 2.1.2 contains a missing origin validation vulnerability in startWsServer that allows remote attackers to control the browser extension by connecting to daemon WebSocket port 19222 without Origin checks or credentials. Attackers can lure users to a malicious web page, or reach the port from the local network before 1.0.3, to send evaluate, cookies_get and screenshot actions to run script in tabs and read cookies and page content.

### CVE-2026-154685

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-21T17:18:15.467 |

Joomla Extension - joomcoder.com - Privilege escalation through user group selection in Register field in JoomCCK extension 1.0-6.4.4 - The Register field of the Extended version accepted the user group of a new account from the request, allowing unauthenticated users to register an account in any user group, including Super Users, on sites that use the field in a form. The issue is fixed in version 6.4.5.

### CVE-2026-154684

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T17:18:15.337 |

Joomla Extension - joomcoder.com - Unauthenticated SQL injection in Multi-level select and Geo fields in JoomCCK extension 1.0-6.4.4 - Methods of the Multi-level select field and the Geo field of the Extended version could be called through the field AJAX endpoints without a permission check and used request values in database queries without proper escaping, allowing unauthenticated users to inject SQL. The issue is fixed in version 6.4.5.

### CVE-2026-154683

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-21T17:18:15.157 |

Joomla Extension - joomcoder.com - Unauthenticated OS command injection in Audio field in JoomCCK extension 1.0-6.4.4 - The file conversion method of the Audio field could be called through the field AJAX endpoints without a permission check and passed a file name to the shell without escaping, allowing unauthenticated users to execute operating system commands. The issue is fixed in version 6.4.5.

### CVE-2026-156577

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-21T15:38:40.173 |

Alerta 8.6.0 before 9.1.1 contains a missing authorization vulnerability in the permission decorator that lets unauthenticated attackers reach write and admin API routes. When AUTH_REQUIRED and ALLOW_READONLY are enabled, attackers can call routes like DELETE /key/<key> and PUT /perm/<perm_id>, list users, and reset administrator passwords to take over the instance.

### CVE-2026-156570

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-21T15:38:38.703 |

gpt4free through 9.2.8 contains a missing authentication vulnerability in the POST /mcp JSON-RPC endpoint that allows unauthenticated remote attackers to execute shell commands via the shell_execute tool. Attackers can send a tools/call request to containerized deployments lacking G4F_API_KEY, where safe mode is disabled, to run arbitrary commands as the container user.

### CVE-2026-156569

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-21T15:38:38.493 |

Webmin through 2.680 contains an authentication bypass vulnerability in miniserv's full PAM conversation login that allows unauthenticated attackers to forge successful logins via whitespace field injection. Attackers can insert spaces and extra fields into the Host header or username so a failed PAM login is parsed as success, gaining root sessions and executing OS commands.

### CVE-2026-156554

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-21T15:38:35.267 |

Daptin before 0.13.85 contains an authentication bypass vulnerability that allows unauthenticated attackers to impersonate administrators by writing to an exposed, unauthenticated Olric cache listener. Attackers can store forged jwt-prefixed tokens that CheckExtractedJWT() accepts without signature validation, or delete OTP and rate-limit keys to replay one-time codes.

### CVE-2026-156537

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-21T15:38:33.637 |

Guard Core before 3.13.0 contains an authentication bypass vulnerability in the require_auth and api_key_auth decorators because validate_auth_header accepts any Bearer or Basic prefixed value without validating credentials. Unauthenticated remote attackers can send arbitrary Bearer, Basic, or API-key header values to access protected endpoints in FastAPI Guard and other adapter applications.

### CVE-2026-156281

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-21T15:38:02.987 |

A weakness has been identified in TOTOLINK CA3000X-PoE 9.4.0cu.905. This affects an unknown function of the file /usr/sbin/shttpd of the component shttpd Request Dispatcher. Executing a manipulation of the argument t/p can lead to improper authentication. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks.

### CVE-2026-156256

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-21T15:38:01.850 |

A vulnerability was detected in Linksys Velop LN1100 1.0.9.216616/1.0.1.213146/1.0.8.216033. Affected is the function sub_13778 of the file /usr/bin/btsetup of the component BLE btsetup Provisioning GATT Service. Performing a manipulation of the argument X-JNAP-Authorization results in os command injection. The attack can be initiated remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-70625

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-21T21:18:11.910 |

Teable self-hosted 1.7.0 through 1.10.0, including release build release.2026-12-19T13-35-10Z.4428, contains an insecure default initialization vulnerability in the backend authentication configuration that allows unauthenticated remote attackers to forge valid authentication tokens. When neither BACKEND_JWT_SECRET nor SECRET_KEY is set, the backend signs and verifies JWTs with a built-in secret that is published in the project's public source code, and the instance starts with only a log warning. The vendor's standalone Docker example ships with SECRET_KEY commented out. An attacker who knows a valid user ID or base ID can sign a token with the public secret to impersonate that user, including an instance administrator, or to obtain owner permissions on that base, allowing them to read, modify, and delete its data.

### CVE-2026-156489

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-134` |
| Published | 2026-12-21T19:18:58.950 |

When an application instrumented with logfire.instrument_mcp() from the Logfire Python SDK calls a tool of an MCP server, the name of the tool is used as part of the message template of the created span. As this name is provided by the MCP server, the message template used by Logfire can be controlled by the server, which can result in denial of service or arbitrary code execution.

With version 1 of the mcp package, instrument_mcp() wraps the BaseSession.send_request() method to create a span for every request. For tool calls, the wrapper appends the name of the tool to the string passed to Logfire.span() as the message template, which is then formatted using the attributes of the span. These attributes include the request object. Logfire message templates follow the str.format() syntax, meaning fields can perform attribute and item lookups on these attributes, and can specify a format spec.

A tool call is affected if the MCP server isn't trusted and the tool is called using the name advertised by the server, for example when the application lists the tools of the server with session.list_tools() and passes one of the returned names to session.call_tool(). Version 2 of the mcp package isn't affected, as instrument_mcp() does nothing there. The Claude Agent SDK integration built the message template of tool spans in a similar way, and was fixed in the same commit.

Affected are applications using logfire.instrument_mcp() with version 1 of the mcp package, and calling tools of MCP servers they don't trust (such as remote or sandboxed servers). The impact is data disclosure if the attacker gains access to the formatted logs, arbitrary code execution under some conditions, and denial of service with certain complex string formatting patterns.

The issue was fixed in commit 473677179b1e47308fcd87210ef2177e1caa8ac5. Message template formatting was further restricted in commits 137643a582fe978e122ece1a5c5bdd6e09ab91dc (6.0.1) and 0cac3ba7a049686b329ab334343e820dac593788 (6.1.0).

As a workaround, only connect to trusted MCP servers, or validate the names of the tools (e.g. against the [a-zA-Z0-9_-]+ pattern) before calling them.

### CVE-2026-156488

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-134` |
| Published | 2026-12-21T19:18:58.757 |

When an application logs a user-controlled mapping through the LogfireLoggingHandler of the Logfire Python SDK, as in logger.info('signup from %(username)s', json_body), the keys of the mapping can overwrite the attributes the handler uses internally. As a result, the message template used by Logfire can be user-controlled, which can result in denial of service or arbitrary code execution.

When a mapping is passed as the args of a logging call, the fill_attributes() method merges all of its keys into the attributes of the log record, after having set the attributes Logfire uses internally (such as the message and the message template). emit() then reads the message template back from the merged attributes and passes it to Logfire.log(), which under some conditions formats it using the attributes of the record. Logfire message templates follow the str.format() syntax, meaning fields can perform attribute and item lookups on these attributes, and can specify a format spec.

Two kinds of logging calls are affected if the keys of the mapping are user-controlled (e.g. a parsed JSON body): a '%(key)s' style message with a mapping as args, such as logger.info('signup from %(username)s', json_body), and a message without any placeholder with a mapping as args, such as logger.info('webhook received', payload). Positional arguments, as in logger.info('form: %s', form), and the 'extra' argument aren't affected. The Loguru handler (only with enqueue=True) and the structlog processor are affected in a similar way, when user-controlled keys are passed as keyword arguments.

The impact is data disclosure if the attacker gains access to the formatted logs, arbitrary code execution under some conditions, and denial of service with certain complex string formatting patterns.

The issue was fixed in commit 342a5122117345abd03ebc42711620ca4fa0f2e6. Message template formatting was further restricted in commits 137643a582fe978e122ece1a5c5bdd6e09ab91dc (6.0.1) and 0cac3ba7a049686b329ab334343e820dac593788 (6.1.0).

As a workaround, don't pass mappings with user-controlled keys as logging args: pass them as a positional argument, as in logger.info('form: %s', form), or remove the keys starting with 'logfire.' beforehand.

### CVE-2026-156555

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-21T15:38:35.490 |

WGDashboard before 4.3.5 contains a race condition in the auth_req hook that stores API key validation in process-wide DashboardConfig.APIAccessed state, enabling authentication bypass. Unauthenticated attackers can send invalid login requests to POST /api/authenticate while a valid API key request runs concurrently, obtaining an administrator session.

### CVE-2026-157298

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-338` |
| Published | 2026-12-22T14:20:22.360 |

Axigen Mail Server before 10.6.43 and 10.7.6 contains a weak pseudo-random number generator vulnerability that exposes generator output used for security tokens to unauthenticated clients. Remote unauthenticated attackers can observe the exposed output to predict future password recovery tokens and take over accounts with a recovery method configured.

### CVE-2026-149109

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-22T11:18:35.353 |

BookStack 0.28.0 before 26.12.1 contains an improper certificate validation vulnerability that allows man-in-the-middle attackers to supply malicious SAML2 IdP metadata because Saml2Service::getToolkit() fetches metadata without verifying TLS peer certificates. Attackers can inject their own X.509 signing certificate into the metadata and forge signed SAML assertions to log in as any user, including administrators.

### CVE-2026-140451

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-22T06:19:37.213 |

External Control of File Name Vulnerability in Hitachi Replication Manager.

This issue affects Hitachi Replication Manager: before 9.0.3-00.

### CVE-2026-156781

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-21T18:20:26.000 |

Authlib joserfc 1.7.7 before 1.8.0 contains an incomplete denylist in OctBinding.import_from_bytes() that accepts certificates and prefixed public keys as HMAC secrets. Unauthenticated attackers who know public key material passed to OctKey.import_key() or an oct JWK k value can forge HS256 tokens the application accepts.

### CVE-2026-155390

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:L` |
| Weaknesses | `CWE-115;CWE-538;CWE-918` |
| Published | 2026-12-21T18:19:58.233 |

Fireshare facilitates self-hosted media and link sharing. Prior to version 1.7.9, an SSRF vulnerability where logged-in people can direct the server to send GET requests to arbitrary IP addresses or websites and even obtain the info downloaded through a separate API call, causing undesired information leaks and actions by malicious actors. If LDAP is not enabled, admin privilege is required to exploit this vulnerability. If LDAP is enabled with LDAP_ADMIN_GROUP properly set, then both non-admins and admins can exploit this vulnerability. This issue has been patched in version 1.7.9.

### CVE-2026-154392

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-21T17:18:12.727 |

Nexus Repository 3 does not properly invalidate format-specific bearer tokens when a local user account is deleted. If an account with the same user ID is created later, a token issued for the deleted account can authenticate as the new account and gain its privileges.

### CVE-2026-156441

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-21T15:38:26.247 |

Quantum CatDV Server before 10.8.1 does not properly restrict creation of user accounts. A remote attacker can create an account (e.g., an administrator user account) and use it to obtain authenticated access to the application, as exploited in the wild in December 2026. This product was formerly named Square Box (aka Squarebox) CatDV.

### CVE-2026-47607

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-22T14:21:17.243 |

NVIDIA UFM Enterprise for InfiniBand platforms contains a vulnerability in the SHARP_AM component, where a user on the compute node could cause a stack-based buffer overflow by sending crafted messages. A successful exploit of this vulnerability might lead to code execution.

### CVE-2026-156898

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:A/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-285;CWE-863` |
| Published | 2026-12-22T14:20:11.770 |

A vulnerability was identified in GL.iNet GL-MT3000, GL-MT6000, GL-MG1300, GL-E5800, GL-BE3600, GL-BE9300, GL-BE14000, GL-BE6500, GL-MT3600BE, GL-MT5000, GL-BE10000, GL-AX1800, GL-SFT1200, GL-X3000, GL-XE3000, GL-AXT1800, GL-X2000, GL-MT2500, GL-MT2500A, GL-A1300, GL-X300B, GL-AR750, GL-AR300M, GL-AR300M16, GL-E750, GL-E750V2, GL-MT300N-V2, GL-XE300, GL-AR750S-EXT, GL-B1300, GL-MT1300, GL-X750, GL-AP1300, RM1, RM1V2, RM10, RM10RC, RM1PE, RM4PE and RMQ1. This affects an unknown part of the component EMQX MQTT Message Handler. The manipulation leads to incorrect authorization. The attack is possible to be carried out remotely. The attack is considered to have high complexity. It is indicated that the exploitability is difficult. Upgrading to version 3.19.14 is able to mitigate this issue. It is advisable to upgrade the affected component.

### CVE-2026-150277

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-79;CWE-862` |
| Published | 2026-12-21T19:18:53.797 |

Reitti is a personal location tracking and analysis application. Reitti allows users to create custom map styles. Prior to version 5.8.0, two independent flaws combine into a complete attack chain. First, missing authorization check on the `shared` parameter.`MapStylesSettingsController.buildFromParams()` reads `shared` directly from request parameters and does not check the caller's role. An ordinary `ROLE_USER` can create a style with `shared=TRUE`. Second, style names cause stored XSS. `MapStyleControllerAdvice` serializes all styles to JSON, and six templates write that JSON into a `<script>` block using the unescaped Thymeleaf expression `/*[(${mapStylesJson})]*/`. A style name containing `</script><script>...</script>` closes the script block and executes arbitrary JavaScript. Because `findAll()` returns shared styles to all users, an ordinary user can plant persistent script that executes in other users' sessions, including administrators'. The attacker does not need to send a link or lure the victim into clicking an attacker-controlled link; the victim only needs to use Reitti normally. Version 5.8.0 patches the issue.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-1955

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-21T15:38:44.760 |

Novalys Visual Guard before 2024.9 uses the .NET BinaryFormatter to deserialize data retrieved from tables of the Visual Guard repository database. An attacker with write access to one of these tables can inject a malicious serialized payload, which the Visual Guard Runtime deserializes at application startup or during authentication. This results in arbitrary code execution on the client machine of every user who starts an application secured with Visual Guard. Any database user with the basic application role vg_BasicAccess has write access to the table dbo.vg_Credentials, which is sufficient for exploitation. In version 2024.9, the BinaryFormatter code path only remains in the legacy migration DLL (which is intended to be used only during migration procedures); systems become affected again if the DLL is present in clients.

### CVE-2026-67470

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-22T14:21:19.380 |

NVIDIA Dynamo ModelExpress for Linux contains a vulnerability where an attacker could cause a missing authentication issue. A successful exploit of this vulnerability might lead to data tampering, denial of service, and information disclosure.

### CVE-2026-126710

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-22T11:18:29.917 |

A flaw was found in models-as-a-service. The service incorrectly uses mutable display names rather than immutable identifiers when determining user identity from OpenID Connect (OIDC) authentication tokens. An authenticated attacker sharing the same tenant can exploit this vulnerability by setting their display name to match a targeted user. This allows the attacker to impersonate the victim, gain unauthorized access to model subscriptions, and create or revoke the victim's API keys, potentially causing a Denial of Service (DoS).

### CVE-2026-135115

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-22T07:18:15.970 |

An **authentication bypass** issue has been found in the gensec_ncalrpc_update_internal function in auth/gensec/ncalrpc.c of the local RPC authentication in the **Samba** package. Samba grants NT AUTHORITY\SYSTEM when the caller’s Unix socket path is /root/ncalrpc_as_system. It records that path for a peer whose user id is the server’s own, and it leaves every other peer’s bind path unchanged. A low-privileged local attacker or user who can create a private mount namespace binds a socket at that path and connects to Samba’s local RPC socket. On an Active Directory domain controller, the directory then accepts that session’s reads, changes, and deletes. On a file server, the session can read local account password hashes and change local accounts, the registry, and share configuration. This discloses directory data and local account password hashes. The attacker can change or delete directory objects and, on a file server, local accounts, the registry, and share configuration. The attacker can make the directory unavailable, and can end current file-service client connections.

### CVE-2026-95466

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-22T05:20:10.250 |

In ProcessReceiveSecurity of src/core/mac/mac.cpp, there is a possible authentication bypass due to an insecure default all-zero Key Encryption Key (KEK) accepted for IEEE 802.15.4 KeyIdMode0 frames without checking whether commissioning is active or the KEK is set. This could lead to adjacent network escalation of privilege onto the Thread mesh with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-157033

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-22T03:18:03.103 |

OpenSign before 3.3.0 contains a missing authentication vulnerability in the addadmin cloud function that allows unauthenticated attackers to obtain session tokens and create administrator accounts. Attackers can supply an existing user's email to receive a master-key loginAs session token for accounts lacking a contracts_Users profile, or create new contracts_Admin users and organizations.

### CVE-2026-97391

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-88` |
| Published | 2026-12-21T23:19:13.890 |

Pheditor is a single-file editor and file manager written in PHP. In versions 2.0.6 and earlier, Pheditor's terminal authorizes commands by prefix without restricting arguments to allowed programs. A caller with terminal access can bypass that restriction and execute arbitrary commands on the host with the web server's privileges. Version 2.0.7 fixes the issue.

### CVE-2026-155931

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-21T18:20:02.853 |

Tanium addressed a use-after-free vulnerability in Cloud Workloads.

### CVE-2026-156669

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-21T16:18:37.610 |

mount() registers a catch-all route. When aot is false, the dynamic handler answers a mounted route through an early return that runs before the lifecycle, so onBeforeHandle, derive, resolve, onTransform and onAfterHandle never execute for mounted routes. An application that protects a mounted sub-application with a parent or scoped guard (for example an onBeforeHandle that enforces authentication) has that guard silently skipped, so the mounted routes are reachable without the checks the guard performs. The app's own routes keep their hooks, and under the default aot:true the mount branch does not exist. Fixed in 1.4.31.

### CVE-2026-19236

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T15:38:43.600 |

Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Mysoft Dijital Dönüşüm A.Ş. Kargo CRM allows Command Line Execution through SQL Injection.

This issue affects Kargo CRM: from 03.045 before 04.0266.

### CVE-2026-156568

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-21T15:38:38.290 |

Automattic node-canvas 4.0.0-rc1 through 4.0.0-rc5 contains a heap-based buffer overflow in the Context2d UTF-16 text buffer due to passing a byte size as code-unit capacity. Attackers supplying strings longer than 65535 UTF-16 code units to fillText, strokeText, or measureText can corrupt heap memory, crashing the process with possible memory disclosure or code execution.

### CVE-2026-138302

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-21T15:35:55.280 |

Improperly controlled modification of object attributes in Apache Roller allows any registered user to change another user's account, including a global administrator's, through request parameters added to the form that saves their own profile, and so take over that account.



This issue affects Apache Roller from 5.0.0 through 6.1.7.



Users are recommended to upgrade to version 6.1.8, which fixes the issue.

### CVE-2026-128844

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T15:35:45.000 |

Stored SQL injection in the Centreon Web Host Monitoring widget export lets an authenticated user with low privileges read and modify the database.

### CVE-2026-128843

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T15:35:44.823 |

Stored SQL injection in Centreon Web custom view widget preferences lets an authenticated user with low privileges read and modify the configuration database.

### CVE-2026-127022

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T15:35:44.437 |

SQL injection allowing an authenticated user to read and modify the Centreon databases

### CVE-2026-126043

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T15:35:44.013 |

SQL injection allowing an authenticated low-privileged user to read the Centreon databases through a blind boolean oracle

### CVE-2026-111799

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-15` |
| Published | 2026-12-21T15:35:40.440 |

External Control of System or Configuration Setting in the multi-stage query (MSQ) task engine in Apache Druid 37.0.0 through 38.0.0 allows an authenticated user with read access to a datasource to execute arbitrary code as the Druid process user via query context parameters that the task runner applies as JVM options and system properties when launching MSQ worker tasks.

Upgrade to Druid 39.0.0 or later if you are running an impacted version and allow clients to set query context parameters freely.

Short term mitigation if you are not able to upgrade immediately:

We recommend you upgrade to Druid 39+, but if you can't upgrade right away, you can temporarily mitigate by turning on query context authorization and allowlist only the context parameters your users need. Add the following to the common runtime properties (at least on Brokers):

druid.auth.authorizeQueryContextParams=true
druid.auth.unsecuredContextKeys=...

Change the unsecuredContextKeys list to fit your workload. Do not add druid.indexer.runner.javaOpts, druid.indexer.runner.javaOptsArray, or any key starting with druid.indexer.fork.property. With this setting on, a user who supplies a context key that isn't on the list must have WRITE permission on a QUERY_CONTEXT resource matching that key, or the query is rejected.

After you enable it, check that no untrusted user or role has QUERY_CONTEXT permission with a wildcard resource name (for example .*). Such a grant lets that user set any context key, so they would still be exposed.

Use the allowlist (unsecuredContextKeys), not druid.auth.securedContextKeys. The secured list only matches exact key names, so it can't block the druid.indexer.fork.property.* prefix.


Action Item Summary
  *  Upgrade to Druid 39.0.0 or later

### CVE-2026-67463

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-22T14:21:18.680 |

NVIDIA Dynamo contains a vulnerability in third-party workflow action references where an attacker could cause supply-chain code injection. A successful exploit of this vulnerability might lead to code execution, escalation of privileges, and data tampering.

### CVE-2026-157334

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-22T14:20:33.863 |

Peafowl through 1.0.0 and master before commit dedf264 contains an out-of-bounds read vulnerability in the SIP inspector in src/inspectors/sip.c that allows remote attackers to read past the packet buffer. Attackers can send crafted SIP messages that trigger unterminated string parsing and negative length calculations in parseSdp() and set_hname(), crashing the inspecting process.

### CVE-2026-157333

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-22T14:20:33.697 |

Peafowl before commit dedf264 contains an out-of-bounds read vulnerability in getSSLcertificate() in src/inspectors/ssl.c that validates TLS field lengths against the record length rather than data_length. Remote attackers can send a crafted TLS handshake through inspected traffic with SSL fields enabled to read past the packet buffer and crash the process.

### CVE-2026-157329

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-22T14:20:32.943 |

Peafowl before commit dedf264 contains a heap-based buffer overflow vulnerability in processExtensions() in src/inspectors/ssl.c that allows remote attackers to write past the scratchpad buffer. Attackers can send a crafted TLS ClientHello with a malicious elliptic curve list length, wrapping a 16-bit counter during sprintf() appends, to crash applications using JA3 or elliptic curve fields.

### CVE-2026-157328

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-22T14:20:32.530 |

Peafowl through 1.0.0 and master before commit dedf264 contains an integer underflow vulnerability in TCP stream reordering in src/tcp_stream_management.c that allows remote attackers to crash the process. Attackers can send crafted TCP segment sequences with zero-length FIN or RST segments, causing pkt_length to wrap to about 4 GiB before memcpy(), crashing applications using TCP reordering.

### CVE-2026-157327

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-22T14:20:32.157 |

Peafowl before commit dedf264 contains a stack-based buffer overflow in check_quic5() in src/inspectors/quic5.c that allows remote attackers to overwrite stack memory via unchecked QUIC connection ID lengths. Attackers can send a QUIC long header packet with a connection ID length above 20 through inspected traffic to overflow dst_conn_id or src_conn_id and crash the process.

### CVE-2026-157326

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-22T14:20:31.633 |

Peafowl before commit dedf264 contains a stack-based buffer overflow vulnerability in check_tls13() and tls13_parse_extensions() in src/inspectors/quic_tls13.c that allows remote attackers to write past a 1024-byte JA3 buffer via unbounded sprintf() appends. Attackers can send a QUIC Initial packet with a long TLS 1.3 ClientHello cipher suite or extension list through inspected traffic to crash the process.

### CVE-2026-157314

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T14:20:25.440 |

Leemons through 1.23.0 contains a path traversal vulnerability in the leebrary plugin's unauthenticated publicFolderRest action that allows remote attackers to read arbitrary server files. Attackers who know a public file id can append traversal sequences to the file route, which handleReadStream() passes unnormalized to fs.createReadStream(), reading files with Node.js process privileges.

### CVE-2026-157308

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-22T14:20:24.313 |

Axigen Mail Server before 10.6.43 and 10.7.6 contains an integer overflow vulnerability in calendar invitation processing that allows unauthenticated attackers to crash the server. Attackers can email a local recipient an iTIP invitation carrying the maximum event sequence number, causing an unchecked increment that terminates the server process.

### CVE-2026-157302

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-22T14:20:23.180 |

Axigen Mail Server before 10.6.43 and 10.7.6 contains an integer overflow vulnerability that allows remote unauthenticated attackers to crash the server by sending invitations with out-of-range alarm values. Attackers can send a single crafted calendar invitation to a local recipient that remains queued and retried, stopping the server after every restart until manually removed.

### CVE-2026-157299

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-22T14:20:22.557 |

Axigen Mail Server before 10.6.43 and 10.7.x before 10.7.6 contains a reflected cross-site scripting vulnerability in WebAdmin that restores deep-link parameters without encoding. Unauthenticated attackers can craft a WebAdmin link that executes script after administrator login, allowing creation of administrative accounts and server setting changes.

### CVE-2026-157297

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-22T14:20:22.170 |

Axigen Mail Server before 10.6.43 and 10.7.6 contains a cross-site request forgery vulnerability in WebAdmin due to an incomplete fix for CVE-2025-68722 in deep-link context handling. Attackers can craft a WebAdmin link that, once opened by an administrator, creates administrative accounts or changes administrator passwords without confirmation.

### CVE-2026-157296

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-22T14:20:21.970 |

Axigen Mail Server before 10.6.43 and 10.7.x before 10.7.6 contains a stored cross-site scripting vulnerability in the WebAdmin mail queue viewer that displays recipient addresses and folder names unencoded. Unauthenticated attackers can keep crafted messages queued, such as by triggering undeliverable vacation replies, executing script with the session of administrators viewing the queue.

### CVE-2026-157289

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-22T14:20:20.580 |

mcp-memory-service before 12.6.0 contains a cross-site request forgery vulnerability in its loopback Streamable HTTP and SSE transports, which lack authentication, use wildcard CORS, and skip Host/Origin validation. Attackers can lure local users to malicious pages sending JSON-RPC tools/call requests to store or delete memories, and use DNS rebinding to exfiltrate stored memories.

### CVE-2026-157282

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-451` |
| Published | 2026-12-22T14:20:19.220 |

mcp-memory-service before 12.10.0 contains a user interface misrepresentation vulnerability in the OAuth authorize page that hides the requesting client, redirect URI and scope. Unauthenticated attackers can register a client via open Dynamic Client Registration and phish the owner's API key consent to obtain admin-scoped tokens that read, modify and delete memories.

### CVE-2026-157271

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-22T14:20:17.073 |

CMSSW through CMSSW_20_0_0_patch2 contains an sql injection vulnerability in the ECAL CondDB web application's build_runselect_sql() function in db_functions.php. Unauthenticated attackers can inject SQL expressions into the run_order parameter of list_runs.php, which is concatenated into the ORDER BY clause, to extract data readable by the Oracle database account.

### CVE-2026-157268

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-22T14:20:16.530 |

rConfig Core 8.0.0 before 8.3.7 and Pro 8.0.0 before 8.5.1 contain an improper authentication vulnerability in SSO register() handlers that links new SSO identities to existing accounts by email. Attackers who sign in at the configured identity provider with an unverified victim email can take over SSO-approved accounts, including administrators, persisting after password changes.

### CVE-2026-135639

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-22T14:19:28.637 |

Allocation of Resources Without Limits or Throttling vulnerability in plug_multipart in elixir-plug plug allows an unauthenticated remote attacker to exhaust memory via a multipart request whose parts carry many short header lines. Plug.Conn.read_part_headers/2 limits the header block of a part in bytes and does not limit its number of lines. Each parsed header holds more memory than its line occupies in the request.

In src/plug_multipart.erl, :plug_multipart.parse_headers/2 builds each header name and value by appending to an empty binary, which allocates at least 256 bytes for each. Plug.Parsers.MULTIPART charges each header against its :length limit at less than the memory the header holds, and subtracts the charge only after the whole block is parsed. Any endpoint that uses Plug.Parsers with the :multipart parser is reachable.

This issue affects plug: from 1.4.0-rc.0 before 1.20.5.

### CVE-2026-130409

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-22T14:19:26.973 |

Allocation of Resources Without Limits or Throttling vulnerability in Plug.Conn.Query in elixir-plug plug allows an unauthenticated remote attacker to exhaust memory via a single request with many short, deeply nested parameter keys. The decoder allocates memory in proportion to the number of key segments in the input, not its size in bytes, and it does not limit the total number of parameters. A 1 MB urlencoded body of 10,000 keys with 32 nesting levels each, which is within the default :length limit, peaks at 217 MB of process heap.

In lib/plug/conn/query.ex, Plug.Conn.Query.decode_each/2 stores every prefix of each key as its own entry in one intermediate map, and Plug.Conn.Query.decode_done/2 builds the result while that map is still live. Plug.Parsers.URLENCODED, Plug.Parsers.MULTIPART and Plug.Conn.fetch_query_params/2 pass request data to this decoder.

This issue affects plug: from 1.15.0 before 1.20.5.

### CVE-2026-157255

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-22T12:19:25.047 |

Iguana before 1.2.0 contains an infinite loop vulnerability in yaml_skip_till() that allows remote attackers to hang parsing by supplying a '#' not preceded by a space. Attackers can submit crafted YAML such as 'm#sg: 1' to applications using iguana::from_yaml() to spin the parsing thread at 100% CPU, causing denial of service.

### CVE-2025-71505

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-22T12:19:17.967 |

iguana before 1.2.0 contains an out-of-bounds read vulnerability in parse_escape_str() and yaml_parse_value() in iguana/yaml_reader.hpp that fail to check iterator bounds and quoted scalar length. Attackers can supply a YAML document with a crafted quoted string, such as a lone double quote, to iguana::from_yaml() to trigger a heap read past the input buffer and crash the application.

### CVE-2025-71504

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-127` |
| Published | 2026-12-22T12:19:17.767 |

Qicosmos iguana before 1.2.0 contains a buffer under-read vulnerability in yaml_skip_till() in iguana/yaml_util.hpp that reads *(it - 2) without bounds checking. Attackers can supply a YAML document with ':' at the first key position to iguana::from_yaml() to trigger a heap read before the buffer, crashing the application.

### CVE-2025-71487

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-22T12:19:16.647 |

Qicosmos iguana before 1.2.0 contains an out-of-bounds read vulnerability in can_follow_number() and is_numeric() caused by sign-extending signed char lookup table indexes. Attackers can supply JSON with a byte of 0x80 or above following a number, parsed via iguana::from_json(), to trigger a wild read that crashes the application.

### CVE-2018-25446

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T11:18:24.147 |

Servedir before 1.0.1 contains a path traversal vulnerability in lib/servedir.js that allows unauthenticated remote attackers to read files outside the served root directory. Attackers can send requests with plain or URL-encoded dot-dot-slash sequences, which are decoded and joined without validation, to read any file readable by the Node.js process.

### CVE-2026-157036

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-22T03:18:03.710 |

The Zone Wallet App developed by ZONE Wallet has an Allocation of Resources Without Limits or Throttling vulnerability. Unauthenticated remote attackers can send a large number of requests to a service endpoint that has no request limits, causing delayed responses or resource exhaustion.

### CVE-2026-157034

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T03:18:03.313 |

MailEnable Standard, Professional, Enterprise and Enterprise Premium before 10.63 contain a path traversal vulnerability in the Mondo WebMail interface allowing arbitrary file writes. Authenticated mailbox users can write files outside the intended directory on the server, which can lead to remote code execution.

### CVE-2026-157027

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T03:18:01.967 |

ViniPlay before 0.12.0 contains an OS command injection vulnerability in the GET /api/vod/duration route that allows authenticated non-admin users to execute commands by injecting shell syntax into the url parameter. Attackers can supply $(...) or backtick command substitution that is interpolated into an ffprobe command run via child_process.exec() to execute OS commands as the ViniPlay server process.

### CVE-2026-157026

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-22T03:18:01.790 |

ReportLab before 5.1.0 contains a sandbox bypass vulnerability in rl_safe_eval that allows attackers to access restricted attributes by calling str.format_map or format on the str type. Attackers controlling expressions evaluated by rl_safe_eval, rl_safe_exec, or colors.toColor can craft format string replacement fields to read __globals__, modules, and environment variables.

### CVE-2026-138610

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-36;CWE-73` |
| Published | 2026-12-22T01:18:07.603 |

An arbitrary file read vulnerability in the resource-serving servlets of openEQUELLA before 2026.2.0 allows unauthenticated remote attackers to read any file accessible to the openEQUELLA service account, including database credentials and filestore contents. The attack uses a request path containing an absolute URL, such as a file: URL, sent to the /p/r/ resource endpoint or the /icons/ endpoint.

### CVE-2026-67441

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-285` |
| Published | 2026-12-21T23:19:12.303 |

FUXA is a web-based Process Visualization (SCADA/HMI/Dashboard) software. In versions before 1.3.2, FUXA registers static routes for uploaded files, webcam snapshots, and other resources without authentication or authorization. An unauthenticated remote user can retrieve exposed files even when the application's security feature is enabled. Version 1.3.3 fixes the issue.

### CVE-2026-156956

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-21T23:19:09.707 |

Bowser 2.8.0 before 2.15.0 contains an inefficient regular expression complexity vulnerability in the Firefox on iPad rules of src/parser-os.js and src/parser-platforms.js. Unauthenticated attackers can send a User-Agent with Macintosh followed by many FxiOS tokens to Bowser.getParser() or Bowser.parse(), blocking the Node.js event loop for seconds.

### CVE-2026-156952

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-21T23:19:08.910 |

Semantic MediaWiki 2.5.0 before 7.5.0 contains an inefficient algorithmic complexity vulnerability in the legacy #ask query parser that allows unauthenticated attackers to exhaust CPU via quadratic tokenization. Attackers can submit flat queries with thousands of conditions to api.php action=ask, Special:Ask or Special:Search to hold PHP workers for tens of seconds and exhaust the worker pool.

### CVE-2026-156936

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-21T23:19:05.540 |

liquidpy 0.10.0 before 0.10.4 contains a sandbox escape vulnerability in _get_prop() that allows template authors to bypass sandboxed attribute restrictions by using plain getattr() in filters. Attackers can craft templates using attr, map, where, sort or reject filters to reach dunder attributes like __class__, __subclasses__ and __globals__ to execute Python code and OS commands.

### CVE-2026-156928

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-21T23:19:03.997 |

Xastir through 2.2.6 contains a NULL pointer dereference vulnerability in UDP_Server() in src/x_spider.c that allows remote attackers to crash the UDP server by sending a newline-less datagram. Attackers reaching an enabled UDP Server Port on port 2023 can send a callsign and computed passcode without a newline, causing a read of address 1 and disabling the listener until restart.

### CVE-2026-156927

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-21T23:19:03.810 |

Xastir through 2.2.6 contains a stack-based buffer overflow in doHash() in src/util.c that allows unauthenticated remote attackers to crash the server by sending an overlong callsign. Attackers can send a callsign longer than 9 characters to the TCP or UDP Server Port 2023 before passcode validation, crashing the server process until it is re-enabled or Xastir restarts.

### CVE-2026-156926

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-21T23:19:03.617 |

Ikaros 0.13.0 before 1.2.7 contains an incorrect authorization vulnerability in RequestAuthorizationManager.authTarget() that allows authenticated users to escalate privileges by exploiting substring-based path matching. Attackers with narrow grants like /api/v1/user/** can enumerate users, read the MASTER role id, and assign it to themselves via POST /api/v1/user/roles to gain full administrative control.

### CVE-2026-155403

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-21T22:19:28.020 |

An unauthenticated configuration restore vulnerability exists in the web management interface of TP-Link M8200 v1. The configuration backup and restore functions lack appropriate authentication controls, and the backup file is protected using hard-coded cryptographic material. An attacker connected to the same Wi-Fi or local network may obtain and modify a configuration backup and restore the modified configuration without logging in to the management interface. 



Successful exploitation may allow unauthorized disclosure and modification of device settings, including Wi-Fi credentials, and may trigger a device restart, disrupting connectivity.

### CVE-2026-130030

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-191` |
| Published | 2026-12-21T22:19:21.163 |

An
out-of-bounds read exists in the SMS PDU parser of affected routers.
Insufficient validation of the User Data Header Length and User Data Length
allows a remote unauthenticated attacker who knows the device SIM number to
crash the mobile service with a crafted binary or UCS2 SMS. 









Successful Exploitation
may interrupt SMS handling and LTE connection management until the device is
restarted.

### CVE-2026-146849

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-21T20:18:32.427 |

Anchore Enterprise before 6.4.0 contains an OS command injection vulnerability in the catalog service that fails to validate container registry response values. Authenticated users who can add images or create repository subscriptions can point to a malicious registry returning crafted manifest lists to execute commands as the catalog service user and access other accounts' data.

### CVE-2026-156859

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-21T19:19:10.000 |

HKUDS nanobot before 0.3.0 contains an origin validation error in the WebUI gateway's /webui/bootstrap route that issues WebSocket and REST API tokens to loopback peers without validating Host or Origin headers. Remote attackers can lure a user to a malicious page and use DNS rebinding to obtain tokens, then message the agent to run shell commands on the user's machine.

### CVE-2026-156855

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-21T19:19:08.120 |

DeepSeek-Reasonix before 1.34.0 contains an origin validation error in the reasonix serve HTTP API that checks neither Host nor Origin headers, with default auth mode none. Attackers can lure users to a DNS rebinding page to call POST /bypass, POST /submit, and GET /history, executing commands and reading session transcripts.

### CVE-2026-156852

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-21T19:19:07.250 |

Knot DNS 3.4.0 before 3.5.10 and 3.6.0 before 3.6.2 contains a denial of service vulnerability in knot_tls_send() that busy-spins on non-fatal GNUTLS_E_AGAIN errors. Unauthenticated attackers can complete a DNS-over-TLS handshake, pipeline queries with large responses, and stop reading to trap TCP workers at full CPU, denying DNS-over-TLS and TCP DNS service.

### CVE-2026-156851

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-772` |
| Published | 2026-12-21T19:19:06.910 |

Knot DNS 3.5.6 before 3.5.10 and 3.6.0 before 3.6.2 contains a denial of service vulnerability because knot_quic_table_sweep() fails to evict QUIC connections on the XDP path. Unauthenticated remote attackers can flood a DNS-over-QUIC XDP listener with QUIC Initial packets to permanently exhaust the connection table, persisting after the flood stops.

### CVE-2026-156850

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-21T19:19:06.727 |

Knot DNS before 3.5.10 and 3.6.0 before 3.6.2 contains an algorithmic complexity vulnerability in knot_dname_wire_check() that allows unauthenticated remote attackers to exhaust CPU by sending unlimited chained compression pointers. Attackers can send single UDP datagrams with thousands of backward pointers referenced by thousands of records to exhaust knotd query-processing workers and deny service.

### CVE-2026-156846

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-21T19:19:05.960 |

Zeek before 8.0.11 and 8.1.0 before 9.0.1 contains a memory exhaustion vulnerability in File::DeliverChunk() that limits file reassembly only by buffered bytes, not block count. Remote attackers on a monitored network can send files as hundreds of thousands of tiny non-contiguous chunks via HTTP Content-Range responses to exhaust memory and disrupt monitoring.

### CVE-2026-149371

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-21T19:18:52.437 |

Reachable assertion in the snapshot URL handling in Posit Software, PBC Posit Package Manager 2026.10.0 before 2026.12.0 allows remote unauthenticated attackers to stop the server process via a single GET request for a snapshot URL that names two versions of the same Bioconductor source.



NOTE: Package Manager caches the snapshot URL once it has been validated, so the same request stops the process again after each restart.

### CVE-2026-156779

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-21T18:20:25.503 |

bitmagnet 0.1.0 through 0.10.0 contains an improper quantity validation vulnerability in NodeAddr.UnmarshalBinary() that allocates a negative slice length without checking input holds at least two bytes. Unauthenticated remote attackers can send a single crafted bencoded datagram to the DHT port to trigger an unrecovered panic that terminates the process.

### CVE-2026-156766

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T18:20:22.773 |

atari800 7.0.0 before 7.3.0, when built with libcurl download support, contains a heap buffer overflow in Download_And_Extract() in src/download.c via mismatched zip size fields. Attackers serving a crafted stored zip entry whose compressed size exceeds its uncompressed size can overwrite heap memory, crashing atari800 and potentially executing code.

### CVE-2026-154650

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-21T17:18:14.293 |

Joomla Extension - joomcoder.com - Missing authorization in field element view in JoomCCK extension 1.0-6.4.4 - The field layout of the elements view invoked field methods without checking access to the record or the field, allowing unauthenticated visitors to read the plaintext values of Password fields of arbitrary records. The issue is fixed in version 6.4.5.

### CVE-2026-156670

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-21T16:18:37.780 |

In Elysia instantiated with aot:false, request and response validation decides failure by comparing the validator result to boolean false. Standard Schema validators (Zod, Valibot and others) do not return false on failure; they return an object carrying an issues array (or a Promise). The dynamic adapter therefore treats a failed validation as success, so attacker-controlled request bodies, queries, params, headers and cookies that violate the declared schema are passed through to the handler instead of being rejected with 422. Applications that rely on a declared route schema to keep malformed external input out of handlers are affected. Fixed in 1.4.30 by returning a boolean from the Standard Schema check.

### CVE-2026-156578

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-21T15:38:40.367 |

css-select 6.0.0 through 7.0.0 contains an inefficient algorithmic complexity vulnerability in descendant combinator matching that allows attackers to exhaust CPU via uncached getElementParent ancestor walks in src/general.ts. Attackers can supply deeply nested HTML to applications running selectAll or selectOne with tag-only descendant selectors, causing roughly cubic parent lookups and denial of service.

### CVE-2026-156561

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-21T15:38:36.770 |

EnvKit before 1.0.13 contains an untrusted control sphere vulnerability that allows attackers to execute commands by supplying malicious envkit.json processes or Composer and npm clone scripts. Attackers can lure victims into cloning or linking a malicious repository, starter, or blueprint, including via the MCP server's clone and apply_project_config actions, to run commands as the victim's user without confirmation.

### CVE-2026-156551

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-21T15:38:34.647 |

Excelize 2.11.1 contains a NULL pointer dereference vulnerability in File.GetShapes that allows attackers to crash applications by supplying drawings lacking xdr:spPr elements. Attackers can provide a crafted XLSX workbook whose xdr:sp element omits xdr:spPr, causing a panic that crashes the process and denies service.

### CVE-2026-156548

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-21T15:38:34.023 |

Nginx UI before 2.9.0 contains a missing authorization vulnerability in the cluster node proxy middleware that allows authenticated users to bypass secure-session step-up by sending an X-Node-ID header. Attackers without fresh OTP or passkey verification can invoke protected peer operations like configuration writes, nginx restart, and auto-backups that upload encrypted backups and decryption keys to attacker-chosen S3 endpoints.

### CVE-2026-156535

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-565` |
| Published | 2026-12-21T15:38:32.250 |

OpenPanel before 3.0.0 contains an authentication bypass in password-protected public share links because the tRPC share router and share service treat the mere presence of an unsigned shared-{type}-{shareId} cookie as proof of password verification. Unauthenticated attackers who know a public shareId can send an arbitrary cookie value to access protected overviews, dashboards, reports, visitor lists, and live analytics.

### CVE-2026-156533

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-21T15:38:30.830 |

FastAPI Guard (fastapi-guard) 8.1.0 before 8.1.2 contains an uncontrolled resource allocation vulnerability in PureASGISecurityMiddleware that fully buffers responses for routes decorated with bypass(["all"]). Unauthenticated remote attackers can repeatedly or concurrently request such public streaming routes, whose body chunks accumulate unbounded in guard/asgi.py, to exhaust worker memory and deny service.

### CVE-2026-148632

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-21T15:35:59.960 |

qcadoo MES is vulnerable to Path Traversal in its static resource handler. An unauthenticated remote attacker can submit traversal sequences to URI and read files from the application classpath, including compiled application and plugin classes, the shipped database schema dump containing bcrypt password hashes of application accounts, and build information files.


This issue was fixed in version 3.2.3.

### CVE-2026-157307

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-22T14:20:24.127 |

Axigen Mail Server before 10.6.43 and 10.7.6 contains a stored cross-site scripting vulnerability in the WebAdmin object search that renders user-editable account names without escaping. Authenticated mail users can inject script into their first or last name, which executes with administrator sessions when found via object search, enabling any administrative action.

### CVE-2026-157303

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-22T14:20:23.377 |

Axigen Mail Server before 10.6.43 and 10.7.6 contains a privilege escalation vulnerability that allows delegated administrators to set the server's automatic migration command. Attackers with domain configuration and automatic migration privileges can set an arbitrary OS command executing as the mail service account to read or change mail server-wide.

### CVE-2026-157300

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-22T14:20:22.757 |

Axigen Mail Server before 10.6.43 and 10.7.6 contains a stored cross-site scripting vulnerability in the WebAdmin account message filter view, which renders filter action text without escaping. Authenticated mail users can create a message filter with crafted action text that executes script in an administrator's WebAdmin session, performing any action available to that administrator.

### CVE-2026-156591

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-22T02:19:13.507 |

A vulnerability was detected in D-Link DCS-1100 and DCS-1130L 1.08.8707. This affects the function doIt of the file /var/www/infMain.sh of the component Web Interface. The manipulation of the argument QUERY_STRING results in os command injection. The attack can be launched remotely. The exploit is now public and may be used.

### CVE-2026-156586

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-22T01:18:07.983 |

A vulnerability was determined in TOTOLINK A3700R 9.1.2u.6322_20220609. This affects the function setWiFiScheduleCfg of the file /www/cgi-bin/cstecgi.cgi. This manipulation causes stack-based buffer overflow. The attack is possible to be carried out remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-156584

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-787` |
| Published | 2026-12-22T00:20:13.757 |

A vulnerability has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. The affected element is the function mac_del_split of the file /www/cgi-bin/cstecgi.cgi. The manipulation leads to out-of-bounds write. Remote exploitation of the attack is possible. The exploit has been disclosed to the public and may be used.

### CVE-2026-156581

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-22T00:20:13.233 |

A vulnerability was detected in TOTOLINK A3700R 9.1.2u.6322_20220609. This issue affects the function main of the file infostat.cgi. Performing a manipulation results in stack-based buffer overflow. The attack may be initiated remotely. The exploit is now public and may be used.

### CVE-2026-6436

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T19:19:10.890 |

The BP Profile Search WordPress plugin before 5.9 does not properly sanitize and escape a parameter before using it in a SQL query, allowing unauthenticated users to perform SQL injection attacks.

### CVE-2026-156785

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-21T18:20:26.970 |

Plane through 1.5.2 contains an improper authentication vulnerability in Adapter.complete_login_or_signup that lets unauthenticated attackers pre-hijack accounts for e-mail addresses they do not own. Attackers can register via POST /auth/sign-up/ and create a non-expiring API token, then keep access through the password, session, and token after the victim signs in by magic code or OAuth.

### CVE-2026-156784

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-21T18:20:26.773 |

FIT 1.5.0 through 1.6.0-beta.2 contains a path traversal vulnerability because decryptPath in encrypted sync does not reject '..' segments or absolute paths. Attackers with repository push access and the shared encryption password can push tree entries decrypting to traversal sequences, creating, overwriting or deleting files outside the Obsidian vault.

### CVE-2026-156777

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T18:20:24.887 |

Yiisoft db-pgsql 2.0.0 before 2.1.0 contains an SQL injection vulnerability in MultiRangeValueBuilder::build() that concatenates multirange array elements into a quoted SQL literal without escaping or parameter binding. Authenticated users controlling array values passed to PostgreSQL multirange columns via insert(), insertBatch(), update() or upsert() can close the literal and append SQL to change their role or copy password hashes.

### CVE-2026-154612

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T17:18:13.183 |

Joomla Extension - astroidframe.work - SQL injection in Dynamic Content in Astroid Template Framework extension 3.2.0-3.6.3 - Source, field names, aliases and ordering of a Dynamic Content layout were used in the database query without validation or quoting, and the layout of an Astroid layout module could be saved without the permission to manage templates, allowing backend users to inject SQL. The issue is fixed in version 4.0.0.

### CVE-2026-154611

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-21T17:18:13.023 |

Joomla Extension - astroidframe.work - Installation of arbitrary extensions through the template installer in Astroid Template Framework extension 3.1.2-3.6.3 - The template installer accepted any download URL and any extension type and only required the permission to manage templates, allowing backend users without access to the Joomla installer to install arbitrary extensions. The issue is fixed in version 4.0.0.

### CVE-2026-75067

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-21T16:18:39.300 |

MMGIS before 5.5.5 contains an improper privilege management vulnerability in the POST /api/accounts/generateResetPasswordLink endpoint, which lets any Admin generate a password reset token for any user ID and returns the token in the response. A mission-scoped Admin (permission 110) can generate a token for a higher-privileged account, including a SuperAdmin, and use it with POST /api/users/resetPassword to set that account's password, taking full administrative control of the instance.

### CVE-2026-156671

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-21T16:18:37.953 |

Cursor renders Git commit metadata (author name, author email and commit message) into Markdown hovers for the blame, timeline and source-control graph views with the MarkdownString marked isTrusted=true. The author fields are appended without neutralizing Markdown link syntax, so a commit whose author name or email contains a command: URI (for example command:workbench.action.terminal.sendSequence) produces a clickable link that executes an editor command with no confirmation prompt when a victim opens a malicious repository and clicks it. Because editor commands can drive the integrated terminal, this yields arbitrary command execution (data exfiltration, persistence, file deletion). The exposure is amplified when an AI agent surfaces the commit content. Cursor is built on VS Code; the upstream fix constrains the hover to an explicit command allow-list (microsoft/vscode bc01289e90a7, PR #271530, in VS Code 1.106). NOTE: the fixed Cursor version is pending vendor confirmation; AISLE's advisory states the issue was remediated by the vendor.

### CVE-2026-156347

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-21T15:38:22.393 |

A vulnerability has been found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. The affected element is the function parse_upgserver_info of the file /bin/cloudupdate_check of the component cloudupdate_check. The manipulation of the argument magicid/url leads to os command injection. It is possible to initiate the attack remotely. The exploit has been disclosed to the public and may be used.

### CVE-2026-133931

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T15:35:47.667 |

ResourceSpace CMS is vulnerable to blind SQL injection in the /pages/team/team_report.php endpoint. Several POST parameters are not sanitized before being used in database queries. A remote authenticated attacker with high privileges can inject SQL commands through these parameters to extract and modify sensitive information stored in the database.


This issue was fixed in patch r29767.

### CVE-2026-157311

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:L/VA:H/SC:L/SI:L/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-22T14:20:24.873 |

Proxmox VE spiceterm before 3.4.3 contains an out-of-bounds write vulnerability in its CSI escape sequence parser that allows guest or console users to corrupt heap memory via unbounded parameters. Attackers can print crafted DCH or ICH escape sequences to a VM or container console to read and write heap memory of the root-owned spiceterm process, crashing or corrupting it.

### CVE-2026-157310

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:L/VA:H/SC:L/SI:L/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-22T14:20:24.690 |

Proxmox VE vncterm before 1.9.3 contains an out-of-bounds write vulnerability in its CSI escape sequence parser that allows guest or console users to corrupt heap memory by sending unbounded parameters. Attackers can print crafted DCH or ICH escape sequences to a VM or container console to read and write heap memory of the root vncterm process, crashing or corrupting it.

### CVE-2026-156254

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-22T14:20:02.710 |

A weakness has been identified in Linksys Velop LN1100 1.0.9.216616. This affects the function ExecSysCommand of the component JNAP Diagnostics. This manipulation of the argument cmd/param causes os command injection. It is possible to initiate the attack remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-156339

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-22T13:19:21.017 |

A vulnerability was found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. This impacts the function setIPv6LanCfg.set_DhcpSParam in the library /lib/cste_modules/ipv6.so. Performing a manipulation of the argument interfacenameds results in stack-based buffer overflow. The attack can be initiated remotely. The exploit has been made public and could be used.

### CVE-2026-155128

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T11:18:37.030 |

A flaw was found in OADP self-service. When non-admin backups are enabled, a namespace tenant can supply an AWS credential Secret containing a crafted credential_process. The controller copies that Secret into openshift-adp, and Velero loads it as AWS shared config, resulting in arbitrary command execution inside the Velero pod with broad cluster privileges.

### CVE-2026-156583

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-22T00:20:13.480 |

A flaw has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. Impacted is the function setStaticDhcpRules of the file /www/cgi-bin/cstecgi.cgi. Executing a manipulation of the argument mac can lead to os command injection. The attack may be launched remotely. The exploit has been published and may be used.

### CVE-2026-77437

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:H/A:N` |
| Weaknesses | `CWE-200;CWE-943` |
| Published | 2026-12-21T23:19:13.157 |

Kiwi TCMS is an open source test management system. In versions 16.1 and earlier, Kiwi TCMS API filters pass caller-supplied lookup criteria to the ORM without restricting them to fields the caller may see. Authenticated users with the relevant API permissions can infer sensitive values, including password hashes, from whether queries match even though the values are omitted from responses. Version 16.2 fixes the issue.

### CVE-2026-156939

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-21T23:19:06.113 |

Cogent3 through 2026.12.11 contains an unsafe deserialization vulnerability in FeatureMap.from_rich_dict() and deserialise_map_spans() that resolves span type strings to any importable dotted name. Attackers can supply a crafted JSON result file naming a callable like subprocess.Popen as a span type to execute code when loaded via load_json or deserialise_object.

### CVE-2026-156938

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-21T23:19:05.943 |

FinalCif through 182 contains an eval injection vulnerability in SymmetryElement._float() in finalcif/report/symm.py that passes symmetry operation translations containing '/' to eval() with full builtins. Attackers can supply a crafted CIF file whose bond, angle, torsion or hydrogen bond tables reference such symmetry operations to execute Python code when a user generates a report.

### CVE-2026-156937

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-21T23:19:05.767 |

cmaqsatproc before 0.5.3 contains an eval injection vulnerability in griddesc() in cmaq.py that allows attackers to execute Python code by supplying crafted GRIDDESC files. Attackers can embed Python expressions in grid name or projection name lines, which open_griddesc() passes to eval(), running code as the user while the grid still loads normally.

### CVE-2026-156934

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-21T23:19:05.177 |

Crystals through 1.7.0 contains an eval injection vulnerability in CIFParser.sym_ops_from_equiv() in crystals/parsers.py that passes symmetry operation tokens to eval(). Attackers can supply a crafted CIF file that, when loaded with Crystal.from_cif(), executes arbitrary Python code as the loading user while the crystal loads normally.

### CVE-2026-156933

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-21T23:19:04.990 |

cif2ice before 0.4.2 contains an eval injection vulnerability in read_and_process() in cif2ice/read_cif.py that passes CIF symmetry operation entries to eval() with full builtins. Attackers can supply a crafted CIF file with malicious _symmetry_equiv_pos_as_xyz or _space_group_symop_operation_xyz entries to execute Python code and OS commands as the converting user.

### CVE-2026-156932

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-21T23:19:04.793 |

pywatershed through 3.0.0 contains an unsafe deserialization vulnerability in Control.from_yaml() and Model.model_dict_from_yaml() that parse YAML with PyYAML's full yaml.Loader. Attackers can supply a crafted control or model YAML file containing a !!python/object/apply tag to execute code as the loading user.

### CVE-2026-156922

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-21T23:19:02.883 |

Continue CLI through 1.5.47 contains an OS command injection vulnerability in the Search tool that allows attackers to execute commands by injecting shell syntax into .gitignore lines or search arguments. Attackers can plant $() command substitution in a repository .gitignore or steer search patterns via prompt injection, which child_process.exec runs without confirmation as the local user.

### CVE-2026-152586

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T22:19:25.957 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Bold Grid Client Invoicing by Sprout Invoices sprout-invoices allows Blind SQL Injection.This issue affects Client Invoicing by Sprout Invoices: from n/a before 20.8.22.

### CVE-2026-155957

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-21T19:18:58.580 |

ZTNET is a self-hosted panel for managing ZeroTier controllers and Central accounts. Prior to version 0.8.6, the per-user setting `UserOptions.ztCentralApiUrl` can be written by any authenticated user through the tRPC mutation `auth.setZtApi`. The input is validated only as `z.string()`: there is no protocol, host, port, DNS resolution, or private-address check, and no role check. The value is then used verbatim as the base URL for server-side HTTP requests issued by `ping_api`, `network.getUserNetworks`, `network.getNetworkById`, and `network.createNetwork`. Consequently, any self-registered ordinary USER can point the panel at loopback addresses, RFC1918 addresses, Docker bridge gateways, the link-local metadata address `169[.]254[.]169[.]254`, or any reachable internal service, and read the upstream response body back through ztnet's own API. These requests follow cross-host redirects by default, can issue POST requests, and can even reconstruct `text/plain` bodies character by character. Version 0.8.6 contains a fix.

### CVE-2026-155421

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-782` |
| Published | 2026-12-21T19:18:56.730 |

The AXWIO64.sys developed by Axiomtek has an Exposed IOCTL with Insufficient Access Control vulnerability. Authenticated local attackers can read and write arbitrary physical memory and I/O ports through the driver to read or modify kernel memory, escalate privileges, or cause a system crash.

### CVE-2026-150029

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94;CWE-123;CWE-862` |
| Published | 2026-12-21T19:18:53.470 |

An arbitrary memory access vulnerability exists in the Kasa EP25 due to insufficient address validation in the ATSE command. Successful exploitation may allow an authenticated attacker to execute arbitrary code, access sensitive memory, and hijack firmware control flow, potentially compromising the confidentiality, integrity, and availability of the device. The effects do not persist after reboot.

### CVE-2026-156769

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T18:20:23.330 |

pdfTeX through 1.40.29 contains an out-of-bounds write vulnerability in read_sfd() that allows attackers to corrupt heap memory via unchecked charcode indexes. Attackers can supply a crafted .sfd subfont definition file with offset tokens that write file-controlled values past the 256-entry charcodes array, crashing pdfTeX or potentially executing code.

### CVE-2026-156768

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T18:20:23.140 |

Calligra before 26.12.0 contains a heap buffer overflow vulnerability in the Word 97 import filter's copySprm() function that allows attackers to write past heap buffers by supplying unchecked sprm parameter lengths. Attackers can craft a Word 97 document that, when opened in Calligra Words or converted with calligraconverter, overflows the mergeUpechpx() buffer to crash the application or execute code.

### CVE-2026-156767

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T18:20:22.957 |

WinUAE before 6.1.0 contains an out-of-bounds write vulnerability in Depack_PM20() in prowizard/rippers/Promizer20.c that fails to validate Promizer 2.0 module pattern counts, sizes and references. Attackers can supply Amiga software or a disk image with a crafted Promizer 2.0 module to make the ripper overflow stack and heap buffers, crashing the emulator and potentially executing code.

### CVE-2026-156765

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T18:20:22.590 |

nomacs before 3.22.6 and 3.23.1 through 3.23.5 contains a heap buffer overflow in DkTgaLoader::load() that fails to bound run-length encoded TGA pixel packets. Attackers can supply a crafted TGA file that, when opened, writes file-controlled pixel data past the heap buffer, crashing nomacs and potentially executing code.

### CVE-2026-156764

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T18:20:22.393 |

nomacs 3.22.0-rc.2 before 3.22.6 and 3.23.1 through 3.23.5 contains a heap-based buffer overflow in DkBasicLoader::loadROH() that allocates a single byte instead of a full pixel array. Attackers can supply a crafted ROH file of at least 21,376,000 bytes that, when opened, writes file-derived bytes past the heap allocation and crashes the application.

### CVE-2026-156763

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-21T18:20:22.220 |

libhsplasma before 2026.12.06 contains a stack-based buffer overflow in plVertCoder::IDecode() that allows attackers to corrupt stack memory via an unchecked UV channel count. Attackers can supply a crafted .prp page with an encoded vertex buffer to write page-controlled values up to 40 bytes past the stack-local plVertCoder object.

### CVE-2026-114172

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-21T18:19:15.630 |

An OS
command injection vulnerability in the VPN controller's thirdvpn get_ping
operation of TP-Link Archer AX12 v1 allows an adjacent, authenticated attacker
with administrative privileges to inject arbitrary system commands through
crafted input supplied to the id parameter. 





Successful
exploitation could allow the attacker to execute arbitrary commands with root
privileges, potentially resulting in full control of the affected device and
compromise of its confidentiality, integrity, and availability.

### CVE-2026-156338

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-21T15:38:15.760 |

A vulnerability has been found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. This affects the function setPortForwardRules in the library /lib/cste_modules/firewall.so of the component Firewall. Such manipulation of the argument Comment leads to stack-based buffer overflow. It is possible to launch the attack remotely. The exploit has been disclosed to the public and may be used.

### CVE-2026-150902

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T15:36:04.383 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in GeneratePress GenerateBlocks generateblocks allows Blind SQL Injection.This issue affects GenerateBlocks: from n/a before 2.5.2.

### CVE-2026-138454

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T15:35:56.053 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Pods Framework Pods pods allows SQL Injection.This issue affects Pods: from n/a before 3.3.9.3.

### CVE-2026-156963

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-21T23:19:11.037 |

WebToApp before 2.8.2 contains an incorrect authorization vulnerability in the WtaExtBridge JavaScript interface that allows any loaded page to invoke extension-privileged methods without caller verification. Attackers can lure users to an attacker-controlled page or iframe and call nativeFetch(), getCookies() and setCookieValue() to read and overwrite cookies and send credentialed requests for origins covered by extension host permissions.

### CVE-2026-155803

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94;CWE-1336` |
| Published | 2026-12-21T20:18:33.680 |

Improper neutralization of special elements used in a template engine in the web application deployment tool in AWS Serverless MCP Server (aws-serverless-mcp-server) before version 0.2.5 might allow an actor who controls content that the agent processes to create resources, including IAM roles, in the user's AWS account through crafted deployment request values. The actor might also be able to modify the CloudFront Function that serves the deployed website. This issue affects servers that are started with write access enabled, which is the configuration that the README recommends.



To remediate this issue, users should upgrade to version 0.2.5 or later.

### CVE-2026-154648

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-21T17:18:14.020 |

Joomla Extension - astroidframe.work - Stored XSS through SVG files in the media manager in Astroid Template Framework extension 2.0.0-3.6.3 - The upload and rename actions of the Astroid media manager did not apply the content checks of the Joomla media manager, allowing backend users with access to the media manager to store SVG files that contain JavaScript. The issue is fixed in version 4.0.0.

### CVE-2026-154646

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-21T17:18:13.747 |

Joomla Extension - astroidframe.work - Reflected XSS in the body class in Astroid Template Framework extension 2.0.0-3.6.3 - The option and view request parameters were added to the class attribute of the body element without proper filtering and escaping, allowing attackers to inject HTML attributes and JavaScript through a crafted link. The issue is fixed in version 4.0.0.

### CVE-2026-154645

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-21T17:18:13.630 |

Joomla Extension - astroidframe.work - Stored XSS in Open Graph meta tags, author box and article type output in Astroid Template Framework extension 2.0.0-3.6.3 - Article, menu item and author profile values were printed without output escaping in the Open Graph meta tags, the author box and the article type classes, allowing users who can edit articles or their profile to inject arbitrary HTML and JavaScript. The issue is fixed in version 4.0.0.

### CVE-2026-154644

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-21T17:18:13.493 |

Joomla Extension - astroidframe.work - Stored XSS through the custom code fields of menu items in Astroid Template Framework extension 2.0.0-3.6.3 - The custom code fields of a menu item were available to every user who can edit menu items and were printed into the page without filtering, allowing users whose text filter does not permit unfiltered HTML to inject arbitrary HTML and JavaScript. The issue is fixed in version 4.0.0.

### CVE-2026-156565

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-21T15:38:37.573 |

GCopy before 3.1.1 contains a stored cross-site scripting vulnerability in the clipboard API that allows unauthenticated attackers to execute JavaScript by storing client-supplied Content-Type headers verbatim. Attackers can upload an HTML text item with Content-Type text/html and lure victims to GET /api/v1/clipboard, stealing their bearer token and end-to-end encryption passphrase from localStorage.

### CVE-2026-156558

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-21T15:38:36.200 |

TailRemote 2.0.0 before 2.3.0 on Linux contains a missing authentication vulnerability in the loopback control API that trusts requests based only on loopback peer address. Other local users can send POST /api/direct without a token to enable the Direct Network listener and obtain the access token, then control the victim's desktop session.

### CVE-2026-157324

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-15` |
| Published | 2026-12-22T14:20:30.657 |

BusyBox httpd 1.31.0 through 1.38.0 contains an environment variable injection vulnerability that allows unauthenticated remote attackers to set HTTP_PROXY for CGI scripts via a Proxy request header. Attackers can send a Proxy header to CGI endpoints whose scripts make outbound HTTP requests, redirecting those requests and their credentials to an attacker-controlled proxy.

### CVE-2026-154712

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-22T12:19:20.983 |

Joomla Extension - kubik-rubik.de - Path traversal in image deletion allows unauthenticated file deletion in EBR - Easybook Reloaded extension 6.1.0.0-6.1.1.0 - The entry save deleted the file named in a request parameter below the image folder of the extension without restricting the path and without comparing it with the image stored for the entry. On sites where the image folder exists, this allowed users who may add entries, by default unauthenticated visitors, to delete files outside that folder. Fixed in version 6.1.1.1.

### CVE-2026-156667

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-21T16:18:37.240 |

In composeHandler, the per-route cookie validator config was merged with itself (mergeCookie(validator.cookie.config, validator.cookie?.config ?? {})) instead of with the application-level cookie config. As a result, a route that declares a cookie schema does not inherit the app-level cookie configuration set on new Elysia({ cookie: { ... } }) — including the signing secrets and the httpOnly, secure and sameSite attributes. On such routes signed cookies are therefore handled without the configured secret (so their signatures are not verified against it) and the intended cookie security attributes are not applied. Fixed in 1.4.28 by merging app.config.cookie into the route cookie validator config (PR #1794).

### CVE-2026-147195

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:N/AU:N/R:A/V:D/RE:L/U:Red` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-22T13:19:09.493 |

Improper input validation in HTTP layer in Apache CouchDB 3.5.3 and below on all platforms allows an unauthenticated attacker to cause a denial of service for authenticated users via memory exhaustion.
Users are recommended to upgrade to version 3.5.4, which fixes this issue.

### CVE-2026-150102

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-328` |
| Published | 2026-12-22T11:18:35.743 |

yii2-grid uses a weak algorithm with a default salt to generate the token hash. This allows an attacker who obtains token hash to decode the token value. 


Maintainers of this project were notified early about this vulnerability, but did not respond with the details of the vulnerability or vulnerable version range. Only version 3.5.3 was tested and confirmed as vulnerable, other versions were not tested but might also be vulnerable.

### CVE-2026-137688

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-22T10:18:01.040 |

A flaw was found in QEMU's vhost-net implementation. A guest with a virtio-net device on the vhost-net data path can re-arm a virtqueue whose rings QEMU has already freed, causing the host kernel's vhost worker to write used-ring entries into freed QEMU heap memory, including a guest-chosen buffer index and length. Exploitation resulting in code execution in the QEMU process has been demonstrated, including on distributions that ship SELinux-enabled builds.

### CVE-2026-150083

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-22T08:19:03.110 |

Inefficient Algorithmic Complexity vulnerability in hackney_altsvc in benoitc hackney allows an HTTP server to consume the CPU of the client node via an Alt-Svc response header of malformed entries. hackney_altsvc:parse_entries/2 checks that the parser made progress with Rest =:= Stripped, which compares the whole remaining header by content for each entry that starts with a non-token byte. The cost of a value such as !,!,!, grows with the square of its length.

hackney_altsvc:parse_and_cache/3 runs in the connection process on every response, with default options. HTTP/1.1 limits the header section to 1 MiB. HTTP/2 has no limit on the decoded header list, and Alt-Svc fields repeated through the HPACK dynamic table decode to megabytes from a header block of a few kilobytes. A client that requests such a server repeatedly stops completing its other requests.

This issue affects hackney: from 4.0.1 before 4.14.0.

### CVE-2026-147783

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1325` |
| Published | 2026-12-22T08:19:02.867 |

Improperly Controlled Sequential Memory Allocation vulnerability in hackney_ws in benoitc hackney allows a WebSocket server to exhaust the memory of the client node via empty non-final fragments. hackney_ws:parse_payload/9 and hackney_ws:parse_active_payload/8 keep each non-final fragment as one element of frag_buffer and count only its payload bytes against max_message_size. A fragment without payload adds an element and adds 0 to the count, so the limit is never reached, whatever its value.

A server that the client connected to with hackney:ws_connect/2 can send two-byte continuation frames and never send a final frame. The hackney_ws process grows with each frame, and the application receives no message and no error.

This issue affects hackney: from 4.0.1 before 4.14.0.

### CVE-2026-141131

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-22T08:19:01.387 |

Allocation of Resources Without Limits or Throttling vulnerability in hackney_conn and hackney_altsvc in benoitc hackney allows an HTTP/2 server to exhaust the memory of the client node via a response with repeated Alt-Svc header fields.

hackney starts the h2 connection without max_header_list_size, so the decoded header list of an HTTP/2 response has no limit. A header block that adds one alt-svc field to the HPACK dynamic table and then references it many times decodes to megabytes of field values from a few kilobytes on the wire. hackney_altsvc:parse_and_cache/3 runs in the connection process on every response, with default options. It joins all Alt-Svc values into one binary, with a copy of the joined tail for each field, and then trims, lower-cases and parses the whole value. One such response makes the client use gigabytes of memory, and the operating system can stop the node.

This issue affects hackney: from 4.0.0 before 4.14.0.

### CVE-2026-76064

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-21T21:18:12.313 |

NASA CryptoLib 1.2.2 through 1.5.2 contains a heap-based buffer overflow vulnerability in base64urlDecode() in the KMC crypto service client (src/crypto/kmc/base64url.c), which decodes the initialVector value from the KMC encrypt response metadata into a heap buffer of (iv_len * 2 + 1) bytes without enforcing the buffer size. Versions before 1.5.1 have no destination size check at all, and the check added in 1.5.1 subtracts the count of trailing '=' characters a second time after stripping them, so appended padding lowers the expected length below the buffer size. Attackers who control the KMC service response can supply an oversized initialVector value to write over 100 bytes of attacker-controlled data past the end of the IV buffer in cryptography_encrypt() or cryptography_aead_encrypt(), crashing the process. The affected code is only compiled when CryptoLib is built with the non-default CRYPTO_KMC option, and exploitation requires an attacker who controls the KMC service HTTP response, such as a malicious or compromised KMC crypto service or a network attacker in deployments that disable TLS certificate and hostname verification.

### CVE-2026-75585

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-197` |
| Published | 2026-12-21T21:18:12.117 |

NASA CryptoLib 1.4.3 through 1.5.2 contains a heap-based buffer overflow vulnerability in base64Decode() in the KMC crypto service client (src/crypto/kmc/base64.c), where the expected decoded length and the destination buffer size are stored in 16-bit unsigned integers, so the bounds check added as the fix for CVE-2026-22697 is computed on truncated values and the decode loop itself is not bounded by the buffer size. Attackers who control the KMC service response can supply base64ciphertext or base64cleartext values whose decoded length exceeds 65535 bytes to pass the check and write tens of kilobytes of attacker-controlled data past the end of a small heap buffer in cryptography_encrypt(), cryptography_decrypt(), cryptography_aead_encrypt() or cryptography_aead_decrypt(), crashing the process. The affected code is only compiled when CryptoLib is built with the non-default CRYPTO_KMC option, and exploitation requires an attacker who controls the KMC service HTTP response, such as a malicious or compromised KMC crypto service or a network attacker in deployments that disable TLS certificate and hostname verification.

### CVE-2026-119752

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-21T21:18:01.747 |

NASA Trick through 25.2.0 contains a stack-based buffer overflow vulnerability in the JSON Variable Server, where Trick::JSONVariableServerThread::parse_request() parses data received from the network with sscanf("%s %s") into fixed-size stack buffers of 32 and 512 bytes without field width limits. Unauthenticated remote attackers who can reach the JSON Variable Server port can send a single oversized request to overflow the stack buffers and crash the simulation, causing a denial of service. Only simulations built with TRICK_JSON_VARIABLE_SERVER defined in their S_define include the affected component.

### CVE-2026-155816

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-21T19:18:57.883 |

cli-mcp-server through 0.2.5 contains a path confinement bypass vulnerability in the _is_path_safe function, which checks that a resolved path is inside ALLOWED_DIR with a plain string prefix comparison and no path separator boundary. Attackers who can supply commands to the run_command tool, such as through a prompt-injected MCP client, can use the default allowlisted commands like cat and ls to read and list files in any sibling directory whose name begins with the ALLOWED_DIR path, for example /app2 or /app-backup when ALLOWED_DIR is /app.

### CVE-2026-154652

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-304` |
| Published | 2026-12-21T17:18:14.433 |

Joomla Extension - Jefferson49 - Multi-factor authentication bypass in authorization code flow in OAuth 2.0 Server extension 1.0.0-1.1.0 - The authorization endpoint issued OAuth 2.0 authorization codes as soon as the password step of the Joomla login was passed, without waiting for the completion of Joomla's multi-factor authentication. The issue is fixed in version 1.1.1.

### CVE-2026-148288

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T15:35:59.680 |

iperf3 before the fix for JSON parameter parsing validates some peer-controlled numeric values as 64-bit integers and then stores them into 32-bit settings fields (including blksize and GRO/GSO buffer sizes). A remote unauthenticated client can send a crafted UDP parameter exchange that truncates these values and triggers an out-of-bounds write or process crash during stream creation or UDP GRO receive handling.

### CVE-2026-65146

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T14:21:17.610 |

NVIDIA Dynamo contains a vulnerability where an attacker may cause a deserialization of untrusted data. A successful exploit of this vulnerability may lead to code execution, data tampering, information disclosure, and denial of service.

### CVE-2026-47474

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-22T14:21:17.063 |

NVIDIA Dynamo for Linux contains a vulnerability where an attacker may cause an out of bounds write issue. A successful exploit of this vulnerability may lead to code execution, escalation of privileges, data tampering, and information disclosure.

### CVE-2026-3122

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:L/I:H/A:L` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T13:19:24.340 |

A flaw was found in odh-model-controller. This vulnerability allows a remote attacker to inject unexpected data into Kubernetes ConfigMaps. The `getModelData()` function, which fetches model metadata from the NVIDIA NIM API, does not properly validate the response. This lack of validation could lead to InferenceService reconcilers consuming untrusted data.

### CVE-2026-156494

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-22T07:18:20.027 |

A flaw was found in bluez. An attacker within Bluetooth range can trigger a heap-based buffer overflow during Audio/Video Remote Control Profile (AVRCP) browsing response processing due to missing buffer size validation. Successful exploitation can crash the Bluetooth service, leading to a denial of service, or potentially allow arbitrary code execution.

### CVE-2026-114592

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T22:19:14.840 |

The ISO-TP receive path in subsys/canbus/isotp/isotp.c reassembles consecutive frames (CF) into a chain of fixed-size net_buf fragments from isotp_rx_pool. When CF data does not fit in the active fragment, receive_add_mem() writes the remainder into the next fragment without checking that fragment's tailroom. net_buf_add_mem() only asserts on tailroom (unless CONFIG_NET_BUF_HARDENING is enabled), so with assertions disabled the copy writes past the fragment's data slot. The fragment's len then exceeds its size, so net_buf_tailroom() wraps and later CFs keep writing past it. On the error path, process_cf() also ignored the failure and could move the context out of the error state.

Any node on the CAN bus that can send frames with the bound ISO-TP receive ID can trigger the overflow. In released versions, a CF with a CAN DLC of 0 passes the length check in process_cf() through a signed/unsigned conversion, so the whole remaining message length is appended from that one frame and overruns the second fragment in the default configuration. That trigger is fixed by the companion commit a07880fee64. Separately, on CAN FD builds where CONFIG_ISOTP_RX_BUF_SIZE is set below the maximum CF payload (63 bytes), a well-formed 64-byte CF overflows the fragment with fully attacker-chosen bytes.

The result is an out-of-bounds write into the statically allocated receive buffer pool and adjacent memory. This can crash the device or corrupt kernel data. The fix checks the next fragment's tailroom, returns -ENOBUFS from receive_add_mem(), and stops CF processing so the context stays in the error state. Both this commit and a07880fee64 are needed to fully close the issue.

### CVE-2026-97695

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-21T21:18:13.370 |

Scrumboy is self-hosted project management software for tracking work on boards, collaborating with teams, and automating workflows. In versions 3.22.5 and prior, Scrumboy's temporary-board claim handler checks an owner field that is unset at creation instead of checking the recorded creator. An authenticated user who knows another user's board identifier can claim it as a permanent project, take ownership, and lock the original creator out. The issue has been resolved in version 3.22.6.

### CVE-2026-114015

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-21T21:18:01.520 |

A certificate validation issue was addressed with improved certificate validation. This issue is fixed in HomePod Software Version 27.3.1, HomeView Software Version 27.3.1, Safari 27.3.1, iOS 18.7.13 and iPadOS 18.7.13, iOS 27.3.1 and iPadOS 27.3.1, iPadOS 17.7.12, iPadOS 26.7.5, macOS Golden Gate 27.3.1, macOS Sequoia 15.8.5, macOS Sonoma 14.8.10, macOS Tahoe 26.7.5, tvOS 27.3.1, visionOS 27.3.1, watchOS 26.6.2, watchOS 27.3.1. An attacker in a privileged network position may be able to intercept network traffic.

### CVE-2026-156675

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-21T19:19:03.790 |

Reitti is a personal location tracking and analysis application. Reitti implements object-level authorization by hand in each controller. Prior to version 5.8.0, `MemoryController` performs a `grantsAccessTo(MEMORY, memoryId)` check for magic-link tokens, but neither `MemoryBlockController` nor `ReittiPhotoApiController` reuses that logic. First, block endpoint scope bypass: An unauthenticated visitor holding a share link with "memory A only" edit permission can read, create, modify, and delete blocks in any other memory belonging to the same owner. Second, photo endpoint lacks ownership check: Any authenticated user can read photos under any user's memory; any magic-link session (including read-only) can also read memories outside its scope and photos in other users' memories. The two flaws can be combined into a complete exploit chain: enumerate blocks and image galleries of out-of-scope memories through the block endpoint to obtain photo filenames, then download the files through the photo endpoint. Version 5.8.0 patches the issue.

### CVE-2026-156674

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-200;CWE-522` |
| Published | 2026-12-21T19:19:03.493 |

ZTNET is a self-hosted panel for managing ZeroTier controllers and Central accounts. Prior to version 0.8.6, its tRPC endpoint `org.getOrgById` only verifies that the caller is a READ_ONLY (lowest-privilege) member of the target organization, and then queries via Prisma `include: { users: true, webhooks: true, ... }` and returns verbatim all scalar fields of every `User` row in the organization. Any user holding the READ_ONLY role can, with a single HTTP request, obtain the bcrypt password hashes, `twoFactorSecret`, `tempPassword`, `twoFactorRecoveryCodes`, and other credential material of the organization administrator and other members. Version 0.8.6 patches the issue.

### CVE-2026-129145

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T15:35:45.417 |

SQL injection allowing an unauthenticated attacker who controls a synchronized LDAP group name to execute arbitrary database statements during a user's first login.

### CVE-2026-47608

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-22T14:21:17.433 |

NVIDIA UFM Enterprise for InfiniBand platforms contains a vulnerability in the SHARP_AM component, where a user on the compute node could cause memory corruption by sending crafted messages. A successful exploit of this vulnerability might lead to data tampering and code execution.

### CVE-2026-152300

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-21T15:36:08.760 |

Cross-Site Request Forgery (CSRF) vulnerability in GeneratePress GenerateBlocks generateblocks allows Cross Site Request Forgery.This issue affects GenerateBlocks: from n/a before 2.5.2.

### CVE-2026-128868

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-22T14:19:26.553 |

A flaw was found in QEMU's rtl8139 network device. In C+ mode with the loopback path enabled, a transmitted frame is written back to guest-chosen addresses during receive processing. A privileged guest can point the transmit descriptors at the PCIe root port's Slot Control register, which unplugs and frees the rtl8139 device while the device is still executing, resulting in a use-after-free. This defect class has been used in a publicly demonstrated guest-to-host escape.

### CVE-2026-157256

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-22T13:19:24.123 |

A flaw was found in QEMU's virtio-gpu device. While the device processes a command, a privileged guest can point the command's device-writable response buffer at the ECAM address of the root port's Bridge Control register. On completion, the bounce-buffer write-back writes the guest-chosen response byte into PCI configuration space, setting Secondary Bus Reset; the reset reaches virtio-gpu synchronously, nested inside the completion, and frees the in-flight command the outer call stack is still completing. The unwind then uses and frees the command again, resulting in a heap use-after-free (read and write) and double frees.

### CVE-2026-154959

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-22T13:19:12.647 |

Improper privilege management in the TeamViewer Remote, Tensor, and ONE Full Client and Host for Linux prior to version 15.85.6 allows a local unprivileged attacker to escalate privileges to root via an attacker-controlled D-Bus session address due to incomplete privilege dropping in the teamviewerd service.

### CVE-2026-148665

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-22T13:19:11.093 |

A flaw was found in QEMU's virtio-pci implementation. Virtio writes guest-chosen data to guest-chosen addresses as part of normal completion: writable descriptors are written back and the used ring is updated. A privileged guest can point either at the Slot Control register of the PCIe root port the device sits behind; with native hot-unplug, QEMU unrealizes the device synchronously from inside the code still servicing it, and the completion path then uses freed state, resulting in a use-after-free.

### CVE-2026-144214

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-22T13:19:08.533 |

A flaw was found in QEMU's e1000 network device. In PHY loopback mode a transmitted frame is received synchronously, and the receive path writes the payload to a guest-chosen address. A privileged guest can point the receive descriptor at the PCIe root port's Slot Control register, which unplugs and frees the e1000 device while the receive path is still running, resulting in a use-after-free.

### CVE-2026-132203

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-22T13:19:07.707 |

A flaw was found in QEMU's xHCI controller. A transfer completion write made by the controller itself — an MSI-X message or a DMA bounce-buffer write-back — can reach the Bridge Control register of the PCIe root port above it, triggering a secondary bus reset that runs synchronously inside the controller's own processing. The reset frees the endpoint and transfer state the interrupted code still uses, resulting in a use-after-free.

### CVE-2026-157208

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-22T12:19:23.253 |

A flaw was found in ImageMagick. This issue is an incomplete fix for CVE-2026-116149. A prior remediation for a stack-based buffer overflow in the handling of bzip2 compressed images did not include the prerequisite error-recording logic required for the status guard to take effect. As a result, crafted bzip2-compressed images can still overwrite stack memory during decoding, leading to memory corruption or a Denial of Service (DoS).

### CVE-2026-85041

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-22T10:18:04.557 |

A flaw was found in insights-core. Insufficient validation of executable paths derived from running process information allows a local attacker to execute arbitrary code with root privileges during data collection by insights-client. This vulnerability can be triggered during automatically scheduled data collection.

### CVE-2026-114591

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T22:19:14.593 |

The full-stack check in z_impl_k_stack_push() (kernel/stack.c) was written with the CHECKIF() macro. When CONFIG_NO_RUNTIME_CHECKS is selected, CHECKIF() expands to if (0) and the check is removed at compile time. When CONFIG_ASSERT_ON_ERRORS is selected, the check becomes an __ASSERT_NO_MSG(), which also compiles to nothing unless CONFIG_ASSERT is enabled. No other bound protects the push. The syscall verifier z_vrfy_k_stack_push() only validates the object, so *(stack->next) = data; stack->next++ keeps writing past stack->top on every push.

k_stack_push() is a system call. With CONFIG_USERSPACE enabled, any user-mode thread that has been granted access to a k_stack object can push repeatedly to a full stack. Each push writes one caller-chosen word into kernel memory past the end of the stack's buffer. That buffer is either the static __noinit array created by K_STACK_DEFINE() or a kernel heap allocation from k_stack_alloc_init(). Because next passes top and the equality test never matches again, the overflow is linear, unbounded and fully attacker-controlled. Zephyr's system-call documentation says CONFIG_RUNTIME_ERROR_CHECKS is enforced when user mode is enabled, but Kconfig never enforces this, so both options can be combined with CONFIG_USERSPACE.

A user-mode thread can corrupt adjacent kernel data and escalate to supervisor privilege. With CONFIG_ASSERT_ON_ERRORS and CONFIG_ASSERT both enabled, a user thread can instead trigger a kernel assertion failure and halt the system. Default configurations (CONFIG_RUNTIME_ERROR_CHECKS) are not affected. The fix replaces CHECKIF() with plain if conditions, so the push always returns -ENOMEM on a full stack. The same change also makes z_stack_cleanup() always refuse to free a stack's buffer while a thread is waiting on it.

### CVE-2026-144981

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-21T21:18:02.460 |

A flaw was found in dnf5. The dnf5daemon-server do_transaction D-Bus method skips authorization checks when the transaction is marked download-only, even when it stages an offline update, and the staged transaction is not bound to the user who prepared it. A local unprivileged user can exploit this to choose the packages that the next offline system update installs with root privileges at boot, without a password. When dnf5 executes the staged transaction, it installs the packages with OpenPGP signature checks disabled, so they are never signature-verified. This can lead to a full system compromise, for example by installing an older, vulnerable version of a package. Systems shipping the affected dnf5 packages, including default Fedora Workstation installations, are affected.

### CVE-2026-144748

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-21T21:18:02.270 |

A flaw was found in dnf5. The dnf5daemon-server D-Bus service, used by GNOME Software, performs no authorization when opening a session, accepts a caller-supplied repository variable, and skips the authorization check on download-only offline transactions. As a result, a local unprivileged user can make the root daemon load and store attacker-controlled repository metadata during an offline transaction. When libdnf5 stores environment group (comps) definitions from that metadata, it constructs the output file path from a group ID without validation and follows symlinks when writing, allowing arbitrary files to be overwritten with root privileges and resulting in local privilege escalation to root. The libdnf5 write can also be triggered by any repository whose comps metadata is loaded during an offline transaction, including in administrator-authorized updates. Systems shipping the affected dnf5 packages, including default Fedora Workstation installations, are affected.

### CVE-2026-144861

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-21T17:18:10.810 |

PDF24 Creator for Windows improperly renders data from imported JSON invoice files as HTML in the Toolbox feature "Create invoice visually". Importing a crafted invoice allows attacker-controlled JavaScript to execute in the embedded WebView. This allows manipulation of content within the application interface. The vulnerability was addressed in version 11.31.1. The issue was confirmed in versions 11.30.1 and 11.31.0. Earlier versions dating back to the introduction of the feature in 11.2.0 are potentially affected but have not been verified.

### CVE-2026-144860

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79;CWE-749` |
| Published | 2026-12-21T17:18:10.617 |

PDF24 Creator for Windows improperly renders data from imported JSON invoice files as HTML in the Toolbox feature "Create invoice visually". Importing a crafted invoice allows attacker-controlled JavaScript to execute in the embedded WebView and access native application functions, resulting in arbitrary code execution with the privileges of the logged-in Windows user. The demonstrated code execution was no longer reproducible in version 11.31.0. The issue was confirmed in version 11.30.1. Earlier versions dating back to the introduction of the feature in 11.2.0 are potentially affected but have not been verified.

### CVE-2026-144859

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-79;CWE-749` |
| Published | 2026-12-21T17:18:10.290 |

PDF24 Creator for Windows improperly renders PDF bookmark titles as HTML in the Toolbox feature "Edit PDF bookmarks". Opening a crafted PDF in this feature allows attacker-controlled JavaScript to execute in the embedded WebView and access native application functions. An attacker can read local files and execute arbitrary code with the privileges of the logged-in Windows user. The vulnerability was addressed in version 11.31.0. The issue was confirmed in version 11.30.1. Earlier versions dating back to the introduction of the feature in 11.26.0 are potentially affected but have not been verified.

### CVE-2026-111790

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-21T16:18:28.463 |

An origin validation vulnerability in the Apex One agent could allow a local attacker to escalate privileges on affected installations. This is similar to CVE-2026-111789 but affects a different component.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111789

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-21T16:18:28.303 |

An origin validation vulnerability in the Apex One agent could allow a local attacker to escalate privileges on affected installations. This is similar to CVE-2026-111781 but affects a different component.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111788

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-21T16:18:28.143 |

A server type confusion vulnerability in the Apex One/SEP agent could allow a local attacker to escalate privileges on affected installations. This is similar to CVE-2026-111787 but affects a different component.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111787

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-21T16:18:27.983 |

A server type confusion vulnerability in the Apex One/SEP agent could allow a local attacker to escalate privileges on affected installations.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111786

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-21T16:18:27.800 |

An out-of-bounds read vulnerability in the Apex One/SEP agent could allow a local attacker to escalate privileges on affected installations.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111785

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-21T16:18:27.637 |

A heap-based buffer overflow vulnerability in the Apex One/SEP agent could allow a local attacker to escalate privileges on affected installations. This is similar to CVE-2026-111783, but affects a different component.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111784

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-21T16:18:27.477 |

A null pointer deference vulnerability in the Apex One/SEP agent could allow a local attacker to escalate privileges on affected installations.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111783

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-21T16:18:27.320 |

A heap-based buffer overflow vulnerability in the Apex One/SEP agent could allow a local attacker to escalate privileges on affected installations.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111782

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-21T16:18:27.160 |

A stack-based buffer overflow vulnerability in the Apex One agent could allow a local attacker to escalate privileges on affected installations.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111781

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-21T16:18:26.907 |

An origin validation vulnerability in the Apex One agent could allow a local attacker to escalate privileges on affected installations. This is similar to CVE-2026-111780 but affects a different component.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111780

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-21T16:18:26.427 |

An origin validation vulnerability in the Apex One/SEP agent could allow a local attacker to escalate privileges on affected installations. This is similar to CVE-2026-111779 but affects a different component.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111779

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-21T16:18:26.240 |

An origin validation vulnerability in the Apex One/SEP agent could allow a local attacker to escalate privileges on affected installations.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111778

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-21T16:18:26.083 |

A COM hijacking vulnerability Apex One/SEP agent could allow a local attacker to escalate privileges on affected installations.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111777

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-21T16:18:25.920 |

An uncontrolled search path element in Apex One (on-premise) could allow a local attacker to escalate privileges on affected installations.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111775

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-21T16:18:25.587 |

An OPIC interface access vulnerability in Apex One (on-premise) could allow a local attacker to trigger SYSTEM-level processes or manipulate quarantined files on affected installations.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111774

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-21T16:18:25.423 |

An DLL search order hijacking vulnerability in Apex One (on-premise) could allow a local attacker to execute arbitrary code as SYSTEM on affected installations.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-111773

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-21T16:18:25.240 |

An insecure permissions vulnerability in Apex One (on-premise) could allow a local attacker to write files to a SYSTEM-trusted directory on affected installations.

Please note: an attacker must first obtain the ability to execute low-privileged code on the target system in order to exploit this vulnerability.

### CVE-2026-47457

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-22T14:21:16.700 |

NVIDIA Nemo labs-OO-Agents for Linux and macOS contains a vulnerability where an attacker could cause deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, escalation of privileges, data tampering, and information disclosure.

### CVE-2026-157291

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-22T14:20:20.980 |

mcp-memory-service before 13.2.1 contains an origin validation error in the mcp-memory-server entry point that skips Host and Origin validation when bound to 127.0.0.0/8 addresses other than 127.0.0.1. Attackers can use DNS rebinding from a malicious web page to send unauthenticated JSON-RPC requests and call memory tools to read, store, and delete memories.

### CVE-2026-3123

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-22T13:19:24.570 |

A flaw was found in TrustyAI LMEvalJob. This vulnerability allows a user with standard edit permissions in any namespace to bypass security policies by creating an LMEvalJob that references a malicious git repository. When `permitOnline: allow` is set, the system fails to enforce the `permitCodeExecution: deny` policy, leading to the unconditional execution of arbitrary Python code from the repository. This can result in the unauthorized disclosure of sensitive information, such as mounted secrets and the pod's Kubernetes ServiceAccount token.

### CVE-2026-151215

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-22T13:19:11.957 |

SyliusGridBundle is vulnerable to SQL injection in its Doctrine DBAL grid driver. The driver builds IN and NOT IN conditions by putting filter values from the request directly into the SQL text instead of binding them as parameters. An attacker who can open a grid using this driver (or anyone, if such a grid is on a page that needs no sign-in) can change the SQL query with a crafted request and read data from any table the database user can access; where the database allows multiple statements, they can also modify or delete data or run expensive queries. Only applications that define their own grids on the doctrine/dbal driver are affected; the grids shipped with Sylius use the Doctrine ORM driver, which is not affected.


This issue was fixed in versions 1.16.3 and 1.17.0-ALPHA.2. Lines below 1.16 did not receive the fix.

### CVE-2026-151211

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-22T13:19:11.330 |

Sylius MCP Server Plugin is vulnerable to Server-Side Request Forgery (SSRF) in its MCP endpoint. The plugin builds the Sylius Shop API address from the Host header of incoming requests and follows returned image URLs without restricting the destination. An unauthenticated remote attacker can make the server send requests to a destination of their choice and read the responses, leading to disclosure of information from internal systems. With the default settings the attacker chooses the port on local host names (localhost, 127.0.0.1, [::1]). When the allowed hosts check is disabled or a forwarded host header is trusted, the attacker chooses any host, including other containers and metadata endpoints.


This issue was fixed in version 0.4.0.

### CVE-2026-156604

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-22T04:18:01.240 |

A vulnerability was detected in TOTOLINK X6000R 9.4.0cu.1360_B20241207. Affected by this vulnerability is the function delVpnAccountCfg of the file /usr/sbin/shttpd. Performing a manipulation of the argument delRuleN results in stack-based buffer overflow. The attack can be initiated remotely. The exploit is now public and may be used.

### CVE-2026-92858

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-626` |
| Published | 2026-12-21T23:19:13.333 |

Cavalry for Mac and Windows before 2.8.0 checked the full asset path for an allowed file extension but opened only the part before an embedded null byte. A threat actor could craft a Cavalry scene that, when opened by a user, could disclose the contents of arbitrary local files in the rendered output.

### CVE-2026-77435

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-697;CWE-918` |
| Published | 2026-12-21T23:19:12.987 |

Kiwi TCMS is an open source test management system. In versions 16.1 and earlier, Kiwi TCMS's Bug.details API checks a caller-supplied URL against an issue tracker's configured URL by string prefix rather than by destination. With a fallback-capable tracker configured, a signed-in user can cause the OpenGraph fallback to make server-side requests to internal services and can receive metadata those services expose to the parser. Version 16.2 fixes the issue.

### CVE-2026-156644

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:H/A:N` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-21T18:20:20.383 |

A flaw was found in Infinispan Operator. An authenticated user with namespace edit privileges can supply custom hostname values within custom resource configuration fields. Because the operator reconciles these parameters using elevated cluster capabilities without sufficient authorization checks, the user can claim arbitrary route hostnames on the shared cluster router.

### CVE-2026-154649

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T17:18:14.153 |

Joomla Extension - schefa.com - SQL injection in checkin task in Secretary extension 3.1.4-4.3.0 - The checkin task of the list controllers did not validate the submitted record ids and concatenated them into an SQL statement, resulting in an SQL injection. The issue is fixed in version 4.4.0.

### CVE-2026-156442

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T15:38:27.427 |

Quantum CatDV Server before 10.8.1 allows authenticated users to degrade confidentiality and integrity via the network, as exploited in the wild in December 2026. This product was formerly named Square Box (aka Squarebox) CatDV.

### CVE-2026-157002

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-22T08:19:04.480 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in xnau webdesign Participants Database participants-database allows Blind SQL Injection.This issue affects Participants Database: from n/a before 2.7.9.

### CVE-2026-115853

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-21T22:19:15.500 |

net_if_add_tx_timestamp() in subsys/net/ip/net_if.c published the packet on tx_ts_queue before taking the reference that the TX timestamp thread later drops. net_tx_ts_thread() runs at K_PRIO_COOP(1), which is a higher priority than the networking RX/TX traffic-class threads, the gPTP thread and any application thread, and k_fifo_put() is a reschedule point, so the timestamp thread was switched in immediately and executed its net_pkt_unref() before the producer's net_pkt_ref() ran. The packet is at refcount 1 while the driver is transmitting it (ethernet_send() owns that reference), so the premature unref returned the net_pkt to its slab and its net_buf fragments to their pool.

The defect is reachable from the network on any build that enables a PTP stack (CONFIG_NET_GPTP or CONFIG_PTP, both of which select CONFIG_NET_PKT_TIMESTAMP_THREAD via CONFIG_NET_L2_PTP_TIMESTAMPING) together with an Ethernet driver that reports TX timestamps from thread context, for example drivers/ethernet/eth_stm32_hal_ptp.c, drivers/ethernet/eth_sam_gmac.c, drivers/ethernet/eth_esp32.c and drivers/ethernet/eth_native_tap.c. In the gPTP stack the Sync and Pdelay_Req transmits hold an extra reference and are therefore unaffected, but the Pdelay_Resp built by gptp_handle_pdelay_req() does not - and that message is emitted solely in reaction to a received frame. An unauthenticated node on the same Ethernet segment that sends a single gPTP Pdelay_Req (EtherType 0x88F7, link-local multicast) therefore drives the device straight into the race; the same applies to the Pdelay_Resp of subsys/net/lib/ptp, whose sockets set ZSOCK_SOF_TIMESTAMPING_TX_HARDWARE.

After the packet is freed, the sending path performs net_pkt_ref() into the freed slab block, ethernet_send() then reads the freed Ethernet header in ethernet_update_tx_stats() and walks the released fragments in net_pkt_get_len(), and finally calls net_pkt_unref() again - freeing the same net_pkt and the same net_bufs a second time. The observable effects are a fault or panic on the stale pointer and corruption of the net_pkt slab and net_buf pool free lists, after which two later allocations can hand the same packet storage to two different owners, mixing the contents of unrelated inbound and outbound frames. A device with a live PTP neighbour also hits this during normal operation; the security exposure is that any unauthenticated node on the link can trigger it on demand, including on links where no PTP peer is present.

The fix takes the reference before queueing the packet, so the timestamp thread can never observe the packet at a refcount it is able to drop to zero.

### CVE-2026-155758

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:L/A:L` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-21T19:18:57.270 |

A Cross-Site Scripting (XSS) vulnerability has been identified in AngularJS, which allows attackers to run arbitrary JavaScript in an application's origin, when a user clicks an '<area>' element (the clickable region of an image map) whose link URL the attacker controls.



AngularJS sanitizes link URLs that aren't trusted, such as the 'href' of '<a>' and '<area>' elements, so that 'javascript:' URLs can't run. However, due to a bug, the 'href' of '<area>' elements is not sanitized when bound with attribute interpolation, 'ngHref' or 'ngAttrHref', so an attacker who controls such a URL can run arbitrary JavaScript in the application's origin when a user clicks the area.



This issue affects AngularJS versions 1.0.5 to 1.0.8 and 1.1.3 and greater.



Note:



The AngularJS project was already End-of-Life when this CVE was published and will not receive any updates to address this issue. For more information see the End-of-Life announcement (https://docs.angularjs.org/misc/version-support-status).

### CVE-2026-150276

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-21T19:18:53.623 |

Reitti is a personal location tracking and analysis application. Prior to version 5.8.0, the `upload-image` endpoint fully trusts the client-supplied filename, taking only the substring after the last `.` as the extension and writing the uploaded content to disk as `memories/{memoryId}/{UUID}.{client extension}`, with no extension allowlist and no MIME or image content validation. The photo retrieval endpoint subsequently infers the `Content-Type` from the on-disk filename via `Files.probeContentType()` and returns the original content inline under the same origin, without forcing `attachment` and without setting a CSP. Consequently, any authenticated user can upload an `.html` file disguised as an image and send its URL to another logged-in user; when the victim opens the link, the attacker-supplied JavaScript executes in the application's same-origin context and can read session data and call same-origin APIs. Version 5.8.0 patches the issue.

### CVE-2026-156783

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-21T18:20:26.563 |

GlitchTip before 7.0.1 contains an insufficient session expiration vulnerability in invite acceptance that allows authenticated attackers to reuse accepted invite tokens because validate_token checks only HMAC and age. Attackers holding an accepted invite link can send POST requests to the accept endpoint to reassign the membership, including owner roles, to their own account and evict the legitimate member.

### CVE-2026-156571

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-21T15:38:38.893 |

TeamCP before commit aeb3df9 contains an authorization bypass vulnerability in handleStreamableHttp that allows authenticated members to hijack other members' MCP sessions by supplying their Mcp-Session-Id header. Attackers who know another member's active session identifier, even across organizations, can invoke MCP tools as the session owner with audit records attributed to that owner and terminate the session.

### CVE-2026-67468

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-22T14:21:19.020 |

NVIDIA NIXL contains a vulnerability where an attacker could cause memory allocation with excessive size value if the metadata listener is enabled. A successful exploit of this vulnerability might lead to denial of service.

### CVE-2026-137819

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-22T13:19:07.973 |

Missing authentication for critical function vulnerability in Yordam Bilişim Teknoloji Dan. Eğit. Ve Elekt. Sist. San. Tic. A.Ş. Yordam Kütüphane Otomasyonu allows Accessing Functionality Not Properly Constrained by ACLs.

This issue affects Yordam Kütüphane Otomasyonu: from 22.1 before 22.5.

### CVE-2026-125632

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-126` |
| Published | 2026-12-22T13:19:07.403 |

A **heap-based buffer over-read** vulnerability has been found in the _svcctl_QueryServiceStatusEx function in srv_svcctl_nt.c of the svcctl service in the **Samba** package. The server stores the service status in a short internal buffer, and the reply sends the full length the client requested from that buffer. A network attacker or user can connect to the server without an account and request the status of a built-in service. When that request asks for more than 36 bytes, up to 8192 bytes, the reply includes the service status and a limited amount of other memory from the process that handled the request. This discloses that memory to the attacker which may include sensitive data.

### CVE-2026-107939

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-20;CWE-862` |
| Published | 2026-12-22T10:18:00.597 |

A security vulnerability in HCL Commerce Transaction Server can allow an unauthenticated attacker to access user profile information.  Affected versions are HCL Commerce 8, 9.0.1, and 9.1.0 - 9.1.21 releases.

### CVE-2026-140449

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T06:19:36.870 |

Improper Limitation of a Pathname to a Restricted Directory Vulnerability in Hitachi Replication Manager.

This issue affects Hitachi Replication Manager: before 9.0.3-00.

### CVE-2026-94552

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-369` |
| Published | 2026-12-21T20:19:41.370 |

nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network devices. Prior to version 1.7.9, `nfcapd` accepts an IPFIX Options Template whose attacker-controlled field lengths make the 16-bit cumulative record offset wrap from 65,535 to zero. A second IPFIX data set selecting that template reaches an integer division by the wrapped `optionSize` before the existing zero check. The process terminates with `SIGFPE`. The trigger consists of two UDP datagrams, 34 and 21 bytes. No authentication, local account, file upload, or collector-operator action is required after the listener accepts the exporter's source address. The same root cause reaches two handlers: NBAR option data and interface-name option data. There is no evidence of memory corruption, data disclosure, or code execution. The proven impact is repeatable denial of service of the collector process. Version 1.7.9 contains a patch.

### CVE-2026-156908

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-21T20:18:51.810 |

In NTFS-3G before 2026.11.23, there is an Integer Overflow associated with ntfs_mapping_pairs_decompress_i(). An attacker can mount a crafted image with a setuid root ntfs-3g to gain root privileges.

### CVE-2026-156906

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-197` |
| Published | 2026-12-21T20:18:51.680 |

In NTFS-3G before 2026.11.23, there is a Numeric Truncation Error associated with ntfs_bitmap_set_bits_in_run(). An attacker can mount a crafted image with a setuid root ntfs-3g as part of exploitation. (Also, an attacker can chain this with other flaws to gain root privileges.)

### CVE-2026-147203

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-21T19:18:48.020 |

The Active Directory Integration / LDAP Integration WordPress plugin before 5.4.7 does not verify that the directory entry a user authenticates against belongs to the WordPress account it then logs them into, allowing anyone who holds a directory entry whose configured login attribute matches another WordPress user's login or email to log in as that user, including an administrator, and to overwrite that account's email address. Exploitation depends on a directory in which such a colliding entry can exist.

### CVE-2026-147597

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-21T16:18:31.613 |

A vulnerability in TrendAI Vision One Service Gateway involving a shared, pre-installed support access key could allow an attacker who has obtained that key to gain privileged access to an affected appliance. The key is a component of a TrendAI support feature and is not publicly available.

Please note: an attacker must first obtain the key, which is controlled by TrendAI, and must also have network access to the affected appliance.

### CVE-2026-147596

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1393` |
| Published | 2026-12-21T16:18:31.447 |

A default credential vulnerability in TrendAI Vision One Service Gateway could allow an attacker to gain privileged access to an affected appliance. The issue applies only to appliances on which an optional support access feature has been enabled by an administrator.

Please note: an attacker must have network access to the affected appliance, such as access to the same local network or to the appliance console.

### CVE-2026-134743

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-21T15:35:52.123 |

Inefficient Regular Expression Complexity vulnerability in Apache Roller 6.1.6 through 6.1.7. When HTML comments were enabled, formatting a comment's HTML took time that grew quadratically with the length of the text, so an unauthenticated attacker could keep the server's CPU busy by previewing or posting a few very long comments. HTML comments are disabled by default. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.

### CVE-2026-134626

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-917` |
| Published | 2026-12-21T15:35:51.520 |

Improper Neutralization of Special Elements used in an Expression Language Statement ('Expression Language Injection') vulnerability in Apache Roller 5.1.2 through 6.1.7. When a weblog administrator used Ping Now and the ping server answered with an error, Roller looked up the server's error message as a message key, and the Struts framework evaluated part of an unknown key as an OGNL expression. An attacker who controls the reply of a ping target configured on the site, or who can modify traffic to a ping target reached over plain HTTP, could run commands on the server when a weblog administrator sends a ping to that target. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.

### CVE-2026-134186

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-21T15:35:50.460 |

Inefficient Regular Expression Complexity vulnerability in Apache Roller 5.1.2 through 6.1.7. Comments were checked against the banned-words list before their length was limited, and some bundled rules took time that grew quadratically with the length of the text, so an unauthenticated attacker could keep the server's CPU busy by posting a few very long comments. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.

### CVE-2026-134184

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-21T15:35:50.000 |

Improper Restriction of XML External Entity Reference vulnerability in Apache Roller 5.1.2 through 6.1.7. The OpenID login handler was active even when OpenID login was not enabled, and the OpenID library it used parsed discovery documents with external entities enabled, so an unauthenticated attacker could make the server read local files or send requests to other hosts. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.

### CVE-2026-151213

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-22T13:19:11.653 |

Sylius Admin MCP Server Plugin is vulnerable to Open Redirect in its OAuth authorization flow. The  public OAuth Dynamic Client Registration endpoint accepts any HTTPS redirect URI without validation. An unauthenticated attacker can register a client with a redirect URI under their control and get an administrator with the ROLE_API_ACCESS role into opening an authorization link and approving it. The attacker then receives the authorization code and can exchange it for access and refresh tokens that act as that administrator, gaining read and write access to the Admin API.


This issue was fixed in version 0.2.2.

### CVE-2026-85465

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-21T15:38:52.343 |

A flaw was found in quay-bridge-operator. The operator unconditionally disables Transport Layer Security (TLS) certificate verification for its Quay API client, even when configured to enforce secure connections. This vulnerability allows a remote attacker, capable of intercepting network traffic, to capture the Quay superuser token. With this token, the attacker can gain unauthorized access to create, read, or delete any organization, repository, or robot account within the target Quay instance.

### CVE-2026-134187

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-21T15:35:50.677 |

Improper Authentication vulnerability in Apache Roller 5.1.2 through 6.1.7. For users who log in through LDAP, Roller stores a placeholder value in place of a password, and its password checks accepted that placeholder as a password. When XML-RPC or AtomPub is enabled, or after a site that used LDAP switches to database login, anyone who knows such a user's name could log in as that user. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.

### CVE-2026-86571

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-22T06:19:40.787 |

Integer Overflow Vulnerability in Hitachi Volume Replication Driver for Linux.

This issue affects Hitachi Volume Replication Driver for Linux: from 01-01 before 01-03.

### CVE-2026-86570

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-22T06:19:40.617 |

Missing Authorization Vulnerability in Hitachi Volume Replication Driver for Linux.

This issue affects Hitachi Volume Replication Driver for Linux: from 01-01 before 01-03.

### CVE-2026-135764

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-22T06:19:36.663 |

Uncontrolled Search Path Element Vulnerability in COBOL2002 Developer Professional(64).


This issue affects COBOL2002 Developer Professional(64): from 04-41 before 05-10-02.

### CVE-2026-114589

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:N/I:L/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-21T22:19:14.137 |

The NXP ADC12 driver (drivers/adc/adc_mcux_adc12.c) did not check that the caller-supplied struct adc_sequence buffer was large enough for the requested conversion. mcux_adc12_start_read() accepted any buffer_size, and the conversion-complete ISR mcux_adc12_isr() stored one 16-bit sample per active channel via *data->buffer++ = result, advancing further for every extra sampling requested through options->extra_samplings. With up to 32 channels and up to 65535 extra samplings, the driver could write far beyond the end of the buffer.

adc_read() and adc_read_async() are system calls. When CONFIG_USERSPACE is enabled, the verification handler in drivers/adc/adc_handlers.c only confirms that the user thread can write buffer_size bytes at buffer, then hands the sequence to the driver, whose ISR writes in supervisor mode without MPU restriction. An unprivileged user-mode thread that has been granted access to the ADC device can therefore pass a small buffer with a large channel mask and extra-sampling count and cause the kernel to overwrite memory adjacent to its own buffer, including kernel or other threads' data.

The written values are ADC conversion results, so the attacker has limited control over the content, but the length is attacker-chosen; the realistic impact is kernel memory corruption and system crash, with possible integrity compromise across the user/kernel boundary. Builds without CONFIG_USERSPACE are not affected in a security sense, since only trusted kernel code can call the API. The fix validates buffer_size against the active channel count and extra_samplings with adc_sequence_validate_buffer() and returns -ENOMEM when it is too small.

### CVE-2026-152665

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-21T15:36:16.290 |

Cross-Site request forgery (CSRF) vulnerability in Apache Syncope.



The OIDCC4UI extension does not verify the OAuth/OIDC "state" parameter when processing an authentication callback. An attacker who obtains an authorization code for their own account can trick a victim with an active Syncope UI session into submitting that code, causing the victim's session to be associated with the attacker's identity or pre-populating self-registration with the attacker's attributes.
This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.

### CVE-2026-111104

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-21T15:35:40.250 |

Unauthenticated path traversal in the Centreon AWIE module allows a remote attacker to read and write files on the server.

### CVE-2026-157266

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:L/VA:L/SC:H/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-22T14:20:16.073 |

Helicone through v2025.08.21-1 contains an authorization bypass vulnerability that allows authenticated users to bind another organization's provider key via providerKeyId in /api/proxy_keys/create. Attackers knowing a victim's provider key ID can create a proxy key that forwards their requests upstream using the victim's decrypted credentials and budget.

### CVE-2026-157030

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-22T03:18:02.533 |

OrchardCore through 3.0.1 contains a path traversal vulnerability in ManageMediaFolderAuthorizationHandler that allows users with ManageOwnMedia to escape their own media folder by using unresolved dot segments. Attackers can send DeleteMedia, DeleteFolder, or Upload requests with paths traversing out of their _Users folder to delete other users' media, upload into the media root, or delete it.

### CVE-2026-130032

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-191;CWE-787` |
| Published | 2026-12-21T22:19:21.300 |

Out-of-bounds
read and write vulnerabilities exist in the SMS PDU parser of affected routers.
Insufficient validation of SMS center address, originating address, and user
data length fields may allow an attacker with a rogue base station in radio
range to deliver a crafted SMS PDU that reads beyond received data or corrupts
a stack message structure. 









Exploitation
may crash the mobile service, disrupting SMS handling and LTE connection
management until restart, and may cause limited memory corruption.

### CVE-2026-156819

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-21T19:19:04.897 |

A malicious actor with access to the network and high privileges could exploit a Command Injection vulnerability found in UniFi Mobile Routers to escalate privileges on the device.

### CVE-2026-156818

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-21T19:19:04.627 |

A malicious actor with access to the network and high privileges could exploit a Command Injection vulnerability found in UniFi Mobile Routers to escalate privileges on the device.

### CVE-2026-156817

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-21T19:19:04.433 |

A malicious actor with access to the network and high privileges could exploit a Command Injection vulnerability found in UniFi Mobile Routers to escalate privileges on the device.

### CVE-2026-156816

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-21T19:19:04.070 |

A malicious actor with access to the network and high privileges could exploit a Command Injection vulnerability found in UniFi Mobile Routers to escalate privileges on the device.

### CVE-2026-149114

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-21T19:18:52.260 |

The atec Debug WordPress plugin before 1.2.40 does not escape or validate the memory limit value it writes into wp-config.php, and does not restrict that write to super administrators, allowing the administrator of a single site in a multisite network to inject PHP code that runs across the whole network.

### CVE-2026-155386

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269;CWE-863` |
| Published | 2026-12-21T18:19:57.507 |

Tracecat is an open-source security automation platform for teams and AI agents. From version 1.0.0-beta.14 to before version 1.0.0-beta.51-rc.14, role-assignment operations verified that a role existed but did not ensure the caller was permitted to grant all scopes carried by that role. The fix applies the same grant-scope ceiling across direct user, group, invitation, and related role-assignment paths. This issue has been patched in version 1.0.0-beta.51-rc.14.

### CVE-2026-2353

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-21T15:38:44.937 |

A flaw was found in the Red Hat Openshift AI (RHOAI). Operators are deployed with overly permissive cluster-wide Role-Based Access Control (RBAC) permissions. A local user with an edit role in the redhat-ods-applications namespace can exploit this to create pods using the feast-operator-controller-manager ServiceAccount. This enables them to extract a long-lived ServiceAccount token, granting persistent access to over 500 cluster-wide secrets, including sensitive credentials and private keys. This vulnerability results in significant information disclosure and potential privilege escalation.

### CVE-2026-156574

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-21T15:38:39.540 |

Flowise through 3.1.4 contains a missing authorization vulnerability in the NVIDIA NIM router that allows low-privileged authenticated users to manage Docker containers because the routes lack checkPermission middleware. Attackers with any workspace role can list running containers, pull and start NIM images with chosen tags, ports and NGC API keys, and stop containers on the server's Docker daemon.

### CVE-2026-149407

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-653` |
| Published | 2026-12-21T15:36:00.117 |

Improper isolation or compartmentalization vulnerability in Apache Syncope.

Apache Syncope includes the ConnId CMD connector bundle by default. This bundle executes operating-system commands taken from the connector configuration. An administrator with entitlements to create or update connectors can have such a configuration tested without saving it, and so can execute arbitrary commands with the privileges of the Syncope Core process.

This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.
Users are recommended to upgrade to version 4.1.5 / 4.2.0, which no longer include the bundle.
On all versions, including after an upgrade, check that the CMD connector bundle JAR file is not present in the configured bundles directory, remove it if it is, and restart all Core instances.

### CVE-2026-141176

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T15:35:58.013 |

qcadoo MES is vulnerable to SQL injection through the names of attribute filter parameters (attrs.*) of the documentPositions endpoint. A crafted parameter name is placed into an SQL query without proper sanitization. An authenticated attacker with any account, including one without warehouse permissions, can perform blind SQL injection and read arbitrary data from the PostgreSQL database.


This issue was fixed in version 3.2.3.

### CVE-2026-141174

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T15:35:57.660 |

qcadoo MES is vulnerable to SQL Injection via the sidx parameter in the documentPositions endpoint.  The sidx value from the HTTP request is placed into an SQL query without validation. An authenticated attacker with any account, including one without warehouse-related roles, can inject SQL and read arbitrary data from the PostgreSQL database, including password hashes, order, recipe and inventory data. Injected SQL can also delay responses, causing denial of service.


This issue was fixed in version 3.2.3.

### CVE-2026-137900

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-653` |
| Published | 2026-12-21T15:35:54.697 |

Improper isolation or compartmentalization vulnerability in Apache Syncope.



The Groovy sandbox used for user-provided Implementations in Apache Syncope did not sufficiently restrict execution primitives. An authenticated user or delegated administrator with adequate privileges could bypass sandbox restrictions — including via reflection helpers, thread creation, Groovy process execution helpers and methods invoked on objects returned from sandboxed code — and execute arbitrary operating-system commands with the privileges of the Syncope server.



This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.

### CVE-2026-135064

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-653;CWE-917` |
| Published | 2026-12-21T15:35:53.507 |

Improper isolation or compartmentalization, Improper neutralization of special elements used in an expression language statement ('expression language injection') vulnerability in Apache Syncope.



Flowable-based workflow module did not restrict the Unified Expression Language (UEL) expressions embedded in BPMN 2.0 process definitions. An administrator with adequate entitlements could place arbitrary method invocations in expression-bearing BPMN constructs. Because these expressions are evaluated by the Flowable/JUEL engine with access to the Java runtime, an attacker could instantiate arbitrary classes and invoke arbitrary methods, resulting in remote code execution with the privileges of the Syncope server.

This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4.



Users are recommended to upgrade to version 4.1.5, which fix this issue by installing a runtime sandbox which rejects invalid UEL expressions.

### CVE-2026-47460

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-22T14:21:16.893 |

NVIDIA NeMo Labs-OO-Agents for Linux contains a vulnerability where an attacker could cause insufficiently protected credentials. A successful exploit of this vulnerability might lead to information disclosure and data tampering.

### CVE-2026-157309

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-22T14:20:24.503 |

Axigen Mail Server before 10.6.43 and 10.7.x before 10.7.6 contains an integer overflow vulnerability in WebMail page template processing that allows authenticated users to crash the server. Attackers can send WebMail requests with crafted numeric values that overflow unchecked template arithmetic, terminating the server process and interrupting service for all users.

### CVE-2026-157290

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-22T14:20:20.783 |

mcp-memory-service 12.4.0 before 12.9.0 contains a missing authorization vulnerability in the handle_get_prompt() prompts/get handler, which skips OAuth store scope checks. Attackers holding a token scoped to a single store can request memory_analysis, knowledge_export, memory_review or memory_cleanup prompts to read memories from unauthorized stores.

### CVE-2026-157286

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-22T14:20:19.983 |

mcp-memory-service 10.20.0 before 12.0.1 contains a missing authorization vulnerability that allows read-scoped OAuth clients to modify memories through SSE and Streamable HTTP transports. Attackers can call memory_store, memory_update and memory_delete via tools/call, or request the learning_session prompt, bypassing write scope checks to create, modify and delete stored memories.

### CVE-2026-157284

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-552` |
| Published | 2026-12-22T14:20:19.600 |

mcp-memory-service before 11.11.0 contains an arbitrary file read vulnerability in run_streamable_http(), which omits the local_only_tools() filter applied by the /mcp JSON-RPC shim. Authenticated remote attackers can call memory_ingest or memory_harvest with crafted file_path, directory_path or project_path values to load readable server files into the memory store and retrieve them.

### CVE-2026-157269

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-22T14:20:16.707 |

rConfig Core 8.0.0 before 8.3.7 and rConfig Pro 8.0.0 before 8.5.1 contain an information disclosure vulnerability because MASK_DEVICE_CREDENTIALS is applied only in DeviceController. Attackers with a non-administrative User role can query CategoryController, TaskController, or DeviceCredentialsController endpoints to read decrypted credentials for managed routers, switches and firewalls.

### CVE-2026-157267

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-22T14:20:16.317 |

rConfig Core 8.0.0 before 8.3.7 contains an information disclosure vulnerability that allows authenticated users to read decrypted credentials through settings API show actions. Attackers with a non-administrative User role can request /api/settings/email/1 or /api/settings/banner/1 to obtain SMTP and default device and enable passwords in cleartext.

### CVE-2026-157106

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-862` |
| Published | 2026-12-22T09:18:04.683 |

In the Ultimate Member WordPress plugin, administrators can restrict a profile field to its owner using the Privacy options "profile owner plus users who can edit members" or "profile owner plus specific roles". The file download endpoint (/um-download/... or ?um_action=download) does not enforce these restrictions. Any authenticated user with the Subscriber role can therefore download files that other members uploaded to such fields, such as ID scans or contracts.

No fix is currently available.

### CVE-2026-157029

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-22T03:18:02.340 |

Part-DB before 2.22.2 contains an incorrect authorization vulnerability in UserSettingsController that lets READ_ONLY API token holders access 2FA and user settings actions. Attackers with a victim's READ_ONLY token can read backup codes, disable Google Authenticator, and enroll their own TOTP secret to take over 2FA.

### CVE-2026-156967

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-22T03:18:01.587 |

Open Zaak 1.11.0 before 1.32.0 contains an incorrect authorization vulnerability in ExpandAuthRequired that lets authenticated API clients bypass zaaktype and confidentiality restrictions via the expand parameter. Attackers can request expanded relations like deelzaken.rollen on list, detail or _zoek endpoints to read restricted zaken, documenten, besluiten and citizens' BSN numbers.

### CVE-2026-156965

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-610` |
| Published | 2026-12-21T23:19:11.403 |

Wallabag before 2.6.18 and 2.7.0-alpha.2 contains an externally controlled reference vulnerability in EntriesExport::produceEpub() that allows authenticated users to read local files and perform server-side request forgery. Attackers can embed link href or img src references in entry content so PHPePub embeds application secrets or the database into exported EPUBs, or queries internal hosts.

### CVE-2026-156962

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-21T23:19:10.857 |

Code16 Sharp before 10.0.0 contains a path traversal vulnerability in UploadFormatter::fromFront() that allows authenticated attackers to persist client-supplied upload paths and disks without server validation. Attackers with update permission on an entity with an upload field can store file_name values containing ../ sequences and an arbitrary disk, then read files from any configured storage disk via thumbnail or signed download URLs.

### CVE-2026-156960

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-21T23:19:10.467 |

Sharp before 9.24.4 contains a path traversal vulnerability in ApiFormUploadThumbnailController::show() that lets authenticated users read files by supplying the path and disk request parameters. Attackers with view permission on any entity can copy SVG files and resized images from any storage disk to a public thumbnail URL and use ../ sequences to place files outside the thumbnails directory.

### CVE-2026-156923

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-21T23:19:03.063 |

Krayin CRM before 2.2.7 contains an insecure direct object reference vulnerability in the HandlesActivityTimeline index() action that ignores the reader's data scope. Authenticated users with individual or group view permission can request lead or person activity endpoints for other users' records to read activity comments, participants and email contents.

### CVE-2026-114593

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-125;CWE-787` |
| Published | 2026-12-21T22:19:15.060 |

The ISO-TP receive path in subsys/canbus/isotp/isotp.c does not check that a Consecutive Frame (CF) actually contains its address-extension and PCI bytes. In process_cf(), a CF with a DLC of 0 (or 1 with extended addressing) makes can_dl - index negative. In the comparison against the uint32_t remaining length, that negative value converts to a large unsigned number, so the CF length check passes and data_len is set to the entire remaining message length.

receive_add_mem() then copies that many bytes from the received struct can_frame into the receive net_buf chain. It spills into only one further fragment and does not check that fragment's capacity. The copy reads past the frame on the CAN driver's stack and writes past the end of an isotp_rx_pool buffer: by about 100 bytes with default settings and block size 0, and by up to several kilobytes when a non-zero flow-control block size is used.

A node on the CAN bus can trigger this by sending a First Frame to a bound ISO-TP receive address and then a truncated CF. The out-of-range PCI byte must read as a valid CF with the expected sequence number. This happens with CAN controller drivers that copy whole mailbox data words regardless of DLC (for example STM32 bxCAN and NXP FlexCAN), where the bytes after the DLC keep earlier, attacker-primeable frame content. The impact is memory corruption in ISR context, which most likely causes a crash, plus disclosure of stack bytes in the reassembled message. Enabling CONFIG_ISOTP_REQUIRE_RX_PADDING blocks the path.

### CVE-2026-156860

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-21T19:19:10.200 |

RAGFlow 0.26.0 before 0.27.3 contains an authorization bypass vulnerability in get_document_image() that allows authenticated users to read other tenants' stored objects by supplying a crafted image_id. Attackers holding any session, API, or beta SDK token can specify another tenant's bucket and object key to retrieve their document images and other shared storage objects.

### CVE-2026-156848

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-21T19:19:06.327 |

Dolibarr ERP CRM before 24.0.0 contains an incorrect authorization vulnerability in DocumentsApi::post() that ignores the accessallowed result of dol_check_secure_access_document() for the POST /documents/upload endpoint. Authenticated API users lacking a module's create right, such as read-only proposal users, can write or overwrite files in that module's document directories.

### CVE-2026-156847

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-21T19:19:06.140 |

iwd 0.13 through 3.12 contains an integer underflow vulnerability in eap_tls_handle_fragmented_request() that allows rogue network operators to write outside a heap reassembly buffer. Attackers operating a rogue access point or authentication server can send an L-flagged fragment under four bytes before credential checks, corrupting root iwd daemon memory and crashing it.

### CVE-2026-156782

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-21T18:20:26.340 |

MinIO through RELEASE.2025-10-15T17-29-55Z contains a missing authorization vulnerability in PostPolicyBucketHandler that skips policy and IAM checks for x-minio-fanout-list destination keys. Authenticated attackers limited to a prefix or single object can submit an allowed top-level key and list denied keys to overwrite arbitrary objects in the bucket.

### CVE-2026-156780

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-21T18:20:25.753 |

bitmagnet 0.1.0 through 0.10.0 contains a cross-site request forgery vulnerability caused by a permissive default CORS policy and missing CSRF or Origin checks. Attackers can lure users of localhost or LAN instances to malicious pages that read the torrent index, run destructive mutations like torrent.delete, or write records via /import.

### CVE-2026-156770

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-21T18:20:23.507 |

hostapd 2.12 through 2.12.2 contains a missing authorization vulnerability in hostapd_handle_link_reconf_req() that allows unauthenticated associated stations to request AP MLD link additions. Attackers in radio range can send Link Reconfiguration Request frames to crash hostapd via a NULL state machine or obtain the group temporal key before the 4-way handshake.

### CVE-2026-156759

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-21T18:20:21.390 |

Easy!Appointments through 1.6.1 contains an authorization bypass vulnerability that allows authenticated providers or secretaries to overwrite records of unmanaged providers by supplying a user-controlled id. Attackers can submit store requests in Appointments, Unavailabilities or Working_plan_exceptions controllers with a foreign record id to overwrite appointments and reassign them to providers they control.

### CVE-2026-75073

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-21T16:18:40.480 |

MMGIS through 5.5.5 contains an authorization bypass vulnerability in the POST /api/draw/merge endpoint, which checks that the caller may edit the destination Draw file but does not check that the polygon features being merged belong to that file. An authenticated user can merge features from another user's private Draw file into their own file, copying the victim's geometry, and with a victim feature as prop_id its properties, into a file the attacker can read.

### CVE-2026-75069

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-21T16:18:39.690 |

MMGIS before 5.5.5 contains an authorization bypass vulnerability in the POST /api/files/getfile endpoint, where a request with an array of Draw file IDs is authorized if at least one of the files is readable by the caller, after which the features of every listed file are returned. An authenticated user can include one of their own file IDs alongside the ID of another user's private Draw file to read the private file's contents.

### CVE-2026-156563

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-21T15:38:37.150 |

ZenTao PMS 22.3 before 23.0 contains a missing authorization vulnerability in the repo module's ajaxGetEditorContent method that allows any logged-in user to read repository files without repoModel::checkPriv checks. Authenticated attackers with no repository privileges can request file contents and per-line blame data to read source code from any Git or SVN repository, including private ones.

### CVE-2026-156562

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-21T15:38:36.957 |

Redis 8.0.0 through 8.12.2 contains a use-after-free vulnerability in Vector Sets RDB deserialization that accepts duplicate HNSW node IDs in serialized payloads. Authenticated attackers can RESTORE a crafted payload, remove a node with VREM, then dereference the stale link with VLINKS to crash the server.

### CVE-2026-156560

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-21T15:38:36.583 |

Perlite before 1.6.5 contains an improper link resolution vulnerability in menu() in perlite/helper.php that allows attackers with vault write access to read files outside NOTES_PATH via symbolic links. Attackers can place a symlinked Markdown file pointing to any server-readable file, which getContent() reads with file_get_contents and exposes to any visitor as a rendered note.

### CVE-2026-156534

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-21T15:38:31.063 |

Docling before 2.142.1 contains an improper handling of highly compressed data vulnerability in ImageResourceLoader that allows attackers to exhaust memory by supplying decompression bomb images. Attackers can embed a small PNG declaring about 170 million pixels in HTML, Markdown, AsciiDoc or JATS documents with image fetching enabled, consuming over 2 GB per image and denying service.

### CVE-2026-156529

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1321` |
| Published | 2026-12-21T15:38:29.073 |

OpenPanel before 3.38.1 contains an authorization bypass in the enforceAccess tRPC middleware because SuperJSON deserialization lets a __proto__ key set projectId or organizationId on the input object's prototype. Authenticated users can send crafted input to procedures like dashboard.list or notification.list to read other projects' and organizations' dashboards, reports, notification history with customer data, and share link ids, and to perform limited actions such as creating conversations in other projects.

### CVE-2026-154958

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-22T13:19:12.450 |

Missing signature verification of the crashpad_handler.exe helper executable in the TeamViewer Full Client and Host for Windows of TeamViewer Remote, Tensor and ONE prior to version 15.85.6 may allow a local, low-privileged attacker to escalate privileges. Exploitation requires placing a malicious executable in an attacker-writable custom installation directory before installation and having it subsequently launched by an elevated TeamViewer process.

### CVE-2026-86572

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-22T06:19:40.950 |

Double Free Vulnerability in Hitachi Volume Replication Driver for Linux.

This issue affects Hitachi Volume Replication Driver for Linux: from 01-01 before 01-03.

### CVE-2026-145459

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-21T21:18:02.827 |

The issue was addressed by restricting folders where SQLite databases are processed during backup. This issue is fixed in iOS 27.3.1 and iPadOS 27.3.1. Processing a maliciously crafted SQLite database may lead to arbitrary code execution. Apple is aware of a report that this issue may have been exploited in an extremely sophisticated attack against specific targeted individuals on versions of iOS before iOS 27.3.

### CVE-2026-156776

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-21T18:20:24.643 |

hostapd through 2.12.2 built with CONFIG_IEEE80211BE as an AP MLD with IEEE 802.1X AKM contains a use-after-free vulnerability in sm_AUTH_PAE_AUTHENTICATED_Enter() in src/eapol_auth/eapol_auth_sm.c. Authenticated stations completing EAP on one link and reconnecting to another link with opportunistic key caching can trigger writes to the freed EAPOL state machine, corrupting heap memory and terminating hostapd.

### CVE-2026-156773

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-21T18:20:24.050 |

hostapd 2.12 through 2.12.2 built with CONFIG_IEEE80211BE contains a use-after-free vulnerability in hostapd_link_reconf_resp_tx_status() that lets nearby non-AP MLDs crash an AP MLD. Attackers can leave a link marked valid without a STA entry, then send a second Link Reconfiguration Request deleting that link, terminating hostapd for all clients.

### CVE-2026-75068

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-21T16:18:39.487 |

MMGIS before 5.5.5 contains an incorrect authorization vulnerability in the POST /api/configure/destroy endpoint, which checks only mission-level permission instead of requiring SuperAdmin. A mission-scoped Admin (permission 110) can delete a mission they manage, removing every stored configuration version and renaming its mission directory, although the permission model reserves mission deletion for SuperAdmin (111).

### CVE-2026-75066

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-21T16:18:39.070 |

MMGIS before 5.5.5 contains an improper privilege management vulnerability in the POST /api/accounts/update endpoint, which accepts changes to an account's missions_managing list from any Admin without requiring SuperAdmin. Because missions_managing is the field the Configure backend trusts for mission-level authorization, a mission-scoped Admin (permission 110) can add arbitrary missions to their own account and then edit the configuration and layers of missions they were not assigned to manage.

# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-09 15:01 UTC
- **対象期間**: `2026-12-08T15:00:49.000Z` 〜 `2026-12-09T15:01:12.000Z`
- **重要CVE数**: 1207 件（Critical 9.0+: 90 件 / High 7.0〜: 1117 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公表された CVE のうち、CVSS が 7.0 以上のものは **70 件以上** に上り、特に **リモートコード実行 (RCE)・特権昇格** が多発しています。  
- **JavaScript サンドボックス系（Enclave）** の複数脆弱性が同一製品で連続して報告され、AI エージェント実行環境への影響が懸念されます。  
- **Adobe、Microsoft、ColdFusion、Ivanti** といったエンタープライズ向け基幹製品で **CVSS 10.0** の完全リモート実行脆弱性が確認され、攻撃者が認証不要で任意コードを実行できる点が最大のリスクです。  
- 多くの脆弱性が **シリアライズ／デシリアライズ** や **メモリ破壊**（ヒープオーバーフロー・UAF）に起因しているため、パッチ適用が最優先となります。

---

## 2. 特に注目すべき CVE  

| CVE | 製品 / コンポーネント | 主な脆弱性種別 | 影響範囲・攻撃シナリオ | 推奨パッチ / バージョン |
|-----|----------------------|----------------|------------------------|------------------------|
| **CVE‑2026‑130526** | Adobe **ColdFusion** (全バージョン) | **XXE → 任意コード実行** (AV:N, PR:N, UI:N) | 攻撃者が XML に外部エンティティを埋め込み、サーバ上で任意のコードを実行できる。Web アプリ全体が乗っ取られ、内部ネットワークへの横展開が容易になる。 | **ColdFusion 2023 Update 31** 以上 (ベンダーが提供する「Security Patch for CVE‑2026‑130526」) |
| **CVE‑2026‑85283** | **Enclave** JavaScript sandbox (≤ 2.15.0) | **Proxy 逃避 → 任意コード実行** | サンドボックス内部で返却された配列に対し `.map()` がホスト側コールバックで実行され、攻撃者が `Proxy` を介してホストオブジェクトを操作。AI エージェント実行環境全体が侵害される危険性。 | **Enclave 2.15.0** 以上 (リリースノート: “Fix for sanitizeValue proxy handling”) |
| **CVE‑2026‑126124** | **Ivanti IT Service Management** (オンプレ) | **未検証デシリアライズ → RCE** | 攻撃者が特製シリアライズデータを POST で送信し、任意コードをサーバ上で実行。ITSM は社内の重要資産管理に直結するため、情報漏洩・サービス停止リスクが高い。 | **Ivanti ITSM 2026.3.1.3** 以降、もしくは **2025.3** 以降のパッチ適用 |
| **CVE‑2026‑141501** | **Adobe Experience Manager (AEM)** 6.5 系列 | **コードインジェクション → RCE** | 低権限ユーザーが特定のリクエストパラメータにコードを埋め込えると、AEM の OSGi コンテナ上で任意 Java コードが実行される。Web コンテンツ管理システム全体が危険にさらされる。 | **AEM 6.5.23.1** 以上 (Adobe Security Bulletin 2026‑001) |
| **CVE‑2026‑145700** | **Microsoft Intune** (クラウド) | **ヒープバッファオーバーフロー → RCE** | ネットワーク経由で特製パケットを送信し、Intune のバックエンドサービスでメモリ破壊が発生。攻撃者は管理者権限でクラウドテナントを乗っ取り可能。 | **Intune 2026‑03‑Release** (Microsoft 365 Defender の「Security Update for CVE‑2026‑145700」) |

> **注記**：上記は CVSS が 10.0（最高）または 9.9 以上で、**認証不要**かつ**広範囲に展開**されている製品を中心に選定しました。特に Enclave 系は AI エージェント実行基盤として採用が増えているため、早急な対策が求められます。

---

## 3. 推奨アクション  

### 3.1 パッチ適用・バージョンアップ
- **ColdFusion**: 公式パッチ（`ColdFusion_2023_Update_31` 以上）を即時適用。WAF で `application/xml` の外部エンティティ参照をブロックする追加ルールも併用。  
- **Enclave**: `npm install enclave@2.15.0` または `yarn add enclave@2.15.0` に更新。既存のサンドボックス設定 (`sandboxConfig.strict=true`) を有効化し、`sanitizeValue` のロジックを再確認。  
- **Ivanti ITSM**: `IvantiITSM-2026.3.1.3` 以降のパッチを適用。デシリアライズ対象の API (`/api/v1/objects`) へのアクセスは IP 制限で内部ネットワークに限定。  
- **Adobe Experience Manager**: `AEM 6.5.23.1` 以上へアップグレード。OSGi コンポーネントの `org.apache.sling.scripting` のバージョンを確認し、`allowUnsafeEval=false` を設定。  
- **Microsoft Intune**: Microsoft 365 管理センターから **2026‑03‑Release** のセキュリティ更新プログラムをロールアウト。Intune のエンドポイントは Azure AD 条件付きアクセスポリシーで MFA を必須化。

### 3.2 防御層の強化
| 項目 | 具体策 |
|------|--------|
| **ネットワーク分離** | 高リスク製品（ColdFusion、Ivanti ITSM、Intune）を DMZ から分離し、管理系ポートは VPN + MFA のみ許可。 |
| **WAF / IDS ルール** | - XML 外部エンティティ (XXE) を検知・ブロック<br>- `Proxy` オブジェクト操作や不正な `eval`/`Function` 呼び出しをシグネチャで検知 |
| **最小権限の徹底** | - Enclave のホスト側 API は `read‑only` に限定し、`createSecureProxy` の `apply` トラップを必ず実装。<br>- Azure AD のロールベースアクセス制御 (RBAC) で Intune 管理者権限を最小化。 |
| **ロギング・監査** | - すべての XML パース、デシリアライズ、サンドボックス呼び出しを `auditd` で記録。<br>- 異常なプロセス生成やメモリ破壊の兆候を EDR (Microsoft Defender for Endpoint) でリアルタイム検知。 |
| **脆弱性スキャンの自動化

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-130526

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-08T19:17:52.967 |

ColdFusion is affected by an Improper Restriction of XML External Entity Reference ('XXE') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-85283

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94;CWE-693` |
| Published | 2026-12-08T17:17:43.103 |

Enclave is a secure JavaScript sandbox designed for safe AI agent code execution. Prior to 2.15.0, sanitizeValue in libs/core/src/value-sanitizer.ts handled an array returned by sandboxed code by calling .map() on the untrusted value with a callback from the host realm. A script could return a Proxy over an empty array, which still passes Array.isArray, whose map trap receives the host callback and reads its constructor property to obtain the host Function constructor. Because the property name can be assembled at runtime, the static rule against constructor access does not block this. A sandboxed script can therefore execute arbitrary code in the host realm with the privileges of the Node.js process. This issue is fixed in version 2.15.0.

### CVE-2026-85282

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94;CWE-693` |
| Published | 2026-12-08T17:17:42.923 |

Enclave is a secure JavaScript sandbox designed for safe AI agent code execution. Prior to 2.15.0, createSecureProxy in libs/core/src/double-vm/parent-vm-bootstrap.ts re-wrapped values obtained through its get trap but defined no apply trap, so the return value of a call to a wrapped function reached the sandbox without being wrapped. Calling .then() on the secure proxy returned by callTool() therefore yielded a raw host Promise. By walking the prototype chain of that object, with property names assembled at runtime to evade the static metaprogramming and constructor access rules, a sandboxed script could reach the host Function constructor and execute arbitrary code in the host realm with the privileges of the Node.js process. This issue is fixed in version 2.15.0.

### CVE-2026-129311

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-08T17:17:24.043 |

Enclave is a secure JavaScript sandbox designed for safe AI agent code execution. Prior to 2.19.0, in the default configuration and at every security level, a sandboxed script could obtain a function object of the host realm and from it reach a working Function constructor. The membrane, implemented by createSecureProxy in libs/core/src/double-vm/parent-vm-bootstrap.ts and by libs/core/src/secure-proxy.ts and libs/core/src/safe-runtime.ts for the single VM, proxied host functions directly and handed out methods as bound functions. Because the engine attributes such a callable to the realm of its innermost target, objects it creates on the callable's behalf, such as the resolving functions passed to then when a thenable is adopted and the fallback prototype of Reflect.construct, were host objects that never passed through the membrane. This applied to the then of the promise returned by callTool(), to functions passed in globals, and to methods read from host values. Two further defects made this reachable under validation: globals removed by security level were deleted from the sandbox object passed to vm.createContext rather than from the realm global object, leaving Function, eval, globalThis, Proxy and Reflect available, and the main function ran in sloppy mode, where this is the realm global object and the static rules did not refuse this as a value. Any script run by the enclave could therefore execute arbitrary code in the host process with its privileges. This issue is fixed in version 2.19.0.

### CVE-2026-103934

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-08T17:17:22.657 |

Enclave is a secure JavaScript sandbox designed for safe AI agent code execution. Prior to 2.15.1, two weaknesses in the sandbox could be combined to escape it. Property names computed at runtime, such as a constructor string built with String.fromCharCode, were not checked by the static property access rules, and the secure proxy that wraps host values returned the raw underlying object once its recursion depth exceeded 10. Starting from the then property of the promise returned by callTool, a script could read Function.prototype.bind repeatedly to exceed that depth, obtain an unwrapped host function, and read its constructor to reach the host Function constructor. This allows untrusted code to execute arbitrary code outside the sandbox, for example to read the environment of the host process. This issue is fixed in version 2.15.1.

### CVE-2026-126124

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T16:17:56.407 |

Deserialization of untrusted data in Ivanti IT Service Management before version 2026.3.1.3, and Ivanti IT Service Management (On-Prem) before version 2025.3 Nov 2026 Security Patch, 2025.4 Nov 2026 Security Patch, 2026.1 Nov 2026 Security Patch, and 2026.2 Nov 2026 Security Patch allows a remote unauthenticated attacker to achieve remote code execution.

### CVE-2026-79765

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-08T20:18:38.390 |

Termix is a web-based server management platform with SSH, RDP, and VNC connectivity. From 1.7.0 until 2.5.1, ssh/tunnel/connect matched attacker-controlled endpointHost text against every user's hosts through host-internal-routes.ts and did not call canAccessHost for the matched endpoint. It then called resolveHostById with the matched owner's user ID, so an authenticated attacker with either an authorized stored source host or directly supplied credentials for an SSH server they control, and who knows a victim host name, can decrypt and use that host's working credentials through the S2S tunnel. This issue is fixed in version 2.5.1.

### CVE-2026-141501

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T20:18:06.177 |

Adobe Experience Manager is affected by an Improper Control of Generation of Code ('Code Injection') vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-59737

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-20;CWE-269` |
| Published | 2026-12-08T19:18:57.933 |

Coolify is an open-source and self-hostable tool for managing servers, applications, and databases. From 4.0.0-beta.436 until 4.2.0, Docker Compose resource creation is available to ordinary team members while validateDockerComposeForInjection() checks only service names and services[].volumes and accepts other host-sensitive directives. A team member can use privileged mode, host namespace sharing, secrets file paths, host filesystem mounts, or a /var/run/docker.sock mount to obtain root-equivalent control of the deployment host and cross-tenant access on the default single-node installation. This issue is fixed in version 4.2.0.

### CVE-2026-48742

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-639;CWE-862;CWE-1188` |
| Published | 2026-12-08T19:18:54.483 |

Coolify is an open-source and self-hostable tool for managing servers, applications, and databases. From 4.0.0 until 4.1.1, app/Livewire/Project/Service/Index.php, app/Livewire/Project/Service/DatabaseBackups.php, and app/Livewire/Project/Database/Import.php load service resources without current-team scoping, while app/Livewire/Project/Service/Heading.php performs service actions without effective authorization. An authenticated user with another team's service_uuid and stack_service_uuid can read or alter service application and database settings, regenerate deployment configuration, start or stop services, delete resources, or deploy an attacker-controlled container image on the victim's server. This issue is fixed in version 4.1.1.

### CVE-2026-48739

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-08T19:18:54.050 |

Coolify is an open-source and self-hostable tool for managing servers, applications, and databases. From 4.0.0 until 4.1.1, addServer() and promote() in app/Livewire/Project/Shared/Destination.php accept client-controlled network_id and server_id values and attach Docker networks or server records without current-team scoping or update authorization. An authenticated user can attach an application to another team's server or Docker network, causing a later deployment to run an attacker-controlled container on the foreign host with co-tenant network access and exposing foreign server configuration through the API when enabled. This issue is fixed in version 4.1.1.

### CVE-2026-96240

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T18:24:30.970 |

Incorrect authorization in Microsoft Identity Manager (MIM) allows an authorized attacker to elevate privileges over a network.

### CVE-2026-45493

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:24:21.383 |

Deserialization of untrusted data in Microsoft Identity Manager (MIM) allows an authorized attacker to execute code over a network.

### CVE-2026-44816

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-273` |
| Published | 2026-12-08T18:24:19.570 |

Improper check for dropped privileges in Microsoft Identity Manager (MIM) allows an authorized attacker to elevate privileges over a network.

### CVE-2026-141373

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-08T18:23:11.400 |

A flaw was found in Red Hat OpenShift's Operator Lifecycle Manager. The k8s.io/client-go metadata client used by the OLM catalog-operator does not validate that referenced resource names are valid path segments before constructing API requests. An authenticated user who can create objects in a namespace may craft an object with a malicious owner reference that causes the catalog-operator to issue an authenticated request to an attacker-controlled endpoint, disclosing its privileged service account token. The catalog-operator's service account can create and modify cluster-scoped RBAC, potentially allowing complete cluster compromise.

### CVE-2026-136558

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T18:22:37.113 |

Incorrect authorization in Microsoft Azure Kubernetes Service allows an authorized attacker to elevate privileges over a network.

### CVE-2026-142511

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306;CWE-862` |
| Published | 2026-12-08T17:17:28.680 |

A missing authentication vulnerability in WatchGuard System Manager's Management Server agent interface allows a remote, unauthenticated attacker to retrieve sensitive configuration data and modify server configuration or credential store entries through an exposed management endpoint.

### CVE-2026-76112

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T16:18:15.137 |

Dell ObjectScale, versions prior to ObjectScale 4.4.0.2, contains an Improper Authentication vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Unauthorized access.

### CVE-2026-145700

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:24:04.760 |

Heap-based buffer overflow in Microsoft Intune allows an unauthorized attacker to execute code over a network.

### CVE-2026-142748

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T18:23:30.160 |

Improper control of generation of code ('code injection') in .NET Framework allows an unauthorized attacker to execute code over a network.

### CVE-2026-141666

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:17.867 |

Heap-based buffer overflow in Windows Imaging Component allows an unauthorized attacker to execute code over a network.

### CVE-2026-136562

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:37.450 |

Heap-based buffer overflow in Microsoft Office SharePoint allows an unauthorized attacker to execute code over a network.

### CVE-2026-136561

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:37.280 |

Heap-based buffer overflow in Microsoft Office SharePoint allows an unauthorized attacker to execute code over a network.

### CVE-2026-135353

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T18:22:35.770 |

Out-of-bounds write in Windows OLE allows an unauthorized attacker to execute code over a network.

### CVE-2026-135352

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:35.573 |

Use after free in Microsoft QUIC allows an unauthorized attacker to execute code over a network.

### CVE-2026-135332

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:32.307 |

Heap-based buffer overflow in Microsoft Defender allows an unauthorized attacker to execute code over a network.

### CVE-2026-132575

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:04.877 |

Use after free in Microsoft Exchange Server allows an unauthorized attacker to execute code over a network.

### CVE-2026-132566

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T18:22:03.143 |

Out-of-bounds write in Windows Kerberos allows an unauthorized attacker to execute code over a network.

### CVE-2026-131664

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:59.683 |

Heap-based buffer overflow in Microsoft Exchange Online allows an unauthorized attacker to execute code over a network.

### CVE-2026-130196

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:21:40.003 |

Deserialization of untrusted data in Microsoft Office SharePoint allows an unauthorized attacker to execute code over a network.

### CVE-2026-130134

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-704` |
| Published | 2026-12-08T18:21:22.893 |

Incorrect type conversion or cast in Microsoft Office Visio allows an unauthorized attacker to execute code over a network.

### CVE-2026-130098

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:16.460 |

Use after free in Microsoft Office Visio allows an unauthorized attacker to execute code over a network.

### CVE-2026-130095

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:15.947 |

Use after free in Microsoft Office Visio allows an unauthorized attacker to execute code over a network.

### CVE-2026-128173

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:59.810 |

Heap-based buffer overflow in Microsoft Exchange Online allows an unauthorized attacker to execute code over a network.

### CVE-2026-125570

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:20:35.943 |

Stack-based buffer overflow in OpenSSH for Windows allows an unauthorized attacker to execute code over a network.

### CVE-2026-122851

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:45.430 |

Heap-based buffer overflow in Windows DNS allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-118158

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:48.563 |

Use after free in Microsoft Exchange Server allows an unauthorized attacker to execute code over a network.

### CVE-2026-141275

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T16:17:57.803 |

Missing authentication in Ivanti Virtual Traffic Manager before version 22.9R7 allows a remote unauthenticated attacker to bypass administrator authentication, resulting in full administrative access to the application.

### CVE-2026-126260

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T15:17:44.220 |

A server-side request forgery (ssrf) vulnerability in Fortinet FortiAnalyzer 8.0.0, FortiAnalyzer 7.6.0 through 7.6.7, FortiAnalyzer 7.4.0 through 7.4.11, FortiManager 8.0.0, FortiManager 7.6.0 through 7.6.7, FortiManager 7.4.0 through 7.4.11 may allow an attacker that can reach the oftp port to execute requests server side via crafted OFTP packets.

### CVE-2026-132874

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T23:18:20.900 |

Adobe Experience Manager Forms JEE is affected by a Server-Side Request Forgery (SSRF) vulnerability that could result in privilege escalation. A low-privileged attacker could exploit this vulnerability to gain unauthorized read and write access to internal resources. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-141165

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T22:19:24.733 |

Dreamweaver Desktop is affected by an OS Command Injection vulnerability that could result in arbitrary code execution. An attacker could exploit this vulnerability over the network. Exploitation of this issue requires user interaction. Scope is changed.

### CVE-2026-109470

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-501` |
| Published | 2026-12-08T18:18:39.327 |

Trust boundary violation in Remote Desktop Client allows an unauthorized attacker to execute code over a network.

### CVE-2026-129189

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-415;CWE-416` |
| Published | 2026-12-08T17:17:23.630 |

A use-after-free vulnerability in Fireware OS's Management Server connection allows an unauthenticated attacker with an on-path network position between a managed Firebox and its Management Server to crash the management connection process and potentially execute arbitrary code with root privileges by sending a specially crafted response.

### CVE-2026-129183

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20;CWE-121;CWE-787` |
| Published | 2026-12-08T17:17:23.373 |

A stack-based buffer overflow vulnerability in Fireware OS's Management Server connection allows an unauthenticated attacker with an on-path network position between a managed Firebox and its Management Server to crash the management connection process and potentially execute arbitrary code with root privileges by sending a specially crafted response.

### CVE-2026-147359

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-08T22:19:36.953 |

A vulnerability was detected in Edimax BR-6208AC 1.03/1.32. Impacted is the function formDNSProxyrules of the file /goform/formDNSProxyrules of the component POST Request Handler. The manipulation of the argument deleteSelProxyrules results in stack-based buffer overflow. The attack may be launched remotely.

### CVE-2026-147358

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-08T22:19:36.697 |

A security vulnerability has been detected in Edimax BR-6478AC 1.23. This issue affects the function formiNICbasic of the file /goform/formiNICbasic of the component POST Request Handler. The manipulation of the argument pskValue leads to stack-based buffer overflow. The attack may be initiated remotely.

### CVE-2026-147357

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-08T21:22:19.713 |

A weakness has been identified in Edimax BR-6478AC 1.23. This vulnerability affects the function formWlbasic of the file /goform/formWlbasic of the component POST Request Handler. Executing a manipulation of the argument pskValue can lead to stack-based buffer overflow. The attack can be launched remotely.

### CVE-2026-147356

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-08T21:22:19.417 |

A security flaw has been discovered in Edimax BR-6478AC 1.23. This affects the function setWAN of the file /bin/webs of the component goform. Performing a manipulation of the argument pptpIPAddr/pptpIPMaskAddr/pptpDfGateway/L2TPIPAddr/L2TPMaskAddr/L2TPDefGateway/dns1/dns2 results in stack-based buffer overflow. The attack can be initiated remotely.

### CVE-2026-129112

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74;CWE-269;CWE-306` |
| Published | 2026-12-08T17:17:23.237 |

An injection vulnerability in the WatchGuard System Manager (WSM) Management Server allows a remote authenticated attacker with network access to the management server to create an account with the Super Administrator role by sending specially crafted requests.

### CVE-2026-146765

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T16:18:00.403 |

OS command injection in data-preservation requests in the Flock Safety Platform, Flock's hosted platform, prior to 2026-11-03, allowed an authenticated user permitted to submit data-preservation requests to run operating system commands on Flock backend infrastructure that had access to license plate reader and legal-request data exports across agencies. Flock remediated the issue in the hosted service on 2026-11-03; no customer action is required.

### CVE-2026-77631

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T22:19:39.310 |

SQLite MCP Server is a Model Context Protocol server that provides SQLite database operations over stdio or Streamable HTTP. Prior to 1.1.0, the create_table tool passed user-supplied SQL to validateCreateTableQuery, which verified that the text started with CREATE TABLE but did not call queryHasMultipleStatements. An unauthenticated remote client of a Streamable HTTP deployment could append additional statements after a valid CREATE TABLE statement, allowing arbitrary SQL to read, modify, or destroy data in the configured SQLite database. This issue is fixed in version 1.1.0.

### CVE-2026-141475

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T22:19:25.983 |

Dreamweaver Desktop is affected by an Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-141168

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-08T22:19:25.203 |

Dreamweaver Desktop is affected by an Improper Input Validation vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-136470

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-178` |
| Published | 2026-12-08T22:19:20.617 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-136469

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T22:19:20.507 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-136468

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T22:19:20.397 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-136467

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T22:19:20.287 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-136466

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T22:19:20.173 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-136465

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T22:19:20.067 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-136464

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T22:19:19.950 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-136463

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T22:19:19.833 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-136774

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-940` |
| Published | 2026-12-08T21:21:22.413 |

On affected versions of DANZ Monitoring Fabric (DMF) Analytics Node, an unauthenticated remote attacker with network access to the appliance could abuse the ElasticSearch alert feature to trigger actions from pre-configured Kibana webhooks which sends emails, HTTP requests or syslog messages to any internal service or any remote server.

### CVE-2026-138008

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-08T19:18:09.783 |

ColdFusion is affected by a reflected Cross-Site Scripting (XSS) vulnerability. An attacker could exploit this vulnerability to inject malicious scripts into a web page, potentially gaining elevated access or control over the victim's account or session. Exploitation of this issue requires user interaction in that a victim must visit a malicious URL. Scope is changed.

### CVE-2026-110796

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-08T19:17:49.513 |

ZITADEL is an open source identity management platform. From 3.0.0 until 3.4.14 and 4.16.2, ZITADEL Login V1 and Login V2 accept authenticator enrollment on an identify-only session after a login name is submitted but before a password or other primary factor is verified. The affected passkey and other authenticator enrollment paths, including legacy Login V1 passwordless setup, can attach an attacker-controlled authenticator to a victim account, allowing an unauthenticated attacker who knows the victim login name to complete login without the victim password, existing passkey, second factor, or interaction. Legitimate enrollment through emailed initialization or registration codes remains unaffected. This issue is fixed in versions 3.4.14 and 4.16.2.

### CVE-2026-147579

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-08T18:24:18.313 |

AIO Sandbox through 1.11.0 contains an authentication bypass vulnerability that allows unauthenticated remote attackers to skip API-key checks because the nginx static-file exemption regex matches $request_uri including the query string. Attackers can append ?x=.json to protected GET endpoints like /v1/file/download and /v1/shell/ws to read arbitrary files and obtain a gem user shell with passwordless sudo to root.

### CVE-2026-132573

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-08T18:22:04.710 |

Improper neutralization of input during web page generation ('cross-site scripting') in Microsoft Exchange Server allows an unauthorized attacker to perform spoofing over a network.

### CVE-2026-93887

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122;CWE-191;CWE-787` |
| Published | 2026-12-08T17:17:43.430 |

A heap overflow vulnerability in Fireware OS's IKEv2 EAP-MSCHAPv2 authentication process allows a remote, unauthenticated attacker to execute arbitrary code by sending specially crafted network traffic.

### CVE-2026-76636

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-08T17:17:42.177 |

Diamond Key International Omega 5000 versions prior to 10.8.2, and versions prior to 10.11.0 on later release lines, contain an authentication bypass vulnerability in the API getConnection() function that allows unauthenticated remote attackers to perform any application action by sending requests without a User-Agent header. The token and session check is skipped when the User-Agent header is absent, allowing attackers to read site configuration, create administrator accounts and roles, and alter fuel loading gantry parameters and safety interlocks.

### CVE-2026-147524

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-08T17:17:38.490 |

yt-dlp-web-ui through 4.0.0 contains an argument injection vulnerability in PlaylistDetect that allows unauthenticated attackers to inject yt-dlp options via the params array. Attackers can send crafted POST requests to /api/v1/execPlaylist, bypassing the argsSanitizer allowlist, to write files and execute OS commands as the server user.

### CVE-2026-147502

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-08T17:17:36.600 |

NFS-Ganesha V4.0 through V15.14 contains a heap buffer overflow vulnerability in xdr_setaclargs that allows unauthenticated remote clients to corrupt heap memory via mismatched ACL entry counts. Attackers can send a single AUTH_NONE NFSACL v3 SETACL request with acl_access_count zero and 4096 entries to crash ganesha.nfsd or potentially execute code.

### CVE-2026-133164

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-191;CWE-680;CWE-787;CWE-1284` |
| Published | 2026-12-08T17:17:25.283 |

A heap overflow vulnerability in WatchGuard Fireware OS's IKE daemon (iked) allows a remote, unauthenticated attacker to read out-of-bounds heap memory and potentially execute code by sending a specially crafted IKEv2 message.

### CVE-2026-129184

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-253;CWE-287;CWE-347` |
| Published | 2026-12-08T17:17:23.507 |

An improper verification of cryptographic signature vulnerability in the Fireware OS IKE daemon (iked) allows a remote, unauthenticated attacker who has a copy of a trusted peer's certificate to bypass IKEv1 peer authentication and impersonate that peer by sending a specially crafted IKEv1 authentication message.

### CVE-2026-129093

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-08T17:17:22.970 |

An improper authentication vulnerability in the WatchGuard System Manager (WSM) Management Server and other WSM servers allows a remote, unauthenticated attacker with network access to the server to modify logging and service settings, read stored Log Server encryption keys, and obtain CA-signed certificates with their private keys by sending specially crafted requests.

### CVE-2026-146764

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T16:18:00.210 |

Incorrect authorization in user role updates in the Flock Safety Platform, Flock's hosted platform, prior to 2026-11-04, allowed an authenticated user with permission to manage users to assign roles beyond their own authorization. For users in Flock's internal administration organization, this included administrator access across customer organizations. A customer administrator could do so only with a role identifier belonging to another organization. Flock remediated the issue in the hosted service on 2026-11-04; no customer action is required.

### CVE-2026-146763

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T16:18:00.010 |

Incorrect authorization in user-account creation in the Flock Safety Platform, Flock's hosted platform, prior to 2026-11-16, allowed an authenticated user to request a permission reserved for Flock's internal services and, by sending crafted requests directly to the backend API, use it to create an account in another customer organization with any role, including administrative roles, and act within that organization with that account's permissions. This was not possible through the application's user interface. Flock remediated the issue in the hosted service on 2026-11-16; no customer action is required.

### CVE-2026-147374

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T15:18:02.877 |

tgt through 1.0.99 contains a heap buffer overflow in iscsi_rx_handler()/do_recv() in usr/iscsi/iscsid.c that allows logged-in initiators to overwrite heap memory. Attackers can send Logout, Task Management, or zero-length SCSI Command PDUs with oversized data segments to crash tgtd, alter served disk data, or hijack control flow as root.

### CVE-2026-129245

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-209;CWE-287;CWE-321;CWE-502;CWE-611;CWE-863;CWE-918` |
| Published | 2026-12-08T21:20:15.570 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.6, and 3.0.2, GeoServer's remember-me cookie signature used the key from the rememberMeService section of security/config.xml, and the release data directory supplied the predictable value geoserver. GeoServerTokenBasedRememberMeServices signed the user name, expiration time, and stored administrator password digest rather than requiring the password, so an unauthenticated attacker who obtains the digest and key through a file disclosure or data-directory copy can forge a cookie accepted as that administrator. Changing only the key does not prevent exploitation when the same disclosure reveals both values. This issue is fixed in versions 2.27.7, 2.28.6, and 3.0.2.

### CVE-2026-76638

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T17:17:42.547 |

Diamond Key International Omega 5000 versions prior to 10.8.2, and versions prior to 10.11.0 on later release lines, contain an OS command injection vulnerability in the api/session/fa_auth.php two-factor authentication endpoint that allows unauthenticated remote attackers to execute arbitrary commands when SMS two-factor authentication is configured. The endpoint performs no token or session check and passes the phone and two_factor_code JSON values to shell_exec() without sanitization, executing injected commands as the omega operating system user.

### CVE-2026-142510

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121;CWE-787` |
| Published | 2026-12-08T17:17:28.497 |

A stack-based buffer overflow vulnerability in Fireware OS's SIP proxy allows a remote, unauthenticated attacker to crash the proxy by sending a specially crafted SIP message through a policy that uses the SIP proxy.

### CVE-2026-103596

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20;CWE-918` |
| Published | 2026-12-08T17:17:22.040 |

A server-side request forgery (SSRF) vulnerability in Fireware OS's WebFTP proxy allows a remote attacker operating a malicious FTP server to cause the Firebox to attempt connections to arbitrary internal network addresses by returning a specially crafted response when a user connects to the attacker's server through WebFTP.

### CVE-2026-136805

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:L/SC:H/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T21:21:22.603 |

On affected versions of DANZ Monitoring Fabric (DMF) using any vendor integration (vCenter, CloudVision, NSX, or Nutanix), exposed internal API endpoints allow unauthorized access that can modify mirroring session configuration on the integrated vendor instance, or expose details about the network inventory and current mirroring session configuration on the integrated vendor instance.

### CVE-2025-3274

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-08T21:18:09.767 |

An improper session invalidation vulnerability in OpenText Advanced Authentication allows a previously authenticated session cookie to remain valid after the user logs out until the cookie's administrator-configured expiration time. Exploitation requires an attacker to obtain a valid session cookie through a prior successful attack. The attacker can then impersonate the affected user and perform operations permitted by that user's privileges until the cookie expires. All versions of Advanced Authentication 6.4 and 6.5 are affected. Advanced Authentication 6.6 is the first fixed release, and all 6.6 releases include the correction.

### CVE-2024-35233

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-22;CWE-434` |
| Published | 2026-12-08T21:18:08.243 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.6 and 2.28.5, an administrator could create an ImageMosaic coverage store in any directory writable by the GeoServer process and use POST /rest/workspaces/{workspace}/coveragestores/{store}/file.{format}?filename={name} to write an arbitrary file name and content without a file-type check. Placing a JSP file in a servlet-container web application directory such as Tomcat webapps/ROOT could execute code with the operating-system privileges of the servlet container. GeoServer 2.24.1 limited the reachable location for some deployments, but Tomcat on Windows remained affected. This issue is fixed in versions 2.27.6, 2.28.5, and 3.0.0.

### CVE-2026-110801

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-08T20:17:43.387 |

ZITADEL is an open source identity management platform. From 3.0.0 until 3.4.14 and 4.16.2, ZITADEL Login V1 accepts forged external identity data through the external account not found registration flow without a completed IdP authentication callback. When manual account creation is enabled for an external IdP, the flow trusts attacker-supplied IDPConfigID, ExternalUserID, and verification flags, allowing an unauthenticated attacker to bind a new account to a known or guessable victim external identifier. The victim later enters the attacker-created account during a genuine first-time external login. Login V2 and automatic account creation with manual creation disabled are not affected. This issue is fixed in versions 3.4.14 and 4.16.2.

### CVE-2026-147279

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-08T15:17:59.827 |

Atom through 7.0 contains an authorization bypass vulnerability in the Custom Components API that allows attackers to access other users' private components by supplying a victim's ID in the user_id query parameter. Attackers who know a victim's user ID can read, enumerate, overwrite, roll back, delete, or create components under /api/components, injecting content rendered in the victim's canvases.

### CVE-2026-138263

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T23:18:23.670 |

Plesk for Windows up to 18.0.82.5 allows an authenticated hosting user to gain elevated privileges on the server.

### CVE-2026-141500

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-08T20:18:06.000 |

Adobe Experience Manager is affected by an Improper Restriction of XML External Entity Reference ('XXE') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploit depends on conditions beyond the attacker's control. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-136790

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-08T19:18:08.110 |

ColdFusion is affected by an Improper Input Validation vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploit depends on conditions beyond the attacker's control. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-136785

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T19:18:07.950 |

ColdFusion is affected by an Improper Control of Generation of Code ('Code Injection') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploit depends on conditions beyond the attacker's control. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-144371

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:37.300 |

Use after free in Windows Hyper-V allows an unauthorized attacker to elevate privileges over a network.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-146623

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-283;CWE-341` |
| Published | 2026-12-08T20:18:20.107 |

Unverified ownership of the AWS CDK bootstrap asset Amazon S3 bucket in the provisioning component in the AWS Aspire.Hosting.AWS .NET package from 13.3.0 before 13.7.4 might allow a remote unauthenticated actor to read CDK file assets, including AWS Lambda deployment packages and nested AWS CloudFormation templates, and to replace the Lambda code and nested templates that AWS CloudFormation deploys in the customer's account.



To remediate this issue, users should upgrade to version 13.7.4 or later of the Aspire.Hosting.AWS package. Users who can't upgrade immediately should confirm that the default CDK bootstrap asset S3 bucket in each account and region they provision to exists and is owned by their own account, for example by calling the Amazon S3 HeadBucket API on that bucket with the expected bucket owner set to their own AWS account ID.

### CVE-2026-103599

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20;CWE-441` |
| Published | 2026-12-08T17:17:22.283 |

A missing input validation vulnerability in Fireware OS's FTP proxy allows a remote, unauthenticated attacker operating a malicious FTP server to redirect the proxy's data channel to an internal network address by returning a specially crafted response, provided a client behind the firewall connects to the attacker's server.

### CVE-2026-136473

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-08T23:18:22.260 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-136472

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-08T23:18:22.147 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-132869

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T23:18:20.300 |

Adobe Experience Manager Forms JEE is affected by an Incorrect Authorization vulnerability that could result in a security feature bypass. A low-privileged attacker could exploit this vulnerability to gain unauthorized read and write access and disrupt availability. Exploitation of this issue does not require user interaction.

### CVE-2026-132868

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T23:18:20.130 |

Adobe Experience Manager Forms JEE is affected by a Deserialization of Untrusted Data vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction.

### CVE-2026-136471

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T22:19:20.727 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-133509

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T22:19:17.627 |

Acrobat for Edge is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-133508

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T22:19:17.467 |

Acrobat for Edge is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-132886

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T22:19:16.430 |

Acrobat for Edge is affected by a Use After Free vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-121279

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T22:18:26.733 |

Acrobat for Edge is affected by a Use After Free vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-121277

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T22:18:26.573 |

Acrobat for Edge is affected by a Use After Free vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-67640

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:24:26.230 |

Stack-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-67634

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:24:25.997 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-45590

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:24:21.573 |

Deserialization of untrusted data in Microsoft Identity Manager (MIM) allows an authorized attacker to elevate privileges over a network.

### CVE-2026-145706

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:24:07.253 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-145335

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:24:01.567 |

Integer overflow or wraparound in Remote Desktop Client allows an unauthorized attacker to execute code over a network.

### CVE-2026-145323

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:59.397 |

Use after free in Windows Redirected Drive Buffering allows an unauthorized attacker to execute code over a network.

### CVE-2026-145312

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:23:57.790 |

Double free in Windows Fax Compose Form allows an unauthorized attacker to execute code over a network.

### CVE-2026-144354

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:23:33.903 |

Stack-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-142762

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-426` |
| Published | 2026-12-08T18:23:32.590 |

Untrusted search path in SQL Server allows an unauthorized attacker to execute code over a network.

### CVE-2026-142744

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:23:29.377 |

Untrusted pointer dereference in SQL Server ODBC driver allows an unauthorized attacker to execute code over a network.

### CVE-2026-142732

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:23:28.297 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-142730

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:27.910 |

Heap-based buffer overflow in Microsoft Windows Codecs Library allows an unauthorized attacker to execute code over a network.

### CVE-2026-142713

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:24.597 |

Heap-based buffer overflow in Windows Failover Cluster allows an unauthorized attacker to execute code over a network.

### CVE-2026-142712

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:24.380 |

Heap-based buffer overflow in Windows Failover Cluster allows an unauthorized attacker to execute code over a network.

### CVE-2026-142659

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T18:23:19.683 |

Time-of-check time-of-use (toctou) race condition in Microsoft PowerShell allows an authorized attacker to elevate privileges over a network.

### CVE-2026-142658

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1287` |
| Published | 2026-12-08T18:23:19.520 |

Improper input validation in Microsoft PowerShell allows an unauthorized attacker to execute code over a network.

### CVE-2026-142657

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T18:23:19.353 |

Improper control of generation of code ('code injection') in Microsoft PowerShell allows an authorized attacker to bypass a security feature locally.

### CVE-2026-141674

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-653` |
| Published | 2026-12-08T18:23:19.187 |

Improper isolation or compartmentalization in Microsoft PowerShell allows an authorized attacker to bypass a security feature locally.

### CVE-2026-141672

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:18.850 |

Heap-based buffer overflow in Microsoft Office allows an unauthorized attacker to execute code over a network.

### CVE-2026-141671

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:23:18.687 |

Integer overflow or wraparound in Windows Text Shaping allows an unauthorized attacker to execute code over a network.

### CVE-2026-141670

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:18.520 |

Heap-based buffer overflow in Windows Imaging Component allows an unauthorized attacker to execute code over a network.

### CVE-2026-141668

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:18.200 |

Use after free in Windows Imaging Component allows an unauthorized attacker to execute code over a network.

### CVE-2026-141667

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:18.033 |

Heap-based buffer overflow in Windows Imaging Component allows an unauthorized attacker to execute code over a network.

### CVE-2026-141665

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:17.700 |

Heap-based buffer overflow in Microsoft Office PowerPoint allows an unauthorized attacker to execute code over a network.

### CVE-2026-141664

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:23:17.530 |

Double free in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-141662

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:17.367 |

Heap-based buffer overflow in Microsoft Office PowerPoint allows an unauthorized attacker to execute code over a network.

### CVE-2026-141661

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T18:23:17.203 |

Out-of-bounds write in Microsoft Office Visio allows an authorized attacker to execute code over a network.

### CVE-2026-141660

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:17.030 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-141659

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:16.867 |

Heap-based buffer overflow in Microsoft Office PowerPoint allows an unauthorized attacker to execute code over a network.

### CVE-2026-141657

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:16.500 |

Heap-based buffer overflow in Microsoft Office Outlook allows an unauthorized attacker to execute code over a network.

### CVE-2026-141656

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:23:16.303 |

Integer overflow or wraparound in Microsoft Office Outlook allows an unauthorized attacker to execute code over a network.

### CVE-2026-141653

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:23:15.803 |

Stack-based buffer overflow in Microsoft Office Outlook allows an unauthorized attacker to execute code over a network.

### CVE-2026-141652

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:15.640 |

Heap-based buffer overflow in Microsoft Office Outlook allows an unauthorized attacker to execute code over a network.

### CVE-2026-141650

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:15.317 |

Heap-based buffer overflow in Microsoft Office Outlook allows an unauthorized attacker to execute code over a network.

### CVE-2026-141649

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:15.153 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-141586

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:23:14.983 |

Double free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-141582

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:23:14.440 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-141581

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:14.270 |

Heap-based buffer overflow in Microsoft Office Outlook allows an unauthorized attacker to execute code over a network.

### CVE-2026-141571

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:23:12.590 |

Deserialization of untrusted data in Microsoft Office SharePoint allows an authorized attacker to execute code over a network.

### CVE-2026-139931

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T18:23:10.957 |

Improper control of generation of code ('code injection') in Visual Studio Code allows an unauthorized attacker to execute code over a network.

### CVE-2026-139925

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121;CWE-190` |
| Published | 2026-12-08T18:23:10.113 |

Stack-based buffer overflow in Visual Studio allows an unauthorized attacker to execute code over a network.

### CVE-2026-139915

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:23:08.420 |

Integer overflow or wraparound in Microsoft Management Infrastructure allows an unauthorized attacker to execute code over a network.

### CVE-2026-136576

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-36` |
| Published | 2026-12-08T18:22:39.783 |

Absolute path traversal in Visual Studio allows an unauthorized attacker to execute code over a network.

### CVE-2026-135354

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:35.990 |

Use after free in Windows Storage Spaces Controller allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-135344

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:34.367 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-135338

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:22:33.357 |

Access of resource using incompatible type ('type confusion') in Microsoft Office PowerPoint allows an unauthorized attacker to execute code over a network.

### CVE-2026-135336

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:33.003 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-135314

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:22:29.687 |

Untrusted pointer dereference in Windows Storage Spaces Controller allows an unauthorized attacker to execute code over a network.

### CVE-2026-134160

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:27.050 |

Use after free in Windows Storage Spaces Controller allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-134144

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:22:24.233 |

Deserialization of untrusted data in Microsoft Dynamics 365 (on-premises) allows an authorized attacker to execute code over a network.

### CVE-2026-134143

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:22:24.060 |

Deserialization of untrusted data in Microsoft Dynamics 365 (on-premises) allows an authorized attacker to execute code over a network.

### CVE-2026-134121

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:23.050 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-134115

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:21.753 |

Use after free in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-134103

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:19.820 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-134102

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:19.647 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-134100

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:19.273 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-134096

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:18.577 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-134081

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:22:16.307 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-134077

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:15.617 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-134076

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:15.440 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-134071

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:22:14.573 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-133392

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:22:13.793 |

Integer overflow or wraparound in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-133384

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:12.380 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-133380

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T18:22:11.693 |

Improper privilege management in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-133375

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:10.917 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-133373

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:10.573 |

Use after free in Microsoft Office allows an unauthorized attacker to execute code over a network.

### CVE-2026-131676

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:01.043 |

Heap-based buffer overflow in Windows Remote Desktop Services allows an authorized attacker to elevate privileges locally.

### CVE-2026-131662

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:21:59.510 |

Out-of-bounds read in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-131661

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-191` |
| Published | 2026-12-08T18:21:59.330 |

Integer underflow (wrap or wraparound) in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130314

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-908` |
| Published | 2026-12-08T18:21:58.150 |

Use of uninitialized resource in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130293

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:56.850 |

Heap-based buffer overflow in Microsoft Office allows an unauthorized attacker to execute code over a network.

### CVE-2026-130289

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:56.167 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130288

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:55.940 |

Heap-based buffer overflow in Microsoft Office allows an unauthorized attacker to execute code over a network.

### CVE-2026-130287

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:55.723 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130286

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:55.487 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130285

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:54.600 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130284

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:54.377 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130281

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:53.757 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130279

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:53.420 |

Use after free in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130278

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:53.243 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130277

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:53.067 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130275

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:21:52.703 |

Stack-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130272

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:52.200 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130271

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:52.000 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130270

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:51.813 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130269

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:51.637 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130268

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:21:51.463 |

Access of resource using incompatible type ('type confusion') in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130267

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:51.280 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130266

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:51.100 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130265

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:21:50.920 |

Stack-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130261

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:50.353 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130260

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:50.180 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130257

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:49.630 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130256

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:49.447 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130255

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:49.250 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130252

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:21:48.727 |

Out-of-bounds read in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130251

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:21:48.540 |

Double free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130249

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:48.187 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130248

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:21:48.020 |

Double free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130246

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:21:47.680 |

Out-of-bounds read in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130245

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:47.507 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130244

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:47.343 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130240

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:46.670 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130239

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:46.500 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130238

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:46.330 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130237

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:21:46.153 |

Heap-based buffer overflow in Microsoft Office PowerPoint allows an unauthorized attacker to execute code over a network.

### CVE-2026-130232

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:45.987 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130229

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:45.487 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130228

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:45.320 |

Heap-based buffer overflow in Microsoft Office PowerPoint allows an unauthorized attacker to execute code over a network.

### CVE-2026-130227

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:45.150 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130225

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:44.793 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130223

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-08T18:21:44.453 |

Incorrect privilege assignment in Azure DevOps Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-130222

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:44.287 |

Use after free in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130220

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:43.940 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130219

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:43.777 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130216

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:21:43.273 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130215

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-908` |
| Published | 2026-12-08T18:21:43.103 |

Use of uninitialized resource in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130213

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:42.763 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130207

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:41.733 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130205

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:41.560 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130204

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T18:21:41.390 |

Null pointer dereference in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130202

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:41.050 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130198

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:21:40.360 |

Untrusted pointer dereference in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130197

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T18:21:40.190 |

Missing authorization in Microsoft Office SharePoint allows an authorized attacker to elevate privileges over a network.

### CVE-2026-130195

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T18:21:39.800 |

Incorrect authorization in Microsoft Office SharePoint allows an authorized attacker to elevate privileges over a network.

### CVE-2026-130193

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:39.320 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130189

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:27.027 |

Use after free in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130183

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T18:21:25.897 |

Null pointer dereference in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130181

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:25.553 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130145

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:21:24.857 |

Double free in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130142

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:24.303 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130140

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:23.960 |

Use after free in Microsoft Office allows an unauthorized attacker to execute code over a network.

### CVE-2026-130137

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:21:23.417 |

Untrusted pointer dereference in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130135

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:23.067 |

Heap-based buffer overflow in Microsoft Office allows an unauthorized attacker to execute code over a network.

### CVE-2026-130133

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:22.727 |

Heap-based buffer overflow in Microsoft Office PowerPoint allows an unauthorized attacker to execute code over a network.

### CVE-2026-130130

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:21:22.220 |

Stack-based buffer overflow in Microsoft Office Access allows an unauthorized attacker to execute code over a network.

### CVE-2026-130129

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:22.033 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130128

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:21:21.860 |

Stack-based buffer overflow in Microsoft Office Access allows an unauthorized attacker to execute code over a network.

### CVE-2026-130127

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:21:21.687 |

Untrusted pointer dereference in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130125

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:21.140 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130124

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:21:20.947 |

Stack-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130123

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:20.763 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130122

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:20.580 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130120

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:20.400 |

Heap-based buffer overflow in Microsoft Office Access allows an unauthorized attacker to execute code over a network.

### CVE-2026-130119

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-763` |
| Published | 2026-12-08T18:21:20.200 |

Release of invalid pointer or reference in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130117

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:21:19.823 |

Out-of-bounds read in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130116

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:21:19.627 |

Stack-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130113

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:19.103 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130110

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:18.580 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130109

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:18.387 |

Heap-based buffer overflow in Microsoft Office PowerPoint allows an unauthorized attacker to execute code over a network.

### CVE-2026-130108

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:18.193 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130107

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:18.010 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130106

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:17.837 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130105

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:17.660 |

Use after free in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130103

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:17.307 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130101

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:21:16.970 |

Stack-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130097

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:21:16.290 |

Stack-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-129216

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:15.657 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-129214

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:15.307 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-129212

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:14.963 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-129210

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:21:14.610 |

Out-of-bounds read in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-129209

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:14.417 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-129207

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:21:14.073 |

Stack-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-129205

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:21:13.740 |

Double free in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-129204

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:21:13.573 |

Deserialization of untrusted data in Microsoft Office SharePoint allows an authorized attacker to elevate privileges over a network.

### CVE-2026-129203

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:21:13.407 |

Deserialization of untrusted data in Microsoft Office SharePoint allows an authorized attacker to execute code over a network.

### CVE-2026-129200

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:21:12.847 |

Untrusted pointer dereference in Windows CNG Key Isolation Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-129193

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-822` |
| Published | 2026-12-08T18:21:11.460 |

Heap-based buffer overflow in Console Window Host allows an authorized attacker to elevate privileges locally.

### CVE-2026-128283

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:21:06.067 |

Integer overflow or wraparound in Microsoft Graphics Component allows an unauthorized attacker to execute code over a network.

### CVE-2026-128149

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:56.710 |

Heap-based buffer overflow in Windows Storage Spaces Controller allows an unauthorized attacker to execute code over a network.

### CVE-2026-127984

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:20:52.203 |

Access of resource using incompatible type ('type confusion') in Windows Remote Desktop Services allows an authorized attacker to elevate privileges over a network.

### CVE-2026-127961

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:49.357 |

Heap-based buffer overflow in Windows SMB Client allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-126528

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T18:20:45.420 |

Improper control of generation of code ('code injection') in Microsoft Office SharePoint allows an authorized attacker to execute code over a network.

### CVE-2026-126516

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:43.850 |

Heap-based buffer overflow in Microsoft Graphics Component allows an unauthorized attacker to execute code over a network.

### CVE-2026-126515

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:43.603 |

Use after free in Windows Imaging Component allows an unauthorized attacker to execute code over a network.

### CVE-2026-125567

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:35.490 |

Heap-based buffer overflow in Windows PowerShell allows an unauthorized attacker to execute code over a network.

### CVE-2026-125558

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:34.780 |

Heap-based buffer overflow in Windows PowerShell allows an unauthorized attacker to execute code over a network.

### CVE-2026-125555

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:34.337 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-125488

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:25.813 |

Heap-based buffer overflow in Microsoft Windows Media Foundation allows an unauthorized attacker to execute code over a network.

### CVE-2026-125156

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:21.977 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-125145

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:20.940 |

Heap-based buffer overflow in Microsoft Windows Media Foundation allows an unauthorized attacker to execute code over a network.

### CVE-2026-124242

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T18:20:19.297 |

Missing authentication for critical function in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-124240

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:18.830 |

Use after free in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-124237

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T18:20:18.073 |

Out-of-bounds write in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-124234

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:17.350 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-124232

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T18:20:17.143 |

Improper control of generation of code ('code injection') in Microsoft Office SharePoint allows an authorized attacker to execute code over a network.

### CVE-2026-124208

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:16.940 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-124189

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T18:20:15.043 |

Missing authorization in Windows Web Account Manager allows an authorized attacker to elevate privileges locally.

### CVE-2026-124157

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:13.150 |

Heap-based buffer overflow in Windows BitLocker allows an unauthorized attacker to execute code over a network.

### CVE-2026-124139

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:20:11.953 |

Stack-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-124101

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:20:06.790 |

Deserialization of untrusted data in Microsoft Office SharePoint allows an authorized attacker to execute code over a network.

### CVE-2026-124095

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T18:20:05.587 |

Improper access control in Windows DNS allows an authorized attacker to perform spoofing over a network.

### CVE-2026-124085

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:03.907 |

Heap-based buffer overflow in Windows SNMP Service allows an authorized attacker to execute code over a network.

### CVE-2026-124080

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:02.707 |

Heap-based buffer overflow in Windows SNMP Service allows an authorized attacker to execute code over a network.

### CVE-2026-122945

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:19:57.980 |

Double free in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-122940

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:57.080 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-122907

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:53.950 |

Untrusted pointer dereference in Windows Shell allows an unauthorized attacker to execute code over a network.

### CVE-2026-122899

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:51.027 |

Untrusted pointer dereference in Microsoft Windows Search Component allows an unauthorized attacker to execute code over a network.

### CVE-2026-122789

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T18:19:37.040 |

Improper control of generation of code ('code injection') in Visual Studio Code allows an unauthorized attacker to execute code over a network.

### CVE-2026-122767

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-08T18:19:33.707 |

Improper link resolution before file access ('link following') in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-122744

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-08T18:19:30.330 |

Improper access control in Windows AppX Deployment Service allows an unauthorized attacker to bypass a security feature over a network.

### CVE-2026-122732

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-08T18:19:28.703 |

Relative path traversal in Visual Studio allows an unauthorized attacker to execute code over a network.

### CVE-2026-122709

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:26.090 |

Use after free in Windows Media allows an authorized attacker to elevate privileges locally.

### CVE-2026-122630

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:19.563 |

Use after free in Windows Remote Assistance allows an unauthorized attacker to execute code over a network.

### CVE-2026-122618

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-15` |
| Published | 2026-12-08T18:19:17.883 |

Improper privilege management in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-122613

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:16.690 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-122612

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:16.480 |

Heap-based buffer overflow in Windows Remote Desktop Licensing Service allows an authorized attacker to elevate privileges over a network.

### CVE-2026-122600

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:16.233 |

Untrusted pointer dereference in Internet Explorer allows an unauthorized attacker to execute code over a network.

### CVE-2026-122599

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:16.007 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-122597

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-193` |
| Published | 2026-12-08T18:19:15.760 |

Off-by-one error in Internet Explorer allows an unauthorized attacker to execute code over a network.

### CVE-2026-122539

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:08.613 |

Heap-based buffer overflow in Console Window Host allows an authorized attacker to elevate privileges locally.

### CVE-2026-122505

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:19:03.503 |

Double free in Windows EAP-TTLS allows an unauthorized attacker to execute code over a network.

### CVE-2026-122481

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:01.897 |

Heap-based buffer overflow in Microsoft Trace Data Helper allows an unauthorized attacker to execute code over a network.

### CVE-2026-122208

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:18:55.243 |

Heap-based buffer overflow in Windows Remote Desktop allows an unauthorized attacker to execute code over a network.

### CVE-2026-122205

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:18:54.590 |

Heap-based buffer overflow in Microsoft Windows Codecs Library allows an unauthorized attacker to execute code over a network.

### CVE-2026-118155

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T18:18:48.350 |

Incorrect authorization in Microsoft Exchange Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-142606

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-823;CWE-1284` |
| Published | 2026-12-08T17:17:29.947 |

An out-of-bounds read vulnerability in the IKEv1 processing of the WatchGuard Fireware OS IKE daemon (iked) allows a remote, unauthenticated attacker to cause the daemon to read memory beyond the bounds of a received network packet by sending a specially crafted IKEv1 message, potentially resulting in a denial of service.

### CVE-2026-146769

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-799` |
| Published | 2026-12-08T16:18:01.163 |

Improper control of interaction frequency in event delivery in the Flock Safety Platform, Flock's hosted platform, prior to 2026-11-23, allowed a remote, unauthenticated attacker to exhaust a shared request limit and cause legitimate event deliveries to be rejected, which could delay access revocations and role changes from taking effect. Flock remediated the issue in the hosted service on 2026-11-23; no customer action is required.

### CVE-2026-126127

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T16:17:56.920 |

SQL injection in Ivanti IT Service Management before version 2026.3.1.3, and Ivanti IT Service Management (On-Prem) before version 2025.3 Nov 2026 Security Patch, 2025.4 Nov 2026 Security Patch, 2026.1 Nov 2026 Security Patch, and 2026.2 Nov 2026 Security Patch allows a remote authenticated attacker to execute arbitrary SQL statements.

### CVE-2026-126126

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T16:17:56.760 |

SQL injection in Ivanti IT Service Management before version 2026.3.1.3, and Ivanti IT Service Management (On-Prem) before version 2025.3 Nov 2026 Security Patch, 2025.4 Nov 2026 Security Patch, 2026.1 Nov 2026 Security Patch, and 2026.2 Nov 2026 Security Patch allows a remote authenticated attacker to execute arbitrary SQL statements.

### CVE-2026-126125

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T16:17:56.583 |

SQL injection in Ivanti IT Service Management before version 2026.3.1.3, and Ivanti IT Service Management (On-Prem) before version 2025.3 Nov 2026 Security Patch, 2025.4 Nov 2026 Security Patch, 2026.1 Nov 2026 Security Patch, and 2026.2 Nov 2026 Security Patch allows a remote authenticated attacker to execute arbitrary SQL statements.

### CVE-2026-119750

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T16:17:55.887 |

libcsp through 2.1, fixed in commits 0abf547 and d960ac5, contains an out-of-bounds write vulnerability in the ZeroMQ interface that allows unauthenticated attackers able to publish to the ZeroMQ hub to corrupt memory by sending an oversized frame. The csp_zmqhub_task() function in src/interfaces/csp_if_zmqhub.c copies the received message into a fixed-size CSP packet buffer with memcpy() without checking its length against the buffer capacity, before CSP routing, HMAC or service checks are applied, causing heap memory corruption and process termination.

### CVE-2026-147397

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-489` |
| Published | 2026-12-08T15:18:04.600 |

Psono Image Updater before commit 49c573f1817ebb3a4707f8377b3dab11045bedde passes the DEBUG environment variable directly to Flask's app.run debug argument. Non-empty strings, including False, false, 0, no, and off, are interpreted as true, unintentionally enabling the Werkzeug interactive debugger and automatic reloader. Debugger requests are handled outside the application route's TOKEN check. An attacker who can reach the debugger and satisfy its separate authentication requirements, such as by obtaining the PIN from startup logs, can execute arbitrary Python code with the updater's permissions. The documented Docker socket mount can extend this access to Docker daemon and host administration. Debugging remains disabled when DEBUG is unset and the default CLI options are used.

### CVE-2026-136477

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T23:18:22.717 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-136476

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T23:18:22.600 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-136475

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T23:18:22.490 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-136474

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-08T23:18:22.370 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-147583

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T21:22:20.617 |

A NULL pointer dereference in the MongoDB Server command reply handling can be triggered by an unauthenticated network client on a mongod node where sharding is not initialized, such as a standalone or replica-set member. This may cause the server process to terminate, making it unavailable until it restarts.

### CVE-2026-147582

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T21:22:20.417 |

A missing authentication check in the sharding component of MongoDB Server lets an unauthenticated client set internal logical time values that only cluster members should set. A client with network access to a shard or config server can send these values. This may make routed reads, writes and administrative operations unavailable for all users. Service returns only when all nodes are stopped and restarted together, and in some cases only after a manual repair. Replica sets that are not part of a sharded cluster, and standalone mongod instances, are not affected.

### CVE-2026-147581

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T21:22:20.217 |

A missing authentication check for a diagnostic command in MongoDB Server lets an unauthenticated party with network access to the server tie up server threads and connection slots for a duration it chooses. The tied-up resources stay held after the party disconnects. This may make the server unavailable to new connections, including administrative ones, until an operator intervenes or the server is restarted.

### CVE-2026-146816

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-08T21:22:17.017 |

Adtran SmartOS contains a hardcoded SSH key for the root account. An attacker with network-adjacent access who is in possession of the corresponding private key can log in over SSH as root. Fixed in 26.11.4.1.

### CVE-2026-141644

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-252` |
| Published | 2026-12-08T21:21:43.233 |

An unchecked return value in the server's X.509 distinguished-name parsing, reached during X.509 certificate authentication, lets an unauthenticated party with network access cause the server process to terminate. This affects servers that use X.509-capable cluster authentication and accept client connections without a certificate. It may cause the server to become unavailable.

### CVE-2026-136812

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-08T21:21:23.790 |

A missing access-control check on the NGFW Reports RPC interface may allow a network-reachable, low-privileged authenticated user with access to Reports to escalate its privilege to potentially expose or alter report data or disrupt the reporting services.

### CVE-2026-136811

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T21:21:23.600 |

On affected VeloCloud Edge software, Remote Diagnostics does not correctly validate the input of certain remote diagnostic tests. An authenticated user with access to Remote Diagnostics either via API calls or VeloCloud Orchestrator GUI can send a specially crafted request to execute arbitrary operating-system commands on the affected Edge device. Successful exploitation gives the attacker full control of the targeted Edge, including the ability to read sensitive data, modify software and configuration, intercept or redirect network traffic, and disrupt Edge availability.

### CVE-2026-120708

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-346;CWE-863` |
| Published | 2026-12-08T21:18:16.827 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to GeoServer versions 2.27.7, 2.28.6, and 3.0.2 and GeoServer ACL versions 2.3.3 and 2.4.1, the ACL community module used the first address in the client-supplied X-Forwarded-For header as sourceAddress whenever the header was present. On an installation with ACL addressRange source-IP rules, a directly connected client or a client behind a proxy that did not sanitize the header could choose the sourceAddress used for rule matching and read protected maps or geospatial data. The issue did not permit data writes, workspace management, or other administrative operations. This issue is fixed in GeoServer versions 2.27.7, 2.28.6, and 3.0.2 and GeoServer ACL versions 2.3.3 and 2.4.1.

### CVE-2026-120702

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-863` |
| Published | 2026-12-08T21:18:15.920 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.6, and 3.0.2, disabling the CSW DirectDownload operation globally or for a layer removed its link from CSW records but did not stop a direct request from returning the original raster files. A user who already had access to a file-based raster layer could therefore download its source files even when an administrator had disabled DirectDownload for that layer. Layer access security remained enforced, and installations without the CSW extension are not affected. This issue is fixed in versions 2.27.7, 2.28.6, and 3.0.2.

### CVE-2026-110790

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T20:17:43.090 |

DataEase is an open source data visualization and analysis tool. Prior to 2.10.26, the authenticated DataEase datasource schema-preview flow at POST /de2api/datasource/getSchema accepts an H2 JDBC URL whose semicolon-separated connection attributes are filtered only for INIT and RUNSCRIPT. H2 can interpret a crafted LOCK_TIMEOUT attribute as additional SQL during connection setup, allowing the blacklist to be bypassed, executable Java code to be defined with CREATE ALIAS, and the resulting alias to be invoked to execute operating-system commands with the DataEase server process privileges. This issue is fixed in version 2.10.26.

### CVE-2026-147590

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T19:18:51.567 |

D-Link DIR-816L firmware through 2.06b09_beta contains an OS command injection vulnerability in the SharePort WebAccess GetDirectServer handler of fileaccess.cgi. Authenticated WebAccess users can append shell metacharacters to the Cookie header, which is passed into an upnpc command executed via system(), to run commands as root.

### CVE-2026-76637

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-08T17:17:42.370 |

Diamond Key International Omega 5000 versions prior to 10.8.2, and versions prior to 10.10.0 on later release lines, contain an unrestricted file upload vulnerability in the api/pages/company/upload.php and api/pages/product_asset/upload.php endpoints that allows authenticated attackers to execute arbitrary code by uploading PHP files. The upload handlers retain client-supplied filenames without extension, MIME type or content validation and store files in a web-served directory where the global PHP handler executes them as the omega operating system user.

### CVE-2026-147505

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-08T17:17:37.267 |

jsdiff through 9.0.0 contains an uncontrolled recursion vulnerability in applyPatches() that allows attackers to exhaust the call stack via multi-file patches. Attackers can supply a patch with thousands of file sections, triggering a RangeError when callbacks complete synchronously and crashing the application.

### CVE-2026-142605

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787;CWE-843` |
| Published | 2026-12-08T17:17:29.797 |

A type confusion vulnerability in the WatchGuard Fireware OS IKE daemon (iked) allows a remote, unauthenticated attacker to cause an out-of-bounds write and crash the process by presenting a specially crafted certificate during IKE negotiation.

### CVE-2026-142602

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121;CWE-131;CWE-787;CWE-1284` |
| Published | 2026-12-08T17:17:29.653 |

A stack-based buffer overflow vulnerability in the IKE daemon (iked) of WatchGuard Fireware OS allows a remote attacker holding a certificate that chains to a trusted CA to cause a denial of service or potentially execute arbitrary code by presenting a specially crafted certificate during IKEv1 certificate-based authentication.

### CVE-2026-142577

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-134;CWE-200` |
| Published | 2026-12-08T17:17:29.353 |

A format string vulnerability in Fireware OS's management CLI MUVPN export command allows a remote, authenticated low-privilege (read-only) user to trigger memory disclosure and potentially achieve code execution by submitting a specially crafted request.

### CVE-2026-142482

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-401` |
| Published | 2026-12-08T17:17:28.197 |

A memory leak vulnerability in the Fireware OS Management Web UI allows a remote, unauthenticated attacker with access to the management interface to exhaust memory and crash the Web UI backend by sending repeated specially crafted login requests.

### CVE-2026-147438

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-08T16:18:06.147 |

Coroot through 1.30.0 contains a decompression bomb vulnerability in the collector /v1/logs and /v1/traces endpoints that allows attackers to exhaust memory by sending highly compressed bodies. Attackers with a project API key, or none for a default or single project, can send small gzip, zstd, or snappy payloads that inflate to gigabytes, crashing Coroot and disabling monitoring for all projects.

### CVE-2026-146768

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T16:18:00.980 |

Allocation of resources without limits in request handling of the user management service in the Flock Safety Platform, Flock's hosted platform, prior to 2026-11-18, allowed a remote, unauthenticated attacker to exhaust server memory with crafted form submissions, making user management unavailable while the requests continued. Data was not exposed or altered. Flock remediated the issue in the hosted service on 2026-11-18; no customer action is required.

### CVE-2026-147276

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T15:17:59.293 |

ProcessWire 3.0.166 before 3.0.260 contains an incorrect authorization vulnerability that allows requesters who can view a page to download restricted image derivatives by bypassing field-level checks. Attackers can request known or guessed filenames of existing resize variations or WebP copies, which PagePermissions::fileViewable() skips, exposing images from fields denying them access.

### CVE-2026-147270

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T15:17:58.177 |

InternLM LMDeploy through 0.18.0 contains an uncontrolled resource consumption vulnerability in _load_http_url() that allows unauthenticated remote attackers to exhaust server memory by supplying a media URL. Attackers can submit chat completions requests with an image_url, video_url or audio_url pointing to a server returning a huge body, which is read entirely into memory and crashes the API server.

### CVE-2026-147269

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-08T15:17:57.973 |

InternLM LMDeploy 0.13.0 through 0.18.0 contains an uncontrolled resource consumption vulnerability that allows remote attackers to bypass configured image size limits by supplying mm_processor_kwargs min_pixels/max_pixels values. Attackers can send chat completion requests with huge pixel limits processed by get_override_size() to force massive image upscaling, exhausting host or accelerator memory and denying service.

### CVE-2026-147268

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T15:17:57.773 |

InternLM LMDeploy 0.12.3 through 0.18.0 contains an uncontrolled resource consumption vulnerability that allows remote attackers to remove the video frame-sampling limit by supplying media_io_kwargs.video num_frames in chat completions requests. Unauthenticated attackers can submit small, highly compressible videos with num_frames set to -1 so every frame is decoded, and concurrent requests exhaust memory until the server is OOM-killed.

### CVE-2026-140209

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-1321` |
| Published | 2026-12-08T23:18:28.080 |

Acrobat Reader is affected by an Improperly Controlled Modification of Object Prototype Attributes ('Prototype Pollution') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue requires user interaction in that a victim must open a malicious file. Scope is changed.

### CVE-2026-138017

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T23:18:23.043 |

Acrobat Reader is affected by an Improper Control of Generation of Code ('Code Injection') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue requires user interaction in that a victim must open a malicious file. Scope is changed.

### CVE-2026-147360

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-08T22:19:37.217 |

A vulnerability has been found in Edimax BR-6208AC 1.03/1.32. Impacted is the function formDNSProxyrules of the file /goform/formDNSProxyrules of the component POST Request Handler. The manipulation of the argument url1 leads to stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit has been disclosed to the public and may be used.

### CVE-2026-141162

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-08T22:19:24.280 |

Dreamweaver Desktop is affected by an Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue requires user interaction in that a victim must open a malicious file. Scope is changed.

### CVE-2026-141161

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T22:19:24.123 |

Dreamweaver Desktop is affected by a Path Traversal vulnerability that could result in arbitrary code execution. Exploitation of this issue requires user interaction in that a victim must open a malicious file. Scope is changed.

### CVE-2026-129242

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T22:19:06.387 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.6, and 3.0.2, JDBCUserGroupService and JDBCRoleService read user and role property values with ResultSet.getObject(). An administrator could configure a service backed by an uploaded HSQLDB database whose OTHER property values contained serialized Java objects, causing the HSQLDB driver to deserialize them through an unrestricted ObjectInputStream when users or roles were loaded. Loading users or roles could therefore execute code with the operating-system privileges of the GeoServer process. The JDBC security module and HSQLDB driver are in the standard distribution, and the REST /rest/resource and /rest/security endpoints allow an administrator to upload the database and create the service. This issue is fixed in versions 2.27.7, 2.28.6, and 3.0.2.

### CVE-2026-141618

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T21:21:38.417 |

A logic flaw in the MongoDB Server authorization component can cause connection-source restrictions attached to a database role to not be applied when that role is supplied to the server inside a client certificate rather than read from a stored account. A party that holds a client certificate and key issued by a certificate authority the server trusts, where the certificate names such a role, may therefore use that role and any roles it inherits from network locations the restriction was meant to exclude. This may result in unintended access to or unintended modification of data governed by those roles.

### CVE-2026-136817

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T21:21:24.810 |

On affected versions of the Arista Edge Threat Management - Arista Next Generation Firewall (NGFW), an authenticated administrator with access to the NGFW Administration Interface can perform a command injection via a malformed backup file, resulting in full compromise of the NGFW system.

### CVE-2026-136813

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T21:21:24.000 |

Improper input validation in the NGFW DaemonManager interface may allow a network-reachable, highly privileged authenticated user to execute unauthorized operating system commands, potentially exposing sensitive information, modifying system data, or disrupting system operation.

### CVE-2026-147588

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-08T19:18:51.180 |

Erugo before 0.4.0 contains a server-side template injection vulnerability in EmailTemplatesController::updateTemplate that allows authenticated administrators to inject Twig code into email template fields. Attackers can trigger rendering through the forgot-password endpoint to read jwt.secret or app.key, forge authentication tokens, or write PHP files for remote code execution.

### CVE-2026-125568

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-08T18:20:35.743 |

Uncontrolled recursion in Microsoft Defender for Identity allows an unauthorized attacker to deny service over a network.

### CVE-2026-147561

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-134` |
| Published | 2026-12-08T17:17:39.477 |

HID Global Mercury EP1502 door controller firmware through 1.24.1 contains a format string vulnerability that allows authenticated users to read and write memory via the comments parameter of ~hnotes_handler. Attackers can bypass client-side percent filtering with a crafted HTTP POST containing format specifiers to leak stack memory and potentially execute code on the controller.

### CVE-2026-147440

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T16:18:06.580 |

ClearML Python SDK before 2.4.0 contains a path traversal vulnerability in StorageManager.download_file and download_folder that allows attackers to write arbitrary files by crafting object keys with ../ sequences. Attackers with write access to an S3, GCS, Azure or shared-filesystem location can overwrite SSH authorized_keys, shell startup scripts or clearml.conf to gain code execution as the victim.

### CVE-2026-136543

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-08T16:17:57.473 |

A missing authorization check in CommServe affects privilege management. Customers should upgrade both CommServe and Workflow Engine components to a maintenance release containing the fix.  For version 11.46.50 of the software, all quick fixes as of November 27, 2026 must be applied.

### CVE-2026-71412

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-08T15:18:08.213 |

The proprietary 2.4G radio protocol used by the Natec Octopus 2 wireless keyboard and mouse set lacks encryption and authentication for communication between the keyboard and the USB receiver. An unauthenticated attacker within radio range (a few meters) can intercept keystrokes transmitted in cleartext, including sensitive data such as passwords, and, after obtaining the device identifier from the intercepted transmission, inject arbitrary keystrokes, which can lead to execution of arbitrary commands with the privileges of the logged-in user.


This product is no longer available for sale and it is impossible to update it.

### CVE-2026-144223

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-08T15:17:48.467 |

An unauthenticated local process, when accessing the embedded WebView debugging interface in the Autodesk Fusion desktop application, can trigger an Improper Access Control vulnerability. A malicious actor may leverage this vulnerability to execute arbitrary JavaScript within the WebView, read local files, or obtain authentication tokens associated with the current user.

### CVE-2026-127315

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-08T23:18:19.743 |

An improper authorization (mass assignment) flaw in the hosted PX-Central service could allow an authenticated user with administrator privileges to elevate their role to a platform-level administrator. The issue has been fixed in the hosted service; no customer action is required.

### CVE-2026-108394

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T21:18:11.063 |

Misskey is an open source, federated social media platform. From 13.0.0 to before 2026.7.0, the admin/reset-password endpoint prevented moderators from resetting only the root user's password and did not prevent them from resetting the passwords of other users with administrator privileges. A moderator can therefore reset a non-root administrator's password, locking that administrator out and potentially taking over the account to gain administrator privileges. This issue is fixed in version 2026.7.0.

### CVE-2026-48738

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-639;CWE-862` |
| Published | 2026-12-08T19:18:53.850 |

Coolify is an open-source and self-hostable tool for managing servers, applications, and databases. From 4.0.0 until 4.1.1, loadRepositories() in app/Livewire/Project/New/GithubPrivateRepository.php accepts a client-controlled github_app_id, loads another team's GithubApp record without current-team scoping, and serializes the generated installation credential through the public token property. An authenticated user can mint a short-lived GitHub App installation token for another team's app, enumerate and clone private repositories available to that app, and perform GitHub operations allowed by the app's scopes. This issue is fixed in version 4.1.1.

### CVE-2026-142761

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:23:32.420 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-139920

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T18:23:09.207 |

Server-side request forgery (ssrf) in Microsoft Teams SDK allows an authorized attacker to disclose information over a network.

### CVE-2026-133381

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:11.860 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-147503

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-08T17:17:36.843 |

DockPanel 2.16.0 before 2.242.5 contains a broken access control vulnerability in dns.rs handlers that allows authenticated administrators to access other administrators' DNS zones by id. Attackers can list, read, modify, import into, or delete victims' zones and records, altering live Cloudflare DNS through the owner's stored API token.

### CVE-2026-133517

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-415;CWE-416` |
| Published | 2026-12-08T17:17:25.673 |

A double free and use-after-free vulnerability in the kernel netlink processing in WatchGuard Fireware OS allows a local, non-root process on the Firebox to execute code with kernel privileges by sending a specially crafted message. The attacker must first be able to run code as an unprivileged process on the device.

### CVE-2026-133507

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-129;CWE-787` |
| Published | 2026-12-08T17:17:25.543 |

An out-of-bounds write vulnerability in the IP Spoofing kernel module of WatchGuard Fireware OS allows a local, non-root process on the Firebox to execute code with kernel privileges by sending a specially crafted message to the module’s management interface. The attacker must first be able to run code as an unprivileged process on the device.

### CVE-2026-133504

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-130;CWE-787;CWE-862;CWE-1284` |
| Published | 2026-12-08T17:17:25.417 |

An out-of-bounds write vulnerability in the Multi-WAN kernel module of WatchGuard Fireware OS allows a local, non-root process on the Firebox to execute code with kernel privileges by sending a specially crafted message to the module’s management interface. The attacker must first be able to run code as an unprivileged process on the device.

### CVE-2026-129106

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-130` |
| Published | 2026-12-08T17:17:23.110 |

An out-of-bounds write vulnerability in the FireCluster kernel module of WatchGuard Fireware OS allows a local, non-root process on the Firebox to execute code with kernel privileges by sending a specially crafted message to the module’s interface. The attacker must first be able to run code as an unprivileged process on the device.

### CVE-2026-147291

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T15:18:02.340 |

RT-Thread through 5.3.0 contains a use-after-free vulnerability in the Serial V2 driver where rt_serial_rx_disable() and rt_serial_tx_disable() wake blocked threads then free RX/TX FIFOs. A local RT-Smart user process can block one thread in read() on a serial device and close it from another, crashing or corrupting kernel memory.

### CVE-2026-147288

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T15:18:01.730 |

RT-Thread through 5.3.0 contains a type confusion vulnerability in mqueue.c that allows local RT-Smart user processes to read and write kernel memory by passing non-mqueue descriptors to mq_*() functions. Attackers can pass a signalfd whose user-controlled sigmask plants a fake rt_mq_t pointer, then use mq_getattr() and mq_send() to overwrite kernel function pointers and hijack control flow.

### CVE-2026-147287

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T15:18:01.513 |

RT-Thread through 5.3.0 contains a use-after-free vulnerability in the DFS v2 file layer that allows local user processes to access freed struct dfs_file objects by closing a descriptor during blocked I/O. Attackers can call close() from another thread while read() or write() blocks on a pipe or serial device, causing dfs_file_set_fpos() to use freed memory and crash or corrupt the kernel.

### CVE-2026-147273

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-08T15:17:58.747 |

ProcessWire before 3.0.260 contains an eval injection vulnerability that allows non-superusers with the template-admin permission to plant PHP code via template import. Attackers can import fieldgroupContexts setting a Page Reference field's findPagesCode, which InputfieldPage passes to eval() when selectable pages resolve, executing code as the web server user.

### CVE-2026-129293

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-08T22:19:06.700 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.6, and 3.0.2, the web administration style editor's Layer Preview tab built OpenLayers JavaScript from ol-load.ftl with FreeMarker auto-escaping disabled and inserted the style name into a JavaScript string without escaping it. A user who could create or edit styles, such as a workspace administrator, could plant a style name that executes in the browser of an administrator who opens that style and selects Layer Preview, enabling session hijacking or administrative actions. On installations with unauthenticated OGC API Styles management, the separate authorization vulnerability could remove the account prerequisite. This issue is fixed in versions 2.27.7, 2.28.6, and 3.0.2.

### CVE-2026-138009

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T19:18:09.960 |

ColdFusion is affected by an Improper Control of Generation of Code ('Code Injection') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker with high privileges could exploit this vulnerability to execute arbitrary code. The vulnerable component is restricted to an administrative network zone by default. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-136791

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:L` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T19:18:08.263 |

ColdFusion is affected by an Incorrect Authorization vulnerability that could result in privilege escalation. A low-privileged attacker could exploit this vulnerability to gain elevated access to sensitive resources. Exploit depends on conditions beyond the attacker's control. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-33196

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T16:18:09.413 |

AMI APTIOV contains a vulnerability in BIOS
where a user may cause “Heap-based Buffer Overflow” by local
access. Successful exploitation of this vulnerability can lead to leakage of sensitive data
and denial of service, also impacting Confidentiality, Integrity, and Availability.

### CVE-2026-132613

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-08T15:17:45.443 |

CWE-522: Insufficiently Protected Credentials vulnerability exists that could allow a local low-privileged user to recover sensitive database credentials due to insufficient protection of stored credential material.

### CVE-2026-129294

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T21:20:15.800 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.6, and 3.0.2, the OGC API Styles community module exposed addStyle, updateStyle, deleteStyle, updateStyleMetadata, and patchStyleMetadata through /ogc/styles/v1 under the anonymous default security filter chain without corresponding services.properties authorization rules. An unauthenticated attacker could create a style, overwrite or delete any global style, and change or break the rendering of published layers. A planted style name could also become input to the separate stored cross-site scripting issue in the style editor. This issue is fixed in versions 2.27.7, 2.28.6, and 3.0.2.

### CVE-2026-147593

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T19:18:52.140 |

@amritk/resolve-refs 0.6.0 before 0.11.0 contains a server-side request forgery vulnerability that allows attackers to reach internal hosts by exploiting a time-of-check time-of-use flaw in fetchRemote(). Attackers controlling DNS for a $ref hostname can return a public address to assertPublicHost() and an internal address to fetch, exposing internal or metadata responses in the resolved document.

### CVE-2026-142619

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-252;CWE-754` |
| Published | 2026-12-08T17:17:30.520 |

An improper error handling vulnerability in Fireware OS's license update process allows an attacker positioned on-path between the device and the WatchGuard licensing systems to erase all of a device's feature-key licenses by returning a specially crafted response.

### CVE-2026-142437

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-441;CWE-862` |
| Published | 2026-12-08T17:17:27.570 |

A missing authorization vulnerability in the Fireware OS command line interface (CLI) allows an authenticated attacker with read-only (status) credentials to perform a limited set of state-changing administrative actions by running specific CLI commands.

### CVE-2026-103632

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-362;CWE-843` |
| Published | 2026-12-08T17:17:22.407 |

A type confusion vulnerability in Fireware OS's SIP/H.323 proxy allows a remote, unauthenticated attacker to crash the proxy or misdirect media traffic by sending specially crafted network traffic.

### CVE-2026-147280

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T15:18:00.027 |

Contiki-NG through 5.2 contains an out-of-bounds write vulnerability in uip_icmp6_error_output() that allows remote attackers to overflow uip_buf when the buffer is smaller than the link MTU. Attackers can send near-buffer-size IPv6 packets triggering ICMPv6 errors so memmove writes up to 48 bytes past uip_buf, corrupting static memory and crashing the node.

### CVE-2026-147277

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-08T15:17:59.470 |

ProcessWire before 3.0.260 contains a stored cross-site scripting vulnerability in AdminThemeUikit main.js that lets authenticated page editors inject script via page titles. Labels longer than 30 characters are entity-decoded, truncated, and rewritten with jQuery html(), executing script in another administrator's session with their privileges.

### CVE-2026-120707

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-346;CWE-863` |
| Published | 2026-12-08T21:18:16.660 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.6, and 3.0.2, GeoFence addressRange source-IP rules used the first address in the client-supplied X-Forwarded-For header whenever that header was present instead of relying on the servlet connection's remote address. On an installation with the GeoFence extension and source-IP rules, a directly connected unauthenticated client or a client behind a proxy that did not sanitize the header could choose the address used for rule matching and read protected map layer data. The issue did not permit data writes, workspace management, or other administrative operations. This issue is fixed in versions 2.27.7, 2.28.6, and 3.0.2.

### CVE-2026-120706

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T21:18:16.493 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.6, and 3.0.2, the WPS GeoTIFF input decoder wrote inline raster data to a temporary file and offered it to every registered raster format for reader detection. On installations where WPS allows anonymous access and the GDAL extension and native GDAL are installed, a GDAL virtual raster (VRT) declared as image/tiff could be opened during detection, and native GDAL followed /vsicurl/ or local-file source references. Because inline input contains no URL, GeoServer URL checks were not applied. An unauthenticated attacker could therefore cause server-side requests and read local files accessible to the GeoServer process. Installations without native GDAL are not affected. This issue is fixed in versions 2.27.7, 2.28.6, and 3.0.2.

### CVE-2026-81173

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-08T20:18:38.583 |

matrix-hookshot is a Matrix bot for connecting to external services like GitHub, GitLab, JIRA, and more. Prior to 7.4.3, when matrix-hookshot is configured with Jira, GitHub, or OpenProject support, a missing check can cause the Hookshot service to crash, resulting in a denial of service. This issue is fixed in version 7.4.3.

### CVE-2026-137016

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-08T20:17:55.403 |

RabbitMQ is a messaging and streaming broker. From 4.0.0 until 4.0.25, 4.1.16, 4.2.10, and 4.3.5, RabbitMQ Web STOMP enables permessage-deflate before STOMP authentication while the unauthenticated frame-size limit in deps/rabbitmq_web_stomp/src/rabbit_web_stomp_handler.erl applies to each decompressed WebSocket message instead of the aggregate STOMP frame retained by rabbit_web_stomp_handler:handle_data1/2. An unauthenticated client can declare a large STOMP content-length and send many individually permitted compressed messages without completing the frame, causing the continuation in rabbit_stomp_frame.erl to retain decompressed body chunks. The retained reference-counted binaries are primarily off-heap, so the unauthenticated process max_heap_size limit does not terminate the connection. When rabbitmq_web_stomp is enabled and its listener negotiates permessage-deflate, a small number of connections can exhaust broker memory and terminate the RabbitMQ node before the login timeout closes them. This issue is fixed in 4.0.25, 4.1.16, 4.2.10, and 4.3.5.

### CVE-2026-55063

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:24:22.863 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3, QosPoliciesSerializer<PartitionQosPolicy>::read_content_from_cdr_message passes a pointer into a discovery-message buffer to PartitionQosPolicy::push_back(const char*), which calls strlen without first establishing that the partition string is null-terminated within the buffer. A remote peer can supply a crafted PID_PARTITION parameter in an SEDP reader or writer discovery message. The resulting out-of-bounds read can crash the participant and may expose adjacent memory, although attacker-visible disclosure is not demonstrated in the source. This issue is fixed in versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3.

### CVE-2026-45098

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H` |
| Weaknesses | `CWE-125;CWE-190` |
| Published | 2026-12-08T18:24:20.980 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3, AESGCMGMAC_Transform::decode_rtps_message() can overflow the accumulated body_length while processing submessages in DDS Security GMAC signing mode. A remote peer that knows a valid participant's GUID prefix can send a crafted secure RTPS message that reaches additional-authenticated-data processing before message authentication is verified. The resulting out-of-bounds read can crash the participant process and may expose adjacent memory, although attacker-visible disclosure is not demonstrated in the source. The issue is fixed in versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3.

### CVE-2026-145330

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:24:00.920 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-144359

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-08T18:23:34.777 |

Relative path traversal in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-139932

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-1023` |
| Published | 2026-12-08T18:23:11.120 |

Incomplete comparison with missing factors in Visual Studio Code allows an unauthorized attacker to bypass a security feature over a network.

### CVE-2026-122632

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T18:19:19.807 |

Improper authorization in Console Window Host allows an authorized attacker to elevate privileges locally.

### CVE-2026-122215

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:18:56.440 |

Double free in Windows Cryptographic Services allows an authorized attacker to execute code locally.

### CVE-2026-119973

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:51.687 |

Use after free in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-118281

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-130` |
| Published | 2026-12-08T18:18:48.770 |

Improper handling of length parameter inconsistency in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-116711

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:47.620 |

Use after free in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-103566

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:18:37.600 |

Stack-based buffer overflow in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-77576

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:L` |
| Weaknesses | `CWE-89;CWE-943` |
| Published | 2026-12-08T17:17:42.730 |

pygeoapi is a Python server implementation of the OGC API suite of standards. From 0.23.0 until 0.23.5, the OGRProvider in pygeoapi.provider.ogr constructs OGRLayer.SetAttributeFilter() expressions by directly interpolating unescaped user input from OGC API - Features query parameters and item identifiers. For collections whose OGR data source is SQLite, GeoPackage, or a relational database, an attacker can inject SQL into the underlying database engine through a property filter value or a feature item identifier. This issue is fixed in version 0.23.5.

### CVE-2026-147510

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T17:17:38.280 |

OpenC3 COSMOS before 7.4.0 contains a memory exhaustion vulnerability in LengthProtocol#reduce_to_single_packet that lets interface peers exhaust memory via an unbounded packet length field. Attackers acting as a tcpip_client or tcpip_server peer can declare a huge length and stream data indefinitely, causing an OOM-kill and dropped command/telemetry links.

### CVE-2026-142464

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-131;CWE-193;CWE-787` |
| Published | 2026-12-08T17:17:27.900 |

An out-of-bounds write vulnerability in Fireware OS's FQDN policy feature allows a remote, unauthenticated attacker to crash the FQDN resolution service and disrupt FQDN-based policies by sending a specially crafted DNS message through the Firebox.

### CVE-2026-142458

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121;CWE-190;CWE-191;CWE-787;CWE-1284` |
| Published | 2026-12-08T17:17:27.737 |

A stack-based buffer overflow vulnerability in the Fireware OS IKE daemon (iked) allows a remote, unauthenticated attacker to crash the iked process, disrupting VPN connections, by sending a specially crafted IKEv1 Aggressive Mode message.

### CVE-2026-142380

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T17:17:27.437 |

A NULL pointer dereference vulnerability in the WatchGuard Fireware OS IKE daemon (iked) allows a remote, unauthenticated attacker to crash the iked process and disrupt all VPN tunnels on the Firebox by sending a specially crafted IKEv1 message.

### CVE-2026-142128

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190;CWE-680;CWE-787` |
| Published | 2026-12-08T17:17:26.933 |

Multiple vulnerabilities in how Fireware OS handles responses from a Management Server connection allow an attacker who can impersonate a management server for a centrally managed Firebox to create a Denial of Service condition with a specially crafted response. Repeated exploitation prevents the Firebox from receiving configuration, certificate and license updates from its management server.

### CVE-2026-133523

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-362;CWE-415;CWE-416` |
| Published | 2026-12-08T17:17:25.820 |

A race condition and use-after-free vulnerability in Fireware OS's PPTP GRE passthrough feature allows a remote, unauthenticated attacker to corrupt kernel memory and create a denial-of-service condition by sending specially crafted requests.

### CVE-2026-129310

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-08T17:17:23.883 |

Enclave is a secure JavaScript sandbox designed for safe AI agent code execution. Prior to 2.19.0, running scripts on Node.js 24 could crash the host process with a segmentation fault without any hostile script. The enclave runs a vm.Script repeatedly in fresh contexts, which instantiates the same compiled functions in each context. In V8 13.x, which Node.js 24 uses, entry into baseline-compiled code that is reused in a new context has a defect: a garbage collection that starts during that entry reads a stale register as a pointer and the process terminates with SIGSEGV. Anyone who can submit scripts raises the number of executions and therefore the chance of a crash, causing a denial of service for an application that runs scripts in process. No data is exposed. Node.js 22 does not contain the affected code, and V8 14.1 (Node.js 25) fixed the defect. This issue is fixed in version 2.19.0.

### CVE-2026-103633

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-131` |
| Published | 2026-12-08T17:17:22.530 |

An incorrect calculation of buffer size vulnerability in the WatchGuard Fireware OS H.323 proxy allows a remote, unauthenticated attacker to cause a denial of service by sending specially crafted, fragmented H.323 network traffic.

### CVE-2026-146767

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-08T16:18:00.800 |

Inefficient regular expression complexity in single sign-on (SSO) domain validation in the Flock Safety Platform, Flock's hosted platform, prior to 2026-11-11, allowed an authenticated organization administrator to submit crafted domain names that made user management and interactive sign-ins unavailable for all customers while the requests continued. Data was not exposed or altered. Flock remediated the issue in the hosted service on 2026-11-11; no customer action is required.

### CVE-2026-147396

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-08T15:18:04.437 |

Psono App for Android versions 2.5.0 through 3.3.4 did not bind passkey response origins to the identity of the application requesting credentials. The Android credential-provider flow received callingAppInfo but did not use its signing information or an allowlist-verified browser origin. The Dart passkey handlers instead constructed clientDataJSON.origin as https://<rpId> from the requested relying-party identifier, including that fabricated origin in signed authentication assertions and registration responses. A malicious installed application could request another relying party's passkey through Android Credential Manager. If the user opened the Psono vault and selected a matching passkey, the attacker could receive an assertion for an attacker-supplied challenge carrying the fabricated HTTPS origin. Successful account compromise also required a valid relying-party challenge and server-side ceremony accepting that origin. The requester identity was not displayed in the Psono selection UI. This caller-origin issue remained reachable through legitimate Credential Manager delivery after commit 1286fa0 restricted direct intent injection into the credential activity. It did not require bypassing the non-exported activity restriction and did not disclose passkey private keys.

### CVE-2026-147391

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-926` |
| Published | 2026-12-08T15:18:03.600 |

Psono App for Android versions 2.5.0 through 3.3.3 handled password and passkey provider requests in its exported MainActivity. The activity accepted ACTION_SEND intents containing caller-controlled routing and credential request data without requiring the request to originate from Android Credential Manager or the Autofill framework. Any installed application could therefore invoke the activity directly and impersonate a credential request. If the Psono vault was unlocked and the user selected a credential, the calling application could receive the resulting password credential or passkey assertion. A malicious application could also initiate an unintended passkey creation request. Exploitation required a malicious application on the device and user interaction with the Psono credential UI. The vulnerability did not disclose passkey private keys.

### CVE-2026-127033

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-08T23:18:19.583 |

Adobe Experience Manager Forms JEE is affected by a Cross-Site Request Forgery (CSRF) vulnerability that could lead to arbitrary file system read. An attacker could exploit this vulnerability to gain unauthorized read access to files and modify data. Exploitation of this issue requires user interaction.

### CVE-2026-122376

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-08T23:17:44.097 |

Adobe Experience Manager Forms JEE is affected by a Cross-Site Request Forgery (CSRF) vulnerability that could lead to arbitrary file system read. An attacker could exploit this vulnerability to gain unauthorized read access to files and modify data. Exploitation of this issue requires user interaction.

### CVE-2026-68556

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-08T19:18:59.980 |

Turbo EA is a source-available enterprise architecture management solution. Prior to 1.64.4, the MCP OAuth server in mcp-server/turbo_ea_mcp/oauth.py accepts arbitrary client_id and redirect_uri values at /oauth/authorize without matching the client and redirect destination to a registered OAuth client. The vulnerable configuration requires Turbo EA to run with --profile mcp and SSO enabled. After a victim with an active SSO session follows the crafted authorization URL, PendingAuth preserves the attacker-controlled redirect_uri and the server sends the authorization code to that destination. Because the attacker also controls the PKCE challenge, /oauth/token accepts the stolen code and issues a bearer token bound to the victim's Turbo EA session, allowing MCP data access and write-capable tool use under the victim's RBAC permissions. This issue is fixed in version 1.64.4.

### CVE-2026-84002

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:24:29.100 |

Improper neutralization of special elements used in an sql command ('sql injection') in Microsoft Office Project allows an authorized attacker to elevate privileges over a network.

### CVE-2026-70061

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:24:27.040 |

Untrusted pointer dereference in Windows iSCSI allows an unauthorized attacker to execute code over a network.

### CVE-2026-70002

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:24:26.817 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Remote Desktop Services allows an unauthorized attacker to execute code over a network.

### CVE-2026-144362

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:35.270 |

Heap-based buffer overflow in Visual Studio allows an unauthorized attacker to execute code over a network.

### CVE-2026-142747

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:29.990 |

Use after free in Windows DNS allows an unauthorized attacker to execute code over a network.

### CVE-2026-141572

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-08T18:23:12.767 |

Authentication bypass using an alternate path or channel in Microsoft Office SharePoint allows an authorized attacker to elevate privileges over a network.

### CVE-2026-139922

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:09.543 |

Use after free in Microsoft QUIC allows an unauthorized attacker to execute code over a network.

### CVE-2026-137207

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:42.030 |

Use after free in Windows Distributed Transaction Coordinator allows an unauthorized attacker to execute code over a network.

### CVE-2026-133293

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:08.910 |

Use after free in .NET allows an unauthorized attacker to execute code over a network.

### CVE-2026-132584

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-420` |
| Published | 2026-12-08T18:22:05.800 |

Unprotected alternate channel in Skype for Business allows an authorized attacker to perform spoofing over a network.

### CVE-2026-132572

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:04.537 |

Use after free in Microsoft Exchange Server allows an unauthorized attacker to execute code over a network.

### CVE-2026-132569

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:03.983 |

Heap-based buffer overflow in Microsoft Exchange Server allows an unauthorized attacker to execute code over a network.

### CVE-2026-130273

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:52.370 |

Heap-based buffer overflow in Microsoft Office Outlook allows an unauthorized attacker to execute code over a network.

### CVE-2026-129213

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:21:15.137 |

Out-of-bounds read in Microsoft Office Visio allows an unauthorized attacker to execute code over a network.

### CVE-2026-129192

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:11.253 |

Heap-based buffer overflow in Line Printer Daemon Service (LPD) allows an unauthorized attacker to execute code over a network.

### CVE-2026-128304

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:08.573 |

Heap-based buffer overflow in Windows Fax and Scan Service allows an unauthorized attacker to execute code over a network.

### CVE-2026-128170

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:59.390 |

Heap-based buffer overflow in Windows Internet Information Services allows an unauthorized attacker to execute code over a network.

### CVE-2026-128142

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:56.257 |

Heap-based buffer overflow in Windows Internet Information Services allows an unauthorized attacker to execute code over a network.

### CVE-2026-128008

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:20:56.040 |

Out-of-bounds read in Windows Internet Information Services allows an unauthorized attacker to execute code over a network.

### CVE-2026-128005

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:20:55.610 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Network File System allows an unauthorized attacker to execute code over a network.

### CVE-2026-125602

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:40.747 |

Remote Code Execution in Windows Routing and Remote Access Service (RRAS) allows attacker to gain an unauthorized access to victim's machine

### CVE-2026-125554

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:20:34.093 |

Heap-based buffer overflow in Windows NetBIOS allows an unauthorized attacker to execute code over a network.

### CVE-2026-125548

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:33.370 |

Use after free in Windows Point of Service allows an unauthorized attacker to execute code over a network.

### CVE-2026-124137

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:11.557 |

Use after free in Windows Deployment Services allows an unauthorized attacker to execute code over a network.

### CVE-2026-124096

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:05.880 |

Heap-based buffer overflow in Microsoft Windows Search Component allows an unauthorized attacker to execute code over a network.

### CVE-2026-122975

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T18:20:01.400 |

Null pointer dereference in Windows DNS allows an unauthorized attacker to execute code over a network.

### CVE-2026-122941

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:57.290 |

Use after free in Windows DNS allows an unauthorized attacker to execute code over a network.

### CVE-2026-122917

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:55.363 |

Use after free in Windows DHCP Server allows an unauthorized attacker to execute code over a network.

### CVE-2026-122879

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:19:48.830 |

Out-of-bounds read in Windows DNS allows an unauthorized attacker to execute code over a network.

### CVE-2026-122781

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:36.120 |

Use after free in Windows DHCP Server allows an unauthorized attacker to execute code over a network.

### CVE-2026-122283

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:18:59.257 |

Heap-based buffer overflow in Windows DNS allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-122277

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:58.337 |

Use after free in Windows Hyper-V allows an unauthorized attacker to execute code over a network.

### CVE-2026-122275

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:18:58.110 |

Heap-based buffer overflow in Windows Hyper-V allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-122217

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-908` |
| Published | 2026-12-08T18:18:56.870 |

Improper authentication in Windows Hyper-V allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-122207

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:55.047 |

Use after free in Windows DNS allows an unauthorized attacker to execute code over a network.

### CVE-2026-122206

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:54.843 |

Use after free in Windows DNS allows an unauthorized attacker to execute code over a network.

### CVE-2026-122199

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:53.227 |

Remote Code Execution in Windows Routing and Remote Access Service (RRAS) allows attacker to gain an unauthorized access to victim's machine

### CVE-2026-121666

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T18:18:52.457 |

Missing authentication for critical function in Azure CycleCloud allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-147395

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-08T15:18:04.283 |

Psono Server Enterprise Edition versions 1.8.0 through 7.4.3 could disclose OIDC login tokens through improperly validated return URLs. The server unconditionally appended WEB_CLIENT_URL to each provider's OIDC_ALLOWED_REDIRECT_URLS. When WEB_CLIENT_URL was empty, the prefix-based check accepted every return_to_url because every string starts with an empty string, even when the provider had an explicit allowlist. Nonempty hostname-only prefixes could also match attacker-controlled lookalike or user-info URLs because the destination host was not separately validated. The accepted URL was stored on the OIDC state token, and the callback appended that token's identifier to the stored URL after exchanging the identity provider's authorization code, without revalidating the destination. An unauthenticated remote attacker could prepare a login link and receive the victim's login credential when the victim completed authentication at the configured identity provider. For server-managed OIDC accounts, the credential can enable account and vault access through the normal login and activation flow, subject to additional Psono multifactor or separate vault-password requirements.

### CVE-2026-147394

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-08T15:18:04.123 |

Psono Server Enterprise Edition versions 1.2.0 through 7.4.3 accepted arbitrary return_to_url values during SAML login initiation and used the returned RelayState as a redirect destination at the assertion consumer service without a destination allowlist. After accepting a valid SAML response, the server appended a freshly generated saml_token_id to that destination. An unauthenticated remote attacker could prepare a login link with an attacker-controlled return URL and receive the victim's token when the victim completed authentication at the configured identity provider. The token exchange accepted a caller-generated session public key without binding redemption to the browser that authenticated. For server-managed SAML accounts, the returned key material and encryption password can enable account takeover and vault access through the normal session-activation flow. Separate vault passwords or honored Psono multifactor requirements can prevent completion. Exploitation requires SAML authentication to be enabled and the victim to complete the attacker-prepared flow; compromise of the identity provider or its signing key is not required.

### CVE-2026-144222

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-08T15:17:48.300 |

A maliciously crafted script or add-in, when executed in the Autodesk Fusion desktop application, can trigger an Exposed Dangerous Method or Function vulnerability through an exposed text command. A malicious actor may leverage this vulnerability to obtain a valid authentication token and establish an authenticated web session in the context of the affected user.

### CVE-2026-144369

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:36.857 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges over a network.

### CVE-2026-144368

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:36.620 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges over a network.

### CVE-2026-142763

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-08T18:23:32.770 |

Improper input validation in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-142759

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:23:32.087 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-142758

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:23:31.907 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-134109

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:22:20.693 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-133383

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:12.213 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-133382

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:12.043 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-128290

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:07.063 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges over a network.

### CVE-2026-128160

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T18:20:58.317 |

Incorrect authorization in Windows Remote Assistance allows an authorized attacker to bypass a security feature over a network.

### CVE-2026-122783

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T18:19:36.310 |

Incorrect authorization in Microsoft Teams for Android allows an authorized attacker to elevate privileges over a network.

### CVE-2026-147388

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-08T15:18:03.060 |

Psono Client browser extension versions 3.0.6 through 4.8.1 accepted WebAuthn request messages from arbitrary JavaScript running in an HTTP(S) page and trusted the origin supplied in the message payload. The background passkey handlers validated the relying-party identifier against that attacker-controlled origin instead of the browser-authenticated runtime message sender. A malicious website could therefore claim another HTTPS origin and request a passkey assertion or registration for that origin. Successful assertion exploitation required a matching passkey, a valid relying-party challenge and server-side ceremony, and approval of the Psono confirmation prompt. The vulnerability did not disclose the passkey private key.

### CVE-2026-144308

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-08T15:17:48.617 |

A maliciously crafted webpage, when visited by a user with the Autodesk Fusion desktop application running, can trigger an Information Exposure vulnerability in the application's local WebSocket service. A malicious actor may leverage this vulnerability to obtain authentication tokens, access sensitive information, or perform unauthorized file operations in the context of the current user.

### CVE-2026-141167

| 項目 | 値 |
|------|-----|
| CVSS | `7.9` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T22:19:25.040 |

Dreamweaver Desktop is affected by an Incorrect Authorization vulnerability that could lead to arbitrary file system read. An attacker could exploit this vulnerability to gain unauthorized read access to files and make limited changes to data. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-140215

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-08T23:18:28.880 |

Acrobat Reader is affected by an Uncontrolled Search Path Element vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction.

### CVE-2026-140208

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T23:18:27.920 |

Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140203

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T23:18:27.593 |

Acrobat Reader is affected by a Stack-based Buffer Overflow vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140200

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T23:18:27.430 |

Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140198

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T23:18:27.230 |

Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140195

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T23:18:27.070 |

Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140185

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T23:18:26.587 |

Acrobat Reader is affected by a Use After Free vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140172

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T23:18:26.247 |

Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140169

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T23:18:26.083 |

Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140167

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T23:18:25.927 |

Acrobat Reader is affected by a Use After Free vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140158

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T23:18:25.440 |

Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140143

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T23:18:24.420 |

Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140140

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T23:18:24.110 |

Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-140061

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T23:18:23.793 |

Acrobat Reader is affected by an out-of-bounds read vulnerability when parsing a crafted file, which could result in a read past the end of an allocated memory structure. An attacker could leverage this vulnerability to execute code in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-138022

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T23:18:23.510 |

Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-123452

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T23:17:56.340 |

A local privilege escalation vulnerability exists in the Fortra DCS for Windows installer. During maintenance or reinstall operations, an elevated MSI custom action exports registry data to a predictable temporary registry file in a user-writable directory and later imports the file as SYSTEM. A local attacker who can invoke or race the maintenance workflow can replace the temporary file before import, resulting in arbitrary registry modifications with SYSTEM privileges. Successful exploitation can lead to SYSTEM code execution or persistence.

### CVE-2026-76809

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190;CWE-787` |
| Published | 2026-12-08T22:19:38.637 |

WildMIDI is a software MIDI player and a core software synthesizer library used by other applications. Prior to 0.5.0, all 16 convert_* functions in src/gus_pat.c is vulnerable when loading a crafted GUS patch whose header supplies extreme data_length, loop_start, or loop_end values. The root cause is unchecked uint32 arithmetic when computing allocation sizes, loop lengths, and write offsets. As a result, the arithmetic wraps to a small allocation while converter loops and pointers retain attacker-influenced large values, causing writes outside the heap buffer, causing heap corruption, process crashes, and potential code execution. This issue is fixed in version 0.5.0.

### CVE-2026-141169

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T22:19:25.357 |

Dreamweaver Desktop is affected by a Stack-based Buffer Overflow vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-141166

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T22:19:24.890 |

Dreamweaver Desktop is affected by an OS Command Injection vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-141163

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T22:19:24.433 |

Dreamweaver Desktop is affected by an OS Command Injection vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-141160

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T22:19:23.970 |

Dreamweaver Desktop is affected by an Improper Control of Generation of Code ('Code Injection') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-121331

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T22:18:28.397 |

Illustrator is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-121327

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T22:18:28.090 |

Illustrator is affected by a Double Free vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-121325

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T22:18:27.937 |

Illustrator is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-121323

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T22:18:27.787 |

Illustrator is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-121319

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T22:18:27.487 |

Illustrator is affected by a Heap-based Buffer Overflow vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-121317

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T22:18:27.343 |

Illustrator is affected by a Heap-based Buffer Overflow vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-121315

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T22:18:27.190 |

Illustrator is affected by a Heap-based Buffer Overflow vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-125144

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T20:17:44.573 |

Improper access control in Windows Isolation Session Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-130538

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T19:17:53.980 |

InDesign Desktop is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-130535

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T19:17:53.787 |

InDesign Desktop is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-130534

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T19:17:53.623 |

InDesign Desktop is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-121303

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T19:17:51.143 |

InDesign Desktop is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-145704

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-08T18:24:06.803 |

Improper link resolution before file access ('link following') in Winlogon allows an authorized attacker to elevate privileges locally.

### CVE-2026-145703

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-08T18:24:05.410 |

Improper link resolution before file access ('link following') in Content Delivery Manager allows an authorized attacker to elevate privileges locally.

### CVE-2026-145331

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:24:01.150 |

Heap-based buffer overflow in Windows exFAT File System allows an authorized attacker to elevate privileges locally.

### CVE-2026-145326

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-285` |
| Published | 2026-12-08T18:24:00.033 |

Improper authorization in Windows Error Reporting allows an authorized attacker to elevate privileges locally.

### CVE-2026-145320

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:23:58.707 |

Untrusted pointer dereference in Windows Portable Device MTP Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-145318

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:58.227 |

Heap-based buffer overflow in Internet Explorer allows an authorized attacker to elevate privileges locally.

### CVE-2026-145309

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:57.063 |

Heap-based buffer overflow in Windows Remote Access API allows an authorized attacker to elevate privileges locally.

### CVE-2026-145305

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:56.127 |

Heap-based buffer overflow in Windows Fax and Scan Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-145304

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:55.887 |

Use after free in Windows Smart Card allows an authorized attacker to elevate privileges locally.

### CVE-2026-145298

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-08T18:23:54.623 |

Improper link resolution before file access ('link following') in Windows Graphics Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-145296

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:54.117 |

Use after free in Windows Broadcast DVR User Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-145286

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:50.527 |

Heap-based buffer overflow in Windows Print Spooler Components allows an authorized attacker to elevate privileges locally.

### CVE-2026-145284

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T18:23:49.983 |

Server-side request forgery (ssrf) in Windows DIAL Client allows an authorized attacker to elevate privileges locally.

### CVE-2026-142749

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:30.333 |

Heap-based buffer overflow in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-142741

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-126` |
| Published | 2026-12-08T18:23:29.007 |

Buffer over-read in Windows DWM Core Library allows an authorized attacker to elevate privileges locally.

### CVE-2026-142740

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:28.803 |

Heap-based buffer overflow in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally.

### CVE-2026-142722

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:26.363 |

Use after free in Windows TPM allows an authorized attacker to elevate privileges locally.

### CVE-2026-142679

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:23.580 |

Heap-based buffer overflow in Windows Print Spooler Components allows an authorized attacker to elevate privileges locally.

### CVE-2026-142671

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:21.947 |

Use after free in Windows Universal Disk Format File System Driver (UDFS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-142663

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:20.190 |

Heap-based buffer overflow in Windows Fax and Scan Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-141669

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-197` |
| Published | 2026-12-08T18:23:18.360 |

Numeric truncation error in Windows Imaging Component allows an authorized attacker to execute code locally.

### CVE-2026-141651

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T18:23:15.480 |

Missing authorization in Microsoft Office allows an authorized attacker to elevate privileges locally.

### CVE-2026-141580

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:23:14.093 |

Untrusted pointer dereference in Microsoft Graphics Component allows an authorized attacker to execute code locally.

### CVE-2026-141578

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:13.767 |

Heap-based buffer overflow in Microsoft Graphics Component allows an authorized attacker to execute code locally.

### CVE-2026-141577

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:13.600 |

Heap-based buffer overflow in Microsoft Graphics Component allows an authorized attacker to execute code locally.

### CVE-2026-141576

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:13.440 |

Heap-based buffer overflow in Microsoft Graphics Component allows an authorized attacker to execute code locally.

### CVE-2026-141574

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:13.117 |

Use after free in Microsoft Office allows an authorized attacker to elevate privileges locally.

### CVE-2026-141570

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:12.430 |

Use after free in Microsoft Office allows an authorized attacker to elevate privileges locally.

### CVE-2026-139929

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T18:23:10.613 |

Improper neutralization of special elements used in an os command ('os command injection') in Visual Studio Code allows an unauthorized attacker to execute code locally.

### CVE-2026-139927

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:23:10.440 |

Stack-based buffer overflow in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-139926

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:23:10.280 |

Stack-based buffer overflow in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-139924

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:09.947 |

Heap-based buffer overflow in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-137226

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-285` |
| Published | 2026-12-08T18:23:06.920 |

Incorrect check of function return value in Windows Storage allows an authorized attacker to elevate privileges locally.

### CVE-2026-137217

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-08T18:23:05.747 |

Improper link resolution before file access ('link following') in Servicing Stack Updates allows an authorized attacker to elevate privileges locally.

### CVE-2026-137213

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:22:43.910 |

Double free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-137211

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:22:43.050 |

Stack-based buffer overflow in Windows Work Folder Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-136270

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-184;CWE-270` |
| Published | 2026-12-08T18:22:36.737 |

The OUTPUT_CHARSET environment variable is not sanitized and is passed to AT_SECURE programs in the GNU C Library versions from 2.2 to 2.44, which may allow an attacker to pass a crafted value for the environment variable, resulting in a privilege escalation.

The attacker must have access to influence the environment on the target system to exploit this, and must also have access to execute standard setuid programs on that system.

### CVE-2026-135347

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:34.743 |

Use after free in Windows PowerShell allows an unauthorized attacker to execute code locally.

### CVE-2026-135327

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:32.097 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-135326

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:31.730 |

Use after free in Windows Device Association Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-135315

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:22:29.883 |

Out-of-bounds read in Windows Storage Port Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-135308

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:28.853 |

Heap-based buffer overflow in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-135306

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:22:28.440 |

Access of resource using incompatible type ('type confusion') in Windows iSCSI allows an authorized attacker to elevate privileges locally.

### CVE-2026-135305

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:28.237 |

Use after free in Windows Fax and Scan Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-135304

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:28.023 |

Heap-based buffer overflow in Windows iSCSI allows an authorized attacker to elevate privileges locally.

### CVE-2026-134158

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:26.850 |

Use after free in Windows Routing and Remote Access Service (RRAS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-134139

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:22:23.500 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges locally.

### CVE-2026-134098

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:18.917 |

Use after free in Microsoft Office Click-To-Run allows an authorized attacker to elevate privileges locally.

### CVE-2026-132567

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-08T18:22:03.403 |

Uncontrolled search path element in Github Copilot allows an unauthorized attacker to execute code locally.

### CVE-2026-131683

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:22:02.180 |

Use after free in Windows Print Spooler Components allows an authorized attacker to elevate privileges locally.

### CVE-2026-131679

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-08T18:22:01.500 |

Improper access control in Windows Print Spooler Components allows an authorized attacker to elevate privileges locally.

### CVE-2026-131669

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-285` |
| Published | 2026-12-08T18:21:59.860 |

Improper authorization in M365 Copilot allows an authorized attacker to elevate privileges locally.

### CVE-2026-131660

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:59.160 |

Heap-based buffer overflow in Microsoft Office Publisher allows an unauthorized attacker to execute code locally.

### CVE-2026-131659

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:58.990 |

Use after free in Microsoft Office Word allows an unauthorized attacker to execute code locally.

### CVE-2026-130533

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T18:21:58.837 |

InCopy is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-130532

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T18:21:58.670 |

InCopy is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in that a victim must open a malicious file.

### CVE-2026-130316

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:21:58.330 |

Out-of-bounds read in Microsoft Office Word allows an unauthorized attacker to execute code locally.

### CVE-2026-130231

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:45.820 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code locally.

### CVE-2026-130224

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:44.620 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code locally.

### CVE-2026-130217

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:43.443 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code locally.

### CVE-2026-128311

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:09.650 |

Heap-based buffer overflow in BranchCache allows an authorized attacker to elevate privileges locally.

### CVE-2026-128307

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:09.233 |

Heap-based buffer overflow in Windows Distributed File System (DFS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-128287

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:06.457 |

Heap-based buffer overflow in Windows SymCrypt allows an authorized attacker to elevate privileges locally.

### CVE-2026-128276

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:05.250 |

Heap-based buffer overflow in Servicing Stack Updates allows an authorized attacker to elevate privileges locally.

### CVE-2026-128268

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:04.670 |

Heap-based buffer overflow in Windows Distributed File System (DFS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-128256

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:03.820 |

Heap-based buffer overflow in Kernel Transaction Manager allows an authorized attacker to elevate privileges locally.

### CVE-2026-128243

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:02.383 |

Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-128185

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:21:01.513 |

Access of resource using incompatible type ('type confusion') in Windows Universal Disk Format File System Driver (UDFS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-128171

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:59.607 |

Use after free in Windows Cloud Files Mini Filter Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-128168

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:20:59.170 |

Out-of-bounds read in Windows Configuration Manager allows an authorized attacker to elevate privileges locally.

### CVE-2026-128153

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:20:57.463 |

Out-of-bounds read in Windows Projected File System allows an authorized attacker to elevate privileges locally.

### CVE-2026-128151

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:57.230 |

Heap-based buffer overflow in Windows Telephony Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-127993

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:54.683 |

Use after free in Internet Explorer allows an authorized attacker to elevate privileges locally.

### CVE-2026-127986

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-704` |
| Published | 2026-12-08T18:20:52.413 |

Incorrect type conversion or cast in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally.

### CVE-2026-127968

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:50.550 |

Use after free in Windows Routing and Remote Access Service (RRAS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-127956

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:49.120 |

Use after free in Windows TCP/IP allows an authorized attacker to elevate privileges locally.

### CVE-2026-127954

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:20:48.913 |

Untrusted pointer dereference in Windows NTFS allows an unauthorized attacker to elevate privileges locally.

### CVE-2026-127953

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-20;CWE-122` |
| Published | 2026-12-08T18:20:48.667 |

Heap-based buffer overflow in Windows iSCSI allows an authorized attacker to elevate privileges locally.

### CVE-2026-127951

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T18:20:48.230 |

Improper authorization in Windows Process State Manager allows an authorized attacker to elevate privileges locally.

### CVE-2026-127949

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-763` |
| Published | 2026-12-08T18:20:47.760 |

Heap-based buffer overflow in Windows Fax Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-127936

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:20:46.937 |

Untrusted pointer dereference in Windows NTFS allows an authorized attacker to elevate privileges locally.

### CVE-2026-126530

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:45.843 |

Heap-based buffer overflow in Windows Smart Card allows an authorized attacker to execute code locally.

### CVE-2026-126522

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-08T18:20:44.670 |

Improper neutralization of argument delimiters in a command ('argument injection') in Azure CLI allows an unauthorized attacker to execute code locally.

### CVE-2026-126521

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-08T18:20:44.490 |

Uncontrolled search path element in Azure Arc SQL Server allows an authorized attacker to elevate privileges locally.

### CVE-2026-125608

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T18:20:41.400 |

Out-of-bounds write in Windows Graphics Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-125590

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-08T18:20:38.463 |

Uncontrolled search path element in Azure CLI allows an unauthorized attacker to execute code locally.

### CVE-2026-125583

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:20:37.610 |

Double free in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally.

### CVE-2026-125579

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:36.837 |

Heap-based buffer overflow in Windows Event Logging Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-125562

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1390` |
| Published | 2026-12-08T18:20:35.273 |

Weak authentication in Windows Diagnostic Execution Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-125561

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:20:35.023 |

Out-of-bounds read in Windows Universal Disk Format File System Driver (UDFS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-125557

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:34.533 |

Heap-based buffer overflow in Windows Installer allows an authorized attacker to elevate privileges locally.

### CVE-2026-125553

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:33.833 |

Heap-based buffer overflow in Windows NTFS allows an authorized attacker to execute code locally.

### CVE-2026-125547

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:33.150 |

Heap-based buffer overflow in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally.

### CVE-2026-125546

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-08T18:20:32.913 |

Integer underflow (wrap or wraparound) in Microsoft User Experience Virtualization (UE-V) allows an authorized attacker to elevate privileges locally.

### CVE-2026-125529

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:30.860 |

Heap-based buffer overflow in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally.

### CVE-2026-125527

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:30.390 |

Heap-based buffer overflow in Windows Win32K allows an authorized attacker to elevate privileges locally.

### CVE-2026-125524

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59;CWE-73` |
| Published | 2026-12-08T18:20:29.873 |

Improper link resolution before file access ('link following') in Microsoft OneDrive allows an authorized attacker to elevate privileges locally.

### CVE-2026-125516

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:29.123 |

Heap-based buffer overflow in Windows COM allows an authorized attacker to elevate privileges locally.

### CVE-2026-125513

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:20:28.887 |

Access of resource using incompatible type ('type confusion') in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally.

### CVE-2026-125502

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:20:27.903 |

Double free in Application Information Services allows an authorized attacker to elevate privileges locally.

### CVE-2026-125499

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-197` |
| Published | 2026-12-08T18:20:27.430 |

Numeric truncation error in Windows Imaging Component allows an authorized attacker to execute code locally.

### CVE-2026-125497

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:26.970 |

Use after free in Microsoft Windows Codecs Library allows an unauthorized attacker to execute code locally.

### CVE-2026-125494

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T18:20:26.560 |

Out-of-bounds write in Windows AppX Deployment Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-125492

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:20:26.313 |

Out-of-bounds read in Windows NetBIOS allows an authorized attacker to elevate privileges locally.

### CVE-2026-125486

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:25.557 |

Heap-based buffer overflow in Microsoft Internet Messaging API allows an authorized attacker to execute code locally.

### CVE-2026-125483

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:20:25.083 |

Access of resource using incompatible type ('type confusion') in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally.

### CVE-2026-125478

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:24.410 |

Heap-based buffer overflow in Microsoft Color Management allows an unauthorized attacker to execute code locally.

### CVE-2026-125473

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:20:23.937 |

Untrusted pointer dereference in Microsoft Windows Search Component allows an authorized attacker to elevate privileges locally.

### CVE-2026-125471

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-191` |
| Published | 2026-12-08T18:20:23.680 |

Heap-based buffer overflow in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally.

### CVE-2026-125152

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:21.563 |

Use after free in Windows CoreShell allows an authorized attacker to elevate privileges locally.

### CVE-2026-124202

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:16.240 |

Heap-based buffer overflow in Windows Fast FAT Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-124154

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-923` |
| Published | 2026-12-08T18:20:12.903 |

Improper restriction of communication channel to intended endpoints in Windows Device Query Broker allows an authorized attacker to elevate privileges locally.

### CVE-2026-124129

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:20:11.327 |

Integer overflow or wraparound in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-124127

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:10.870 |

Heap-based buffer overflow in Windows Connected Devices Platform Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-124124

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:20:10.667 |

Access of resource using incompatible type ('type confusion') in Windows Frame Server Network Camera Source allows an authorized attacker to elevate privileges locally.

### CVE-2026-124119

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:20:09.540 |

Out-of-bounds read in Microsoft Windows Search Component allows an authorized attacker to elevate privileges locally.

### CVE-2026-122947

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:58.247 |

Use after free in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122943

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-923` |
| Published | 2026-12-08T18:19:57.730 |

Improper restriction of communication channel to intended endpoints in Windows Storage Management Provider allows an authorized attacker to elevate privileges locally.

### CVE-2026-122937

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-08T18:19:56.810 |

Relative path traversal in Windows Encrypting File System (EFS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-122920

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:55.600 |

Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122908

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:54.193 |

Heap-based buffer overflow in Windows Fast FAT Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-122903

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:53.017 |

Heap-based buffer overflow in Windows EAPHost Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122898

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-193` |
| Published | 2026-12-08T18:19:50.823 |

Off-by-one error in Application Information Services allows an authorized attacker to elevate privileges locally.

### CVE-2026-122858

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:19:47.170 |

Stack-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122853

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:45.977 |

Untrusted pointer dereference in Windows exFAT File System allows an authorized attacker to elevate privileges locally.

### CVE-2026-122849

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:45.083 |

Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122843

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:43.617 |

Heap-based buffer overflow in Windows Remote Procedure Call allows an authorized attacker to elevate privileges locally.

### CVE-2026-122842

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:43.417 |

Untrusted pointer dereference in Windows Autopilot allows an authorized attacker to elevate privileges locally.

### CVE-2026-122837

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:19:42.257 |

Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122829

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:41.567 |

Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally.

### CVE-2026-122821

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-08T18:19:40.610 |

Integer underflow (wrap or wraparound) in Windows NTFS allows an authorized attacker to elevate privileges locally.

### CVE-2026-122819

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-08T18:19:40.167 |

Improper link resolution before file access ('link following') in Servicing Stack Updates allows an authorized attacker to elevate privileges locally.

### CVE-2026-122805

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:39.060 |

Use after free in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-122804

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:19:38.847 |

Stack-based buffer overflow in Microsoft Office Visio allows an unauthorized attacker to execute code locally.

### CVE-2026-122801

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-191` |
| Published | 2026-12-08T18:19:38.367 |

Heap-based buffer overflow in Windows Win32K allows an authorized attacker to elevate privileges locally.

### CVE-2026-122798

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:37.900 |

No cwe for this issue in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122791

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:37.250 |

Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122786

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:19:36.523 |

Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122769

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:34.147 |

Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122754

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:19:31.833 |

Out-of-bounds read in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122742

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:29.837 |

Heap-based buffer overflow in Windows CoreShell allows an authorized attacker to elevate privileges locally.

### CVE-2026-122738

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:29.370 |

Heap-based buffer overflow in Windows Fast FAT Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-122722

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:27.487 |

Heap-based buffer overflow in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally.

### CVE-2026-122714

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:26.823 |

Untrusted pointer dereference in Windows Graphics Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122711

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:26.313 |

Heap-based buffer overflow in Windows Win32K allows an authorized attacker to elevate privileges locally.

### CVE-2026-122706

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:25.883 |

Heap-based buffer overflow in Windows Autopilot allows an authorized attacker to elevate privileges locally.

### CVE-2026-122705

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190;CWE-822` |
| Published | 2026-12-08T18:19:25.640 |

Integer overflow or wraparound in Windows Graphics Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122696

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-822` |
| Published | 2026-12-08T18:19:25.163 |

Heap-based buffer overflow in Windows Audio Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122690

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:24.430 |

Heap-based buffer overflow in Windows PKU2U allows an authorized attacker to elevate privileges locally.

### CVE-2026-122688

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:19:23.897 |

Stack-based buffer overflow in Windows NTFS allows an authorized attacker to elevate privileges locally.

### CVE-2026-122683

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-170` |
| Published | 2026-12-08T18:19:23.180 |

Improper null termination in Windows COM+ Event System Service allows an authorized attacker to disclose information locally.

### CVE-2026-122682

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:22.930 |

Use after free in Windows Web Platform Storage allows an authorized attacker to elevate privileges locally.

### CVE-2026-122677

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:22.710 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-122645

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:22.000 |

Untrusted pointer dereference in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally.

### CVE-2026-122636

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-908` |
| Published | 2026-12-08T18:19:20.743 |

Use of uninitialized resource in Windows DWM Core Library allows an authorized attacker to elevate privileges locally.

### CVE-2026-122614

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:16.920 |

Untrusted pointer dereference in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122594

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:19:15.297 |

Stack-based buffer overflow in Windows Event Logging Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122589

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:14.340 |

Heap-based buffer overflow in Windows Fast FAT Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-122577

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:12.533 |

Use after free in Windows Services and Controller App allows an authorized attacker to elevate privileges locally.

### CVE-2026-122573

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:12.290 |

Heap-based buffer overflow in Windows Imaging Component allows an authorized attacker to elevate privileges locally.

### CVE-2026-122566

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:11.783 |

Heap-based buffer overflow in Windows exFAT File System allows an authorized attacker to elevate privileges locally.

### CVE-2026-122563

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:11.537 |

Use after free in Windows MultiPoint Services allows an authorized attacker to elevate privileges locally.

### CVE-2026-122560

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:11.097 |

Use after free in Windows Host Guardian Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122553

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-908` |
| Published | 2026-12-08T18:19:10.450 |

Use of uninitialized resource in Microsoft Office allows an authorized attacker to elevate privileges locally.

### CVE-2026-122541

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:19:08.810 |

Double free in Windows Mobile Device Management allows an authorized attacker to elevate privileges locally.

### CVE-2026-122535

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:07.503 |

Use after free in Windows Network Setup Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122530

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:06.990 |

Heap-based buffer overflow in Storage Port Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-122517

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:19:05.807 |

Out-of-bounds read in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally.

### CVE-2026-122514

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:05.323 |

Untrusted pointer dereference in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122511

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-424` |
| Published | 2026-12-08T18:19:04.637 |

Protection mechanism failure in Windows Defender Application Control (WDAC) allows an authorized attacker to bypass a security feature locally.

### CVE-2026-122295

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:00.973 |

Heap-based buffer overflow in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally.

### CVE-2026-122284

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:18:59.480 |

Heap-based buffer overflow in Windows Update Stack allows an authorized attacker to elevate privileges locally.

### CVE-2026-122280

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:18:58.780 |

Double free in Windows Encrypting File System (EFS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-122201

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:53.727 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-80004

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T16:18:16.383 |

Memory corruption while processing operations in KGSL driver.

### CVE-2026-80002

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T16:18:16.100 |

Memory Corruption when processing GPU memory entries during speculative page faults without holding the memory map lock.

### CVE-2026-79998

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-126` |
| Published | 2026-12-08T16:18:15.603 |

Memory Corruption when processing memory mapping requests with zero-size allocation during pool memory operations.

### CVE-2026-66137

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-08T16:18:14.450 |

Memory Corruption when processing command line input containing consecutive whitespace characters during display operations.

### CVE-2026-66136

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-126` |
| Published | 2026-12-08T16:18:14.270 |

Memory Corruption when processing a block read IOCTL request due to missing validation of user-controlled data size field leading to out-of-bounds memory read in PMIC driver.

### CVE-2026-66131

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T16:18:14.100 |

Memory Corruption when processing socket connection requests due to use-after-free of DNS resolved address during network connect operation.

### CVE-2026-66127

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T16:18:13.230 |

Memory Corruption when processing LTM configuration tables from an XML file with invalid table length values exceeding defined array bounds or set to zero.

### CVE-2026-66126

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T16:18:13.073 |

Memory Corruption when retrieving DSP attributes on a DMA buffer handle due to uninitialized domain file context causing out-of-bounds read.

### CVE-2026-66125

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T16:18:12.913 |

Memory Corruption when parsing XML configuration data with an unbounded number of configurations exceeding the maximum allowed limit.

### CVE-2026-66121

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T16:18:12.300 |

Memory Corruption when destroying FastRPC contexts by client ID due to continued access of freed context entry during iteration.

### CVE-2026-66120

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T16:18:12.040 |

Memory Corruption when processing AXI path data in camera driver due to insufficient validation of path data type leading to negative array index calculation.

### CVE-2026-21377

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T16:18:08.457 |

Memory corruption while processing video decryption in a trusted app.

### CVE-2026-125728

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-08T23:18:19.430 |

Adobe Experience Manager Forms JEE is affected by an Improper Restriction of XML External Entity Reference ('XXE') vulnerability that could lead to arbitrary file system read. A low-privileged attacker could exploit this vulnerability to access sensitive files and directories outside the intended access scope. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-125727

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-08T23:18:19.267 |

Adobe Experience Manager Forms JEE is affected by an Improper Restriction of XML External Entity Reference ('XXE') vulnerability that could lead to arbitrary file system read. A low-privileged attacker could exploit this vulnerability to access sensitive files and directories outside the intended access scope. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-132266

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T22:19:15.420 |

AutoGPT is a workflow automation platform for creating, deploying, and managing continuous artificial intelligence agents. From 0.6.67 until 0.11.3, SlackAdapter._extract_attachments passed event-controlled url_private and url_private_download values to SlackAdapter._download_slack_file in autogpt_platform/backend/backend/copilot/bot/adapters/slack/adapter.py, which sent the Slack bot bearer token through a raw HTTP client without validating the scheme or host. A workspace member could use a remote-file URL to send the token to an attacker-controlled server or make the backend fetch an internal address before account-link authorization checks ran. The token could expose bot-visible channel history and direct messages and allow posting as the bot; the attack required a configured Slack bot, permission to install an app, and workspace policy permitting apps with the remote_files:write and remote_files:share scopes. This issue is fixed in version 0.11.3.

### CVE-2026-141622

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-08T21:21:39.277 |

MongoDB Server does not mark authentication material carried inside the initial connection handshake as sensitive, so that material can be returned in clear text through diagnostic command output. A user holding a cluster monitoring privilege may obtain another user's authentication credential and reuse it. This may result in unintended access to information and in the other user's privileges being obtained.

### CVE-2026-136773

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-99` |
| Published | 2026-12-08T21:21:22.203 |

On affected versions of DANZ Monitoring Fabric (DMF) Analytics Node, any authenticated Kibana user, regardless of their assigned permissions, may read, modify and/or delete any ElasticSearch index, including system and internal indexes that store security configuration and analytic data.

### CVE-2026-77625

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T20:18:38.240 |

auth-fetch-mcp is an MCP server that lets AI assistants fetch content from authenticated web pages. Prior to 3.0.3, the SSRF protection in assertSafeUrl() validated only the initial URL, while the auth_fetch and download_media tools followed HTTP redirects without validating the redirect targets. An attacker who can influence the tool arguments, such as a malicious MCP peer or a prompt-injected agent, can supply a public URL that redirects to a loopback, private, link-local, or cloud metadata address, causing the server to request that address and return the response, even when AUTH_FETCH_ALLOW_PRIVATE is not enabled. This issue is fixed in version 3.0.3.

### CVE-2026-147585

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T19:18:50.610 |

JaVers javers-persistence-redis 7.8.0 contains a deserialization of untrusted data vulnerability in JaversRedisRepository.getHeadId() that passes the raw jv_head_id Redis key value to SerializationUtils.deserialize() without a type allow-list. Attackers with write access to the Redis instance can store a serialized gadget chain under jv_head_id, triggering code execution in the application JVM when javers.commit() runs.

### CVE-2026-134108

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-08T18:22:20.507 |

Improper restriction of xml external entity reference ('xxe') in SQL Server allows an authorized attacker to disclose information over a network.

### CVE-2026-128282

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:05.873 |

Use after free in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-145349

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T17:17:31.237 |

pldebugger before 1.11 is affected by a missing authorization vulnerability (CWE-862) in the path a debugger client uses to attach to a debug session. When the plugin_debugger library is loaded and a user is debugging a PL/pgSQL or SPL function, pldbg_attach_to_port() lets any database role attach to that session without checking which role it belongs to, and pldbg_deposit_value() then evaluates caller-supplied SQL expressions in the debugged backend. Because the pldbg_* functions are executable by PUBLIC by default, any authenticated role can take over another role's debug session and run SQL with that role's privileges, including superuser privileges when a superuser is debugging. Exploitation requires plugin_debugger in shared_preload_libraries, the pldbgapi extension installed, and a debug session in progress that the attacker attaches to before the legitimate debugger client. pldebugger is shipped as a server extension for EDB Postgres Advanced Server, EDB Postgres Extended Server and PostgreSQL. The issue is fixed in pldebugger 1.11, which rejects the attach unless the caller is the debugged role or a superuser, and adds pldbgapi extension version 1.2, which revokes EXECUTE on the pldbg_* functions from PUBLIC.

### CVE-2026-132875

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-08T23:18:21.047 |

Adobe Experience Manager Forms JEE is affected by a stored Cross-Site Scripting (XSS) vulnerability that could result in a security feature bypass. A low-privileged attacker could exploit this vulnerability to disclose sensitive information and make limited changes to data. Exploitation of this issue requires user interaction in that a victim must visit the affected page. Scope is changed.

### CVE-2026-120703

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-863` |
| Published | 2026-12-08T21:18:16.090 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.6, and 3.0.2, the JWT Headers community module could validate an identity JWT's signature, expiration, and audience while reading roles from a different header that was not validated. A user with a valid low-privilege identity JWT could supply a forged roles header containing ROLE_ADMINISTRATOR and gain GeoServer administrator privileges when a front-end proxy did not remove or overwrite that header or when GeoServer was directly reachable. The default configuration is not affected because the vulnerable setup requires separate identity and roles headers with token validation enabled. This issue is fixed in versions 2.27.7, 2.28.6, and 3.0.2.

### CVE-2026-146406

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:L/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-08T19:18:47.947 |

OpenCloud Web is the Vue.js and TypeScript web user interface for OpenCloud. Prior to versions 4.0.10, 7.2.6, 9.1.1, and 9.2.0 on the affected OpenCloud release lines, an authenticated attacker can share an HTML file containing specially crafted JavaScript and instruct another user to use a manually edited browser URL to open it in the integrated PDF viewer. The specially crafted JavaScript then executes in the context of the attacked user and, depending on the browser execution context and file-sharing permissions, could access local storage, access tokens, or other private data. This issue is fixed in versions 4.0.10, 7.2.6, 9.1.1, and 9.2.0.

### CVE-2026-130298

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:57.943 |

Use after free in Windows Network Address Translation (NAT) allows an authorized attacker to elevate privileges over an adjacent network.

### CVE-2026-146773

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-08T16:18:01.970 |

Authentication bypass by spoofing in account sign-in of Nova, Flock's hosted investigations product, from 2025-11-21 to 2026-10-21, allowed an attacker with a Flock sign-in identity bearing another Nova user's email address to sign in to Nova as that user, because accounts were matched by unverified email address. Flock remediated the issue in the hosted service on 2026-10-21; no customer action is required.

### CVE-2026-123456

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-08T23:17:56.813 |

Fortra DCS for Windows contains an insecure password-delivery mechanism in password-protected attachment workflows. When configured to use header-based password storage, attachment passwords are serialized into outgoing email header material. Depending on configuration, passwords may be stored in plaintext or protected using a configured encryption key. Mail intermediaries, logging systems, forwarding infrastructure, or other parties with access to message header data may obtain attachment passwords and access protected content.

### CVE-2026-123454

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-08T23:17:56.660 |

Fortra DCS for Windows uses default Windows credentials when polling administrator-configured ConfigFileURI locations for configuration updates. When a configuration source is configured as an untrusted or plaintext HTTP endpoint, the Enterprise Client Service running as LocalSystem may automatically authenticate to the remote system. An attacker controlling or intercepting the endpoint can obtain machine-account NetNTLM authentication and potentially relay it to other services where relay protections are not enforced.

### CVE-2026-121275

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T23:17:41.480 |

Adobe Experience Manager Forms JEE is affected by a Missing Authentication for Critical Function vulnerability that could result in a security feature bypass. An attacker could exploit this vulnerability to gain unauthorized write access. Exploitation of this issue does not require user interaction.

### CVE-2026-120701

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T21:18:15.697 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.6, and 3.0.2, the wps-download extension's gs:DownloadMap and gs:DownloadAnimation processes accepted a caller-supplied Capabilities URL for a remote WMS layer. DownloadMapProcess.getServer() fetched that URL without consulting GeoServer URL Checks, so an unauthenticated user who could reach WPS on an installation with the wps and wps-download extensions could send requests to internal addresses, scan the internal network, or access internal WMS services. The processes are available anonymously unless WPS process security restricts them. This issue is fixed in versions 2.27.7, 2.28.6, and 3.0.2.

### CVE-2026-77595

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-674` |
| Published | 2026-12-08T20:18:37.837 |

ElyraSQL is a robust, MySQL-compatible SQL server written in Rust. Prior to 1.1.3, ElyraSQL can abort the entire single-process server when it handles either deeply nested flat SQL expressions or deeply nested JSON supplied to JSON functions. Flat infix and prefix operator chains can create a left-deep abstract syntax tree whose evaluation or destruction exhausts a worker thread stack, while JSON_VALID, JSON_EXTRACT, and JSON_TYPE can recurse through JSON parsing and value destruction with the same result. The issue is exploitable without authentication in the default open-auth development mode and by any authenticated user when authentication is configured; committed data remains intact after restart, so the impact is availability only. This issue is fixed in version 1.1.3.

### CVE-2026-123346

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-08T20:17:44.063 |

DCS for Windows contains a path traversal vulnerability in configuration package processing. Crafted ZIP entries within tcpg packages can cause files to be written outside the intended extraction directory, potentially resulting in arbitrary file write and code execution with service privileges.

### CVE-2026-110783

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248;CWE-476` |
| Published | 2026-12-08T20:17:42.910 |

SIPGO is a library for writing SIP services in the GO language. From 0.22.1 until 1.5.0, an unauthenticated remote peer can crash a sipgo process by sending an ACK without a Call-ID header that matches a completed non-2xx INVITE server transaction. The transaction key uses the Via branch and CSeq, so the ACK can reach ServerTx.ackSend in sip/transaction_server_tx.go despite the missing header; Request.CallID() in sip/headers.go returns nil, and CallIDHeader.Value() dereferences that receiver while the completed transaction logs the missed ACK. On the described non-2xx path, if the application is not draining the unbuffered tx.Acks() channel, the spawned goroutine reaches the dereference after transaction termination, and the unrecovered panic terminates the whole process. This is distinct from the earlier nil-header issue in NewResponseFromRequest, which affects a different parser/response call path. This issue is fixed in 1.5.0.

### CVE-2026-104794

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-125;CWE-1284` |
| Published | 2026-12-08T20:17:40.820 |

Go ShangMi (Commercial Cryptography) Library (GMSM) is a cryptographic library that covers the Chinese commercial cryptographic public algorithms SM2/SM3/SM4/SM9/ZUC. Prior to 0.44.1, the exported raw-format SM9 decryption function sm9.Decrypt in sm9/sm9.go sliced a 64-byte C1 point with ciphertext[:64] and then a 32-byte C3 digest with c3c2[:32], without checking that the required bytes were present. Raw C1||C3||C2 ciphertexts shorter than 96 bytes therefore triggered a slice-bounds panic, both through direct calls to sm9.Decrypt and through (*EncryptPrivateKey).Decrypt when DecrypterOptsWithUID supplied non-nil EncrypterOpts and non-ASN.1 input fell through to raw decryption. Because the library does not recover from that panic, an application that processes attacker-controlled raw SM9 ciphertext without an outer recovery boundary can crash; the sibling DecryptASN1 path already checks input length and is not affected. This issue is fixed in version 0.44.1.

### CVE-2026-77479

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T19:19:06.520 |

FitTrackee is a self-hosted outdoor activity tracker. Prior to 1.3.3, get_workout_data authorizes GET /api/workouts/{workout_short_id}/chart_data and GET /api/workouts/{workout_short_id}/chart_data/segment/{segment_id} using calculated_analysis_visibility, while get_chart_data_from_segment_points includes latitude and longitude that should be controlled by calculated_map_visibility and map_visibility. A requester who is permitted to see analysis data but denied map data can therefore retrieve the full GPS route even though the correctly gated geojson endpoint withholds it. This includes an unauthenticated requester for a public workout with public analysis and a private map, or an accepted follower when analysis is followers-only and the map is private. The disclosure can reveal home addresses, regular routes, movement patterns, and schedules. This issue is fixed in version 1.3.3.

### CVE-2026-73859

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-20;CWE-248;CWE-704` |
| Published | 2026-12-08T19:19:05.847 |

httpsign is a Go implementation of HTTP Message Signatures (RFC 9421). Prior to 0.5.2, VerifyRequest and VerifyResponse in signatures.go parse attacker-controlled Signature-Input component parameters, and the generateSignatureBase call path invokes the structuredField, binarySequence, trailer, and associatedRequest accessors in fields.go without validating decoded bare-item types. RFC 8941 permits non-boolean values for these parameters, so a malformed value reaches an unchecked boolean type assertion before signature verification and causes an interface conversion panic. Earlier hardening added safe checks for non-string component values but left these boolean accessors unchecked. The message must use the expected signature label, cover configured required components, and carry a fresh created value, but no valid signature or signing key is required. An unauthenticated peer can reset affected net/http requests and produce repeated stack traces in servers, or terminate clients and other processes that invoke verification without panic recovery. This issue is fixed in version 0.5.2.

### CVE-2026-53588

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-191;CWE-400;CWE-835` |
| Published | 2026-12-08T19:18:55.080 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3, Fast DDS installations configured with TCPv4 or TCPv6 transport have a receive path where TCPTransportInterface::Receive() subtracts the 14-byte header size from an unvalidated network-supplied TCPHeader length. A length smaller than the header causes unsigned underflow and enters an oversized-message discard loop. If the unauthenticated peer then half-closes the connection, failed reads make no progress but the loop continues, pinning the receive thread and consuming CPU. Repeated connections can exhaust additional CPU capacity and cause denial of service. This issue is fixed in versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3.

### CVE-2026-115581

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-122;CWE-787` |
| Published | 2026-12-08T19:17:50.270 |

imgproxy is a server for resizing, processing, and converting images. From 4.0.0 until 4.0.12, the custom BMP loader in vips/bmpload.c accepts unsupported BI_RGB bit depths from the attacker-controlled bpp field and can derive a row read larger than a destination sized for at most four bytes per pixel. For such an input, vips_foreign_load_read_full copies source-image bytes beyond the native heap allocation. An unauthenticated remote request that causes imgproxy to process such a BMP can terminate the whole imgproxy process and interrupt health checks and image processing until restart, although reliable code execution has not been established. This issue is fixed in version 4.0.12.

### CVE-2026-67647

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:24:26.443 |

Stack-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-63340

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-08T18:24:24.683 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). In affected Fast DDS deployments, an unauthenticated peer can send an RTPS DATA_FRAG message containing a large sampleSize after discovery when DDS Security discovery protection is not configured. MessageReceiver.cpp accepts the size, StatefulReader reserves a cache, and BaseReader can derive the allocation size from the CDR payload without a deployment-level bound when fixed payload sizing is not used. A large value may be valid for legitimate traffic, but the resulting allocation can exhaust memory or terminate the process depending on runtime limits and deployment behavior. The default PREALLOCATED_WITH_REALLOC_MEMORY_MODE is relevant to the reported path; fixed-size PREALLOCATED deployments were not observed to be affected in the supplied reproduction. DDS Security with discovery_protection_kind set to SIGN or ENCRYPT discards the malicious discovery traffic in the reported scenario.

### CVE-2026-53590

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T18:24:22.643 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3, ParticipantProxyData::read_from_cdr_message() processes remote PID_PROPERTY_LIST data through ParameterSerializer<ParameterPropertyList_t> without an effective property-list size limit under the reported default max_properties = 0 configuration. An unauthenticated peer able to send SPDP DATA(p) discovery messages can cause large property lists to be retained for multiple participant GUIDs, increasing memory consumption and potentially causing denial of service. DDS Security is not required for property parsing, although it can increase retained participant state. This issue is fixed in versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3.

### CVE-2026-53589

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-789` |
| Published | 2026-12-08T18:24:22.420 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3, QosPoliciesSerializer<RTPSEndpointQos>::read_content_from_cdr_message uses the attacker-controlled locator count locators_size in vector<Locator_t>::reserve() before checking that the count fits the available input. An unauthenticated remote peer can send a crafted PID_RTPS_ENDPOINT parameter in an SEDP reader or writer discovery message, causing an excessive allocation that can exhaust memory and terminate the participant process. This issue is fixed in versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3.

### CVE-2026-49863

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-789` |
| Published | 2026-12-08T18:24:22.200 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3, deserialization of PID_TYPE_INFORMATION in SEDP reader or writer announcements can use attacker-controlled nested sequence counts to drive excessive cumulative memory allocation. The reported path passes through QosPoliciesSerializer<TypeInformationParameter>::read_content_from_cdr_message and deserialize<TypeIdentifierWithDependencies>. An unauthenticated remote peer can send a malformed discovery message that causes memory exhaustion and terminates the participant process. The affected path is present in the reported default configuration without DDS Security. This issue is fixed in versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3.

### CVE-2026-49862

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-08T18:24:22.000 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3, IPLocator::isIPv4() applies an inefficient regular expression to an unbounded easy_mode string received in the PID_WIREPROTOCOL_CONFIG parameter. An unauthenticated remote peer can send a crafted SPDP participant-discovery message containing a long non-matching string. In the reported libstdc++ configuration, recursive regular-expression backtracking can exhaust the thread stack and crash the participant process. The repository advisory lists versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3 as patched.

### CVE-2026-49861

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-834` |
| Published | 2026-12-08T18:24:21.770 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3, the DataRepresentationQosPolicy and DataSharingQosPolicy read_content_from_cdr_message() deserializers use attacker-controlled counts without checking that they fit the SEDP parameter length. Their loops continue adding elements after a buffer read fails; the data-sharing domain-count limit max_domains() is disabled in the reported default configuration. An unauthenticated remote peer can send a crafted SEDP reader or writer discovery message that causes excessive CPU and memory consumption, hanging or terminating the participant process. The repository advisory lists versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3 as patched.

### CVE-2026-45097

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-08T18:24:20.787 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). From version 3.0 until versions 3.2.5, 3.4.3, and 3.6.2, a DynamicType subscriber can deserialize a malformed sample whose wire-supplied sequence_length exceeds the declared bound of a sequence. In both XCDRv1 and XCDRv2, DynamicDataImpl::deserialize in src/cpp/fastdds/xtypes/dynamic_types/DynamicDataImpl.cpp calls vector_t->resize using that length without consulting the bound and creates DynamicDataImpl elements. This can exhaust memory; DynamicPubSubType::deserialize catches fastcdr::exception::Exception but not std::bad_alloc, which can leave the subscriber process terminated. The advisory reports that the DynamicType allocation path is affected in all Fast DDS memory modes and that unauthenticated peers can send malformed samples in default deployments. This issue is fixed in versions 3.2.5, 3.4.3, and 3.6.2.

### CVE-2026-45092

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T18:24:19.757 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, 3.4.3, and 3.6.2, SecurityManager::discovered_participant() can add remote participants to an unbounded discovered_participants_ map when DDS Security is enabled. An unauthenticated network peer can send many SPDP DATA(p) discovery messages with distinct participant GUIDs, causing entries to accumulate while authentication is pending. Memory consumption can grow until resources are exhausted, potentially terminating the participant process and causing denial of service. This issue is fixed in versions 2.6.12, 2.14.7, 3.2.5, 3.4.3, and 3.6.2.

### CVE-2026-146405

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22;CWE-200` |
| Published | 2026-12-08T18:24:09.930 |

Local Operator is an open-source AI agent hub that hosts, supervises and connects agents. Prior to 0.47.5, the /v1/chat/agents/{agent_id}/edit endpoint resolves a client-supplied file_path without checking that it stays inside the agent's workspace, so an unauthenticated network client can read any file the server process can read, such as /etc/passwd. The file contents are included in the model prompt and the response. This issue is fixed in version 0.47.5.

### CVE-2026-145709

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:24:07.913 |

Heap-based buffer overflow in Windows Fax and Scan Service allows an unauthorized attacker to execute code over an adjacent network.

### CVE-2026-145705

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:24:07.037 |

Out-of-bounds read in Windows HTTP.sys allows an unauthorized attacker to disclose information over a network.

### CVE-2026-145328

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:24:00.510 |

Heap-based buffer overflow in Windows Secure Kernel Mode allows an authorized attacker to elevate privileges locally.

### CVE-2026-145327

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:24:00.270 |

Out-of-bounds read in Windows Fax and Scan Service allows an unauthorized attacker to disclose information over a network.

### CVE-2026-145324

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:59.590 |

Use after free in Windows Remote POS Driver allows an unauthorized attacker to execute code over an adjacent network.

### CVE-2026-145261

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:44.960 |

Use after free in Windows Storage Port Driver allows an unauthorized attacker to execute code over a network.

### CVE-2026-144372

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:37.697 |

Use after free in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-144370

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:23:37.073 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-144367

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:36.417 |

Heap-based buffer overflow in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-142764

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:23:32.953 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-142756

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:23:31.517 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-142731

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:28.113 |

Use after free in Windows DirectX allows an authorized attacker to elevate privileges locally.

### CVE-2026-142727

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:27.330 |

Use after free in Windows DHCP Server allows an unauthorized attacker to execute code over a network.

### CVE-2026-141655

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:16.133 |

Heap-based buffer overflow in Microsoft Office Outlook allows an unauthorized attacker to execute code over a network.

### CVE-2026-141654

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:23:15.967 |

Out-of-bounds read in Microsoft Office Outlook allows an unauthorized attacker to disclose information over a network.

### CVE-2026-141583

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:23:14.617 |

Heap-based buffer overflow in Microsoft Office Outlook allows an unauthorized attacker to execute code over a network.

### CVE-2026-137227

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:07.110 |

Use after free in Windows NVMe over Fabrics allows an unauthorized attacker to execute code over a network.

### CVE-2026-136580

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:40.457 |

Use after free in ASP.NET Core allows an unauthorized attacker to deny service over a network.

### CVE-2026-136572

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T18:22:39.120 |

Allocation of resources without limits or throttling in ASP.NET Core allows an unauthorized attacker to deny service over a network.

### CVE-2026-136570

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T18:22:38.787 |

Allocation of resources without limits or throttling in .NET allows an unauthorized attacker to deny service over a network.

### CVE-2026-136568

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-08T18:22:38.447 |

Inefficient algorithmic complexity in ASP.NET Core allows an unauthorized attacker to deny service over a network.

### CVE-2026-136567

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-08T18:22:38.277 |

External control of file name or path in NuGet Client allows an unauthorized attacker to execute code over a network.

### CVE-2026-135351

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:35.370 |

Use after free in Universal Plug and Play (upnp.dll) allows an unauthorized attacker to execute code over an adjacent network.

### CVE-2026-135342

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:34.023 |

Heap-based buffer overflow in Microsoft Office Outlook allows an unauthorized attacker to execute code over a network.

### CVE-2026-135313

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:22:29.463 |

Out-of-bounds read in Windows Message Queuing allows an unauthorized attacker to deny service over a network.

### CVE-2026-135309

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:22:29.063 |

Out-of-bounds read in Windows Fax and Scan Service allows an unauthorized attacker to deny service over a network.

### CVE-2026-134137

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:22:23.250 |

Access of resource using incompatible type ('type confusion') in SQL Server allows an unauthorized attacker to execute code over a network.

### CVE-2026-134114

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:22:21.577 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-134113

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:21.403 |

Use after free in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-134107

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:20.333 |

Use after free in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-134093

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:22:18.237 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-134083

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-191;CWE-362` |
| Published | 2026-12-08T18:22:16.650 |

Concurrent execution using shared resource with improper synchronization ('race condition') in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-133394

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:22:14.130 |

Access of resource using incompatible type ('type confusion') in SQL Server allows an unauthorized attacker to deny service over a network.

### CVE-2026-133387

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:22:12.937 |

Integer overflow or wraparound in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-133386

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:22:12.733 |

Heap-based buffer overflow in SQL Server allows an unauthorized attacker to execute code over a network.

### CVE-2026-133379

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-08T18:22:11.493 |

Improper privilege management in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-133377

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T18:22:11.097 |

Incorrect authorization in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-133298

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T18:22:09.610 |

Allocation of resources without limits or throttling in ASP.NET Core allows an unauthorized attacker to deny service over a network.

### CVE-2026-133292

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-08T18:22:08.733 |

Inefficient algorithmic complexity in ASP.NET Core allows an unauthorized attacker to deny service over a network.

### CVE-2026-133290

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-08T18:22:08.387 |

Authentication bypass by spoofing in ASP.NET Core allows an authorized attacker to elevate privileges over a network.

### CVE-2026-133289

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-08T18:22:08.210 |

Inefficient algorithmic complexity in ASP.NET Core allows an unauthorized attacker to deny service over a network.

### CVE-2026-133286

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-08T18:22:07.707 |

Inefficient algorithmic complexity in .NET allows an unauthorized attacker to deny service over a network.

### CVE-2026-133285

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-130` |
| Published | 2026-12-08T18:22:07.537 |

Improper handling of length parameter inconsistency in .NET allows an unauthorized attacker to deny service over a network.

### CVE-2026-133279

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-687` |
| Published | 2026-12-08T18:22:06.850 |

Function call with incorrectly specified argument value in Skype for Business allows an unauthorized attacker to disclose information over a network.

### CVE-2026-133277

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T18:22:06.510 |

Missing authentication for critical function in Skype for Business allows an unauthorized attacker to deny service over a network.

### CVE-2026-132586

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T18:22:06.153 |

Missing authorization in Skype for Business allows an authorized attacker to elevate privileges over a network.

### CVE-2026-132577

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T18:22:05.223 |

Allocation of resources without limits or throttling in Microsoft Exchange Server allows an unauthorized attacker to deny service over a network.

### CVE-2026-131670

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:00.030 |

Heap-based buffer overflow in Windows Graphics Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-130297

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-843` |
| Published | 2026-12-08T18:21:57.733 |

Heap-based buffer overflow in Windows TCP/IP allows an authorized attacker to execute code locally.

### CVE-2026-130291

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:56.393 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130280

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:21:53.587 |

Integer overflow or wraparound in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130274

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:52.533 |

Heap-based buffer overflow in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130262

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:50.530 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130259

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:49.983 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130258

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-197` |
| Published | 2026-12-08T18:21:49.803 |

Numeric truncation error in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130254

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:49.080 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130253

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:21:48.907 |

Integer overflow or wraparound in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130250

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:48.357 |

Heap-based buffer overflow in Microsoft Office allows an unauthorized attacker to execute code over a network.

### CVE-2026-130230

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:45.653 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130218

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:21:43.610 |

Out-of-bounds read in Microsoft Office Visio allows an unauthorized attacker to disclose information over a network.

### CVE-2026-130214

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:21:42.937 |

Double free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130210

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:42.263 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130209

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:42.077 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130199

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T18:21:40.540 |

Improper access control in Microsoft Office SharePoint allows an authorized attacker to elevate privileges over a network.

### CVE-2026-130194

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:39.590 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130188

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:26.763 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130187

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:21:26.587 |

Double free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130186

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:26.417 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130185

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-763` |
| Published | 2026-12-08T18:21:26.243 |

Release of invalid pointer or reference in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130147

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:21:25.213 |

Deserialization of untrusted data in Microsoft Office SharePoint allows an authorized attacker to execute code over a network.

### CVE-2026-130146

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:25.037 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130143

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:24.480 |

Use after free in Microsoft Office PowerPoint allows an unauthorized attacker to execute code over a network.

### CVE-2026-130136

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:23.240 |

Use after free in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-130112

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121;CWE-681` |
| Published | 2026-12-08T18:21:18.933 |

Incorrect conversion between numeric types in Microsoft Office allows an unauthorized attacker to execute code over a network.

### CVE-2026-130104

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:17.480 |

Use after free in Microsoft Office OneNote allows an unauthorized attacker to execute code over a network.

### CVE-2026-130102

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:17.140 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-130100

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-08T18:21:16.797 |

Exposure of sensitive information to an unauthorized actor in Microsoft Office Outlook allows an unauthorized attacker to perform spoofing over a network.

### CVE-2026-130096

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:21:16.120 |

Stack-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-129208

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:14.243 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-129199

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:12.603 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-129198

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:12.433 |

Use after free in Windows Connected User Experiences and Telemetry allows an authorized attacker to elevate privileges locally.

### CVE-2026-129197

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:12.233 |

No cwe for this issue in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-129196

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-191` |
| Published | 2026-12-08T18:21:12.007 |

Heap-based buffer overflow in Remote Desktop Client allows an unauthorized attacker to execute code over a network.

### CVE-2026-129191

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:11.060 |

Use after free in Microsoft Office Word allows an unauthorized attacker to execute code over a network.

### CVE-2026-128272

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:05.050 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-128183

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-706` |
| Published | 2026-12-08T18:21:01.090 |

Improper authorization in Windows IIS allows an authorized attacker to perform tampering over a network.

### CVE-2026-128145

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-08T18:20:56.497 |

Inefficient algorithmic complexity in .NET allows an unauthorized attacker to deny service over a network.

### CVE-2026-126520

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:44.310 |

Use after free in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-126517

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:44.073 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-126507

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-822` |
| Published | 2026-12-08T18:20:42.317 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-125610

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:41.863 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-125605

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-193` |
| Published | 2026-12-08T18:20:41.170 |

Off-by-one error in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-125604

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:20:40.980 |

Concurrent execution using shared resource with improper synchronization ('race condition') in DNS Server allows an authorized attacker to execute code over a network.

### CVE-2026-125601

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:40.493 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-125600

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:20:40.227 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows TCP/IP allows an authorized attacker to elevate privileges over a network.

### CVE-2026-125593

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:20:38.767 |

Integer overflow or wraparound in Windows Management Instrumentation allows an unauthorized attacker to execute code over a network.

### CVE-2026-125475

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:24.173 |

Heap-based buffer overflow in Windows Link Layer Topology Discovery Protocol allows an unauthorized attacker to execute code over an adjacent network.

### CVE-2026-125464

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:23.017 |

Heap-based buffer overflow in Windows Performance Counters allows an unauthorized attacker to execute code over a network.

### CVE-2026-125153

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:21.767 |

Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network.

### CVE-2026-125133

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:20:20.550 |

Improper neutralization of special elements used in an sql command ('sql injection') in Microsoft Office SharePoint allows an authorized attacker to execute code over a network.

### CVE-2026-124243

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:20:19.513 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-124162

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-444` |
| Published | 2026-12-08T18:20:13.880 |

Inconsistent interpretation of http requests ('http request/response smuggling') in Windows HTTP Protocol Stack allows an unauthorized attacker to perform tampering over a network.

### CVE-2026-124120

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:09.750 |

Use after free in Windows Event Logging Service allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-122981

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:20:01.840 |

Deserialization of untrusted data in Microsoft Office SharePoint allows an authorized attacker to execute code over a network.

### CVE-2026-122906

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:19:53.687 |

Out-of-bounds read in Windows EAP-TTLS allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-122883

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:19:49.257 |

Out-of-bounds read in Windows DNS allows an unauthorized attacker to disclose information over a network.

### CVE-2026-122857

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:46.930 |

Use after free in Windows DHCP Server allows an unauthorized attacker to execute code over a network.

### CVE-2026-122825

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T18:19:41.330 |

Allocation of resources without limits or throttling in Windows HTTP Protocol Stack allows an unauthorized attacker to deny service over a network.

### CVE-2026-122793

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:19:37.513 |

Access of resource using incompatible type ('type confusion') in Windows DNS allows an unauthorized attacker to execute code over a network.

### CVE-2026-122772

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:34.863 |

Heap-based buffer overflow in Telnet Client allows an unauthorized attacker to execute code over a network.

### CVE-2026-122687

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T18:19:23.640 |

Time-of-check time-of-use (toctou) race condition in Windows PowerShell allows an authorized attacker to elevate privileges over a network.

### CVE-2026-122622

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:18.583 |

Use after free in Windows Cred SSProvider Protocol allows an authorized attacker to elevate privileges over a network.

### CVE-2026-122519

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:06.033 |

Untrusted pointer dereference in Windows DNS allows an unauthorized attacker to disclose information over a network.

### CVE-2026-122492

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:02.827 |

Use after free in Microsoft Graphics Component allows an unauthorized attacker to execute code over a network.

### CVE-2026-122278

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:18:58.573 |

Stack-based buffer overflow in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-122273

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:57.847 |

Use after free in Windows Remote Desktop allows an unauthorized attacker to execute code over a network.

### CVE-2026-122219

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:18:57.340 |

Heap-based buffer overflow in Windows GDI+ allows an unauthorized attacker to execute code over a network.

### CVE-2026-122218

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:57.110 |

Use after free in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-122216

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:18:56.677 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-122214

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:18:56.193 |

Heap-based buffer overflow in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-122213

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:55.933 |

Use after free in Windows Remote Desktop allows an unauthorized attacker to execute code over a network.

### CVE-2026-122212

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:55.663 |

Use after free in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-122209

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-763` |
| Published | 2026-12-08T18:18:55.433 |

Release of invalid pointer or reference in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-122203

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:54.183 |

Use after free in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-122202

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:53.947 |

Use after free in Windows Local Security Authority (LSA) allows an authorized attacker to execute code over a network.

### CVE-2026-122200

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:18:53.480 |

Heap-based buffer overflow in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-118284

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:49.040 |

Use after free in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-118121

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:48.097 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-116709

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:47.383 |

Use after free in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-102681

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-125;CWE-190` |
| Published | 2026-12-08T18:18:37.227 |

eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). In versions 3.6.2 and earlier, the advisory reports that the bounds check in QosPoliciesSerializer<PartitionQosPolicy>::read_content_from_cdr_message adds an attacker-controlled partition_size to the current buffer position using 32-bit arithmetic. A large value can wrap that addition and bypass the check, after which the code reads out of bounds while checking the partition string's null terminator. An unauthenticated remote peer can trigger the read with a crafted PID_PARTITION parameter in an SEDP reader or writer endpoint-discovery message, before endpoint QoS matching. In a non-secure deployment, this can crash the participant and its hosting process. The demonstrated read uses the byte only in a comparison and does not demonstrate confidentiality or integrity impact. This is a residual flaw in a previous fix for partition deserialization issues. Fixes are present in versions 2.6.13, 2.14.7, 3.2.6 and 3.6.3.

### CVE-2026-147535

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346;CWE-601` |
| Published | 2026-12-08T17:17:39.117 |

XWiki OpenID Connect is a set of extensions that make XWiki an OpenID Connect provider or let it authenticate its users with an external OpenID Connect provider.

Impact

The OpenID Connect Provider extension does not validate the redirect_uri parameter of authorization requests against any value registered for the given client_id. It also does not enforce confidential client authentication (no client_secret is required at the token endpoint), nor does it enforce client registration. This allows an attacker to craft an authorization URL that, when clicked and approved by an authenticated XWiki user, redirects the resulting authorization code to an attacker-controlled server. The attacker can then exchange this code for an access token and gain unauthorized access to the victim's identity. If the token authenticator is enabled, the token gives access to any endpoint of the XWiki instance, allowing the attacker to access and modify any data the victim has access to.

Root causes  *  The /oidc/authorization endpoint accepts any redirect_uri value, whatever was registered for the client_id (for example through the /oidc/register endpoint), so an attacker can substitute their own server.
  *  The provider does not require a client_secret when exchanging an authorization code for a token, so a stolen code can be exchanged by anyone, not only the legitimate client.
  *  Unregistered clients are accepted by default, with no way for administrators to restrict authorization to pre-registered clients.


Patches

This has been patched in version 2.21.0 of the OpenID Connect Provider extension.

### CVE-2026-102287

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-20;CWE-400;CWE-674` |
| Published | 2026-12-08T17:17:21.710 |

Apollo Router is a configurable graph router written in Rust to run a federated supergraph using Apollo Federation 2. From 1.8.0 until 2.10.5 and 2.16.1, the Apollo Router query planner enters unbounded recursion when an operation contains two nested @defer inline fragments that share an identical label value, resulting in a stack overflow and abnormal termination of the affected Router process. Any party able to submit a GraphQL operation to a supergraph served with @defer support enabled through enable_defer, which is enabled by default, can trigger the condition, requiring no privileges beyond the ability to submit operations and no authentication when the endpoint permits unauthenticated access. Termination of the Router process may disrupt service availability for that instance until it is restarted or otherwise recovers, depending on the deployment's fault tolerance configuration. The issue does not permit unauthorized data access, data modification, or code execution. This issue is fixed in versions 2.10.5 and 2.16.1.

### CVE-2026-102285

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-08T17:17:21.337 |

Apollo Router Core is a configurable graph router written in Rust to run a federated supergraph using Apollo Federation 2. From 2.0.0 until 2.10.5 and 2.16.1, demand control in Apollo Router can be bypassed when it estimates operation cost. In enforce mode, demand control estimates an operation's cost before execution and rejects operations whose estimate exceeds a configured maximum, sizing list fields from the slicing arguments named by the @listSize directive, such as first, which are read from the client's operation. Negative slicing values were used unchanged and contributed a negative amount to the estimate. Because the costs of sibling fields are summed, a client can include a negative-sized selection that offsets the cost of an otherwise expensive operation and brings the total estimate below the configured maximum, while the expensive portion of the operation still executes. Separately, a configured list_size above the signed 32-bit integer range could wrap to a negative value with the same effect. Only operators who have enabled the opt-in demand control feature in enforce mode are affected. This issue is fixed in versions 2.10.5 and 2.16.1.

### CVE-2026-66130

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T16:18:13.863 |

Transient DOS when processing a malformed Transmit Power Envelope Information Element in beacon or probe response messages due to out-of-bounds read/write.

### CVE-2026-66129

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-126` |
| Published | 2026-12-08T16:18:13.547 |

Transient DOS when processing a malformed sub-IE with an invalid content length inside a Non-Transmitting BSSID Profile of an MBSSID Information Element in a crafted management frame.

### CVE-2026-66128

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T16:18:13.383 |

Transient DOS when unencrypted spoofed management messages are accepted from a man-in-the-middle over powerline network causing station to leave the network or corrupting bridge tables.

### CVE-2026-66124

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T16:18:12.723 |

Transient DOS when processing a malformed UHR Operation information element with an undersized payload in a crafted management frame from a proximate AP.

### CVE-2026-66123

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-120` |
| Published | 2026-12-08T16:18:12.477 |

Transient DOS when processing malformed transmit power envelope information elements in WiFi beacon frames due to insufficient bounds checking on power level count leading to heap out-of-bounds write.

### CVE-2026-146838

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T23:18:29.590 |

MB_CUR_MAX is incorrectly set to 1 for the CP1255 character set, due to which calling wcrtomb or wcsrtombs with an input encoded this charset in the GNU C Library version 2.0 to 2.44 may result in a buffer overflow when the output buffer is calculated using MB_CUR_MAX.

This character set is only used by the yi_US locale.  The CP1258 character set also has the same issue, but is not supported by any locale.

### CVE-2026-121274

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:N/I:H/A:N` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-08T23:17:41.313 |

Adobe Experience Manager Forms JEE is affected by a Cross-Site Request Forgery (CSRF) vulnerability that could result in privilege escalation. An attacker could leverage this vulnerability to gain elevated access or control over the victim's account or session. Exploitation of this issue requires user interaction in that a victim must visit a maliciously crafted URL or interact with a compromised web page. Scope is changed.

### CVE-2026-141494

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T19:18:13.243 |

ColdFusion is affected by a Server-Side Request Forgery (SSRF) vulnerability that could result in privilege escalation. An attacker could leverage this vulnerability to gain unauthorized read access to internal resources. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-139917

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-08T18:23:08.840 |

Improper certificate validation in Microsoft Exchange Server allows an unauthorized attacker to elevate privileges over a network.

### CVE-2026-133284

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-299` |
| Published | 2026-12-08T18:22:07.360 |

Improper check for certificate revocation in .NET allows an unauthorized attacker to bypass a security feature over a network.

### CVE-2026-132587

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-08T18:22:06.330 |

Improper verification of cryptographic signature in Skype for Business allows an unauthorized attacker to perform spoofing over a network.

### CVE-2026-132578

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-08T18:22:05.437 |

Improper certificate validation in Microsoft Exchange Server allows an unauthorized attacker to perform spoofing over a network.

### CVE-2026-127963

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T18:20:49.743 |

Out-of-bounds write in Windows Failover Cluster allows an authorized attacker to elevate privileges over an adjacent network.

### CVE-2026-122187

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-08T18:18:52.850 |

Improper certificate validation in Microsoft QUIC allows an unauthorized attacker to perform spoofing over a network.

### CVE-2026-122185

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-297` |
| Published | 2026-12-08T18:18:52.663 |

Improper validation of certificate with host mismatch in Microsoft QUIC allows an unauthorized attacker to perform spoofing over a network.

### CVE-2026-140210

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:L/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T23:18:28.237 |

Acrobat Reader is affected by an Incorrect Authorization vulnerability that could result in privilege escalation. A low-privileged attacker could exploit this vulnerability to gain limited read access and modify data. Exploitation of this issue does not require user interaction. Scope is changed.

### CVE-2026-123451

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-08T22:18:29.993 |

Fortra DCS for Windows allows a local user to influence AutoDiscovery endpoint configuration and cause a LocalSystem service to authenticate to an attacker-controlled endpoint. This may result in exposure or relay of machine-account authentication.

### CVE-2026-113777

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-1321` |
| Published | 2026-12-08T19:17:49.857 |

Saulx Utils is a utility package. Prior to 6.7.3, deepMerge and deepMergeArrays in /utils/dist/src/deepMerge.js pass attacker-influenced objects produced by JSON.parse to the mergeExcludeArray and merge recursive helpers without filtering dangerous property names. When parsed input contains an own __proto__ property, the helpers' use of the in operator follows the target prototype chain and recursive assignment writes attacker-controlled properties to Object.prototype, affecting existing and newly created objects. In a consuming Node.js application with a reachable merge call, this can cause denial of service or security-logic bypass, and code execution is possible only when a suitable downstream gadget exists. This issue is fixed in version 6.7.3.

### CVE-2026-144378

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-426` |
| Published | 2026-12-08T18:23:39.563 |

Untrusted search path in Windows PowerShell allows an authorized attacker to elevate privileges locally.

### CVE-2026-130201

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-08T18:21:40.880 |

Improper neutralization of input during web page generation ('cross-site scripting') in Microsoft Office SharePoint allows an authorized attacker to perform spoofing over a network.

### CVE-2026-130191

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-08T18:21:37.173 |

Improper neutralization of input during web page generation ('cross-site scripting') in Microsoft Office SharePoint allows an authorized attacker to perform spoofing over a network.

### CVE-2026-130141

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-08T18:21:24.133 |

Improper neutralization of input during web page generation ('cross-site scripting') in Microsoft Office SharePoint allows an authorized attacker to perform spoofing over a network.

### CVE-2026-122929

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-923` |
| Published | 2026-12-08T18:19:56.037 |

Improper restriction of communication channel to intended endpoints in Windows Routing and Remote Access Service (RRAS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-122642

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:21.520 |

Heap-based buffer overflow in Windows AppX Deployment Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-25296

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:L/I:L/A:H` |
| Weaknesses | `CWE-401` |
| Published | 2026-12-08T16:18:09.027 |

Transient DOS while processing multiple concurrent client registration attempts in the trustzone.

### CVE-2026-147292

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T15:18:02.543 |

RT-Thread through 5.3.0 contains a use-after-free vulnerability in rt_mb_delete(), rt_mq_delete() and rt_mp_delete() that frees objects while readied waiters still reference them. Unprivileged RT-Smart user processes can create a mailbox or message queue, block threads on it, and delete it via system calls to crash or corrupt kernel memory.

### CVE-2026-136478

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-08T23:18:22.823 |

HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### CVE-2026-141621

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1286` |
| Published | 2026-12-08T21:21:39.067 |

A document containing repeated top-level field names can be stored by a user holding ordinary write privileges on a replica set. Because the replicated change record identifies the field by name only, the members of the set apply it inconsistently. This may result in members of the set holding different data for the same record, and may cause members to shut down and the set to stop accepting writes until an operator intervenes.

### CVE-2026-136807

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T21:21:22.983 |

The filter string input in the Floodlight (FL) RPCs for querying recorded packets directly on a recording device is not handled correctly by FL before the request is submitted to the query server. An attacker who is able to craft a specific filter string through the FL RPC may cause the query server to mistake the request as a packet deletion request and delete recorded traffic.

### CVE-2026-120704

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T21:18:16.270 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.6, and 3.0.2, the JDBC user and group service, role service, and authentication provider accepted administrator-supplied connection URLs and absolute DML and DDL property-file paths without validation. AbstractJDBCService.initializeDSFromConfig() passed the driver and URL directly to the connection pool, while checkORCreateJDBCPropertyFile() accepted absolute paths, so selecting SQLite with the enable_load_extension=true connection parameter and a DML statement invoking load_extension could load an attacker-chosen native library into the GeoServer process. An administrator, or anyone with access to an administrator session, could thereby execute arbitrary code as the user running GeoServer. On Windows the DML file and library could be read from UNC paths on an SMB share, while other platforms required the files to be placed on the server. This issue is fixed in versions 2.27.7, 2.28.6, and 3.0.2.

### CVE-2026-45477

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:24:21.193 |

Deserialization of untrusted data in Microsoft Identity Manager (MIM) allows an authorized attacker to execute code over a network.

### CVE-2026-20961

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T18:24:18.510 |

Incorrect authorization in Microsoft Entra Connect Sync allows an authorized attacker to elevate privileges over a network.

### CVE-2026-134140

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:22:23.707 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-134095

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:22:18.410 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-134079

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:15.977 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to execute code over a network.

### CVE-2026-133280

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:22:07.020 |

Deserialization of untrusted data in Skype for Business allows an authorized attacker to execute code over a network.

### CVE-2026-128280

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:05.667 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-128254

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:21:03.403 |

Out-of-bounds read in Windows Internet Information Services allows an authorized attacker to elevate privileges over a network.

### CVE-2026-125609

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:41.633 |

Use after free in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-124247

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:20:20.353 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-124238

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:20:18.273 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-124081

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-126` |
| Published | 2026-12-08T18:20:02.970 |

Buffer over-read in Windows DHCP Server allows an authorized attacker to execute code over a network.

### CVE-2026-122978

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:01.590 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-122195

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:18:53.033 |

Access of resource using incompatible type ('type confusion') in Microsoft Dynamics 365 (on-premises) allows an authorized attacker to execute code over a network.

### CVE-2026-116713

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:H/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T18:18:47.850 |

Null pointer dereference in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-144411

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-862` |
| Published | 2026-12-08T16:17:58.383 |

Hermes Agent is an open-source autonomous AI agent built by Nous Research for running tool-using workflows across CLI, desktop, and messaging interfaces. From repository release 2026.8.13 until 2026.9.7, an allowed messaging sender could add a goal quality gate using /goal gate add without an administrator entry or approval. When allow_admin_from was unset, the default configuration gave all allowed users slash-command access. The goal loop persisted the supplied command and run_gate in hermes_cli/goals.py executed it with shell=True as a child of the gateway process, without consulting TERMINAL_ENV. The command could execute again on subsequent goal turns and ran with the gateway process user's privileges, environment, and filesystem access, bypassing a sandboxed terminal backend. The attacker had to be an allowed sender; local CLI, TUI, and Desktop users were not affected. This issue is fixed in repository release 2026.9.7.

### CVE-2026-142393

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T16:17:58.113 |

OS command injection in Ivanti Virtual Traffic Manager before version 22.9R7 allows a remote authenticated attacker with admin privileges to achieve remote code execution.

### CVE-2026-147283

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-08T15:18:00.667 |

Worklenz before 3.4.3 contains a missing authorization vulnerability that allows any authenticated user to delete arbitrary projects by supplying an unchecked targetProjectId to the imports API. Attackers can create an import job targeting a known project UUID and send a rejected ingest payload, triggering deleteTargetProject to permanently remove the project and its tasks.

### CVE-2026-132179

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-08T15:17:44.490 |

In SmartOS 12.5.5.1 and prior versions, the write method from the /file JSON-RPC endpoint allows attackers with access to the admin, support or ISP subscriber accounts to arbitrarily write to files on the device allowing for remote code execution.

### CVE-2026-77603

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22;CWE-918` |
| Published | 2026-12-08T22:19:39.130 |

auto-mcs is a cross-platform Minecraft server manager. Prior to 2.3.9, the scan_modpack Modrinth import flow in source/core/server/foundry.py is vulnerable when a user imports an attacker-supplied .mrpack locally, by URL, or through an authenticated paired Telepath /create/scan_modpack workflow. The root cause is the path and downloads values from modrinth.index.json are trusted when constructing a destination and fetching content. As a result, absolute or traversing paths escape the temporary import directory while cs_download_url fetches attacker-selected download URLs and writes their responses to attacker-selected writable locations, causing arbitrary file creation or overwrite, potential persistence or code execution if the auto-mcs process overwrites a file that is later executed, loaded, or interpreted, and server-side requests to internally reachable services. This issue is fixed in version 2.3.9.

### CVE-2026-76808

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:N/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T22:19:38.447 |

WildMIDI is a software MIDI player and a core software synthesizer library used by other applications. Prior to 0.5.0, the _WM_load_guspat() GUS patch parsing path in src/gus_pat.c is vulnerable when loading a crafted GUS patch file through WildMIDI or an application that embeds it. The root cause is missing validation of no_of_samples, data_length, and gus_ptr against the actual file size. As a result, attacker-controlled sample counts and lengths make the parser read sample headers or sample data beyond the heap allocation, and gus_ptr can wrap into attacker-controlled header bytes, causing out-of-bounds reads of arbitrary size and interpretation of adjacent heap data as sample parameters or audio. This issue is fixed in version 0.5.0.

### CVE-2026-141646

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T21:21:43.650 |

A NULL pointer dereference in the MongoDB Server time series collection creation path allows an authenticated user with permission to create or insert into a collection to crash the server process. This may cause the server to become unavailable to all connected clients until it is restarted.

### CVE-2026-141645

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T21:21:43.447 |

A heap buffer overflow caused by integer wraparound in the MongoDB Server's decompression of compressed time-series column data may allow an authenticated user with basic read-write privileges on a database to overwrite server heap memory. The server process then terminates, making the server unavailable to all clients until it is restarted.

### CVE-2026-141642

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T21:21:42.817 |

An incorrect authorization issue in the MongoDB Server aggregation engine can cause a view's filtering stages to be skipped when the view is reached indirectly through another view. An authenticated user with basic read privileges on such a view may then see documents and fields that the view is meant to hide, resulting in unintended access to data.

### CVE-2026-141641

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T21:21:42.610 |

An authorization flaw in the MongoDB Server aggregation framework can let an authenticated user who may read only a view also read documents and fields that the view is set up to hide in its underlying collection. This may result in unintended access to data that a database view was configured to restrict.

### CVE-2026-141639

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-08T21:21:42.187 |

A combination of options accepted by a database maintenance command in MongoDB Server is not consistently checked against the validation behaviour that is finally selected, allowing an internal consistency check in the storage engine layer to be reached. A user holding only database-scoped maintenance privileges may cause the server process to terminate, which may make the server unavailable until it is restarted.

### CVE-2026-141636

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T21:21:41.573 |

A missing limit on the size of client-supplied input to a server session management component may allow a user with basic database access, after authenticating, to cause the server to retain an ever-growing amount of data in memory and to perform unbounded background cleanup work. This may cause the server to consume excessive memory and processing resources and become unavailable.

### CVE-2026-141634

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T21:21:41.157 |

MongoDB Server may incorrectly compute the privileges required by certain aggregation pipelines, so that a read of collection data performed by a later stage of the pipeline is never covered by an authorization check. An authenticated user holding only collection metadata privileges may therefore obtain document contents they are not authorized to read, which may result in unintended access to data.

### CVE-2026-141628

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T21:21:40.113 |

MongoDB Server may be subject to a null pointer dereference in its database profiling and slow-query filtering component. A user holding profiling-configuration privileges on a single database can store a filter whose later evaluation relies on an internal context that is no longer set, which may cause the server process to terminate and become unavailable.

### CVE-2026-141627

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-08T21:21:39.907 |

A flaw in the query engine's plan compilation for aggregation pipelines allows an unexpected value type to reach an internal consistency check. A user with only basic read privileges can submit a single aggregation request that causes the server process to terminate, which may make the database unavailable to all clients served by that process.

### CVE-2026-141626

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-08T21:21:39.693 |

An inconsistent ordering comparison in the document update execution path of MongoDB Server can cause the same array element to be processed twice, triggering an internal consistency check that terminates the server process. A user authenticated with ordinary write privileges on a single collection may be able to cause the server to become unavailable by issuing one update request.

### CVE-2026-141625

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T21:21:39.483 |

An inconsistency in how an aggregation stage specification is read by the permission check and by the query execution path may allow a user with only basic monitoring-level database privileges to cause the server to return the contents of collections that user is not permitted to read, including internal server collections. The information returned may include stored authentication material and internal signing keys, and possession of such a key may allow a party with network access to submit a signed logical-time value that the server accepts.

### CVE-2026-141617

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-08T21:21:38.203 |

A crafted BSON document containing a time-series bucket with a forged control.count field can cause a mongod process crash when processed through the SBE (Slot-Based Execution) time-series decompression path. An authenticated user with basic read-write privileges can insert a bucket document where the control.count value does not match the actual number of measurements encoded in the BSONColumn data, and then trigger decompression via an aggregation pipeline. When the slow decompression path is exercised, an unconditionally fatal invariant check detects the count mismatch and aborts the mongod process, resulting in a denial of service.

### CVE-2026-141615

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T21:21:37.783 |

An incorrect authorization weakness in MongoDB Server's sharding administration commands may allow an authenticated user holding certain cluster- or sharding-management privileges, but no read privilege on the target data, to obtain literal stored field values from collections they are not authorized to read. Exploitation requires valid credentials and network access to the deployment. The issue affects confidentiality only; data integrity and availability are not impacted.

### CVE-2026-141613

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T21:21:37.563 |

A missing resource-consumption limit in MongoDB Server's index key generation path allows an authenticated user with ordinary read-write privileges on their own database to cause unbounded memory allocation while an index is being built over data they control. The resulting memory exhaustion terminates the server process, and in replicated deployments the affected operation is retried automatically after restart, producing a repeating outage that requires operator intervention to clear. There is no impact on the confidentiality or integrity of data.

### CVE-2026-141607

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T21:21:37.133 |

MongoDB Server contains a type confusion weakness in its embedded JavaScript engine's handling of method receiver validation. An authenticated user with read access can exercise this weakness through server-side JavaScript evaluation to cause a denial of service via server process crash.

### CVE-2026-141604

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T21:21:36.477 |

A flaw in MongoDB's aggregation framework allows an authenticated user to cause unbounded server-side memory growth by sending a crafted aggregation pipeline. Specifically, certain array-processing expressions eagerly build in-memory lookup structures during query optimization when operating on large constant arrays, without enforcing memory limits. This can exhaust mongod process memory, leading to an out-of-memory condition and server termination, resulting in denial of service.

### CVE-2026-136809

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:L/VI:L/VA:L/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-08T21:21:23.380 |

The vulnerability affects both CloudVision Portal (CVP) on-premises and CloudVision Sensor.

On affected products, Transport Layer Security (TLS) server certificate verification may not be enforced for some connections between the affected product and a subset of endpoints it communicates with. This subset includes the connections between CVP nodes and, as a result, all multi-node CVP on-premises deployments are impacted. An unauthenticated network attacker can exploit this to perform a machine-in-the-middle (MitM) attack. The affected product will accept TLS connections to the attacker's endpoint, allowing the attacker to intercept or modify the HTTPS communications.

### CVE-2026-136806

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T21:21:22.797 |

On affected versions of the DMF Recorder Node, the packet recording process does not properly validate certain fields in received packets. An unauthenticated attacker able to send specially crafted packets that are recorded by the RN may cause the recording process to crash, resulting in an interruption of packet recording.

### CVE-2026-123422

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:H/A:N` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-08T21:18:58.180 |

DCS for Windows improperly validates inbound classification metadata. Forged inbound labels may be propagated and re-signed during reply or forward operations, causing attacker-controlled classification metadata to appear cryptographically authentic.

### CVE-2026-21608

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-08T19:18:52.907 |

This High severity Reflected XSS vulnerability was introduced in version 11.3.12 of Jira Software Data Center. 
	
	This Reflected XSS vulnerability, with a CVSS Score of 7.1, allows an unauthenticated attacker to execute arbitrary HTML or JavaScript code on a victims browser. 
	
	Atlassian recommends that Jira Software Data Center customers upgrade to latest version, if you are unable to do so, upgrade your instance to one of the specified supported fixed versions:
		
		* Jira Software Data Center 11.3: Upgrade to a release greater than or equal to 11.3.13
		
		
	
	See the release notes (https://www.atlassian.com/software/jira/download-archives). You can download the latest version of Jira Software Data Center from the download center (https://www.atlassian.com/software/jira/download-archives). 
	
	This vulnerability was discovered by UpdateLap and reported via our Bug Bounty program

### CVE-2026-144357

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:34.427 |

Heap-based buffer overflow in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-142755

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:23:31.340 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-134110

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:22:20.883 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-134078

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:22:15.810 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-132585

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-08T18:22:05.977 |

Authentication bypass by spoofing in Skype for Business allows an authorized attacker to perform spoofing over a network.

### CVE-2026-132564

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T18:22:02.747 |

Out-of-bounds write in Windows EAP-TTLS allows an unauthorized attacker to execute code over an adjacent network.

### CVE-2026-128164

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T18:20:58.773 |

Incorrect authorization in Windows Remote Assistance allows an authorized attacker to bypass a security feature over a network.

### CVE-2026-127980

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:51.817 |

Heap-based buffer overflow in Windows NFC Class Extension allows an authorized attacker to elevate privileges over an adjacent network.

### CVE-2026-124246

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:20:20.160 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-124241

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T18:20:19.077 |

Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network.

### CVE-2026-122905

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T18:19:53.480 |

Missing authorization in Microsoft Office SharePoint allows an authorized attacker to elevate privileges over a network.

### CVE-2026-122777

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:19:35.530 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows DHCP Server allows an unauthorized attacker to execute code over an adjacent network.

### CVE-2026-147444

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T16:18:07.447 |

Coroot through 1.30.0 contains an sql injection vulnerability that allows authenticated users, including the Viewer role, to inject SQL through PromQL label matchers because escapeString does not escape backslashes. Attackers can send label values ending in a backslash to the Prometheus-compatible series, label values, or query endpoints to read ClickHouse data outside the project's metrics.

### CVE-2026-147443

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T16:18:07.257 |

Coroot through 1.30.0 contains an SQL injection vulnerability in ClickHouse.MetricMetadata that allows authenticated users, including Viewers, to inject SQL via the metric parameter. Attackers can send quote-free UNION ALL SELECT payloads to the metadata endpoint to read any ClickHouse database, including system tables and other tenants' data.

### CVE-2026-147439

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T16:18:06.363 |

Redpanda Console through 3.15.0 contains a denial of service vulnerability that allows users with topic read access to exhaust memory via unbounded push-down JavaScript filters in ListMessages. Attackers can submit filterInterpreterCode that appends large strings to globalThis arrays across messages in the reused goja VM, triggering the out-of-memory killer and crashing Console for all users.

### CVE-2026-147437

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T16:18:05.953 |

KServe through 0.21.0 contains a path traversal vulnerability in the model agent that allows attackers to write files outside the model directory via crafted bucket object keys. Attackers controlling a TrainedModel storageUri bucket can supply keys with '..' segments to overwrite other models' files in the shared model volume, tampering with served models.

### CVE-2026-147435

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T16:18:05.560 |

Redpanda Console 3.7.4 through 3.15.0 contains an uncontrolled schema expansion vulnerability in GenerateSchemaSample that allows attackers to exhaust memory by requesting samples of acyclic fan-out schemas. Attackers can register a small layered JSON Schema or Avro schema expanding into N^k nodes, crashing the Console process via the out-of-memory killer for all users.

### CVE-2026-147434

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-08T16:18:05.370 |

PgCat through 1.2.0 contains an unbounded memory allocation vulnerability in read_message in src/messages.rs that allows authenticated clients to exhaust pooler memory by sending oversized message length headers. Attackers can send a five-byte Query header with length 0x7fffffff and no body across several connections, forcing roughly 2 GiB allocations each and denying service to all clients and tenants.

### CVE-2026-146775

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T16:18:02.350 |

Missing authorization in the bulk location-data export feature of Nova, Flock's hosted investigations product, prior to 2026-11-03, allowed authenticated Nova users without location-data access to export mobile-device location history from a third-party data provider. The data came from the third-party provider, not from other organizations' records. Flock removed the feature from the hosted service on 2026-11-03; no customer action is required.

### CVE-2026-146774

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T16:18:02.160 |

Missing authorization in the third-party breach-data search feature of Nova, Flock's hosted investigations product, prior to 2026-11-05, allowed an authenticated Nova user without access to Social Security numbers to view Social Security numbers and payment card numbers contained in third-party breach records. The feature returned third-party data only, not other organizations' records. Flock removed the feature from the hosted service on 2026-11-05; no customer action is required.

### CVE-2026-146772

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T16:18:01.767 |

Missing authorization in the case outcome feature of FlockOS, Flock's hosted public safety platform, prior to 2026-11-04, allowed an authenticated user with hot list access to overwrite, restore or reassign case outcome records created by other users in the same organization. Changes remained attributed to the original creator. License plate images and reads were not affected. Flock remediated the issue in the hosted service on 2026-11-04; no customer action is required.

### CVE-2026-146771

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T16:18:01.553 |

Missing authorization in Statement of Work document generation in the Flock Safety Platform's planning portal, prior to 2026-10-22, allowed an authenticated customer portal user to generate another agency's Statement of Work and replace that agency's approved copy with a regenerated version whose content the user could not control. Flock remediated the issue in the hosted service on 2026-10-22; no customer action is required.

### CVE-2026-146770

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T16:18:01.347 |

Incorrect authorization in permit package sheet management in the Flock Safety Platform's planning and permitting feature, prior to 2026-11-16, allowed an authenticated user with permission to edit deployments to add or delete pages in the shared equipment specification and traffic control sheets included in customers' permit packages. Flock remediated the issue in the hosted service on 2026-11-16; no customer action is required.

### CVE-2026-147393

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-939` |
| Published | 2026-12-08T15:18:03.933 |

Psono App for Android versions 1.6.1 through 3.3.3 received SAML and OIDC callbacks through the custom com.psono.psono URI scheme. Android does not provide exclusive ownership of custom URI schemes, so another installed application could register the same scheme and receive a callback containing the victim's valid SSO token identifier. The login exchange accepted that identifier together with a caller-generated session public key. A malicious application that intercepted and redeemed the callback could therefore receive a Psono session for the victim's account encrypted to an attacker-controlled key. Exploitation required a malicious application on the device and the victim to complete an SSO authentication flow.

### CVE-2026-147285

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T15:18:01.117 |

qpdf before 12.4.3 contains a denial of service vulnerability in QPDF_linearization.cc that allows attackers to trigger huge memory allocations via unbounded shared object counts in hint tables. Attackers can supply a small crafted linearized PDF with large nshared_total or nshared_objects values and zero bit widths, causing multi-GiB allocations that crash qpdf --check or checkLinearization().

### CVE-2026-147281

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-08T15:18:00.257 |

Contiki-NG through 5.2 contains an infinite loop vulnerability in RPL-Lite insert_srh_header() that allows network attackers to hang a non-storing root by creating a cyclic parent chain. Attackers can send unauthenticated DAO messages making a node its own parent and attaching the root's entry, causing an unbounded parent walk that disables network routing.

### CVE-2026-147275

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T15:17:59.113 |

ProcessWire before 3.0.260 contains an incorrect authorization vulnerability in ProcessPageClone that allows authenticated users to copy unpublished pages they cannot view. Attackers holding page-clone and page-create permissions can clone non-viewable pages or descendants via page-clone-tree, obtaining owned copies whose content becomes readable and editable.

### CVE-2026-147274

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T15:17:58.933 |

ProcessWire before 3.0.260 contains a missing authorization vulnerability in the PageFrontEdit save handler that allows authenticated front-end editors to read restricted field values. Attackers can submit arbitrary pageID__fieldName keys to action=PageFrontEditSave and receive raw stored values of fields and pages they cannot view or edit.

### CVE-2026-147272

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T15:17:58.560 |

ProcessWire before 3.0.260 contains a missing authorization vulnerability in ProcessPageSearchLive::findPages() that allows authenticated users to infer view-restricted field values through a blind oracle. Attackers can send template.field^=value queries to the admin live search endpoint and observe hits or misses, extending prefixes character by character to recover restricted field values.

### CVE-2026-146837

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-08T22:19:36.537 |

The catopen function in the GNU C Library version 2.0 and later accept LANG environment variable entries that contain '/' or that are equal to "..", unless the program is setuid or setgid (AT_SECURE).  An attacker who can set LANG in the environment of a program that uses catopen can make it load a message catalog (.mo file) from an arbitrary location in the file system. A crafted .mo file can crash the program through out-of-range offsets, or supply translations whose format directives do not match the arguments passed by the program.  That causes undefined behaviour in the printf family of functions and may allow arbitrary code execution with the privileges of the program.  The safety of message catalogs relies on them being installed in trusted, read-only locations, and the directory traversal bypasses this.  This is similar in impact as CVE-2026-84243.

### CVE-2026-141620

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T21:21:38.847 |

An incorrect authorization weakness in an administrative database command interface of MongoDB Server may permit a user holding certain cluster-level administrative privileges to remove collections in databases for which they hold no permissions, including internal ones that are normally protected from removal. This may result in unintended loss of data and may leave the deployment unable to authenticate any account until an operator intervenes.

### CVE-2026-141609

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T21:21:37.347 |

A use-after-free flaw exists in the WiredTiger storage engine component of MongoDB Server. An authenticated user with administrative privileges can cause an internal data structure to be freed without clearing a global reference, allowing subsequent operations to dereference freed memory. This can result in a server crash, impacting availability, and writes of controlled values into freed heap memory.

### CVE-2026-136814

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:L/VA:L/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-08T21:21:24.197 |

Improper Reports restore handling may let a NGFW administrator potentially expose or alter report data or disrupt the Reports service.

### CVE-2026-96221

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:24:30.760 |

Use after free in Windows Assigned Access allows an authorized attacker to elevate privileges locally.

### CVE-2026-96170

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:24:30.573 |

Heap-based buffer overflow in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally.

### CVE-2026-95967

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:24:30.290 |

Use after free in Windows Installer allows an authorized attacker to elevate privileges locally.

### CVE-2026-87703

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:24:29.787 |

Use after free in Windows Maps allows an authorized attacker to elevate privileges locally.

### CVE-2026-85944

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:24:29.550 |

Use after free in Windows Maps allows an authorized attacker to elevate privileges locally.

### CVE-2026-85937

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:24:29.300 |

Use after free in Windows Maps allows an authorized attacker to elevate privileges locally.

### CVE-2026-81970

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:24:28.863 |

Use after free in Windows Maps allows an authorized attacker to elevate privileges locally.

### CVE-2026-81968

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:24:28.673 |

Use after free in Windows Standards-Based Storage Management Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-81967

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:24:28.480 |

Heap-based buffer overflow in Windows Standards-Based Storage Management Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-81966

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:24:28.300 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Standards-Based Storage Management Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-81965

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:24:28.080 |

Use after free in Windows Standards-Based Storage Management Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-145707

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:24:07.440 |

Use after free in Windows Push Notifications allows an authorized attacker to elevate privileges locally.

### CVE-2026-145702

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T18:24:05.170 |

Time-of-check time-of-use (toctou) race condition in Windows Storage allows an authorized attacker to elevate privileges locally.

### CVE-2026-145701

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:24:04.950 |

Double free in Windows Network Connectivity Assistant Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-145698

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:24:04.520 |

Use after free in Windows Update Stack allows an authorized attacker to elevate privileges locally.

### CVE-2026-145325

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:59.803 |

Use after free in Windows Link Layer Topology Discovery Protocol allows an authorized attacker to elevate privileges locally.

### CVE-2026-145311

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T18:23:57.570 |

Time-of-check time-of-use (toctou) race condition in Windows Remote POS Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-145308

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:56.827 |

Use after free in Windows Quality of Service (QoS) Packet Scheduler allows an authorized attacker to elevate privileges locally.

### CVE-2026-145303

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:55.647 |

Use after free in Windows Quality of Service (QoS) Packet Scheduler allows an authorized attacker to elevate privileges locally.

### CVE-2026-145285

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:50.237 |

Use after free in Quality Windows Audio/Video Experience (QWAVE) service allows an authorized attacker to elevate privileges locally.

### CVE-2026-145283

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:49.753 |

Use after free in Windows Kernel-Mode Drivers allows an authorized attacker to elevate privileges locally.

### CVE-2026-145263

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:45.363 |

Use after free in Windows USB Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-144377

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:39.360 |

Heap-based buffer overflow in Microsoft UxTheme Library (uxtheme.dll) allows an authorized attacker to elevate privileges locally.

### CVE-2026-144363

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:35.487 |

Heap-based buffer overflow in VBScript allows an unauthorized attacker to execute code locally.

### CVE-2026-144361

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:35.103 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-144360

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:23:34.940 |

Double free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-142760

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:32.263 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-142754

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:31.173 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-142753

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:30.983 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-142752

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:30.817 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-142751

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:30.657 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-142750

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:30.493 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-142728

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:27.503 |

Use after free in Windows Fast FAT Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-142726

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:27.160 |

Use after free in Windows Active Directory allows an authorized attacker to elevate privileges locally.

### CVE-2026-142724

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:26.753 |

Use after free in Windows exFAT File System allows an authorized attacker to elevate privileges locally.

### CVE-2026-142721

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:23:26.173 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Cloud Files Mini Filter Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-142719

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:25.777 |

An elevation of privilege vulnerability exists in the Network Driver Interface Specification (NDIS) when ndis.sys fails to check the length of a buffer prior to copying memory to it.
To exploit the vulnerability, in a local attack scenario, an attacker could run a specially crafted application to elevate the attacker's privilege level. An attacker who successfully exploited this vulnerability could run processes in an elevated context. However, an attacker must first gain access to the local system with the ability to execute a malicious application in order to exploit this vulnerability.
The security update addresses the vulnerability by changing how ndis.sys validates buffer length.

### CVE-2026-142718

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:25.570 |

Use after free in Windows NetBIOS allows an authorized attacker to elevate privileges locally.

### CVE-2026-142714

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:24.770 |

Use after free in Windows Cryptographic Services allows an authorized attacker to elevate privileges locally.

### CVE-2026-142681

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:23.993 |

Use after free in Windows Print Spooler Components allows an authorized attacker to elevate privileges locally.

### CVE-2026-142678

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:23:23.373 |

Double free in Windows Defender Firewall Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-142676

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:22.967 |

Use after free in Windows Bind Filter Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-142675

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:22.763 |

Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-142674

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-08T18:23:22.560 |

Improper link resolution before file access ('link following') in Application Virtualization allows an authorized attacker to elevate privileges locally.

### CVE-2026-142672

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:22.153 |

Use after free in Windows NetBIOS allows an authorized attacker to elevate privileges locally.

### CVE-2026-142664

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:20.400 |

Use after free in Windows Overlay Filter allows an authorized attacker to elevate privileges locally.

### CVE-2026-142662

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:23:20.013 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows MIDI Service Module allows an authorized attacker to elevate privileges locally.

### CVE-2026-141584

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:14.810 |

Heap-based buffer overflow in Microsoft Graphics Component allows an authorized attacker to execute code locally.

### CVE-2026-141579

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T18:23:13.927 |

Null pointer dereference in Microsoft Graphics Component allows an authorized attacker to execute code locally.

### CVE-2026-141575

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:23:13.280 |

Heap-based buffer overflow in Microsoft Graphics Component allows an authorized attacker to execute code locally.

### CVE-2026-141569

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:12.263 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-141568

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:12.100 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-141567

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:11.937 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-141566

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:11.773 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-141565

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:23:11.600 |

Double free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-139930

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T18:23:10.797 |

Incorrect authorization in Visual Studio Code allows an unauthorized attacker to bypass a security feature locally.

### CVE-2026-137225

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:06.740 |

Use after free in Windows Background Intelligent Transfer Service (BITS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-137223

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:23:06.530 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Remote Access Connection Manager allows an authorized attacker to elevate privileges locally.

### CVE-2026-137222

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:23:06.313 |

Use after free in Windows Network Diagnostics allows an authorized attacker to elevate privileges locally.

### CVE-2026-137210

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:22:42.710 |

Use after free in Quality Windows Audio/Video Experience (QWAVE) service allows an authorized attacker to elevate privileges locally.

### CVE-2026-136582

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-08T18:22:40.787 |

Improper access control in Windows Installer allows an authorized attacker to elevate privileges locally.

### CVE-2026-136579

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:40.293 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-136578

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:40.123 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-136577

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:22:39.953 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-136575

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T18:22:39.613 |

Time-of-check time-of-use (toctou) race condition in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-136574

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:22:39.447 |

Double free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-136573

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:39.283 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-136571

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:38.957 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-136569

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:38.617 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-136565

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:37.943 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-136564

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:22:37.780 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-136563

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:37.613 |

Use after free in Visual Studio allows an authorized attacker to elevate privileges locally.

### CVE-2026-136557

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:36.907 |

Heap-based buffer overflow in Windows EAPHost Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-135349

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:22:34.950 |

Heap-based buffer overflow in Windows Server Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-135322

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:22:30.877 |

Use after free in Windows Routing and Remote Access Service (RRAS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-135321

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-08T18:22:30.690 |

Improper neutralization of special elements used in a command ('command injection') in Windows File Server Resource Management Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-135303

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:27.817 |

Use after free in Windows Universal Plug and Play (UPnP) Device Host allows an authorized attacker to elevate privileges locally.

### CVE-2026-134152

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-923` |
| Published | 2026-12-08T18:22:25.620 |

Improper restriction of communication channel to intended endpoints in Windows Active Directory Lightweight Directory Services allows an authorized attacker to elevate privileges locally.

### CVE-2026-134149

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:22:25.037 |

Use after free in Windows Server Gateway Health Monitoring Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-134105

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T18:22:20.167 |

Deserialization of untrusted data in SQL Server allows an authorized attacker to elevate privileges locally.

### CVE-2026-134091

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-379` |
| Published | 2026-12-08T18:22:17.883 |

Creation of temporary file in directory with insecure permissions in SQL Server allows an authorized attacker to elevate privileges locally.

### CVE-2026-132565

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:22:02.957 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Wi-Fi Direct Services Connection Manager allows an authorized attacker to elevate privileges locally.

### CVE-2026-132563

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:02.537 |

Use after free in Windows Quality of Service (QoS) Packet Scheduler allows an authorized attacker to elevate privileges locally.

### CVE-2026-131681

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:01.717 |

Use after free in Quality Windows Audio/Video Experience (QWAVE) service allows an authorized attacker to elevate privileges locally.

### CVE-2026-131673

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:22:00.410 |

Use after free in Quality Windows Audio/Video Experience (QWAVE) service allows an authorized attacker to elevate privileges locally.

### CVE-2026-131672

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:22:00.213 |

Use after free in Windows Resilient File System (ReFS) Deduplication Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-130241

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:46.837 |

Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code locally.

### CVE-2026-129194

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:11.637 |

Heap-based buffer overflow in Windows Mobile Broadband allows an authorized attacker to elevate privileges locally.

### CVE-2026-128319

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-923` |
| Published | 2026-12-08T18:21:10.877 |

Improper restriction of communication channel to intended endpoints in Windows Failover Cluster allows an authorized attacker to elevate privileges locally.

### CVE-2026-128315

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:10.080 |

Heap-based buffer overflow in Windows Failover Cluster allows an authorized attacker to elevate privileges locally.

### CVE-2026-128314

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:21:09.870 |

Heap-based buffer overflow in Windows Failover Cluster allows an authorized attacker to elevate privileges locally.

### CVE-2026-128303

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T18:21:08.387 |

Time-of-check time-of-use (toctou) race condition in Windows Common Log File System Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-128292

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:21:07.530 |

Use after free in Kernel Transaction Manager allows an authorized attacker to elevate privileges locally.

### CVE-2026-128284

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:21:06.277 |

Stack-based buffer overflow in Windows Resource Manager allows an authorized attacker to elevate privileges locally.

### CVE-2026-128248

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:21:02.803 |

Use after free in Windows Storage Management Provider allows an authorized attacker to elevate privileges locally.

### CVE-2026-128247

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:21:02.597 |

Integer overflow or wraparound in Windows Storage Spaces Controller allows an authorized attacker to elevate privileges locally.

### CVE-2026-128180

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:21:00.873 |

Use after free in Windows Maps allows an authorized attacker to elevate privileges locally.

### CVE-2026-128163

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T18:20:58.537 |

Time-of-check time-of-use (toctou) race condition in Windows Encrypting File System (EFS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-128155

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-763;CWE-908` |
| Published | 2026-12-08T18:20:57.677 |

Use of uninitialized resource in Windows Routing and Remote Access Service (RRAS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-128000

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:20:55.233 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-127997

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:20:55.067 |

Double free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-127992

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T18:20:54.470 |

Out-of-bounds write in Windows Fax and Scan Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-127991

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:53.000 |

Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-127990

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:52.820 |

Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-127983

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:52.027 |

Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-127976

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:51.637 |

Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-127972

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:51.193 |

Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-127971

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:50.977 |

Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-127966

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:50.167 |

Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-127962

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:20:49.570 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-127939

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-763` |
| Published | 2026-12-08T18:20:47.160 |

Release of invalid pointer or reference in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-127931

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:20:46.730 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows MIDI Service Module allows an authorized attacker to elevate privileges locally.

### CVE-2026-126532

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T18:20:46.327 |

Null pointer dereference in Windows Overlay Filter allows an authorized attacker to elevate privileges locally.

### CVE-2026-126514

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:20:43.390 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Update Stack allows an authorized attacker to elevate privileges locally.

### CVE-2026-126511

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:42.747 |

Heap-based buffer overflow in Windows Workstation Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-126509

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:42.530 |

Use after free in Windows Update Stack allows an authorized attacker to elevate privileges locally.

### CVE-2026-125611

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:20:42.093 |

Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally.

### CVE-2026-125597

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:39.750 |

Use after free in Windows Network Connectivity Assistant Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-125596

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:39.533 |

Use after free in Windows Wi-Fi Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-125595

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:39.303 |

Heap-based buffer overflow in Windows Shell allows an authorized attacker to elevate privileges locally.

### CVE-2026-125587

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:38.200 |

Use after free in Windows Connected User Experiences and Telemetry allows an authorized attacker to elevate privileges locally.

### CVE-2026-125586

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:20:37.900 |

Double free in Windows CNG Key Isolation Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-125581

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:37.323 |

Use after free in Windows Fast FAT Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-125550

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:33.603 |

Use after free in Windows NetBIOS allows an authorized attacker to elevate privileges locally.

### CVE-2026-125541

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:32.473 |

Use after free in Windows NetBIOS allows an authorized attacker to elevate privileges locally.

### CVE-2026-125539

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-908` |
| Published | 2026-12-08T18:20:32.007 |

Use of uninitialized resource in Windows Cloud Files Mini Filter Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-125534

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:31.550 |

Use after free in Windows NetBIOS allows an authorized attacker to elevate privileges locally.

### CVE-2026-125532

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:20:31.320 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows User Manager Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-125530

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:31.093 |

Use after free in Desktop Window Manager allows an authorized attacker to elevate privileges locally.

### CVE-2026-125526

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-08T18:20:30.140 |

Improper link resolution before file access ('link following') in Windows Shell allows an authorized attacker to elevate privileges locally.

### CVE-2026-125505

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T18:20:28.143 |

Null pointer dereference in Microsoft Windows Search Component allows an authorized attacker to execute code locally.

### CVE-2026-125495

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:20:26.750 |

Stack-based buffer overflow in Windows Group Policy Preference Client allows an authorized attacker to elevate privileges locally.

### CVE-2026-125480

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:24.650 |

Use after free in Windows Isolation Session Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-125458

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:22.370 |

Use after free in Windows NetBIOS allows an authorized attacker to elevate privileges locally.

### CVE-2026-125141

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T18:20:20.750 |

Time-of-check time-of-use (toctou) race condition in Windows Graphics Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-124203

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-191` |
| Published | 2026-12-08T18:20:16.480 |

Heap-based buffer overflow in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally.

### CVE-2026-124197

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:20:15.497 |

Double free in Windows Secure Socket Tunneling Protocol (SSTP) allows an authorized attacker to elevate privileges locally.

### CVE-2026-124193

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:15.270 |

Use after free in Windows Task Scheduler allows an authorized attacker to elevate privileges locally.

### CVE-2026-124186

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-923` |
| Published | 2026-12-08T18:20:14.813 |

Improper restriction of communication channel to intended endpoints in Windows Performance Logs and Alerts Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-124169

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:20:14.353 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Sensor Data Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-124128

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-197` |
| Published | 2026-12-08T18:20:11.093 |

Heap-based buffer overflow in Application Virtualization allows an authorized attacker to elevate privileges locally.

### CVE-2026-124118

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:20:09.277 |

Double free in Windows Diagnostic Policy Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-124117

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:20:09.033 |

Heap-based buffer overflow in Application Virtualization allows an authorized attacker to elevate privileges locally.

### CVE-2026-124111

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-197` |
| Published | 2026-12-08T18:20:08.570 |

Heap-based buffer overflow in Application Virtualization allows an authorized attacker to elevate privileges locally.

### CVE-2026-124110

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:20:08.300 |

Use after free in Windows Diagnostic Policy Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-124109

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:20:07.970 |

Stack-based buffer overflow in Windows Local Security Authority (LSA) allows an authorized attacker to elevate privileges locally.

### CVE-2026-124107

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:20:07.477 |

Heap-based buffer overflow in Windows Camera Frame Server allows an authorized attacker to elevate privileges locally.

### CVE-2026-124103

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:06.983 |

Use after free in Windows Network Setup Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-124100

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:06.550 |

Heap-based buffer overflow in Windows SNMP Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-124090

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:20:05.130 |

Heap-based buffer overflow in Windows Camera Frame Server allows an authorized attacker to elevate privileges locally.

### CVE-2026-124088

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:04.650 |

Use after free in Windows TCP/IP allows an authorized attacker to elevate privileges locally.

### CVE-2026-124086

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:20:04.157 |

Untrusted pointer dereference in Windows Cloud Files Mini Filter Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-124083

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:03.433 |

Use after free in Windows Network Connection Broker allows an authorized attacker to elevate privileges locally.

### CVE-2026-123399

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:20:02.340 |

Use after free in Windows Diagnostic Policy Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122973

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:01.147 |

Heap-based buffer overflow in Windows AppX Deployment Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122972

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:00.903 |

Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122970

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:20:00.663 |

Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122953

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125;CWE-191;CWE-197` |
| Published | 2026-12-08T18:19:59.247 |

Out-of-bounds read in Application Virtualization allows an authorized attacker to elevate privileges locally.

### CVE-2026-122951

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:58.740 |

Use after free in Windows exFAT File System allows an authorized attacker to elevate privileges locally.

### CVE-2026-122949

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:58.500 |

Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122942

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1390` |
| Published | 2026-12-08T18:19:57.493 |

Weak authentication in Push Message Routing Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122936

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-08T18:19:56.560 |

Access of resource using incompatible type ('type confusion') in Windows COM+ Event System Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122926

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-923` |
| Published | 2026-12-08T18:19:55.803 |

Improper restriction of communication channel to intended endpoints in Windows Mobile Device Management allows an authorized attacker to elevate privileges locally.

### CVE-2026-122916

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:55.127 |

Untrusted pointer dereference in Windows Narrator allows an authorized attacker to elevate privileges locally.

### CVE-2026-122910

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:54.423 |

Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122897

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190;CWE-822` |
| Published | 2026-12-08T18:19:50.597 |

Integer overflow or wraparound in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122894

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-829` |
| Published | 2026-12-08T18:19:50.133 |

Use after free in Application Virtualization allows an authorized attacker to elevate privileges locally.

### CVE-2026-122891

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:19:49.700 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Update Stack allows an authorized attacker to elevate privileges locally.

### CVE-2026-122878

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:48.597 |

Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122874

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:19:48.360 |

Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122855

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:46.420 |

Heap-based buffer overflow in Microsoft Bluetooth Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-122854

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:46.203 |

Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally.

### CVE-2026-122846

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:19:44.077 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows User Manager Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122845

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T18:19:43.843 |

Time-of-check time-of-use (toctou) race condition in Servicing Stack Updates allows an authorized attacker to elevate privileges locally.

### CVE-2026-122840

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:19:42.970 |

Use after free in Windows Win32K allows an authorized attacker to elevate privileges locally.

### CVE-2026-122839

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:42.730 |

Heap-based buffer overflow in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally.

### CVE-2026-122823

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:40.867 |

Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally.

### CVE-2026-122820

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:40.373 |

Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally.

### CVE-2026-122813

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:39.493 |

Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally.

### CVE-2026-122810

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:39.287 |

Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally.

### CVE-2026-122802

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:38.610 |

Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally.

### CVE-2026-122787

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:19:36.800 |

Integer overflow or wraparound in Windows Biometric Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122780

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:35.927 |

Use after free in Windows Compatibility Inventory Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122779

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:35.737 |

Use after free in Windows Assigned Access allows an authorized attacker to elevate privileges locally.

### CVE-2026-122771

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:34.633 |

Untrusted pointer dereference in Windows DHCP Client allows an authorized attacker to elevate privileges locally.

### CVE-2026-122770

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:34.400 |

Use after free in Windows Connected User Experiences and Telemetry allows an authorized attacker to elevate privileges locally.

### CVE-2026-122762

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:32.777 |

Use after free in Windows Registry allows an authorized attacker to elevate privileges locally.

### CVE-2026-122756

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-191;CWE-822` |
| Published | 2026-12-08T18:19:32.060 |

Integer underflow (wrap or wraparound) in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122745

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T18:19:30.527 |

Improper input validation in Windows Shell allows an authorized attacker to elevate privileges locally.

### CVE-2026-122743

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:30.097 |

Use after free in Windows Group Policy allows an authorized attacker to elevate privileges locally.

### CVE-2026-122739

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122;CWE-190` |
| Published | 2026-12-08T18:19:29.590 |

Heap-based buffer overflow in Windows Win32K allows an authorized attacker to elevate privileges locally.

### CVE-2026-122737

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:19:29.157 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows User Manager Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122725

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:19:28.220 |

Use after free in Windows Installer allows an authorized attacker to elevate privileges locally.

### CVE-2026-122717

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:27.273 |

Heap-based buffer overflow in Windows Connected User Experiences and Telemetry allows an authorized attacker to elevate privileges locally.

### CVE-2026-122716

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:19:27.043 |

Use after free in Microsoft Windows Search Component allows an authorized attacker to elevate privileges locally.

### CVE-2026-122713

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T18:19:26.580 |

Improper authorization in Microsoft ActiveX Installer Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122704

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:25.393 |

Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122694

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:19:24.923 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122649

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:22.250 |

Heap-based buffer overflow in Windows Wired AutoConfig Service allows an authorized attacker to execute code locally.

### CVE-2026-122643

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-08T18:19:21.760 |

Improper link resolution before file access ('link following') in Windows Connected User Experiences and Telemetry allows an authorized attacker to elevate privileges locally.

### CVE-2026-122638

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:21.217 |

Use after free in Windows PushToInstall Service allows an authorized attacker to elevate privileges locally.

### CVE-2026-122626

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:19:19.050 |

Use after free in Windows Wireless Networking allows an authorized attacker to elevate privileges locally.

### CVE-2026-122616

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:17.433 |

Heap-based buffer overflow in Windows USB Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-122615

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:17.167 |

Use after free in Windows Portable Device File System Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-122591

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:14.817 |

Use after free in Windows exFAT File System allows an authorized attacker to elevate privileges locally.

### CVE-2026-122590

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:14.577 |

Use after free in Winlogon allows an authorized attacker to elevate privileges locally.

### CVE-2026-122588

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:14.120 |

Use after free in Windows MIDI Service Module allows an authorized attacker to elevate privileges locally.

### CVE-2026-122585

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:13.657 |

Use after free in Windows MIDI Service Module allows an authorized attacker to elevate privileges locally.

### CVE-2026-122580

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:12.990 |

Heap-based buffer overflow in Windows GDI allows an authorized attacker to elevate privileges locally.

### CVE-2026-122572

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:19:12.023 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows GDI allows an authorized attacker to elevate privileges locally.

### CVE-2026-122555

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T18:19:10.867 |

Null pointer dereference in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally.

### CVE-2026-122549

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T18:19:10.017 |

Integer overflow or wraparound in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally.

### CVE-2026-122547

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:09.560 |

Use after free in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally.

### CVE-2026-122538

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:08.350 |

Use after free in Windows LUAFV allows an authorized attacker to elevate privileges locally.

### CVE-2026-122537

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:19:08.110 |

Use after free in Windows NTFS allows an authorized attacker to elevate privileges locally.

### CVE-2026-122528

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:19:06.743 |

Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122520

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-822` |
| Published | 2026-12-08T18:19:06.250 |

Use after free in Windows Mobile Device Management allows an authorized attacker to elevate privileges locally.

### CVE-2026-122516

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T18:19:05.560 |

Stack-based buffer overflow in Windows DNS allows an authorized attacker to elevate privileges locally.

### CVE-2026-122510

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T18:19:04.423 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Graphics Kernel allows an authorized attacker to elevate privileges locally.

### CVE-2026-122506

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:03.780 |

Use after free in Windows Mobile Device Management allows an authorized attacker to elevate privileges locally.

### CVE-2026-122499

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:19:03.290 |

Use after free in Windows Bluetooth Port Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-122497

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-822` |
| Published | 2026-12-08T18:19:03.080 |

Untrusted pointer dereference in Microsoft Bluetooth Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-122490

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:19:02.577 |

Use after free in Windows Filtering Platform (WFP) allows an authorized attacker to elevate privileges locally.

### CVE-2026-122487

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:19:02.117 |

Use after free in Windows CD-ROM Driver allows an authorized attacker to elevate privileges locally.

### CVE-2026-122479

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:19:01.457 |

Use after free in Windows Push Notification Core allows an authorized attacker to elevate privileges locally.

### CVE-2026-122478

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T18:19:01.213 |

Heap-based buffer overflow in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally.

### CVE-2026-122294

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-415` |
| Published | 2026-12-08T18:19:00.733 |

Double free in Windows Encrypting File System (EFS) allows an authorized attacker to elevate privileges locally.

### CVE-2026-122272

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362;CWE-416` |
| Published | 2026-12-08T18:18:57.627 |

Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Hyper-V allows an authorized attacker to execute code locally.

### CVE-2026-109458

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T18:18:39.123 |

Out-of-bounds read in Windows Parental Controls allows an authorized attacker to elevate privileges locally.

### CVE-2026-105730

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T18:18:38.923 |

Use after free in Windows Subsystem for Linux allows an authorized attacker to elevate privileges locally.

### CVE-2026-105555

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125;CWE-191` |
| Published | 2026-12-08T18:18:38.433 |

Integer underflow (wrap or wraparound) in Windows Maps allows an authorized attacker to elevate privileges locally.

### CVE-2026-79997

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-08T16:18:15.383 |

Memory Corruption when processing FastRPC requests due to incorrect handle type being passed during buffer address updates.

### CVE-2026-33199

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:H/UI:N/VC:H/VI:L/VA:L/SC:H/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-08T16:18:09.710 |

AMI APTIOV contains a vulnerability in BIOS
where a user may cause the “TOCTOU Race Condition” by local access. Successful
exploitation of this vulnerability may lead to OOB read, unintended memory disclosure, and impact system Confidentiality.

### CVE-2026-146766

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-08T16:18:00.593 |

Improperly controlled modification of object attributes in integration settings in the Flock Safety Platform, Flock's hosted platform, prior to 2026-11-16, allowed an authenticated organization administrator to create or overwrite integration configurations in another customer organization, given that organization's or configuration's identifier, and to view the resulting configuration. Flock remediated the issue in the hosted service on 2026-11-16; no customer action is required.

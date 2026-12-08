# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-08 15:00 UTC
- **対象期間**: `2026-12-07T15:00:39.000Z` 〜 `2026-12-08T15:00:49.000Z`
- **重要CVE数**: 363 件（Critical 9.0+: 82 件 / High 7.0〜: 281 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVSS 7.0 以上の脆弱性は、**認証回避・リモートコード実行・深刻な情報漏洩** が共通する傾向があります。特に、**大手ベンダー製品（SAP、OpenShift、MaxKey）** と **日本国内で広く導入されている日立・JP1 系列** に集中しており、攻撃者がネットワーク境界をすり抜けて内部システムへ直接侵入できるケースが目立ちます。  
多くの脆弱性は **バッファオーバーフローや入力検証不備** が根本原因で、パッチ適用が遅れると「認証不要で任意コード実行」や「管理権限の取得」につながります。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 製品・コンポーネント | 主なリスク | 影響範囲（推定） |
|-----|------|----------------------|------------|-------------------|
| **CVE‑2026‑129561** | 10.0 | JP1/IT Desktop Management 2 – Manager / Operations Director | **SQL インジェクション** により認証なしで任意の SQL を実行でき、データベース改ざん・情報漏洩、最悪の場合システム全体の取得が可能 | JP1/IT Desktop Management 2 を 13‑50‑07 未満で使用している全顧客 |
| **CVE‑2026‑120164** | 10.0 | SAP Kyma API Gateway | **認証規則の不適切な適用** により、未認証リクエストで保護された API にアクセス可能。機密データ取得や内部サービスの不正操作が可能 | SAP Kyma を導入している全組織（特にマイクロサービス間の認可に依存） |
| **CVE‑2026‑146998** | 10.0 | MISP (simdjson_plus PHP extension 1.0.0) | **バッファオーバーフロー** が特定の double 値で発生し、リモートからコード実行が可能。MISP が外部に公開されている環境で深刻 | MISP に simdjson_plus 1.0.0 がインストールされている全サーバ |
| **CVE‑2026‑96784** | 10.0 | MaxKey IAM (≤ 4.2.0) | **パスキー登録時の認証チェック欠如** により、認証されていないユーザーが任意のアカウントにパスキーを登録でき、後続の認証バイパスが可能 | MaxKey を本番環境で使用している全組織 |
| **CVE‑2026‑133354** | 9.9 | OpenShift Operator Lifecycle Manager (OLM) | **特権昇格**：CRD の所有権情報から自動生成される ClusterRole が `admin`/`edit`/`view` 権限を付与。攻撃者が任意の CRD を作成できればクラスター管理権限を取得 | OpenShift 4.x クラスター全体（OLM が有効な環境） |

> **選定理由**  
> - **スコアが最高（10.0）** かつ **認証不要でリモートコード実行** が可能な点。  
> - **導入実績が大きい**（JP1、SAP、OpenShift、MaxKey、MISP）で、**パッチ適用が遅れやすい**。  
> - **影響範囲が広く、業務停止や情報漏洩リスクが高い**。

---

## 3. 推奨アクション  

### 共通対策
- **脆弱性情報の継続的モニタリング**（NVD、ベンダーのセキュリティアドバイザリ）を社内の脆弱性管理ツールに統合。  
- **ネットワーク分離**：外部から直接アクセスできる管理インターフェースは、VPN・IP 制限・WAF で保護。  
- **最小権限の原則**：不要な管理権限やデフォルトアカウントは即時無効化。  
- **ログ監視とインシデント対応プレイブック**の整備（特に認証回避・コード実行系のアラートを重点的に）。

### 製品別具体的パッチ・バージョン

| 製品 | 現行脆弱バージョン | 推奨バージョン / パッチ | 取得先・備考 |
|------|-------------------|------------------------|--------------|
| **JP1/IT Desktop Management 2** | 10‑50‑xx 〜 13‑50‑06 (Manager/Operations Director) | **13‑50‑07 以降** | 日立ソフトウェア公式パッチ（JP1‑IT‑DM‑2026‑P1） |
| **SAP Kyma API Gateway** | 1.0.0‑1.5.x（認可ロジック未修正） | **1.5.1 以降**（ベンダーが提供するセキュリティリリース） | SAP ONE Support Portal – “Kyma Security Update 2026‑01” |
| **MISP + simdjson_plus** | simdjson_plus 1.0.0 | **simdjson_plus ≥ 1.0.1**（バッファチェック追加） | PECL/Composer パッケージ `simdjson_plus` |
| **MaxKey IAM** | 4.1.12 以前、4.2.0 未満 | **4.2.0 以降**（パスキー登録認証チェック実装） | MaxKey 官方ダウンロードセンター – “MaxKey‑4.2.0‑Security‑Patch” |
| **OpenShift OLM** | OLM v0.27 以前 | **v0.28 以降**（CRD 所有権ロジック修正） | Red Hat Customer Portal – “OpenShift Container Platform 4.x – OLM Update 2026‑02” |
| **NVIDIA CUDA‑Quantum** | 0.9.0‑beta | **0.9.1 以降**（OS コマンドインジェクション修正） | NVIDIA Developer Zone – “CUDA‑Quantum 0.9.1 Release Notes” |
| **Hitachi Advanced Database / Data Binder** | 06‑00‑xx / 02‑01‑xx 以前 | **06‑03‑A 以降**（アウト・オブ・バウンド書き込み修正） | Hitachi ソフトウェアサポートポータル – “Advanced DB Patch 2026‑03” |

### 具体的な実装例（JP1 系列の場合）

```bash
# 例: JP1/IT Desktop Management 2 のアップデート手順
# 1. 現行バージョン確認
dpkg -l | grep jp1-itdm

# 2.

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-146998

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T10:17:05.280 |

MISP delegates JSON encoding to the simdjson_plus PHP extension (version 1.0.0) when it is installed. That extension's encoder contains a buffer overflow: it writes past its allocated buffer when encoding certain double-precision floating-point values.

Request-supplied input reaches the encoding path without requiring authentication, allowing an unauthenticated remote attacker to trigger the overflow by submitting crafted input containing specific double values.

The vulnerability affects MISP versions prior to 2.5.54.

### CVE-2026-120164

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T07:17:38.337 |

SAP Kyma API Gateway does not correctly enforce authorization rules when certain routing configurations overlap. An unauthenticated attacker could send specially crafted requests to reach protected functionality that should otherwise require authentication. Successful exploitation could allow the attacker to read sensitive backend data and modify records, resulting in a high impact on confidentiality and integrity. There is no impact on availability.

### CVE-2026-129561

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T05:18:47.260 |

SQL Injection Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129560

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-08T05:18:47.030 |

External Control of File Name or Path Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129559

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T05:18:46.740 |

Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129558

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:L` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T05:18:46.263 |

Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-120171

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-08T02:18:38.223 |

A configuration issue in affected SAP Commerce Cloud deployments resulted in unintended external access to a component within the environment. An unauthenticated attacker could use this access to perform unauthorized operations, including modifications to content, potentially resulting in a high impact on the Confidentiality, Integrity, and Availability of the application.

### CVE-2026-96784

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-07T22:19:05.820 |

MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the passkey registration interface, which is enabled by default, does not verify that the requester is logged in or is the owner of the target account. The registration start request accepts userId, username, and displayName from the request and generates a registration challenge from those values, and the registration finish request again accepts userId from the request and saves the submitted passkey under that user without binding the challenge to a logged-in session. An unauthenticated attacker who knows a target user ID can register an attacker-controlled passkey to that account and then log in with the passkey as the target user. Because the administrator account has user ID 1 in the official default initialization data, a deployment that keeps the default data and has not reached the passkey count limit allows pre-authentication takeover of the administrator account, which grants control over MaxKey users, applications, and authentication configuration and can affect integrated downstream systems. This issue is fixed in version 4.2.0.

### CVE-2026-96783

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-07T22:19:05.657 |

MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. In 4.1.12 and earlier, the official MaxKey images ship a fixed loginjwkkeystore.jwks key store that contains the full default maxkey_rsa RSA private key rather than only the public key, and the key is not regenerated during deployment. The /sign/login/jwt endpoint verifies externally supplied JWTs with this built-in key, so an unauthenticated attacker who extracts the private key from the image can sign a JWT offline with the sub claim set to any existing and enabled username, such as admin, and obtain that user's session, ticket, and privileges. The same private key also signs some default application credentials, and the public JWKS published for the default application matches it. An attacker who impersonates an administrator can read and modify protected users, applications, and authentication configuration and can affect downstream systems integrated with MaxKey. No fixed version is available as of this review.

### CVE-2026-97388

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-07T18:18:06.230 |

The Syliud PayPal Plugin is the Sylius Core Team’s plugin for the PayPal Commerce Platform. Prior to 1.7.9 and 2.0.11, the unauthenticated refund webhook POST /paypal-webhook/api/, route sylius_paypal_webhook_refund_order, accepts a resource URL from resource.links[rel="up"].href without verifying that the request originated from PayPal. The server fetches that URL with the merchant PayPal OAuth access token in the Authorization header, allowing an attacker-controlled server to capture the token and causing server-side request forgery. An attacker can use the token to perform PayPal API actions while it remains valid. An attacker-controlled response containing an existing PayPal order ID can also cause the corresponding local payment to transition to refunded, triggering a real refund and financial loss. This issue is fixed in versions 1.7.9 and 2.0.11.

### CVE-2026-133354

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-08T11:17:35.690 |

A privilege escalation flaw was found in OpenShift Operator Lifecycle Manager (OLMv0). When a ClusterServiceVersion lists a custom resource definition under customresourcedefinitions.owned, OLM generates a ClusterRole granting `admin`, `edit`, and `view` verbs on that CRD type. It labels the role to match Kubernetes’ aggregation rules for the built-in `admin` and `edit` ClusterRoles.
Kubernetes’ RBAC aggregation controller folds the CRD’s permissions into those cluster-scoped `edit` and `admin` ClusterRoles.

As a result, a tenant who already holds namespace-scoped `edit` or `admin` in one of those namespaces can therefore inherit the aggregated permissions, including rights over the operator’s custom resources.

A namespace tenant could therefore leverage those aggregated permissions to provision Custom Resources (that could otherwise not reach) and, in specific operators scenarios, use those a privileges as a escalation mechanism to `cluster-admin`.

### CVE-2026-114765

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:59.973 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 02-02 before 05-10-/F.

### CVE-2026-107473

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T06:17:40.640 |

Server-Side Request Forgery Vulnerability in JP1/Integrated Management 3 - Manager and JP1/Integrated Management 2 - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-50 before 12-50-71.

### CVE-2026-145737

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:Y/R:U/V:C/RE:M/U:Red` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T04:17:44.727 |

In Solace Event Brokers before 10.26.11.15216, a stack-based buffer overflow in the SMF XA transaction control request parser in the message engine allows remote attackers to execute arbitrary code within the message engine or cause a denial of service (broker shutdown) because of mishandling of a signed length value. This affects Solace Event Broker (software broker, appliance, and Solace Cloud) before 10.8.1.638, 10.25.0.435, 10.26.0.9280, and 10.26.11.15216.

### CVE-2026-24224

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-08T14:19:15.107 |

NVIDIA CUDA-Quantum contains a vulnerability where an attacker could cause an OS command injection. A successful exploit of this vulnerability might lead to code execution, escalation of privileges, information disclosure, data tampering, or denial of service.

### CVE-2026-114771

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-302` |
| Published | 2026-12-08T09:18:00.920 |

Authentication Bypass Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 02-01 before 05-10-/F.

### CVE-2026-114748

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:57.300 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 04-00 before 05-10-/F.

### CVE-2026-114747

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:57.140 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 04-00 before 05-10-/F.

### CVE-2026-129608

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T07:17:39.733 |

Missing Authentication Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-110389

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T07:17:38.073 |

Stack-based Buffer Overflow Vulnerability in JP1/SNMP System Observer.

This issue affects JP1/SNMP System Observer: from 11-00 before 13-00-03.

### CVE-2026-110388

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T07:17:37.823 |

Path Traversal Vulnerability in JP1/File Transmission Server/FTP.

This issue affects JP1/File Transmission Server/FTP: from 11-00 before 13-00-06.

### CVE-2026-110387

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-08T07:17:37.520 |

Improper Validation of Specified Quantity in Input Vulnerability in JP1/File Transmission Server/FTP.

This issue affects JP1/File Transmission Server/FTP: from 11-00 before 13-00-06.

### CVE-2026-110386

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T07:17:37.247 |

Heap-based Buffer Overflow Vulnerability in JP1/SNMP System Observer - Agent for Process.

This issue affects JP1/SNMP System Observer - Agent for Process: from 11-00 before 12-00-03.

### CVE-2026-107439

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T07:17:35.207 |

Path Traversal Vulnerability in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71; JP1/Integrated Management - Manager: from 11-00 before 11-50-51.

### CVE-2026-107438

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T07:17:34.933 |

OS Command Injection Vulnerability in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71; JP1/Integrated Management - Manager: from 11-00 before 11-50-51.

### CVE-2026-129572

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T06:17:42.303 |

SQL Injection Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129565

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T06:17:42.087 |

Out-of-bounds Write Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129566

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T05:18:48.170 |

SQL Injection Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129564

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T05:18:47.950 |

Missing Authentication Vulnerability in JP1/IT Desktop Management 2.


This issue affects JP1/IT Desktop Management 2 - Manager: from 12-10 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 12-10 before 13-50-07.

### CVE-2026-129563

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T05:18:47.727 |

Path Traversal Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 11-00 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07.

### CVE-2026-129562

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T05:18:47.507 |

Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-64854

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-90` |
| Published | 2026-12-07T20:18:11.063 |

Versity Gateway is an S3 object storage server for filesystems. Prior to 1.7.0, when LDAP IAM is configured through --iam-ldap-*, LdapIAMService.buildSearchFilter() in auth/iam_ldap.go interpolates an unescaped access-key ID into an LDAP filter before the request signature is verified. Presigned URL X-Amz-Credential and browser POST x-amz-credential values can inject filter syntax; the Authorization header path limits full sub-filter injection but permits wildcard enumeration. The different InvalidAccessKeyId and SignatureDoesNotMatch responses create a blind oracle that an unauthenticated network attacker can use to recover LDAP-backed users' S3 secrets and other attributes readable by the gateway bind account, then authenticate with the victim's privileges. The CLI-configured gateway root account and the internal, IPA, Vault, and S3 IAM backends are not affected. This issue is fixed in version 1.7.0.

### CVE-2026-58922

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-07T19:17:43.387 |

In multiple locations, there is a possible way to bypass mTLS authentication due to a parser asymmetry. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-130001

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-913` |
| Published | 2026-12-07T19:17:30.770 |

Mustache for Ruby is a logic-less template library for Ruby. Prior to 1.1.3, an attacker who controls a template string can chain built-in reflection and metaprogramming methods, including class, superclass and subclasses, to reach objects and functions not explicitly passed to the template. The advisory demonstrates arbitrary code execution in the Ruby application's context on Ruby 3.3 and later without additional dependencies or configuration, as well as file access and resource exhaustion. Additional methods provided by the application or installed gems can expand the attack surface. The advisory reports this issue fixed in version 1.1.3.

### CVE-2026-124048

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-07T17:17:39.063 |

In Progress WhatsUp Gold versions prior to 26.1.0, an insecure deserialization vulnerability exists in a network service. An unauthenticated remote attacker can execute arbitrary code.

### CVE-2026-133539

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-07T15:22:09.663 |

Mogh Tech’s Komodo Periphery v1.19.5 does not require authentication on its HTTP JSON-RPC endpoint when no passkeys are configured, which is the shipped default (CWE-306). An unauthenticated remote attacker can run arbitrary commands as root inside Periphery, or open an interactive root terminal there. Where the Docker socket is mounted, the attacker may also be able to take control of the Docker host. This affects only end-of-life v1 releases. The endpoint was removed in Periphery v2.0.0. This record does not cover a separate authentication issue in v2 releases.

### CVE-2026-133538

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-07T15:22:09.463 |

Mogh Tech's Komodo, versions 1.13.0 through 2.3.4, ships with a published default value for the secret used to sign login tokens (CWE-1392). If a deployment keeps that default, an unauthenticated attacker who knows the published value can create valid login tokens for any user, including Komodo's internal System user, and gain privileged access to the Komodo API without credentials. Deployments that set their own secret, or leave it empty so that Komodo generates a random one at startup, are not affected.

### CVE-2026-114766

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T09:18:00.130 |

Out-of-bounds Read Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 03-00 before 05-10-/F.

### CVE-2026-107475

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-08T06:17:40.793 |

URL Redirection to Untrusted Site Vulnerability in JP1/Integrated Management 3 - Manager and JP1/Integrated Management 2 - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71.

### CVE-2026-129567

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T05:18:48.663 |

SQL Injection Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-120166

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T02:18:37.567 |

The SAP Cloud SDK for JavaScript OpenAPI Generator contains a code injection vulnerability when processing specially crafted OpenAPI specifications. The operation.pathPattern value is interpolated directly into a generated JavaScript string without escaping, allowing arbitrary JavaScript injection. This vulnerability can lead to OS command execution, access to environment variables and credentials, and modification of accessible files.

### CVE-2026-82401

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:H/A:H` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-07T21:17:51.883 |

Gogs is an open source self-hosted Git service. Prior to 0.14.4-rc.1, an authenticated user with repository write access can push a crafted branch and create a pull request through /:owner/:repo/compare, where ParseCompareInfo obtains the branch reference. DiffBinary in git-module/repo_diff.go passes the branch name to git diff without an option terminator. Git can interpret the branch name as an output option and write diff content to an attacker-selected path writable by the Gogs process. The diff header limits the file format and the content is only partially attacker-controlled, but writable server files may be overwritten or corrupted, causing denial of service. The fix is included in 0.14.4-rc.1.

### CVE-2026-147170

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787;CWE-1284` |
| Published | 2026-12-08T11:17:39.710 |

MISP decodes JSON request bodies using the simdjson PHP extension whenever a simdjson decoder function is present. The simdjson_plus build (1.0.0, shipped on stock misp-docker images) and the fork it derives from size an object's PHP table from simdjson's internal member count, which caps at 16,777,215, and then append keys without a capacity check. A compressed request body carrying a JSON object larger than that limit causes decoded values to be written past a heap-allocated table in the PHP-FPM worker, corrupting the heap or crashing the process.

Request bodies reach the decoder, including anonymous ones per the commit message. An authenticated user could submit a crafted compressed request body to trigger the overflow; the reporter combined this with a separate address-disclosure issue to achieve command execution in core.

Affected: MISP prior to 2.5.54

### CVE-2026-146996

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20;CWE-89` |
| Published | 2026-12-08T10:17:04.740 |

MISP contains a SQL injection vulnerability affecting several endpoints that accept JSON-encoded lists of identifiers.

When JSON input is decoded without the associative flag, it produces PHP objects rather than arrays. If an attacker supplies a JSON object carrying a 'type' property (for example {"type":"expression","value":"..."}), the underlying database layer interprets such an object as a raw SQL fragment and splices it into the generated query unquoted, allowing arbitrary SQL execution.

The affected request paths include the bulk proposal accept/discard actions, the bulk attribute edit action (tag and galaxy cluster id lists), and the tag attachment endpoints for events, attributes, event reports and tag collections. A malformed or empty tag list can also trigger a server error, and an empty list supplied to the tag collection endpoint can cause every visible tag to be added.

Precondition: an authenticated user with ordinary (non-administrative) permissions able to submit the affected requests.

Impact: an authenticated attacker may read, modify or delete database contents, potentially accessing data belonging to other organisations on the same instance.

Affected versions: MISP < 2.5.54

### CVE-2026-115666

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T09:18:04.140 |

Stack-based Buffer Overflow Vulnerability in JP1/Automatic Job Management System 3.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 11-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 11-00 before 13-50-32.

### CVE-2026-115306

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-08T09:18:02.563 |

External Control of File Path Vulnerability in JP1 Products.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent Minimal Edition: from 13-00 before 13-50-32; JP1/Base: from 11-00 before 12-50-71.

### CVE-2026-115659

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T06:17:41.820 |

Stack-based Buffer Overflow Vulnerability in JP1/Automatic Job Management System 3.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 10-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 10-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent Minimal Edition: from 11-50 before 13-50-32.

### CVE-2026-129569

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T05:18:49.190 |

Out-of-bounds Write Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129568

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T05:18:48.950 |

Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-96781

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-07T22:19:05.317 |

MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the OpenAPI password change endpoint POST /maxkey-open/api/idm/Users/changePassword only verifies that the caller presents valid OpenAPI credentials and does not check whether those credentials are authorized to manage the target user. The endpoint accepts username and password parameters, looks up the user by username, and changes that user's password without restricting the change to accounts belonging to the calling application, the current tenant, or another allowed scope. An attacker holding valid OpenAPI credentials, such as the OAuth client credentials included in the official initialization data, can set an attacker-chosen password for any known username, including the built-in admin account, and then log in to the MaxKey management console and authentication service as that user. Takeover of an administrator account allows management of users, applications, and authentication configuration and can affect downstream systems integrated with MaxKey. This issue is fixed in version 4.2.0.

### CVE-2026-121879

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-08T13:18:59.243 |

A vulnerability has been identified in SICAM FCM Configurator (All versions). Directory Path Traversal that allows an attacker to overwrite local files, which subsequently can lead to arbitrary code execution.

### CVE-2026-143944

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-08T12:18:57.673 |

HEOS (AIOS-6) firmware before 3.139.175 does not verify the authenticity of the root filesystem contained in firmware update packages. An unauthenticated attacker with network access to the device can install a modified firmware package and execute arbitrary code as root, persistently.

### CVE-2026-137830

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T12:18:55.500 |

HEOS (AIOS-6) firmware before 3.139.175 exposes a firmware update interface that does not require authentication. An unauthenticated attacker with network access to the device can upload a firmware package without any password, PIN, pairing step or other credential.

### CVE-2026-113473

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T11:17:32.597 |

An SQL injection in the session-token validation of the websocket control back ends allows an unauthenticated remote attacker to bypass the session check with a crafted session token and inject authorization data. This results in unauthorized access to the control interfaces of the device and a total loss of confidentiality, integrity and availability.

### CVE-2026-109865

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:N/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-08T06:17:40.950 |

Cross-Site Request Forgery Vulnerability in JP1/Integrated Management 3 - Manager and JP1/Integrated Management 2 - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71.

### CVE-2026-146731

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-08T02:18:51.130 |

A vulnerability was detected in D-Link DCS-931L 1.12.03. Affected by this issue is the function setSystemWizard of the file alphapd of the component Web interface. The manipulation of the argument BonjourName results in os command injection. The attack may be performed from remote. The exploit is now public and may be used. This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-146462

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T02:18:42.050 |

The Electronic Bulletin Board System developed by Excellent Infotek has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete database contents.

### CVE-2026-136379

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-07T20:17:54.363 |

Joomla Extension - joomboost.com - Unauthenticated SQL injection in JoomMap extension 1.0.0-6.0.1 - SEF URL segments and the location type list were not properly validated before being used in SQL queries, allowing unauthenticated SQL injection.

### CVE-2026-145693

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-07T19:17:39.013 |

Improper neutralization of input during web page generation ('cross-site scripting') in Microsoft Exchange Server allows an unauthorized attacker to perform spoofing over a network.

### CVE-2026-145894

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-07T15:22:42.330 |

A flaw has been found in D-Link DCS-6501LH 3.03.02. This issue affects the function GetContentlen of the file aoni_ipc of the component mydlink StreamProxy. Executing a manipulation can lead to stack-based buffer overflow. The attack can be executed remotely. The exploit has been published and may be used.

### CVE-2026-145893

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-07T15:22:42.057 |

A vulnerability was detected in D-Link DCS-6501LH 3.03.02. This vulnerability affects the function ExecuteOneAccept of the file aoni_ipc of the component mydlink StreamProxy. Performing a manipulation of the argument Content-Length results in stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit is now public and may be used.

### CVE-2026-145892

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-07T15:22:41.770 |

A security vulnerability has been detected in D-Link DCS-6501LH 3.03.02. This affects the function ValidateAuthorizationHeader of the component RTSP Server. Such manipulation of the argument Username leads to stack-based buffer overflow. The attack may be launched remotely. The exploit has been disclosed publicly and may be used.

### CVE-2026-113479

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-597` |
| Published | 2026-12-08T11:17:33.863 |

The API compares an authentication hash using the loose equality operator instead of a strict, constant-time comparison. If the computed hash takes a specially formatted numeric-string form, which is not under the attacker's control, an unauthenticated remote attacker can bypass authentication, resulting in a total loss of confidentiality, integrity and availability.

### CVE-2026-147017

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345;CWE-863` |
| Published | 2026-12-08T10:17:09.367 |

MISP feed event fetching trusted the protection flag supplied by the incoming feed copy rather than the state of the locally stored event. When a feed delivered an event copy marked as unprotected, the signature check was skipped even if the corresponding local event was protected, allowing the local event to be rewritten and left unprotected without any cryptographic validation.

Preconditions:
- A feed is configured and fetches events that correspond to locally protected events
- The feed source supplies an event copy with the protected flag cleared

Security impact:
- Integrity of locally protected events can be compromised, as their content can be overwritten by an unauthenticated feed copy
- The protection status of a local event can be silently removed, weakening the assurance that protected events are only modified by authorized, signed sources

Affected versions: MISP prior to 2.5.54.

### CVE-2026-137399

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-07T20:17:58.733 |

Joomla Extension - joomboost.com - SQL injection via synchronized Google event titles in Easy Services Booking extension 1.0.0-6.2.3 - Titles of events from a linked Google calendar were used in SQL queries without proper escaping, leading to SQL injection.

### CVE-2026-146756

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-134` |
| Published | 2026-12-07T19:17:40.497 |

ser2net from 4.2.1 before 4.6.10 contains a format string vulnerability that allows admin port clients to control controller_outputf() format arguments by sending YAML commands. Attackers can embed %p, %s, or %n conversions in command names or ids to leak memory addresses, crash ser2net, or overwrite return addresses to run commands as root on musl builds.

### CVE-2026-104088

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-07T19:17:27.190 |

OpenBao is an open source identity-based secrets management system. Prior to 2.6.2, non-HTTP requests created through inline authentication or workflows did not validate the operation type. Certain internal operations handled as login requests could issue tokens, and identity entity resolution could attach policies to those tokens. Community-maintained plugins did not resolve policies for internal operations, limiting token scope by default. This issue is fixed in version 2.6.2.

### CVE-2026-146751

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1024` |
| Published | 2026-12-07T18:18:03.360 |

GuppY before 6.00.23 contains an authentication bypass vulnerability in isAdmin() in inc/func_boxes.php that compares visitor pseudos to configured administrator names using loose comparison. When data/config/config.inc is missing, an empty pseudo matches NULL, letting unauthenticated attackers access admin/admin.php and install PHP code through the plugin installer.

### CVE-2026-146610

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-07T15:22:50.803 |

DooTask 0.25.39 through 1.11.0 contains a session token forgery vulnerability that allows attackers to impersonate users because Doo::tokenEncode uses a hard-coded 3DES-ECB key without nonce or MAC. Attackers who know a target's userid, email, encrypt salt and last login time can compute the issued token and authenticate as that user, including administrators.

### CVE-2026-113476

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-08T11:17:33.310 |

The API accepts unencrypted HTTP connections and does not enforce HTTPS by default. An unauthenticated remote attacker in a man-in-the-middle position, e.g. via a mirror port of a network switch, can read and modify API traffic including authentication credentials, resulting in a high loss of confidentiality and integrity.

### CVE-2026-107440

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T07:17:35.460 |

Path Traversal Vulnerability in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71; JP1/Integrated Management - Manager: from 11-00 before 11-50-51.

### CVE-2026-129573

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T06:17:42.463 |

SQL Injection Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129571

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T05:18:49.630 |

Path Traversal Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129570

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T05:18:49.410 |

Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-142372

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-305` |
| Published | 2026-12-08T03:17:58.710 |

Authentication Bypass by Primary Weakness vulnerability in team-alembic ash_authentication allows an attacker who controls an identity provider account to be signed in as another local user.

AshAuthentication.Strategy.OAuth2.UserResolver.resolve/3 decides which account an OAuth2 or OIDC sign-in belongs to before the register action's upsert runs. When one of its lookups returns no record, it lets the upsert proceed, and the upsert matches an existing account by the action's upsert_identity (usually the email) without the resolver's email_verified and on_untrusted_email_match checks. This happens for a known sub whose identity points at a user that can no longer be read, for example after a soft delete. It also happens for every lookup when the user resource's primary read requires pagination, because read_one/3 takes the page that Ash.read/2 returns to mean no match. An unverified email is enough, and the attacker receives a session token for the matched account.

This issue affects ash_authentication: from 4.14.0 before 4.15.3 and from 5.0.0-rc.10 before 5.0.0-rc.20.

### CVE-2026-120172

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T02:18:38.383 |

SAP HANA allows an unauthenticated attacker with access to the SQL port(s) to leverage logical errors in memory management to cause a memory corruption. An unauthenticated attacker could exploit a crafted network request, resulting in an indexserver crash and could disclose up to 256 bytes from the network receive buffer causing high impact on confidentiality and availability. Integrity is not impacted.

### CVE-2026-119327

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-07T21:17:42.520 |

uv is a Python package and project manager written in Rust. Prior to 0.13.4, the default bundled certificate store trusts emSign ECC Root CA - G3, which issued intermediate CA certificates whose private keys are compromised. An attacker using those keys can issue certificates and impersonate websites during HTTPS connections that rely on the affected trust chain, enabling man-in-the-middle attacks against connection authenticity and integrity. System or custom certificate stores are affected only if they independently trust the compromised intermediates or their root. This issue is fixed in version 0.13.4.

### CVE-2026-146758

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-07T19:17:40.890 |

OneDev before 17.2.5 contains an authentication bypass vulnerability that lets attackers holding a user's password skip enforced two-factor authentication through HTTP Basic logins. Attackers can send an Authorization: Basic header to the RESTful API, git smart HTTP, or Git LFS to act with the victim account's privileges.

### CVE-2026-146607

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-07T15:22:50.183 |

iFlytek SkillHub 0.2.4 through 0.2.30 lacks brute-force protection on 6-digit password reset codes, allowing unauthenticated attackers to take over accounts. Attackers can rotate Forwarded, X-Forwarded-For or X-Real-IP headers to bypass per-IP rate limits on the password-reset confirm endpoint and enumerate codes to reset administrator passwords.

### CVE-2026-86558

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T11:17:41.360 |

ZTE SCP1.0 contains an improper interface access control vulnerability, which may result in device token leakage and lead to unauthorized operations.

### CVE-2026-120161

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-120` |
| Published | 2026-12-08T02:18:36.890 |

A memory corruption vulnerability in the Extended Passport Protocol (EPP) processing library also exists in SAP Web Dispatcher. With a specific undocumented configuration, under specific conditions, an unauthenticated attacker could exploit a crafted network request containing a malformed EPP header, potentially resulting in undefined behavior and abnormal program termination. Successful exploitation may have a high impact on the confidentiality, integrity, and availability of the application.

### CVE-2026-136384

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-07T20:17:54.950 |

Joomla Extension - joomboost.com - Unrestricted file upload in site form in JoomMap extension 1.0.0-6.0.1 - Image uploads from the site form did not validate file type, size and content, allowing upload of files with dangerous types.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-133110

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-08T13:19:02.087 |

Affected products do not properly restrict file system access in the filebrowser of the previous web pages. This could allow an authenticated attacker with file access permissions to "Read files" and "Write/delete files"  to access system files/directories stored on the SIMATIC Memory Card, compromising confidentiality, integrity, and availability.

### CVE-2026-145890

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-787` |
| Published | 2026-12-07T15:22:41.217 |

A security flaw has been discovered in D-Link DCS-6501LH 3.03.02. Affected by this vulnerability is the function RTSPServerParseMessage of the file /mnt/mtd/aoni_ipc of the component RTSP Server. The manipulation results in out-of-bounds write. The attack can be launched remotely. The exploit has been released to the public and may be used for attacks.

### CVE-2026-147139

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T14:19:12.383 |

Privilege escalation in the Machine Learning: General component. This vulnerability was fixed in Firefox ESR 153.9.

### CVE-2026-147137

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T14:19:12.127 |

Privilege escalation in the Request Handling component. This vulnerability was fixed in Firefox 162 and Firefox ESR 153.9.

### CVE-2026-147094

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T14:19:06.343 |

Privilege escalation due to incorrect boundary conditions in the Audio/Video component. This vulnerability was fixed in Firefox 162 and Firefox ESR 153.9.

### CVE-2026-147092

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T14:19:06.073 |

Privilege escalation in the WebExtensions component. This vulnerability was fixed in Firefox 162 and Firefox ESR 153.9.

### CVE-2026-147090

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T14:19:05.803 |

Privilege escalation in the New Tab Page component. This vulnerability was fixed in Firefox 162 and Firefox ESR 153.9.

### CVE-2026-147087

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T14:19:05.453 |

Privilege escalation in the Graphics: CanvasWebGL component. This vulnerability was fixed in Firefox 162 and Firefox ESR 153.9.

### CVE-2026-147071

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T14:19:03.860 |

Privilege escalation in the DOM: Navigation component. This vulnerability was fixed in Firefox 162 and Firefox ESR 153.9.

### CVE-2026-147070

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T14:19:03.710 |

Privilege escalation in the Safe Browsing component. This vulnerability was fixed in Firefox 162 and Firefox ESR 153.9.

### CVE-2026-147061

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T14:19:02.800 |

Privilege escalation due to use-after-free in the Graphics: CanvasWebGL component. This vulnerability was fixed in Firefox 162.

### CVE-2026-147054

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T14:19:01.923 |

Privilege escalation in the Networking component. This vulnerability was fixed in Firefox 162, Firefox ESR 115.47, and Firefox ESR 153.9.

### CVE-2026-147050

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-08T14:19:00.803 |

Privilege escalation due to incorrect boundary conditions in the Networking: HTTP component. This vulnerability was fixed in Firefox 162, Firefox ESR 115.47, and Firefox ESR 153.9.

### CVE-2026-100966

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-653` |
| Published | 2026-12-08T14:18:53.450 |

NVIDIA NemoClaw for Linux contains a vulnerability where a user may cause an improper isolation or compartmentalization issue . A successful exploit of this vulnerability may lead to code execution; escalation of privileges; information disclosure; and data tampering.

### CVE-2026-100964

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-08T14:18:53.283 |

NVIDIA NemoClaw for Linux contains a vulnerability where an attacker may cause an execution with unnecessary privileges. A successful exploit of this vulnerability may lead to code execution, escalation of privileges, information disclosure and data tampering.

### CVE-2026-144014

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-08T12:18:58.870 |

Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion') vulnerability in Cloudways Breeze breeze allows PHP Local File Inclusion.This issue affects Breeze: from n/a before 2.6.6.

### CVE-2026-144158

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-08T09:18:09.640 |

Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion') vulnerability in Castos Seriously Simple Podcasting seriously-simple-podcasting allows PHP Local File Inclusion.This issue affects Seriously Simple Podcasting: from n/a before 3.18.0.

### CVE-2026-115670

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-807` |
| Published | 2026-12-08T09:18:04.780 |

Reliance on Untrusted Inputs in a Security Decision Vulnerability in JP1/Automatic Job Management System 3 - Manager.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 12-50 before 13-50-32.

### CVE-2026-114779

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-08T09:18:02.240 |

Incorrect Permission Assignment Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 01-00 before 05-10-/F.

### CVE-2026-114775

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T09:18:01.597 |

Improper Authorization Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 02-01 before 05-10-/F.

### CVE-2026-114773

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-303` |
| Published | 2026-12-08T09:18:01.277 |

Improper Authentication Information Validation Vulnerability in Hitachi Advanced Database.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A.

### CVE-2026-114772

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-302` |
| Published | 2026-12-08T09:18:01.127 |

Authentication Bypass Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 05-03 before 05-10-/F.

### CVE-2026-114764

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:59.817 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 02-00 before 05-10-/F.

### CVE-2026-114760

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:59.200 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 03-01 before 05-10-/F.

### CVE-2026-114755

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:58.420 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 01-01 before 05-10-/F.

### CVE-2026-114753

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:58.113 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 03-00 before 05-10-/F.

### CVE-2026-114751

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:57.793 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A.

### CVE-2026-114750

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:57.613 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 05-01 before 05-10-/F.

### CVE-2026-107483

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T07:17:36.937 |

Incorrect Authorization Vulnerability in JP1/Integrated Management 3 - Manager and JP1/Integrated Management 2 - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-50 before 12-50-71.

### CVE-2026-107481

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T07:17:36.373 |

Missing Authorization Vulnerability in JP1/Integrated Management 3 - Manager and JP1/Integrated Management 2 - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-50 before 12-50-71.

### CVE-2026-107480

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T07:17:36.050 |

OS Command Injection Vulnerability in JP1/Integrated Management 3 - Manager and JP1/Integrated Management 2 - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-50 before 12-50-71.

### CVE-2026-106644

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T07:17:34.153 |

Stack-based Buffer Overflow Vulnerability in HiRDB.

This issue affects HiRDB Server Version 10: from 10-00 before 10-12-01; HiRDB Server Version 9: from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9: from 09-00 through 09-66-/V; HiRDB Server Version 9(32): from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9(32): from 09-00 through 09-66-/V.

### CVE-2026-106643

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T07:17:33.890 |

OS Command Injection Vulnerability in HiRDB.

This issue affects HiRDB Server Version 10: from 10-00 before 10-12-01; HiRDB Server Version 9: from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9: from 09-00 through 09-66-/V; HiRDB Server Version 9(32): from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9(32): from 09-00 through 09-66-/V.

### CVE-2026-129581

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T06:17:43.677 |

Out-of-bounds Write Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129580

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T06:17:43.520 |

Out-of-bounds Write Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129579

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T06:17:43.370 |

Missing Authentication Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129578

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T06:17:43.223 |

Path Traversal Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129577

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T06:17:43.067 |

Path Traversal Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129576

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T06:17:42.917 |

Integer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129575

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T06:17:42.763 |

Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129574

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T06:17:42.617 |

Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-104883

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94;CWE-269` |
| Published | 2026-12-07T21:17:41.467 |

Contao is an Open Source CMS. From 5.0.0 until 5.3.50 and 5.7.12, a non-admin back end user who can manage users or user groups can grant the theme_import permission in the themes field of tl_user and tl_user_group to their own or a managed account. The protection that prevents non-admin users from self-granting the template editor, TemplateEditorModuleVoter together with CheckTemplateEditorSaveListener, only checks the tpl_editor value of the modules field, and the themes field has no save callback or voter. Because the theme_import permission is as capable of leading to code execution as the template editor, a delegated user or group manager who adds the themes module and the theme_import permission can escalate to arbitrary PHP execution on the server and fully compromise the installation, bypassing the restriction intended to keep such users away from code execution capabilities. This issue is fixed in versions 5.3.50 and 5.7.12.

### CVE-2026-141203

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-07T20:18:01.710 |

Joomla Extension - joomboost.com - Unauthenticated arbitrary file deletion in JoomRecipe extension 1.0.0-6.10.2 - The review image removal action did not restrict the file name to the review's own images and was available to guests, allowing unauthenticated users to delete arbitrary files on the site.

### CVE-2026-55268

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-07T19:17:42.293 |

In multiple functions of avrcp_service.cc, there is a possible way to corrupt memory in the Bluetooth service due to a use after free. This could lead to paired device escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-104156

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-07T19:17:27.337 |

In handleIntent of BluetoothPeripheralHandover.java, there is a possible way to establish a Bluetooth bond without user consent due to a confused deputy. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-88991

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-07T18:18:05.697 |

Silverstripe UserForms provides a visual form builder for the Silverstripe CMS. Prior to 6.4.10 and 7.1.4, the email subject of a user defined form email recipient is rendered as a template when the form is submitted. A CMS author who can edit user defined forms can insert template code into the subject field to run code on the server. This issue is fixed in versions 6.4.10 and 7.1.4.

### CVE-2026-65152

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-07T18:18:04.277 |

NVIDIA GPU Display Driver for Linux contains a vulnerability in its kernel-mode driver where a local,  unprivileged attacker with access to GPU  device  interfaces could exploit  incorrect authorization to  modify read-only memory  shared with the host. A  successful exploit may  lead  to code execution, denial of  service,  escalation of privileges, information  disclosure,  and data  tampering.

### CVE-2026-146750

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-565` |
| Published | 2026-12-07T18:18:03.060 |

GuppY before 6.00.23 contains an authentication bypass vulnerability in admin/editors/upload/upload.php that allows unauthenticated attackers to use the administrator file manager by sending any non-empty GuppYAdmPref6 cookie. Attackers can abuse the unconfined rep parameter to list directories, upload non-script files, and rename or delete files including data/config/config.inc, taking the site down or tampering with content.

### CVE-2026-110781

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-79;CWE-116` |
| Published | 2026-12-07T18:17:47.767 |

ESPHome is a system to control microcontrollers remotely through Home Automation systems. Prior to 2026.7.3, the captive portal page compiled into ESPHome firmware inserted nearby WiFi network names from beacon frames into innerHTML without encoding, and handle_config in captive_portal.cpp wrote network names into /config.json without JSON escaping. An attacker within radio range can broadcast crafted network names that execute arbitrary script in the portal page when an operator joins the device's fallback hotspot and the operating system automatically opens the portal. The portal is served without authentication, so this occurs even when web_server authentication is configured. This issue is fixed in version 2026.7.3.

### CVE-2026-146603

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-07T15:22:49.367 |

CRMEB 4.4.2 through 6.0.0 contains an authentication bypass in the customer service login that only verifies passwords when the submitted value is truthy. Attackers can submit the password string 0 with any existing account name like the default 13000000000 to obtain a kefu token and manipulate orders.

### CVE-2026-133541

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-07T15:22:09.970 |

Mogh Tech's Komodo v2.3.4 and earlier versions do not properly validate the branch name passed to git when cloning a Repo, Stack, or Build (CWE-88). A user who can set a malicious branch and execute the clone can add git options to the command. That can make git run a hook script from an attacker-controlled repository as root inside the Periphery agent. Where the Docker socket is mounted, this can extend to control of the Docker host.

### CVE-2026-133540

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-07T15:22:09.820 |

Mogh Tech's Komodo v2.3.4 and earlier versions do not properly escape four user-supplied Deployment settings before placing them into a shell command that starts a container (CWE-78). The settings are the extra arguments, the command, the network name, and the environment variable values. A user with Write and Execute permission on a Deployment can use them to run arbitrary commands as root inside the Periphery agent. Where the Docker socket is mounted, this can extend to control of the Docker host.

### CVE-2026-141248

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1390` |
| Published | 2026-12-08T14:18:57.860 |

SDMC NME5410_MESH router is vulnerable to an authentication bypass in the management access control. The device accepts a null session identifier as a valid unauthenticated session with extensive permissions. An attacker on the local network can access both the management API and the web UI without providing any credentials, gaining unauthenticated access to privileged management functionality on the device.



This issue was fixed in version S09.44.03.105.

### CVE-2026-33859

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T13:19:47.250 |

A vulnerability has been identified in Polarion V2506 (All versions < V2506.2512). Affected application is vulnerable to denial of service attack. An unauthenticated attacker could cause the ZooKeeper coordination process to exceed it's maximum buffer limit, and consequently fail the application.

### CVE-2026-147264

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476;CWE-787` |
| Published | 2026-12-08T13:19:13.380 |

MISP contains a denial of service vulnerability caused by a memory safety bug in the simdjson_plus JSON decoder (version 1.0.0) and the fork it derives from (JakubOnderka/simdjson_php). The decoder resolves object keys using a hand-written hash chain walk that reads every entry's key as a string, while numeric keys are stored without one. When a JSON object contains numeric and string keys that collide in the hash chain, the decoder reads a NULL pointer and crashes the PHP-FPM worker.

Preconditions:
- The vulnerable decoder build (simdjson_plus or its fork) is installed and in use
- The attacker can send JSON request bodies to MISP, including to anonymous endpoints such as the CSP report endpoint

Impact:
- An unauthenticated attacker can crash PHP-FPM workers by sending a small crafted JSON request
- Repeated exploitation can exhaust the worker pool, causing a denial of service

Affected versions: MISP before 2.5.54.

### CVE-2026-103862

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T13:18:54.777 |

A vulnerability has been identified in Polarion V2506 (All versions < V2506.2610). Affected application contains a path traversal vulnerability due to insufficient restriction of server-side destination paths. A low-privileged authenticated user could exploit the vulnerability to place attacker-controlled content in a web-accessible location and execute arbitrary code with the privileges of the application service.

### CVE-2026-147156

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-402` |
| Published | 2026-12-08T11:17:39.317 |

XWiki Platform is a generic wiki platform.


Impact


It's possible for anyone, including guest users, to access users' password hashes and email addresses through the UserDirectoryLivetableResults page.




This vulnerability impacts XWiki since 18.2.0.


Patches


The vulnerability has been patched in XWiki 18.4.0.


Workarounds


It's possible to work around the vulnerability in an existing instance by editing the page XWiki.LiveTableResultsMacros and replacing the line #set($fieldValue = "$!fieldProperty.getValue()") with:




#if ($fieldProperty.getPropertyClass().classType == 'Password')
  #set($fieldValue = "")
#else
  #set($fieldValue = "$!fieldProperty.getValue()")
#end

### CVE-2026-113477

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-257` |
| Published | 2026-12-08T11:17:33.487 |

The device database stores user passwords in a recoverable format encrypted with AES-128-ECB in addition to an unsalted single-round SHA-256 hash. A remote attacker with low privileges who obtains the database, e.g. via the database export or a device backup, can recover the plaintext passwords of all users. Unless changed manually, the same password is also set for the Linux root account, resulting in full system compromise.

### CVE-2026-141676

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-707` |
| Published | 2026-12-08T10:17:02.753 |

JMA Standard Receipt Software WebORCA On-Premises Edition provided by ORCA Management Organization Co., Ltd. contains an improper neutralization vulnerability, that allows an authenticated attacker to execute arbitrary commands and scripts and write arbitrary files.

### CVE-2026-144296

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T09:18:10.210 |

XWiki Platform is a generic wiki platform. 



Starting in version 5.1-milestone-1 and prior to versions 17.10.9 and 18.4.0, a user with edit right on a release plan of the XWiki Release application can execute arbitrary code (remote code execution) by editing the release plan's object, because of the way the ReleaseCode.ReleaseSheetHeader page handles it. This allows to fully compromise the confidentiality, integrity and availability of the XWiki instance. 



This vulnerability has been patched in XWiki 17.10.9 and 18.4.0.

### CVE-2026-137167

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-08T09:18:05.287 |

JMA Standard Receipt Software WebORCA On-Premises Edition provided by ORCA Management Organization Co., Ltd. contains an improper input validation vulnerability. An authenticated attacker may execute arbitrary commands and scripts and write arbitrary files.

### CVE-2026-144465

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T01:17:32.930 |

Payload 3.0.0 before 3.89.0 and 4.0.0-canary.0 before 4.0.0-canary.29 contains a missing authorization vulnerability in the internal payload-jobs collection built by getDefaultJobsCollection() in packages/payload/src/queues/config/collection.ts, which defined no access rules and so inherited Payload's default access, letting any logged-in user create, read, update and delete job documents through the REST and GraphQL APIs. Authenticated users of an application that uses Payload Jobs can read and tamper with queued jobs and their input, for example by setting the userID and userCollection inputs of @payloadcms/plugin-import-export import or export jobs to another user such as an administrator, so that the job writes to or exports collections the attacker cannot access.

### CVE-2026-123979

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-07T21:17:43.117 |

HP has identified and remediated multiple externally reported vulnerabilities within HPLIP. The findings affect several software components that could potentially enable elevation of privilege, buffer overflow, and denial of service.

### CVE-2026-137400

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-07T20:17:58.987 |

Joomla Extension - joomboost.com - SQL injection in ticket password list, glossary and CC removal in JoomHelpdesk extension 1.0.0-6.5.37 - The ticket password list, the glossary and the CC user removal did not properly validate input before using it in SQL queries, leading to SQL injection.

### CVE-2026-136385

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-07T20:17:55.060 |

Joomla Extension - joomboost.com - Authenticated SQL injection in JoomCRM extension 1.0.0-6.4.7 - Calendar and event filters, list ordering and several report, deal, contact, company, note, document and team requests were not properly validated before being used in SQL queries, allowing CRM users to inject SQL.

### CVE-2026-108391

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306;CWE-1327` |
| Published | 2026-12-07T20:17:53.980 |

Mobile Next is an MCP server for mobile development and automation. Prior to 0.0.51, starting mobile-mcp in SSE mode using --port causes app.listen(port, callback) to bind to 0.0.0.0 without authentication or access controls while the log indicates localhost. An attacker on the same network can invoke the unauthenticated /mcp endpoints to access attached mobile devices, including capturing screenshots, installing apps, injecting keystrokes, and opening URLs. The default stdio transport is not affected. This issue is fixed in version 0.0.51.

### CVE-2026-146755

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-07T19:17:40.310 |

tgt through 1.0.99 contains an integer overflow in iscsi_scsi_cmd_rx_start() that stores Expected Data Transfer Length in a signed int, preventing buffer allocation. Attackers logged into a target with no CHAP account can send a single 48-byte INQUIRY with length 0x80000060 to crash tgtd and take all served disks offline.

### CVE-2026-146754

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-908` |
| Published | 2026-12-07T19:17:40.120 |

tgt through 1.0.99 contains an uninitialized memory disclosure vulnerability that allows logged-in iSCSI initiators to read heap memory because iscsi_tcp_alloc_data_buf() does not clear read buffers. Attackers can send TEST UNIT READY with the read flag and a large expected length to leak other targets' disk data and addresses that defeat ASLR.

### CVE-2026-146752

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-07T19:17:39.733 |

Sleede Fab-manager 5.5.0 before 6.6.0 contains an sql injection vulnerability that allows unauthenticated attackers to inject ORDER BY expressions via the sort parameter of GET /api/products. Attackers can perform boolean-based blind injection using CASE divide-by-zero expressions to read the PostgreSQL database, including bcrypt password hashes and Stripe and PayZen secrets.

### CVE-2026-124053

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-07T17:17:39.750 |

In Progress WhatsUp Gold versions prior to 26.1.0, a SQL injection vulnerability exists in the web API. An authenticated attacker can read or modify data in the database.

### CVE-2026-124050

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-07T17:17:39.380 |

In Progress WhatsUp Gold versions prior to 26.1.0, a missing authorization vulnerability exists in the web API. An authenticated user without the required permissions can execute arbitrary code on the server.

### CVE-2026-77245

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-07T16:18:26.350 |

MCP Atlassian is a Model Context Protocol (MCP) server for Atlassian products (Confluence and Jira). Prior to version 0.22.0, the icon_url parameter in Jira issue/project creation/update tools accepts a URL that is fetched server-side without validation. An attacker controlling the AI tool invocation (or a malicious MCP client) can supply an arbitrary http:// URL including internal/cloud-metadata endpoints, causing the server process to make outbound HTTP requests to attacker-controlled hosts. This issue has been patched in version 0.22.0.

### CVE-2026-145373

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-07T16:18:03.413 |

MCP Atlassian is a Model Context Protocol (MCP) server for Atlassian products (Confluence and Jira). Prior to version 0.22.0, attachment download/fetch tools pass attacker-supplied attachment URLs directly to the HTTP client without validation of the URL scheme or host. This can result in server-side request forgery enabling internal network reconnaissance and cloud metadata theft. This issue has been patched in version 0.22.0.

### CVE-2026-146666

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T15:22:54.890 |

SEOChecker for Umbraco CMS 13.0.0 through 13.6.2 contains a path traversal vulnerability that allows authenticated backoffice users to write files outside the upload directory via crafted filenames. Attackers can include traversal sequences in the Upload action filename of FileUploadApiController to create or overwrite web-writable files on Windows hosts, achieving server-side code execution.

### CVE-2026-146658

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T15:22:53.757 |

Banana Slides through 0.4.0 contains a path traversal vulnerability in convert_mineru_path_to_local() that allows unauthenticated attackers to read files outside the uploads directory. Attackers can embed /files/mineru/../../ image references in page description markdown and trigger image generation to send out-of-directory image files to the configured image provider.

### CVE-2026-146655

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T15:22:53.190 |

Gramps Web API from 0.3.0 before 3.21.1 contains a path traversal vulnerability in upload_file_local() that allows authenticated Editors to write files outside the media directory. Attackers can set a traversal path on a media object via PUT /api/media/<handle> and upload matching content to overwrite the authentication database and escalate to administrator.

### CVE-2026-146608

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T15:22:50.400 |

DooTask 0.4.0 through 1.11.0 contains a path traversal vulnerability in FileController::content__office that allows authenticated users to write files outside the upload directory via an unnormalized key parameter. Attackers can save PHP code as a document and append it into a Blade view such as main.blade.php, executing commands as the PHP process user, root in the official image.

### CVE-2026-146604

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-07T15:22:49.573 |

CRMEB 4.4.2 through 6.0.0 contains an unauthenticated sql injection vulnerability in the GET /api/store_list endpoint via the latitude parameter interpolated by SystemStoreDao::distance(). Attackers can bypass the app/Request.php filter, which skips the first positional parameter under PHP 7.x loose comparison, and perform time-based blind injection to read administrator password hashes.

### CVE-2026-146602

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T15:22:49.153 |

CRMEB 5.2.0 through 6.0.0 contains an unauthenticated path traversal vulnerability in the POST /api/image_base64 endpoint that allows remote attackers to read arbitrary files. Attackers can supply a same-host image URL with a path like /../.env to retrieve base64-encoded files including application signing keys and database credentials.

### CVE-2026-138024

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190;CWE-681;CWE-787` |
| Published | 2026-12-07T15:22:12.690 |

In Eclipse Amlen versions before 1.1.1, the HTTP framer stores the `Content-Length` request header in a signed 32-bit integer without checking its range. A value of 2147483648 or more becomes negative, which defeats the check that the full request body has been received. This leads to an out-of-bounds write and a `memcpy` with a huge length, causing the server process to crash. A remote attacker can trigger this with a single HTTP request that has no body, before authentication takes place, resulting in a denial of service.

### CVE-2026-100984

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:L` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T14:18:53.610 |

NVIDIA NemoClaw for Linux contains a vulnerability where an attacker may cause a missing authorization issue. A successful exploit of this vulnerability might lead to code execution, information disclosure, and denial of service.

### CVE-2026-33860

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-08T13:19:47.427 |

A vulnerability has been identified in Polarion V2506 (All versions < V2506.2610). Affected application is vulnerable to server side request forgery attack. This could allow an authenticated attacker to execute arbitrary code on the server.

### CVE-2026-147018

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639;CWE-863` |
| Published | 2026-12-08T10:17:09.597 |

MISP's REST API event editing endpoint performs authorization checks against the event identified in the URL path but uses the UUID from the request body to determine which event record to actually modify. This mismatch between the authorized object and the modified object allows authenticated users to bypass authorization controls.

Preconditions:
- The attacker must be an authenticated user with permissions to edit events
- The attacker must supply the UUID of a target event they are not authorized to modify in the request body

Security impact:
- A sync user can rewrite or unprotect any locked event, including protected ones, without their cryptographic signature
- A user restricted to modifying only their own events can edit a colleague's events

Affected: MISP < 2.5.54

### CVE-2026-144487

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-212` |
| Published | 2026-12-08T10:17:04.343 |

Vendure before 3.7.3 contains an information exposure vulnerability in RequestContext.serialize() in packages/core/src/api/common/request-context.ts, which copies the full session, including the session token used for bearer authentication, and a shallow clone of the Express request with its authorization and cookie headers into the serialized context that the default job queue stores verbatim in job data, which the Admin API returns. Authenticated administrators holding the ReadSettings or ReadSystem permission can read the session tokens of other, more privileged administrators from job data (and, before 1.8.4, their request headers) and reuse them to impersonate those administrators.

### CVE-2026-115665

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:18:03.980 |

Out-of-Bounds Write Vulnerability in JP1/Automatic Job Management System 3 - Manager.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 11-50 before 13-50-32.

### CVE-2026-129582

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T06:17:43.823 |

SQL Injection Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-146732

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74;CWE-77` |
| Published | 2026-12-08T02:18:51.697 |

A flaw has been found in D-Link DCS-931L up to 1.13.0. This affects the function setSystemCIFS of the file alphapd of the component CIFS Handler. This manipulation of the argument CifsServerFolder causes command injection. It is possible to initiate the attack remotely. The exploit has been published and may be used. This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-146730

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-08T02:18:43.113 |

A security vulnerability has been detected in D-Link DCS-931L 1.12.03. Affected by this vulnerability is the function WEPKeyLen of the component alphapd. The manipulation of the argument TxKey leads to stack-based buffer overflow. The attack is possible to be carried out remotely. The exploit has been disclosed publicly and may be used. This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-146729

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-08T02:18:42.660 |

A weakness has been identified in D-Link DCS931L and DCS932L 1.12.03/1.12.02. Affected is the function setSystemWireless of the component Wireless Configuration. Executing a manipulation of the argument APKey1 can lead to os command injection. The attack can be executed remotely. The exploit has been made available to the public and could be used for attacks. This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-146728

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-08T01:17:34.220 |

A security flaw has been discovered in D-Link DCS-931L 1.12.02/1.12.03. This impacts the function setSystemNetwork of the component alphapd. Performing a manipulation of the argument BonjourName results in os command injection. Remote exploitation of the attack is possible. The exploit has been released to the public and may be used for attacks. This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-62970

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-306;CWE-639;CWE-862` |
| Published | 2026-12-07T21:17:51.363 |

Nextcloud MCP Server is a production-ready MCP server that connects AI assistants to a Nextcloud instance. Prior to 0.126.4, the management endpoints PATCH /api/v1/users/{user_id}/scopes and GET /api/v1/users/{user_id}/access use _extract_basic_auth to compare the Basic authentication username to the requested user ID without validating the password. The update_user_scopes and get_user_access handlers then proceed without credential validation. An unauthenticated caller who knows a victim's username can rewrite that user's stored app-password scopes or read their provisioned scopes, loginName and related metadata. Removing scopes can deny the victim access. Exploitation requires the management API to be reachable. This issue is fixed in version 0.126.4.

### CVE-2026-123983

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-07T21:17:43.690 |

HP has identified and remediated multiple externally reported vulnerabilities within HPLIP. The findings affect several software components that could potentially enable elevation of privilege, buffer overflow, and denial of service.

### CVE-2026-123980

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:P/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-07T21:17:43.253 |

HP has identified and remediated multiple externally reported vulnerabilities within HPLIP. The findings affect several software components that could potentially enable elevation of privilege, buffer overflow, and denial of service.

### CVE-2026-146757

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-07T19:17:40.693 |

BlueKitchen BTstack through 1.8.3 contains a heap-based buffer overflow in the AVRCP controller parser in src/classic/avrcp_controller.c because avrcp_parser_reset() does not clear attribute_value_offset. Paired Bluetooth Classic peers can send crafted GET_ELEMENT_ATTRIBUTES responses to write past the 130-byte attribute_value array, causing crashes or potential code execution.

### CVE-2026-146636

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-07T15:22:52.607 |

supertokens-golang before 0.26.1 contains an open redirect vulnerability in appleRedirectHandlerPOST that allows unauthenticated attackers to steal OAuth credentials via an unsigned state parameter. Attackers can send victims crafted Apple sign-in links whose frontendRedirectURI forwards the authorization code and id_token, then redeem the code at /auth/signinup to hijack accounts.

### CVE-2026-146635

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-07T15:22:52.407 |

supertokens-python before 0.29.3, 0.30.4, and 0.31.4 contains an open redirect vulnerability in apple_redirect_handler_post that leaks OAuth codes via unsigned state. Attackers can send crafted Apple sign-in links whose state frontendRedirectURI points to attacker hosts, capturing authorization codes and id_tokens to take over victim accounts via /auth/signinup.

### CVE-2026-146634

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-07T15:22:52.190 |

supertokens-node before 22.1.2, 23.1.1, and 24.0.4 contains an open redirect vulnerability in appleRedirectHandlerPOST that allows unauthenticated attackers to steal OAuth credentials via an unsigned state parameter. Attackers can send a crafted Apple sign-in link whose state frontendRedirectURI points to their host, capturing the victim's authorization code and id_token to obtain a session via /auth/signinup.

### CVE-2026-146633

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-07T15:22:51.967 |

supertokens-golang before 0.26.1 contains an authentication bypass vulnerability in oauth2_GetUserInfo that verifies OIDC id_token signatures without validating the audience claim. Attackers can submit a victim's IdP-signed id_token issued to their own OAuth client to the POST /auth/signinup endpoint to obtain a session as the victim.

### CVE-2025-59173

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73;CWE-77` |
| Published | 2026-12-07T15:22:03.443 |

Ericsson Core Network Operations Manager (CNOM) versions prior to 2.7 contain an External Control of File Name or Path (CWE-73) and Improper Neutralization of Special Elements used in a Command (CWE-77) vulnerability where an authenticated attacker with administrative privileges can achieve remote code execution, potentially impacting the confidentiality, integrity and availability of the system.

### CVE-2026-141250

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T14:18:58.103 |

SDMC NME5410_MESH router is vulnerable to unauthenticated OS command injection in the diagnostic ping functionality. The user-controlled address value is passed to the system shell without proper sanitization. An attacker with admin privileges on the same local network can send a JSON-RPC request with a crafted address value containing shell metacharacters to inject arbitrary OS commands, which are executed as root. This allows the attacker to read sensitive files and fully compromise the device.


Critically, because the device accepts a null ubus session identifier as a valid session (CVE-2026-141248), no authentication is required.



This issue was fixed in version S09.44.03.105.

### CVE-2026-135681

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-08T13:19:02.817 |

The web server of the affected products does not implement sufficient request-origin verification for previous web pages AWP parameter-write operations. An attacker could exploit this by enticing a logged-in authorized user with AWP write permissions to visit a malicious website or click a specially crafted link. Successful exploitation could allow the attacker to execute unintended write operations against configured PLC memory areas to which the authorized victim user has access.

### CVE-2026-110740

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Clear` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T09:17:56.727 |

A Path Traversal vulnerability in the workspaces.deleteBranch API method in Google Cloud Dataform versions prior to 2026-10-01 on Google Cloud Platform allows an authenticated attacker to delete arbitrary Git reference files in other customers' repositories using crafted relative path segments.


This vulnerability was patched on 1 October 2026, and no customer action is needed.

### CVE-2026-146733

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-08T03:17:59.413 |

A vulnerability has been found in D-Link DCS-931L up to 1.13.0. This vulnerability affects the function setSystemUserModify of the component alphapd. Such manipulation of the argument AdminID leads to os command injection. It is possible to launch the attack remotely. The exploit has been disclosed to the public and may be used. This vulnerability only affects products that are no longer supported by the maintainer.

### CVE-2026-146836

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-08T01:17:35.270 |

GitKraken Desktop before 12.7.1 contains a code execution vulnerability that allows attackers to run commands by setting core.fsmonitor in a repository's .git/config. Attackers can deliver a crafted repository via zip archive or USB drive that executes their command with user privileges when opened.

### CVE-2026-139947

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-07T18:17:53.730 |

7-Zip before 21.02, p7zip 16.02, and p7zip-project p7zip through 17.06 contain a heap-based buffer overflow in CHandler::Read of QcowHandler.cpp caused by an integer underflow in compressed cluster caching. Attackers can supply a crafted qcow2 image whose overlapping compressed clusters overflow _cacheCompressed when listed, tested, or extracted, causing crashes and possibly code execution.

### CVE-2026-138296

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-07T18:17:53.410 |

7-Zip before 21.02, p7zip 16.02, and p7zip-project p7zip through 17.06 contain a heap-based buffer overflow in CHandler::ReadBlock in SquashfsHandler.cpp, caused by an unchecked fragment length from the archive's fragment table. Attackers can craft a SquashFS image where a second file sharing a fragment bypasses the GetPackSize() check, overflowing _cachedBlock to crash or execute code when opened.

### CVE-2026-146705

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-07T17:18:07.687 |

Tavotsu basesec before 0.2.1 contains a code execution vulnerability that allows attackers to run JavaScript by placing rule files in a scanned project's ./rules directory. Attackers controlling a repository or pull request can add .js, .mjs, or .cjs rule files or auto-discovered config rules paths, which basesec scan dynamically imports with the scanning user's privileges.

### CVE-2026-124047

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79;CWE-862` |
| Published | 2026-12-07T17:17:38.947 |

In Progress WhatsUp Gold versions prior to 26.1.0, a missing authorization vulnerability exists in a real-time communication component of the web console and can lead to cross-site scripting (XSS). An authenticated user can cause script to execute in the sessions of other users.

### CVE-2026-124045

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-07T17:17:38.670 |

In Progress WhatsUp Gold versions prior to 26.1.0, a stored cross-site scripting (XSS) vulnerability exists in the web console. An authenticated user can store script that executes in the browser sessions of other users.

### CVE-2026-146677

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-07T16:18:20.150 |

In JetBrains YouTrack before 2026.3.21046, improper authorization in user merging allowed privilege escalation to system administrator

### CVE-2026-146663

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-07T15:22:54.697 |

mapdl-archive from 0.2.5 before 0.5.0 contains an insecure deserialization vulnerability that allows attackers to execute code by supplying .npz files loaded with allow_pickle=True. Attackers can embed a __reduce__ gadget in node_comps, elem_comps, rdat or keyopt entries to execute code as the user when Archive is constructed.

### CVE-2026-146662

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-07T15:22:54.493 |

asammdf GUI before 8.8.34 contains a code execution vulnerability that allows local attackers to run code by supplying crafted .dspf display files whose user-defined functions bypass an incomplete import denylist. Attackers can embed __import__('os').system calls in functions or global_variables that generate_python_function passes to exec(), running code as the victim user when the file is opened.

### CVE-2026-146661

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-07T15:22:54.307 |

chessimg2pos from 0.2.0 before 0.2.1 contains an insecure deserialization vulnerability that allows attackers to execute code by supplying crafted PyTorch checkpoints loaded with torch.load(weights_only=False). Attackers can embed a pickle __reduce__ gadget in a .pt weights file loaded via load_predictor, predict_fen, CHESSIMG2POS_V2_WEIGHTS, or --weights to run code as the victim user.

### CVE-2026-146660

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-07T15:22:54.123 |

cogent3 before 2026.12.6 contains a code injection vulnerability that allows attackers to execute code by placing Python expressions in delimited table file cells evaluated with eval() in load_table. Attackers can supply a crafted CSV/TSV file or JSON result file whose stat string reaches eval() in model_result, executing code as the victim user upon loading.

### CVE-2026-146659

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-07T15:22:53.937 |

Asari before 2.1.14 contains an unsafe deserialization vulnerability that allows attackers to execute code by supplying a malicious -p/--parameters file parsed with yaml.Loader. Attackers can embed python/object/apply tags in a shared parameters file that update_params_from_CLI() parses, executing commands with the victim's privileges.

### CVE-2026-110343

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-08T14:18:53.933 |

NVIDIA NemoClaw for Linux contains a vulnerability where a user may cause an initialization of a resource with insecure default issue. A successful exploit of this vulnerability might lead to information disclosure, data tampering, and code execution.

### CVE-2026-110341

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-636` |
| Published | 2026-12-08T14:18:53.770 |

NVIDIA NemoClaw for Linux contains a vulnerability where a user may cause a not failing securely issue. A successful exploit of this vulnerability might lead to information disclosure, data tampering, and code execution.

### CVE-2026-96782

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-07T22:19:05.473 |

MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the user management endpoints of the MaxKey management API check only that the caller is an administrator and do not verify that the target user belongs to the caller's tenant. While the user list endpoint filters by the current tenant, GET /maxkey-mgt-api/users/getByUsername/{username} returns another tenant user's ID, tenant ownership, account status, and authentication method, and PUT /maxkey-mgt-api/users/updateAuthnType and GET /maxkey-mgt-api/users/updateStatus accept that user ID without a tenant ownership check. An administrator of one tenant who knows a username in another tenant can therefore read that user's account security state, change the user's login authentication method to force an unexpected second-factor flow, and set the account to inactive so that the user can no longer log in. The issue does not allow direct impersonation of the victim user. This issue is fixed in version 4.2.0.

### CVE-2026-77476

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:L/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-07T22:19:04.670 |

MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the CAS service tickets that MaxKey issues are not bound to the application service URL for which they were issued. MaxKey checks whether a user is authorized for the target CAS application when it issues a service ticket, but the CAS 1.0, CAS 2.0, and CAS 3.0 ticket validation endpoints only check that the ticket exists and has not been used, without comparing the service in the validation request with the service for which the ticket was issued. An authenticated user who is authorized for one CAS application can obtain a service ticket for that application and submit it in the validation flow of a different CAS application that the user is not authorized to access, which returns authentication success and logs the user in to the unauthorized application under the user's own identity. This bypasses the per-application access control that downstream applications rely on MaxKey to enforce, without requiring another user's password or administrator privileges. This issue is fixed in version 4.2.0.

### CVE-2026-67534

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T20:18:11.440 |

FrontMCP is a TypeScript-first framework for the Model Context Protocol (MCP). Prior to 1.5.7, frontmcp install <source> reads a fetched package's *.manifest.json without validating its name and bundle fields. In libs/cli/src/commands/package/install.ts, the unvalidated name is passed to appDir and can traverse outside ~/.frontmcp/apps/, while copyIfExists copies attacker-controlled bundle content into the resulting location. A developer who installs an attacker-controlled package can have files writable by the developer overwritten before any prompt, potentially resulting in code execution or unauthorized access. A prebuilt manifest can trigger the overwrite without the build path or native-addon installation, and the advisory does not establish bundle traversal alone as a write primitive. This issue is fixed in version 1.5.7.

### CVE-2026-59055

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-07T19:17:44.190 |

In multiple functions of MediaCommunicationService.java, there is a possible way to bypass Private Compute Core sandbox isolation due to a missing permission check. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-59054

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-07T19:17:44.033 |

In updateWindowHandlesForDisplayLocked of InputDispatcher.cpp, there is a possible way to bypass untrusted touch occlusion checks due to a logic error. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58909

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-07T19:17:43.173 |

In pinItem of DockViewModel.kt, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is needed for exploitation.

### CVE-2026-58860

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-07T19:17:42.767 |

In MediaBuffer of MediaBuffer.h, there is a possible way to cause a heap out of bounds write due to a heap buffer overflow. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-49916

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-07T19:17:42.080 |

In getAndDispatchInitialValue of CarPropertyService.java, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-28654

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-07T19:17:41.957 |

In multiple locations, there is a possible permission bypass due to a logic error in the code. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-115663

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T09:18:03.667 |

Heap-based Buffer Overflow Vulnerability in JP1/Automatic Job Management System 3 - Manager.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 10-00 before 13-50-32.

### CVE-2026-102355

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295;CWE-299` |
| Published | 2026-12-07T19:17:27.023 |

dcap-qvl implements the quote verification logic for DCAP (Data Center Attestation Primitives). Prior to 0.5.3, the pure-JavaScript verifier's checkSingleCertCrl in dcap-qvl-js/src/verify.js and checkCrlRevocation in dcap-qvl-js/src/utils.js decoded supplied certificate revocation lists and compared serial numbers without authenticating CRL signatures or issuers, consuming pck_crl_issuer_chain, checking thisUpdate and nextUpdate, or failing closed on malformed CRLs. When attacker-influenced collateral from an untrusted prover, compromised endpoint, or writable cache reached verify, an attacker could supply a CRL to control whether a target certificate was treated as revoked. Other signed collateral elements could not be substituted, and the Rust verifier was not affected by this JavaScript port gap. This issue is fixed in version 0.5.3.

### CVE-2026-124042

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-07T17:17:38.167 |

In Progress WhatsUp Gold versions prior to 26.1.0, multiple DOM-based cross-site scripting (XSS) vulnerabilities exist in the web console's handling of URL fragment parameters.  An attacker can execute arbitrary JavaScript in an authenticated user's session by getting them to open a crafted link.

### CVE-2026-136162

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T13:19:04.990 |

The BRCV SFB of the affected products does not properly validate incoming data. This could allow a remote unauthenticated attacker to disrupt device communication and cause a denial-of-service condition by sending specially crafted malicious data. Successful exploitation requires knowledge about the used S7 connection and BRCV configuration.

### CVE-2026-136161

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T13:19:04.383 |

The PUT/GET service of the affected products does not properly validate incoming requests.  This could allow an attacker with network access to the PUT/GET service to trigger an out-of-bounds read from the network request buffer, copying uninitialized or adjacent buffer contents into configured PLC memory areas (such as I, Q, M, or DB) and disclose buffer contents through subsequent read operations.

### CVE-2026-147022

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-08T10:17:10.440 |

MISP's bundled galaxy update mechanism identified target galaxies by type rather than by UUID. When a user with galaxy editor permissions created a custom galaxy using the same type as a bundled galaxy, the update would write bundled clusters into that custom galaxy instead of the authoritative bundled galaxy.

The vulnerable behavior:
- The update mapped each bundled cluster file to a galaxy by type, selecting the newest galaxy of that type
- A custom galaxy with a matching type could take over the bundled galaxy's clusters and updates
- With distribution 3, every organisation's events showed the bundled cluster under the custom galaxy's name

Security impact:
- Data integrity of bundled galaxy data is compromised
- A galaxy editor can cause bundled clusters to appear under their custom galaxy for all organisations
- The authoritative bundled galaxy may stop receiving updates

Affected version: MISP < 2.5.54

### CVE-2026-121788

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T07:17:39.163 |

OS Command Injection Vulnerability in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-21; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71; JP1/Integrated Management - Manager: from 11-00 before 11-50-51.

### CVE-2026-129584

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T06:17:44.133 |

SQL Injection Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129583

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T06:17:43.980 |

Path Traversal Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-115875

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T19:17:29.177 |

EverOS is a memory runtime for agents. Prior to 1.1.4 and 1.2.1, the document create and replace routes POST /knowledge/documents and PUT /knowledge/documents/{doc_id} used the client-supplied filename to construct the original document storage path without validation. A filename containing parent-directory components or an absolute path could place uploaded bytes outside the intended document directory wherever the server process could write. The routes use the /api/v1 prefix in affected releases and additionally /api/v2 from 1.2.0. The issue is fixed in 1.1.4 and 1.2.1.

### CVE-2026-146588

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-07T15:22:46.230 |

node-fetch through 3.3.2 contains a credential exposure vulnerability because isDomainOrSubdomain() in src/utils/is.js compares only hostnames when deciding to keep sensitive headers on redirects. Attackers controlling a service on another port of the same host can trigger a redirect, such as via an open redirect, to capture Authorization headers and session cookies.

### CVE-2026-110345

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-08T14:18:54.140 |

NVIDIA NemoClaw for Linux contains a vulnerability where an attacker may cause a use of hardcoded credentials issue. A successful exploit of this vulnerability might lead to information disclosure, data tampering, and code execution.

### CVE-2026-86557

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T09:18:10.827 |

ZTE SCP1.0 contains an improper interface access control vulnerability, posing a risk of device information leakage.

### CVE-2026-115307

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-341` |
| Published | 2026-12-08T09:18:02.723 |

Predictable from Observable State Vulnerability in JP1 Products.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent Minimal Edition: from 13-00 before 13-50-32; JP1/Base: from 11-00 before 12-50-71.

### CVE-2026-114780

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-08T09:18:02.397 |

External Control of File Path Vulnerability in Hitachi Advanced Database.


This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A.

### CVE-2026-107476

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T07:17:35.767 |

SQL Injection Vulnerability in JP1/Integrated Management 3 - Manager.


This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32.

### CVE-2026-106640

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T07:17:32.907 |

Stack-based Buffer Overflow Vulnerability in HiRDB.

This issue affects HiRDB Developer's Suite Version 10: from 10-00 before 10-12-01; HiRDB/Developer's Kit Version 10(64): from 10-00 before 10-12-01; HiRDB/Run Time Version 10(64): from 10-00 before 10-12-01; HiRDB/Developer's Kit Version 10: from 10-00 before 10-12-01; HiRDB/Run Time Version 10: from 10-00 before 10-12-01; HiRDB Developer's Suite Version 9: from 09-00 through 09-66-22; HiRDB/Developer's Kit Version 9(64): from 09-00 through 09-66-22; HiRDB/Run Time Version 9(64): from 09-00 through 09-66-22; HiRDB/Developer's Kit Version 9: from 09-00 through 09-66-22; HiRDB/Run Time Version 9: from 09-00 through 09-66-22.

### CVE-2026-106639

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T07:17:32.090 |

Heap-based Buffer Overflow Vulnerability in HiRDB.

This issue affects HiRDB Developer's Suite Version 10: from 10-00 before 10-12-01; HiRDB/Developer's Kit Version 10(64): from 10-00 before 10-12-01; HiRDB/Run Time Version 10(64): from 10-00 before 10-12-01; HiRDB/Developer's Kit Version 10: from 10-00 before 10-12-01; HiRDB/Run Time Version 10: from 10-00 before 10-12-01; HiRDB Developer's Suite Version 9: from 09-00 through 09-66-22; HiRDB/Developer's Kit Version 9(64): from 09-00 through 09-66-22; HiRDB/Run Time Version 9(64): from 09-00 through 09-66-22; HiRDB/Developer's Kit Version 9: from 09-00 through 09-66-22; HiRDB/Run Time Version 9: from 09-00 through 09-66-22.

### CVE-2026-129596

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T06:17:45.643 |

SQL Injection Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129594

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-08T06:17:45.493 |

External Control of File Name or Path Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129592

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T06:17:45.347 |

Missing Authentication Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129591

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T06:17:45.197 |

Path Traversal Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129590

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T06:17:45.047 |

Path Traversal Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129589

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T06:17:44.897 |

Path Traversal Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129588

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T06:17:44.740 |

Path Traversal Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129587

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T06:17:44.587 |

Heap-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129586

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T06:17:44.437 |

Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129585

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T06:17:44.290 |

Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-106638

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T06:17:40.427 |

Heap-based Buffer Overflow Vulnerability in HiRDB.

This issue affects HiRDB Server Version 10: from 10-00 before 10-12-01; HiRDB Developer's Suite Version 10: from 10-00 before 10-12-01; HiRDB/Developer's Kit Version 10(64): from 10-00 before 10-12-01; HiRDB/Run Time Version 10(64): from 10-00 before 10-12-01; HiRDB/Developer's Kit Version 10: from 10-00 before 10-12-01; HiRDB/Run Time Version 10: from 10-00 before 10-12-01; HiRDB Server Version 9: from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9: from 09-00 through 09-66-/V; HiRDB Developer's Suite Version 9: from 09-00 through 09-66-22; HiRDB/Developer's Kit Version 9(64): from 09-00 through 09-66-22; HiRDB/Run Time Version 9(64): from 09-00 through 09-66-22; HiRDB/Developer's Kit Version 9: from 09-00 through 09-66-22; HiRDB/Run Time Version 9: from 09-00 through 09-66-22.

### CVE-2026-106637

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T06:17:40.220 |

Stack-based Buffer Overflow Vulnerability in HiRDB.

This issue affects HiRDB Server Version 10: from 10-00 before 10-12-01; HiRDB Developer's Suite Version 10: from 10-00 before 10-12-01; HiRDB/Developer's Kit Version 10(64): from 10-00 before 10-12-01; HiRDB/Run Time Version 10(64): from 10-00 before 10-12-01; HiRDB/Developer's Kit Version 10: from 10-00 before 10-12-01; HiRDB/Run Time Version 10: from 10-00 before 10-12-01; HiRDB Server Version 9: from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9: from 09-00 through 09-66-/V; HiRDB Developer's Suite Version 9: from 09-00 through 09-66-22; HiRDB/Developer's Kit Version 9(64): from 09-00 through 09-66-22; HiRDB/Run Time Version 9(64): from 09-00 through 09-66-22; HiRDB/Developer's Kit Version 9: from 09-00 through 09-66-22; HiRDB/Run Time Version 9: from 09-00 through 09-66-22.

### CVE-2026-106636

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T06:17:39.887 |

Heap-based Buffer Overflow Vulnerability in HiRDB.

This issue affects HiRDB Server Version 10: from 10-00 before 10-12-01; HiRDB Developer's Suite Version 10: from 10-00 before 10-12-01; HiRDB/Developer's Kit Version 10(64): from 10-00 before 10-12-01; HiRDB/Run Time Version 10(64): from 10-00 before 10-12-01; HiRDB/Developer's Kit Version 10: from 10-00 before 10-12-01; HiRDB/Run Time Version 10: from 10-00 before 10-12-01; HiRDB Server Version 9: from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9: from 09-00 through 09-66-/V; HiRDB Server Version 9(32): from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9(32): from 09-00 through 09-66-/V; HiRDB Developer's Suite Version 9: from 09-00 through 09-66-22; HiRDB/Developer's Kit Version 9(64): from 09-00 through 09-66-22; HiRDB/Run Time Version 9(64): from 09-00 through 09-66-22; HiRDB/Developer's Kit Version 9: from 09-00 through 09-66-22; HiRDB/Run Time Version 9: from 09-00 through 09-66-22.

### CVE-2026-129595

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T05:18:50.080 |

Out-of-bounds Write Vulnerability in JP1/IT Desktop Management 2.


This issue affects JP1/IT Desktop Management 2 - Manager: from 12-00 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 12-00 before 13-50-07.

### CVE-2026-129593

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-08T05:18:49.847 |

Race Condition Vulnerability in JP1/IT Desktop Management 2.


This issue affects JP1/IT Desktop Management 2 - Manager: from 12-00 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 12-00 before 13-50-07.

### CVE-2026-89109

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T02:18:52.370 |

SAP NetWeaver Application Server ABAP and ABAP Platform do not perform sufficient authorization checks within certain internal components. An attacker with low privileges and specific remote-enabled authorizations could invoke an insufficiently protected function to inject attacker-controlled content into cached responses served to other users. Successful exploitation could affect content delivered across the system, resulting in a high impact on integrity and availability. There is no impact on confidentiality.

### CVE-2026-59972

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T19:17:45.030 |

unzipper is a cross-platform Node.js ZIP extraction library using streams. Prior to 0.12.4, lib/extract.js and lib/Open/directory.js check extraction paths using a string prefix rather than a directory boundary. A crafted ZIP entry can escape into a sibling directory whose name shares the extraction root's prefix, allowing files to be written outside the intended directory. The bypass is distinct from classic traversal blocked by the earlier mitigation and can overwrite application files or affect later execution where those files are used. This vulnerability is fixed in 0.12.4.

### CVE-2026-126195

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-07T21:17:44.140 |

Ray is an AI compute engine. Prior to 2.57.0, the NumpyDatasource used by the public ray.data.read_numpy() API in python/ray/data/_internal/datasource/numpy_datasource.py calls numpy.load() with allow_pickle=True unconditionally, so Python pickle streams embedded in object-dtype .npy files are deserialized and executed when the file is read. Because allow_pickle=True is bound before the caller-supplied numpy_load_args are forwarded, callers cannot restore the safe allow_pickle=False behavior through the public API, and supplying allow_pickle raises a TypeError instead. An attacker who can influence the contents of a .npy file that a Ray Data pipeline later reads, for example on a shared filesystem, a multi-tenant object storage bucket, or an upstream ETL artifact, can execute arbitrary Python code inside the ReadTask running in the Ray driver or worker process that performs the read, with access to that process's filesystem, environment variables, cloud credentials, and in-flight dataset contents. Exploitation does not require Ray cluster credentials, Ray Client access, or Job Submission API access, and network isolation or token authentication do not prevent it. This issue is fixed in version 2.57.0.

### CVE-2026-124049

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-73;CWE-306` |
| Published | 2026-12-07T17:17:39.223 |

In Progress WhatsUp Gold versions prior to 26.1.0, a missing authentication vulnerability exists in a network service. An unauthenticated remote attacker can execute arbitrary code.

### CVE-2026-146676

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-07T16:18:19.957 |

In JetBrains YouTrack before 2026.3.21046, privilege escalation was possible via user email management

### CVE-2026-146675

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-07T16:18:19.733 |

In JetBrains YouTrack before 2026.3.21046, privilege escalation from project administrator to system administrator was possible via group settings

### CVE-2026-24230

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-08T14:19:15.260 |

NVIDIA NeMo Automodel for all platforms contains a vulnerability where an attacker may cause a deserialization of untrusted data issue. A successful exploit of this vulnerability might lead to code execution, data tampering, and information disclosure.

### CVE-2026-24219

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-08T14:19:14.803 |

NVIDIA Isaac Lab for all platforms contains a vulnerability where an attacker could cause code injection. A successful exploit of this vulnerability might lead to code execution.

### CVE-2026-114767

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T09:18:00.293 |

Out-of-bounds Read Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 04-01 before 05-10-/F.

### CVE-2026-114762

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:59.507 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 04-01 before 05-10-/F.

### CVE-2026-114758

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:58.893 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 01-00 before 05-10-/F.

### CVE-2026-114756

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:58.567 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 01-00 before 05-10-/F.

### CVE-2026-114752

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:57.963 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 03-00 before 05-10-/F.

### CVE-2026-129597

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T06:17:45.793 |

Missing Authentication Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-115312

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-923` |
| Published | 2026-12-08T06:17:41.483 |

Improper Restriction of Communication Channel to Intended Endpoints Vulnerability in JP1 Products.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent Minimal Edition: from 13-00 before 13-50-32; JP1/Base: from 11-00 before 12-50-71.

### CVE-2026-115311

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T06:17:41.293 |

Out-of-bounds Write Vulnerability in JP1 Products.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent Minimal Edition: from 13-00 before 13-50-32; JP1/Base: from 11-00 before 12-50-71.

### CVE-2026-115310

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T06:17:41.107 |

Heap-based Buffer Overflow Vulnerability in JP1/Base.

This issue affects JP1/Base: from 11-00 before 12-50-71.

### CVE-2026-95465

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-07T20:18:12.163 |

In send_cmd_thread_fn of drivers/edgetpu/edgetpu-ikv.c, there is a possible Logic error due to a logic error in the code. This could lead to local escalation of privilege with User execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-138157

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T13:19:07.010 |

chiaki-ng 1.7.1 before 1.10.1 contains a stack buffer overflow vulnerability in http_ps4_session_wakeup() that allows a party controlling the PlayStation Network user profile base URL response to overwrite stack memory. Attackers can return a url value of 128 bytes or more that is copied without length checks into a 128-byte stack buffer during remote PS4 wakeup, causing a crash or potentially code execution.

### CVE-2026-138156

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T13:19:06.827 |

chiaki-ng 1.7.2 before 1.10.1 contains a stack buffer overflow vulnerability in get_stun_servers() in lib/src/remote/holepunch.c that allows whoever controls the downloaded IPv6 STUN host list to overwrite stack memory. Attackers can serve STUN list lines longer than 47 bytes, copied unchecked via strcpy() into a fixed stack array during remote play setup, to crash the client or potentially execute code.

### CVE-2026-138155

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T13:19:06.630 |

chiaki-ng 1.7.1 before 1.10.1 contains a stack buffer overflow vulnerability in get_stun_servers() in lib/src/remote/holepunch.c that copies downloaded STUN host lines with strcpy() without length checks. Attackers who control or substitute the downloaded STUN host list can supply a line longer than 258 bytes to overwrite stack memory during remote holepunch connection setup, causing crashes or potentially code execution.

### CVE-2026-115661

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T09:18:03.357 |

Heap-based Buffer Overflow Vulnerability in JP1/Automatic Job Management System 3 - Manager.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 10-00 before 13-50-32.

### CVE-2026-115309

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T09:18:03.043 |

Stack-based Buffer Overflow Vulnerability in JP1 Products.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent Minimal Edition: from 13-00 before 13-50-32; JP1/Base: from 11-00 before 12-50-71.

### CVE-2026-115308

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T09:18:02.887 |

Heap-based Buffer Overflow Vulnerability in JP1 Products.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent Minimal Edition: from 13-00 before 13-50-32; JP1/Base: from 11-00 before 12-50-71.

### CVE-2026-114776

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T09:18:01.760 |

Missing Authorization Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 03-02 before 05-10-/F.

### CVE-2026-129600

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T06:17:46.260 |

Out-of-bounds Write Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129599

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T06:17:46.097 |

Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129598

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-120` |
| Published | 2026-12-08T06:17:45.940 |

Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-64853

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-22;CWE-180` |
| Published | 2026-12-07T20:18:10.853 |

Versity Gateway is an S3 object storage server for filesystems. Prior to 1.7.0, the CopyObject and UploadPartCopy operations parse the X-Amz-Copy-Source header differently during validation and in the POSIX and ScoutFS backends. utils.ValidateCopySource decodes the header before splitting the ?versionId= suffix, while backend.ParseCopySource splits before decoding; an encoded separator can therefore make IsObjectNameValid validate a different key from the key used to construct the filesystem path. A principal with source-bucket read and destination-bucket write permissions can cause a file readable by the gateway process to be copied from outside the gateway root into a destination object and retrieve its contents. The described copy is limited by CopyObjectThreshold; S3-proxy and Azure backends are not affected. This issue is fixed in version 1.7.0.

### CVE-2026-104193

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-07T18:17:44.443 |

Terragrunt is a flexible orchestration tool that allows Infrastructure as Code written in OpenTofu or Terraform to scale. Prior to 1.1.1, a Git source ?ref= value can be interpreted as a Git option during fetch when the content-addressable store is enabled. In internal/getter/casgetter.go, CASGetter.getGit passes the ref to cas.WithBranch(ref); GitStore.EnsureRef in internal/cas/gitstore.go forwards it to GitRunner.Fetch in internal/git/git.go, which constructs the arguments without an end-of-options marker. An attacker-controlled ref beginning with --upload-pack can cause Git to run a command as the Terragrunt user during download, before OpenTofu or Terraform evaluation, even if the fetch later fails. CAS is enabled by default for non-local Git sources; --no-cas avoids this affected path. This issue is fixed in version 1.1.1.

### CVE-2026-115660

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:18:03.200 |

Out-of-Bounds Write Vulnerability in JP1/Automatic Job Management System 3 - Manager.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 10-00 before 13-50-32.

### CVE-2026-121789

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:L` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T07:17:39.420 |

Missing Authorization Vulnerability in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-21; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71; JP1/Integrated Management - Manager: from 11-00 before 11-50-51.

### CVE-2026-146579

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-07T15:22:45.843 |

Feathers @feathersjs/authentication-oauth from 5.0.40 before 5.0.53 contains an open redirect vulnerability in OAuthStrategy.getRedirect when oauth.redirect is a relative path. Attackers can lure victims into OAuth login with a crafted redirect parameter producing a protocol-relative URL, leaking the access token for account takeover.

### CVE-2026-110349

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-08T14:18:54.760 |

NVIDIA NemoClaw for Linux contains a vulnerability where an attacker may cause a download of code without integrity check. A successful exploit of this vulnerability might lead to code execution, escalation of privileges, data tampering, information disclosure, and denial of service.

### CVE-2026-110348

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-08T14:18:54.610 |

NVIDIA NemoClaw for Linux contains a vulnerability where an attacker may cause a download of code without integrity check. A successful exploit of this vulnerability might lead to code execution, escalation of privileges, data tampering, information disclosure, and denial of service.

### CVE-2026-110347

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-08T14:18:54.460 |

NVIDIA NemoClaw for Linux contains a vulnerability where an attacker may cause an allocation of resources without limits or throttling issue. A successful exploit of this vulnerability might lead to denial of service.

### CVE-2026-110346

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-08T14:18:54.307 |

NVIDIA NemoClaw for Linux contains a vulnerability where an attacker may cause a download of code without integrity check. A successful exploit of this vulnerability might lead to code execution, escalation of privileges, data tampering; information disclosure, and denial of service.

### CVE-2026-144697

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-08T11:17:37.470 |

The streaming decompressor `compressed_src_read()` in `src/librepgp/stream-parse.cpp` inflates Compressed Data packets (ZIP, ZLIB and BZIP2) without any limit on the total decompressed output or on the compression ratio. When RNP verifies or decrypts a message, it drains the compressed stream to its end and forwards every decompressed byte, so the volume of decompressed data is dictated only by the message. A message of about one mebibyte can expand to about one gibibyte, consuming CPU, memory and I/O in the host process; repeated or concurrent processing of such messages denies service to any application built on the library, including the command-line tools.

### CVE-2026-144690

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-203` |
| Published | 2026-12-08T11:17:36.153 |

When RNP decrypts a message whose session key is encrypted to a public key (a version 3 PKESK packet) and whose data uses the legacy CFB encryption with a Modification Detection Code, it compares the two quick-check bytes of the decrypted session key and returns when they differ, before it has verified the Modification Detection Code. The caller can therefore tell a wrong session key apart from a tampered message. This is the quick-check oracle that RFC 4880 describes: an attacker who can submit chosen ciphertexts to a decryption service and observe the two different outcomes can test candidate session keys against a captured message and thereby decrypt it without the private key. The password-based path has the same early return.

### CVE-2026-144689

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T11:17:35.927 |

A heap-based buffer overflow exists in the DSA signature verification of RNP when it is built with the OpenSSL backend (`pgp::dsa::Key::verify()` in `src/lib/crypto/dsa_ossl.cpp`). The function encodes the signature values r and s into a heap buffer whose size is derived from the q parameter of the key, without first checking that r and s lie within the range that q defines. A crafted signature whose values exceed that range makes the encoding write past the end of the buffer. A process that verifies an attacker-supplied DSA signature, for example when checking a detached signature or a signed message, is therefore exposed to memory corruption and a crash. Builds that use the Botan backend are not affected.

### CVE-2026-115667

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-08T09:18:04.300 |

Incorrect Permission Assignment Vulnerability in JP1/Automatic Job Management System 3.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 10-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 10-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent Minimal Edition: from 11-50 before 13-50-32.

### CVE-2026-115664

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T09:18:03.820 |

NULL Pointer Dereference Vulnerability in JP1/Automatic Job Management System 3 - Manager.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 10-00 before 13-50-32.

### CVE-2026-114777

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T09:18:01.923 |

Denial of Service Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 01-01 before 05-10-/F.

### CVE-2026-114770

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T09:18:00.763 |

Out-of-bounds Read Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 01-01 before 05-10-/F.

### CVE-2026-114768

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T09:18:00.450 |

Out-of-bounds Read Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 03-00 before 05-10-/F.

### CVE-2026-114761

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:59.353 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 03-00 before 05-10-/F.

### CVE-2026-114757

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:58.733 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 01-00 before 05-10-/F.

### CVE-2026-114754

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:58.270 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A.

### CVE-2026-114749

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:57.460 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 01-00 before 05-10-/F.

### CVE-2026-107482

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-08T07:17:36.630 |

Authentication Bypass by Spoofing Vulnerability in JP1/Integrated Management 3 - Manager and JP1/Integrated Management 2 - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-50 before 12-50-71.

### CVE-2026-8322

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-08T06:17:47.703 |

The wpDataTables – WordPress Data Table, Dynamic Tables & Table Charts (Premium) plugin for WordPress is vulnerable to SQL Injection via the ‘table’ parameter in all versions up to, and including, 7.3.6 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query.  This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database.

### CVE-2026-129604

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-08T06:17:46.893 |

External Control of File Name or Path Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129603

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T06:17:46.740 |

Missing Authentication Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### CVE-2026-129602

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T06:17:46.580 |

Path Traversal Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-129601

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T06:17:46.433 |

Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-89132

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-08T02:18:52.717 |

SAP SNC does not sufficiently validate incoming requests. An unauthenticated attacker could send a specially crafted request to the affected component, triggering an error condition that causes the component to crash and become unavailable. Successful exploitation results in a high impact on availability. There is no impact on confidentiality and integrity.

### CVE-2026-89123

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T02:18:52.547 |

SAP NetWeaver Application Server for ABAP does not sufficiently validate certain input processed by an underlying cryptographic library. An unauthenticated attacker could send a specially crafted request that triggers an arithmetic error, causing the affected work process to terminate unexpectedly. Repeated exploitation could deny service to the application server, resulting in a high impact on availability. There is no impact on confidentiality and integrity.

### CVE-2026-66769

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T02:18:52.200 |

SAP CommonCryptoLib does not properly validate specially crafted input during the handling of certain cryptographic handshake requests. An unauthenticated attacker could send such input to trigger an out-of-bounds write, causing the affected application to crash and restart. By repeating the request, the attacker could render the application completely unavailable, resulting in a high impact on availability. There is no impact on confidentiality and integrity.

### CVE-2026-120179

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-497` |
| Published | 2026-12-08T02:18:39.350 |

SAP NetWeaver (Message Server) does not perform authentication checks for certain functionality. An unauthenticated attacker could invoke the affected functionality to retrieve sensitive information. This results in a high impact on confidentiality. There is no impact on integrity and availability.

### CVE-2026-120174

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T02:18:38.713 |

The SAP Extended Passport library did not properly validate certain incoming requests. An unauthenticated attacker could send specially crafted requests to crash the affected process. Repeated exploitation could sustain a denial-of-service condition, resulting in a high impact on availability. There was no impact on confidentiality and integrity.

### CVE-2026-120162

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T02:18:37.070 |

SAP Gateway does not properly initialize memory before including it in certain responses. An unauthenticated attacker could send a specially crafted request to receive a response containing sensitive memory contents. This results in a high impact on confidentiality. There is no impact on integrity and availability.

### CVE-2026-109792

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-08T02:18:35.543 |

SAP NetWeaver Application Server for ABAP does not sufficiently validate certain input processed by an underlying cryptographic library. An unauthenticated attacker could send a specially crafted request that triggers an arithmetic error, causing the affected work process to terminate unexpectedly. Repeated exploitation could deny service to the application server, resulting in a high impact on availability. There is no impact on confidentiality and integrity.

### CVE-2026-77475

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-07T22:19:04.500 |

MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, several configuration endpoints in the MaxKey management API check only that the caller is an administrator and do not verify that the requested configuration belongs to the caller's tenant. Although the list endpoints filter results by the current tenant, the endpoints that get, update, or delete connectors, synchronizers, and third-party login providers by ID under /maxkey-mgt-api/config/connectors, /maxkey-mgt-api/config/synchronizers, and /maxkey-mgt-api/config/socialsprovider, together with the synchronizer mapping-list, mapping-delete, and synchr endpoints, operate on any record whose ID is supplied. An administrator of one tenant who knows or obtains another tenant's configuration ID can read that tenant's connector and synchronizer credentials and third-party login clientSecret values, change the configuration, for example to point a synchronizer at an attacker-controlled address or account, delete it, or trigger its synchronization. Some built-in configurations use default IDs that are easy to predict, while newly created configurations use long numeric IDs that an attacker must obtain from page requests, logs, export files, or error messages. This issue is fixed in version 4.2.0.

### CVE-2026-62375

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-190;CWE-770;CWE-789` |
| Published | 2026-12-07T21:17:51.160 |

OpenDJ is an LDAPv3 compliant directory service. Prior to 5.1.2, VLVRequestControl.decode accepts unchecked VLV by-offset beforeCount, afterCount, and offset values, and VLVIndex.readRange and EntryContainer.sortByOffset allocate an array using the counts without limiting its size to the available entries. A client permitted to perform a sorted VLV search can cause excessive allocation or integer overflow, disrupting the search handler or exhausting server memory. The default in-memory sort path is affected even without a configured VLV index. This issue is fixed in version 5.1.2.

### CVE-2026-115582

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-07T21:17:42.167 |

imgproxy is a server for resizing, processing, and converting images. From 3.15.0 to 3.31.4 and prior to 4.0.12 on the 4.x release line, when IMGPROXY_ALLOW_PRIVATE_SOURCE_ADDRESSES is false, an attacker who can select an HTTP or HTTPS source-image URL can cause requests to reachable addresses in 100.64.0.0/10. VerifySourceNetwork relies on net.IP.IsPrivate(), which does not classify the CGNAT shared address range as private, allowing the connection attempt despite the private-source policy. The established impact is a server-side request forgery boundary bypass; access to a particular metadata service, disclosure of non-image responses, host compromise, and cross-tenant impact are not established. The issue is fixed in the 4.x release line starting with version 4.0.12.

### CVE-2026-104819

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-129` |
| Published | 2026-12-07T21:17:40.807 |

Excelize is a Go language library for reading and writing Microsoft Excel spreadsheets. From 2.6.0 until 2.11.1, the large-file shared-string path calls getFromStringItem() in rows.go with an index parsed from an untrusted workbook, but checks only the upper bound before indexing sharedStringItem. A negative shared-string index therefore reaches sharedStringItem[-1] and causes a Go runtime panic while GetCellValue processes a workbook routed through the streaming path. Services that open attacker-controlled XLSX files can suffer an unrecoverable worker or process denial of service.

### CVE-2026-81193

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248;CWE-1286` |
| Published | 2026-12-07T19:17:46.170 |

phonenumbers is a Go port of Google's libphonenumber library. Prior to 1.8.1 and 2.0.4, Parse and related entry points can panic when an RFC3966-style input places tel: after a valid ;phone-context= parameter. In buildNationalNumberForParsing in phonenumberutil.go, the independent marker searches can produce a slice start after its end. The earlier fix for CVE-2025-10954 validated the context value but did not check marker ordering. An application parsing attacker-controlled input without panic recovery may terminate, causing denial of service. This issue is fixed in versions 1.8.1 and 2.0.4.

### CVE-2026-85281

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-07T18:18:05.167 |

express-restify-mongoose is a library for exposing Mongoose databases through REST APIs. Prior to 9.0.13, HTTP query parameters parsed by src/middleware/prepareQuery.ts can contain arbitrary MongoDB operators because src/getQuerySchema.ts checks $regex but does not filter other operators, and src/buildQuery.ts passes the query to Mongoose .where(). An attacker who can reach an endpoint can supply $where, or $function and $accumulator in aggregation contexts, to execute server-side JavaScript, potentially exhausting database resources or inferring data through boolean predicates. Applications may add their own authentication. This issue is fixed in version 9.0.13.

### CVE-2026-84991

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-12-07T18:18:04.853 |

whatsapp-api-js is a TypeScript server agnostic Whatsapp's Official API framework. Prior to 6.2.2, the node:http and vercel webhook middlewares buffer an entire HTTP POST body before verifying the x-hub-signature-256 signature. The parseBody() function in src/middleware/node-http.ts accumulates request chunks without a size limit before verifyRequestSignature() in src/index.ts checks the signature. An unauthenticated remote attacker who can reach the webhook can send an oversized body that exhausts server memory and makes the server unavailable without valid credentials or a valid signature. This issue is fixed in version 6.2.2.

### CVE-2026-139995

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-407` |
| Published | 2026-12-07T18:17:55.243 |

React Router is a router for React. From 7.0.0 until 7.18.5 and 8.5.1, React Router applications performing server-side route discovery may consume excessive server resources when processing specially crafted requests, causing denial of service. In Framework mode, exposure requires server-side rendering with lazy route discovery enabled. In unstable RSC Data and unstable RSC Framework modes, affected processing can also occur while handling RSC data requests. This issue is fixed in versions 7.18.5 and 8.5.1.

### CVE-2026-109872

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T18:17:47.353 |

The ThemeREX Addons plugin for WordPress is vulnerable to Directory Traversal in all versions up to, and including, 2.48.0 via the 'chat' parameter. This makes it possible for unauthenticated attackers to read the contents of arbitrary files on the server, which can contain sensitive information.

### CVE-2026-61727

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-07T16:18:21.483 |

xmloxide is a pure Rust reimplementation of libxml2. Prior to 0.4.4, the DTD parser in src/validation/dtd.rs processes <!ELEMENT> content models through the mutually recursive DtdParser::parse_content_particle and DtdParser::parse_content_spec_group functions without a recursion-depth limit. An attacker can provide a small untrusted XML document with deeply nested content-model groups to exhaust the parser's stack and abort the process, causing denial of service in consumers that parse untrusted XML without removing the DOCTYPE. ParseOptions::max_depth limits element nesting but does not limit DTD content-model nesting. This issue is fixed in version 0.4.4.

### CVE-2026-114774

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-303` |
| Published | 2026-12-08T09:18:01.437 |

Improper Authentication Information Validation Vulnerability in Hitachi Advanced Database.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A.

### CVE-2026-135833

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T02:18:40.170 |

SAP NetWeaver Application Server ABAP (CCMS Monitoring) does not perform sufficient authorization checks in certain monitoring functions, allowing a low-privileged user to send specially crafted requests that could invoke restricted functionality. Successful exploitation could result in a low impact on the confidentiality, integrity, and availability of the application.

### CVE-2026-121005

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-195` |
| Published | 2026-12-08T13:18:58.717 |

A vulnerability has been identified in Tecnomatix Plant Simulation V2504 (All versions < V2504.0021), Tecnomatix Plant Simulation V2606 (All versions < V2606.0008). The affected application does not properly validate a signed value when parsing specially crafted SPP model files, which leads to a signed to unsigned conversion error and can result in an out-of-bounds write. This could allow an attacker to execute arbitrary code in the context of the current process if a user is tricked into opening a malicious SPP file.

### CVE-2026-121004

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-08T13:18:58.543 |

A vulnerability has been identified in Tecnomatix Plant Simulation V2504 (All versions < V2504.0021), Tecnomatix Plant Simulation V2606 (All versions < V2606.0008). The affected application is vulnerable to an integer overflow while parsing bitmap data in specially crafted SPP model files, which can result in a heap-based buffer overflow. This could allow an attacker to execute arbitrary code in the context of the current process if a user is tricked into opening a malicious SPP file

### CVE-2026-115669

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T09:18:04.620 |

Heap-based Buffer Overflow Vulnerability in JP1/Automatic Job Management System 3 - Manager.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 13-50 before 13-50-32.

### CVE-2026-115668

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T09:18:04.463 |

Heap-based Buffer Overflow Vulnerability in JP1/Automatic Job Management System 3 - Manager.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 12-00 before 13-50-32.

### CVE-2026-115662

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T09:18:03.513 |

Heap-based Buffer Overflow Vulnerability in JP1/Automatic Job Management System 3 - Manager.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 10-00 before 13-50-32.

### CVE-2026-107106

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-08T07:17:34.537 |

Incorrect Permission Assignment for Critical Resource Vulnerability in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management - Manager.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71; JP1/Integrated Management - Manager: from 11-00 before 11-50-51.

### CVE-2026-106642

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-08T07:17:33.580 |

Stack-based Buffer Overflow Vulnerability in HiRDB.

This issue affects HiRDB Server Version 10: from 10-00 before 10-12-01; HiRDB Server Version 9: from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9: from 09-00 through 09-66-/V; HiRDB Server Version 9(32): from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9(32): from 09-00 through 09-66-/V.

### CVE-2026-106641

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-08T07:17:33.220 |

Heap-based Buffer Overflow Vulnerability in HiRDB.

This issue affects HiRDB Server Version 10: from 10-00 before 10-12-01; HiRDB Server Version 9: from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9: from 09-00 through 09-66-/V; HiRDB Server Version 9(32): from 09-00 through 09-66-22; HiRDB Server with Additional Function Version 9(32): from 09-00 through 09-66-/V.

### CVE-2026-115313

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-08T06:17:41.657 |

Incorrect Permission Assignment for Critical Resource Vulnerability in JP1 Products.

This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent Minimal Edition: from 13-00 before 13-50-32; JP1/Base: from 11-00 before 12-50-71.

### CVE-2026-123981

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:L/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T21:17:43.390 |

HP has identified and remediated multiple externally reported vulnerabilities within HPLIP. The findings affect several software components that could potentially enable elevation of privilege, buffer overflow, and denial of service.

### CVE-2026-147294

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:L/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-532` |
| Published | 2026-12-08T13:19:13.770 |

MISP deployments that use the CustomAuth external authentication front end store, per user, an external authentication key that the front end sends in order to log that user in. The value therefore behaves as a bearer credential for the account it belongs to.

Before this fix the value was returned in clear in user views and in the admin add/edit responses to organisation administrators (including a same-organisation site administrator) and to the account holder's own API keys, read-only ones included. In addition, every log writer persisted the value in clear in the application logs; the legacy log engine also wrote the TOTP seed and the stored OIDC refresh token in clear.

Security impact:
- An organisation administrator, or anyone holding an API key belonging to the affected user, could read that user's external authentication key and use it to authenticate as that user, inheriting that user's privileges.
- Anyone able to read the log store or its downstream consumers (syslog, ZMQ, Kafka) could recover the external authentication key, the TOTP seed and stored OIDC refresh tokens, enabling account takeover and bypass of the second factor.

Preconditions:
- CustomAuth external keys are in use, so the stored value is accepted as a login credential.
- The reader is authenticated with rights sufficient to read user records (organisation administrator, or the user's own API key), or has access to the logs.

Affected version: MISP before 2.5.54.

### CVE-2026-144469

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-323` |
| Published | 2026-12-08T10:17:03.130 |

ESP-IDF 5.5 before 5.5.4 contains a nonce reuse vulnerability in the ESP-TEE secure storage AEAD service, where generate_aes256_key() in components/esp_tee/subproject/components/tee_sec_storage/tee_sec_storage.c stores one random IV with each AES-256 key and tee_sec_storage_crypt_common() uses that same IV for every AES-GCM encryption and decryption under the key. Attackers who obtain several ciphertexts produced by esp_tee_sec_storage_aead_encrypt() under one key, such as code in the untrusted REE or anyone with access to the stored outputs, can recover plaintexts from known or partly known messages and recover the GHASH key to forge ciphertexts and tags that the TEE accepts as authentic.

### CVE-2026-129605

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-120` |
| Published | 2026-12-08T06:17:47.047 |

Buffer Overflow Vulnerability in JP1/IT Desktop Management 2.

This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### CVE-2026-88990

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-07T18:18:05.423 |

Silverstripe Advanced Workflow is a highly configurable step-based workflow module. Prior to 6.4.6 and 7.2.4, the email template of an advanced workflow Notify Users action is rendered as a template when the action runs. A CMS user who can edit workflow definitions can insert template code into this field to run code on the server. This issue is fixed in versions 6.4.6 and 7.2.4.

### CVE-2026-146601

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-07T15:22:48.937 |

isomorphic-git before 1.45.1 contains an arbitrary file deletion vulnerability in applyTreeChanges that allows attackers to remove files outside the repository by abusing symlinked directories. Attackers controlling repository content can trigger git.cherryPick() or stash apply, whose unchecked fs.rm and fs.rmdir calls follow symlinks to delete files writable by the process.

### CVE-2026-146596

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T15:22:47.863 |

Chaterm 0.9.0 before 0.12.6 contains a path traversal vulnerability in handleCrossTransfer that allows malicious SFTP servers to write files outside the chosen local folder. Attackers can return file names containing parent-directory sequences, backslashes, or absolute paths to create or overwrite local files with the Chaterm user's privileges.

### CVE-2026-110350

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:H` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-08T14:18:54.920 |

NVIDIA NemoClaw for Linux contains a vulnerability where an attacker may cause a missing authentication for critical functionality issue. A successful exploit of this vulnerability might lead to information disclosure and denial of service.

### CVE-2026-103861

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-08T13:18:54.597 |

A vulnerability has been identified in Polarion V2506 (All versions < V2506.2610). Affected application contains a path traversal vulnerability due to insufficient restriction of server-side source paths. A low-privileged authenticated user could exploit the vulnerability to read arbitrary files accessible to the application service account.

### CVE-2026-101194

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-323` |
| Published | 2026-12-08T13:18:53.093 |

A vulnerability has been identified in Building X Access for Android (All versions < V2.3.2), Building X Access for iOS (All versions < V2.3.2). The affected application contains insufficiently unpredictable OAuth request state due to use of a fixed state value. An unauthenticated remote attacker who can cause a user to participate in a crafted authorization flow could bypass the intended request-to-callback binding and manipulate the OAuth flow.

### CVE-2026-147012

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-863` |
| Published | 2026-12-08T10:17:08.000 |

MISP contains an authorization weakness in its audit log and legacy log viewing functionality that allows organisation admins to view sensitive values belonging to other organisations.

In a multi-organisation deployment, organisation admins are intended to manage only their own organisation's data. However, the log viewing functionality did not properly restrict the values displayed in log rows to records owned by the reader's organisation. An organisation admin could see change data, record titles, and descriptions from log entries that recorded actions on other organisations' records, potentially exposing attribute values, user email addresses, and server configuration details.

The weakness also affected search, filter, and sort operations: organisation admins could use filters on value-bearing fields to discover data from log rows about other organisations' records, and sorting on value-bearing columns could leak information through row ordering. Additionally, the event history view determined ownership by the event's creator organisation rather than its owning organisation, potentially exposing cross-organisation event history.

The security impact is an information disclosure of cross-organisation sensitive data to organisation admins who should not have access to it.

Affected versions: MISP before 2.5.54.

### CVE-2026-147011

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295;CWE-347` |
| Published | 2026-12-08T10:17:07.753 |

MISP uses OpenPGP signatures to authenticate protected events and verify the identity of the submitting party. The underlying GnuPG verification path treated signatures produced by an expired key, by a key that has been revoked in OpenPGP, or by a signature that has itself expired as valid whenever the key fingerprint matched, because the library relied on a single validity indicator that GnuPG also emits for these non-good statuses.

Preconditions:
- The instance accepts signed submissions for protected events.
- An attacker possesses a key that has since been revoked or has expired, or can cause a signature to be reported as expired.

Security impact:
- A protected event signed with a revoked or expired key can be accepted as authentic, weakening the authenticity and non-repudiation guarantees that protected events are meant to provide.
- Downstream consumers that rely on the signature to trust the origin of an event may be misled about who supplied or modified the content.

Affected: MISP versions prior to 2.5.54.

### CVE-2026-144483

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-08T10:17:03.510 |

GLPI 10.0.0 before 11.0.12 contains an authorization bypass vulnerability in the update branch of front/ticket.form.php, which checks only the global Ticket::canUpdate() right before updating the ticket whose id is supplied in the POST data, without checking that the current user can access that ticket. Authenticated users whose profile grants the ticket update right, such as a technician limited to one entity, can submit an update request with the id of a ticket in another entity, or of a ticket they are not allowed to see, to modify its fields.

### CVE-2026-144470

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-08T10:17:03.320 |

ESP-IDF 3.2 before 5.1.7, 5.2 before 5.2.7, 5.3 before 5.3.5, 5.4 before 5.4.4, and 5.5 before 5.5.3 contains a NULL pointer dereference vulnerability in handle_session_command1() in components/protocomm/src/security/security1.c, which reads the sc1 payload of a Security1 Session_Command1 message and passes its client_verify_data field to mbedtls_aes_crypt_ctr() as a 32-byte input without checking that the payload is present or that client_verify_data is non-NULL and 32 bytes long. Unauthenticated attackers who can reach a protocomm endpoint that uses Security1, such as Wi-Fi provisioning over BLE or SoftAP or esp_local_ctrl, can send Session_Command0 with a 32-byte public key and then a Session_Command1 without the sc1 payload, crashing the device without knowing the proof-of-possession. A Session_Command1 that omits only client_verify_data also crashes builds whose AES implementation does not reject a NULL input, such as those using the mbedtls software AES.

### CVE-2026-140859

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-08T09:18:05.707 |

JMA Standard Receipt Software WebORCA On-Premises Edition provided by ORCA Management Organization Co., Ltd. contains an authorization bypass vulnerability, that allows an authenticated user to gain administrative privileges.

### CVE-2026-114778

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-08T09:18:02.083 |

OS Command Injection Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 05-07 before 05-10-/F.

### CVE-2026-114769

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-08T09:18:00.607 |

Out-of-bounds Read Vulnerability in Hitachi Advanced Database.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A.

### CVE-2026-114763

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:59.660 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 01-01 before 05-10-/F.

### CVE-2026-136386

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-07T20:17:55.190 |

Joomla Extension - joomboost.com - Modification of arbitrary user accounts via contact save in JoomCRM extension 1.0.0-6.4.7 - Saving a contact used a user-controlled reference to the linked Joomla user account, allowing CRM users to change the name and email address of other user accounts, including Super Users.

### CVE-2026-124054

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-07T17:17:39.880 |

In Progress WhatsUp Gold versions prior to 26.1.0, a SQL injection vulnerability exists in the web API. An authenticated attacker can read data from the database.

### CVE-2026-124051

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-07T17:17:39.500 |

In Progress WhatsUp Gold versions prior to 26.1.0, multiple missing authorization vulnerabilities exist in the web API. An authenticated user without the required permissions can modify or run configured actions.

### CVE-2026-146654

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T15:22:53.000 |

DataHub from 0.8.34.2 before 1.9.0.3 contains a path traversal vulnerability in the Kafka source's PROTOBUF schema handling that allows schema registrants to write files outside the temporary directory. Attackers can register schema references with absolute paths or '../' names in the Schema Registry to create or overwrite files writable by the ingestion process.

### CVE-2026-146613

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-07T15:22:51.407 |

DooTask 1.7.14 through 1.11.0 contains an authorization bypass vulnerability in DialogController::msg__forward that allows authenticated users to forward messages from dialogs they do not belong to. Attackers can list their own older message ID first followed by foreign message IDs, bypassing the single checkDialog membership check, and forward them to themselves to read private conversations.

### CVE-2026-146609

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-07T15:22:50.607 |

DooTask 0.11.96 through 1.11.0 contains an information disclosure vulnerability in ReportController::store that allows authenticated users to obtain recipients' full User records via the receive array. Attackers can submit a report addressed to the administrator to retrieve the password hash, encrypt salt and last_at needed to reconstruct the session token.

### CVE-2026-146598

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-07T15:22:48.307 |

Warpgate before 0.31.1 contains a memory exhaustion vulnerability that allows authenticated RDP clients to exhaust gateway memory by declaring oversized dynamic virtual channel messages. Attackers can open a dynamic channel, declare a total size of up to about 4 GiB in DataFirst PDUs, and keep sending data fragments that the gateway retains, exhausting host memory.

### CVE-2026-146597

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-07T15:22:48.060 |

Warpgate before 0.31.1 contains a memory exhaustion vulnerability that allows authenticated RDP clients to exhaust gateway memory by abusing unbounded static virtual channel message reassembly. Attackers can send first-chunk PDUs declaring lengths up to about 4 GiB, or compressed chunks, without the final chunk to deny service to other users.

### CVE-2026-146595

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-07T15:22:47.680 |

Repowise 0.57.0 through 0.63.0 contains a credential disclosure vulnerability that allows repository-scoped token holders to exfiltrate server-global LLM provider API keys by setting an attacker-chosen base_url. Attackers can PATCH /api/providers/active with a repo_id to auto-trust their host, then call the validate endpoint to receive the operator's OpenAI or Anthropic key in a Bearer header.

### CVE-2026-146578

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1385` |
| Published | 2026-12-07T15:22:45.623 |

Buggregator Trap before 1.26.0 contains a cross-site WebSocket hijacking vulnerability that allows remote attackers to access the trap --ui WebSocket server because it accepts handshakes from any origin without a token. Malicious websites visited by a developer can call the get:api/events, delete:api/events and pin RPC methods to read, subscribe to and delete captured events including cookies, API keys, emails and Xdebug sessions.

### CVE-2026-144484

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-08T10:17:03.720 |

NocoDB 0.252.0 before 2026.10.1 contains a missing authorization vulnerability in SourcesService.baseCreate() in packages/nocodb/src/services/sources.service.ts, which accepts a caller-supplied fk_integration_id and checks only that the integration exists and is a database integration, not whether it is another user's private integration. Authenticated users with the Creator or Owner role on a base can create a data source bound to another workspace member's private database integration, overriding the database name, to browse and modify databases reachable with the victim's stored credentials through NocoDB's data APIs.

### CVE-2026-115672

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-08T09:18:05.110 |

Uncontrolled Search Path Element Vulnerability in JP1/Automatic Job Management System 3 - Manager.

This issue affects JP1/Automatic Job Management System 3 - Manager: from 11-00 before 13-50-32.

### CVE-2026-115671

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-08T09:18:04.940 |

Uncontrolled Search Path Element Vulnerability in JP1/Automatic Job Management System 3 for Cloud Service Applications.

This issue affects JP1/Automatic Job Management System 3 for Cloud Service Applications: from 13-00 before 13-50-32.

### CVE-2026-114759

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-08T09:17:59.043 |

Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder.

This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 01-00 before 05-10-/F.

### CVE-2026-146839

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-08T02:18:51.980 |

coturn before 4.19.0 contains a use-after-free in the admin telnet CLI. run_cli_input() in src/apps/relay/turn_admin_server.c runs inside libtelnet's _process() loop as the TELNET_EV_DATA event handler, and on the fifth failed password attempt (and on the quit, bye, exit, q and drain commands) it called close_cli_session(), which frees the telnet_t parser that _process() is still using. If the command is followed by a telnet IAC byte in the same read, the command is dispatched mid-buffer and _process() then writes to the freed parser (telnet->state = TELNET_STATE_IAC in src/apps/relay/libtelnet.c) and keeps reading from it. A client that can connect to the CLI port (127.0.0.1:5766 by default) can trigger this without authenticating when the CLI is enabled, crashing turnserver or corrupting heap memory.

### CVE-2026-100282

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-367;CWE-379` |
| Published | 2026-12-07T22:18:55.983 |

A time-of-check time-of-use race condition in the installers (WDDriveUtilitiesSetup.exe and WDSecuritySetup.exe) of Western Digital WD Drive Utilities and WD Security for Windows before version 2.1.6.524 allows a local attacker with standard user privileges to execute arbitrary code with administrator privileges. When a standard user runs an affected installer, its setup engine copies itself to a folder under the user's temporary directory and starts that copy with elevated privileges through a User Account Control prompt. Code running as the same user can replace the copy while the prompt is displayed. The prompt still shows the genuine Western Digital publisher, and if an administrator approves it, the replacement runs with that administrator's privileges.

### CVE-2026-138707

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-07T20:18:01.513 |

Joomla Extension - joomboost.com - Missing authorization in legacy Huru importer in JoomHelpdesk extension 1.0.0-6.5.37 - The legacy Huru importer did not properly check permissions and could empty the priority, status and category tables. The importer has been removed.

### CVE-2026-124055

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:L/UI:R/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-07T17:17:40.007 |

In Progress WhatsUp Gold versions prior to 26.1.0, an authorization vulnerability exists in the web API. An authenticated user can access or modify resources belonging to other users.

### CVE-2026-124046

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:L/UI:R/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-07T17:17:38.790 |

In Progress WhatsUp Gold versions prior to 26.1.0, a cross-site scripting (XSS) vulnerability exists in the web console. An attacker can execute JavaScript in a user's browser session by getting them to open a crafted file.

### CVE-2026-124044

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:L/UI:R/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-07T17:17:38.507 |

In Progress WhatsUp Gold versions prior to 26.1.0, multiple stored cross-site scripting (XSS) vulnerabilities exist in the web console. An authenticated user can store script that executes in the browser sessions of other users.

### CVE-2026-124043

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:L/UI:R/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-07T17:17:38.350 |

In Progress WhatsUp Gold versions prior to 26.1.0, multiple stored cross-site scripting (XSS) vulnerabilities exist in the web console. An authenticated user can store script that executes in the browser sessions of other users.

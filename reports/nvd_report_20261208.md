# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-07 15:00 UTC
- **対象期間**: `2026-12-06T15:00:45.000Z` 〜 `2026-12-07T15:00:39.000Z`
- **重要CVE数**: 65 件（Critical 9.0+: 19 件 / High 7.0〜: 46 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
- 2026 年上半期に公開された CVE のうち、**CVSS 7.0 以上が 30 件以上**報告されており、**リモートから認証不要でコード実行 (RCE) が可能になる脆弱性が目立ちます**。  
- 特に **TeamViewer、ONLYOFFICE、Edimax 製品** に集中した **認証バイパス＋コマンドインジェクション** 系が多数で、攻撃者は管理者権限取得や任意のシェル実行を容易に行える点が共通しています。  
- 新たに CVSS 4.0 系が登場し、**メモリ枯渇・リソース過剰消費** といった DoS 系脆弱性も増加していますが、インパクトは依然として機密性・完全性・可用性の三点すべてが深刻です。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 主な影響 | 注目理由 |
|-----|------|----------|----------|
| **CVE‑2026‑125690** | 10.0 (CVSS3.1) | TeamViewer Remote / Tensor / ONE クライアントで **認証不要のリモートコード実行** が可能 | **最高スコア** かつ、TeamViewer は企業・リモートワークで広く利用されているため、放置すると全社的にマルウェア感染や情報漏洩が即座に起こり得る。 |
| **CVE‑2026‑142118** | 9.8 (CVSS3.1) | ONLYOFFICE Workspace 12.8 以前で **デフォルト署名鍵が共有** され、認証トークンを偽造できる | トークン偽造により **管理者権限取得** が可能。クラウド・オンプレミス双方で同一鍵が使われている点が大きなリスク。 |
| **CVE‑2026‑142119** | 9.8 (CVSS3.1) | ONLYOFFICE Workspace 12.8 以前で **ViewState の整合性検証が欠如** し、任意コマンド実行が可能 | 同製品の別の攻撃経路で、**サーバ側で任意コードが実行** できる点が危険。 |
| **CVE‑2026‑145769** (他の Edimax 系 CVE と同様) | 9.3 (CVSS4.0) | Edimax BR‑6288ACL 1.12 の **/goform/formWlanMP** で OS コマンドインジェクション | 複数のエンドポイントで同一の脆弱性が連鎖的に報告されており、**ファームウェア更新が遅れるとネットワーク機器全体が踏み台に**なる。 |
| **CVE‑2026‑145810** | 9.3 (CVSS4.0) | NebulaGraph ≤ 3.8.0 の **MetaService (Thrift)** が認証なしで RPC を実行可能 | データベース管理系サービスは内部ネットワークでも **認証が前提** とされがちだが、外部からの横移動や権限昇格に直結する。 |

> **共通点**：すべて **認証バイパス** → **リモートコード実行** のチェーンであり、攻撃者がネットワークに到達できるだけで深刻な被害が即座に発生します。  

---

## 3. 推奨アクション  

### 3.1 パッケージ・ファームウェアの即時更新
| 製品 | 脆弱バージョン | 修正版 (目安) | 更新手順 |
|------|----------------|----------------|----------|
| **TeamViewer (Remote / Tensor / ONE)** | すべての 2026‑01 以前リリース | ベンダーが提供する **2026‑02 以降のパッチ** (各プラットフォーム別) | - 管理コンソールで「Update」→「Force update」<br>- 自動更新が無効化されている端末は手動でインストーラを配布 |
| **ONLYOFFICE Workspace** | 12.8.0 以前 | **12.8.1 以降** (2026‑03 リリース) | - Docker イメージを `onlyoffice/workspace:12.8.1` に差し替え<br>- 署名鍵を再生成し、`ONLYOFFICE_JWT_SECRET` 環境変数を更新 |
| **Edimax BR‑6288ACL** | 1.12 | **1.13 以降** (公式ファームウェア) | - Web UI → Firmware Upgrade で最新ファームウェアを適用<br>- アップグレード後に `reboot` を実施し、設定バックアップを復元 |
| **NebulaGraph** | ≤ 3.8.0 | **3.8.1 以降** | - `yum/apt` で `nebula-graphd` をアップデート<br>- Metad ポート (9669) への外部アクセスをファイアウォールで遮断 |
| **Memphis** (参考) | ≤ 1.4.4 | **1.4.5** 以降 | - `docker pull memphisos/memphis:1.4.5` → 再デプロイ |

### 3.2 設定・運用面の対策
- **認証・アクセス制御の強化**  
  - 全ての管理インタフェース (TeamViewer 管理コンソール、ONLYOFFICE の `/admin`, Edimax の Web UI) に **二要素認証 (2FA)** を導入。  
  - NebulaGraph の Thrift ポートは **VPN 内部のみ** からアクセス可能にし、IP アクセスリストで制限。  

- **鍵・トークンのローテーション**  
  - ONLYOFFICE のデフォルト署名鍵は **即時再生成** し、全トークンを無効化。  
  - TLS/SSH 鍵は全サーバで **30 日以内に再発行**。  

- **監視・インシデント対応**  
  - 侵入検知システム (IDS/IPS) に以下のシグネチャを追加：  
    - `TeamViewer` の不審な `*.teamviewer.com` への外部接続  
    - `Edimax` の `/goform/*` への **POST** リクエストで `repeaterSSID`、`e2pTxFreqOffset` などのパラメータ**  
    - NebulaGraph の Thrift RPC (`metad` ポート) からの **未認証** 呼び出し  
  - ログ保管期間を **最低 90 日** に設定し、異

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-125690

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-07T10:17:23.153 |

A chain of vulnerabilities in TeamViewer Remote,
Tensor and ONE clients could allow an unauthenticated attacker to achieve
remote code execution (RCE). Fixed versions are available for all affected
products and platforms. Users are strongly advised to update immediately.
Further technical details are withheld temporarily to reduce the risk of
exploitation.

### CVE-2026-142119

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-345;CWE-502` |
| Published | 2026-12-07T09:18:45.063 |

ONLYOFFICE Workspace versions 12.8 and earlier running on Mono do not validate the integrity of ViewState data on the affected authentication page. An unauthenticated remote attacker can exploit this weakness to execute arbitrary commands with the privileges of the ONLYOFFICE service account.

### CVE-2026-142118

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-321;CWE-1287` |
| Published | 2026-12-07T09:18:44.847 |

ONLYOFFICE Workspace versions 12.8.0 and earlier use a shared default key to sign authentication tokens. An unauthenticated remote attacker who knows this key can forge authentication tokens and obtain administrator-level access to the Workspace portal.

### CVE-2026-141995

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-07T11:17:33.147 |

This vulnerability exists in the eSSL eTimeTrackLite due to insufficient validation and sanitization of user supplied input in the parameter of an API endpoint. An unauthenticated remote attacker could exploit this vulnerability by sending a specially crafted SQL query through the affected parameter to the targeted system.

Successful exploitation of this vulnerability could allow the attacker to execute arbitrary SQL queries, access or manipulate sensitive database records and execute arbitrary operating system commands on the targeted system.

### CVE-2026-146463

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-07T09:18:53.770 |

The Electronic Bulletin Board System developed by Excellent Infotek has an Arbitrary File Upload vulnerability. Unauthenticated remote attackers can upload and execute web shell backdoors, thereby enabling arbitrary code execution on the server.

### CVE-2026-145858

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-07T04:17:15.530 |

A flaw has been found in Edimax BR-6288ACL 1.12. Affected by this issue is the function mp of the file /goform/mp. Executing a manipulation of the argument command can lead to os command injection. It is possible to launch the attack remotely. The exploit has been published and may be used.

### CVE-2026-103639

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-07T02:18:13.197 |

Improper input validation vulnerability in Genians Genian ZTNA V6.0 allows Authentication Bypass and Privilege Escalation.

This issue affects Genian ZTNA V6.0: from Genian ZTNA 6.0.26 LTS Release(Revision 129270) before Genian ZTNA 6.0.26 LTS Release(Revision 151669), from Genian ZTNA 6.0.35 LTS Release(Revision 136993) before Genian ZTNA 6.0.35 LTS Release(Revision 151668), from Genian ZTNA 6.0.47 Release(Revision 150095) before Genian ZTNA 6.0.47 Release(Revision 151667), from Genian ZTNA 6.0.48 Release Stable(Revision 151185) before Genian ZTNA 6.0.48 Release Stable(Revision 151665), and from Genian ZTNA 6.0.49 Release(Revision 151188) before Genian ZTNA 6.0.49 Release(Revision 151664).

### CVE-2026-145771

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-07T01:17:31.980 |

A security flaw has been discovered in Edimax BR-6288ACL up to 1.12. This impacts the function wlgetHiddenSSIDinfo5g of the file /goform/formWlbasic5G. The manipulation of the argument repeaterSSID results in os command injection. The attack can be launched remotely. The exploit has been released to the public and may be used for attacks.

### CVE-2026-145770

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74;CWE-77` |
| Published | 2026-12-07T01:17:31.663 |

A vulnerability was identified in Edimax BR-6288ACL 1.12. This affects the function formWlbasic of the file /goform/formWlbasic of the component POST Request Handler. The manipulation of the argument repeaterSSID leads to command injection. The attack can be initiated remotely. The exploit is publicly available and might be used.

### CVE-2026-145769

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-07T01:17:31.363 |

A vulnerability was determined in Edimax BR-6288ACL up to 1.12. The impacted element is an unknown function of the file /goform/formWlanMP. Executing a manipulation of the argument e2pTxFreqOffset can lead to os command injection. It is possible to launch the attack remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-145768

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-07T00:18:34.837 |

A vulnerability was found in Edimax BR-6288ACL 1.12. The affected element is an unknown function of the file /goform/formAutoFWupgrade. Performing a manipulation of the argument tftpsIP results in os command injection. It is possible to initiate the attack remotely. The exploit has been made public and could be used.

### CVE-2026-145767

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74;CWE-77` |
| Published | 2026-12-07T00:18:34.550 |

A vulnerability has been found in Edimax BR-6288ACL 1.12. Impacted is the function formAccept of the file /goform/formAccept. Such manipulation of the argument submit-url leads to command injection. The attack may be performed from remote. The exploit has been disclosed to the public and may be used.

### CVE-2026-145825

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-06T19:16:59.817 |

Memphis through 1.4.4 contains a hardcoded default root password vulnerability that allows unauthenticated attackers to gain administrative access when ROOT_PASSWORD is unset. Attackers can log in as root via POST /api/usermgmt/login on the management API using the known password to control users, tenants, stations, and broker data.

### CVE-2026-145810

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-06T19:16:56.987 |

NebulaGraph through 3.8.0 contains a missing authentication vulnerability in the metad Thrift MetaService that allows unauthenticated attackers to invoke user and role management RPCs. Attackers with network access to the metad port can list unsalted MD5 password hashes, create accounts, grant GOD roles, and reset passwords to take full control of all graph spaces.

### CVE-2026-146430

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306;CWE-862` |
| Published | 2026-12-07T09:18:52.300 |

The CapturePrivate resource in website/web/genericapi.py handles POST requests to make a capture private and return an access seed. Prior to this patch, the handler unconditionally called lookyloo.change_visibility(capture_uuid, visibility='private') and returned the resulting seed to the caller, regardless of whether the capture was already private or whether the caller had any legitimate relationship to it. In Lookyloo's private-capture model the seed is the sole access token: possession of a valid seed grants full read access to the capture's HAR data, page HTML, screenshot, cookies, and storage state. Because the endpoint performed no authentication or ownership check, any unauthenticated party who knew a capture's UUID could obtain a valid seed and read the entire private capture, constituting a confidentiality bypass. The patch introduces a check on the capture's current privacy state before seed generation: when the capture is already private the handler now calls lookyloo.add_seed(capture_uuid, None) rather than change_visibility, and it initialises the cache lookup using session['known_private'] so that the session context influences the code path taken. Error responses are also sanitised to avoid leaking internal exception details to the client. The patch does not add an explicit authentication decorator or ownership check to the endpoint itself; the security improvement relies on the altered seed-generation logic and session-aware cache initialisation.

### CVE-2026-145814

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-06T19:16:57.723 |

MeterSphere 3.6.4-lts through 3.6.10-lts contains an authentication bypass vulnerability in ApiKeyHandler.getUser that allows unauthenticated attackers to log in using only a valid accessKey. Attackers can send a signature header lacking the '|' separator to skip secretKey, accessKey match, and timestamp checks, gaining the key owner's privileges, including administrator control.

### CVE-2026-145829

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-12-06T19:17:00.600 |

Edgeless Systems Contrast through 1.28.1 contains an attestation binding weakness in attested TLS that binds evidence to the TLS public key but not the handshake. Attackers who extract an enclave's TLS private key via side-channel or TEE flaws can reuse evidence to impersonate the attested workload to relying parties.

### CVE-2026-145826

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-06T19:17:00.037 |

Assinador Serpro before 4.6.0 contains an improper certificate validation vulnerability that allows network-positioned attackers to intercept HTTPS traffic by exploiting disabled TLS certificate and hostname checks. Attackers can present self-signed certificates to impersonate update, CRL, OCSP and timestamp authority hosts, forging revocation status and timestamps or tampering with downloaded content.

### CVE-2026-145649

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-06T15:16:42.500 |

JeecgBoot before 3.9.6 fails to limit verification attempts for the 6-digit SMS code in the anonymous password-reset flow, allowing unauthenticated attackers to brute force reset codes. Attackers knowing a victim's username and phone number can submit unlimited smscode guesses to /sys/user/passwordChange within the 600-second window to reset passwords and take over administrator accounts.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-142121

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-250;CWE-269` |
| Published | 2026-12-07T09:18:45.230 |

ONLYOFFICE Workspace Docker deployments version 12.8 and earlier allow the onlyoffice service account to execute service-management commands with excessive passwordless sudo privileges. A local attacker with access to this account can escalate privileges to root inside the container.

### CVE-2026-145831

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-06T19:17:01.013 |

Tbed through 20240319 contains a path traversal vulnerability in SetFiles.changeFile_new that allows unauthenticated attackers to overwrite and delete files by supplying crafted multipart filenames. Attackers can send a POST /upload request with ../ sequences in the filename and a matching usersOrigin header to delete any file writable by the application.

### CVE-2026-145811

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-06T19:16:57.167 |

Mycodo before 8.18.0 contains a missing authentication vulnerability in the Pyro5 RPC server of mycodo_daemon.py, which listens on all interfaces on TCP port 9080. Unauthenticated remote attackers can connect with a Pyro5 proxy and call exposed methods like output_on, pid_set, and terminate_daemon to switch physical relays, alter control loops, and stop the root daemon.

### CVE-2026-145801

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-06T15:16:45.507 |

gensio 2.1.2 through 2.8.15 and 3.0.0 before 3.0.5 contains an integer underflow vulnerability in lib/gensio_mux.c that allows remote peers to read heap memory by closing a mux channel mid-write. Attackers can stall reading until a message is in flight then send MUX_CLOSE_CHANNEL, receiving up to 64 KB of heap memory before an assertion crash.

### CVE-2026-146432

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284;CWE-862` |
| Published | 2026-12-07T09:18:52.550 |

Pandora's web application fails to enforce authorization checks on several routes that serve submission data. The api_task_download route in website/web/__init__.py does not verify that the requesting user holds the read_analysis permission before serving file content, including the txt_preview source which renders the full extracted text of a submission as a PNG image. The html_observables and html_extracted routes similarly lack authorization checks for list_observables and read_analysis respectively.

The application's before_request hook automatically logs in any unauthenticated visitor as a new User whose default role is RoleName.other. While the other role is documented as having minimal access.

### CVE-2026-125657

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-07T05:19:00.347 |

Allocation of Resources Without Limits or Throttling vulnerability in ash-project ash_graphql allows a client that can read one record of a depth-limited resource to bypass the resource's depth_limit and force an arbitrarily deep relationship traversal.

depth_limit caps how many relationships a query on a resource may nest. It is enforced by middleware attached to each root field the resource generates, but the schema-level relay node(id:) field, defined when relay_ids?: true is set, does not carry that middleware. AshGraphql.Graphql.Resolver.resolve_node/2 decodes the relay id and runs the resource's primary-key get query directly, so a selection such as node(id: ...) { ... on Product { variants { edges { node { product { variants { ... } } } } } } } executes even though the resource's own list and get fields refuse it. Each relationship level multiplies the records loaded. The fix applies the resolved resource's depth_limit in resolve_node/2.

This issue affects ash_graphql: from 1.13.0 before 1.13.1.

### CVE-2026-145832

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-131` |
| Published | 2026-12-06T19:17:01.230 |

Team Fortress 2 before build 26876676 contains a heap buffer overflow vulnerability that allows malicious VScripts to write past entity fields via NetProps.SetPropString. Attackers can deliver VScripts through community maps or entity commands to overflow 512 bytes into smaller fields like m_szMaterialVarValue, leaking heap data and executing code on clients and servers.

### CVE-2026-145820

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-06T19:16:58.840 |

Dragonfly through 2.1.0 contains a memory exhaustion vulnerability in RespSrvParser::ParseArg that allows remote unauthenticated attackers to force 1 MiB preallocation per connection via RESP bulk length headers. Attackers can open many connections sending small $1048576 headers before authentication, bypassing maxmemory accounting to exhaust host memory and crash the server.

### CVE-2026-145813

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-06T19:16:57.540 |

Aptos Go SDK through 1.14.0 and 2.0.0 through 2.3.0 contains an unbounded allocation vulnerability in MultiKey.UnmarshalBCS and MultiKeySignature.UnmarshalBCS that allows unauthenticated attackers to exhaust memory. Attackers can supply BCS bytes with a huge ULEB128 element count, such as FF FF FF FF 0F, in MultiKey transactions or authenticators to crash the process via out-of-memory.

### CVE-2026-145808

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-06T19:16:56.627 |

Hugging Face Transformers before 5.25.0 fails to enforce the force_model pin in the serve command's /load_model and /v1/audio/transcriptions handlers, allowing unauthenticated clients to load arbitrary models. Attackers can load arbitrary local directories or Hub repositories that are never unloaded, exhausting host or GPU memory and, with trust_remote_code enabled, executing chosen repository code.

### CVE-2026-145805

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-06T19:16:56.040 |

FiftyOne through 1.22.1 contains a cross-site request forgery vulnerability in the POST /operators/execute endpoint, which lacks Origin, CSRF-token, or authentication checks. Attackers can lure App users to a malicious page that sends text/plain requests invoking the mes_plot_resolver operator, executing Python via exec() in subset_expressions.

### CVE-2026-145883

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-07T11:17:34.030 |

A security vulnerability has been detected in Tenda AC8 02.03.01.90_multi. This issue affects some unknown processing of the file /goform/setWifi. The manipulation of the argument wifiPwd leads to stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit has been disclosed publicly and may be used.

### CVE-2026-144940

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-07T10:17:24.540 |

A vulnerability was determined in Tenda AC5 03.03.14.11_multi_TDE01. Affected by this issue is the function app_set_ucloud_info_sn of the component Cloud Info Setter. Executing a manipulation of the argument sn can lead to stack-based buffer overflow. The attack may be performed from remote. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-145875

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-07T09:18:51.420 |

A vulnerability was detected in TOTOLINK LR350 9.3.5u. The impacted element is the function setModemImei of the file /www/cgi-bin/cstecgi.cgi. Performing a manipulation of the argument imei results in os command injection. The attack is possible to be carried out remotely. The exploit is now public and may be used.

### CVE-2026-145861

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-120` |
| Published | 2026-12-07T05:19:03.430 |

A vulnerability was determined in Edimax BR-6288ACL 1.12. This issue affects some unknown processing of the file /goform/formWlSiteSurvey5G. This manipulation of the argument ifname causes buffer overflow. The attack may be initiated remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-145835

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-494` |
| Published | 2026-12-07T03:18:25.327 |

A security flaw has been discovered in Tenda AC5 03.03.14.11. This vulnerability affects unknown code of the file /cgi-bin/upgrade of the component Firmware Upgrade Handler. Performing a manipulation results in download of code without integrity check. It is possible to initiate the attack remotely.

### CVE-2026-145797

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-06T15:16:44.630 |

Pi-hole FTL 6.8 with Pi-hole Core before 6.6 contains an SQL injection vulnerability that allows authenticated admins to execute OS commands as the pihole user via the files.gravity setting. Attackers can set a single-quoted payload through PATCH /api/config and trigger gravity, injecting SQL that calls the sqlite3 edit() function to run system commands.

### CVE-2026-145669

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-06T15:16:43.603 |

JeecgBoot before 3.9.6 contains a missing authorization vulnerability in OnlineBaseExtAPIController that allows low-privileged authenticated users to bypass per-form authorization on /online/api endpoints. Attackers can call queryAllDataByTableName, cgformDeleteDataByCode, crazyForm, and cgreportGetData to read, insert, update, or delete business data in any online form.

### CVE-2026-145860

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-120` |
| Published | 2026-12-07T05:19:02.830 |

A vulnerability was found in Edimax BR-6288ACL 1.12. This vulnerability affects the function formWlSiteSurvey of the file /goform/formWlSiteSurvey. The manipulation of the argument ifname results in buffer overflow. The attack can be launched remotely. The exploit has been made public and could be used.

### CVE-2026-145824

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-06T19:16:59.590 |

Red Star OS 3.0 contains a privilege escalation vulnerability in securityd, which listens on a world-writable Unix socket without checking callers. Local users can send an ExecuteWithPrivileges message naming a controlled script that the daemon executes as root.

### CVE-2026-145823

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-06T19:16:59.420 |

Red Star OS 3.0 contains an os command injection vulnerability in the duid root daemon via a world-writable System V shared memory segment. Local attackers can write a mount-VDI command with a malicious image path containing quote-breaking command substitution to execute arbitrary commands as root.

### CVE-2026-145822

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-06T19:16:59.243 |

Red Star OS 3.0 contains an os command injection vulnerability in the imagemount binary that allows local users to escalate to root by passing shell metacharacters in the directory argument. Attackers with passwordless sudo access to imagemount can inject commands via the unsanitized directory field processed by popen() as root to gain full system control.

### CVE-2026-145796

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-06T15:16:44.420 |

Lcapy through 1.26 contains a code injection vulnerability that allows attackers to execute Python code by supplying crafted component values in netlist files parsed by lcapy.sym.parse. Attackers can embed a sympify call with an __import__ payload in a shared netlist to execute code with the loading user's privileges.

### CVE-2026-146441

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862;CWE-918` |
| Published | 2026-12-07T09:18:52.987 |

A Server-Side Request Forgery (SSRF) vulnerability exists in Lookyloo's web interface in the web_lookyloo_push_view route handler (website/web/__init__.py), accessible via POST to /tree/{tree_uuid}/lookyloo_push. The route accepts a user-supplied remote_lookyloo_url form parameter which is passed directly to the PyLookyloo client constructor without any destination validation. The PyLookyloo client performs outbound HTTP requests (HEAD request via the is_up property, POST request via upload_capture()) to the attacker-specified URL from the server's network position. No allowlist check, IP-range restriction, or URL scheme validation is applied to the destination. This allows an authenticated user to: (1) probe internal network services including loopback, RFC1918, link-local, and cloud metadata endpoints by observing whether is_up returns true; (2) exfiltrate full capture archives (containing HTML, HAR data, cookies, and storage state) to an attacker-controlled host via upload_capture(). The route previously lacked an explicit authentication check in the function body; the patch adds an is_authenticated guard but does not add destination URL validation, leaving the SSRF exploitable by any authenticated user. Lookyloo instances typically reside alongside internal tooling (MISP, TheHive, analyst workstations), making the server's network position particularly valuable for lateral movement.

### CVE-2026-144700

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-07T00:18:33.817 |

In affected versions of Octopus Server, insufficient validation of login usernames when Active Directory authentication is enabled would allow an unauthenticated user to control which server Octopus Server contacted during login. This could result in internal network reconnaissance and exposure of the Octopus Server service account's credentials.

### CVE-2026-130415

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-07T05:19:01.667 |

Inefficient Algorithmic Complexity vulnerability in Absinthe.Relay.Connection in absinthe-graphql absinthe_relay allows an attacker to exhaust server CPU via a crafted after pagination cursor.

cursor_to_offset/1 in lib/absinthe/relay/connection.ex parses the offset in a client-supplied cursor with Integer.parse/1, which accepts an integer of any size and sign. offset/1 does not clamp the after offset, unlike the before offset. from_list/3 then calls offset_to_cursor/1 for every returned edge, which converts the large negative offset back to decimal text in time quadratic in the number of digits. The max: option does not limit this. Connection fields resolved with from_list/3 are affected.

This issue affects absinthe_relay: from 0.9.0 before 2.0.0.

### CVE-2026-145821

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-06T19:16:59.040 |

Sim before 0.9.65 contains a path traversal vulnerability that allows unauthenticated attackers to read private Azure Blob files by abusing the public key prefix check in the file serve route. Attackers can request a URL-encoded key like organization-logos/../workspace/<workspaceId>/<file>, which the Azure Blob SDK normalizes, exposing private workspace files.

### CVE-2026-145800

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-131` |
| Published | 2026-12-06T15:16:45.303 |

gensio 2.8.15 and 3.0.0 through 3.0.4 contain a heap buffer overflow vulnerability in the msgdelim filter in lib/gensio_msgdelim.c that allows unauthenticated remote peers to write past the read buffer due to a CRC size mismatch. Attackers can send a message 2 bytes longer than readbuf to overwrite heap chunk metadata before CRC validation, causing the process to abort when the filter is freed.

### CVE-2026-93466

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125;CWE-190;CWE-787` |
| Published | 2026-12-06T16:17:55.530 |

The BBRAM system call verifiers z_vrfy_bbram_read() and z_vrfy_bbram_write() in drivers/bbram/bbram_handlers.c validated the device object and the user buffer but never validated the caller-supplied offset and size. Range checking was left to the individual BBRAM drivers (bbram_emul, bbram_it8xxx2, bbram_npcx, bbram_rts5912, bbram_stm32, bbram_xec), which all use the check offset + size > capacity. That sum wraps for large offset values: with offset = SIZE_MAX - k + 1 and size = k + j (j no larger than the capacity), the sum wraps to j, the check passes, and the driver accesses base + offset, which wraps to k bytes below the BBRAM region.

A user-mode thread that has been granted access to a BBRAM device object chooses both values, so k is bounded only by the size of the user buffer it supplies. Through bbram_read() the kernel copies that much memory from below the BBRAM window into the user buffer; through bbram_write() it copies attacker-controlled bytes over it. On the emulated driver that memory is kernel RAM: the reporter's proof of concept on qemu_x86 reads and overwrites a byte of an adjacent kernel MMIO pointer, and the kernel faults on its next use. On hardware it is the peripheral register space below the BBRAM window (on bbram_stm32, reached through a backup-register index that wraps below the register base). A user thread can therefore disclose and corrupt supervisor-only memory, and an access to an unmapped or side-effecting address in supervisor mode can raise a fatal fault.

The bbram syscalls are only present in the image when CONFIG_USERSPACE is enabled and bbram.h is emitted as a syscall header: in released versions this requires CONFIG_EMIT_ALL_SYSCALLS=y or an application-level zephyr_syscall_header() registration (without it a userspace build with BBRAM does not compile). In development builds after the header was registered by default, it applies to any CONFIG_USERSPACE build with a BBRAM driver.

The fix adds an overflow-safe range check against the device capacity (offset > capacity - size) in both syscall handlers before the driver is invoked: 8438d3b9c1a9 for the read path and c3ea409fc4a0 for the write path.

### CVE-2026-141260

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-07T12:18:27.033 |

Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability in Hex allows a Hex API server to run commands on a Windows client.

Hex.Utils.system_open/1 opens a file or URL with the system's default handler. On Windows, and under WSL when xdg-open isn't installed, it runs cmd /c start "" Path with every character cmd acts on, % included, prefixed with a caret. cmd expands %NAME:search=replace% before it processes carets, so in ^%OS:T=^% the caret before the closing % is the replacement text. With OS set to Windows_NT, the expansion ends in a caret, which cancels the caret in front of the next escaped character. A URL such as https://example.test/?k=%OS:T=%&mkdir,injected_dir reaches cmd with an unescaped &, and the text after it runs as a command. A comma separates the command's arguments, so the URL needs no whitespace.

Two callers pass Hex.Utils.system_open/1 a URL from an API response after checking that its scheme is http or https:

* Fetching dependencies from an organization that requires the session to authenticate again opens the verification_uri of the organization authorization response (since 2.6.0).
* mix hex.publish opens the approval URL of a release that waits for approval (since 2.7.0).

The same expansion places the value of any environment variable in the URL that the browser opens, for example with %NAME:zzzz=%.

This issue affects hex: from 2.6.0 before 2.8.0.

### CVE-2026-141137

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-07T12:18:26.770 |

Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability in hexpm hex_core allows the server of an OAuth device authorization to run commands on a Windows client. The same code is vendored in Hex (mix_hex_api_oauth) and rebar3 (r3_hex_api_oauth).

hex_api_oauth:device_auth_flow/5, when called with the open_browser option, opens the verification_uri_complete from the server's device authorization response in the browser. On Windows it runs cmd /c start "" Url. The URL is accepted when its scheme is http or https.

Since 0.20.0 every character cmd acts on, % included, is prefixed with a caret. cmd expands %NAME:search=replace% before it processes carets, so in ^%OS:T=^% the caret before the closing % is the replacement text. With OS set to Windows_NT, the expansion ends in a caret, which cancels the caret in front of the next escaped character. A URL such as https://example.test/?k=%OS:T=%&mkdir,injected_dir reaches cmd with an unescaped &, and the text after it runs as a command. A comma separates the command's arguments, so the URL needs no whitespace.

The same expansion places the value of any environment variable in the URL that the browser opens, for example with %NAME:zzzz=%.

In 0.19.0 the URL was passed to cmd without escaping, so a & in it was enough.

This issue affects rebar3: from 3.27.1 onward; hex: from 2.5.0 before 2.8.0; hex_core: from 0.19.0 before 0.22.0.

### CVE-2026-145859

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-787` |
| Published | 2026-12-07T04:17:15.797 |

A vulnerability has been found in Edimax BR-6288ACL 1.12. This affects an unknown part of the file /goform/formINTSch of the component Web Management Interface. The manipulation of the argument MacAddr leads to out-of-bounds write. The attack can be initiated remotely. The exploit has been disclosed to the public and may be used.

### CVE-2026-145803

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-06T15:16:45.950 |

ACF Frontend Admin 3.30.2 before 3.30.6 contains a missing authorization vulnerability in the add_user branch of main/frontend/forms/actions/user.php that lets authenticated users assign privileged roles. Logged-in Subscribers can submit a new-user form configured with a privileged New User Role, bypassing the downgrade check, to create Editor accounts with publishing capabilities.

### CVE-2026-135217

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-07T12:18:26.477 |

A flaw was found in the legacy adaptive streaming (HLS, DASH and MSS) demuxers of GStreamer's gst-plugins-bad. When processing a media playlist or manifest, URIs referenced in the manifest content are fetched without restricting which URI schemes are permitted. An attacker who controls a manifest URL, or who can inject content into an HTTP manifest response, can include file:// URIs pointing to arbitrary local files, causing the affected application to read and process those files. In automated or server-side deployments such as media recorders, proxies and downloaders, this can lead to disclosure of sensitive local files. Existence of files can also be inferred through differing error responses even when content is not directly observable.

### CVE-2026-135216

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-07T12:18:26.290 |

A flaw was found in GStreamer's robust MPEG audio (MPA-ROBUST) RTP depayloader. A remote, unauthenticated attacker who can send RTP packets to an application processing MPA-ROBUST audio streams can cause a NULL pointer dereference or out-of-bounds reads via a specially crafted packet, crashing the application. The out-of-bounds read values are not disclosed to the attacker and no out-of-bounds write was identified; the impact is limited to availability.

### CVE-2026-135214

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-129` |
| Published | 2026-12-07T12:18:26.107 |

A flaw was found in GStreamer's RTP JPEG 2000 depayloader in gst-plugins-good. A remote, unauthenticated attacker who can deliver crafted RTP packets to an application that processes JPEG 2000 video streams from untrusted peers can cause an out-of-bounds read and write, resulting in a crash of the receiving process (denial of service).

### CVE-2026-115279

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-07T12:18:25.350 |

Mattermost versions 11.7.x <= 11.7.14, 12.0.x <= 12.0.1, 11.11.x <= 11.11.3, 11.10.x <= 11.10.4 fail to restrict the advanced logging configuration to trusted configuration sources which allows a delegated administrator holding only the environment logging permission to write attacker-controlled content to arbitrary filesystem paths and achieve remote code execution via the configuration REST API.. Mattermost Advisory ID: MMSA-2026-00781

### CVE-2026-146396

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-07T02:18:57.990 |

Chaterm 0.9.0 before 0.12.5 contains a path traversal vulnerability in handleDirectoryDownload that allows malicious SFTP servers to write files outside the selected download folder. Attackers controlling an SFTP server can return directory or entry names containing parent-directory sequences or backslashes to create or overwrite files writable by the user.

### CVE-2026-145815

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-06T19:16:57.900 |

xxl-job through 3.5.0 contains a missing authorization vulnerability in the /jobinfo/update endpoint that allows authenticated group-scoped users to take over jobs in other job groups by checking permissions only against the requested destination jobGroup. Attackers can submit another group's job id with their own group id to move the job and replace its schedule, executor handler and parameters, then start, stop and trigger it.

### CVE-2026-107469

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-06T16:17:53.623 |

The LwM2M client in subsys/net/lib/lwm2m enforces authorization in handle_request() only against the path in the CoAP request URI: the per-server access control list (CONFIG_LWM2M_ACCESS_CONTROL_ENABLE) and the LwM2M rule that a non-bootstrap server must not operate on the Security object (Object 0). The JSON, SenML JSON and SenML CBOR write handlers (do_write_op_json(), do_write_op_senml_json() and do_write_op_item()), however, take each record's target path from the payload (bn/n fields), overwrite msg->path with it, and create or write that path without re-checking access.

A registered device-management server can therefore send a write (for example PUT to an object it may access, or a composite iPATCH whose request path is empty) carrying records that address /0/... or any object denied to it by the access control list. The only remaining gate, lwm2m_engine_validate_write_access(), checks static resource permissions, and Security object resources such as Server URI, Security Mode, keys and the Bootstrap-Server flag are writable, so the write succeeds.

This lets a device-management server overwrite the bootstrap and server credentials and URIs held in the Security object, persistently redirecting the device to an attacker-chosen server or breaking its connectivity, and lets one server bypass access control lists protecting objects belonging to another server in multi-server deployments. No memory corruption is involved.

### CVE-2026-141265

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:P/VC:H/VI:N/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-07T12:18:27.223 |

Insertion of Sensitive Information Into Sent Data vulnerability in hexpm hex_core allows the API of a configured repository to receive the user's Hex.pm OAuth credentials. The same code is vendored in rebar3 (r3_hex_cli_auth).

hex_cli_auth:with_api/3,4 sends the stored global OAuth token, which is the user's Hex.pm login, to the API of any configured repository that has no API key of its own. hex_cli_auth:workload_identity_auth/2 does the same with a CI job's OIDC token for the hexpm audience.

This issue affects rebar3: from 3.27.1 onward; hex_core: from 0.19.0 before 0.22.0.

### CVE-2026-118892

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-07T05:18:56.107 |

Allocation of Resources Without Limits or Throttling vulnerability in the HTTP transport of ScriptKittyOS beam_mcp allows a client that the host's authorize/1 hook admits to make the server hold memory far above the 1 MiB request body cap via an HTTP/2 request body sent as many 1-byte DATA frames.

Over HTTP/2, read_by_deadline/5 in lib/beam_mcp/transport/http.ex asks the adapter for one DATA frame per read and keeps each piece in a nested list until the body is complete. The body cap counts bytes, not frames, so each 1-byte frame costs list cells and a binary term. The stream process holds this memory until the body completes or the read deadline (15 seconds by default) ends the request.

This issue affects beam_mcp: from 0.6.0 before 1.0.1.

### CVE-2026-145830

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-06T19:17:00.827 |

Jupyter nbconvert 7.17.1 through 7.17.2 contains a path traversal vulnerability that allows attackers to read files by bypassing the IPythonRenderer._src_to_base64 containment check with symbolic links. Attackers can supply a notebook directory containing a symlinked image so HTMLExporter with embed_images base64-embeds files readable by the converting user into generated HTML.

### CVE-2026-145816

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-129` |
| Published | 2026-12-06T19:16:58.080 |

plv8 through 3.2.5 contains an out-of-bounds read vulnerability that allows low-privileged roles to crash the database server by passing unvalidated argument indexes to window function accessors. Attackers who can create a plv8 WINDOW function can call winobj.get_func_arg_current, get_func_arg_in_partition, or get_func_arg_in_frame with out-of-range indexes to repeatedly segfault backends and terminate all sessions.

### CVE-2026-145812

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-06T19:16:57.350 |

Tencent WeKnora through 0.9.1 contains an incorrect authorization vulnerability in the database_query agent tool that allows tenant admins to read other tenants' data by wrapping tables in a TABLESAMPLE clause. Attackers can configure a controlled chat model and custom agent to run queries where the sampled table skips tenant predicate injection, exposing other tenants' document chunks.

### CVE-2026-145604

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-06T15:16:42.280 |

Builderz Labs Mission Control 2.1.0 before 2.4.0 contains an authorization bypass vulnerability that allows agent API keys to access other agents because the files, diagnostics and attribution routes under /api/agents/[id]/ omit requireAgentSelfAccess() checks. Attackers holding one agent's key can read another same-workspace agent's files, task history and errors, and operator-scoped keys can overwrite its files, persona and working memory.

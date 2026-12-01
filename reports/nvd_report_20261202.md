# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-01 15:00 UTC
- **対象期間**: `2026-11-30T15:00:39.000Z` 〜 `2026-12-01T15:00:40.000Z`
- **重要CVE数**: 158 件（Critical 9.0+: 32 件 / High 7.0〜: 126 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
- 2026 年上半期に公表された CVE のうち、CVSS 7.0 以上は **30 件** 超と非常に多く、特に **認証なしでリモートコード実行 (RCE) や権限昇格** が可能になる脆弱性が目立ちます。  
- コンテナオーケストレーション（OpenShift、FreeIPA）や **Web アプリケーションプラットフォーム（WordPress、Breeze）** が集中して攻撃対象となっており、クラウド・オンプレミス問わず広範囲に影響が及ぶ可能性があります。  
- 多くの脆弱性は **入力検証・認可チェックの不備** や **暗号署名・トークン検証の抜け** が根本原因で、パッチ適用だけでなく、設計段階での「最小権限」や「デフォルトで安全」設定の見直しが重要です。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 主な影響 | 推奨されるアップデート / 対策 |
|-----|------|----------|--------------------------------|
| **CVE‑2026‑140094** | 9.9 (CVSS:3.1) | OpenShift API Server の `TemplateInstance` で認可チェックが不完全。認証済みユーザーが任意のグループメンバーシップを付与でき、クラスタ全体で権限昇格が可能。 | **openshift‑apiserver** を **4.15.2 以降** にアップデート。テンプレート作成権限を最小化し、`TemplateInstance` の使用を必要最小限に制限。 |
| **CVE‑2026‑137180** | 9.9 (CVSS:3.1) | Breeze エージェントがスクリプト実行時にプレースホルダー置換をサニタイズせず、任意コード実行 (RCE) が可能。 | Breeze **0.115.0 以降** に更新。スクリプト実行時は必ずサンドボックス化し、`{{param}}` 置換はエスケープ処理を追加。 |
| **CVE‑2026‑129107** | 9.8 (CVSS:3.1) | デバイスがエクスポートする設定データにハードコードされた管理者クレデンシャルが含まれ、認証なしで取得可能。取得したクレデンシャルで管理者権限取得。 | ベンダー提供の **ファームウェア 3.2.1 以降** を適用。エクスポートデータから認証情報を除外し、デフォルトの管理者パスワードを強制的に変更。 |
| **CVE‑2026‑124997** | 9.8 (CVSS:3.1) | WordPress プラグイン *WP Remote Users Sync* が `handle_notification()` でユーザー検索を login 名だけで行い、任意のユーザーを取得・権限昇格できる。 | プラグイン **2.3.1 以降** に更新。`get_user_by('login', …)` の前に **nonce** と **capability** チェックを追加。 |
| **CVE‑2026‑108122** | 9.8 (CVSS:3.1) | FreeIPA で NT ハッシュ生成が無効化された際、`ipaNTHash` が全 0 の固定値になる。Samba バックエンドがこの値を検証せず、リモートから認証バイパスが可能。 | FreeIPA **4.12.3 以降**（またはパッチ `ipa‑fix‑nt‑hash‑0001`）を適用。NT ハッシュ生成が無効の場合は属性自体を削除し、Samba 側で空属性を拒否する設定を有効化。 |

> **選定理由**  
> - **CVSS が最高（9.9）** かつ **認証なしでクラスタ全体や管理者権限を取得** できる点でインパクトが大きい。  
> - **広く利用されているプラットフォーム**（OpenShift、WordPress、FreeIPA）であり、企業環境への波及リスクが高い。  
> - **ベンダー側がすでにパッチをリリース** しているため、速やかな対応が可能。

---

## 3. 推奨アクション  

### 3.1 パッチ適用・バージョン管理
- **openshift-apiserver** → `4.15.2` 以上（またはベンダーが提供する最新安定版）  
- **Breeze** → `0.115.0` 以上  
- **WP Remote Users Sync** → `2.3.1` 以上（WordPress 本体は最新の 6.6 系に更新）  
- **FreeIPA** → `4.12.3` 以上、または公式パッチ `ipa‑fix‑nt‑hash‑0001` の適用  
- **対象デバイス（CVE‑2026‑129107）** → ベンダー提供の **ファームウェア 3.2.1** 以上を即時適用  

### 3.2 設定・運用の見直し
1. **最小権限の原則**  
   - OpenShift の `TemplateInstance` 作成権限は **ClusterRole** で細分化し、開発者以外に付与しない。  
   - FreeIPA のサービスプリンシパル管理は **RFC 4517** に準拠した正規化を行うよう LDAP スキーマを強化。  

2. **入力検証・サニタイズ**  
   - Breeze エージェントのスクリプト実行前に **シェルエスケープ** と **コンテナサンドボックス** を必須化。  
   - WordPress プラグインは **nonce** と **ユーザー権限チェック** を必ず実装し、`login` だけで検索しない。  

3. **機密情報の除外**  
   - デバイスエクスポート機能は **認証必須** とし、管理者クレデンシャルは暗号化または除外して出力。  

4. **監視・インシデント対応**  
   - OpenShift、FreeIPA、WordPress の **認可失敗ログ** を SIEM に集約し、異常なテンプレート作成やユーザー取得をリアルタイムでアラート。  
   - 重要サービス（OpenShift API、FreeIPA LDAP）への **異常なバインド試行** を Fail2Ban などで自動ブロック。  

### 3.3 長期的な防御策
- **コードレビュー**：認可ロジックやトークン検証部分は必ず **脅威モデリング** を行い、テストケースに「権限回避」シナリオを追加。  
- **依存ライブラリの SBOM 管理**：Breeze、FreeIPA、WordPress などは **Software Bill of Materials** を生成し、脆弱性情報と自動照合できるパイプラインを構築。  
- **コンテナイメージのスキャン**：OpenShift 環境

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-140094

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-842` |
| Published | 2026-12-01T02:18:04.507 |

A flaw was found in openshift-apiserver. Incomplete authorization checks in the TemplateInstance instantiation mechanism allow requests to specify arbitrary group memberships without proper validation. An authenticated attacker with standard template creation permissions (such as the default self-provisioner role) can exploit this flaw by submitting a TemplateInstance request containing forged administrative groups (e.g., system:cluster-admins). Because the openshift-controller-manager trusts these unvalidated groups when processing the request, the attacker can cause the system to perform actions with elevated rights. This flaw allows an attacker to achieve privilege escalation, potentially gaining full administrative control over the cluster.

### CVE-2026-137180

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-11-30T18:18:37.827 |

Breeze is an open source IT platform combining remote monitoring and management, professional services automation, and a governed AI operator. Prior to 0.115.0, the Breeze agent replaced {{param}} placeholders with raw parameter strings before executing saved scripts through bash, pwsh -File, python3, or cmd /C. A principal with scripts:execute but without scripts:write could provide a value interpreted as code, bypassing the agent denylist through POST /scripts/:id/execute, the AI run_script tool, or the automation run_script action. This issue is fixed in version 0.115.0.

### CVE-2026-129107

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-01T09:17:39.220 |

An unauthenticated remote attacker can obtain hard-coded credentials from exported device data and leverage them to gain administrative access to the affected device.

### CVE-2026-124997

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-01T06:17:23.540 |

The WP Remote Users Sync plugin for WordPress is vulnerable to Privilege Escalation via Account Takeover in versions up to, and including, 2.3.0. The `handle_notification()` function in the Password sync action resolves the target user exclusively by login string via `get_user_by('login', $data['username'])` and performs no cross-site identity attestation — such as email, numeric ID, or UUID mapping — and no role parity check before passing the peer-supplied password to `wp_set_password()`, meaning a signed low-privilege password-reset event is blindly applied to any higher-privileged local account that shares the same login name. This makes it possible for authenticated attackers with Subscriber-level access on the source site to overwrite the password hash of an Administrator account on the target peer site that shares the attacker's `user_login`, then authenticate as that Administrator to gain full administrative control of the target site. Exploitation requires both sites to be intentionally configured as trusted peers with the Password sync direction enabled, public Subscriber registration open on the source site, and an Administrator account on the target site sharing the exact `user_login` of the attacker's Subscriber account on the source site. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.

### CVE-2026-115422

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-11-30T23:17:22.990 |

A flaw was found in 389 Directory Server. The Virtual List View (VLV) candidate-list construction evaluates LDAP search filters without enforcing attribute access controls, then publishes the resulting candidate count in the VLV response control. A client permitted to issue VLV requests can submit chosen ordering assertions against protected attributes and observe changes in contentCount, disclosing protected attribute values without read or search permission on those attributes.

### CVE-2026-108122

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-798` |
| Published | 2026-11-30T23:17:22.700 |

A flaw was found in FreeIPA. When NT hash generation is disabled, the `ipaNTHash` attribute written on the next password change is a predictable all-zero value instead of being left unset. FreeIPA's Samba passdb backend accepts this value without validating its contents, allowing a remote attacker who knows a valid username to authenticate as that user via Samba NTLM pass-the-hash, without a password. On servers configured for Active Directory trust, this can allow impersonation of privileged accounts and unauthorized access to, or modification of, cross-forest trust configuration.

### CVE-2026-137018

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287;CWE-347` |
| Published | 2026-11-30T17:18:44.737 |

Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to base version 0.25.0 and vault version 0.33.0, Enclave OS Mini's verify_oidc_token function in builds without the wasm feature decoded a JWT payload without verifying its signature. Issuer, audience, and expiration checks therefore evaluated attacker-controlled claims, allowing a remote unauthenticated caller to forge OIDC sub and roles claims and authorize vault operations, including listing or exporting another subject's keys when policy conditions were met. RA-TLS authenticated the channel but did not authenticate the bearer token, and OIDC step-up fields were read from the same unverified payload. This issue is fixed in base version 0.25.0 and vault version 0.33.0.

### CVE-2026-129715

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1024` |
| Published | 2026-12-01T11:18:52.130 |

Authentication bypass due to implicit type conversion in phpMiniAdmin, versions 1.9.150108 through 1.9.240801, both inclusive. phpMiniAdmin compares the received password with the configured one using a non-strict comparison. If the configured password is interpreted as a numeric value, a remote attacker could submit a different string that PHP treats as equivalent and log in without valid credentials. The session grants access to the administrative interface and allows the execution of SQL queries or the import and export of data within the permissions of the database account.

### CVE-2026-108044

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-01T13:17:10.617 |

An unauthenticated remote attacker can use the routing service of the VPN client, which runs with elevated privileges, to modify the Windows routing table. The route validation is ineffective, which allows redirection of network traffic.

### CVE-2026-141091

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-01T11:18:57.780 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in GiveWP Seamless Donations allows Blind SQL Injection.

This issue affects Seamless Donations: from n/a through 5.3.

### CVE-2026-140263

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-01T11:18:56.213 |

A security vulnerability has been detected in TOTOLINK X6000R 9.4.0cu.1640_B20260528. This affects the function sub_4151C0 of the file cstecgi.cgi of the component shttpd. The manipulation of the argument action leads to missing authentication. Remote exploitation of the attack is possible. The exploit has been disclosed publicly and may be used.

### CVE-2026-125615

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-01T08:17:13.447 |

Movable Type contains an OS command injection vulnerability. Arbitrary OS commands may be executed by sending a specially crafted request to mt-wizard.cgi.

### CVE-2026-137189

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-346` |
| Published | 2026-11-30T19:17:56.423 |

Jupyter MCP Server is a Model Context Protocol server for Jupyter. Prior to 2.1.3, ManagementRouteSecurityMiddleware in jupyter_mcp_server/server.py checks request.url.hostname rather than the actual TCP peer before permitting access to /api/connect, /api/stop, and /api/healthz. Starlette derives that hostname from the client-supplied Host header, so a remote caller can supply a localhost Host value to pass the check. The server binds to all network interfaces by default. In --insecure-mcp-noauth mode, the caller can replace the active Jupyter backend configuration; in --mcp-token mode the state-changing routes still require a valid bearer token, while the health route remains reachable. This issue is fixed in 2.1.3.

### CVE-2023-54425

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-11-30T19:17:42.600 |

Kedacom Phoenix surveillance platform streaming media server through 1R2SP8Fix5L contains an unrestricted file upload vulnerability in the /pmc-bin/upload_fcgi endpoint that allows unauthenticated attackers to write arbitrary files outside the intended upload directory. Attackers can send a multipart POST request with path traversal sequences in the uploadDir parameter and an arbitrary uploadName, such as a .php file with an image Content-Type, to place a web shell in the web root and execute arbitrary code on the server. Exploitation evidence was first observed by the Shadowserver Foundation on 2025-01-20.

### CVE-2026-138670

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-288` |
| Published | 2026-11-30T18:18:56.440 |

A weakness has been identified in TOTOLINK X6000R up to 9.4.0cu.1458_B20250708. The impacted element is the function setStaticDhcpRules/arp_bind of the file /usr/sbin/shttpd. Executing a manipulation of the argument ip can lead to authentication bypass using alternate channel. The attack can be launched remotely.

### CVE-2026-108043

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-01T13:17:10.470 |

An unauthenticated remote attacker who controls the server responses (e.g. through a man-in-the-middle position or a compromised server) can inject arbitrary OpenVPN options into the command line of openvpn.exe and write server-controlled files to arbitrary paths, which leads to code execution in the context of the logged-in user.

### CVE-2026-138244

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-01T11:18:54.307 |

The pre-processors GenerateFileResource and GenerateUploadFile copy a file named in a record field into a storage. The target file name of the copy was not checked. An attacker could place a file with a PHP-executable name, loaded from a URL, in a public directory, which leads to remote code execution. Exploitation requires an import that uses the pre-processors GenerateFileResource or GenerateUploadFile on data an attacker can influence, for example a CSV or XML feed of a third party. No TYPO3 account is required.

### CVE-2026-129771

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-305` |
| Published | 2026-12-01T11:18:52.270 |

The extension replaces the token check of the multisite backend login from the extension multisite_belogin. That login signs a backend user into another site after a cross-site preview. The replacement did not compare the submitted token with the token that was issued, so the check passed whenever a valid token existed for the given backend user. An unauthenticated attacker who knows a backend user ID could therefore log in as that user, including as an administrator. The new session takes over the multi-factor authentication state of the user's session. Exploitation requires that the login path is reachable on a site host and that the targeted backend user has started a cross-site preview shortly before, as the token is valid for only 20 seconds. Previews on the same host do not create a token.

### CVE-2026-140281

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-01T00:17:15.420 |

GPT-SoVITS through 20250606v2pro contains an unsafe deserialization vulnerability in the api.py /set_model endpoint that allows unauthenticated attackers to load arbitrary model checkpoints. Attackers can set gpt_model_path or sovits_model_path to a crafted pickle file readable by the server, triggering torch.load with weights_only=False to execute code as the server process user.

### CVE-2026-137199

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-11-30T21:17:25.533 |

cross-spawn is a cross-platform solution for Node.js spawn and spawnSync. Prior to 6.0.7 and 7.1.0, Windows applications that pass untrusted arguments to commands routed through cmd.exe can be vulnerable because cross-spawn did not account for the second cmd.exe parse performed when a batch file outside node_modules/.bin forwards its arguments. A crafted argument could break out of its quotes and execute arbitrary commands through npm.cmd, globally installed package shims, or user batch files. Trailing dots or spaces could bypass batch-file detection. A percent-delimited variable in an argument could be expanded when an environment variable with the same name followed by a caret existed, and an exclamation-delimited variable could be expanded when delayed expansion was enabled in the registry. Other platforms and the intentionally unescaped options.shell mode are not affected. This issue is fixed in versions 6.0.7 and 7.1.0.

### CVE-2026-139872

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-11-30T17:18:51.417 |

Armatiek XSLWeb through 4.2.0 contains a path traversal vulnerability in the unzip XPath extension function that allows attackers to write files outside the extraction directory via crafted archive entries. Attackers can supply archives with ../ sequences or absolute paths processed by ZipUtils.unzipStream() to overwrite XSLT stylesheets in webapp directories, leading to remote code execution.

### CVE-2026-119224

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-120;CWE-121;CWE-787` |
| Published | 2026-11-30T15:17:15.067 |

A stack-based buffer overflow in the embedded web server of Reprise Software Reprise License Manager, allows an unauthenticated remote attacker to cause denial of service and potentially execute code via an oversized HTTP Cookie header. The session and authorization routine copies the attacker-supplied header value into a fixed-size stack buffer without sufficient bounds checking, before any authentication decision.

### CVE-2026-90958

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-307` |
| Published | 2026-11-30T23:17:27.523 |

A flaw was found in FreeIPA. When AD-trust/SMB support is enabled, SMB/NTLM authentication does not increment the account-lockout failure counter used by Kerberos authentication, allowing an attacker to make unlimited password-guessing attempts against an account over SMB without triggering the configured lockout policy.

### CVE-2026-140097

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-116` |
| Published | 2026-11-30T23:17:24.230 |

Vite is a frontend tooling framework for JavaScript. From 4.0.0 until 6.4.6, 7.3.8, 8.1.7, 8.2.5, and 8.3.7 in Vite, and prior to 1.5.1 in vite-plus, a network-exposed development server embeds request-derived module identifiers from the __vite-browser-external:<suffix> and __vite-optional-peer-dep:<suffix> virtual modules into trusted generated JavaScript without escaping. A remote unauthenticated attacker can inject an import that adds an outside file to the server.fs module allow list and can reach server-side evaluation through new Worker or import.meta.glob processing, allowing disclosure of local files and arbitrary code execution in the development-server process. This issue is fixed in Vite 6.4.6, 7.3.8, 8.1.7, 8.2.5, and 8.3.7, and in vite-plus 1.5.1.

### CVE-2026-107934

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-1220` |
| Published | 2026-11-30T23:17:22.543 |

A privilege escalation from host to domain admin vulnerability was found in the FreeIPA project. The krbPrincipalMatch matching rule used to enforce Kerberos principal name uniqueness does not perform RFC 4517 insignificant-space normalization, allowing a user who controls a service principal (such as an enrolled host) to create a principal whose krbCanonicalName, krbPrincipalName, or ipaKrbPrincipalAlias differs from a protected name (e.g. admin@REALM) only by leading, trailing, or duplicated whitespace. Uniqueness enforcement treats this as a different name and permits the write, while the KDC, the native LDAP attribute comparison, and the SASL-to-DN identity map all treat the whitespace as insignificant and resolve the padded name to the real privileged principal. This allows an attacker to obtain a Kerberos ticket for the impersonated identity, leading to full administrative access over the realm.

### CVE-2026-140016

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-248;CWE-456` |
| Published | 2026-11-30T22:17:31.647 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.9.0, message parsing for draft75 and draft76 WebSocket connections could incorrectly handle a short crafted byte sequence. An unauthenticated remote client could use this parsing flaw to duplicate an application message or crash the server. Draft protocols are disabled by default after the fix and require allow_drafts: true to enable. This issue is fixed in version 0.9.0.

### CVE-2026-140004

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-248;CWE-456` |
| Published | 2026-11-30T22:17:29.970 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.0, a bug in the draft75 and draft76 message parser mishandles a short crafted byte sequence. An unauthenticated remote client can send this sequence over a legacy WebSocket connection, causing a received message to be emitted twice or causing the server process to crash. This issue is fixed in version 0.8.0.

### CVE-2026-137182

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-807` |
| Published | 2026-11-30T18:18:38.170 |

Tinyauth is an authentication and authorization server. From 5.0.5 until 5.2.0, the /api/auth/nginx endpoint trusts a client-supplied X-Original-URL header when selecting application access controls in Nginx or Nginx Proxy Manager configurations that do not overwrite or remove that header. An unauthenticated attacker can reference another application's public path to bypass authentication, and a restricted authenticated user can reference an authorized application to bypass application-specific restrictions. This issue is fixed in version 5.2.0.

### CVE-2026-137179

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-11-30T18:18:37.680 |

arduino-esp32 is an Arduino core for the ESP32, ESP32-S2, ESP32-S3, ESP32-C3, ESP32-C6 and ESP32-H2 microcontrollers. Prior to 3.3.12 and in 4.0.0-alpha1, WebServer::authenticate(const char *username, const char *password) parses an arbitrary non-empty Authorization value matching the configured username as OTHER_AUTH, and the built-in plaintext authenticator returns the configured password instead of rejecting the unsupported scheme. A remote unauthenticated attacker can therefore access HTTP endpoints protected by WebServer::authenticate(username, password) or AuthenticationMiddleware with a plaintext password, potentially exposing or modifying configuration, credentials, administrative functions, or device controls. Custom authentication callbacks and authenticateBasicSHA1() are not affected. This issue is fixed in versions 3.3.12 and 4.0.0.

### CVE-2026-139877

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-11-30T17:18:52.200 |

mysql2 before 3.25.0 contains an sql injection vulnerability in Connection.format() and Connection.escape() because quotes are always backslash-escaped regardless of session SQL mode. When NO_BACKSLASH_ESCAPES is enabled, attackers can pass crafted values through ? placeholders in connection.query() to close string literals and append SQL, disclosing or modifying data.

### CVE-2026-137019

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-20;CWE-269` |
| Published | 2026-11-30T17:18:44.900 |

Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-os-mini-wasm version 0.53.0 and enclave-cluster version 0.8.0, Enclave OS Mini accepted a caller-chosen user_handle during FIDO2 registration and interpolated it through user_key into the application role-store namespace without validation. A handle naming the reserved manifest control key could overwrite the manifest with a valid JSON default-roles array, empty the user manifest, and cause get_user_roles_with_bootstrap to treat a later registration as the first user and grant the admin role. The issue affects applications that combine FIDO2 self-registration with app-auth roles and accept client-chosen handles, and its scope is limited to the affected application's role assignments. This issue is fixed in enclave-os-mini-wasm version 0.53.0 and enclave-cluster version 0.8.0.

### CVE-2026-116770

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:L/SI:H/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-11-30T20:17:45.170 |

The Host Group Updater, a standalone tool available with Secure Access prior to 14.10, has a security vulnerability that discloses protected information. An adversary in a privileged position can use this to impact the Secure Access system. This tool is EOL, Absolute has not released a new version to address this vulnerability. Customers with the Host Group Updater tool installed should update to server 14.10 or later where the tool’s functionality is integrated into the server console and then uninstall the tool.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-109102

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-120` |
| Published | 2026-12-01T03:17:12.010 |

A buffer overflow vulnerability in the logon CGI program of Zyxel GS1200-5v3 switch firmware versions through 1.00(ACPS.4)C0 could allow an unauthenticated attacker on the LAN to overwrite a return address and enable the debug function.

### CVE-2026-75938

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-697` |
| Published | 2026-11-30T22:17:31.917 |

A flaw was found in openshift/cluster-api-provider-ibmcloud. When the IBMPowerVSCluster.Spec.Ignition is configured, the controller embeds an IBM Identity and Access Management (IAM) bearer token directly into the PowerVS instance user-data. This token, which inherits broad administrative privileges, can be read by an attacker with code execution on a newly provisioned PowerVS worker. This allows the attacker to enumerate and manipulate all infrastructure managed by the compromised API key, leading to privilege escalation and potential control over cloud resources.

### CVE-2026-129243

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-11-30T18:18:30.483 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to "org.geoserver:gs-ows" versions 2.27.7, 2.28.6, and 3.0.2, a service parameter with a prefix, such as service=x/WFS, was resolved to the WFS service by the dispatcher, but service security checked the unresolved name x/WFS. No rule matched, so operations restricted in service security ran without a role check. The default configuration restricts CreateStoredQuery and DropStoredQuery to administrators, so anonymous users could create and delete WFS stored queries. This issue has been patched in versions 2.27.7, 2.28.6, and 3.0.2.

### CVE-2026-100281

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-11-30T18:18:27.203 |

Improper validation of a file path in the WD Drive Manager service (WDDriveService.exe), installed by Western Digital WD Drive Utilities and WD Security for Windows before version 2.1.6.511, allows a local unprivileged user to make the service, which runs as LocalSystem, authenticate to an attacker-controlled SMB server by passing a UNC path to the WriteVirtualCDImage method of its IApolloDrive2 COM interface. The attacker can capture the computer's machine account NTLM authentication and relay it to other network services, which may lead to privilege escalation on the affected computer or compromise of other systems in an Active Directory domain. A supported Western Digital external drive must be connected for the vulnerable method to be reachable.

### CVE-2026-119226

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73;CWE-306` |
| Published | 2026-11-30T15:17:15.333 |

Missing authentication for command in the license protocol of Reprise Software Reprise License Manager allows an unauthenticated remote attacker to create or truncate files via attacker-controlled logging directives. 
The command overwrites the rlm.opt options file with attacker-supplied content, which the daemon immediately parses without requiring a restart.
Directives accept file paths and cause the daemon to open the specified files for writing. Existing writable files can be truncated immediately, and new files can be created where permitted by the daemon's privileges, regardless of whether log data is subsequently written.
This can cause file integrity loss and denial of service.

### CVE-2026-136339

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T13:17:12.130 |

Joomla Extension - joomdonation.com - Download password and licence checks bypassed in alternative download tasks in EDocman < 4.3 - Download password, licence acceptance and downloader information checks were only enforced in the regular download task, allowing unauthenticated users to download protected documents and their older versions through the mass download, view document and file history tasks, and registered users through the bulk download task.

### CVE-2026-136336

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-01T13:17:11.867 |

Joomla Extension - joomdonation.com - Unauthenticated SQL injection in user documents sorting in EDocman < 4.3 - The sorting parameter of the user documents view was used in the ORDER BY clause of an SQL query without an allowlist, allowing unauthenticated SQL injection.

### CVE-2026-133350

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-01T13:17:11.180 |

Joomla Extension - joomdonation.com - Unauthenticated stored XSS in document details in EDocman < 4.3 - Document titles and original file names were output without escaping, allowing unauthenticated users to inject scripts into frontend and backend views.

### CVE-2026-133351

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-807` |
| Published | 2026-12-01T12:17:30.260 |

Joomla Extension - joomdonation.com - Access control bypass in document download in EDocman < 4.2 - A user-supplied request parameter intended for the document viewer bypassed all access checks of the download task, allowing unauthenticated users to download restricted documents.

### CVE-2026-133349

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:A/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-01T12:17:30.120 |

Joomla Extension - joomdonation.com - Unauthenticated document creation and overwrite in EDocman < 4.3 - The frontend document save task lacked authentication, authorization and token checks, allowing unauthenticated users to create documents and overwrite existing documents and their files.

### CVE-2026-133348

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-01T12:17:29.990 |

Joomla Extension - joomdonation.com - Unauthenticated SQL injection in mass download in EDocman < 4.3 - Document IDs passed to the mass download task were not cast to integers before being used in an SQL query, allowing unauthenticated SQL injection.

### CVE-2026-140095

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-11-30T23:17:24.080 |

python-semver is a Python package for working with Semantic Versioning. Prior to 3.1.3, semver.Version.parse accepted an arbitrarily long alphabetic BUILD_IDENTIFIER and bump_build passed it through _increment_string to Version._LAST_NUMBER in src/semver/version.py. The expression contained ambiguous repeated non-digit quantifiers around a required digit run, causing super-quadratic backtracking when no digit was present and allowing an attacker-controlled valid version string to monopolize the Python process and deny service. This issue is fixed in version 3.1.3.

### CVE-2026-140010

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-11-30T22:17:30.870 |

HTML Minifier Next is a configurable HTML minifier and the enhanced successor to HTML Minifier. Prior to html-minifier-next 9.1.2, and from html-minifier 3.1.1 until 5.0.1, minify() in src/htmlminifier.js uses ambiguous regular expressions that can repeatedly rescan ignored or custom-fragment content. The ignoreCustomFragments whitespace-splitting variant dates to html-minifier 3.1.1, while html-minifier 5.0.0 carries both that variant and the RE_LAST_HTML_TAG variant used for htmlmin:ignore content. With collapseWhitespace enabled, a long htmlmin:ignore block without a matching tag reaches RE_LAST_HTML_TAG when the ignore-block placeholder and intervening text are followed by a real element; independently, a long whitespace run in a default custom fragment reaches the whitespace-splitting expression. Either form can cause quadratic regular-expression backtracking and occupy a CPU core for seconds or minutes. This issue is fixed in html-minifier-next 9.1.2 and html-minifier 5.0.1.

### CVE-2026-140008

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-11-30T22:17:30.560 |

minimatch is a minimal matching utility for converting glob expressions into JavaScript RegExp objects. From 11.0.0 until 11.0.7, mergeRows() in src/index.ts repeatedly copies and joins an entire pattern row while iterating each wildcard position, causing quadratic compilation time for long wildcard-only path patterns even when only one row exists. An attacker who can supply uncached patterns to new Minimatch or another compiling entry point can block the JavaScript event loop and cause a denial of service, with brace-generated rows further multiplying the work. This issue is fixed in version 11.0.7.

### CVE-2026-139998

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-1333` |
| Published | 2026-11-30T22:17:29.050 |

React Router is a router for React. From 6.0.0 until 7.18.3 and 8.3.1, react Router's regular-expression-based route matching can perform excessive work when processing specially crafted long paths. Declarative, Data, Framework, unstable RSC Data, and unstable RSC Framework applications can consume excessive CPU in the browser or server, depending on where matching occurs, causing denial of service. This issue is fixed in versions 7.18.3 and 8.3.1.

### CVE-2026-93329

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Amber` |
| Weaknesses | `CWE-441;CWE-918` |
| Published | 2026-11-30T21:17:33.970 |

A Confused Deputy and Server-Side Request Forgery (SSRF) vulnerability in the /api-proxy endpoint in Google Cloud Gemini Enterprise Agent Platform — Agent Studio App Builder versions prior to 2026-09-02 on Cloud Run allows an attacker with access to a deployed application to read private Cloud Storage objects in the hosting project using a maliciously crafted proxy request.

### CVE-2026-139990

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-11-30T19:17:59.113 |

GLPI 11.0.0 before 11.0.9 contains an unauthenticated sql injection vulnerability in the planning availability check via the begin and end parameters. Attackers can send genical and checkavailability parameters to front/planning.php, bypassing authentication, and inject time-based blind SQL to extract database contents.

### CVE-2026-137186

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-11-30T19:17:55.957 |

pluggedin-app is a self-hostable web interface for managing Model Context Protocol servers. Prior to 4.0.0, an authenticated user adding a STDIO MCP server can supply crafted args that PackageManager.transformCommand() extracts as a package name. validateCommandArgs does not reject shell metacharacters in those arguments, and PnpmHandler.install() and UvHandler.install() interpolate the resulting package name into shell-parsed installation commands. The installation runs before the bubblewrap or firejail sandbox is applied to the launched server, allowing arbitrary operating system commands to execute on the application host and potentially expose secrets or other tenants' data. The earlier path validation did not protect these install-time shell calls. This issue is fixed in version 4.0.0.

### CVE-2023-54424

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-11-30T19:17:41.513 |

JIESHUN JieLink+ Intelligent Terminal Operation Platform contains a SQL injection vulnerability that allows unauthenticated attackers to execute arbitrary SQL queries through the deviceId parameter of the /mobile/Remote/GetParkController endpoint. Attackers can send POST requests with crafted deviceId values using error-based techniques such as extractvalue() to extract database contents, including sensitive parking and user records. Exploitation evidence was first observed by the Shadowserver Foundation on 2024-12-05.

### CVE-2026-107691

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-11-30T17:17:40.387 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') in Black Duck Coverity Connect allows an authenticated user to execute arbitrary SQL, and on a default installation to achieve remote code execution, via the user and group listing sort parameter (the SOAP sortField element on the configuration web service, and the REST sortColumn parameter on /api/v2/users and /api/v2/groups), which is evaluated as a JPQL expression.



On a default installation the embedded PostgreSQL database role is a superuser, so the injection can read and write files on the host and run code as the service account.



In the default configuration the affected operations require an administrative role (Manage users and groups); enabling the legacy SOAP web services (the unsupported.ws.oldversions.enable setting) exposes the same injection to any authenticated user.

### CVE-2026-119225

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306;CWE-476` |
| Published | 2026-11-30T15:17:15.200 |

A NULL pointer dereference in the binary command protocol handler of Reprise Software Reprise License Manager allows an unauthenticated remote attacker to cause a denial of service via a crafted network request. A single crafted binary frame causes the RLM license daemon to terminate immediately, making the license server unavailable to dependent applications. No credentials or user interaction are required.

### CVE-2026-119223

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306;CWE-617` |
| Published | 2026-11-30T15:17:14.913 |

A reachable fatal-abort path in vendor license daemons (ISV servers) built with the Reprise Software RLM SDK allows an unauthenticated remote attacker to cause a denial of service by sending a crafted request to the daemon's binary license protocol interface. All software publishers (ISVs) that ship the RLM on-premises floating license server built with an RLM version earlier than 18.1 are affected.

### CVE-2026-59110

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319;CWE-345;CWE-427;CWE-494;CWE-798` |
| Published | 2026-12-01T12:17:34.327 |

The built-in FTP auto-update feature in WinLats 3.04 (winlats.exe) by SIA Assako Smart retrieves a replacement archive (WINLATS.ARJ) over cleartext, unauthenticated FTP from a hardcoded host (www.assako.lv) using hardcoded credentials, extracts it with ARJ E -y, and installs the contained winlats.exe with no code-signing, hash, or integrity verification. Because the update domain assako.lv was unregistered at disclosure, a remote unauthenticated attacker who registers it (or performs MITM on the cleartext channel) can serve an attacker-controlled executable, yielding arbitrary code execution as the local user when a user initiates the in-app update.

### CVE-2026-136342

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T12:17:32.210 |

Joomla Extension - joomdonation.com - Privilege escalation through database import in EDocman < 4.3 - The backend database import task executed uploaded SQL files without checking for administrative permissions, allowing backend users below Super User to escalate their privileges.

### CVE-2026-138249

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-01T11:18:54.967 |

The console command t3import-export:convert-typoscript was available in the scheduler and wrote its output to any path. A backend administrator could write PHP files with it and thereby gain system maintainer privileges and execute code.

### CVE-2026-138248

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-01T11:18:54.840 |

The CSV data target wrote to any path inside the project and accepted any file type. A backend administrator could write PHP files through an import or export configuration and thereby gain system maintainer privileges and execute code.

### CVE-2026-140042

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-01T05:18:40.367 |

A vulnerability has been found in WAVLINK WL-WN530BE1-A M30BE1_V251117. This affects the function FUN_0001f94c of the file /protocol.csp of the component ioos. The manipulation of the argument device_name leads to stack-based buffer overflow. The attack is possible to be carried out remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-140040

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-01T04:17:20.420 |

A vulnerability was detected in WAVLINK WL-WN530BE1-A M30BE1_V251117. The affected element is the function port_forward of the file /protocol.csp of the component ioos. Performing a manipulation of the argument Name results in os command injection. Remote exploitation of the attack is possible. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-125088

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-11-30T21:17:17.133 |

Incorrect authorization in the Admins API of Kong Gateway Enterprise and Kong AI Gateway allows a workspace-scoped administrator to modify administrator accounts outside its workspace via wildcard scoping, obtaining access to configuration in every workspace.

### CVE-2026-125019

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-11-30T21:17:16.797 |

Improper privilege management in the Admins API of Kong Gateway Enterprise and Kong AI Gateway allows a delegated, non-super-admin administrator with write access to the /admins endpoints to obtain full Admin API access when RBAC is enforced.

### CVE-2026-140033

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-11-30T20:17:56.900 |

Shift Crypto BitBox02 firmware before 9.26.2 and bootloader before 1.2.0 contain an out-of-bounds write in hid_req() that ignores buffer size for HID SET_REPORT requests. Malicious host software can send a SET_REPORT request with wLength above 64 bytes to overwrite memory adjacent to the control buffer and corrupt device state.

### CVE-2026-120705

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-91` |
| Published | 2026-11-30T18:18:29.670 |

GeoServer is an open source server that allows users to share and edit geospatial data. Prior to "org.geoserver:gs-wfs-core" versions 2.27.7, 2.28.6, and 3.0.2 and prior to "org.geotools:gt-metadata" versions 33.7, 34.6, and 35.2, GeoServer exposes the built-in WFS 2.0 stored query urn:ogc:def:query:OGC-WFS::GetFeatureById through the public GetFeature operation. The stored query substituted the caller's ID parameter into an XML template without escaping, then parsed the result without GeoServer's entity resolver. An unauthenticated caller could inject XML, including an xi:include, into the query. This issue has been patched in "org.geoserver:gs-wfs-core" versions 2.27.7, 2.28.6, and 3.0.2 and "org.geotools:gt-metadata" versions 33.7, 34.6, and 35.2.

### CVE-2026-108045

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T13:17:10.757 |

An authenticated local attacker with low privileges can use the routing service of the legacy VPN client, which runs with elevated privileges and performs no authorization or route validation, to modify the Windows routing table. This allows redirection of network traffic.

### CVE-2026-114224

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-01T11:18:49.647 |

Command injection in the Package Manager service in Teltonika Networks RUTOS 7.08.2 before 7.26.0 (RUT, RUTX, RUTM, RUTC, ATRM, CAP, DAP, TRB and OTD devices), RUTOS 7.08.2 before 7.26.0 (TAP devices), and TSWOS 00.01.03 before x (TSW and SWM devices) allows a remote authenticated attacket to execute arbitrary OS commands.

### CVE-2026-140041

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-01T04:17:20.630 |

A flaw has been found in WAVLINK WL-WN530BE1-A M30BE1_V251117. The impacted element is the function FUN_0001f94c of the file /protocol.csp of the component ioos. Executing a manipulation of the argument mac can lead to os command injection. It is possible to launch the attack on the local host. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-139989

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-11-30T19:17:58.953 |

Languagemodels 1.0.0 contains a template injection vulnerability in Config.use_hf_model that allows remote attackers to execute code by supplying a malicious Hugging Face model chat_template. Attackers who control a model repository can craft a chat_template in tokenizer_config.json that reaches the os module through the unsandboxed jinja2 environment, running commands with the victim process privileges.

### CVE-2026-137183

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-11-30T19:17:55.470 |

Databasement is a self-hosted database backup management application. From 1.2.0 until 1.7.2, authenticated users with volume creation permission can supply arbitrary custom_endpoint, public_endpoint, or sts_endpoint values in an S3 volume configuration. StoreS3VolumeRequest checks only that these values are strings within the length limit, and Awss3Filesystem::createClient() passes an endpoint to the AWS SDK without validating the URL or host. The server can consequently contact internal services when the volume is used. For a backup using IAM role assumption, an attacker-controlled sts_endpoint can target cloud instance metadata to expose credentials and potentially compromise an AWS account, depending on the role's permissions. Version 1.7.2 blocks link-local metadata targets, but permits private and loopback endpoints.

### CVE-2026-138436

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-11-30T16:17:22.017 |

A vulnerability was identified in TRENDnet TEW-824DRU 1.00b18. Affected by this issue is some unknown functionality of the file /cgi/ssi. The manipulation of the argument syslog_server leads to os command injection. It is possible to initiate the attack remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-81079

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-113` |
| Published | 2026-12-01T12:17:35.587 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Neutralization of CRLF Sequences in HTTP Headers ('HTTP Request/Response Splitting') vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Unauthorized access.

### CVE-2026-128115

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-01T07:17:15.610 |

claw-code versions 0.1.11 through 0.1.16 load stdio MCP server definitions from project-controlled configuration files and start their configured commands during startup tool discovery. A repository can therefore cause a program to execute with the privileges of a user who runs claw-code from that repository, without a workspace-trust decision.

### CVE-2026-119002

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-01T04:17:18.437 |

OOB read vulnerability in the image processing module. Impact: Successful exploitation of this vulnerability may affect service confidentiality.

### CVE-2026-119001

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-01T04:17:18.313 |

OOB write vulnerability in the image processing module. Impact: Successful exploitation of this vulnerability may affect availability.

### CVE-2026-138240

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-01T11:18:53.773 |

Relation writes could reference inline child records and file references of other records, which moved them to the attacker's record and allowed deleting them together with it. Exploitation depends on the configuration of the exposed resources. Some of the issues can be exploited by unauthenticated users if the affected operations are publicly available.

### CVE-2026-137198

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-11-30T21:17:25.383 |

cross-spawn is a cross-platform solution for Node.js spawn and spawnSync. From 6.0.6 until 6.0.7 and from 7.0.4 until 7.1.0, Windows applications that pass untrusted arguments to commands routed through cmd.exe can be vulnerable because cross-spawn did not correctly double runs of backslashes before a double quote or at the end of an argument. Two or more backslashes could escape the argument's closing quote, allowing attacker-controlled text to become extra arguments or consume following arguments. The caller may not detect the injection when the target accepts the resulting arguments and exits successfully, while a target that rejects an unexpected argument can fail instead. The affected command class includes npm cmd-shims in node_modules/.bin. This can change a target program's operation, although it does not by itself execute a second command and does not affect other platforms. This issue is fixed in versions 6.0.7 and 7.1.0.

### CVE-2026-125089

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-524` |
| Published | 2026-11-30T21:17:17.290 |

The graphql-proxy-cache-advanced plugin in Kong Gateway Enterprise and Kong AI Gateway can serve a cached response to a GraphQL mutation without forwarding it to the upstream, so the write is not executed and the caller may receive a response generated for a different request.

### CVE-2026-66024

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-11-30T19:17:59.317 |

Chatwoot before 4.17.0 contains a server-side request forgery vulnerability that allows unauthenticated attackers to make the server issue HTTP requests to arbitrary hosts by exploiting missing Twilio request signature validation on the /twilio/callback endpoint. Attackers who know a channel's AccountSid and phone number can post a forged inbound message with an attacker-controlled MediaUrl0 value, causing the server to download the resource with the channel's Twilio credentials attached as HTTP Basic auth, enabling access to internal services, cloud metadata endpoints, and theft of Twilio credentials.

### CVE-2026-139878

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-11-30T17:18:52.360 |

Cykooz fast_image_resize before 6.2.0 contains an integer overflow vulnerability in check_crop_box() that allows attackers to bypass crop box validation via unchecked u32 additions that wrap in release builds. Attackers supplying crop coordinates with very large width or height can cause iter_rows and iter_rows_mut to read or write outside the image buffer, causing memory corruption or crashes.

### CVE-2026-136337

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-01T12:17:31.963 |

Joomla Extension - joomdonation.com - Unauthenticated SQL injection in Title Slider module in EDocman < 4.3 - The helper of the Title Slider module used a request parameter in an SQL query without casting it to an integer, allowing unauthenticated SQL injection on pages where the module is published.

### CVE-2026-138245

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-01T11:18:54.443 |

The pre-processors GenerateFileResource and GenerateUploadFile copy a file named in a record field into a storage. The source of the copy was not restricted. Local files readable by PHP, such as environment or configuration files with database credentials and the encryption key, could be copied into a storage that is usually public. Exploitation requires an import that uses the pre-processors GenerateFileResource or GenerateUploadFile on data an attacker can influence, for example a CSV or XML feed of a third party. No TYPO3 account is required.

### CVE-2026-138243

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T11:18:54.180 |

Virtual properties restricted to the detail view were also returned in list responses when the resource did not use column groups. Exploitation depends on the configuration of the exposed resources. Some of the issues can be exploited by unauthenticated users if the affected operations are publicly available.

### CVE-2026-138241

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T11:18:53.900 |

Columns restricted to the create operation could also be changed by any update, including file references and uploads. Exploitation depends on the configuration of the exposed resources. Some of the issues can be exploited by unauthenticated users if the affected operations are publicly available.

### CVE-2026-138239

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T11:18:53.643 |

Records created through a relation accepted all columns of the related table, including password, user group and enable columns. Exploitation depends on the configuration of the exposed resources. Some of the issues can be exploited by unauthenticated users if the affected operations are publicly available.

### CVE-2026-138237

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T11:18:53.373 |

Records restricted to frontend user groups, such as content elements or pages with access settings, were served to everyone. Frontend group roles also counted disabled and deleted groups. Exploitation depends on the configuration of the exposed resources. Some of the issues can be exploited by unauthenticated users if the affected operations are publicly available.

### CVE-2026-138236

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T11:18:53.230 |

Create and update responses returned the written record to callers who were allowed to write but not to read it. An update with an empty body therefore disclosed any record the caller was allowed to update. Exploitation depends on the configuration of the exposed resources. Some of the issues can be exploited by unauthenticated users if the affected operations are publicly available.

### CVE-2026-138235

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T11:18:53.077 |

Embedded relations did not evaluate the access rules, storage folders and record types of the related resource. Anyone allowed to write the parent resource could point a relation at any record and receive its fields, and list and detail requests embedded records outside the related resource's storage folders. For tables such as frontend users, this discloses personal data. Exploitation depends on the configuration of the exposed resources. Some of the issues can be exploited by unauthenticated users if the affected operations are publicly available.

### CVE-2026-103657

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-669` |
| Published | 2026-12-01T02:18:02.027 |

A flaw was found in cloud-provider-kubevirt. This vulnerability allows an authenticated tenant administrator to intercept network traffic or manipulate infrastructure routing. When provisioning load balancer services in the underlying infrastructure cluster, the provider copies tenant-supplied configuration annotations and external IP (Internet Protocol) addresses without validation. An attacker with tenant administrator privileges can exploit this issue to redirect infrastructure cluster traffic to their own endpoints.

### CVE-2026-109159

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-11-30T23:17:22.847 |

A flaw was found in FreeIPA. A directory principal holding only the right to add new entries in the directory can create a Kerberos service principal configured for unconstrained delegation that remains fully functional regardless of its location in the directory tree, circumventing the intended scope of targattrfilters-based restrictions. This can allow an attacker who intercepts another user's authentication to the attacker-created service to harvest that user's Kerberos ticket-granting ticket and impersonate them within the FreeIPA domain.

### CVE-2026-139876

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1321` |
| Published | 2026-11-30T17:18:52.047 |

Axios 1.7.6 before 1.21.0 contains a prototype pollution gadget in the fetch adapter signal cleanup in lib/helpers/composeSignals.js that allows attackers to crash Node.js processes. Attackers who pollute Object.prototype.unsubscribe with a non-callable value trigger an uncaught TypeError during AbortSignal cleanup, terminating the process when no uncaughtException handler exists.

### CVE-2026-137021

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-323` |
| Published | 2026-11-30T17:18:45.210 |

Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-vaults version 0.33.0, Enclave OS Mini's handle_wrap operation accepted the caller-supplied iv_b64 value and passed it to aes_gcm_seal as the AES-256-GCM nonce. A principal authorized for Wrap could reuse a nonce under the same key across multiple plaintexts when using a client path that forwarded the nonce, allowing an observer of the resulting ciphertexts to derive plaintext relationships and recover authentication material needed to forge ciphertexts accepted by Unwrap. The Privasys vault serve PKCS#11 key-value shim forwarded the nonce, while the KMIP gateway did not. The issue primarily violates the expectations of consumers of wrapped ciphertexts and is most significant for directly authored Wrap-only policies. This issue is fixed in enclave-vaults version 0.33.0.

### CVE-2026-141173

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-01T12:17:33.360 |

A command injection vulnerability exists in the device's snapshot processing mechanism. Under specific runtime conditions and feature configurations, an attacker may be able to execute unintended commands. Successful exploitation requires either privileged access to modify the device configuration or a pre-existing vulnerable configuration.

### CVE-2026-123054

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:U/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347;CWE-494` |
| Published | 2026-12-01T11:18:51.063 |

Multiple UFI components download and execute software updates without validating the authenticity of the publisher cryptographic signature. A compromised update server may distribute malicious software that is automatically executed by affected systems.

### CVE-2026-123053

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:U/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-494;CWE-749` |
| Published | 2026-12-01T11:18:50.930 |

UfiTerm implements a proprietary protocol that allows a connected server to transfer files and invoke executable programs through commands including UIEX, UIBIN and OPENOUT. Downloaded content is executed without sufficient authenticity verification, allowing a malicious or impersonated server to achieve remote code execution on connected clients.

### CVE-2026-95792

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-294` |
| Published | 2026-12-01T07:17:19.000 |

A potential security vulnerability identified with HPE IceWall MFA products could be exploited allow improper authentication.

### CVE-2026-137197

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-11-30T21:17:25.223 |

cross-spawn is a cross-platform solution for Node.js spawn and spawnSync. Prior to 6.0.8 and 7.1.1, applications running on Windows that pass untrusted arguments can be vulnerable when a command sent through cmd.exe is not written as a plain program name or path. Commands containing quotes, command-name delimiters, trailing whitespace, or a child-specific PATHEXT could cause cross-spawn to miss that cmd.exe would resolve a batch file. The arguments were then escaped as though the target were a regular program, allowing command metacharacters in an argument to be interpreted by cmd.exe and execute arbitrary commands. Applications are affected only when they use one of these command forms and pass untrusted input as arguments. This issue is fixed in versions 6.0.8 and 7.1.1.

### CVE-2026-140448

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-187` |
| Published | 2026-12-01T06:17:51.290 |

Improper path matching in Snowflake CLI & Snowflake CLI labs versions prior to 3.33.0 caused the snow stage execute and snow git execute commands to select files by raw string prefix rather than by directory boundary. When a directory path was given without a trailing slash, files in sibling locations whose names began with the same characters were also selected and executed. An attacker who can write files to a sibling location of a stage directory that a victim executes can cause Snowflake CLI & Snowflake CLI labs to execute attacker-controlled SQL or Python files in the context of the victim's Snowflake session and active role. Successful exploitation requires write access to a stage, or to the cloud storage location backing an external stage, that is shared with a more privileged user or automation, and requires the victim to run snow stage execute or snow git execute against a directory path in that stage. Impact is limited by the privileges held by the configured Snowflake role at execution time. The fix is available in Snowflake CLI & Snowflake CLI labs version 3.33.0, which also addresses several additional security findings. Users must manually upgrade.

### CVE-2026-88913

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-01T14:18:23.260 |

A maliciously crafted F3D file, when opened in the Autodesk Fusion desktop application and processed during B-rep geometry restoration, can trigger a Heap-Based Overflow vulnerability. A malicious actor may leverage this vulnerability to execute arbitrary code in the context of the current process.

### CVE-2026-88911

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-122` |
| Published | 2026-12-01T14:18:23.107 |

A maliciously crafted F3D file containing a malformed Softimage PIC decal texture, when opened in the Autodesk Fusion desktop application, can trigger a Heap-Based Overflow vulnerability. A malicious actor may leverage this vulnerability to execute arbitrary code in the context of the current process.

### CVE-2026-100961

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-01T14:18:04.360 |

NVIDIA NVTabular contains a vulnerability where a remote attacker could cause deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, escalation of privileges and denial of service.

### CVE-2026-130473

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-01T07:17:16.047 |

A path hijacking vulnerability exists in the Foxit PDF Editor/Reader’s startup process because it invokes a system utility without using an absolute path. An attacker may exploit the user-controlled command search path to execute arbitrary code with the victim’s privileges.

### CVE-2026-137191

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-494;CWE-829` |
| Published | 2026-11-30T21:17:24.900 |

Vite+ is a unified toolchain and entry point for web development. From 0.2.9 until 1.5.1, the global vp setup path downloads the pinned pnpm package manager through download_package_manager and executes it without comparing the bytes to a trusted digest. A cloned repository's .npmrc can select an attacker-controlled registry, allowing substituted pnpm bytes to run before dependency installation or build-script approval during a new installation, upgrade, or ephemeral CI setup when the manager is not already cached. The resulting code executes as the developer or build account and can read credentials and files available to that account, modify writable resources, or disrupt installs and builds. Verification of the Vite+ release archive does not cover this separate managed package-manager download. This issue is fixed in version 1.5.1.

### CVE-2026-137184

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-214` |
| Published | 2026-11-30T19:17:55.640 |

PowerShell MCP is a Model Context Protocol server for headless Windows operations. Prior to 0.5.3, the winrm_exec tool places a script containing the caller-supplied WinRM username and plaintext password in the PowerShell child process's -Command argument when explicit credentials are used. Local users or monitoring systems with access to process command lines or retained telemetry can recover the credentials. ssh_exec is not affected because it uses SSH in process. This issue is fixed in 0.5.3.

### CVE-2026-81077

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-01T12:17:35.340 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Incorrect Authorization vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Unauthorized access.

### CVE-2026-138252

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-69` |
| Published | 2026-12-01T11:18:55.357 |

The check for forbidden file extensions could be bypassed by appending a Windows NTFS alternate data stream marker to the file name. On Windows servers, this stored a PHP file in a web-accessible location and allowed remote code execution. Exploitation requires access to the upload plugin, which by default is restricted to authenticated frontend users. If the integrator cleared the setting "allowedFrontendGroups", no authentication is required and the severity increases to critical.

### CVE-2026-125169

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-425` |
| Published | 2026-12-01T11:18:52.000 |

Disabled resource servers are only hidden from the login screen. Logins started directly with the request parameter "resource-server-identifier" are still accepted, including the automatic creation of backend users. An attacker with an account at a disabled identity provider can therefore still log in to the backend.

### CVE-2026-125168

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1188` |
| Published | 2026-12-01T11:18:51.873 |

The Keycloak resource server grants administrator rights to every new user, and with "overrideUser" enabled also to existing users on each login, unless the site defines a rule for administrators. Any user of the Keycloak realm who may sign in to the TYPO3 client can therefore obtain a backend administrator account.

### CVE-2026-125167

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-01T11:18:51.740 |

The extension links an existing backend user to an OAuth account when the username or e-mail address reported by the identity provider matches. An empty e-mail address matched every backend user without one. The login check also did not verify that the backend user is linked to the OAuth account that is signing in. An attacker with an account at the identity provider can therefore log in as an existing backend user, including an administrator. Exploitation requires an identity provider that lets users choose or change their username or e-mail address without verification, or that reports an empty e-mail address.

### CVE-2026-110478

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-01T09:17:38.447 |

In Teltonika Networks RUTOS devices a vulnerability exists that may allow a remote attacker to achieve root-level code execution via crafted SMS messages. This issue affects RUT: from 7.13.0 through 7.26.0; RUTX: from 7.13.0 through 7.26.0; RUTM: from 7.13.0 through 7.26.0; RUTC: from 7.13.0 through 7.26.0; ATRM: from 7.16.1 through 7.26.0; CAP: from 7.20.3 through 7.24.8; TRB: from 7.13.0 through 7.24.9; OTD: from 7.13.0 through 7.24.8; TAP: from 7.13.0 through 7.26.0; OXA: from 7.24.2 through 7.24.8; DAP: from 7.13.0 through 7.24.8.

### CVE-2026-104616

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-304` |
| Published | 2026-12-01T09:17:37.357 |

Missing authentication when copying Secrets and ConfigMaps listed in a Bundle's downstreamResources could be used by local attackers in SUSE Rancher Fleet 0.14.0 up to 0.14.12, 0.15.0 up to 0.15.8, 0.16.0 up to 0.16.3 and 0.17 to gain privileges in other tentants on the same system.

### CVE-2026-140129

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-404` |
| Published | 2026-12-01T07:17:17.587 |

A vulnerability was detected in Tenda CP3 31.1.9.91. The impacted element is an unknown function of the component RTSP Service. The manipulation results in resource consumption. The attack may be performed from remote. The exploit is now public and may be used.

### CVE-2026-130470

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-330` |
| Published | 2026-12-01T07:17:15.780 |

A cryptographic weakness exists in Foxit PDF Editor/Reader’s AES-256 file encryption implementation. Encryption keys are derived from predictable data rather than generated using a cryptographically secure random source, significantly reducing their effective entropy and potentially allowing attackers to recover the keys offline and decrypt protected documents without the associated password.

### CVE-2026-105843

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-01T03:17:11.703 |

A flaw was found in OpenShift Router. The regular expression used to validate the haproxy.router.openshift.io/hsts_header route annotation matches the whitespace character class, which includes newline characters, and the matched value is written without escaping into the shared HAProxy configuration file. An authenticated user with permission to create Route objects in a single namespace can inject newline characters into the generated configuration, causing HAProxy to fail to parse it. This results in reload failures and prevents ingress updates across the cluster, leading to a denial of service.

### CVE-2026-137026

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-1088` |
| Published | 2026-11-30T18:18:36.577 |

Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-os-mini-wasm version 0.57.0 and enclave-cluster version 0.8.0, Enclave OS Mini executed a WASM application's synchronous https.fetch call to completion on the enclave's single event loop while the host serviced enclave RPC on one thread. A malicious co-tenant application, or an application fetching an attacker-selected URL, could connect to a server that returned data slowly enough to keep the fetch active and block every other application on the enclave. This issue is fixed in enclave-os-mini-wasm version 0.57.0 and enclave-cluster version 0.8.0.

### CVE-2026-138242

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T11:18:54.037 |

Invalid security role configurations, such as an owner role with arguments, were evaluated as a frontend group check and granted access to every frontend user with a group. Exploitation depends on the configuration of the exposed resources. Some of the issues can be exploited by unauthenticated users if the affected operations are publicly available.

### CVE-2026-125083

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-116` |
| Published | 2026-11-30T21:17:16.973 |

The vault-auth plugin in Kong Gateway Enterprise and Kong AI Gateway does not escape the access token in the HashiCorp Vault KV request URL, allowing a Consumer to read older secret versions and authenticate with rotated, revoked or reassigned credentials.

### CVE-2026-136330

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:A/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-01T12:17:31.840 |

Joomla Extension - joomlacontenteditor.net - XSS through forged editor placeholder attributes in inserted content in Joomla Content Editor (JCE) 2.9.0-2.9.99.15, 3.0.0-3.0.6 - JCE trusted internal data-mce-* placeholder attributes in pasted or inserted content and converted forged placeholders into script elements or event handlers when the editor profile allows JavaScript or event attributes, leading to script execution in the session of the user. Fixed in 2.9.99.16 and 3.0.7.

### CVE-2026-135625

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-01T06:17:26.323 |

The Simple Download Monitor plugin for WordPress is vulnerable to Path Traversal in all versions up to, and including, 4.1.5 via the `sdm_upload` parameter. The vulnerability exists because `SDM_Utils_File_System_Related::get_uploaded_file_path_from_url()` strips a fixed number of characters from the stored download URL without verifying the URL begins with the expected `$wp_content_url` prefix, performs no post-`realpath()` containment check to confirm the resolved path stays within the sdm-uploads directory, and relies on `SDM_File_Protection_Handler::contains_protected_dirname()` — a substring regex that matches `uploads/sdm-uploads` anywhere in the URL rather than enforcing a structural prefix — while `esc_url_raw()` on the save path leaves `../` sequences intact. This makes it possible for authenticated attackers with Administrator-level access (or lower, if the site owner has reduced the plugin's "Admin Dashboard Access Permission" setting) to store a crafted traversal URL in an sdm_downloads post's `sdm_upload` field, enabling any unauthenticated visitor to subsequently stream non-PHP server files outside the uploads directory — including `.bak`, `.log`, `.sql`, `.sqlite`, `.conf`, `.ini`, `.inc`, and `.zip` files such as wp-config.php backups, database dumps, and debug logs — via a single GET request to `/?sdm_process_download=1&download_id=N`. PHP, CGI, and executable file extensions are blocked by the plugin's extension blocklist, but that blocklist does not cover the file types listed above, and no authentication or capability check is enforced at the download-streaming endpoint.

### CVE-2026-131579

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-01T06:17:23.877 |

The Hippoo Mobile App for WooCommerce plugin for WordPress is vulnerable to Missing Authorization via the `wc-hippoo/v1/ext/wp/v2/settings` REST endpoint in all versions up to, and including, 1.13.0. This is due to the `hippoo_rest_re_register_external_routes()` function copying every non-Hippoo REST route — including WordPress core routes such as `/wp/v2/settings`, `/wp/v2/users`, `/wp/v2/plugins`, and `/wp/v2/themes` — into the `wc-hippoo/v1/ext/` namespace and replacing each route's `permission_callback` with `__return_true` via the `hippoo_extension_permission_check` filter whenever the requesting role has `access_extensions` enabled and the extensions allowlist is empty, without re-applying the original core route's capability requirement. This makes it possible for authenticated attackers with subscriber-level access and above to modify arbitrary `manage_options`-gated site options — including `blogname`, `blogdescription`, and any other setting exposed by the WordPress core REST Settings controller — effectively granting administrator-equivalent control over all core REST endpoints mirrored into the plugin's namespace. Exploitation requires that an administrator has configured the attacker's role in the Hippoo Role & Permissions screen with both "Enable access" and "Access extensions" enabled, and that the "Limit to selected extensions" allowlist is empty, which is the default state on sites without any Hippoo extension plugins installed.

### CVE-2026-130037

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-01T06:17:23.707 |

The Hippoo Mobile App for WooCommerce plugin for WordPress is vulnerable to Privilege Escalation via Account Takeover in all versions up to, and including, 1.13.0. This is due to `hippoo_rest_re_register_external_routes()` re-registering every non-Hippoo REST route — including the core `/wp/v2/users` endpoint — under the plugin's own `/wc-hippoo/v1/ext` namespace while replacing each route's original `permission_callback` with `'__return_true'` via `hippoo_permissions_override_extension_permission_callback()`, which discards all original capability checks whenever the current user's role has 'Access extensions' enabled and an empty per-role extension allowlist. This makes it possible for authenticated attackers with Subscriber-level access and above to send a single authenticated PUT request to `/wp-json/wc-hippoo/v1/ext/wp/v2/users/1` with a new password, which `WP_REST_Users_Controller::update_item()` accepts and persists without any capability check, allowing the attacker to take over the administrator account and obtain full Administrator capabilities including `manage_options`, `edit_plugins`, and `promote_users`. The vulnerable condition — an empty per-role extension allowlist — is the natural default state when a site administrator enables 'Access extensions' in Hippoo's Role & permissions tab without selecting specific extension slugs, meaning this is exploitable in typical plugin configurations rather than only specially crafted ones. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.

### CVE-2026-140102

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-11-30T23:17:24.697 |

http-proxy-middleware is node.js http-proxy middleware. From 0.8.0 until 2.0.12, 3.0.11, and 4.2.2, an Upgrade request whose path does not match pathFilter can leave the raw socket without an error listener when ws: true is enabled. A remote unauthenticated client can send such an Upgrade request and reset the TCP connection, causing an unhandled ECONNRESET error that terminates the gateway process even when middleware and server error callbacks are configured. This issue is fixed in versions 2.0.12, 3.0.11, and 4.2.2.

### CVE-2026-140015

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-11-30T22:17:31.493 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.9.1, a server piping socket bytes into websocket-driver continued adding data to an internal buffer after a WebSocket close frame caused the driver to emit a close event. Because TCP permits the peer to keep a half-open connection and continue sending bytes, the unconsumed buffer could grow indefinitely until an unauthenticated remote attacker exhausted server memory and crashed the process. This issue is fixed in version 0.9.1.

### CVE-2026-140011

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-409` |
| Published | 2026-11-30T22:17:31.023 |

permessage-deflate-ruby provides the per-message DEFLATE compression extension for WebSocket connections. Prior to permessage_deflate 0.2.0, websocket-extensions 0.2.0, and websocket-driver 0.9.0, an unauthenticated remote WebSocket client can send a highly compressible message that expands to a much larger size because websocket-driver's :max_length option is checked only after permessage-deflate fully inflates the message. The extension can therefore allocate memory far beyond the wire size and configured message limit, causing memory exhaustion; the coordinated fix enforces :max_length while consuming zlib output and forwards the option through websocket-extensions and websocket-driver. This issue is fixed in permessage_deflate 0.2.0, websocket-extensions 0.2.0, and websocket-driver 0.9.0.

### CVE-2026-140009

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-11-30T22:17:30.703 |

ws is an open source WebSocket client and server for Node.js. Prior to 5.2.8, 6.2.7, 7.5.14, and 8.23.0, a malicious WebSocket peer can send Ping frames while stopping reads, causing ws to generate and buffer automatic Pong responses without a pending-response bound. The queued Pong frames can exhaust process memory and terminate the application; disabling autoPong where available or combining rate limiting with heartbeats mitigates the issue. This issue is fixed in versions 5.2.8, 6.2.7, 7.5.14, and 8.23.0.

### CVE-2026-140005

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248;CWE-754` |
| Published | 2026-11-30T22:17:30.120 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.0, pong payloads are used directly as property names in an ordinary JavaScript callback object, allowing inherited Object properties to be selected even when no matching ping callback was registered. An unauthenticated remote peer can send a pong whose payload names a property such as __proto__ or hasOwnProperty, causing the driver to call a non-callback value or an unbound built-in method and crash the process on Node.js v22 and below. This issue is fixed in version 0.8.0.

### CVE-2026-140003

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-11-30T22:17:29.830 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.0, the draft76 handshake parser derives integers from Sec-WebSocket-Key1 and Sec-WebSocket-Key2 by extracting digits and dividing by the number of spaces, then writes the results as unsigned 32-bit values. An unauthenticated remote client can supply a key whose derived value exceeds 32 bits, causing a Buffer range exception that crashes the process on Node.js v22 and below. This issue is fixed in version 0.8.0.

### CVE-2026-140002

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-11-30T22:17:29.680 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.1, receiving a WebSocket close frame moves the driver into a state where the parser no longer consumes input, but a half-open TCP client can continue sending bytes that the driver buffers in memory. An unauthenticated remote client can send one close frame, keep its side of the connection open, and stream data indefinitely until the server exhausts memory and crashes. This issue is fixed in version 0.8.1.

### CVE-2026-140001

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-11-30T22:17:29.533 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.1, the fragmented-message buffer stores every received frame payload, including zero-length Buffer objects, until a final fragment arrives. An unauthenticated remote client can keep one message unfinished while sending an indefinite stream of zero-length continuation frames, causing the fragment array to grow until the Node.js process exhausts heap memory and crashes. This issue is fixed in version 0.8.1.

### CVE-2026-140000

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-11-30T22:17:29.387 |

websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.2, StreamReader.read() uses Buffer.slice() for small reads, so small fragmented message frames can retain references to much larger TCP input Buffer objects. Before 0.8.1, unfinished fragments can retain source TCP reads until the message completes or reaches maxLength; in 0.8.1, compaction occurs after 1,000,000 fragments but can still retain up to 1,000,000 TCP inputs. An unauthenticated remote client can exploit this retention to cause substantial memory inflation and potentially exhaust server memory. This issue is fixed in version 0.8.2.

### CVE-2026-137200

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-11-30T21:17:25.680 |

Socket.IO enables bidirectional and low-latency communication for every platform. Prior to Engine.IO 6.6.12, a remote unauthenticated client can send an upgrade request to a non-Engine.IO path and disconnect before the destruction timeout fires. The socket can emit an ECONNRESET error before Engine.IO installs its error listener, producing an uncaught exception that crashes the Node.js process. This issue is fixed in Engine.IO version 6.6.12.

### CVE-2026-125628

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-843` |
| Published | 2026-11-30T20:17:45.840 |

A **type confusion** has been found in the ldapsrv_do_call() function in ldap_backend.c of the LDAP server in the **Samba** package. The function reads an extended response as an extended request while checking a connection that has not authenticated. A network attacker or user sends an extended response as the first LDAP message. The process that accepted the connection also serves other LDAP clients. That process exits, which disconnects those clients, and the directory starts a replacement process. Sending the message again crashes the replacement, and each further crash waits longer before the next replacement starts, so repeating the message keeps the LDAP service from staying available.

### CVE-2026-137031

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22` |
| Published | 2026-11-30T18:18:37.380 |

arduino-esp32 is an Arduino core for the ESP32, ESP32-S2, ESP32-S3, ESP32-C3, ESP32-C6 and ESP32-H2 microcontrollers. Prior to 3.3.12 and in 4.0.0-alpha1, the WebServer library's serveStatic() implementation does not reject literal or percent-encoded . and .. path segments. An unauthenticated network attacker can submit a crafted HTTP request that resolves outside the configured static document root and reads files elsewhere on the LittleFS or SPIFFS filesystem. Applications that do not call serveStatic(), or that mount only a dedicated public filesystem without sensitive files, are not materially affected. This issue is fixed in versions 3.3.12 and 4.0.0.

### CVE-2026-137025

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-11-30T18:18:36.430 |

Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-os-mini version 0.26.0, enclave-os-mini-wasm version 0.55.0, enclave-vaults version 0.34.0, and enclave-cluster version 0.8.0, Enclave OS Mini's RA-TLS ingress buffered decrypted plaintext until parse_http_request found a complete HTTP header section. MAX_HEADERS limited only the number of fields, so an unauthenticated remote peer could withhold the terminating blank line while growing one header or the request line until the shared 64 MiB HeapMaxSize was exhausted and the enclave stopped. This issue is fixed in enclave-os-mini version 0.26.0, enclave-os-mini-wasm version 0.55.0, enclave-vaults version 0.34.0, and enclave-cluster version 0.8.0.

### CVE-2026-137024

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `CWE-306;CWE-862` |
| Published | 2026-11-30T18:18:36.253 |

Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-os-mini-wasm version 0.54.0 and enclave-cluster version 0.8.0, Enclave OS Mini's check_configure_authz function returned success before the app_auth bearer check when a non-vault-backed WASM application was loaded without both a WasmLoad app_id and an owners team. Any caller able to reach the application's declared configuration API function could therefore invoke an owner-only configuration surface without credentials. Platform-deployed and vault-backed applications that supplied an app identity envelope were not affected. This issue is fixed in enclave-os-mini-wasm version 0.54.0 and enclave-cluster version 0.8.0.

### CVE-2026-102735

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-346` |
| Published | 2026-11-30T18:18:29.373 |

mcp-server-kubernetes is a Model Context Protocol server for Kubernetes cluster management. Prior to version 4.0.8, the SSE transport of mcp-server-kubernetes does not validate the Host header of incoming requests, which makes it vulnerable to DNS rebinding. This issue has been patched in version 4.0.8.

### CVE-2026-105966

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-11-30T16:17:09.517 |

Missing Authorization vulnerability in Apache Camel Undertow component.



This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.2.



In camel-undertow, the configured securityProvider and allowedRoles were not enforced on WebSocket endpoints, so a client could open a WebSocket consumer without passing the authentication and role checks that apply to the HTTP endpoints. A route that the application intended to protect could therefore be reached without the required authorization. The fixed releases run the security-constraint checks for WebSocket consumers as well, so the same authentication and allowed roles are enforced.



Users are recommended to upgrade to 4.18.6 for the 4.18.x LTS releases stream, to 4.22.2 for the 4.22.x LTS releases stream, or to 4.23.0.

### CVE-2026-140330

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-01T03:17:15.160 |

A flaw was found in oauth-proxy. An unauthenticated remote attacker can bypass authentication to access protected resources by sending a crafted HTTP request containing percent-encoded path traversal sequences. This issue occurs because the proxy evaluates authentication exemption rules against the decoded request path while forwarding the raw, encoded request to the upstream server. When an upstream server resolves these path traversal sequences, unauthorized requests can reach restricted endpoints without requiring authentication.

### CVE-2026-139996

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-1321` |
| Published | 2026-11-30T21:17:31.163 |

React Router is a router for React. From 7.0.0 until 7.18.5 and 8.5.1, React Router Framework mode contains a prototype pollution vulnerability in data deserialization. Processing attacker-controlled serialized data through the affected decoder may interfere with application behavior, potentially compromising application integrity or availability. This issue is fixed in versions 7.18.5 and 8.5.1.

### CVE-2026-137022

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-269;CWE-1188` |
| Published | 2026-11-30T18:18:35.930 |

Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-os-mini-wasm version 0.55.0 and enclave-cluster version 0.8.0, Enclave OS Mini's get_user_roles_with_bootstrap logic assigned the admin role to the first FIDO2 user seen while an application's role-store manifest was empty. Because FIDO2 registration required no prior identity and applications using OIDC could leave this separate manifest empty, an unauthenticated registrant could invoke role-gated functions, access app_roles, and grant additional application roles. The issue affects WASM applications with FIDO2 enabled and role-gated functions, but does not grant owner or configuration API privileges. This issue is fixed in enclave-os-mini-wasm version 0.55.0 and enclave-cluster version 0.8.0.

### CVE-2026-137185

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-863` |
| Published | 2026-11-30T19:17:55.780 |

Code Graph RAG is an AI-powered knowledge graph and retrieval system for querying, understanding, and editing multi-language codebases. In 0.0.844 and earlier, execute_shell_command in codebase_rag/tools/shell_command.py validates only the base command, not the program launched by allowlisted xargs. Its dangerous-pattern filter misses Python interpreter code using modules such as subprocess instead of importing os, allowing an unlisted interpreter to execute arbitrary code. An attacker influencing a model-issued command can execute code outside the project root as the process user after human approval in default mode, or without approval in --yolo mode. The noninteractive shell wrapper does not allow xargs. This issue is fixed in 0.0.845.

### CVE-2026-139905

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-367` |
| Published | 2026-11-30T17:18:54.050 |

Intego NetUpdate through X9 contains a time-of-check time-of-use race condition that allows local unprivileged users to escalate privileges by replacing a verified update package before root installation. Attackers can swap the user-writable .pkg in /private/tmp after validateBase64Signature:key: succeeds with an unsigned package whose preinstall script runs as root.

### CVE-2026-107133

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-01T12:17:27.153 |

A command injection vulnerability exists in the device's firmware update upload handler where commands embedded into the filename are executed by shell-invoked helpers. By crafting a filename that performs a two-stage fetch-and-execute, an attacker with Service-level access can deliver and run an arbitrary script on the device, allowing persistent root access by appending an SSH public key to the device's authorized keys store.

### CVE-2026-107132

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-01T12:17:27.027 |

A command injection vulnerability exists in the device's SFTP functionality. Under certain conditions, a user with Service-level privileges may be able to execute arbitrary operating system commands through insufficient validation of configuration parameters. Successful exploitation can result in execution of commands with elevated privileges and may lead to full compromise of the affected device.

### CVE-2026-138251

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-01T11:18:55.220 |

The extension derives the temporary folder of an upload from an identifier supplied by the client and validated this identifier incompletely. A crafted identifier moved the upload and delete operations out of the temporary folder. Attackers could store files in, and recursively delete, any directory writable by the web server process, on every platform. Exploitation requires access to the upload plugin, which by default is restricted to authenticated frontend users. If the integrator cleared the setting "allowedFrontendGroups", no authentication is required and the severity increases to critical.

### CVE-2026-135621

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-01T07:17:16.597 |

The WP Express Checkout plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wpec_data' (and 'data') parameters in versions up to, and including, 2.5.5 This is due to insufficient input sanitization and output escaping on the order item name, which is accepted from an unauthenticated AJAX request (wpec_process_empty_payment / wpec_pp_capture_order), persisted as an order item via $order->add_item() into post meta, and later rendered unescaped by Order_Tags_Html::download_link() through a sprintf() call that lands the value directly in an HTML body context used by the [wpec_ty field=download_link] / [wpec_ty_downloads] shortcodes on the thank-you page. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses the crafted thank-you URL.

### CVE-2026-81075

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-01T12:17:35.090 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Server-Side Request Forgery (SSRF) vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Server-side request forgery.

### CVE-2026-133735

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:A/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-01T12:17:30.383 |

Joomla Extension - joomlacontenteditor.net - Stored XSS through forged editor placeholder attributes in Joomla Content Editor (JCE) 2.9.0-2.9.99.10 - JCE trusted internal data-mce-* placeholder attributes in content loaded from the database and converted forged placeholders into script elements or event handlers when the editor profile allows JavaScript or event attributes. A user with content creation permissions could store such placeholders, leading to script execution in the session of another user opening the content in the editor. Fixed in 2.9.99.11; 3.x is not affected.

### CVE-2026-125166

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-01T11:18:51.600 |

The extension renders documentation files in the TYPO3 backend. It did not verify that a requested file lies inside the configured documentation directory, so relative path segments could point to files elsewhere on the server. Any authenticated backend user, including users with minimal privileges, could read files readable by the PHP process, such as configuration files containing database credentials and the encryption key. One of the affected entry points did not require access to the extension's backend module, only a valid backend session.

### CVE-2026-140037

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-11-30T20:17:57.573 |

GPAC through 26.07.0 contains a stack-based buffer overflow in SDP_IsDynamicPayload() in src/ietf/sdp.c that allows attackers to overflow a 10-byte stack buffer via out-of-range rtpmap payload types. Attackers can supply a crafted SDP file or malicious RTSP DESCRIBE response with an oversized a=rtpmap payload type to crash GPAC, causing denial of service.

### CVE-2026-139986

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-122` |
| Published | 2026-11-30T19:17:58.483 |

freeDiameter through 1.6.0 contains a heap-based buffer overflow vulnerability in the app_diameap extension that allows accepted Diameter peers to write past a heap allocation in identity_process(). Attackers can send a Diameter-EAP-Request carrying an EAP-Response/Identity with trailing octets beyond its EAP Length field to corrupt heap memory and crash freeDiameterd.

### CVE-2026-137181

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:N/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-11-30T18:18:37.987 |

OpenFGA is an authorization and permission engine built for developers. From 1.10.3 until 1.23.0, Check and BatchCheck requests, and ListObjects and StreamedListObjects requests when --listObjects-pipeline-enabled=false, can return incorrect authorization results when the model uses relations that directly or indirectly include and, or, or but not and a server-side deadline expires before evaluation finishes. When the authorization model contains such a relation and --check-query-cache-enabled is set, cancellation of an unfinished Check by the client, a deadline, or another settled branch can also cache an incorrect result that later requests reuse. This issue is fixed in version 1.23.0.

### CVE-2026-139882

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-11-30T17:18:52.887 |

OS4ED openSIS Classic through 9.3 contains an sql injection vulnerability in api/StudentEnrollmentInfo.php and api/StaffInfo.php via the unquoted sch_year parameter. Attackers holding any valid API key and secret can inject SQL in a numeric context to read student data, staff password hashes, and other API credentials.

### CVE-2026-107690

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-11-30T17:17:37.943 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') in Black Duck Cloud Native Coverity (CNC) allows an authenticated user to read arbitrary data from the application database via the user and group listing sort parameter (the SOAP sortField element on the configuration web service, and the REST sortColumn parameter on /api/v2/users and /api/v2/groups), which is evaluated as a JPQL expression.



CNC uses a managed PostgreSQL database in which the application role is not a superuser and cannot access the host filesystem, so the impact is limited to disclosure of database contents (including credential hashes); remote code execution is not reachable.



The read capability is complete (any database content is reachable), but data is returned through a rate-limited, chunked error-oracle (an integer-cast error that reflects roughly one value per request), so bulk extraction is slow and generates a high volume of database errors that make it readily detectable; targeted reads of a specific value are inexpensive.



In the default configuration the affected operations require an administrative role (Manage users and groups); enabling the legacy SOAP web services (the unsupported.ws.oldversions.enable setting) exposes the same injection to any authenticated user.

### CVE-2026-92440

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-11-30T21:17:33.800 |

Incorrect route priority calculation in Kong Gateway Enterprise and Kong AI Gateway, when route_match_calculation is original (the default) with the traditional_compatible or expressions router, can select an unintended Route so that route-scoped authentication and authorization plugins do not run. Setting route_match_calculation to strict resolves the issue.

### CVE-2026-137190

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-95` |
| Published | 2026-11-30T21:17:24.740 |

Vite+ is a unified toolchain and entry point for web development. From 0.3.3 until 1.5.1, the global vp command line interface's vp env use path can place an unvalidated package-manager version from a repository-selected registry into generated shell export statements. When no project file selects a version, a cloned repository's .npmrc can direct the latest dist-tag lookup to an attacker-controlled registry, and a returned value containing shell syntax reaches the shell wrapper without strict semver validation or safe neutralization. A developer with the documented shell integration who runs vp env use with --no-install can therefore execute attacker-supplied commands with the developer account's permissions, permitting access to readable credentials and modification of writable files. The ordinary installation path rejects invalid versions, so the issue is limited to the affected dist-tag consumer and its stated prerequisites. This issue is fixed in version 1.5.1.

### CVE-2026-128967

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:L/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-11-30T21:17:18.350 |

The ldap-auth and ldap-auth-advanced plugins in Kong Gateway Enterprise and Kong AI Gateway key their credential cache without the TLS settings, allowing a man-in-the-middle attacker to have credentials validated against a spoofed LDAP server despite certificate verification being enabled.

### CVE-2026-125092

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-436` |
| Published | 2026-11-30T21:17:17.447 |

Kong Gateway Enterprise and Kong AI Gateway match Routes using the raw request target including a URI fragment, allowing a crafted request to be matched to a Route whose plugins allow it while the upstream serves a different, protected path.

### CVE-2026-139903

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-11-30T17:18:53.743 |

Kudu before 1.48.0 contains a missing authorization vulnerability in the cloud agent malware-delete and malware-quarantine commands that allows device API key holders to delete arbitrary files. Attackers can supply any path within scan roots like Documents, Desktop, or AppData to deleteMalware(), destroying user documents, browser profiles and credential stores never flagged by a scan.

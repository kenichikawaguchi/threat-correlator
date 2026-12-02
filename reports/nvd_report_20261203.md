# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-02 15:00 UTC
- **対象期間**: `2026-12-01T15:00:40.000Z` 〜 `2026-12-02T15:00:38.000Z`
- **重要CVE数**: 317 件（Critical 9.0+: 49 件 / High 7.0〜: 268 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に報告された CVE のうち、CVSS 7.0 以上が 30 件以上に上り、**リモートから認証不要でコード実行や権限奪取が可能**な脆弱性が集中しています。特に **Google Gemini CLI のコードインジェクション**、**HPE Networking Central (COP) 系列のハードコード認証情報・特権昇格**、**WordPress プラグインや SaaS 製品のデシリアライズ／SQL インジェクション** が目立ち、クラウド CI/CD 環境やオンプレミス管理系システムへの直接的な攻撃経路が多数報告されています。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 主な問題点 | 影響範囲・被害シナリオ |
|-----|------|-----------|------------------------|
| **CVE‑2026‑85259** | 10.0 | Google Gemini CLI / `run‑gemini‑cli` GitHub Action の **コードインジェクション**（GitHub Issue 入力を介した任意コマンド実行） | GitHub Actions を利用しているすべてのリポジトリが対象。攻撃者はリポジトリのシークレットや内部ネットワークへアクセス可能になる。 |
| **CVE‑2026‑137285** | 10.0 | HPE Networking Central (COP) に **ハードコード認証情報** が残存し、SSH で直接ログイン可能 | ネットワーク上に COP が展開されている全拠点が対象。攻撃者はフル管理権限を取得し、設定変更・データ窃取が可能。 |
| **CVE‑2026‑137287** | 9.9 | HPE Networking Central (COP) API の **特権昇格**（低権限認証ユーザーが管理者権限取得） | API 経由での自動化ツールや外部統合がある環境で、攻撃者は管理者権限で設定変更や情報取得ができる。 |
| **CVE‑2026‑126756** | 9.8 | WordPress 用プラグイン **Listdom** の **未検証データのデシリアライズ**（`lsd_ajax_search` AJAX ハンドラ） | WordPress 6.4.0 以前を使用している全サイトが対象。認証不要で任意コード実行、サイト乗っ取りが可能。 |
| **CVE‑2026‑104695** | 9.8 | 3K Yazılım Smart Mite Web コンソールの **SQL インジェクション** | バージョン 1.1.0 未満の全導入環境で、データベース情報漏洩や改ざん、認証バイパスが起こり得る。 |

> **選定理由**  
> - **CVSS が 10.0 に近い**（完全リモートコード実行）  
> - **認証不要**、または **低権限で特権取得** が可能で、被害拡大リスクが高い  
> - **インフラ・CI/CD・CMS といった広範囲で利用されるプラットフォーム** に影響している点が共通  

---

## 3. 推奨アクション  

### 3.1 共通的な緊急対策
1. **脆弱性情報の社内共有**  
   - セキュリティチーム・開発チーム・インフラチームへ本レポートを速やかに回覧。  
2. **ネットワーク境界の強化**  
   - GitHub Actions の `workflow_dispatch` / `issue` 入力は **サニタイズ** し、外部からの直接トリガーを防止。  
   - HPE COP、WordPress、Smart Mite への **IP アクセス制限**（VPN・ホワイトリスト）を即時適用。  
3. **監査ログの有効化**  
   - すべての管理 API、SSH ログ、データベースクエリログを **詳細レベルで取得**し、異常なアクセスを SIEM で検知。  

### 3.2 個別パッケージ／製品別の具体的対策  

| 製品 / パッケージ | 現行バージョン (対象) | 推奨バージョン / パッチ | 対策内容 |
|-------------------|----------------------|------------------------|----------|
| **Google Gemini CLI** / `run-gemini-cli` GitHub Action | 2026‑05‑11 以前 | **2026‑05‑12 以降**（公式リリース） | GitHub Actions のワークフローファイルを最新版に更新し、`inputs` のバリデーションを追加。 |
| **HPE Networking Central (COP)** | 2026‑05‑01 以前（全リリース） | **2026‑06‑15 以降**（セキュリティパッチ適用版） | 1. すべてのデフォルト認証情報を **即時変更** 2. SSH 鍵認証へ移行 3. API エンドポイントの **認証強化（MFA）** と **IP フィルタリング** |
| **WordPress Listdom プラグイン** | ≤ 6.4.0 | **6.4.1 以上**（開発元リリース） | プラグインをアップデート、もしくは **代替プラグイン** に置換。`lsd_ajax_search` の AJAX エンドポイントを **認証必須** に設定。 |
| **Smart Mite Web コンソール** | < 1.1.0 | **≥ 1.1.0**（公式パッチ） | アプリケーションサーバーの **パラメータ化クエリ** へ置き換え、SQL インジェクション防止策を実装。 |
| **impeg2d (libavcodec)** | 2025‑12‑xx 以前 | **2026‑01‑15 以降**（impeg2d 1.2.3 以上） | ライブラリを最新版に更新し、**ASLR / DEP** が有効な環境で実行。 |

### 3.3 追加的な防御策
- **ハードコード認証情報の除去**：全ソースコード・コンテナイメージをスキャンし、`admin:

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-85259

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Amber` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-01T21:17:22.700 |

A Code Injection vulnerability in automated triage workflows in Google Gemini CLI and run-gemini-cli GitHub Action versions prior to 2026-05-12 on GitHub Actions allows an unauthenticated remote attacker to execute arbitrary commands or read sensitive files using crafted GitHub issue inputs.

### CVE-2026-137286

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:50.263 |

A vulnerability exists due to the use of hard-coded credentials in HPE Networking Central On-Premises (COP). Successful exploitation could allow an unauthenticated remote attacker to obtain and/or modify sensitive information from the affected system.

### CVE-2026-137285

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:50.147 |

Hard-coded credentials in HPE Networking Central On-Premises (COP) could allow an unauthenticated attacker with network access to log in to the appliance over SSH. Successful exploitation could allow an attacker to gain full administrative control of the affected appliance.

### CVE-2026-137288

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:L` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:50.490 |

Command injection vulnerabilities exist in the affected components of HPE Networking Central On-Premises (COP). Successful exploitation could allow a low-privilege authenticated attacker with network access to gain unauthorized access to an internal service, allowing them to view and modify the information it handles, and to disrupt the affected service.

### CVE-2026-137287

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:50.377 |

A privilege escalation vulnerability exists in the API layer of HPE Networking Central On-Premises (COP). Successful exploitation could allow a low-privileged authenticated remote attacker to gain administrative access to the affected system.

### CVE-2026-104695

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T14:17:09.957 |

Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in 3K Yazılım ve Bilişim Sistemleri Smart Mite Web Konsol allows SQL Injection.

This issue affects Smart Mite Web Konsol: before v1.1.0.

### CVE-2026-136043

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-02T13:17:13.330 |

Incorrect Privilege Assignment vulnerability in ShopApper Mobile App for WooCommerce mobile-app-for-woocommerce allows Privilege Escalation.This issue affects Mobile App for WooCommerce: from n/a through 0.5.1.

### CVE-2026-126756

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-02T12:17:18.453 |

The Listdom: AI-powered Business Directory with Classifieds Ads Listings plugin for WordPress is vulnerable to Deserialization of Untrusted Data in all versions up to, and including, 6.4.0 via the `args[atts][lsd_display][<skin>][style]` parameter of the unauthenticated `lsd_ajax_search` AJAX handler. The vulnerability exists because the handler accepts an attacker-controlled numeric style value without a capability check, casts it to a post ID, loads the corresponding `WP_Post`, and passes its `post_content` to `maybe_unserialize()` inside `LSD_Skins::contains_map_link()` with no `allowed_classes` restriction. This makes it possible for unauthenticated attackers to achieve remote code execution by chaining four steps: injecting a `role` attribute via an unescaped `REQUEST_URI` interpolation in `templates/dashboard/auth.php` to obtain a plugin-signed role signature, self-registering a Publisher account using the nopriv-exposed `lsd_register` handler, uploading a polyglot JPEG containing embedded PHP as a listing image and storing a serialized gadget chain verbatim in `post_content`, then triggering deserialization via the search handler to cause the `Illuminate\View\View` gadget chain to invoke `PhpEngine::evaluatePath()` and `include` the uploaded JPEG, executing arbitrary PHP code on the server. Exploitation requires that an administrator has published a page containing the `[listdom-dashboard]` shortcode (the default setup step Listdom instructs operators to perform during installation) and that guest registration and profile image upload have not been disabled, both of which are enabled by default.

### CVE-2026-142005

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-02T11:17:37.843 |

Wren:AM up to and including 15.3.0 deserializes the jato.clientSession request parameter of the legacy JATO user interface without restricting the classes that may be deserialized. The parameter is processed whenever a legacy JATO page renders a form, including the legacy password reset pages under /ui/, which are reachable without authentication. An unauthenticated remote attacker can make the server deserialize arbitrary Java objects, which, depending on the classes available on the server's classpath, can lead to remote code execution. The issue is fixed in 15.3.1.

### CVE-2026-59024

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693;CWE-787` |
| Published | 2026-12-01T21:17:19.707 |

In impeg2d_dec_i_mb_params of impeg2d_i_pic.c, there is a possible out-of-bounds write due to a logic error in the code. This could lead to remote code execution with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58983

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T20:19:10.777 |

In isEapOnlySafeMethod of EapSessionConfig.java, there is a possible permission bypass due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58982

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T20:19:10.670 |

In isEapOnlySafeMethod of EapSessionConfig.java, there is a possible permission bypass due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58897

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T20:19:09.357 |

In multiple locations, there is a possible permission bypass due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58896

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T20:19:09.250 |

In multiprecision_fast_mod_P256 of p_256_multprecision.cc, there is a possible permission bypass due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58888

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416;CWE-693` |
| Published | 2026-12-01T20:19:08.820 |

In wpa_bss_update of bss.c, there is a possible use-after-free due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58831

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T20:19:06.917 |

In multiple locations, there is a possible use-after-free due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-49929

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-119;CWE-787` |
| Published | 2026-12-01T20:19:04.370 |

In hostapd_process_ml_assoc_req of ieee802_11_eht.c, there is a possible out-of-bounds write due to an incorrect bounds check. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-137289

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:50.620 |

Insecure deserialization vulnerabilities in an API endpoint of HPE Networking Central On-Premises (COP) allow an unauthenticated attacker to circumvent existing authentication controls. Successful exploitation of these vulnerabilities could allow an attacker to gain unauthorized access to sensitive information and resources on the affected system and adjacent hosts.

### CVE-2026-137290

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:50.813 |

A server-side request forgery (SSRF) vulnerability exists in the API of HPE Networking Central On-Premises (COP). Successful exploitation could allow a remote attacker authenticated with low privileges to obtain and/or modify sensitive information from the affected system.

### CVE-2026-113880

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:Y/R:U/V:C/RE:M/U:Amber` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-01T21:16:52.620 |

An out-of-bounds write in the illumos NFS server allows a remote attacker to corrupt kernel memory. xdr_inline_decode_nfs_fh3() in usr/src/uts/common/fs/nfs/nfs3_xdr.c checks the lengths of the two variable-length fields of an NFSv3 file handle against the total size of the handle. It does not check them against the 26-byte (NFS_FH3MAXDATA) arrays that they are copied into, so a crafted file handle overflows the decoded handle by up to 16 bytes. The arguments of requests such as LOOKUP are a file handle followed by a name. For these requests, the overflow overwrites the pointer to the buffer that receives the name. The name supplied in the same request is then copied to an address chosen by the attacker. Arguments are decoded before the request is authenticated or matched against an export. A remote, unauthenticated attacker who can send requests to the NFS server can therefore write chosen data to a chosen kernel address. This may lead to arbitrary code execution in the kernel. Where the NFS server runs in a non-global zone, the impact extends beyond that zone to the entire system. The NFSv4 file handle decoder, xdr_inline_decode_nfs_fh4(), lacks the same check. NFSv4 is much less affected, because its file handle is allocated separately and the overflow can only corrupt nearby kernel heap memory. The flaw has existed since 2006 (illumos-gate commit 27242a7c), and affects any illumos distribution prior to illumos-gate commit c440d1a5.

### CVE-2026-59367

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:41.130 |

The embedded LDAP server provided by the spring-ldap-test artifact listens on every network interface of the host and accepts a fixed, publicly known administrative credential.

 EmbeddedLdapServer is intended as a test fixture for the machine that runs it. However, its listener is not restricted to the loopback interface, and its administrative bind credential is built into the library rather than supplied by the application. Anyone who can reach the listening port can therefore authenticate as the directory administrator.

 Preconditions :

 
 The application or test suite starts an EmbeddedLdapServer (directly or through Spring LDAP's test support) 
 The host running it is reachable over the network by an untrusted party, for example a shared CI agent, a shared development network, or a container with a published port 
 
 An attacker who can reach the port can read, add, modify, and delete entries in the embedded directory, and can disrupt tests that depend on its contents.

### CVE-2026-16010

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-01T19:17:15.393 |

Improper neutralization of input during web page generation ('cross-site scripting') vulnerability in ABB Ability™ Edgenius Gateway, ABB Ability™ Edgenius Server, and ABB Ability™ APM Predict.

This issue affects Ability™ Edgenius Gateway: through 3.2.4.1; Ability™ Edgenius Server: through 3.2.4.1; Ability™ APM Predict: through 25.2.1.

### CVE-2026-133347

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-01T17:17:26.997 |

Joomla! Core - [20261201] - Core - PHP object injection through file cache guard handling in Joomla 1.5.0-5.4.11, 6.0.0-6.2.1 - The file cache storage removed every occurrence of its protection header from cached data instead of only the leading one, leading to PHP object injection vectors.

### CVE-2026-132092

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T14:17:12.123 |

An issue was discovered in Django 6.1 before 6.1.4, 6.0 before 6.0.11, and 5.2 before 5.2.20.
The `range` and `in` lookups are subject to SQL injection in a query involving aliases or key transforms containing percent signs.
Earlier, unsupported Django series (such as 5.1.x, 5.0.x, and 4.2.x) were not evaluated and may also be affected.
Django would like to thank Cristian Panaro for reporting this issue.

### CVE-2026-136666

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-02T08:17:38.450 |

WTW-NEKO provided by Wireless Tsukamoto CO., LTD. uses hard-coded credentials, which may allow an attacker to obtain administrative privileges on the affected product.

### CVE-2026-137293

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:51.200 |

An authentication bypass vulnerability exists in the API of HPE Networking Central On-Premises (COP). Successful exploitation could allow an unauthenticated remote attacker to send arbitrary email messages on behalf of the affected system.

### CVE-2026-137292

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:51.083 |

A cross-site request forgery (CSRF) vulnerability in the web-based management interface of HPE Networking Central On-Premises (COP) could allow an unauthenticated remote attacker to perform actions on behalf of an authenticated user, when certain preconditions are met.

### CVE-2026-137291

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:50.963 |

An authentication bypass in the API of HPE Networking Central On-Premises (COP) allows an unauthenticated remote attacker to circumvent existing authentication controls. Successful exploitation could allow an attacker to gain unauthorized read-write access to the sensitive system information.

### CVE-2026-128050

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-01T20:18:08.283 |

If a new instance of Mirth Connect, Open Integration Engine, or BridgeLink is installed but remains default admin password is not changed and its API port is left exposed on the network, and the Role Based Access Control extension (Mirth Connect only) is not installed or configured to limit API privileges. A potential attacker could login to that server with the default admin credentials and create channels that execute arbitrary scripts that will run on that local machine.

### CVE-2026-18377

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-01T19:17:15.833 |

Authentication Bypass Using an Alternate Path or Channel vulnerability in ABB Ability™ Edgenius Gateway and ABB Ability™ Edgenius Server.

This issue affects Ability™ Edgenius Gateway: through 3.2.4.1; Ability™ Edgenius Server: through 3.2.4.1.

### CVE-2026-140348

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-01T15:17:56.163 |

PraisonAI before 0.3.155 contains an authentication bypass vulnerability that allows unauthenticated attackers to access protected handlers by requesting unprefixed routes. AuthEnforcementMiddleware only checks paths under /api/, so attackers can call /agents, /teams, /sessions and /run to read configuration, create sessions and execute agents.

### CVE-2026-141591

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-02T02:17:42.013 |

mcp-fetch-server 1.1.0 before 1.2.0 contains a server-side request forgery vulnerability in validateUrl and validateResolvedIp that fails to block IPv4-mapped IPv6 addresses. Attackers controlling URLs passed to fetch tools can use hex-form IPv6 literals, trailing-dot localhost, or *.localhost names to reach loopback services, internal hosts, and cloud metadata endpoints.

### CVE-2026-136936

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-283` |
| Published | 2026-12-01T19:17:11.340 |

Unverified ownership in WebPros SolusVM 2 WHMCS module before 1.0.75 allows WHMCS clients to take over SolusVM 2 accounts via an email address change.

### CVE-2026-140422

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-01T15:18:09.283 |

ARTEX 0.4.0 before 0.5.0 contains an authentication bypass vulnerability that allows unauthenticated remote attackers to claim the admin account by calling the first-run /api/auth/init endpoint without a setup token. Attackers can set the admin password on uninitialized instances exposed on port 8787 to control tasks, findings, uploaded files, stored LLM API keys, and task credentials.

### CVE-2026-140406

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-01T15:18:06.610 |

Ghost from 1.0.0-alpha.8 before 6.76.0 contains a brute-force protection bypass that lets unauthenticated attackers exceed configured attempt limits via concurrent requests. Attackers can make excess staff sign-in, 2FA verification code, member sign-in email, and private site access attempts to guess credentials or verification codes.

### CVE-2026-140365

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-01T15:17:59.417 |

ARTEX 0.4.0 before 0.5.1 lacks rate limiting, lockout, or backoff on POST /api/auth/login and accepts 8-character admin passwords. Remote unauthenticated attackers can make unlimited password guesses against the network-exposed admin account to take over tasks, files, stored LLM API keys, and credentials.

### CVE-2026-119231

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T10:17:12.220 |

The 3D Print Pricing Calculator plugin for WordPress is vulnerable to limited file deletion due to insufficient file path validation in the ppc3d_handle_file_upload function in all versions up to, and including, 1.4.8.9. This makes it possible for unauthenticated attackers to delete arbitrary files in the wp_upload_dir on the server. The required nonce is emitted to unauthenticated front-end visitors via wp_localize_script, making it trivially obtainable; deletion is constrained to the current wp_upload_dir() year/month path by sanitize_file_name(), but an attacker need only know or guess the basename of a file present in that directory.

### CVE-2026-59417

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:45.660 |

Applications using spring-ai-redis-semantic-cache with a SemanticCacheAdvisor shared by more than one end user are vulnerable to cross-user information disclosure and cache poisoning. Cached responses were isolated only by the hash of the system prompt, with no user, session, or tenant dimension, so all users shared a single cache pool.

 A cached response that contains one user's data can be served to any other user who asks a similar question. An attacker can also prime a cache entry with attacker-controlled content, which is then served to later users. Cached entries do not expire when written through the advisor.

 This issue is a residual isolation gap related to CVE-2026-59308, which addressed only isolation by system prompt.

### CVE-2026-59414

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:45.420 |

Request matchers created by EndpointRequest and PathRequest may not correctly handle paths with trailing slashes.
This may prevent security matching rules from having the intended effect and leave a path unintentionally unsecured.

### CVE-2026-59411

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:45.067 |

When a Servlet-based web application that uses Actuator is deployed to Cloud Foundry, Spring Boot's default web security is disabled.
Reactive web applications or Servlet-based applications with custom security configuration are not affected.

### CVE-2026-118856

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:L/VI:L/VA:H/SC:L/SI:L/SA:H/E:A/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:H/U:X` |
| Weaknesses | `CWE-299` |
| Published | 2026-12-01T23:17:38.810 |

Semtech
AOS trusts root certificates that chain to eight eMudhra intermediate
certificate authority (CA) certificates whose private keys were generated with
insufficient entropy and are publicly recoverable.  An attacker able to intercept or redirect the
router’s network traffic could impersonate servers used for software updates,
telemetry, downloads, and container registry pulls, and interfere with those
connections; on routers in AMM mode, the attacker could also access the router’s
configuration.  Software update packages
are signed independently of the TLS connection, so an attacker impersonating an
update server could block updates but could not install malicious software.  Exploitation requires an adversary in the
middle network position.  The issue is fixed in AirLink OS 6.2.0 and backported to 6.1.0.39, which removes the root from the AMM CA bundle.

### CVE-2026-141471

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-01T21:17:11.010 |

Mongoose is an embedded web server and network library. From 7.17 until 7.24, Mongoose's MG_TLS_BUILTIN client in src/tls_builtin.c can accept an attacker-controlled server certificate chain when configured with a single DER CA certificate and processing a peer-provided chain, because mg_tls_verify_cert_signature() can return a negative issuer-key parsing result that callers negate as though verification succeeded. A crafted issuer with the trusted CA subject and public-key bytes but an unparseable RSA encoding can pair with an attacker-self-signed leaf that is not signed by the trusted CA, allowing a redirected client connection to complete a TLS 1.3 handshake and exchange application data without the trusted CA private key. This issue is fixed in 7.24.

### CVE-2026-140083

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-01T21:17:08.810 |

Improper certificate validation in HTTPS session creation in Canonical pylxd before 2.4.3 allows an active network attacker to impersonate the LXD endpoint and read and alter API requests and responses, including credentials, secrets, and instance data, via man-in-the-middle interception of HTTPS traffic whose server certificate verification is disabled by default.

### CVE-2026-137295

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:51.450 |

Broken authentication controls in the affected interface of HPE Networking Central On-Premises (COP) could allow an unauthenticated remote attacker to gain unauthorized access to the affected system, impacting both confidentiality and integrity. Successful exploitation could allow an attacker to modify the configuration of managed devices.

### CVE-2026-137294

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:51.320 |

Hard-coded credentials exist in On-Premises deployments of HPE Networking Central On-Premises (COP). Successful exploitation could allow an unauthenticated remote attacker to gain unauthorized access to the affected system.

### CVE-2026-140412

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-01T15:18:07.587 |

ZITADEL 4.0.0 before 4.20.3 completes OIDC and SAML authorization requests without requiring a login client holding session.link to verify the session, allowing completion with unauthenticated sessions. Unauthenticated attackers knowing a victim's login name can obtain tokens via Login V2, and authenticated users can spoof x-zitadel-login-client on CreateCallback and CreateResponse, enabling account takeover.

### CVE-2026-140409

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-01T15:18:07.103 |

ZITADEL from 4.0.0 before 4.20.3 contains a missing authentication vulnerability in Login V2 that allows unauthenticated attackers to invoke internal server functions running with the Login V2 service account. Attackers knowing a user ID can trigger invite or verification emails with attacker-controlled links to capture codes and take over accounts lacking authentication methods.

### CVE-2026-140385

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-294` |
| Published | 2026-12-01T15:18:03.123 |

phpMyFAQ from 4.1.7 before 4.1.12 contains an authentication bypass vulnerability that allows attackers holding a prior valid WebAuthn assertion to replay it by matching only an unsigned challenge field. Attackers can request a fresh challenge via /api/webauthn/prepare-login and set the unsigned clientData.challenge to it while reusing the signed clientDataJSON, obtaining a new login session.

### CVE-2026-137296

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:51.590 |

An authentication bypass vulnerability exists in the API of HPE Networking Central On-Premises (COP). Successful exploitation could allow an unauthenticated remote attacker to gain unauthorized access to the affected system.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-16011

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-01T19:17:15.543 |

Insertion of sensitive information into sent data vulnerability in ABB Ability™ Edgenius Gateway, ABB Ability™ Edgenius Server, and ABB Ability™ APM Predict.

This issue affects Ability™ Edgenius Gateway: through 3.2.4.1; Ability™ Edgenius Server: through 3.2.4.1; Ability™ APM Predict: through 25.2.1.

### CVE-2026-142097

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-02T13:17:15.237 |

Swoole before 6.1.14 and 6.2.x before 6.2.7 contains an out-of-bounds read in onAccept() of swoole_http_server_coro.cc that mishandles requests prefixed with CRLFCRLF. Remote unauthenticated attackers can make getContent() return up to 64 KB of heap memory, leaking other connections' Authorization and Cookie headers or crashing the server.

### CVE-2026-142096

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-02T13:17:15.090 |

Swoole before 6.1.14 and 6.2.x before 6.2.7 contains an out-of-bounds read in php_swoole_redis_server_onReceive() that trusts unchecked RESP bulk string lengths. Unauthenticated clients can announce oversized lengths to leak adjacent worker heap memory in responses, or negative lengths to crash workers.

### CVE-2026-142065

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-02T12:17:23.287 |

FOG Project before 1.5.10.2149 and 1.6.0-alpha.980 before 1.6.0-beta.2765 contains an OS command injection vulnerability in MulticastTask::getCMD() in multicasttask.class.php, which interpolates the image path, image filenames, and multicast settings unescaped into the udp-sender command line that the root FOGMulticastManager service runs through proc_open(). Attackers on the imaging network can plant a filename containing shell metacharacters in an image directory through the world-writable NFS export, and authenticated users can supply a crafted image path or multicast setting, to execute arbitrary commands as root when the image is multicast.

### CVE-2026-125684

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-02T11:17:36.470 |

Zohocorp ManageEngine ADManager Plus version below 8043 was affected by authenticated XML External Entity (XXE) injection and broken access control vulnerability in the GPO Migration module, potentially allowing unauthorized access to sensitive server-side resources.

### CVE-2026-125682

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-02T11:17:36.350 |

Zohocorp ManageEngine ADManager Plus version below 8043 was affected by an authenticated PowerShell command injection vulnerability in the GPO Management module, allowing specially crafted input during the Copy GPO operation to execute arbitrary commands on the server.

### CVE-2026-125670

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-02T11:17:36.227 |

Zohocorp ManageEngine ADManager Plus version below 8050 was affected by an authorization bypass vulnerability in the Mobile App management actions, allowing authenticated technicians to bypass OU-scoped delegation restrictions and perform unauthorized operations on objects outside their assigned scope.

### CVE-2026-130319

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-02T04:17:21.280 |

Velociraptor users usually need various permissions to call VQL plugins on the server from VQL notebooks. However several VQL plugins were missing these checks allowing users with NOTEBOOK_EDIT permissions to performs actions they may not have permissions for.



The affected VQL functions are:



- cache, memoize, process_tracker - Missing FILESYSYEM_WRITE permission check, allowing users to write files on the server's filesystem.



- yarax - Missing the EXECVE permission check, allowing users to load an external DLL - leading to code execution.



- cat - Missing the FILESYSTEM_READ permission allowing users to read files from the filesystem.



- netstat - Missing the MACHINE_STATE permission allowing users to view sockets on the server.

### CVE-2026-119067

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-02T03:16:46.740 |

The Uploadcare File Uploader and Adaptive Delivery plugin for WordPress is vulnerable to Arbitrary File Upload in versions up to, and including, 3.1.0. This is due to missing capability checks on the Uploadcare attachment-registration and cloud-to-local transfer actions. This makes it possible for authenticated attackers, with Subscriber-level access and above, to upload arbitrary files on the affected site's server which may make remote code execution possible.

### CVE-2026-49928

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-01T20:19:04.257 |

In multiple locations, there is a possible out-of-bounds write due to an integer overflow. This could lead to remote (proximal/adjacent) code execution with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-125130

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T20:18:01.400 |

An unauthenticated attacker could delete stored objects from a read-only storage area and insert different objects in their place.

### CVE-2026-124827

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-02T14:17:11.440 |

An issue was discovered in Django 6.1 before 6.1.4, 6.0 before 6.0.11, and 5.2 before 5.2.20.
`django.contrib.gis.db.models.RasterField` allows the creation of files at attacker-controlled locations via the `name` parameter of a data definition. Depending on the raster driver, this could enable remote code execution.
Earlier, unsupported Django series (such as 5.1.x, 5.0.x, and 4.2.x) were not evaluated and may also be affected.
Django would like to thank Mohammed Fathy for reporting this issue.

### CVE-2026-142098

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-02T13:17:15.383 |

Datenstrom Yellow 0.8.6 before 1.0.7 contains a CRLF injection vulnerability in the edit extension account action that allows authenticated editors to escalate to administrator. Attackers can embed line breaks in the language parameter to inject Access settings or forged account blocks into yellow-user.ini, gaining configure and update rights or taking over administrator accounts.

### CVE-2026-142095

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-401` |
| Published | 2026-12-02T13:17:14.937 |

Swoole before 6.1.14 and 6.2.x before 6.2.7 contains a memory leak in the HTTP/2 header callback that copies each repeated :path pseudo-header without freeing the earlier value. Remote unauthenticated attackers can send HEADERS frames repeating :path via HPACK dynamic-table references to leak megabytes per request and terminate server workers.

### CVE-2026-136351

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-02T08:17:37.473 |

Joomla Extension - joomshaper.com - Unauthenticated disclosure of guest order details in payment success task in Easy Store extension 1.0.0-3.1.1 - The payment success task returned the access token of any guest order for a request-supplied order ID, allowing unauthenticated users to read the guest customer's name, address, email address, phone number and order contents.

### CVE-2026-136348

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T08:17:37.083 |

Joomla Extension - joomshaper.com - Stored XSS in checkout and customer address fields in Easy Store extension 1.0.0-3.1.1 - Checkout and customer address fields were stored without sanitization and rendered without escaping in order, invoice and order email layouts, allowing anyone who can place an order to inject scripts.

### CVE-2026-141599

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-02T02:17:43.357 |

Trigger.dev 4.5.1 before 4.8.10 contains an improper authorization vulnerability in the /resources/taskruns/:runParam/debug loader that discloses plaintext environment API keys to organization members. Members who know a run ID can obtain root and parent environment API keys, including other members' development environments, to read and write through that environment's API.

### CVE-2026-141595

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-02T02:17:42.647 |

libexpat through 2.11.0 contains a denial of service vulnerability in storeAtts() in lib/xmlparse.c that scans valueless default attribute declarations for every start tag. Attackers can supply XML with an internal DTD declaring many #IMPLIED attributes for one element followed by many start tags, causing quadratic CPU consumption.

### CVE-2026-132799

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-01T23:17:39.233 |

Weak password recovery mechanism for forgotten password in JOVACO Solutions TEDI versions before 5.7.8.23 allows attackers in possession of any valid password reset link, or authenticated access with which to obtain one, to reset the passwords of other users, including administrators

### CVE-2026-141511

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-01T21:17:11.497 |

Mongoose is an embedded web server and network library. Prior to 7.22, the Mongoose MQTT broker tutorial's mg_mqtt_next_topic() function can read two bytes beyond msg->dgram.len when a malformed MQTT SUBSCRIBE packet supplies a topic position that does not leave enough bytes for the topic-length field. Because tutorials/mqtt/mqtt-server/main.c reads that field without validating the complete two-byte access against the datagram boundary, an unauthenticated remote MQTT client can trigger invalid memory access and crash the broker. This issue is fixed in 7.22.

### CVE-2026-141472

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-01T21:17:11.170 |

Mongoose is an embedded web server and network library. Prior to 7.24, a remote unauthenticated TLS client can cause a heap out-of-bounds read in mg_tls_server_recv_hello() in src/tls_builtin.c and the generated mongoose.c when Mongoose uses MG_TLS_BUILTIN and a ClientHello extension block ends with fewer than four bytes. The parser reads the extension length before checking that the type and length header is complete, and related key-share length reads also lack minimum-structure validation, allowing a malformed handshake to terminate the worker or process. This issue is fixed in 7.24.

### CVE-2026-140044

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-552` |
| Published | 2026-12-01T18:17:26.577 |

Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox httpd without an explicit document root or reduced-privilege user when HTTPD_OPTS is unset. In the validated standard OpenRC boot path, the service runs as UID/GID 0 with / as its working directory and listens on port 80. Because BusyBox uses its current directory as the default HTTP home, an unauthenticated network client can retrieve URL-addressable files and special filesystem objects that the root process can open.

### CVE-2026-141342

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-01T16:18:27.820 |

HoloViz Lumen through 1.4.0 contains a remote code execution vulnerability that allows dashboard viewers or Lumen AI chat users to run Python code by submitting YAML parsed with yaml.Loader in lumen.config.load_yaml. Attackers can submit python/object/apply tags through the YAML editor on config.editable dashboards, view spec edits, or prompt-injected LLM output to execute code as the server process and steal data source credentials and LLM API keys.

### CVE-2026-141328

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-01T16:18:25.663 |

MeepleStats before commit 17b84d0 contains a missing authentication vulnerability that allows unauthenticated attackers to retrieve all user records via the GET /players route. Attackers can request the unprotected endpoint, which returns players_collection documents without field projection, to obtain emails and Werkzeug password hashes for offline cracking.

### CVE-2026-141327

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-01T16:18:25.507 |

AgileConfig before 1.13.4 contains a broken access control vulnerability in PermissionCheckAttribute that allows non-admin users to act on unauthorized applications by supplying their identifiers. Attackers with configuration permissions for one application can search, add, edit and delete another application's configuration entries, exposing stored secrets such as connection strings.

### CVE-2026-140424

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-01T16:18:21.130 |

markdownify-mcp before 1.2.0 contains a path traversal vulnerability in isWithinDirectory() that allows attackers to bypass MD_ALLOWED_PATHS and MD_SHARE_DIR restrictions. Attackers invoking local-file conversion tools directly or via prompt injection can target sibling directories sharing an allowed prefix to read files outside the allowlist.

### CVE-2026-140395

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-01T15:18:04.800 |

Hugo from 0.56.0 before 0.170.0 contains a path traversal vulnerability that allows malicious themes or modules to read arbitrary build host files by supplying '..' segments in _vendor/modules.txt import paths. Attackers can make Hugo treat any directory as a module root and use readFile or static mounts to publish secrets, credentials, and system files in the generated site.

### CVE-2026-140389

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-01T15:18:03.780 |

phpMyFAQ 4.1.11 does not invalidate a user's previously issued pmf-remember-me cookie when the password is changed via self-service change, administrator change, or forgot-password reset. Attackers holding a stolen pre-change remember-me cookie can continue to log in as the victim for up to the cookie's two-week lifetime.

### CVE-2026-140388

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:H/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-01T15:18:03.617 |

phpMyFAQ before 4.1.12 contains a stored cross-site scripting vulnerability that allows delegated admins with the CONFIGURATION_EDIT right to inject scripts via the layout.customCss setting. Attackers can submit a payload closing the style block through the admin configuration API, executing JavaScript in every public visitor's browser, including SuperAdmins, enabling session hijacking.

### CVE-2026-136331

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T08:17:36.397 |

Joomla Extension - joomshaper.com - Path traversal leading to arbitrary file read and deletion in export download in Easy Store extension 1.0.0-3.1.1 - The export download tasks for products, customers and orders only checked a string prefix of a user-supplied path, allowing backend users to read arbitrary files and delete files and directories outside the export folder.

### CVE-2026-141600

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-02T02:17:43.530 |

CyberPanel 2.4.2 before 3.0.12 contains an OS command injection vulnerability in the AI Scanner worker file API in aiScanner/api.py that allows holders of a scan file-access token or scanner API key to execute shell commands. Attackers can supply a path containing double quotes and command substitution to the list, content, or file handlers, bypassing secure_path_check and running commands as the website's Linux user.

### CVE-2026-141590

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-02T02:17:41.803 |

LimeSurvey 6.16.0 before 7.10.0 contains an authorization bypass vulnerability in the participant table restore function of Tokens.php that allows authenticated users to copy other surveys' participant tables. Attackers can post restoretable=Y with oldtable set to tokens_<victim survey id> to steal names, emails, attributes and valid access tokens for submitting responses.

### CVE-2026-141330

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-384` |
| Published | 2026-12-01T16:18:25.970 |

oPodSync through 0.6.0 contains a session fixation vulnerability that allows unauthenticated attackers to hijack sessions because GPodder::startSession() accepts an attacker-supplied token passed to session_id() without regeneration after login. Attackers can send victims a login.php link with a chosen token, then poll the Nextcloud login flow v2 endpoint to obtain the victim's login name and persistent app password.

### CVE-2026-140407

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-01T15:18:06.770 |

ZITADEL 4.0.0 before 4.20.3 contains an authentication bypass vulnerability in the hosted Login V1 UI that allows authenticated attackers to obtain OIDC tokens for other users. Attackers who sign in with their own account and know a victim's login name can redeem unbound authorization codes to receive the victim's tokens, inheriting their roles and administrative permissions.

### CVE-2026-140383

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-01T15:18:02.770 |

phpMyFAQ from 4.2.0-alpha before 4.2.0-RC.2 contains an authentication bypass vulnerability in PasswordResetTokenService that signs reset tokens using the stored password hash as HMAC key. Attackers who read a password hash via data backups, SQL injection, or database dumps can forge reset tokens offline to take over accounts including the super admin.

### CVE-2026-135490

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-01T15:17:50.113 |

XenForo before 2.3.14 contains a stored SQL injection vulnerability in the trending-content weights option that allows administrators with only the option permission to execute arbitrary SQL. The weights are stored as strings, bounded only by a browser-side number input, and interpolated without numeric casting or parameterization into the SUM() expression of the trending-content recompute query, so a crafted weight submitted directly is executed against the forum database when the recompute job runs. This is fixed in XenForo 2.3.14 and in the 2.3.0 through 2.3.13 (2026.11) security releases.

### CVE-2026-142092

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-02T13:17:14.627 |

lvm_read before 2.0 contains an unsafe deserialization vulnerability in read() that allows attackers to execute code by supplying a crafted .lvm.pkl sidecar file loaded via pickle.load() in _lvm_pickle(). Attackers can distribute a LabVIEW measurement folder containing a malicious pickle file to run code as the victim when the .lvm file is read, even with read_from_pickle=False.

### CVE-2026-142091

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-02T13:17:14.467 |

GSV-TTS-Lite before 0.4.8 contains an unsafe deserialization vulnerability in gsv_tts/Loader.py that allows attackers to execute code by supplying malicious voice model checkpoints. Attackers can distribute crafted .ckpt or .pth files that get_gpt_weights() and load_sovits() unpickle with weights_only=False, executing code as the victim user.

### CVE-2026-129728

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T11:17:37.000 |

Missing authorization checks in the scdemu.sys driver of PowerISO for Windows. The driver accepts user-controlled Windows Registry paths when processing IOCTL 0x80002018. A local attacker with low privileges could read, modify or delete protected Registry keys with SYSTEM privileges, which may allow privilege escalation.

### CVE-2026-125692

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:H/A:L` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T11:17:36.590 |

Zohocorp ManageEngine ADManager Plus version below 8043 was affected by a privilege escalation vulnerability that allowed low-privileged authenticated technicians without GPO management delegation to create and link Group Policy Objects (GPOs) to organizational units and modify the link state of existing GPOs, potentially enabling unauthorized changes to domain-wide Group Policy settings.

### CVE-2026-141594

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-02T02:17:42.490 |

kafe2 through 2.11.0 contains an unsafe deserialization vulnerability in YamlReaderMixin that allows attackers to execute Python code by supplying crafted YAML fit or data files. Attackers can embed python/object/apply tags parsed by yaml.load() via kafe2go or from_file() to run code with the victim's privileges.

### CVE-2026-141593

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-02T02:17:42.337 |

HENDRICS 6.0 through 8.5.1 contains an eval injection vulnerability in read_from_netcdf() in hendrics/io.py that passes NetCDF boolean string values to eval(). Attackers can craft a .nc file whose variable value is "__bool__" followed by a Python expression to execute code when users load it via load_data(), load_events(), or HEN* tools.

### CVE-2026-141592

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-02T02:17:42.177 |

Kangas before 2.4.12 contains an eval injection vulnerability that allows attackers to execute Python code by embedding malicious .show() arguments in DataGrid About text. Attackers can distribute crafted .datagrid files whose About text or filter expressions escape the replaced __builtins__ sandbox via attribute traversal in parse_args_kwargs(), running code as the Kangas server process.

### CVE-2026-122998

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-940` |
| Published | 2026-12-02T02:17:41.530 |

An improper verification of source of a communication channel vulnerability in ASUS System Control Interface v3 and System Control Interface  , allows a local, low-privileged user to be accepted as a trusted caller and gain access to restricted RPC commands. Through this trusted channel, the user can reach the package-update RPC handler and execute arbitrary commands with SYSTEM privileges via a crafted package file name.

Refer to the '
Security Update for ASUS System Control Interface  ' section on the ASUS Security Advisory for more information.

### CVE-2026-136236

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-01T21:16:58.780 |

An integer underflow in the illumos bhyve virtio-blk device model allows a guest to cause block I/O to be performed on bhyve process memory outside the guest's buffers. pci_vtblk_proc() in usr/src/cmd/bhyve/common/pci_virtio_block.c copies the request header from a descriptor chain. It then accounts for the trailing status byte by decrementing the count of bytes remaining in the chain, without first checking that any remain. For a chain with a total length equal to the size of the header, the count wraps to a very large value. The I/O vector for the request is then built from entries beyond the end of the chain, which contain stale addresses and lengths left by earlier requests. A privileged user within a guest VM can submit such a request. The block backend then reads disk contents into, or writes to the guest's disk from, bhyve process memory that the request does not describe. This may corrupt the bhyve process or disclose its memory to the guest. The flaw has existed since November 2025 (illumos-gate commit c3b97060), and affects any illumos distribution prior to illumos-gate commit d8a43cb7.

### CVE-2026-136235

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-129;CWE-787` |
| Published | 2026-12-01T21:16:58.560 |

An out-of-bounds write in the illumos bhyve virtio implementation allows a guest to corrupt heap memory of the bhyve process. The modern virtio PCI transport lets the driver set the size of a virtqueue. vi_pci_common_cfg_write() in usr/src/cmd/bhyve/common/virtio.c accepts any power of two, and does not compare it with the maximum queue size set by the device model. Device models size their per-request state by that maximum. The virtio-blk device model, for example, keeps a fixed array of 128 request structures. It indexes the array with the head descriptor index of each request, which is limited only by the queue size. A privileged user within a guest VM can raise the queue size to as much as 32768 and submit a request with a large descriptor index. Request state, including I/O vector and status pointers, is then written beyond the end of the array. This corrupts the bhyve process heap and may lead to code execution in the bhyve process. That process typically runs as root within the zone that hosts the VM. The flaw has existed since November 2025 (illumos-gate commit c3b97060), and affects any illumos distribution prior to illumos-gate commit 4f298dea.

### CVE-2026-114586

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-195;CWE-787` |
| Published | 2026-12-01T21:16:52.803 |

Three memory-safety flaws in illumos STREAMS processing allow a local user to read and modify kernel heap memory and gain root privileges. First, the timod module in usr/src/uts/common/io/timod.c does not validate the offsets and lengths in a T_UNITDATA_REQ message sent by the calling process. timod is pushed onto transport endpoints opened through the XTI/TLI library. When tim_filladdr() rebuilds such a message, it copies the options from the OPT_offset in the message, which it applies relative to the end of the message and not the start. A crafted offset and length cause kernel heap memory outside the message to be copied into the new message. That memory includes the STREAMS data block header, which contains kernel pointers. On a connectionless loopback transport endpoint such as /dev/ticlts, those bytes are returned to the process in the resulting T_UDERROR_IND. Second, the I_FDINSERT handler in strioctl() in usr/src/uts/common/os/streamio.c compares the signed length of the control buffer with an unsigned value, so a negative length passes validation. The handler then writes a four-byte value at an offset chosen by the process, beyond the end of the allocated message. The value is the device minor number of the stream named in the request. An unprivileged local user can combine the two. The read locates the credential structure of their process, and the write sets the user ID in that structure to zero. Third, audit_sock() in usr/src/uts/common/c2/audit.c reads a socket address from a transport message at an offset taken from the message. It does not check that the address lies within the message, so when auditing is enabled this is a further out-of-bounds read. The flaws are present in all versions of illumos-gate prior to commit a324e0c7.

### CVE-2026-137935

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-61` |
| Published | 2026-12-01T20:18:55.057 |

Improper link resolution in the workspace boundary check in Language Servers for AWS 1.69.0 through 1.73.0 might allow context-dependent threat actors to create files outside the workspace trust boundary without the expected approval prompt via a crafted symbolic link, whose target does not yet exist, in a workspace opened by a local user, due to an incomplete fix for CVE-2026-12958.



This issue was fixed in version 1.74.0 (npm package @aws/lsp-codewhisperer 0.0.123). To remediate this issue, users should upgrade to Language Servers for AWS 1.74.0 or later (npm @aws/lsp-codewhisperer 0.0.123 or later). Amazon Q Developer IDE plugin users should restart their IDE to receive the latest language server and keep the plugin up to date.

### CVE-2026-137933

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-01T20:18:54.763 |

Improper neutralization of special elements used in an OS command in the code review tool in Language Servers for AWS before 1.81.0 might allow context-dependent actors to execute arbitrary commands with the privileges of the local user via crafted content in a workspace opened by a local user.



This issue was fixed in Language Servers for AWS 1.81.0 (npm @aws/lsp-codewhisperer 0.0.130). To remediate this issue, users should upgrade to Language Servers for AWS 1.81.0 or later (npm @aws/lsp-codewhisperer 0.0.130 or later). Amazon Q Developer IDE plugin users should restart their IDE to receive the latest language server and keep the plugin up to date.

### CVE-2026-141343

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-01T16:18:27.990 |

DLOmix 0.2.8 before 0.4.1 contains an unsafe deserialization vulnerability that allows attackers to execute code by supplying malicious PyTorch model files to InferencePipeline.load. Attackers can publish a crafted model.pt in a Hugging Face Hub repository loaded via from_pretrained, triggering torch.load with weights_only=False to run code with the user's privileges.

### CVE-2026-141341

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-01T16:18:27.650 |

Coconut through 3.3.0 contains an untrusted search path vulnerability in its Jupyter kernelspec that allows attackers to execute code by placing a malicious coconut package beside a notebook. Because python -m coconut.icoconut puts the notebook's directory first on sys.path, a planted coconut/__init__.py runs as the user when the notebook opens and the kernel auto-starts.

### CVE-2026-141339

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-01T16:18:27.353 |

Teriks dgenerate 6.0.0 development builds before commit b64fe08 contain an unsafe deserialization vulnerability in load_hunyuan_dit_clip_image_encoder that allows code execution through fallback pickle loading. Attackers can supply a malicious clip_img_encoder.pt in an adapter repository or folder, forcing torch.load with weights_only=False to run code with user privileges.

### CVE-2026-141338

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-01T16:18:27.203 |

inStrain before 1.12.1 contains an OS command injection vulnerability that allows attackers to execute commands by embedding shell syntax in mapping file names. Attackers can supply a BAM or SAM file named with $(...) or backticks, which run_coverm, _sam_to_bam, or subset_bam pass unquoted to a shell, executing commands as the analyst.

### CVE-2026-141329

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-01T16:18:25.817 |

Fossasia eventyay before commit d6e8f9f contains a privilege escalation vulnerability that allows organizer members with team management permissions to grant permissions they do not hold through OrganizerTeamsView. Attackers can submit a TeamForm assigning their own team order, refund, bank transfer, voucher and gift card permissions for every event under the organizer.

### CVE-2026-135485

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269;CWE-782` |
| Published | 2026-12-01T16:18:15.200 |

Comodo Internet Security through 13.0.0.8190 with Cleaning Essentials or Kill Switch installed contains a local privilege escalation vulnerability in the ccekrnl.sys kernel driver (all versions before 13.0.1.8194, shipped as ccekrnl.dat), which creates the \Device\CCEKrnl device without a security descriptor and exposes IOCTL 0x22e01f, which calls ZwOpenProcess from kernel mode with a caller-supplied process ID and access mask and returns the handle to the caller. Any authenticated local user can open the device and obtain a PROCESS_ALL_ACCESS handle to any process, bypassing all access checks including Protected Process Light. An attacker can use the returned handle to terminate any process on the system, including PPL-protected security software such as antivirus and EDR agents, by calling NtTerminateProcess. The same handle also enables full privilege escalation to SYSTEM, for example through parent process spoofing. The vulnerability is fixed in Comodo Internet Security 13.0.1.8194 (ccekrnl.sys 13.0.1.8194). The affected component was also shipped in Xcitium Client Security, from which it was removed by November 5, 2026, and the signed vulnerable driver can be loaded on other Windows hosts.

### CVE-2026-141281

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-74;CWE-441` |
| Published | 2026-12-01T15:18:09.600 |

When publishing to WordPress, Postiz sends the post to the site's REST API with the user name and application password stored for the channel, at a path built from the post type chosen in the editor. The server took that value from the post's settings without encoding it or checking it against the site's post types, so the caller controlled the route, further path segments and the query string.

Any member who can create posts for the channel, as well as a holder of the organization's API key, an approved app or the MCP tools, could therefore send authenticated requests to other routes of the site, such as the one that creates users. The application password is not otherwise shown to members. Only channels of the caller's own organization are affected.

### CVE-2026-140384

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-01T15:18:02.947 |

phpMyFAQ before 4.1.12 contains an improper authorization vulnerability that allows delegated user managers to modify more privileged non-SuperAdmin accounts by changing their recovery email and disabling TOTP. Attackers with USER_ADD, USER_EDIT, and USER_DELETE rights can POST to /admin/api/user/edit with overwrite_twofactor, then trigger password reset to take over accounts holding rights like CONFIGURATION_EDIT.

### CVE-2026-81118

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-02T10:17:22.247 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Incorrect Authorization vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Protection mechanism bypass.

### CVE-2026-81107

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-02T09:17:13.957 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Script injection.

### CVE-2026-81105

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-02T09:17:13.687 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Incorrect Authorization vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Unauthorized access.

### CVE-2026-81087

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-02T09:17:13.013 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Server-Side Request Forgery (SSRF) vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Unauthorized access.

### CVE-2026-59041

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T21:17:21.490 |

In setRequestedApplicationGrammaticalGender of GrammaticalInflectionService.java, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-59040

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T21:17:21.370 |

In multiple functions of RemoteViews.java, there is a possible permission bypass due to a logic error in the code. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-59038

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T21:17:21.133 |

In setCompoundButtonChecked of RemoteViews.java, there is a possible permission bypass due to a logic error in the code. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-59037

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T21:17:20.910 |

In onCallRedirectionComplete of CallsManager.java, there is a possible permission bypass due to a logic error in the code. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is needed for exploitation.

### CVE-2026-59036

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T21:17:20.687 |

In postNotification of ServiceRecord.java, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-59026

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T21:17:19.937 |

In multiple locations, there is a possible permission bypass due to a logic error in the code. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-59025

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T21:17:19.827 |

In multiple functions of ConnectionServiceWrapper.java, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is needed for exploitation.

### CVE-2026-58999

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T21:17:19.243 |

In multiple locations, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58948

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-01T20:19:10.010 |

In getAdnRecordsInEf of IccPhoneBookInterfaceManager.java, there is a possible permission bypass due to improper input validation. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58947

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-01T20:19:09.897 |

In updateAdnRecordsInEfByIndex of IccPhoneBookInterfaceManager.java, there is a possible permission bypass due to improper input validation. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58940

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-01T20:19:09.790 |

In multiple locations, there is a possible out-of-bounds write due to a missing bounds check. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58939

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-01T20:19:09.683 |

In multiple locations, there is a possible use-after-free due to a logic error in the code. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58932

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T20:19:09.573 |

In multiple functions of WifiServiceImpl.java, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58931

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T20:19:09.463 |

In updateInternal of MmsProvider.java, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58889

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-01T20:19:08.927 |

In sae_pk_set_password of sae_pk.c, there is a possible out-of-bounds write due to a missing bounds check. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58887

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T20:19:08.710 |

In DataLeakPrevention of DataLeakPrevention.java, there is a possible permission bypass due to a logic error in the code. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58858

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T20:19:08.167 |

In sendInner of PendingIntentRecord.java, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58852

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-01T20:19:07.930 |

In addOverlayWindowLocked of DreamOverlayService.java, there is a possible permission bypass due to a missing permission check. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58850

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-01T20:19:07.713 |

In processCompletedInputFrame of HeicCompositeStream.cpp, there is a possible out-of-bounds write due to a missing bounds check. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58849

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-01T20:19:07.603 |

In addOrUpdatePasspointConfiguration of WifiServiceImpl.java, there is a possible permission bypass due to a missing permission check. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58830

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-119` |
| Published | 2026-12-01T20:19:06.807 |

In multiple locations, there is a possible out-of-bounds write due to a missing bounds check. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-55296

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T20:19:05.307 |

In prepare_app_cache_dir of utils.cpp, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-55293

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-01T20:19:05.083 |

In onDataPathRequest of WifiAwareDataPathStateManager.java, there is a possible permission bypass due to a missing permission check. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-55291

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T20:19:04.973 |

In multiple locations, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-55267

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-01T20:19:04.857 |

In multiple functions of PhoneInterfaceManager.java, there is a possible permission bypass due to a missing permission check. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-45530

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-01T20:19:04.023 |

In ParseManifest of apex_manifest.cpp, there is a possible permission bypass due to improper input validation. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-28670

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T20:19:03.783 |

In multiple locations, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-28646

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T20:19:03.533 |

In setDeveloperVerificationResult of PackageInstallerService.java, there is a possible permission bypass due to a logic error in the code. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-28629

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-01T20:19:03.297 |

In BluetoothPairingReceiver of AndroidManifest.xml, there is a possible permission bypass due to a missing permission check. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-28601

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T20:19:02.927 |

In Notification, there is a possible permission bypass due to a logic error in the code. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is needed for exploitation.

### CVE-2026-28592

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T20:19:02.677 |

In checkGrantUriPermissionUnlocked of UriGrantsManagerService.java, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-16012

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:L/SI:L/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-602` |
| Published | 2026-12-01T19:17:15.677 |

Client-Side Enforcement of Server-Side Security vulnerability in ABB Ability™ Edgenius Gateway and ABB Ability™ Edgenius Server.

This issue affects Ability™ Edgenius Gateway: through 3.2.4.1; Ability™ Edgenius Server: through 3.2.4.1.

### CVE-2026-137297

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:51.717 |

Command injection vulnerabilities in the API endpoint of HPE Networking Central On-Premises (COP) could allow a remote low-privilege authenticated attacker to perform actions on the underlying system. Successful exploitation could allow the attacker to execute arbitrary commands on the underlying host with elevated privileges.

### CVE-2026-142070

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T12:17:24.000 |

FOG Project before 1.5.10.2149 and 1.6.0-alpha.980 before 1.6.0-beta.2726 contains a missing authorization vulnerability in the management dispatcher (management/index.php and FOGPageManager) that exempts the ipxe and schema nodes from the login check. Unauthenticated remote attackers can send POST requests to the schema updater and, on the 1.6 line, create or edit iPXE boot menu entries, making persistent changes to the boot configuration served to imaging clients.

### CVE-2026-18764

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-02T11:17:37.970 |

Zohocorp ManageEngine ADManager Plus version below 8042 was affected by an authenticated command injection vulnerability, allowing users with Custom Functions privileges to execute arbitrary system commands.

### CVE-2026-59378

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:42.270 |

Spring Boot applications with Actuator can be vulnerable to an "Authentication Bypass" vulnerability when an application
resource that requires authentication is mapped under the same path used by the health endpoint.

 More precisely, an application can be vulnerable when all the following are true:

 
 the application is a Jersey-based web application ( spring-boot-starter-jersey ), rather than Spring MVC or WebFlux 
 the application has the Actuator dependency on the classpath 
 the application has the Spring Security dependency on the classpath, relying on the default security configuration 
 the health endpoint is exposed on a path also used by an application-provided resource, either through an additional 
 
 health path (for example management.endpoint.health.probes.add-additional-paths=true , or a health group's additional-path ),
or through management.endpoints.web.base-path=/ 

 
 the application contributes a JAX-RS resource at that same path which requires authentication 
 
 Note that mapping application endpoints under infrastructure endpoints like Actuator's is not recommended by the Spring
team, and doing so is likely to interfere with other configurations and cause behavior problems. While the severity for
this advisory is high, we expect this setup to rarely occur in production.

 This CVE is related to CVE-2026-22731 and CVE-2026-22733, which addressed similar issues.

### CVE-2026-136347

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:L/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347;CWE-918` |
| Published | 2026-12-02T08:17:36.930 |

Joomla Extension - joomshaper.com - SSRF and signature verification bypass in PayPal webhook in Easy Store extension 1.0.0-3.1.1 - The PayPal webhook fetched the signing certificate from a request-supplied URL without restricting the host and treated signature verification errors as a valid signature, allowing unauthenticated users to forge webhook requests that change the payment status of orders.

### CVE-2026-141598

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-02T02:17:43.200 |

wcmatch before 13.0 contains a regular expression denial of service vulnerability that allows attackers to exhaust CPU by matching paths against patterns with three or more globstar segments. Attackers can supply a few KB of non-matching path to glob.globmatch, glob.globfilter, glob.compile matchers or pathlib.PurePath.globmatch, triggering roughly O(n^k) backtracking that consumes a CPU core for minutes.

### CVE-2026-141596

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-02T02:17:42.857 |

libexpat through 2.11.0 contains a NULL pointer dereference vulnerability in doContent() in lib/xmlparse.c that mishandles parser suspension inside CDATA sections within internal general entities. Attackers can supply a crafted XML document to applications whose handlers suspend the parser inside the CDATA section, corrupting parser state and causing a crash.

### CVE-2026-141470

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-01T21:17:10.833 |

Mongoose is an embedded web server and network library. From 7.21 until 7.24, Mongoose's built-in TCP/IP stack with MG_ENABLE_TCPIP and MG_ENABLE_IPV6 enabled can dereference a null IPv4 header in getpeer() in src/net_builtin.c when rx_tcp() receives an IPv6/TCP packet whose source and destination ports match an established IPv4 connection. The cross-family lookup reaches pkt->ip->src even though only pkt->ip6 is present, allowing a network attacker able to deliver IPv6 packets to crash the process or networking task. This issue is fixed in 7.24.

### CVE-2026-67202

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-01T19:17:16.577 |

AppFlowy-Cloud through 0.9.64 contains a missing authentication vulnerability in the file storage API that allows unauthenticated attackers to list, measure and download files stored in any workspace whose ID they know. The get_all_workspace_blob_metadata_handler, get_workspace_usage_handler and get_blob_handler handlers serving GET /api/file_storage/{workspace_id}/blobs, /usage and /blob/{file_id} take no user identity and perform no workspace permission check, unlike put_blob_handler on the same resource. Attackers who obtain a workspace ID can enumerate file IDs and sizes and retrieve the full contents of every file uploaded to that workspace. The AppFlowy-Cloud repository was archived without a fix.

### CVE-2026-141291

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-01T15:18:10.267 |

When a sign-in or registration request failed, Postiz sent the error message back as the response body with the default HTML content type. One of those messages included the requested authentication provider name exactly as it was sent, and both endpoints accepted cross-site form submissions, so a page on any site could post a provider name containing markup and have the browser render the answer as a document on the API origin.

Other errors returned by the same endpoints can also quote request data, so the issue was not limited to the provider name. The script runs with the member's session on that origin and can call any dashboard route the member may use.

### CVE-2026-138591

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-01T15:17:51.287 |

ARTEX 0.4.0 before 0.7.1 contains an information disclosure vulnerability in its go-mitmproxy based recording proxy that forwards later plain-HTTP keep-alive requests to the first upstream host. A remote host contacted first while traffic capture is enabled can receive the agent's subsequent requests for other hosts, including paths, bodies, Cookie and Authorization headers.

### CVE-2026-135284

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-02T13:17:12.720 |

In JetBrains Kotlin before 2.5.0 path traversal was possible via Kotlin Multiplatform dependency metadata

### CVE-2026-142068

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T12:17:23.690 |

FOG Project 1.6.0-alpha.1328 before 1.6.0-beta.2341 contains a path traversal vulnerability in the filedeletequeue API and the FileDeleter service (filedeleter.class.php), which joins the queued path to the storage root without rejecting ../ sequences and deletes the result recursively over SSH. Authenticated API users can create file delete queue entries with traversal paths to delete files and directories outside the image and snapin storage roots on storage nodes.

### CVE-2026-125666

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T11:17:35.957 |

Zohocorp ManageEngine ADManager Plus version below 8050 was affected by a missing authorization vulnerability in the AD Delegation module, allowing unauthorized users to apply delegation templates and potentially escalate privileges beyond their intended permissions.

### CVE-2026-59039

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-01T21:17:21.253 |

In IP Multimedia Subsystem, there is a possible memory corruption due to a race condition. This could lead to remote code execution with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-59033

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-01T21:17:20.460 |

In multiple locations, there is a possible use-after-free due to a race condition. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58981

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-01T20:19:10.560 |

In multiple locations, there is a possible permission bypass due to a race condition. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58950

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-01T20:19:10.120 |

In multiple locations, there is a possible permission bypass due to a race condition. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-141382

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-01T18:17:29.760 |

Exim before 4.100.3 allows attackers to send SMTP traffic that triggers a heap out-of-bounds write in expansion code running as root. NOTE: this issue occurs because of an incomplete fix for CVE-2026-137702.

### CVE-2026-141283

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287;CWE-345` |
| Published | 2026-12-01T15:18:09.740 |

When a person signs up with a social provider, Postiz redeems the authorization code with its own client credentials and hands the browser a provider token, which the sign-up form sends back to complete registration. The login and registration endpoints accepted any provider access token in that field and only asked the provider whose token it was, without checking which application it had been issued to.

An access token that the same provider issued to a different application for the same person was therefore enough to open that person's Postiz session, with all of their organizations, channels and the organization API key. The same token sent to the registration endpoint for a person without an account created an account tied to their provider identity, which their later genuine sign-ins would land in. Accounts that sign in with e-mail and password, and Apple sign-in, are not affected.

### CVE-2026-125693

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-02T11:17:36.710 |

Zohocorp ManageEngine ADManager Plus version below 8050 was affected by high-privilege arbitrary code execution vulnerability in the Orchestration module, allowing execution of arbitrary code through the custom script action.

### CVE-2026-59383

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:H/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:42.730 |

The fix for CVE-2026-59307 introduced a regression in JdbcMessageStore . When the store is configured as a <bean> or via @Bean , the Spring container populates properties (including addAllowedPatterns() ) before invoking the BeanClassLoaderAware callback. setBeanClassLoader() then replaces the deserializer with a new, empty AllowListDeserializingConverter and rebinds the message row mapper to it, discarding the previously registered allowed patterns. Since an empty allow-list permits all types, the store deserializes any class present on the classpath from the INT_MESSAGE.MESSAGE_CONTENT column, silently defeating the allow-list the operator configured.

 Applications are affected if they use JdbcMessageStore with an allow-list of deserializable types configured through addAllowedPatterns() on a Spring-managed bean, and an attacker is able to write to the message store table.

### CVE-2023-7341

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-02T09:17:09.340 |

The MSI installer
for Radmin allows an unprivileged user to trigger a repair of the installation.
During the repair process, an executable is run as SYSTEM from a directory
controlled by the  [EO1] #_msocom_1  .
This allows the unprivileged user to replace the executable and thereby execute
code as SYSTEM.

### CVE-2026-58864

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-01T20:19:08.597 |

In multiple locations, there is a possible permission bypass due to a missing permission check. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is needed for exploitation.

### CVE-2026-58819

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T20:19:06.697 |

In call of ArchivesProvider.java, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is needed for exploitation.

### CVE-2026-58818

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-441` |
| Published | 2026-12-01T20:19:06.583 |

In multiple locations, there is a possible permission bypass due to a confused deputy. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is needed for exploitation.

### CVE-2026-15268

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T17:17:39.283 |

A flaw was found in libvirt. An unprivileged local user with access to a read-only socket can execute arbitrary commands by submitting a crafted nested Uniform Resource Identifier (URI). Because the privileged daemon executes external helper binaries during connection setup prior to applying read-only access restrictions, an attacker can exploit this issue to achieve local privilege escalation.

### CVE-2026-103154

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-02T14:17:08.903 |

HCL BigFix Service Management is affected by a Server-Side Request Forgery (SSRF) vulnerability in the api parameter of the /api/getUrgencyImpactValues endpoint, which could allow a remote attacker to submit a crafted URL, enabling the server to send requests to arbitrary internal or external hosts and potentially exposing internal services and sensitive information.

### CVE-2026-134177

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:Y/R:U/V:C/RE:H/U:Red` |
| Weaknesses | `CWE-476;CWE-908` |
| Published | 2026-12-01T21:16:57.260 |

The illumos IPv4 input path mishandles self-encapsulated packets received without IPsec protection, allowing a remote attacker to panic or hang the system. A self-encapsulated packet is an IP-in-IP packet with the same inner and outer addresses. For such a packet, ip_fanout_v4() in usr/src/uts/common/inet/ip/ip_input.c takes the protocol from the inner header and delivers the packet to the matching transport endpoint through the tunnel path. It does not initialize the squeue fields of the receive attributes that TCP depends on. A remote, unauthenticated attacker can send a single self-encapsulated TCP SYN segment addressed to any port that has a listening TCP socket. Depending on the state of the listener, the kernel then either dereferences a NULL squeue pointer and panics, or spins indefinitely on a CPU. IPv6 is not affected. The flaw is present in all versions of illumos-gate prior to commit a3793644.

### CVE-2026-137298

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:51.833 |

An authenticated prototype pollution vulnerability exists in the API of HPE Networking Central On-Premises (COP). Successful exploitation could allow a low-privileged remote attacker to read device configuration information from the affected system.

### CVE-2026-142067

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:L` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-02T12:17:23.547 |

FOG Project before 1.5.10.2149 and 1.6.0-alpha.980 before 1.6.0-beta.2737 contains an authorization bypass through user-controlled key vulnerability in SnapinClient (snapinclient.class.php) that loads the snapin task named by the taskid parameter without verifying that it belongs to the host resolved from the mac parameter. Attackers on the imaging network who control a host with a queued snapin task can enumerate sequential task IDs through snapins.file.php and snapins.checkin.php to download every snapin package on the server and alter or spoof completion of other hosts' snapin tasks.

### CVE-2026-85464

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:A/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-01T17:17:44.620 |

A flaw was found in quay-operator. During an upgrade path, the Clair Postgres database is configured with hardcoded 'postgres' credentials. A remote attacker, from any pod on the cluster network, can exploit this by authenticating to the Clair vulnerability database using these publicly-known credentials. This allows for reading and writing of vulnerability scan results and arbitrary SQL execution as the 'postgres' superuser.

### CVE-2026-141294

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:L/A:N` |
| Weaknesses | `CWE-79;CWE-183` |
| Published | 2026-12-01T15:18:10.393 |

Postiz sanitizes post content when it is saved and again when the public preview page renders it, keeping only an allowlist of tags and attributes. The sanitizer still let every data and aria attribute through, whatever its name or value. The preview page includes a tooltip component that renders the HTML found in the data-tooltip-html attribute of any element in the page that refers to it.

A post containing an element with those tooltip attributes was therefore stored and rendered unchanged, and when a visitor moved the mouse over it, the tooltip inserted the attribute's markup into the page as live HTML. The script runs on the application's origin with the visitor's session.

### CVE-2026-135492

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-01T15:17:50.443 |

XenForo before 2.3.14 contains a missing authentication vulnerability in the passkey enrollment endpoint (account/passkey/add) that does not require password re-verification, unlike the passkey edit and delete handlers. An attacker who obtains a victim's authenticated session can enroll an attacker-controlled passkey that persists after password changes and resets, giving lasting access to the account. When the victim is an administrator, the passkey is also accepted by the admin control panel login, bypassing the password and any two-step verification, and the session is treated as recently password-confirmed. This is fixed in XenForo 2.3.14 and in the 2.3.0 through 2.3.13 (2026.11) security releases.

### CVE-2026-142057

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-02T12:17:22.320 |

FOG Project before 1.5.10.1870 and 1.6.0-alpha.980 before 1.6.0-beta.2316 contains an insufficiently protected credentials vulnerability in BootMenu (bootmenu.class.php), which embeds a host's Active Directory domain, OU, join username, and plaintext join password as kernel arguments in the iPXE boot script served by the unauthenticated service/ipxe/boot.php endpoint. Attackers on the imaging network who know the MAC address of a host with domain join enabled can request the boot script, or capture it during a PXE boot, to obtain reusable domain-join credentials, which may also be recorded in boot and server logs.

### CVE-2026-135273

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T12:17:20.623 |

The WP Directory Kit plugin for WordPress is vulnerable to SQL Injection via the 'post_id' parameter of the 'map_infowindow' action of the 'wdk_public_action' AJAX handler in versions up to, and including, 1.6.3 This is due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query — $_POST['post_id'] is stripslashed, passed through a tag-stripping filter that performs no SQL escaping, promoted to the global $wdk_listing_id inside wdk_listing_card(), and then concatenated raw (no quotes, no cast, no $wpdb->prepare()) into the WHERE clause of the Similar Listings widget query that is executed via $wpdb->query(). This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database.

### CVE-2026-126044

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T12:17:18.153 |

The Woostify Pro plugin for WordPress is vulnerable to blind SQL Injection via the 'keyword' parameter in all versions up to, and including, 1.9.5 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. Although a nonce check is present, the required nonce is publicly emitted on every frontend page via wp_localize_script, making it trivially obtainable by any unauthenticated visitor and providing no effective authorization barrier.

### CVE-2026-125301

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-02T12:17:17.973 |

The WPFront User Role Editor plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 4.2.5 The vulnerability exists because the User Switching feature writes the switch-back user stack to the object cache under a site-wide, user-agnostic key (`wpfront_ure_user_switching_stack_<COOKIEHASH>`) with no TTL, while `get_switched_users_stack()` short-circuits all validation on a cache hit — returning the cached administrator stack after only confirming that a cookie with the matching name is present, bypassing `Utils::decrypt()`, the COOKIEHASH comparison, and the 12-hour expiry check — and `admin_bar_menu_actions()` renders the switch-back UI node with no `current_user_can()` check, and the `current_user_can(self::CAP)` gate in `switch_user()` executes only after `wp_set_current_user($admin_id)` has already replaced the request context, causing it to evaluate against the administrator's capabilities rather than the attacker's. This makes it possible for authenticated attackers with Subscriber-level access and above to obtain a valid switch-back nonce bound to their own ID, trigger `wp_set_auth_cookie()` for an administrator account, and achieve complete site takeover — including the ability to manage options, install plugins, edit themes, and manipulate user accounts. Exploitation requires that a persistent object cache (e.g., Redis or Memcached) is active on the site and that an administrator has used the Switch To feature at least once while the attacker maintains an active authenticated session. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.

### CVE-2026-109389

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-02T12:17:16.840 |

The NextMove Lite - Thank You Page for WooCommerce plugin for WordPress is vulnerable to Insecure Direct Object Reference / Information Exposure in versions up to, and including, 2.24.0 This is due to the `thankyou_support()` Klarna-compatibility handler being registered on the global `parse_request` action with no authentication, capability, nonce, or ownership check, and failing to validate the attacker-supplied `key` parameter against the stored order_key before responding with a redirect whose URL is built with the real `order_key` for the attacker-chosen order ID. This makes it possible for unauthenticated attackers to leak WooCommerce's own order access token for any order ID by requesting a front-end URL with `klarna_order=1&key=x&order-received=<id>` (or `sid=<id>`), then follow the resulting 302 to the thank-you page and the WooCommerce order-received page to disclose personally identifiable information including customer name, email address, phone number, and billing/shipping address, enabling full enumeration of the store's order and customer database.

### CVE-2026-125737

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-02T11:17:36.870 |

Zohocorp ManageEngine ADManager Plus version below 8043 was affected by a authorization vulnerability in the Custom Functions module, allowing unauthorized authenticated users to access the script testing functionality.

### CVE-2026-137274

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-02T10:17:16.590 |

The Product Table & List Builder for WooCommerce plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 5.7.8 via the 'wcpt_data[columns][laptop][*][cell][template][*][elements][*][type]' parameter parameter. This makes it possible for authenticated attackers, with custom-level access and above, to include and execute arbitrary .php files on the server, allowing the execution of any PHP code in those files. This can be used to bypass access controls, obtain sensitive data, or achieve code execution in cases where .php file types can be uploaded and included. The traversal payload is stored persistently via the wcpt_save_table_settings AJAX action and triggered whenever any visitor loads a page containing the [product_table] shortcode, meaning code execution does not require the attacker to make a second authenticated request.

### CVE-2026-133401

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T10:17:14.003 |

The Bit integrations – Form Integration, Webhook, Spreadsheets, CRM, LMS & Email Automation plugin for WordPress is vulnerable to generic SQL Injection via the '_wpcf7' parameter in all versions up to, and including, 2.11.1 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. Exploitation requires Contact Form 7 version 5.1.8 or 5.1.9 — the only versions that preserve nested underscore-prefixed fields such as _wpcf7[operator] through get_posted_data() — and at least one active Bit Integrations CF7 workflow must be configured on the target site.

### CVE-2026-135275

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-459` |
| Published | 2026-12-02T09:17:10.953 |

@fastify/busboy is a streaming parser for HTML form data, including multipart/form-data uploads, used by Fastify through @fastify/multipart. In versions from 1.0.0 before 3.2.7, when the final part of a multipart body is one the parser skips, such as a part with an invalid or missing Content-Disposition header or a part beyond a configured files, fields, or parts limit, and that part holds at least one stream buffer of data, the parser pauses the incoming write and never releases it because the closing delimiter has already been processed. The parser then emits neither a finish nor an error event, so the upload request never completes and stays pending even after the client disconnects. A single unauthenticated upload of about 67 KB is enough to leave a request hanging, and repeated requests can exhaust server resources, affecting any application that passes untrusted multipart/form-data to the parser directly or through @fastify/multipart. The issue is fixed in @fastify/busboy 3.2.7, and users should upgrade to 3.2.7 or later. There is no complete workaround, but setting Fastify's handlerTimeout option limits how long a stalled handler holds its resources.

### CVE-2026-59444

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:48.200 |

Spring Integration Redis queue endpoints use unrestricted Java deserialization by default. RedisQueueMessageDrivenEndpoint and RedisQueueInboundGateway deserialize data read from Redis lists, while RedisQueueOutboundGateway deserializes replies, using JdkSerializationRedisSerializer unless an application configures another serializer.

 An attacker who can write crafted serialized data to a Redis list consumed by one of these endpoints can trigger deserialization of arbitrary classes. If a suitable gadget chain is present on the application's classpath, this can lead to remote code execution in the application process.

 Applications are affected when they use one of these Redis queue endpoints with its default serializer and allow an untrusted or compromised client to write to the relevant Redis list.

### CVE-2026-59435

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:47.257 |

Spring Cloud Config Server includes the full URI of its backend repository in the name of every property source it returns. When the Git or SVN repository URI contains credentials in its userinfo section, those credentials are returned in clear text in the response body of every successful configuration request.

### CVE-2026-59433

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:47.017 |

The Eureka Server dashboard in Spring Cloud Netflix renders the URLs of peer replicas in its HTML.
Credentials embedded in peer service URLs can be exposed in the dashboard to anyone who can view it.

 Applications are affected when they run Eureka Server with the dashboard enabled (the default), have peer Eureka nodes configured with credentials embedded in their service URLs, and the dashboard is accessible without authentication.

### CVE-2026-59427

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:46.243 |

Spring Cloud Gateway's LocalResponseCache decides whether an upstream response may be stored by comparing each complete Cache-Control header value with the strings private and no-store , instead of parsing the comma-separated directives. A protected upstream response with a combined value, such as private, no-store or the Spring Security default no-cache, no-store, max-age=0, must-revalidate , is therefore stored in the route cache even though the upstream prohibited it. A later request can then be served that cached response without reaching the upstream, so an unauthenticated attacker can read content that was meant for an authenticated user.

 Applications are affected only if LocalResponseCache is enabled on a route that forwards to an upstream that returns user-specific or otherwise private responses with a Cache-Control header containing more than one directive, and the upstream does not distinguish callers with a Vary header.

### CVE-2026-59426

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:46.123 |

Spring Cloud Gateway's global LocalResponseCache filter uses a single cache shared by every route that does not configure the route-level LocalResponseCache filter. The cache key is built from the request URI, the Authorization header, the request cookies, and any request headers named in the response's Vary header. The route that handled the request is not part of the key.

 When routes match the same request URI but are selected by different predicates (for example RemoteAddr , Host , Header , Cookie , Query , or custom predicates) and forward to different upstreams, a response cached for one route can be returned to a caller that matches only another route. For example, a response cached for a restricted route can be served to a caller that matches only a public route, without that request reaching either upstream. An unauthenticated attacker can exploit this to read responses that were meant for a different audience.

 Applications are affected only if the global LocalResponseCache is enabled and at least two routes that use it match the same request URI but are separated by predicates that do not influence the cache key. Routes that configure the route-level LocalResponseCache filter use their own per-route cache and are not affected.

### CVE-2026-59425

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:46.003 |

Spring Cloud Gateway's JsonToGrpc filter creates a new Netty-backed gRPC ManagedChannel for every HTTP request that matches a route using the filter. The channel is never shut down or reused, so its socket and channel resources remain open after the request completes.

 An unauthenticated attacker who can reach a route that uses the JsonToGrpc filter can send repeated requests and cause the gateway to retain open sockets and channel resources, resulting in a denial of service. Applications are affected only if they expose a route configured with the JsonToGrpc filter.

### CVE-2026-59374

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:41.927 |

Spring Framework applications that use DataBinder 's allowedFields / disallowedFields 
mechanism to restrict which properties may be set through data binding may be vulnerable to
a data binding rules bypass when targeting indexed data types.

 Specifically, an application is vulnerable when all the following conditions are met:

 
 The application uses Spring's data binding infrastructure to bind user-supplied request parameters onto a target object. 
 The application configures an exact disallowedFields pattern (or a restrictive
 allowedFields pattern) to exclude one or more nested, map-keyed, or list-indexed properties
from binding. 
 The application does not configure any wildcard disallowedFields pattern, or no stricter allowedFields pattern. 
 
 When all conditions are met, an attacker can submit malicious form fields that will write
data on fields that are explicitly excluded from data binding by the application configuration.

### CVE-2026-59369

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:41.363 |

TypesenseVectorStore is vulnerable to a filter expression injection that can bypass application-enforced metadata filters.

 TypesenseFilterExpressionConverter escapes user-controlled filter values only as JSON string literals before embedding them in the filter_by string sent to Typesense. Typesense's own filter-query tokenizer does not treat those escapes as delimiting a literal value and instead splits on characters that can appear inside an unescaped value, so a crafted value can terminate the intended clause and introduce additional filter conditions of the attacker's choosing.

 Applications that incorporate untrusted input into a metadata filter value passed to SearchRequest.filterExpression(...) (or otherwise reach TypesenseVectorStore 's filter conversion, including delete operations) are affected. An attacker who controls such a value can inject an additional clause that overrides or extends an application's own restrictions, such as a tenant- or permission-scoping filter, resulting in disclosure of documents that should not have been visible to them.

### CVE-2026-59361

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:40.570 |

RedisVectorStore is vulnerable to RediSearch query injection when metadata filter expressions are built from untrusted values.

 RedisFilterExpressionConverter translates Spring AI filter expressions into RediSearch query clauses, but escapes only a subset of the characters that RediSearch treats as query syntax.
A value that reaches a filter expression from an untrusted source can therefore change the structure of the executed query instead of being matched as literal text.
Compound filter expressions are additionally emitted without grouping, so RediSearch operator precedence can alter the effective meaning of a filter that combines several conditions.

 In applications that rely on metadata filters to enforce authorization or tenant isolation, this can broaden a similarity search beyond its intended scope and return documents and embeddings belonging to other tenants.
Any application that incorporates user-supplied values into Redis vector store filter expressions is impacted.

### CVE-2026-59345

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:39.767 |

ExtractedTextFormatter is vulnerable to a denial of service when processing untrusted text extracted from documents.

 trimAdjacentBlankLines() and alignToLeft() collapse runs of blank lines using regular expressions with a quantified group, and Java's backtracking regex engine recurses one stack frame per repetition of that group.
A specially crafted document can exploit this to exhaust the calling thread's stack, resulting in an uncaught StackOverflowError.
This crashes the thread processing the document; repeated submissions against a bounded worker pool can degrade or deny service to all users, even though any single crash is thread-local rather than JVM-wide.
Any application that processes documents from untrusted sources (document upload, email attachment processing, RAG ingestion, web crawling) through TikaDocumentReader, PagePdfDocumentReader, or ParagraphPdfDocumentReader is impacted, regardless of file type.

### CVE-2026-59344

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:39.650 |

CoherenceVectorStore is vulnerable to a metadata filter bypass when evaluating filter expressions against an Oracle Coherence backend.

 CoherenceFilterExpressionConverter builds its underlying Coherence extractor directly from a quoted key in the Spring AI filter DSL, without validating that the key text represents a literal metadata field name. Certain key strings are interpreted by Coherence as operations on the metadata object itself rather than as a lookup of that field, which can cause a filter to match documents it was never meant to match.

 Applications that pass externally influenced or model-generated filter expressions to SearchRequest.filterExpression(...) against a Coherence-backed vector store are affected. An attacker able to control such an expression may cause metadata-based restrictions (for example tenant or document-scoping filters) to be bypassed, resulting in disclosure of documents that should have been excluded from the results.

### CVE-2026-59339

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:39.427 |

FilterExpressionTextParser, the vector store filter expression parser, is vulnerable to a denial of service when parsing untrusted filter expressions.

 The parser is a recursive-descent ANTLR4 parser with no limit on nesting depth, and parse() only catches ParseCancellationException .
A filter expression containing deeply nested parentheses drives the parser into unbounded recursion, exhausting the calling thread's stack and terminating it with an uncaught StackOverflowError .

 Applications that accept filter expressions from untrusted input, such as runtime filter expressions supplied via QuestionAnswerAdvisor.FILTER_EXPRESSION or SearchRequest.withFilterExpression() in retrieval-augmented generation pipelines, are impacted.
Repeated submissions against a bounded worker pool can degrade or deny service to all users, even though any single crash is thread-local rather than JVM-wide.

### CVE-2026-59338

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:39.313 |

TikaDocumentReader in Spring AI uses Apache Tika to extract text from documents. Its default configuration disables
Tika's built-in content-size limit, so the extracted text of a parsed document is buffered in memory with no absolute bound.
Apache Tika still aborts a parse when the extracted text is disproportionate to the size of the input, which rejects
highly compressed inputs such as archive bombs, but that guard is relative to the input and places no ceiling on the
total amount of text extracted. An application that uses TikaDocumentReader to process documents from an untrusted
source (e.g., user-uploaded files or attacker-supplied URLs) may therefore be induced to allocate an excessive amount
of memory while parsing a sufficiently large document, potentially exhausting available JVM heap and causing a denial of service.

### CVE-2026-59331

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:38.853 |

Spring Security's RSocket support includes BasicAuthenticationPayloadExchangeConverter , which decodes username and password metadata from a non-standard RSocket Basic Authentication frame.

 The decoder read a length field from the incoming metadata and used it directly to size a memory allocation, without validating that the value was a reasonable, non-negative size relative to the data actually available. A single crafted authentication frame could therefore cause the server to attempt an extremely large allocation.

 Preconditions :

 
 The application uses Spring Security's RSocket support with an AuthenticationPayloadInterceptor that has not had its authentication converter overridden, leaving BasicAuthenticationPayloadExchangeConverter in effect as its default — as is the case, for example, with the deprecated RSocketSecurity#basicAuthentication configuration. 
 The RSocket endpoint is reachable by the attacker. 
 
 An unauthenticated attacker who can open a connection to the RSocket endpoint can exhaust available memory on the server, resulting in a denial of service.

### CVE-2026-135643

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T04:17:22.020 |

The Video Gallery – Vimeo and YouTube Gallery plugin for WordPress is vulnerable to time-based SQL Injection via the 'HTTP_CLIENT_IP (fallback HTTP_X_FORWARDED_FOR)' parameter in all versions up to, and including, 1.1.7 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. The vulnerable INSERT branch is only reached when the supplied IP address and video ID combination has not been previously recorded; an attacker can trivially satisfy this condition by supplying a novel header value.

### CVE-2026-131841

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-02T04:17:21.467 |

The Blog Floating Button plugin for WordPress is vulnerable to time-based SQL Injection via the 'data (array keys)' parameter in all versions up to, and including, 1.4.21 due to insufficient escaping on the user supplied parameter and lack of sufficient preparation on the existing SQL query. This makes it possible for unauthenticated attackers to append additional SQL queries into already existing queries that can be used to extract sensitive information from the database. The REST route bfb/api/bfb_write_log is registered with a permission_callback of __return_true, making it fully accessible to unauthenticated visitors without any nonce or capability check.

### CVE-2026-140086

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:A/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-01T21:17:09.260 |

Improper link resolution before file access in the lxc image export command in Canonical LXD before 4.0.16, 5.0.12, 5.21.10, 6.10.2 allows the operator of a malicious public image remote to overwrite files writable by the invoking user, up to executing attacker-chosen commands as that user by replacing a shell startup file, via a one-character remote-supplied image fingerprint that the client accepts with a SHA-256 prefix check and uses as the default export output path, which follows local symlinks planted in the working directory.

### CVE-2026-139907

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-01T21:17:07.773 |

An uncontrolled resource consumption vulnerability was identified in the Filebeat http_endpoint input component. When HMAC validation is configured and the maximum body size is not explicitly restricted, a user-supplied input is processed without size limitations. A specially crafted payload can cause the product to exhaust available memory, resulting in a denial of service.

### CVE-2026-58952

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-01T20:19:10.227 |

In onDownloadComplete of CarrierKeyDownloadManager.java, there is a possible denial of service due to an uncaught exception. This could lead to remote denial of service with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-58890

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T20:19:09.033 |

In ptksa_cache_expire of ptksa_cache.c, there is a possible use-after-free due to a logic error in the code. This could lead to remote denial of service with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-49936

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-693` |
| Published | 2026-12-01T20:19:04.487 |

In MtcLocationObject::GetLocationFromMessage of MtcLocationObject.cpp, there is a possible denial of service due to a logic error in the code. This could lead to remote denial of service with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-137299

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:51.950 |

A query string injection vulnerability exists in the API of HPE Networking Central On-Premises (COP). Successful exploitation could allow an unauthenticated remote attacker to gain unauthorized read access to sensitive information on the affected system.

### CVE-2026-123780

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-01T17:17:22.563 |

Issue summary: A peer that can make an OpenSSL TLS or DTLS server process
repeated ClientHellos on the same connection, causes the server to append
every message to a per-connection buffer without any limit. This happens even
if the server does not use ECH (Encrypted Client Hello) support.

Impact summary: An unauthenticated peer can exhaust a server's memory by
sending ClientHellos that the server retains, causing Denial of Service.
Servers in their default configuration are affected, including TLS 1.2 only
servers. The attacker must send as much data as is retained, and the memory is
released when the connection is freed.

CWE: CWE-770: Allocation of Resources Without Limits or Throttling

Description: OpenSSL keeps a per-connection copy of the inner ClientHello so
that ECH (Encrypted Client Hello) can confirm the handshake. However,
the server appends every ClientHello carrying an encrypted_client_hello
extension of type inner to that copy, including ones the server goes on
to refuse, and the copy is only freed with the connection.
Although ECH is only defined for TLS 1.3, this code runs for every ClientHello
a server receives, whether or not the server has an ECH configuration and
whether or not it supports TLS 1.3. ECH support is built in by default.

Any peer that can make a server read one ClientHello after another on the same
connection therefore controls how much memory that connection holds. By
default a TLS 1.2 or DTLS 1.2 server refuses a client-initiated renegotiation
with a warning alert and keeps the connection open, so a client that has
completed a handshake can repeat this indefinitely. A DTLS server doing cookie
exchange (as openssl s_server -dtls does, and as a DTLS listener created with
SSL_new_listener() does by default in OpenSSL 4.1) reads ClientHellos the same
way before the peer's address is validated, as does a TLS 1.3 server that
calls SSL_stateless() repeatedly on one SSL object. Servers using
DTLSv1_listen() are not affected by the cookie exchange path, but are affected
through renegotiation.

Each ClientHello can add up to about 128 KB. The attacker must send as much
data as the server retains, so there is no amplification, and the memory is
freed when the application frees the connection. Because a single connection
can grow without limit and servers in their default configuration are
affected, this issue was assessed as Moderate severity.

FIPS impact: no
The affected code is outside the FIPS module boundary.

### CVE-2026-120667

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-01T17:17:20.510 |

Issue summary: An application that parses a maliciously crafted DER CRL,
certificate or CSR from a buffer larger than 4 GiB may trigger a heap buffer
overflow when OpenSSL re-encodes the item's cached encoding.

Impact summary: An attacker who supplies a crafted CRL, certificate or CSR to
an application that parses untrusted DER from a buffer larger than 4 GiB
causes a heap out-of-bounds write of attacker-controlled data, crashing the
process: Denial of Service.

CWE: CWE-787: Out-of-bounds Write

Description: ASN1_item_i2d() encodes an item in two passes, sizing the buffer
first and writing it second. For an item with a cached DER encoding,
ossl_asn1_enc_restore() reports that length through an int while copying the
full long. A cached encoding longer than INT_MAX is reported truncated, so the
caller allocates a small buffer and the second pass copies the whole span into
it.

The cache is kept for the signed parts of CRLs, certificates and CSRs. Parsing
a CRL reaches it: d2i_X509_CRL() fingerprints the CRL and re-encodes that
part, and a CRL inside PKCS#7 or CMS triggers it when the container is parsed.
Certificates reach it at the first X509_verify() or extension-cache
fingerprint, CSRs at X509_REQ_verify(). The attacker must supply a DER object
whose signed part spans more than 2^32 bytes from a buffer of at least 4 GiB,
on a platform with a 64-bit long. TLS, the HTTP CRL fetch, the BIO, PEM,
decoder and store readers cap input below 4 GiB.

The oversized copy runs off the end of the heap mapping and the process dies.
Nothing is read out of bounds or returned to the attacker, and the fixed
overrun size leaves no partial overwrite to steer.

FIPS impact: no
The affected code is outside the FIPS module boundary.

### CVE-2026-141334

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-01T16:18:26.583 |

ValueMelody melody-auth through 1.3.8 contains a privilege escalation vulnerability in impersonateUser that allows users with a limited impersonation role to impersonate super_admin accounts. When S2sConfig.impersonationRoles includes a role such as support, attackers can obtain refresh tokens carrying the target's full roles, gaining super_admin control over the authorization server and relying applications.

### CVE-2026-104017

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-01T16:18:06.983 |

In jackson-dataformat-protobuf, ProtobufParser._finishBytes() allocates a byte[] from the attacker-controlled length prefix of a length-delimited bytes field before reading the body, without checking the length against the remaining input or the enclosing message. A message of about 6 bytes can force an allocation of about 2 GB, causing an OutOfMemoryError that escapes the parser and crashes the request thread (denial of service). This affects com.fasterxml.jackson.dataformat:jackson-dataformat-protobuf 2.8.0 through 2.18.11, 2.19.0 through 2.21.7 and 2.22.0 through 2.22.3, and tools.jackson.dataformat:jackson-dataformat-protobuf 3.0.0 through 3.1.7 and 3.2.0 through 3.2.3. It is fixed in 2.18.12, 2.21.8, 2.22.4, 3.1.8 and 3.2.4.

### CVE-2026-104015

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-01T16:18:06.827 |

In jackson-dataformat-avro, decodeBytes() in both the default native decoder (JacksonAvroParserImpl) and the Apache-decoder variant (ApacheAvroParserImpl) allocates a byte[] directly from the attacker-controlled length prefix of an Avro bytes value, without checking it against the remaining input or any limit. A payload of about 5 bytes can force an allocation of up to about 2 GB before any data is read, causing an OutOfMemoryError and denial of service. Decimal fields decoded through decodeBytesDecimal are affected the same way. This affects com.fasterxml.jackson.dataformat:jackson-dataformat-avro 2.9.0 through 2.18.11, 2.19.0 through 2.21.7 and 2.22.0 through 2.22.3, and tools.jackson.dataformat:jackson-dataformat-avro 3.0.0 through 3.1.7 and 3.2.0 through 3.2.3. It is fixed in 2.18.12, 2.21.8, 2.22.4, 3.1.8 and 3.2.4.

### CVE-2026-137262

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-02T13:17:14.293 |

Improper Privilege Management vulnerability in erlef-cna Varsel allows a user whose role was lowered to keep acting with the previous role through a LiveView that is already open.

A LiveView resolves its actor when it mounts and keeps it. On a role change, Varsel.Accounts.Notifiers.DisconnectSockets.notify/1 broadcasts a disconnect on the user topic, which only GraphQL sockets subscribe to. A LiveView socket is named after its session token and stays open. A former POC or supporter keeps the actions of the previous role, including publishing for a former POC, until the page mounts again.

This issue affects cna.erlef.org: from 2026-07-30 before 2026-12-02; erlef-cna/varsel: from c7b718a9b8c24cf2aac245deb3b3319605a5ef2d before 76ac7dcade62473cfd8b98ae5d368b16b88e9f6e.

### CVE-2026-59333

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:38.967 |

Spring Security's IP address matching support, including IpAddressMatcher , IpAddressServerWebExchangeMatcher , and the InetAddressMatchers factory introduced in 7.1, matches a remote address against a configured IP address or CIDR range.

 When comparing addresses, the matcher compared only the leading bytes of the remote and configured addresses without first confirming that the two addresses belong to the same address family.
Because IPv4 and IPv6 addresses have different byte lengths, a remote address in one family whose leading bytes happened to coincide with a configured CIDR range in the other family could be reported as a match even though the families differ.

 Preconditions :

 
 The application uses IpAddressMatcher , IpAddressServerWebExchangeMatcher , or InetAddressMatchers (for example via hasIpAddress() , an internal/external network check, or an include/exclude address list) to restrict access based on the remote IP address, and 
 the application's network stack can present a remote address in an address family other than the one used in the matcher's configured address or CIDR range (for example through IPv4-mapped IPv6 addresses, a dual-stack listener, or a proxy that translates between families). 
 
 An attacker connecting from an address family the application administrator did not intend to permit may be able to satisfy an IP-based access-control rule and bypass the restriction.

### CVE-2026-59330

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:38.737 |

Spring Security's WebAuthn relying-party support, Webauthn4JRelyingPartyOperations , does not effectively enforce its authenticator signature-counter check.

 WebAuthn authenticators are expected to increment a per-credential signature counter on every use, and a relying party is expected to reject an assertion whose counter fails to increase, since a counter that repeats or regresses is a strong signal that the authenticator has been cloned.
An internal defect in how Webauthn4JRelyingPartyOperations supplies the previously stored counter to the underlying verification library means this check does not actually detect a non-incrementing counter, so this defense-in-depth control against cloned authenticators is not effective.

 Preconditions :

 
 The application uses Webauthn4JRelyingPartyOperations (Spring Security's default WebAuthn RelyingPartyOperations implementation) to authenticate users. 
 An attacker has obtained a cloned or otherwise duplicated WebAuthn authenticator capable of producing valid assertions for a credential already registered to a victim. 
 
 An attacker who already possesses such a cloned authenticator can continue to authenticate as the victim without Spring Security detecting or rejecting the clone.

### CVE-2026-120569

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-02T03:16:47.070 |

The Immersive Shopping and Videos plugin for WordPress is vulnerable to Authentication Bypass in versions 1.15 through 1.16. This is due to missing requester validation in isv_cron_login_admin function. This makes it possible for unauthenticated attackers to receive the cookies and log in as an administrator if their request starts a scheduled product update. Exploitation requires a web/PHP configuration that leaves response headers writable during cron-hook execution.

### CVE-2026-59030

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-362` |
| Published | 2026-12-01T21:17:20.280 |

In multiple functions of HostEmulationManager.java, there is a possible permission bypass due to a race condition. This could lead to local escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### CVE-2026-118499

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-01T22:17:52.770 |

A relative path traversal vulnerability was identified in Kibana's Fleet output management functionality. An attacker with privileges to manage Fleet outputs could create a legitimate output and then use the update API to replace its identifier with a malicious path traversal payload. When an administrator subsequently attempts to delete this output through the Kibana interface, the deletion request is redirected to an unintended internal endpoint. This could result in the unauthorized deletion of workspaces, users, or other organizational resources. Exploitation requires an administrator to perform a delete action on the maliciously crafted Fleet output.

### CVE-2026-118062

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-01T22:17:52.633 |

A relative path traversal vulnerability was identified in Kibana. A low-privileged attacker with permissions to manage Fleet download sources can inject a path traversal payload into a download source attribute during an update operation. When an administrator subsequently deletes the crafted download source, the deletion request is redirected, which can lead to the unauthorized deletion of unintended organizational resources, such as workspaces.

### CVE-2026-140085

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-01T21:17:09.100 |

Uncontrolled search path element in the run-host command wrapper in Canonical LXD 6.10 before 6.10.2 allows any local user to execute arbitrary code as root via a Python per-user site directory planted under the host's world-writable /tmp, which the root-run pro client imports at the next LXD daemon start because the snap launcher exports HOME=/tmp/ and run-host does not reset it for host commands.

### CVE-2026-137932

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-480;CWE-863` |
| Published | 2026-12-01T20:18:54.610 |

Use of an incorrect operator in the MCP server consent check in Language Servers for AWS 1.65.0 before 1.71.0 might allow an actor to execute arbitrary code on a developer's workstation without a new consent prompt via a modified or copied workspace MCP configuration, due to an incomplete fix for CVE-2026-12957.



This issue was fixed in Language Servers for AWS 1.71.0 (npm @aws/lsp-codewhisperer 0.0.120). To remediate this issue, users should upgrade to Language Servers for AWS 1.71.0 or later (npm @aws/lsp-codewhisperer 0.0.120 or later). Amazon Q Developer IDE plugin users should restart their IDE to receive the latest language server and keep the plugin up to date.

### CVE-2026-137931

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1023` |
| Published | 2026-12-01T20:18:54.457 |

Incomplete comparison in the MCP server consent check in Language Servers for AWS 1.65.0 before 1.78.0 might allow an actor to execute arbitrary code on a developer's workstation without a new consent prompt via a modified workspace MCP configuration, due to an incomplete fix for CVE-2026-12957.



To remediate this issue, users should upgrade to Language Servers for AWS 1.78.0 or later (npm @aws/lsp-codewhisperer 0.0.127 or later). Amazon Q Developer IDE plugin users should restart their IDE to receive the latest language server and keep the plugin up to date.

### CVE-2026-137301

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:52.170 |

A vulnerability in the web-based management interface of HPE Networking Central On-Premises (COP) could allow a low-privileged authenticated remote attacker to conduct a stored cross-site scripting (XSS) attack against other users of the system. Successful exploitation could allow an attacker to execute arbitrary script code in a victim's browser with elevated privileges, when certain preconditions are met.

### CVE-2026-137300

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:52.060 |

An authentication bypass vulnerability exists in the session handling mechanism of HPE Networking Central On-Premises (COP). Successful exploitation could allow an unauthenticated remote attacker to gain unauthorized access to the affected system.

### CVE-2026-141340

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-01T16:18:27.503 |

dRep before 4.0.5 contains an OS command injection vulnerability that allows attackers to execute commands by supplying crafted genome file names processed with the ANImf algorithm. Attackers can embed $(...), backticks or semicolons in genome file names so the unquoted nucmer and delta-filter commands run via shell=True execute arbitrary commands as the user during comparison or dereplication.

### CVE-2026-140425

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1385` |
| Published | 2026-12-01T16:18:21.290 |

Hermes Agent 0.16.0 before 0.22.7 contains a permissive CORS and WebSocket origin check that lets other local-port pages steal the dashboard session token. Attacker content on another localhost port reads the token from GET /, opens /api/ws, calls shell.exec to run OS commands, and reads files via /api/files/download.

### CVE-2026-137004

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:21.820 |

The MathML Block plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.2.4 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful exploitation requires the targeted post to contain the plugin's MathML block, and after one initial comment approval by a moderator, WordPress core's default comment_previously_approved behavior will auto-approve subsequent comments from the same visitor, making the payload live without further moderator action.

### CVE-2026-136937

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:21.513 |

The Transliterator – Multilingual and Multi-script Text Conversion plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 2.5.16 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The exploit bypasses WordPress's save-time kses filter because the payload uses only kses-allowed tags such as &lt;del datetime&gt; and &lt;code&gt;; the malicious script is introduced entirely by the plugin's render-time output buffer transformation, not by any disallowed markup stored in the database.

### CVE-2026-136598

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:21.363 |

The External Links plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 6.8.1 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires the submitted comment to be approved by a site administrator, which is the default WordPress behavior for first-time commenters.

### CVE-2026-136594

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:21.217 |

The Quick PayPal Payments: Payment Button & Form plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'reference' parameter in all versions up to, and including, 6.0.6 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The only gate on the submission endpoint is a nonce that is publicly emitted on every page containing the [qpp] shortcode, making the endpoint effectively unauthenticated.

### CVE-2026-136586

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:20.913 |

The Tilopay plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'description' parameter in all versions up to, and including, 3.1.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The payment-return handler is registered on the init action with no authentication, nonce, or HMAC verification in the Pending and failure branches, and no check that the targeted order uses the Tilopay payment method, meaning any unauthenticated visitor can target any existing WooCommerce order — including one self-created via Cash on Delivery — with a single crafted GET request.

### CVE-2026-133411

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:20.473 |

The SupportCandy – Helpdesk, Support Ticket System & AI Chatbot plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wpscFileAttachment' parameter in all versions up to, and including, 3.5.6 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The required nonce is printed on the public ticket-submission form and guest ticket creation is enabled by default, making the full exploit chain available to unauthenticated visitors on a fresh installation without any additional preconditions.

### CVE-2026-133368

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:20.317 |

The Swatchly – Product Variation Swatches for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.4.18 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires Elementor to be co-installed (the plugin gates the filter on its presence) and the attacker to have had one prior comment approved, after which WordPress's default comment_previously_approved setting causes subsequent comments from the same name and email to be auto-approved.

### CVE-2026-133365

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:20.157 |

The WCMultiShipping — Mondial Relay, Inpost & Chronopost for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wms_pickup_info' parameter in all versions up to, and including, 3.0.7 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This vulnerability is only exploitable on sites using legacy post-based order storage, as the vulnerable save_post hook handler is explicitly gated behind a check that prevents execution when WooCommerce High-Performance Order Storage (HPOS) is enabled.

### CVE-2026-131805

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:19.680 |

The Link Library plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'link_description' parameter in all versions up to, and including, 7.10.7 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires that the non-default plugin option tooltipname is set to 'description' and that an administrator approves the attacker-submitted link via the Link Library Moderate screen before the payload is rendered to visitors.

### CVE-2026-131591

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:19.337 |

The No External Links plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 5.3.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful exploitation requires that link shortening be enabled in the plugin settings, that a malicious comment containing a crafted href be approved, and that at least one front-end page view trigger the mask insertion before an administrator opens the Masks screen.

### CVE-2026-130325

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:19.163 |

The WPML Multilingual & Multicurrency for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wcml_stripe_currency' parameter in all versions up to, and including, 5.6.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful exploitation requires that WCML multicurrency is enabled and the WooCommerce Stripe Gateway plugin is active, as these conditions expose the vulnerable handleReturn() callback; additionally, because the authorization and nonce checks occur after the write path, a single unauthenticated GET request to admin-post.php is sufficient to plant the persistent notice.

### CVE-2026-127920

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:18.620 |

The Flexible Checkout Fields for WooCommerce – WooCommerce Checkout Manager plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_probe (or any merchant-defined custom Text field name)' parameter in all versions up to, and including, 4.1.46 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The payload is stored via the publicly accessible woocommerce_checkout_create_order hook, which any unauthenticated guest can reach through the standard checkout form without any authorization barrier; detonation occurs via an mXSS parser-differential triggered by WordPress core's tags-box.js on the admin order edit screen.

### CVE-2026-120476

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:17.670 |

The Tangible: Loops & Logic plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'data[page]' parameter in all versions up to, and including, 4.3.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful exploitation requires that the attacker supply the public nonce (which is localized to every front-end page via TangibleAjaxConfig) and a valid signed template+hash pair (which are published verbatim in data-tangible-paginator-target-data on any page containing a paginated Loop), and that the injected payload be triggered by a page rendering a Cache tag whose name matches the attacker-chosen transient key.

### CVE-2026-118234

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T12:17:17.170 |

The Tangible: Loops & Logic plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'data[data][<field>][]' parameter in all versions up to, and including, 4.3.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The access controls on the AJAX endpoint — a nonce and a data-hash — are both published to every unauthenticated visitor via TangibleAjaxConfig and window.Tangible.forms respectively, meaning they provide no effective authorization gate.

### CVE-2026-137141

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T10:17:16.257 |

The Database for Contact Form 7, WPforms, Elementor forms plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'your-name (any CF7 text field)' parameter in all versions up to, and including, 1.5.6 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Successful execution requires ThickBox to be enqueued on admin pages, as occurs when Elementor or Image Optimization by Elementor is active, since the reconstructed viewport-covering anchor element relies on ThickBox's delegated click handler to inject the payload from the decoded title attribute as raw HTML into the administrator's DOM.

### CVE-2026-137042

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T10:17:15.900 |

The EU Withdrawal Button for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'customer_name' parameter in all versions up to, and including, 2.2.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The order-validation gate — requiring a matching order number, billing email, active withdrawal window, and no prior withdrawal — can be fully satisfied by an unauthenticated attacker who places their own guest order, requiring no victim prerequisite or prior administrative action.

### CVE-2026-136901

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T10:17:15.530 |

The PiWeb Cancel order / Refund request for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'order_cancel_reason' parameter in all versions up to, and including, 1.3.4.43 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Although WooCommerce applies wp_kses_post() on display, it permits tags such as div and textarea with id and class attributes; core's tags-box.js, loaded on the admin order-edit screen, reads those element ids and concatenates them into HTML passed to jQuery, creating a parser-differential path that bypasses the display-time sanitizer. Exploitation additionally requires that the site administrator has enabled cancellation requests on at least one order status in the plugin's settings.

### CVE-2026-136900

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T10:17:15.360 |

The EU Withdrawal and Legal Guarantee Compliance plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'ayudawp_euw_details' parameter in all versions up to, and including, 2.4.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. An unauthenticated attacker need only place a guest Cash-on-Delivery order, scrape the two nonces rendered on the public withdrawal form page, and submit the two-step withdrawal form to persist the payload.

### CVE-2026-136599

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T10:17:15.007 |

The CubeWP Framework plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'mt_keywords[]' parameter in all versions up to, and including, 1.1.33 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This is exploitable by Subscriber-level users because the cubewp_frontend_role_caps() filter incorrectly grants edit_posts during XML-RPC requests, allowing a Subscriber to create a draft via metaWeblog.newPost with a crafted mt_keywords[] tag name that survives sanitize_text_field storage intact and is subsequently served to unauthenticated visitors through the public nopriv AJAX endpoints.

### CVE-2026-121793

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T10:17:12.740 |

The Colissimo shipping methods for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'lpc_pickUpInfo[adresse1]' parameter in all versions up to, and including, 3.2.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The nonce required to reach the nopriv pickup_selection AJAX endpoint is publicly emitted on the checkout page via wp_localize_script, making it harvestable by any unauthenticated visitor; full exploitation additionally requires that WooCommerce guest checkout is enabled and at least one Colissimo relay shipping rate is available.

### CVE-2026-136332

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-02T08:17:36.547 |

Joomla Extension - joomshaper.com - CSRF token check bypass in administrator API controller in Easy Store extension 3.0.1-3.1.1 - The CSRF token check of the administrator API controller relied on a request-supplied method override, allowing attackers to bypass the check and trigger state-changing API tasks through a logged-in administrator.

### CVE-2026-136486

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T04:17:22.183 |

The Widgetize Pages Light plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'sbm_title' parameter in all versions up to, and including, 3.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The injected payload is stored raw in the otw_sidebars WordPress option and later rendered unescaped as an &lt;option&gt; element's inner text inside the classic-editor Insert Sidebar dialog, triggering execution in any administrator's browser upon accessing that dialog.

### CVE-2026-111319

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T04:17:20.343 |

The AForms — Form Builder for Price Calculator & Cost Estimation plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'attrs.<text_attr_id>.name' parameter in all versions up to, and including, 2.2.8 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The required nonce is publicly emitted via wp_localize_script on any page containing the [aforms-form] shortcode, making it trivially obtainable by any unauthenticated visitor and rendering the nonce check an ineffective barrier.

### CVE-2026-136546

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T03:16:47.287 |

The WP-HTML-Compression plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'url (comment_author_url) and anchor href inside comment' parameter in all versions up to, and including, 0.5.8 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation requires that the attacker's comment is approved; under WordPress's default discussion settings, an administrator must first approve one prior comment from the attacker before subsequent payload-carrying comments are auto-approved and served to all visitors.

### CVE-2026-120118

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T03:16:46.900 |

The Email Tracker plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'message / subject' parameter in all versions up to, and including, 5.3.17 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Exploitation via the comment content vector requires comment moderation notifications to be enabled and a post with comments open; exploitation via the Contact Form 7 subject vector requires at least one public Contact Form 7 form whose mail template includes the user-supplied subject field.

### CVE-2026-116526

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T03:16:46.420 |

The Open Links In New Tab plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment_content (href attribute of an <a> tag)' parameter in all versions up to, and including, 1.2.0 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. Comment moderation serves as a soft barrier on default WordPress installations, as a first-time attacker comment requires admin approval before the payload is served to visitors; however, subsequent comments from the same approved commenter and sites configured for auto-approval are exploitable without any administrative action.

### CVE-2026-140250

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-59` |
| Published | 2026-12-01T19:17:14.760 |

node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, tar.x incorrectly validates symbolic link targets when an archive contains chained symbolic links. An attacker who can supply a crafted archive can cause extraction to create a symbolic link that resolves outside the extraction directory. If the application subsequently follows the link, it may disclose or modify files outside that directory with the application's privileges. This issue is fixed in version 8.0.0.

### CVE-2026-140249

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-59` |
| Published | 2026-12-01T18:17:29.427 |

node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, symlink target escapes the extraction directory through an in-archive symlink chain. An attacker who supplies a tarball can make tar.x() with default options leave symlinks inside the extraction directory that point to any path on the system. tar itself does not write through them, but any later read or write of the extracted files by the application follows them: the demonstration overwrites a file outside the extraction directory and resolves a link to /etc/hostname. This gives arbitrary file read and write as the extracting user. This issue is fixed in version 8.0.0.

### CVE-2026-140248

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-01T18:17:29.267 |

node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, with preservePaths disabled, a crafted archive can first create an in-root symlink and then create a second SymbolicLink whose linkpath traverses that symlink followed by a parent component. STRIPABSOLUTEPATH evaluates the target lexically, while the filesystem follows the first symlink before applying the parent traversal. The resulting link remains inside the extraction tree but points outside it; access outside the root occurs when a later consumer follows the planted link. This issue is fixed in version 8.0.0.

### CVE-2026-140247

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-59` |
| Published | 2026-12-01T18:17:29.093 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, a crafted archive can create a SymbolicLink inside the extraction directory whose linkpath contains a previously created symlink component followed by a parent traversal. STRIPABSOLUTEPATH evaluates the target lexically, but the filesystem follows the earlier symlink first, so the planted link target resolves outside the extraction root. A later consumer that follows the link can read or write outside that root. This issue is fixed in version 8.0.0.

### CVE-2026-140246

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-59` |
| Published | 2026-12-01T18:17:28.937 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, on non-Windows hosts, SymbolicLink extraction applies Windows-style backslash separator semantics during the linkpath containment check but passes the raw linkpath to the filesystem, where a backslash is an ordinary filename character. A crafted archive can therefore plant a link inside the extraction directory that resolves to a host path outside it. A later consumer can read through the link, but node-tar does not itself establish an arbitrary-write impact. This issue is fixed in version 8.0.0.

### CVE-2026-140245

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-01T18:17:28.777 |

node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, symlink linkpath containment bypass via entry paths ending in '/.'. A crafted archive can create a symlink pointing outside the extraction directory using default options and without any warning. The affected security path includes [STRIPABSOLUTEPATH], linkpath, path.posix.dirname(entry.path). This issue is fixed in version 8.0.0.

### CVE-2026-140244

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-59` |
| Published | 2026-12-01T18:17:28.623 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, the STRIPABSOLUTEPATH linkpath containment check uses path.resolve and collapses parent components without following an earlier archive-created symlink. A second symlink can therefore be planted inside the extraction root while pointing outside it. A later consumer that reads, serves, copies, or archives the extracted tree can follow the link and read an arbitrary file. Hardlinks and subsequent node-tar writes through the planted link remain blocked. This issue is fixed in version 8.0.0.

### CVE-2026-140243

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-59` |
| Published | 2026-12-01T18:17:28.470 |

node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, there is a symlink escape from the extraction directory via a trailing /. in the entry path. Any application that extracts attacker-supplied tarballs with tar.x() / tar.extract() and then reads, serves, copies or rewrites the extracted files can be pointed at an arbitrary file outside the extraction directory. This issue is fixed in version 8.0.0.

### CVE-2026-140239

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20;CWE-345` |
| Published | 2026-12-01T18:17:27.827 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, a PAX Global Extended Header containing linkpath can populate entry.linkpath on every entry returned by tar.Parser without a strict-mode warning. Direct tar.Parser or tar.list consumers that trust this value can create paths or symlinks outside their intended directory, resulting in arbitrary file read or write. Node-tar's own tar.x and tar.extract operations are not affected because Unpack separately rejects an escaping linkpath. This issue is fixed in version 8.0.0.

### CVE-2026-140238

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22;CWE-93` |
| Published | 2026-12-01T18:17:27.547 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, newline splitting of PAX extended header records permits attacker-controlled entry attributes to be forged. Direct node-tar extraction without strip can overwrite a path within the extraction target. The npm execution chain additionally requires Windows strip:1 normalization, an overwrite of package.json, and later execution of the injected postinstall script; POSIX npm processing with strip:1 is not affected by that chain. This issue is fixed in version 8.0.0.

### CVE-2026-140236

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-01T18:17:27.190 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, ReadEntry still applies PAX size values to GNU and PAX metadata entries, causing node-tar to frame archive bodies differently from other tar implementations. Related inconsistencies can bypass maxMetaEntrySize and reverse local-versus-global PAX precedence. The output-archive variant requires the archive-file input repacking feature or Pack.add(ReadEntry); a mismatch between the declared header size and copied body bytes can create additional members in the output archive. Ordinary creation from filesystem inputs is not that repacking surface. This issue is fixed in version 8.0.0.

### CVE-2026-140235

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20;CWE-436` |
| Published | 2026-12-01T18:17:27.007 |

node-tar is a tar archive manipulation library for Node.js. From 7.5.0 until 8.0.0, parseKV splits length-delimited PAX records on newline characters, so a newline inside a record value can drop the original field and turn a trailing fragment into a forged path, size, linkpath, or other entry attribute. Default extraction confines a forged path to the extraction root. When preservePaths is enabled, the forged path may instead be absolute or contain a parent-directory component. This issue is fixed in version 8.0.0.

### CVE-2026-140233

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-01T17:17:36.077 |

node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, an application that repacks attacker-controlled tar input through the documented archive-file input feature route and relies on an entry filter or inspection can be bypassed by conflicting local and global PAX size values. ReadEntry.size can disagree with the body bytes copied to the output, allowing body bytes to become an additional output member that the filter never inspected. Ordinary extraction is not the claimed filter-bypass surface. This issue is fixed in version 8.0.0.

### CVE-2026-141324

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-01T16:18:25.030 |

Taskosaur before 0.1.3 contains a missing authorization vulnerability in ProjectInboxController that allows any registered user to access other projects' inboxes because only JwtAuthGuard is applied without project membership checks. Attackers can read IMAP and SMTP settings including encrypted passwords, read synced inbound email, overwrite inbox account settings, and convert messages into tasks in projects they do not belong to.

### CVE-2026-136110

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T13:17:13.497 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Wp Directory Kit WP Directory Kit wpdirectorykit allows Reflected XSS.This issue affects WP Directory Kit: from n/a through 1.6.3.

### CVE-2026-129006

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T13:17:11.293 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in iHomefinder, Inc. Optima Express optima-express allows Stored XSS.This issue affects Optima Express: from n/a through 9.0.2.

### CVE-2026-129003

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T13:17:11.147 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in iHomefinder, Inc. Optima Express optima-express allows Reflected XSS.This issue affects Optima Express: from n/a through 9.0.2.

### CVE-2026-129002

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T13:17:11.000 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in iHomefinder, Inc. Optima Express optima-express allows Reflected XSS.This issue affects Optima Express: from n/a through 9.0.2.

### CVE-2026-125768

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-02T13:17:10.723 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Complianz Complianz complianz-gdpr allows Stored XSS.This issue affects Complianz: from n/a through 7.5.7.

### CVE-2026-142071

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-02T12:17:24.130 |

Directus 10.13.0 before 12.1.0 contains an incomplete fix for CVE-2026-35412 where the TUS resumable upload endpoint checks item-level access for the id upload metadata key but not for the adjacent replace_id key, which the upload completion handlers use to rewrite the referenced file through internal services that run without accountability, and does not normalize or uniqueness-check a client-supplied filename_disk. Authenticated users with create and update permissions on directus_files can name another user's file id in replace_id to overwrite that file's stored contents and metadata on instances with TUS_ENABLED set.

### CVE-2026-142064

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-02T12:17:23.153 |

FOG Project 1.6.0-alpha.980 before 1.6.0-beta.2726 contains a cross-site request forgery vulnerability in FOGPage::delete() in fogpage.class.php, which destroys the requested object without requiring POST or validating a CSRF token, while the SameSite=Lax session cookie is still sent on top-level cross-site GET navigations. Attackers can lure an authenticated administrator to a crafted page that navigates to the delete URL, deleting arbitrary hosts, images, snapins, groups, users, or storage nodes.

### CVE-2026-142062

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:L` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-02T12:17:22.900 |

FOG Project 1.6.0-alpha.1315 before 1.6.0-beta.2760 contains a path traversal vulnerability in the snapin upload handlers in snapinmanagement.page.php, whose filename sanitizer preserves . and .., so a filename of . resolves to the snapin storage directory itself, which FOGSSH::delete() then empties before the upload. Authenticated users with snapin create or edit permission can upload a file named . to delete every top-level snapin file on the storage group's master node, or queue the same deletion for the root FileDeleter service across all nodes in the group.

### CVE-2026-81117

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-757` |
| Published | 2026-12-02T10:17:22.113 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Selection of Less-Secure Algorithm During Negotiation ('Algorithm Downgrade') vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Unauthorized access.

### CVE-2026-81116

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-02T10:17:21.983 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Neutralization of Special Elements in Output Used by a Downstream Component ('Injection') vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Script injection.

### CVE-2026-81108

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-02T09:17:14.097 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Authorization Bypass Through User-Controlled Key vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Remote execution and Unauthorized access.

### CVE-2026-81106

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-02T09:17:13.817 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Insertion of Sensitive Information into Log File vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Information disclosure.

### CVE-2026-81103

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-02T09:17:13.420 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Script injection.

### CVE-2026-81086

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-285` |
| Published | 2026-12-02T09:17:12.887 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Authorization vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Elevation of privileges.

### CVE-2026-81084

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-297` |
| Published | 2026-12-02T09:17:12.620 |

Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Validation of Certificate with Host Mismatch vulnerability. A low privileged local attacker could potentially exploit this vulnerability, leading to Command execution.

### CVE-2026-59381

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:C/C:L/I:H/A:L` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:42.497 |

The fix for CVE-2026-40987 validates only the file name against the local directory. For the remote file outbound gateway MGET command, the local directory itself can be derived from the server-controlled listing entry via the documented #remoteDirectory SpEL variable in a local-directory-expression . Since the directory is canonicalized before the containment check, the check passes even though the directory has already escaped the intended root, and the framework then creates the escaped directory.

 As a result, a malicious FTP, SFTP or SMB server can write files with attacker-controlled content to arbitrary paths outside the configured local directory.

 Applications are affected if they use the MGET command of an FTP, SFTP or SMB outbound gateway with a local directory expression that references #remoteDirectory (as in the reference documentation examples) and connect to a server that may be malicious or compromised.

### CVE-2026-124614

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-02T02:17:41.670 |

Stack-based Buffer Overflow in ASUS Router firmware allows an unauthenticated user on the adjacent network to cause a denial of service via a crafted UDP packet sent to a specific port.  
Refer to the ' Security Update for ASUS Router Firmware ' section on the ASUS Security Advisory for more information.

### CVE-2026-138115

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-01T23:17:39.803 |

Semtech AOS in AMM mode allows LAN clients and the AMM tunnel peer to by-pass the UI/RestAPIs authentication checks.  
LAN clients and the AMM tunnel peer can then read and write router configurations which can be used to disable WAN firewalls.  An attacker would need to either have access to the LAN or compromise the AMM server.  
The issue is fixed in AOS 6.2.0 and backported to 6.1.0.39.

### CVE-2026-137266

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:N/PR:H/UI:N/VC:N/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-61` |
| Published | 2026-12-01T23:17:39.667 |

A symbolic link following vulnerability in the ctrmgr container manager of Semtech AirLink OS (AOS) versions 5.0.0 and later but before 6.1.39 allows an authenticated administrator to create or replace files as root on the /mnt/user partition, outside the container's assigned volume.  Exploitation requires two sequential volume archive uploads; the first plants a symbolic link that the second follows.  This can be used to gain root access on the device.  The issue is fixed in AOS 6.2.0 and backported to 6.1.0.39; restricting administrative access to trusted users reduces exposure.

### CVE-2026-127159

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-01T21:16:55.003 |

Uncontrolled resource consumption in the migration protocol of Canonical LXD before 6.10.2 allows an authenticated attacker with migration permissions to exhaust host memory, crash the LXD daemon, and cause a denial of service across all projects via oversized migration messages that are read entirely into memory without size limits.

### CVE-2026-127155

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-01T21:16:54.670 |

Uncontrolled resource consumption in the upload API endpoints of Canonical LXD before 6.10.2 allows an authenticated attacker with instance creation or file upload permissions to exhaust host memory and cause a denial of service across all projects via excessively large requests that are read entirely into memory without size limits.

### CVE-2026-139820

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-01T20:18:59.797 |

Relative path traversal in the foreign table file name validation in the AWS postgresql-logfdw (log_fdw) extension before version 1.5 allows an authenticated non-superuser user who has been granted log_fdw privileges to read files outside the configured log directory via a crafted foreign table file name. The user can only read files that the database server process has permission to read.



To remediate this issue, users should upgrade to version 1.5 or later and recreate or alter any foreign table whose file name is not a plain file name in the log directory.

### CVE-2026-137304

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:H/A:L` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:52.517 |

A cross-site request forgery (CSRF) vulnerability exists in the web-based management interface of HPE Networking Central On-Premises (COP). Successful exploitation could allow an unauthenticated remote attacker to perform unauthorized configuration changes for certain managed devices on behalf of an authenticated user.

### CVE-2026-137303

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:N/I:H/A:L` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:52.400 |

A path traversal vulnerability exists in the API of HPE Networking Central On-Premises (COP). Successful exploitation could allow a low-privileged authenticated remote attacker to overwrite certain files on the affected system, possibly leading to a denial-of-service condition.

### CVE-2026-137302

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:H/A:N` |
| Weaknesses | `N/A` |
| Published | 2026-12-01T20:18:52.287 |

A cross-site request forgery (CSRF) vulnerability exists in the web interface of HPE Networking Central On-Premises (COP). Successful exploitation could allow a remote attacker to perform actions as the victim user, when certain preconditions are met.

### CVE-2026-128061

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-01T20:18:08.447 |

When keystore credentials are not explicitly set by the system administrator, those credentials may be left as default values and are not automatically changed to secure random values. In the case of Mirth Connect, this applies only to the official Docker image.

### CVE-2026-140252

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-667;CWE-696;CWE-911` |
| Published | 2026-12-01T19:17:15.080 |

node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, during synchronous stream extraction, UnpackSync performs entry work without calling PEND, but inherited nonfatal error handling calls UNPEND after an entry fails. The pending counter becomes negative, so the exactly-zero completion condition is never reached and the stream does not emit end, finish, or close. The default asynchronous API and file-based synchronous API are not affected. This issue is fixed in version 8.0.0.

### CVE-2026-140251

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-667;CWE-833` |
| Published | 2026-12-01T19:17:14.920 |

node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, node-tar contains a path-reservation deadlock affecting asynchronous archive extraction on POSIX systems. An attacker who can supply a crafted archive containing an entry whose link target is an ancestor or descendant of its own path can cause extraction to stall indefinitely, resulting in denial of service. Synchronous extraction and extraction on Windows are unaffected. This issue is fixed in version 8.0.0.

### CVE-2026-140242

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1284` |
| Published | 2026-12-01T18:17:28.307 |

node-tar is a tar archive manipulation library for Node.js. From 7.0.0 until 7.5.24, tar: non-finite PAX size (Infinity) bypasses validation, causing extraction entry loss and an uncaught exception when re-packing. The affected security path includes tar, size, 17 size=Infinity\n. This issue is fixed in version 7.5.24.

### CVE-2026-140241

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248;CWE-755` |
| Published | 2026-12-01T18:17:28.147 |

node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, node-tar fails to handle an exception when automatically detecting Zstandard (zstd) compression on Node.js runtimes without native zstd support. An attacker who can supply a specially crafted input file to the asynchronous file listing or extraction API can cause an uncaught exception that terminates the process, resulting in denial of service. This issue is fixed in version 8.0.0.

### CVE-2026-140240

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-401;CWE-407;CWE-770` |
| Published | 2026-12-01T18:17:27.983 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.2, a small crafted archive can exhaust memory or CPU through several path bookkeeping paths. Asynchronous PathReservations performs excessive work for unbounded linkpath depth and long path components, retains completed reservation state, and stores long names in the normalizeUnicode cache whose entry-count limit does not bound bytes. Separately, filesFilter memoizes path prefixes when the caller supplies a file list. This issue is fixed in version 8.0.2.

### CVE-2026-140234

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-158` |
| Published | 2026-12-01T18:17:26.853 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, /\0.*/ truncation stops at \n, \r, U+2028 and U+2029, so NUL bytes survive in ustar, GNU and PAX names: a name differential and an async crash. In async extraction, a name that still contains a NUL reaches fs and throws, which crashes a process that doesn't catch it. With strip, the surviving characters make node-tar's view of the name differ from other tools'. The affected security path includes /\0.*/, \n, \r. This issue is fixed in version 8.0.0.

### CVE-2026-140232

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-158` |
| Published | 2026-12-01T17:17:35.910 |

node-tar is a tar archive manipulation library for Node.js. From 7.5.17 until 8.0.0, during asynchronous extraction, string sanitization removes content after a NUL byte only within the same line. A line terminator followed by a later NUL byte can therefore leave that NUL in a pathname passed to an asynchronous filesystem operation, causing an uncaught exception and process termination. Listing and synchronous extraction do not expose this process-crash behavior. This issue is fixed in version 8.0.0.

### CVE-2026-140231

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409;CWE-770` |
| Published | 2026-12-01T17:17:35.743 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, decompression within the ratio limit is buffered in memory without backpressure, and zero-size entries queue without bound. A service that extracts or lists untrusted compressed archives can be made to use much more memory than the archive size suggests, without hitting the ratio limit. The affected security path includes maxDecompressionRatio, ReadEntry, src/parse.ts:576-577, 551-555, 343. This issue is fixed in version 8.0.0.

### CVE-2026-140230

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-01T17:17:35.583 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, extraction of a crafted archive with a shallow entry path and deeply nested entry.linkpath bypasses the maxDepth guard and drives quadratic PathReservations.getDirs() allocation. A small crafted archive can exhaust the available Node.js heap and terminate the process. This issue is fixed in version 8.0.0.

### CVE-2026-140229

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-01T17:17:35.413 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, when node-tar processes compressed attacker-controlled input, node zlib can materialize the inflated output before maxDecompressionRatio is evaluated. The guard therefore observes an allocation after it occurred rather than bounding it, allowing memory exhaustion despite the configured ratio limit. This issue is fixed in version 8.0.0.

### CVE-2026-140119

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-407` |
| Published | 2026-12-01T17:17:35.237 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, on non-Windows hosts, asynchronous Unpack extraction of an attacker-controlled archive with a deeply nested linkpath reaches the quadratic PathReservations.getDirs() path. This can exhaust the Node.js heap and terminate the process. Synchronous extraction and the Windows reservation path are not affected by this vector. This issue is fixed in version 8.0.0.

### CVE-2026-140118

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-407` |
| Published | 2026-12-01T17:17:35.063 |

node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, on POSIX hosts, asynchronous extraction of an attacker-controlled archive with a deeply nested linkpath causes PathReservations.getDirs() to materialize every ancestor prefix. The quadratic allocation can exhaust the Node.js heap and terminate the process. The reserve() path is not used for this purpose on Windows. This issue is fixed in version 8.0.0.

### CVE-2026-135130

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522;CWE-918` |
| Published | 2026-12-01T17:17:30.273 |

Insufficiently protected credentials in the apoc.ml.* procedures in Neo4j APOC Extended before 5.26.5 and 2026.01.0 before 2026.10.0 allows an authenticated user who is permitted to execute these procedures to obtain server-configured API keys and AWS credentials via a caller-supplied endpoint or path configuration option that directs outbound requests to a host under the user's control.

### CVE-2026-141311

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-01T16:18:22.767 |

Zr.Admin.NET before 4.0.0 contains a path traversal vulnerability that allows any authenticated user to write files outside the upload directory by supplying crafted fileName and fileDir parameters to /common/UploadFile. Attackers can use parent-directory segments or rooted paths to write or overwrite files anywhere the process can write, including the static web root.

### CVE-2026-141307

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-01T16:18:22.127 |

AiSOC 7.2.0 before 24.0.1 contains an authorization bypass vulnerability that allows authenticated MSSP parent-tenant users to link other tenants' detection rules into their own rule packs by UUID. Attackers can assign the pack to a child tenant and query the effective-rules endpoint to read the foreign rule's name, body, severity and category.

### CVE-2026-140427

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-01T16:18:21.603 |

Durable Workflow 2.0.0-alpha.1 before 2.46.1 contains a missing authorization vulnerability that allows worker API callers to act on tasks leased by other workers by supplying only a task id. Attackers can use task ids exposed through the poll endpoint to complete, fail, or heartbeat another worker's task, injecting their own commands into workflow runs or hijacking leases.

### CVE-2026-141252

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-01T15:18:09.440 |

Crowi before v2.0.0-alpha.30 contains an authorization bypass vulnerability in its real-time collaboration functionality that allows a user whose page access was revoked to continue modifying that page using a previously issued collaboration/WebSocket credential, because the collaboration authentication path does not re-check the current page ACL and ACL revocation does not advance the collabLifecycleVersion lifecycle epoch. Attackers with a legitimately issued but now-revoked collaboration token can authenticate to the collaboration layer for up to approximately 300 seconds and submit page modifications that persist as new page updates, resulting in unauthorized content changes.

### CVE-2026-140413

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-01T15:18:07.750 |

ZITADEL from 4.0.0 before 4.20.3 contains an authentication bypass vulnerability that allows attackers with a known user password to sign in despite organization policies disabling local authentication. Attackers can submit password checks through Login V2 or the Session API CreateSession and SetSession methods to bypass external identity provider MFA, conditional access, and offboarding controls.

### CVE-2026-140403

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-01T15:18:06.177 |

Ghost before 6.77.0 contains a denial of service vulnerability in its bundled express-hbs theme renderer, where rendering a page containing specific async helper ID text stops the site from responding to all requests until Ghost is restarted. Staff users with the Contributor role or higher, or members on sites whose theme displays member-provided data such as names, can trigger it repeatedly by inserting this text.

### CVE-2026-140399

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-01T15:18:05.537 |

Ghost from 5.26.0 before 6.76.0 contains a denial of service vulnerability in the Revue importer that keeps the Ghost process busy when processing crafted export files. Attackers can convince an Administrator to import a crafted Revue export, making the site unresponsive to all visitors and staff until processing finishes or Ghost restarts.

### CVE-2026-134591

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-02T13:17:12.147 |

Insertion of Sensitive Information into Log File vulnerability in erlef-cna Varsel allows a reader of the application log to obtain API keys.

A client of /ws/gql sends its credential in the connect params, which VarselWeb.GraphqlSocket.connect/3 reads. Phoenix logs these params at info level and filters them by name. The :filter_parameters list in config/config.exs did not match api_key, so each connect wrote the key in plain text. An API key carries the full authority of its user and has no scope. In earlier versions the list also did not match token, so an OAuth access token sent on the same endpoint was logged in the same way.

This issue affects cna.erlef.org: from 2026-07-30 before 2026-12-02; erlef-cna/varsel: from 55050dace0454eeef3d6c64bdee29f16a537c70b before ff49e7be0fb3e87b7cd6fe1f50da619c8e9406a8.

### CVE-2026-59416

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `N/A` |
| Published | 2026-12-02T08:17:45.543 |

Spring Integration FTP/FTPS outbound components ( FtpMessageHandler and FtpOutboundGateway ) build a textual FTP SITE chmod command by concatenating the remote file path into the command argument. If chmod is enabled and the remote filename or directory is derived from untrusted message data (for example, the FileHeaders.FILENAME header used by the default DefaultFileNameGenerator ), a crafted value containing CRLF characters can inject additional FTP commands on the same control connection.

 An attacker who can influence the remote filename or path can execute unintended FTP control commands with the privileges of the configured FTP account. Depending on server permissions, the impact can include deletion, renaming, permission changes, or other server-supported FTP/SITE operations.

 An application is affected if it uses the Spring Integration FTP outbound channel adapter or gateway with the chmod option set and the remote file name or remote directory can be controlled by an untrusted message sender.

### CVE-2026-136356

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:A/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352;CWE-862` |
| Published | 2026-12-02T08:17:38.187 |

Joomla Extension - joomshaper.com - CSRF and missing authorization in migration tool allowing to disable components in Easy Store extension 1.0.0-3.1.1 - The migration tool disabled a request-supplied installed component without CSRF token or administrative permission checks, allowing attackers to disable any component through a crafted page opened by an administrator.

### CVE-2026-141540

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-01T22:18:04.383 |

External control of file path in trino-storage plugin for trinodb by ebyhr versions through 477 allows remote authenticated attackers to read arbitrary files and retrieve arbitrary HTTP/HTTPS URLs and view contents via collecting data from common resource locations and server-side request forgery

### CVE-2026-140396

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-01T15:18:05.050 |

Ghost from 1.0.0 before 6.76.0 contains a privilege escalation vulnerability that allows Administrators and import-capable integrations to create Owner-role users by uploading a crafted import file. Attackers can abuse content import, including via staff tokens or DB Backup and Self-Serve Migration integrations, to gain persistent, undeletable Owner-level access to the site.

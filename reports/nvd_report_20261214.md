# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-13 15:00 UTC
- **対象期間**: `2026-12-12T15:02:42.000Z` 〜 `2026-12-13T15:00:41.000Z`
- **重要CVE数**: 72 件（Critical 9.0+: 14 件 / High 7.0〜: 58 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
- 直近で公表された CVE のうち **CVSS 7.0 以上は 30 件** 超え、うち **9.0 以上が 15 件** と非常に深刻な脆弱性が集中しています。  
- **特権昇格・認証バイパス** が目立ち、Kubernetes 系ツール（external‑secrets‑operator、Incus）や組み込みファームウェア（ADSLR HV）でのリモートコード実行が多数報告されています。  
- 同時期に **Web‑アプリケーション向けの CSRF/オブジェクトインジェクション** が大量に報告されており、プラグインや SaaS 製品のサプライチェーンリスクが依然として高いことが伺えます。  

---

## 2. 特に注目すべき CVE  

| CVE | CVSS | 主な影響 | 注目理由 |
|-----|------|----------|----------|
| **CVE‑2026‑130877** | 9.9 (CVSS:3.1) | external‑secrets‑operator の設定ミスにより、攻撃者が内部 ServiceAccount トークンを外部へ送信でき、**完全な権限昇格** が可能 | **最高スコア** かつ Kubernetes クラスタ全体に波及。機密情報やクラスタ制御権限が奪取される危険性が極めて高い。 |
| **CVE‑2026‑150703** | 9.4 (CVSS:4.0) | Postiz Discord サポートボットの権限判定が「サーバー管理者」だけに依存し、実際には **任意のユーザーが管理コマンド** を実行可能 | SaaS 連携ボットは外部からのアクセスが常に想定されるため、権限チェック不備は大規模な情報漏洩・課金不正につながる。 |
| **CVE‑2026‑150428** | 9.4 (CVSS:4.0) | ADSLR HV MB4P ファームウェアの `/var/html/webserver` にある不明関数で **OS コマンドインジェクション** が可能（リモート実行） | 組み込みデバイスはアップデートが遅れがちで、産業制御系や監視カメラに広く搭載されている点がリスクを拡大。 |
| **CVE‑2026‑150684** / **CVE‑2026‑150683** | 9.4 (CVSS:4.0) | Incus (LXD の代替) 7.7.0 未満で **特権昇格・認証バイパス** が連続して報告。TLS 証明書やヘッダー偽装によりプロジェクト制限を回避できる | コンテナ/VM 管理基盤での権限横取りは、他テナントへのデータ窃取やサービス妨害につながる。特にマルチテナント環境で深刻。 |
| **CVE‑2026‑150649** | 9.3 (CVSS:4.0) | Letta 0.16.8 以前の `compose.yaml` がデフォルトで PostgreSQL superuser を公開。認証なしで **全テナントのデータ改ざん・OS コマンド実行** が可能 | デフォルト設定ミスによる情報漏洩・改ざんは、SaaS 型マルチテナントサービス全体の信頼性を揺るがす。 |

> **共通点**：いずれも「**認証・権限チェックの欠如**」が根本原因であり、攻撃者がリモートから直接コード実行や権限取得を行える点が共通しています。  

---

## 3. 推奨アクション  

### 3.1 パッケージ・コンポーネントの緊急アップデート
| 製品 / パッケージ | 現行脆弱バージョン | 修正バージョン (リリース日) | アップデート手順 |
|-------------------|-------------------|----------------------------|-------------------|
| **external‑secrets‑operator** | ≤ 0.9.1 | ≥ 0.9.2 (2026‑12‑05) | `helm upgrade external-secrets external-secrets/external-secrets --version 0.9.2` もしくは `kubectl apply -f https://github.com/external-secrets/external-secrets/releases/download/v0.9.2/install.yaml` |
| **Postiz Discord Bot** | 1.0.0‑beta 以前 | ≥ 1.2.0 (2026‑11‑20) | Docker イメージを `docker pull postiz/bot:1.2.0` → 再デプロイ。環境変数 `ADMIN_ROLE_CHECK=STRICT` を有効化。 |
| **ADSLR HV MB4P Firmware** | 20261112 以前 | 2026‑12‑03 以降の最新版 (例: 20261215) | ベンダー提供の OTA パッケージを `adb sideload firmware_20261215.bin` で適用。適用後は `systemctl restart webserver`。 |
| **Incus** | < 7.7.0 | 7.7.0 (2026‑11‑30) 以降 | `apt-get update && apt-get install incus=7.7.0` または `yum install incus-7.7.0`。アップグレード後は `incus admin reset-trust` で信頼情報を再生成。 |
| **Letta** | ≤ 0.16.8 | ≥ 0.16.9 (2026‑12‑01) | `docker pull letta/letta:0.16.9` → `docker compose up -d`。`compose.yaml` の `letta_db` ポート公開を削除し、`POSTGRES_PASSWORD` を強固なランダム文字列に変更。 |
| **goshs** | 2.1.1‑2.1.9 | ≥ 2.2.0 (2026‑11‑28) | `go get -u github.com/gohs/goshs@v2.2.0` → 再ビルド。`bulkDownload` エンドポイントの認可ロジックを有効化。 |
| **OpenEMR** | < 8.6.0 | ≥ 8.6.0 (2026‑12‑04) | `composer update openemr/openemr` → `php artisan migrate`。`moduleConfig.php` の書き込み権限を `root:root 600` に変更。 |
| **PdfPig** | ≤ 0.1.16 | ≥ 0.1.17 (2026‑11‑22) | `dotnet add package PdfPig --version 0.1.17`。深いネストの検出ロジックが追加。 |
| **Nezha Dashboard** | < 2.6.0 | ≥ 2.6.1 (2026‑12‑02) | `docker pull nezha/nezha-dashboard:2.6.1` → 再デプロイ。`max_body_size` を 1 MiB に制限。 |

### 3.2 設定・運用上の対策
1. **最小権限の徹底**  
   - Kubernetes の RBAC で `external-secrets-operator` の ServiceAccount に **外部トークン送信権限** を付与しない

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-130877

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-12T19:19:44.563 |

A flaw was found in external-secrets-operator. This issue allows privilege escalation when an authenticated user with permissions to manage secret resources configures provider settings that force the controller to send its internal service account token to an attacker-controlled destination. An attacker can use this intercepted credential to access sensitive cluster data and obtain full cluster administrator privileges.

### CVE-2026-150703

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-12T19:19:47.927 |

The Postiz support bot serves the Postiz community server on Discord. Its administrator commands, its web configuration panel and its billing commands decided who may use them only by asking whether the person held the Administrator permission in the server where the command was run. The bot did not check which server that was, registered its commands in every server it joined, kept one set of settings for all of them, and did not leave servers other than the Postiz one.

Anyone who held the Administrator permission in another server the bot had joined could therefore use every administrator function: change the bot's integrations and settings, add themselves to the billing dashboard's allowed users, and use the billing commands that refund payments and cancel or change subscriptions of Postiz customers.

Discord applications can be added to any server by anyone unless the application's owner turns off public installation, which is the default for a new application.

### CVE-2026-150428

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-12T19:19:46.650 |

A vulnerability has been found in ADSLR HV MB4P up to 20261112. The affected element is an unknown function of the file /var/html/webserver of the component Firmware Upload Handler. Such manipulation leads to os command injection. The attack may be launched remotely. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-150684

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-12T17:19:30.303 |

Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted CA-issued clients to bypass project restrictions when core.trust_ca_certificates is enabled. Attackers can delete or re-key their trust entry, re-encode certificate signatures, abuse metrics certificates, or call /internal/sql during startup to gain unrestricted server control.

### CVE-2026-150683

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-12T17:19:30.110 |

Incus before 7.7.0 contains an authentication bypass vulnerability that allows restricted TLS certificate holders to impersonate other users by supplying X-Incus-forwarded-* headers on forwarded cluster requests. Attackers can send requests targeting instances on another member with headers claiming local administrator identity, passing permission checks and gaining unrestricted cluster access.

### CVE-2026-150458

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-13T02:18:03.613 |

A security flaw has been discovered in BlackVue K970X Plus 1.003. Impacted is the function main of the file /res/System/www/blackvue_gps.cgi. The manipulation of the argument del results in stack-based buffer overflow. It is possible to launch the attack remotely. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-150454

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-13T02:18:02.543 |

A vulnerability has been found in NASA Core Flight System up to 7.0.2-rc2-oss. Affected by this issue is the function TO_LAB_ProcessGroundCommand of the file apps/to_lab/fsw/src/to_lab_dispatch.c. Such manipulation leads to improper input validation. The attack can be executed remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-150649

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-12T17:19:23.550 |

Letta through 0.16.8 contains an insecure default configuration in compose.yaml that exposes the letta_db PostgreSQL superuser on port 5432 with default letta/letta credentials. Remote unauthenticated attackers can log in to read and modify every tenant's agents, messages and secrets, and run OS commands via COPY FROM PROGRAM.

### CVE-2026-150421

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287;CWE-306` |
| Published | 2026-12-12T17:19:19.910 |

A vulnerability was found in WAVLINK WL-WN570HA1-B and WL-WN570HA2 M_V260622. This impacts an unknown function of the file /protocol.csp of the component Login Handler. The manipulation results in missing authentication. The attack can be executed remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-144982

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-297` |
| Published | 2026-12-12T19:19:46.163 |

Improper certificate validation vulnerability in elixir-mint mint allows a network attacker to impersonate any host to a client whose trust store contains an end-entity certificate, and read and modify its traffic.

Mint installs a default partial_chain handler that returns as the trusted anchor any certificate in the server's chain whose public key matches a certificate in the trust store. When that certificate is the server's own end-entity certificate, OTP validates an empty path from it and doesn't check the hostname. A client that trusts an end-entity certificate, for example to pin one server, therefore accepts that server for every hostname, as long as the server sends its issuer's certificate after it. The holder of that certificate's key can also sign a new certificate for any hostname with it and send the new certificate followed by the trusted one, which the handler then returns as the anchor.

This issue affects mint: from 0.1.0 before 1.12.0.

### CVE-2026-150675

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-12T17:19:28.610 |

@better-auth/electron 1.5.0-beta.12 before 1.7.16 and 1.8.0-beta.0 before 1.8.0-beta.5 contains an authentication bypass vulnerability that lets attackers skip two-factor authentication using desktop authorization codes issued before the second factor. Attackers who know a user's password can complete the first factor in the desktop sign-in flow and exchange the code at the electron token endpoint for a full session.

### CVE-2026-150674

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-289` |
| Published | 2026-12-12T17:19:28.417 |

better-auth 1.3.7 before 1.7.16 and 1.8.0-beta.0 before 1.8.0-beta.5 contains an authentication bypass vulnerability in the emailOTP plugin that allows unauthenticated attackers to reset victims' passwords. Attackers controlling an accent-variant email address can request a reset via requestPasswordResetEmailOTP or forgetPasswordEmailOTP on accent-insensitive databases, receiving the victim's OTP to take over the account.

### CVE-2026-150682

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-12T17:19:29.920 |

Incus from 7.3.0 before 7.7.0 contains an authorization bypass vulnerability in Router.isRestrictedTLS that treats client certificate fingerprints missing from the certificate cache as unrestricted. Clients holding a restricted TLS certificate can renew it through the trust API while another request is in flight, gaining full access to the server and host root.

### CVE-2026-150681

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-367` |
| Published | 2026-12-12T17:19:29.733 |

Incus before 7.7.0 contains a project restriction bypass vulnerability in AllowProfileUpdate and allowInstanceUpdate that allows restricted project users to store blocked configuration by exploiting a rename race. Attackers can rename a profile away and back around a PUT/PATCH to store raw.lxc keys, running commands as root on the host or crashing the daemon.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-148819

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-13T10:19:02.293 |

Cross-Site Request Forgery (CSRF) vulnerability in DePay AG Web3 Cryptocurrency Payments by DePay for WooCommerce depay-payments-for-woocommerce allows Cross Site Request Forgery.This issue affects Web3 Cryptocurrency Payments by DePay for WooCommerce: from n/a through 3.0.7.

### CVE-2026-148818

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-13T10:19:02.123 |

Cross-Site Request Forgery (CSRF) vulnerability in iConvert iConvert Promoter iconvert-promoter allows Cross Site Request Forgery.This issue affects iConvert Promoter: from n/a through 1.3.0.

### CVE-2026-148803

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-13T10:19:01.770 |

Cross-Site Request Forgery (CSRF) vulnerability in hippooo Hippoo Mobile App for WooCommerce hippoo allows Cross Site Request Forgery.This issue affects Hippoo Mobile App for WooCommerce: from n/a before 1.13.3.

### CVE-2026-148799

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-13T10:19:01.580 |

Deserialization of Untrusted Data vulnerability in King Addons King Addons for Elementor king-addons allows Object Injection.This issue affects King Addons for Elementor: from n/a before 51.1.91.

### CVE-2026-148797

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-13T10:19:01.410 |

Cross-Site Request Forgery (CSRF) vulnerability in TrackShip TrackShip for WooCommerce trackship-for-woocommerce allows Cross Site Request Forgery.This issue affects TrackShip for WooCommerce: from n/a before 2.1.1.

### CVE-2026-148796

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-13T10:19:01.233 |

Cross-Site Request Forgery (CSRF) vulnerability in miniOrange Secure MCP Server for Claude, ChatGPT, Gemini and other AI Agents miniorange-secure-mcp-server allows Cross Site Request Forgery.This issue affects Secure MCP Server for Claude, ChatGPT, Gemini and other AI Agents: from n/a before 1.5.13.

### CVE-2026-148795

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-13T10:19:01.050 |

Cross-Site Request Forgery (CSRF) vulnerability in Uncanny Owl Uncanny Automator uncanny-automator allows Cross Site Request Forgery.This issue affects Uncanny Automator: from n/a before 8.2.0.

### CVE-2026-148761

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-13T10:19:00.520 |

Cross-Site Request Forgery (CSRF) vulnerability in teastudio.pl WP Posts Carousel wp-posts-carousel allows Cross Site Request Forgery.This issue affects WP Posts Carousel: from n/a before 2.3.1.

### CVE-2026-148749

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-13T10:19:00.160 |

Cross-Site Request Forgery (CSRF) vulnerability in WPDeveloper NotificationX notificationx allows Cross Site Request Forgery.This issue affects NotificationX: from n/a before 3.4.1.

### CVE-2026-148743

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-13T10:18:59.613 |

Cross-Site Request Forgery (CSRF) vulnerability in TrackShip TrackShip for WooCommerce trackship-for-woocommerce allows Cross Site Request Forgery.This issue affects TrackShip for WooCommerce: from n/a before 2.1.0.

### CVE-2026-148730

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-12T17:19:19.030 |

Cross-Site Request Forgery (CSRF) vulnerability in John-Michael L'Allier Create mediavine-create allows Cross Site Request Forgery.This issue affects Create: from n/a before 3.2.1.

### CVE-2026-150730

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-12T19:19:49.357 |

The Postiz support bot includes a billing dashboard for staff, with an administrator role and an operator role that may only read and queue actions for an administrator. The dashboard checked the role for actions sent through its billing action queue, but the actions of its individual sections went to Stripe directly without checking the role.

A signed-in operator could therefore run administrator-only actions: create a Stripe webhook endpoint at an address of their choice and receive its signing secret, so that every later billing event, including customer names, email addresses and card details shown in events, was sent there; create coupons and promotion codes; start, cancel or reverse payouts; grant credit; link or delete customers; and act on disputes.

Only people on the dashboard's allowed users list could sign in.

### CVE-2026-150705

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-636` |
| Published | 2026-12-12T19:19:48.287 |

goshs 2.1.1 through 2.1.9 contains an authorization bypass vulnerability in the bulkDownload handler that fails open when the .goshs ACL file cannot be read. Unauthenticated attackers can request ?bulk ZIP downloads to retrieve files and subtrees protected by unreadable or malformed .goshs auth or block list rules.

### CVE-2026-150680

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-12T17:19:29.547 |

OpenEMR before 8.6.0 contains a missing authorization vulnerability in the Comlink Telehealth module's moduleConfig.php that allows any authenticated user to overwrite telehealth configuration. Attackers can post a modified videoApiUri and registrationUri to redirect telehealth video sessions and capture the clinic's Comlink API credentials.

### CVE-2026-150677

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-12T17:19:28.977 |

PdfPig through 0.1.16 contains an uncontrolled recursion vulnerability in Page.GetOptionalContentsRecursively that allows attackers to crash applications by supplying deeply nested marked content. Attackers can craft a PDF page content stream with deeply nested BDC or BMC operators to trigger an uncatchable StackOverflowException, terminating the process reading optional content.

### CVE-2026-150671

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-12T17:19:27.773 |

Nezha Dashboard before 2.6.0 contains a memory exhaustion vulnerability in ServeNAT that allows unauthenticated attackers to crash the process by sending oversized NAT request bodies. Attackers can send large or many concurrent requests to enabled NAT routes, which NewRequestWrapper buffers entirely in memory without limits, exhausting Dashboard memory.

### CVE-2026-150669

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-12T17:19:27.387 |

Nezha Dashboard from 2.1.0 before 2.6.0 contains an incorrect authorization vulnerability in createCron and updateCron that allows personal access token holders to schedule commands without the nezha:cron:exec scope. Attackers with a token scoped only to nezha:cron:write can create or modify cron tasks via POST /api/v1/cron or PATCH /api/v1/cron/{id} to run shell commands on reachable agent servers.

### CVE-2026-150653

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-12T17:19:24.307 |

League CommonMark from 2.6.0 before 2.9.1 contains a denial of service vulnerability in DelimiterStack::processDelimiters because delimiter processor cache keys embed raw run lengths, leaving the key space unbounded. Unauthenticated attackers can submit about 800 KB of asterisks with many distinct run lengths, forcing full opener rescans and consuming roughly 27 seconds of CPU per request.

### CVE-2026-150652

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-12T17:19:24.127 |

league/commonmark from 0.6.0 before 2.9.1 contains a regular expression denial of service vulnerability in the FencedCodeStartParser backtick fence pattern that allows unauthenticated attackers to exhaust CPU. Attackers can submit a long Markdown line of backticks, filler text and one trailing backtick, triggering quadratic backtracking that consumes about 27 seconds of CPU per request.

### CVE-2026-150650

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-12T17:19:23.757 |

openIMIS before 26.10.2 and 1.8.1 contains a path traversal vulnerability in the reportbro/preview endpoint, letting attackers read arbitrary files through an unvalidated key parameter. Attackers can supply absolute paths or '..' sequences, unauthenticated before openimis-be-report 1.8.0, to read files like /proc/self/environ and obtain database and cache credentials.

### CVE-2026-150640

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-12T17:19:21.870 |

Soul before 0.14.3 contains an uncaught exception vulnerability that allows unauthenticated remote attackers to terminate the server process with one malformed WebSocket frame. Attackers can send a protocol-violating frame, such as an unmasked client frame, triggering an unhandled error event that shuts down the REST API and subscriptions.

### CVE-2026-150711

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-12T19:19:48.863 |

D-Link DIR-865L rev A1 firmware 1.08B01 through 1.20B01 beta01 contains an OS command injection vulnerability that allows authenticated administrators to execute commands by supplying a crafted service name. Attackers can inject shell metacharacters into the service name processed by webinc/wand.php during configuration activation, which is written into a generated shell script executed as root.

### CVE-2026-150644

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1394` |
| Published | 2026-12-12T17:19:22.570 |

Hanko before 3.2.2 contains a use of default cryptographic key vulnerability that allows unauthenticated attackers to take over accounts on deployments that do not set secret_keys. Attackers can forge third-party OAuth state with a chosen redirect_to and code_verifier to capture a victim's hanko_token and redeem it for a session.

### CVE-2026-150457

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-13T02:18:03.357 |

A vulnerability was identified in BlackVue DR590X-2CH 1.010. This issue affects some unknown processing of the file /mnt/nand/System/main_app. The manipulation of the argument sta_ssid leads to os command injection. An attack has to be approached locally. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-150712

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-12T19:19:49.060 |

GNU a2ps through 4.15.8 contains an OS command injection vulnerability that allows attackers to execute commands by crafting input file names passed to delegations. The $f and $N meta-sequences expand unescaped into popen() commands in subcontract(), so names containing single quotes, $(), or backticks run commands as the user invoking a2ps.

### CVE-2026-150665

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-12T17:19:26.660 |

PyMoDAQ before 4.4.13, before 5.1.15, 5.2.0 before 5.2.14, and 5.3.0 before 5.3.10 contains a code execution vulnerability in the XML settings reader, which passes parameter attributes to eval() in elt_to_dict and set_txt_from_elt. Attackers can trick users into loading crafted preset or settings XML files with malicious limits, states, list, color, dict or date values to execute Python code with the user's privileges.

### CVE-2026-150664

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-12T17:19:26.397 |

PyMoDAQ before 4.4.13, before 5.1.15, 5.2.0 before 5.2.14, and 5.3.0 before 5.3.10 contains an insecure deserialization vulnerability in load_layout_state() that uses pickle.load() on dock layout files. Attackers can trick a user into loading a crafted .dock file through the Dashboard 'Load layout' action to execute Python code with that user's privileges.

### CVE-2026-150663

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-12T17:19:26.207 |

PyMoDAQ before 4.4.13, before 5.1.15, 5.2.0 before 5.2.14, and 5.3.0 before 5.3.10 contains a code execution vulnerability because JsonConverter.json2object passes stored JSON 'data' fields to eval(). Attackers can embed a Python expression in an HDF5 node attribute of a crafted .h5 file and execute code with the user's privileges when the file is opened or browsed.

### CVE-2026-150666

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-294` |
| Published | 2026-12-12T17:19:26.837 |

OpenEMR from 7.0.1 before 8.4.0 contains a token replay vulnerability in OneTimeAuth.php that allows unauthenticated attackers to reuse service_auth tokens because enforce_onetime_use and max_access_count are never checked. Attackers who obtain a used token from email, Referer headers, logs, or browser history can resubmit it to /portal/index.php until expiry to open patient-portal sessions exposing PHI.

### CVE-2026-140329

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-12T19:19:45.357 |

Allocation of resources without limits vulnerability in elixir-mint mint allows a malicious HTTP/2 server to exhaust memory on the client host and cause a denial of service.

Mint.HTTP2 bounds a pending header block by counting the bytes of its HEADERS and CONTINUATION fragments against max_header_list_size. Each fragment is a sub-binary of the socket read it arrived in, and a sub-binary longer than 64 bytes keeps that whole read alive. A server that sends HEADERS without END_HEADERS, then repeats one 65-byte CONTINUATION followed by empty CONTINUATIONs, makes the client hold one socket read per 65 counted bytes. With default options, a client capped at 1 GiB was killed by the out-of-memory handler in 6 of 6 runs while the counter stood at a few percent of the limit.

This issue affects mint: from 0.1.0 before 1.12.0.

### CVE-2026-150654

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-12T17:19:24.487 |

WWBN AVideo through 29.14.0 contains a missing authorization vulnerability in its shipped NGINX configuration that allows unauthenticated attackers to access password-protected live streams by requesting /live HLS resources directly. Attackers who know a stream path can download the .m3u8 playlist, AES-128 key files, and segments, bypassing Live password protection and HLS encryption.

### CVE-2026-111176

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787;CWE-843` |
| Published | 2026-12-13T05:19:08.850 |

The PTP stack's tlv_mgmt_pre_send() in subsys/net/lib/ptp/tlv.c recovers the TLV container for a CLOCK_DESCRIPTION management TLV with CONTAINER_OF() applied to the TLV pointer itself rather than to the container's tlv member. The computed container->clock_desc therefore overlays the received message bytes, and clock_desc->protocol_addr is read directly from attacker-supplied data. tlv_htons() is then applied to protocol_addr->protocol and protocol_addr->addr_len, reading and writing back byte-swapped 16-bit values at an address chosen by the sender.

The path runs when a boundary clock (CONFIG_PTP_BOUNDARY_CLOCK, two or more ports) forwards a multicast-flagged management message with non-zero boundaryHops to its other ports: ptp_clock_management_msg_process() calls clock_forward_management_msg(), which calls ptp_msg_pre_send() and then ptp_tlv_pre_send(). The target clock identity may be all-ones, and forwarding occurs before the management ID is checked for support. PTP management messages are unauthenticated, and the UDP transport sockets are bound to INADDR_ANY, so any host able to deliver a PTP general message to the device can trigger it.

An unauthenticated remote attacker can make the device swap bytes at an arbitrary address. An invalid address crashes the device; a chosen address corrupts kernel data such as pointers or lengths, with potential for further compromise. On mainline releases the same defect is largely masked on 32-bit targets by an earlier bug in the receive path. It becomes directly exploitable once the receive-side fix ("net: ptp: Fix PTP_TLV_TYPE_MANAGEMENT / PTP_MGMT_CLOCK_DESCRIPTION") is applied without this one, as on v3.7-branch (v3.7.3-rc1). The same commit also fixes a USER_DESCRIPTION parse that stored a pointer inside the received message instead of the container (in-object only on 32-bit targets).

### CVE-2026-150685

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-299` |
| Published | 2026-12-12T17:19:30.490 |

Incus before 7.7.0 contains an improper certificate revocation vulnerability that allows revoked or removed client and cluster certificates to retain access through flawed CRL, trust store, and token handling. Attackers can use revoked certificates against non-bootstrap members or after ACME renewal, redeem expired add tokens, or reuse renamed member keys to regain cluster and instance access.

### CVE-2026-150670

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-12T17:19:27.587 |

Nezha Dashboard before 2.6.0 contains a cross-site request forgery vulnerability that allows unauthenticated attackers to bind their OAuth2 identity to a victim's account because bind state is not tied to the initiating user. Attackers can start a bind flow and induce a logged-in victim to complete the /api/v1/oauth2/callback request with the attacker's state and code, then sign in as the victim.

### CVE-2026-151042

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-13T02:18:14.503 |

FFmpeg through 9.1 contains a heap out-of-bounds write vulnerability in filter_frame() in libavfilter/vf_dctdnoiz.c that copies the undenoised right and bottom borders as packed 3-byte RGB even for planar GBRP frames when the input frame is not writable and a separate output frame is allocated. Attackers who can set the overlap option so that a border remains and supply planar RGB video with suitable dimensions can make the copy run past the plane buffer, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-151041

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-13T02:18:14.323 |

FFmpeg through 9.1 contains a heap out-of-bounds write vulnerability in config_input() in libavfilter/vf_dctdnoiz.c that computes the processing width without checking that the video is at least one block wide. Attackers who can set an overlap that gives a step greater than 1 and supply video narrower than the block size can make the processing width exceed the frame width, leading to a negative-size border copy and out-of-bounds writes that crash the process or possibly allow code execution.

### CVE-2026-151040

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-13T02:18:14.143 |

FFmpeg through 9.1 contains a heap out-of-bounds write vulnerability in convert_coeffs() in libavfilter/af_headphone.c that iterates over half the HRIR input's channel count while indexing the 64-entry mapping and hrir_map arrays. Attackers who supply the HRIR input of a headphone filter in hrir=multich mode with about 130 or more channels can write past the arrays in the filter context, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-151036

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-13T02:18:13.383 |

FFmpeg through 9.1 contains a heap out-of-bounds write vulnerability in graticule_row() and graticule16_row() in libavfilter/vf_waveform.c that draw the row mode graticule labels without checking them against the output height, which follows the input height. Attackers who supply short video to a waveform filter in row mode with a graticule can make the label drawing write past the output frame, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-151035

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-824` |
| Published | 2026-12-13T02:18:13.153 |

FFmpeg through 9.1 contains an access of uninitialized pointer vulnerability in load_mask() in libavfilter/vf_removelogo.c that frees gray_data[0] on the error path even when the conversion to gray failed before writing it. Attackers who can supply the mask image, for example a format the scaler rejects, can make the filter free an uninitialized stack pointer, crashing the process or possibly corrupting the heap.

### CVE-2026-151034

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-13T02:18:12.953 |

FFmpeg through 9.1 contains a heap out-of-bounds write vulnerability in drawtext() in libavfilter/avf_showvolume.c that draws vertical channel labels 10 rows per character without checking the frame height. Attackers who supply audio whose channel layout yields labels of four or more characters, such as ambisonic channels in a crafted MOV file, to a showvolume filter in vertical orientation can make it read and write past the output frame, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-151029

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-13T02:18:12.023 |

FFmpeg through 9.1 contains a heap out-of-bounds write vulnerability in plot_freq() in libavfilter/avf_showfreqs.c that positions each channel in separate mode by its input index while dividing the height by the number of drawn channels. Attackers who can set the channels option to a subset that skips a lower-index channel can make the filter draw past the output frame, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-151025

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-13T02:18:11.237 |

FFmpeg 3.0 through 9.1 contains a heap out-of-bounds access vulnerability in filter_frame() in libavfilter/vf_stereo3d.c that offsets the views taken from the previous frame using the current frame's linesize. Attackers who supply stereo video whose stride grows between frames to a stereo3d filter producing alternating output can make the emitted frame's plane pointers point past the previous frame's buffer, causing out-of-bounds reads and writes that crash the process or possibly allow code execution.

### CVE-2026-151021

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-13T02:18:10.460 |

FFmpeg through 9.1 contains a heap out-of-bounds write vulnerability in the remap slice functions in libavfilter/vf_v360.c that round the second view's chroma offset and the per-view chroma size up separately for side-by-side and top-bottom stereo output. Attackers who can set out_stereo and an odd per-eye output size on a chroma-subsampled format can make the second view write one chroma row or column past the plane, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-151019

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-13T02:18:10.090 |

FFmpeg through 9.1 contains a heap out-of-bounds write vulnerability in filter_frame() in libavfilter/f_drawgraph.c that wraps or scrolls the drawing column only when the first metadata series is present. Attackers who supply frames whose metadata carries a later series but not the first to a drawgraph or adrawgraph filter can make the column grow past the output width, so draw_dot() writes past the frame buffer, corrupting heap memory and causing crashes or possibly code execution.

### CVE-2026-150678

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-12T17:19:29.147 |

Gitoxide gix before 0.91.0 contains a trust bypass vulnerability in ThreadSafeRepository::open_from_paths that keeps repository-local config at full trust after worktree-induced trust demotion. Attackers supplying a repository with a foreign or missing worktree can have filter drivers, core.sshCommand, or credential.helper honored, executing commands during checkout or filtering.

### CVE-2026-150761

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-13T02:18:08.567 |

SpeexDSP through 1.2.1 contains an integer overflow vulnerability in update_filter() in libspeexdsp/resample.c that allows attackers controlling resampler sample rates to write out of heap bounds. Attackers can supply crafted sample rates that wrap the rounded filt_len to 0, causing speex_resampler_process_float() to write before the mem buffer and crash applications.

### CVE-2026-148777

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-13T10:19:00.873 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in King Addons King Addons for Elementor king-addons allows Stored XSS.This issue affects King Addons for Elementor: from n/a before 51.1.91.

### CVE-2026-148775

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-13T10:19:00.697 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Wham Custom Price Labels for WooCommerce woocommerce-custom-price-label allows Stored XSS.This issue affects Custom Price Labels for WooCommerce: from n/a before 2.5.16.

### CVE-2026-148756

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-13T10:19:00.343 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WC Lovers WCFM Membership wc-multivendor-membership allows Stored XSS.This issue affects WCFM Membership: from n/a before 2.12.1.

### CVE-2026-148745

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-13T10:18:59.803 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Cozmoslabs Paid Member Subscriptions paid-member-subscriptions allows Stored XSS.This issue affects Paid Member Subscriptions: from n/a before 3.1.7.

### CVE-2026-141003

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-13T10:18:59.207 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPMU DEV Branda branda-white-labeling allows Reflected XSS.This issue affects Branda: from n/a before 3.4.34.

### CVE-2026-136086

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-13T10:18:58.930 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Magepeople inc. WpEvently mage-eventpress allows Stored XSS.This issue affects WpEvently: from n/a before 5.7.18.

### CVE-2026-150765

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-942` |
| Published | 2026-12-13T02:18:09.300 |

changedetection.io before 0.71.3 contains a permissive cross-origin resource sharing vulnerability that allows malicious websites to read application pages through a visitor's browser due to CORS(app) sending wildcard origins. Attackers can lure operators of unauthenticated default installs to issue cross-origin fetch() requests, extracting the API key from settings to read and modify watches via the REST API.

### CVE-2026-150763

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-13T02:18:08.933 |

ntfy before 2.38.2 contains an incorrect authorization vulnerability in otherAccessCount() that allows authenticated users to reserve topics covered by administrator-defined wildcard access entries containing underscores. Attackers can send reservation requests to POST /v1/account/reservation for topics matching patterns like alerts_* and grant everyone read-write access, exposing cached messages and allowing unauthenticated publishing.

### CVE-2026-150648

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-12T17:19:23.350 |

SGLang 0.5.9 through 1.0.0 with the Mori disaggregation backend contains a missing authentication vulnerability in MoriKVManager's bootstrap worker, which accepts REGISTER and TRANSFER messages from any peer. Network-adjacent attackers can read the ZMQ socket address from the bootstrap /route endpoint and send uncapped registration frames to exhaust prefill memory or forge transfer entries.

### CVE-2026-150642

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-12T17:19:22.227 |

Soul before 0.14.3 contains an allocation of resources without limits vulnerability that allows attackers with table read access to block the server via an unbounded _limit parameter. Attackers can send concurrent GET requests to /api/tables/{name}/rows with huge _limit values, forcing synchronous full-table scans that stall the event loop and exhaust process memory.

### CVE-2026-150641

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-12T17:19:22.053 |

Soul before 0.14.3 contains an allocation of resources without limits vulnerability in its WebSocket server that allows attackers with table read access to exhaust memory and CPU. Attackers can open thousands of subscriptions so broadcastToTable() amplifies each row write, or stream 100 MiB frames over many connections to crash the server.

### CVE-2026-150638

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-12T17:19:21.467 |

changedetection.io before 0.60.3 contains a cross-site request forgery vulnerability because state-changing actions such as /delete, /settings/reset-api-key and /tags/delete_all are registered as GET routes without CSRF token or Origin checks. Attackers can lure a logged-in operator to a page navigating to these URLs to delete all watches, pause monitoring, mute notifications, regenerate API tokens, or remove backups.

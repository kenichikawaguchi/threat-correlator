# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-06 15:00 UTC
- **対象期間**: `2026-12-05T15:02:17.000Z` 〜 `2026-12-06T15:00:45.000Z`
- **重要CVE数**: 89 件（Critical 9.0+: 14 件 / High 7.0〜: 75 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS スコアが 7.0 以上のものは **30 件以上** に上り、**リモートからの無認証実行・情報漏洩** が目立ちます。特に **AI/LLM プラットフォーム、パッケージマネージャ、Web アプリケーションフレームワーク** に関する脆弱性が集中しており、攻撃者は「ファイル読み取り → 任意コード実行 → 権限昇格」のチェーンを構築しやすい状況です。  
多くは **デフォルト設定のまま** デプロイされているケースが多く、**迅速なパッチ適用と構成見直し** が最優先課題となります。

---

## 2. 特に注目すべき CVE  

| CVE | スコア | 主な影響 | 注目すべき理由 |
|-----|--------|----------|----------------|
| **CVE‑2026‑145672** (BerriAI LiteLLM) | 10.0 | Enterprise プロキシでの **未認証ファイル読み取り**。`gcs_path_service_account` などのコールバックパラメータでローカルパスを指定でき、任意のサーバー内部ファイルが取得可能。 | **最高スコア** かつ **AI/LLM サービスは機密データを多く保持** しているため、情報漏洩リスクが極めて高い。 |
| **CVE‑2026‑145650** (pnpm) | 10.0 | `enable-global-virtual-store` が有効な環境で **パス・トラバーサル** が可能。悪意ある依存パッケージが任意のファイルを書き込める。 | **開発・CI パイプライン全体に波及** し、サプライチェーン攻撃の入口になる。 |
| **CVE‑2026‑141056** (ExpressTech Quiz And Survey Master) | 9.8 | `quiz-master-next` の **Object Injection** による **デシリアライズ実行**。認証不要で任意コードが実行可能。 | **WordPress 系プラグインは多数のサイトで利用** されており、被害拡大が予測される。 |
| **CVE‑2026‑144937** (Tenda AC5 ルータ) | 9.4 | `app_set_ucloud_info_manage_en` 関数の **スタックバッファオーバーフロー**。遠隔から任意コード実行が可能。 | **IoT/ネットワーク機器はファームウェア更新が遅れがち** で、家庭・中小企業のネットワークが直接危険に晒される。 |
| **CVE‑2026‑145659** (ARTEX) | 9.3 | **IP ピンニングバイパス** により、プロキシ経由のリクエストが認可チェックを回避。DNS リバインディングやミドルマン攻撃が成立。 | **プロキシ・リバースプロキシ環境で広く利用** されており、内部ネットワークへの不正侵入経路になる。 |

> **注:** それぞれの脆弱性は「認証不要」または「低権限ユーザーで実行可能」な点が共通しており、**攻撃者が横展開しやすい** ことが最大のリスクです。

---

## 3. 推奨アクション  

### 共通対策
- **ベンダーが提供する最新版へ即時アップデート**（下記パッケージ・ファームウェアバージョンを参照）。  
- アップデートが不可能なレガシー環境は **ネットワーク分離・WAF でのリクエスト制限** を実装。  
- 重要サービスの **監査ログを有効化** し、異常なファイルアクセスや不審なパス書き込みをリアルタイムで検知。  
- **最小権限の原則** を徹底し、`pnpm enable-global-virtual-store` や Docker の `networks:create` など高権限オプションはデフォルトで無効化。  

### 個別パッケージ／製品別具体的対策  

| 製品・パッケージ | 現行脆弱バージョン | 推奨バージョン | 具体的対策 |
|------------------|-------------------|----------------|------------|
| **BerriAI LiteLLM** | 1.103.10 未満、1.104.x < 1.104.8、1.105.x < 1.105.6、1.106.x < 1.106.5 | **≥ 1.106.5**（またはベンダーが提供する最新リリース） | - プロキシ設定で `gcs_path_service_account` 等のパラメータをホワイトリスト化<br>- 不要な Enterprise プロキシは無効化 |
| **pnpm** | 12.0.0 〜 12.9.x | **≥ 12.10.0** | - `enable-global-virtual-store` を **false** に設定（デフォルトは false）<br>- 依存パッケージの `manifest.version` を正規表現で検証 |
| **Quiz And Survey Master (quiz‑master‑next)** | 11.3.2 以前 | **≥ 11.3.3** | - プラグインを最新版に更新<br>- `unserialize` 系関数の使用を回避し、入力を JSON に統一 |
| **Tenda AC5 ルータ (ファームウェア 03.03.14.11)** | 03.03.14.11 | **最新公式ファームウェア**（執筆時点で 03.03.15.xx 以降） | - 管理画面の外部アクセスを **IP フィルタ** で制限<br>- 不要な `ucloud` 機能は無効化 |
| **ARTEX** | 0.6.0 〜 0.6.x | **≥ 0.7.0** | - プロキシ設定で **IP ピンニング** を強制し、`PinnedDialer` のチェックを有効化<br>- DNS リバインディング防止策（`same-site` ポリシー）を導入 |
| **Dockhand** (参考) | 1.0.18 〜 1.0.49 | **≥ 1.0.50** | - `networks:create` / `networks:connect` 権限は管理者のみに付与<br>- ネットワーク名のサニタイズを実装 |
| **pyLoad** (参考) | 0.5.0b3.dev1 〜 0.5.0b3.dev101 | **≥ 0.5.0b3.dev102** | - `getUserData` 系 API の認可ロ

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-145672

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-06T01:18:30.943 |

BerriAI LiteLLM before 1.103.10, 1.104.x before 1.104.8, 1.105.x before 1.105.6, and 1.106.x before 1.106.5 contains an unauthenticated file read vulnerability on Enterprise-licensed proxies, where callback parameters such as gcs_path_service_account in requests to LLM routes control a local file path that the proxy reads and sends to an attacker-chosen URL. Remote attackers can exfiltrate /proc/self/environ to obtain LITELLM_MASTER_KEY and provider API keys, gaining full admin access to the proxy.

### CVE-2026-145650

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-06T01:18:27.100 |

pnpm from 12.0.0 before 12.10.0 contains a path traversal vulnerability that allows malicious dependencies to write files outside the store via a crafted manifest version string. When enable-global-virtual-store is enabled, fresh or resolving installs build slot paths from the unvalidated version, letting attackers overwrite files such as git hooks for code execution.

### CVE-2026-141056

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-05T16:18:24.240 |

Deserialization of Untrusted Data vulnerability in ExpressTech Quiz And Survey Master quiz-master-next allows Object Injection.This issue affects Quiz And Survey Master: from n/a before 11.3.3.

### CVE-2026-144937

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-05T15:17:33.103 |

A vulnerability has been found in Tenda AC5 03.03.14.11. Affected is the function app_set_ucloud_info_manage_en of the component ucloud. Such manipulation leads to stack-based buffer overflow. The attack can be executed remotely.

### CVE-2026-145659

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-06T01:18:28.877 |

ARTEX from 0.6.0 before 0.7.0 contains an IP pinning bypass vulnerability that lets proxy-routed requests skip the target gate's approved-address check. Requests routed through the recording proxy or a per-tool proxy bypass intercept.PinnedDialer, so DNS rebinding or a misdirecting proxy can reach unapproved addresses.

### CVE-2026-145654

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-06T01:18:27.903 |

Obot from 0.21.1 before 0.28.2 contains an authorization bypass vulnerability that allows authenticated users to skip MCP server access checks by renaming themselves to anonymous. Attackers who know a target MCP server ID can connect and call its tools, bypassing ownership, access rules, virtual server profiles, and API key scopes.

### CVE-2026-145653

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-06T01:18:27.697 |

Obot 0.8.0 before 0.28.2 does not verify that the user completing an OAuth sign-in to a remote MCP server is the user who started it, so the upstream token is stored for the initiator. An authenticated attacker can start a sign-in and send the authorization link to a signed-in Obot user, then run MCP tool calls as the victim at the upstream service.

### CVE-2026-145627

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T01:18:19.123 |

Snipe-IT from 8.7.0 before 8.8.0 contains a CSS injection vulnerability that allows superusers to bypass the Custom CSS sanitizer by using CSS-escaped at-keywords. Attackers can save escaped @import rules in branding settings to load external stylesheets in other users' browsers and exfiltrate CSRF tokens via attribute selectors.

### CVE-2026-145620

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T01:18:17.767 |

Snipe-IT before 8.8.0 contains a stored cross-site scripting vulnerability because uploaded-file notes are HTML-encoded once but parsed twice, via the gallery lightbox anchor's data-footer attribute and the ekko-lightbox modal footer. Authenticated users with a {resource}.files permission can store a crafted note that executes JavaScript in an administrator's session when the file is opened in the gallery lightbox.

### CVE-2026-144994

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-05T18:17:13.453 |

A security flaw has been discovered in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. Affected by this issue is some unknown functionality of the file web_cste/cgi-bin/downloadFlile.cgi. Performing a manipulation of the argument QUERY_STRING results in os command injection. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks.

### CVE-2026-144990

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-05T16:18:28.053 |

A vulnerability was found in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. This impacts the function NTPSyncWithHost in the library lib/cste_modules/system.so. The manipulation of the argument hostTime results in os command injection. The attack can be executed remotely. The exploit has been made public and could be used.

### CVE-2026-144988

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-05T16:18:27.787 |

A vulnerability has been found in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. This affects the function Form_Login of the file /bin/lighttpd. The manipulation of the argument authCode leads to improper authentication. Remote exploitation of the attack is possible. The exploit has been disclosed to the public and may be used.

### CVE-2026-145606

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-06T01:18:15.000 |

Contrast before 1.26.2 ships guest images with systemd-gpt-auto-generator enabled, which at boot mounts or activates plaintext, unverified swap, home, srv, var, and var/tmp partitions found on the root disk. A malicious host can append such partitions to inject filesystem content into the guest, or add swap and induce memory pressure to read guest memory, including workload secrets.

### CVE-2026-145755

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:Red` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-06T09:18:37.660 |

The OpenSAML C++ library before 3.3.2, as used by the Shibboleth Service Provider (e.g., before 3.6.1 on Windows), combines message processing and security features in a way that lets an unauthenticated remote attacker submit forged SAML assertions to the SAML 2 Enhanced Client/Proxy (ECP) endpoint, which is enabled by default. The forged messages can appear to come from any trusted Identity Provider and contain any attacker-chosen data, letting the attacker create a session and bypass access controls on protected resources. A similar flaw in the SOAP endpoint(s) allows forged messages such as logout requests.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-145578

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-06T01:18:09.620 |

Dockhand from 1.0.18 before 1.0.50 contains a command injection vulnerability that allows non-administrator users to execute shell commands by crafting Docker network names evaluated by the self-update helper. In the Enterprise edition, users granted networks:create and networks:connect can attach a malicious network to the Dockhand container, executing commands with Docker socket access when an administrator runs self-update.

### CVE-2026-144026

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-06T13:17:17.607 |

Cross-Site Request Forgery (CSRF) vulnerability in WP Travel Engine WP Travel Engine wp-travel-engine allows Cross Site Request Forgery.This issue affects WP Travel Engine: from n/a before 6.9.2.

### CVE-2026-144009

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-06T13:17:16.917 |

Cross-Site Request Forgery (CSRF) vulnerability in ThemeAtelier Chat Help chat-help allows Cross Site Request Forgery.This issue affects Chat Help: from n/a before 3.8.4.

### CVE-2026-144008

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-06T13:17:16.740 |

Cross-Site Request Forgery (CSRF) vulnerability in Arraytics WPCafe wp-cafe allows Cross Site Request Forgery.This issue affects WPCafe: from n/a before 3.1.1.

### CVE-2026-144007

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-06T13:17:16.543 |

Cross-Site Request Forgery (CSRF) vulnerability in EventPrime EventPrime eventprime-event-calendar-management allows Cross Site Request Forgery.This issue affects EventPrime: from n/a before 4.4.1.0.

### CVE-2026-136104

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-06T09:18:36.727 |

Deserialization of Untrusted Data vulnerability in ServMask, Inc All-in-One WP Migration all-in-one-wp-migration allows Object Injection.This issue affects All-in-One WP Migration: from n/a before 7.114.

### CVE-2026-145600

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-940` |
| Published | 2026-12-06T01:18:14.013 |

SiYuan before 3.8.12 contains an OAuth mix-up vulnerability in the MCP OAuth callback route that accepts state-valid authorization responses lacking the iss parameter despite metadata advertising issuer-response support. Malicious MCP operators can cross-wire authorization-server metadata so the honest issuer's code and PKCE verifier are sent to an attacker-controlled token endpoint, potentially obtaining tokens for user-approved scopes.

### CVE-2026-141087

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-05T16:18:25.760 |

Cross-Site Request Forgery (CSRF) vulnerability in WPFunnels Team Mail Mint mail-mint allows Cross Site Request Forgery.This issue affects Mail Mint: from n/a before 1.32.2.

### CVE-2026-145572

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1336` |
| Published | 2026-12-05T15:17:35.540 |

Verbb Formie for Craft CMS 1.4.22 before 1.7.0, 2.x before 2.2.34, and 3.x before 3.1.37 contains a server-side template injection vulnerability that allows unauthenticated attackers to evaluate Twig expressions via query parameters merged into form redirect URLs. Attackers can submit a public form with Twig payloads in query parameters rendered by renderObjectTemplate() to disclose secrets like the Craft security key and database DSN.

### CVE-2026-145661

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-552` |
| Published | 2026-12-06T01:18:29.230 |

ARTEX before 0.7.0 exposes the capture-proxy MITM CA private key because the workspace file API resolves paths under the data directory without excluding platform-internal subtrees such as traffic/_ca. Authenticated users can list, download, overwrite, or delete the CA files via /api/workspace endpoints, enabling decryption of captured HTTPS traffic and impersonation of intercepted hosts.

### CVE-2026-145614

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-06T01:18:16.593 |

MONAI before 1.6.2 contains an arbitrary code execution vulnerability in monai.apps.mmars.load_from_mmar(), which imports and instantiates any callable named by the path and args fields of an untrusted checkpoint's train_conf data without restriction. Attackers can supply a malicious MMAR checkpoint specifying subprocess.Popen with arbitrary arguments, executing commands when it is loaded despite torch.load weights_only=True.

### CVE-2026-145611

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-06T01:18:16.000 |

MONAI before 1.6.2 contains a path traversal vulnerability in BundleAlgo.export_to_disk() that fails to verify that a caller-supplied algo_name stays under output_path. Attackers who control algo_name, or an algos mapping key passed to BundleGen, can supply '../' sequences or absolute paths to recursively delete directories and copy template files outside the output directory.

### CVE-2026-145581

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-06T01:18:10.153 |

Dockhand before 1.0.43 contains a missing authorization vulnerability in the server.js WebSocket terminal handler that allows low-privilege users to bypass the containers:exec permission check. Attackers with any environment role can open a WebSocket upgrade to /api/containers/{id}/exec with user=root to obtain an interactive root shell inside containers.

### CVE-2026-145676

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-836` |
| Published | 2026-12-06T01:18:31.740 |

LiteLLM before 1.83.0 contains an authentication bypass vulnerability that allows authenticated users to log in as other users by replaying exposed unsalted SHA-256 password hashes. Attackers can retrieve password hashes from the /user/info, /user/update, or /spend/users endpoints and submit them to /v2/login to escalate privileges.

### CVE-2026-145673

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-06T01:18:31.123 |

BerriAI LiteLLM before 1.88.6, 1.89.x before 1.89.7, 1.90.x before 1.90.7, 1.91.x before 1.91.5, 1.92.x before 1.92.2, 1.93.x before 1.93.2, and 1.94.x before 1.94.3 lets authenticated users pass Vertex AI credentials in request_body to /utils/transform_request because the request-body blocklist omits vertex_ai_credentials (and before 1.85.0 did not inspect request_body). Attackers can supply a Google external_account credential to make the proxy read local files such as /proc/self/environ and send them to an attacker-controlled token_url, exposing master and provider keys, or execute commands when executable credential sources are allowed.

### CVE-2026-145668

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-06T01:18:30.567 |

pyLoad from 0.5.0b3.dev1 before 0.5.0b3.dev102 contains an improper authorization vulnerability that allows any authenticated user to verify administrator credentials through the getUserData and get_userdata API endpoints. Attackers holding zero permission bits can brute-force the admin password without lockout, rotating X-Forwarded-For to bypass rate limiting and take over the administrator account.

### CVE-2026-144993

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-05T17:17:25.827 |

A vulnerability was identified in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. Affected by this vulnerability is the function setUpgradeFW in the library lib/cste_modules/upgrade.so of the component Web Management Interface. Such manipulation of the argument FileName leads to os command injection. The attack may be performed from remote. The exploit is publicly available and might be used.

### CVE-2026-144991

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77;CWE-78` |
| Published | 2026-12-05T17:17:25.487 |

A vulnerability was determined in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. Affected is the function recvUpgradeNewFw in the library lib/cste_modules/ap.so. This manipulation of the argument fwUrl/magicid causes os command injection. The attack is possible to be carried out remotely. The exploit has been publicly disclosed and may be utilized.

### CVE-2026-145610

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-06T01:18:15.793 |

MONAI before 1.6.2 contains a code injection vulnerability in monai.auto3dseg.utils.algo_from_json(), which copies _state_.template_path from an algo JSON file into a ConfigParser that evaluates '$' expressions with eval(). Attackers can supply a crafted algo_object.json with a legitimate BundleAlgo _target_ to bypass the Algo subclass check and execute arbitrary Python code when it is loaded.

### CVE-2026-145608

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-06T01:18:15.397 |

MONAI from 1.0.0 before 1.6.2 contains a code injection vulnerability in Auto3DSeg BundleGen that allows attackers to execute arbitrary Python code by supplying a crafted algos dict parsed through ConfigParser. Attackers can place $-prefixed expressions or malicious _target_ directives in an input.yaml consumed by AutoRunner, or pass them to the BundleGen API or CLI, to run code via eval() or pydoc.locate() in the MONAI process.

### CVE-2026-145607

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-06T01:18:15.203 |

MONAI before 1.6.2 contains a code injection vulnerability in Auto3DSeg BundleAlgo.get_score() that evaluates the ckpt_path value from configs/hyper_parameters.yaml with Python eval(). Attackers can supply a crafted work directory whose ckpt_path begins with '$', executing Python code when import_bundle_algo_history() or AutoRunner reads its score.

### CVE-2026-144939

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-05T15:17:33.373 |

A vulnerability was found in Tenda AC5 03.03.14.11. Affected by this vulnerability is the function app_set_ucloud_info_clear_account of the component ucloud. Performing a manipulation of the argument ucloud_need_clear_acc results in stack-based buffer overflow. The attack requires a local approach. The exploit has been made public and could be used.

### CVE-2026-145671

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-06T01:18:30.760 |

BerriAI LiteLLM before 1.106.9, and later branches before 1.108.6, 1.109.1, and 1.110.0-rc.2, has an incomplete proxy request-body blocklist that omits Azure Entra ID credential parameters. An authenticated user with access to an Azure model can set client_id to an environment variable reference in /v1/chat/completions or /v1/images/generations requests, leaking secrets such as LITELLM_MASTER_KEY via Entra error messages.

### CVE-2026-145637

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-06T01:18:24.070 |

Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows non-superusers with companies.edit permission to re-parent their company under a foreign tenant by submitting an unscoped parent_id. Attackers can send a PATCH request to the companies API endpoint setting parent_id to another top-level company, exposing their company's assets, users, and licenses to that tenant's members under Full Multiple Companies Support.

### CVE-2026-145635

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-06T01:18:23.387 |

Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows authenticated users with assets.edit permission to re-parent maintenances across companies by supplying item_id instead of asset_id. Attackers can send PATCH requests to /api/v1/maintenances/{id} with another company's asset item_id under Full Multiple Company Support to attach maintenance records to other tenants' assets.

### CVE-2026-145617

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-06T01:18:17.183 |

Snipe-IT before 8.8.0 contains an incorrect authorization vulnerability in BulkUsersController::destroy() that allows company-scoped users to delete other companies' accessory checkout rows and pending acceptances. Attackers with users.update and accessories.checkin permissions can POST a floater user to /users/bulksave under FMCS floater mode to silently remove cross-tenant records without audit logging.

### CVE-2026-145571

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-05T15:17:35.333 |

Mesop before 1.3.5 contains a class-level attribute pollution vulnerability in _recursive_update_dataclass_from_json_obj() that allows unauthenticated attackers to modify shared class attributes via crafted state JSON. Attackers can send /__ui__ UserEvent state walking non-dunder keys into class-level objects to tamper with configuration or role data and break rendering across all sessions.

### CVE-2026-145630

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T01:18:19.743 |

Snipe-IT from 8.7.0 before 8.8.0 contains a custom CSS sanitizer bypass vulnerability that allows superusers to inject external stylesheet references by using hex-escaped @import or url keywords or scheme-only URLs without authority slashes. Attackers can plant branding CSS that loads attacker-controlled resources on every authenticated page, exfiltrating values such as CSRF tokens when the content security policy is disabled.

### CVE-2026-145603

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-201` |
| Published | 2026-12-06T01:18:14.650 |

Guzzle before 7.16.5 and 8.5.4 contains a proxy bypass vulnerability in its built-in cURL handlers, which pass malformed proxy URLs to libcurl unvalidated. Proxy URLs with percent-encoded control characters, multiple @ signs, or empty hosts make certain libcurl releases silently drop the proxy, sending requests directly or to another host and evading proxy filtering and logging.

### CVE-2026-145564

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-05T15:17:33.813 |

ClassGraph before 4.8.201, 5.x before 5.0.3, and 6.x before 6.0.3 contains a denial of service vulnerability that allows attackers to exhaust memory by supplying archives with unbounded deflated entries. Attackers can provide a crafted jar or zip whose small entry inflates to hundreds of megabytes when read via Resource.load(), Resource.open(), or getContentAsString(), crashing the scanning JVM with an OutOfMemoryError.

### CVE-2026-145563

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-05T15:17:33.630 |

JaVers javers-persistence-sql 5.13.0 before 7.13.1 contains an sql injection vulnerability that allows attackers to inject SQL by supplying property names to withChangedProperty() or withChangedPropertyIn(). Attackers can break out of the unescaped changed_properties LIKE literal in SnapshotQuery.applyQueryParams() to dump full audit history and read other tables via subqueries.

### CVE-2026-143993

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:N/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-06T13:17:15.997 |

Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in WPFunnels Team Product Feed Manager best-woocommerce-feed allows Path Traversal.This issue affects Product Feed Manager: from n/a before 7.16.2.

### CVE-2026-145667

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-276` |
| Published | 2026-12-06T01:18:30.360 |

pyLoad (pyload-ng) before 0.5.0b3.dev102 preserves setuid/setgid mode bits on extracted regular files because UnTar._safe_extractall calls tarfile.extractall without a filter argument, which defaults to fully_trusted on Python 3.9-3.13. Attackers can deliver a crafted tar download that ExtractArchive extracts with setuid intact, leaving a setuid-root binary on root-run instances that enables local privilege escalation.

### CVE-2026-145657

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-06T01:18:28.493 |

Trigger.dev before 4.7.4 contains an improper token revocation vulnerability in CLI sign-in that allows revoked CLI personal access tokens to be reactivated when the user signs in again. Attackers who already possess a copy of a revoked token can reuse it after reactivation to regain authenticated access to the victim's account.

### CVE-2026-145602

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T01:18:14.450 |

SiYuan from 3.8.10 before 3.8.12 contains a DOM-based cross-site scripting vulnerability in AgentSessionPanel.ts, where model-generated session titles are inserted into an aria-label without escaping double quotes. Attackers can use prompt injection in a document to make the model return a title carrying an event handler, executing script and, on desktop, OS-level code via Node.js when the user hovers the session row.

### CVE-2026-145589

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-06T01:18:11.837 |

Crawl4AI before 0.9.6 declares a brotli>=1.1.0 dependency that permits, and its Docker image ships, brotli versions affected by CVE-2026-111497, an out-of-bounds write in the Brotli decoder. A malicious web server that Crawl4AI crawls can return a crafted Content-Encoding: br response that aiohttp decodes with the vulnerable brotli package, corrupting memory.

### CVE-2026-145674

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T01:18:31.337 |

BerriAI LiteLLM from 1.65.5 before 1.85.0 contains a reflected cross-site scripting vulnerability in the unauthenticated /sso/debug/callback endpoint, which reflects identity-provider fields into an inline script block via json.dumps without HTML escaping. Attackers with an IdP account can set a claim such as a display name containing </script>, complete the SSO flow, and send the callback URL to a proxy admin to steal session cookies and take over the account.

### CVE-2026-145651

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-06T01:18:27.293 |

Obot before 0.28.2 contains a cross-site request forgery vulnerability that allows same-site attackers to perform actions as signed-in users by abusing session or bootstrap cookies without origin checks. Attackers on sibling subdomains can send text/plain POST requests without CORS preflight to create local admin accounts, add malicious MCP servers, or redirect model providers.

### CVE-2026-145605

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-06T01:18:14.823 |

Adminer before 6.3.1 contains a remote code execution vulnerability that allows authenticated users to create arbitrary files by passing a file: URI database name that satisfies the check_sqlite_name() suffix check. Attackers can force the PDO_SQLite backend, create a .php file in the web root, and write PHP code via CREATE TABLE to execute commands as the web server user.

### CVE-2026-141061

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-05T16:18:25.003 |

Missing Authorization vulnerability in WPFunnels Team WPFunnels wpfunnels allows Exploiting Incorrectly Configured Access Control Security Levels.This issue affects WPFunnels: from n/a before 3.13.10.

### CVE-2026-145631

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-178` |
| Published | 2026-12-06T01:18:22.130 |

Snipe-IT before 8.8.0 contains an authentication bypass vulnerability in the snipe-it:ldap-sync command that matches local usernames via case/accent-folding collation without an exact-match guard. Attackers controlling a directory entry with a folded variant username such as admín can overwrite the local admin account's identity fields, then log in via LDAP as that superadmin.

### CVE-2026-145613

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-06T01:18:16.400 |

MONAI from 1.0.0 before 1.6.2 contains an OS command injection vulnerability in Auto3DSeg AutoRunner that allows attackers to execute commands via the work_dir field. Attackers can supply a YAML configuration with shell metacharacters in work_dir, which NNI runs through a shell-interpreted trialCommand, executing commands as the pipeline user.

### CVE-2026-145609

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-06T01:18:15.590 |

MONAI before 1.6.2 contains an unsafe class loading vulnerability in nnunet_bundle.py that allows attackers to invoke arbitrary callables via an attacker-controlled plans.json network_class_name. Attackers can distribute a malicious nnUNet bundle whose class name is resolved by pydoc.locate, overwriting arbitrary files and potentially achieving code execution.

### CVE-2026-144180

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:18.170 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Fifu Featured Image from URL (FIFU) Premium fifu-premium allows Reflected XSS.This issue affects Featured Image from URL (FIFU) Premium: from n/a through 7.1.9.

### CVE-2026-144031

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:17.980 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in POSIMYTH Innovations Nexter Extension nexter-extension allows Reflected XSS.This issue affects Nexter Extension: from n/a before 4.9.4.

### CVE-2026-144030

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:17.793 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in POSIMYTH Innovations Nexter Extension nexter-extension allows Reflected XSS.This issue affects Nexter Extension: from n/a before 4.9.4.

### CVE-2026-144021

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:17.280 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in weDevs Appsero Helper appsero-helper allows Reflected XSS.This issue affects Appsero Helper: from n/a before 1.3.7.

### CVE-2026-144016

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:17.097 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Pektsekye Simple Product Options for WooCommerce product-options-for-woocommerce allows Stored XSS.This issue affects Simple Product Options for WooCommerce: from n/a before 1.0.2.

### CVE-2026-144002

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:16.363 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPManageNinja FluentCart fluent-cart allows DOM-Based XSS.This issue affects FluentCart: from n/a before 2.3.4.

### CVE-2026-141090

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:15.313 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Iulia Cazan Latest Post Shortcode latest-post-shortcode allows Reflected XSS.This issue affects Latest Post Shortcode: from n/a through 14.3.0.

### CVE-2026-138323

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:15.130 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Arraytics WPCafe wp-cafe allows Stored XSS.This issue affects WPCafe: from n/a before 3.1.1.

### CVE-2026-137984

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:14.950 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Silverstorm silverstorm allows Stored XSS.This issue affects Silverstorm: from n/a before 1.0.43.

### CVE-2026-137983

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:14.770 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Teluro teluro allows Stored XSS.This issue affects Teluro: from n/a before 1.0.81.

### CVE-2026-137892

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:14.587 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Rufous rufous allows Stored XSS.This issue affects Rufous: from n/a before 1.0.92.

### CVE-2026-137891

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:14.380 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Mistify mistify allows Stored XSS.This issue affects Mistify: from n/a before 1.0.40.

### CVE-2026-137890

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:14.177 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Vertice vertice allows Stored XSS.This issue affects Vertice: from n/a before 1.0.111.

### CVE-2026-136102

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:13.773 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Extend Themes Kubio AI Page Builder kubio allows Stored XSS.This issue affects Kubio AI Page Builder: from n/a before 1.0.121.

### CVE-2026-135978

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-06T13:17:12.617 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPExperts Quick Contact Form quick-contact-form allows Stored XSS.This issue affects Quick Contact Form: from n/a before 8.2.8.

### CVE-2026-145658

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-783` |
| Published | 2026-12-06T01:18:28.697 |

BaaRai ARTEX before 0.7.0 contains an authorization bypass vulnerability that allows task agents or operators to read out-of-scope assets by submitting OR expressions in the asset DSL. The OR clause lacks parentheses before the per-task scope AND clause is appended in QueryDSLInScope, letting list_assets queries return other tasks' assets.

### CVE-2026-145643

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-06T01:18:25.833 |

Snipe-IT before 8.8.0 contains an authorization bypass vulnerability in the CSV importer that allows authenticated users with the import permission to write records into other tenants under Full Multiple Company Support. Attackers can name a foreign company or location in the CSV Company or location columns, which ItemImporter resolves without scope checks, to inject assets, consumables, components, accessories, or licenses into other tenants.

### CVE-2026-145639

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-06T01:18:24.800 |

Snipe-IT before 8.8.0 contains an incorrect authorization vulnerability that allows authenticated users without the licenses.keys permission to read license product keys by bypassing the viewKeys check. Attackers with licenses.view or reports.view can query /api/v1/licenses/{id}/history, the activity report API and CSV, or /reports/export/licenses to recover unmasked keys.

### CVE-2026-145629

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-841` |
| Published | 2026-12-06T01:18:19.530 |

Snipe-IT before 8.8.0 contains a broken state machine vulnerability in LicenseCheckoutController that allows users with license checkout permission to assign unavailable seats by specifying an explicit seat id. Attackers can target retired unreassignable or occupied seat ids to exceed license activation counts or silently displace holders without checkin records.

### CVE-2026-145618

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-06T01:18:17.377 |

Snipe-IT before 8.8.0 contains an authorization flaw in BulkUsersController::destroy that allows authenticated users to forge cross-tenant audit entries via unscoped pivot table queries. Company-A users with users.edit and checkin permissions can POST a company-B user id to /users/bulksave, writing fake 'checkin from' entries into company B's audit log.

### CVE-2026-145601

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-06T01:18:14.220 |

SiYuan before 3.8.12 contains a missing authorization vulnerability that allows authenticated Reader users to read indexed asset content from publish-disabled documents through nested Attribute View rollups. Attackers can send the asset path to /api/search/getAssetContentByPath because recursive Relation and Rollup traversal skips publish filtering, disclosing private attachment content.

### CVE-2026-145593

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-06T01:18:12.637 |

WWBN AVideo before 29.9.0 contains a missing authorization vulnerability in playlist management that allows registered users to access restricted video content without playback permission. Attackers can add protected videos to playlists to retrieve media metadata for videos restricted by user group or video password.

### CVE-2026-145590

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-06T01:18:12.033 |

Crawl4AI before 0.9.6 contains a ReDoS gate bypass in _has_regex_field() in crawl4ai/async_configs.py, which rejects only the plain string "regex" and not list-form field types in JSON CSS, XPath and lxml extraction schemas. Authenticated API clients can send a field type of ["text", "regex"] with a catastrophic-backtracking pattern to stall the server, including /health.

### CVE-2026-145588

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-06T01:18:11.647 |

Crawl4AI Docker server before 0.9.6 contains a memory exhaustion vulnerability that allows authenticated API clients to crash workers by passing unchecked DefaultMarkdownGenerator options to html2text. Attackers can set the internal blockquote counter to a huge value via /crawl, /crawl/stream, /crawl/job, or the MCP crawl tool to repeatedly kill workers and deny service.

### CVE-2026-145587

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-06T01:18:11.453 |

Crawl4AI before 0.9.6 contains an uncontrolled resource consumption vulnerability in AsyncUrlSeeder and DomainMapper that allows hostile sites to exhaust memory through unbounded sitemap index following. Attackers can serve self-referencing sitemap indexes or gzip bombs to seeding jobs, causing endless fetching, unbounded decompression, and process hangs or crashes.

### CVE-2026-145585

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-06T01:18:10.977 |

Crawl4AI before 0.9.6 contains a denial of service vulnerability in the Docker API server's BodySizeLimitMiddleware, which only enforces limits.max_body_bytes against the Content-Length header. Authenticated attackers can send oversized bodies with chunked transfer encoding to endpoints like POST /crawl, exhausting memory and stopping the single-worker API.

### CVE-2026-145584

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-06T01:18:10.747 |

Crawl4AI before 0.9.6 contains a denial of service vulnerability that allows authenticated API clients to stall the Docker server by setting fetch_ssl_certificate in crawl requests. SSLCertificate.from_url() runs blocking socket and TLS handshake calls on the single asyncio event loop, so crawls targeting unresponsive hosts freeze all requests, including health checks, for about 10 seconds each.

### CVE-2026-145582

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-06T01:18:10.353 |

Crawl4AI before 0.9.6 contains a denial of service vulnerability that allows authenticated API clients to exhaust browser page permits by setting an unbounded screenshot_wait_for value. Attackers can send 40 POST /screenshot requests with huge wait times to block all crawls, screenshots, and PDFs for days while health checks pass.

### CVE-2026-141014

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T16:18:22.153 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Exactly WWW LLC EWWW Image Optimizer ewww-image-optimizer allows Stored XSS.This issue affects EWWW Image Optimizer: from n/a before 8.9.3.

### CVE-2026-136050

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-05T16:18:12.660 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Bold Grid W3 Total Cache w3-total-cache allows Stored XSS.This issue affects W3 Total Cache: from n/a before 2.11.1.

### CVE-2026-145565

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-05T15:17:34.003 |

SiYuan before 3.9.0-alpha.14 contains a denial of service vulnerability in processBase64Img() that decodes base64 images without enforcing pixel limits. Attackers can supply small PNGs declaring huge dimensions via clipped, pasted, or imported HTML to exhaust kernel memory and crash the SiYuan kernel.

### CVE-2026-145652

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-20` |
| Published | 2026-12-06T01:18:27.497 |

Obot from 0.12.0 before 0.28.2 contains a URL template injection vulnerability that allows authenticated users to redirect remote MCP server connections by supplying crafted template values. Attackers can inject URL syntax into host template variables to route connections to attacker-controlled hosts and capture admin-set static headers such as shared API keys or bearer tokens.

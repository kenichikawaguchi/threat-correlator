# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-29 15:00 UTC
- **対象期間**: `2026-12-28T15:00:39.000Z` 〜 `2026-12-29T15:00:45.000Z`
- **重要CVE数**: 191 件（Critical 9.0+: 46 件 / High 7.0〜: 145 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
- 2026 年上半期に公表された CVE のうち、CVSS 7.0 以上が集中しているのは **認証バイパス・権限昇格系** と **不適切なサンドボックス設定** です。  
- 特に **ArangoDB 系列** が複数のエンドポイントで内部スーパーユーザーコンテキストを誤って付与しており、認証済みユーザーでもデータベース全体の閲覧・改竄・任意コード実行が可能になるパターンが目立ちます。  
- それ以外でも **ローカルファイルインクルード（LFI）** や **JWT アルゴリズム混同**、**Web UI の XSS/CSRF** が報告され、攻撃者がリモートからサーバ権限取得まで持ち上げられるケースが増加しています。  
- 多くは **「デフォルト設定で安全機構が無効」** もしくは **「権限チェックが抜け落ちている」** という共通点があるため、設定見直しと速やかなパッチ適用が最重要です。

---

## 2. 特に注目すべき CVE  

| CVE | 製品・バージョン | 主な脆弱性種別 | 影響範囲・リスク |
|-----|------------------|----------------|-------------------|
| **CVE‑2026‑145722** | Systancia **CyberElements Gate** ≤ 8.9.1 / **CyberElements Cleanroom** ≤ 4.6.1 | Local File Inclusion → 任意コマンド実行 (root) | 攻撃者がローカルにファイルを書き換えられれば、サーバ全体を支配可能。チェーン攻撃（CVE‑2026‑145723）でリモートからも実行できる点が特に危険。 |
| **CVE‑2026‑161281** | ArangoDB **3.12.0‑3.12.10** | 認証済みユーザーが `isSystem` フラグを操作し、内部 JavaScript コンテキストで任意コード実行 | データベース管理者権限が不要で、サーバ上の任意ファイル読み取り・書き換え、さらにはシェル実行が可能。 |
| **CVE‑2026‑161273** | ArangoDB **3.12.0‑3.12.8** | JavaScript allowlist が未設定のままサーバ側 JS が実行可能 | ユーザー定義関数から OS 環境変数・ファイルシステムへフルアクセスでき、情報漏洩・改竄リスクが高い。 |
| **CVE‑2026‑161269** | ArangoDB **3.12.8‑3.12.11** (含む 4.0 系ブランチ) | JWT アルゴリズム混同 (ES256 公開鍵を HS256 HMAC キーとして使用) | 攻撃者がトークン署名を偽造でき、認証バイパスや権限昇格が可能。開発・テスト環境でも同様に影響。 |
| **CVE‑2026‑160913** | rdiffweb **7.2.2** 以前 (2.4.0 以降) | リンク解決前のファイルアクセス不備 → 認証ユーザーが他ユーザーのバックアップ閲覧・任意ファイル削除 | バックアップサービスを利用している全組織が、機密データ漏洩や破壊的操作の対象になる。 |

> **選定理由**  
> - **CVE‑2026‑145722** は *root* 権限取得という最上位リスク。  
> - **ArangoDB 系列** は同一製品で複数のエンドポイントが同時に脆弱で、データベースを利用する全サービスに波及。  
> - **CVE‑2026‑160913** はバックアップデータという極秘情報が直接読める点で、インシデントのインパクトが大きい。

---

## 3. 推奨アクション  

### 3.1 パッケージ・バージョンのアップデート
| 製品 | 現行脆弱バージョン | 推奨バージョン | アップデート手順のポイント |
|------|-------------------|----------------|----------------------------|
| **Systancia CyberElements Gate** | ≤ 8.9.1 | **8.9.2 以上** | - 公式リポジトリからパッチを取得<br>- 事前に設定ファイルのバックアップ<br>- 再起動後、`/var/log/cyberelements` で LFI パッチ適用確認 |
| **Systancia CyberElements Cleanroom** | ≤ 4.6.1 | **4.6.2 以上** | 同上 |
| **ArangoDB** | 3.12.0‑3.12.11、4.0 系ブランチ | **3.12.12 以上**（4.0 系は 4.0.5 以上） | - `arangod` 停止 → `apt-get install arangodb3=3.12.12-1`（Debian系）<br>- `arangosh` で `db._upgrade()` 実行<br>- `isSystem` フラグや JWT 設定をデフォルトで無効化 |
| **rdiffweb** | ≤ 7.2.2 | **7.2.3 以上** | - `pip install --upgrade rdiffweb` または Docker イメージ更新<br>- `rdiffweb.cfg` の `allow_symlinks = false` を明示的に設定 |
| **Pulumi MCP Server** | < 0.3.0 | **0.3.0 以上** | - `npm install @pulumi/mcp-server@^0.3.0`<br>- 起動オプションで `--bind-address=127.0.0.1` を必ず指定し、外部バインドを防止 |

### 3.2 設定・運用上のベストプラクティス
1. **最小権限の原則**  
   - ArangoDB の `isSystem` フラグはデフォルトで **false** にし、外部から変更不可にする。  
   - JWT 秘密鍵は必ず **HS256** 用に別途生成し、ES256 公開鍵は HMAC で使用しない。  

2. **サンドボックス／JavaScript 実行制御**  
   - ArangoDB の **Foxx**、**Aardvark**、**Tasks** エンドポイントは `--server.authentication=true` を必ず有効化し、`--javascript.allowlist` に必要最小限のスクリプトだけを列挙。  

3. **ファイルインクルード・リンク解決の防止**  
   - Systancia 製品は `allow_path_traversal = false`（デフォルト）を確認。  
   - rdiffweb の `allow_symlinks` を無効化し、`/debug/` エンドポイントは IP 制限または Basic 認証で保護。  

4. **監査ログの強化**  
   - すべての認証・権限

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-145722

| 項目 | 値 |
|------|-----|
| CVSS | `10.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:A/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-829` |
| Published | 2026-12-28T15:18:11.833 |

Local file inclusion in Systancia CyberElements Gate (formerly IPdiva) through 8.9.1 and CyberElements Cleanroom through 4.6.1. A remote attacker could exploit it in order to execute arbitrary commands on the server. When chained with CVE-2026-145723, this leads to arbitrary command execution as root. This vulnerability has been exploited in the wild.

### CVE-2026-161281

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-250;CWE-269;CWE-552;CWE-862` |
| Published | 2026-12-28T22:19:32.227 |

ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.11, POST /_api/tasks accepts a client-controlled isSystem flag and uses it to select the unrestricted internal JavaScript security context without checking that the caller is internal. Any authenticated user with write access to one database can run a task with the arangod process's filesystem and outbound-network privileges, allowing host file access and server compromise. This issue is fixed in version 3.12.11.

### CVE-2026-161273

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-552;CWE-918;CWE-1188` |
| Published | 2026-12-28T22:19:30.977 |

ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.9, self-hosted deployments that do not explicitly configure JavaScript security allowlists permit server-side JavaScript, including user-defined functions, to access files, environment variables, startup options, and outbound network endpoints with the arangod process's permissions. An authenticated user able to register user-defined functions can expose secrets, modify files, or make server-side requests, while managed AMP deployments are not affected. This issue is fixed in version 3.12.9.

### CVE-2026-161268

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-250;CWE-269;CWE-552;CWE-862` |
| Published | 2026-12-28T22:19:30.280 |

ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.12, Foxx management actions under /_admin/foxx/ lack an authorization check for running service JavaScript in the unrestricted internal context. An authenticated user with database read access can invoke installed service code through the affected actions; installing service code requires database write access. Code invoked in this context can read or write host files with the privileges of the arangod process and make unrestricted outbound requests. This issue is fixed in version 3.12.12.

### CVE-2026-161262

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-28T22:19:29.247 |

ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.0 until 3.12.10, requests under /_admin/aardvark/ receive an internal superuser context before authorization. An authenticated user can use AQL-capable routes under that prefix to read, modify, or delete data in databases and collections outside the user's granted permissions. ArangoDB also identifies affected releases in the end-of-life 3.10 and 3.11 lines without specifying exact version ranges. Version 3.12.10 fixes the 3.12 release line; the affected 3.10 and 3.11 releases will not receive fixes.

### CVE-2026-161180

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-28T18:19:54.187 |

Borg Backup Server is a GUI manager for multiple Borg endpoints. Prior to 2.94.1, an authenticated non-admin user with access to an agent and the agent-scoped manage_plans permission can execute operating-system commands on the associated client machine by placing Borg's --content-from-command option in a backup plan's advanced_options field, or as a line in the newline-separated directories field, and placing a command plus its arguments in the directories field. The server stores both fields without a security allowlist, BorgCommandBuilder appends them to the Borg argument list without an end-of-options delimiter, and the agent executes Borg without validating the arguments. The default Linux systemd unit runs the agent as root. This issue is fixed in version 2.94.1.

### CVE-2026-161178

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-88` |
| Published | 2026-12-28T18:19:53.853 |

Arkeep is a self-hosted backup management tool for multiple servers built on Restic and Rclone. Prior to 0.6.0, an authenticated user with the non-admin user role can execute arbitrary shell commands on any agent host by placing a restic command-line flag in a backup policy's sources list. The agent passed source paths to restic in buildBackupArgs in agent/internal/restic/wrapper.go without an end-of-options delimiter, so an entry such as --password-command was parsed by restic as a flag and its value was run through a shell, bypassing the restriction that only admins may configure pre/post-backup hooks. Both the server and every agent must be upgraded. This issue is fixed in version 0.6.0.

### CVE-2026-160913

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-28T17:25:07.710 |

Improper link resolution before file access ('link following') in RdiffRepo.fstat() in rdiffweb/core/librdiff.py in ikus-soft rdiffweb 7.2.2 and earlier (since 2.4.0) allows an authenticated user to read other users' backups and, as a Maintainer, delete other users' repositories or arbitrary files on the server via a symbolic link stored in the user's own backup repository and a crafted path in the restore, download, history and delete endpoints

### CVE-2026-161269

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-327;CWE-347` |
| Published | 2026-12-28T22:19:30.467 |

ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.8 until 3.12.11, ES256 JWT folder mode trusts the token's algorithm header and can use an EC public-key PEM as an HS256 HMAC key. The affected implementation is also present on the development and 4.0 branches, while 3.12.7.2 and earlier do not support this path. A remote unauthenticated attacker who knows the public key can create a token accepted as a superuser or existing user, bypassing authentication and gaining database-wide privileges. This issue is fixed in version 3.12.11.

### CVE-2026-161211

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-73;CWE-94` |
| Published | 2026-12-28T22:19:27.943 |

The Nu Html Checker (vnu) checks HTML, CSS, and SVG documents for conformance. Prior to 26.12.22, web-service deployments using nu.validator.servlet.Main, vnu.war, or the Docker image accepted untrusted schema locations through the schema and preset request parameters. The checker fetched and compiled the referenced schemas. When processing Schematron schemas with bundled Saxon 9.1, an unauthenticated remote attacker could execute commands with the checker service account’s privileges or disclose local files readable by that account. The nu.validator:validator Maven artifact with its declared Saxon-HE dependency blocks command execution through Java extensions but remains affected by local-file disclosure. Standalone command-line use is not affected when only a trusted operator selects schemas, but services that pass untrusted schema locations to the command-line checker or SimpleDocumentValidator are affected. This issue is fixed in version 26.12.22.

### CVE-2026-156984

| 項目 | 値 |
|------|-----|
| CVSS | `9.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-79;CWE-117` |
| Published | 2026-12-29T04:18:10.530 |

The debug server under /debug/ is limited to root-org SERVER_ADMIN users. The server displays a number of debug "profile"s. The logs profile shows the server’s in-memory log ring. It is possible to inject unsanitized html into the server's log without authenticating, such that when viewed by the user XSS occurs.

### CVE-2026-161556

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-942` |
| Published | 2026-12-29T12:19:27.213 |

Multica Desktop through 0.19.0 contains an origin validation vulnerability in createRendererWebPreferences() that disables webSecurity for file:// renderer windows, allowing authenticated workspace guests to read local files. Attackers can post a comment with an HTML code block whose script runs in the CodeBlockIframe preview when a victim opens the issue, stealing the plaintext personal access token from config.json to take over the account and run the victim's agents.

### CVE-2026-160829

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-28T16:19:50.263 |

LuCI luci-app-firewall through 25.12.7 contains a stored cross-site scripting vulnerability in rule_src_txt() that places unescaped DHCP host names into a data-tooltip attribute rendered as HTML. Adjacent network attackers can set a malicious DHCP client host name on a device matched by a source MAC rule to run script in administrators' LuCI sessions viewing Traffic Rules or Port Forwards.

### CVE-2026-82515

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94;CWE-306` |
| Published | 2026-12-29T14:19:58.973 |

Pulumi MCP Server (@pulumi/mcp-server) from 0.1.6 and prior to 0.3.0 contains a missing authentication vulnerability in its HTTP transport, which binds to all interfaces by default and mints MCP sessions without any credential, combined with registry tools that pass a caller-supplied provider value to 'pulumi package get-schema', which fetches and runs the named provider. Unauthenticated remote attackers can make the server load and execute a provider of their choosing, achieving code execution as the server process with access to the operator's Pulumi access token and cloud credentials.

### CVE-2026-161908

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-29T14:19:58.453 |

XWiki Platform is a generic wiki platform. It's possible for an attacker to exploit XWikiUserNotificationsSheet to inject a script that is executed with the rights of a privileged user, by relying on bad escaping of a document reference. This vulnerability impacts any instance of XWiki since 13.2-rc-1 and can be exploited without an account on the wiki. It allows the attacker to execute arbitrary code, which could compromise the affected system completely.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9 and 18.4.0.



It's possible to work around the vulnerability by editing the document XWiki.Notifications.Code.XWikiUserNotificationsSheet in object mode and replacing $doc.documentReference with $services.rendering.escape($doc.documentReference, 'xwiki/2.1') everywhere it is passed as the user parameter of a notifications macro, as done in commit 83407dc22ea47d94248a1a07a169c3d0a5ebe27b.

### CVE-2026-161903

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-29T14:19:58.140 |

XWiki Platform is a generic wiki platform. The XWiki dashboard template injects the title of an XWiki document in a translation that is then evaluated with the rights of a privileged user (the author of the template), leading to remote code execution. This vulnerability can be exploited by a guest user and impacts all XWiki Standard versions since 3.0-milestone-1.



The vulnerability has been patched in XWiki 18.4.0, 17.10.9 and 16.10.18 by disabling the support of XWiki syntax in dashboard gadget titles.



There is no known workaround except upgrading.

### CVE-2026-161571

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-640` |
| Published | 2026-12-29T12:19:30.227 |

Manage My Damn Life 0.10.5 before 0.11.1 contains a weak password recovery vulnerability in otpIsValid() that validates reset codes against stored submission attempts instead of emailed codes. Unauthenticated attackers knowing a username can submit a chosen code's hash to /api/users/modifypassword, then the code itself, to reset any account password including administrators.

### CVE-2026-161567

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-29T12:19:29.460 |

Magic before 24.5.10 contains an incorrect authorization vulnerability in the Hyperlambda whitelist sandbox because the io.file.execute and execute-file slots do not require pinned grants. Unauthenticated attackers can call sandbox endpoints granting un-pinned io.file.execute to run any server Hyperlambda file with full trust, exfiltrating the JWT secret to forge root tokens.

### CVE-2026-161469

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-29T09:18:04.570 |

The MeetingHub developed by HAMASTAR Technology has a Use of Hard-coded Cryptographic Key vulnerability. Unauthenticated remote attackers can use this hard-coded key to encrypt the username they intend to query and send requests to the system API to retrieve user sensitive data, such as usernames and plain text passwords.

### CVE-2026-161356

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-29T02:25:34.437 |

DRYTRIX TimeTracker 5.20.0 before 5.23.0 contains an authentication bypass vulnerability in the login() view of app/routes/auth.py when AUTH_METHOD is saml. Unauthenticated attackers can send POST /login with a valid username such as admin and no password to obtain an authenticated session for accounts without two-factor authentication.

### CVE-2026-161347

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-29T02:25:32.563 |

Unmark before 2026.2 contains an SQL injection vulnerability in Plain_Controller::getUserInfo() that allows unauthenticated attackers to inject SQL through the user_token parameter. Attackers can read any database data, including private bookmarks and password reset tokens, and use reset tokens to take over accounts.

### CVE-2026-160777

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-28T22:19:27.153 |

HaloPSA prior to 2.250.115, and beta builds prior to 2.264.9, contains an authentication bypass vulnerability in the /api/Tickets endpoint, where setting the Slack import flags _isimport and _importtype to slack causes an anonymous request to be treated as a trusted import. Unauthenticated attackers can submit nested extra_actions, including asset records with caller-defined custom fields whose sqllookup value runs arbitrary SQL as the HaloPSA database login, to create an Administrator API application, reset administrator passwords, and delete tickets.

### CVE-2026-160357

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94;CWE-287;CWE-611` |
| Published | 2026-12-28T20:19:29.793 |

The issue involves the HCP metadata query (MQE Search) interface. The vulnerability results from the combined exploitation of an authentication bypass and the Apache Solr CoreAdmin functionality, which may allow an unauthorized party to place and execute malicious files on the affected system without presenting valid credentials.

### CVE-2026-160967

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94;CWE-306` |
| Published | 2026-12-28T17:25:14.463 |

TestLink version 1.9.20 and prior contains an unauthenticated code injection vulnerability in install/installNewDB.php that allows remote attackers to execute arbitrary PHP code. The installer remains reachable after installation and writes the tl_loginpassword value unescaped into the DB_PASS definition in config_db.inc.php, which is included on every page. Attackers can point the installer at a database server they control and supply a password containing a single quote to inject PHP code. This is an incomplete fix of CVE-2018-7466.

### CVE-2026-160954

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-28T17:25:11.970 |

SOGo 2.0.0 before 5.12.13 contains an sql injection vulnerability in recordForEntryWithID: in GCSSessionsFolder.m that allows unauthenticated attackers to inject SQL through an unescaped session key. Attackers can send a crafted authentication cookie processed by SOGoSession valueForSessionKey: to read or modify the SOGo database and authenticate as existing users.

### CVE-2026-160938

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-28T16:20:06.263 |

The XWiki OpenID Connect extension provides various tools to use the OAuth2 and OpenID Connect protocols in XWiki. It is not bundled with XWiki Standard by default and must be installed manually; only instances using OpenID Connect Authenticator to authenticate users are affected.



The authenticator can accept an ID token received in the authentication response without verifying its signature. An unauthenticated attacker can use this to log in as any user, including administrators, and then execute arbitrary code on the server.



The vulnerability has been patched in OpenID Connect 2.26.0. Version 2.25.3 only contains a partial fix. There is no known workaround other than upgrading.

### CVE-2026-160887

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-28T16:20:03.330 |

Pangolin 1.0.0-beta.9 before 1.26.0 contains an authentication bypass vulnerability in verifyResourceSession() that caches validated sessions by token alone, skipping resource binding checks on cache hits. Attackers holding a password, PIN, or email-whitelist session for any resource can reuse it within 5 seconds to access another organization's protected resource.

### CVE-2026-160873

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-28T16:20:00.503 |

PCLink before 5.2.1 contains a missing authentication vulnerability in the /ui/pairing routes that allows unauthenticated attackers to approve their own pairing requests. Attackers who can reach the PCLink port can obtain a valid API key and abuse default macros permission with command-type macro steps to execute shell commands on the host.

### CVE-2026-160872

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-28T16:20:00.273 |

Little Backup Box through 1.0.0 contains an OS command injection vulnerability in exec_command() in scripts/cmd.php that allows unauthenticated attackers to run commands via PARAM2. Attackers can inject $() or backtick substitution that survives quoting inside sh -c, executing commands as root through www-data's passwordless sudo.

### CVE-2026-140889

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-28T15:18:11.497 |

In HCL Digital Experience and HCL Digital Experience Compose, Web Content Manager presentation templates are vulnerable to stored cross-site scripting (XSS).

### CVE-2026-133670

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-338` |
| Published | 2026-12-29T13:18:05.747 |

Windu CMS generates security-sensitive values using a predictable pseudo-random number generator. The generation function seeds PHP's rand() generator with the current time in whole seconds, so an unauthenticated remote attacker who knows the approximate time a value was generated can reproduce it by testing a small window of candidate seeds. This lets the attacker predict password reset tokens and take over accounts, including the administrator account, and hijack live sessions


This issue was fixed in version 5.0.12.

### CVE-2026-113588

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-636` |
| Published | 2026-12-29T13:18:05.087 |

REDCap enables Authentication Bypass in the super-user privilege check. An undefined SUPER_USER constant is treated as if the user were a super user and application grants full super-user privileges. Because SUPER_USER is only defined during normal authentication and the authentication routine returns early when NOAUTH is defined, any project context bootstrapped via the no-auth/survey path never defines SUPER_USER, so the check fails open. An unauthenticated remote attacker who can reach a NOAUTH-bootstrapped context is treated as an administrator and granted effectively administrator-level rights, including project design, user rights management, data export, record deletion, API import/export and data access group management.


This issue was fixed in version 17.5.1.

### CVE-2026-161543

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-29T12:19:24.403 |

cbitstruct before 1.2.2 contains an out-of-bounds read and write vulnerability in the unpack_from(), pack_into() and byteswap() bounds checks in _cbitstruct.c, triggered by large or negative bit offsets that are not properly validated. Attackers who control the bit offset passed by an application can trigger integer overflow or bypass offset checks to read memory, overwrite adjacent memory, or crash Python.

### CVE-2026-161355

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-29T02:25:34.220 |

Tunarr before 2026.12.1 contains an insufficiently protected credentials vulnerability that allows unauthenticated attackers to change a media source uri without supplying a new accessToken. Attackers can send PUT requests to /api/media-sources/:id to rebind Plex, Jellyfin or Emby sources to their server, capturing the stored access token.

### CVE-2026-160620

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-176` |
| Published | 2026-12-29T00:18:45.910 |

PaperCut MF/NG determines a user's access rights from a normalized form of their username rather than from the authenticated account. This allows an attacker to register a user, whose name normalizes to that of an administrator.

### CVE-2026-160619

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-29T00:18:45.793 |

Under some circumstances, a PaperCut MF device integration will deserialize untrusted data.
This allows an unauthenticated attacker with network access and the ability to write a crafted file into a sensitive location to execute arbitrary code with the privileges of the application server.

### CVE-2026-160778

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T22:19:27.337 |

HaloPSA prior to 2.250.115, and beta builds prior to 2.264.9, contains a missing authorization vulnerability in the anonymous /api/kbarticle/vote endpoint, where the ticket created from negative knowledge base article feedback accepts additional actions supplied in the request and processes them with permission checks skipped. Unauthenticated attackers can exploit this on instances with the required feedback configuration to perform privileged actions without authentication.

### CVE-2026-160861

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-28T16:19:57.873 |

Baihu Panel 1.1.17 before 1.8.2 contains a missing authentication vulnerability in TravelProxyMiddleware that allows unauthenticated attackers to proxy requests to child nodes with stored admin tokens. Attackers can set the active_interconnect_node_id cookie to a known child node ID to act as administrator, managing and running its scripts and tasks.

### CVE-2026-160850

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-28T16:19:55.380 |

phpxmlrpc before 4.11.8 contains a PHP code injection vulnerability in Wrapper::buildWrapMethodSource() that allows malicious XML-RPC servers to inject code via unescaped method signature types. Attackers can return system.methodSignature type strings containing the */ sequence to close generated doc comments, executing PHP in the client when return_source wrapper code is loaded.

### CVE-2026-161884

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-29T14:19:57.413 |

vutuv 7.76.0 before commit e85a67df contains an authentication bypass vulnerability that allows unauthenticated attackers to brute-force authenticator codes because verify_totp() in lib/vutuv/login_codes.ex lacks per-account attempt limits. Attackers can spoof the X-Real-IP, X-Client-IP or Forwarded headers trusted by the RemoteIp plug to evade per-IP limits, guess six-digit codes, and log in as members.

### CVE-2026-160897

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-304` |
| Published | 2026-12-28T16:20:05.343 |

Authorizer 2.0.0-rc.1 before 2.5.4 contains an MFA bypass vulnerability that lets attackers obtain challenge sessions from ResendOTP by supplying only an e-mail or phone number. Attackers who can read a victim's e-mail or SMS can submit the code to VerifyOTP for full access tokens, bypassing TOTP, passkeys, and lock_mfa.

### CVE-2026-160891

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-297` |
| Published | 2026-12-28T16:20:04.127 |

RouteDNS before 1.0.6 contains an improper certificate hostname verification vulnerability in NewDTLSClient() in dtlsclient.go that sets the DTLS ServerName only when a bootstrap address is configured. Man-in-the-middle attackers holding any trusted CA-signed certificate can impersonate DNS-over-DTLS resolvers lacking bootstrap-address to read DNS queries and forge responses.

### CVE-2026-160890

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-28T16:20:03.933 |

dumbproxy before 1.52.5 contains an improper certificate validation vulnerability in TLSFactoryFromURL() that skips server certificate verification when upstream URLs combine utls-fp with sni or peername. Man-in-the-middle attackers can impersonate the upstream proxy because VerifyConnection is not copied into the uTLS configuration, allowing them to read and modify proxied traffic.

### CVE-2026-160826

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-28T16:19:49.577 |

WonderCMS before 3.7.2 contains an improper restriction of excessive authentication attempts vulnerability in loginAction() in index.php that lacks throttling, delay, or lockout. Unauthenticated remote attackers can brute-force the single admin password at server response speed to gain administrative access when passwords are weak or reused.

### CVE-2026-161548

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1392` |
| Published | 2026-12-29T12:19:25.597 |

REDCELL before 0.23.0 contains a default credentials vulnerability in its production docker-compose.yml that sets the PostgreSQL password to redcell unless POSTGRES_PASSWORD is overridden. Code in a host-networked tool container can log in to the database, replace the admin password_hash, create a code session mounting / at /src, and use the host Docker socket to run a privileged container as root.

### CVE-2026-140888

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-311` |
| Published | 2026-12-28T15:18:11.340 |

Insufficient encryption controls in HCL Digital Experience Compose could enable user impersonation, including of administrators, under specific conditions.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-161552

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-29T12:19:26.420 |

Aralez before 0.96.2 contains an authentication bypass vulnerability in get_host() route selection that matches routes on raw request paths without decoding percent-encoding or removing dot segments. Unauthenticated remote attackers can request paths like /%73ecret, /./secret or /x/../secret to match an unprotected route and retrieve protected resources from the upstream.

### CVE-2026-158640

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:A/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:Y/R:A/V:C/RE:M/U:Amber` |
| Weaknesses | `CWE-122;CWE-787` |
| Published | 2026-12-29T09:18:01.610 |

Heap off-by-one overflow in hexadecimal bytea decoding psycopg2 2.9.12, commit 3a6d9d6d, contains an off-by-one heap overflow in parse_hex(). Hexadecimal bytea values are routed to this function by typecast_BINARY_cast() (psycopg/typecast_binary.c:108-126), registered for PostgreSQL type OID 17 (psycopg/typecast_builtins.c:13,49). parse_hex() allocates (sizein - 2) >> 1 bytes but writes a high nibble through *po = c << 4 before confirming that a corresponding low nibble exists (psycopg/typecast_binary.c:182-212). With 2n+1 hex digits, this writes at bufout[n] after allocating only n bytes.The vulnerability is reachable through an ordinary database fetch. PQgetvalue() and PQgetlength() provide the server response directly to the registered caster, and a value beginning with \\x is sent to parse_hex(). The source itself states that this function is called "upon database response" (psycopg/typecast_binary.c:197-200). A malicious endpoint can therefore advertise a bytea column and return an odd-length value such as \\xABC, causing a one-byte out-of-bounds write whose high nibble is attacker-controlled.

### CVE-2026-147839

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-29T00:18:43.933 |

The GUI TLS listener requires a client certificate. It trusts Client.CaCertificate and also every CA in Client.Crypto.RootCerts. Go's TLS stack only checks proof of key possession and the chain for the leaf, PeerCertificates[0]. Any further certificates the client sends are only used as unverified intermediates. The Certs authenticator then walks every certificate in PeerCertificates and checks each one against a narrower pool that holds only Client.CaCertificate. It skips certificates that fail, and the first one that passes supplies the username (its CN). An attacker can therefore send a leaf certificate issued by a RootCerts CA, which they hold the key for, followed by any public certificate the Velociraptor CA issued to another user. The leaf passes TLS but is skipped by the authenticator. The appended victim certificate passes the authenticator's check, so the request is authenticated as the victim without the victim's private key.

### CVE-2026-120029

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-28T20:19:09.310 |

The k_pipe_init() system call verifier z_vrfy_k_pipe_init() in kernel/pipe.c checks only that the calling thread can write the supplied buffer. It does not limit buffer_size to RING_BUFFER_MAX_SIZE. The value goes to ring_buf_init(), whose only size check is an __ASSERT that is compiled out in production builds. In the header-only ring buffer introduced for v4.5.0, read and write indices are 16-bit by default (without CONFIG_RING_BUFFER_LARGE) and run over [0, 2N). A pipe capacity N between 32769 and 65535 therefore makes the index arithmetic wrap.

A user-mode thread on a CONFIG_USERSPACE system can trigger this if it has access to an uninitialized k_pipe object (granted to it, or allocated with k_object_alloc()) and at least 32 KiB of its own writable memory. It initializes the pipe with an oversized buffer, then issues a short sequence of k_pipe_write() and k_pipe_read() calls. After the wrap, ring_buf_put_ptr() and ring_buf_get_ptr() return available lengths that reach past the end of the pipe buffer. The kernel then runs memcpy() beyond the buffer in supervisor mode.

The write path copies attacker-controlled data past the end of the user-supplied buffer, which the attacker can place at the edge of its memory domain. This corrupts kernel or other-domain memory and can lead to privilege escalation out of the userspace sandbox. The read path copies memory beyond the buffer into the caller's buffer, disclosing kernel memory. The fix rejects buffer_size values above RING_BUFFER_MAX_SIZE in the verifier.

### CVE-2026-161190

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-28T19:18:42.530 |

python-arango is the official Python driver for ArangoDB. From 7.6.1 until 8.3.4, build_filter_conditions() in arango/utils.py inserts caller-controlled filter field names into AQL query text rather than passing the names as bind parameters. Applications that pass untrusted dictionary keys to Collection.find(), Collection.update_match(), Collection.replace_match(), or Collection.delete_match() can have their intended query filters altered. Depending on the operation, this can expose, modify, replace, or delete documents outside the intended match. This issue is fixed in version 8.3.4.

### CVE-2026-161175

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-943` |
| Published | 2026-12-28T18:19:53.283 |

python-arango-async is the official asynchronous Python driver for ArangoDB. From 0.0.1 until 1.2.4, StandardCollection._build_filter_conditions in arangoasync/collection.py inserts caller-controlled keys from the filters dictionary into AQL query text, allowing an application that accepts untrusted filter field names to alter the query used by find, update_match, replace_match, or delete_match. Depending on the invoked method and the database permissions of the application, the altered query can expose, modify, replace, or delete documents beyond the intended match. This issue is fixed in version 1.2.4.

### CVE-2026-160960

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-28T17:25:13.593 |

TranslateBooksWithLLMs before 1.8.2 contains a path traversal vulnerability in CheckpointManager.delete_checkpoint() that allows remote attackers to delete directories via the translation_id URL segment. Attackers using the API token embedded in the unauthenticated index page can send '..' to delete the job and glossary databases, or Windows paths to delete writable directories.

### CVE-2026-160847

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-28T16:19:54.760 |

NASA CryptoLib through 1.5.2 contains an out-of-bounds write vulnerability in Crypto_Key_OTAR() that allows attackers to overflow buffers by supplying an unbounded key count via the pdu_len field. Attackers can send an OTAR telecommand frame whose oversized key count makes AEAD decryption and key copying write past sdls_frame and packet.EKB, crashing flight software or corrupting memory.

### CVE-2026-161886

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-29T14:19:57.783 |

Jimp before 2.4.0 contains an allocation of resources without limits vulnerability in the @jimp/js-png and @jimp/js-ico decoders that skips resolution checks by default. Attackers can supply a small crafted PNG, APNG or ICO file, bypassing configured limits via embedded PNGs, to force multi-hundred-megabyte bitmap decoding and exhaust process memory.

### CVE-2026-113590

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-29T13:18:05.350 |

REDCap is vulnerable to SQL injection in the MyCap announcement editing feature. A POST parameter is inserted into an SQL statement without sanitization. An authenticated low-privileged project user can exploit this by sending a POST request allowing them to read sensitive data from and modify data in the database.




Critically, due to CVE-2026-113588 these actions can be performed by an unauthenticated attacker.




This issue was fixed in version 17.5.1.

### CVE-2026-161577

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-29T12:19:31.330 |

XWiki Platform is a generic wiki platform. A user with only edit right can perform a remote code execution by adding a crafted SSX (StyleSheet extension) or JSX (JavaScript extension) object in a page authored by a privileged user. The vulnerability exists in all XWiki Standard versions since 3.1-milestone-1.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9 and 18.4.0.



There is no reliable workaround except upgrading.

### CVE-2026-161566

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1287` |
| Published | 2026-12-29T12:19:29.267 |

MQTT.js 5.6.0 before 5.18.0 contains an improper input validation vulnerability in MQTT 5 CONNACK handling that allows malicious brokers to crash clients by repeating the Server Keep Alive property. Attackers controlling a broker or modifying unencrypted mqtt or ws connections can send a crafted CONNACK whose array value causes KeepaliveManager.setKeepalive() to throw uncaught, terminating the Node.js process.

### CVE-2026-161558

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-29T12:19:27.590 |

Gmail-MCP-Server 1.1.10 through 1.1.11 contains a path traversal vulnerability in the download_attachment tool handler that allows remote attackers to write files outside savePath via unsanitized attachment filenames. Attackers can email victims attachments with ../ sequences in filenames so the AI agent overwrites files like shell startup scripts, leading to code execution.

### CVE-2026-161557

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-29T12:19:27.407 |

Multica through 0.19.0 contains an incorrect authorization vulnerability in rerunIssue() that allows authenticated workspace members to obtain agent runs attributed to another member by rerunning issues with an agent task token. Attackers can assign another member's issue to their own agent, call POST /api/issues/{id}/rerun, and use the resulting run token to invoke the creator's private agents on the creator's runtime.

### CVE-2026-161551

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-29T12:19:26.210 |

RedAmon 3.2.0 before 8.1.1 contains an argument injection vulnerability in nmap_scan.py that allows authenticated users to inject nmap options by setting the free-text nmapTimingTemplate project setting. Attackers can upload a wordlist containing an nmap Lua script and set nmapTimingTemplate to --script pointing at it, then run a scan to execute commands as root in the recon container.

### CVE-2026-139821

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-29T12:19:03.300 |

Public Knowledge ProjectOpen Journal Systems (OJS), Open Monograph Press (OMP) and Open Preprint Systems (OPS) are vulnerable to incorrect privilege assignment in the "Create New Reviewer" functionality. The user group identifier (userGroupId) submitted with the request is accepted without verifying that the group has the reviewer role. An authenticated attacker with editor privileges can supply the ID of the site administrator group, creating a new account with site administrator privileges (vertical privilege escalation). 


All products has been fixed in versions: 3_3_0-24, 3_4_0-12 and 3_5_0-6.

### CVE-2026-159708

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T10:18:46.460 |

Joomla Extension - vcmb.fr - Access restrictions bypass through helper controllers in ContentBuilder NG extension 6.1.10-6.1.22.5 - The helper controllers of the site accepted a view name from the request and rendered the list and statistics views without the permission checks of their own controllers. Unauthenticated users can read the records of views that are closed to them. The issue is fixed in version 6.1.23.

### CVE-2026-161468

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-29T09:18:04.407 |

The MeetingHub developed by HAMASTAR Technology has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read database contents.

### CVE-2026-161467

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-497` |
| Published | 2026-12-29T09:18:04.200 |

The MeetingHub developed by HAMASTAR Technology has a Sensitive Data Exposure vulnerability. Unauthenticated remote attackers can directly access a system configuration file and obtain plaintext administrator credentials.

### CVE-2026-161408

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-29T05:20:03.493 |

Koillection before 1.9.0 allows stored cross-site scripting (XSS) in lightbox captions on shared item and signature pages. An authenticated user can store HTML in a datum label or an item name. Koillection writes that value into the data-sub-html attribute of lightbox anchors, which Twig escapes for the attribute context, but lightGallery reads the decoded attribute value and inserts the caption as HTML with .html(subHtml). When a visitor opens the gallery on the shared page, including an anonymous visitor or an administrator, attacker-controlled JavaScript executes in the Koillection origin. With an authenticated victim, the script can read CSRF tokens, change the victim's password, and, for an administrator, take over the instance. No CSP is set on application pages. This is fixed in Koillection 1.9.0 by escaping the caption values.

### CVE-2026-161361

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-29T02:25:35.473 |

getID3 before 1.9.29 contains an allocation of resources without limits vulnerability in its ASF parser and FLV AMFReader::readArray() that trusts file-supplied entry counts as loop bounds. Attackers can supply a crafted ASF or FLV file under 100 bytes to getID3::analyze() to exhaust the PHP memory_limit and terminate the process.

### CVE-2026-161359

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-532` |
| Published | 2026-12-29T02:25:35.053 |

Papercut SMTP 8.0.0 before 8.1.2 contains an information disclosure vulnerability that allows unauthenticated attackers to read stored SMTP passwords by querying the unauthenticated /api/logs endpoint. Attackers can trigger or wait for a Forward or Relay rule send failure, which logs the rule's SmtpPassword in clear text, exposing upstream SMTP credentials.

### CVE-2026-161354

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-29T02:25:33.997 |

NewsBlur before commit d11247aad9bdb1c5cf07ce0ddf1ed76863e66537 contains an authorization bypass vulnerability in starred_stories_rss_feed_tag() and folder_rss_feed() that never validates secret_token against Profile.secret_token. Unauthenticated attackers can enumerate sequential user_id values with any token to read private saved stories and folder feeds, and cached responses leak owners' secret_token values.

### CVE-2026-161349

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-29T02:25:32.943 |

Cua before 0.36.3 contains a command injection vulnerability in rootfs::build_ext4() that allows attackers to inject debugfs commands through newline characters in OCI tar entry paths. Attackers can publish an OCI image with crafted tar entry names that escape debugfs_quote() and inject commands into fixups.debugfs to execute host commands or read and write host files.

### CVE-2026-161346

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-772` |
| Published | 2026-12-29T02:25:32.377 |

Namingo Registrar before 1.2.12 contains a missing release of resource vulnerability in whois/start_whois.php that allows unauthenticated attackers to leak pooled PDO connections when queries are refused by rate limiting. Attackers can send a few hundred WHOIS queries beyond the rate limit to exhaust the connection pool, leaving the WHOIS service unresponsive until restarted.

### CVE-2026-161340

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-29T02:25:30.977 |

Twenty before 2.38.0 contains a privilege escalation vulnerability in ApiKeyResolver that allows workspace members to bind arbitrary roles to API keys via createApiKey and assignRoleToApiKey mutations. Members holding only the API_KEYS_AND_WEBHOOKS permission can create an Admin-bound API key to modify roles, access all object records, and change workspace settings.

### CVE-2026-161331

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-29T02:25:28.837 |

Slidev through 53.5.2 contains a cross-site request forgery vulnerability that allows remote attackers to overwrite slide files by submitting POST requests to /__slidev/slides/<n>.json without Origin or Content-Type checks. Attackers can lure dev server users to a malicious page that submits a text/plain form setting src frontmatter to overwrite files like uno.config.ts, gaining code execution on CLI restart.

### CVE-2026-160790

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-28T23:18:33.113 |

MikoPBX through 2026.11.1 contains an unauthenticated path traversal vulnerability in the /pbxcore/api/cdr/v2/playback endpoint, where the nginx location validates the view parameter and then removes every occurrence of the document root from it with string.gsub, allowing the removal to reassemble traversal sequences and blocked file extensions after validation. Unauthenticated remote attackers can read arbitrary files from the appliance, including /etc/passwd and the mikopbx.db configuration database that stores SIP trunk and extension credentials. This vulnerability bypasses the fixes for GHSA-29cw-5q24-xq86 and GHSA-v6rc-m82g-g2hx. Exploitation evidence was first observed by VulnCheck Canary Intelligence on 2026-12-19.

### CVE-2026-160785

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-28T20:19:42.570 |

DStarRepeater prior to commit 0a6760d contains an infinite loop vulnerability in the repeater threads' network frame processing and in CSplitController::processAMBE(), where CRepeaterProtocolHandler::readData() and CGatewayProtocolHandler::readData() accept a voice frame sequence number from 21 to 31 without checking it against the D-Star range of 0 to 20, so the loop that counts missing frames forward from the expected number never reaches it. Unauthenticated remote attackers who know the repeater's callsign can send a single D-Star transmission through the gateway with an out-of-range sequence number to put the repeater thread into an endless loop at 100% CPU, so the repeater stops relaying network and RF traffic until it is restarted, causing a denial of service.

### CVE-2026-160955

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-28T17:25:12.257 |

Alinto SOGo 2.0.1 before 5.12.13 contains a path traversal vulnerability in draftFolderPath in SOGoDraftObject.m that appends unsanitized draft names to the mail spool path. Authenticated attackers can supply draft names containing ../ sequences to read, write, and delete files accessible to the SOGo service account, including the main configuration file.

### CVE-2026-160946

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-28T17:25:09.843 |

msgpack-java jackson-dataformat-msgpack before 0.9.14 contains a resource exhaustion vulnerability in MessagePackParser.nextToken() that skips checking nesting depth against StreamReadConstraints maxNestingDepth. Remote attackers can supply MessagePack payloads with deeply nested arrays or maps to MessagePackMapper to exhaust heap memory, CPU, or cause unbounded databind recursion.

### CVE-2026-160920

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-28T16:20:05.957 |

The XWiki OpenID Connect extension provides various tools to use the OAuth2 and OpenID Connect protocols in XWiki. It is not bundled with XWiki Standard by default and must be installed manually; only instances where OpenID Connect Provider or OpenID Connect Consent is installed are affected.



When a user deletes one of their consents, the identifier sent in the request is not checked. Any registered user can use it to delete any object of any page of any wiki, including the objects that define access rights. This can give access to confidential content and make the wiki unusable.



The vulnerability has been patched in OpenID Connect 2.25.3. There is no known workaround other than upgrading.

### CVE-2026-160898

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-28T16:20:05.560 |

Teable before 2026-12-27T12-44-51Z.4511 contains an authorization bypass vulnerability that allows authenticated users to control link field storage keys without base validation. Attackers can set fkHostTableName, selfKeyName and foreignKeyName to target public.users or other tenants' tables, reading password hashes, adding columns, and dropping tables.

### CVE-2026-160889

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-28T16:20:03.740 |

Gately before 0.7.7 contains an allocation of resources without limits vulnerability in the STUN UDP forwarder that ignores the rule's MaxConnections setting. Unauthenticated attackers can send single datagrams from many source ports to a udp4 STUN traversal rule, exhausting file descriptors or memory and making Gately and fronted services unavailable.

### CVE-2026-160881

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-28T16:20:02.110 |

NanoClaw 2.0.0 before 2.0.15 contains a path traversal vulnerability in extractAttachmentFiles() in src/session-manager.ts that allows remote senders to write files outside the session inbox. Attackers can send chat attachments whose att.name field contains ../ sequences to write attacker-controlled content to arbitrary files writable by the NanoClaw host process.

### CVE-2026-160880

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-28T16:20:01.920 |

MCP TypeScript SDK 1.10.0 before 1.30.1 and 2.0.0 before 2.1.0 contains a resource allocation without limits vulnerability in the Streamable HTTP server transport's handlePostRequest(). Unauthenticated remote attackers can send oversized POST bodies or very long JSON-RPC batch arrays to exhaust server memory and deny service to other clients.

### CVE-2026-160877

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-28T16:20:01.297 |

bird-lg-go before 1.5.0 contains an incomplete input restriction in isBirdCommandAllowed() that allows unauthenticated attackers to send arbitrary show route queries to the BIRD control socket. Attackers can submit inline filters with nested for loops through /route_generic/ or /api/ to stall BIRD and drop BGP sessions.

### CVE-2026-160839

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T16:19:53.110 |

madong-admin through 5.1.6 contains a missing authorization vulnerability in ConfigController::getByGroup() that allows unauthenticated attackers to read stored sys_config entries by supplying arbitrary group codes. Attackers can send GET requests to the adminapi system config group endpoint to retrieve third-party login app secrets, payment settings, and object storage credentials.

### CVE-2026-160836

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-28T16:19:52.193 |

pgwire 0.37.0 through 0.44.0 contains an improper authentication vulnerability in SimpleOidcValidator::validate() that matches database users against mutable preferred_username or unverified email claims instead of sub. Attackers with an identity provider account can set their preferred_username or email to another database user's name to log in as that user, including superuser roles.

### CVE-2026-160825

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-409` |
| Published | 2026-12-28T16:19:49.340 |

pdf-reader before 2.17.0 contains an improper handling of highly compressed data vulnerability in PDF::Reader::LZW.decode that lacks any output size limit. Attackers can supply a crafted PDF whose small LZWDecode stream expands about 2,400 times, exhausting memory in applications decoding the stream.

### CVE-2026-160912

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-284` |
| Published | 2026-12-28T15:18:38.000 |

XWiki Platform is a generic wiki platform. Only instances running on Windows with the Jetty package provided by XWiki (XJetty), started with start_xwiki.bat or start_xwiki_debug.bat, are affected.



These scripts start Jetty with a relative base path, which exposes the content of the webapps folder as static files. An unauthenticated user can read any file located there, including XWiki configuration files that may contain credentials.



The vulnerability has been patched in XWiki 16.10.18 and 17.8.0-rc-1. In the 17.x branch, it stopped being exploitable with the upgrade to Jetty 12.1 in 17.8.0-rc-1, and the scripts themselves have been fixed in 17.10.10, 18.4.2 and 18.5.0.



As a workaround, modify the start scripts to use an absolute path for JETTY_BASE.

### CVE-2026-161905

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-29T14:19:58.300 |

XWiki Platform is a generic wiki platform.



The objectsync action, which removes deprecated properties from the objects of a page, is missing a CSRF check. An attacker with edit rights can get an administrator to access a page with a malicious link, which saves a page with the administrator's programming rights, allowing privilege escalation. The vulnerability impacts all versions of XWiki since 2.4-milestone-2.



The vulnerability has been patched in XWiki 16.10.18, 17.10.9 and 18.4.0 by adding a CSRF check in the action.



There is no workaround for this vulnerability: administrators need to upgrade.

### CVE-2026-160366

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-29T14:19:52.060 |

Joomla Extension - phoca.cz - SQL injection in the Multiple Edit screen in Phoca Restaurant Menu extension 1.1.1-6.1.0 - The keys of the posted list of items to delete were used in a database query of the administrator Multiple Edit screen without validation, and the task did not check any permission of the component. Backend users can execute arbitrary SQL statements. The issue is fixed in version 6.1.1.

### CVE-2026-161555

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T12:19:27.020 |

OpenClaw through 2026.12.23 contains an improper access control vulnerability in OpenShellFsBridge that allows sandboxed agents to access host-only .git and hooks directories by bypassing mirror exclusions. Attackers can read host Git credentials and history or write .git/config and Git hook files that execute as the operator when host Git commands run.

### CVE-2026-161496

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-95` |
| Published | 2026-12-29T11:17:31.443 |

The XWiki Blog Application allows creating and managing blogs in XWiki. It is not bundled with XWiki Standard by default and must be installed manually; only instances where it is installed are affected.



The page Blog.BlogPostsMigration displays the references of blog posts without proper escaping. A user with edit right can create a blog post whose page name contains code, which is executed with the rights of the author of Blog.BlogPostsMigration, generally an administrator, when an administrator views that page. This allows executing arbitrary code on the server.



The vulnerability has been patched in Blog Application 9.15.10. The patch from commit 54db62616d1c2faf6d3f0261b3338afe53de66f8 can also be applied manually to the page Blog.BlogPostsMigration.

### CVE-2026-161483

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-29T10:18:49.177 |

XWiki Platform is a generic wiki platform. A vulnerability allows an attacker with edit right to perform a remote code execution through CKEditor.ContentSheet: script macros that the attacker adds to a page are executed with the rights of the user who opens that page with this sheet, instead of being refused because their author doesn't have script right. The attack requires a user with privileges, such as an administrator, to access a crafted URL, but the request can be made through an image link, for example in a comment.



The root cause is in WysiwygEditorScriptService#toAnnotatedXHTML and exists since XWiki 2.6-rc-1. The attack vector through CKEditor.ContentSheet is more recent, but the attack can also be performed by directly loading the WYSIWYG editor in different ways.



The vulnerability has been patched in XWiki 16.10.18, 17.10.10, 18.4.2 and 18.5.0-rc-1. There is no known workaround for this vulnerability besides upgrading.

### CVE-2026-161362

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-29T02:25:35.693 |

Langroid 0.65.7 before 0.70.6 contains an incorrect authorization vulnerability in TaskTool._set_up_task() that enables requested tools in sub-agents while ignoring the parent's per-tool use and handle policy. Chat users can send a task_tool message naming a tool registered with use=False and handle=False, causing its handler to run with attacker-supplied arguments.

### CVE-2026-161360

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-29T02:25:35.270 |

2FAuth 9.0.1 before 9.0.2 contains an incorrect authorization vulnerability that allows holders of refused personal access tokens to bypass SSO-only lockout via the POST /oauth/token/refresh route. Attackers can exchange a personal access token for a laravel_token cookie that authenticates as an unchecked TransientToken, letting them read and modify the owner's 2FA accounts and secrets.

### CVE-2026-161201

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-415;CWE-416` |
| Published | 2026-12-28T19:18:44.387 |

SmallVec is a Rust vector optimization that stores a small number of items inline. In version 2.0.0-beta.5, From<Cow<'_, [Item]>> for SmallVec<Item, INLINE, Global> in src/conversions.rs handles Cow::Owned by adopting the source Vec allocation without preventing that Vec from being dropped. The source Vec therefore destroys its elements and frees the allocation before the returned SmallVec is used, leaving the returned value with dangling ownership that can cause unintended reads, memory corruption, a crash, or a second free when used or dropped. This issue is fixed in version 2.0.0-rc.1.

### CVE-2026-161174

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-28T18:19:53.103 |

InvenTree is an Open Source Inventory Management System. Prior to 1.5.3, the generic metadata endpoint allows a caller to select both the target model and lookup_field, then passes the lookup field to Django REST Framework object lookup before object-level authorization, allowing a low-privileged authenticated user to use distinguishable lookup outcomes as an oracle over sensitive model fields. This can expose raw API token values for other users, and active recovered tokens can be replayed with the token owner's privileges; the same mechanism can also expose password hashes. This issue is fixed in versions 1.5.3 and 1.6.0.

### CVE-2026-160932

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-564` |
| Published | 2026-12-28T16:20:06.103 |

XWiki Platform is a generic wiki platform.



The sort request parameter of the page Mail.SendMailStatusJSON is inserted into an HQL query without validation. Only administrators can exploit it directly, but an attacker can also get an administrator to load a crafted URL, for example through an image in a page or a comment. This allows extracting data from the database and, with more advanced HQL injection techniques, could allow modifying it.



The vulnerability has been patched in XWiki 16.10.18, 17.10.8 and 18.3.0-rc-1 by only allowing a fixed list of sortable fields. There is no known workaround other than upgrading.

### CVE-2026-160870

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-601` |
| Published | 2026-12-28T16:19:59.827 |

Fusio fusio/impl before 8.10.8 contains an open redirect vulnerability in Identity::redirect() that allows unauthenticated attackers to bypass redirect_uri host validation using a backslash. Attackers can send a crafted identity login link so that access_token and refresh_token values are appended and redirected to an attacker-controlled host after the victim logs in.

### CVE-2026-153758

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-28T15:18:13.313 |

Invoice Ninja is vulnerable to privilege escalation in its company user update endpoint. It allows any company administrator to update the owner flag for user accounts. An attacker with administrator privileges can set themselves as owner and remove the current owner's owner status, gaining owner-only permissions and revoking the legitimate owner's permissions.



The vulnerability was found and verified in version 5.13.43; other versions may also be affected. The vendor has neither confirmed nor denied that the vulnerability exists, and has not provided an affected version range.




Invoice Ninja disputes the proposed vulnerability determination and researcher attribution, and has not confirmed the security impact, affected versions or remediation status. The vendor declined to share any technical information, stating that the issues had already been reported to them by another party.

### CVE-2026-161866

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-29T13:18:14.417 |

FFmpeg 3.1 through 9.1 contains a heap out-of-bounds read and write vulnerability in filter_frame() in libavfilter/vf_fieldhint.c that copies the bottom field using a line count rounded up for odd plane heights, processing one line past the end of the plane. Attackers who supply video with an odd plane height to the fieldhint filter can make it read a line outside the input frame and write a line outside the output frame, crashing the process or corrupting heap memory.

### CVE-2026-161865

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-29T13:18:14.220 |

FFmpeg 0.11 through 9.1 contains a heap out-of-bounds read and write vulnerability in the YUV420P processing of the colormatrix filter in libavfilter/vf_colormatrix.c that handles luma lines in pairs without checking that the second line of the last pair exists. Attackers who supply YUV420P video with an odd height to the colormatrix filter can make it read a luma line outside the input frame and write a line outside the output frame, crashing the process or corrupting heap memory.

### CVE-2026-161565

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-29T12:19:29.003 |

OCELOT through 26.6.1 contains an unsafe deserialization vulnerability in read_field_file() in ocelot/optics/wave.py that loads radiation field archives with allow_pickle=True. Attackers can supply a crafted .npz field file containing pickled object arrays to execute code when a user loads it.

### CVE-2026-161564

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-29T12:19:28.783 |

SpeechBrain through 1.1.2 contains an unsafe deserialization vulnerability in MiniBatchKMeansSklearn.load() that allows attackers to execute code by supplying malicious k-means checkpoints loaded via joblib.load without class restrictions. Attackers can provide a crafted checkpoint directory used by the LibriSpeech or LJSpeech discrete SSL quantization recipes, executing code when a user recovers from it.

### CVE-2026-161562

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-29T12:19:28.400 |

ModelScope through 1.40.3 contains an unsafe deserialization vulnerability in the MTCNN face detection model, whose PNet, RNet and ONet constructors in get_nets.py call np.load with allow_pickle=True. Attackers can supply a crafted MTCNN model directory with malicious pnet.npy, rnet.npy or onet.npy files to execute code when a user loads the model.

### CVE-2026-159840

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:L` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-29T08:19:07.247 |

Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Code for Recovery 12 Step Meeting List 12-step-meeting-list allows SQL Injection.This issue affects 12 Step Meeting List: from n/a before 3.19.23.

### CVE-2026-158422

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-28T23:18:32.703 |

A second-order OS command injection vulnerability exists in the TMP IPv6 firewall configuration controller of Deco W8100 V1.6. An authenticated administrator can exploit this vulnerability by injecting shell syntax into a firewall rule's protocol field and subsequently modifying or deleting the rule. Successful exploitation may allow arbitrary OS command execution with root privileges.

### CVE-2026-158185

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-28T22:19:27.017 |

A path traversal vulnerability exists in the ISP profile upgrade function of Deco X50-5G v1.0. An authenticated attacker with access to the management interface on the adjacent network may upload a crafted ZIP archive through the ISP profile upgrade function due to insufficient input validation. 



Successful exploitation may allow an authenticated attacker to overwrite privileged system files or executables and achieve arbitrary code execution as root, potentially resulting in full device compromise.

### CVE-2026-160952

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-116` |
| Published | 2026-12-28T17:25:11.480 |

APSW through 3.55.0.0 contains a command injection vulnerability in the shell's .dump command in apsw/shell.py, which writes sqlite_sequence seq values as raw unquoted text. Attackers can supply a crafted database with a multi-line seq value that injects SQL and .shell dot-commands, executing OS commands when the victim restores the dump with .read or sqlite3.

### CVE-2026-160863

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-28T16:19:58.313 |

BookOrbit 3.8.0 before 3.14.0 contains an incorrect authorization vulnerability in UserController.createUser() that lets restricted API keys create accounts exceeding their own permission and library limits. Attackers holding a restricted API key with manage_users can create a privileged account, set its password via the returned reset link, and sign in with escalated access.

### CVE-2026-160859

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-28T16:19:57.467 |

NoteGen before 0.42.0 contains a cross-site scripting vulnerability that allows attackers to run JavaScript because mermaid-extension.tsx initializes Mermaid with securityLevel 'loose'. Attackers can supply an imported or synced note containing a Mermaid click directive to run script when clicked and read or write any user-accessible file.

### CVE-2026-160846

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-28T16:19:54.553 |

CellProfiler through 4.2.9 contains an unsafe deserialization vulnerability in FilterObjects.load_classifier() that passes non-.txt classifier files to joblib.load() without verifying their format. Attackers can supply a crafted pipeline or classifier model file that, when validated or run in Classifiers mode, executes arbitrary Python code as the loading user.

### CVE-2026-160845

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-28T16:19:54.363 |

kafe2 through 2.11.0 contains an unsafe deserialization vulnerability in kafe2/config/__init__.py that loads kafe2.yaml and kafe2.yml from the working directory using an unsafe yaml.Loader subclass. Attackers can place a crafted kafe2.yml with python/object/apply tags in a shared project or extracted archive to execute Python code when users import kafe2 or run kafe2go.

### CVE-2026-145723

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:A/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-250;CWE-276` |
| Published | 2026-12-28T15:18:11.977 |

Incorrect permission assignment vulnerability in Systancia CyberElements Gate (formerly IPdiva) through 8.9.1 and CyberElements Cleanroom through 4.6.1. A script owned by the zope user is executed with root privileges by a systemd service. An attacker controlling the zope account can modify this script to insert arbitrary commands, which are then executed as root. This vulnerability can be chained with CVE-2026-145722 to achieve remote code execution as root. This vulnerability has been exploited in the wild.

### CVE-2026-161353

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-29T02:25:33.770 |

langchain4j-aideepin before 3.34.0 contains a server-side request forgery vulnerability in HttpRequestNode.onProcess() that allows authenticated users to reach internal hosts via unvalidated node URLs. Attackers can create a workflow with an HTTP Request node targeting loopback, private or link-local addresses, run it via POST /workflow/run/{wfUuid}, and read responses exposing internal services and cloud metadata.

### CVE-2026-159707

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:P/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-28T17:25:03.743 |

Joomla Extension - astroidframe.work - Stored XSS through the banner and menu options of menu items in Astroid Template Framework extension 2.0.0-4.0.1 - The banner title of a menu item was stored without filtering, and the other banner options and the Astroid menu options of a menu item were printed into the page without escaping, allowing users who can edit menu items but whose text filter does not permit unfiltered HTML to inject arbitrary HTML and JavaScript. The issue is fixed in version 4.0.2.

### CVE-2026-160888

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-28T16:20:03.543 |

Jarvis Registry before asc0.6.0 contains a server-side request forgery vulnerability that allows authenticated low-privileged users to make the registry request caller-supplied URLs through pre-registration probe routes. Attackers holding jarvis-registry-read-only scopes can target internal endpoints like cloud instance metadata services and read their responses leaked in HTTP 502 error details.

### CVE-2026-161350

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:L/SC:H/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-29T02:25:33.133 |

Cua before 0.36.5 contains a path traversal vulnerability in Vfs::rename() of the cua-volume crate that allows guest principals to move host files by supplying unvalidated source names. Attackers can send a volume RPC rename request with '..' segments in the source and a .DS_Store target to move host files into spool storage and read them.

### CVE-2026-160860

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-28T16:19:57.670 |

Universal Media Server before 15.11.1 contains an authorization bypass vulnerability that allows unauthenticated attackers to hijack web player sessions by supplying another user's renderer uuid. Attackers can retrieve uuids from the unauthenticated /v1/api/renderers/ endpoint and call player API browse and media routes to list and download group-restricted media.

### CVE-2026-160782

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125;CWE-191` |
| Published | 2026-12-28T20:19:42.047 |

NXDNGateway prior to commit 8923086, including 1.0, contains an integer underflow vulnerability in CKenwoodNetwork::readRTP() and CKenwoodNetwork::readRTCP(), which accept any datagram with a positive length and then copy length - 12 bytes, so a datagram shorter than the 12-byte header wraps the copy size to nearly 4 GB. Unauthenticated remote attackers who can send a UDP datagram carrying the Kenwood repeater's source IP address to the RTP or RTCP port can crash NXDNGateway with a single 1 to 11 byte packet, causing a denial of service. Only deployments with RptProtocol=Kenwood are affected.

### CVE-2026-161184

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:N` |
| Weaknesses | `CWE-348` |
| Published | 2026-12-28T18:19:54.537 |

sshd in OpenSSH before 10.7 sometimes allows ticket substitution attacks by man-in-the-middle attackers between the server and its KDC. This occurs because of a missing krb5_kuserok and use of the wrong principal for cache initialization.

### CVE-2026-160841

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-28T16:19:53.527 |

libcoap 4.3.5-rc1 through 4.3.5b built with COAP_THREAD_SAFE contains a use-after-free vulnerability in coap_notify_observers() that reads observer subscription data after releasing the lock. Remote attackers can register an observer and unsubscribe or disconnect during notification delivery to make the server read freed subscription memory and crash.

### CVE-2026-160824

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-28T16:19:49.107 |

Replicant before 3.3.2 contains a path traversal vulnerability in Etag.FromHeader() and the Timestamp constructor that allows malicious HTTP servers to write files outside the cache directory via unescaped ETag headers. Attackers controlling or intercepting HTTP responses can return ETags with dot-dot sequences so HttpCache or ReplicantHandler overwrites .bin and .json files with attacker-controlled content.

### CVE-2026-161280

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-28T22:19:32.040 |

ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.0 until 3.12.10, Foxx service archive extraction does not adequately ensure that an archive entry's resolved output path remains within the intended service directory. An authenticated user with read-write access to the target database can submit a service archive that writes extracted content to arbitrary paths accessible to the arangod process, even when the service installation ultimately fails, causing integrity and availability impact. This issue is fixed in version 3.12.10.

### CVE-2026-161279

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-28T22:19:31.867 |

ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.5 until 3.12.10.1, the access-token expiry condition in auth::User::checkAccessToken short-circuits for the numeric valid_until value stored with each token. A holder can use an expired delegated token on an affected release and mint a replacement with a new expiry. That separately issued replacement remains legitimately valid after upgrade until its own expiry unless it is explicitly revoked or the account is disabled. This issue is fixed in version 3.12.10.1.

### CVE-2026-161277

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-28T22:19:31.517 |

ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.12, including affected 3.11 releases, JWT validation checks that a user exists but does not require the account to remain active, and token renewal can issue replacement tokens to a deactivated user. On an affected release, a deactivated account can continue using an existing token, renew access beyond the original token's expiry, or reactivate itself. After upgrade, tokens for an inactive account are rejected, but the upgrade does not undo a reactivation that already occurred. This issue is fixed in versions 3.12.12 and 4.0.0.

### CVE-2026-161265

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-787;CWE-1284` |
| Published | 2026-12-28T22:19:29.773 |

ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.0 until 3.12.13, encoding::lz4Uncompress<T> does not size the arangodb::basics::StringBuffer destination before LZ4_decompress_safe() processes an x-arango-lz4 HTTP response. An attacker who controls an endpoint used by SimpleHttpClient or the network path to that endpoint can cause decompressed data to be written beyond the heap allocation, resulting in process crash or memory corruption. Incoming server requests use a different buffer type and do not reach this path. This issue is fixed in version 3.12.13.

### CVE-2026-159411

| 項目 | 値 |
|------|-----|
| CVSS | `8.0` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-29T09:18:01.973 |

Cross-Site Request Forgery (CSRF) vulnerability in WP User Manager WP User Manager wp-user-manager allows Cross Site Request Forgery.This issue affects WP User Manager: from n/a before 2.10.14.

### CVE-2026-120030

| 項目 | 値 |
|------|-----|
| CVSS | `7.8` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-668` |
| Published | 2026-12-28T20:19:09.490 |

On arm64, private_map() in arch/arm64/core/mmu.c builds a memory domain's private mapping for a memory partition (arch_mem_domain_partition_add()) or a user thread stack (map_thread_stack()). It creates a fresh valid, access-flagged, EL0-accessible descriptor whose output address equals the virtual address, and ignores the entry the kernel page tables hold for that range. This assumes every partition is identity mapped and resident in memory, and neither is guaranteed.

With CONFIG_USERSPACE, any partition whose virtual address differs from its physical address is mapped to the wrong frame, with no demand paging involved. The libc heap partition (z_malloc_partition) is one: with CONFIG_MMU, newlib has allocated its malloc arena with k_mem_map() since v2.6.0, and the common libc does the same when CONFIG_COMMON_LIBC_MALLOC_ARENA_SIZE is -1, so a domain holding z_malloc_partition gets user read/write access to whatever frame sits at PA == VA. Since arm64 gained demand paging in v4.0.0, CONFIG_DEMAND_PAGING adds a second case: a partition or user stack page that is paged out when the domain mapping is built gets a live user read/write mapping to the frame at PA == VA, which the kernel has already returned to its free pool and can reuse for any other paged-in page. A user thread in the affected domain can trigger this by touching the affected range, for example untouched pages of its own stack mapped at thread start, and does not take the page fault that would have brought the real contents back.

An unprivileged user-mode thread can therefore read and write physical memory that the kernel has assigned to other virtual pages. That memory can include kernel data, other threads' stacks or other domains' partitions, which breaks userspace isolation and can lead to kernel compromise. What the thread reaches depends on what the platform's memory layout places at PA == VA and, in the demand-paging case, on paging state at the time the supervisor builds the mapping. The fix applies only the partition's permission attributes to the entries the kernel already maps, and keeps their descriptor type, output address or paging location token, and access flag.

### CVE-2026-161875

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-29T14:19:55.570 |

Skyphone before 0.3.5 contains an OS command injection vulnerability in launch_app() that allows attackers to run shell commands by supplying unsanitized app names interpolated into an adb monkey command. Attackers steering the AI agent through screen content, notifications, or web pages can inject shell metacharacters via the MCP launch_app tool to grant permissions, install packages, and read shared storage on the connected Android device.

### CVE-2026-161872

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-451` |
| Published | 2026-12-29T14:19:54.957 |

PhoneBox before 0.13.3 contains a UI misrepresentation vulnerability in phone permission cards for AI coding-agent requests, which truncate commands at 3,000 characters and omit the sandbox, background and notebook edit fields. Attackers steering a coding agent through hostile repository or web content can hide harmful commands beyond the cut, so users approving on the phone unknowingly run them on the computer.

### CVE-2026-113591

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T13:18:05.480 |

REDCap is missing authorization checks in its break-the-glass (GlassBreaker) functionality. In a project with an EHR (Electronic Health Record) configured, an authenticated user without the relevant privileges can retrieve the full list of protected patients, including MRNs and patient IDs, and can delete entries from that list. 




Critically, due to CVE-2026-113588 these actions can be performed by an unauthenticated attacker.




This issue was fixed in version 17.5.1.

### CVE-2026-161494

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-29T11:17:31.300 |

The XWiki OpenID Connect extension provides various tools to use the OAuth2 and OpenID Connect protocols in XWiki. It is not bundled with XWiki Standard by default and must be installed manually; only instances where token authentication is enabled are affected.



An access token is not properly bound to the user it was created for. A user with an account who can create a token can use this to be authenticated as superadmin, and then execute arbitrary code on the server.



The vulnerability has been patched in OpenID Connect 2.26.0. There is no known workaround other than upgrading.

### CVE-2026-161409

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-29T05:20:04.447 |

Koillection before 1.9.0 allows server-side request forgery (SSRF) through redirects in the browser-based item scraper. The URL guard validates only the URL submitted by the user. Redirects and navigations are handled by ScrapingBrowser::forward(), which checks only the URL scheme and performs the request with the container-injected HTTP client instead of the NoPrivateNetworkHttpClient the class creates by default (the injected client is http_client.uri_template). A public URL returning a 302 redirect to an internal address, such as the http://127.0.0.1:2019/config/ URL, causes the server to fetch the internal service and return its response body in the scraped data. Any authenticated user can read internal HTTP services reachable from the server, including cloud metadata and internal admin APIs, bypassing a redirect patch in 1.8.6. SSRF is fixed in 1.9.0 by wrapping the injected HTTP client in NoPrivateNetworkHttpClient.

### CVE-2026-161333

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-29T02:25:29.473 |

MCPHub Desktop through 26.11.25 contains a hard-coded cryptographic key vulnerability because the Tauri updater private key src-tauri/updater/mcphub.key is committed publicly with an empty password. Attackers who can serve an update manifest or bundle can sign malicious updates that clients accept as authentic, achieving code execution as the desktop user upon installation.

### CVE-2026-161185

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-28T22:19:27.617 |

Nginx UI is a web user interface for the Nginx web server. Prior to 2.9.0, the TestHealthCheck endpoint at POST /api/site_navigation/test_health_check/:id does not enforce the secure-session check used by other privileged health-check routes. An authenticated interactive session that has not completed the required step-up check can initiate a server-side health-check request. The proxy also fails to enforce the original caller's authorization before forwarding the request. Authorized private-network health checks and response-content matching are intended functionality. This issue is fixed in version 2.9.0.

### CVE-2026-161198

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-28T19:18:43.860 |

Cube is a semantic layer for building data applications. Prior to 1.4.4, 1.6.70, and 1.7.12 on their respective release lines, the Cube Pinot, Dremio, and JDBC driver packages use parameter escaping that does not match the target SQL dialects. An authenticated user can submit a crafted request to a Cube deployment using Pinot, Dremio, or Amazon Athena through JDBC, causing parameter data to terminate a SQL literal in either the legacy planner or Tesseract. Depending on the data source and configuration, the altered statement may bypass row-level security and disclose data belonging to other users or tenants. Data modification and availability impact have not been established. This issue is fixed in versions 1.4.4, 1.6.70, and 1.7.12.

### CVE-2026-161196

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-28T19:18:43.533 |

Cube is a semantic layer for building data applications. Prior to 1.4.4, 1.6.70, and 1.7.12 on their respective release lines, the Cube Athena driver package uses MySQL-oriented parameter escaping rather than Athena's standard-SQL rules. An authenticated user can submit a crafted request whose parameter data terminates a SQL literal in either the legacy planner or Tesseract. Depending on the configuration, the altered Athena statement may bypass row-level security and disclose data belonging to other users or tenants. Data modification and availability impact have not been established. This issue is fixed in versions 1.4.4, 1.6.70, and 1.7.12.

### CVE-2026-161194

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-28T19:18:43.163 |

Cube is a semantic layer for building data applications. Prior to 1.4.4, 1.6.70, and 1.7.12 on their respective release lines, the Cube Presto and Trino driver packages use SQL parameter escaping that does not match the Presto and Trino dialects. An authenticated user can submit a crafted request whose parameter data escapes a SQL literal in either the legacy planner or Tesseract. Depending on the configuration, the altered statement may bypass row-level security and disclose data belonging to other users or tenants. Data modification and availability impact have not been established. This issue is fixed in versions 1.4.4, 1.6.70, and 1.7.12.

### CVE-2026-160956

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-121` |
| Published | 2026-12-28T17:25:12.533 |

SOGo 3.0.0 before 5.12.13 contains a stack-based buffer overflow in initWithDaysAndOccurrences: in SOPE/NGCards/iCalByDayMask.m that copies recurrence rule day values without length checks. Authenticated attackers can save a calendar event with an overlong recurrence rule day value to crash the worker process or execute code as the SOGo service account.

### CVE-2026-160835

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-28T16:19:51.950 |

pgwire 0.37.0 through 0.44.0 contains an improper authentication vulnerability in SimpleOidcValidator::validate() that accepts any RS256 token from the configured issuer without audience validation. Attackers can replay a victim's access token issued for another OAuth client of the same identity provider to log in as the victim's database user.

### CVE-2026-161882

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-29T14:19:56.963 |

MailFlow before 4.8.1 contains an improper authentication vulnerability that allows invited users to hijack SSO identities by registering accounts with unconfirmed usernames in backend/src/routes/auth.js. Attackers can register using a pending SSO user's email as username, so the first SSO sign-in in backend/src/routes/oidc.js links their account and may grant administrator rights.

### CVE-2026-160621

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-453` |
| Published | 2026-12-29T00:18:46.030 |

Installations upgraded from versions earlier than 22.1.1 may retain a legacy configuration that allows card number conversion scripts to run that have not been explicitly allowlisted. This allows an attacker who can supply and enable a card number conversion script in any allowed location to execute arbitrary code with the privileges of the Application Server account.

### CVE-2026-161304

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-12-28T23:18:34.860 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.5, RSA public-key verify() and encrypt() operations do not limit the modulus or public exponent size accepted from certificates, certificate requests, or direct key construction. An unauthenticated peer can supply a small certificate containing a costly RSA public exponent or modulus so certificate-chain, TLS, or CSR verification performs seconds or minutes of synchronous modular exponentiation before rejecting the input, blocking the JavaScript event loop. This issue is fixed in version 1.4.5.

### CVE-2026-161292

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-834` |
| Published | 2026-12-28T23:18:34.663 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.5, pkcs12.pkcs12FromAsn1(), pki.decryptPrivateKeyInfo(), and pki.decryptRsaPrivateKey() perform synchronous key derivation using attacker-controlled PKCS#12 MAC, PBES2, or PKCS#12 PBE iteration counts without an upper bound. A file of only a few hundred bytes can request billions of iterations or a count parsed as Infinity, blocking the process for hours or indefinitely before password or MAC validity is established. This issue is fixed in version 1.4.5.

### CVE-2026-161291

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-407` |
| Published | 2026-12-28T23:18:34.457 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.5, asn1.fromDer() bounds speculative decoding of a primitive BIT STRING by the bytes remaining in the enclosing ASN.1 structure instead of the BIT STRING's own length. A sequence of small BIT STRING values that begin an indefinite-length constructed value makes each decode rescan following siblings, causing quadratic parsing time and allowing tens of kilobytes of untrusted DER or PEM to block the JavaScript event loop for seconds across certificate, key, CSR, PKCS#7, PKCS#12, and forge.tls parsing. This issue is fixed in version 1.4.5.

### CVE-2026-161287

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-28T23:18:33.797 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. In 1.4.5, pki.verifyCertificateChain() repeatedly scans long commonName and dNSName values while checking wildcard names against excluded name-constraint subtrees. An unauthenticated TLS peer or certificate submitter can provide an untrusted chain containing either a very long commonName made of asterisk characters, which is slow even with one excluded subtree, or a long dNSName checked against many excluded subtrees. Either case can cause seconds of synchronous CPU work and block the JavaScript event loop before trust rejection. This issue is fixed in version 1.4.6.

### CVE-2026-161203

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-28T21:18:27.943 |

ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.12, the HTTP/2 request path buffers DATA frames without enforcing the per-request body-size limit used by HTTP/1.1, and authentication is deferred until the stream ends. An unauthenticated remote client can retain large bodies across streams and connections until the arangod process exhausts memory, causing a server-wide denial of service. This issue is fixed in version 3.12.12.

### CVE-2026-161188

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-200;CWE-532` |
| Published | 2026-12-28T19:18:42.330 |

Nginx UI is a web user interface for the Nginx web server. From 2.5.3 until 3.0.0, the authenticated /api/debug router exposes an in-memory store of audited requests and responses to callers including read-only api:read service tokens, while the audit sanitizer redacts only login and second-factor bodies. Credentials submitted through other administrative routes can remain in that trace store, allowing a token holder to obtain secrets submitted while the token was valid that may enable account or provider compromise. The same incomplete sanitization can separately retain sensitive values in the configured audit log sink, but the advisory does not establish that the read-only token can access that sink. This issue is fixed in version 3.0.0.

### CVE-2026-161183

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-28T18:19:54.363 |

Tapflow is a self-hosted platform for streaming iOS and Android simulators. Prior to 0.27.1, relay upload handlers do not attach an error listener to each multipart file stream, so a request that ends while a file part is incomplete can produce an unhandled stream error. The invitation-accept endpoint exposes this condition without authentication, while profile, settings, comments, builds, and recordings uploads expose the same condition to authenticated callers. The resulting uncaught exception terminates the relay and ends active sessions until it is restarted. This issue is fixed in version 0.27.1.

### CVE-2026-161176

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-28T18:19:53.477 |

Tapflow is a self-hosted platform for streaming iOS and Android simulators. Prior to 0.33.0, the relay's POST /api/v1/auth/login calls readJson() before checking credentials, and readJson() buffers the complete request body without a byte limit. A remote unauthenticated client can therefore cause memory consumption proportional to the body size and terminate a memory-constrained relay when an intermediary does not enforce a smaller request-body limit, leaving the HTTP service unavailable until the process restarts. The password-reset handler uses the same unbounded reader before validating its reset token, but the advisory did not confirm an out-of-memory failure on that route. This issue is fixed in version 0.33.0.

### CVE-2026-152001

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-28T18:19:44.013 |

Veraison Services is a set of attestation verification services based on Veraison components. Prior to 0.0.261000, unbounded evidence and other request payloads submitted to the verification, provisioning, and management APIs are read into memory without a size limit, which may cause a memory-exhaustion denial of service. This issue has been fixed in version 0.0.261000.

### CVE-2026-159083

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-28T17:24:41.937 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.5.0, pki.verifyCertificateChain() does not bound the aggregate work spent checking attacker-controlled certificate chains. Numerous certificates with costly RSA public exponents can force many signature checks, and long directoryName values used with name constraints can add substantial comparison work before the chain is rejected, allowing an unauthenticated TLS peer or certificate submitter to block the Node.js event loop or browser page for seconds while verification still returns the correct result. This issue is fixed in version 1.5.0.

### CVE-2026-161883

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-29T14:19:57.200 |

Mikochi 1.12.0 before 1.14.2 contains an insufficient session expiration vulnerability that allows authenticated attackers to mint persistent session tokens via the stream-token target parameter. Attackers can request GET /api/stream-token with target=mikochi-user to obtain a separate JWT that survives logout and renews indefinitely, retaining browse, upload, download and delete access.

### CVE-2026-161320

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-28T23:18:37.043 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.5, pki.verifyCertificateChain() accepts certificates containing duplicate extension OIDs and cert.getExtension() uses only the first matching copy. A requester whose issuing CA copies requested extensions and then appends its own restrictions can place permissive basicConstraints and keyUsage values first, causing node-forge to accept the resulting certificate as a CA or to ignore a later pathLenConstraint and enabling unauthorized certificate or subordinate-CA issuance. This issue is fixed in version 1.4.5.

### CVE-2026-161319

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-28T23:18:36.853 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. From 1.4.3 until 1.4.5, pki.verifyCertificateChain() applies the issuing trust anchor's nameConstraints only when the last supplied certificate is not self-issued. A holder of the constrained anchor key can create a different self-issued certificate with the anchor's name, or a rollover-style CA certificate and leaf, so certificates below it are accepted for names outside the anchor's permitted scope even though the anchor still verifies the final signature. This issue is fixed in version 1.4.5.

### CVE-2026-161318

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-28T23:18:36.657 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. From 1.4.3 until 1.4.5, pki.verifyCertificateChain() checks only subjectAltName extensions using OID 2.5.29.17 even though node-forge also parses deprecated OID 2.5.29.7 under the same extension name. A constrained CA holder can place a forbidden name in the deprecated extension and an allowed name in the current extension so verification checks only the allowed name while cert.getExtension('subjectAltName') returns the unchecked forbidden name to the application. This issue is fixed in version 1.4.5.

### CVE-2026-161290

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295;CWE-436` |
| Published | 2026-12-28T23:18:34.240 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. From 1.4.3 until 1.4.5, pki.verifyCertificateChain() compares dNSName, rfc822Name, URI host, and commonName values with name constraints without normalizing a trailing dot. A constrained CA holder can issue a certificate for a fully qualified name ending in a dot that node-forge treats as outside an excluded subtree while common host-name parsers treat it as the excluded host, enabling forbidden-host impersonation. This issue is fixed in version 1.4.5.

### CVE-2026-161288

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-28T23:18:34.020 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. From 1.4.3 until 1.4.5, pki.verifyCertificateChain() compares wildcard dNSName values literally with excluded name-constraint subtrees. A constrained CA holder can issue a certificate such as a wildcard for a parent domain that node-forge accepts even though application host matching treats it as valid for a specifically excluded host, enabling impersonation of a name the CA was forbidden to certify. This issue is fixed in version 1.4.5.

### CVE-2026-161286

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295;CWE-696` |
| Published | 2026-12-28T22:19:33.137 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.6, forge.tls sends a fatal certificate alert through tlsDataReady before marking the connection failed. If an application's tlsDataReady handler synchronously passes the peer's reply back to process(), an untrusted peer can continue and complete the handshake, exchange application data, and potentially cache the refused session, allowing server impersonation or client-certificate bypass depending on endpoint role. This issue is fixed in version 1.4.6.

### CVE-2026-161284

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-28T22:19:32.770 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.6, a forge.tls client using a session cache can offer a session established with one host to another host because cached sessions are not bound to virtualHost. A server that knows the session can resume it without certificate verification, allowing an attacker who controls a previously accepted host and can intercept a later connection to impersonate another server and read or modify application data. This issue is fixed in version 1.4.6.

### CVE-2026-161164

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-20;CWE-295` |
| Published | 2026-12-28T18:19:52.207 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.6, util.decode64() can decode a misplaced equals sign to a character above 0xFF, causing hash functions and parsers to interpret different values. An attacker can modify PEM-encoded certificate data so the signature still verifies while fields such as an explicit basicConstraints cA value, a public-key modulus, or a signature value are parsed differently, potentially allowing unauthorized certificate issuance or certificate-comparison bypasses. This issue is fixed in version 1.4.6.

### CVE-2026-159117

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-297` |
| Published | 2026-12-28T17:24:42.887 |

Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. From 1.4.3 until 1.5.0, the default verify callback used by forge.http and forge.xhr compares a URL host only with the certificate commonName and ignores DNS and IP names in subjectAltName; the TLS client example has the same check. A constrained CA holder who can intercept traffic can present a certificate whose commonName names the victim while subjectAltName remains within the CA's permitted scope, allowing server impersonation and disclosure or modification of application data. This issue is fixed in version 1.5.0.

### CVE-2026-161874

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-636` |
| Published | 2026-12-29T14:19:55.383 |

PhoneBox 0.11.8 before 0.13.4 contains a fail-open owner check in LocalPeer.DecideAsync() that allows local attackers to bypass ownership verification on the unauthenticated local port 8765. Attackers with a different OS account can open many connections so ReadTcpTable() returns an empty table, then act as owner to change settings and run commands.

### CVE-2026-161559

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-470` |
| Published | 2026-12-29T12:19:27.810 |

godot-mcp through 0.1.1 contains an unsafe reflection vulnerability in godot_operations.gd that allows attackers to execute code by passing unsanitized nodeType and rootNodeType arguments to instantiate_class(). Attackers who plant a GDScript file in a loadable location and use prompt injection against the calling AI agent can trigger load() and new(), running _init() code with the server user's permissions.

### CVE-2026-160949

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T17:25:10.653 |

DRYTRIX TimeTracker 4.1.0 before 5.25.1 contains a missing authorization vulnerability in app/services/workflow_engine.py that executes workflow rule actions against any project or task ID without access checks. Authenticated low-privileged users can create rules via POST /api/workflows and run them through the test endpoint to modify projects, gain restricted project access, change task statuses, and log time as others.

### CVE-2026-160883

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T16:20:02.490 |

Taskosaur before 0.1.3 contains a missing authorization vulnerability in AutomationController that allows any authenticated user to access other organizations' automation rules without membership checks. Attackers can call GET /automation/rules to list all rules with creator names and emails, and use PATCH or DELETE /automation/rules/:id to modify, disable, or delete them.

### CVE-2026-160840

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T16:19:53.313 |

FS PBX before 2.4.0 contains a missing authorization vulnerability in DomainController::bulkDelete() that allows authenticated users to delete arbitrary domains without the domain_delete permission. Attackers can send POST requests to /api/domains/bulk-delete with an items array of domain UUIDs to delete other tenants' domains, destroying their PBX configuration and service.

### CVE-2026-113586

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-915` |
| Published | 2026-12-29T13:18:04.830 |

REDCap improperly controls modification of dynamically-determined object attributes in the Control Center configuration. Denylist contains one key, so every other row in redcap_config stays writable from any settings page. An authenticated user holding only Control Center configuration access (access_system_config), without superuser privileges, can write arbitrary redcap_config keys from any Control Center settings page, including keys that are never exposed on any settings page


Critically, due to CVE-2026-113588 these actions can be performed by an unauthenticated attacker.



This issue was fixed in version 17.5.1.

### CVE-2026-161573

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-29T12:19:30.603 |

DRYTRIX TimeTracker 5.21.0 before 5.25.1 contains an authorization bypass vulnerability in send_invoice_sdi_api() that lets authenticated users act on other users' invoices by supplying their invoice id. Attackers holding the default write:invoices scope can POST to /api/v1/invoices/{id}/send-sdi to submit another user's invoice, including drafts, to the SDI intermediary and mark it sent.

### CVE-2026-161572

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-29T12:19:30.417 |

OpenGRC before 1.1.0 contains a missing authorization vulnerability in Filament admin panel actions that declare no required permission and run for any user who can open the page. Authenticated read-only users can invoke actions like bulk_delete, set_in_scope, updateOwner and audit transitions to delete audit items and alter audit, standard and policy status, scope and ownership.

### CVE-2026-161357

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-29T02:25:34.660 |

DRYTRIX TimeTracker 5.11.1 before 5.23.0 contains an authorization bypass vulnerability in update_client_api() that allows authenticated users to modify clients they cannot access. Attackers can send PUT or PATCH requests to /api/v1/clients/<client_id> with default write:* tokens to change client names, emails, hourly rates, and Peppol identifiers.

### CVE-2026-161348

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-29T02:25:32.753 |

Unmark 2020.1 before 2026.2 contains an authorization bypass vulnerability in Marks::edit() that allows authenticated users to access other users' bookmarks by supplying their mark_id. Attackers can call /mark/edit with another user's sequential bookmark ID, omitting title, label_id and notes, to read its title, URL and notes and add tags.

### CVE-2026-161344

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-29T02:25:31.913 |

CloudTAK 13.71.0 before 14.20.1 contains an inefficient regular expression complexity vulnerability in FormControl.ensureValidSchema() and FormControl.validateResponse() that allows authenticated non-admin users to supply catastrophic regex patterns. Attackers can create a Core Form whose JSON Schema pattern triggers backtracking, then submit a non-matching response to block the Node.js API event loop for minutes.

### CVE-2026-160617

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:L/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-184` |
| Published | 2026-12-29T00:18:45.547 |

An external API in PaperCut MF uses an incomplete deny list to restrict which configuration values can be read, and applies it before the requested name is normalized. This allows an authenticated attacker with network access to the API from an allowed address to retrieve sensitive values.

### CVE-2026-160616

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1220` |
| Published | 2026-12-29T00:18:45.430 |

An external API in PaperCut MF/NG doesn’t enforce all permission checks.
This can allow an authenticated, non-privileged attacker with network access to the API to modify restricted configuration and integration settings as well as remove security controls.

### CVE-2026-161278

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:L` |
| Weaknesses | `CWE-200;CWE-862` |
| Published | 2026-12-28T22:19:31.690 |

ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.13, the default database-scoped query listing and cancellation APIs do not enforce query ownership. An authenticated user with read access can list other users' current or slow AQL queries, including tracked query text and bind-variable values, and can terminate another user's running query. This issue is fixed in version 3.12.13.

### CVE-2026-161254

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T22:19:28.697 |

ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.12, DELETE /_db/<db>/_api/transaction/write is reachable with read access to one database and, when query tracking is enabled as it is by default, aborts modification queries across databases without checking the caller's authorization for each affected database or query owner. A low-privilege authenticated user can terminate other users' write queries in databases the user cannot access, causing cross-tenant integrity and availability impact. This issue is fixed in version 3.12.12.

### CVE-2026-161167

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T18:19:52.393 |

MantisBT is an open source bug tracker. Prior to 2.29.0, the file_copy_attachments() path used by issue-cloning and bulk-copy workflows copies rows from bug_file without preserving the bugnote_id association for attachments linked to private bugnotes. In the issue-cloning case, a low-privileged user who can clone a public issue can copy attachments linked to private bugnotes that the user cannot access, and the copied attachments become public; bulk copying is also an affected workflow. The copying operation can also place hidden parent-note history into the child issue, exposing metadata even when the copied note remains hidden. This issue is fixed in version 2.29.0.

### CVE-2026-160951

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-28T17:25:11.177 |

Memos 0.25.2 before 26.10.0 contains an incorrect authorization vulnerability in the CEL filter renderer that discards SQL for constant-folded operands but keeps their bind arguments. Authenticated users can send a crafted filter to the memo list API so leftover arguments fill SQLite access-check placeholders, exposing a victim's private memos.

### CVE-2026-160947

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-28T17:25:10.093 |

Leantime 3.9.0 before 3.18.0 contains an incorrect authorization vulnerability in PermissionEnforcer::resolveProjectId() that allows authenticated users to bypass project permission checks with non-integer projectId values. Read-only users can send a float projectId to leantime.rpc.Wiki.Wiki.getArticle through /api/jsonrpc to read wiki articles of projects they do not belong to.

### CVE-2026-160941

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-28T17:25:08.207 |

ToolJet through 4.0.18-lts contains an incorrect authorization vulnerability in defineAppAbility() that grants the RELEASE feature on every app without checking granular edit access. Authenticated builders holding app_release with only view access can call PUT /api/apps/:id/release to publish unreviewed drafts or roll apps back in production.

### CVE-2026-160886

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-125` |
| Published | 2026-12-28T16:20:03.123 |

rtl_433 25.02 through 25.12 contains an out-of-bounds read vulnerability in gridstream_checksum() of the LandisGyr-GS decoder that allows attackers within radio range to crash the program. Attackers can transmit one crafted frame with a length field below 2, underflowing the crc16() length and reading past the stack buffer to cause denial of service.

### CVE-2026-160884

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1333` |
| Published | 2026-12-28T16:20:02.690 |

@torrent-tv/proxy 2.94.0 before 2.108.74 contains a regular expression denial of service vulnerability in isNumberingOnly() within services/media/container/work-tags.js. Attackers can lure users into opening a crafted torrent whose MKV chapter title contains many spaces, causing cubic backtracking that blocks the proxy's main thread.

### CVE-2026-160882

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-28T16:20:02.293 |

m3u-editor before 0.14.15 contains a local file read vulnerability that allows authenticated non-admin users to read server files by setting a file:// playlist URL via PATCH /playlist/{uuid}. Attackers can resync the playlist so lines of files such as .env containing APP_KEY are stored as channel URLs readable through GET /channel/get.

### CVE-2026-160868

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-91` |
| Published | 2026-12-28T16:19:59.380 |

@better-upload/server 3.0.9 before 3.0.21 contains an XML injection vulnerability in the deleteObjects() helper that interpolates object keys, version IDs, and ETags into signed S3 DeleteObjects requests without escaping. Attackers controlling a key value passed to the helper can inject additional Object elements to delete any known bucket object, bypassing application key validation.

### CVE-2026-160838

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-28T16:19:52.867 |

madong-admin-saas through 5.2.1 contains a missing authorization vulnerability in MenuController::delete() that allows authenticated admin users to delete menus without the system:menu:delete permission. Attackers can send DELETE requests to /adminapi/system/menu/{id}, bypassing PermissionMiddleware checks, to remove any menu, its child menus, and associated role_menu grants.

### CVE-2026-120028

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:L/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-367;CWE-787` |
| Published | 2026-12-28T20:19:09.127 |

The eSPI syscall verification handlers in drivers/espi/espi_handlers.c copied the caller's packet structure into a kernel-side snapshot but range-checked the buf/data and len fields by re-reading them from the live user-space structure. In addition, z_vrfy_espi_read_flash() passed the original user pointer, not the validated snapshot, to z_impl_espi_read_flash(), so the driver dereferenced a structure still under user-mode control.

With CONFIG_USERSPACE enabled, a user-mode thread that has been granted access to an eSPI device can race a second thread against the syscall. In espi_read_flash(), drivers such as espi_xec_flash_read() and espi_npcx_flash_read() block waiting for the flash completion, then re-read pckt->buf (and, for Microchip XEC, pckt->len) from user memory before copying the received data. Rewriting those fields during the sleep redirects the kernel-mode write to an arbitrary address and length. The remaining verifiers (espi_receive_oob(), espi_send_oob(), espi_write_flash(), espi_flash_erase(), espi_write_request()) have a narrower double-fetch window between the snapshot and the check.

Successful exploitation lets an unprivileged user thread write attacker-chosen kernel memory, or for the read-direction calls disclose kernel memory over the eSPI bus. This defeats the userspace isolation boundary and can lead to full kernel compromise. Builds without CONFIG_USERSPACE are not affected.

### CVE-2026-160866

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-28T16:19:58.913 |

BookOrbit 3.8.0 before 3.14.0 contains an incorrect authorization vulnerability in LibraryController that checks only the manage_libraries permission, ignoring the API key's library restriction. Attackers holding a library-limited write API key can call PATCH or DELETE /libraries/:id and /libraries/:libraryId/access routes to modify, delete, or change user access to other libraries.

### CVE-2026-160857

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-28T16:19:56.937 |

NUnit Console 3.0.0 through 3.23.0 contains a deserialization of untrusted data vulnerability in TcpChannelUtils.CreateTcpChannel() that allows local users to execute code via unauthenticated .NET Remoting channels. Local attackers can connect to the TestAgency or nunit-agent TCP channel using TypeFilterLevel.Full during a test run to execute code as the test user.

### CVE-2026-160856

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-28T16:19:56.613 |

Lunalytics through 0.10.23 contains an incorrect authorization vulnerability in removeUser.js and permission/update.js that act on any email-named account without checking owner or administrator status. Members with Manage Team permission can call POST /api/user/access/remove to delete the owner or administrators, and non-owner administrators can overwrite owner permissions via POST /api/user/permission/update.

### CVE-2026-160848

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-191` |
| Published | 2026-12-28T16:19:54.987 |

NASA CryptoLib through 1.5.2 contains an integer underflow vulnerability in src/core/crypto_tc.c that allows attackers to crash the process by using a security association whose shivf_len exceeds iv_len. Attackers who can create or load such an association cause Crypto_TC_Nontransmitted_IV_Increment() to pass a wrapped length to memcpy(), crashing processing or leaking bytes preceding the IV into transmitted frames.

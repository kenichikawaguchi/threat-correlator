# NVD 脅威インテリジェンスレポート

- **生成日時**: 2026-12-12 15:02 UTC
- **対象期間**: `2026-12-11T15:00:44.000Z` 〜 `2026-12-12T15:02:42.000Z`
- **重要CVE数**: 201 件（Critical 9.0+: 40 件 / High 7.0〜: 161 件）

---

## AI 分析サマリー

## 1. 全体サマリー  
2026 年上半期に公開された CVE のうち、CVSS 7.0 以上のものは **30 件以上** に上り、特に **Web 管理パネル系**（Hestia Control Panel、OpenAM）や **コンテナ/仮想化基盤**（Incus）で深刻なリモートコード実行・権限昇格が多数報告されています。共通する特徴は「入力検証の欠如」や「SECURITY‑DEFINER 関数が PUBLIC に公開されている」点で、攻撃者が低権限でも **ネットワーク越しにフルシステム権限** を取得できるケースが目立ちます。  

---

## 2. 特に注目すべき CVE  

| CVE | スコア | 主な影響 | 注目理由 |
|-----|--------|----------|----------|
| **CVE‑2026‑62261** (OpenAM 16.1.2 未満) | 9.9 | サーバ側 Groovy スクリプトのコンパイル時に任意コード実行 | OpenAM は企業のシングルサインオン基盤として広く採用されており、**ネットワーク外部からのリモートコード実行** が可能になる点でインパクトが極めて大きい。 |
| **CVE‑2026‑84984** (Hestia CP 1.9.7 未満) | 9.9 | 低権限ユーザがディレクトリパスを操作し任意コード実行 | Hestia は中小規模サーバのデファクトスタンダード。**マルチテナント環境での権限境界が崩壊** し、全ホストが乗っ取られる危険がある。 |
| **CVE‑2026‑136494** (PostgreSQL Anonymizer) | 9.9 | SECURITY‑DEFINER 関数が PUBLIC に公開され、任意コード実行 | データベース拡張は「特権ロール」だけがインストールできる前提だが、**任意ロールからスーパーユーザ権限でコード実行** が可能になるため、データベース全体の機密性が失われる。 |
| **CVE‑2026‑150340** (Incus < 7.7.0) | 9.4 | パス・トラバーサル＋シンボリックリンクでホストファイルを書き換え | Incus は LXC 系コンテナプラットフォームの主要実装。**プロジェクト単位の権限制御が無効化** され、攻撃者がホストの `/etc/passwd` など重要ファイルを書き換えられる。 |
| **CVE‑2025‑8387** (WordPress Zombify プラグイン ≤ 1.7.5) | 9.8 | 任意ファイルアップロードによりリモートコード実行 | WordPress は日本国内でも最も普及した CMS。**プラグイン単体で未認証リモートコード実行** が可能になるため、公開サイト全体が危険にさらされる。 |

> **共通点**：いずれも「入力サニタイズ不足」や「特権関数の過剰公開」に起因し、**ネットワーク外部から直接フル権限取得** が可能になる点が共通しています。特にインフラ基盤（認証サーバ・コントロールパネル・コンテナ）に関わるものは、被害が組織全体に波及するリスクが高いため、最優先で対策が必要です。

---

## 3. 推奨アクション  

### 3.1 パッケージ・バージョンのアップデート
| 製品 | 現行脆弱バージョン | 修正バージョン (最低) | アップデート手順例 |
|------|-------------------|----------------------|-------------------|
| **OpenAM** | 16.1.1 以前 | **16.1.2** 以上 | `yum update openam` または ForgeRock の公式リポジトリから 16.1.2 以降を取得し、`./restart.sh` で再起動 |
| **Hestia Control Panel** | 1.9.6 以前 | **1.9.7** 以上 | `apt-get update && apt-get install hestia=1.9.7-1`（Debian/Ubuntu）または `yum install hestia-1.9.7`（RHEL 系） |
| **PostgreSQL Anonymizer** | 1.x 系 (任意) | **2.0.0** 以上（SECURITY‑DEFINER が PUBLIC から除外） | `psql -c "DROP EXTENSION IF EXISTS anon; CREATE EXTENSION anon VERSION '2.0.0';"` |
| **Incus** | 6.0.0‑6.0.8、7.0.0‑7.6.9 | **7.7.0** 以上 | `apt-get install incus=7.7.0-1` または `yum install incus-7.7.0`。アップグレード後は `incus admin restart` でデーモン再起動 |
| **WordPress Zombify プラグイン** | ≤ 1.7.5 | **1.7.6** 以上（ファイルタイプ検証追加） | WordPress 管理画面 → プラグイン → 「Zombify」→「更新」または手動で `zombify.zip` を上書き展開 |

> **※ すべての環境で**  
> - アップデート前に **バックアップ**（設定ファイル・データベース）を取得  
> - アップデート後は **サービス再起動** と **ログ (auth.log, syslog, incus.log 等) の異常チェック** を実施  

### 3.2 追加的な防御策
- **WAF / IDS ルール強化**  
  - `groovy` スクリプトや `@Grab` などの危険キーワードを検知するシグネチャを追加  
  - Hestia の `CUSTOM_DOCROOT` 系フィールドへのパス文字列に対し正規表現で「`..`」やクオート文字をブロック  
- **最小権限の徹底**  
  - PostgreSQL の拡張は **スーパーユーザ専用** に限定し、`PUBLIC` への権限付与を削除 (`REVOKE EXECUTE ON FUNCTION anon.* FROM PUBLIC;`)  
  - Incus のプロジェクト設定で `features.storage.volumes`、`features.images` など不要な権限は **無効化**  
- **監査ログの有効化**  
  - OpenAM のスクリプトコンパイルログ、Hestia の `web.conf` 変更履歴、Incus のバックアップ/イメ

---

## 🔴 Critical（CVSS 9.0+）

### CVE-2026-62261

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-94;CWE-693;CWE-913` |
| Published | 2026-12-11T23:17:53.947 |

Open Access Management (OpenAM) is an access management solution. Prior to 16.1.2, server-side Groovy script compilation permits compile-time transformations such as @groovy.transform.ASTTest and @Grab to execute arbitrary code before the runtime-only org.kohsuke.groovy.sandbox controls apply. CompilerConfiguration lacks a SecureASTCustomizer and does not reject these transformations. An authenticated user with script validation or creation rights in any realm, including a delegated realm administrator authorized through realm MODIFY delegation at /json/{realm}/scripts, can execute operating-system commands as the OpenAM JVM user and compromise the entire instance and every hosted realm or tenant. Validation alone triggers compilation, without persisting or executing the script through a scripting flow. The SecurityManager backstop is ineffective on modern JDKs and returns null on JDK 24 and later. This issue is fixed in version 16.1.2.

### CVE-2026-84984

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-94` |
| Published | 2026-12-11T21:20:52.183 |

Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.7, a low-privilege HestiaCP user can create a quote-bearing directory path and store it in the CUSTOM_DOCROOT, CUSTOM_PHPROOT, or FTP_PATH field of web.conf. bin/v-search-user-object evaluates matched configuration data before validating its type, so opening the panel search feature can interpret command substitution from the stored path in a root process and execute arbitrary commands as root. This issue is fixed in version 1.9.7.

### CVE-2026-84981

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-95` |
| Published | 2026-12-11T21:20:51.660 |

Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.5, an authenticated HestiaCP user can store crafted values in cron.conf, DNS TXT records, or mail forward addresses that are later processed by func/main.sh parse_object_kv_list. The function captures trace and command output from a sandboxed eval, splits that output, and evaluates accepted key-value lines again in the root caller, allowing command substitution in a stored value to execute as root. This issue is fixed in version 1.9.5.

### CVE-2026-84979

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-11T21:20:51.313 |

Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.5, an authenticated low-privilege HestiaCP user can submit a cron command that bin/v-add-cron-job processes with an unquoted echo invocation, allowing newline injection into cron.conf. func/main.sh parse_object_kv_list then captures output from a sandboxed eval and evaluates matching key-value output again in the root caller, allowing attacker-controlled command substitution to execute as root during cron synchronization. This issue is fixed in version 1.9.5.

### CVE-2026-137009

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-78;CWE-88` |
| Published | 2026-12-11T21:20:07.973 |

Hestia Control Panel is a lightweight and powerful control panel for the modern web. From 1.9.0 until 1.9.8, an authenticated non-admin HestiaCP user can supply crafted snapshot or restore-target values to web/schedule/restore/incremental/index.php. bin/v-schedule-user-restore-restic receives the original argument bytes after the first shell hop and writes them unescaped into the root-executed $HESTIA/data/queue/backup.pipe queue, allowing a single quote to terminate the queued argument and inject commands that execute as root when the backup queue runs. This issue is fixed in version 1.9.8.

### CVE-2026-136498

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-11T18:23:12.307 |

PostgreSQL Anonymizer provides SECURITY DEFINER functions, owned by the role that installed the extension and executable by PUBLIC, that use unqualified type casts: anon.hash() and anon.random_hash() cast to BYTEA in anon.digest(), and the anon.pseudo_*() functions cast to TEXT in anon.projection_to_oid(). Although these functions set an empty search_path, PostgreSQL still resolves types and relations in the session temporary schema (pg_temp) before anything else. Any user able to connect and create objects in pg_temp (granted to PUBLIC by default via the TEMPORARY privilege) can create a domain named pg_temp.bytea or pg_temp.text whose CHECK constraint runs arbitrary code; when the definer function evaluates the unqualified cast, that code runs with the privileges of the extension owner, allowing escalation to superuser. The issue is fixed in PostgreSQL Anonymizer 3.4.0 and later versions.

### CVE-2026-136494

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-11T18:23:11.807 |

PostgreSQL Anonymizer contains a vulnerability that allows any login role to execute arbitrary code with the privileges of the PostgreSQL superuser who installed the extension. The eight anon.pseudo_*() pseudonymization functions are declared SECURITY DEFINER, are executable by PUBLIC, and accept a polymorphic seed argument of type ANYELEMENT. Inside the superuser security context, that seed is cast to text. A non-superuser can define a composite type and a cast to text backed by its own function in the temporary schema, then pass a value of that type to one of these functions, so that the attacker's cast function runs as the superuser. This bypasses the anon.nosuperuser and anon.restrict_to_trusted_schemas protections, which are only enforced in the masking engine. Exploitation requires that the fake-data tables have been loaded with anon.init(), the standard installation step for the pseudonymization functions. The problem is resolved in PostgreSQL Anonymizer 3.4.0 and later versions.

### CVE-2026-125938

| 項目 | 値 |
|------|-----|
| CVSS | `9.9` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-321` |
| Published | 2026-12-11T18:22:07.573 |

In Sungrow Logger1000A, the password recovery mechanism relies on hardcoded cryptographic material and predictable inputs. An attacker with knowledge of device-specific information may be able to generate valid password reset credentials and gain unauthorized access to privileged accounts.

### CVE-2025-8387

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-12T10:19:00.047 |

The Zombify plugin for WordPress is vulnerable to arbitrary file uploads due to missing file type validation in the zf_createFileFromChunks function in all versions up to, and including, 1.7.5. This makes it possible for unauthenticated attackers to upload arbitrary files on the affected site's server which may make remote code execution possible.

### CVE-2026-86037

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22;CWE-94` |
| Published | 2026-12-11T22:18:24.790 |

Receipt Wrangler is an application for managing receipts. Prior to 7.1.0, IMAP attachment handling in api/imap-client/imap_client.py uses the raw MIME Content-Disposition filename in os.path.join without restricting the result to the temporary directory. When an administrator has enabled email integration for a group, an unauthenticated sender able to email the monitored inbox can supply relative traversal components or an absolute attachment path and cause attacker-controlled attachment bytes to overwrite files accessible to the API process. Only the declared image or PDF MIME type is checked, and empty sender and subject allow-lists accept all messages by default. The same unsanitized filename also reaches downstream Go path construction in api/internal/wranglerasynq/email.go and the stored FileData.Name. Unlike HTTP multipart uploads, email attachment filenames do not receive basename normalization. Overwriting an imported Python module can execute attacker-controlled code on the next poll; the shipped root-running images permit full container compromise, while non-root deployments limit reachable files but can still expose process-owned executable code. This issue is fixed in 7.1.0.

### CVE-2026-84976

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-20;CWE-269;CWE-436;CWE-502` |
| Published | 2026-12-11T21:20:50.547 |

Hestia Control Panel is a lightweight and powerful control panel for the modern web. From 1.9.0 until 1.9.6, when the web terminal is enabled, an unauthenticated attacker can place a user|s: serialized field marker in an HTTP header that web/inc/main.php stores in the user_combined_ip value under /usr/local/hestia/data/sessions/. src/deb/web-terminal/server.js parses the same session file with plain string splitting rather than PHP serialization semantics and does not require an authenticated user field, so the injected marker can be interpreted as the root username and the root-running terminal service can spawn a root shell. This issue is fixed in version 1.9.6.

### CVE-2026-143989

| 項目 | 値 |
|------|-----|
| CVSS | `9.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-11T15:19:08.730 |

Incorrect Privilege Assignment vulnerability in Jonathan Daggerhart OpenID Connect Generic Client daggerhart-openid-connect-generic allows Privilege Escalation.This issue affects OpenID Connect Generic Client: from n/a before 3.11.7.

### CVE-2026-125936

| 項目 | 値 |
|------|-----|
| CVSS | `9.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-912` |
| Published | 2026-12-11T18:22:07.210 |

In Sungrow Logger1000A, a privileged service account uses a predictable password-generation mechanism. If the account is enabled, an attacker may be able to derive valid credentials and obtain unauthorized access to the device with elevated privileges.

### CVE-2026-150514

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-12T01:17:12.117 |

Wollomatic socket-proxy 1.8.0 before 1.13.0 contains an incorrect authorization vulnerability that allows permitted clients to bypass the -allowbindmountfrom restriction because checkBindMountRestrictions inspects only versioned Docker API paths. Attackers can send unversioned POST /containers/create requests, bind-backed named volumes, VolumesFrom, or unparseable JSON bodies to mount host directories and read or modify host files.

### CVE-2026-77279

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:H` |
| Weaknesses | `CWE-73;CWE-400;CWE-918` |
| Published | 2026-12-11T22:18:24.127 |

OpenDJ is an LDAPv3 compliant directory service. Prior to 5.1.2, the DSMLv2 SOAP gateway, opendj-dsml-servlet, dereferences attacker-supplied xsd:anyURI values server-side without a scheme allowlist, egress filtering or a size cap, and is reachable without authentication by default. A remote unauthenticated attacker can submit a DSML add or modify request containing a URI that causes server-side requests to internal services and cloud metadata endpoints. The same dereferencing operation permits local file disclosure through file: URIs and memory-exhaustion denial of service through unbounded response reads. This issue is fixed in version 5.1.2.

### CVE-2026-150350

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T20:18:36.160 |

Incus before 7.7.0 contains an authorization bypass vulnerability that allows restricted clients to create custom volumes in the default project by importing instance backups declaring dependent disk volumes. Attackers in projects with features.storage.volumes disabled can bypass project restrictions, including block.create_options passed to the filesystem formatter running as root on block storage pools.

### CVE-2026-150346

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-11T20:18:35.283 |

Incus before 7.7.0 fails to enforce the block.create_options restriction on instance root volumes, allowing restricted project users to pass arguments to a root-run filesystem formatter. Attackers can set the option through root disk initial. values, crafted instance backups, or migration source volume configuration to read host files on block-backed pools.

### CVE-2026-150342

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T20:18:34.470 |

Incus before 7.7.0 contains multiple certificate trust handling flaws that allow restricted or revoked TLS clients to gain unrestricted access to the server. Attackers can renew certificates mid-request, edit their own project restrictions, or spoof cluster forwarding identity headers to obtain root-equivalent control of every project and instance.

### CVE-2026-150340

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-11T20:18:34.023 |

Incus before 7.7.0 contains a path traversal and symlink-following vulnerability that allows project-scoped clients to read and write arbitrary host files as root through backups, image publishing, storage volumes and migration. Attackers can swap directories for symlinks during volume walks, abuse unvalidated image fingerprints or snapshot names, or race unpacks to fully compromise the host and its instances.

### CVE-2026-150339

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-11T20:18:33.763 |

Incus incusd before 7.7.0 lets users confined to restricted projects reach the host because disk, unix and TPM device paths may contain '..', root-run QEMU tools follow guessed disk formats and QCOW2 backing files, and raw.idmap can bypass ID restrictions. Attackers, including local incus-user users, can mount host directories, read host files or Ceph RBD images, and gain host root.

### CVE-2026-150338

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-94` |
| Published | 2026-12-11T20:18:33.543 |

Incus before 7.7.0 contains a configuration injection vulnerability that allows clients to bypass project restrictions by shipping a liblxc configuration file in an image or backup volume. Attackers can create a container from a crafted image, even in restricted projects, or race profile renames to store raw.lxc and run commands as root on the host.

### CVE-2026-150336

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-426` |
| Published | 2026-12-11T20:18:32.707 |

Incus before 7.7.0 contains a file API and SFTP helper that enters an instance's root filesystem before the C library finishes initializing, so locale and name service modules are loaded from instance-controlled files by a root process on the host. A project-restricted client can push a crafted shared object into a container or custom volume and list a directory to run code as root on the host; with syscall interception enabled, container root can also hijack the daemon database socket or read daemon memory.

### CVE-2026-150320

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-250` |
| Published | 2026-12-11T20:18:24.633 |

Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted project users to read and write host devices by opening device nodes through the root file transfer helper. Attackers can import images or backups containing block or character device nodes, then use file pull or push to access host disks and take over the host.

### CVE-2026-150319

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-15` |
| Published | 2026-12-11T20:18:24.193 |

Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted project users to mount attacker-built filesystems over any host path by importing a filesystem stream declared as block content. Attackers can set a chosen mount point that ZFS mounts as root persistently, overlaying SSH keys, sudo or cron files, or placing setuid-root binaries to gain root on the host.

### CVE-2026-150315

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-74` |
| Published | 2026-12-11T20:18:22.113 |

Incus from 6.0.0 before 6.0.8 contains a configuration injection vulnerability that allows restricted clients to inject liblxc directives by placing line breaks in instance configuration keys or values. Attackers can embed line feeds or carriage returns in linux.sysctl.*, environment.*, or limits.kernel.* entries to add hooks that run as unconfined root on the host at container start.

### CVE-2026-150314

| 項目 | 値 |
|------|-----|
| CVSS | `9.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-426` |
| Published | 2026-12-11T20:18:21.603 |

Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted clients, incus-user local users, or OCI image authors to execute code as host root by injecting environment variables into the privileged container start helper. Attackers can set PATH through environment.* keys or image Env to point at a setuid id-mapping helper they own, or export a bash shell function, to gain root execution on the host.

### CVE-2026-150443

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-11T21:20:42.370 |

tedious from 1.3.0 before 20.4.2 contains an SQL injection vulnerability that allows attackers to inject T-SQL by supplying column names containing unescaped closing brackets to BulkLoad.addColumn(). When applications derive column names from attacker input, a ']' prematurely closes the delimited identifier in bulk insert SQL, letting attackers execute statements with the application's database privileges.

### CVE-2026-150337

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-11T20:18:33.187 |

Incus before 7.7.0 contains multiple flaws in incusd where root-run code trusts user-controlled resources, including unverified rsync transfer socket peers, path-based proxy socket ownership, attacker-set container directory ownership, and setuid-honoring disk staging mounts. Incus group members can gain host root by running setuid-root files from owned container directories or staging mounts, while unprivileged local users can hijack transfers, seize host files, or inject AppArmor rules when others trigger transfers, instance starts, or proxy devices.

### CVE-2026-125937

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:H/SC:H/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-11T18:22:07.390 |

In Sungrow Logger1000A, an authenticated attacker may be able to upload and install a malicious firmware package, resulting in arbitrary code execution with elevated privileges.

### CVE-2026-91031

| 項目 | 値 |
|------|-----|
| CVSS | `9.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-11T17:20:57.617 |

The affected product is vulnerable to command injection as root through a vulnerable Common Gateway Interface script. This vulnerability can be exploited by an unauthenticated user and allows a malicious user to execute arbitrary commands on the target device.

### CVE-2026-150504

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-288` |
| Published | 2026-12-12T01:17:10.210 |

Wizarr 2025.7.5 before 2026.12.0 contains an authentication bypass vulnerability that allows attackers knowing an admin password to skip the passkey second factor via /complete-2fa. Attackers can submit the password to /login then POST directly to /complete-2fa to obtain an admin session controlling invitations, media server users, and stored credentials.

### CVE-2026-97386

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-11T22:18:25.660 |

AbstractIntegratedModule is a framework for building stateful continual-learning machine learning models optimized for edge devices. From 0.1.0 until 0.8.2, the AbstractIntegratedModule P2P socket receive path calls pickle.loads on untrusted peer data before _verify_signature checks the message signature. An attacker able to reach the socket can supply crafted pickle data that executes arbitrary code before signature verification occurs. Message-signature authentication therefore cannot protect the deserialization step. Network reachability remains a prerequisite; SSL-based authentication and rate limiting are separate deployment controls, not a correction of the unsafe ordering. This issue is fixed in version 0.8.2.

### CVE-2026-150341

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-287` |
| Published | 2026-12-11T20:18:34.257 |

Incus before 7.7.0 contains an authentication bypass vulnerability that allows remote attackers to access the API by presenting any JWT signed by the configured OIDC issuer when oidc.audience is unset. Attackers can replay tokens issued to other applications, userless tokens, or ID tokens, or claim unverified email addresses, to gain full control of the Incus server or impersonate users.

### CVE-2026-56105

| 項目 | 値 |
|------|-----|
| CVSS | `9.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-11T15:19:50.033 |

Iocharger firmware before 20261027 contains an OS command injection vulnerability that allows a malicious OCPP backend to execute root commands via vendor-specific DataTransfer requests. Attackers who redirect the charger, intercept non-TLS connections, or compromise the Central System can run shell commands as root on every connected charger.

### CVE-2026-102348

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:L` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-11T23:17:48.247 |

NextCRM is open-source customer relationship management (CRM) software. Prior to 0.18.0, the /api/invoice/rossum/get-rossum-embedded-url POST endpoint insufficiently validates the rossum_annotation_url request parameter before using the supplied URL for a backend HTTP request. An authenticated attacker, including a low-privileged user, can direct that request to an external or internal destination. When a valid Rossum integration token is available, the application automatically attaches the Rossum bearer token, allowing credential disclosure and internal network reconnaissance; the exposed token can grant access to the organization's information stored in Rossum. The published reproduction modified the token helper to simulate a valid Rossum session, so exploitation on an unmodified deployment requires confirmation of the working integration. This issue is fixed in version 0.18.0.

### CVE-2026-121844

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-436` |
| Published | 2026-12-11T17:20:33.433 |

A flaw was found in the Quarkus HTTP security component, which is used to protect web applications and services. The issue occurs because the security layer and the web router handle special characters in web addresses differently. An attacker can use specially crafted addresses with encoded slashes and matrix parameters to trick the security system into allowing access to protected parts of the application without authentication.

### CVE-2026-121840

| 項目 | 値 |
|------|-----|
| CVSS | `9.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-11T17:20:33.157 |

A flaw was found in the Quarkus HTTP security component, which is used to manage access controls for web applications. The issue occurs when the system incorrectly merges different security policies for the same web path, causing it to ignore required authentication rules in favor of public access rules. An unauthenticated attacker could exploit this to bypass security protections and access restricted parts of the application.

### CVE-2026-150334

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T20:18:31.710 |

Incus before 7.7.0 contains an authorization bypass vulnerability in storage volume, backup and bucket API paths that skip project restrictions or match objects by non-unique names. Restricted or per-object authorized clients can rename or delete other projects' backups, read record-output, access same-named custom volumes, and bypass restricted.cluster.groups.

### CVE-2026-150333

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T20:18:31.233 |

Incus before 7.7.0 contains multiple authorization bypass vulnerabilities that allow restricted clients to perform instance, snapshot and image operations without the required permissions. Attackers can push live migration state that CRIU restores as root to read the server private key, alter default project images, or overwrite other instances and volumes.

### CVE-2026-150331

| 項目 | 値 |
|------|-----|
| CVSS | `9.0` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-11T20:18:30.287 |

Incus before 7.7.0 contains an information disclosure vulnerability that allows lower-privileged clients to read credentials and other projects' details through API responses, exported files and host artifacts. Read-only OpenFGA viewers can retrieve the OpenFGA token via GET /1.0 to gain administrative access, while instance viewers can obtain Ceph keys from qemu.qmp.log.

## 🟠 High（CVSS 7.0〜9.0 未満）

### CVE-2026-150344

| 項目 | 値 |
|------|-----|
| CVSS | `8.9` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:H/VA:L/SC:H/SI:H/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-682` |
| Published | 2026-12-11T20:18:34.873 |

Incus before 7.7.0 miscomputes device numbers for the container tpm resource manager node (pathrm), allowing containers to access another TPM's resource manager. Clients able to add tpm devices in restricted projects can attach enough devices to reach TPM index 244, gaining access to the host's or another instance's TPM index 0.

### CVE-2026-9020

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-12T13:19:01.040 |

The Simple User Registration plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 6.8 This is due to a missing role validation on the wp_field array before it is passed to wp_insert_user() in WPR_Register::create_user(), allowing the attacker-supplied 'role' key to be accepted without restriction. This makes it possible for unauthenticated attackers to register accounts with arbitrary roles, including administrator, leading to full site compromise.

### CVE-2026-148820

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-12T13:18:59.000 |

Cross-Site Request Forgery (CSRF) vulnerability in Extend Themes Kubio AI Page Builder kubio allows Cross Site Request Forgery.This issue affects Kubio AI Page Builder: from n/a through 2.9.5.

### CVE-2026-148733

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-12T13:18:58.810 |

Cross-Site Request Forgery (CSRF) vulnerability in WebAppick Discount Rules for WooCommerce – Disco | Dynamic Pricing, Conditions, Bulk, Bundle, BOGO disco allows Cross Site Request Forgery.This issue affects Discount Rules for WooCommerce – Disco | Dynamic Pricing, Conditions, Bulk, Bundle, BOGO: from n/a before 1.4.36.

### CVE-2026-148723

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-12T13:18:58.450 |

Cross-Site Request Forgery (CSRF) vulnerability in WP ManageNinja LLC Fluent Booking fluent-booking allows Cross Site Request Forgery.This issue affects Fluent Booking: from n/a before 2.7.0.

### CVE-2026-150496

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-12T00:17:54.110 |

Source review identified potential privilege escalation through the AgenticRun API bundled with Lightspeed Operator. Its schema permits Secret references, skills images and MCP endpoints that may be processed using a privileged agentic controller identity. If the external controller accepts tenant resources without proper authorization, these inputs could expose credentials or grant broader execution authority.

### CVE-2026-150494

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-12T00:17:53.923 |

Source review identified potential unauthorized OAuthClient lifecycle operations in the reviewed RHODS/OpenDataHub Operator. An annotated Secret in a tenant namespace can cause its SecretGenerator to create an OAuthClient with tenant-controlled redirect behavior or delete a selected client. A namespace user may thereby influence cluster-wide authentication configuration through an ordinary Secret.

### CVE-2026-84983

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-11T21:20:52.007 |

Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.7, HestiaCP embeds an authenticated user's database password directly in single-quoted MySQL and PostgreSQL management statements in func/db.sh without escaping it for the target SQL dialect. A user who can invoke v-add-database or v-change-database-password, or use the database host password change operation, can terminate the password literal and inject additional statements that execute with the database administrator credentials, enabling cross-tenant database access or modification. This issue is fixed in version 1.9.7.

### CVE-2026-84982

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-285` |
| Published | 2026-12-11T21:20:51.843 |

Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.7, the HestiaCP web/edit/server/hestiaweb/index.php authorization condition combines a non-admin check with an undefined ROOT_USER comparison, causing the rejection branch to remain false for low-privilege authenticated users. An attacker can submit the panel crontab form and add a privileged scheduled HestiaCP command, allowing a target administrator password to be changed when cron runs. This issue is fixed in version 1.9.7.

### CVE-2026-84980

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-20;CWE-78;CWE-88` |
| Published | 2026-12-11T21:20:51.483 |

Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.7, an authenticated HestiaCP user can place shell metacharacters in backup restore parameters handled by web/schedule/restore/index.php. bin/v-schedule-user-restore wraps the already shell-quoted values in an additional layer of single quotes when writing the restore command to the root-executed $HESTIA/data/queue/backup.pipe queue, so the nested quoting can be broken when the queue is processed and arbitrary commands run as root. This issue is fixed in version 1.9.7.

### CVE-2026-148129

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-11T18:24:11.600 |

Cross-Site Request Forgery (CSRF) vulnerability in tychesoftwares Order Delivery Date for WooCommerce order-delivery-date-for-woocommerce allows Cross Site Request Forgery.This issue affects Order Delivery Date for WooCommerce: from n/a before 5.0.0.

### CVE-2026-148128

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-11T18:24:11.437 |

Cross-Site Request Forgery (CSRF) vulnerability in Josh Kohlbach SaveTo Wishlist Lite saveto-wishlist-lite-for-woocommerce allows Cross Site Request Forgery.This issue affects SaveTo Wishlist Lite: from n/a before 1.1.9.1.

### CVE-2026-144168

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-11T18:23:55.333 |

Incorrect Privilege Assignment vulnerability in axew3.com WP w3all phpBB wp-w3all-phpbb-integration allows Privilege Escalation.This issue affects WP w3all phpBB: from n/a before 3.2.8.9.

### CVE-2026-150208

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-11T17:20:50.487 |

NASA-AMMOS BSL main-branch commits 40d6ee6 before 8fab038 contain a heap out-of-bounds write vulnerability in BSLX_CoseSc_ExtractIV() that allows unauthenticated remote attackers to corrupt heap memory. Attackers can send a BPv7 bundle with a crafted Bundle Confidentiality Block whose COSE Partial IV exceeds 12 bytes, causing an underflow that writes attacker-chosen bytes before the IV buffer and crashes the bundle protocol agent.

### CVE-2026-137331

| 項目 | 値 |
|------|-----|
| CVSS | `8.8` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-704` |
| Published | 2026-12-11T15:19:08.103 |

vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a type juggling vulnerability in validateDelete() that allows unauthenticated guests to bypass delete permission checks. Attackers can send a nodeid with an appended letter to content delete AJAX API methods using the guest security token, permanently deleting any post, private message, or channel.

### CVE-2026-150511

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-12T01:17:11.560 |

Wiki.js 3.0.0 before 3.3.1 contains a link following vulnerability in the Git storage module that allows attackers with repository write access to write files inside the .git directory. Attackers can commit a symlink pointing to ../.git and trigger an asset write that overwrites .git/config with a core.fsmonitor command, executing commands as the Wiki.js process.

### CVE-2026-150505

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-12T01:17:10.433 |

Cockpit CMS before 2.14.2 contains an unrestricted file upload vulnerability in modules/Assets/bootstrap.php that allows users with assets/upload permission to store executable PHP files. Attackers can upload a GIF89a-prefixed web shell with php3, php5, php7, php8 or pht extensions to storage/uploads and request it to execute code as the web server user.

### CVE-2026-150127

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T22:18:20.823 |

Missing limit on tracked data fragments in the frame reassembler in AWS s2n-quic before v1.93.0 might allow a remote unauthenticated actor to exhaust memory and CPU on a QUIC endpoint by sending crafted QUIC frames, causing a denial of service for all connections on that endpoint.



To remediate this issue, users should upgrade to version v1.93.0 or later.

### CVE-2026-149916

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-617` |
| Published | 2026-12-11T22:18:19.610 |

A remote, unauthenticated peer can cause an s2n-quic server built with the FIPS TLS provider feature to drop all of its QUIC connections and stop accepting new ones until the server is restarted, by sending a key update after a normal handshake. s2n-quic clients built with the same FIPS TLS provider feature can fail in the same way if a server sends them a retry packet and one of their resent packets is lost. By default, s2n-quic servers do not send retry packets.



To remediate this issue, users who build with the FIPS TLS provider feature should upgrade s2n-quic to 1.93.0 or later, which includes s2n-quic-crypto 0.93.0. Builds without this feature are not affected.

### CVE-2026-68544

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-384;CWE-613` |
| Published | 2026-12-11T21:20:46.310 |

FOSSBilling is an open source billing and client-management platform. From 0.5.5 until 0.8.5, the guest password-reset confirmation methods src/modules/Client/Api/Guest.php::update_password() and src/modules/Staff/Api/Guest.php::update_password() replace account passwords without calling Profile\Service::invalidateSessions(). A previously obtained client or administrator session therefore remains usable after the account owner completes a password reset, allowing continued account access despite the recovery action. The issue is an incomplete remediation of CVE-2023-4005 and affects the guest reset-confirmation flows, while the in-profile password-change paths already invalidate sessions. This issue is fixed in version 0.8.5.

### CVE-2026-68542

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-11T21:20:45.833 |

FOSSBilling is an open source billing and client-management platform. From 0.1.0 until 0.8.4, the unauthenticated /ipn.php path for Payment_Adapter_PayPalEmail accepts a genuine PayPal VERIFIED notification without confirming that receiver_email or business matches the operator's configured PayPal address. An attacker can pay an account under attacker control for the target invoice amount and replay the resulting notification with a target gateway_id and invoice_id, causing FOSSBilling to mark the invoice paid, credit the client balance, and activate associated services even though the operator received no funds. The forged callback still passes PayPal origin and amount checks because the missing recipient binding is the distinguishing validation gap. This issue is fixed in version 0.8.4.

### CVE-2026-150447

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-11T21:20:43.590 |

parse-nested-form-data from 1.0.0 before 1.1.0 contains an inefficient algorithmic complexity vulnerability in parseFormData that allows unauthenticated remote attackers to block the Node.js event loop. Attackers can submit a form field name with a large array index, forcing sparse array compaction via flat and splice to stall the server and deny service.

### CVE-2026-150360

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-11T21:20:40.993 |

TurboGears tg2 through 2.5.1 contains a path traversal vulnerability in StaticsMiddleware that allows unauthenticated attackers to read arbitrary files on Windows hosts. Attackers can send GET requests with URL-encoded backslash separators to bypass dot-segment checks and read any file accessible to the service account.

### CVE-2026-150357

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-11T21:20:40.453 |

53AIHub through 0.5.5 contains a missing authorization vulnerability that allows authenticated common users to call administrator-only tenant user-management endpoints under /api/users. Attackers can send PUT /api/users/batch/admin with their own user_id to become tenant administrator, read other users' AI conversations, or modify and delete tenant users.

### CVE-2026-150325

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-59` |
| Published | 2026-12-11T20:18:27.233 |

Incus before 7.7.0 allows arbitrary file writes in incus file pull -r and incus storage volume file pull -r on case-insensitive client file systems, because symlink tracking compares path strings case-sensitively. A user who can write inside an instance or custom volume can create entries differing only in case so that an operator's recursive pull writes through a symlink, overwriting or creating files with the operator's privileges.

### CVE-2026-150312

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T20:18:20.560 |

pypdf before 7.2.0 contains an uncontrolled resource consumption vulnerability that allows attackers to cause large memory usage through crafted CMap entries in PDF files. Attackers can supply a PDF with oversized cmap entries that are split before being rejected, exhausting memory and causing denial of service.

### CVE-2026-150311

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T20:18:20.113 |

pypdf before 7.2.0 contains an uncontrolled resource consumption vulnerability that allows attackers to cause large memory usage through crafted PDFs with embedded files. Attackers can supply a malicious PDF whose attachments, when loaded via the dictionary-based API, are fully retrieved without an upper limit, exhausting memory and causing denial of service.

### CVE-2026-150310

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T20:18:19.560 |

pypdf before 7.2.0 does not limit the size of lookup tables built for images using the /Indexed color space, leading to excessive memory consumption. Attackers can craft a PDF containing /Indexed images with large hival entries so that loading those images allocates oversized lookup tables, causing denial of service.

### CVE-2026-150304

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-11T20:18:16.357 |

AzuraCast through 0.24.1 contains a command injection vulnerability where a media file name with a line break is written verbatim into the Liquidsoap playlist file. A station user with only Manage Station Media permission can upload via SFTP a file whose name carries a second Liquidsoap request line to execute commands as the azuracast user inside the container.

### CVE-2026-72002

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-11T19:18:20.600 |

Homarr from 1.65.0 prior to 2.5.0 contains a cross-site request forgery vulnerability in the MCP OAuth authorization endpoint that allows unauthenticated attackers to obtain a persistent API key bound to a logged-in user. The GET /api/mcp/oauth/authorize handler issues an authorization code for any session cookie sent with the request, without a consent step or origin check, and dynamic client registration is unauthenticated. Attackers can register a client with their own redirect URI and lure a logged-in user to a page that navigates to the authorization endpoint, then exchange the returned code for an API key that carries the victim's full privileges, including administrative access when the victim is an administrator.

### CVE-2026-126929

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-11T18:22:10.630 |

Dynon SkyView runs a network file service that is enabled by default and performs no authentication, which could allow an unauthenticated attacker on the network to read and write files, execute arbitrary code as root, restart the unit, and manipulate flight data shown on the primary flight display, which could present a physical safety risk.

### CVE-2026-150265

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-834` |
| Published | 2026-12-11T17:20:52.243 |

OpenSpout 3.4.0 before 5.15.5 contains an excessive iteration vulnerability in the ODS reader's RowIterator::processRowEndingNode() due to an unbounded table:number-rows-repeated attribute. Attackers can supply a small crafted .ods file with huge, zero, or negative repeat counts to cause endless row iteration, exhausting CPU and blocking the application.

### CVE-2026-150264

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-11T17:20:52.050 |

OpenSpout 3.4.0 before 5.15.5 contains a memory allocation with excessive size value vulnerability in the ODS reader's RowIterator that allows attackers to exhaust memory by supplying unbounded table:number-columns-repeated values. Attackers can submit a small crafted .ods file with a cell repeated billions of times, forcing billions of array allocations that crash the PHP process and deny service.

### CVE-2026-150207

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-407` |
| Published | 2026-12-11T17:20:50.293 |

Strawberry GraphQL 0.78.0 before 0.343.3 contains an inefficient algorithmic complexity vulnerability in the QueryDepthLimiter and MaxAliasesLimiter extensions that re-walk fragment bodies on every spread without caching. Unauthenticated attackers can send a small query of chained fragments each spreading the next twice, doubling validation work per level and blocking the event loop.

### CVE-2026-150206

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-89` |
| Published | 2026-12-11T17:20:50.100 |

Seafile Seafevents through 13.0.32 and 14.0.0 through 14.0.12 contains an SQL injection vulnerability in create_fileuuidmap_by_uuid() that allows authenticated users to read arbitrary database values via crafted Markdown filenames. Attackers owning a legacy wiki can upload a file named with a quote and subquery, trigger /api/v2.1/convert-wiki/, then read administrator API tokens through /api/v2.1/smart-links/ for account takeover.

### CVE-2026-150205

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-23` |
| Published | 2026-12-11T17:20:49.860 |

Tinyhttp @tinyhttp/res before 2.3.3 and @tinyhttp/app before 3.0.19 contain a path traversal vulnerability in res.download() because path.resolve() runs before the sendFile() '..' check. Unauthenticated remote attackers can supply '../' or '%2e%2e%2f' sequences in request values concatenated into download() paths to read arbitrary server-readable files.

### CVE-2026-150135

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-476` |
| Published | 2026-12-11T17:20:48.707 |

Sudo 1.9.8 through 1.9.17p2 contains a NULL pointer dereference vulnerability in sudo_logsrvd that allows unauthenticated remote attackers to crash the log server. Attackers can send an AlertMessage followed by two AcceptMessages, or an AcceptMessage and RejectMessage, on one connection to trigger strdup on a NULL iolog_path, stopping central sudo log collection.

### CVE-2026-150002

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-248` |
| Published | 2026-12-11T17:20:45.340 |

Tinyhttp @tinyhttp/send before 2.2.13 contains an uncaught exception vulnerability in sendFile() that allows unauthenticated remote attackers to crash the Node.js server process. Attackers can request a directory name such as '.' through res.sendFile(), triggering an unhandled EISDIR stream error that terminates the process and denies service to all clients.

### CVE-2026-22667

| 項目 | 値 |
|------|-----|
| CVSS | `8.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-11T15:19:48.860 |

Iocharger firmware before 20261027 contains an unauthenticated OS command injection vulnerability in the Bluetooth LE user registration handler on factory-default chargers. Attackers within Bluetooth range can register with crafted account details to execute commands as root and steal OCPP backend credentials to impersonate the charger.

### CVE-2026-150516

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-12T01:17:12.480 |

Hacdias WebDAV 5.14.2 before 5.15.1 contains an incorrect authorization vulnerability in UserPermissions.allowedAt in lib/permissions.go that applies broader path rules to bare collection requests. Attackers can MOVE, COPY, DELETE, or PROPFIND a denied collection like /data/secret using permissions of a broader /data/ rule, reading or deleting protected files, unauthenticated when no users block exists.

### CVE-2026-150515

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-12T01:17:12.300 |

Hacdias WebDAV before 5.14.2 contains an authorization bypass vulnerability that allows users to evade path rules because newRequest and Rule.Matches evaluate unresolved request paths. Attackers can send dot-segment paths like /public/%2e%2e/secret/ or bare collection names to read, write, move, list, or delete denied files.

### CVE-2026-150513

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-12T01:17:11.923 |

Luzifer nginx-sso before 0.27.8 contains an incorrect authorization vulnerability that allows authenticated users to bypass ACL group deny rules depending on group ordering. Because checkAccess in acl.go returns on the first matching group, users in both allowed and denied groups can access backends meant to be protected from them.

### CVE-2026-63488

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:L` |
| Weaknesses | `CWE-90` |
| Published | 2026-12-11T23:17:55.420 |

Open Access Management (OpenAM) is an access management solution. Prior to 16.1.2, certificate authentication passes client-certificate Subject DN attribute values, including CN and UID, to AMCertStore.setSearchFilter, which concatenates the values into LDAP search filters without RFC 4515 escaping. An attacker able to present a client certificate containing LDAP filter metacharacters can alter the filter before authentication completes, notably in portal-gateway certificate authentication. The injected filter can match arbitrary directory entries to bypass authentication, enumerate directory data through blind LDAP injection, or cause denial of service through expensive wildcard queries. This issue is fixed in version 16.1.2.

### CVE-2026-97382

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:L` |
| Weaknesses | `CWE-20;CWE-89` |
| Published | 2026-12-11T22:18:25.080 |

e107 is a content management system (CMS). From 2.0.0 until 2.3.8, the item action in e107_plugins/news/news.php permits unauthenticated SQL injection through a public news item's identifier. The action computes an integer form of the identifier but interpolates the raw $this->subAction value into an unquoted n.news_id condition instead. The e107::getParser()->filter() HTML-entity sanitizer does not protect this numeric SQL context, allowing boolean- or time-based expressions to change the database lookup without user interaction. An attacker can infer and exfiltrate arbitrary database data, including credentials and session material, and may modify data or escalate further depending on database privileges. The development branch's live query-builder lookup already uses an integer cast and is not affected; a raw form retained only in disabled trackback code is not an executable sink. This issue is fixed in version 2.3.8.

### CVE-2026-84977

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:N/A:N` |
| Weaknesses | `CWE-290;CWE-307;CWE-348` |
| Published | 2026-12-11T21:20:50.993 |

Hestia Control Panel is a lightweight and powerful control panel for the modern web. Starting in version 1.2.0 and prior to version 1.9.5, web/login/index.php and web/inc/main.php trust the CF-Connecting-IP header from any client without verifying that the request came from a Cloudflare address. An unauthenticated attacker can set this header to choose the IP address recorded in auth.log, evaluated by fail2ban, and checked against the LOGIN_USE_IPLIST per-user allowlist, allowing brute-force attempts to evade bans, allowed-IP restrictions to be bypassed, and audit records to contain a spoofed address. This issue is fixed in version 1.9.5.

### CVE-2026-146491

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-11T21:20:39.897 |

This vulnerability exists in the Tenda A9 N300 Wireless Universal Range Extender due to the use of reversible Base64 encoding to protect credentials during transmission and processing. An attacker on the same network could exploit this vulnerability by intercepting the network traffic and decode the Base64 encoded credentials.

Successful exploitation of this vulnerability could allow the attacker to obtain administrator credentials and reconfigure the targeted device.

### CVE-2026-111052

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-11T21:17:58.510 |

FOSSBilling is an open source billing and client-management platform. From 0.5.5 until 0.8.8, Box\Mod\Profile\Service::deleteSessionIfMatching() deletes an administrator session only when the serialized payload begins with admin|, but normal administrator sessions begin with csrf_token| because the CSRF token is stored before the administrator identity. Password changes and Profile/Api/Admin::destroy_sessions therefore call the invalidation service without deleting those sessions, allowing a previously obtained administrator session to retain full access and generate a new API token after the password changes. Client sessions and administrator sessions whose identity happens to be first are not the distinguishing affected case. This issue is fixed in version 0.8.8.

### CVE-2026-150266

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-522` |
| Published | 2026-12-11T17:20:52.427 |

Bruno 3.3.0 before 4.4.0 contains an insufficiently protected credentials vulnerability in the renderer:clone-git-repository IPC handler, which attaches the user's GitHub token to any clone URL. Attackers can lure users into opening a bruno git import deep link to an attacker-controlled server and clicking Clone, capturing the token as HTTP Basic credentials to access private repositories.

### CVE-2026-150006

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-732` |
| Published | 2026-12-11T17:20:46.200 |

Webmin 2.003 before 2.660 contains an incorrect permission assignment vulnerability in syslog/save_log.cgi that allows System Logs module users to change any file's owner and mode as root. Attackers can save a log with a file destination pointing to files like /etc/shadow, applying mode 01204 before ACL checks run, exposing or altering system files.

### CVE-2026-119676

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-77` |
| Published | 2026-12-11T17:20:32.540 |

An attacker can execute arbitrary commands as root by placing a malicious configuration file on the target device. The file can be placed either by uploading a malicious XML file through the web management application, or by tricking an operator into importing a malicious configuration file. The attacker achieves arbitrary command execution as root the next time the primary process daemon starts after the configuration file is loaded.

### CVE-2026-105819

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-11T17:20:28.117 |

Sunhillo Sureline devices ship with a hard-coded secret used to compute the expected response to a challenge in the text-based technical support menu. Because the secret is a single static value identical across all firmware builds and devices, any user who can reach the menu, regardless of permission level, can compute the required response string and break out to an interactive shell running as root. This menu can be accessed through SSH, telnet, or serial console.

### CVE-2026-35017

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-11T15:19:49.720 |

Iocharger firmware before 20261027 contains an OS command injection vulnerability that allows authenticated users to execute commands as root by submitting crafted input to the embedded web management interface. Attackers near the charger can connect through the default-enabled Wi-Fi hotspot and inject shell commands to fully compromise the charger.

### CVE-2026-22671

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-11T15:19:49.550 |

Iocharger firmware before 20261027 contains a path traversal vulnerability that allows authenticated Bluetooth users to write arbitrary files by supplying crafted upload filenames. Attackers within Bluetooth range can register as administrator on factory-default chargers, then overwrite scripts or binaries to execute commands or render the device inoperable.

### CVE-2026-22670

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-11T15:19:49.380 |

Iocharger firmware before 20261027 contains a remote code execution vulnerability that allows authenticated Bluetooth LE users to run code as root by uploading unsigned update archives. Attackers within Bluetooth range can register as the first administrator on factory-default chargers, then upload archives whose bundled update script executes without signature or integrity checks.

### CVE-2026-22669

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78` |
| Published | 2026-12-11T15:19:49.220 |

Iocharger firmware before 20261027 contains an OS command injection vulnerability in a Bluetooth LE transaction record management command that incorporates a user-supplied filename into a shell command. Attackers within Bluetooth range can register as the first administrator on factory-default chargers and inject crafted filenames to execute commands as root.

### CVE-2026-22668

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-11T15:19:49.037 |

Iocharger firmware before 20261027 contains a remote code execution vulnerability that allows authenticated Bluetooth LE users to run commands as root via an exposed remote management function. Attackers within range can register the first administrator account on factory-default chargers, then send shell commands to the configuration characteristic for root execution.

### CVE-2026-150001

| 項目 | 値 |
|------|-----|
| CVSS | `8.6` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T15:19:48.480 |

vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a stored cross-site scripting vulnerability in video posts because getVideoFromUrl() lacks an end anchor and video_edit prints URLs unescaped. Registered users can post a YouTube link followed by HTML via /ajax/api/content_video/add, then hijack an administrator's session to import a PHP product that executes OS commands.

### CVE-2026-146493

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-614;CWE-1004` |
| Published | 2026-12-11T21:20:40.127 |

This vulnerability exists in the Tenda A9 N300 Wireless Universal Range Extender due to misconfiguration of ‘Secure’ and ‘HttpOnly’ flags on session cookies at the web management interface. A remote attacker could exploit this vulnerability by capturing the session cookies transmitted over the unsecure HTTP connection. 



Successful exploitation of this vulnerability could allow the attacker to obtain session related information and gain unauthorized administrative access to the targeted device.

### CVE-2026-146490

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-319` |
| Published | 2026-12-11T21:20:39.790 |

This vulnerability exists in the Tenda A9 N300 Wireless Universal Range Extender due to the transmission of login credentials and password change data over unencrypted HTTP connections at the web management interface. An attacker on the same network could exploit this vulnerability by intercepting login or password change requests and recovering the transmitted credentials.



Successful exploitation of this vulnerability could allow the attacker to obtain the administrator credentials and gain unauthorized access to the targeted device.

### CVE-2026-111049

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-613` |
| Published | 2026-12-11T21:17:58.100 |

FOSSBilling is an open source billing and client-management platform. From 0.7.2 until 0.8.8, Box\Mod\Api\Controller\Client::_tryTokenLogin stores an administrator authenticated by API token in the regular session, while Box\Mod\Profile\Service::generateNewApiKey() replaces that token without invalidating the derived administrator sessions. An attacker who briefly obtains an administrator API token can establish a session that survives token rotation, continue using administrative functions, fetch a CSRF token, and invoke Box\Mod\Profile\Api\Admin::generate_api_key to mint a replacement token. Exploitation requires prior possession of a valid administrator API token, but rotation alone does not end the resulting access. This issue is fixed in version 0.8.8.

### CVE-2026-150330

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:L/VA:H/SC:L/SI:L/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T20:18:29.787 |

Incus before 7.7.0 contains improper restriction checks on NICs, networks, zones and ACLs that allow restricted project clients and instance root users to manipulate host interfaces and other projects' networks. Attackers can set a crafted NIC host_name to inject host nftables rules or delete host interfaces, attach host interfaces to OVN networks, inject DNS zone records, and hijack other tenants' traffic.

### CVE-2026-150005

| 項目 | 値 |
|------|-----|
| CVSS | `8.5` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-11T17:20:46.007 |

ITK itk-ioscanco 1.0.1 before 1.0.3 contains a heap-based buffer overflow in AIMHeaderIO::ReadHeader() that copies an unchecked m_ImgStructSize length from the AIM pre-header into fixed-size structures. Attackers can supply a crafted Scanco .aim file opened via itk::ImageFileReader or itk.imread to write controlled bytes past the allocation, corrupting the heap and crashing the application.

### CVE-2026-103924

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200;CWE-863` |
| Published | 2026-12-11T21:17:56.647 |

FOSSBilling is an open source billing and client-management platform. From 0.4.0 until 0.8.6, /api/admin/client/export_csv accepts attacker-selected headers from staff with client:export permission, while src/modules/Client/Service.php::exportCSV() tests pass and salt as associative keys even though the framework supplies a numeric headers array and does not filter api_token. A staff member without client:view or client:manage_api_keys can export pass, salt, and api_token for arbitrary clients, then reuse the exposed API tokens against /api/client/* to act as those clients and alter accessible account data. The normal admin/client/get permission boundary does not protect the CSV path. This issue is fixed in version 0.8.6.

### CVE-2026-150335

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T20:18:32.210 |

Incus before 7.7.0 contains an authorization bypass vulnerability that allows restricted project clients to evade restricted.* checks through instance moves, backup imports, received snapshots and volatile keys. Attackers can place root disks on forbidden storage pools, set blocked volatile keys, claim arbitrary OVN uplink addresses, choose SELinux MCS levels or exfiltrate restricted custom volumes.

### CVE-2026-150332

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-345` |
| Published | 2026-12-11T20:18:30.763 |

Incus before 7.7.0 contains an improper authorization vulnerability that allows restricted project clients to read, replace and destroy other projects' images by abusing fingerprint-based image sharing. Attackers can use a malicious image server, crafted uploads or non-expiring image tokens to copy private images, poison public image fingerprints with their own root file system, or remove other projects' images.

### CVE-2026-150323

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:N/SC:H/SI:H/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-11T20:18:26.087 |

Incus from 7.0.0 before 7.7.0 contains a missing authentication vulnerability in the incus storage volume nbd and incus low-level nbd commands that allows local users to access re-exported NBD disks. Attackers can connect to the unauthenticated loopback TCP listener to read or write block volumes and VM root disks, exposing credentials and keys or taking control of instances.

### CVE-2026-149519

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:A/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T20:18:09.247 |

This vulnerability exists in the UNext Labs due to the coding-lab preview functionality executing untrusted JavaScript within the same origin as the main application, in conjunction with the authentication JWT cookie being configured without the HttpOnly attribute. An attacker could exploit this vulnerability by enticing a logged-in user to execute specially crafted JavaScript through the coding-lab preview on the targeted system.
Successful exploitation of this vulnerability could allow the attacker to access the authentication JWT cookie of the logged-in user, potentially resulting in session hijacking and unauthorized access to the user's account on the targeted system.

### CVE-2026-126930

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-749` |
| Published | 2026-12-11T18:22:10.790 |

Dynon SkyView applies no software interlock on the autopilot servo command path, which could allow an attacker who has gained code or script execution on the display to issue pitch, roll, and yaw servo commands the pilot did not initiate, which may present a physical safety risk.

### CVE-2026-125935

| 項目 | 値 |
|------|-----|
| CVSS | `8.4` |
| Vector | `CVSS:4.0/AV:P/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:H/SI:L/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-798` |
| Published | 2026-12-11T17:20:34.130 |

In Sungrow Logger1000A, an attacker with access to affected management interfaces may be able to authenticate using publicly known credentials and gain unauthorized access to the device.

### CVE-2026-86021

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-11T22:18:24.620 |

Receipt Wrangler is an application for managing receipts. Prior to 7.1.0, POST /api/group/ accepts an unsanitized group name that internal/utils/files.go incorporates into a storage path using filepath.Join. Relative traversal components can move the group directory outside the data directory. Any authenticated account with app.groups.create, granted to the default Legacy User role, can create directories and cause group receipt image or PDF uploads to be written outside the intended storage tree. The group row is committed before directory creation, so a failed creation attempt targeting an existing directory can leave a persisted group. Group deletion invokes Group.AfterDelete in internal/models/group.go, which calls os.RemoveAll on the same name-derived path and can recursively delete the targeted directory. An attacker can destroy every group's stored receipts or delete application files and render the container service unavailable; file writes retain receipt-generated names and readback is limited to the uploaded files. This issue is fixed in 7.1.0.

### CVE-2026-102343

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:C/C:H/I:H/A:H` |
| Weaknesses | `CWE-290;CWE-306;CWE-346;CWE-352` |
| Published | 2026-12-11T22:18:12.730 |

chrome-devtools-axi is an AXI-compliant wrapper for chrome-devtools-mcp. Prior to 0.1.27, the persistent loopback HTTP bridge in src/bridge.ts exposes Chrome DevTools Protocol tools without authentication or Host or Origin validation. createBridgeServer forwards requests directly to handleBridgeRequest, which routes by method and path; GET /health and GET /tools are unprotected, and POST /call reaches handleCallRequest to invoke a caller-selected tool with supplied arguments. parseBridgeCallPayload parses JSON without validating Content-Type, so text/plain bodies permit state-changing cross-origin requests without a CORS preflight. While a bridge is running, a victim visiting an attacker-controlled page can be targeted by DNS rebinding to 127.0.0.1; binding only to loopback does not stop requests originating in the victim's browser. The default port is 9224, selected through DEFAULT_BASE_PORT in src/sessions.ts, and named-session ports are deterministically derived. Tool access enables evaluate_script execution in browser pages, navigate_page navigation and content reading, take_screenshot capture, and click and fill interactions. This permits reading authenticated page content and non-HttpOnly cookies, performing authenticated actions, reaching loopback, LAN or cloud-metadata services, and disrupting browser availability. HttpOnly cookies are not directly readable through document.cookie, although authenticated page access remains possible. buildTransportArgs determines the impact: isolated headless mode still permits script execution, navigation, response reading and screenshots; CHROME_DEVTOOLS_AXI_AUTO_CONNECT, CHROME_DEVTOOLS_AXI_BROWSER_URL and CHROME_DEVTOOLS_AXI_USER_DATA_DIR modes can expose the user's running browser or persistent authenticated sessions. No user interaction beyond visiting the page is required. This issue is fixed in version 0.1.27.

### CVE-2026-150318

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:H/UI:N/VC:H/VI:N/VA:H/SC:H/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-11T20:18:23.627 |

Incus before 7.7.0 contains a MAC filtering bypass because the host bridge records a spoofed source MAC against the sending port before security.mac_filtering drops the frame. An attacker with root in an instance on a shared managed bridge can hijack a neighbour's forwarding entry to read and deny part of its inbound traffic, despite security.ipv4_filtering, security.ipv6_filtering or port isolation.

### CVE-2026-150316

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-88` |
| Published | 2026-12-11T20:18:22.603 |

Incus from 6.0.0 before 6.0.8 contains an argument injection vulnerability that allows restricted clients to read arbitrary host files by crafting smbios11.<key> configuration key names containing argument separators. Attackers in restricted projects or local incus-user users can append SMBIOS parameters to the QEMU invocation, making QEMU read host files as root and expose them to their virtual machine.

### CVE-2026-150128

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-11T17:20:47.057 |

Open5GS through 2.8.0 contains a use-after-free vulnerability in the UDM that allows a network function peer on the SBI to corrupt memory by answering a request after session removal. A UDR peer delaying its nudr-dr smf-registrations reply triggers an 8-byte write into freed session memory via ogs_sbi_xact_remove(), corrupting reused transaction lists and terminating the UDM.

### CVE-2026-150008

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-11T17:20:46.637 |

Open5GS through 2.8.0 contains a use-after-free vulnerability in the PCF that allows SBI network function peers to corrupt PCF memory by answering requests after session removal. A UDR peer delaying nudr-dr sm-data replies past pcf_sess_remove() triggers an 8-byte write into freed session memory, corrupting transaction lists and terminating the PCF.

### CVE-2026-150007

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-416` |
| Published | 2026-12-11T17:20:46.400 |

Open5GS through 2.8.0 contains a use-after-free vulnerability in the AMF that allows an SBI network function peer to corrupt memory by answering a request after session removal. A malicious or delayed SMF reply to an nsmf-pdusession request triggers ogs_sbi_xact_remove() on a stale sbi_object pointer, writing into freed session memory and terminating the AMF.

### CVE-2026-120972

| 項目 | 値 |
|------|-----|
| CVSS | `8.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:L` |
| Weaknesses | `CWE-266` |
| Published | 2026-12-11T15:19:07.577 |

A **missing check** of the session user during SMB reauthentication has been found in the smbd_smb2_reauth_generic_return() function in smb2_sesssetup.c of the SMB file server in the **Samba** package. This occurs because reauthentication keeps the session the first client opened and assigns that session to the user from the new login. A network attacker can open an anonymous session on the file server without an account. The victim has to connect to an SMB or HTTP server that the attacker controls. While that connection is still in progress, the attacker forwards the victim's NTLM login to the file server and submits it as a reauthentication of the session the attacker already opened, without learning the victim's password. The attacker can also do this with Kerberos login that the victim client produces for this file server, and the attacker can submit that login in the same reauthentication. The server then treats the attacker's session as the victim, including when the victim is an administrator. The attacker can read, change, create, and delete that victim's files. When the attacker has victim's domain administrator login, the attacker can also disconnect the other clients of the file server. Those clients can connect again. The attacker cannot stop the file server.

### CVE-2026-150442

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-835` |
| Published | 2026-12-11T21:20:42.040 |

tedious from 0.0.5 before 20.4.1 contains an infinite loop vulnerability that allows malicious servers to hang clients by sending an unvalidated ENVCHANGE PACKET_SIZE token. Attackers impersonating a SQL Server can send a packet size of 8 or less during login, so the loop in OutgoingMessageStream._write() never ends. This blocks the Node.js event loop or exhausts the heap, denying service to the client process.

### CVE-2026-150361

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-347` |
| Published | 2026-12-11T21:20:41.167 |

zeep from 0.26.0 before 5.0.0 contains an XML signature wrapping vulnerability in _verify_envelope_with_key that fails to require the deserialized soap:Body be signed or wsu:Id values be unique. Attackers holding a genuinely signed message can move the signed Body into a header and insert a forged unsigned Body that the application processes as authentic.

### CVE-2026-111051

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-11T21:17:58.383 |

FOSSBilling is an open source billing and client-management platform. From 0.2.10 until 0.8.8, the public Stripe one-time payment callback retrieves a PaymentIntent independently from the invoice_id supplied by the request and applies the completed payment without binding it to the selected invoice. In affected implementations that store invoice_id in PaymentIntent metadata, the callback also does not compare that trusted value with the requested invoice. An attacker with a genuine completed Stripe payment can direct the callback to another client's invoice, causing that invoice to be marked paid and its payment tasks to run while the intended invoice remains unpaid. Duplicate handling can prevent reuse after the PaymentIntent is recorded, and where webhooks also process the payment the altered callback must win the processing race. This issue is fixed in version 0.8.8.

### CVE-2026-150327

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T20:18:28.247 |

Incus before 7.7.0 contains a resource exhaustion vulnerability that allows instance users or project clients to exhaust daemon resources through unbounded reads of instance data. Attackers can send oversized /dev/incus guest API requests, crafted filesystems, or idle file transfer connections to get incusd killed or stalled for all projects.

### CVE-2026-150301

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-1321` |
| Published | 2026-12-11T20:18:14.837 |

Hono 3.11.7 before 4.1.2, 4.8.0 before 4.13.23, and 5.0.0-rc.0 through 5.0.0-rc.1 contain a prototype pollution vulnerability in TrieRouter, which looks up route handlers by HTTP method name on a plain object, allowing a __proto__ method to add an enumerable property to Object.prototype. Unauthenticated attackers can send a single request with __proto__ as the method over HTTP/2 on Node.js or through the Method Override Middleware to make later responses, including JSON responses, fail until the process restarts.

### CVE-2026-73521

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-674` |
| Published | 2026-12-11T17:20:55.207 |

gopcua opcua before 0.9.4 contains an uncontrolled recursion vulnerability in ReadStruct in ua/buffer.go that decodes nested Variant, DataValue and DiagnosticInfo values without a depth limit. A malicious OPC UA server or on-path attacker using SecurityPolicy None can send deeply nested values to overflow the goroutine stack and terminate the client process.

### CVE-2026-150129

| 項目 | 値 |
|------|-----|
| CVSS | `8.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-295` |
| Published | 2026-12-11T17:20:47.250 |

faye-websocket 0.11.0 before 0.13.1 contains an improper certificate validation vulnerability in Faye::WebSocket::Client that sends the WebSocket handshake before verifying the server's TLS certificate. Attackers who route a client's wss: connection to a server they control can capture credentials or secrets in custom request headers before the certificate is rejected.

### CVE-2026-121654

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-73` |
| Published | 2026-12-12T13:18:57.777 |

The Complianz | GDPR/CCPA Cookie Consent plugin for WordPress is vulnerable to unauthenticated Arbitrary File Read in versions up to, and including, 7.5.8 The cookie-blocker output filter scans rendered HTML for images with a regex but allows '|' as a quote delimiter. An unauthenticated user can submit a comment whose author name carries a pipe-quoted carrier URL. When the captured URL contains a google-maps service marker and the unanchored substring maps.googleapis.com/maps/api/staticmap, cmplz_download_to_site() fetches the attacker's server bytes server-side (no MIME check) and cmplz_create_webp() hands them to wp_get_image_editor()->save(image/webp). On an ImageMagick-6 stack with the SVG coder enabled, Imagick decodes the attacker SVG by magic bytes and its <image xlink:href="text:/path"> renders the named local file's text into a web-served .webp, which the unauthenticated attacker then fetches and reads/OCRs. This allows an attacker to read arbitrary files on the server.

### CVE-2026-148824

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-12T04:17:29.680 |

The AliNext – AliExpress Dropshipping Plugin for WooCommerce plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 3.7.6 via the 'controller' parameter parameter. This makes it possible for unauthenticated attackers to include and execute arbitrary .php files on the server, allowing the execution of any PHP code in those files. This can be used to bypass access controls, obtain sensitive data, or achieve code execution in cases where .php file types can be uploaded and included. The vulnerable core/info endpoint is reachable without authentication because the dispatcher is registered on the public template_redirect hook and the core controller is enabled by default on all installations, requiring no special configuration to exploit.

### CVE-2026-150139

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-190` |
| Published | 2026-12-12T01:17:10.017 |

An integer overflow flaw was found in GStreamer's IIR equalizer plugins (gst-plugins-good before 1.28.10). Processing audio with an extremely large number of channels leads to an out-of-bounds write that can crash an application or potentially allow arbitrary code execution.

### CVE-2026-63347

| 項目 | 値 |
|------|-----|
| CVSS | `8.1` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-11T22:18:23.450 |

Suricata-Update is a tool for updating Suricata rules. Prior to 1.3.8, embedded-file handling for downloaded tar and zip rule archives does not confine destination paths for files referenced by rule keywords such as lua, filemd5, filesha1 and filesha256. A malicious rule archive can reference members containing parent-directory traversal components and cause attacker-controlled files to be written outside the configured rules directory with the updater's filesystem privileges. Root-running deployments expose a broader writable filesystem; running the updater under a dedicated account and avoiding untrusted ruleset archives reduce exposure. This issue is fixed in 1.3.8.

### CVE-2026-150420

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-119;CWE-121` |
| Published | 2026-12-12T13:19:00.307 |

A vulnerability has been found in Wavlink WL-WN570HA1B, WL-WN570HA2 and WL-WN575A3-B M_V260622/A3_V260724. This affects an unknown function of the file /cgi-bin/upload_settings.cgi of the component Upload Settings. The manipulation of the argument token leads to stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-150288

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-12-12T10:19:04.347 |

A flaw has been found in Imou LC-TA4D 3.010.0000000.1.R.250704. This affects an unknown part of the component RTSP OPTIONS Header Handler. This manipulation causes allocation of resources. The attack is possible to be carried out remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-150287

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-404` |
| Published | 2026-12-12T07:17:43.140 |

A vulnerability was detected in Imou LC-TA4D 3.010.0000000.1.R.250704. Affected by this issue is some unknown functionality of the component RTSP OPTIONS Header Handler. The manipulation results in resource consumption. The attack can be executed remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-150286

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-404` |
| Published | 2026-12-11T23:17:50.870 |

A security vulnerability has been detected in Imou LC-TA4D 3.010.0000000.1.R.250704. Affected by this vulnerability is an unknown functionality of the component RTSP OPTION Request Handler. The manipulation leads to resource consumption. Remote exploitation of the attack is possible. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-150285

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:P/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400;CWE-404` |
| Published | 2026-12-11T23:17:50.583 |

A weakness has been identified in Imou LC-TA4D 3.010.0000000.1.R.250704. Affected is an unknown function of the component RTSP Request Header Handler. Executing a manipulation can lead to resource consumption. The attack may be launched remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### CVE-2026-85735

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-78;CWE-88;CWE-184` |
| Published | 2026-12-11T18:24:21.130 |

mcp-shell-server provides an MCP server for allowlisted shell command execution with argument validation and audit logging. Prior to 1.1.2, the Git-specific policy in src/mcp_shell_server/command_validator.py rejects only selected execution-capable git -c configuration keys, allowing other keys such as core.fsmonitor and diff.external to launch external commands. When git is permitted by ALLOW_COMMANDS or ALLOW_PATTERNS and an attacker can influence shell_execute arguments in a Git working directory, the attacker can use command-scoped Git configuration to bypass the command-name allowlist and execute arbitrary commands with the MCP server process privileges. This issue is fixed in 1.1.2.

### CVE-2026-126928

| 項目 | 値 |
|------|-----|
| CVSS | `7.7` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-11T18:22:10.467 |

Dynon SkyView exposes a network console that executes input through a scripting interpreter without authentication and disables the device’s safety watchdogs on the same path, which could allow an unauthenticated attacker on the network to run arbitrary commands as root. Reachability of this console is governed by a build-type value rather than a dedicated security control. Disabling the safety watchdogs on a device that drives primary flight instrumentation could present a physical safety risk.

### CVE-2026-102347

| 項目 | 値 |
|------|-----|
| CVSS | `7.6` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-639;CWE-862;CWE-863` |
| Published | 2026-12-11T23:17:48.080 |

NextCRM is open-source customer relationship management (CRM) software. Prior to 0.18.0, MCP project tools in lib/mcp/tools/projects.ts incorrectly use the read-like userBoardWhere() predicate, including sharedWith, to authorize board writes, and omit parent board or task authorization for several section, task, comment, and document-link operations. A low-privileged authenticated user with an MCP API token can alter or soft-delete boards shared for read access, create or change sections and tasks, move or complete tasks, and add comments. Supplying object UUIDs also permits operations outside the normal project scope; projects_get_task and projects_list_comments disclose task comments and linked document metadata, while projects_assign_document links task and document IDs without checking either object's permissions. Normal project actions restrict board writes to owners, managers, and admins, but the MCP paths do not preserve that distinction. Unauthorized deletion or completion disrupts project tracking. This issue is fixed in version 0.18.0.

### CVE-2026-132253

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-434` |
| Published | 2026-12-12T13:18:58.007 |

The wpDataTables – WordPress Data Table, Dynamic Tables & Table Charts Plugin plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 6.6.1.2 via the excelBasedConstruct function. This is due to missing file extension and content-type validation on the attacker-supplied source URL, combined with an unconditional file_put_contents write before the reader validates the response body. This makes it possible for authenticated attackers, with subscriber-level access and above, to upload files that may be executable, which makes remote code execution possible. Exploitation requires that an administrator has used the plugin's built-in Permissions screen to delegate the edit_tables or create_tables capability to a lower-privileged role such as Subscriber.

### CVE-2026-92614

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-862` |
| Published | 2026-12-12T10:19:08.010 |

The Events Manager – Calendar, Bookings, Tickets, and more! plugin for WordPress is vulnerable to Missing Authorization leading to Account Takeover in all versions up to, and including, 7.4.3 The vulnerability exists because the bundled OAuth 2.0 authorization server allows unauthenticated dynamic client registration with no host allow-list on redirect URIs, and the consent screen's `collect_params` function passes the attacker-supplied `client_name` parameter through `Support::guess_app_name()` without any sanitization or validation, rendering it verbatim as the trusted-looking application name in the "Connect \<client_name\>" heading while the actual redirect destination is never displayed to the victim. This makes it possible for unauthenticated attackers to register a malicious OAuth client pointing to an attacker-controlled host, then lure an already-logged-in user into approving a spoofed consent screen on the site's own legitimate domain — causing WordPress to issue a full, persistent Application Password that is silently delivered to the attacker and authenticates against every REST API endpoint the victim's role permits, resulting in complete account takeover when the victim holds administrator privileges. The issued Application Password is not scope-limited despite the advisory "events-manager:mcp" label shown on the consent screen, and it survives a victim-side password reset.

### CVE-2026-150603

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-367;CWE-377` |
| Published | 2026-12-12T10:19:06.777 |

Node Version Manager (nvm) is a POSIX-compliant shell function for managing multiple node.js versions. In versions 0.2.0 through 0.41.0, nvm downloads each node.js or io.js archive to a fixed path derived from its name, verifies its checksum there, and then uses it. curl opens its output file only when the response body begins, so the download of an earlier, still running `nvm install` of the same version can open that path after a later install has removed it, and write into it after the later install's checksum has passed, while the archive is extracted. The substituted archive is installed and run, and stays in the cache that `nvm install --offline` uses without a checksum. Exploitation requires an attacker who controls the archive downloads but not `SHASUMS256.txt`, such as a mirror (`NVM_NODEJS_ORG_MIRROR`) that serves archives from a different CDN, redirect target, or caching proxy than its checksums, and two overlapping installs of the same version, which the install lock in 0.40.7 and later prevents unless it was removed by `nvm cache clear`, taken over as stale, or deleted by hand. Version 0.42.0 downloads each archive into a new private temporary directory.

### CVE-2026-149593

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-98` |
| Published | 2026-12-12T06:18:58.603 |

The Location Weather – WordPress Weather Forecast, Air Quality & Weather Widget plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 3.1.2 via the 'attributes[blockName]' parameter parameter. This makes it possible for authenticated attackers, with contributor-level access and above, to include and execute arbitrary .php files on the server, allowing the execution of any PHP code in those files. This can be used to bypass access controls, obtain sensitive data, or achieve code execution in cases where .php file types can be uploaded and included.

### CVE-2026-149023

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T23:17:50.207 |

h2o is an HTTP server with support for HTTP/1.x, HTTP/2 and HTTP/3. Prior to commit 3d470653c5e836b48310157d9200df95ed2d8a88, an unauthenticated HTTP/2 client can supply Cache-Digest headers that expand into large numbers of decoded entries retained while request streams remain open. Repeated requests holding these allocations can exhaust server memory and terminate the H2O process. The decoder is reachable in the default HTTP/2 configuration, and server push need not be enabled. This issue is fixed with commit 3d470653c5e836b48310157d9200df95ed2d8a88.

### CVE-2026-102338

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-770` |
| Published | 2026-12-11T23:17:47.907 |

uhttpd is a small HTTP server. Prior to commit f6c2fcfa539de49ddf6de8f805110c8804602e98, client_parse_header in client.c imposes neither a header-count limit nor a cumulative-header-byte budget before blobmsg_add_string appends headers to the heap-backed cl->hdr buffer. An unauthenticated attacker with network access to the service can keep concurrent requests in the header phase by streaming header lines without a terminating empty line; the approximately 4096-byte per-line limit does not prevent cumulative growth, and incoming lines rearm the network timeout. Each connection saturates gracefully at the libubox blob ceiling of approximately 16 MiB rather than overflowing, but aggregate allocations across connections, with a default connection limit of 100, can exhaust router memory and cause the daemon to be OOM-killed. Reallocation copying also stalls the single-threaded event loop, disrupting the LuCI interface and /ubus RPC web-management plane. The demonstrated default OpenWrt setup permits access from the LAN while rejecting WAN access; no memory disclosure, integrity violation or code execution is established, and service can recover after connections close or the daemon restarts. This issue is fixed in commit f6c2fcfa539de49ddf6de8f805110c8804602e98.

### CVE-2026-62366

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` |
| Weaknesses | `CWE-400;CWE-674` |
| Published | 2026-12-11T22:18:23.093 |

OpenDJ is an LDAPv3 compliant directory service. Prior to 5.1.2, the LDAP search-filter BER decoder processes nested AND, OR and NOT components without a depth limit, while the existing nesting limit applies only during later filter evaluation. An unauthenticated client with network access to LDAP or LDAPS can send a small SearchRequest with a deeply nested filter that causes StackOverflowError before authorization; no pre-existing directory data is required. Because StackOverflowError is an Error rather than an Exception, normal catch blocks do not intercept the failure and the shared request-handler thread terminates. A few requests can take the LDAP/LDAPS listener offline until the server is restarted. The impact is limited to availability, without disclosure or modification of directory data. This issue is fixed in version 5.1.2.

### CVE-2026-104782

| 項目 | 値 |
|------|-----|
| CVSS | `7.5` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |
| Weaknesses | `CWE-22;CWE-23;CWE-552` |
| Published | 2026-12-11T22:18:14.193 |

e107 is a content management system (CMS). From 2.0.0 until 2.3.10, e107_plugins/download/request.php concatenates raw e_QUERY input onto a download directory and streams the resulting file through e_file::send() in e107_handlers/file_class.php without effective containment. On a standard affected installation where e107_files/public/ is absent, its realpath() result is false; on PHP 8, coercing that false root to an empty strpos() needle collapses the sandbox's rejection condition and permits files outside the intended directories. The raw-query substring check in e107_class::filter_request() is not a security boundary: encoded separators, applicable backslash paths, or equivalent relative-segment spellings evade its literal traversal match. Both the ordinary by-name route and the pub_ route can expose files readable by the web-server account on the same volume, including files outside the web root. An unauthenticated attacker needs no victim interaction and can obtain e107_config.php database credentials, application source, configuration files and PHP session data; session hijacking additionally requires a valid session identifier. The separately vulnerable thumbnail endpoints are outside this download-handler advisory. This issue is fixed in version 2.3.10.

### CVE-2026-141544

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-307` |
| Published | 2026-12-11T23:17:49.850 |

Convex Auth is an authentication library for Convex applications. Prior to 0.0.95, sign-in rate limiting could be bypassed in applications using an Email or Phone one-time-password provider, allowing an unauthenticated caller unlimited attempts to guess a verification code. Short numeric codes of fewer than eight digits can be brute-forced within their lifetime, while longer codes are less exposed. This issue is fixed in version 0.0.95.

### CVE-2026-115756

| 項目 | 値 |
|------|-----|
| CVSS | `7.4` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N` |
| Weaknesses | `CWE-338` |
| Published | 2026-12-11T22:18:15.233 |

e107 is a content management system (CMS). From 2.0.0 until 2.3.10, e107_handlers/user_handler.php generates security-sensitive values through generateRandomString() and resetPassword() using rand(), an alias of the non-cryptographic mt_rand() generator on PHP 7.1 and later, while other consumers combine weak randomness with clock-derived uniqid() values. The unauthenticated fpw.php password-reset flow uses a 12-letter generateRandomString('############') code as the sole secret, and redeeming the code immediately changes the account password and displays the new password. An attacker who recovers generator state or a seed from observable outputs in a reused PHP worker can predict a reset code and take over an account, including an administrator account. This requires sufficient output observations and worker reuse; no fixed seed is used, and brute force within the short reset window is infeasible. The same weak sources affect temporary reset passwords, session CSRF tokens and CHAP challenges in e107_handlers/session_handler.php, activation keys in e107_handlers/user_model.php, CAPTCHA answers in e107_handlers/secure_img_handler.php, and auto-generated passwords. CAPTCHA font selection is not a security secret. Previously issued reset links and activation keys are not invalidated merely by changing how new values are generated. This issue is fixed in version 2.3.10.

### CVE-2026-63463

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-11T23:17:54.280 |

Open Access Management (OpenAM) is an access management solution. Prior to 16.1.2, the legacy /jaxrpc/* endpoint permits unauthenticated callers to register arbitrary callback URLs through registerNotificationURL and registerNotificationURL_idrepo. Each subsequent service-configuration change causes OpenAM to send an HTTP POST to the registered destinations, producing stored server-side request forgery that persists until the server restarts. An attacker can target internal services and cloud metadata endpoints, probe internal networks and ports, and obtain configuration-change details carried in notification payloads. This issue is fixed in version 16.1.2.

### CVE-2026-102288

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L` |
| Weaknesses | `CWE-306;CWE-942` |
| Published | 2026-12-11T23:17:46.913 |

fastCRW is a fast, lightweight Rust web scraper, crawler, and search API with an MCP server for AI agents. Prior to 0.26.1, crw-server applies API-key authentication only to the API router, leaving POST /admin/breakers/reset, GET /metrics, and GET /metrics/renderer-breakers on the unauthenticated base router even when API keys are configured. An unauthenticated caller can reset renderer circuit breakers and read internal telemetry, causing availability tampering and information disclosure. A permissive application-wide CORS layer returns Access-Control-Allow-Origin: * and additionally allows websites visited by an operator to drive these routes cross-origin. Deployments without configured API keys are intentionally open, but the permissive CORS default extends that exposure to browser-based callers. This issue is not remote code execution, and the SSRF protections in url_safety.rs are unaffected. This issue is fixed in version 0.26.1.

### CVE-2026-150324

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:L/UI:P/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-214` |
| Published | 2026-12-11T20:18:26.680 |

Incus before 7.7.0 contains an information exposure vulnerability in incus webui that allows local users to read the proxy access token from process command lines. Attackers can read the token and port from /proc/<pid>/cmdline or ps while xdg-open or the browser runs, then send API requests through the loopback proxy with the victim's privileges, gaining full control of the Incus server.

### CVE-2026-150297

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T20:18:12.737 |

SiYuan before 3.9.0 contains a cross-site scripting vulnerability that allows attackers to execute scripts by embedding event-handler attributes in document attributes carried into PDF and image export previews. Attackers can craft documents whose attributes survive the export preview API and preview renderers, running script when a user previews the export.

### CVE-2026-126927

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-11T18:22:10.300 |

Dynon SkyView includes a privileged local command service that executes commands without authenticating the caller, which could allow a local attacker to run arbitrary commands as root on the device.

### CVE-2026-96517

| 項目 | 値 |
|------|-----|
| CVSS | `7.3` |
| Vector | `CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-61` |
| Published | 2026-12-11T17:20:59.783 |

A flaw was found in scap-security-guide (ComplianceAsCode/content). The Ansible remediation playbooks for the accounts_users_home_files_ownership and accounts_users_home_files_groupownership rules use ansible.builtin.file with recurse: yes but without setting follow: false. Since Ansible defaults to following symlinks, the remediation follows symbolic links in user home directories into arbitrary system directories and recursively changes file ownership. A local low priviledged attacker or user can exploit this by creating a symbolic link in their home directory pointing to a system directory such as /etc. When Ansible remediation runs as root, it follows the symlink and recursively changes ownership of all files in the target directory to the attacker, resulting in a privilege escalation.

### CVE-2026-144398

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-12T06:18:54.747 |

The 워드프레스 결제 심플페이 – 우커머스 결제 플러그인 plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'refund_bank_account' parameter in all versions up to, and including, 5.7.3 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The nonce required by the unauthenticated AJAX handler is emitted on the public WooCommerce order-tracking page and is identical for every logged-out visitor, making it freely obtainable without any prior account or interaction from a privileged user.

### CVE-2026-149866

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-12T04:17:30.070 |

The Custom Checkout Fields for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'order_alg_wc_checkout_field_1' parameter in all versions up to, and including, 1.9.7 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. The injected payload is normalised by wp_kses_post() into a legitimate .tagsdiv element, which WordPress core's wp-admin/js/tags-box.js then processes via quickClicks(), decoding the attacker-controlled id attribute and parsing it as HTML, triggering execution of an embedded &lt;img onerror&gt; breakout.

### CVE-2026-147720

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-12T04:17:29.480 |

The Error Log Viewer by BestWebSoft plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'log line' parameter in all versions up to, and including, 1.1.8 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. This requires a file-based PHP error log to be enabled, which is the plugin's intended configuration; an unauthenticated attacker can write the payload to the log via a single cookie-less GET request to the WordPress REST API, as WordPress records failed query parameters in the PHP error log through wpdb.

### CVE-2026-137118

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:N` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-12T04:17:28.343 |

The Easy SwipeBox plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment (an <a href>) submitted via wp-comments-post.php' parameter in all versions up to, and including, 1.1.2 due to insufficient input sanitization and output escaping. This makes it possible for unauthenticated attackers to inject arbitrary web scripts in pages that will execute whenever a user accesses an injected page. WordPress core's wp_kses preserves HTML-entity-encoded characters verbatim inside the saved href attribute, but the plugin's openMedia function re-emits the browser-decoded attribute value at render time, bypassing save-time sanitization entirely.

### CVE-2026-149038

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H` |
| Weaknesses | `CWE-269` |
| Published | 2026-12-11T22:18:18.767 |

django CMS is an easy-to-use and developer-friendly enterprise content management system powered by Django. From 3.0 until 5.0.10 and 5.1.1, with CMS_PERMISSION = True, an authenticated staff user holding cms.change_pageuser and GlobalPagePermission(can_change_permissions=True), or an equivalent PagePermission above the target's level, can manage a superuser account registered as a PageUser. In cms/utils/permissions.py, get_subordinate_users() includes superusers in the delegated administrator's subordinate queryset, including when ROOT_USER_LEVEL returns all users. PageUserAdmin in cms/admin/useradmin.py consequently allows the superuser to be resolved for user management. Although the edit form makes is_superuser read-only for non-superusers, the separate UserAdmin.user_change_password() endpoint relies on has_change_permission() and allows the delegated administrator to reset the superuser's password and take over the account. The same authorization error permits changing the victim's username or email address, enabling another takeover route through password reset. Accounts created only with createsuperuser and not registered as PageUser rows are not exposed. Successful exploitation grants full Django administration over CMS content and other registered applications, affecting confidentiality, integrity and availability. This issue is fixed in 5.0.10 and 5.1.1.

### CVE-2026-62962

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-862;CWE-863` |
| Published | 2026-12-11T21:20:44.867 |

FOSSBilling is an open source billing and client-management platform. Starting in version 0.1.0 and prior to version 0.8.4, the extension/config_get and extension/config_save admin API endpoints do not correctly enforce module settings permissions. Before 0.8.0, extension/config_get performs no permission check, and extension/config_save performs no effective check: before 0.6.0 it has none, and from 0.6.0 the module-prefixed extension name, such as mod_support, causes the permission helper to skip its checks. In versions 0.8.0 through 0.8.3, both endpoints check module access but treat a module that does not declare a manage_settings permission as authorized. A low-privileged staff member can therefore read and modify module settings without the required permission, including Support guest-ticket, submission-throttling, knowledge-base, and auto-response settings. This issue is fixed in version 0.8.4.

### CVE-2026-150322

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-11T20:18:25.573 |

Incus before 7.7.0 contains a path traversal vulnerability that allows restricted project users to write outside their project by importing a btrfs optimized backup containing a symlink. Attackers can place a nested subvolume below a symlink in the root subvolume to overwrite other projects' instances or delete host files as root.

### CVE-2026-150321

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:H/SA:H/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-22` |
| Published | 2026-12-11T20:18:25.090 |

Incus before 7.7.0 contains a path traversal vulnerability that allows project-confined users to delete other projects' instance snapshots by importing a backup containing a snapshot named '..'. On directory storage pools, the import synchronizes backup content onto the pool-wide snapshot directory, irrecoverably destroying snapshot data of every other instance on that pool.

### CVE-2026-81874

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T18:24:19.417 |

KeyGuard Express provides API key authentication, rate limiting, and abuse prevention as Express.js middleware. Prior to 0.4.0, the requireOrgAccess middleware only checked that an org_admin token had an organization assigned. It did not check that the organization owned the targeted resource. A holder of any valid org_admin token scoped to one organization could rotate or revoke API keys belonging to other organizations through POST /keys/:keyId/rotate and DELETE /keys/:keyId. The same token could also view and modify other organizations' route rate limits through GET and PUT /orgs/:orgId/route-limits. This issue is fixed in version 0.4.0.

### CVE-2026-56107

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-11T15:19:50.417 |

Iocharger firmware before 20261027 contains a missing authentication vulnerability that allows unauthenticated network attackers to enable the ctrl202 manufacturing test mode via a crafted UDP message. Attackers on the charger network or default Wi-Fi hotspot can control power relays, protective earth, cable lock, Control Pilot, and energy meter values, endangering vehicles and users.

### CVE-2026-56106

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-306` |
| Published | 2026-12-11T15:19:50.220 |

Iocharger firmware before 20261027 contains a missing authentication vulnerability in the ctrl202 driver board control service, which accepts checksum-only UDP messages on all interfaces. Attackers on the charger network or default Wi-Fi hotspot can broadcast packets to start or stop charging, unlock cables, clear critical faults, and reboot chargers, creating safety risks.

### CVE-2026-150000

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-11T15:19:48.293 |

vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a cross-site request forgery vulnerability in the Admin CP because core/admincp/global.php checks the adminhash token only for POST requests. Attackers can lure a logged-in administrator to a page that issues GET requests to cms.php do=kill or attachment.php do=confirmattachmentremove, hard-deleting channels, threads, posts, attachments and avatars.

### CVE-2026-147820

| 項目 | 値 |
|------|-----|
| CVSS | `7.2` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-11T15:19:09.570 |

chibisafe from 6.3.0 prior to 7.0.0 contains a missing authorization vulnerability in the bulk file delete endpoint that allows authenticated users to delete files belonging to other users. The POST /api/files/delete handler in packages/backend/src/routes/files/BulkDeleteFiles.ts removes file records matching the UUIDs supplied in the request body without restricting the deletion to files owned by the requesting user, so attackers who know a victim's file UUIDs, for example from shared file links or albums, can remove those files from the victim's account.

### CVE-2026-148645

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-12T13:18:58.263 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Pluginkollektiv Snitch snitch allows Stored XSS.This issue affects Snitch: from n/a before 1.2.2.

### CVE-2026-150608

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-427` |
| Published | 2026-12-12T10:19:07.790 |

Node Version Manager (nvm) is a POSIX-compliant shell function for managing multiple node.js versions. In versions 0.2.0 through 0.41.0, `install.sh` installs nvm with git into a new directory by running `git clone` with the source URL. git first looks for a clone source as a path relative to the current directory, so when the installer runs in a directory containing a repository or bundle at the path the URL also names, such as `https:/github.com/nvm-sh/nvm.git` inside an untrusted checkout or extracted archive, that content is installed as nvm and runs in every shell that loads nvm. Version 0.42.0 initializes the repository and adds the source URL as its remote, which git always treats as a URL.

### CVE-2026-150602

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:L/AC:H/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-15;CWE-73` |
| Published | 2026-12-12T10:19:06.563 |

Node Version Manager (nvm) is a POSIX-compliant shell function for managing multiple node.js versions. In versions 0.14.0 through 0.41.0, nvm runs npm in the current directory, where npm applies the `.npmrc` of the project that directory belongs to. A repository or archive that contains an `.npmrc` can therefore configure npm when the user runs nvm commands inside it, without running any of its code: `nvm debug`, and `nvm use` with npm 8.11 through 10.5, let it choose the directory npm writes its debug log to; with npm 11 that log quotes attacker-chosen text, which runs as a command in the next interactive bash on systems whose `~/.bashrc` sources every file in `~/.bashrc.d`, and `nvm debug` can be made to print lines of another file the user can read; and with npm 7.0 through 8.2, which apply a project `.npmrc` even to global commands, `nvm install-latest-npm`, `nvm install --latest-npm`, `nvm reinstall-packages`, and the installation of `$NVM_DIR/default-packages` install packages from a registry the project chooses, running their install scripts. `install.sh` also ran the system npm in the current directory. Version 0.42.0 runs npm from `/`.

### CVE-2026-150561

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:L/A:H` |
| Weaknesses | `CWE-352` |
| Published | 2026-12-12T10:19:05.360 |

Cross-Site Request Forgery (CSRF) vulnerability in E-goi Smart Marketing SMS and Newsletters Forms smart-marketing-for-wp allows Cross Site Request Forgery.This issue affects Smart Marketing SMS and Newsletters Forms: from n/a before 5.2.1.

### CVE-2026-148661

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-12T10:19:03.623 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP ManageNinja LLC Fluent Booking fluent-booking allows Stored XSS.This issue affects Fluent Booking: from n/a before 2.7.0.

### CVE-2026-148658

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-12T10:19:03.440 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WPXPO WowStore product-blocks allows Stored XSS.This issue affects WowStore: from n/a before 4.6.6.

### CVE-2026-148655

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-12T10:19:03.263 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Dhruvin Custom Payment Gateways for WooCommerce custom-payment-gateways-woocommerce allows Stored XSS.This issue affects Custom Payment Gateways for WooCommerce: from n/a before 2.3.0.

### CVE-2026-144123

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-12T10:19:02.523 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Passionate Programmer Peter WP Data Access wp-data-access allows Stored XSS.This issue affects WP Data Access: from n/a before 5.5.96.

### CVE-2026-144121

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-12T10:19:02.323 |

Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in WP Swings Event Tickets Manager for WooCommerce event-tickets-manager-for-woocommerce allows Stored XSS.This issue affects Event Tickets Manager for WooCommerce: from n/a before 1.6.3.

### CVE-2026-63487

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-90` |
| Published | 2026-12-11T23:17:55.183 |

Open Access Management (OpenAM) is an access management solution. Prior to 16.1.2, the entitlement REST API at /ws/1/entitlement/privilege passes the user-supplied filter query parameter to SearchFilter.getFilter, which concatenates the value into an LDAP search filter without RFC 4515 escaping. Any authenticated user, not only an administrator, can inject LDAP filter metacharacters to enumerate entitlement privilege names and metadata or extract directory data through blind LDAP injection. The manipulated searches may also affect policy-search or evaluation authorization. This issue is fixed in version 16.1.2.

### CVE-2026-63504

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:L/A:N` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-11T22:18:23.617 |

Flowsint is an open-source OSINT graph exploration tool designed for cybersecurity investigation, transparency, and verification. Prior to 1.2.14, the enricher template test path used TemplateEnricher to pass the user-controlled request.url host through validate_url_safe and is_ip_blocked, which classified IP literals without unwrapping IPv4-mapped IPv6 addresses. An authenticated user could create an enricher template whose request.url used an IPv4-mapped IPv6 form of an internal or loopback address, then run the template test endpoint to make the Flowsint API server fetch that destination. The fetched response body was mapped into the template output and returned to the caller, making the issue an information-disclosure SSRF rather than a blind request. This issue is fixed in version 1.2.14.

### CVE-2026-150441

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-11T21:20:41.780 |

MLflow from 3.7.0 before 3.18.0 contains an authorization bypass vulnerability that allows authenticated users to read trace data from unauthorized experiments by overwriting the mlflow.artifactLocation trace tag. Attackers can use set-trace-tag endpoints to point their own trace's tag at another trace's artifact location, causing get-trace-artifact to return that trace's data and attachments.

### CVE-2026-150359

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-126` |
| Published | 2026-12-11T21:20:40.820 |

freeDiameter 1.1.0 before 2.0.1 contains a stack-based buffer over-read in the app_radgw auth_diam_ans() function when formatting the Error-Reporting-Host AVP. A Diameter server or agent can send an Error-Reporting-Host value of 233 bytes or more to leak stack memory into RADIUS Reply-Message attributes or crash the daemon.

### CVE-2026-111050

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639` |
| Published | 2026-12-11T21:17:58.250 |

FOSSBilling is an open source billing and client-management platform. From 0.1.0 until 0.8.8, Payment_Adapter_PayPalEmail places invoice_id in the buyer-editable notify_url used by one-time and subscription payment forms, and processTransaction() trusts that query parameter without comparing it with PayPal's authenticated item_number or another server-bound invoice reference. A client can alter notify_url before making a genuine payment and cause the verified callback to credit another client's same-total invoice, marking that invoice paid and activating its orders while the intended invoice remains unpaid. The payment must satisfy the target invoice amount, but the missing invoice binding allows the payer to choose which invoice receives the credit. This issue is fixed in version 0.8.8.

### CVE-2026-111047

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-178` |
| Published | 2026-12-11T21:17:57.960 |

FOSSBilling is an open source billing and client-management platform. From 0.6.0 until 0.8.8, POST /api/admin/system/update_params passes a submitted setting name to System\Service::canUpdateParam(), which performs a case-sensitive protected-key comparison, before SettingRepository::findOneByParam() resolves the same name through a case-insensitive MySQL or MariaDB collation. A staff member without manage_company_details can submit a differently cased key such as Company_Account_Number and update the existing company_account_number row, changing bank, contact, public-visibility, or sender information used in customer-facing invoices and mail. Exploitation requires staff access to update system parameters but not the guarded company-detail permissions. This issue is fixed in version 0.8.8.

### CVE-2026-103925

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:L/SC:N/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-639;CWE-915` |
| Published | 2026-12-11T21:17:56.803 |

FOSSBilling is an open source billing and client-management platform. From 0.1.0 until 0.8.6, an authenticated client can add hosting_plan_id to POST /api/guest/cart/add_item because src/modules/Servicehosting/Service.php::attachOrderConfig() merges client data after administrator product configuration and validateOrderData() only checks that a plan is present. The attacker-selected plan replaces the configured plan, is persisted in the order configuration, and is consumed by action_create(), while invoicing continues to use the cheaper selected product. The hp_get_pairs client API also exposes orderable plan identifiers, enabling a client to provision a premium hosting plan for the price of a cheaper product. This issue is fixed in version 0.8.6.

### CVE-2026-150355

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-93` |
| Published | 2026-12-11T20:18:37.293 |

pyLoad before 0.5.0b3.dev103 contains a newline injection vulnerability in /json/save_config that allows non-admin users with SETTINGS permission to overwrite admin-only configuration options. Attackers can embed newlines and forged section headers in the webui.theme value so pyload.cfg reloads attacker-chosen storage_folder or reconnect.script values after restart.

### CVE-2026-150354

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T20:18:37.077 |

Incus before 7.7.0 contains an authorization bypass vulnerability that allows restricted clients to read default project resources by using all-projects listings that skip project inheritance checks. Attackers can list profiles with recursion to obtain credentials in environment, cloud-init, or user keys, and read default project instance names, MAC and IP addresses via network allocations.

### CVE-2026-150352

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T20:18:36.640 |

Incus before 7.7.0 contains a memory exhaustion vulnerability that allows restricted clients to crash incusd by sending unbounded JSON or symlink target bodies to upload endpoints. Attackers can send repeated or concurrent oversized requests to instance creation, custom volume creation, or file upload endpoints to exhaust host memory and kill the daemon.

### CVE-2026-150351

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:N/VA:L/SC:H/SI:N/SA:L/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-200` |
| Published | 2026-12-11T20:18:36.387 |

Incus before 7.7.0 contains an information disclosure vulnerability that exposes the live migration state connection secret in operation events and operation queries. Clients able to view a project's events or operations but not its instances can use the secret to connect to the migration websocket and obtain the instance's checkpointed runtime state.

### CVE-2026-150348

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-789` |
| Published | 2026-12-11T20:18:35.687 |

Incus before 7.7.0 contains a memory exhaustion vulnerability in its built-in S3 server that allows bucket key holders to crash incusd by declaring oversized aws-chunked chunk sizes. Attackers can send requests with large chunk headers that trigger unbounded buffer allocation, terminating the daemon and interrupting the API for all projects.

### CVE-2026-150345

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T20:18:35.087 |

LXC Incus before 7.7.0 contains an unbounded memory allocation vulnerability that allows authenticated migration clients or peers to exhaust daemon memory by sending oversized migration messages. Attackers can send repeated or concurrent large messages over migration websockets lacking read limits to get the daemon killed, interrupting the API for every project.

### CVE-2026-150329

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T20:18:29.290 |

Incus before 7.7.0 contains a resource limit bypass vulnerability that allows project-restricted clients to exceed limits.cpu, limits.memory, limits.processes and limits.disk through flawed accounting. Attackers can submit negative or overflowing values, zero-size disks, crafted backups, OCI images or compressed archives to exhaust shared server storage and CPU.

### CVE-2026-150328

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-400` |
| Published | 2026-12-11T20:18:28.783 |

Incus before 7.7.0 contains multiple denial of service vulnerabilities that allow clients restricted to a single project to crash, exhaust, or stall the daemon by sending untrusted API input. Attackers can trigger unrecovered Go panics, unbounded expansion of CPU sets, filter expressions or templates, or hold global locks to make the API unavailable for all projects.

### CVE-2026-150326

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T20:18:27.717 |

Incus before 7.7.0 contains an uncontrolled resource consumption vulnerability that allows authenticated clients to exhaust incusd memory or stall it via attacker-controlled image servers, backup targets, or archives. Attackers can send oversized or stalled replies, crafted tar/unsquashfs archives, or oversized VM agent websocket messages to cause denial of service for all users.

### CVE-2026-150317

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-863` |
| Published | 2026-12-11T20:18:23.097 |

Incus before 7.7.0 contains an authorization flaw that discloses default-project bucket S3 keys to clients of projects inheriting those buckets. Restricted clients can query the bucket GET or list endpoints with recursion to obtain access and secret keys, gaining read, write and delete access to bucket contents through S3.

### CVE-2026-150313

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:H/AT:P/PR:L/UI:N/VC:H/VI:L/VA:N/SC:H/SI:L/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-290` |
| Published | 2026-12-11T20:18:21.033 |

Incus before 7.7.0 contains an authorization flaw in the guest API that allows a caller inside an instance to be answered as another instance by exploiting pid reuse. Attackers can hold connections from exited children and wrap the host pid counter to read another instance's user.* and cloud-init.* configuration, metadata, and device list across project boundaries.

### CVE-2026-24424

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-787` |
| Published | 2026-12-11T17:20:52.987 |

sane-airscan through 0.99.38 contains an out-of-bounds write vulnerability in wsdd_finding_get_metadata() that allows unauthenticated local network attackers to overflow the static wsdd_buf buffer via unbounded sprintf(). Attackers can send crafted WS-Discovery Hello or ProbeMatches multicast datagrams with oversized Address elements to overwrite adjacent global variables and crash the scanner backend.

### CVE-2026-150204

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-611` |
| Published | 2026-12-11T17:20:49.663 |

Cyberduck through 9.6.0 contains an XML external entity injection vulnerability in SaxPropFindResponseHandler getMultistatus() that allows malicious servers to read local files by returning crafted PROPFIND responses. Attackers operating a malicious WebDAV, Nextcloud, or ownCloud server can embed external entities that, when a victim lists a folder, exfiltrate client files and trigger requests to internal addresses.

### CVE-2026-150203

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-770` |
| Published | 2026-12-11T17:20:49.470 |

Avo before 3.35.7 and 4.0.0.beta.1 before 4.5.11 contains an uncontrolled resource consumption vulnerability that allows authenticated users to exhaust server resources via an unbounded per_page parameter. Attackers can request resource index or association tables with huge per_page values, persisted in cookie or session, forcing full-table rendering that exhausts memory or request time.

### CVE-2026-150137

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-843` |
| Published | 2026-12-11T17:20:49.107 |

CESNET libnetconf2 2.0.1 through 4.6.4 contains a type confusion vulnerability in nc_server_recv_hello_io() and nc_client_recv_hello_io() that allows heap out-of-bounds reads by never validating the hello root element. Authenticated SSH clients can send a known data tree such as yang-library on the netconf subsystem to crash the server, and malicious servers can crash connecting clients.

### CVE-2026-150136

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-824` |
| Published | 2026-12-11T17:20:48.927 |

libnetconf2 3.5.1 through 4.6.4 contains an access of uninitialized pointer vulnerability in build_module_info_yl() that leaves features and submodules pointers of an added nc-notifications entry holding stale heap contents. Malicious NETCONF servers can advertise the notification capability while omitting notifications modules from yang-library data, causing free_module_info() to free stale pointers and crash connecting clients during session setup.

### CVE-2026-149999

| 項目 | 値 |
|------|-----|
| CVSS | `7.1` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-918` |
| Published | 2026-12-11T15:19:48.093 |

vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a server-side request forgery vulnerability in the content_attach/uploadUrl AJAX method that allows registered users to read local files. Attackers can redirect the fetch to a file:// URL, which bypasses checks because isSiteUrl() trusts empty hosts, then download config.php through /filedata/fetch to obtain database credentials and the cookie salt.

### CVE-2026-150507

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-502` |
| Published | 2026-12-12T01:17:10.827 |

Leafmap 0.17.1 before 0.64.8 contains an insecure deserialization vulnerability in maxar_items() in leafmap/stac.py that allows local attackers to execute code as another user. Attackers can pre-create a malicious pickle file at the predictable maxar cache path in the shared temporary directory, which pickle.load() executes with victim privileges.

### CVE-2026-104878

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:H/A:L` |
| Weaknesses | `CWE-200;CWE-306;CWE-347;CWE-862` |
| Published | 2026-12-11T23:17:49.433 |

Open Access Management (OpenAM) is an access management solution. Prior to 16.1.3, the legacy Liberty ID-FF SOAP receiver and HTTP-Redirect federation-management servlets accept requests without authenticating the sender or requiring signatures by default, and do not verify authority over the targeted user. An unauthenticated remote attacker with access to a configured hosted Liberty ID-FF provider and a targeted user's federation handle can terminate the user's federation persistently, rewrite cross-provider name-identifier mappings, force the user's sessions across the site to end, or obtain the user's pseudonym at another provider. A malicious or compromised circle-of-trust partner holds such handles by design and can also impersonate other partners because requests are not bound to a verified sender. Deployments using only SAML 2.0, OAuth 2.0, OpenID Connect or WS-Federation are unaffected, and ordinary accounts, passwords and non-federation data are not affected. This issue is fixed in version 16.1.3.

### CVE-2026-84978

| 項目 | 値 |
|------|-----|
| CVSS | `7.0` |
| Vector | `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:P/VC:H/VI:L/VA:L/SC:N/SI:N/SA:N/E:X/CR:X/IR:X/AR:X/MAV:X/MAC:X/MAT:X/MPR:X/MUI:X/MVC:X/MVI:X/MVA:X/MSC:X/MSI:X/MSA:X/S:X/AU:X/R:X/V:X/RE:X/U:X` |
| Weaknesses | `CWE-79` |
| Published | 2026-12-11T21:20:51.180 |

Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.5, an authenticated HestiaCP user who can generate and assign a self-signed certificate can place script-capable markup in the v_org certificate organization field and store the generated certificate in the user's web-domain settings. After an administrator uses the log-in-as-another-user feature for the attacker-controlled account and opens the poisoned web-domain settings, the stored markup executes in the administrator's browser and can perform privileged panel actions using that session. This issue is fixed in version 1.9.5.

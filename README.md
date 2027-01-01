# Petting Zoo — WordPress Plugin PoCs

Local, self-contained proof-of-concept labs for WordPress plugin vulnerabilities.
Most scripts spin up their own Docker stack (WordPress + MySQL), install the
target plugin at a pinned version, and demonstrate the issue end-to-end. Each
script prints a `RESULT:` line; exit 0 = confirmed.

> **Disclaimer:** These PoCs are for local lab reproduction and authorized
> security research only. Do not use them against systems you do not own or
> have explicit permission to test.

## Summary

| PoC | Plugin | Installs | Severity | Action |
|---|---|---:|---|---|
| `poc-autowp-settings-overwrite.sh` | AutoWP AI Content Writer | 900+ | Low | Rejected (below min installs) |
| `poc-apaczka-idor.sh` | Apaczka.pl WooCommerce 1.4.4 | 1,000+ | Low | Rejected (non-sensitive data) |
| `poc-e2pdf-fileread.sh` | e2pdf 2.01.02 | 10,000+ | High | Rejected (requires paid licence) |
| `poc-e2pdf-ssrf.sh` | e2pdf 2.01.02 | 10,000+ | Medium | Rejected (duplicate) |
| `poc-html5-audio-sqli.sh` | HTML5 jQuery Audio Player 2.6.2 | 1,000+ | Medium* | Not reported (out of scope) |
| `poc-iew-shopmanager-export.sh` | Product Import Export (IEW) | 70,000+ | Low | Not reported |
| `poc-mediavault-file-read.sh` | Media Vault 0.8.12 | 700+ | Low | Not reported (out of scope) |
| `poc-sirv-unauth-delete.sh` | Sirv 8.2.9 | 900+ | Low | Not reported (below min installs) |
| `poc-uwp-shortcode.sh` | UsersWP 1.2.87 | 10,000+ | Medium | Rejected (not exploitable by default) |
| `poc-uwp-svg-upload.sh` | UsersWP 1.2.87 | 10,000+ | Pending | Pending |
| `poc-wpematico-image-ssrf.sh` | WPematico | Pending | Pending | Pending |

\* Requires `NO_BACKSLASH_ESCAPES` sql_mode.

## Requirements (most scripts)
- Docker + `docker compose` v2, `curl`, `grep`, `sed`
- Some also need `python3`, `unzip`, `awk`, or `php` (noted per script)
- Outbound internet (WordPress, plugins, WP-CLI, Docker images are fetched at runtime)

---

## Scripts

### `poc-autowp-settings-overwrite.sh`
**Plugin:** `autowp-ai-content-writer-rewriter` (latest from wordpress.org)
**Class:** Broken access control / privilege escalation
A logged-in **subscriber** calls `admin-ajax.php?action=save_autowp_settings`
and overwrites the admin's stored API email + key. The handler lacks a
capability check. Demonstrates an anonymous control (blocked) vs. subscriber
overwrite (confirmed).

- Active Installs: 900+
- CVSS: N/A
- Severity: Low
- Found By: Custom WordPress-specific CodeQL query
- Triaged By: 0xEndF
- Action: Reported to PatchStack (Rejected: plugin does not reach minimum install count)

**Needs:** Docker, `curl`, `grep`, `wget`, `unzip`. Port 7000.

### `poc-apaczka-idor.sh`
**Plugin:** `apaczka-pl` 1.4.4 + WooCommerce 9.9.5
**Class:** IDOR (insecure direct object reference)
A `customer`-role account reads the `apaczka_ajax_nonce` from `profile.php`
(with WooCommerce's documented customer wp-admin access enabled via a lab
mu-plugin) and calls the `apaczka` AJAX action `download_turn_in` with an
admin-owned `order_id`, retrieving a courier shipment document it does not own.

- Active Installs: 1,000+
- CVSS: N/A
- Severity: Low
- Found By: Custom WordPress-specific CodeQL query
- Triaged By: 0xEndF
- Action: Reported to PatchStack (Rejected: data exposure is not sensitive enough)

**Needs:** Docker, `curl`, `grep`, `python3`. Port 7003.

### `poc-e2pdf-fileread.sh`
**Plugin:** `e2pdf` 2.01.02 + Contact Form 7 6.2.6
**Class:** Candidate arbitrary file read (LFI)
A visitor's CF7 form value (`[your-message]`) flows into an `e2pdf-image`
element; the plugin does an existence check on `ABSPATH . $value` then
`file_get_contents()`. A `../outside/secret.png` traversal makes the plugin
open a file outside the web root. An inotify watcher inside the container
records the `open()` event.

- Active Installs: 10,000+
- CVSS: N/A
- Severity: High
- Found By: Custom WordPress-specific CodeQL query
- Triaged By: 0xEndF
- Action: Reported to PatchStack (Rejected: exfiltration requires a paid licence)

**Needs:** Docker, `curl`, `grep`, `sed`, `python3`. Port 7004. Leaves the stack
up; removes any `wordpress:*` container publishing 7004. Shares project name
`e2pdf-poc` with `poc-e2pdf-ssrf.sh` — don't run both at once.

### `poc-e2pdf-ssrf.sh`
**Plugin:** `e2pdf` 2.01.02 + Contact Form 7 6.2.6
**Class:** Blind SSRF
A visitor submits an entity-encoded `<img src="http://internal:9999/...">`
in a CF7 field. e2pdf's `preload_img` text element calls `wp_remote_get()` on
the `<img src>` with no host check, making the server request an internal URL.
Includes an isolated control that calls the fetch helper directly.

- Active Installs: 10,000+
- CVSS: N/A
- Severity: Medium
- Found By: Custom WordPress-specific CodeQL query
- Triaged By: 0xEndF
- Action: Reported to PatchStack (Rejected: duplicate report)

**Needs:** Docker, `curl`, `grep`, `sed`, `python3`. Port 7004. Writes a `work/`
dir next to the script. Shares project name `e2pdf-poc` with
`poc-e2pdf-fileread.sh`.

### `poc-html5-audio-sqli.sh`
**Plugin:** `html5-jquery-audio-player` 2.6.2
**Class:** Unauthenticated time-based SQL injection
The `my_special_ajax_call5` AJAX action (unauthenticated) is vulnerable to SQLi
because the plugin does not use `esc_sql()`. The script sets MySQL
`sql_mode=NO_BACKSLASH_ESCAPES` to bypass magic-quotes, then demonstrates a
blind `SLEEP(3)` delay via the `trackname` parameter. Includes a default-mode
control (blocked) and a `SLEEP(0)` control.

- Active Installs: 1,000+
- CVSS: N/A
- Severity: Medium (requires `NO_BACKSLASH_ESCAPES` sql_mode)
- Found By: Custom WordPress-specific CodeQL query
- Triaged By: 0xEndF
- Action: Not reported (out of scope)

**Needs:** Docker, `curl`, `grep`, `awk`. Port 7002.

### `poc-iew-shopmanager-export.sh`
**Plugin:** `import-export-wordpress` (IEW) — see script for pinned version
**Class:** Privilege / authorization issue (shop_manager export)
Demonstrates a `shop_manager`-role account performing an export action it
should not be authorized for. See the script header for the exact chain and
expected `RESULT:` line.

- Active Installs: 70,000+
- CVSS: N/A
- Severity: Low
- Found By: Custom WordPress-specific CodeQL query
- Triaged By: 0xEndF
- Action: Not reported

**Needs:** Docker, `curl`, `grep`, plus any files noted in the script header.
(Comes from `results2/poc/`.)

### `poc-mediavault-file-read.sh`
**Plugin:** `media-vault` 0.8.12
**Class:** Unauthenticated protected-file read (path bypass)
`mgjp_mv_handle_file_request()` checks permission on the raw
`$_GET['mgjp_mv_file']` value only when its dirname starts with
`/_mediavault/`, but reads the file from a path where `..` is stripped first.
`/.._mediavault/<file>` therefore skips the check and resolves to the protected
directory. Includes a control (blocked) and a PHP-file MIME-block check.
Supports `MODE=local` (set `SITE` + `WP_LOAD`, needs `php` on host) and default
`MODE=docker`.

- Active Installs: 700+
- CVSS: N/A
- Severity: Low
- Found By: Custom WordPress-specific CodeQL query
- Triaged By: 0xEndF
- Action: Not reported (out of scope)

**Needs:** Docker, `curl`, `grep`, `sed`. Port 7003. (In local mode: `php`.)

### `poc-sirv-unauth-delete.sh`
**Plugin:** `sirv` 8.2.9 — **requires a local `sirv.zip` passed as `$1`**
**Class:** Unauthorized post/attachment deletion
A `shop_manager` saving a product with `sirv_woo_product_image=""` and
`sirv_woo_product_image_attachment_id=<victim ID>` reaches
`SirvProdImageHelper::remove_attachment()` → `wp_delete_attachment()` on an
attacker-chosen ID, with no capability check. Tests whether that deletes a
non-attachment draft or only attachments, with an admin positive control and a
subscriber negative control. Exit codes: 0 = confirmed, 1 = inconclusive,
2 = control failed.

- Active Installs: 900+
- CVSS: N/A
- Severity: Low
- Found By: Custom WordPress-specific CodeQL query
- Triaged By: 0xEndF
- Action: Not reported (install count does not meet minimum threshold)

**Needs:** Docker, `curl`, `grep`, `python3`, `unzip`, **`sirv.zip`**. Port 7005.
Usage: `bash poc-sirv-unauth-delete.sh /path/to/sirv.zip`. Writes a `work/`
dir next to the script; removes any `wordpress:*` container publishing 7005.

### `poc-uwp-shortcode.sh`
**Plugin:** UsersWP 1.2.87 (bundled as `userswp.1.2.87.zip`; also uses
`poc-uwp-shortcode.zip`)
**Class:** Shortcode-related vulnerability (see script header)
Demonstrates the UsersWP shortcode issue against a pinned UsersWP build. The
accompanying `poc-uwp-shortcode.zip` is the exploit payload/helper used by the
script. See the script header for the exact chain and expected `RESULT:`.

- Active Installs: 10,000+
- CVSS: N/A
- Severity: Medium
- Found By: CodeQL
- Triaged By: 0xEndF
- Action: Reported to PatchStack (Rejected: not exploitable in a default WP installation)

**Needs:** Docker, `curl`, `grep`, plus `userswp.1.2.87.zip` and
`poc-uwp-shortcode.zip` alongside the script. (Comes from `results2/poc/`.)

### `poc-uwp-svg-upload.sh`
**Plugin:** UsersWP 1.2.87 (bundled as `userswp.1.2.87.zip`)
**Class:** Unrestricted SVG upload (stored XSS / file upload)
Demonstrates a low-privileged UsersWP user uploading an SVG file that is
accepted where it should not be, enabling stored XSS or related impact. See the
script header for the exact role, endpoint, and expected `RESULT:`.

- Active Installs: 10,000+
- CVSS: N/A
- Severity: Pending
- Found By: Pending
- Triaged By: Pending
- Action: Pending

**Needs:** Docker, `curl`, `grep`, plus `userswp.1.2.87.zip` alongside the
script. (Comes from `results2/poc/`.)

### `poc-wpematico-image-ssrf.sh`
**Plugin:** WPematico (see script for pinned version)
**Class:** Image-fetch SSRF
Demonstrates WPematico fetching an attacker-supplied image URL server-side
(SSRF) when importing/processing content. See the script header for the exact
chain and expected `RESULT:` line.

- Active Installs: Pending
- CVSS: N/A
- Severity: Pending
- Found By: Pending
- Triaged By: Pending
- Action: Pending

**Needs:** Docker, `curl`, `grep`, plus any host tools noted in the script
header. (Comes from `results3/poc/`.)

---

## Bundled files
- `userswp.1.2.87.zip` — UsersWP 1.2.87 plugin, used by `poc-uwp-*` scripts
- `poc-uwp-shortcode.zip` — payload/helper for `poc-uwp-shortcode.sh`
- `work/` — runtime work directory created by some scripts (not source)

## Notes
- Scripts are **destructive to their own Docker project/volume** (`docker compose down -v`)
  and bind a fixed localhost port (7000–7005). Don't run two that share a port
  at the same time (notably the two e2pdf scripts on 7004).
- `poc-sirv-unauth-delete.sh` is the only one that needs a plugin zip supplied
  by you (`sirv.zip`); the rest download their plugin at runtime.
- `poc-mediavault-file-read.sh` supports a `MODE=local` non-Docker path.
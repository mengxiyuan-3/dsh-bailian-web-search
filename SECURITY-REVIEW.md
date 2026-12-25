# Security Review: DSH Bailian Web Search

**Scope:** the complete repository at review time: `README.md`, `SHA256SUMS.txt`, and the contents of `bailian-web-search-portable-1.1.0.zip`. The archive SHA-256 matched the repository manifest. The package contains readable JavaScript, PowerShell, VBScript, plugin configuration, tests, and documentation; no separate source tree or build workflow is present in this checkout.

**Overall:** no critical or high-severity issue, malicious behavior, third-party telemetry, workspace crawler, or self-updater was found. Two low-risk concerns are listed below. This is a static review of the packaged source; it does not attest to the behavior of DeepSeek Harness (DSH) or the security of DSH's credential store.

## Findings

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|---|---|---|---|---|
| 1 | ⚪ LOW | `bailian-web-search-portable/payload/server.js` | 26, 95-103, 173-200, 641-648 | The loopback control and API routes have no authentication. Control requests accept a missing `Origin` and allow `localhost` origins. A local process can read usage/status and change the search switch; if it can occupy the configured port while the relay is unavailable, it could impersonate the relay and receive DSH requests, including their Authorization header and conversation body. This requires local access; the relay binds only to `127.0.0.1`. | 8/10 |
| 2 | ⚪ LOW | `bailian-web-search-portable/install.ps1`; `SHA256SUMS.txt` | `install.ps1`: 109-123; checksum: 1 | The repository provides a SHA-256 digest, but the installer copies the extracted payload without verifying a signature or digest. There is no automatic updater, so this is a manual-install supply-chain integrity gap rather than an active update channel. | 9/10 |

## Checklist results

### Code behavior and network destinations

- No credential-file, environment-secret, browser-credential, SSH-key, clipboard, keyboard, screen-capture, or unrelated-directory collection behavior was found. No `eval`, dynamic remote code loading, obfuscated payload, reverse shell, or arbitrary command execution was found in the package.
- Runtime network destinations are fixed in `payload/server.js:34-59`:
  - `https://token-plan.cn-beijing.maas.aliyuncs.com/compatible-mode/v1/responses` — Bailian Token Plan. The host is under Alibaba Cloud's `aliyuncs.com` domain and is documented by the [Alibaba Cloud Model Studio Token Plan integration guide](https://help.aliyun.com/zh/model-studio/token-plan-integration-overview).
  - `https://api.deepseek.com/responses` — optional, documented DeepSeek API route. It is not a Bailian endpoint, but it is the intended official DeepSeek destination for the separate `DEEPSEEK_API_KEY`.
  - `http://127.0.0.1:18765` — local relay/control API only; it is not an external server.
- The remote destination is selected from a fixed route map; a caller cannot supply an arbitrary upstream host (`server.js:34-59, 519-526`). The Bailian key is sent to the Alibaba Token Plan host, not to an unrelated third party. The optional DeepSeek key is sent only on the DeepSeek route.
- DSH's request body is forwarded to the selected provider, with the route's search tool appended when enabled (`server.js:473-488`). Thus prompts or code that DSH itself includes in a request are sent to that provider as expected LLM traffic. The plugin does not independently discover or read workspace files.
- The relay forwards incoming request headers other than hop-by-hop headers (`server.js:489-497`), including `Authorization` and any other headers the caller supplies. The destination remains fixed and HTTPS is used. The package does not collect machine fingerprints or add usernames/hostnames to request bodies.

### Files, credentials, updates, and background activity

- Runtime file access is limited to the relay's own `state.json` and `events.log` (`server.js:79-93, 379-384`), plus installer-managed DSH profile files and backups (`lib/provision.cjs:233-248`). Installation copies its own payload and writes the local Node path (`install.ps1:109-147`). Uninstall intentionally restores profile backups and removes the installed plugin/package (`uninstall.ps1:93-118`); it does not encrypt or indiscriminately delete user files.
- Request logs contain model, route, status, duration, token/search counts, and similar metadata; usage fields are selected numerically rather than storing prompts or response content (`server.js:249-267, 502-516, 554-569`). The relay does not store the Authorization header. The DSH credential store is external to this repository, so its plaintext/encrypted/OS-vault storage cannot be verified here.
- No version-check, automatic download, or self-replacement logic was found. The documented installer supports manual installation/in-place updates. A repository checksum exists, but it is not checked by the installer.
- Installation registers a current-user logon task by default (`install.ps1:149-168`); it can be skipped with `-SkipAutostart`. If no saved switch state exists, search starts enabled (`server.js:79-86`). The UI exposes a switch, and the README describes the startup task and behavior (`README.md:30-33, 106-110`). The UI's 2.5-second polling is limited to the local relay (`plugin/lib/client.js:173-203`); no external analytics or background reporting was found.
- The installer runs as the current user and configures the scheduled task with `RunLevel Limited` (`install.ps1:156-161`). No broader system permission request was found.

## Remediation plan

1. **Harden the local relay boundary:** add an authenticated local IPC/control mechanism that does not rely solely on loopback or a JavaScript-visible static token. Restrict origins, validate methods/content types, and cover unauthenticated local access and relay impersonation in tests.
2. **Verify release integrity:** publish a signed release manifest or artifact attestation and verify it before installing/copying payload files. A colocated checksum alone does not authenticate the publisher.
3. **Make background behavior explicit:** consider defaulting search off and making logon startup opt-in or a clearly confirmed installation choice; retain the visible switch and document what data is sent to each selected provider.

No repository code was changed as part of the audit.

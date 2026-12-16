# Server Hardening Project Log

## Purpose and assignment scope
Cybersecurity final project: use AI as a partner to harden the student's own home server and document the process. Assignment constraints supplied by the student: only test/attack systems on their own computer; use AI only for assignments already submitted; protect the computer and credentials; review commands before approving them. Submit one PDF with a report of at least two pages, a dated 10–15 hour time log, and evidence.

## Environment (sanitized)
- Host OS: Fedora Linux on a home mini PC.
- Hosted services: a recipe application and a photo server.
- Remote administration: direct LAN SSH and SSH through a Cloudflare Tunnel.
- Sensitive detail policy: do not store hostnames, IP addresses, ports, usernames, access identities, app secrets, SSH keys, tunnel tokens, or admin credentials here. If a precise value becomes relevant, write a descriptive placeholder such as `[REDACTED: recipe app port]` or `[REDACTED: photo server admin password]`.
- Resippy and the photo server are served through Cloudflare Tunnel. The photo server also has a tailnet-only Tailscale proxy. Cloudflare Access policies and whether routes share one tunnel remain unverified.

## Proposed design direction
- Keep inbound access narrow. SSH should use a Cloudflare Access application limited to intended identities, with MFA where available, plus SSH key authentication and no direct root login. A tunnel provides connectivity but does not itself establish who is authorized.
- Keep app backends, databases, and administration interfaces private; expose only required routes. Enforce application authorization independently from network access.
- Preserve SELinux in enforcing mode. Diagnose denials and fix labels or narrowly scoped policy instead of disabling SELinux.
- Maintain Fedora, `cloudflared`, application dependencies, and container images. Verify that the Fedora release is supported and plan release upgrades.
- Run services with least privilege, separate credentials and data access, constrain mounts and resources, and do not expose a container engine socket to apps.
- Protect photo data and backups: review sharing permissions, expiration, location metadata, retention, and restoration. Keep a backup copy outside the application's control.
- Inspect firewalld and router forwarding, including IPv4, IPv6, and UPnP. Verify effective exposure instead of assuming firewall defaults cover container-published ports.

## Baseline inspection checklist
Run on the mini PC after reviewing each command. Redact sensitive output before saving or sharing it:
- `cat /etc/fedora-release`; `uname -r`
- `sudo ss -lntup`
- `systemctl list-units --type=service --state=running`
- `sudo firewall-cmd --get-active-zones`
- `sudo firewall-cmd --list-all-zones`; `sudo firewall-cmd --permanent --list-all-zones`
- `getenforce`; `sestatus`
- `sudo sshd -T`; `sudo sshd -t` (syntax validation)
- `systemctl list-timers --all`; `df -h`

Inspect locally: `/etc/ssh/sshd_config` and `sshd_config.d/`, `~/.ssh/authorized_keys`, `/etc/selinux/config`, `/etc/dnf/automatic.conf`, service/container definitions, application data permissions, router forwarding/IPv6/UPnP and firmware, Cloudflare Tunnel routes and Access policies, and backup/restore configuration. Do not paste credentials or tunnel tokens into AI chat. Review files locally for secret values before committing excerpts.

## Application review themes
- Check authorization and ownership on every backend request; test cross-account access using authorized test accounts.
- Use parameterized SQL/ORM queries, framework output escaping, CSRF protections for cookie-authenticated state changes, and secure session cookie settings.
- Validate uploads for supported content and size; use safe filenames, non-executable storage, and restrictive permissions.
- If recipe importing fetches URLs, assess SSRF controls with controlled local fixtures only.
- Use production configuration: no debug tracebacks or development server; keep secrets out of source, images, and logs.
- For the photo service, review sharing defaults, expiration/revocation, thumbnail access, metadata/location data, and backup restoration.

## Safety and change procedure
- Keep exploit demonstrations in disposable VMs or containers with synthetic data. Direct active testing only at local targets, never at BYU, pwn.college, internet systems, or the public tunnel hostname.
- Apply reviewed hardening changes to the real server manually.
- Before SSH or firewall edits, ensure local console access, retain a working session, validate SSH configuration, and confirm a new connection before closing the old session.
- Make one change at a time and capture sanitized before/after evidence, retests, and remaining limitations.

## Progress
- Planning completed in chat: architecture, baseline checklist, vulnerability themes, and a 13-hour work budget.
- Completed a sanitized Fedora baseline and narrowed broad workstation firewall port allowances, retaining LAN SSH and the observed Tailscale UDP listener. Runtime and persistent rules were checked after reload; user reported SSH, applications, and Tailscale working. See `SERVICE_INVENTORY_2026-12-08.md` for evidence.
- The user reports subsequent Wi-Fi and Ethernet issues have been fixed. Exact fixes and current connection settings have not been supplied.
- Next milestone: review router port forwarding, UPnP, IPv6 firewall, DMZ, remote administration, and firmware. Track all remaining tasks in `ToDoList.md`.

- 2026-12-14 — Completed the [Resippy source and dependency assessment](RESIPPY_SECURITY_ASSESSMENT_2026-12-14.md) at `a16bc582744c`. Both npm audit scopes identified two high-severity packages. Confirmed permission and revocation gaps by tracing the code. Existing CI passed. No live endpoint testing, app changes or time estimates were recorded. Remediation and production verification are tracked in [ToDoList.md](ToDoList.md).

- 2026-12-14 — Student confirmed the dependency-fix revision was pulled and is running on the mini PC. Repository revision `e5715610717f` updates `ws` to 8.23.0 and React Router to 7.18.7. GitHub Actions passed install, tests, build, and formatting. The installed runtime package list and effective production settings were not provided, so configuration verification remains open.

- 2026-12-15 — Draft Resippy PR #10 implements five medium findings. Local verification passed 89 tests and the production build. Production rollout is pending. The operator estimates 5–6 hours so far. The [project report](Server_Hardening_Report.pdf) records the current evidence and time shortfall.

## Proposed time budget (replace with actual dated log)
| Date | Hours | Work |
|---|---:|---|
| TBD | 1.0 | Scope and recovery preparation |
| TBD | 1.5 | Baseline inventory |
| TBD | 2.0 | Tunnel, Access, SSH, and exposure review |
| TBD | 2.0 | Host and service hardening |
| TBD | 2.0 | Application security review |
| TBD | 1.5 | Verification and restore test |
| TBD | 1.0 | Assess AI recommendations |
| TBD | 2.0 | Report and evidence PDF |
| **Planned total** | **13.0** | Replace with actual work log |

## References
- Cloudflare SSH with client-side `cloudflared`: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/use-cases/ssh/ssh-cloudflared-authentication/
- Cloudflare Tunnel routes: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/routing-to-tunnel/protocols/
- Fedora DNF5 automatic updates: https://dnf5.readthedocs.io/en/stable/dnf5_plugins/automatic.8.html
- Firewalld CLI: https://firewalld.org/documentation/man-pages/firewall-cmd.html
- Docker firewall behavior: https://docs.docker.com/engine/network/packet-filtering-firewalls/
- OWASP Authorization: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- OWASP SQL Injection Prevention: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- OWASP XSS Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- OWASP File Upload: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- OWASP CSRF Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- OWASP Docker Security: https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html

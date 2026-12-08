# Server Hardening To-Do List

Tasks live here so follow-up work stays in one place. Main lines are tasks; indented lines describe implementation. Mark a task `[✔COMPLETED]` only after it has been completed and checked. Keep sensitive values redacted using `[REDACTED: description]`.

- Gather and record the sanitized baseline details that are still missing.
  - Confirm the current Fedora release support status and available updates.
  - Re-run the active zone report and capture any missing or truncated output.
  - Inspect DNF automatic update configuration and related service units; establish the actual update process.
  - Confirm the service inventory and timer inventory remain current.
  - Record only sanitized findings in the project log; do not include credentials, hostnames, addresses, or exact ports.

- Investigate the broad workstation firewall port allowances.
  - Find the source and purpose of the high TCP/UDP port ranges in firewalld and NetworkManager configuration.
  - Identify whether Resippy, photo services, Docker, or other required software depends on them.
  - Check Fedora and application documentation and preserve a local console recovery path.
  - Propose a narrower rule only after the requirement is understood; document before/after state and verify required services still work.

- Review router and network exposure without scanning public systems.
  - Inspect router settings for IPv4 port forwarding, IPv6 inbound policy, UPnP mappings, remote administration, and firmware support.
  - Confirm whether any direct inbound route to SSH or application services exists.
  - Record conclusions with sensitive network values redacted.

- Review all remote access paths.
  - Confirm Cloudflare Access protects the SSH hostname and is limited to intended identities; check MFA and bypass rules.
  - Confirm whether Tailscale is intentionally used as another access path and review its device/user authorization and sharing settings.
  - Keep SSH authentication as a separate layer from tunnel access.
  - Do not change access rules until a verified recovery path is available.

- Harden SSH after validating recovery access.
  - Confirm a working key-based login from a second client session and local console access.
  - Assess password authentication, root login, TCP/agent/X11 forwarding, and GSSAPI settings against actual use, including Cloudflare SSH behavior.
  - Validate changes with `sudo sshd -t`, inspect effective settings with `sudo sshd -T`, and test a new connection before ending the existing session.
  - Record exact sensitive values only as `[REDACTED: ...]`.

- Review active services and disable only those proven unnecessary.
  - For services such as Avahi, Passim, CUPS, Bluetooth, desktop components, and Samba-related support, establish whether local use or dependencies require them.
  - Check listening sockets, firewalld exposure, and socket activation before making changes.
  - Change one service at a time and verify host and application behavior.

- Review host, firmware, and application updates.
  - Determine the DNF update policy and whether updates are installed automatically or manually.
  - Check the reported firmware update using the vendor-supported firmware workflow and confirm package provenance before applying it.
  - Plan update and reboot cadence; verify application and container image updates separately from host updates.

- Review container and application isolation.
  - Identify which runtime and deployment definitions are used for each app.
  - Inspect port bindings, container users, capabilities, mounts, secrets, restart policy, and resource limits without sharing secret-bearing output.
  - Keep databases private and separate app access to data; avoid mounting the Docker socket into application containers.
  - Check SELinux labeling and preserve enforcing mode.

- Review recipe and photo application security.
  - Test authorization and ownership checks with authorized test accounts, including cross-account recipe/photo access.
  - Review SQL/ORM usage, output escaping, CSRF, session cookies, upload limits and validation, production/debug settings, and secret storage.
  - If recipe URL import exists, assess SSRF defenses using local controlled fixtures only.
  - Review photo sharing defaults, link expiration/revocation, thumbnail access, location metadata, and storage permissions.

- Verify backup recovery.
  - Confirm what data is backed up, retention, destination, and whether the running apps can delete all backup copies.
  - Restore a small sample into a temporary location and verify the data and required metadata.
  - Record the process and result without exposing private photos or credentials.

- Capture evidence and maintain the project record.
  - Save sanitized before/after outputs, configuration diffs, retest results, and concise AI transcript excerpts.
  - Update `PROJECT_LOG.md` and the relevant dated baseline file when facts are verified.
  - Replace the proposed hours with actual dated time entries; ensure the final total is 10–15 hours.
  - Assemble one PDF containing the report, actual time log, and evidence.

- Assess AI recommendations for the report.
  - Record where advice matched the actual Fedora, firewalld, SSH, Cloudflare, Docker, or application configuration.
  - Note incorrect assumptions, unsafe or overbroad recommendations, and checks performed before applying changes.
  - Explain what this shows about using AI in security work.

# Server Hardening To-Do List

Use this file to track future work. Keep each task on its own main line with implementation instructions indented underneath. Append `[✔COMPLETED]` after finishing and checking a task. Record observations and evidence in the project log or dated notes and link them here when useful.

Run commands on Fedora unless a step identifies another location. Substitute values shown in angle brackets before running commands. Commands that change the system are labeled **Change**. Keep raw output local and use `[REDACTED: description]` in saved evidence. For example, use `[REDACTED: recipe app port]`, `[REDACTED: SSH hostname]`, or `[REDACTED: tunnel token]`.

- Capture the initial host, service, timer, and firewall inventory. [✔COMPLETED]
  - See [baseline observations](BASELINE_2026-12-08.md) and [corrected service and timer inventory](SERVICE_INVENTORY_2026-12-08.md).

- Fill in the remaining baseline details. [✔COMPLETED]
  - Reconfirm the Fedora release, running kernel, SELinux status, and free space on `/` and `/boot`. Check the Fedora release support status. [✔COMPLETED]
    - [December 8 evidence](BASELINE_2026-12-08.md#confirmed) records Fedora 44, SELinux enforcing, and storage headroom.
  - Compare listeners and inventory running services and socket units. [✔COMPLETED]
    - [Listener and socket evidence](SERVICE_INVENTORY_2026-12-08.md#listener-and-socket-recheck) records the comparison and socket activation findings.
  - Compare the active and default firewall zones with the original baseline and inventory installed timer unit files. [✔COMPLETED]
    - See the [timer inventory](SERVICE_INVENTORY_2026-12-08.md#timers) and [firewall confirmation](SERVICE_INVENTORY_2026-12-08.md#firewall-confirmation).
  - Confirm SELinux is enforcing and auditd is active. [✔COMPLETED]
    - The baseline confirms SELinux enforcing. The running service inventory shows `auditd.service` active.

- Narrow the broad workstation firewall allowances after identifying dependencies. [✔COMPLETED]
  - Compare runtime and permanent workstation zone rules and inspect firewalld policies. [✔COMPLETED]
    - Runtime and permanent services and port allowances matched. Docker forwarding is active. See [firewall confirmation](SERVICE_INVENTORY_2026-12-08.md#firewall-confirmation).
  - Inspect the packaged FedoraWorkstation zone and identify its RPM owner. [✔COMPLETED]
    - The packaged zone contains the broad TCP/UDP ranges. The local zone file contains the same settings with XML attributes in a different order. See [firewall confirmation](SERVICE_INVENTORY_2026-12-08.md#firewall-confirmation).
  - Compare local and packaged workstation zone files. [✔COMPLETED]
    - The only reported differences are the order of the `port` and `protocol` XML attributes. Both files contain the same settings.
  - Identify the active wired NetworkManager profile and its zone assignment. [✔COMPLETED]
    - The wired profile has no explicitly configured zone and therefore uses the default `FedoraWorkstation` zone.
  - Inventory Docker-published ports and Tailscale Serve/Funnel status. [✔COMPLETED]
    - The home page and photo server ports are bound to loopback. The Tailscale status describes the photo proxy as tailnet only. See [firewall confirmation](SERVICE_INVENTORY_2026-12-08.md#firewall-confirmation).
  - Identify services intentionally accessed directly over the LAN. [✔COMPLETED]
    - Direct LAN SSH is required. The user does not use local printing, network discovery, or file sharing. Resippy and Immich use Cloudflare Tunnel, and Immich additionally uses a Tailscale proxy.
  - Confirm the Tailscale UDP listener and retain its individual port in the runtime firewall. [✔COMPLETED]
    - The observed listener is `[REDACTED: Tailscale UDP port]`. Client port settings can change, so recheck after configuration changes.
  - Narrow the runtime workstation zone rules. [✔COMPLETED]
    - Removed broad TCP and UDP ranges and added `[REDACTED: Tailscale UDP port]` to runtime rules. The named SSH service remains allowed. The matching permanent rules were subsequently saved.
  - Verify the new runtime rules and make them persistent. [✔COMPLETED]
    - A new direct LAN SSH connection and the Tailscale-only photo route were confirmed working by the user. Cloudflare-hosted apps also worked after the runtime change. [✔COMPLETED]
    - Remove the broad TCP and UDP ranges from the permanent zone, add `[REDACTED: Tailscale UDP port]`, and compare the saved and runtime allowances. [✔COMPLETED]
    - Firewalld reload succeeded and the post-reload zone retained the narrowed rules. The user reported apps, Tailscale, and SSH working after reload. [✔COMPLETED]

- Review router and network exposure.
  - Identify the wired interface and its address types using `ip -br address`. [✔COMPLETED]
    - The wired interface has a private IPv4 address and an IPv6 link-local address. The Tailscale interface has separate VPN addresses. Values are redacted in the inventory.
  - In the router UI, inspect **Port Forwarding**, **IPv6 Firewall**, **UPnP**, **DMZ**, and **Remote Administration**. Compare configured rules and current mappings against the Fedora host.
  - Document which direct inbound routes exist in IPv4 and IPv6. If you find a rule you no longer need, save its settings for recovery before removing it in the router UI. Check firmware and remote administration settings in the router's management menu.
  - Use the router configuration and checks from your own local devices as evidence for the assignment. Redact addresses, hostnames, and port values.

- Review Cloudflare and Tailscale access paths.
  - Run `systemctl is-active cloudflared.service tailscaled.service` and `sudo journalctl -u cloudflared.service -b -n 40 --no-pager`. Review logs locally before saving excerpts.
  - In Cloudflare Zero Trust, open **Networks → Tunnels** and inspect the tunnel's routes. Match the SSH route to its origin, then open **Access → Applications** and verify that the exact published SSH hostname is covered by an application. Check the allowed identities, session duration, identity provider MFA, and any Bypass policies. Review app routes separately. For a locally managed tunnel, check `/etc/cloudflared/config.yml` or `~/.cloudflared/config.yml`. Credential files and service definitions can contain secrets. [Cloudflare SSH setup](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/use-cases/ssh/ssh-cloudflared-authentication/)
  - Run `tailscale status`, `tailscale serve status`, and `tailscale funnel status`. In the Tailscale admin console, check **Machines** and **Access controls** for the server, permitted users/devices, sharing, and routes. Serve is for tailnet access and Funnel can publish publicly. Record which workflows require Tailscale and whether either feature is configured. [Tailscale CLI](https://tailscale.com/docs/reference/tailscale-cli)
  - **Change.** Scope Access policies to intended users and devices. Check that a fresh approved session works before ending your current session. Keep only the routes required for normal administration and app use.

- Harden SSH after validating recovery access.
  - From your own client, check whether a suitable key already exists in `~/.ssh/`. If needed, create a separate key with `ssh-keygen -t ed25519 -f ~/.ssh/server-hardening_ed25519` and set a passphrase. Add only its public key to the administrator's `~/.ssh/authorized_keys` on Fedora, via the working session or local console. On Fedora, check ownership and permissions with `ls -ld ~/.ssh ~/.ssh/authorized_keys` as that account. If needed, set them with `chmod 700 ~/.ssh` and `chmod 600 ~/.ssh/authorized_keys`. Use `ssh -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -i ~/.ssh/server-hardening_ed25519 '<existing SSH alias>'` to verify a fresh login using that key. The existing alias should preserve the configured tunnel proxy.
  - Inspect `/etc/ssh/sshd_config` and `/etc/ssh/sshd_config.d/` for `Include`, `Match`, and existing authentication settings. Run `sudo sshd -T` and check `passwordauthentication`, `kbdinteractiveauthentication`, `pubkeyauthentication`, `permitrootlogin`, and forwarding settings. If a `Match` block applies, use `sudo sshd -T -C 'user=<user>,addr=<source address>,host=<source host>,laddr=<server address>,lport=<server port>'` for the relevant connection.
  - **Change.** With the working key, an open session, and console recovery, add a local drop-in under `/etc/ssh/sshd_config.d/`. Set `PermitRootLogin no` and `PasswordAuthentication no` if direct root and password login are unnecessary. Keep `KbdInteractiveAuthentication no` for a key-only plan. Consider `AllowAgentForwarding no` and `X11Forwarding no` if unused. Assess TCP forwarding against your use of `ssh -L`, `ssh -R`, and `ssh -D` before restricting it.
  - Run `sudo sshd -t` and verify the resulting settings with `sudo sshd -T` before `sudo systemctl reload sshd.service`. If an earlier setting takes precedence, fix the drop-in ordering based on the effective output. Retest key login and expected forwarding in a fresh session. Check `sudo journalctl -u sshd.service -b -n 30 --no-pager` locally. If needed, restore the previous config from the console or the open session and validate before reloading. [OpenSSH server settings](https://man.openbsd.org/sshd_config)

- Review active services and turn off those you can verify are unused.
  - Investigate `rpcbind.socket` before changing it. Run `systemctl show rpcbind.socket rpcbind.service -p Id -p ActiveState -p SubState -p UnitFileState`, `systemctl list-dependencies --reverse rpcbind.socket`, `findmnt -t nfs,nfs4`, and `systemctl is-active nfs-server.service`. Review `/etc/fstab` and whether any NFS or RPC workflow is required. Compare the unit state with `sudo ss -lntup`.
  - Start with Passim, Avahi, and CUPS from the listener inventory. For each candidate, run `systemctl show '<unit>' -p FragmentPath -p DropInPaths -p UnitFileState -p Triggers -p TriggeredBy` and `systemctl list-dependencies --reverse '<unit>'`. See `/etc/systemd/system/` for overrides and `/usr/lib/systemd/system/` for packaged units.
  - For printing, check `lpstat -p -d` if installed and `cups.socket` and `cups.path` for activation. For discovery, check `/etc/avahi/avahi-daemon.conf` and `resolvectl status`. Review **LLMNR** and **MulticastDNS** per interface before changing resolver settings in `/etc/systemd/resolved.conf.d/` or NetworkManager profiles. Keep DNS resolution and any LAN discovery you use working. For Passim, check `journalctl -u passim.service -b --no-pager` and whether local firmware or network caching workflows use it.
  - **Change.** Record which service and trigger units are enabled. Stop a verified unused service and any relevant activating units with `sudo systemctl stop '<unit>'`. Check listeners and run your usual workflows. Disable only the appropriate units for persistence with `sudo systemctl disable '<unit>'` after the temporary change succeeds.

- Establish the host, firmware, and application update routine.
  - Run `dnf check-upgrade`, `dnf advisory list --security --available`, and `dnf history list`. Check enabled repositories with `dnf repolist` and review `/etc/yum.repos.d/` locally. An available update may cause `dnf check-upgrade` to return status 100.
  - Check `rpm -q dnf5-plugin-automatic`, `systemctl list-unit-files 'dnf*timer' --no-pager`, and `systemctl status dnf5-automatic.timer --no-pager`. If present, inspect `/etc/dnf/automatic.conf` and check `sudo journalctl -u dnf5-automatic.service -n 30 --no-pager`. Also check `sudo crontab -l` and `/etc/cron.d/` for independent jobs. The baseline DNF cache timer refreshes metadata.
  - **Change.** Pick a regular manual patch window or configure the DNF5 automatic plugin. For manual patching, use `sudo dnf upgrade --refresh` in the maintenance window. If choosing automation, install `dnf5-plugin-automatic` if missing, set `apply_updates = True` under `[commands]` in `/etc/dnf/automatic.conf`, and enable `dnf5-automatic.timer` with `sudo systemctl enable --now dnf5-automatic.timer`. Confirm the service logs show successful installation and schedule any required reboot. [DNF5 automatic updates](https://dnf5.readthedocs.io/en/stable/dnf5_plugins/automatic.8.html)
  - Run `fwupdmgr get-devices` and `fwupdmgr get-upgrades`. Verify the hardware model, firmware source, release notes, power, and reboot needs. **Change.** Run `sudo fwupdmgr update` during a suitable maintenance window only after reviewing the offered updates. Check `fwupdmgr get-history` afterwards.
  - From the correct Compose project directory, run `sudo docker compose config --images` to inventory image tags. Compare against the app's release and upgrade instructions, and take appropriate backups before changes. For a compatible image update, use `sudo docker compose pull` and `sudo docker compose up -d`. For locally built services, use the project's build and deployment procedure. Verify app health and running versions afterwards.

- Review container and application isolation.
  - Check `systemctl show resippy.service -p FragmentPath -p DropInPaths -p User -p Group -p WorkingDirectory` and `systemd-analyze security resippy.service`. Use the reported paths to locate the service and source checkout. Review the service user, write access, and any additional hardening settings. Treat the score as a checklist for unit settings.
  - Run `sudo docker compose ls`, `sudo docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}'`, and `sudo docker port '<container>'`. In each active project's directory, inspect its Compose file for `ports`, `networks`, `user`, `privileged`, `cap_add`, `volumes`, and `secrets`. Use `sudo docker compose config --services` for a service list. Full inspection or rendered configs may expose environment secrets.
  - For one container at a time, run `sudo docker inspect --format 'User={{.Config.User}} Privileged={{.HostConfig.Privileged}} Caps={{json .HostConfig.CapAdd}} Restart={{.HostConfig.RestartPolicy.Name}}' '<container>'`. Inspect mounts locally with `sudo docker inspect --format '{{range .Mounts}}{{println .Type .Source .Destination .RW}}{{end}}' '<container>'`. Check for Docker socket access, broad host mounts, cross-app mounts, and avoidable write access. Some images use a root entrypoint and drop privileges later, so verify against the image documentation before changing `user`.
  - Check PostgreSQL with `sudo -u postgres psql -X -c 'SHOW listen_addresses;' -c 'SHOW hba_file;'`. Review the reported `pg_hba.conf` locally and check that each application has a suitable database role. Verify the Docker database and cache services have no unintended host port mappings.
  - Run `getenforce`, `ls -Zd '<app data directory>'`, and `sudo ausearch -m AVC -ts recent` if audit tools are installed. Review expected permissions and labels before changing mounts or access policy. After any **Change**, retest uploads, reads, and service restarts with SELinux enforcing.

- Assess the Resippy source and lockfile. [✔COMPLETED]
  - See the [December 14 assessment](RESIPPY_SECURITY_ASSESSMENT_2026-12-14.md) for pinned code evidence, advisory results, CI and limitations.

- Verify which Resippy revision and settings are deployed. [✔COMPLETED]
  - The student confirmed the updated revision is pulled and running on the mini PC. The pushed repository revision is `e5715610717f`, with `ws` 8.23.0 and React Router 7.18.7. Host-side `npm ls` and effective configuration were not provided, so those details remain unverified.
  - Read only on Fedora. Run `systemctl show resippy -p WorkingDirectory -p User -p Group -p ProtectSystem -p ProtectHome -p ReadWritePaths`. In the reported checkout, run `git rev-parse HEAD`, `git status --short` and `npm ls ws react-router --depth=0`. Compare with the assessment. If the service uses externally built assets, confirm their build revision separately.
  - Locally inspect the unit's configured env-file location and selected production settings. Record only whether production mode, HTTPS origin, exact allowed origins, closed registration, API build mode and loopback binding are in effect. In the tunnel dashboard record whether an identity policy applies to the app. Keep raw env files, hostnames, account IDs and tokens private.

- Patch and verify the Resippy dependency findings. [✔COMPLETED]
  - The student confirmed the updated source revision is deployed. GitHub Actions for `e5715610717f` passed install, tests, build, and formatting. Host package output reported earlier showed React Router 7.18.7; the student confirmed the updated revision is now running. Exact runtime `ws` output has not been supplied.
  - **Change in a local project checkout only.** Use a test branch and Node 24. Update `ws` and `react-router` to reviewed patched 8.x and 7.x releases, respectively, via `npm install --save-exact ws@<patched-8.x-version> react-router@<patched-7.x-version>`. Review `git diff -- package.json package-lock.json`.
  - Run `npm audit --package-lock-only --omit=dev` and `npm audit --package-lock-only --include=dev`, then `npm test` and `npm run build`. Check normal navigation, live shopping and revocation using synthetic local data. Record actual results. Deploy separately through the existing backup and update procedure.

- Correct Resippy sharing and revocation boundaries.
  - **Change in the app checkout.** In `server/store.ts` and `server/database.ts`, model pending household invitations and accepted membership. Verify pending and declined invites expose no store presets. Decide how existing memberships receive consent. Decide who may reshare recipes and limit returned household identifiers to the applicable audience.
  - Record source grants or freeze previously shared groceries when access ends. Add tests in `tests/households.test.ts`, `tests/shoppingLayouts.test.ts` and `tests/server.test.ts` covering direct recipe sources, private plans using formerly shared recipes, and continuing access for legitimate list collaborators. Use synthetic records on the student's own computer. Run `npm test`.

- Harden Resippy sign-in, storage and recovery.
  - **Change in the app checkout.** Separate login validation from new-password policy in `server/validation.ts`; update registration, reset prompts and UI. Verify old accounts can authenticate and choose stronger passwords. Review edge rate limits plus the application buckets in `server/app.ts`. Verify independent client budgets with a local fixture. Add privacy-preserving security-event logs.
  - Bound shopping retry storage in `server/store.ts`; preserve the documented retry behavior or version it. Measure representative snapshot size, SQLite size and retry retention using a disposable database. Add a production build guard in `src/config.ts` or build configuration so omitting the API URL cannot silently select demo mode.
  - Rehearse recovery using a disposable copy of a synthetic database. Clear sessions in the recovered copy before serving it and reconcile later password and membership changes. Verify that previously revoked sessions stay invalid and that the recipe data survive. Add these checks to `docs/DEPLOYMENT.md` and the backup verification task.

- Review photo application security.
  - In the photo app, inspect the user/admin settings, album visibility, share link expiration or revocation, and EXIF location settings. Use a disposable album to verify expected access to originals and thumbnails and inspect what metadata is included when sharing. Review the app's uploads and storage paths in its Compose mounts or deployment configuration.
  - Record pass/fail, the tested version, and any change. Redact private usernames, album names, links, and sample content from evidence.

- Verify backup recovery.
  - Identify backups for recipe data, photo originals, photo metadata and database, and deployment configuration. Check timers and cron jobs, the backup destination and retention, and who can modify or delete backups. For Immich, follow the installed version's [backup and restore instructions](https://docs.immich.app/administration/backup-and-restore/).
  - Create an isolated restore workspace with `mktemp -d`. Restore a small known file there and compare it using `sha256sum '<original file>' '<restored file>'`. Restore a database sample using the app's prescribed restore method into a disposable local database or stack with its own volumes. Confirm the target before running restore commands, then verify representative records and metadata in the restored copy.
  - Record the backup date, elapsed restore time, and recovered data types. Keep credentials and private photos out of evidence.

- Capture evidence and maintain the project record.
  - For each completed change, record the original setting, proposed change, before/after evidence, verification result, and remaining limitation. Use `diff -u '<redacted before>' '<redacted after>'` for saved config snippets. Review `git diff --cached` locally before committing evidence.
  - Put future tasks here and dated observations in `PROJECT_LOG.md` or the relevant evidence notes. Mark completed main task lines with `[✔COMPLETED]`.
  - Replace the proposed time budget with actual dated entries totaling 10–15 hours. Assemble one PDF with the report of at least two pages, the actual time log, and cited or redacted evidence.

- Assess AI recommendations for the report.
  - For a few decisions, save the AI suggestion, the host evidence or official source used to check it, and what you accepted, changed, or rejected.
  - Compare the original assumption about remote entry points with the Cloudflare and Tailscale findings. Record how you distinguished metadata refreshes from update installation and how you checked firewall exposure rather than inferring it from listeners alone.

# Corrected Service and Timer Inventory — 2026-12-08

Source: user-provided terminal output. Sensitive ports, hostnames, addresses, and account details are omitted. This records observations only; no host changes were made.

## Running services
The corrected `systemctl list-units --type=service --state=running` reports 55 units. Notable services include:

- Core host/security: `auditd`, `firewalld`, `sshd`, `systemd-journald`, `rsyslog`, `chronyd`, `smartd`.
- Applications/data: `resippy`, `postgresql`, `docker`, `containerd`.
- Remote access agents: `cloudflared`, `tailscaled`.
- Local network/discovery: `avahi-daemon`, `systemd-resolved`, `passim`, `cups`.
- Desktop/hardware components: `gdm`, `accounts-daemon`, `alsa-state`, `bluetooth`, `bolt`, `colord`, `geoclue`, `ModemManager`, `pcscd`, `udisks2`, `upower`, `wpa_supplicant`, and related desktop services.
- Other active units include ABRT components, `atd`, `crond`, `dnf5daemon-server`, `gssproxy`, `sssd-kcm`, `systemd-homed`, `systemd-machined`, `systemd-oomd`, `tuned`, and others.

A running service is not automatically a vulnerability. Mark each as required, conditionally required, or unused. Check socket activation and dependencies before disabling anything. Since this is a desktop-class Fedora install, some active services may support local interactive use.

## Listener and socket recheck

- The recheck matched all 34 network endpoint rows from the original `sudo ss -lntup` capture by transport, local address and port, and process name. The running-service count remained 55 and included active `auditd.service`.
- Loopback listeners included the recipe app, Docker-published app endpoints, PostgreSQL, CUPS, the DNS stub, chronyd, and a Cloudflare Tunnel endpoint. Wildcard bindings included SSH, Passim, Avahi, and the resolver's discovery sockets. Tailscale had TCP listeners on its VPN interface and wildcard UDP sockets. Cloudflare Tunnel also had wildcard UDP sockets. Binding scope and firewall reachability are separate observations.
- `systemctl list-sockets --all --no-pager` reported 79 entries, including local activation endpoints for Docker, CUPS, Avahi, and libvirt. `rpcbind.socket` listed wildcard IPv4 and IPv6 endpoints at `[REDACTED: RPC port]`, with no corresponding active endpoint in the `ss` capture. Its active state and any NFS dependencies remain unverified. [Systemd socket listing reference](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html#list-sockets%20%5BPATTERN%E2%80%A6%5D)
- See [ToDoList.md](ToDoList.md) for remaining checks.

## Timers
`systemctl list-timers --all --no-pager` showed seven timers: `unbound-anchor`, `systemd-tmpfiles`, `plocate-updatedb`, `dnf-makecache`, `logrotate`, `raid-check`, and `fstrim`. No `dnf5-automatic.timer` or equivalent update-install timer appears in this output. This is not conclusive proof that updates are never installed: inspect the associated services, DNF configuration, other schedulers, and manual update practice.


The December 8 `systemctl list-unit-files --type=timer --no-pager` recheck listed 18 unit files. `dnf-makecache.timer` is enabled and `dnf5-makecache.timer` is an alias. The cache timer refreshes repository metadata. No DNF automatic installation timer appeared in this inventory. The `cloudflared-update.timer`, `fwupd-refresh.timer`, and `podman-auto-update.timer` entries were disabled. Updates may still be installed manually or through another scheduler. The update routine remains a separate task in [ToDoList.md](ToDoList.md).

## Firewall confirmation
The December 8 recheck matched the original zone assignment. `FedoraWorkstation` is the default and is assigned to the wired interface `[REDACTED: wired interface]`. The `docker` zone is assigned to three Docker bridges `[REDACTED: Docker bridge interfaces]`.

The permanent workstation zone confirms allowance of SSH, DHCPv6 client, Samba client, and broad TCP/UDP high-port ranges `[REDACTED: broad workstation firewall port ranges]`. Active-zone output previously showed the same workstation zone assigned to the physical network interface, and Docker zone assigned to container bridges. Investigate the source and intended purpose of the broad range before making a change. Do not remove it without understanding application and container requirements and confirming local console recovery.

The runtime and permanent workstation zone recheck confirmed matching services and broad TCP/UDP allowances `[REDACTED: workstation firewall port ranges]`. The wired interface appears in runtime output and no explicit interface appears in permanent zone output. The wired NetworkManager profile was later confirmed to inherit the default zone. The active `docker-forwarding` policy accepts forwarding from any ingress zone to the Docker zone. Active `allow-host-ipv6` accepts specified IPv6 control messages. Gateway policies listed as disabled, and the libvirt policies were shown but not marked active. This output alone does not establish external reachability of a container. Review published ports, Docker networking, and host/router rules together.

The packaged FedoraWorkstation zone shipped by the `firewalld` RPM contains the broad workstation TCP and UDP ranges `[REDACTED: workstation firewall port ranges]`. A local `/etc/firewalld/zones/FedoraWorkstation.xml` and an `.old` file also exist. The active local zone file was compared with the packaged file. The only differences were XML attribute order for the port entries, and the settings were equivalent. The `.old` file was not inspected. The active NetworkManager connection inventory shows a wired profile, a Tailscale interface, and Docker bridges. The wired profile has a blank `connection.zone`, so it inherits the default `FedoraWorkstation` zone. [Firewalld zone configuration](https://firewalld.org/documentation/zone/use-of-zones)

The Docker container inventory shows two host-published web endpoints bound to loopback, `[REDACTED: home page port]` and `[REDACTED: photo server port]`. The photo database and cache report container ports without host publishing in this output. Tailscale lists the server and two other devices, and both Serve and Funnel status output describe the photo server proxy as `tailnet only`, targeting a loopback endpoint. Hostname, addresses, ports, and account identity are redacted. Review Tailscale ACLs and the current status before concluding which identities can reach the photo app. Docker port listings do not establish isolation from other containers or routing via alternate paths.

The user confirmed direct LAN SSH access. The recipe app and photo app are served through Cloudflare Tunnel at `[REDACTED: recipe app hostname]` and `[REDACTED: photo app hostname]`. The photo app also has the previously observed tailnet-only Tailscale proxy. The user confirmed they do not use local printing, network discovery, or file sharing.

On December 8, the user removed the broad workstation TCP and UDP port ranges from the **runtime** firewall and allowed the observed Tailscale UDP port `[REDACTED: Tailscale UDP port]`. The runtime zone still allowed SSH, DHCPv6 client, and Samba client. The user reported the Cloudflare apps and SSH working after the change, and subsequently confirmed a new direct LAN SSH connection and the Tailscale-only photo route work. The user then removed the broad ranges from the permanent zone, added `[REDACTED: Tailscale UDP port]`, and confirmed runtime and permanent service and port allowances matched. Firewalld reload returned success, and the post-reload zone showed the narrowed rules with SSH and `[REDACTED: Tailscale UDP port]` allowed. The user reported apps, Tailscale, and SSH working after reload. No claim has been made about access paths outside this host firewall.

A later `ip -br address` snapshot showed the wired interface up with a private IPv4 address `[REDACTED: LAN IPv4 address]` and a link-local IPv6 address `[REDACTED: LAN link-local IPv6 address]`. No global IPv6 address appeared on that interface in this snapshot. Tailscale had separate VPN addresses `[REDACTED: Tailscale addresses]`, Docker bridges had private addresses, and Wi-Fi was down. Router forwards, IPv6 policy, UPnP, and other devices remain unverified.

## Current assessment and next checks
1. Retain SELinux enforcing and auditd; these are positive baseline controls.
2. Determine whether the broad firewall range is intentional (for example, a locally configured application or network-sharing setup) and whether it is needed on the physical interface. Identify the configuration source (firewalld zone files, NetworkManager zone assignment, and app docs) before modifying.
3. Identify which desktop/hardware and discovery services are required on this server. Check firewalld exposure, not just service activity. Consider disabling only services demonstrably unused.
4. Confirm Tailscale is an intended remote-access path and inspect its access policy; treat it as an additional path alongside Cloudflare.
5. Review SSH password authentication and forwarding settings. Preserve the working tunnel and console recovery path; confirm key login before any authentication change.
6. Determine update policy from DNF config and service units; schedule regular updates/reboots if automatic installation is not intended.
7. Verify router port forwards and IPv6 policy locally in the router UI. No public scan has been performed or recommended.
8. Gather sanitized container configuration, including published bindings, users, mounts, capabilities, and restart policy; avoid sharing rendered configs that include secrets.

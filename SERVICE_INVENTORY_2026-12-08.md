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

## Timers
`systemctl list-timers --all --no-pager` showed seven timers: `unbound-anchor`, `systemd-tmpfiles`, `plocate-updatedb`, `dnf-makecache`, `logrotate`, `raid-check`, and `fstrim`. No `dnf5-automatic.timer` or equivalent update-install timer appears in this output. This is not conclusive proof that updates are never installed: inspect the associated services, DNF configuration, other schedulers, and manual update practice.

## Firewall confirmation
The permanent workstation zone confirms allowance of SSH, DHCPv6 client, Samba client, and broad TCP/UDP high-port ranges `[REDACTED: broad workstation firewall port ranges]`. Active-zone output previously showed the same workstation zone assigned to the physical network interface, and Docker zone assigned to container bridges. Investigate the source and intended purpose of the broad range before making a change. Do not remove it without understanding application and container requirements and confirming local console recovery.

## Current assessment and next checks
1. Retain SELinux enforcing and auditd; these are positive baseline controls.
2. Determine whether the broad firewall range is intentional (for example, a locally configured application or network-sharing setup) and whether it is needed on the physical interface. Identify the configuration source (firewalld zone files, NetworkManager zone assignment, and app docs) before modifying.
3. Identify which desktop/hardware and discovery services are required on this server. Check firewalld exposure, not just service activity. Consider disabling only services demonstrably unused.
4. Confirm Tailscale is an intended remote-access path and inspect its access policy; treat it as an additional path alongside Cloudflare.
5. Review SSH password authentication and forwarding settings. Preserve the working tunnel and console recovery path; confirm key login before any authentication change.
6. Determine update policy from DNF config and service units; schedule regular updates/reboots if automatic installation is not intended.
7. Verify router port forwards and IPv6 policy locally in the router UI. No public scan has been performed or recommended.
8. Gather sanitized container configuration, including published bindings, users, mounts, capabilities, and restart policy; avoid sharing rendered configs that include secrets.

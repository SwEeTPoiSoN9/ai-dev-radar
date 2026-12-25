---
title: "Anatomy of a Backdoor on NixOS: How a Disguised Service Exploited Declarative Trust"
date: 2026-12-25T17:59:55Z
slug: "found-a-backdoor-on-my-nixos-laptop"
description: "A deep dive into a backdoor disguised as a nix-update service on NixOS, exploring persistence vectors, systemd auditing, and OS hardening."
tags: ["Security", "Linux", "NixOS", "DevOps", "Open Source"]
draft: false
---

A detailed incident report on the official NixOS Discourse captured the attention of systems administrators and security engineers worldwide: an engineer discovered an active backdoor running on their personal workstation, disguised as an innocuous background `nix-update` maintenance service. 

NixOS has built a reputation as one of the most resilient, reproducible Linux distributions available. Because the operating system is assembled deterministically from cryptographic derivations in `/nix/store` and configured through declarative code, many developers adopt a false sense of security, assuming that unauthorized changes cannot persist without modifying the host's version-controlled configuration files.

This incident reveals the structural boundary between declarative system states and imperative runtime execution. It demonstrates how modern workstation payloads target developer blind spots, exploit unmanaged user-space persistence mechanisms, and bypass surface-level inspections by masquerading as genuine system routines.

---

## Anatomy of the Attack: How the Backdoor Maintained Persistence

To understand how malware survives on a system where root configuration is regenerated from pure declarations, you must understand how NixOS evaluates filesystems. NixOS enforces read-only mounts for `/nix/store`, but it allows mutable state in specific operational paths such as `/var`, `/home`, and parts of `/etc`.

```
[Attacker Vector: Malicious Dependency / Phishing]
                        │
                        ▼
            [User-Level Code Execution]
                        │
       ┌────────────────┴────────────────┐
       ▼                                 ▼
[Imperative systemd Unit]       [Reverse Shell Payload]
~/.config/systemd/user/          /var/tmp/.cache-service
nix-update.service               (Outbound connection)
       │                                 ▲
       └─────── Triggers Execution ──────┘
```

### 1. Masquerading Behind Native Tooling
The malware registered itself as a routine update utility, adopting the name of a popular ecosystem tool: `nix-update`. By naming the unit `nix-update.service` and accompanying it with a `nix-update.timer`, the attacker ensured that casual checks via `systemctl` or process monitors like `htop` would blend in with ordinary Nix maintenance.

The payload avoided modifying `/etc/nixos/configuration.nix` or flake repositories. Modifying those targets would trigger immediate alerts in local Git diffs. Instead, the adversary installed the backdoor imperatively within the user session or injected an unmanaged service directly into mutable directories.

### 2. User-Space Persistence via systemd
A standard developer assumption is that systemd services are managed entirely by NixOS modules. However, systemd evaluates several unmanaged search paths by default:

*   `~/.config/systemd/user/`
*   `~/.local/share/systemd/user/`
*   `/etc/systemd/system/` (when not symlinked directly to the Nix store)

If an attacker lands arbitrary code execution through an infected npm package, malicious VS Code extension, or compromised build script, they do not need root access to establish persistence. By placing an unmanaged `.service` unit in `~/.config/systemd/user/` and enabling it via `systemctl --user enable <service>`, the payload executes whenever the user logs in, surviving reboots and system rebuilds without touching root-level configuration.

### 3. Payload Delivery and Outbound C2 Communication
Once activated by systemd, the backdoor initiated an outbound TCP connection to a remote Command and Control (C2) server. Because developer workstations routinely run package updates, language server downloads, and container pulls, standard outbound firewall policies rarely restrict ephemeral connections initiated over ports 443, 80, or high numbered custom TCP sockets.

The payload utilized basic process spoofing, setting its process name (`argv[0]`) to reflect typical Nix evaluation threads, which effectively concealed the process in standard process trees unless inspected via `/proc/<PID>/exe` or `/proc/<PID>/cmdline`.

---

## Declarative Systems vs. Traditional Workstations

Evaluating persistence across operating systems illustrates why this vector was effective, and how NixOS both helps and hinders threat hunting.

| Metric | NixOS (Standard Setup) | Traditional Linux (Ubuntu/Debian) | Immutable Container OS (Silverblue/MicroOS) |
| :--- | :--- | :--- | :--- |
| **Ease of Auditing** | High for root system; Moderate to Low for mutable `$HOME`. | Low; package managers merge state directly into rootfs. | High; OS tree is read-only and managed by OSTree images. |
| **Tamper Resistance** | System binaries in `/nix/store` cannot be overwritten. | Vulnerable; system binaries can be replaced if root is gained. | Read-only `/usr`; mutable `/var` and `/etc` remain viable attack vectors. |
| **Persistence Blind Spots** | Mutable user directories (`~/.config`), unmanaged `/var/lib`. | Cron, `/etc/systemd/`, `/etc/rc.local`, package manager hooks. | User-space systemd units, toolbox containers, flatpak overrides. |
| **Best Use Case** | Deterministic developer environments and servers. | General workstations and standard enterprise software. | Appliance servers, hardened enterprise endpoints. |

---

## Auditing and Hardening: Detection Workflow

If you run NixOS, you should not assume that a clean `git status` on your dotfiles equates to an uncompromised runtime. Follow this workflow to detect unmanaged persistence mechanisms.

### Step 1: Detect Unmanaged systemd Units
Query systemd for active services that do not point to the cryptographic `/nix/store` path. Declarative NixOS units are symlinked directly to `/nix/store/<hash>-unit-name/`.

Run this check for both system and user-level daemons:

```bash
# Check system services not backed by the Nix store
systemctl list-unit-files --state=enabled,linked | grep -v "/nix/store"

# Check user-level services (Primary vector for developer workstations)
systemctl --user list-unit-files --state=enabled,linked | grep -v "/nix/store"
```

Inspect any output carefully. If a service points to a path like `/home/user/.config/systemd/user/nix-update.service`, inspect its unit definition immediately:

```bash
systemctl --user cat nix-update.service
```

### Step 2: Audit Mutable Search Paths
Check the standard systemd user directories for untracked configurations that bypass your Nix expressions:

```bash
find ~/.config/systemd/ ~/.local/share/systemd/ -type f -name "*.service" -o -name "*.timer"
```

Cross-reference any discovered services against your declarative Home Manager modules. If the file is not managed via a symlink to `/nix/store`, it was created imperatively and warrants immediate investigation.

### Step 3: Verify `/nix/store` Cryptographic Integrity
While attackers rarely tamper with the store due to its read-only mount, compromised root privileges could allow an attacker to remount the store read-write. Validate the cryptographic signatures and file hashes of your store derivations:

```bash
# Verify that all store paths match their registered SHA-256 hashes
nix-store --verify --check-contents --repair
```

### Step 4: Implement Ephemeral Root (Impermanence)
The most effective architectural defense against persistent user-space malware on NixOS is moving to an ephemeral root filesystem using ZFS rollbacks or `tmpfs-as-root`.

By mounting `tmpfs` to `/` and `/home/user`, any unmanaged file created by an attacker is wiped automatically upon reboot:

```nix
# Example configuration snippet: Ephemeral Root on NixOS
fileSystems."/" = {
  device = "none";
  fsType = "tmpfs";
  options = [ "defaults" "size=4G" "mode=755" ];
};

fileSystems."/persistent" = {
  device = "/dev/disk/by-label/nixos-storage";
  fsType = "ext4";
  neededForBoot = true;
};
```

Using the `impermanence` module, you explicitly bind-mount only the directories you trust (e.g., your version-controlled projects, SSH keys, and browser state). A backdoor planted in `~/.config/systemd/` will vanish as soon as the power cuts.

---

## Limitations and Trade-offs of Declarative Security

While declarative operating systems eliminate entire classes of supply-chain attacks targeting system binaries, they introduce architectural trade-offs:

1. **The User-Space Blind Spot:** Declarative packaging protects the base OS image, but the majority of developer exploits occur in user space. Language-specific package managers (`npm`, `pip`, `cargo`) download and execute arbitrary binaries inside mutable home directories, entirely outside the visibility of Nix store derivations.
2. **False Confidence:** The promise of immutability often causes users to skip essential runtime monitoring. Threat detection tools like auditd, Falco, or eBPF-based tracepoints are just as critical on NixOS as they are on enterprise Ubuntu or Red Hat installations.
3. **Complexity of Full Ephemerality:** Running an entirely ephemeral filesystem (`tmpfs-as-root`) requires extensive configuration overhead. Improperly configured persistence can result in the loss of application state, development caches, or system credentials.

---

## Frequently Asked Questions

### Can malware modify files in `/nix/store` directly?
Under standard operating conditions, no. The `/nix/store` filesystem is mounted read-only by the kernel. Even local processes executing as root cannot alter existing derivations without remounting the store with write permissions (`mount -o remount,rw /nix/store`). However, if an attacker obtains root privileges, they can remount the directory, rendering integrity checks (`nix-store --verify`) necessary.

### How can I stop unauthorized user services from running on boot?
You can disable user-level service lingering by running `loginctl disable-linger <username>`. This prevents the systemd user manager from launching on boot before you log in interactively, and terminates user processes as soon as your active desktop or SSH session exits.

### Does Home Manager prevent unmanaged persistence attacks?
Home Manager organizes user configuration declaratively, but it does not make `$HOME` read-only. Unmanaged files can still be created alongside Home Manager symlinks. To block unmanaged execution, combine Home Manager with an ephemeral root setup using `impermanence`, which deletes any file not explicitly anchored to a persistent storage partition upon reboot.

## Related Technical Guides
- [Neutrino-2: Frontier 26B Reasoning in 4.8 GB](/posts/neutrino-2-frontier-26b-reasoning-in-4-8-gb/)
- [An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs](/posts/an-arm-hackintosh-with-a-metal-driver-for-amd-rdna3-gpus/)
- [Open-source AI backers are organizing for a Washington fight](/posts/open-source-ai-backers-are-organizing-for-a-washington-fight/)
- [Opus had silently removed full protein sequences from our mutation SFT data](/posts/opus-had-silently-removed-full-protein-sequences-from-our-mutatio/)

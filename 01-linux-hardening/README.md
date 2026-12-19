# Lab 01: Linux Hardening

**Status:** Complete
**Result:** Lynis hardening index **63 → 78** (+15), firewall active, no services exposed to the network, SSH restricted to key-only logins from a single host.

## Goal

Take a fresh Ubuntu desktop install and harden it the way you would before putting a machine on a real network. Measure it first, make one change at a time, verify each change, and measure again at the end.

## Setup

| Item | Details |
|---|---|
| Host | MacBook Pro (Apple M5 Pro), macOS |
| Hypervisor | UTM (QEMU, ARM64 virtualization), shared network `192.168.64.0/24` |
| Target | Ubuntu 26.04.1 LTS (ARM64), fresh install, fully updated |
| VM address | `192.168.64.2` |
| Admin workstation | The Mac host, `192.168.64.1` (UTM gateway) |
| Audit tool | Lynis 3.1.6 |

```
  Mac host (192.168.64.1)
       │  SSH, key only
       ▼
  ┌──────────── ufw: deny incoming ────────────┐
  │  Ubuntu VM (192.168.64.2)                  │
  │  allow 22/tcp from 192.168.64.1 only       │
  └────────────────────────────────────────────┘
```

## Results at a Glance

| Measure | Before | After |
|---|---|---|
| Lynis hardening index | 63 | **78** |
| Firewall | Inactive | Active, default deny inbound |
| Services listening on the network | 1 (avahi, UDP 5353) | 0, plus SSH reachable from one host |
| SSH login methods | n/a (not installed) | Public key only; passwords rejected |
| Brute-force protection | None | fail2ban (3 failures in 10 min = 1 h ban) |
| Malware scanner | None | rkhunter |
| Lynis warnings | 0 | 0 |

## Steps

### 1. Baseline audit

```bash
sudo apt install lynis -y
sudo lynis audit system --quick
sudo ufw status
sudo ss -tulpn
```

Baseline: **hardening index 63** (248 tests), firewall `[X]`, intrusion software `[X]`, malware scanner `[X]`. `ufw status` returned `Status: inactive`.

`ss -tulpn` showed what was listening. The address column tells you who can reach each port: `127.0.0.x` / `[::1]` is local only, while `0.0.0.0` / `[::]` is reachable from the network.

| Process | Port | Bound to | Reachable from network? |
|---|---|---|---|
| systemd-resolved (DNS) | 53 | 127.0.0.53 / 127.0.0.54 | No |
| chronyd (time sync) | 323/udp | 127.0.0.1, ::1 | No |
| cupsd (printing) | 631/tcp | 127.0.0.1, ::1 | No |
| **avahi-daemon (mDNS)** | **5353/udp** | **0.0.0.0, [::]** | **Yes** |

### 2. Remove the network-facing service

The only network-reachable service was avahi (mDNS/zero-config discovery), which a lab VM doesn't need.

```bash
sudo systemctl disable --now avahi-daemon.service avahi-daemon.socket
sudo systemctl stop avahi-daemon.socket
systemctl is-active avahi-daemon.socket   # inactive
sudo ss -tulpn                            # 5353 no longer listed
```

Lesson: avahi is **socket-activated**. Disabling the service alone leaves the socket listening, and the socket can start the service again on demand. Both units have to be stopped.

### 3. Host firewall (ufw)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
```

### 4. Automatic security updates

`unattended-upgrades` was already present on Ubuntu Desktop. I verified it instead of assuming:

```bash
systemctl status unattended-upgrades --no-pager      # enabled, active (running)
cat /etc/apt/apt.conf.d/20auto-upgrades
systemctl list-timers 'apt-daily*' --no-pager
```

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Both `apt-daily.timer` (refresh package lists) and `apt-daily-upgrade.timer` (install updates) had upcoming runs scheduled.

### 5. SSH with key-only authentication

**Install the server and allow one host through the firewall:**

```bash
sudo apt install openssh-server -y
sudo ufw allow from 192.168.64.1 to any port 22 proto tcp comment 'SSH from Mac only'
```

```
[ 1] 22/tcp    ALLOW IN    192.168.64.1    # SSH from Mac only
```

**Generate a dedicated key on the Mac and install it on the VM:**

```bash
# on the Mac
ssh-keygen -t ed25519 -C "robert-homelab" -f ~/.ssh/homelab_ed25519   # with a passphrase
ssh-copy-id -i ~/.ssh/homelab_ed25519.pub bob@192.168.64.2
ssh -i ~/.ssh/homelab_ed25519 bob@192.168.64.2
```

On the first connection I verified the host key fingerprint shown by the client against the VM's own key (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`) before accepting it.

**Harden the SSH server** with a drop-in file in `/etc/ssh/sshd_config.d/01-hardening.conf`:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
MaxAuthTries 3
AllowUsers bob
X11Forwarding no
AllowTcpForwarding no
AllowAgentForwarding no
LogLevel VERBOSE
MaxSessions 2
TCPKeepAlive no
ClientAliveCountMax 2
Banner /etc/issue.net
```

```bash
sudo sshd -t                     # config syntax check, no output = OK
sudo systemctl restart ssh
```

I kept an existing SSH session open while changing the config, so a mistake couldn't lock me out.

The file is named `01-` on purpose. sshd uses the **first** value it reads for most options, and drop-ins load alphabetically, so a lower number wins over files like `50-cloud-init.conf` that can re-enable password logins.

**Proof that password logins are refused:**

```bash
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password bob@192.168.64.2
```

```
bob@192.168.64.2: Permission denied (publickey).
```

### 6. Additional hardening (from Lynis suggestions)

**Legal banner** (BANN-7126 / BANN-7130):

```bash
echo "Authorized access only. All activity may be monitored and reported." | sudo tee /etc/issue /etc/issue.net
```

It shows before authentication on every SSH connection.

**fail2ban** (DEB-0880), with `/etc/fail2ban/jail.local`:

```
[sshd]
enabled = true
backend = systemd
maxretry = 3
findtime = 10m
bantime = 1h
```

```
Status for the jail: sshd
|- Filter
|  `- Journal matches:  _SYSTEMD_UNIT=ssh.service + _COMM=sshd
`- Actions
   |- Currently banned: 0
```

**Kernel parameters** (KRNL-6000), in `/etc/sysctl.d/99-hardening.conf`:

```
kernel.kptr_restrict = 2
kernel.sysrq = 0
kernel.unprivileged_bpf_disabled = 1
net.core.bpf_jit_harden = 2
fs.protected_fifos = 2
fs.suid_dumpable = 0
net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.default.log_martians = 1
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.all.send_redirects = 0
```

Applied with `sudo sysctl --system`.

**Tooling and permissions** (HRDN-7230, PKGS-7370, PKGS-7394, DEB-0280):

```bash
sudo apt install -y --no-install-recommends rkhunter debsums apt-show-versions libpam-tmpdir
sudo chmod 750 /etc/sudoers.d
```

### 7. Final audit

```bash
sudo lynis audit system --quick
sudo grep -E "hardening_index|malware_scanner|firewall_active" /var/log/lynis-report.dat
```

```
malware_scanner[]=rkhunter
malware_scanner_installed=1
firewall_active=1
hardening_index=78
```

## Findings

| # | Finding | Risk | Fix | Verified by |
|---|---|---|---|---|
| 1 | No host firewall running | Medium | ufw: default deny inbound, allow outbound | `ufw status verbose` |
| 2 | avahi-daemon listening on UDP 5353 on all interfaces | Low | Disabled the service and its socket | `ss -tulpn` |
| 3 | SSH (once installed) open to any host, password logins allowed | High | Key-only auth, root login off, AllowUsers, firewall limited to one source IP | Password login returns `Permission denied (publickey)` |
| 4 | No brute-force protection | Medium | fail2ban sshd jail | `fail2ban-client status sshd` |
| 5 | Several kernel parameters below the hardening profile | Low | sysctl drop-in | `sysctl --system` output, Lynis re-scan |
| 6 | No malware/rootkit scanner | Low | rkhunter | Lynis `malware_scanner_installed=1` |
| 7 | No legal login banner | Low | `/etc/issue`, `/etc/issue.net`, sshd `Banner` | Banner shown on SSH connect |

## What I Learned

- **Measure before and after.** A baseline turns "I ran some commands" into evidence.
- **A score is a guide, not the whole story.** Installing SSH only moved the score from 63 to 66, even though key-only auth plus a single-source firewall rule was the most important change in the lab.
- **Bound address matters as much as port number.** `127.0.0.1:631` and `0.0.0.0:5353` look similar in a list, but only one of them is reachable from the network.
- **Socket activation.** On modern Ubuntu, both SSH and avahi are started by systemd sockets. Stopping a service doesn't necessarily close its port.
- **sshd drop-in order.** The first value wins, so file naming affects which settings take effect.
- **Never lock yourself out.** Keep a working session open, run `sshd -t` before restarting, and test from a second session.
- **Troubleshooting notes:**
  - Pasting into the VM console added bracketed-paste markers (`^[[200~`) that broke commands. Typing directly, or working over SSH from the host terminal, fixed it.
  - `fail2ban-client status` failed right after a restart because the daemon hadn't created its socket yet. A short wait resolved it.

## Next Steps

Remaining Lynis suggestions to look at later:

- GRUB bootloader password (BOOT-5122)
- auditd and process accounting (ACCT-9622, ACCT-9628)
- File integrity monitoring, e.g. AIDE (FINT-4350)
- Stricter default umask of 027 (AUTH-9328) and password aging policy (AUTH-9286)
- Per-service systemd sandboxing (BOOT-5264)
- Remote log shipping, covered in [Lab 05](../05-log-monitoring/) (LOGG-2154)

## References

- [Lynis](https://cisofy.com/lynis/)
- [Ubuntu Server docs: firewall (ufw)](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
- [OpenSSH `sshd_config` manual](https://man.openbsd.org/sshd_config)
- [fail2ban](https://github.com/fail2ban/fail2ban)

# Linux Server Hardening & Administration

A practical runbook documenting the setup and hardening of a production Linux server — covering user management, access control, shared directory permissions, SSH hardening, intrusion prevention, and system monitoring.

---

## Table of Contents

- [Overview](#overview)
- [1. User Management](#1-user-management)
- [2. Shared Directory with ACL Permissions](#2-shared-directory-with-acl-permissions)
- [3. SSH Hardening](#3-ssh-hardening)
- [4. Fail2ban — Intrusion Prevention](#4-fail2ban--intrusion-prevention)
- [5. System Monitoring with Beszel](#5-system-monitoring-with-beszel)
- [Outcome](#outcome)

---

## Overview

**Goal:** Eliminate direct root access, enforce least-privilege principles, harden the attack surface, and establish real-time visibility into server health.

---

## 1. User Management

**Problem:** The server was initially accessed directly as `root`, which is a security risk — any mistake or compromised session has full system privileges.

**Solution:** Create individual user accounts with `sudo` access only when needed.

```bash
# Create a new user
useradd [username] -m -s /bin/bash

# Grant sudo privileges
usermod -aG sudo [username]

# Verify group membership
groups [username]
```

**Why this matters:**
- Each user is accountable for their own actions (audit trail via `/var/log/auth.log`)
- A compromised user account can't immediately damage the whole system
- Root login over SSH is disabled entirely (see SSH Hardening section)

---

## 2. Shared Directory with ACL Permissions

**Problem:** Multiple users needed access to a common directory, but default Unix permissions (`chmod`) don't handle mixed-user scenarios cleanly.

**Solution:** Use a shared group and `setgid` so new files automatically inherit the correct group.

```bash
# Create the shared group and directory
groupadd teamshare
mkdir /srv/shared

# Assign group ownership
chown root:teamshare /srv/shared

# Set permissions:
# 2770 = setgid bit + rwx for owner + rwx for group + no access for others
chmod 2770 /srv/shared

# Add users to the shared group
usermod -aG teamshare [username_1]
usermod -aG teamshare [username_2]

# Verify
ls -ld /srv/shared
```

**What the setgid bit does:** Any file or subdirectory created inside `/srv/shared` automatically inherits the `teamshare` group — so all members can read and write each other's files without manual `chown`.

**Optional: Fine-grained ACLs**

```bash
# Install ACL tools if not present
apt install acl

# Give a specific user read-only access to the shared dir
setfacl -m u:bob:r-x /srv/shared

# View current ACL rules
getfacl /srv/shared
```

---

## 3. SSH Hardening

**Problem:** Default SSH configuration allows root login and runs on the well-known port 22, making it a high-value target for automated scanners and brute-force bots.

**Configuration file:** `/etc/ssh/sshd_config`

### Changes applied

```bash
# 1. Disable root login over SSH
PermitRootLogin no

# 2. Move SSH off the default port (reduces automated scan noise)
Port [changed_sshd_portnumber]

# 3. Allow only specific users (whitelist approach)
AllowUsers [user1] [user2]

# 4. Disable password authentication — key-based only (recommended)
PasswordAuthentication no
PubkeyAuthentication yes

# 5. Reduce the login grace period
LoginGraceTime 30

# 6. Limit authentication attempts per connection
MaxAuthTries 3
```

### Apply the changes

```bash
# Test config for syntax errors before restarting
sshd -t

# Restart the SSH daemon
systemctl restart sshd

# Verify it's listening on the new port
ss -tlnp | grep sshd
```

> **Important:** Always keep a second active SSH session open when changing the SSH port or restarting `sshd`. If something goes wrong, you won't lock yourself out.

---

## 4. Fail2ban — Intrusion Prevention

**Problem:** Even with strong passwords and SSH hardening, bots constantly attempt to brute-force login credentials. These show up clearly in `/var/log/auth.log`.

**Solution:** Fail2ban monitors log files and automatically bans IPs that exceed a threshold of failed login attempts.

### Installation

```bash
apt update && apt install fail2ban -y
```

### Configuration

Fail2ban's default rules live in `/etc/fail2ban/jail.conf`. Always override in a local file so updates don't overwrite your settings:

```bash
cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
nano /etc/fail2ban/jail.local
```

**Key settings applied (`[sshd]` jail):**

```ini
[sshd]
enabled  = true
port     = [changed_sshd_portnumber]          # Match the custom SSH port
filter   = sshd
logpath  = /var/log/auth.log
maxretry = 4             # Ban after 4 failed attempts
bantime  = 1h            # Ban duration
findtime = 10m           # Window to count failures in
```

### Managing bans

```bash
# Check Fail2ban status
systemctl status fail2ban

# View all active jails
fail2ban-client status

# View banned IPs for the SSH jail
fail2ban-client status sshd

# Manually unban an IP
fail2ban-client set sshd unbanip <IP_ADDRESS>
```

---

## 5. System Monitoring with Beszel

**Problem:** No visibility into server resource usage — CPU spikes, memory pressure, and disk fill-up would go unnoticed until something broke.

**Solution:** Deploy [Beszel](https://github.com/henrygd/beszel), a lightweight self-hosted monitoring tool with a clean web dashboard.

### Why Beszel

- Extremely low resource overhead (written in Go)
- No complex configuration like Prometheus/Grafana requires
- Provides CPU, RAM, disk, and network graphs out of the box
- Self-hosted — no data leaves the server

#### Note: At large scale environments other tools like grafana would be better, but this is out of the scope of this documentation.

#### Deployment (Binary + systemd)

Both the **hub** (web dashboard) and the **agent** (data collector) run as dedicated systemd services, so they start automatically on boot and restart on failure — no Docker required.

#### Download the binaries

```bash
# Create a directory for the binaries
mkdir -p /opt/beszel

# Download hub and agent binaries from the latest GitHub release
# https://github.com/henrygd/beszel/releases
wget -O /opt/beszel/beszel https://github.com/henrygd/beszel/releases/latest/download/beszel_linux_amd64
wget -O /opt/beszel/beszel-agent https://github.com/henrygd/beszel/releases/latest/download/beszel-agent_linux_amd64

# Make both executable
chmod +x /opt/beszel/beszel /opt/beszel/beszel-agent
```

#### Create a dedicated system user

```bash
# Run Beszel under its own unprivileged user — not root
useradd --system --no-create-home --shell /usr/sbin/nologin beszel
```

#### systemd service — Hub

Create `/etc/systemd/system/beszel.service`:

```ini
[Unit]
Description=Beszel Hub
After=network.target

[Service]
Type=simple
User=beszel
ExecStart=/opt/beszel/beszel serve --http 0.0.0.0:8090
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

#### systemd service — Agent

Create `/etc/systemd/system/beszel-agent.service`:

```ini
[Unit]
Description=Beszel Agent
After=network.target

[Service]
Type=simple
User=beszel
ExecStart=/opt/beszel/beszel-agent
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

#### Enable and start both services

```bash
# Reload systemd to pick up the new unit files
systemctl daemon-reload

# Enable both services to start on boot
systemctl enable beszel beszel-agent

# Start them now
systemctl start beszel beszel-agent

# Verify both are running
systemctl status beszel
systemctl status beszel-agent
```

Then access the dashboard at `http://<server-ip>:8090` and complete the agent registration through the UI.

### What's monitored

| Metric | Why it matters |
|---|---|
| CPU usage | Detect runaway processes |
| Memory usage | Prevent OOM crashes |
| Disk usage | Avoid full-disk failures |
| Network I/O | Spot unusual traffic patterns |

---

## Outcome

- Root login eliminated across all access methods
- All users operate under their own accounts with only necessary privileges
- Shared storage works correctly across multiple users without permission conflicts
- SSH attack surface significantly reduced (no root login, non-default port, login limits)
- Fail2ban actively blocking brute-force attempts (visible in dashboard logs)
- Real-time server health visible through Beszel dashboard

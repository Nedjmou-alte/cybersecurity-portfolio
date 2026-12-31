# Linux Server Hardening Lab

## Overview
This project documents basic Linux system hardening and security checks performed in a Kali Linux virtual machine.

This is an educational local lab, not a production server.

## Environment
- OS: Kali Linux Rolling
- Virtualization: VirtualBox
- User: nedjmou

## Security Measures

### 1. System Updates
- Updated package lists using apt update.
- Upgraded installed packages using apt full-upgrade.
- Rebooted the system to apply the new kernel.

### 2. Firewall Configuration
- Installed UFW.
- Set default incoming traffic to deny.
- Set default outgoing traffic to allow.
- Enabled UFW.
- Verified firewall status after reboot.

### 3. Service Review
- Reviewed listening network services.
- Confirmed SSH service was inactive.
- Started Apache manually when needed for local testing.
- Kept Apache disabled at boot.

### 4. Account Review
- Checked sudo group membership.
- Reviewed accounts with interactive login shells.
- Verified root account is locked.

### 5. Local Web Server Verification
- Started Apache manually after reboot.
- Tested the local lab using curl.
- Confirmed HTTP 200 OK.
- Verified HTTP security headers:
  - X-Content-Type-Options: nosniff
  - X-Frame-Options: SAMEORIGIN
  - Referrer-Policy: strict-origin-when-cross-origin

## Firewall Policy
- Incoming: Deny
- Outgoing: Allow
- Routed: Disabled

## Verification
Apache was manually started after the system reboot, and the local lab returned HTTP 200 OK.

UFW remained active with the configured default policies.

## Conclusion
Basic Linux hardening measures were applied and verified in a local educational virtual machine.

This project demonstrates practical experience with Linux administration, firewall configuration, service review, system updates, and security verification.

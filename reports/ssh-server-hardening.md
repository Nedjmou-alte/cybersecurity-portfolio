# SSH Server Setup and Hardening

## Project Overview
Configured and secured an OpenSSH server on a Kali Linux virtual machine for educational purposes.

## Environment
- Operating System: Kali Linux
- SSH Server: OpenSSH
- User: nedjmou
- Environment: VirtualBox local lab

## Implementation

### 1. SSH Service
- Verified OpenSSH installation.
- Started the SSH service.
- Enabled SSH to start automatically at boot.

### 2. Root Login Protection
Configured:
- PermitRootLogin no

Verified the effective SSH configuration.

### 3. SSH Key Authentication
- Generated an ED25519 key pair.
- Installed the public key using ssh-copy-id.
- Successfully tested key-based login.

### 4. Password Authentication
Configured:
- PasswordAuthentication no

Verified that password authentication was disabled.

### 5. Firewall Configuration
Verified UFW:
- Status: Active
- Incoming: Deny
- Outgoing: Allow
- No SSH allow rules configured.

## Verification Results
- SSH configuration test passed using sshd -t.
- SSH service is active.
- SSH service is enabled at boot.
- Key-based authentication succeeded.
- Root login is disabled.
- Password authentication is disabled.
- UFW is active with incoming connections denied by default.

## Security Notes
This project was performed in a local educational virtual machine.
No public SSH access was configured.

## Skills Demonstrated
- Linux system administration
- OpenSSH configuration
- SSH key authentication
- SSH server hardening
- UFW firewall management
- Linux service management

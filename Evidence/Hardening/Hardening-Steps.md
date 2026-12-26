# Linux Security Hardening Activities

This document describes the security improvements performed during the Linux Security Baseline Audit.

### 1. Firewall Hardening
- Enabled UFW firewall.
- Set default incoming traffic policy to deny.
- Restricted Splunk Web access to the trusted Windows host.
- Removed the unrestricted inbound rule for port 9997.

### 2. Splunk Service Hardening
- Migrated Splunk from root to a dedicated `splunk` service account.
- Configured Splunk systemd service.
- Changed the Splunk account login shell to `/usr/sbin/nologin`.
- Verified service status and process ownership.

### 3. Unnecessary Services
- Disabled CUPS.
- Disabled cups-browsed.
- Disabled Avahi.
- Disabled ModemManager.

### 4. Network Security Hardening
- Disabled IPv4 ICMP redirect acceptance.
- Disabled IPv4 ICMP redirect sending.
- Kept IP forwarding disabled.

### 5. System Maintenance
- Installed available Ubuntu package updates.
- Booted into the updated kernel.
- Disabled the unused CD-ROM repository entry.

### Verification

The hardening changes were checked using Linux terminal commands, systemd service checks, UFW status inspection, process ownership verification and Nmap scanning from the Windows host.

Post-hardening screenshots are available in the corresponding evidence folder.

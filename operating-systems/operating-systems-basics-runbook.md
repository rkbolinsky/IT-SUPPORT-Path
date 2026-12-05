# Operating Systems Basics Runbook & Study Notes

**Course:** Cisco Networking Academy: Operating Systems Basics  
**Status:** Completed (100% Final Exam)  
**Date Completed:** December 5, 2026  
**Author:** Ronald Keith Bolinsky  

---

## Executive Summary
This runbook documents core technical knowledge and reference procedures for Operating Systems (Windows & Linux), Mobile OS & Security, and Network Connectivity Basics, derived from the Cisco Networking Academy Operating Systems Basics curriculum.

---

## 1. Operating Systems (Windows & Linux)

### Windows Operating System
- **Management Tools:**
  - **Task Manager (`taskmgr`):** Monitor CPU, Memory, Disk, and Network usage; end unresponsive processes and manage startup apps.
  - **Device Manager (`devmgmt.msc`):** View, update, roll back, enable/disable, or uninstall hardware drivers and troubleshoot device conflicts.
  - **Services Console (`services.msc`):** Manage Windows background services (Start, Stop, Restart, change Startup Type: Automatic, Manual, Disabled).
  - **Event Viewer (`eventvwr.msc`):** Analyze system logs (System, Application, Security) for troubleshooting errors, warnings, and audit events.
  - **Disk Management (`diskmgmt.msc`):** Initialize disks, create/format volumes, assign drive letters, and manage NTFS/FAT32/ReFS file systems.
  - **Registry Editor (`regedit`):** Low-level hierarchical database storing configuration settings for Windows OS and applications.
- **File System & Permissions:**
  - **NTFS:** Supports File-level Encryption (EFS), Access Control Lists (ACLs), Compression, and Disk Quotas.
  - **Command-Line Interface (CLI):**
    - `dir`, `cd`, `copy`, `xcopy`, `robocopy`, `del`, `mkdir`, `sfc /scannow`, `chkdsk /f`.
    - **PowerShell:** Modern command-line shell and scripting language utilizing cmdlets (e.g., `Get-Service`, `Get-Process`, `Set-ExecutionPolicy`).

### Linux Operating System
- **Linux Architecture & Directory Layout:**
  - `/` (Root directory): Top of the directory tree.
  - `/etc`: System configuration files.
  - `/var`: Variable data files (logs, spools, mail).
  - `/home`: User home directories.
  - `/usr`: User binaries, documentation, and libraries.
  - `/bin` & `/sbin`: Essential user commands and system administration binaries.
- **Core CLI Commands:**
  - Navigation & Files: `pwd`, `ls -la`, `cd`, `cp`, `mv`, `rm -rf`, `mkdir`, `touch`, `cat`, `less`, `grep`.
  - Process Management: `ps aux`, `top`, `htop`, `kill -9 <PID>`, `systemctl status|start|stop <service>`.
  - Elevation & Privileges: `sudo`, `su -`.
- **Permissions & Ownership:**
  - Permission types: Read (`r`=4), Write (`w`=2), Execute (`x`=1).
  - Ownership: User (Owner), Group, Others.
  - Commands: `chmod` (e.g., `chmod 755 script.sh`), `chown` (e.g., `chown user:group file.txt`).
- **Package Management:**
  - Debian/Ubuntu: `apt update`, `apt upgrade`, `apt install <package>`.
  - RedHat/CentOS: `yum` / `dnf`.

---

## 2. Mobile OS & Security

### Overview of Mobile Operating Systems
- **Android OS:** Open-source platform built on the Linux kernel, using APK/AAB package formats, distributed via Google Play Store and third-party repositories.
- **iOS:** Proprietary, closed-source operating system developed by Apple, enforcing strict app store sandboxing and code-signing validation.

### Mobile Security Best Practices
- **Screen Locks & Authentication:** Enforce strong authentication methods (PIN, complex password, biometric authentication like Fingerprint/Face ID).
- **Device Encryption:** Full-disk encryption (FDE) turned on by default to protect data at rest.
- **Remote Wipe & Device Tracking:** Enable tracking features (e.g., Find My / Find My Device) allowing remote lock, location display, and remote wipe in case of device theft or loss.
- **App Sandboxing & Permissions:** Review app permission requests (camera, location, contacts, microphone) and apply least-privilege principles.
- **OS & Software Updates:** Keep OS and installed applications updated with auto-update enabled to patch vulnerabilities.
- **Wireless & Network Security:**
  - Avoid unencrypted or open public Wi-Fi networks for sensitive transactions.
  - Utilize Virtual Private Networks (VPNs) on public networks.
  - Disable Bluetooth and Wi-Fi auto-connect features when not in active use to prevent unauthorized scanning.

---

## 3. Network Connectivity Basics

### IP Addressing & Subnetting
- **IPv4:** 32-bit numerical address expressed in dotted decimal format (e.g., `192.168.1.1`).
- **IPv6:** 128-bit hexadecimal address structure to overcome IPv4 exhaustion (e.g., `fe80::1`).
- **Private IP Ranges (RFC 1918):**
  - Class A: `10.0.0.0` - `10.255.255.255`
  - Class B: `172.16.0.0` - `172.31.255.255`
  - Class C: `192.168.0.0` - `192.168.255.255`
  - APIPA (Automatic Private IP Addressing): `169.254.0.0/16` (assigned when DHCP fails).

### Key Network Protocols & Services
- **DHCP (Dynamic Host Configuration Protocol):** Automatically assigns IP address, subnet mask, default gateway, and DNS servers. Uses the 4-step DORA process (Discover, Offer, Request, Acknowledge).
- **DNS (Domain Name System):** Translates human-readable domain names (e.g., `github.com`) to IP addresses.
- **Default Gateway:** Router IP address that forwards network traffic outside the local subnet.

### Core Network CLI Troubleshooting Tools
- `ping`: Tests ICMP end-to-end connectivity and measures round-trip latency.
- `traceroute` (Linux/macOS) / `tracert` (Windows): Traces packet hop-by-hop path to a destination to locate network delays or drop points.
- `ipconfig` (Windows) / `ifconfig` or `ip addr` (Linux): Displays local network interface configurations, MAC addresses, IP addresses, and DNS servers.
  - `ipconfig /release` & `ipconfig /renew`: Requests a new DHCP IP lease.
  - `ipconfig /flushdns`: Clears the local DNS resolver cache.
- `nslookup` / `dig`: Queries DNS servers to test name resolution and examine DNS records (A, CNAME, MX, etc.).
- `netstat` / `ss`: Displays active TCP/UDP network connections, routing tables, and listening ports (`netstat -ano`).

### Basic Troubleshooting Methodology
1. **Physical Layer Check:** Verify Ethernet cable connections, network interface card (NIC) status lights, or Wi-Fi radio status.
2. **IP Configuration Check:** Run `ipconfig`/`ip addr` to ensure a valid IP address (check for APIPA `169.254.x.x`).
3. **Local Loopback Test:** `ping 127.0.0.1` to confirm local TCP/IP stack functionality.
4. **Gateway Test:** `ping <Default Gateway>` to verify local LAN connectivity.
5. **External Connectivity Test:** `ping 8.8.8.8` (or public IP) to check Internet routing.
6. **DNS Resolution Test:** `ping google.com` or `nslookup google.com` to test DNS functionality.

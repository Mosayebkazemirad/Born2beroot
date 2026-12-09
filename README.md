*This project has been created as part of the 42 curriculum by mkazemir.*

# Born2beRoot

## Description
**Born2beRoot** is a System Administration and Virtualization project in the 42 curriculum. The goal is to set up and configure a secure Linux server inside a Virtual Machine following strict security rules, without a graphical user interface.

Through this project, a Debian virtual machine was configured with encrypted LVM partitions, a strict password policy, a hardened `sudo` configuration, an active `UFW` firewall restricted to port `4242`, an `SSH` server prohibiting `root` login, and a custom system monitoring script (`monitoring.sh`) executed every 10 minutes via `cron`.

---

## Project Overview & Design Choices

### Operating System Choice: Debian vs. Rocky Linux
* **Chosen OS:** **Debian (latest stable release)**
* **Comparison:**
  * **Debian:** Lightweight, stable, uses `APT` (`apt` / `aptitude`) for package management, and uses **AppArmor** as its Mandatory Access Control (MAC) security module. It is widely used for general-purpose servers and offers straightforward configuration for beginners in system administration.
  * **Rocky Linux:** An enterprise-grade RHEL-compatible distribution using `DNF`/`YUM` and **SELinux** (Security-Enhanced Linux), which provides more granular, label-based access control at the cost of higher configuration complexity.

### Partitioning & LVM
* **LVM (Logical Volume Manager)** was used on top of an encrypted partition (**LUKS**) to allow flexible disk management (resizing volumes dynamically without data loss) and separation of system directories (`/`, `/home`, `/var`, `/srv`, `/tmp`, `/var/log`, and `swap`).

### Security Policies & Services
* **UFW (Uncomplicated Firewall):** Enabled and configured to deny all incoming traffic by default, allowing only port **`4242`** for SSH connections.
* **SSH:** Configured on port **`4242`** with `PermitRootLogin no` to prevent direct remote access to the `root` account.
* **Sudo:** Configured with strict security rules in `/etc/sudoers.d/`:
  * Maximum of `3` authentication attempts (`passwd_tries=3`).
  * Custom error message on wrong password (`badpass_message`).
  * All `sudo` inputs and outputs logged to `/var/log/sudo/`.
  * TTY mode enabled (`requiretty`) and restricted `secure_path`.
* **Password Policy:**
  * Expiration rules set in `/etc/login.defs` and via `chage`: maximum `30` days, minimum `2` days between changes, and `7` days warning before expiration.
  * Complexity rules enforced via `libpam-pwquality` in `/etc/pam.d/common-password`: minimum length of `10` characters, at least one uppercase letter, one lowercase letter, one digit, maximum `3` consecutive identical characters, username rejection, and enforcement on `root` (`enforce_for_root`).

### Monitoring Script (`monitoring.sh`)
* A Bash script located at `/usr/local/bin/monitoring.sh` broadcasts system metrics (architecture, physical/virtual CPUs, RAM/disk usage, CPU load, last boot, LVM status, active TCP connections, logged-in users, IPv4/MAC address, and executed `sudo` commands) to all terminals via `wall` every 10 minutes using `crontab`.

---

## Instructions

### 1. Prerequisites
* **Oracle VirtualBox** installed on the host machine.
* A copy of the configured `.vdi` virtual disk image.

### 2. Verifying the Disk Signature
Before launching the virtual machine, verify that the `.vdi` file hash matches the content of `signature.txt` in the root of this repository:
```bash
sha1sum /path/to/Born2beRoot.vdi



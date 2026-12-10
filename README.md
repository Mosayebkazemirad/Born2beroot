*This activity has been created as part of the 42 curriculum by mkazemir.*

# Born2beRoot

## Activity Description
Born2beRoot is a System Administration and Virtualization activity in the 42 curriculum. The objective is to create, configure, and secure a Linux server inside a Virtual Machine without a graphical user interface, adhering to strict system architecture, access control, and security policies.

Through this activity, a Debian server was deployed featuring encrypted LVM partitions, hardened SSH and sudo rules, a strict password policy, an active firewall restricted to port 4242, and an automated Bash monitoring script (`monitoring.sh`) scheduled via `cron`.

---

## OS Choice: Debian vs. Rocky Linux

* **Chosen OS:** **Debian** (latest stable release)

### Pros and Cons
* **Debian:**
  * **Pros:** Lightweight, exceptionally stable, large software repository, straightforward administration with `APT`, and uses **AppArmor**, which is easier to configure and maintain for general-purpose servers.
  * **Cons:** Packages in the stable branch are older compared to rolling or newer enterprise releases; lacks the enterprise-grade granular Mandatory Access Control (MAC) provided by SELinux out of the box.
* **Rocky Linux:**
  * **Pros:** 100% binary-compatible with Red Hat Enterprise Linux (RHEL), enterprise-grade stability, long support lifecycle, and includes **SELinux** for fine-grained, label-based security.
  * **Cons:** Heavier resource footprint and steeper learning curve due to `SELinux` policy management and `firewalld` zone configurations.

---

## Main Design Choices

### 1. Partitioning
* Configured **LVM (Logical Volume Manager)** on top of an encrypted **LUKS** partition to protect data at rest and allow dynamic resizing of volumes without data loss.
* Separated critical filesystem hierarchies into dedicated logical volumes: `/`, `/home`, `/var`, `/srv`, `/tmp`, `/var/log`, and `swap` (plus an unencrypted `/boot` partition required to unlock the encrypted volume at startup).

### 2. Security Policies
* **Password Policy:**
  * Expiration rules configured in `/etc/login.defs` and via `chage`: maximum password age of **30 days**, minimum **2 days** before modification, and a **7-day** warning prior to expiration.
  * Complexity rules enforced via `libpam-pwquality` in `/etc/pam.d/common-password`: minimum length of **10 characters**, at least **1 uppercase**, **1 lowercase**, and **1 digit**, maximum **3 consecutive identical characters**, rejection of passwords containing the username, and enforcement on the `root` account (`enforce_for_root`).
* **Sudo Hardening (`/etc/sudoers.d/`):**
  * Authentication limited to **3 attempts** (`passwd_tries=3`) with a custom error message (`badpass_message`).
  * Full input/output logging enabled in `/var/log/sudo/`.
  * TTY mode enforced (`requiretty`) and command execution restricted to a safe `secure_path`.
* **Mandatory Access Control:** **AppArmor** enabled at boot to confine application privileges.

### 3. User Management
* Disabled direct remote login for the `root` account (`PermitRootLogin no`) to enforce accountability and reduce brute-force exposure.
* Created a dedicated non-root administrative user (`mkazemir`) assigned to the `sudo` and `user42` groups to perform privileged administrative tasks safely with full audit logging.

### 4. Services
* **SSH (`openssh-server`):** Configured exclusively on **port 4242** with root login disabled.
* **UFW (Uncomplicated Firewall):** Enabled at startup with a default policy denying all incoming connections and explicitly allowing only **port 4242/tcp**.
* **Monitoring & Cron:** Deployed `/usr/local/bin/monitoring.sh` to broadcast system metrics (OS architecture, physical/virtual CPUs, RAM and disk usage, CPU load, last boot time, LVM status, active TCP connections, logged-in users, IPv4/MAC addresses, and executed `sudo` commands) to all terminals via `wall` every **10 minutes** using `cron`.

---

## Technical Comparisons

### Debian vs. Rocky Linux
| Feature | Debian | Rocky Linux |
| :--- | :--- | :--- |
| **Upstream / Base** | Independent community project | RHEL (Red Hat Enterprise Linux) downstream |
| **Package Manager** | `apt` / `aptitude` (`.deb`) | `dnf` / `yum` (`.rpm`) |
| **Default MAC System** | AppArmor | SELinux |
| **Default Firewall** | UFW (or `iptables`/`nftables`) | `firewalld` |
| **Primary Use Case** | General-purpose servers, lightweight deployments | Enterprise infrastructure, RHEL-compatible workloads |

### AppArmor vs. SELinux
* **AppArmor:** Path-based Mandatory Access Control system. Security profiles restrict programs based on file paths. It is simpler to read, write, and troubleshoot, making it ideal for fast deployment on Debian/Ubuntu systems.
* **SELinux:** Label-based (inode/context) Mandatory Access Control system. Every file, process, and port carries a security context label. Even if a file is moved or renamed, its security context persists, offering stricter isolation at the cost of higher administrative complexity.

### UFW vs. firewalld
* **UFW (Uncomplicated Firewall):** A straightforward command-line frontend for `iptables`/`nftables` designed for quick, rule-based port and protocol management (e.g., `ufw allow 4242`).
* **firewalld:** A dynamic firewall daemon using **zones** and **services** (configured via `firewall-cmd`). It allows runtime rule updates without dropping existing connections and supports distinct trust levels per network interface.

### VirtualBox vs. UTM
* **VirtualBox:** Cross-platform Type-2 hypervisor (x86_64) by Oracle using `.vdi` disk images. Widely supported on Linux and Intel/AMD systems with mature CLI (`VBoxManage`) and snapshot tooling.
* **UTM:** QEMU-based virtualization frontend built primarily for macOS (especially Apple Silicon ARM64). Supports both hardware virtualization and full CPU emulation, using `.utm` bundles and `.qcow2` disk images instead of `.vdi`.

---

## Instructions

### 1. Prerequisites
* **Oracle VirtualBox** installed on the host machine.
* The configured `.vdi` virtual machine disk file (with no existing snapshots and the VM powered off).

### 2. Verifying the Disk Signature
Before starting the virtual machine, verify that the SHA-1 signature of the `.vdi` file matches `signature.txt` at the root of this repository:
```bash
sha1sum /path/to/Born2beRoot.vdi

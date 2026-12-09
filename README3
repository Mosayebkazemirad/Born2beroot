# Born2beroot

*This activity has been created as part of the 42 curriculum by mkazemir*

---

# Inhaltsverzeichnis

1. [Projektbeschreibung](#projektbeschreibung)
2. [Wahl des Betriebssystems](#wahl-des-betriebssystems)
3. [Debian vs. Rocky Linux](#debian-vs-rocky-linux)
4. [Virtualisierung](#virtualisierung)
5. [Systemarchitektur und Partitionierung](#systemarchitektur-und-partitionierung)
6. [Sicherheitsrichtlinien](#sicherheitsrichtlinien)
7. [Benutzerverwaltung](#benutzerverwaltung)
8. [SUDO](#sudo)
9. [Firewall: UFW](#firewall-ufw)
10. [SSH](#ssh)
11. [AppArmor vs. SELinux](#apparmor-vs-selinux)
12. [UFW vs. firewalld](#ufw-vs-firewalld)
13. [VirtualBox vs. UTM](#virtualbox-vs-utm)
14. [Monitoring-Skript](#monitoring-skript)
15. [Wichtige Befehle für die Verteidigung](#wichtige-befehle-für-die-verteidigung)

---

# 1. Projektbeschreibung

Born2beroot ist ein Systemadministrationsprojekt der 42-Schule.

Das Ziel dieses Projekts ist es, eine sichere virtuelle Maschine mit einem Linux-Betriebssystem zu installieren und zu konfigurieren.

Während dieses Projekts lernt man:

- Die Installation und Konfiguration eines Linux-Servers.
- Die Verwaltung von Benutzern und Gruppen.
- Die Konfiguration von sicheren Passwortrichtlinien.
- Die Verwaltung von Systemdiensten.
- Die Konfiguration einer Firewall.
- Die sichere Verbindung über SSH.
- Die Verwaltung von Administratorrechten mit SUDO.
- Die Automatisierung von Aufgaben mit Cron.
- Die Überwachung des Systems durch ein eigenes Monitoring-Skript.

Das Hauptziel ist es, ein sicheres und stabiles Serversystem ohne grafische Benutzeroberfläche zu erstellen.

# 2. Wahl des Betriebssystems

## Debian

Für dieses Projekt habe ich Debian gewählt.

Debian ist eine stabile, freie und quelloffene Linux-Distribution. Es wird häufig auf Servern eingesetzt.

### Vorteile

- Hohe Stabilität und Zuverlässigkeit.
- Große Softwarebibliothek.
- Gute Dokumentation und große Community.
- Geringer Ressourcenverbrauch.
- Regelmäßige Sicherheitsupdates.
- Einfache Paketverwaltung mit APT.

### Nachteile

- Softwareversionen können älter sein.
- Neue Funktionen sind manchmal später verfügbar.
- Einige Konfigurationen erfordern manuelle Arbeit.

### Warum habe ich Debian gewählt?

Ich habe Debian gewählt, weil Stabilität, Sicherheit und geringer Ressourcenverbrauch für einen Server besonders wichtig sind.

Außerdem bietet Debian eine gute Dokumentation und eine einfache Paketverwaltung.

# 3. Debian vs. Rocky Linux

| Debian | Rocky Linux |
|---|---|
| Community-basiert | Enterprise-orientiert |
| Verwendet APT | Verwendet DNF |
| Verwendet DEB-Pakete | Verwendet RPM-Pakete |
| AppArmor ist standardmäßig integriert | SELinux ist standardmäßig integriert |
| Sehr flexibel | Starke Ausrichtung auf Enterprise-Umgebungen |
| Große Softwarebibliothek | Kompatibel mit RHEL |

### Debian

Debian verwendet APT zur Verwaltung von Softwarepaketen.

Beispiele:

```bash
sudo apt update
sudo apt upgrade
sudo apt install nginx
sudo apt remove nginx
```

### Rocky Linux

Rocky Linux verwendet DNF zur Verwaltung von Softwarepaketen.

Beispiele:

```bash
sudo dnf check-update
sudo dnf upgrade
sudo dnf install nginx
sudo dnf remove nginx
```

### Warum habe ich Debian bevorzugt?

Debian bietet eine einfache Verwaltung, eine große Community und eine stabile Serverumgebung.

# 4. Virtualisierung

## Was ist eine virtuelle Maschine?

Eine virtuelle Maschine (VM) ist ein softwarebasierter Computer, der innerhalb eines physischen Computers ausgeführt wird.

Eine Virtualisierungssoftware, auch Hypervisor genannt, stellt der virtuellen Maschine virtuelle Hardware zur Verfügung.

Dazu gehören:

- CPU
- RAM
- Festplatte
- Netzwerkkarte

Die virtuelle Maschine besitzt ein eigenes Betriebssystem und arbeitet unabhängig vom Host-System.

## Wie funktioniert eine virtuelle Maschine?

Der Hypervisor verwaltet die Hardware-Ressourcen des physischen Computers und stellt sie den virtuellen Maschinen zur Verfügung.

Man unterscheidet zwei Arten:

**Typ 1: Bare-Metal-Hypervisor**

Läuft direkt auf der Hardware.

Beispiel: VMware ESXi.

**Typ 2: Hosted-Hypervisor**

Läuft als Anwendung innerhalb eines Host-Betriebssystems.

Beispiele: VirtualBox und UTM.

## Warum verwendet man virtuelle Maschinen?

- Verschiedene Betriebssysteme auf einem Computer ausführen.
- Testumgebungen erstellen.
- Systeme voneinander isolieren.
- Hardware-Ressourcen effizient nutzen.
- Systeme testen, ohne das Host-System zu verändern.

# 5. Systemarchitektur und Partitionierung

## Partitionierung

Die Festplatte wurde in mehrere Partitionen aufgeteilt, um das System übersichtlich und sicher zu verwalten.

Eine Partition kann ein eigenes Dateisystem besitzen und für einen bestimmten Zweck verwendet werden.

## Was ist LVM?

LVM bedeutet Logical Volume Manager.

LVM ermöglicht eine flexible Verwaltung des Speicherplatzes.

Anstatt direkt mit festen Partitionen zu arbeiten, verwendet LVM drei wichtige Komponenten:

1. Physical Volume (PV): Eine physische Festplatte oder Partition.
2. Volume Group (VG): Ein Speicherpool aus einem oder mehreren Physical Volumes.
3. Logical Volume (LV): Ein logisches Laufwerk innerhalb einer Volume Group.

### Vorteile von LVM

- Flexible Größenänderung von Logical Volumes.
- Einfache Speicherverwaltung.
- Mehrere Festplatten können zusammengefasst werden.
- Speicherplatz kann effizienter verteilt werden.

### Nachteile von LVM

- Zusätzliche Komplexität.
- Fehlerhafte Konfiguration kann zu Datenverlust führen.
- Die Verwaltung ist anspruchsvoller als bei einfachen Partitionen.

## Partitionen anzeigen

```bash
lsblk
```

Zeigt Festplatten und Partitionen an.

```bash
lsblk -f
```

Zeigt zusätzlich Dateisysteme und UUIDs an.

```bash
df -h
```

Zeigt den verwendeten und verfügbaren Speicherplatz an.

```bash
sudo fdisk -l
```

Zeigt die Partitionstabelle der Festplatten an.

```bash
sudo pvs
```

Zeigt Physical Volumes an.

```bash
sudo vgs
```

Zeigt Volume Groups an.

```bash
sudo lvs
```

Zeigt Logical Volumes an.

# 6. Sicherheitsrichtlinien

Sicherheit ist ein wichtiger Bestandteil dieses Projekts.

Folgende Maßnahmen wurden berücksichtigt:

- Kein direkter Login als Root über SSH.
- Verwendung von SUDO für administrative Aufgaben.
- Sichere Passwortrichtlinien.
- Firewall zum Schutz des Systems.
- SSH für sichere Fernverbindungen.
- Regelmäßige Sicherheitsupdates.
- AppArmor zur Einschränkung von Programmen.
- Deaktivierung unnötiger Dienste.

## Passwortrichtlinien

Die Passwortregeln werden unter Debian hauptsächlich über PAM konfiguriert.

Wichtige Dateien:

```bash
/etc/login.defs
/etc/pam.d/common-password
/etc/pam.d/common-auth
```

### Passwortregeln anzeigen

```bash
sudo nano /etc/login.defs
```

```bash
sudo nano /etc/pam.d/common-password
```

### Passwortalter

In `/etc/login.defs` können folgende Einstellungen stehen:

```text
PASS_MAX_DAYS 30
PASS_MIN_DAYS 2
PASS_WARN_AGE 7
```

Bedeutung:

- PASS_MAX_DAYS: Maximale Gültigkeitsdauer eines Passworts.
- PASS_MIN_DAYS: Mindestzeit bis zur nächsten Passwortänderung.
- PASS_WARN_AGE: Anzahl der Tage vor Ablauf, an denen gewarnt wird.

### Passwortkomplexität

Für die Passwortkomplexität kann das Modul `pam_pwquality` verwendet werden.

Installation:

```bash
sudo apt install libpam-pwquality
```

Konfigurationsdatei:

```bash
sudo nano /etc/security/pwquality.conf
```

Beispiel für wichtige Einstellungen:

```text
minlen = 10
ucredit = -1
lcredit = -1
dcredit = -1
maxrepeat = 3
usercheck = 1
```

Die konkreten Werte müssen mit den Anforderungen des Subjects übereinstimmen.

Bedeutung:

- minlen: Mindestlänge des Passworts.
- ucredit: Mindestens ein Großbuchstabe.
- lcredit: Mindestens ein Kleinbuchstabe.
- dcredit: Mindestens eine Zahl.
- maxrepeat: Begrenzung aufeinanderfolgender gleicher Zeichen.
- usercheck: Prüfung, ob das Passwort den Benutzernamen enthält.

### Fehlgeschlagene Anmeldeversuche

Die PAM-Konfiguration kann zusätzlich fehlgeschlagene Anmeldeversuche begrenzen.

Beispielsweise wird `pam_faillock` verwendet, um Konten nach mehreren falschen Passworteingaben vorübergehend zu sperren.

Die konkrete Konfiguration hängt von den Vorgaben des Subjects und der installierten PAM-Version ab.

# 7. Benutzerverwaltung

## Benutzer anzeigen

```bash
cat /etc/passwd
```

Zeigt die vorhandenen Benutzerkonten an.

```bash
getent passwd
```

Zeigt Benutzerkonten über die Systembenutzerdatenbank an.

## Gruppen anzeigen

```bash
cat /etc/group
```

Zeigt die vorhandenen Gruppen an.

```bash
groups
```

Zeigt die Gruppen des aktuellen Benutzers an.

```bash
groups mkazemir
```

Zeigt die Gruppen des Benutzers mkazemir an.

```bash
id mkazemir
```

Zeigt UID, GID und Gruppen des Benutzers an.

## Benutzer und Gruppen überprüfen

Der Benutzer `mkazemir` muss Mitglied der Gruppen `sudo` und `user42` sein.

```bash
sudo usermod -aG sudo mkazemir
sudo usermod -aG user42 mkazemir
```

Kontrolle:

```bash
id mkazemir
```

## Neuen Benutzer erstellen

```bash
sudo adduser evaluator
```

Legt einen neuen Benutzer namens evaluator an.

## Benutzer einer Gruppe hinzufügen

```bash
sudo groupadd evaluating
```

Erstellt die Gruppe evaluating.

```bash
sudo usermod -aG evaluating evaluator
```

Fügt den Benutzer evaluator zur Gruppe evaluating hinzu.

Kontrolle:

```bash
groups evaluator
```

oder:

```bash
id evaluator
```

## Passwort ändern

```bash
sudo passwd evaluator
```

Ändert das Passwort des Benutzers evaluator.

## Passwortinformationen anzeigen

```bash
sudo chage -l evaluator
```

Zeigt die Passwortalterungsinformationen des Benutzers an.

# 8. SUDO

## Was ist SUDO?

SUDO bedeutet Superuser Do.

Es ermöglicht einem normalen Benutzer, administrative Befehle mit erhöhten Rechten auszuführen.

Dadurch muss man sich nicht direkt als Root anmelden.

### Vorteile

- Bessere Sicherheit.
- Kontrolle über administrative Berechtigungen.
- Nachvollziehbarkeit administrativer Befehle.
- Individuelle Rechteverwaltung.

### Nachteile

- Falsche Konfiguration kann Sicherheitsprobleme verursachen.
- Benutzer mit zu vielen Rechten können das System beschädigen.
- SUDO benötigt eine korrekte Verwaltung der Benutzerrechte.

## Installation überprüfen

```bash
sudo apt install sudo
```

```bash
sudo --version
```

## Benutzer zur SUDO-Gruppe hinzufügen

```bash
sudo usermod -aG sudo evaluator
```

Danach muss sich der Benutzer gegebenenfalls neu anmelden.

## SUDO-Konfiguration

Die Konfiguration wird mit folgendem Befehl bearbeitet:

```bash
sudo visudo
```

Wichtige Konfigurationsdatei:

```text
/etc/sudoers
```

Zusätzliche Konfigurationen befinden sich in:

```text
/etc/sudoers.d/
```

Beispiel für einen sicheren PATH:

```text
Defaults secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
```

Beispiel für drei Passwortversuche:

```text
Defaults passwd_tries=3
```

Beispiel für eine benutzerdefinierte Fehlermeldung:

```text
Defaults badpass_message="Wrong password!"
```

Die tatsächlichen Regeln müssen dem Subject entsprechen.

## SUDO-Logs

Das Projekt verlangt ein Verzeichnis zur Protokollierung:

```text
/var/log/sudo/
```

Verzeichnis überprüfen:

```bash
sudo ls -la /var/log/sudo/
```

Protokolldateien anzeigen:

```bash
sudo cat /var/log/sudo/sudo.log
```

Falls die Datei anders heißt:

```bash
sudo find /var/log/sudo/ -type f
```

Die Protokollierung kann beispielsweise über folgende Einstellungen in der SUDO-Konfiguration eingerichtet werden:

```text
Defaults logfile="/var/log/sudo/sudo.log"
Defaults log_input
Defaults log_output
Defaults iolog_dir="/var/log/sudo"
```

Die Einstellungen müssen passend zur Aufgabenstellung und zur installierten SUDO-Version gewählt werden.

## SUDO testen

```bash
sudo whoami
```

Erwartete Ausgabe:

```text
root
```

Danach erneut die Logs überprüfen:

```bash
sudo ls -la /var/log/sudo/
```

```bash
sudo tail -n 20 /var/log/sudo/sudo.log
```

# 9. Firewall: UFW

## Was ist UFW?

UFW bedeutet Uncomplicated Firewall.

Es ist ein einfaches Werkzeug zur Verwaltung der Linux-Firewall.

UFW verwendet im Hintergrund die Linux-Netfilter-Infrastruktur.

### Warum benötigt man eine Firewall?

Eine Firewall kontrolliert den ein- und ausgehenden Netzwerkverkehr.

Sie erlaubt oder blockiert Verbindungen anhand definierter Regeln.

### Vorteile

- Schutz vor unerwünschten Netzwerkverbindungen.
- Einfache Verwaltung von Ports.
- Übersichtliche Regeln.
- Erhöhte Netzwerksicherheit.

### Nachteile

- Falsche Regeln können legitime Verbindungen blockieren.
- Eine Firewall schützt nicht vor allen Angriffen.
- Die Konfiguration muss regelmäßig überprüft werden.

## Installation

```bash
sudo apt update
sudo apt install ufw
```

## Status überprüfen

```bash
sudo systemctl status ufw
```

```bash
sudo ufw status verbose
```

## Firewall aktivieren

```bash
sudo ufw enable
```

## Standardregeln

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

## Port 4242 freigeben

```bash
sudo ufw allow 4242/tcp
```

Port 4242 ist der SSH-Port dieses Projekts.

## Aktive Regeln anzeigen

```bash
sudo ufw status numbered
```

## Port 8080 freigeben

```bash
sudo ufw allow 8080/tcp
```

Kontrolle:

```bash
sudo ufw status numbered
```

## Port 8080 wieder entfernen

```bash
sudo ufw delete allow 8080/tcp
```

Kontrolle:

```bash
sudo ufw status verbose
```

## Firewall deaktivieren

```bash
sudo ufw disable
```

Dieser Befehl sollte während der normalen Systemkonfiguration nicht ohne Grund verwendet werden.

# 10. SSH

## Was ist SSH?

SSH bedeutet Secure Shell.

Es ist ein Netzwerkprotokoll, das eine verschlüsselte Verbindung zwischen zwei Computern ermöglicht.

SSH wird verwendet, um einen entfernten Computer sicher zu verwalten.

### Vorteile

- Verschlüsselte Kommunikation.
- Sichere Fernverwaltung.
- Authentifizierung mit Passwort oder SSH-Schlüssel.
- Sichere Übertragung von Befehlen.

## Installation

```bash
sudo apt update
sudo apt install openssh-server
```

## Status überprüfen

```bash
sudo systemctl status ssh
```

## SSH-Konfiguration

Die Konfigurationsdatei befindet sich hier:

```text
/etc/ssh/sshd_config
```

Öffnen:

```bash
sudo nano /etc/ssh/sshd_config
```

Wichtige Einstellungen:

```text
Port 4242
PermitRootLogin no
```

Die Einstellung zur Passwortauthentifizierung hängt von der gewählten Anmeldemethode ab.

Beispielsweise:

```text
PasswordAuthentication yes
```

## Konfiguration überprüfen

```bash
sudo sshd -t
```

Wenn keine Fehlermeldung erscheint, ist die Syntax korrekt.

## SSH neu starten

```bash
sudo systemctl restart ssh
```

## SSH-Status überprüfen

```bash
sudo systemctl status ssh
```

## Verwendeten Port überprüfen

```bash
sudo ss -tlnp
```

Nur die SSH-Verbindung auf Port 4242 überprüfen:

```bash
sudo ss -tlnp | grep 4242
```

## IP-Adresse anzeigen

```bash
hostname -I
```

## SSH-Verbindung herstellen

Von einem anderen Computer:

```bash
ssh -p 4242 evaluator@IP-ADRESSE
```

Beispiel:

```bash
ssh -p 4242 evaluator@192.168.56.101
```

## Root-Login testen

```bash
ssh -p 4242 root@IP-ADRESSE
```

Die Anmeldung muss aufgrund der Einstellung `PermitRootLogin no` abgelehnt werden.

# 11. AppArmor vs. SELinux

## Was ist AppArmor?

AppArmor ist ein Linux-Sicherheitsmodul.

Es kontrolliert, auf welche Dateien und Ressourcen ein Programm zugreifen darf.

AppArmor arbeitet hauptsächlich mit Profilen, die für einzelne Anwendungen definiert werden.

### Vorteile

- Einfache Verwaltung.
- Anwendungsbezogene Sicherheitsprofile.
- Gute Integration in Debian.
- Einschränkung von Programmen auf notwendige Ressourcen.

### Nachteile

- Profile müssen korrekt gepflegt werden.
- Nicht jede Anwendung besitzt automatisch ein passendes Profil.

## Was ist SELinux?

SELinux bedeutet Security-Enhanced Linux.

Es ist ein Sicherheitsmechanismus, der Zugriffe anhand von Sicherheitsrichtlinien und Sicherheitskontexten kontrolliert.

### Vorteile

- Sehr detaillierte Zugriffskontrolle.
- Starke Sicherheitsrichtlinien.
- Geeignet für komplexe Serverumgebungen.

### Nachteile

- Komplexere Konfiguration.
- Sicherheitskontexte können schwer zu verstehen sein.
- Fehlerhafte Richtlinien können Anwendungen beeinträchtigen.

## Vergleich

| AppArmor | SELinux |
|---|---|
| Profilbasiert | Labelbasiert |
| Einfacher zu verwalten | Komplexer |
| Verwendet Pfade | Verwendet Sicherheitskontexte |
| Standardmäßig bei Debian | Standardmäßig bei Rocky |

## AppArmor überprüfen

```bash
sudo aa-status
```

Dienststatus:

```bash
sudo systemctl status apparmor
```

# 12. UFW vs. firewalld

## UFW

UFW ist ein einfaches Werkzeug zur Verwaltung der Firewall.

Es eignet sich besonders für einfache Konfigurationen.

Beispiel:

```bash
sudo ufw allow 4242/tcp
```

## firewalld

firewalld ist ein dynamisches Firewall-Verwaltungswerkzeug, das häufig unter Rocky Linux verwendet wird.

Es unterstützt Zonen und unterschiedliche Netzwerkbereiche.

Beispiel:

```bash
sudo firewall-cmd --add-port=4242/tcp --permanent
```

Änderungen übernehmen:

```bash
sudo firewall-cmd --reload
```

## Vergleich

| UFW | firewalld |
|---|---|
| Einfach zu bedienen | Umfangreiche Funktionen |
| Regelbasierte Verwaltung | Zonenbasierte Verwaltung |
| Häufig bei Debian | Häufig bei Rocky |
| Gut für einfache Systeme | Gut für komplexere Netzwerke |

# 13. VirtualBox vs. UTM

## VirtualBox

VirtualBox ist eine Virtualisierungssoftware von Oracle.

Sie ermöglicht das Erstellen und Ausführen virtueller Maschinen.

### Vorteile

- Plattformübergreifend.
- Große Benutzercommunity.
- Gute Dokumentation.
- Viele Konfigurationsmöglichkeiten.

### Nachteile

- Kann auf bestimmten Systemen zusätzliche Konfiguration benötigen.
- Die Leistung hängt von der Hardware und dem Host-System ab.

## UTM

UTM ist eine Virtualisierungssoftware, die besonders auf macOS und iOS eingesetzt wird.

Sie basiert unter anderem auf QEMU.

### Vorteile

- Gute Integration in Apple-Systeme.
- Unterstützt verschiedene Betriebssysteme.
- Einfache grafische Bedienung.

### Nachteile

- Weniger plattformübergreifend als VirtualBox.
- Einige Funktionen hängen von der verwendeten Hardware ab.

## Vergleich

| VirtualBox | UTM |
|---|---|
| Windows, Linux und macOS | Vor allem Apple-Systeme |
| Oracle-Produkt | Basiert auf QEMU |
| Breite Plattformunterstützung | Starke Apple-Integration |
| VDI-Diskformat | Unterschiedliche Diskformate |

# 14. Monitoring-Skript

## Was ist ein Monitoring-Skript?

Ein Monitoring-Skript überwacht den Zustand eines Systems und zeigt wichtige Informationen an.

In diesem Projekt wird ein Bash-Skript verwendet, das alle zehn Minuten ausgeführt wird.

Es zeigt unter anderem:

- Architektur des Betriebssystems.
- Anzahl der physischen Prozessoren.
- Anzahl der virtuellen Prozessoren.
- Arbeitsspeichernutzung.
- Festplattennutzung.
- CPU-Auslastung.
- Zeitpunkt des letzten Neustarts.
- LVM-Status.
- Anzahl der aktiven TCP-Verbindungen.
- Anzahl der angemeldeten Benutzer.
- IP-Adresse und MAC-Adresse.
- Anzahl der sudo-Befehle.

## Was ist Cron?

Cron ist ein Dienst unter Linux, der Aufgaben automatisch zu bestimmten Zeiten ausführt.

Die Aufgaben werden in sogenannten Crontabs gespeichert.

## Cron-Status überprüfen

```bash
sudo systemctl status cron
```

## Crontab anzeigen

```bash
sudo crontab -l
```

Crontab bearbeiten:

```bash
sudo crontab -e
```

## Beispiel: Skript alle zehn Minuten ausführen

```text
*/10 * * * * /usr/local/bin/monitoring.sh
```

Diese Regel führt das Skript alle zehn Minuten aus.

## Skript manuell ausführen

```bash
sudo /usr/local/bin/monitoring.sh
```

## Skript-Rechte überprüfen

```bash
ls -l /usr/local/bin/monitoring.sh
```

## Skript anzeigen

```bash
cat /usr/local/bin/monitoring.sh
```

## Skript bearbeiten

```bash
sudo nano /usr/local/bin/monitoring.sh
```

## Cron-Logs überprüfen

```bash
sudo journalctl -u cron
```

## Letzte Cron-Einträge anzeigen

```bash
sudo journalctl -u cron -n 50
```

## Skript alle Minuten ausführen

Während der Verteidigung kann die Cron-Regel vorübergehend geändert werden:

```text
* * * * * /usr/local/bin/monitoring.sh
```

Nach dem Test muss die ursprüngliche Regel wiederhergestellt werden.

## Skript stoppen, ohne den Code zu ändern

Die Ausführung kann über die Cron-Konfiguration gestoppt werden, indem der entsprechende Cron-Eintrag entfernt oder auskommentiert wird.

Der Inhalt der Skriptdatei bleibt unverändert.

Danach können die Eigenschaften überprüft werden:

```bash
ls -l /usr/local/bin/monitoring.sh
```

```bash
sha256sum /usr/local/bin/monitoring.sh
```

```bash
stat /usr/local/bin/monitoring.sh
```

Wichtig: Die Datei selbst darf nicht verändert oder gelöscht werden.

# 15. Wichtige Befehle für die Verteidigung

## A. Repository und Signature

Repository klonen:

```bash
git clone GIT-REPOSITORY-URL
```

In das Repository wechseln:

```bash
cd REPOSITORY-NAME
```

Dateien anzeigen:

```bash
ls -la
```

README überprüfen:

```bash
cat README.md
```

Signature-Datei überprüfen:

```bash
cat signature.txt
```

Signatur der virtuellen Festplatte erstellen:

```bash
sha1sum /PFAD/ZUR/VM-DISK.vdi
```

Signaturen vergleichen:

```bash
diff signature.txt <(sha1sum /PFAD/ZUR/VM-DISK.vdi)
```

Wenn keine Ausgabe erscheint, sind die Inhalte identisch.

Hinweis: Es muss exakt derselbe Hash-Algorithmus verwendet werden, mit dem `signature.txt` erstellt wurde. Bei UTM kann das Diskformat anders sein.

## B. VirtualBox überprüfen

Alle virtuellen Maschinen anzeigen:

```bash
VBoxManage list vms
```

Laufende virtuelle Maschinen anzeigen:

```bash
VBoxManage list runningvms
```

Informationen über eine virtuelle Maschine anzeigen:

```bash
VBoxManage showvminfo "VM-NAME"
```

Snapshots anzeigen:

```bash
VBoxManage snapshot "VM-NAME" list
```

## C. Hostname

Aktuellen Hostname anzeigen:

```bash
hostname
```

Weitere Informationen:

```bash
hostnamectl
```

Hostname ändern:

```bash
sudo hostnamectl set-hostname evaluator42
```

Nach dem Neustart überprüfen:

```bash
hostnamectl
```

Ursprünglichen Hostname wiederherstellen:

```bash
sudo hostnamectl set-hostname mkazemir42
```

## D. Systeminformationen

Betriebssystem anzeigen:

```bash
cat /etc/os-release
```

Kernel-Version anzeigen:

```bash
uname -a
```

Systemlaufzeit anzeigen:

```bash
uptime
```

Letzten Neustart anzeigen:

```bash
who -b
```

Angemeldete Benutzer anzeigen:

```bash
who
```

## E. Dienste überprüfen

Alle aktiven Dienste anzeigen:

```bash
systemctl list-units --type=service --state=running
```

SSH überprüfen:

```bash
sudo systemctl status ssh
```

UFW überprüfen:

```bash
sudo systemctl status ufw
```

Cron überprüfen:

```bash
sudo systemctl status cron
```

AppArmor überprüfen:

```bash
sudo systemctl status apparmor
```

## F. Netzwerk

IP-Adresse anzeigen:

```bash
ip addr
```

Routing-Tabelle anzeigen:

```bash
ip route
```

Offene Ports anzeigen:

```bash
sudo ss -tulpen
```

TCP-Verbindungen anzeigen:

```bash
ss -tn
```

Hostname anzeigen:

```bash
hostname -I
```

## G. Benutzer und Gruppen

Aktuellen Benutzer anzeigen:

```bash
whoami
```

Benutzerinformationen:

```bash
id mkazemir
```

Gruppen anzeigen:

```bash
groups mkazemir
```

Benutzer erstellen:

```bash
sudo adduser evaluator
```

Gruppe erstellen:

```bash
sudo groupadd evaluating
```

Benutzer einer Gruppe hinzufügen:

```bash
sudo usermod -aG evaluating evaluator
```

Gruppenzugehörigkeit überprüfen:

```bash
id evaluator
```

## H. Speicherplatz und Partitionen

Festplatten anzeigen:

```bash
lsblk
```

Dateisysteme anzeigen:

```bash
lsblk -f
```

Speicherplatz anzeigen:

```bash
df -h
```

LVM Physical Volumes:

```bash
sudo pvs
```

LVM Volume Groups:

```bash
sudo vgs
```

LVM Logical Volumes:

```bash
sudo lvs
```

## I. Passwortinformationen

Passwortregeln anzeigen:

```bash
sudo cat /etc/login.defs
```

PAM-Konfiguration anzeigen:

```bash
sudo cat /etc/pam.d/common-password
```

Pwquality-Konfiguration anzeigen:

```bash
sudo cat /etc/security/pwquality.conf
```

Passwortalter anzeigen:

```bash
sudo chage -l evaluator
```

## J. SUDO

SUDO-Version anzeigen:

```bash
sudo --version
```

SUDO-Konfiguration bearbeiten:

```bash
sudo visudo
```

SUDO-Logs anzeigen:

```bash
sudo ls -la /var/log/sudo/
```

SUDO-Log lesen:

```bash
sudo cat /var/log/sudo/sudo.log
```

SUDO testen:

```bash
sudo whoami
```

## K. Firewall

Firewall-Status:

```bash
sudo ufw status verbose
```

Regeln nummeriert anzeigen:

```bash
sudo ufw status numbered
```

Port 4242 freigeben:

```bash
sudo ufw allow 4242/tcp
```

Port 8080 freigeben:

```bash
sudo ufw allow 8080/tcp
```

Port 8080 entfernen:

```bash
sudo ufw delete allow 8080/tcp
```

## L. SSH

SSH-Konfiguration anzeigen:

```bash
sudo cat /etc/ssh/sshd_config
```

Konfiguration überprüfen:

```bash
sudo sshd -t
```

SSH neu starten:

```bash
sudo systemctl restart ssh
```

SSH-Port überprüfen:

```bash
sudo ss -tlnp | grep 4242
```

SSH-Verbindung herstellen:

```bash
ssh -p 4242 evaluator@IP-ADRESSE
```

Root-Login testen:

```bash
ssh -p 4242 root@IP-ADRESSE
```

## M. Monitoring und Cron

Skript anzeigen:

```bash
cat /usr/local/bin/monitoring.sh
```

Skript ausführen:

```bash
sudo /usr/local/bin/monitoring.sh
```

Crontab anzeigen:

```bash
sudo crontab -l
```

Crontab bearbeiten:

```bash
sudo crontab -e
```

Cron-Status:

```bash
sudo systemctl status cron
```

Cron-Logs:

```bash
sudo journalctl -u cron -n 50
```

Skript-Rechte:

```bash
ls -l /usr/local/bin/monitoring.sh
```

Skript-Hash:

```bash
sha256sum /usr/local/bin/monitoring.sh
```

---

# 16. Wichtige Fragen während der Verteidigung

### Was ist der Unterschied zwischen apt und aptitude?

APT ist ein Paketverwaltungswerkzeug für Debian.

Aptitude ist eine alternative Paketverwaltung mit einer interaktiven Benutzeroberfläche und zusätzlichen Funktionen zur Verwaltung von Abhängigkeiten.

Beispiele:

```bash
sudo apt update
sudo aptitude update
```

### Was ist der Unterschied zwischen apt update und apt upgrade?

`apt update` aktualisiert die Paketlisten.

`apt upgrade` installiert verfügbare Aktualisierungen der installierten Pakete.

### Was ist der Unterschied zwischen su und sudo?

`su` wechselt zu einem anderen Benutzer, standardmäßig zu Root.

`sudo` führt einen einzelnen Befehl mit den Berechtigungen eines anderen Benutzers aus.

### Was ist der Unterschied zwischen TCP und UDP?

TCP ist verbindungsorientiert und gewährleistet eine zuverlässige Datenübertragung.

UDP ist verbindungslos und bietet eine schnellere, aber nicht garantierte Datenübertragung.

### Was ist ein Port?

Ein Port ist eine logische Kommunikationsschnittstelle, über die Netzwerkdienste erreichbar sind.

Beispiel: SSH verwendet in diesem Projekt Port 4242.

### Was bedeutet localhost?

Localhost bezeichnet den eigenen Computer.

Die zugehörige IPv4-Adresse ist normalerweise:

```text
127.0.0.1
```

### Was ist der Unterschied zwischen Root und einem normalen Benutzer?

Root besitzt administrative Rechte auf dem gesamten System.

Ein normaler Benutzer besitzt eingeschränkte Rechte und benötigt SUDO für administrative Aufgaben.

### Warum sollte man sich nicht direkt als Root anmelden?

Ein direkter Root-Login erhöht das Sicherheitsrisiko.

Mit SUDO können administrative Aufgaben kontrollierter und nachvollziehbarer ausgeführt werden.

### Was bedeutet der SSH-Port 4242?

Es handelt sich um den in diesem Projekt festgelegten SSH-Port anstelle des Standardports 22.

### Warum wird eine Firewall verwendet?

Eine Firewall kontrolliert Netzwerkverbindungen und verhindert unerwünschten Zugriff auf das System.

### Warum ist AppArmor wichtig?

AppArmor beschränkt die Zugriffsrechte einzelner Anwendungen und reduziert dadurch mögliche Schäden bei Sicherheitsproblemen.

### Was bedeutet Cron?

Cron ist ein Linux-Dienst, der Aufgaben automatisch zu festgelegten Zeitpunkten ausführt.

### Was bedeutet LVM?

LVM ist ein flexibles System zur Verwaltung logischer Speicherbereiche, mit dem sich Speicherplatz einfacher organisieren und verändern lässt.

---

# 17. Abschließende Checkliste für die Verteidigung

Vor der Verteidigung sollten folgende Punkte überprüft werden:

- [ ] README.md befindet sich im Root-Verzeichnis.
- [ ] Erste README-Zeile entspricht den 42-Anforderungen.
- [ ] Alle erforderlichen Vergleiche sind enthalten.
- [ ] signature.txt ist vorhanden.
- [ ] Die VM-Signatur stimmt mit signature.txt überein.
- [ ] Keine Snapshots vorhanden.
- [ ] Die virtuelle Maschine ist vor der Verteidigung ausgeschaltet.
- [ ] Kein grafisches Benutzerinterface beim Start.
- [ ] Hostname entspricht mkazemir42.
- [ ] Debian ist korrekt installiert.
- [ ] Partitionierung und LVM sind korrekt eingerichtet.
- [ ] Benutzer mkazemir existiert.
- [ ] Benutzer mkazemir gehört zu sudo und user42.
- [ ] Passwortregeln sind korrekt konfiguriert.
- [ ] Die Gruppe evaluating kann erstellt werden.
- [ ] SUDO ist installiert und konfiguriert.
- [ ] SUDO-Logs werden gespeichert.
- [ ] UFW ist installiert und aktiv.
- [ ] Port 4242 ist freigegeben.
- [ ] Port 8080 kann testweise freigegeben und wieder entfernt werden.
- [ ] SSH ist installiert und aktiv.
- [ ] SSH verwendet ausschließlich Port 4242.
- [ ] Root-Login über SSH ist deaktiviert.
- [ ] Monitoring-Skript funktioniert.
- [ ] Cron führt das Skript alle zehn Minuten aus.
- [ ] Das Skript kann für den Test jede Minute ausgeführt werden.
- [ ] Die automatische Ausführung kann ohne Änderung des Skripts gestoppt werden.

---

**Ende der Dokumentation – Born2beroot / Debian / 42**

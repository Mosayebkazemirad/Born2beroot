# Born2beroot – Defense Guide (Debian)

*This activity has been created as part of the 42 curriculum by mkazemir*

## 1. README und Repository

Repository klonen:

```bash
git clone <repository-url>
cd <repository-name>
ls -la
cat README.md
```

Signature überprüfen:

```bash
cat signature.txt
sha1sum /path/to/disk.vdi
diff signature.txt <(sha1sum /path/to/disk.vdi)
```

Keine Ausgabe von `diff` bedeutet, dass beide Dateien identisch sind.

Snapshots überprüfen und sicherstellen, dass die VM ausgeschaltet ist.

## 2. Virtuelle Maschine und Betriebssystem

### Hostname überprüfen

```bash
hostnamectl
```

Hostname ändern:

```bash
sudo hostnamectl set-hostname evaluator42
```

Nach dem Neustart:

```bash
hostnamectl
```

Ursprünglichen Hostname wiederherstellen:

```bash
sudo hostnamectl set-hostname mkazemir42
```

### Betriebssystem überprüfen

```bash
cat /etc/os-release
```

### Partitionen anzeigen

```bash
lsblk
lsblk -f
df -h
sudo pvs
sudo vgs
sudo lvs
```

**LVM erklären:**

LVM bedeutet Logical Volume Manager. Es ermöglicht eine flexible Verwaltung des Speicherplatzes durch Physical Volumes, Volume Groups und Logical Volumes.

### Virtuelle Maschine erklären

Eine virtuelle Maschine ist ein softwarebasierter Computer, der virtuelle Hardware verwendet. Ein Hypervisor verwaltet die Ressourcen des Host-Computers.

## 3. Benutzerverwaltung und Passwortregeln

### Benutzer überprüfen

```bash
id mkazemir
groups mkazemir
```

Der Benutzer muss Mitglied von `sudo` und `user42` sein.

### Neuen Benutzer erstellen

```bash
sudo adduser evaluator
```

### Passwortregeln überprüfen

```bash
sudo cat /etc/login.defs
sudo cat /etc/pam.d/common-password
sudo cat /etc/security/pwquality.conf
```

Passwortinformationen:

```bash
sudo chage -l evaluator
```

### Gruppe erstellen

```bash
sudo groupadd evaluating
sudo usermod -aG evaluating evaluator
id evaluator
```

**Passwortrichtlinien erklären:**

Passwortrichtlinien erhöhen die Sicherheit durch Mindestlänge, Komplexität und begrenzte Gültigkeitsdauer.

Vorteil: Schutz vor schwachen Passwörtern.

Nachteil: Benutzer müssen ihre Passwörter regelmäßig ändern und sich komplexere Passwörter merken.

## 4. SUDO

Installation und Version überprüfen:

```bash
sudo --version
```

Benutzer zur Gruppe hinzufügen:

```bash
sudo usermod -aG sudo evaluator
```

Konfiguration öffnen:

```bash
sudo visudo
```

SUDO-Logs überprüfen:

```bash
sudo ls -la /var/log/sudo/
sudo cat /var/log/sudo/sudo.log
```

SUDO testen:

```bash
sudo whoami
```

Logs erneut überprüfen:

```bash
sudo tail -n 20 /var/log/sudo/sudo.log
```

**SUDO erklären:**

SUDO ermöglicht normalen Benutzern, administrative Befehle auszuführen, ohne sich direkt als Root anzumelden.

## 5. Firewall – UFW

Status überprüfen:

```bash
sudo systemctl status ufw
sudo ufw status verbose
```

Aktive Regeln anzeigen:

```bash
sudo ufw status numbered
```

Port 4242 freigeben:

```bash
sudo ufw allow 4242/tcp
```

Port 8080 testweise freigeben:

```bash
sudo ufw allow 8080/tcp
```

Regeln überprüfen:

```bash
sudo ufw status numbered
```

Port 8080 wieder löschen:

```bash
sudo ufw delete allow 8080/tcp
```

**UFW erklären:**

UFW ist eine Firewall-Verwaltung für Linux. Sie kontrolliert eingehende und ausgehende Netzwerkverbindungen und schützt das System vor unerwünschtem Zugriff.

## 6. SSH

Installation:

```bash
sudo apt install openssh-server
```

Status überprüfen:

```bash
sudo systemctl status ssh
```

Konfiguration öffnen:

```bash
sudo nano /etc/ssh/sshd_config
```

Wichtige Einstellungen:

```text
Port 4242
PermitRootLogin no
```

Konfiguration überprüfen:

```bash
sudo sshd -t
```

SSH neu starten:

```bash
sudo systemctl restart ssh
```

Port überprüfen:

```bash
sudo ss -tlnp | grep ssh
```

IP-Adresse anzeigen:

```bash
hostname -I
```

Verbindung herstellen:

```bash
ssh -p 4242 evaluator@IP-ADRESSE
```

Root-Login testen:

```bash
ssh -p 4242 root@IP-ADRESSE
```

**SSH erklären:**

SSH bedeutet Secure Shell. Es ermöglicht eine verschlüsselte Verbindung zu einem entfernten Computer und eine sichere Fernverwaltung.

## 7. Monitoring-Skript und Cron

Skript anzeigen:

```bash
cat /usr/local/bin/monitoring.sh
```

Skript manuell ausführen:

```bash
sudo /usr/local/bin/monitoring.sh
```

Berechtigungen überprüfen:

```bash
ls -l /usr/local/bin/monitoring.sh
```

Cron-Status:

```bash
sudo systemctl status cron
```

Crontab anzeigen:

```bash
sudo crontab -l
```

Crontab bearbeiten:

```bash
sudo crontab -e
```

Alle 10 Minuten:

```text
*/10 * * * * /usr/local/bin/monitoring.sh
```

Alle Minuten (Test):

```text
* * * * * /usr/local/bin/monitoring.sh
```

Cron-Logs:

```bash
sudo journalctl -u cron -n 50
```

Skript-Hash und Rechte überprüfen:

```bash
sha256sum /usr/local/bin/monitoring.sh
stat /usr/local/bin/monitoring.sh
```

**Cron erklären:**

Cron ist ein Dienst, der Aufgaben automatisch zu bestimmten Zeitpunkten ausführt.

**Skript stoppen:**

Den entsprechenden Cron-Eintrag entfernen oder auskommentieren, ohne das Skript selbst zu verändern.

## 8. Wichtige theoretische Fragen

| Frage | Kurze Antwort auf Deutsch |
|---|---|
| Was ist Debian? | Debian ist eine stabile und freie Linux-Distribution. |
| Was ist Rocky Linux? | Rocky Linux ist eine Enterprise-orientierte Linux-Distribution. |
| Was ist APT? | APT verwaltet Softwarepakete unter Debian. |
| Was ist Aptitude? | Aptitude ist eine alternative Paketverwaltung für Debian. |
| Was ist AppArmor? | AppArmor kontrolliert den Zugriff von Anwendungen auf Systemressourcen. |
| Was ist SELinux? | SELinux ist ein Sicherheitsmechanismus mit detaillierten Zugriffskontrollen. |
| Was ist UFW? | UFW ist ein einfaches Werkzeug zur Verwaltung der Firewall. |
| Was ist firewalld? | firewalld ist ein dynamisches Firewall-Verwaltungswerkzeug. |
| Was ist VirtualBox? | VirtualBox ist eine Virtualisierungssoftware von Oracle. |
| Was ist UTM? | UTM ist eine Virtualisierungssoftware für Apple-Systeme. |
| Was ist LVM? | LVM ermöglicht eine flexible Verwaltung von Speicherplatz. |
| Was ist SUDO? | SUDO ermöglicht administrative Befehle mit erhöhten Rechten. |
| Was ist SSH? | SSH ermöglicht eine verschlüsselte Fernverbindung. |
| Was ist Cron? | Cron führt Aufgaben automatisch zu festgelegten Zeiten aus. |

## 9. Defense-Checkliste

- [ ] Repository korrekt geklont.
- [ ] README.md vorhanden und vollständig.
- [ ] signature.txt vorhanden und korrekt.
- [ ] Keine Snapshots vorhanden.
- [ ] VM vor der Verteidigung ausgeschaltet.
- [ ] Kein grafisches Interface beim Start.
- [ ] Hostname korrekt und änderbar.
- [ ] Debian korrekt installiert.
- [ ] Partitionen und LVM überprüft.
- [ ] Benutzer mkazemir gehört zu sudo und user42.
- [ ] Passwortregeln funktionieren.
- [ ] Gruppe evaluating erstellt und zugewiesen.
- [ ] SUDO funktioniert und Logs werden gespeichert.
- [ ] UFW läuft und Port 4242 ist freigegeben.
- [ ] Port 8080 kann hinzugefügt und gelöscht werden.
- [ ] SSH läuft ausschließlich über Port 4242.
- [ ] Root-Login über SSH ist deaktiviert.
- [ ] Monitoring-Skript funktioniert.
- [ ] Cron führt das Skript alle 10 Minuten aus.
- [ ] Skript kann jede Minute ausgeführt werden.
- [ ] Cron-Ausführung kann ohne Änderung des Skripts gestoppt werden.

**Ende des Defense Guide – Born2beroot / Debian**

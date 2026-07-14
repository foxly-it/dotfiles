# ⚠️ Legacy: Foxly MOTD

> [!CAUTION]
> Diese Version wird nicht mehr weiterentwickelt und erhält keine Updates oder
> Fehlerbehebungen. Der Ordner bleibt ausschließlich als historische Referenz
> und zur Unterstützung bestehender Migrationen erhalten.
>
> This version is no longer maintained and receives no updates or fixes. This
> directory is retained solely for historical reference and existing migrations.
>
> **Aktiv gepflegte Version / actively maintained version:**
> [foxly-it/foxly-motd](https://github.com/foxly-it/foxly-motd)
>
> **Website & Installer:** [motd.foxly.de](https://motd.foxly.de/)
>
> **Migration:** [Deutsche Anleitung](https://github.com/foxly-it/foxly-motd#migration-der-alten-dotfiles-version) ·
> [English guide](https://github.com/foxly-it/foxly-motd#migrating-the-legacy-dotfiles-version)

Für Neuinstallationen, Updates und Migrationen bitte ausschließlich die neue
Version verwenden:

```bash
curl -fsSL https://motd.foxly.de/install.sh | sudo bash
```

---

<!-- Foxly IT MOTD / Sysinfo -->
![Made by Foxly IT](https://img.shields.io/badge/Made%20by-Foxly%20IT-6f42c1?style=for-the-badge&logo=github&logoColor=white)
![Shell Script](https://img.shields.io/badge/Bash-Script-2b9348?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux-lightgrey?style=for-the-badge&logo=linux&logoColor=white)
![License](https://img.shields.io/badge/license-Foxly%20Open%20License%20(FOL--1.0)-6f42c1?style=for-the-badge)

![MOTD-Header](asset/motd.jpg)

# Historische Dokumentation: MOTD – farbiger Hostname + deutsches System-Dashboard

Dieses Projekt liefert ein modernes, dynamisches MOTD:
- 🌈 Hostname-Banner (FIGlet + lolcat, mit TTY-losen Logins kompatibel)
- 🇩🇪 deutsche Systemlaufzeit (ab ≥ 1 Woche ohne Stunden/Minuten)
- 📊 Systemlast in %, RAM/Swap-Nutzung, freier Speicherplatz in % uvm.
- 🌐 nur **Hardware-NICs** (keine Docker/veth/lo), mehrere IPs werden sauber angezeigt
- 🎨 angenehmes Grün für die Tabelle; **nur die Werte** von „Aktueller Nutzer“ & „Remote Host“ werden mit einem gut lesbaren lolcat-Verlauf eingefärbt

> Getestet auf Ubuntu/Debian mit `pam_motd`/`run-parts`.

---
## Abhängigkeiten
```bash
sudo apt-get update
sudo apt-get install -y figlet ruby iproute2 procps util-linux
sudo gem install lolcat --no-document
# Sicherstellen, dass lolcat systemweit erreichbar ist
command -v /usr/local/bin/lolcat >/dev/null || sudo ln -s "$(command -v lolcat)" /usr/local/bin/lolcat
```
> Erledigt das Installationsscript von allein.


## Installation

Der bisherige Installer ist veraltet und soll nicht mehr ausgeführt werden.
Der aktuelle Installer erkennt vorhandene Installationen und bietet die sichere
Migration auf Foxly MOTD an:

```bash
curl -fsSL https://motd.foxly.de/install.sh | sudo bash
```

### Deaktivieren der Ubuntu-Standardmeldungen
```bash
sudo chmod -x /etc/update-motd.d/80-* /etc/update-motd.d/90-* /etc/update-motd.d/91-*
```

## Vorschau
```bash
sudo run-parts /etc/update-motd.d
```

## Troubleshooting
**Keine Farben beim Login?**
- `lolcat` wird mit `-f` auf TTY-lose Ausgaben gezwungen. Prüfe: `command -v /usr/local/bin/lolcat` → Pfad muss existieren.

**Remote Host zeigt `N/A?`**
- Manche Umgebungen befüllen utmp/Env nicht. Wir versuchen: `SSH_CLIENT` → `who --ips` → `who -m` → `ss` (Peer aus sshd). Prüfe manuell:

```bash
echo "$SSH_CLIENT" ; echo "$SSH_CONNECTION"
tty
who --ips ; who -m
ss -Htnp state established | head
```

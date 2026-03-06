# 🎛️ Kodi Repository Generator

Ein Python-basiertes Tool zum automatischen Generieren und Aktualisieren von Kodi Addon-Repositories. Es liest Addon-Quellen aus konfigurierbaren Git-Repositories, paketiert Addons und verwaltet Versionen im Zielverzeichnis.

> Entwickelt von **Kodiman_Himself** · Basierend auf dem originalen Team-Kodi-Framework · Lizenz: GPL v3

---

## ✨ Features

- Automatisches Einlesen von Addon-Quellen aus mehreren Git-Repositories
- Unterstützung für **Scripts, Plugins, Skins, Scrapers, Webinterfaces, Resources & Binaries**
- Konfigurierbare Mindestversionen pro Addon
- Automatisches Löschen veralteter Versionen (konfigurierbare Anzahl)
- Unterstützung von **TexturePacker** für Skin-Ressourcen
- Einfache Konfiguration über `.cfg`-Datei
- Zwei Betriebsmodi: `updaterepo.py` (vollständig) & `updaterepo_simple.py` (vereinfacht)

---

## 📁 Projektstruktur

```
repository-generator/
├── updaterepo.py           # Hauptskript (vollständiger Modus)
├── updaterepo_simple.py    # Vereinfachtes Skript
├── update_indexes.py       # Index-Aktualisierung
├── update.sh               # Shell-Wrapper
├── example.cfg             # Beispiel-Konfigurationsdatei
├── indexer/                # Indexer-Modul
└── packager/               # Packager-Modul (inkl. TexturePacker-Support)
```

---

## ⚙️ Voraussetzungen

- Python 2.7 oder Python 3.x
- `GitPython` (`git`-Modul)
- `TexturePacker` (für Skin-Repositories, optional)
- Lokale Klone der Addon-Quell-Repositories

---

## 🚀 Installation

### 1. Repository klonen

```bash
git clone https://github.com/Kodiman1402/repository-generator.git
cd repository-generator
```

### 2. Abhängigkeiten installieren

```bash
pip install gitpython
```

> Für Python 3 ggf. `pip3` verwenden.

### 3. Konfigurationsdatei erstellen

Kopiere die Beispielkonfiguration und passe sie an:

```bash
cp example.cfg config.cfg
nano config.cfg
```

### 4. Konfiguration anpassen

```ini
[general]
destination = /pfad/zu/deinem/addon-output/   # Zielverzeichnis für das fertige Repo
version_to_keep = 3                           # Anzahl der zu behaltenden Versionen
texturepacker = /pfad/zu/TexturePacker        # Optionaler TexturePacker-Pfad

[debug]
level = 10         # Logging-Level (10=DEBUG, 20=INFO, 30=WARNING)
fetch_remotes = True

[configuration_repo]
location = /pfad/zu/deinem/config-repo
branch = master
remote_name = origin
filename = targets.cfg

[source_repo]
remote_name = origin
locations =
    /pfad/zu/repo-scripts,
    /pfad/zu/repo-plugins,
    /pfad/zu/repo-skins

[binary_repo]
locations =
    /pfad/zu/repo-binary1
```

### 5. Skript ausführen

```bash
python updaterepo.py config.cfg
```

Oder mit dem Shell-Wrapper:

```bash
bash update.sh
```

Für den vereinfachten Modus (ohne TexturePacker-Pflicht):

```bash
python updaterepo_simple.py config.cfg
```

---

## 🔄 Automatisierung (Cron)

Um das Repo regelmäßig zu aktualisieren, trage einen Cronjob ein:

```bash
crontab -e
```

Beispiel – stündliche Ausführung:

```
0 * * * * /usr/bin/python /pfad/zu/repository-generator/updaterepo.py /pfad/zu/config.cfg >> /var/log/kodi-repo.log 2>&1
```

---

## 🐛 Fehlerbehebung

| Problem | Lösung |
|---|---|
| `Could not read config file` | Pfad zur `config.cfg` prüfen |
| `Could not invoke TexturePacker` | TexturePacker-Pfad in `config.cfg` setzen oder `updaterepo_simple.py` nutzen |
| `git`-Modul nicht gefunden | `pip install gitpython` ausführen |
| Kein Output im Zielverzeichnis | `destination`-Pfad existiert und ist beschreibbar? |

---

## 📄 Lizenz

Dieses Projekt steht unter der [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html).

---

*Made with ❤️ by [Kodiman_Himself](https://github.com/Kodiman1402)*

# Fuhrparkverwaltungs-Tagebuch

## Einleitung

Dieser Teil des Wikis soll unseren Prozess bei der Entwicklung unseres Programms dokumentieren. Gleichzeitig soll hier eine Knowledge Base entstehen, in welcher Wissen zu Fragen/Themen abgelegt werden kann

## Relevante Themen zu Lernen/Recherche

### Überblick

- OOP
- [Persistente Speicherung von Daten](https://github.com/nikohhek/Fuhrparktverwaltung/wiki/diary#persistente-speicherung-von-daten)
- [Deployment für verschiedene Betriebssysteme (Linux, Windows, Mac)](https://github.com/nikohhek/Fuhrparktverwaltung/wiki/diary#deployment-f%C3%BCr-verschiedene-betriebssysteme-linux-windows-mac)
- [Wie baue ich konsolenbasierte Anwendungen?](https://github.com/nikohhek/Fuhrparktverwaltung/wiki/diary#wie-baue-ich-konsolenbasierte-anwendungen)
- UML-Klassendiagramme
- [Clean Code](https://github.com/nikohhek/Fuhrparktverwaltung/wiki/diary#clean-code)

### Persistente Speicherung von Daten

#### ChatGPT-Results

##### Betriebssystemgerechte Speicherorte

Warum wichtig?  
- Jedes OS hat **vorgegebene Verzeichnisse** für Daten, Config, Cache und Logs.  
- Vorteil: Du vermeidest Rechte-Probleme (z. B. in `C:\Programme`) und deine App „fühlt sich nativ an“.

###### Typische Speicherorte

| Art              | Windows                                   | Linux                         | macOS                          |
|------------------|-------------------------------------------|-------------------------------|--------------------------------|
| **User Data**    | `C:\Users\<User>\AppData\Roaming\AppName` | `~/.local/share/AppName`      | `~/Library/Application Support/AppName` |
| **Config**       | `C:\Users\<User>\AppData\Roaming\AppName` | `~/.config/AppName`           | `~/Library/Preferences/AppName` |
| **Cache**        | `C:\Users\<User>\AppData\Local\AppName\Cache` | `~/.cache/AppName`         | `~/Library/Caches/AppName`     |
| **Logs**         | `C:\Users\<User>\AppData\Local\AppName\Logs` | `~/.local/state/AppName`   | `~/Library/Logs/AppName`       |

###### Python-Lösung: `platformdirs`
```python
from platformdirs import user_data_dir, user_config_dir, user_cache_dir
from pathlib import Path

APP_NAME = "MeineApp"
APP_AUTHOR = "MeinName"

data_dir = Path(user_data_dir(APP_NAME, APP_AUTHOR))
config_dir = Path(user_config_dir(APP_NAME, APP_AUTHOR))
cache_dir = Path(user_cache_dir(APP_NAME, APP_AUTHOR))

data_dir.mkdir(parents=True, exist_ok=True)
print("Daten werden hier gespeichert:", data_dir)
```

📌 Beispielausgabe:
- Windows: `C:\Users\Max\AppData\Roaming\MeineApp`  
- Linux: `/home/max/.local/share/MeineApp`  
- macOS: `/Users/max/Library/Application Support/MeineApp`  


### Deployment für verschiedene Betriebssysteme (Linux, Windows, Mac)

#### ChatGPT-Ergebnisse

##### GitHub CI/CD für Multi-OS Builds

###### Ziel
- Automatisierte Builds für **Windows, Linux, macOS**.  
- Nutzung von **GitHub Actions** (VMs mit den Ziel-OS).  
- Ergebnis: Standalone-Binaries als Artefakte oder Release-Dateien.

###### Minimaler Workflow (`.github/workflows/build.yml`)
```yaml
name: Build

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  build:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        python-version: [3.11]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pyinstaller
          pip install -r requirements.txt

      - name: Build executable
        run: |
          pyinstaller --onefile --console main.py

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: app-${{ matrix.os }}
          path: dist/
```

👉 Ergebnis:  
- Bei jedem Push zu `main` baut GitHub automatisch deine App für **alle drei Plattformen**.  
- Die fertigen Binaries kannst du unter **Actions → Artifacts** herunterladen.  

### Wie baue ich konsolenbasierte Anwendungen?

Zu diesem Zweck gibt es verschiedene Tools (Quelle: ChatGPT):

- **curses**
- **prompt_toolkit**
- **textual**

Allgemein sollten einige Anforderungen gestellt werden, welche die Anwendung erfüllen sollte:

- Anwendung soll intuitiv sein
- Anwendung soll sich "snappy" anfühlen (schnell, reaktiv)

### Clean Code

Man sollte sich einigen, wie man Code schreibt. Dazu gehört:

- Einrückungen einhalten
- einheitliche Namen für Variablen & Funktionen (verständlich)

#### Variablen und Funktionen

<img width="1160" height="746" alt="image" src="https://github.com/user-attachments/assets/01724cd9-5b21-417e-b9a4-e1358ca6f132" />

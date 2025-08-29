# Fuhrparkverwaltungs-Tagebuch

## Einleitung

Dieser Teil des Wikis soll unseren Prozess bei der Entwicklung unseres Programms dokumentieren.

## Relevante Themen zu Lernen/Recherche

### Überblick

- OOP
- [Persistente Speicherung von Daten](https://github.com/nikohhek/Fuhrparktverwaltung/wiki/diary#persistente-speicherung-von-daten)
- [Deployment für verschiedene Betriebssysteme (Linux, Windows, Mac)](https://github.com/nikohhek/Fuhrparktverwaltung/wiki/diary#deployment-f%C3%BCr-verschiedene-betriebssysteme-linux-windows-mac)
- Wie baue ich konsolenbasierte Anwendungen?
- UML-Klassendiagramme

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

####### Python-Lösung: `platformdirs`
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
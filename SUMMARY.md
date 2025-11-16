# AllSky Modules - Projektzusammenfassung

## Überblick

Das **AllSky Modules** Repository ist eine Sammlung zusätzlicher Module für das AllSky-System, eine Open-Source-Lösung zur Himmelsfotografie und -überwachung. Diese Module erweitern die Funktionalität des Basissystems durch verschiedene Sensoren, Datenverarbeitung und Steuerungsmöglichkeiten.

## Systemanforderungen

- AllSky Version v2023.05.01_04 oder neuer
- Python-Unterstützung für benutzerdefinierte Module

## Installation

Das Repository bietet einen automatisierten Installationsprozess:
```bash
git clone https://github.com/AllskyTeam/allsky-modules.git
./install.sh
```

Der Module-Installer (`module-installer.py`) bietet eine interaktive Menüführung zur Installation, Deinstallation und Verwaltung der Module.

## Verfügbare Module (25 Module)

### KI und Bildverarbeitung
- **allsky_ai**: KI-gestützte Wolkenbedeckungserkennung
- **allsky_border**: Erweitert Bilder mit Rahmen
- **allsky_cloud**: Wolkenerkennung

### Hardware-Steuerung
- **allsky_dewheater**: Verwaltung eines Tauheizers
- **allsky_fans**: Steuerung von Raspberry Pi Lüftern
- **allsky_gpio**: GPIO-Pin Steuerung

### Sensoren und Messungen
- **allsky_hddtemp**: Liest Festplattentemperaturen
- **allsky_ina3221**: Liest Strom und Spannung
- **allsky_light**: Schätzt Helligkeit mit externem Sensor
- **allsky_ltr390**: Misst UV-Werte über externen Sensor
- **allsky_mlx90640**: Generiert IR-Bilder
- **allsky_rain**: Regenerkennung über externen Sensor
- **allsky_sqm**: Sky Quality Modul
- **allsky_temp**: Temperaturmessung
- **allsky_tphbme680**: Temperatur, Druck, Feuchtigkeit (BME680 Sensor)
- **allsky_pigps**: Positionsdaten von angeschlossenem GPS

### Wetterdaten
- **allsky_openweathermap**: Wetterdaten von OpenWeather
- **allsky_weatherunderground**: Weather Underground Integration

### Datenvisualisierung und -übertragung
- **allsky_lightgraph**: Zeigt Sonneninformationen an
- **allsky_discordsend**: Sendet Bilder an Discord-Kanäle
- **allsky_influxdb**: Schreibt Daten in InfluxDB-Datenbank
- **allsky_publishdata**: Datenveröffentlichung

### Utilities
- **allsky_script**: Ermöglicht Skriptausführung bei Tag/Nacht-Übergängen
- **allsky_telescopemarker**: Teleskop-Markierung
- **allsky_boilerplate**: Beispiel-Vorlage für eigene Module

## Hauptfunktionen

### Modulverwaltung
- **Install/Remove Modules**: Interaktive Auswahl und (De-)Installation
- **Module Information**: Detaillierte Informationen zu jedem Modul
- **System Checks**: Systeminformationen und Diagnosedaten

### Navigation
- Pfeiltasten zur Navigation im Menü
- Leertaste zur Auswahl/Abwahl
- Tab-Taste zum Wechseln zwischen Optionen

## Erweiterbarkeit

Das System unterstützt **Custom Modules**:
- Eigene Module in Python entwickelbar
- Dokumentation in der Wiki verfügbar
- Community-Beiträge erwünscht

## Repository-Struktur

```
allsky-modules/
├── README.md                    # Hauptdokumentation
├── LICENSE                      # Lizenzinformationen
├── install.sh                   # Installationsskript
├── module-installer.py          # Modul-Installer (Python)
├── images/                      # Screenshots und Dokumentationsbilder
├── allsky_[modulname]/          # 25 Modulverzeichnisse
└── .github/                     # GitHub-Konfiguration
```

## Wichtige Hinweise

1. **Warnung bei anderen Branches**: Bei Verwendung anderer Branches als `master` wird eine Warnung angezeigt
2. **Overlay-Editor**: Bei Deinstallation von Modulen müssen generierte Variablen im Overlay-Editor entfernt werden
3. **Modulaktualisierung**: Bereits installierte Module werden bei erneuter Installation aktualisiert

## Zielgruppe

Dieses Projekt richtet sich an:
- Astronomie-Enthusiasten
- Wetterstationen-Betreiber
- Raspberry Pi Hobbyisten
- AllSky-System-Nutzer
- Entwickler, die das System erweitern möchten

## Lizenz

Das Projekt steht unter der im LICENSE-File spezifizierten Lizenz.

## Community

Das AllSky Team lädt Entwickler ein, eigene Module beizutragen, die der Community nützlich sein könnten.

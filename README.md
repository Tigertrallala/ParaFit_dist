# ParaFit 1.0 Alpha 1 für Windows

ParaFit kalibriert ein elektrochemisches DFN-/P2D-Batteriemodell mit Ihren
Messdaten und wertet den Fit an Evaluierungsprofilen aus.

| Version | Plattform | Download |
| --- | --- | --- |
| 1.0.0-alpha.1 | Windows 10/11, 64 Bit | [GitHub-Releases](https://github.com/Tigertrallala/ParaFit_dist/releases) |

## Quick Start

1. Auf der Seite [Releases](https://github.com/Tigertrallala/ParaFit_dist/releases) die aktuelle Version öffnen
   und `ParaFit-1.0.0-alpha.1-windows-x64.zip` sowie die `.sha256`-Datei herunterladen. Ältere Versionen sind dort ebenfalls verfügbar.
2. Das ZIP vollständig in einen beschreibbaren Ordner mit kurzem Pfad entpacken, z. B. `C:\ParaFit`.
3. **ParaFit starten.exe** öffnen. Das Statusfenster zeigt die Einrichtungsschritte und den Paketfortschritt.

## Voraussetzungen

- Windows 10 oder 11 (x64), ca. 1 GB freier Speicher, vorhandenes Microsoft Edge WebView2.
- Beim ersten Start: Internetzugang und erreichbarer Paketindex. Ein vorhandenes
  Python 3.12 x64 wird genutzt, andernfalls lädt uv eine lokale Python-Laufzeit.
- Nach erfolgreicher Einrichtung ist für den normalen Start kein Internet nötig.

## ZIP prüfen

```powershell
Get-FileHash '.\ParaFit-1.0.0-alpha.1-windows-x64.zip' -Algorithm SHA256
```

Den Wert mit `ParaFit-1.0.0-alpha.1-windows-x64.zip.sha256` aus demselben GitHub-Release vergleichen. Bei einer Warnung vor dem
unsignierten Starter nur fortfahren, wenn Quelle, Prüfsumme und IT-Richtlinie stimmen.

## Erstes Projekt

1. **Start:** Projekt anlegen oder eine Projektdatei `.pfit` wählen. Alte `project.yaml`-Dateien bleiben lesbar.
   **Projekte suchen in …** listet Projekte in den ersten beiden Ordnerebenen.
2. **1 · Daten & Einstellungen:** Messdateien zuordnen, Zellbasis und Kanäle prüfen.
   Unter **Speicherorte** kannst du den Screening-Cache teilen oder leeren.
   Die vorbereiteten Messdaten bleiben im Cache des jeweiligen Projekts.
3. **2 · Prüfen:** Eingangsdaten prüfen. **3 · Berechnen:** Auswahl freigeben und Fit starten.
4. **4 · Ergebnisse:** Berichte und Parameter ansehen und exportieren. **Hilfe & Info** nennt den Protokollpfad.

## Dateiverknüpfung

Unter **Hilfe & Info** kannst du `.pfit`-Dateien zum Öffnen per Doppelklick verknüpfen
oder die Verknüpfung wieder entfernen. Sie liegt unter `HKEY_CURRENT_USER\Software\Classes`,
ist die einzige optionale Einstellung außerhalb des ParaFit-Ordners und benötigt keine Adminrechte.
Ohne Verknüpfung kannst du die Datei auch an `ParaFit starten.exe` übergeben.

## Firmenspiegel

Vor dem ersten Start `ParaFit-Laufzeit\settings\uv.toml` anlegen:

```toml
[[index]]
url = "https://ihr-spiegel.example/simple"
default = true
```

Der Spiegel muss die im mitgelieferten Lock festgelegten Dateien mit identischen Prüfsummen liefern.

## Wenn etwas nicht klappt

| Symptom | Was tun? |
| --- | --- |
| Paketinstallation schlägt fehl | Erreichbarkeit des Paketindex oder Firmenspiegels prüfen, dann ParaFit neu starten. |
| „Zugriff verweigert (os error 5)“ beim Python-Download, z. B. Avast CyberCapture | IT um Freigabe bitten oder Python 3.12 x64 installieren und ParaFit neu starten. |
| Fenster bleibt leer | Prüfen, ob Microsoft Edge WebView2 vorhanden und benutzbar ist. |
| Fehler wegen zu langer Pfade | In einen kürzeren Ordner entpacken, z. B. `C:\ParaFit`. |
| Anderer Fehler | Protokolle unter `ParaFit-Laufzeit\logs` sichern und beim Kontakt unten angeben. |

## Aktualisieren und entfernen

Eine neue Version in einen neuen Ordner entpacken. Vor dem Löschen einer
Installation eine dort eingerichtete Dateiverknüpfung unter **Hilfe & Info**
entfernen, ParaFit schließen, Projekte und Archive sichern und dann den
entpackten Ordner löschen.
Projekte außerhalb des Ordners bleiben erhalten.

## Bekannte Grenzen der Alpha-Version

- Der Mehrtemperatur-Fit ist fachlich noch nicht abgenommen.
- Die lokale Einrichtung kann auf verwalteten Geräten eine IT-Freigabe erfordern.

## Installierte Pakete

| Hauptpaket | Zweck |
| --- | --- |
| pybamm | Batteriemodell und Simulation |
| numpy | Numerische Daten und Arrays |
| scipy | Numerische Verfahren und lokale Optimierung |
| pydantic | Konfigurationen prüfen |
| pyyaml | YAML lesen und schreiben |
| joblib | Parallele Berechnung |
| h5py | HDF5-Zwischenspeicher |
| pandas | Tabellarische Daten |
| asammdf | MDF4-Messdaten lesen |
| psutil | Prozesse und Ressourcen überwachen |
| streamlit | Bedienoberfläche |
| pywebview | Desktop-Fenster mit WebView2 |
| matplotlib | Diagramme in Berichten |
| cma | CMA-ES-Optimierung |
| SALib | Sensitivitätsanalyse (Morris) |

<details>
<summary>Alle 86 installierten Drittanbieterpakete (Windows x64, Python 3.12)</summary>

| Paket | Version | Lizenz |
| --- | --- | --- |
| altair | 6.3.0 | BSD-3-Clause |
| annotated-types | 0.8.0 | MIT |
| anyio | 4.16.0 | MIT |
| anytree | 2.13.0 | Apache-2.0 |
| asammdf | 8.8.27 | LGPLv3+ |
| attrs | 26.1.0 | MIT |
| backoff | 2.2.1 | MIT |
| black | 26.5.1 | MIT |
| bottle | 0.13.5 | MIT |
| canmatrix | 1.2 | BSD |
| casadi | 3.8.1 | GNU Lesser General Public License v3 or later (LGPLv3+) |
| certifi | 2026.7.22 | MPL-2.0 |
| cffi | 2.1.1 | MIT-0 |
| chardet | 7.6.0 | 0BSD |
| charset-normalizer | 3.5.1 | MIT |
| click | 8.5.0 | BSD-3-Clause |
| cloudpickle | 3.1.2 | BSD-3-Clause |
| clr_loader | 0.3.1 | MIT (Lizenzdatei) |
| cma | 4.4.4 | BSD-3-Clause |
| contourpy | 1.3.3 | BSD-3-Clause |
| cycler | 0.12.1 | BSD-3-Clause |
| deflate | 0.9.0 | MIT License |
| dill | 0.4.1 | BSD-3-Clause |
| distro | 1.9.0 | Apache License, Version 2.0 |
| fonttools | 4.64.0 | MIT |
| h11 | 0.16.0 | MIT |
| h5py | 3.16.0 | BSD-3-Clause |
| idna | 3.19 | BSD-3-Clause |
| isal | 1.8.0 | PSF-2.0 |
| itsdangerous | 2.2.0 | BSD License |
| Jinja2 | 3.1.6 | BSD License |
| joblib | 1.6.0 | BSD-3-Clause |
| jsonschema | 4.26.0 | MIT |
| jsonschema-specifications | 2025.9.1 | MIT |
| kiwisolver | 1.5.1 | BSD-3-Clause |
| lxml | 6.1.3 | BSD-3-Clause |
| lz4 | 4.4.5 | BSD License |
| MarkupSafe | 3.0.3 | BSD-3-Clause |
| matplotlib | 3.11.1 | Matplotlib License (PSF-basiert) |
| mpmath | 1.3.0 | BSD |
| multiprocess | 0.70.19 | BSD-3-Clause |
| mypy_extensions | 1.1.0 | MIT |
| narwhals | 2.25.0 | MIT |
| numexpr | 2.14.2 | MIT |
| numpy | 2.5.2 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 |
| packaging | 26.3 | Apache-2.0 OR BSD-2-Clause |
| pandas | 3.0.5 | BSD-3-Clause |
| pathspec | 1.1.1 | Mozilla Public License 2.0 (MPL 2.0) |
| pillow | 12.3.0 | MIT-CMU |
| platformdirs | 4.11.7 | MIT |
| pooch | 1.9.0 | BSD-3-Clause |
| posthog | 7.45.3 | MIT |
| protobuf | 7.36.2 | 3-Clause BSD License |
| proxy_tools | 0.1.0 | MIT |
| psutil | 7.2.2 | BSD-3-Clause |
| pyarrow | 26.0.1 | Apache-2.0 |
| pybamm | 26.11.0.0 | BSD-3-Clause |
| pybammsolvers | 0.13.0 | BSD-3-Clause (Lizenzdatei) |
| pycparser | 3.0 | BSD-3-Clause |
| pydantic | 2.13.5 | MIT |
| pydantic_core | 2.46.5 | MIT |
| pydeck | 0.9.3 | Apache License 2.0 |
| pyparsing | 3.3.2 | MIT |
| python-dateutil | 2.9.0.post0 | Dual License |
| python-multipart | 0.0.34 | Apache-2.0 |
| pythonnet | 3.2.1 | MIT |
| pytokens | 0.4.1 | MIT |
| pywebview | 6.2.1 | BSD-3-Clause |
| PyYAML | 6.0.3 | MIT |
| referencing | 0.37.0 | MIT |
| requests | 2.34.2 | Apache-2.0 |
| rpds-py | 2026.9.1 | MIT |
| SALib | 1.5.2 | MIT |
| scipy | 1.18.1 | BSD-3-Clause |
| six | 1.17.0 | MIT |
| starlette | 1.10.0 | BSD-3-Clause |
| streamlit | 1.68.0 | Apache-2.0 |
| sympy | 1.14.0 | BSD |
| typing_extensions | 4.16.0 | PSF-2.0 |
| typing-inspection | 0.4.4 | MIT |
| tzdata | 2026.3 | Apache-2.0 |
| urllib3 | 2.7.0 | MIT |
| uvicorn | 0.55.0 | BSD-3-Clause |
| watchdog | 7.1.1 | Apache-2.0 |
| websockets | 17.4 | BSD-3-Clause |
| zstd | 1.5.7.2 | BSD |

</details>

## Lizenzen

Lizenzfamilien nach Metadaten und Lizenzdateien der installierten Pakete;
eingebettete Bibliotheken zählen nicht als eigene Pakete:

| Lizenzfamilie | Pakete |
| --- | ---: |
| Apache | 9 |
| BSD | 34 |
| LGPL | 1 |
| MIT | 33 |
| MPL | 2 |
| Mehrfachlizenz | 4 |
| PSF / Matplotlib | 3 |

Mitgelieferte Lizenztexte der installierten Pakete finden Sie nach der Einrichtung unter
`ParaFit-Laufzeit\venv\Lib\site-packages\<paket>.dist-info`, je nach Wheel im
Unterordner `licenses` oder im Paket selbst. Die Pakete werden beim ersten Start geladen und liegen nicht im ZIP.

### Nicht permissive Komponenten

- **asammdf (LGPL):** uv installiert das Paket separat zum Lesen von MDF4-Dateien.
- **CasADi (LGPL):** uv installiert das Paket separat; sein Wheel enthält auch zusätzliche Plugin-Lizenzhinweise.
- **certifi (MPL):** Das nachgeladene Paket enthält einen Zertifikatsspeicher.
- **pathspec (MPL):** Das Paket wird als transitive Abhängigkeit nachgeladen.
- **iconv (LGPL):** Die Lizenzhinweise des Windows-Wheels von lxml nennen die eingebettete Bibliothek.
- **libgfortran (GPL mit GCC Runtime Library Exception):** Die Windows-Wheels von NumPy und SciPy nennen sie als Teil der OpenBLAS-Binärdateien.

### Mitgelieferte Komponenten

- **uv.exe 0.12.10:** MIT oder Apache-2.0; die Texte liegen unter `ParaFit-Laufzeit\licenses`.
- **ParaFit und der Windows-Starter:** eigener Projektcode; Hinweis unter `ParaFit-Laufzeit\licenses`.
- **PyBaMM-OCP-Referenztabellen:** BSD-3-Clause; der Lizenztext liegt bei den Tabellen im Laufzeitordner.

Kontakt und Meldeweg: *vom Betreiber dieses Repositorys einzutragen.*

© EVA-FEV GmbH

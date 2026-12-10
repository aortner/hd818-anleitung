# CLAUDE.md – anleitung-vector

Benutzerhandbuch **HD818 (Vector Agr / Huida, Software Vectoris Pro)** als Markdown, Deutsch + Englisch.

- `hardware/de/README.md`, `hardware/en/README.md` – **Montageanleitung** (aus `hd818_install_eng.pptx`, Folien 1–17; DE-Texte aus `hd818_hardware_install_deu.pdf`), Bilder in `bilder/hw/`, eigenes CSS `tools/style-hw.css`
- `bruecke/de/README.md`, `bruecke/en/README.md` – **AgOpenWeb mit der Vector-Brücke** (seit 10.12.2026, öffentlich, Startseite verlinkt): SIM/Standardnetzwerk in Vectoris Pro, App-Knöpfe, AgOpenWeb-Einstellungen (Subnetz 127.0.0.x, Radstand, Startwerte, CPD, Nullpunkt, Stromsensor), Sicherheit, Fehlersuche. Quelle: `research/VectorAgr/bridge/README.md` + App-Code, AgOpenWeb-Begriffe aus `i18n/de.json`. **Nicht hinein:** Lizenz, Installation/APK-Download (`aio-firmware/vec`), adb/Root – die Einrichtung macht RTK4U. Bilder in `bilder/bruecke/` (Screenshots Büro-818)
- `tools/index.html` – Startseite mit drei Anleitungen; `build.ps1` verlinkt oben rechts jede Anleitung mit den anderen
- `en/README.md` – Englisch, Grundlage seit 08.12.2026 ist `HD818_Autosteer system_User manual_V2.0.pdf` (v2.0, Okt. 2026, Oberfläche 1.0.8.17; vom Nutzer geliefert). Bewusste Abweichungen: Spannung 9–30 V (PDF: 9–35 V), Garantie Punkt d gestrichen, eigene Ergänzungen (huidaag-Registrierung, Garantie-Hinweis DE/AT, Dezimalgrad-Hinweis). Vorher Grundlage `Anleitung_818_eng.docx` (v1.0) in G:\Meine Ablage\AgOpenGps\Infos der Hersteller\VETOR AGR\Anleitung\Software
- `de/README.md` – Deutsch; gleiche Kapitelstruktur wie EN
- `bilder/v2/` – Bilder aus der V2.0-PDF (Bildbereiche samt Nummern-Überlagerung per PyMuPDF gerendert, sprechende Namen). In `bilder/` nur noch die Sicherheitssymbole `image4–10`, das Hinweis-Symbol `image34.png` und der geschwärzte App-Screenshot
- `glossar.md` – feste Begriffe EN↔DE, gilt für jede Änderung
- `build.ps1` – pandoc → `out/anleitung-de.html` / `-en.html` (Bilder eingebettet); `-Pdf` druckt zusätzlich per Chrome headless zu PDF
- `tools/clean.lua` – pandoc-Filter für die Erstkonvertierung aus Word (nur bei Neuimport nötig)

- `build.ps1 -Web` – `_site/` für GitHub Pages (Bilder als Dateien); läuft per `.github/workflows/pages.yml` bei jedem Push auf `main`

Online: https://aortner.github.io/hd818-anleitung/ (Repo aortner/hd818-anleitung, öffentlich).

Regeln: Jede inhaltliche Änderung in **beiden** Sprachen. `out/` und `_site/` sind nicht versioniert. Öffentlich: keine persönlichen Daten in Bildern (App-Screenshot ist geschwärzt). Push nur nach Rückfrage.

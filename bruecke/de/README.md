---
title: HD812/818 mit AgOpenWeb – Vector-Brücke
lang: de
---

Diese Anleitung zeigt, wie das HD812/HD818 mit **AgOpenWeb** statt mit Vectoris Pro lenkt. Die Verbindung zwischen AgOpenWeb und der Lenk-Hardware stellt die App **Vector-Brücke** her. Die Bedienung von Vectoris Pro steht in der [Benutzeranleitung](../../de/), der Einbau in der [Montageanleitung](../../hardware/de/).

# 1. Was die Vector-Brücke macht

AgOpenWeb ist die Weiterentwicklung von AgOpenGPS und läuft direkt auf dem Terminal. Die Vector-Brücke verbindet AgOpenWeb mit der vorhandenen Hardware:

- **GNSS-Antenne mit Neigungssensor** → Position, Richtung und Neigung an AgOpenWeb
- **Lenkmotor** → Lenkwinkel an AgOpenWeb, Lenkbefehle von AgOpenWeb an den Motor
- **RTK-Korrekturdaten** (NTRIP in AgOpenWeb) → an die Antenne

Die Huida-Software (Vectoris Pro) bleibt installiert. Solange die Brücke läuft, ist sie angehalten. **Nach einem Neustart des Terminals läuft wieder Vectoris Pro**, die Brücke startet nicht von selbst.

# 2. Voraussetzungen

- HD812 oder HD818, fertig eingebaut nach der [Montageanleitung](../../hardware/de/)
- Brücke und AgOpenWeb sind auf dem Terminal eingerichtet (macht RTK4U)
- WLAN oder mobiles Internet für RTK-Korrekturdaten und Updates

## 2.1 Mobiles Internet (SIM-Karte)

Für RTK-Korrekturdaten (NTRIP) und Updates braucht AgOpenWeb Internet. Unterwegs kommt es über die SIM-Karte im Terminal. Das wird **einmal in Vectoris Pro** eingestellt, bevor man die Brücke startet:

1. In Vectoris Pro oben rechts auf die **Statussymbole** tippen, dann **Mobilfunk**.
2. Bei der SIM-Karte **Standardnetzwerk** wählen. In welchem Steckplatz die Karte steckt, ist egal: Angezeigt wird nur ein Steckplatz mit eingelegter Karte.

> **Hinweis:** Als Netzbetreiber steht dort **China Mobile**, auch bei einer europäischen SIM-Karte. Das ist richtig und kein Fehler.

Die Einstellung bleibt erhalten und gilt auch, solange AgOpenWeb läuft.

# 3. Die App „Vector-Brücke“

Die App öffnet man über ihr Symbol auf dem Terminal. Beim Öffnen startet sie nichts, sie zeigt nur den Zustand.

![App Vector-Brücke, Hauptseite](../../bilder/bruecke/app.png)

| Knopf | Was er macht |
|---|---|
| **Brücke starten + AgOpenWeb** | Hält Vectoris Pro an, startet die Brücke und öffnet danach AgOpenWeb. Läuft die Brücke schon, öffnet er nur AgOpenWeb. |
| **Lenkwinkel: …** | Woher der Lenkwinkel kommt, siehe Kapitel 3.1. Nur bei gestoppter Brücke umschaltbar, gilt ab dem nächsten Start. |
| **AgOpenWeb öffnen** | Wechselt zurück zu AgOpenWeb, z. B. nach einem Blick auf den Status. |
| **Brücke stoppen (Motor frei)** | Beendet die Brücke nach einer Rückfrage. Der Lenkmotor ist danach frei, AgOpenWeb lenkt nicht mehr. |
| **Zurück zu Huida (Neustart)** | Startet das Terminal neu. Danach läuft wieder Vectoris Pro. |
| **AgOpenWeb aktualisieren (GitHub)** | Zeigt die verfügbaren AgOpenWeb-Versionen und installiert die gewählte. Einstellungen und Felder bleiben erhalten. |
| **Brücke aktualisieren** | Sucht eine neue Version der Vector-Brücke und installiert sie. Die App startet danach neu. |
| **Anzeige: … dpi** | Ändert die Anzeigegröße, siehe Kapitel 3.2. |
| **Status aktualisieren** | Zeigt, ob die Brücke läuft, und die letzten Meldungen. |

> **Hinweis:** Lenkwinkelquelle, Anzeige und beide Updates gehen nur bei **gestoppter Brücke**. Dazu muss der Traktor stehen.

## 3.1 Lenkwinkelquelle

| Einstellung | Bedeutung |
|---|---|
| **Encoder (Lenkrad)** | Lenkwinkel aus dem Lenkmotor. **Empfohlen**, damit ist das System am Traktor erprobt. |
| Gyro (Radwinkel-IMU) | Lenkwinkel aus dem Radwinkelsensor am Rad (falls verbaut). Noch in Erprobung. |
| Fusion (Encoder + Gyro) | Kombination aus beiden. Noch in Erprobung. |

Beim Encoder lernt die Brücke den Nullpunkt (Räder gerade) beim Fahren selbst, siehe Kapitel 4.4.

## 3.2 Anzeigegröße

AgOpenWeb braucht mehr Platz als die Original-Einstellung des Terminals hergibt. Mit **Anzeige** wählt man eine kleinere Darstellung (60–125 % des Originals), die Auflösung bleibt gleich. Am HD818 hat sich **240 dpi** (Original 320) bewährt. Die Einstellung bleibt nach einem Neustart erhalten und gilt auch für Vectoris Pro. Zurück geht es mit „Original“.

## 3.3 Updates

- **AgOpenWeb:** Knopf „AgOpenWeb aktualisieren (GitHub)“. Neben den Versionen steht, welche gerade installiert ist. Die neueste Version ist nicht immer die beste: Läuft eine Version gut, kann man bei ihr bleiben.
- **Brücke:** Knopf „Brücke aktualisieren“. Ist keine neue Version da, meldet die App „Brücke ist aktuell“.

Danach die Brücke wie gewohnt mit **Brücke starten + AgOpenWeb** starten.

# 4. AgOpenWeb einrichten

Die Einstellungen werden einmal je Traktor gemacht. In AgOpenWeb liegen sie unter **Fahrzeugkonfiguration** und **Autom. Lenkung Konfiguration**. Die Namen in Klammern sind die englischen Bezeichnungen, falls AgOpenWeb auf Englisch eingestellt ist.

## 4.1 Netzwerk (Subnetz 127.0.0.x)

Die Brücke und AgOpenWeb laufen beide auf dem Terminal und sprechen über die interne Adresse **127.0.0.x** miteinander. AgOpenWeb muss deshalb auf dieses Subnetz eingestellt sein. Ohne diese Einstellung bekommt AgOpenWeb keine Position und lenkt nicht.

1. In AgOpenWeb **Network IO** öffnen.
2. Unter **Subnetz** (Subnet) die drei Felder auf **127** . **0** . **0** stellen.
3. **Subnetz an Module senden** (Send Subnet to Modules) drücken und die Rückfrage bestätigen. Erst damit ist das Subnetz gespeichert.
4. Kontrolle bei laufender Brücke: Oben in AgOpenWeb auf **Module** tippen. **GPS**, **IMU** und **Autom. Lenkung** sind grün, IMU und Lenkung mit der Adresse 127.0.0.1. „Maschine: Nicht erkannt“ ist richtig.

![Modulanzeige in AgOpenWeb](../../bilder/bruecke/aow-module.png)

## 4.2 Fahrzeug

| Einstellung | Was eintragen |
|---|---|
| **Radstand** (Wheelbase) | Abstand Vorderachse – Hinterachse in m. Die Brücke braucht ihn zum Lernen des Nullpunkts. |
| **Antennenhöhe** | Höhe der Antenne über dem Boden (bei Traktoren meist um 3 m). |
| Antennenposition | Versatz der Antenne zur Hinterachse, wie bei AgOpenGPS. |

## 4.3 Lenkung (Autom. Lenkung Konfiguration)

Bewährte Startwerte vom Traktortest:

| Einstellung | Startwert | Hinweis |
|---|---|---|
| Lenkverfahren | Pure Pursuit | |
| **Proportionaler Faktor** (Proportional Gain) | 50 | Lenkt der Traktor träge, erhöhen; pendelt er, verringern. |
| **Minimum To Move** (low PWM) | 15 | |
| Integral | 0 | |
| **Counts pro Grad** (Counts Per Degree) | siehe unten | |

**Counts pro Grad:** Nach einigen ruhigen Kurven schlägt die Brücke im Status einen Wert vor (`CPD-Vorschlag`, über den Knopf „Status aktualisieren“ in der App). Den Wert in AgOpenWeb eintragen. Die Brücke ändert ihn nicht selbst.

> **Wichtig:** Nach jeder Änderung in den Lenkeinstellungen **Speichern** drücken. Erst dann bekommt die Brücke die neuen Werte.

## 4.4 Nullpunkt (Räder gerade)

Beim Encoder-Lenkwinkel muss man den Nullpunkt nicht einstellen. Die Brücke lernt ihn beim Fahren:

- ab etwa 3 km/h, auf einer geraden Strecke, mit ruhigem Lenkrad
- nach etwa **3 Sekunden** gerader Fahrt ist er gelernt

Bis dahin greift die automatische Lenkung während der Fahrt **nicht** ein. Nach dem Start also zuerst ein Stück gerade fahren.

**LSW nullen** (Zero WAS) in AgOpenWeb startet das Lernen neu. Unter automatischer Lenkung verschiebt es den Nullpunkt ohne Sprung.

## 4.5 Hand am Lenkrad (Stromsensor)

Greift der Fahrer ins Lenkrad, steigt der Motorstrom. Die Brücke schaltet dann die Lenkung ab, wie ein AIO-Lenksystem.

1. Im Reiter mit dem Sensor-Symbol (Turn Sensors) bei **Current Turn** auf **Aktivieren** (Enable) stellen.
2. Die **Schwelle** einstellen. Startwert **22 %** (≈ 5,6 A, 1 % ≈ 0,25 A).
3. **Speichern** drücken.
4. Am Traktor prüfen: Bei eingeschalteter Lenkung das Lenkrad festhalten. Die Lenkung muss nach etwa einer halben Sekunde abschalten. Schaltet sie beim normalen Lenken ab, die Schwelle erhöhen.

Die Brücke merkt sich die Schwelle auch nach einem Neustart. Nach dem Abschalten bleibt der Motor frei, bis die Lenkung neu eingeschaltet wird.

# 5. Sicherheit

> **Warnung:** Die automatische Lenkung ersetzt nicht den Fahrer. Der Fahrer muss jederzeit eingreifen können und für Personen und Hindernisse im Fahrweg aufmerksam bleiben.

- Der Lenkmotor wird freigegeben, wenn die Brücke gestoppt wird, abstürzt oder keine Befehle mehr von AgOpenWeb bekommt (nach 0,3 s).
- Den Stromsensor (Kapitel 4.5) immer einschalten und am Traktor testen.
- Im Modus **Free Drive** (Lenktest in AgOpenWeb) schaltet nur die Brücke bei Überstrom ab, nicht AgOpenWeb selbst.
- Updates und Umschalten nur im Stand. Die App lässt sie bei laufender Brücke nicht zu.
- In AgOpenWeb auf dem Terminal **ISOBUS/virtuelles Terminal nicht einschalten**: AgOpenWeb 26.7.1 stürzt damit beim Start ab.

# 6. Fehlersuche

| Problem | Ursache und Abhilfe |
|---|---|
| Kein Internet, NTRIP verbindet nicht | In Vectoris Pro unter Mobilfunk das Standardnetzwerk wählen (Kapitel 2.1). „China Mobile“ als Anzeige ist richtig. |
| Nach dem Einschalten läuft Vectoris Pro | Normal. Die Brücke startet nicht von selbst: App öffnen, **Brücke starten + AgOpenWeb**. |
| „Brücke startet nicht“ | **Status aktualisieren** und die letzten Zeilen ansehen. Terminal neu starten und noch einmal versuchen. Bleibt der Fehler, Foto vom Status an RTK4U schicken. |
| AgOpenWeb hat keine Position, GPS oder Autom. Lenkung unter **Module** rot | Subnetz nicht auf 127.0.0 gestellt (Kapitel 4.1), oder die Brücke läuft nicht (App, **Status aktualisieren**). |
| Lenkung greift beim Fahren nicht ein | Nullpunkt noch nicht gelernt: ein paar Sekunden gerade fahren (Kapitel 4.4). |
| Lenkung träge oder pendelt | Proportionalen Faktor anpassen (Kapitel 4.3), Counts pro Grad prüfen. |
| Lenkung schaltet beim normalen Lenken ab | Schwelle des Stromsensors zu niedrig (Kapitel 4.5). |
| Karte in AgOpenWeb bleibt leer nach Änderung der Anzeige | AgOpenWeb über **Brücke starten + AgOpenWeb** neu öffnen. |
| Nach „Brücke aktualisieren“ läuft noch die alte Version | Brücke stoppen und neu starten. |
| Lenkwinkel/Anzeige lässt sich nicht umstellen | Nur bei gestoppter Brücke: zuerst **Brücke stoppen (Motor frei)**. |
| Zurück zur Original-Software | **Zurück zu Huida (Neustart)** oder Terminal aus- und einschalten. |
